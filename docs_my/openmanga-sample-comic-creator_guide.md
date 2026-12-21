# OpenManga Sample (Komiks) — Przewodnik twórcy

> Ten przewodnik opisuje wariant **komiksowy** (`openmanga-sample-comic`); wariant filmowy 16:9 opisuje [`openmanga-sample-film_creator_guide.md`](openmanga-sample-film_creator_guide.md).

**Projekt:** `The Backward Hour` — kolorowy komiks manhwa (8 stron, 29 kadrów) z nagraną narracją głosową.
**Jak czytać ten poradnik:** każdy krok ma prosty opis *po co to robisz* oraz dokładne nazwy przycisków z angielskiego interfejsu aplikacji. Uwagi oznaczone **Warto dodać** to opcjonalne ulepszenia, których brakuje w samej paczce przykładowej.

> **W skrócie — jak powstaje komiks w OpenManga:**
> Tekst historii → analiza bohaterów i miejsc → wzorce wyglądu (referencje) → podział na strony i kadry → ilustracje → napisy/dymki i głos lektora → eksport do PDF/CBZ/obrazów lub wideo.

---

## 0. Co jest w gotowej paczce (stan faktyczny)

| Parametr | Wartość | Co to oznacza w praktyce |
|---|---|---|
| Tytuł / opis | `The Backward Hour` / „A clockmaker repairs a clock that runs backwards, and the room begins to un-age around him." | Krótka historia zegarmistrza naprawiającego zegar chodzący wstecz. |
| Format | `comic` (strony `1600×2400` px, margines `0.03`, odstęp między kadrami `0.015`) | Klasyczne strony komiksowe (3–4 kadry na stronę). |
| Typ / język / kolor / czytanie | `manhwa` / `en` / `full_color` / `ltr` | Kolorowy styl koreańskiego komiksu, czytany od lewej do prawej. |
| Styl graficzny | preset `manhwa` | Cienka kreska, gładkie cieniowanie cyfrowe, kinowe światło. |
| Ustawienia | jakość obrazów `low`, budżet `$5`, głos `am_adam`, prędkość `1`, ~`21` słów/kadr, pauzy `350 ms` / `700 ms` | Ekonomiczna jakość podglądowa i spokojne tempo lektora. |
| Struktura | 1 rozdział → 4 sceny → 8 stron → 29 kadrów (`4+3+4+4+4+3+4+3`) | Zwarty jednoaktowy komiks. |
| Układy stron | `four-asymmetric` ×3, `two-small-large` ×2, `four-grid` ×2, `three-cinematic` ×1 | Gotowe szablony siatki kadrów. |
| Narracja i audio | 29 kwestii (722 słowa, 17–30 słów/kadr), 29 plików WAV (~218 s mowy + pauzy ≈ **3 min 49 s**) | Pełne nagranie lektora, po jednym fragmencie na kadr. |
| Pliki w paczce | **60 zasobów:** 1 wzorzec postaci (`1024×1536`), 1 wzorzec lokacji (`1536×1024`), 29 ilustracji kadrów, 29 plików audio | Wszystkie obrazy i nagrania gotowe do otwarcia. |
| Czego brakuje | dymków (0), efektów dźwiękowych SFX (0), napisów narracji na stronach (`showOnPage: false`), rekwizytów, wzorca stylu, okładki, gotowych eksportów | Strony mają same ilustracje bez tekstu — tekst istnieje tylko jako audio. |

**Czym i za ile powstała paczka (wg README sampli):** planowanie i narracja — DeepSeek `deepseek-flash`; wszystkie 29 ilustracji — OpenAI `gpt-image-2` w jakości `low`; głos — lokalny syntezator Kokoro-82M (`am_adam`). Łączny koszt **pary projektów** (komiks + film): **$0,73** za obrazy + kilka centów za tekst.

**Szybki start (import gotowca):** jeśli chcesz tylko obejrzeć projekt, wejdź w **Projects → Import project** i wgraj `openmanga-sample-comic.zip` z wydań repozytorium próbek (suma kontrolna SHA-256: `2c499068786d399e58d270655522aeb3d7eb699d39516f6a431f28177784f979`). Poniżej pełna ścieżka tworzenia od zera.

---

## 1. Przygotowanie narzędzi (zanim zaczniesz)

*Po co:* aplikacja sama nie ma wbudowanych płatnych kluczy — łączysz ją ze swoimi kontami dostawców albo pracujesz ręcznie bez kluczy.

1. **Lektor (zamiana tekstu na mowę):** uruchom lokalnego lektora Kokoro (`TTS_ENABLED=true`, profil `tts` w `COMPOSE_PROFILES`) albo skorzystaj z płatnego lektora w chmurze / własnego nagrania mikrofonem.
2. **Klucze do generatorów:** otwórz menu swojego konta (nazwa użytkownika w prawym górnym rogu / **Account** na telefonie) → sekcja dostawców modeli i dodaj klucz tekstowy (np. DeepSeek) oraz obrazowy (np. OpenAI). Przy każdym zadaniu wybierasz dostawcę na liście.
3. **Praca bez płatnych kluczy:** przy zadaniach tekstowych wybierz **Paste it yourself — no key needed** (kopiujesz gotowy prompt do dowolnego czatu i wklejasz odpowiedź, a program sprawdza poprawność formatu), a ilustracje wgrywaj ręcznie przyciskiem **Upload artwork** w zakładce **Versions** edytora strony (`docs/WITHOUT_API_KEYS.md`, `docs/ANSWER_FORMATS.md`). *Ograniczenie:* bez klucza obrazowego nie wygenerujesz okładki ani miniatury (nie mają opcji ręcznego wgrania).

---

## 2. Utworzenie projektu (kreator)

*Po co:* określasz rozmiar stron, styl rysunku, głos lektora i limit wydatków, zanim powstanie pierwsza ilustracja.

1. **Projects → New project** → *Start from*: **Blank** (czysty projekt; można też użyć zapisanego szablonu).
2. **Project:** Title `The Backward Hour`, Format **Comic pages**, Project type **Manhwa**, Language `en`, Reading direction **Left to right**, Color mode **Full color**, Default art style **manhwa**, Description z tabeli w sekcji 0.
3. **Settings** (strona *Project settings*): w sekcjach *Pages & generation* oraz *Narration & webtoon* ustaw `pageWidth 1600`, `pageHeight 2400`, `pageMargin 0.03`, `pageGutter 0.015`, Image quality `low`, Voice `am_adam`, Speed `1`, Words per panel `21`, pauzy `350` / `700`, Budget `$5`.
4. **Warto dodać:** przy dłuższych projektach budżetowych rozważ preset **Economy draft** (jakość `low`, wzorce tylko głównych postaci, najtańsze przetwarzanie wsadowe). Jeśli planujesz też wersję wideo, ustaw w **Settings → Target runtime** docelowy czas trwania.

### 2a. Dostępne presety i opcje (kreator i Settings)

**Presety startowe (`Start from`)** — jednym kliknięciem wypełniają format, styl, jakość i politykę kosztów (możesz je potem dowolnie zmienić; oprócz nich są **Blank**, własne zapisane **Templates** i **Channel profile** z gotowym lektorem, logo i regułami publikacji):

| Preset | Format / styl / kolor | Jakość / wzorce / tryb | Dla kogo |
|---|---|---|---|
| **Economy draft** | `comic` · `manhwa` · pełny kolor | `low` · tylko główni · najtańsze paczki (`cheapest`) | Najtańszy pełny szkic kolorowego komiksu |
| **Manga chapters** | `comic` · `shonen` · czarno-biała (RTL) | `medium` · wszyscy · od razu (`interactive`) | Klasyczna czarno-biała manga czytana od prawej |
| **Webtoon episodes** | `vertical` · `modern-webtoon` · pełny kolor | `medium` · wszyscy · od razu (`interactive`) | Pionowy pasek na telefony |
| **YouTube recap** *(30 min / 1 h / 2 h / 3 h)* | `film` 16:9 · `manhwa` · pełny kolor | `low` · tylko główni · obrazy w paczkach (`images`) | Długie filmy z lektorem (ujęcia `4–8 s` do `6–12 s`) |
| **Video ad, 60 s** *(realistic / cartoon)* | `film` 16:9 · `realistic` lub `cartoon` · kolor | `low` · wszyscy · od razu (`interactive`) | Krótki spot 1 min ze scenariusza z briefu (ujęcia `4–6 s`) |
| **Video story, 3 min (anime)** | `film` 16:9 · `minimal-anime` · kolor | `low` · tylko główni · od razu (`interactive`) | 3-minutowa historia pod ruchome klipy wideo (`4–8 s`) |

**Najważniejsze opcje do wyboru (kreator i `Settings`):**
- **Format** *(nie można zmienić po utworzeniu stron)*: `Comic pages` (strony 1–5 kadrów), `Vertical scroll` (pionowy pasek webtoon), `Narrated video (16:9 shots)` (poziomy film Full HD), `Narrated vertical video (9:16 shots)` (pionowe wideo na telefony/Shorts).
- **Typ projektu:** `Manhwa`, `Manga`, `Webtoon`, `Comic`, `Illustrated story`.
- **Kierunek czytania:** domyślny dla typu, `Left to right` (LTR), `Right to left` (RTL — manga), `Vertical scroll`.
- **Tryb kolorów:** `Full color`, `Grayscale` (odcienie szarości), `Black & white manga` (tusz i rastry).
- **12 stylów graficznych (`Default art style` + `Custom style notes`):** `Manhwa`, `Modern Webtoon`, `Shonen Manga`, `Seinen Manga`, `Shojo Manga`, `Dark Fantasy`, `Action`, `Romance`, `Horror`, `Minimal Anime`, `Cartoon`, `Realistic` (fotorealistyczny, bez konturu).
- **Typ tekstu wejściowego (`Story`):** `Story` (opowiadanie), `Chapter` (rozdział), `Outline` (konspekt), `Screenplay` (scenariusz), `Idea` (krótki pomysł).
- **Jakość i koszty (`Settings`):** jakość obrazów (`Low` zalecane / `Medium` / `High`), polityka wzorców (`All` vs `Main cast and recurring places only` — taniej), tryb paczek (`Everything now`, `Text now, images in batches`, `Text in batches, images now`, `Everything in batches (cheapest)` — paczki wsadowe u dostawców są ok. 50% tańsze kosztem czasu oczekiwania), kontrola obrazów **Visual checks** (`Off` / `Flag only` / `Regenerate once` / `Regenerate up to budget`).

---

## 3. Tekst historii (Story — rewizja 1)

*Po co:* tekst opowiadania jest punktem wyjścia dla wszystkich kolejnych kroków.

1. W kreatorze (zakładka **Story**): wybierz typ **Chapter**, wpisz tytuł `The Backward Hour` i wklej 10 akapitów opowiadania (`story.json` → `story`, kopia w `story/revision_001.txt`).
2. Rewizja 1 nie jest nadpisywana — każda późniejsza zmiana tekstu tworzy kolejną rewizję, dzięki czemu łatwo wrócić do poprzedniej wersji.

---

## 4. Analiza historii (Analyze & apply)

*Po co:* program automatycznie wyciąga z tekstu listę postaci, miejsc, rekwizytów i podział na rozdziały, żebyś nie wpisywał wszystkiego ręcznie.

1. Kliknij **Create & analyze** (albo później **Story → Analyze revision 1**) i poczekaj na zakończenie zadania w tle (`story_analysis`, szablon `story-analysis` v3).
2. W widoku **Review** sprawdź i popraw wykryte elementy:
   - 1 rozdział: **The Backward Hour** wraz z punktami fabuły (podział na 4 sceny powstanie dopiero w kroku 6 przy planowaniu rozdziału),
   - bohater: `Tomas Halloway` (rola `protagonist`, strój domyślny `Default`),
   - lokacja: `Halloway & Son Clock Repair` (wysokie okno nad stołem warsztatowym, ściany pełne zegarów, tłoczony blaszany sufit, jedna ciemnozielona ściana, rysa w dolnej szybie),
   - brak dodatkowych postaci i powtarzalnych rekwizytów.
3. Kliknij **Apply to project** — zapisze to postacie, stroje, lokacje, powtarzalne rekwizyty i rozdziały. Puste pole opisu projektu uzupełni się streszczeniem, a puste `worldNotes` (notatki o świecie) — opisem świata, epoki i klimatu z analizy.

---

## 5. Wzorce wyglądu postaci i miejsc (Cast i World)

*Po co:* generator ilustracji potrzebuje zatwierdzonych obrazków wzorcowych (referencji), aby bohater i pracownia wyglądali tak samo na każdej stronie.

1. **Cast → Tomas Halloway:** sprawdź kartę postaci v1 (opis musi być „rysowalny” — wygląd, nie biografia: mężczyzna po trzydziestce, szczupły, ciemne włosy siwiejące na skroniach, szare oczy, kilkudniowy zarost, grafitowy fartuch na kremowej koszuli z podwiniętymi rękawami, blizna na lewej dłoni, lupa zegarmistrzowska na czole, stałe cechy `immutableTraits`).
2. **Cast → Generate all character references** (domyślnie cała sylwetka `full_body`) lub wygeneruj/wgraj pojedynczo, potem kliknij **Approve**. Tylko zatwierdzone obrazy (`approved`, oznaczone jako główne `Primary`) trafiają do generatora kadrów. *(Uwaga: w paczce sama karta v1 ma status `draft`, ale jej obrazek referencyjny jest `approved` + `Primary` — do generowania kadrów liczy się właśnie status obrazka; zatwierdzenie wersji karty jest wymagane dopiero przy tworzeniu v2+).*
3. **World → Generate all locations** (szeroki widok `location`) dla `Halloway & Son Clock Repair` → **Approve**.
4. **Warto dodać (dla wyższej spójności):**
   - **Wzorzec stroju (`outfit`):** w paczce strój jest tylko opisem tekstowym — dodanie obrazka stroju stabilizuje wygląd fartucha i koszuli.
   - **Rekwizyt `Carriage clock` (`prop` lub wielokątny `prop_multi_angle`):** zegar występuje niemal w każdym kadrze, a w paczce lista rekwizytów jest pusta — bez wzorca zmieniają się jego detale (mosiądz, 3 śrubki, mały rozmiar).
   - **Stany lokacji w czasie (`States over story time`):** dodaj dwa stany sklepu — *zwykły* (pęknięta szyba, osiadły kurz, zatrzymany zegar kominkowy) i *odmłodzony* (cała szyba, unoszący się kurz, jasne drewno, tykający zegar) z osobnymi referencjami. To kluczowe dla stron 4 i 7.
   - **Lepsza twarz na zbliżeniach:** aż 13 z 29 kadrów to zbliżenia (`close`, `medium-close`, `extreme-close`). Uwaga techniczna: program wysyła **tylko jeden główny wzorzec tożsamości na postać** (plus opcjonalnie wzorzec stroju) — nie podmienia go sam na zbliżeniach. Jeśli chcesz spójniejszej twarzy, wygeneruj `portrait` albo `multi_angle` (Turnaround) i ustaw go jako **Primary**.
   - **Wzorzec stylu (`style`) i `worldNotes`:** ustalają wspólną paletę barw (ciepłe brązy, mosiądz, kremowy tynk, ciemna zieleń) i światło (lampa warsztatowa + chłodne światło z okna).

---

## 6. Plan rozdziału (podział na sceny, strony i kadry)

*Po co:* zamieniasz prozę w gotowy scenariusz wizualny z układem stron i opisem ujęć.

1. **Chapters → Plan chapter** — dla formatu `comic` program dzieli rozdział na sceny i strony (`chapter-outline` v3 + `scene-pages` v3 lub `page-planning` v7) oraz dobiera gotowe szablony stron.
2. Oczekiwany podział (zgodny z paczką):

| Scena | Strony | Szablony / liczba kadrów | Co się dzieje |
|---|---|---|---|
| S1 `No Note, No Owner` | 1–2 | P1 `four-asymmetric` (4), P2 `two-small-large` (3) | Paczka bez nadawcy, tykanie „w złą stronę”, otwieranie koperty |
| S2 `The Case Opens` | 3–4 | P3 `four-grid` (4), P4 `four-asymmetric` (4) | Mechanizm idzie wstecz, kurz się unosi, szyba się zasklepia, rusza zegar na półce |
| S3 `The Quarter Hour` | 5–6 | P5 `four-asymmetric` (4), P6 `three-cinematic` (3) | Zatrzymane światło, wskazówka na kwadransie, drzwi z dwoma nazwiskami, wybór |
| S4 `We Go Forward` | 7–8 | P7 `four-grid` (4), P8 `two-small-large` (3) | Palec zatrzymuje balans, kurz opada, szyba pęka, „No.” — zasada „idziemy naprzód” |

3. Sprawdź szczegóły scen (pora dnia, cel sceny, stan przed i po) oraz pamięć rozdziału (`chapter.memory` — zmiany postaci i faktów). To one pilnują ciągłości wydarzeń na kolejnych stronach.
4. W **Page editor** możesz poprawić kadrowanie, typ planu (`shotType`), kąt kamery (`cameraAngle`), opis kompozycji, puste miejsce na dymki (`negativeSpace`) i ręczną korektę promptu (`promptOverride`).
5. **Warto dodać:**
   - **Dymki i napisy na stronach:** w paczce nie ma dialogów (0) ani SFX (0), a narracja ma wyłączone wyświetlanie na stronie (`showOnPage: false`). Jeśli chcesz czytać komiks jak zwykły PDF/CBZ, dodaj dymki albo włącz ramki narracyjne (`showOnPage: true`).
   - **Scena z „dwoma nazwiskami” na drzwiach (P5/P8):** generator obrazów ma zakaz rysowania czytelnego tekstu — zaplanuj symbol bez liter (dwie mosiężne tabliczki, rozmyte sylwetki napisu) albo użyj szkicu pomocniczego (`layout guide`) i `promptOverride`.
   - **Sprawdzenie pokrycia fabuły (`Story coverage`):** wykrywa pominięte akapity, powtórzenia oraz rozdziały zajmujące ponad 2,5× więcej lub mniej kadrów niż wynika z tekstu.

---

## 7. Ilustracje (29 kadrów)

*Po co:* generujesz czyste rysunki do każdego kadru — napisy i dymki nakłada się na wierzchu jako osobną warstwę, żeby można je było swobodnie przesuwać i tłumaczyć.

1. *(Opcjonalnie)* W edytorze strony: zakładka **Prompt → Prepare page prompts** (`panel-prompts` v5) pozwala podejrzeć i ręcznie dopracować tekst instrukcji przed rysowaniem.
2. **Wygeneruj obrazy:**
   - cały rozdział naraz: **Generate all missing panels** (na stronie szczegółów rozdziału) lub **Generate chapter** (na liście stron),
   - pojedynczy kadr: zakładka **Prompt → Generate** (`panel-generation` v15).
   - **Co widzi generator (maks. 8 obrazów pomocniczych w ustalonej kolejności):** główna referencja postaci (+ ewentualny strój) → lokacja (lub jej stan) → rekwizyty → styl → szkic układu (`layout guide`) → na końcu poprzedni kadr z tej samej sceny (tylko dla ciągłości sceny).
   - *Oszczędność:* wzorce zostają w pełnej rozdzielczości, ale do dostawców rozliczanych za tokeny (OpenAI, Gemini, OpenRouter) idą lekkie kopie `192×288` px (dla dostawców ryczałtowych jak Meta Muse: `768×1152` px; dla szkicu układu zawsze bezstratny PNG do `1024` px).
3. Wynik: 29 plików ilustracji + 8 gotowych stron złożonych lokalnie z kadrów, ramek i ewentualnych dymków.
4. **Poprawki w Page editor:**
   - przesuwanie i zmiana rozmiaru kadrów, zmiana kształtu wielokąta (**Edit shape** — kadrów się nie obraca; obraca się tylko dymki i SFX), ozdobne krawędzie (falowane, poszarpane, pędzel), przycinanie kadru,
   - na liście stron dodajesz, usuwasz i zmieniasz kolejność stron; w edytorze strony możesz dodawać, duplikować i dzielić **kadry** oraz podmieniać szablon strony,
   - **Versions** (porównywanie wersji obrazka, przywracanie, **Upload artwork** z dysku),
   - **Prompt → Masked edit** (poprawka zaznaczonego fragmentu obrazka bez przerysowywania całości).
5. **Warto dodać:**
   - **Check all panels** (na stronie rozdziału) — automatyczna kontrola obrazów wyłapuje brakującą postać, błędny strój, przypadkowy tekst na rysunku i błędy anatomii. Przy dymkach użyj w zakładce Lettering akcji **Move bubbles off faces** (przesuwa dymki z twarzy).
   - **Szkic układu (`Layout guide`) + `Describe pose`** (w zakładce **Panel**) dla trudnych ujęć dłoni i mechanizmu zegara oraz **Coverage sheet** (siatka 3×3 wariantów kamery).

---

## 8. Narracja i dźwięk (lektor)

*Po co:* nadajesz komiksowi głos do oglądania jako film z lektorem lub audiobook obrazkowy.

1. **Narration → Write narration** (`narration` v6, język `en`): powstaje 29 kwestii, po jednej na kadr (w paczce 17–30 słów/kadr, łącznie 722 słowa). Tekst jest pisany jak głos narratora — bez słów w rodzaju „na tym obrazku”.
2. Popraw tekst, w razie potrzeby podziel lub połącz fragmenty. Pauzy: `350 ms` między kwestiami, `700 ms` między scenami.
3. **Synthesize all missing** (Kokoro `am_adam`, prędkość `1`) → 29 plików WAV (24 kHz mono z przyciętą ciszą). Program zapamiętuje gotowe nagrania — po edycji tekstu dogrywa tylko zmienione zdania.
4. **Warto dodać:**
   - **Narration QA:** uruchom bezpłatne **Run checks** (powtórzenia, rytm, tempo) oraz **Check audio** (cisza, przestery, nagłe przerwy, nierówna głośność), a opcjonalnie płatne sprawdzenie semantyczne (powtórzenia sensu). Następnie w **Timing** sprawdź oznaczenia `long` / `flash` / `still` / `silence` (za długie, migawkowe lub ciche ujęcia).
   - **Słownik wymowy (`Settings → Pronunciation`):** dodaj np. `Halloway` → `HAL-oh-way`, jeśli lektor źle czyta nazwisko. Po zapisaniu zmienione kwestie oznaczają się jako nieaktualne — kliknij ponownie **Synthesize all missing**, żeby je przeliczyć.
   - *Alternatywa:* zamiast syntezatora możesz wgrać własne nagranie przez **Import recording** (wymaga profilu `stt` z usługą Whisper — program sam potnie nagranie na kadry).

---

## 9. Eksporty (komiks do czytania, druk, opcjonalne wideo)

*Po co:* przekształcasz projekt w pliki gotowe do publikacji, druku lub archiwizacji.

1. **Exports — formaty komiksowe:**
   - sekwencja obrazów **PNG / JPG**,
   - **PDF** (wybór rozmiaru strony, marginesów, spadu drukarskiego `bleed`, rozdzielczości DPI, kierunku czytania i ustawień Amazon KDP),
   - **CBZ** (popularny format czytników komiksów z metadanymi `ComicInfo.xml`),
   - **EPUB** (stały układ stron),
   - **Webtoon** (pionowy pasek pocięty na części),
   - **PSD pages** lub **Layered package** (osobne warstwy grafiki i napisów do Photoshopa / Clip Studio Paint).
2. **Druk (`docs/PRINT.md`):** na stronie **Overview** wygeneruj okładkę (**Generate cover**), a w **Exports** użyj **Print cover** oraz **Print preflight** (sprawdza ostrość, ilość farby, fonty, bezpieczne marginesy i pokazuje podgląd kolorów druku CMYK). *W paczce brak okładki i eksportów.*
3. **Wideo z narracją (`docs/VIDEO_EXPORT_REFERENCE.md`):** ponieważ paczka ma gotowe audio, możesz wyrenderować film **Narrated video — panel cut, Ken Burns** (płynne zbliżenia na 29 kadrach, czysta grafika bez dymków) albo **page cut** (całe strony z ewentualnymi dymkami).
4. **Kopia zapasowa i przenoszenie:** **Exports → Full project ZIP package** (`zip_package`) lub **Project JSON** (`project_json`). Import na innej instancji: **Projects → Import project** (jeden projekt na paczkę).

---

## 10. Lista kontrolna odbioru

- [ ] 1 rozdział, 4 sceny, 8 stron (`1600×2400`), 29 kadrów z ilustracją, 29 kwestii narracji z audio, 2 wzorce = **60 zasobów**.
- [ ] Szablony stron: `four-asymmetric` (3), `two-small-large` (2), `four-grid` (2), `three-cinematic` (1).
- [ ] Brak nieprzypisanych kwestii (`unplacedLines`), brak brakujących ilustracji i nieaktualnego audio.
- [ ] Zakładka **Health** pokazuje gotowość do publikacji (bez błędów blokujących).

---

## Podsumowanie: co warto ulepszyć ponad stan paczki

| Obszar | Stan w paczce | Dlaczego warto dodać |
|---|---|---|
| Napisy na stronach | 0 dymków, 0 SFX, narracja ukryta (`showOnPage: false`) | Bez dymków lub ramek tekstowych komiks w PDF/CBZ ma same nieme obrazki |
| Twarz bohatera | tylko wzorzec całej sylwetki (`full_body`) | 13 zbliżeń w 29 kadrach — wzorzec `portrait` lub `multi_angle` ustawiony jako **Primary** poprawia spójność twarzy |
| Strój i rekwizyty | brak obrazka stroju (`outfit`) i rekwizytu `Carriage clock` | Zegar jest w większości kadrów; bez obrazka wzorcowego jego wygląd się zmienia |
| Stany pracowni | 1 stan lokacji | Fabuła przełącza stan *zwykły* i *odmłodzony* (szyba, kurz, zegar kominkowy) |
| Styl i zasady świata | puste `style.references`, puste `worldNotes`, brak **Story bible** | Łatwiej utrzymać spójne kolory i reguły fabuły przy późniejszych poprawkach |
| Napisy na drzwiach (P5/P8) | konflikt z zakazem tekstu w generatorze | Zamień napis na symbol bez liter lub użyj szkicu `layout guide` / `promptOverride` |
| Kontrola jakości | brak wyników `Check all panels`, `Narration QA` i `Story coverage` | Szybko wyłapują błędy rysunku, pominięte wątki i problemy z dźwiękiem |
| Wymowa i publikacja | brak słownika wymowy, okładki, preflightu i eksportów | Niezbędne przed drukiem lub udostępnieniem czytelnikom |

---
**Źródła:** `imports/openmanga-sample-comic/project.json`; `imports/openmanga-samples-master.zip` (`README.md`, `story.json`); dokumentacja w `docs/` (`IMAGE_REFERENCES.md`, `WITHOUT_API_KEYS.md`, `ANSWER_FORMATS.md`, `COSTS.md`, `PROMPT_SYSTEM.md`, `PRINT.md`, `VIDEO_EXPORT_REFERENCE.md`) oraz kod aplikacji (`apps/web`, `apps/api`, `packages/`).
