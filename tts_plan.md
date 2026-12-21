# Plan naprawy polskiego akcentu i jakości TTS (Chatterbox Multilingual + OpenManga)

Dokument zawiera kompletną analizę rozbieżności między działającą instalacją wzorcową (`chatterbox-tts-api/ChatterboxMultilingualTTS.md`) a obecnym kontenerem `chatterbox-tts-api-cpu` podpiętym do OpenMangi oraz szczegółowy plan wdrożenia (Część 1: `chatterbox-tts-api`, Część 2: OpenManga) przeznaczony do realizacji przez kolejnego agenta/model.

---

## 1. Kontekst i stan obecny (już wdrożone — nie cofać)

W bieżącym środowisku (Windows + Podman Compose) działają już następujące elementy integracji:

* Kontenery `openmanga-api-1` i `openmanga-worker-1` są podłączone do sieci `openmanga_internal` oraz zewnętrznej sieci `docker_default` (przez `docker-compose.override.yml`), gdzie nasłuchuje `chatterbox-tts-api-cpu:4123`.
* W `docker-compose.override.yml` ustawiono:
  * `AI_ALLOW_PRIVATE_BASE_URLS: "true"` (pozwala na `http://chatterbox-tts-api-cpu:4123/v1` bez tunelu HTTPS),
  * `TTS_ENABLED: "true"` (worker konsumuje kolejkę `tts`),
  * `TTS_WORKER_CONCURRENCY: "1"` (eliminuje równoległe wyścigi w PyTorch na CPU, które wcześniej dawały `HTTP 500: expected Tensor ... got NoneType`).
* Kontener `openmanga-kokoro-1` jest zatrzymany.
* W OpenMandze wprowadzono już obsługę OpenAI-compatible TTS:
  * `packages/audio/src/cloud.ts` — `OpenAITTSProvider` wykrywa odpowiedź WAV (`RIFF...WAVE`), normalizuje 32-bit IEEE float / `WAVE_FORMAT_EXTENSIBLE` / 24-bit PCM do standardowego `16-bit PCM WAV` oraz odkrywa głosy z `GET {baseUrl}/voices` (`female_pl`, `male_pl`).
  * `apps/web/src/features/narration/NarrationPage.tsx` — ładuje głosy z `/api/ai/voices` dla aktywnego dostawcy zewnętrznego do `Default voice` i linii narracji.
  * `apps/api/src/lib/ai.ts` i `apps/api/src/routes/audio.ts` — priorytet głosu segmentu (`voiceFor`) umożliwia mieszanie głosów (`female_pl` / `male_pl`) między liniami bez oznaczania audio jako `outdated`.

---

## 2. Wykonana analiza przyczyn słabego polskiego akcentu

Porównano specyfikację wzorcową (`chatterbox-tts-api/ChatterboxMultilingualTTS.md`) z działającym kontenerem `chatterbox-tts-api-cpu` (`docker.io/library/docker-chatterbox-tts:latest`), jego kodem w `chatterbox-tts-api/` oraz tabelą `audio_assets` w PostgreSQL OpenMangi.

### 2.1. Tabela rozbieżności

| Obszar | Instalacja wzorcowa (`ChatterboxMultilingualTTS.md`) | Obecny `chatterbox-tts-api-cpu` | Skutek dla polskiego akcentu i stabilności |
| --- | --- | --- | --- |
| **Pakiet `chatterbox-tts`** | Oficjalny pakiet PyPI: **`chatterbox-tts==0.1.7`** (`transformers 5.2.0`, `torch 2.6.0+cpu`, `torchaudio 2.6.0+cpu`) | Nieoficjalny, stary fork **`git+https://github.com/travisvn/chatterbox-multilingual.git@exp`** (**`0.1.4`**, `transformers 4.46.3`) w `chatterbox-tts-api/docker/Dockerfile.cpu:36`, `requirements.txt:3`, `pyproject.toml:11` | Starszy kod `0.1.4` z agresywnym `AlignmentStreamAnalyzer` i wyciekiem forward hooków w długich sesjach serwerowych. |
| **Wyznaczanie `language_id`** | Zawsze jawnie **`language_id="pl"`** (`D2V_LANG=pl`) | W `chatterbox-tts-api/app/api/endpoints/speech.py:62-89` (`resolve_voice_path_and_language`) każdy brak głosu, głos OpenAI (`alloy`…) lub nieznany głos (np. `af_heart`) zwraca domyślną próbkę z **twardo zakodowanym `language_id="en"`**! | Polski tekst generowany z tokenem `[en]` i polską próbką daje silny angielski akcent. (Dla jawnie podanego `male_pl`/`female_pl` zwracało `'pl'`, ale fallback zawsze psuł język.) |
| **Próbka głosu** | `voices/lektor_pl.wav`: **WAV PCM 16-bit (`pcm_s16le`), mono, `24 000 Hz`, `32,91 s`, `1 579 964 B`** (odszumiona filtrem `afftdn=nr=12:nf=-30`) | Domyślny głos w bibliotece to **`female_pl.mp3`**: **MP3, `48 000 Hz`, mono, `38,45 s`, `307 821 B`**; dopiero `male_pl.wav` (`1 579 964 B`, `24 000 Hz`, `pcm_s16le`, `32,91 s`) jest bajt-identyczną kopią `lektor_pl.wav` | 3 z 4 wygenerowanych nagrań poszły z MP3 48 kHz (`female_pl.mp3`), wymagającego dekodowania i resamplingu; jakość próbki referencyjnej bezpośrednio wpływa na akcent w klonowaniu zero-shot. |
| **Parametry generacji (`cfg_weight`, `temperature`)** | Konfigurowalne; sekcja 8 `ChatterboxMultilingualTTS.md` wprost zaleca **`cfg_weight=0.3` lub `0.0`** przy obcym akcencie oraz `exaggeration=0.3–0.5` | Sztywne domyślne w `docker-compose.cpu.yml:16-18` i `Dockerfile.cpu:49-51`: **`CFG_WEIGHT=0.5`**, `EXAGGERATION=0.5`, `TEMPERATURE=0.8`; OpenManga nie wysyła tych pól w `POST /v1/audio/speech` | `cfg_weight=0.5` w modelu wielojęzycznym często przenosi obcą/anglojęzyczną prozodię; obniżenie do `0.3` lub `0.0` oczyszcza wymowę `[pl]`. |
| **Cache wag Hugging Face (`HF_HOME`)** | `HF_HOME=/cache/hf`, wolumen na `/cache` (wagi ~3 GB trwałe) | W `Dockerfile.cpu` ustawiono jedynie `MODEL_CACHE_DIR=/cache` (nieużywane przez `ChatterboxMultilingualTTS.from_pretrained`); **brak `HF_HOME`**, więc `/cache` jest puste (`os.listdir('/cache') == []`), a wagi zapisują się w `/root/.cache/huggingface` wewnątrz warstwy kontenera | Po każdym odtworzeniu kontenera model (~3 GB) pobiera się od nowa. |
| **Cykl życia procesu i wątki CPU** | Krótkotrwały proces CLI (`podman compose run --rm`) + `D2V_THREADS=14` | Serwer działający stale (32 żądania bez restartu, RAM wzrósł `4819 → 5638 MB`), brak jawnego `TORCH_NUM_THREADS`; w logach wielokrotne `WARNING: ... Detected 2x repetition of token ... forcing EOS token` przy 18–24% samplingu | Wyciek hooków w `0.1.4` stopniowo degraduje kolejne wywołania i potrafi przedwcześnie ucinać polskie zdania. |
| **Język narracji w OpenMandze** | `pl` | Wszystkie 4 wiersze w tabeli `audio_assets` mają `language = 'en'`; `OpenAITTSProvider` (`packages/audio/src/cloud.ts:165-176`) nie wysyła pola `language` do `/audio/speech` | Nawet po zmianie języka narracji na `pl` w OpenMandze, serwer Chatterbox nie dostaje jawnego `language` z żądania i polega wyłącznie na metadanych głosu. |

### 2.2. Dowody zebrane z działającego środowiska

* `importlib.metadata` wewnątrz `chatterbox-tts-api-cpu`: `{'chatterbox-tts': '0.1.4', 'torch': '2.6.0+cpu', 'torchaudio': '2.6.0+cpu', 'transformers': '4.46.3'}`.
* `resolve_voice_path_and_language` w `chatterbox-tts-api-cpu`:
  * `'female_pl'` → `('/voices/female_pl.mp3', 'pl')`
  * `'male_pl'` → `('/voices/male_pl.wav', 'pl')`
  * `'af_heart'` → `('/voices/female_pl.mp3', 'en')` (błędny fallback na `'en'`)
* `ffprobe` w `chatterbox-tts-api-cpu`:
  * `/voices/female_pl.mp3`: `mp3`, `48000 Hz`, `mono`, `38.448 s`
  * `/voices/male_pl.wav`: `pcm_s16le`, `24000 Hz`, `mono`, `32.914 s` (identyczny z `voices/lektor_pl.wav` z `ChatterboxMultilingualTTS.md`)
* PostgreSQL (`audio_assets`): 4 nagrania (`3 × female_pl`, `1 × male_pl`), wszystkie z `language = 'en'`.

---

## 3. Architektura docelowa

```mermaid
flowchart LR
    OpenMangaUi["OpenManga UI (language=pl, voice=male_pl/female_pl)"] --> OpenMangaWorker["openmanga-worker-1 (TTS_WORKER_CONCURRENCY=1)"]
    OpenMangaWorker -- "POST /v1/audio/speech (voice, input, language=pl)" --> ChatterboxApi["chatterbox-tts-api-cpu (chatterbox-tts 0.1.7)"]
    ChatterboxApi --> VoiceLib["VoiceLibrary (WAV 24kHz PCM 16-bit, default lang=pl)"]
    VoiceLib --> ModelGen["ChatterboxMultilingualTTS.generate (language_id=pl, cfg_weight=0.3)"]
    CacheVol["chatterbox-models:/cache (HF_HOME=/cache/hf)"] --> ModelGen
    ModelGen -- "WAV 24kHz" --> OpenMangaWorker
```

---

## 4. Plan wdrożenia — Część 1: Poprawki w `chatterbox-tts-api`

### Krok 1.1. Przejście z forka `0.1.4` na oficjalny `chatterbox-tts==0.1.7` + trwały cache `HF_HOME` + wątki CPU

**Pliki do edycji:**
* `chatterbox-tts-api/docker/Dockerfile.cpu`
* `chatterbox-tts-api/requirements.txt`
* `chatterbox-tts-api/pyproject.toml`
* `chatterbox-tts-api/app/core/tts_model.py`
* `chatterbox-tts-api/app/config.py`
* `chatterbox-tts-api/docker/docker-compose.cpu.yml`

**Szczegóły zmian:**
1. W `chatterbox-tts-api/docker/Dockerfile.cpu`:
   * Ustawić `ENV PIP_EXTRA_INDEX_URL=https://download.pytorch.org/whl/cpu` (identycznie jak w `ChatterboxMultilingualTTS.md`, aby żaden późniejszy `pip install` nie nadpisał `torch` wersją CUDA).
   * Zachować instalację `torch==2.6.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cpu`.
   * Zastąpić linię 36 (`pip install --no-cache-dir git+https://github.com/travisvn/chatterbox-multilingual.git@exp`) instalacją oficjalnego pakietu:
     * `pip install --no-cache-dir "chatterbox-tts==0.1.7"`
     * **Uwaga kontrolna przy budowie:** sprawdzić, czy `chatterbox-tts==0.1.7` w `python:3.11-slim` instaluje się bez konfliktu z `pkuseg` (w `ChatterboxMultilingualTTS.md` na `python:3.11-slim-bookworm` zainstalował się bez błędu z `build-essential`). Jeśli `pkuseg` sprawi problem, doinstalować bez niego albo z `cython`/`numpy` przed `chatterbox-tts==0.1.7`, i dodać krok kontrolny builda (jak w `ChatterboxMultilingualTTS.md`):
       `RUN python -c "import torch, chatterbox; from chatterbox.mtl_tts import ChatterboxMultilingualTTS; print('torch', torch.__version__, 'cuda', torch.cuda.is_available())"`
   * Dodać `ENV HF_HOME=/cache/hf`, `ENV DEFAULT_LANGUAGE=pl`, `ENV TORCH_NUM_THREADS=0` (gdy `> 0`, wywoływane w `tts_model.py`).
   * Zmienić domyślne `ENV CFG_WEIGHT=0.3` i `ENV TEMPERATURE=0.7` (zachować `ENV EXAGGERATION=0.5`).
2. W `chatterbox-tts-api/requirements.txt` (linia 3) i `chatterbox-tts-api/pyproject.toml` (linia 11):
   * Zaktualizować zależność z `chatterbox-tts @ git+https://github.com/travisvn/chatterbox-multilingual.git@exp` na `chatterbox-tts==0.1.7` dla spójności.
3. W `chatterbox-tts-api/app/config.py`:
   * Dodać `DEFAULT_LANGUAGE = os.getenv('DEFAULT_LANGUAGE', 'pl').strip().lower()`
   * Dodać `TORCH_NUM_THREADS = int(os.getenv('TORCH_NUM_THREADS', 0))`
   * Zmienić domyślne fallbacki `CFG_WEIGHT` (`0.3`) i `TEMPERATURE` (`0.7`) lub sterować nimi przez `docker-compose.cpu.yml`.
4. W `chatterbox-tts-api/app/core/tts_model.py`:
   * Na początku `initialize_model()` (przed ładowaniem modelu), jeśli `Config.TORCH_NUM_THREADS > 0`, wywołać `torch.set_num_threads(Config.TORCH_NUM_THREADS)`.
   * Sprawdzić kompatybilność `chatterbox.mtl_tts.SUPPORTED_LANGUAGES` w `0.1.7` z `app/core/mtl.py` (upewnić się, że `"pl"` jest na liście i model poprawnie ładuje się na `device="cpu"`).

### Krok 1.2. Naprawa fallbacku `language_id`, wsparcie pola `language` w API i logowanie

**Pliki do edycji:**
* `chatterbox-tts-api/app/models/requests.py`
* `chatterbox-tts-api/app/api/endpoints/speech.py`
* (do sprawdzenia również wywołania `resolve_voice_path_and_language` w `chatterbox-tts-api/app/api/endpoints/long_text.py` lub `app/core/long_text_jobs.py`)

**Szczegóły zmian:**
1. W `chatterbox-tts-api/app/models/requests.py` (`TTSRequest`, po polu `speed`):
   * Dodać opcjonalne pola:
     * `language: Optional[str] = Field(None, description="Target language code (e.g. 'pl', 'en')")`
     * `language_id: Optional[str] = Field(None, description="Alias for language")`
   * Dodać walidację/normalizację (strip + lowercase; jeśli podano kod z regionem np. `pl-PL` lub `en-US`, sprowadzić do dwuliterowego prefiksu `v.split("-")[0].lower()`).
2. W `chatterbox-tts-api/app/api/endpoints/speech.py`:
   * W `resolve_voice_path_and_language(voice_name: Optional[str], requested_language: Optional[str] = None)` (linie 62–89):
     * Wyznaczyć pomocniczo język głosu domyślnego z biblioteki:
       * `default_voice = voice_lib.get_default_voice()`
       * `default_lang = (voice_lib.get_voice_language(default_voice) if default_voice else None) or Config.DEFAULT_LANGUAGE`
     * Zastąpić wszystkie trzy twarde zwroty `"en"` (linie 74, 84, 88) wartością `default_lang` (a w linii 90: `voice_language or default_lang`).
     * Jeśli przekazano `requested_language` i jest on obsługiwany (`requested_language in SUPPORTED_LANGUAGES`), nadpisać wynikowe `language_id = requested_language`.
   * W `text_to_speech(request: TTSRequest)` (linia 790) oraz analogicznie w `text_to_speech_stream`:
     * Przekazać `requested_lang = request.language_id or request.language` do `resolve_voice_path_and_language(request.voice, requested_lang)`.
   * W `generate_speech_internal()` (linie 162–168 i 220–225):
     * Dodać `"language_id": language_id` do słownika `parameters` przekazywanego do `start_tts_request(...)` (będzie widoczny w `GET /info` → `recent_requests`) oraz wypisać `print(f"  - Language: {language_id}")` obok `Exaggeration`, `CFG Weight`, `Temperature`.
3. **Kontrola wycieku hooków (`AlignmentStreamAnalyzer`):**
   * Po przejściu na `chatterbox-tts==0.1.7` sprawdzić inspekcją (`inspect.getsource`) kod `chatterbox.models.t3.inference.alignment_stream_analyzer` oraz `t3.inference` w zbudowanym obrazie.
   * Jeśli w `0.1.7` nadal występuje rejestrowanie forward hooków bez ich usuwania po `inference()` lub przedwczesne `Detected 2x repetition`, sprawdzić czy `model.t3` akumuluje `_forward_hooks` po 3 wywołaniach testowych — w razie potrzeby czyścić tymczasowe hooki po zakończeniu `model.generate(...)` w bloku `finally`.

### Krok 1.3. Konfiguracja `chatterbox-tts-api/docker/docker-compose.cpu.yml`

**Plik do edycji:** `chatterbox-tts-api/docker/docker-compose.cpu.yml`

* Zaktualizować sekcję `environment` usługi `chatterbox-tts`:
  * `EXAGGERATION=${EXAGGERATION:-0.5}`
  * `CFG_WEIGHT=${CFG_WEIGHT:-0.3}` (kluczowe obniżenie z `0.5` pod czystszy polski akcent; przygotowane pod szybki test A/B również z `0.0`)
  * `TEMPERATURE=${TEMPERATURE:-0.7}`
  * `DEFAULT_LANGUAGE=${DEFAULT_LANGUAGE:-pl}`
  * `HF_HOME=/cache/hf`
  * `TORCH_NUM_THREADS=${TORCH_NUM_THREADS:-14}`
  * `OMP_NUM_THREADS=${OMP_NUM_THREADS:-14}`
* **Nie zmieniać** nazwy kontenera (`chatterbox-tts-api-cpu`), portu (`4123`), nazwy sieci (`docker_default` — z której korzysta `openmanga` przez `docker-compose.override.yml`) ani wolumenów (`chatterbox-models`, `chatterbox-voices`, `chatterbox-longtext-data`).

### Krok 1.4. Przygotowanie próbki `female_pl` zgodnie z `ChatterboxMultilingualTTS.md` (sekcja 7.1)

* Plik `chatterbox-tts-api/voice-samples/male_pl.wav` jest już identyczny z wzorcowym `lektor_pl.wav` (`pcm_s16le`, `24000 Hz`, mono, `32.9 s`) — **nie wymaga konwersji**.
* Plik `chatterbox-tts-api/voice-samples/female_pl.mp3` (`mp3`, `48000 Hz`, `38.45 s`) przekonwertować (używając `ffmpeg` z kontenera) do czystego `WAV PCM 16-bit, mono, 24 kHz` z odszumieniem:
  ```bash
  ffmpeg -y -i female_pl.mp3 -acodec pcm_s16le -ac 1 -ar 24000 -af "afftdn=nr=12:nf=-30" female_pl.wav
  ```
* Po uruchomieniu zaktualizowanego `chatterbox-tts-api-cpu` zaktualizować głos `female_pl` w bibliotece głosów przez API (`DELETE /voices/female_pl` + `POST /voices` z `female_pl.wav` i `language=pl`) oraz zweryfikować `GET /v1/voices`, że oba głosy (`female_pl`, `male_pl`) mają `language: "pl"` i format `.wav` 24 kHz.

### Krok 1.5. Budowa i uruchomienie `chatterbox-tts-api-cpu`

* **Ważne z `ChatterboxMultilingualTTS.md` (sekcja 7.3):** na Windows przy długim `pip install` budować obraz przez **`podman build`** zamiast `podman compose build`:
  ```powershell
  podman build -t docker.io/library/docker-chatterbox-tts:latest -f chatterbox-tts-api/docker/Dockerfile.cpu chatterbox-tts-api
  ```
* Uruchomić zaktualizowany kontener w katalogu `chatterbox-tts-api/docker`:
  ```powershell
  podman compose -f docker-compose.cpu.yml up -d --no-build chatterbox-tts
  ```
* Upewnić się, że `chatterbox-tts-api-cpu` nadal działa w sieci `docker_default` i ma status `healthy` (pierwsze uruchomienie pobierze wagi ~3 GB do `/cache/hf` na wolumenie `chatterbox-models` — `start_period: 300s`).

---

## 5. Plan wdrożenia — Część 2: Uzupełnienie po stronie OpenMangi

### Krok 2.1. Przekazywanie `language` w `OpenAITTSProvider` dla `openai_compatible`

**Pliki do edycji:**
* `packages/audio/src/cloud.ts`
* `packages/audio/src/audio.test.ts`

**Szczegóły zmian:**
1. W `packages/audio/src/cloud.ts` w `OpenAITTSProvider.request(r: SynthesizeRequest)`:
   * Tylko gdy `this.provider === "openai_compatible"` i `r.language` jest niepuste, dołączyć do JSON body pole `language: r.language`:
     ```ts
     ...(this.provider === "openai_compatible" && r.language ? { language: r.language } : {}),
     ```
   * **Dlaczego tylko dla `openai_compatible`:** oficjalne API OpenAI (`/v1/audio/speech`) nie przyjmuje pola `language` w schemacie — nie wolno wysyłać go do `provider === "openai"`.
2. W `packages/audio/src/audio.test.ts`:
   * Rozszerzyć test `"OpenAI-compatible TTS accepts WAV responses directly..."` o przekazanie `language: "pl"` i asercję, że body zawiera `language: "pl"`.
   * Potwierdzić w teście `"OpenAI requests PCM..."`, że dla `provider === "openai"` pole `language` nie jest wysyłane.
3. Uruchomić testy jednostkowe w kontenerze:
   ```powershell
   podman run --rm -v "C:/GitHub/_Projects/.OpenManga/packages/audio/src:/app/packages/audio/src:ro" -w /app openmanga-app:1 bun test packages/audio/src/audio.test.ts
   ```

### Krok 2.2. Przebudowa i restart OpenMangi (`api`, `worker`)

1. Zbudować obraz `openmanga-app:1` (`podman compose build migrate`).
2. Odtworzyć wyłącznie `api` i `worker` bez uruchamiania `kokoro`:
   ```powershell
   podman compose up -d --no-deps api worker
   ```

### Krok 2.3. Ustawienie języka narracji w projekcie OpenMangi

* W UI OpenMangi (strona **Narration**) lub ustawieniach projektu zmienić **Narration language** na **`Polish (pl)`**, aby nowe segmenty zapisywały `language = 'pl'` i wysyłały `language: "pl"` do Chatterboxa.
* *(Uwaga: istniejące linie narracji napisane pod ścieżką `en` są powiązane z `narration_lines.language = 'en'`; jeśli użytkownik nie chce przepisywać ścieżki, dopóki `Default voice` w Chatterboxie ma `language: "pl"` i `resolve_voice_path_and_language` nie nadpisze `pl` przez `en` z projektu!)*
* **🚨 KRYTYCZNA UWAGA IMPLEMENTACYJNA dla Kroku 1.2 + 2.1:**
  * Ponieważ bieżący projekt w OpenMandze ma w bazie `language = 'en'` mimo polskiego tekstu narracji, jeśli OpenManga zacznie wysyłać `language: "en"` z `project.language`, a Chatterbox bezwarunkowo nadpisze nim `voice_language = "pl"`, **zepsujesz polski akcent dla istniejących projektów z `language = 'en'`!**
  * **Rozwiązanie bezpieczne:** w `resolve_voice_path_and_language()` w Chatterboxie stosować następujący priorytet:
    1. Jawny język z biblioteki wybranego głosu (`voice_language`, np. `"pl"` dla `male_pl`/`female_pl`) — **wygrywa**, jeśli głos ma przypisany język (chyba że jawnie podano `language_id`).
    2. Jeśli głos nie ma przypisanego języka / nastąpił fallback → użyć `requested_language` (o ile podane), a następnie `default_lang` (język głosu domyślnego z biblioteki) → `Config.DEFAULT_LANGUAGE` (`"pl"`).
  * Dzięki temu: istniejący projekt z `project.language = "en"` + głos `male_pl` (`language: "pl"`) **nadal dostanie `language_id="pl"`**, a nowy głos wielojęzyczny bez przypisanego języka skorzysta z `language` przekazanego przez OpenMangę.

---

## 6. Weryfikacja i test A/B akcentu po wdrożeniu

1. **Sprawdzenie wersji i cache w `chatterbox-tts-api-cpu`:**
   * `chatterbox-tts` = `0.1.7`, `torch` = `2.6.0+cpu`, `HF_HOME` = `/cache/hf`, pliki wag obecne w `/cache/hf`.
   * `GET /v1/voices` zwraca `male_pl` (`.wav`, `pl`) i `female_pl` (`.wav`, `pl`).
   * `resolve_voice_path_and_language("af_heart")` zwraca `language_id == "pl"` (koniec z fallbackiem na `"en"`).
2. **Sprawdzenie połączenia z `openmanga-api-1` i `openmanga-worker-1`:**
   * `podman ps` → `chatterbox-tts-api-cpu`, `openmanga-api-1`, `openmanga-worker-1`, `openmanga-nginx-1`, `openmanga-postgres-1`, `openmanga-redis-1` w stanie `healthy`; `openmanga-kokoro-1` zatrzymany.
   * `openmanga-worker-1`: `TTS_WORKER_CONCURRENCY="1"`, `TTS_ENABLED="true"`, `AI_ALLOW_PRIVATE_BASE_URLS="true"`.
3. **Test end-to-end syntezy polskiego zdania (w tym weryfikacja braku wycieku hooków):**
   * Wywołać 3 kolejne syntezy z `openmanga-api-1` przez `OpenAITTSProvider` na tym samym polskim zdaniu (np. `"Julian przychodzi tu gotów się obrazić; ścieżka wśród grządek mięty prowadzi do dębu."`):
     * sprawdzić w logach `chatterbox-tts-api-cpu`, że wypisuje `Language: pl`, `CFG Weight: 0.3`, brak `HTTP 500`, brak uciętego audio,
     * sprawdzić `parseWav()` → `24000 Hz, mono, 16-bit PCM`, `analyseWav()` → `clippedMs: 0`.
4. **Test A/B dla użytkownika (porównanie akcentu):**
   * Wygenerować 2 próbki tego samego polskiego zdania na `male_pl` (oraz `female_pl`):
     * wariant 1: `cfg_weight=0.3`, `exaggeration=0.5`, `temperature=0.7`
     * wariant 2: `cfg_weight=0.0`, `exaggeration=0.5`, `temperature=0.7`
   * Pozwolić użytkownikowi odsłuchać i wybrać lepszą wartość `CFG_WEIGHT` jako docelową w `docker-compose.cpu.yml`.

---

## 7. Ograniczenia i reguły bezpieczeństwa dla wdrażającego modelu

* **Nie odczytywać ani nie modyfikować plików `.env`** (ani w katalogu głównym OpenMangi, ani w `chatterbox-tts-api/.env`). Wszystkie nadpisania środowiska realizować przez `docker-compose.override.yml` (OpenManga) oraz `chatterbox-tts-api/docker/docker-compose.cpu.yml`.
* **Nie uruchamiać ponownie kontenera `openmanga-kokoro-1`** (używać `--no-deps api worker` przy restartach OpenMangi).
* **Nie psuć oficjalnego `OpenAITTSProvider` (`provider === "openai"`):** pole `language` wysyłać wyłącznie dla `provider === "openai_compatible"`.
* **Zachować normalizację 16-bit PCM WAV** w `packages/audio/src/cloud.ts` (Chatterbox zapisuje 32-bit WAV przez `torchaudio.save`, a `analyseWav` / `trimSilenceWav` / `concatWav` w OpenMandze wymagają 16-bit PCM WAV).

---

## 8. Źródła

* Specyfikacja wzorcowa: `chatterbox-tts-api/ChatterboxMultilingualTTS.md`
* Kod `chatterbox-tts-api`:
  * `chatterbox-tts-api/docker/Dockerfile.cpu`
  * `chatterbox-tts-api/docker/docker-compose.cpu.yml`
  * `chatterbox-tts-api/pyproject.toml`
  * `chatterbox-tts-api/requirements.txt`
  * `chatterbox-tts-api/app/config.py`
  * `chatterbox-tts-api/app/models/requests.py`
  * `chatterbox-tts-api/app/api/endpoints/speech.py`
  * `chatterbox-tts-api/app/core/tts_model.py`
  * `chatterbox-tts-api/app/core/voice_library.py`
  * `chatterbox-tts-api/app/core/mtl.py`
* Kod OpenMangi:
  * `docker-compose.override.yml`
  * `packages/audio/src/cloud.ts`
  * `packages/audio/src/index.ts`
  * `packages/audio/src/audio.test.ts`
  * `apps/web/src/features/narration/NarrationPage.tsx`
  * `apps/api/src/lib/ai.ts`
  * `apps/api/src/routes/audio.ts`
