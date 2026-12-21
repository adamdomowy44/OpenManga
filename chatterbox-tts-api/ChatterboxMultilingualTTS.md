# Specyfikacja TTS — Chatterbox Multilingual (wrapper `d2v/d2v_pl.py`)

Dokument opisuje **kompletną konfigurację** syntezatora mowy użytą w tym repozytorium, aby odtworzyć ją 1:1 na innym hoście (Linux/Podman/Docker lub bezpośrednio w Pythonie). Źródła: `d2v/d2v_pl.py`, `d2v/Containerfile` (identyczny z `d2v/Containerfile.txt` i `.bob/skills/marp-deck-to-video/assets/d2v/`), `compose.yaml`, `build_d2v.log`, `user_guide.md`.

## 1. Co jest użyte

| Element | Wartość | Źródło |
| --- | --- | --- |
| Silnik TTS | Chatterbox Multilingual (`ResembleAI`), klasa `ChatterboxMultilingualTTS` z `chatterbox.mtl_tts` | `d2v/d2v_pl.py:55-56` |
| Pakiet | `chatterbox-tts`; instalacja `pip install --upgrade "chatterbox-tts>=0.1.4"` | `d2v/Containerfile:24` |
| Wersja efektywna w obrazie `localhost/deck2video-pl:cpu` | **`chatterbox-tts 0.1.7`** (log: 0.1.6 zainstalowane z `requirements-chatterbox.txt`, potem zaktualizowane do 0.1.7) | `build_d2v.log:4200,4360-4362` |
| Język | `D2V_LANG=pl` → `language_id="pl"` | `d2v/Containerfile:37`, `d2v/d2v_pl.py:24,77` |
| Urządzenie | `D2V_DEVICE=cpu` (guard: `torch.load` → `map_location=cpu`) | `d2v/Containerfile:38`, `d2v/d2v_pl.py:44-51` |
| Tryb pracy wrappera | `D2V_PATCH=0` → **native** (deck2video ma własne flagi `--language` / `--device`) | `d2v/Containerfile:39`, `d2v/d2v_pl.py:95-98` |
| Wzorzec głosu (klonowanie) | `--voice /work/voices/lektor_pl.wav` | `compose.yaml:3`, `user_guide.md:51` |
| Parametry próbki `voices/lektor_pl.wav` | WAV PCM (fmt=1), mono, 24 000 Hz, 16 bit, 1 579 964 B, **~32,9 s** | nagłówek pliku |
| Pobieranie wag | `HF_HOME=/cache/hf`, wolumen `d2v-cache:/cache` (~3 GB, pobierany raz) | `d2v/Containerfile:36`, `compose.yaml:20-23` |
| Wątki CPU | `D2V_THREADS=14` w `compose.yaml` (opcjonalne) | `compose.yaml:19` |
| Python / baza | `python:3.11-slim-bookworm` | `d2v/Containerfile:2` |
| PyTorch | `torch 2.6.0+cpu`, `torchaudio 2.6.0+cpu` (indeks CPU; najpierw instalowane 2.15.0+cpu, nadpisane przez `requirements-chatterbox.txt` do 2.6.0+cpu) | `build_d2v.log:3772,4194-4200` |
| Biblioteki podniesione przy upgrade `0.1.4→0.1.7` | `transformers 5.2.0`, `huggingface-hub 1.33.0`, `gradio 6.8.0`, `gradio-client 2.2.0`, `tokenizers 0.22.2` | `build_d2v.log:4362` |
| deck2video | `git clone https://github.com/pjdoland/deck2video /opt/deck2video`, `ARG D2V_REF=main` (commit **nieprzypięty**) | `d2v/Containerfile:15-17` |
| Znak wodny | PerTh (niesłyszalny, `resemble-perth 1.0.1`) | `build_d2v.log:4200`, `user_guide.md:224` |

> ⚠️ **Uwaga o powtarzalności:** wersje nie są przypięte twardo — `Containerfile` wymaga jedynie `chatterbox-tts>=0.1.4`, a `build_d2v.log` potwierdza, że ostatni build zainstalował `0.1.7` wraz z `transformers 5.2.0` i `huggingface-hub 1.33.0`. Do ścisłej reprodukcji przypnij jawnie `chatterbox-tts==0.1.7 transformers==5.2.0 huggingface-hub==1.33.0 torch==2.6.0 torchaudio==2.6.0` i `--build-arg D2V_REF=<sha>` (SHA commita deck2video nie występuje w logu — `[NO DATA]`).

## 2. Architektura przepływu

```mermaid
flowchart LR
    Podman["podman compose run --rm d2v talia.md --voice /work/voices/lektor_pl.wav"] --> Wrapper["d2v_pl.py ENTRYPOINT"]
    Wrapper --> BuildArgv["build_argv: dopisuje --language pl --device cpu"]
    BuildArgv --> Torch["_torch_setup: D2V_THREADS, map_location cpu"]
    Torch --> Native["tryb native: deck2video laduje ChatterboxMultilingualTTS"]
    Torch --> Patch["tryb patch D2V_PATCH=1: MultilingualAdapter"]
    Patch --> MlTts["ChatterboxMultilingualTTS.from_pretrained(device=cpu, t3_model=D2V_T3_MODEL?)"]
    MlTts --> Gen["generate(text, language_id=pl, audio_prompt_path=lektor_pl.wav)"]
    Native --> Gen
    Gen --> PerTh["znak wodny PerTh"] --> Mp4["ffmpeg: slajdy PNG + audio do MP4"]
    Cache["HF_HOME=/cache/hf wolumen d2v-cache"] --> MlTts
```

## 3. Wrapper `d2v/d2v_pl.py` (pełna kopia)

Plik `d2v/d2v_pl.py` (SHA-256 `B208DEA6…F462E`) jest bajt-identyczny z kopią w `.bob/skills/marp-deck-to-video/assets/d2v/d2v_pl.py`; w obrazie trafia jako `/opt/d2v_pl.py`.

```python
#!/usr/bin/env python3
"""Uruchamia deck2video z polskim lektorem (Chatterbox Multilingual).

Tryb domyślny (native): deck2video ma własne flagi --language i --device, które ładują
ChatterboxMultilingualTTS. Wrapper dopisuje je z D2V_LANG / D2V_DEVICE, jeśli brak ich
w wywołaniu. Tryb patch (D2V_PATCH=1): dla starszych wersji deck2video bez --language —
podmienia ChatterboxTTS.from_pretrained na ChatterboxMultilingualTTS.

Zmienne środowiskowe:
  D2V_LANG      kod języka (pl); "en" lub pusty = bez dopisywania --language
  D2V_DEVICE    cpu | cuda | mps | auto (domyślnie cpu)
  D2V_PATCH     1 = wymuś tryb patch (stare deck2video)
  D2V_T3_MODEL  wariant modelu dla trybu patch, np. v3
  D2V_THREADS   liczba wątków torch na CPU
"""

from __future__ import annotations

import inspect
import os
import runpy
import sys

LANG = os.environ.get("D2V_LANG", "pl").strip()
DEVICE = os.environ.get("D2V_DEVICE", "cpu").strip()
PATCH = os.environ.get("D2V_PATCH", "0").strip() == "1"
SUBCOMMANDS = {"doctor"}


def _log(msg: str) -> None:
    print(f"[d2v_pl] {msg}", file=sys.stderr, flush=True)


def _has_flag(argv: list[str], flag: str) -> bool:
    return any(a == flag or a.startswith(flag + "=") for a in argv)


def _torch_setup() -> None:
    import torch

    threads = os.environ.get("D2V_THREADS")
    if threads:
        torch.set_num_threads(int(threads))
    if DEVICE == "cpu":  # wagi zapisane na CUDA → ładowanie na CPU
        orig_load = torch.load

        def _load(*args, **kwargs):
            kwargs.setdefault("map_location", torch.device("cpu"))
            return orig_load(*args, **kwargs)

        torch.load = _load


def _patch_multilingual() -> None:
    from chatterbox import tts as en_tts
    from chatterbox.mtl_tts import ChatterboxMultilingualTTS

    en_params = list(inspect.signature(en_tts.ChatterboxTTS.generate).parameters)[2:]  # bez self, text
    ml_from = inspect.signature(ChatterboxMultilingualTTS.from_pretrained).parameters

    class MultilingualAdapter:
        """Udaje ChatterboxTTS; deleguje wszystko do modelu wielojęzycznego."""

        def __init__(self, model):
            object.__setattr__(self, "_m", model)
            object.__setattr__(self, "_gen", inspect.signature(model.generate).parameters)

        def __getattr__(self, name):
            return getattr(self._m, name)

        def __setattr__(self, name, value):
            setattr(self._m, name, value)

        def generate(self, text, *args, **kwargs):
            kwargs.update(dict(zip(en_params, args)))  # argumenty pozycyjne → nazwane
            kwargs = {k: v for k, v in kwargs.items() if k in self._gen and k != "language_id"}
            return self._m.generate(text, language_id=LANG, **kwargs)

    def from_pretrained(cls, *args, **kwargs):
        kw = {"device": DEVICE or kwargs.get("device") or (args[0] if args else "cpu")}
        t3 = os.environ.get("D2V_T3_MODEL")
        if t3 and "t3_model" in ml_from:
            kw["t3_model"] = t3
        _log(f"tryb patch · Chatterbox Multilingual · language_id={LANG} · device={kw['device']}")
        return MultilingualAdapter(ChatterboxMultilingualTTS.from_pretrained(**kw))

    en_tts.ChatterboxTTS.from_pretrained = classmethod(from_pretrained)


def build_argv(argv: list[str]) -> list[str]:
    """Dopisuje --language/--device, chyba że to podkomenda, --help, tryb patch lub flagi już podane."""
    if not argv or argv[0] in SUBCOMMANDS or _has_flag(argv, "-h") or _has_flag(argv, "--help"):
        return argv
    extra: list[str] = []
    if not PATCH and LANG and LANG != "en" and not _has_flag(argv, "--language"):
        extra += ["--language", LANG]
    if DEVICE and not _has_flag(argv, "--device"):
        extra += ["--device", DEVICE]
    return [*extra, *argv]


def main() -> None:
    args = sys.argv[1:]
    if not args:
        _log("brak pliku wejściowego. Użycie: podman compose run --rm d2v <talia.md> --voice /work/voices/lektor_pl.wav")
        _log("nie uruchamiaj przez 'podman compose up' — deck2video to jednorazowe CLI")
        sys.exit(2)
    args = build_argv(args)
    if args and args[0] not in SUBCOMMANDS and not _has_flag(args, "--help") and not _has_flag(args, "-h"):
        _torch_setup()
        if PATCH and LANG and LANG != "en":
            _patch_multilingual()
        else:
            _log(f"tryb native · {' '.join(a for a in args if a.startswith('--language') or a.startswith('--device'))} · "
                 f"argumenty: {' '.join(args)}")
    sys.argv = ["deck2video", *args]
    runpy.run_module("deck2video", run_name="__main__", alter_sys=True)


if __name__ == "__main__":
    main()
```

### 3.1. Semantyka wrappera

| Aspekt | Zachowanie |
| --- | --- |
| `build_argv` | Dla zwykłego renderu dokleja z przodu `--language pl --device cpu` (jeśli flag jeszcze nie ma w wywołaniu). Pomija dla `doctor`, `-h`, `--help`, braku argumentów. W trybie patch nie dodaje `--language`. |
| `_torch_setup` | `torch.set_num_threads(D2V_THREADS)`; przy `DEVICE=cpu` podmienia `torch.load` tak, by domyślnie stosować `map_location=torch.device("cpu")` (wagi zapisane na CUDA ładują się na CPU). |
| Tryb native (`D2V_PATCH=0`) | Nic nie podmienia w Chatterboxie — deck2video dostaje `--language pl --device cpu` i sam ładuje `ChatterboxMultilingualTTS`. Log: `[d2v_pl] tryb native · --language pl --device cpu · argumenty: …`. |
| Tryb patch (`D2V_PATCH=1`) | Działa tylko gdy `D2V_LANG` niepuste i ≠ `en`. Podmienia `chatterbox.tts.ChatterboxTTS.from_pretrained` na konstruktor zwracający `MultilingualAdapter(ChatterboxMultilingualTTS.from_pretrained(device=…, t3_model=…))`. `MultilingualAdapter.generate` mapuje argumenty pozycyjne wg sygnatury `ChatterboxTTS.generate[2:]` na nazwane, odfiltrowuje klucze nieznane w `ChatterboxMultilingualTTS.generate`, wymusza `language_id=LANG`. Log: `[d2v_pl] tryb patch · Chatterbox Multilingual · language_id=pl · device=cpu`. |
| `D2V_T3_MODEL` | Tylko w trybie patch: przekazywane jako `t3_model` do `from_pretrained`, o ile parametr istnieje w sygnaturze zainstalowanej wersji (np. `v3`). Nieustawione = domyślny wariant biblioteki. |
| Brak argumentów | Komunikat na stderr i `exit 2` (nie `--help`). |
| Wejście | `sys.argv = ["deck2video", *args]`, uruchomienie `runpy.run_module("deck2video", run_name="__main__")`. |

## 4. Zmienne środowiskowe

| Zmienna | Domyślnie w obrazie | Rola |
| --- | --- | --- |
| `D2V_LANG` | `pl` | Kod języka (`language_id` / `--language`). Pusty lub `en` → bez `--language`. |
| `D2V_DEVICE` | `cpu` | `cpu` \| `cuda` \| `mps` \| `auto`; trafia do `--device` lub `from_pretrained(device=…)`. |
| `D2V_PATCH` | `0` | `1` wymusza tryb patch (stare deck2video bez `--language`). |
| `D2V_T3_MODEL` | *(unset)* | Wariant modelu T3 w trybie patch, np. `v3`. |
| `D2V_THREADS` | `14` w `compose.yaml` (nie w obrazie) | Liczba wątków torch na CPU. |
| `HF_HOME` | `/cache/hf` | Miejsce wag Chatterbox w kontenerze (wolumen `d2v-cache:/cache`). |
| `PYTHONPATH` | `/opt/deck2video` | Import `deck2video`. |
| `PIP_EXTRA_INDEX_URL` | `https://download.pytorch.org/whl/cpu` | Koło CPU PyTorch. |

## 5. Obraz `d2v/Containerfile` (pełna kopia)

```dockerfile
# deck2video + Chatterbox Multilingual (CPU) + marp-cli + ffmpeg
FROM docker.io/library/python:3.11-slim-bookworm

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ffmpeg git ca-certificates curl nodejs npm chromium \
      fonts-noto-core fonts-noto-mono fonts-noto-color-emoji \
 && rm -rf /var/lib/apt/lists/*

# marp-cli renderuje slajdy do PNG przez Chromium
ENV CHROME_PATH=/usr/bin/chromium
RUN npm install -g @marp-team/marp-cli && marp --version

# deck2video (przypnij commit, gdy wersja zadziała: --build-arg D2V_REF=<sha>)
ARG D2V_REF=main
RUN git clone https://github.com/pjdoland/deck2video /opt/deck2video \
 && git -C /opt/deck2video checkout "$D2V_REF"

# PyTorch w wersji CPU (bez kilku GB bibliotek CUDA); indeks CPU jako dodatkowy dla wszystkich instalacji
ENV PIP_EXTRA_INDEX_URL=https://download.pytorch.org/whl/cpu \
    PIP_NO_CACHE_DIR=1
RUN pip install torch torchaudio --index-url https://download.pytorch.org/whl/cpu \
 && pip install -r /opt/deck2video/requirements.txt -r /opt/deck2video/requirements-chatterbox.txt \
 && pip install --upgrade "chatterbox-tts>=0.1.4"

# Kontrola przy budowie: model wielojęzyczny i deck2video importują się, torch jest w wersji CPU
ENV PYTHONPATH=/opt/deck2video
RUN python -c "import torch, deck2video; from chatterbox.mtl_tts import ChatterboxMultilingualTTS; \
print('torch', torch.__version__, 'cuda', torch.cuda.is_available())"
# Kontrola trybu native: deck2video musi mieć --language (inaczej ustaw D2V_PATCH=1)
RUN python -m deck2video --help | grep -q -- "--language" \
 && echo "deck2video: --language OK"


COPY d2v_pl.py /opt/d2v_pl.py
ENV HF_HOME=/cache/hf \
    D2V_LANG=pl \
    D2V_DEVICE=cpu \
    D2V_PATCH=0
WORKDIR /work/deck
ENTRYPOINT ["python", "/opt/d2v_pl.py"]
# Bez CMD: start bez argumentów kończy się komunikatem wrappera (exit 2),
# a nie wydrukiem --help, który wyglądał jak udane uruchomienie.
CMD []
```

## 6. `compose.yaml` (repo) i wariant paczki

Repo (`compose.yaml`, `working_dir: /work/deck`):

```yaml
services:
  d2v:
    profiles: ["cli"]                 # `compose up` pomija usługę; `compose run d2v` działa
    image: localhost/deck2video-pl:cpu
    build:
      context: ./d2v
      dockerfile: Containerfile
    pull_policy: never
    working_dir: /work/deck            # tu leżą talie i .marprc.yml
    ipc: host                          # zalecane dla Chromium (marp-cli)
    environment:
      D2V_LANG: pl                     # wrapper dopisuje --language pl
      D2V_DEVICE: cpu                  # wrapper dopisuje --device cpu
      D2V_PATCH: "0"                   # 1 = stare deck2video bez --language
      D2V_THREADS: "14"
      HF_HOME: /cache/hf
    volumes:
      - ./:/work                       # deck/, voices/, out/
      - d2v-cache:/cache               # wagi Chatterbox (kilka GB) — pobierane raz

volumes:
  d2v-cache: {}
```

Paczka generowana przez `.bob/skills/marp-deck-to-video/scripts/make_pack.py` (szablon `COMPOSE`, `working_dir: /work`): te same zmienne (`D2V_LANG` = `--lang`, `D2V_DEVICE: cpu`, `D2V_PATCH: "0"`, `D2V_THREADS` = `--threads`, dom. 14, `HF_HOME: /cache/hf`), wolumeny `./:/work` i `d2v-cache:/cache` z `name: <wykryty wolumen *d2v-cache/dom. d2v-cache>`. Komenda renderu:

```powershell
podman compose run --rm d2v <slug>.md --voice /work/voices/<probka>.wav --output /work/out/<slug>.mp4 --temp-dir /work/tmp/<slug> --keep-temp
```

## 7. Odtworzenie na innym hoście (krok po kroku)

### 7.1. Wymagania

| Składnik | Wartość |
| --- | --- |
| Kontener runtime | Podman (maszyna WSL na Windows) lub Docker z compose |
| Miejsce na dysku | ≥ 30 GB (obraz ~3,5 GB + wagi ~3 GB + wideo i `tmp/`) |
| RAM/CPU maszyny WSL | `.wslconfig`: `memory=20GB`, `processors=16`, `swap=16GB`; potem `wsl --shutdown` i `podman machine start` |
| Python na hoście | 3.10+ (tylko `make_pack.py`, biblioteka standardowa) |
| Próbka głosu | WAV PCM, mono, 24 kHz, ~10–20 s; tu: `voices/lektor_pl.wav` (32,9 s, 16-bit) |
| ffmpeg / Git / Node | niepotrzebne na hoście — są w obrazie |

Wybór głosu / klonowanie: Chatterbox Multilingual klonuje głos z próbki podanej jako `--voice` (`audio_prompt_path`). Preparacja próbki (`user_guide.md:201`):

```powershell
ffmpeg -i polish.mp3 -acodec pcm_s16le -ac 1 -ar 24000 -af "afftdn=nr=12:nf=-30" lektor_pl.wav
# bez ffmpeg na hoście:
podman run --rm -v "${PWD}:/w" -w /w docker.io/linuxserver/ffmpeg -y -i probka.m4a -ac 1 -ar 24000 voices/lektor_pl.wav
```

### 7.2. Przygotowanie plików

```text
<projekt>/
├─ d2v/
│  ├─ Containerfile      # sekcja 5
│  └─ d2v_pl.py          # sekcja 3
├─ voices/
│  └─ lektor_pl.wav      # sekcja 7.1
├─ compose.yaml          # sekcja 6
└─ <talia>.md
```

### 7.3. Budowa obrazu

```powershell
podman build -t localhost/deck2video-pl:cpu d2v 2>&1 | Tee-Object build_d2v.log
```

- Używaj `podman build` (na Windows `podman compose build` traci połączenie przy długim `pip install`).
- Log musi zawierać: `torch 2.6.0+cpu cuda False` oraz `deck2video: --language OK` (kroki kontrolne z `Containerfile`). Ostatni build w repo zakończył się `Successfully tagged localhost/deck2video-pl:cpu`.
- Po pierwszym udanym buildzie przypnij commit: `podman build --build-arg D2V_REF=<sha> -t localhost/deck2video-pl:cpu d2v`.

### 7.4. Weryfikacja środowiska

```powershell
podman image exists localhost/deck2video-pl:cpu
podman run --rm localhost/deck2video-pl:cpu doctor
```

Oczekiwane (łagodne) ostrzeżenia przy pustym wolumenie: `slidev`, `gpu`, `chatterbox cache`. Test importu i wersji:

```powershell
podman run --rm localhost/deck2video-pl:cpu python -c "import torch, chatterbox, transformers; from chatterbox.mtl_tts import ChatterboxMultilingualTTS; print(torch.__version__, transformers.__version__)"
```

### 7.5. Render

W katalogu z `compose.yaml` i talią (nigdy `podman compose up` — usługa ma profil `cli` i jest jednorazowym CLI):

```powershell
podman compose run --rm d2v <talia>.md --voice /work/voices/lektor_pl.wav --output /work/out/<talia>.mp4 --temp-dir /work/tmp/<talia> --keep-temp
```

W logu szukaj `[d2v_pl] tryb native · --language pl --device cpu …`. Pierwszy render pobiera wagi do wolumenu `d2v-cache` (`HF_HOME=/cache/hf`). Na CPU RTF ~4 (czas ≈ 4 × długość audio; szacunek, nie pomiar) — uruchamiaj na noc, z zasilaczem.

Kluczowe flagi deck2video (`user_guide.md:163-182`):

| Flaga | Znaczenie |
| --- | --- |
| `input` (pozycyjny) | plik talii |
| `--language`, `--device` | dopisywane przez wrapper z `D2V_LANG`/`D2V_DEVICE` (`pl`, `cpu`) |
| `--voice` | próbka głosu, np. `/work/voices/lektor_pl.wav` |
| `--output`, `--temp-dir`, `--keep-temp` | wyjście MP4 i wznawianie |
| `--exaggeration` (0.0–2.0, dom. 0.5) | ekspresja głosu |
| `--cfg-weight` (0.0–1.0, dom. 0.5) | zgodność z próbką; obniż przy obcym akcencie |
| `--temperature` (0.0–2.0, dom. 0.8) | zmienność próbkowania |
| `--pronunciations` | JSON słowo → wymowa |
| `--reassemble` / `--redo-slides 2-5,8` | ponowny montaż / ponowne TTS wybranych slajdów |
| `--interactive`, `-i` | akceptacja audio każdego slajdu |
| `--hold-duration` (dom. 3 s), `--audio-padding`, `--max-slides` (dom. 500) | sterowanie czasem/limitami |

### 7.6. Wariant bez kontenera (czysty Python 3.11)

Obraz w istocie robi to (`build_d2v.log:3772,4200,4362`):

```bash
python -m venv .venv && . .venv/bin/activate
pip install torch==2.6.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cpu
git clone https://github.com/pjdoland/deck2video /opt/deck2video
pip install -r /opt/deck2video/requirements.txt -r /opt/deck2video/requirements-chatterbox.txt
pip install --upgrade "chatterbox-tts>=0.1.4"   # efektywnie 0.1.7 w build_d2v.log
export PYTHONPATH=/opt/deck2video HF_HOME=/cache/hf D2V_LANG=pl D2V_DEVICE=cpu D2V_PATCH=0 D2V_THREADS=14
cd /work/deck && python /opt/d2v_pl.py <talia>.md --voice /work/voices/lektor_pl.wav
```

## 8. Diagnostyka

| Objaw | Przyczyna / działanie |
| --- | --- |
| `ModuleNotFoundError: chatterbox.mtl_tts` | za stara wersja `chatterbox-tts` — przebuduj obraz (`>=0.1.4`, w buildzie 0.1.7) |
| brak linii `[d2v_pl] tryb …` | obraz bez wrappera — sprawdź `COPY d2v_pl.py /opt/d2v_pl.py` i `ENTRYPOINT` |
| `[d2v_pl] brak pliku wejściowego` (exit 2) | start bez argumentów — podaj talię |
| tylko `usage: deck2video …` | użyto `compose up`; stosuj `compose run --rm d2v <talia>.md …` |
| `no such service: d2v` | profil `cli`: `compose run d2v` lub `--profile cli` |
| `unexpected EOF` przy budowie | użyj `podman build` zamiast `podman compose build` |
| model pobiera się przy każdym renderze | paczka wskazuje inny wolumen niż `deck2video_pl_d2v-cache` — sprawdź `volumes` w `compose.yaml` |
| obcy akcent / inna osoba | czystsza, dłuższa próbka; `--cfg-weight 0.3` (lub `0`) |
| zbyt emocjonalnie / monotonnie | `--exaggeration 0.3`–`0.5` |
| wolno na CPU | `D2V_THREADS` = liczba rdzeni; więcej `processors` w `.wslconfig` |
| `Cannot connect to Podman` | `podman machine start` |
| `getpwnam(root) failed 5` | `wsl --shutdown` → `podman machine start`; sprawdź miejsce na C: |
| `UnicodeEncodeError` w konsoli | `$env:PYTHONUTF8 = 1` |

## 9. Ograniczenia i założenia

- Chatterbox na CPU jest wolny (RTF ~4) i znakuje audio niesłyszalnym znakiem wodnym PerTh; licencja modelu: MIT (`user_guide.md:268`).
- Odtworzenie w trybie patch wymaga sygnatury zgodnej z zainstalowaną wersją `chatterbox-tts`; adapter filtruje kwargs po `inspect.signature(model.generate)`, więc zmiana wersji biblioteki może zmienić zachowanie — po zmianie wersji wykonaj test importu z 7.4 i jeden render próbny.
- Wersje `chatterbox-tts`, `transformers`, `huggingface-hub`, `torch` oraz commit deck2video nie są w pełni przypięte w `Containerfile` (patrz uwaga w sekcji 1); wartości podane dla wersji efektywnej pochodzą z `build_d2v.log`.
- Nie uruchamiano builda ani renderu w ramach tworzenia tego dokumentu; opis odzwierciedla stan plików i logu w repozytorium.

## 10. Źródła

- `d2v/d2v_pl.py` — wrapper (sekcja 3)
- `d2v/Containerfile`, `d2v/Containerfile.txt` — obraz (sekcja 5)
- `compose.yaml` — usługa `d2v` repo (sekcja 6)
- `.bob/skills/marp-deck-to-video/scripts/make_pack.py` — szablon `COMPOSE` paczki (`linie 223-245`)
- `build_d2v.log` — wersje efektywne (`linie 3772, 4200, 4360-4362`) i kontrole builda
- `user_guide.md` — wymagania, próbka głosu, flagi, diagnostyka (`linie 42-83, 147-182, 198-204, 228-246, 266-272`)
- `voices/lektor_pl.wav` — parametry próbki głosu (nagłówek RIFF)
- Zewnętrzne: deck2video https://github.com/pjdoland/deck2video; Chatterbox Multilingual https://huggingface.co/spaces/ResembleAI/Chatterbox-Multilingual-TTS; API https://chatterboxtts.com/docs
