# OpenManga — Ustawienia projektu (cechy i konsekwencje)

Przewodnik opisuje wszystkie kluczowe ustawienia dostępne podczas tworzenia projektu (**New project**) oraz na stronie **Settings** (*Project settings*) — wyjaśniając **co robią**, **jakie mają realne konsekwencje** dla promptów, kosztów, układu stron, wideo i eksportów oraz **których nie da się później zmienić**.

---

## 🧭 Jak ustawienia nakładają się przy starcie projektu

Kolejność nadpisywania podczas tworzenia projektu (`createProject`):

```mermaid
flowchart TD
    AccountDefaults["1. Domyślne serwera i konta (budżet $5, głos, jakość low)"]
    StartFrom["2. Start from (Blank / Preset produkcji / Własny Template)"]
    WizardFields["3. Pola wybrane ręcznie w kreatorze (Format, Typ, Styl, Kolor)"]
    FormatRules["4. Reguły formatu (np. film 16:9/9:16 lub vertical 800x1200 + autoPlace)"]
    ChannelProfile["5. Channel profile (nakłada głos, logo, branding, reguły YouTube)"]
    ProjectCreated["Gotowy projekt (kopia ustawień bez powiązania na żywo)"]

    AccountDefaults --> StartFrom
    StartFrom --> WizardFields
    WizardFields --> FormatRules
    FormatRules --> ChannelProfile
    ChannelProfile --> ProjectCreated
```

**Kluczowe konsekwencje tej kolejności:**
* **Ręczny wybór w kreatorze wygrywa z presetem** — możesz kliknąć np. `YouTube recap`, a potem zmienić styl albo język.
* **Channel profile nakłada się na samym końcu** — nadpisuje głos lektora, logo (kopiuje obrazek do projektu), kolory/styl napisów i reguły YouTube. Nie jest połączony „na żywo”: późniejsza edycja profilu nie zmienia istniejących projektów.
* **Nowy projekt startuje z limitem budżetu `$5`** (zapisywanym przy tworzeniu, by chronić przed kosztowną pomyłką — właściciel może go zmienić lub usunąć w **Settings**).

---

## 1. 🚀 `Start from` (punkt wyjścia w kreatorze)

Ustawienie decyduje o tym, jak wstępnie wypełnią się pola kreatora i ustawienia kosztowo-produkcyjne.

### Dostępne opcje
1. **`Blank`** — czysty start (`comic`, `manhwa`, `en`, `full_color`, jakość `low`, referencje `all`, tryb `interactive`).
2. **10 wbudowanych presetów produkcji:**

| Preset | Format i kadr | Typ i styl | Kolor | Jakość / referencje / tryb paczek | Docelowy czas i ujęcia |
|---|---|---|---|---|---|
| **YouTube recap, 30 min** | `film` (16:9) | `manhwa` / `manhwa` | pełny kolor | `low` · tylko główni (`main`) · obrazy w paczkach (`images`) | 30 min (`4–8 s`) |
| **YouTube recap, 1 hour** | `film` (16:9) | `manhwa` / `manhwa` | pełny kolor | `low` · `main` · `images` | 60 min (`5–10 s`) |
| **YouTube recap, 2 hours** | `film` (16:9) | `manhwa` / `manhwa` | pełny kolor | `low` · `main` · `images` | 120 min (`5–10 s`) |
| **YouTube recap, 3 hours** | `film` (16:9) | `manhwa` / `manhwa` | pełny kolor | `low` · `main` · `images` | 180 min (`6–12 s`, ~1200 ujęć) |
| **Manga chapters** | `comic` | `manga` / `shonen` | `bw_manga` (RTL) | `medium` · wszyscy (`all`) · od razu (`interactive`) | brak (`null`) |
| **Webtoon episodes** | `vertical` | `webtoon` / `modern-webtoon` | pełny kolor | `medium` · `all` · `interactive` | brak (`null`) |
| **Video ad, 60 s (realistic)** | `film` (16:9) | `illustrated_story` / `realistic` | pełny kolor | `low` · `all` · `interactive` | 1 min (`4–6 s`) |
| **Video ad, 60 s (cartoon)** | `film` (16:9) | `illustrated_story` / `cartoon` | pełny kolor | `low` · `all` · `interactive` | 1 min (`4–6 s`) |
| **Video story, 3 min (anime)** | `film` (16:9) | `manhwa` / `minimal-anime` | pełny kolor | `low` · `main` · `interactive` | 3 min (`4–8 s`) |
| **Economy draft** | `comic` | `manhwa` / `manhwa` | pełny kolor | `low` · `main` · najtańsze paczki (`cheapest`) | brak (`null`) |

3. **Własne zapisane szablony (`Templates`)** — tworzone przyciskiem w **Settings → Production**. Kopiują ustawienia i styl, ale **automatycznie usuwają** miniaturę, logo (`watermark`) i muzykę (`music`), ponieważ te pliki należą wyłącznie do projektu źródłowego.
4. **`Channel profile`** *(pole nad `Start from`)* — warstwa publikacyjna (np. jeden kanał YouTube). Zawiera preset startowy + 11 grup ustawień (jakość, referencje, paczki, `targetRuntime`, głos, prędkość, słownik wymowy, lettering, wideo wraz z własną kopią logo, układ miniatury i reguły YouTube).

**Konsekwencje i odwracalność:** wybór presetu nie blokuje niczego sam w sobie — poza tym, że może ustawić `Format` (ten zablokuje się po wygenerowaniu pierwszych stron).

---

## 2. 📐 `Format` (najważniejsza decyzja — nieodwracalna po zaplanowaniu stron!)

> [!WARNING]
> **Blokada po utworzeniu stron:** Ani `Format`, ani proporcje filmowe `Shot frame` (`16:9` vs `9:16`) **nie mogą zostać zmienione po powstaniu choćby jednej strony** (serwer odrzuca zmianę błędem `409 Conflict`). Różne formaty wymagają zupełnie innego planu ujęć i innych proporcji obrazów.

### Porównanie 4 opcji

| Opcja w kreatorze | Klucz wewnętrzny | Domyślny rozmiar strony | Szablony planowania | Domyślne dymki (`autoPlace`) | Zastosowanie |
|---|---|---|---|---|---|
| **Comic pages** | `comic` | `1600×2400` px, margines `0.03`, odstęp `0.015` | `chapter-outline` / `scene-pages` / `page-planning` (1–5 kadrów/str.) | Wyłączone (`false`) | Komiksy, mangi, PDF/CBZ/EPUB, druk, eksport webtoon |
| **Vertical scroll (manhwa strip)** | `vertical` | `800×1200` px (proporcja `2:3`), margines `0`, odstęp `0` | Planowanie pionowego paska (1 kadr pełnej szerokości na wpis) | **Włączone (`true`)** | Paski webtoon na telefony (między kadrami ustawiasz szew: przerwę, brak przerwy, nałożenie lub przenikanie) |
| **Narrated video (16:9 shots)** | `film` + `16:9` | `1920×1080` px, margines `0`, odstęp `0` | `shot-outline` / `scene-shots` / `shot-planning` (1 ujęcie = 1 strona) | Wyłączone (`false`) | Poziome filmy z lektorem na YouTube (Ken Burns / klipy wideo) |
| **Narrated vertical video (9:16 shots)** | `film` + `9:16` | `1080×1920` px, margines `0`, odstęp `0` | `vertical-shot-outline` / `vertical-scene-shots` / `vertical-shot-planning` | Wyłączone (`false`) | Pionowe filmy Shorts/Reels/TikTok — kadrowane i rysowane pionowo bez przycinania |

### Ukryte konsekwencje formatu w aplikacji
* **Interfejs:** w formacie `film` zakładka boczna **Pages** zmienia nazwę na **Shots**, w **Settings** znikają ręczne pola szerokości/wysokości/marginesów (zastępuje je wybór **Shot frame**), a sekcja własnych układów stron (**Layout library**) jest ukryta w `film` i `vertical`.
* **Dlaczego `vertical` ma bazowo `800×1200` (2:3)?** Każdy dostawca obrazów obsługuje proporcję 2:3 bez zniekształceń — dzięki temu kadry paska nie są sztucznie rozciągane (zróżnicowana wysokość wynika z wysokości poszczególnych stron/szwów).
* **Dlaczego `vertical` włącza `autoPlace: true`?** Kadr ma pełną szerokość ekranu, więc umieszczenie dymków jest przewidywalne, a webtoon bez dialogów traci sens formatu. W `comic` automatyczne dymki są domyślnie wyłączone, by nie zasłaniały wielokadrowych stron (możesz je włączyć w **Settings → Lettering defaults** lub nałożyć później przez **Letter from plan**).
* **Domyślny eksport wideo:** wybranie `film-9:16` automatycznie ustawia `video.output.aspect = "9:16"` (1080p), więc eksport MP4 od razu wychodzi w pionie.

---

## 3. 📚 `Project type` (typ publikacji — nie tylko etykieta!)

Wielu użytkowników traktuje to pole jak zwykłą kategorię katalogową. W rzeczywistości **`Project type` wpływa na trzy mechanizmy**:

1. **Domyślny kierunek czytania** *(gdy `Reading direction` = `Default for type`)*:
   * `manga` → **Right to left (`rtl`)**
   * `webtoon` → **Vertical (`vertical`)**
   * `manhwa`, `comic`, `illustrated_story` → **Left to right (`ltr`)**
2. **Domyślny styl graficzny** *(gdy nie wybrano jawnie stylu)*:
   * `webtoon` → `modern-webtoon`, `manga` → `shonen`, pozostałe → `manhwa`.
3. **Dyrektywa kompozycji i kreski w KAŻDYM prompcie obrazowym (`FORMAT_DIRECTIVES`)** oraz kontekst analizy tekstu:
   * **`manhwa`** — dopracowany styl cyfrowy, miękkie gradienty, filmowe kadrowanie.
   * **`manga`** — japońska strona mangowa, ekspresyjny tusz, walory pod rastry (screentones), inscenizacja od prawej do lewej.
   * **`webtoon`** — proste, czytelne na telefonie kompozycje z dużą ilością pustej przestrzeni (`negative space`).
   * **`comic`** — zachodni komiks, mocny kontur tuszem, nasycone plamy barwne, dynamiczne kąty.
   * **`illustrated_story`** — ilustracja książkowa / bajkowa, malarska, miękkie krawędzie, spokojna inscenizacja.

**Wyjątek:** jeśli styl graficzny to **`Realistic`** (`photoreal: true`), dyrektywa `Project type` zostaje zastąpiona fotorealistyczną kinematografią aktorską (`live-action film`), żeby nie wymuszać rysunkowego wyglądu.

**Odwracalność:** można zmienić w dowolnym momencie w **Settings → General** — zmiana działa wyłącznie na kolejne analizy i nowo generowane obrazy.

---

## 4. 🎨 `Default art style` i `Custom style notes` (kierunek artystyczny)

Każdy z **12 wbudowanych stylów** wstrzykuje do sekcji `PROJECT ART DIRECTION` promptu obrazowego aż 12 konkretnych parametrów (kreska, polityka koloru, cieniowanie, poziom detalu, rysowanie twarzy, tła, efekty ruchu, kontrast, rastry, światło, wykluczenia `Avoid`).

### 12 wbudowanych stylów

| Styl | Charakterystyka | Ważna uwaga / konsekwencja |
|---|---|---|
| **Manhwa** | Współczesny cyfrowy styl koreański, cienka kreska, dwutonowe cieniowanie, kinowe światło kontrowe | Bardzo uniwersalny domyślny wybór dla kolorowych historii i filmów |
| **Modern Webtoon** | Żywe barwy, grubszy kontur zewnętrzny, uproszczone tła, wysoka czytelność w małym rozmiarze | Zoptymalizowany pod ekrany telefonów |
| **Shonen Manga** | Dynamiczny tusz, kreskowanie, klasyczne rastry (screentones), mocne linie ruchu | Domyślnie nastawiony na czerń i biel (zobacz niżej regułę konfliktu z kolorem) |
| **Seinen Manga** | Realistyczna anatomia, cienkie piórko, szczegółowe tła, przygaszony nastrój | Wysoki poziom detalu; dobrze znosi poważne tematy |
| **Shojo Manga** | Delikatna kreska, duże świetliste oczy, kwiaty/iskierki w tle, miękki kontrast | Najlepszy do emocjonalnych, romantycznych scen |
| **Dark Fantasy** | Szorstki tusz, ciężki światłocień (`chiaroscuro`), przytłumione kolory z akcentami czerwieni/złota | Bardzo wysoki kontrast, tekstury ziarna i mgły |
| **Action** | Mocne skróty perspektywiczne, twarde cienie, linie prędkości i odłamki | Silny dynamizm — mniej naturalny w spokojnych dialogach |
| **Romance** | Ciepłe pastele, miękkie gradienty, światło złotej godziny, delikatna kreska | Świetny także do ciepłych bajek i historii obyczajowych |
| **Horror** | Nerwowa, nierówna kreska, głębokie cienie, winieta, zimna lub monochromatyczna paleta | Ekstremalny kontrast i niepokojące dolne oświetlenie |
| **Minimal Anime** | Proste linie, płaskie kolory, pojedynczy cień, czytelne kształty | Szybki, czysty styl o niskim szumie wizualnym |
| **Cartoon** | Zaokrąglone kontury, nasycone płaskie barwy, wyrazista mimika (wyklucza fotorealizm i rastry) | Styl nowoczesnej kreskówki 2D / animowanego spotu |
| **Realistic** | **Tryb specjalny (`photoreal: true`):** brak konturów, wygląd kadrów z filmu aktorskiego | Usuwa z promptów wszystkie słowa o komiksie/rysunku; w trybie czarno-białym wymusza **czarno-białą fotografię** zamiast tuszu i rastrów |

### Ważne interakcje i edycja po utworzeniu
* **`Color mode` zawsze wygrywa ze stylem:** jeśli połączysz styl monochromatyczny (np. `Shonen Manga` lub `Seinen Manga`) z `Full color`, kompilator promptu automatycznie **usuwa** sprzeczne linijki o czerni/bieli i rastrach, by generator nie dostawał sprzecznych rozkazów.
* **`Custom style notes`** dopisuje Twoją własną instrukcję (`Project-specific style: ...`) na końcu sekcji artystycznej.
* **Gdzie zmieniać później:** stylu nie edytuje się w **Settings** — po utworzeniu projektu zarządzasz nim (wraz z obrazkami referencyjnymi stylu `style_reference` i wersjonowaniem) w zakładce **World → Style**.

---

## 5. ⚙️ Pozostałe ustawienia w `Settings` (cechy i konsekwencje)

### A. Sekcja `General`
* **`Language`** *(kod języka, np. `en`, `pl`)* — określa język analizy historii, nazw/opisów, planowania dialogów i pisania narracji.
* **`Reading direction`** *(`ltr`, `rtl`, `vertical`)* — ma cztery konkretne konsekwencje:
  1. automatycznie **odbija lustrzanie** układy stron (wbudowane i własne) przy `rtl`,
  2. ustala kolejność czytania kadrów na stronie (wpływa na kolejność narracji, wideo i kompozycji),
  3. ustawia stronę startową dymków,
  4. w eksporcie **PDF do druku** włącza oprawę od prawej do lewej (RTL).
* **`Color mode`** *(`full_color`, `grayscale`, `bw_manga`)* — dodaje twardą dyrektywę koloru do promptów obrazowych (wygrywa z kolorem presetu stylu) oraz steruje kontrolą spójności palety (`palette`).
* **`Author`** — nazwisko/pseudonim trafiające na generowaną okładkę książki.

### B. Sekcja `Pages & generation` / `Shots & generation`
* **`Default page width / height / margin / gutter`** *(tylko `comic` i `vertical`)* — domyślne wymiary nowo tworzonych stron (w pikselach i ułamkach strony: margines `0–0.2`, odstęp `0–0.1`). Zmiana nie przebudowuje wstecz już utworzonych stron.
* **`Panel generation quality`** *(`low` / `medium` / `high`)* — bezpośrednio wpływa na koszt i ostrość detalu. **`Low` to zalecany standard** do całego projektu (kilkukrotnie tańszy); pojedyncze kluczowe kadry można przerysować wyżej.
* **`Budget cap (USD)`** *(tylko właściciel projektu)* — twardy bezpiecznik kosztów (liczony z estymowanego zużycia). Po osiągnięciu progu nowe zadania zatrzymują się z pytaniem o zgodę. Puste pole = brak limitu.
* **`Reference derivative max width / height`** *(domyślnie `192×288` px)* — określa rozmiar lekkiej kopii wzorców wysyłanej w żądaniach do dostawców rozliczanych tokenowo (OpenAI, Gemini, OpenRouter). Oryginały referencji zawsze zostają w pełnej rozdzielczości. *(Wyjątki: dostawcy ryczałtowi jak Meta Muse dostają `768×1152` px, a szkic `layout guide` zawsze idzie jako bezstratny PNG do `1024` px).*

### C. Narracja, wymowa i webtoon
* **`Narration voice` i `Narration speed` (`0.5–2.0×`)** — domyślny głos i tempo syntezy mowy.
  > [!IMPORTANT]
  > Lokalny darmowy syntezator **Kokoro** obsługuje wyłącznie języki `en-us`, `en-gb`, `es`, `fr-fr`, `it`, `pt-br`, `hi` — **nie obsługuje języka polskiego (`pl`)**. Dla projektów po polsku użyj chmurowego TTS (**OpenAI**, **Gemini**, **ElevenLabs**) albo wgraj własne nagranie mikrofonem (**Import recording** + Whisper).
* **`Narration words per panel` (`5–80`, dom. `21`)** — docelowa długość jednej kwestii (ok. 21 słów ≈ 6 s mowy). Nadpisywana, gdy ustawisz `Target runtime`.
* **`Pause after narration` (`350 ms`) i `Pause at scene/chapter end` (`700 ms`)** — długość ciszy po każdym segmencie i na granicach scen/rozdziałów (wpływa na rytm montażu wideo).
* **`Narration style`** *(do 500 znaków)* — stała wskazówka stylu głosu narratora (np. czas, osoba, ton), dołączana przy pisaniu narracji każdego rozdziału.
* **`Pronunciation` (słownik wymowy, maks. 500 haseł)** — zamienia zapis na formę fonetyczną **wyłącznie w tekście wysyłanym do syntezatora mowy** (napisy `.srt`, tekst narracji i dymki zachowują poprawną pisownię). Zapisanie zmian oznacza jako nieaktualne wyłącznie zmienione segmenty — trzeba potem kliknąć **Synthesize all missing**.
* **`Webtoon width / panel gap / max chunk height`** — parametry eksportu pionowego paska (szerokość `320–2000` px, odstęp między kadrami `0–1000` px, maksymalna wysokość pojedynczego pociętego pliku `1000–40000` px).

### D. `Target runtime` (budżet długości filmu)
* Pola: `minutes` (`1–600`), `wordsPerMinute` (`80–260`, dom. `150`), `minShotSeconds` (dom. `4`), `maxShotSeconds` (dom. `8`).
* **Konsekwencje:** gdy jest włączone, planowanie rozdziałów wylicza docelową liczbę stron/ujęć proporcjonalnie do długości tekstu źródłowego, generator narracji dostaje wyliczoną liczbę słów na ujęcie, a strona **Exports** podpowiada `minShotSeconds` jako minimalny czas klatki.

### E. `Layout library` i `Page and panel edges`
* **`Layout library`** *(tylko `comic`, maks. 30 układów w projekcie)* — własne szablony siatki (1–5 kadrów), z których korzysta planowanie i przeukładanie stron; automatycznie odbijane przy zmianie `ltr`/`rtl`.
* **`Page and panel edges`** *(`straight`, `wavy`, `torn`, `rough`, `brush`, `burnt` + parametr głębokości `size` `0–1`)* — ozdobne obramowanie stron i kadrów. W PDF/obrazach rysowane na papierze, a w wideo strona jest wycinana wzdłuż tej krawędzi nad rozmytym tłem. Pojedynczy kadr może nadpisać ramkę na swojej zakładce **Panel**.

### F. `Video` oraz `Thumbnail & YouTube text`
* **`Fade to black at scene breaks`** — 0,5 s ściemnienia i rozjaśnienia między scenami (pojedyncze ujęcie może to wymusić lub wyłączyć).
* **`Logo watermark`** — własny plik graficzny projektu w wybranym rogu (przezroczystość `5–100%`, szerokość `3–40%` ekranu).
* **`Music bed`** — zapętlony podkład audio projektu z regulacją głośności (`0–1`, dom. `0.25`) i opcją **`duck`** (automatyczne ściszanie muzyki, gdy mówi lektor).
* **`Intro card`, `Outro card`, `Chapter cards`** — plansze tytułowe (`1–15 s`, dom. `3 s`) na początku, końcu i przed rozdziałami w wideo całego projektu.
* **`Export frame` i `Export resolution`** — domyślne proporcje (`16:9`, `9:16`, `1:1`) i rozdzielczość (`720p`, `1080p`, `1440p`) dla eksportów wideo (Shorts są zawsze `9:16`).
* **`Thumbnail headline side`** *(`left` / `right`)* — każe generatorowi zostawić wybraną stronę miniatury pustą na tytuł nakładany przez aplikację.
* **`YouTube rules`** — własne reguły tytułów, szablon opisu z `{placeholderami}` oraz stałe tagi doklejane do każdego pakietu YouTube.

### G. `Production` (koszty masowe i szablony)
* **`References to generate in bulk` (`referencePolicy`)**:
  * `All` — generuje wzorce dla wszystkich wykrytych postaci, lokacji i rekwizytów.
  * `Main cast and recurring places only` (`main`) — pomija postacie epizodyczne oraz miejsca i rekwizyty występujące w mniej niż 2 kadrach (wyraźnie obniża koszt dużych projektów).
* **`Production runs spend` (`batchPolicy`)**:
  * `Everything now` (`interactive`) — pełna cena, natychmiastowe wykonanie.
  * `Text now, images in batches` (`images`) — tekst od razu, obrazy w paczkach wsadowych (ok. **50% taniej**, czas oczekiwania do 24 h).
  * `Text in batches, images now` (`hybrid`) — odwrotnie.
  * `Everything in batches (cheapest)` (`cheapest`) — wszystko w paczkach.
  > [!NOTE]
  > Paczki wsadowe (batch) działają **wyłącznie dla kluczy OpenAI i Google**. Dostawcy bez API wsadowego (DeepSeek, Meta, OpenRouter) zawsze uruchamiają zadania natychmiast, niezależnie od wybranej opcji.

### H. `Lettering defaults` (domyślny wygląd dymków i SFX)
* **`Auto-place` (dodawanie dymków przy planowaniu rozdziału):**
  * **Włączone:** plan rozdziału od razu stawia dymki, ramki narracji i SFX na stronie, a prompty obrazowe rezerwują na nie puste miejsce.
  * **Wyłączone:** strony mają czyste ilustracje, ale tekst dialogów i SFX **nie ginie** — możesz go nałożyć później jednym kliknięciem (**Editor → Lettering → Letter from plan**), a narracja audio nadal się generuje.
* **`Auto-fit` i `Max box width` (`10–100%`)** — automatyczne dopasowanie rozmiaru dymka do tekstu.
* **Style 6 typów dymków** (`Speech`, `Thought`, `Shout`, `Whisper`, `Narration / caption`, `System box`) oraz **SFX** — font (`Comic Neue`, `DejaVu Sans`), rozmiar w pikselach strony, interlinia, margines wewnętrzny, wyrównanie, kolory i obrys. Zmiany dotyczą **nowych** elementów (istniejące zaktualizujesz zbiorczo w edytorze: *Lettering → Default styles*).

### I. Zabezpieczenia dostępne wyłącznie dla właściciela projektu (`Owner-only`)
* **`Visual checks (vision QA)` (`consistencyCheck`)** — automatyczna kontrola każdego nowego kadru modelem wizyjnym (np. `gpt-5-mini`, Claude, Gemini, Meta Muse) w jednym dodatkowym zapytaniu.
  * Obejmuje **13 kryteriów** (domyślnie aktywne jako `Flag only`: `Cast and headcount`, `Identity`, `Outfit`, `Stray text`, `Faces under lettering`; pozostałe 8 — `Props`, `Location`, `Expression`, `Pose (strict guide)`, `Framing`, `Anatomy`, `Style drift`, `Palette drift` — są domyślnie `Off`).
  * Tryby reakcji: `Off`, `Flag only` (tylko oznacza błąd), `Regenerate once` (jedna automatyczna poprawka), `Regenerate up to budget` (poprawki do limitu `autoFixBudgetUsd`, dom. `$2`). Kryterium `Faces under lettering` działa wyłącznie w trybie `Flag only` (naprawia się przesunięciem dymka, nie przerysowaniem obrazka).
* **`Content filter fallback`** — gdy filtr treści dostawcy zablokuje kadr, aplikacja ponawia go **jeden raz** na drugim wskazanym Twoim kluczu i oznacza kadr jako *„needs review”* (bo styl może minimalnie odbiegać). Nie uruchamia się przy zwykłych awariach sieciowych — wyłącznie przy blokadzie filtra treści.
* **`Storage` (polityka dyskowa)** — cogodzinne czyszczenie wyłącznie plików zbędnych/odtwarzalnych (`render_cache`, `export`, starsze `panel_version`, nieużywane `audio_take`, `trash`, `prompt_reference`) po przekroczeniu wieku (`maxAgeDays` / `kindAges`) lub limitu `capGb`. **Nigdy nie usuwa** aktywnych ilustracji, zatwierdzonych prac, referencji, uploadów ani aktywnego audio. *Uwaga:* przekroczenie `capGb` **blokuje** nowe generacje i eksporty do czasu zwolnienia miejsca.
* **`Danger zone`** — **Archive** ukrywa projekt z listy bieżących (bez utraty danych); **Move to trash** przenosi do kosza z możliwością przywrócenia z pulpitu.

---

## 🧭 Szybka ściągawka: co można zmienić później, a czego nie

| Ustawienie | Czy można zmienić po starcie? | Zasięg zmiany |
|---|---|---|
| `Format` oraz `Shot frame` (`16:9` / `9:16`) | ❌ **Nie**, po utworzeniu choćby 1 strony | Cała geometria, planowanie i eksport |
| `Start from` / `Channel profile` | ⚠️ Jednorazowa kopia przy tworzeniu (profil można zaaplikować ponownie) | Nadpisuje tylko wybrane klucze |
| `Project type`, `Color mode`, `Language`, `Reading direction` | ✅ Tak (w **Settings → General**) | Działa na przyszłe analizy, plany, prompty i eksporty |
| `Default art style` / `Custom style notes` | ✅ Tak (w **World → Style**, nie w Settings) | Tworzy nową wersję stylu dla przyszłych obrazów |
| `Image quality`, `Batch policy`, `Reference policy`, `Budget`, `Visual checks` | ✅ Tak (w **Settings**, budżet/QA tylko właściciel) | Działa od następnego zadania |
| `Pronunciation` (słownik wymowy) | ✅ Tak (w **Settings → Pronunciation**) | Oznacza zmienione segmenty audio jako nieaktualne (wymaga **Synthesize all missing**) |

---
**Źródła w kodzie:** `apps/web/src/features/dashboard/NewProjectWizard.tsx`, `apps/web/src/features/project/SettingsPage.tsx`, `apps/web/src/features/project/VideoSettings.tsx`, `apps/web/src/features/project/StorageSection.tsx`, `apps/api/src/routes/projects.ts`, `packages/schemas/src/editor.ts`, `packages/domain/src/presets.ts`, `packages/domain/src/styles.ts`, `packages/prompts/src/image-templates.ts`, `services/kokoro/app.py`.
