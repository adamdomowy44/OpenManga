# OpenManga Sample (Film) — Przewodnik twórcy

> Ten przewodnik opisuje wariant **filmowy 16:9** (`openmanga-sample-film`); wariant komiksowy opisuje [`openmanga-sample-creator_guide.md`](openmanga-sample-creator_guide.md).

**Projekt:** `The Backward Hour - Film` — ilustrowany film z narracją w formacie 16:9 (13 pełnoekranowych ujęć).
**Jak czytać ten poradnik:** każdy krok krótko wyjaśnia *po co to robisz* i podaje dokładne nazwy przycisków z angielskiego interfejsu aplikacji. Uwagi oznaczone **Warto dodać** to opcjonalne ulepszenia ponad samą paczkę przykładową.

> **W skrócie — jak powstaje film z narracją w OpenManga:**
> Tekst historii → analiza bohaterów i miejsc → wzorce wyglądu (referencje) → lista ujęć 16:9 → ilustracje → tekst i głos lektora → podgląd, montaż wideo (MP4 + napisy) i eksport na YouTube.

---

## 0. Co jest w gotowej paczce (stan faktyczny)

| Parametr | Wartość | Co to oznacza w praktyce |
|---|---|---|
| Tytuł / opis | `The Backward Hour - Film` / „A clockmaker repairs a clock that runs backwards, and the room begins to un-age around him." | Krótka historia zegarmistrza naprawiającego zegar chodzący wstecz. |
| Format | `film` — 1 strona = 1 pełnoekranowe ujęcie 16:9 (`1920×1080` px, bez marginesów i odstępów) | Każdy obraz wypełnia cały ekran wideo Full HD. |
| Typ / język / kolor / czytanie | `manhwa` / `en` / `full_color` / `ltr` | Kolorowy styl koreańskiego komiksu, narracja po angielsku. |
| Styl graficzny | preset `manhwa` | Cienka kreska, gładkie cieniowanie cyfrowe, kinowe światło. |
| Ustawienia | jakość obrazów `low`, budżet `$5`, głos `am_adam`, prędkość `1`, ~`21` słów/ujęcie, pauzy `350 ms` / `700 ms` | Ekonomiczna jakość podglądowa i spokojne tempo lektora. |
| Struktura | 1 rozdział → 3 sceny → 13 ujęć (`full-page`, po 1 na stronę) | Zwarta, kilkuminutowa historia podzielona na 3 akty. |
| Narracja i audio | 13 kwestii (310 słów, 20–29 słów/ujęcie), 13 plików WAV (~93 s mowy + pauzy ≈ **1 min 38 s**, w wideo z oddechem kadrów ~**1 min 40 s**) | Pełny głos lektora, po jednym fragmencie na każde ujęcie. |
| Pliki w paczce | **28 zasobów:** 1 wzorzec postaci (`1024×1536`), 1 wzorzec lokacji (`1536×1024`), 13 ilustracji ujęć (`2048×1152`), 13 plików audio | Wszystkie obrazy i nagrania gotowe do montażu wideo. |
| Czego brakuje | rekwizytów, wzorca stylu, okładki, miniatury, ustawień `settings.video`, docelowego czasu `targetRuntime`, wyrenderowanego MP4 | Paczka zawiera materiały źródłowe — plik wideo renderujesz sam w kroku 9. |

**Czym i za ile powstała paczka (wg README sampli):** planowanie i narracja — DeepSeek `deepseek-flash`; wszystkie 13 ilustracji — OpenAI `gpt-image-2` w jakości `low`; głos — lokalny syntezator Kokoro-82M (`am_adam`). Łączny koszt **pary projektów** (komiks + film razem): **$0,73** za obrazy + kilka centów za tekst.

**Szybki start (import gotowca):** jeśli chcesz od razu otworzyć gotowy projekt, wejdź w **Projects → Import project** i wgraj `openmanga-sample-film.zip` z wydań repozytorium próbek (suma kontrolna SHA-256: `5820a8c2fd34fddfeebf6cd350e6b9a0e2bb16a1810dc7a84d42092e2e08ba9f`). Poniżej pełny proces od zera.

---

## 1. Przygotowanie narzędzi (zanim zaczniesz)

*Po co:* aplikacja korzysta z Twoich własnych kluczy do zewnętrznych dostawców albo pozwala pracować całkowicie ręcznie.

1. **Lektor (zamiana tekstu na mowę):** uruchom lokalnego lektora Kokoro (`TTS_ENABLED=true`, profil `tts` w `COMPOSE_PROFILES`) albo użyj płatnego lektora w chmurze / własnego nagrania mikrofonem.
2. **Klucze do generatorów:** otwórz menu swojego konta (nazwa użytkownika w prawym górnym rogu / **Account** na telefonie) → sekcja dostawców modeli i dodaj klucz tekstowy (np. DeepSeek) oraz obrazowy (np. OpenAI). Dostawcę wybierasz przy każdym zadaniu.
3. **Praca bez płatnych kluczy:** przy zadaniach tekstowych wybierz **Paste it yourself — no key needed** (kopiujesz prompt do dowolnego czatu i wklejasz odpowiedź), a ilustracje wgrywaj przyciskiem **Upload artwork** w zakładce **Versions** edytora (`docs/WITHOUT_API_KEYS.md`). *Ważne ograniczenie:* miniatura wideo (`thumbnail`) i okładka (`cover`) nie mają opcji ręcznego wgrania — bez klucza obrazowego nie wygenerujesz ich, a krok tworzenia miniatury w automatycznym przebiegu produkcji zakończy się błędem (422 `credentials_required`).

---

## 2. Utworzenie projektu (kreator)

*Po co:* wybierasz format wideo 16:9, styl obrazu, głos lektora i limit kosztów.

1. **Projects → New project** → *Start from*: **Blank** (czysty projekt; można też wybrać własny szablon).
2. **Project:** Title `The Backward Hour - Film`, Format **Narrated video (16:9 shots)**, Project type **Manhwa**, Language `en`, Reading direction **Left to right**, Color mode **Full color**, Default art style **manhwa**, Description z tabeli w sekcji 0.
3. **Settings** (strona *Project settings*): dla formatu `film` rozmiar kadru (`1920×1080`, margines `0`, odstęp `0`) ustawia się **automatycznie** z opcji **Shot frame** (`16:9 widescreen`) — ręczne pola szerokości/marginesów są ukryte. W sekcjach *Shots & generation* i *Narration & webtoon* ustaw Image quality `low`, Voice `am_adam`, Speed `1`, Words per panel `21`, pauzy `350` / `700`, Budget `$5`.
4. **Warto dodać:** w **Settings → Target runtime** wpisz docelową długość filmu (np. `2` minuty; domyślne limity: `minShotSeconds 4`, `maxShotSeconds 8`, tempo `150` słów/min). Paczka nie ma tego ustawienia — z nim planowanie i narracja lepiej trzymają pożądany czas filmu.

### 2a. Dostępne presety i opcje (kreator i Settings)

**Presety startowe (`Start from`)** — jednym kliknięciem ustawiają format, styl, długość ujęć i sposób rozliczania (możesz je potem zmienić; obok nich masz **Blank**, własne zapisane **Templates** oraz **Channel profile** kopiujący lektora, logo, reguły YouTube i format eksportu):

| Preset | Format / styl / kolor | Jakość / wzorce / tryb | Dla kogo |
|---|---|---|---|
| **YouTube recap** *(30 min / 1 h / 2 h / 3 h)* | `film` 16:9 · `manhwa` · pełny kolor | `low` · tylko główni · obrazy w paczkach (`images`) | Długie filmy narracyjne Ken Burns (ujęcia `4–8 s`, `5–10 s` lub `6–12 s`) |
| **Video story, 3 min (anime)** | `film` 16:9 · `minimal-anime` · kolor | `low` · tylko główni · od razu (`interactive`) | Krótka 3-minutowa historia pod ruchome klipy wideo (`4–8 s`) |
| **Video ad, 60 s** *(realistic / cartoon)* | `film` 16:9 · `realistic` lub `cartoon` · kolor | `low` · wszyscy · od razu (`interactive`) | Jednominutowy spot ze scenariusza z briefu (ujęcia `4–6 s`) |
| **Economy draft** | `comic` · `manhwa` · pełny kolor | `low` · tylko główni · najtańsze paczki (`cheapest`) | Najtańszy szkic kolorowego komiksu |
| **Manga chapters** | `comic` · `shonen` · czarno-biała (RTL) | `medium` · wszyscy · od razu (`interactive`) | Klasyczna czarno-biała manga |
| **Webtoon episodes** | `vertical` · `modern-webtoon` · pełny kolor | `medium` · wszyscy · od razu (`interactive`) | Pionowy pasek na telefony |

**Najważniejsze opcje do wyboru (kreator i `Settings`):**
- **Format** *(nie można zmienić po utworzeniu stron/ujęć)*: `Narrated video (16:9 shots)` (poziomy film Full HD), `Narrated vertical video (9:16 shots)` (pionowy film na telefony/Shorts bez przycinania), `Comic pages` (strony 1–5 kadrów), `Vertical scroll` (pionowy pasek webtoon). W formacie filmowym proporcje kadru zmienia opcja **Shot frame** (`16:9 widescreen 1920×1080` lub `9:16 vertical 1080×1920`).
- **Typ projektu i kolory:** typ (`Manhwa`, `Manga`, `Webtoon`, `Comic`, `Illustrated story`), kierunek czytania (`Default`, `LTR`, `RTL`, `Vertical scroll`), kolor (`Full color`, `Grayscale`, `Black & white manga`).
- **12 stylów graficznych (`Default art style` + `Custom style notes`):** `Manhwa`, `Modern Webtoon`, `Shonen Manga`, `Seinen Manga`, `Shojo Manga`, `Dark Fantasy`, `Action`, `Romance`, `Horror`, `Minimal Anime`, `Cartoon`, `Realistic` (fotorealistyczny, bez konturu).
- **Typ tekstu wejściowego (`Story`):** `Story` (opowiadanie), `Chapter` (rozdział), `Outline` (konspekt), `Screenplay` (scenariusz), `Idea` (krótki pomysł).
- **Jakość, koszty i automaty (`Settings`):** jakość obrazów (`Low` zalecane / `Medium` / `High`), polityka wzorców (`All` vs `Main cast and recurring places only` — taniej), tryb paczek (`Everything now`, `Text now, images in batches`, `Text in batches, images now`, `Everything in batches (cheapest)` — paczki wsadowe u dostawców kosztują ok. połowę ceny, ale wymagają czekania), kontrola obrazów **Visual checks** (`Off` / `Flag only` / `Regenerate once` / `Regenerate up to budget`), a po ukończeniu filmu gotowe skróty promocyjne **Repurpose** (`Short` 30–60 s 9:16, `Trailer` 60–90 s 16:9, `Teaser` 15–30 s 9:16, karuzela 10 slajdów, grafiki z cytatami).

---

## 3. Tekst historii (Story — rewizja 1)

*Po co:* z tego tekstu powstaną lista ujęć, opisy postaci i ścieżka lektora.

1. W kreatorze (zakładka **Story**): wybierz typ **Chapter**, tytuł `The Backward Hour`, wklej 10 akapitów tekstu (`story.json` → `story`, kopia w `story/revision_001.txt`).
2. Rewizja 1 jest chroniona przed nadpisaniem — każda późniejsza poprawka tworzy nową rewizję.
3. **Warto dodać:** uzupełnij `worldNotes` (notatki o świecie) i **Story bible** o twarde reguły opowieści (np. „cofanie czasu działa tylko wewnątrz sklepu”, „zegar nie mówi”) — ułatwia to zachowanie spójności przy późniejszych przeróbkach.

---

## 4. Analiza historii (Analyze & apply)

*Po co:* program automatycznie wyciąga bohaterów, lokacje, powtarzalne rekwizyty i zarys rozdziału.

1. Kliknij **Create & analyze** (lub **Story → Analyze revision 1**) i poczekaj na zakończenie zadania w tle (`story_analysis`, `story-analysis` v3).
2. W widoku **Review** sprawdź wykryte elementy:
   - 1 rozdział: **The Backward Hour** z punktami fabuły (podział na 3 sceny powstanie dopiero w kroku 6 przy planowaniu ujęć),
   - bohater: `Tomas Halloway` (rola `protagonist`, brak aliasów, strój `Default`: grafitowy fartuch, kremowa koszula z podwiniętymi rękawami, ciemne spodnie, brązowe buty),
   - lokacja: `Halloway & Son Clock Repair` (małe wnętrze sklepu, wysokie okno, ściany zegarów, blaszany sufit, rysa w szybie).
3. Kliknij **Apply to project** — zapisze to postacie, stroje, lokacje, powtarzalne rekwizyty i rozdziały oraz wypełni puste pole opisu i notatki o świecie (`worldNotes`).

---

## 5. Wzorce wyglądu postaci i miejsc (Cast i World)

*Po co:* zatwierdzone wzorce (referencje) sprawiają, że bohater i pracownia wyglądają konsekwentnie w każdym z 13 ujęć.

1. **Cast → Tomas Halloway:** sprawdź kartę v1 (opis wizualny: budowa, twarz, szare oczy, ciemne włosy siwiejące na skroniach, kilkudniowy zarost, blizna na lewej dłoni, lupa na czole, stałe cechy `immutableTraits`, typowe gesty). Opisuj tylko to, co da się narysować.
2. **Cast → Generate all character references** (`full_body`, cała sylwetka) albo wygeneruj/wgraj ręcznie, potem kliknij **Approve** (`approved`, `Primary`). Szkice bez zatwierdzenia nie trafiają do generatora. *(W paczce sama karta v1 ma status `draft`, ale jej obrazek referencyjny jest `approved` + `Primary` — do generowania ujęć liczy się właśnie status obrazka; zatwierdzenie wersji karty jest wymagane dopiero od v2+).*
3. **World → Generate all locations** (`location`, szeroki widok) dla `Halloway & Son Clock Repair` → **Approve**.
4. **Warto dodać (dla wyższej spójności):**
   - **Wzorzec stroju (`outfit`):** w paczce strój jest wyłącznie opisem tekstowym.
   - **Rekwizyt `Carriage clock` (`prop` lub `prop_multi_angle`):** zegar jest w centrum prawie każdego ujęcia, a w paczce lista rekwizytów jest pusta — bez obrazka wzorcowego jego kształt i detale mogą się zmieniać.
   - **Stany lokacji w czasie (`States over story time`):** utwórz dwa stany sklepu — *zwykły* (pęknięta szyba, osiadły kurz, zatrzymany zegar kominkowy) i *odmłodzony* (cała szyba, unoszący się kurz, jasne drewno, działający zegar) z osobnymi referencjami.
   - **Lepsza twarz na zbliżeniach:** 5 z 13 ujęć to zbliżenia (`close`, `medium-close`, `extreme-close`). Program dołącza **tylko jeden główny wzorzec tożsamości na postać** (+ ewentualnie wzorzec stroju) — nie zmienia go sam na zbliżeniach. Aby uzyskać stabilniejszą twarz, wygeneruj `portrait` lub `multi_angle` (Turnaround) i ustaw go jako **Primary**.
   - **Wzorzec stylu (`style`) i `worldNotes`:** pilnują wspólnej palety (ciepłe brązy, mosiądz, kremowy tynk, ciemnozielona ściana).

---

## 6. Plan rozdziału (lista ujęć 16:9)

*Po co:* dzielisz historię na sceny i konkretne ujęcia filmowe (plan ogólny, zbliżenie, detal).

1. **Chapters → Plan chapter** — dla formatu `film` program układa sceny i listę ujęć (`shot-outline` v3 + `scene-shots` v3 lub `shot-planning` v4). W menu bocznym zakładka stron dla filmu nazywa się **Shots**.
2. Oczekiwany wynik (zgodny z paczką):

| Scena | Ujęcia (Shots) | Zawartość ujęć |
|---|---|---|
| S1 `The Clock With No Owner` | 1–4 | 1) bardzo szeroki: Tomas przy warsztacie; 2) średni: odkłada zegar bez notatki; 3) detal z góry: mechanizm idzie wstecz; 4) półzbliżenie: wstrzymuje oddech |
| S2 `The Room Un-ages` | 5–8 | 5) szeroki: kurz unosi się nad stołem; 6) detal: rysa w szybie znika; 7) średni: zegar na półce rusza; 8) zbliżenie: dłonie płasko na stole, głęboki oddech |
| S3 `We Go Forward` | 9–13 | 9) detal z góry: wskazówka na kwadransie; 10) półzbliżenie: spojrzenie na drzwi (dwa nazwiska); 11) bardzo bliski (POV): palec blokuje balans; 12) szeroki: kurz opada, szyba pęka; 13) półzbliżenie: „Forward only. That was the entire job now.” |

3. Sprawdź pamięć rozdziału (`chapter.memory` — stan początkowy/końcowy i ujawnione fakty) oraz opisy scen; popraw ręcznie albo użyj **Replan**.
4. **Warto dodać:**
   - **Długość filmu:** 13 ujęć daje ok. 1 min 40 s. Jeśli celujesz w równe 2 minuty, dodaj 2–3 ujęcia (np. detal zegara na półce, chwila ciszy po zatrzymaniu), a po nagraniu lektora dostosuj minimalny czas ujęć (`Own minimum hold (s)` w zakładce **Panel → Video shot** lub przez **Timing**).
   - **Ujęcie 10 (dwa nazwiska na szkle drzwi):** generator obrazów ma zakaz rysowania czytelnego tekstu — użyj rozwiązania wizualnego bez liter (np. dwie rozmyte sylwetki tabliczek) albo szkicu pomocniczego (`layout guide`) i `promptOverride`.

---

## 7. Ilustracje (13 ujęć)

*Po co:* generujesz czyste, pełnoekranowe klatki 16:9 bez żadnych dymków ani napisów.

1. *(Opcjonalnie)* W edytorze ujęcia: zakładka **Prompt → Prepare page prompts** (`panel-prompts` v5) — pozwala podejrzeć i skorygować treść promptu przed rysowaniem.
2. **Wygeneruj obrazy:**
   - cały rozdział: **Generate all missing panels** (na stronie szczegółów rozdziału) lub **Generate chapter** (na liście **Shots**),
   - pojedyncze ujęcie: zakładka **Prompt → Generate** (`panel-generation` v15; poprawki fragmentu: **Prompt → Masked edit**; wgranie własnego pliku: **Versions → Upload artwork**).
   - **Co widzi generator (maks. 8 obrazów pomocniczych):** główna referencja postaci (+ strój) → lokacja (lub jej stan) → rekwizyty → styl → szkic układu (`layout guide`) → na końcu poprzednie ujęcie tej samej sceny (dla ciągłości). Wzorce zostają w pełnej jakości, a do dostawców rozliczanych tokenowo idą lekkie kopie `192×288` px (dla dostawców ryczałtowych jak Meta Muse: `768×1152` px; dla szkicu układu bezstratny PNG do `1024` px).
3. Wynik: 13 czystych ilustracji 16:9 (`2048×1152` px).
4. **Warto dodać:**
   - **Kontrola spójności obrazów:** włącz w **Settings → Visual checks (vision QA)** (`settings.consistencyCheck`) albo uruchom **Check all panels** na stronie rozdziału — wykrywa zmiany twarzy, nadmiarowe postacie, przypadkowy tekst i błędy anatomii.
   - **Szkic układu (`Layout guide`)** w zakładce **Panel** (tryb `loose` lub `strict`) pomaga przy trudnych zbliżeniach (mechanizm zegara, pęknięcie szyby, palec na kole balansowym).

---

## 8. Narracja i dźwięk (lektor)

*Po co:* tworzysz ścieżkę głosu, która wyznacza tempo montażu i długość każdego ujęcia.

1. **Narration → Write narration** (`narration` v6, język `en`): 1 kwestia na ujęcie, 13 kwestii, łącznie 310 słów (20–29 słów/ujęcie). Tekst zachowuje jeden czas, wciągające otwarcie i mocną puentę — bez opisów w rodzaju „na tym kadrze”.
2. Przejrzyj i popraw tekst (możesz dzielić lub łączyć fragmenty). Pauzy: `350 ms` między kwestiami, `700 ms` między scenami.
3. **Synthesize all missing** (Kokoro `am_adam`, prędkość `1`) → 13 plików WAV (24 kHz mono). System zapisuje gotowe nagrania w pamięci podręcznej — po poprawce tekstu przelicza tylko zmienione zdania.
4. **Warto dodać:**
   - **Narration QA:** kliknij bezpłatne **Run checks** (powtórzone początki, nadużywane imiona, rytm) oraz **Check audio** (cisza, przestery, przerwy > 1,5 s, wyrównanie głośności), opcjonalnie sprawdzenie semantyczne.
   - **Słownik wymowy (`Settings → Pronunciation`):** np. `Halloway` → `HAL-oh-way`. Po zapisaniu zmienione kwestie oznaczają się jako nieaktualne — uruchom ponownie **Synthesize all missing**.
   - **Timing:** przejrzyj ostrzeżenia `long` / `flash` / `still` / `silence` i dopasuj długość ujęć przed montażem. *(Opcjonalnie: własny głos przez **Import recording** z profilem `stt` / Whisper).*

---

## 9. Podgląd, montaż wideo i publikacja

*Po co:* łączysz statyczne ilustracje, delikatny ruch kamery, głos lektora i napisy w gotowy plik MP4.

1. **Podgląd w przeglądarce:** kliknij **Preview video** (na stronie rozdziału lub w **Timing**), **Play chapter** (na liście **Shots**) albo **Preview in browser first** w **Exports** *(widoczne po wybraniu konkretnego rozdziału, nie całego projektu)*. Wybierz **panel cut** (płynne zbliżenia Ken Burns dopasowane do typu ujęcia) lub **page cut**. Sprawdź tempo, przejścia i napisy.
2. **Exports → Narrated video — panel cut, Ken Burns (MP4):**
   - domyślne parametry: `height 1080`, `aspect 16:9`, `fps 30`, minimalny czas kadru `minHoldMs 2500`, oddech `breathMs 150`, zbliżenie `zoom 0.06`, płynne przejścia między scenami (`settings.video.fadeAtSceneBreaks`),
   - wynik: plik wideo `.mp4` + napisy `.srt` (a przy więcej niż 1 rozdziale także lista rozdziałów `.chapters.txt`),
   - montaż wykonuje lokalnie `ffmpeg` bez ponownego generowania obrazów — sprawdź raport montażu (klipy, synchronizacja, głośność).
3. **Warto dodać (pakiet do publikacji):**
   - **Settings → Video:** ustaw plansze intro/outro, znak wodny (logo), płynne przejścia między scenami (`fadeAtSceneBreaks`), parametry wyjścia (`1080` / `16:9`) oraz podkład muzyczny (**Music bed** z automatycznym ściszaniem pod lektorem).
   - **Ruchome klipy wideo:** domyślny tryb **Still motion** (płynny ruch na obrazie) jest bezpłatny; dla 1–2 kluczowych momentów (np. cofające się wskazówki, unoszący się kurz) możesz wygenerować krótkie klipy u zewnętrznego dostawcy wideo (wymaga klucza).
   - **Miniatura i pakiet YouTube:** na stronie **Overview** kliknij **Generate thumbnail** (16:9, tytuł nakładany czysto przez aplikację), na górze **Exports** wygeneruj teksty YouTube (`youtube-package` v2: propozycje tytułów, opis, tagi, przypięty komentarz, nagłówki), a potem uruchom **Exports → YouTube package** (gotowy ZIP z `video/*.mp4`, `.srt`, `thumbnail.png`, `titles.txt`, `description.txt`, `tags.txt`). *Możesz też wygenerować okładkę (`Overview → Generate cover`) lub pionowy zwiastun `video_shorts` 9:16.*

---

## 10. Archiwizacja i lista kontrolna odbioru

1. **Kopia zapasowa / przeniesienie:** **Exports → Full project ZIP package** (`zip_package`) lub **Project JSON** (`project_json`); import przez **Projects → Import project**.
2. **Lista kontrolna (zgodna z paczką — import na czystej instancji daje 0 ostrzeżeń):**
   - [ ] 1 rozdział, 3 sceny, 13 ujęć (`full-page`, `1920×1080`) z ilustracją, 13 kwestii narracji z audio, 2 wzorce = **28 zasobów**.
   - [ ] Brak nieprzypisanych kwestii (`unplacedLines`), wszystkie ujęcia mają grafikę i aktualny dźwięk.
   - [ ] Zakładka **Health** pokazuje gotowość projektu (bez braków i nieaktualnych wersji).

---

## Podsumowanie: co warto ulepszyć ponad stan paczki

| Obszar | Stan w paczce | Dlaczego warto dodać |
|---|---|---|
| Twarz bohatera | tylko wzorzec całej sylwetki (`full_body`) | 5 zbliżeń w 13 ujęciach — wzorzec `portrait` lub `multi_angle` ustawiony jako **Primary** poprawia spójność twarzy |
| Strój i rekwizyty | brak obrazka stroju (`outfit`) i rekwizytu `Carriage clock` | Zegar jest głównym obiektem prawie w każdym ujęciu |
| Stany pracowni | 1 stan lokacji (pęknięta szyba) | Fabuła przełącza stan *zwykły* i *odmłodzony* — dodaj `States over story time` z referencjami |
| Styl i zasady świata | puste `style.references`, puste `worldNotes`, brak **Story bible** | Chroni spójność kolorów i reguł opowieści przy edycjach |
| Długość filmu | brak `targetRuntime`, 13 ujęć ≈ 1 min 40 s | Ustaw docelowy czas i ew. dodaj 2–3 ujęcia + przegląd **Timing** |
| Ujęcie 10 (napis na drzwiach) | konflikt z zakazem tekstu w generatorze | Zamień na symbol bez liter lub użyj szkicu `layout guide` / `promptOverride` |
| Kontrola jakości i wymowa | brak `Check all panels`, `Narration QA` i słownika wymowy | Wyłapuje błędy obrazu/dźwięku i poprawia wymowę nazwiska `Halloway` |
| Oprawa wideo i publikacja | brak `settings.video`, muzyki, miniatury, pakietu YouTube i okładki | Niezbędne przed wrzuceniem gotowego filmu do sieci |

---
**Źródła:** `imports/openmanga-sample-film/project.json`; `imports/openmanga-samples-master.zip` (`README.md`, `story.json`); dokumentacja w `docs/` (`IMAGE_REFERENCES.md`, `VIDEO_EXPORT_REFERENCE.md`, `WITHOUT_API_KEYS.md`, `COSTS.md`, `PROMPT_SYSTEM.md`, `REQUIREMENTS.md`) oraz kod aplikacji (`apps/web`, `apps/api`, `packages/`).
