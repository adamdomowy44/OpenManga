# `tool_capabilities.md` — analiza i porównanie narzędzi w `anioly_srodowiska` względem OpenManga

---
data_analizy: "2026-12-17"
baseline: "OpenManga v0.23.0"
zakres: "8 katalogów w C:\\GitHub\\_space_OpenCode\\anioly_srodowiska"
metoda: "README + docs/ + kod źródłowy (listing plików, grep, odczyt plików); bez uruchamiania aplikacji"
zależności_zewnętrzne: "ścieżki względne wobec katalogu anioly_srodowiska/, np. `OpenManga/README.md`, `comicgen-main/PIPELINE.md`"
---

## 1. Executive summary

- **OpenManga jest wzorcem odniesienia i jedynym pełnym studiem end-to-end** w tym zestawieniu: story → analiza → cast/world → referencje → planowanie → panele → lettering → narracja TTS → eksporty (komiks, webtoon, PDF/print, wideo, Shorts, pakiety) + wieloużytkownikowość, MCP, koszty i bezpieczeństwo. Wszystkie pozostałe narzędzia są węższe i porównuję je względem jego capabilities (`CAP-OM-*`).
- **comicgen** to najbliższy filozoficznie „silnik komiksu stronowego”: lokalny ComfyUI (0 USD za API), Story Bible ze stanem, deterministyczny layout i lettering z kodu, vision QA, przyrostowe przebudowy po hashu. Brakuje mu wideo, TTS/audio, webtoonu, multi-usera i chmury dostawców obrazu.
- **AIComicBuilder** to najbliższy odpowiednik wideo-animowanego: skrypt → odcinki → postacie (4 widoki) → storyboard → klatki pierwsza/ostatnia → prompty wideo → klipy (Seedance/Kling/Veo) → montaż FFmpeg z napisami. Brak stron komiksu, letteringu, TTS, druku i eksportów książkowych.
- **vercel_studio** to lekki, wewnętrzny orkiestrator HITL dla książek ilustrowanych (`storybook_v01`, 45 stanów ASL, bramki, mock/live, HTML/EPUB/PDF). Nie jest komiksem; nie ma auth ani pełnego księgowania kosztów, a zależy od katalogów `../anioly_projekty` i `../anioly_data`, których nie ma w tym workspace.
- **AIMangaStudio** to lekka SPA przeglądarkowa (BYOK Google GenAI) do generowania stron mangi, layoutu, postaci, edycji i „Video Producer” z promptami do modeli wideo. README deklaruje więcej niż potwierdza kod (PDF, historia/versioning).
- **make-comics** to komercyjna w duchu, chmurowa aplikacja Next.js (Clerk, Neon, S3, Upstash, Together AI) generująca strony komiksu po promptcie z referencjami postaci i PDF. Brak pliku licencji.
- **ai-video-storyboard-generator** to lokalny kompilator storyboardów i promptów wideo (Seedance 2.0 / MiniMax H3 / LTX 2.5) dla 1–5 person; nie generuje obrazów ani wideo. Brak licencji open source (beta).
- **StoryWriter** to framework badawczy (AutoGen) do generowania długich opowieści tekstowych (outline → plan → writing). To nie jest aplikacja; zawiera zaszyty w kodzie sekret API do zewnętrznego endpointu.

---

## 2. Wzorzec odniesienia: OpenManga (`CAP-OM-*`)

OpenManga v0.23.0, Apache-2.0. Bazuję wyłącznie na `OpenManga/README.md`, `OpenManga/AGENTS.md`, `OpenManga/package.json` i `OpenManga/docs/*`.

| ID | Capability | Co obejmuje w OpenManga | Źródło |
|---|---|---|---|
| `CAP-OM-01` | Strukturalny stan historii | Story z rewizjami, analizy, cast, świat, rozdziały → sceny → strony → specyfikacje paneli; outline/screenplay/idea jako wejście | `OpenManga/README.md` L49–57 |
| `CAP-OM-02` | Kanoniczne referencje i wersjonowanie tożsamości | Postacie (`draft → approved → locked → superseded`), stroje, lokacje, rekwizyty, style; pełne referencje + małe pochodne do promptów; migracje paneli między wersjami | `OpenManga/README.md` L53–55, `OpenManga/AGENTS.md` |
| `CAP-OM-03` | Story Bible i continuity | Fakty z zakresami rozdziałów, reguły stałe, timeline stanu postaci; continuity check z werdyktami pass/warn/fail | `OpenManga/README.md` L56 |
| `CAP-OM-04` | Planowanie i edycja stron | Plan rozdziałów (sceny, beaty, strony, panele), deterministyczne layouty, edytor Konva (panele, dymki, SFX, kształty, maski, layout guide, focal point) | `OpenManga/README.md` L57–58 |
| `CAP-OM-05` | Generowanie obrazu i batch | BYOK multi-provider (OpenAI, Gemini, Meta, OpenRouter, custom), batch API −50%, wersjonowanie assetów, koszt/latencja, retry/cancel, inspector promptów | `OpenManga/README.md` L35–36, L74, L319–334, `OpenManga/AGENTS.md` |
| `CAP-OM-06` | Lettering i narracja | Wektorowe dymki/SFX/narracja; TTS Kokoro lokalnie lub chmura (OpenAI/Gemini/ElevenLabs); import nagrań przez Whisper; słownik wymowy, Narration QA, timing pass | `OpenManga/README.md` L61–62 |
| `CAP-OM-07` | Trzy formaty | Strony komiksu, film 16:9 (shot na stronę, Ken Burns), pionowy pasek webtoon ze szwami | `OpenManga/README.md` L50 |
| `CAP-OM-08` | Wideo i AI video | Narated MP4 (page cut / panel cut), Shorts, repurposing (trailer, teaser, karuzela IG, cytaty), klipy AI (still motion lub fal.ai/Veo/Kling/Runway/MiniMax/BytePlus), reklamy z briefu | `OpenManga/README.md` L63, L71 |
| `CAP-OM-09` | Eksporty zaawansowane | PNG/JPG, PDF (KDP, bleed, DPI, RTL, cover, preflight, soft proof CMYK), PSD/layered PNG+SVG, CBZ, EPUB, webtoon strip, ZIP, YouTube package, audio package, JSON projektu, agent handoff | `OpenManga/README.md` L63–64 |
| `CAP-OM-10` | Orkiestracja produkcji | Production run z wyceną, skip istniejących, budget cap, staleness, Update production, Health page, preset'y, channel profiles, story coverage, target runtime | `OpenManga/README.md` L44–48 |
| `CAP-OM-11` | Kolejka, koszty, dashboard | BullMQ + Redis + outbox transakcyjny, live queue SSE, cost dashboard, limity serwera/projektu, panel admina | `OpenManga/README.md` L59, L75, `OpenManga/AGENTS.md` |
| `CAP-OM-12` | Bezpieczeństwo i współpraca | Auth, członkowie projektów (editor/viewer), komentarze do paneli, linki czytelnika, szyfrowanie kluczy AES-GCM, brak telemetrii | `OpenManga/README.md` L65–69, `OpenManga/AGENTS.md` |
| `CAP-OM-13` | Automatyzacja i agenci | REST API, MCP (OAuth/PAT, scopes, approval mode), tryb paste bez kluczy, mock mode, eksperci, describe image | `OpenManga/README.md` L51, L70–73, `OpenManga/docs/MCP_TOOLS.md` |
| `CAP-OM-14` | Deployment i dane | Docker Compose (nginx jedyny publiczny entrypoint, `/app`, `/api`, `/cdn`, `/mcp`), obrazy GHCR, storage lokalny/S3, backup/restore, migracje Drizzle | `OpenManga/README.md` L132–196, L336–344, `OpenManga/AGENTS.md` |

---

## 3. Macierz capabilities (OpenManga = baseline)

Legenda: ✅ pełne wsparcie · 🟡 częściowe/ograniczone lub tylko deklarowane · ❌ brak w kodzie/dokumentacji · ➖ nie dotyczy.

### 3.1. Rdzeń kreatywny

| Capability (ref. OpenManga) | OpenManga | AIComicBuilder | AIMangaStudio | comicgen | make-comics | ai-video-storyboard | StoryWriter | vercel_studio |
|---|---|---|---|---|---|---|---|---|
| Strukturalny stan historii (`CAP-OM-01`) | ✅ | ✅ | ✅ | ✅ | 🟡 | ✅ | ✅ (proza) | ✅ |
| Kanoniczne referencje + wersje (`CAP-OM-02`) | ✅ | 🟡 (4 widoki, brak wersji) | 🟡 | ✅ | 🟡 (upload + poprzednia strona) | 🟡 (upload, bez analizy) | ❌ | 🟡 |
| Story Bible / continuity / QA (`CAP-OM-03`) | ✅ | 🟡 | 🟡 | ✅ | 🟡 | ✅ | 🟡 | ✅ |
| Planowanie, layout, edycja stron (`CAP-OM-04`) | ✅ | 🟡 (storyboard) | ✅ | ✅ (layout z kodu, tracker) | 🟡 | 🟡 (tekstowy) | ❌ | 🟡 |
| Generowanie obrazu multi-provider + wersje (`CAP-OM-05`) | ✅ | ✅ | 🟡 (Gemini) | 🟡 (tylko lokalny ComfyUI) | 🟡 (tylko Together) | ❌ | ❌ | 🟡 (Gemini/Fal) |
| Lettering wektorowy (`CAP-OM-06`) | ✅ | ❌ (napisy w wideo) | 🟡 (rysowany w stronie) | ✅ | ❌ | ➖ | ❌ | 🟡 (kompozycja książki) |
| Narracja / TTS / audio (`CAP-OM-06`) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Formaty: komiks + wideo + webtoon (`CAP-OM-07`) | ✅ | 🟡 (wideo) | 🟡 (strony + webtoon/video) | 🟡 (strony) | 🟡 (strony) | 🟡 (storyboard/prompt) | ❌ | 🟡 (książka) |
| Wideo, Shorts, klipy AI (`CAP-OM-08`) | ✅ | ✅ (klipy + montaż, bez TTS) | 🟡 (Veo/prompty) | ❌ | ❌ | 🟡 (tylko prompty + plan klipów) | ❌ | ❌ |
| Eksporty zaawansowane (`CAP-OM-09`) | ✅ | 🟡 (MP4 + ZIP) | 🟡 (PNG) | 🟡 (PNG + reader HTML) | 🟡 (PDF) | 🟡 (TXT/JSON/ZIP) | ❌ | 🟡 (HTML/EPUB/PDF) |

### 3.2. Platforma, koszty, bezpieczeństwo

| Capability (ref. OpenManga) | OpenManga | AIComicBuilder | AIMangaStudio | comicgen | make-comics | ai-video-storyboard | StoryWriter | vercel_studio |
|---|---|---|---|---|---|---|---|---|
| Orkiestracja produkcji, estymaty, staleness (`CAP-OM-10`) | ✅ | 🟡 | ❌ | ✅ (hash deps, resume) | ❌ | 🟡 (batch + repair) | ❌ | ✅ (45 stanów ASL, bramki) |
| Kolejka, koszty, budżet (`CAP-OM-11`) | ✅ | 🟡 (task queue) | ❌ | ✅ (0 USD lokalnie) | 🟡 (limity/kredyty) | 🟡 (diagnostyka tokenów) | ❌ | 🟡 (mock 0 USD; brak ledgera) |
| Auth, role, współpraca (`CAP-OM-12`) | ✅ | ❌ | ❌ | ❌ | 🟡 (Clerk, bez ról) | ❌ | ❌ | ❌ |
| Automatyzacja: API/MCP/CLI/paste (`CAP-OM-13`) | ✅ | 🟡 (API + paczki agentów) | ❌ | 🟡 (CLI + lokalne API) | ❌ | 🟡 (lokalne HTTP API) | ❌ | 🟡 (pluginy handlerów) |
| Deployment i pakowanie (`CAP-OM-14`) | ✅ | ✅ (Docker) | ✅ (Vercel/Netlify) | ✅ (Python + ComfyUI) | 🟡 (usługi zarządzane) | ✅ (stdlib Python) | ❌ | 🟡 (wymaga katalogów spoza workspace) |
| Licencja | Apache-2.0 | Apache-2.0 | MIT | MIT | ❌ brak pliku | ❌ brak wybranej | ❌ brak pliku | ❌ brak pliku |

> ℹ️ Wersje potwierdzone w plikach: OpenManga `0.23.0` (`OpenManga/package.json`), AIComicBuilder `0.2.3` w README vs `0.1.0` w `package.json`, ai-video-storyboard `v0.5.14-beta` w README.

---

## 4. Karty narzędzi — capabilities, pros & cons, odniesienie do OpenManga

### 4.1. OpenManga (baseline) 🎯

| Atrybut | Wartość |
|---|---|
| Typ | Self-hosted studio (Bun monorepo: API Hono, worker BullMQ, web React/Vite, mock-ai) |
| Stack | TypeScript, PostgreSQL + Drizzle, Redis, nginx, Kokoro TTS, Whisper, react-konva, Docker Compose |
| Licencja | Apache-2.0 (`OpenManga/README.md` L359–363) |
| Wejście → wyjście | Historia/pomysł → komiks, webtoon, narracja, wideo, PDF/print, pakiety |
| Dostawcy | BYOK: Meta, OpenAI, DeepSeek, Gemini, Anthropic, OpenRouter, ElevenLabs, OpenAI-compatible; Kokoro lokalnie |
| Źródła | `OpenManga/README.md`, `OpenManga/AGENTS.md`, `OpenManga/package.json`, `OpenManga/docs/*` |

**Capabilities (skrót):** wszystkie `CAP-OM-01` … `CAP-OM-14` (patrz §2). Dodatkowo: eksperci (chaty specjalistów), opis obrazu, provider batches −50%, YouTube stats, member roles, komentarze, reader links, mobile 390 px, `AI_MOCK_MODE`, tryb paste bez kluczy, MCP z approvals, dokumentacja MCP generowana z rejestru.

**Pros:** ✅
- Najszerszy zakres: jedyny w zestawieniu łączy komiks stronowy, webtoon, narrację TTS i wideo (w tym klipy AI, Shorts, reklamy).
- Dojrzała warstwa jakości: kanoniczne referencje, wersjonowanie, Story Bible, continuity check, walidacja Zod z jedną naprawą, deterministyczne eksporty.
- Produkcyjna orkiestracja i koszty: wycena przed runem, budget cap, half-price batch, staleness/Update production, Health.
- Bezpieczeństwo i współpraca: auth, członkowie, komentarze, linki czytelnika, szyfrowanie kluczy, brak telemetrii.
- Automatyzacja agentowa: MCP z OAuth/PAT, scopes i approval mode; champions „paste mode” bez kluczy.
- Duża powierzchnia testów i dokumentacji: 109 plików w `OpenManga/tests/`, 25 plików w `OpenManga/docs/`, wygenerowany katalog `docs/MCP_TOOLS.md`.

**Cons / ryzyka:** ⚠️
- Ciężki stack operacyjnie: Docker, Postgres, Redis, nginx, worker + TTS (~4–8 GB RAM wg README).
- Nie jest w pełni offline: tekst/obrazy wymagają kluczy dostawców (poza paste-mode i mock mode).
- Zakres funkcji rośnie szybko → duża powierzchnia utrzymania (970 plików w repo).
- Wiele modeli w README to nazwy z dokumentacji projektu; należy je traktować jako opis konfiguracji, nie gwarancję dostępności u dostawców.

**Odniesienie do OpenManga:** to jest baseline — pozostałe narzędzia oceniam jako podzbiory, produkty niszowe lub komplementarne elementy upstream/downstream.

---

### 4.2. AIComicBuilder 🤖🎬

| Atrybut | Wartość |
|---|---|
| Typ | Self-hosted web app (Next.js 16 App Router) |
| Stack | React 19, Tailwind 4, Zustand, next-intl, SQLite + Drizzle, FFmpeg (fluent-ffmpeg), pnpm, Node 18+ |
| Licencja | Apache-2.0 (`AIComicBuilder-main/LICENSE`) |
| Deployment | `pnpm dev`, Docker `twwch/aicomicbuilder:latest`, Compose; wolumeny `./data`, `./uploads` |
| Wejście → wyjście | TXT/DOCX/PDF lub pomysł → animowane wideo z klipów AI + napisy, MP4/ZIP |
| Źródła | `AIComicBuilder-main/README.md`, `AIComicBuilder-main/package.json`, `AIComicBuilder-main/src/lib/*` |

**Capabilities:**
- Import scenariusza TXT/DOCX/PDF, AI-owy podział na odcinki, ekstrakcja postaci (projekty wieloodcinkowe, role główne/secondary), generowanie scenariusza.
- Postacie: opisy wizualne, **czterowidoki** (przód/¾/bok/tył) jako referencje spójności.
- Inteligentny storyboard: kompozycja, światło, ruch kamery; trzy widoki współpracy (drawer edycji, panel inline, kanban); wersje storyboardu.
- Klatki: tryb **first/last frame** lub **scene reference frame**; generowanie promptów wideo i klipów (Seedance, Kling, Veo; w kodzie także DashScope/Wan/uCloud Seedance).
- Montaż: FFmpeg, burn-in napisów, proporcje 16:9 / 9:16 / 1:1 / adaptacyjne, style adaptacyjne (anime/realizm), i18n zh/en/ja/ko.
- Warstwa techniczna: task queue (`src/lib/task-queue`), pipeline'y (`character-extract`, `continuity-check`, `script-outline`, `shot-split`, `frame-generate`, `video-generate`, `video-assemble`, `video-quality-check`), paczki agentów dla Coze/Dify/Bailian.

**Pros:** ✅
- Najbardziej kompletny pipeline **animowanego wideo z klipów AI** w zestawieniu (od scenariusza do zmontowanego MP4).
- Wieloodcinkowość i wielowersyjność storyboardu; wybór modeli per projekt; działający Docker i i18n.
- Tryb first/last frame + referencje czterowidokowe to dojrzałe podejście do spójności w wideo.

**Cons:** ⚠️
- Brak stron komiksu, letteringu wektorowego, PDF/CBZ/EPUB/print — to narzędzie wideo, nie komiksowe.
- Brak TTS/narracji (pole `audio_url` w schemacie istnieje, brak providerów TTS); napisy tylko wypalane.
- Brak kosztowego dashboardu/budget capów i brak udokumentowanego auth/multi-user.
- Tylko chmurowe providery AI (brak trybu lokalnego), SQLite jako jedyna baza.
- Rozbieżność wersji README (`v0.2.3`) vs `package.json` (`0.1.0`); `task_plan.md` pokazuje niedokończone prace UI (m.in. „版本对比 defer”).

**Odniesienie do OpenManga:** pokrywa fragment `CAP-OM-08` (klipy AI + montaż) i część `CAP-OM-01/02`, ale bez `CAP-OM-06/07/09/10/11/12/13`. OpenManga przewyższa go w komiksie, letteringu, narracji, eksportach, kosztach, bezpieczeństwie i automatyzacji. Do inspiracji dla OM: tryb first/last frame, widok kanban/„auto continue” brakujących kroków, paczki workflow dla Coze/Dify.

---

### 4.3. AIMangaStudio 🌸

| Atrybut | Wartość |
|---|---|
| Typ | SPA (React + Vite + TypeScript) |
| Stack | React 19, `@google/genai` ^1.16, brak backendu; deploy Vercel/Netlify/Docker |
| Licencja | MIT (`aimangastudio-main/README.md`) |
| Wejście → wyjście | Pomysł/tekst → strony mangi PNG (README deklaruje też PDF), storyboard webtoon, ramki/prompty wideo |
| Źródła | `aimangastudio-main/README.md`, `README.en-US.md`, `package.json`, `services/geminiService.ts`, `services/videoGeminiService.ts`, `components/*` |

**Capabilities (potwierdzone w kodzie):**
- `generateWorldview`, `generateDetailedStorySuggestion`, `generateLayoutProposal`, `generateCharacterSheet`, `generateCharacterFromReference`, `editCharacterSheet`, `generateMangaPage`, `colorizeMangaPage`, `editMangaPage`, `analyzeAndSuggestCorrections` (`services/geminiService.ts`).
- Edytory: `PanelEditor`, `MaskingModal` (maskowanie), `PoseEditorModal` (pozy), `ComparisonViewer`, `CharacterUploader`, `MangaViewerModal` (pobieranie stron PNG), `VideoProducer`, `WorldviewModal`.
- Wideo: `webtoonStoryboardSchema`, rekomendacja modelu, generowanie klatek start/końcowych, prompty dla Seedance / Hailuo / Veo / Kling, `generateVeoVideo`.
- Klucz API Gemini wprowadzany w UI (`ApiKeyModal`, `hooks/useApiKey.ts`) i używany po stronie klienta.

**Pros:** ✅
- Bardzo lekki start: sama SPA, brak serwera/bazy, łatwy deploy statyczny.
- Szeroki wachlarz kreatywnych operacji na stronie mangi (layout, kolorowanie, edycja, maski, pozy, porównanie).
- Video Producer z promptami pod wiele modeli wideo + generowanie przez Veo.
- Licencja MIT.

**Cons:** ⚠️
- Tylko jeden dostawca AI (Google GenAI) i klucz API w przeglądarce → brak kontroli serwerowej, brak szyfrowania, brak kosztów/limitów.
- Brak backendu, kolejki, historii wersji po stronie serwera, auth i współpracy.
- README deklaruje eksport PDF i „creation history and versioning” — w kodzie widać pobieranie PNG (`MangaViewerModal.tsx`), brak biblioteki PDF w `package.json`; **deklaracja niepotwierdzona**.
- Brak TTS, wideo-montażu, eksportów print/CBZ/EPUB, testów w repo.

**Odniesienie do OpenManga:** pokrywa wycinek `CAP-OM-01/04/05` (strony + edycja + Gemini), ale bez wersjonowania kanonicznych referencji, Story Bible, narracji, orkiestracji i bezpieczeństwa. OpenManga ma odpowiedniki tych operacji w `CAP-OM-04/05/06`, z kontrolą kosztów i wieloużytkownikowością.

---

### 4.4. comicgen 🖥️🎨

| Atrybut | Wartość |
|---|---|
| Typ | Lokalne narzędzie CLI + tracker web (Python 3.12 + ComfyUI) |
| Stack | Python, ComfyUI (Qwen Image 2.1 Turbo, MOSS-Image, SAM 3.1, Qwen3-VL 8B, Qwen3.5-9B), opcjonalnie LM Studio/OpenRouter/OpenAI-compatible dla LLM |
| Licencja | MIT (`comicgen-main/LICENSE`) |
| Wymagania | KomfyUI na `127.0.0.1:8188`, ~32 GB modeli, testowane na RTX 3060 12 GB |
| Wejście → wyjście | Tekst (akapity) lub PDF z warstwą tekstową → strony komiksu PNG + offline reader HTML |
| Źródła | `comicgen-main/README.md`, `comicgen-main/PIPELINE.md`, `comicgen-main/comicgen/*` |

**Capabilities:**
- Potok 0–6: ingest → Writer (LLM: bible + script) → Assets (cast/versje/rekwizyty/lokacje + QA) → Editor (walidacja deterministyczna + LLM, audyt, blocking, flow graph) → Art Director (layout z kodu, prompt compiler, framing) → Production (render → QA vision/SAM → lettering → kompozycja strony) → Final review z budżetem akcji.
- **Story Bible** jako jedyne źródło prawdy: postacie, warianty, rekwizyty, lokacje, state timeline; warianty to edycje bazy (Qwen Image), nie nowe generacje.
- **Lettering z kodu**: dymki rysowane przez model są placeholderami → SAM znajduje → edycja usuwa → wektorowe dymki z dokładnym tekstem scenariusza i mówcą (Hungarian matching twarzy).
- **Vision QA**: liczenie osób przez SAM, „czy to ta sama postać?”, wykrywanie duplikatów i naprawa przez maskę; `--local-only` blokuje wyjście poza maszynę.
- **Przyrostowość**: content-hash artefaktów, „What a run will redo”, `--force <stage>`, `--fresh <stage>`; bramki: cast, script, final.
- UI tracker (port 8765): edycja scenariusza/biblii, sugestie fixów, podgląd flow, redo panelu; CLI: `check`, `new`, `run`, `status`, `approve`, `redo`, `reader`.
- Style: `teen_humour`, `silver_age`, `noir`, `modern_widescreen`, `romance_50s`; opcjonalny model edycji MiniMax-H3.

**Pros:** ✅
- **W pełni lokalny domyślnie** (0 kosztów API, `--local-only`), z realnym QA wizyjnym i twardymi regułami w kodzie.
- Determinizm tam, gdzie ma być: layout, walidacja stanu, lettering; LLM tylko proponuje treść.
- Najlepsza w zestawieniu (obok OpenManga) warstwa spójności postaci i przyrostowych przeliczeń.
- Bardzo bogata dokumentacja projektowa (`PIPELINE.md`, 363 linie) i CLI/UI do pracy ręcznej.

**Cons:** ⚠️
- Tylko komiks stronowy: brak wideo, TTS, webtoonu, PDF/CBZ/EPUB/print.
- Wysoki próg wejścia sprzętowego: ~32 GB modeli, RTX 3060 12 GB „tested”; zależność od ComfyUI i lokalnych LLM-ów.
- Brak multi-usera, auth, chmurowej kolejki; jednoosobowe narzędzie lokalne.
- Ograniczone providery obrazu (tylko lokalne modele ComfyUI); angielskojęzyczna dokumentacja i zakładany język wyjścia promptów.

**Odniesienie do OpenManga:** najbliższy „rodzinny” odpowiednik w jakości spójności i determinizmie (`CAP-OM-01/02/03/04/06`), ale zawężony do stron komiksu i lokalnego stacku. OpenManga góruje szerszym zakresem (`CAP-OM-05/07/08/09/10/11/12/13/14`), a comicgen ma przewagę w pełnej lokalności generowania obrazów oraz jawnie udokumentowanym QA wizyjnym z liczeniem osób i naprawą duplikatów.

---

### 4.5. make-comics ☁️

| Atrybut | Wartość |
|---|---|
| Typ | Chmurowa aplikacja web (Next.js 16) |
| Stack | React 19, Tailwind 4, Drizzle + Neon Postgres, Clerk, Together AI, AWS S3, Upstash Redis, jsPDF |
| Licencja | ❌ brak pliku LICENSE w repo |
| Wejście → wyjście | Prompt + styl + upload obrazów postaci → strony komiksu (PNG/S3) + PDF |
| Źródła | `make-comics-main/README.md`, `make-comics-main/AGENTS.md`, `package.json`, `app/api/generate-comic/route.ts`, `lib/constants.ts` |

**Capabilities:**
- Generowanie komiksu strona po stronie: Together AI (obraz `google/flash-image-2.5`, opcjonalnie `google/gemini-3-pro-image` po zmianie `NEW_MODEL`; tekst `Qwen3 80B`).
- Referencje: poprzednia strona dla spójności wizualnej + upload obrazów postaci.
- 4 style: American Modern, Manga, Noir, Vintage (`lib/constants.ts`).
- Edytor stron (`components/editor/comic-canvas.tsx`, `generate-page-modal.tsx`, `page-sidebar.tsx`), dodawanie/usuwanie stron, pobieranie PDF (`app/api/download-pdf`), statystyki, feedback.
- Konto i limity: Clerk, rate limiting (Upstash), darmowe kredyty, własny klucz API Together (`lib/api-key.ts`), walidacja wejścia Zod, upload do S3.

**Pros:** ✅
- Najbardziej „produktowy” UX wśród chmurowych: auth (Clerk), limity, kredyty, PDF, edytor stron.
- Niski próg uruchomienia i znany stack Next.js; własny klucz Together jako opcja.
- Natychmiastowy podgląd wygenerowanej strony i prosty model danych (Story/Page).

**Cons:** ⚠️
- Silny vendor lock-in: Neon, S3, Clerk, Upstash, Together — brak trybu lokalnego i brak wymienności dostawców.
- Płytka spójność: tylko poprzednia strona + upload postaci; brak Story Bible, kanonicznych wersji, walidacji, letteringu wektorowego, QA wizyjnego.
- Brak licencji w repo → domyślnie „all rights reserved”, ryzyko prawne przy ponownym użyciu.
- Generowanie synchroniczne per strona (request API), brak kolejki/orkiestracji produkcji, brak TTS i wideo.

**Odniesienie do OpenManga:** pokrywa minimalny `CAP-OM-01/05/09` (strona + PDF + Clerk), ale nie dorównuje w `CAP-OM-02/03/04/06/07/08/10/11/13`. Względem OpenMangi wyróżnia się prostotą SaaS-owego onboardingu (Clerk + kredyty + rate limit).

---

### 4.6. ai-video-storyboard-generator 🎞️📝

| Atrybut | Wartość |
|---|---|
| Typ | Lokalna aplikacja web (Python stdlib, `server.py`, UI w `web/`) |
| Stack | Python 3.12+, brak dodatkowych zależności; biblioteka SQLite; providery OpenAI/OpenAI-compatible/Claude/Ollama/LM Studio |
| Licencja | ❌ brak wybranej licencji (README L140–142: „No open-source license has been selected for this beta”) |
| Wersja | `v0.5.14-beta` |
| Wejście → wyjście | 1–5 person + sytuacja → edytowalny storyboard (3–60 shotów, 10–180 s) → prompty wideo TXT/JSON/ZIP dla Seedance 2.0 / MiniMax H3 / LTX 2.5 |
| Źródła | `ai-video-storyboard-generator-main/README.md`, `docs/ARCHITECTURE.md`, `storyboard/*`, `docs/IMPLEMENTATION_STATUS.md` |

**Capabilities:**
- Persony (cechy, styl mówienia, opcjonalnie płeć/wiek), relacje, miejsce, sytuacja, kierunek historii; generowanie 3–60 shotów; dla 13+: najpierw outline, potem batche do 6 shotów z kontekstem i **locked shots**.
- Edycja każdego shotu, blokada shotów przy regeneracji, liczniki Requested/Generated, akceptacja draftu, wersjonowanie draftów w sesji, biblioteka storyboardów SQLite (search, trash/restore).
- Dialogi: przypisanie mówców, opcjonalna korekta japońskiego (dodatkowy płatny pass), zachowanie oryginalnego dialogu w konwersji.
- Konwersja: profile Seedance 2.0 / MiniMax H3 / LTX 2.5, planowanie klipów 4–15 s, automatyczne/dopasowane/ręczne długości, speech floors, handoff między klipami, reference mode (do 9 obrazów: Character/Background/Prop/Other, role i kolejność, max 5 MB), LTX starting-frame.
- Eksport TXT/JSON/ZIP; diagnostyka ostatnich 200 requestów (bez kluczy i ciał); i18n EN/KO/JA.

**Pros:** ✅
- Zero zależności Pythona, prosty start (`start.bat` / `python server.py`), loopback-only.
- Bardzo dojrzała warstwa prompt-compiler: profile konkretnych modeli wideo, planowanie klipów, kotwice stanu, referencje z rolami.
- Tryb lokalny z Ollama/LM Studio (prywatność) i chmurowe providery do wyboru.
- Solidna dokumentacja i testy (offline unit, browser smoke; 55 testów wg statusu).

**Cons:** ⚠️
- **Nie generuje obrazów ani wideo** — wyłącznie storyboard tekstowy i prompty; brak podglądu wizualnego.
- Brak licencji open source (beta); API keys zapisywane **bez szyfrowania** w `.local-secrets/ui-settings.json`; brak auth (loopback only).
- Brak TTS, montażu, biblioteki assetów wizualnych, multi-usera; zależność od zewnętrznych generatorów wideo.
- Jakość produkcyjna niezweryfikowana na płatnych wywołaniach (README L134).

**Odniesienie do OpenManga:** to narzędzie **pre-produkcyjne/komplementarne** względem OpenMangi, nie konkurencyjne: dostarcza wejściowe storyboardy i prompty pod zewnętrzne modele wideo (`CAP-OM-08` obszar wideo), ale nie pokrywa `CAP-OM-02/03/04/05/06/07/09/10/11/12/13/14`. OpenManga ma własny `VIDEO_EXPORT_REFERENCE`/`VIDEO_PROVIDERS`, ale może czerpać z niego wzorce planowania klipów (np. podział 4–15 s, ręczne korekty długości, role referencji).

---

### 4.7. StoryWriter 📚

| Atrybut | Wartość |
|---|---|
| Typ | Framework badawczy (skrypty Python + AutoGen), nie aplikacja |
| Stack | Python, `autogen`, OpenAI-compatible endpoint; skrypty `agent_try.py`, `load_premise.py`, `run.py`, `num.py`, `pro.py`, `auto_restart.sh` |
| Licencja | ❌ brak pliku LICENSE |
| Wejście → wyjście | Premisa → długie opowiadanie (średnio ~8000 słów w datasecie ~5000 historii) |
| Źródła | `StoryWriter-main/README.md`, `StoryWriter-main/agent_try.py`, `run.py`, `load_premise.py` |

**Capabilities (wg README):**
- Trzy role agentów: **Outline Agent** (outline bogaty w zdarzenia, postaci, relacje), **Planning Agent** (rozbicie na plany rozdziałowe), **Writing Agent** (dynamiczna kompresja historii i pisanie spójnego tekstu).
- Dataset LongStory (~5000 historii, ~8000 słów) i integracja z LongWriter do trenowania.
- W kodzie: `agent_try.py` (AutoGen + kompresja wiadomości LLMLingua), `run.py` (127 równoległych procesów `load_premise.py`), `pro.py` (statystyki długości), `num.py`, `auto_restart.sh`.

**Pros:** ✅
- Sprawdzony koncepcyjnie schemat wieloagentowy dla długiej narracji (outline → plan → pisanie z kompresją historii).
- Może dostarczać tekst źródłowy (story) dla OpenMangi lub innych narzędzi wizualnych; jasny podział ról agentów.
- Brak zależności od UI — łatwy do adaptacji w pipeline tekstowym.

**Cons:** ⚠️
- To nie jest produkt: brak UI, API, formatów wizualnych, komiksu, TTS, testów, licencji.
- **Poważne ryzyko bezpieczeństwa**: w `agent_try.py` znajduje się zaszyty na stałe klucz API i zewnętrzny endpoint (nie powtarzam wartości); przed jakimkolwiek użyciem należy go unieważnić i usunąć z historii repo.
- Skrypty uruchamiają masowo 127 procesów równoległych (koszt/limity), brak kontroli kosztów i odporności.
- Brak wersjonowania i dokumentacji wdrożeniowej.

**Odniesienie do OpenManga:** komplementarny upstream dla `CAP-OM-01` (generowanie lub wzbogacanie historii przed analizą w OpenMandze); nie pokrywa żadnego z pozostałych `CAP-OM-*`. OpenManga ma już własne `run_story_rewrite` i ekspertów od narracji, więc StoryWriter to raczej inspiracja dla wieloagentowego planowania długich tekstów.

---

### 4.8. vercel_studio 🧭📖

| Atrybut | Wartość |
|---|---|
| Typ | Wewnętrzna aplikacja monolityczna FastAPI + Jinja2 + SQLite WAL (jeden kontener Compose) |
| Stack | Python (FastAPI, uvicorn), SQLite WAL (`SqliteProjectStore`), OpenRouter (LLM), Gemini/Fal (obrazy + VLM QA), reużycie pakietu `wizard` (kontrakt 3.0) |
| Licencja | ❌ brak pliku LICENSE (projekt wewnętrzny) |
| Zakres | Przepływ `storybook_v01.workflow.asl.json`: 45 stanów ASL 1.0, 5 bramek, 9 faz; szablon `picturebook_v01` |
| Wejście → wyjście | Istniejące projekty w `anioly_data/projects` → książka ilustrowana: HTML/EPUB/PDF |
| Źródła | `vercel_studio/README.md`, `vercel_studio/user_guide.md`, `vercel_studio/studio/app.py`, `vercel_studio/mapping/asl_services.yaml`, `vercel_studio/studio/engine.py` |

**Capabilities:**
- Portfel książek, widok projektu z fazami/statusami/blokadami/walidacją, uruchamianie faz w tle (mock 0 USD lub live), auto-odświeżanie.
- Tryb **mock** na deterministycznych fiksturach (pełny przebieg z bramkami i eksportem HTML/EPUB) oraz **live**: OpenRouter + prompty z `catalog/prompts/*.md`, `run_vision_loop` (Gemini/Fal + VLM Vision QA, maks. 3 próby), kompilacja HTML/EPUB/PDF.
- Bramki HITL: `gate_1_plan`, `gate_2_text`, `gate_3a_refs`, `gate_3b_art` (per element), retusz; blokady `plan_locked`/`text_locked`/`refs_locked`; akcje `approve`/`revise`/`reject`/`retouch`.
- Ekran Review: edycja Markdown z blokadą, podgląd `source_quote`, miniatury, linki do eksportów.
- Konfigurowalność bez zmian kodu: szablony (`template.json`, `phases.yaml`, `brief.schema.json`), workflow ASL, mapowanie `vercel_studio/mapping/<workflow>.yaml`, handlery wbudowane + pluginy `studio/plugins/*.py` (`HANDLERS`).
- W katalogu `vercel_studio/tersa/` znajduje się kopia **Vercel Labs Tersa** (Next.js 15, ReactFlow, Vercel AI SDK Gateway, 25+ providerów) — osobny, generyczny wizualny playground AI, niepowiązany z przepływem `storybook_v01`.

**Pros:** ✅
- Najbardziej dopracowana warstwa **HITL/orchestracji** po OpenMandze: jawne stany ASL, bramki per element, mock/live, blokady i Review.
- Bardzo lekki runtime (jeden kontener, SQLite WAL, bez Postgresa/Redisa) i dobrze opisany kontrakt pluginów.
- Rozszerzalny szablonowo; mock pozwala przejść cały proces za 0 USD; Vision QA z retry.
- Bezpośrednio dopasowany do domeny „Anioły” (książki ilustrowane, `picturebook_v01`).

**Cons:** ⚠️
- **Zależność od katalogów spoza workspace**: montuje `../anioly_projekty/wizard/wizard`, `../anioly_projekty/catalog`, `../anioly_data` — ich brak w `anioly_srodowiska` uniemożliwia uruchomienie standalone bez dodatkowego repo/danych.
- Brak ekranu tworzenia projektu, brak auth (tylko `127.0.0.1`), koszt tokenów LLM nie jest księgowany (`cost.usd = 0.0`), retusz bez pełnej walidacji kompletu (README L72–76).
- Brak kolejki trwałych zadań (wątki w procesie), brak testów E2E w kontenerze (user_guide L133–139).
- Nie robi komiksu, letteringu, TTS, wideo, druku ani multi-usera; to książka ilustrowana.

**Odniesienie do OpenManga:** najlepszy wzorzec do porównania z `CAP-OM-10` (orkiestracja, bramki, mock/live), częściowo `CAP-OM-01/03/05/09` w domenie książki. OpenManga przewyższa go w komiksie/wideo/narracji/wieloużytkownikowości/kosztach/automatyzacji; vercel_studio wygrywa prostotą runtime’u i jawną maszyną stanów HITL z mockiem.

---

## 5. Porównanie przekrojowe

```mermaid
flowchart LR
  Story["Historia / scenariusz"] --> SW["StoryWriter: tekst"]
  Story --> SB["ai-video-storyboard: storyboard i prompty wideo"]
  Story --> CB["AIComicBuilder: klipy wideo AI i montaz"]
  Story --> CG["comicgen: komiks stronowy lokalnie"]
  Story --> MA["make-comics: komiks w chmurze"]
  Story --> AM["AIMangaStudio: strony mangi w SPA"]
  Story --> VS["vercel_studio: ksiazka ilustrowana HITL"]
  Story --> OM["OpenManga: komiks, webtoon, narracja i wideo"]
```

### 5.1. Zakres domenowy (gdzie który wygrywa)
- **Pełne studio**: tylko OpenManga (`CAP-OM-01…14`).
- **Komiks stronowy z kontrolą jakości**: comicgen (lokalnie, deterministycznie) i OpenManga (chmurowo, z edytorem i drukiem).
- **Animowane wideo z klipów AI**: AIComicBuilder; OpenManga ma wideo narracyjne + klipy AI, ale z innym naciskiem (TTS, timing, Shorts).
- **Książka ilustrowana z bramkami HITL**: vercel_studio; OpenManga nie pozycjonuje się jako narzędzie do picture booków (ma PDF/EPUB komiksu, ale inny pipeline).
- **Pre-produkcja wideo**: ai-video-storyboard-generator (prompty pod konkretne modele); komplementarne do OpenMangi.
- **Długa narracja tekstowa**: StoryWriter (badawczo) — źródło dla OpenMangi, nie produkt.
- **Lekkie demo/SaaS**: make-comics i AIMangaStudio — najniższy próg wejścia, najmniejsza głębia.

### 5.2. Spójność postaci i ciągłość
1. **OpenManga** — kanoniczne referencje + wersje + Story Bible + continuity check + edytor z maskami i layout guide.
2. **comicgen** — Story Bible/state timeline, edycje wariantów z bazy, QA wizyjne (SAM/Qwen3-VL), audyt scenariusza i blocking.
3. **vercel_studio** — `story_bible`, `continuity_check`, walidacja `source_quote`, VLM Vision QA (maks. 3 próby).
4. **AIComicBuilder** — 4-widoki postaci + first/last frame + `continuity-check.ts`; brak kanonicznych wersji.
5. **ai-video-storyboard-generator** — stany ciągłości per shot i locki, ale na poziomie tekstu/promptu, nie obrazu.
6. **AIMangaStudio / make-comics** — referencje/uplody i korekty po wygenerowaniu, bez centralnego modelu ciągłości.
7. **StoryWriter** — spójność narracyjna tekstu (plan + kompresja historii), zero warstwy wizualnej.

### 5.3. Koszt i lokalność
- **0 USD / offline**: comicgen (domyślnie ComfyUI + lokalny LLM, `--local-only`), ai-video-storyboard z Ollama/LM Studio, vercel_studio w mock mode.
- **Kontrola kosztów**: OpenManga (dashboard, budget cap, wycena, batch −50%, limity serwera) > make-comics (kredyty + rate limit) > comicgen (0 USD lokalnie) > ai-video-storyboard (diagnostyka tokenów) > vercel_studio (mock, ale brak ledgera) > pozostali (brak).
- **Chmurowe uzależnienie**: AIMangaStudio (Gemini), make-comics (Together/Neon/S3/Clerk/Upstash), AIComicBuilder (OpenAI/Gemini/Kling/Seedance/Veo), StoryWriter (OpenAI-compatible).

### 5.4. Bezpieczeństwo i współpraca
- **OpenManga**: jedyny z auth, członkami/rolami, komentarzami, reader links, szyfrowaniem kluczy, MCP scopes/approvals.
- **make-comics**: Clerk (konta), ale bez ról/współpracy i bez licencji.
- **AIMangaStudio**: klucz Gemini w przeglądarce (ryzyko wycieku).
- **ai-video-storyboard**: klucze jawnie w `.local-secrets`, loopback-only, brak auth.
- **StoryWriter**: zaszyty sekret w kodzie (ryzyko krytyczne).
- **comicgen / vercel_studio**: single-user, loopback, brak auth.

### 5.5. Dojrzałość inżynierska (sygnały)
| Narzędzie | Testy w repo | Docs | Licencja | Kontener |
|---|---|---|---|---|
| OpenManga | 109 plików w `tests/` (unit/integration/e2e) | 25 plików `docs/` | Apache-2.0 | Compose + GHCR |
| comicgen | smoke/offline wg README | `PIPELINE.md` (363 linie) | MIT | nie (host + ComfyUI) |
| AIComicBuilder | brak testów w liście plików | README + `docs/` + paczki agentów | Apache-2.0 | Docker + Compose |
| vercel_studio | brak testów E2E (wg user_guide) | README + user_guide + mapping | brak | Compose (1 kontener) |
| ai-video-storyboard | `tests/` offline + browser | README + docs/guides/releases | brak wybranej | nie (Python stdlib) |
| make-comics | `lib/*.test.cts` (3 pliki) | README + AGENTS.md | brak | nie (Vercel-style) |
| AIMangaStudio | brak | README (3 języki) | MIT | nie (SPA) |
| StoryWriter | brak | README | brak | nie (skrypty) |

---

## 6. Rozbieżności, luki i ryzyka (walidacja)

| # | Twierdzenie | Źródło deklaracji | Stan faktyczny | Rozstrzygnięcie |
|---|---|---|---|---|
| 1 | AIMangaStudio eksportuje PDF i ma historię wersji | `aimangastudio-main/README.md` L16–17 | Kod pokazuje pobieranie PNG (`components/MangaViewerModal.tsx`), brak biblioteki PDF w `package.json` | 🟡 Niepotwierdzone w kodzie — traktować jako deklarację |
| 2 | AIComicBuilder ma wersję v0.2.3 | `AIComicBuilder-main/README.md` L6 | `package.json` ma `"version": "0.1.0"` | ⚠️ Rozbieżność metadanych |
| 3 | make-comics ma otwartą licencję | brak wzmianki w README | Brak pliku LICENSE/COPYING w katalogu głównym | ⚠️ Domyślnie all rights reserved |
| 4 | ai-video-storyboard jest do użytku produkcyjnego | README (`v0.5.14-beta`) | Brak wybranej licencji; „has not been validated against paid production model calls” (L134); klucze bez szyfrowania (L89) | ⚠️ Beta, użycie ostrożne |
| 5 | StoryWriter do użycia w produkcji | README | Zaszyty klucz API/endpoint w `agent_try.py`; brak licencji; skrypty uruchamiają 127 procesów | 🔴 Ryzyko bezpieczeństwa i kosztów |
| 6 | vercel_studio działa z tego workspace | `vercel_studio/README.md` L21–25 | Montuje `../anioly_projekty/wizard/wizard`, `../anioly_projekty/catalog`, `../anioly_data`; w `anioly_srodowiska` istnieje tylko 8 katalogów narzędzi | ⚠️ Wymaga dodatkowego repo/danych poza workspace |
| 7 | OpenManga wymaga kluczy API do działania | `OpenManga/README.md` L229–282 | Dostępne paste mode, upload artwork, mock mode, import sample projects, Kokoro lokalnie | ✅ Nieprawda — działa też bez kluczy (z ograniczeniami) |

---

## 7. Rekomendacje (kiedy co)

| Scenariusz | Rekomendacja | Uzasadnienie względem OpenManga |
|---|---|---|
| Komiks/webtoon/wideo „pod klucz”, zespół, koszty, klienci | **OpenManga** | Jedyny pełny `CAP-OM-01…14`; auth, MCP, eksporty print, narracja |
| Komiks stronowy w 100% lokalnie, bez kosztów API | **comicgen** | Pełna lokalność, Story Bible, lettering z kodu, QA wizyjne; brak wideo/TTS |
| Animowany film z klipów AI (Seedance/Kling/Veo) | **AIComicBuilder** + opcjonalnie OpenManga do narracji | Najlepszy pipeline klipów + montaż; OpenManga uzupełnia TTS i wideo narracyjne |
| Prompty i storyboard pod zewnętrzny generator wideo | **ai-video-storyboard-generator** | Profile Seedance 2.0/MiniMax H3/LTX 2.5, planowanie klipów, referencje; nie renderuje |
| Książka ilustrowana z bramkami HITL w domenie Aniołów | **vercel_studio** (z `anioly_projekty`) lub OpenManga EPub/PDF | Jawne bramki ASL i mock mode; wymaga zewnętrznych katalogów |
| Szybki komiks z promptu w chmurze, konto i PDF | **make-comics** | Clerk + PDF + edytor stron; uwaga na brak licencji i vendor lock-in |
| Lekkie demo mangi w przeglądarce | **AIMangaStudio** | SPA + Gemini + edytor stron; ograniczone eksporty i bezpieczeństwo |
| Wzbogacenie historii / długie opowiadania | **StoryWriter** jako inspiracja, nie komponent | Uwaga na zaszyty sekret i brak licencji; lepiej użyć `run_story_rewrite` w OpenMandze |
| Automatyzacja przez agentów (LLM/CLI) | **OpenManga MCP** | Scopes, approvals, OAuth/PAT; żadne inne narzędzie nie ma odpowiednika |

### Elementy warte rozważenia w OpenMandze (inspiracje z innych narzędzi)
- 🧪 **comicgen**: twarde QA wizyjne z liczeniem osób przez SAM i naprawą duplikatów przez maskę; pełny tryb lokalny ComfyUI z `--local-only` jako alternatywa dla chmury.
- 🎬 **AIComicBuilder**: tryb first/last frame oraz scene reference frame; widok kanban i „one-click continue” brakujących kroków; paczki workflow dla Coze/Dify/Bailian.
- 🎞️ **ai-video-storyboard**: profile modeli wideo z planowaniem klipów 4–15 s, speech floors i rolą/ortogonalnością referencji (Character/Background/Prop/Other).
- 🧭 **vercel_studio**: jawny mock mode z deterministycznymi fiksturami dla całego przepływu (przydatne do onboardingu i testów) oraz maszyna stanów HITL jako deklaratywny plik mapping.
- ⚙️ **make-comics**: prosty model kredytów/limitów dla trybu SaaS (jeśli OpenManga miała by działać jako usługa hostowana).
- 📚 **StoryWriter**: wzorzec wieloagentowego planowania długich historii z kompresją kontekstu.

---

## 8. Źródła (weryfikowalne ścieżki)

- OpenManga: `OpenManga/README.md`, `OpenManga/AGENTS.md`, `OpenManga/package.json`, `OpenManga/docs/*`, `OpenManga/tests/*`
- AIComicBuilder: `AIComicBuilder-main/README.md`, `AIComicBuilder-main/package.json`, `AIComicBuilder-main/LICENSE`, `AIComicBuilder-main/src/lib/**`, `AIComicBuilder-main/task_plan.md`
- AIMangaStudio: `aimangastudio-main/README.md`, `aimangastudio-main/README.en-US.md`, `aimangastudio-main/package.json`, `aimangastudio-main/services/geminiService.ts`, `aimangastudio-main/services/videoGeminiService.ts`, `aimangastudio-main/components/MangaViewerModal.tsx`
- comicgen: `comicgen-main/README.md`, `comicgen-main/PIPELINE.md`, `comicgen-main/LICENSE`, `comicgen-main/comicgen/*`
- make-comics: `make-comics-main/README.md`, `make-comics-main/AGENTS.md`, `make-comics-main/package.json`, `make-comics-main/app/api/generate-comic/route.ts`, `make-comics-main/lib/constants.ts`
- ai-video-storyboard-generator: `ai-video-storyboard-generator-main/README.md`, `ai-video-storyboard-generator-main/docs/ARCHITECTURE.md`, `ai-video-storyboard-generator-main/docs/IMPLEMENTATION_STATUS.md`, `ai-video-storyboard-generator-main/storyboard/*`
- StoryWriter: `StoryWriter-main/README.md`, `StoryWriter-main/agent_try.py`, `StoryWriter-main/run.py`, `StoryWriter-main/pro.py`
- vercel_studio: `vercel_studio/README.md`, `vercel_studio/user_guide.md`, `vercel_studio/studio/app.py`, `vercel_studio/studio/engine.py`, `vercel_studio/mapping/asl_services.yaml`, `vercel_studio/tersa/README.md`

---

**Ograniczenia analizy:** ocena oparta na repozytoriach (README, docs, kod) bez uruchamiania aplikacji i bez testowania jakości generowanych treści; cechy oznaczone 🟡 wynikają z częściowej dokumentacji lub niepełnej weryfikacji kodu. Plików `.env` ani sekretów nie odczytywano.
