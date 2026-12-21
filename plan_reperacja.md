# Plan naprawy i pełnego uruchomienia stacku OpenManga + Chatterbox TTS

Dokument jest kompletnym, krok-po-kroku przewodnikiem wykonawczym dla kolejnego modelu/agentów w celu naprawy środowiska Podman, odbudowy oraz zweryfikowania całego stacku **OpenManga** wraz z lokalną usługą syntezy mowy **Chatterbox Multilingual TTS** (`chatterbox-tts==0.1.7`, język polski) na hoście Windows (Podman + WSL2).

> ✅ **Status realizacji (2026-12-21):** plan wykonany — stack OpenManga + Chatterbox TTS działa. Szczegóły, odstępstwa i wyniki testów: [sekcja 8](#8-log-realizacji-2026-12-21).

---

### 1. Stan wyjściowy zweryfikowany na hoście

| Element | Zweryfikowany stan | Wpływ na uruchomienie |
| --- | --- | --- |
| **Silnik kontenerowy** | `podman.exe` **6.2.1** (`C:\Program Files\RedHat\Podman\podman.exe`), `docker-compose` **v2.31.0**, `podman-compose` obecny. Brak natywnego `docker.exe` i `bun.exe` w `PATH`. | Cały stack musi działać przez **Podman + Podman Compose** (WSL2). |
| **Maszyna VM Podman** | `podman-machine-default` (WSL2, `11 vCPU`, **`8 GiB` RAM**, `100 GiB` dysku) ma status **`Stopped`** oraz **`LAST UP: Never`** (utworzona niedawno, nigdy nie uruchomiona). Gniazdo `127.0.0.1:56025` odrzuca połączenia. | Maszyna jest prawdopodobnie **pusta (cold start)**: brak zbudowanych obrazów, brak sieci `docker_default`, brak wolumenów bazy, cache wag modelu i wgranych głosów w `chatterbox-voices`. |
| **Pamięć RAM VM** | Przydzielone tylko **`8 GiB` RAM** w VM, podczas gdy sam `chatterbox-tts-api-cpu` zajmuje **~4,8–5,6 GB RAM**, a `worker` OpenManga ma limit `6g`. | Wysokie ryzyko OOM lub silnego swapowania — przed startem należy podnieść RAM maszyny (np. do `12–16 GiB`, jeśli host ma wolne zasoby) i **nie uruchamiać `kokoro`**. |
| **Architektura Compose (aktywna)** | Dwu-stackowa: `chatterbox-tts-api/docker/docker-compose.cpu.yml` (tworzy sieć `docker_default` i kontener `chatterbox-tts-api-cpu:4123`) + `docker-compose.yml` z automatycznie dołączanym `docker-compose.override.yml` (podpina `api` i `worker` do zewnętrznej sieci `docker_default`, ustawia `TTS_ENABLED=true`, `TTS_WORKER_CONCURRENCY=1` oraz dopuszcza prywatne lokalne adresy HTTP). | **Wymagana ścisła kolejność startu**: najpierw `chatterbox-tts-api/docker/docker-compose.cpu.yml`, dopiero potem OpenManga. |
| **Kod i konfiguracja TTS** | Poprawki z `docs_my/tts_plan.md` są już w repozytorium: `chatterbox-tts==0.1.7`, `CFG_WEIGHT=0.3`, `TEMPERATURE=0.7`, `DEFAULT_LANGUAGE=pl`, `HF_HOME=/cache/hf`, zaktualizowany `speech.py` oraz gotowe próbki 24 kHz 16-bit PCM WAV (`male_pl.wav`, `female_pl.wav`) w `chatterbox-tts-api/voice-samples/`. | Nie cofać ani nie nadpisywać tych zmian. |
| **Plik alternatywny `docker-compose.chatterbox.yml`** | Zawiera niezatwierdzone zmiany w `git diff` i wskazuje na zewnętrzny obraz GPU (`travisvn/chatterbox-tts-api:latest`) bez lokalnych poprawek `0.1.7`. | **Nie używać** w tej procedurze; używać ścieżki dwu-stackowej (`docker-compose.cpu.yml` + `docker-compose.yml` z `docker-compose.override.yml`). |
| **Plik `.env`** | Celowo nieodczytywany (`[NO DATA]`). | Zweryfikować poprawność wyłącznie pośrednio przez `podman compose config` / błędy walidacji Compose — nigdy nie odczytywać ani nie wypisywać zawartości `.env`. |
| **Kopie zapasowe i projekty przykładowe** | Katalog `backups/` nie istnieje; w `imports/` obecne są `openmanga-sample-comic`, `openmanga-sample-film` oraz `openmanga-samples-master.zip`. | Przy czystej bazie PostgreSQL można po uruchomieniu zaimportować gotowe paczki z `imports/` zamiast zaczynać od pustego projektu. |

---

### 2. Docelowa topologia po naprawie

```mermaid
flowchart LR
    HostBrowser["Przegladarka na hoscie (127.0.0.1:3480)"] --> NginxProxy["openmanga-nginx-1 (port 8080)"]
    NginxProxy --> OpenMangaApi["openmanga-api-1 (Hono API :3000)"]
    OpenMangaApi --> PostgresDb["openmanga-postgres-1 (PostgreSQL 17)"]
    OpenMangaApi --> RedisQueue["openmanga-redis-1 (Redis 7)"]
    OpenMangaWorker["openmanga-worker-1 (BullMQ, TTS_CONCURRENCY=1)"] --> PostgresDb
    OpenMangaWorker --> RedisQueue
    OpenMangaMigrate["openmanga-migrate-1 (jednorazowy bootstrap)"] --> PostgresDb
    OpenMangaApi -- "zewnetrzna siec docker_default" --> ChatterboxCpu["chatterbox-tts-api-cpu (4123, v0.1.7)"]
    OpenMangaWorker -- "zewnetrzna siec docker_default" --> ChatterboxCpu
    ChatterboxVoices["Wolumen chatterbox-voices (male_pl, female_pl)"] --> ChatterboxCpu
    ChatterboxModels["Wolumen chatterbox-models (HF_HOME=/cache/hf)"] --> ChatterboxCpu
```

---

### 3. Reguły bezpieczeństwa i zakazy dla realizującego modelu

* 🔒 **Zakaz dostępu do `.env` i sekretów**: nigdy nie odczytuj, nie loguj ani nie modyfikuj plików `.env` (ani w katalogu głównym OpenManga, ani w `chatterbox-tts-api/`). W razie braku wymaganych zmiennych w `.env` przerwij krok i poproś użytkownika o uzupełnienie pliku na bazie `.env.example`.
* 🚫 **Zakaz uruchamiania `kokoro`**: nie uruchamiaj kontenera `openmanga-kokoro-1` (nie dodawaj profilu `tts` i jawnie wymieniaj usługi przy `podman compose up`).
* 🛡️ **Zakaz destrukcyjnego czyszczenia wolumenów**: nigdy nie używaj `podman compose down -v` ani `podman volume prune` — chroni to bazę PostgreSQL, assety, pobrane wagi HuggingFace (~3 GB) oraz wgrane głosy.
* 🔁 **Zachowanie obecnych poprawek kodu**: nie cofaj zmian w `docker-compose.override.yml`, `chatterbox-tts-api/docker/Dockerfile.cpu`, `chatterbox-tts-api/docker/docker-compose.cpu.yml`, `chatterbox-tts-api/app/api/endpoints/speech.py` ani w `packages/audio/src/cloud.ts`.
* ⚙️ **Uruchamianie poza sandboxem**: polecenia `podman` i `wsl` na Windows wymagają dostępu do konfiguracji użytkownika (`AppData\Roaming\containers\storage.conf`) oraz gniazda SSH maszyny WSL2 — wykonuj wyłącznie polecenia Podman/WSL z odpowiednimi uprawnieniami, a pozostałe operacje lokalne normalnie.

---

### 4. Plan wykonawczy krok po kroku

#### Krok 1: Konfiguracja pamięci i uruchomienie maszyny Podman

1. Sprawdź aktualny stan maszyny oraz dostępną pamięć hosta Windows:
   ```powershell
   podman machine list
   podman system connection list
   ```
2. Dopóki `podman-machine-default` ma status `Stopped`, zwiększ jej limit RAM (zalecane `12288` MB; jeśli host ma ≥ 32 GB RAM, możesz ustawić `16384` MB):
   ```powershell
   podman machine set --memory 12288
   ```
3. Uruchom maszynę i zweryfikuj połączenie z demonem Podmana oraz obecność istniejących zasobów:
   ```powershell
   podman machine start
   podman info --format "{{.Host.MemTotal}}"
   podman images
   podman ps -a
   podman network ls
   podman volume ls
   ```
4. **Kryterium wyjścia Kroku 1**:
   * `podman machine list` pokazuje `Currently running` i zaktualizowany RAM.
   * `podman ps -a` odpowiada bez błędu `connectex: No connection could be made`.
   * Zanotuj, czy obrazy (`docker-chatterbox-tts:latest`, `openmanga-app:1`, `openmanga-nginx:1`) oraz wolumeny (`postgres-data`, `chatterbox-models`, `chatterbox-voices`) już istnieją, czy VM jest pusta.

---

#### Krok 2: Budowa i uruchomienie `chatterbox-tts-api-cpu` (tworzy sieć `docker_default`)

1. Jeśli obraz `docker.io/library/docker-chatterbox-tts:latest` nie istnieje w `podman images` (lub wymaga przebudowy), zbuduj go bezpośrednio przez `podman build` (nie `podman compose build`, aby uniknąć przerwania przy długim `pip install` na Windows):
   ```powershell
   Set-Location C:\GitHub\Programs\OpenManga
   podman build -t docker.io/library/docker-chatterbox-tts:latest -f chatterbox-tts-api/docker/Dockerfile.cpu chatterbox-tts-api
   ```
   *Podczas budowy Dockerfile automatycznie wykonuje test importu `ChatterboxMultilingualTTS` i wypisuje wersję `torch` (`2.6.0+cpu`, `cuda False`).*
2. Uruchom usługę `chatterbox-tts` z katalogu `chatterbox-tts-api/docker` (nazwa katalogu `docker` determinuje nazwę sieci `docker_default` wymaganą przez `docker-compose.override.yml`):
   ```powershell
   Push-Location C:\GitHub\Programs\OpenManga\chatterbox-tts-api\docker
   podman compose -f docker-compose.cpu.yml up -d --no-build chatterbox-tts
   Pop-Location
   ```
3. Poczekaj na pobranie wag modelu do `/cache/hf` (wolumen `chatterbox-models`) i przejście kontenera w stan `healthy`:
   ```powershell
   podman logs --tail 50 chatterbox-tts-api-cpu
   podman ps --filter name=chatterbox-tts-api-cpu
   Invoke-RestMethod http://127.0.0.1:4123/health
   podman network ls --filter name=docker_default
   ```
4. **Kryterium wyjścia Kroku 2**:
   * Kontener `chatterbox-tts-api-cpu` ma status `Up ... (healthy)`.
   * `http://127.0.0.1:4123/health` zwraca HTTP 200 i załadowany model wielojęzyczny.
   * W `podman network ls` istnieje sieć `docker_default`.
   * Sprawdź obecność cache w wolumenie (ochrona przed ponownym pobieraniem 3 GB):
     ```powershell
     podman exec chatterbox-tts-api-cpu python -c "import os, importlib.metadata as m; print('ver:', m.version('chatterbox-tts'), 'hf:', os.listdir('/cache/hf') if os.path.exists('/cache/hf') else 'MISSING')"
     ```
     Oczekiwane: `ver: 0.1.7` oraz niepusta lista w `/cache/hf`.

---

#### Krok 3: Weryfikacja i wgranie polskich głosów (`male_pl`, `female_pl`) do `chatterbox-voices`

1. Sprawdź aktualną listę głosów w bibliotece:
   ```powershell
   Invoke-RestMethod http://127.0.0.1:4123/v1/voices
   ```
2. Jeśli brakuje `male_pl` lub `female_pl` (typowe dla świeżej VM), wgraj przygotowane próbki WAV 24 kHz 16-bit PCM z `chatterbox-tts-api/voice-samples/` (używając `curl.exe`, które jest wbudowane w Windows):
   ```powershell
   Set-Location C:\GitHub\Programs\OpenManga

   curl.exe -fsS -X POST http://127.0.0.1:4123/voices `
     -F "voice_name=male_pl" `
     -F "language=pl" `
     -F "voice_file=@chatterbox-tts-api/voice-samples/male_pl.wav;type=audio/wav"

   curl.exe -fsS -X POST http://127.0.0.1:4123/voices `
     -F "voice_name=female_pl" `
     -F "language=pl" `
     -F "voice_file=@chatterbox-tts-api/voice-samples/female_pl.wav;type=audio/wav"
   ```
3. Ustaw domyślny głos w bibliotece na polski (np. `male_pl`), aby każdy fallback również korzystał z `language=pl`:
   ```powershell
   curl.exe -fsS -X POST http://127.0.0.1:4123/voices/default -F "voice_name=male_pl"
   ```
4. **Kryterium wyjścia Kroku 3**:
   * `Invoke-RestMethod http://127.0.0.1:4123/v1/voices` zwraca oba głosy (`male_pl` i `female_pl`) z `language: "pl"` i plikami `.wav`.
   * `Invoke-RestMethod http://127.0.0.1:4123/voices/default` zwraca `default_voice: "male_pl"`.

---

#### Krok 4: Weryfikacja scalonej konfiguracji OpenManga i budowa obrazów

1. W katalogu `C:\GitHub\Programs\OpenManga` sprawdź poprawność scalenia `docker-compose.yml` + `docker-compose.override.yml` (bez wypisywania sekretów — użyj flagi `--services` i walidacji sieci):
   ```powershell
   Set-Location C:\GitHub\Programs\OpenManga
   podman compose config --services
   ```
   *Jeśli Compose zgłosi brak wymaganej zmiennej (`set POSTGRES_PASSWORD` lub `set SESSION_SECRET`), **nie odczytuj ani nie edytuj `.env`** — zatrzymaj pracę i przekaż użytkownikowi listę brakujących zmiennych do uzupełnienia na bazie `.env.example` (wymagane: `POSTGRES_PASSWORD`, `SESSION_SECRET`, `APP_PUBLIC_URL=http://127.0.0.1:3480/app`, `API_PUBLIC_URL=http://127.0.0.1:3480/api`, `CDN_PUBLIC_URL=http://127.0.0.1:3480/cdn`, `COOKIE_SECURE=false`).*
2. Zbuduj obrazy aplikacji i nginx (jeśli nie istnieją jeszcze w `podman images` lub zmienił się kod):
   ```powershell
   podman compose build migrate nginx
   ```
   *`migrate`, `api` i `worker` współdzielą ten sam obraz `openmanga-app:1`.*
3. Uruchom wyłącznie właściwe usługi stacku (jawna lista gwarantuje, że `kokoro` pozostanie wyłączony):
   ```powershell
   podman compose up -d postgres redis migrate api worker nginx
   ```
4. Zweryfikuj logi jednorazowej migracji/bootstrapu:
   ```powershell
   podman logs openmanga-migrate-1
   ```
5. **Kryterium wyjścia Kroku 4**:
   * `openmanga-migrate-1` zakończył się kodem `0` (`Exited (0)`).
   * `openmanga-postgres-1`, `openmanga-redis-1`, `openmanga-api-1`, `openmanga-worker-1`, `openmanga-nginx-1` mają status `Up ... (healthy)`.
   * `openmanga-kokoro-1` **nie** jest uruchomiony.

---

#### Krok 5: Weryfikacja końcowa (End-to-End)

Wykonaj wszystkie poniższe testy w podanej kolejności:

1. **Tabela kontenerów**:
   ```powershell
   podman ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
   ```
2. **Gotowość HTTP na hoście**:
   ```powershell
   Invoke-RestMethod http://127.0.0.1:3480/readyz
   curl.exe -fsS -I http://127.0.0.1:3480/app/
   ```
   *Oczekiwane*: `/readyz` zwraca HTTP 200 (PostgreSQL + Redis OK); `/app/` zwraca HTTP 200.
3. **Łączność międzysieciowa z wnętrza `openmanga-worker-1` i `openmanga-api-1` do Chatterboxa po sieci `docker_default`**:
   ```powershell
   podman exec openmanga-api-1 bun -e "const r = await fetch('http://chatterbox-tts-api-cpu:4123/v1/voices'); console.log(r.status, await r.text())"
   podman exec openmanga-worker-1 bun -e "const r = await fetch('http://chatterbox-tts-api-cpu:4123/health'); console.log(r.status, await r.text())"
   ```
   *Oczekiwane*: HTTP `200` z obu kontenerów oraz widoczne `male_pl` i `female_pl`.
4. **Sprawdzenie kluczowych zmiennych wykonawczych w `openmanga-worker-1`** (bez wyświetlania sekretów):
   ```powershell
   podman exec openmanga-worker-1 bun -e "console.log({ TTS_ENABLED: process.env.TTS_ENABLED, TTS_WORKER_CONCURRENCY: process.env.TTS_WORKER_CONCURRENCY, COOKIE_SECURE: process.env.COOKIE_SECURE, NODE_ENV: process.env.NODE_ENV })"
   ```
   *Oczekiwane*: `TTS_ENABLED: "true"`, `TTS_WORKER_CONCURRENCY: "1"`. Jeśli `COOKIE_SECURE` to `"true"` przy lokalnym dostępie po `http://127.0.0.1:3480`, ostrzeż użytkownika, że logowanie w przeglądarce wymaga ustawienia `COOKIE_SECURE=false` w `.env` i restartu `api`.
5. **Test syntezy polskiego zdania (E2E z `openmanga-worker-1` do Chatterboxa)**:
   ```powershell
   podman exec openmanga-worker-1 bun -e "const r = await fetch('http://chatterbox-tts-api-cpu:4123/v1/audio/speech', { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify({ model: 'chatterbox', input: 'Ścieżka wśród grządek mięty prowadzi do starego dębu.', voice: 'male_pl', response_format: 'wav' }) }); const b = new Uint8Array(await r.arrayBuffer()); console.log('status:', r.status, 'bytes:', b.length, 'magic:', Buffer.from(b.slice(0,4)).toString('ascii'));"
   podman logs --tail 25 chatterbox-tts-api-cpu
   ```
   *Oczekiwane*: `status: 200`, `bytes > 20000`, `magic: RIFF`, a w logach `chatterbox-tts-api-cpu` widoczne `Language: pl`, `CFG Weight: 0.3` i brak błędów `HTTP 500`.
6. **Weryfikacja konta administratora w PostgreSQL** (dla świeżej bazy):
   ```powershell
   podman exec openmanga-postgres-1 psql -U openmanga -d openmanga -c "SELECT count(*) AS users_count FROM users;"
   ```
   *Jeśli `users_count` wynosi `0`, poinformuj użytkownika o konieczności utworzenia pierwszego administratora interaktywnie:*
   ```powershell
   podman compose exec api bun admin:create
   ```

---

### 5. Konfiguracja w interfejsie OpenManga (dla użytkownika po starcie)

Jeśli baza PostgreSQL była czysta (nowa VM), przekaż użytkownikowi krótką instrukcję konfiguracji w przeglądarce pod `http://127.0.0.1:3480/app/`:

1. Zaloguj się na konto administratora.
2. W ustawieniach konta (dostawcy modeli / klucze użytkownika) dodaj wpis typu **`openai_compatible`**:
   * Base URL: `http://chatterbox-tts-api-cpu:4123/v1`
   * Klucz: dowolny niepusty ciąg (np. `local-chatterbox`)
   * Model TTS: `chatterbox`
3. W projekcie na stronie **Narration** ustaw język narracji na **Polish (`pl`)** i wybierz głos `male_pl` lub `female_pl`.
4. Opcjonalnie: zaimportuj jeden z gotowych projektów z lokalnego katalogu `imports/` (`openmanga-samples-master.zip`) przez **Projects → Import project**.

---

### 6. Macierz diagnostyczna (najczęstsze problemy i naprawa)

| Objaw / błąd | Przyczyna | Sposób naprawy |
| --- | --- | --- |
| `network docker_default declared as external, but could not be found` | Próba startu OpenManga przed uruchomieniem Chatterboxa | Najpierw wykonaj Krok 2 (`chatterbox-tts-api/docker/docker-compose.cpu.yml up -d chatterbox-tts`), potem Krok 4. |
| `openmanga-migrate-1` kończy się kodem `1` | Niezgodność hasła `POSTGRES_PASSWORD` z istniejącym wolumenem `postgres-data` lub problem z połączeniem do DB | Sprawdź `podman logs openmanga-migrate-1`. Nie usuwaj `postgres-data` bez zgody użytkownika. |
| Kontener `chatterbox-tts-api-cpu` restartuje się z kodem `137` (OOMKilled) | Zbyt mało RAM w maszynie `podman-machine-default` (domyślnie `8 GiB`) lub uruchomiony równolegle `kokoro` | Zatrzymaj `openmanga-kokoro-1` (jeśli działa), zatrzymaj VM (`podman machine stop`), zwiększ pamięć (`podman machine set --memory 12288` lub `16384`), uruchom ponownie VM i stack. |
| `podman compose` wywołuje `podman-compose` zamiast `docker-compose` i gubi `override` lub `healthcheck` | Różnice między providerami Compose w Podmanie | Sprawdź `podman compose version`. W razie problemów ze skalowaniem/merge użyj jawnie `docker-compose` lub podaj oba pliki: `-f docker-compose.yml -f docker-compose.override.yml`. |
| Logowanie w `http://127.0.0.1:3480/app/` udaje się, ale od razu wylogowuje | `COOKIE_SECURE=true` w `.env` przy połączeniu po zwykłym HTTP | Poproś użytkownika o zmianę `COOKIE_SECURE=false` w `.env`, następnie odtwórz `api`: `podman compose up -d --no-deps api`. |
| `chatterbox-tts-api-cpu` odrzuca żądanie lub zwraca angielski akcent | Brak wgranych głosów w `chatterbox-voices` (świeży wolumen) lub brak domyślnego głosu PL | Wykonaj ponownie Krok 3 (wgraj `male_pl.wav` i `female_pl.wav` z `language=pl` oraz ustaw `/voices/default`). |
| `chatterbox-tts-api-cpu` zwraca `HTTP 500` przy jednoczesnych żądaniach | Zbyt wysoka współbieżność workera TTS | Upewnij się, że `docker-compose.override.yml` został wczytany i w `openmanga-worker-1` obowiązuje `TTS_WORKER_CONCURRENCY=1`. |
| Niezatwierdzone zmiany w `docker-compose.chatterbox.yml` | Równoległy, starszy wariant jednoplikowy | Nie modyfikuj ani nie resetuj `git` bez polecenia użytkownika — ten plik nie jest używany w ścieżce dwu-stackowej. |

---

### 7. Podsumowanie końcowe, które realizujący model powinien zwrócić użytkownikowi

Po wykonaniu planu zwróć zwięzły raport zawierający:
* finalny stan maszyny Podman (RAM, status),
* tabelę statusów wszystkich kontenerów (`chatterbox-tts-api-cpu`, `postgres`, `redis`, `migrate`, `api`, `worker`, `nginx` oraz potwierdzenie, że `kokoro` nie działa),
* wynik testów: `/health`, `/v1/voices`, `/readyz`, testu łączności z `worker` do `chatterbox-tts-api-cpu` oraz testu syntezy WAV dla `male_pl`,
* informację, czy baza miała istniejące dane / użytkownika admin, czy wymaga utworzenia konta (`bun admin:create`) i dodania dostawcy TTS w UI.

---

### 8. Log realizacji (2026-12-21)

#### 8.1. Stan zastany (odbiegający od sekcji 1)

| Element | Stan faktyczny przed realizacją |
| --- | --- |
| Maszyna Podman | `podman-machine-default` była już **`Currently running`** (nie `Stopped`), konfiguracja `11 vCPU / 8 GiB / 100 GiB` |
| Pamięć VM wg `podman info` | `MemTotal = 16 474 599 424 B` (≈ **15,35 GiB**) mimo `8GiB` w `podman machine list` |
| Host Windows | 31,4 GB RAM (15,6 GB wolne), 22 wątki logiczne |
| Obrazy | Istniały: `docker-chatterbox-tts:latest`, `openmanga-app:1`, `openmanga-nginx:1`, `openmanga-kokoro:1` (oraz warstwy `<none>` i obrazy Hatchet) |
| Wolumeny | Istniały m.in.: `openmanga_postgres-data`, `openmanga_assets-data`, `openmanga_redis-data`, `openmanga_tmp-data`, `openmanga_agent-login`, `openmanga_kokoro-cache`, `docker_chatterbox-models`, `docker_chatterbox-voices`, `docker_chatterbox-longtext-data` |
| Sieci | Istniała `docker_default` (oraz `openmanga_edge`, `openmanga_internal`, `hatchet_default`) |
| Kontenery | Wszystkie istniały jako `Exited`, w tym `chatterbox-tts-api-cpu`, `openmanga-postgres-1`, `openmanga-redis-1`, `openmanga-migrate-1`, `openmanga-api-1`, `openmanga-worker-1`, `openmanga-nginx-1`, `openmanga-kokoro-1` oraz kontenery Hatchet |
| Dostawca Compose | `podman compose` deleguje do `docker-compose` **v2.31.0** |
| `git status --short` | `M .gitignore`, `M docker-compose.chatterbox.yml`, `D tts_plan.md`, `?? plan_reperacja.md` |

#### 8.2. Wykonane kroki i odstępstwa

| Krok | Status | Wykonane działanie / odstępstwo |
| --- | --- | --- |
| **Krok 1** | ✅ | Zamiast podnoszenia RAM: na polecenie użytkownika (**„bez zwiększania maszyny VM podman”**) **pominięto** `podman machine set --memory`; nie restartowano VM. Zweryfikowano `podman info`, obrazy, kontenery, sieci i wolumeny. |
| **Krok 2** | ✅ | Pominięto `podman build` — obraz `docker-chatterbox-tts:latest` (utworzony `2026-12-20 22:07:33 UTC`) był nowszy od plików źródłowych (`Dockerfile.cpu`, `speech.py`, `cloud.ts`), więc uznano go za aktualny. Wykonano `podman compose -f docker-compose.cpu.yml up -d --no-build chatterbox-tts` z katalogu `chatterbox-tts-api/docker`. Kontener `chatterbox-tts-api-cpu` przeszedł w `healthy`; model załadowany (`model_loaded: true`, ~4,59 GB RAM). |
| **Krok 3** | ✅ | **Nie wgrywano** głosów — `male_pl` i `female_pl` (oba `language: "pl"`, `.wav`) już istniały w `chatterbox-voices`. Zmieniono domyślny głos z `female_pl` na `male_pl` przez `POST /voices/default`. |
| **Krok 4** | ✅ | `podman compose config --services` zwróciło: `postgres`, `migrate`, `redis`, `worker`, `api`, `nginx` (bez błędów, `.env` nieczytany). Pominięto `podman compose build` (obrazy nowsze od kodu; brak plików źródłowych zmodyfikowanych po `23:12`). Uruchomiono `podman compose up -d postgres redis migrate api worker nginx`. `openmanga-migrate-1` → `Exited (0)`, log: `migrations applied`, `bootstrap complete`. |
| **Krok 5** | ✅ | Wykonano wszystkie testy E2E; wyniki w 8.3 i 8.4. `openmanga-kokoro-1` pozostał zatrzymany. |

Zasady bezpieczeństwa z sekcji 3 zostały zachowane: nie odczytano ani nie zmodyfikowano `.env`, nie uruchomiono `kokoro`, nie użyto `down -v` / `volume prune`, nie cofnięto zmian w repozytorium.

#### 8.3. Stan końcowy kontenerów

| Kontener | Status końcowy | Uwagi |
| --- | --- | --- |
| `chatterbox-tts-api-cpu` | ✅ `Up (healthy)` | port `4123`, model załadowany (~4,59 GB RAM), domyślny głos `male_pl` |
| `openmanga-postgres-1` | ✅ `Up (healthy)` | PostgreSQL 17 |
| `openmanga-redis-1` | ✅ `Up (healthy)` | Redis 7 |
| `openmanga-migrate-1` | ✅ `Exited (0)` | jednorazowy bootstrap zakończony |
| `openmanga-api-1` | ✅ `Up (healthy)` | Hono API :3000 |
| `openmanga-worker-1` | ✅ `Up (healthy)` | `TTS_ENABLED=true`, `TTS_WORKER_CONCURRENCY=1` |
| `openmanga-nginx-1` | ✅ `Up (healthy)` | `127.0.0.1:3480→8080` |
| `openmanga-kokoro-1` | ✅ zatrzymany (`Exited (0)`) | nie uruchamiany |

Kontenery Hatchet (`hatchet-*`) pozostały w stanach sprzed realizacji (`Exited`) — poza zakresem planu.

#### 8.4. Wyniki weryfikacji końcowej

| Test | Wynik |
| --- | --- |
| `GET http://127.0.0.1:4123/health` | ✅ 200 — `status: healthy`, `model_loaded: true`, `device: cpu`, `default_cfg_weight: 0.3`, `default_temperature: 0.7`, `voice_sample_path: /voices/male_pl.wav` |
| Wersja i cache w kontenerze | ✅ `ver: 0.1.7`, `/cache/hf` → `['xet', '.agent_harnesses.json', 'hub']` |
| `GET http://127.0.0.1:4123/v1/voices` | ✅ 200 — `male_pl` (`male_pl.wav`, `language: "pl"`), `female_pl` (`female_pl.wav`, `language: "pl"`), `count: 2` |
| `GET http://127.0.0.1:4123/voices/default` | ✅ `default_voice: "male_pl"` |
| `GET http://127.0.0.1:3480/readyz` | ✅ 200 — `api`, `postgres` (2 ms), `redis` (2 ms) OK; `optional.kokoro` = `offline` |
| `GET http://127.0.0.1:3480/app/` | ✅ 200 |
| `api` → `http://chatterbox-tts-api-cpu:4123/v1/voices` | ✅ 200 — widoczne `male_pl` i `female_pl` |
| `worker` → `http://chatterbox-tts-api-cpu:4123/health` | ✅ 200 — `status: healthy`, `model_loaded: true` |
| Zmienne w `openmanga-worker-1` | `TTS_ENABLED: "true"`, `TTS_WORKER_CONCURRENCY: "1"`, `NODE_ENV: "production"`, ⚠️ `COOKIE_SECURE: "true"` |
| Synteza WAV (`male_pl`, zdanie PL) | ✅ `status: 200`, `bytes: 391760`, `magic: RIFF`; logi Chatterbox: `Language: pl`, `CFG Weight: 0.3`, `Temperature: 0.7`, `POST /v1/audio/speech` 200, brak HTTP 500 (wystąpiło ostrzeżenie o powtórzeniu tokenu i `forcing EOS`, ale synteza zakończona poprawnie) |
| `SELECT count(*) FROM users;` | ✅ `users_count = 1` — baza posiada istniejące konto; `bun admin:create` nie jest wymagane |

#### 8.5. Uwagi i zalecenia po realizacji

* ⚠️ **`COOKIE_SECURE=true`**: przy dostępie po `http://127.0.0.1:3480` sesja logowania może nie być utrzymywana. Zalecane: ustawić `COOKIE_SECURE=false` w `.env` i wykonać `podman compose up -d --no-deps api`. Wartość nie była zmieniana w ramach realizacji (zakaz dostępu do `.env`).
* Baza nie była czysta (`users_count = 1`) — konfigurację dostawcy TTS w UI (`openai_compatible`, Base URL `http://chatterbox-tts-api-cpu:4123/v1`, model `chatterbox`, język `pl`, głos `male_pl`/`female_pl`) należy zweryfikować w istniejącym koncie.
* Domyślny głos w bibliotece Chatterbox: `female_pl` → **`male_pl`**.
* Maszyna Podman nadal skonfigurowana na `8 GiB` RAM (decyzja użytkownika); `podman info` raportuje ≈15,35 GiB `MemTotal`, a Chatterbox zużywał ~4,59 GB.

---

### 📚 Źródła

* [docker-compose.yml](file:///C:/GitHub/Programs/OpenManga/docker-compose.yml)
* [docker-compose.override.yml](file:///C:/GitHub/Programs/OpenManga/docker-compose.override.yml)
* [docker-compose.chatterbox.yml](file:///C:/GitHub/Programs/OpenManga/docker-compose.chatterbox.yml)
* [chatterbox-tts-api/docker/docker-compose.cpu.yml](file:///C:/GitHub/Programs/OpenManga/chatterbox-tts-api/docker/docker-compose.cpu.yml)
* [chatterbox-tts-api/docker/Dockerfile.cpu](file:///C:/GitHub/Programs/OpenManga/chatterbox-tts-api/docker/Dockerfile.cpu)
* [chatterbox-tts-api/app/api/endpoints/voices.py](file:///C:/GitHub/Programs/OpenManga/chatterbox-tts-api/app/api/endpoints/voices.py)
* [chatterbox-tts-api/app/api/endpoints/speech.py](file:///C:/GitHub/Programs/OpenManga/chatterbox-tts-api/app/api/endpoints/speech.py)
* [docs_my/tts_plan.md](file:///C:/GitHub/Programs/OpenManga/docs_my/tts_plan.md)
* [docs/DEPLOYMENT.md](file:///C:/GitHub/Programs/OpenManga/docs/DEPLOYMENT.md)
* [.env.example](file:///C:/GitHub/Programs/OpenManga/.env.example)
