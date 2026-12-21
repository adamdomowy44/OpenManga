# Story Bible, persony i łuk rozdziałów — szablon dla książki adaptowanej na komiks

**Cel:** jedno źródło prawdy dla książki → komiksu (OpenManga: `comic`, `film` lub `vertical`).
**Zasada nadrzędna:** bible zapisuje tylko to, co książka **już** ustanowiła. Pomysły i „może” trzymaj osobno jako `PLAN`. Każdy fakt ma numer rozdziału, w którym stał się prawdą. Nie rozwadniaj: **krótka, aktualizowana bible bije ogromną, porzuconą**.

> Przykłady poniżej pochodzą z sample `The Backward Hour` (OpenManga). Dla powieści wielorozdziałowej powtarzasz **sekcję 6** dla każdego rozdziału, a tabelę faktów/stanów uzupełniasz wraz z pisaniem.

---

## 1. Karta książki i adaptacji

| Pole | Co wpisać | Przykład (`The Backward Hour`) |
|---|---|---|
| Tytuł roboczy / seria | tytuł, tom, status | `The Backward Hour`, one-shot |
| Gatunek / ton | główny + subgatunek, 3–5 przymiotników | dramat obyczajowy z elementem fantastyki; ciepły, cichy, napięty |
| Logline | 1 zdanie: bohater + konflikt + stawka | Zegarmistrz naprawia zegar chodzący wstecz, a sklep zaczyna się odmładzać. |
| Premisa | 2–3 zdania bez spoilerowania finału | Tomas od 11 lat prowadzi sam warsztat ojca. Bezimienny zegar cofa czas w sklepie; Tomas musi wybrać, czy pozwolić mu biec. |
| Pytanie centralne | o co naprawdę toczy się gra | Czy wolno cofnąć czas, żeby odzyskać kogoś? |
| Tematy / motywy | 3–5 tematów + powtarzające się obrazy | żałoba, wybór, „do przodu”; kurz, pęknięcie szyby, zegary |
| Obietnica dla czytelnika | co czytelnik dostanie i w jakim tonie | jeden zamknięty epizod, cichy zwrot, bez epickiej bijatyki |
| Narracja / czas | POV, czas gramatyczny, rama czasowa | 3. osoba, przeszły, jeden poranek + retrospekcja 11 lat |
| Format docelowy | `comic` / `film` 16:9 / `film-9:16` / `vertical` | `comic`: strony 1600×2400, `full_color`, `ltr`, styl `manhwa` |
| Długość docelowa | rozdziały / strony / panele / minuty | 1 rozdział, 8 stron, 29 paneli; narracja ~3:51 |
| Ograniczenia | treść, wiek, zakazy, budżet, limit znaków | bez tekstu w obrazie; brak przemocy; budżet $5 |

**Kierunek artystyczny (2–4 zdania):** preset (`manhwa`), linia (thin, tapered), kolor (restrained saturation, soft gradients), światło (warm bench lamp + cool window daylight), czego unikać (photoreal, 3D render, tekst, watermark). W OpenManga: `World → Style → Art direction` + opcjonalna referencja stylu.

---

## 2. Kanon: reguły, fakty, tajemnice

Trzymaj osobno:

- **`fixed`** — twarda reguła, której żaden plan, panel ani linia nie mogą złamać.
- **`visual`** — fakt, który może i musi trafić do promptu obrazu (wygląd, obrażenia, strój, przedmiot).
- **`secret`** — prawda znana autorowi, ujawniona czytelnikowi dopiero w rozdziale `X`; do tego czasu postacie jej „nie wiedzą”.

| ID | Rodzaj (`kind`) | Temat (`subject`) | Fakt / reguła | Od–do rozdz. | `fixed` | `visual` |
|---|---|---|---|---|---|---|
| R1 | `rule` | — | Cofanie czasu obejmuje wyłącznie wnętrze `Halloway & Son Clock Repair`. | 1–∞ | tak | nie |
| R2 | `object` | `Carriage clock` | Mosiężny zegar kieszonkowy-zegar powozowy: mieści się w jednej dłoni, dekiel na 3 śrubki, mechanizm chodzi w lewo. | 1–∞ | tak | tak |
| R3 | `place` | `Halloway & Son Clock Repair` | Pęknięcie szyby jest obecne na początku i na końcu; zasklepia się tylko w „cofniętej godzinie”. | 1–∞ | tak | tak |
| R4 | `object` | `Mantel clock` | Zegar kominkowy stoi martwy od 11 lat; ożywa tylko w cofniętej godzinie. | 1–∞ | tak | tak |
| S1 | `secret` | `Tomas Halloway` | Od 11 lat pracuje sam; ojciec nie żyje / odszedł. Ujawnienie: scena 4. | 1 | nie | nie |

**Pytania otwarte (poza kanonem):** czy zegar wróci? kto go przysłał? — dopóki książka nie odpowiada, to `PLAN`, nie fakt.

**W OpenManga (Bible → wnioski / `facts` + `states`):** każdy wpis ma `kind`, `subject`, `text`, `fromChapter`/`untilChapter`, `fixed`, `visual`. Minimalny przykład do wklejenia:

```json
{
  "facts": [
    { "kind": "rule", "subject": "", "text": "Cofanie czasu obejmuje wyłącznie wnętrze sklepu.", "fixed": true, "visual": false, "fromChapter": 1 },
    { "kind": "object", "subject": "Carriage clock", "text": "Mosiężny, mieści się w jednej dłoni, dekiel na 3 śrubki, mechanizm chodzi w lewo.", "fixed": true, "visual": true, "fromChapter": 1 }
  ]
}
```

---

## 3. Świat: lokacje, rekwizyty, pojęcia

### Lokacja — karta

| Pole | Co wpisać | Przykład |
|---|---|---|
| Nazwa | nazwa jak w książce | `Halloway & Son Clock Repair` |
| Rodzaj | 3–5 słów | small shop interior |
| Architektura / układ | 1–2 zdania o planie i wejściach | wąski sklep na parterze, pressed-tin ceiling, wysokie okno nad blatem, regały z zegarami po bokach |
| Paleta / światło / atmosfera | kolory, źródła światła, nastrój | warm browns, brass, cream plaster, deep green wall; lampa warsztatowa + chłodne światło okna; cicho, gęsto od tykania |
| `keyFeatures` | 3–5 rzeczy, które muszą być widoczne | długi blat pod oknem, ściany zegarów, mosiężna lampa, pęknięcie szyby |
| `immutableTraits` | 4–6 cech rozpoznawalnych z dystansu | tall street window, walls of clocks, pressed-tin ceiling, one deep green wall |
| Stany w czasie | nazwa, kiedy obowiązuje, co się zmienia, referencja | `ordinary`: pęknięta szyba, kurz, martwy mantel clock; `un-aged`: szyba cała, kurz unosi się, mantel clock chodzi |

W OpenManga: `World → Locations` (`location`, `location_panorama`, `location_sheet`) oraz **location states** z własną referencją — szczególnie gdy miejsce zmienia wygląd w trakcie historii.

### Rekwizyt — karta

| Pole | Co wpisać | Przykład: `Carriage clock` |
|---|---|---|
| Wygląd | rzeczownik + materiał + kolor + skala + charakterystyczny detal | mały mosiężny zegar powozowy, szklany dekiel, 3 śrubki z tyłu, biała tarcza bez czytelnych cyfr |
| Funkcja / reguły | co robi, czego nie robi, kto go użył | chodzi w lewo; cofa czas tylko w sklepie; nie mówi |
| Kto ma / gdzie jest | rozdział/scena → właściciel/miejsce | od rozdz. 1: na blacie, potem w rękach Tomasa |
| `visual` | czy trafia do promptów obrazu | tak |
| Typ referencji | `prop` (jeden widok) / `prop_multi_angle` | `prop_multi_angle` (dekiel, mechanizm, profil) |

Dodaj też osobne karty dla powtarzalnych „cichych bohaterów”: `Mantel clock`, `window crack`, `shop door with two names`. **Nie wymagaj czytelnego tekstu na obrazie** — litery, szyldy i numery to warstwa letteringu albo symboliczne rekwizyty (dwie mosiężne tabliczki bez napisów).

---

## 4. Persony (Character Bible)

### 4.1 Szablon persony

**A. Fabuła i głos** (do planowania, narracji, dialogów):

- rola (`protagonist` / `antagonist` / `supporting` / `minor`), aliasy, pierwsze pojawienie się
- **chce** (cel zewnętrzny), **potrzebuje** (ukryta potrzeba), **boi się**, **skrywa**, **flaw**
- łuk jednym zdaniem: od czego → do czego
- relacje: kto jest kim dla kogo (i jak się zmieniają)
- głos: słownictwo, tempo, tiki, czego nigdy nie mówi; wiedza: co wie i od którego rozdziału

**B. Wygląd — pola OpenManga `CharacterBible`** (do generacji referencji i paneli):

`genderPresentation`, `ageRange`, `height`, `build`, `faceShape`, `skinTone`, `eyes`, `eyebrows`, `nose`, `mouth`, `hair`, `facialHair`, `distinctiveFeatures[]`, `wardrobe` (domyślny outfit z kolorami i materiałami), `outfitVariants[]`, `accessories[]`, `weapons[]`, `props[]`, `personality`, `visualMannerisms`, `defaultExpression`, `immutableTraits[]` (3–6 **widocznych** cech), `summary`.

> `immutableTraits` = tylko to, co widać na obrazku („grey eyes”, „burn scar on left hand”). Charakter, wiedza i relacje idą do `personality`/planowania — nigdy do promptu obrazu.

### 4.2 Przykład wypełnionej persony — Tomas Halloway

| Pole | Wartość |
|---|---|
| Rola / łuk | protagonista; od „rutyna i tłumiony żal” → „świadomy wybór: do przodu” |
| Chce / potrzebuje / boi się / skrywa | chce naprawić zegar; potrzebuje pogodzić się ze stratą; boi się nadziei; skrywa, że sklep nosi dwa nazwiska tylko we wspomnieniu |
| Głos | metodyczny, suchy, zdania krótkie; „No.”; „We go forward. That is the entire job.” |
| `genderPresentation` / `ageRange` | man / late thirties |
| `build` / `height` | lean and wiry, slightly stooped from bench work / average height |
| `faceShape` / `skinTone` | narrow, square jaw, hollow cheeks / light olive |
| `eyes` / `eyebrows` | deep-set grey eyes, fine lines at corners / straight, dark, heavy |
| `nose` / `mouth` | straight, slightly long, once broken / thin, pressed in concentration |
| `hair` / `facialHair` | dark brown, short, pushed back, greying at temples / 3–4 day dark stubble |
| `distinctiveFeatures` | pale burn scar across back of left hand; ink-stained right index finger |
| `wardrobe` (Default) | charcoal work apron with many pockets over rolled-sleeve cream shirt, dark trousers, brown leather boots |
| `outfitVariants` | (opcjonalnie) `Shop coat` — np. ciemny płaszcz na wyjścia; w sample brak |
| `accessories` / `props` | watchmaker's loupe on forehead; thin steel wristwatch worn face-inward / fine brass tweezers |
| `personality` | methodical, dry, unsentimental in speech and deeply sentimental in fact |
| `visualMannerisms` / `defaultExpression` | keeps both hands flat on bench when thinking / calm, attentive, faintly tired |
| `immutableTraits` | `male`, `grey eyes`, `short dark hair greying at temples`, `dark stubble`, `loupe on forehead`, `charcoal apron`, `burn scar on left hand` |
| `summary` | A careful, tired clockmaker running his father's shop alone for eleven years. |

**Persona drugoplanowa — mini-szablon:** `Name / rola / pierwszy rozdział / 1 zdanie celu / 1 widoczny hook (np. „zawsze w zielonym szaliku”) / relacja do protagonisty / sekret + rozdział ujawnienia / głos`. Dla postaci z jednym kadrem wystarczy; nie twórz pełnej bible dla tłumu.

### 4.3 Stany postaci w czasie (OpenManga `states`)

| Postać | `kind` | Stan | Od rozdz. / sceny | Do rozdz. | `outfit` |
|---|---|---|---|---|---|
| Tomas Halloway | `outfit` | charcoal apron, cream rolled-sleeve shirt, dark trousers | 1 / 1 | ∞ | `Default` |
| Tomas Halloway | `item` | fine brass tweezers przy blacie | 1 / 1 | ∞ | — |
| Tomas Halloway | `knowledge` | wie, że zegar chodzi wstecz | 1 / 2 | ∞ | — |

Rodzaje: `injury`, `look`, `outfit`, `item`, `location`, `rank`, `knowledge`, `other`. Późniejszy `look`/`outfit`/`location`/`rank` zastępuje wcześniejszy; pozostałe trwają do `untilChapter`. **Zapisuj stan na rozdział/scenę, nie „na koniec książki”.**

---

## 5. Łuk całej książki (jedna tabela)

| Akt | Rozdziały | Obietnica | Napięcie rośnie, bo… | Punkt zwrotny | Zmiana bohatera | Hook |
|---|---|---|---|---|---|---|
| I | 1 (sc. 1–2) | zwykły poranek w warsztacie | zegar tyka w złą stronę | mechanizm chodzi wstecz | ciekawość → niepokój | otwiera dekiel |
| II | 1 (sc. 2–3) | cofanie czasu może być darem | kurz, szyba, mantel clock, wspomnienie | „quarter hour” = wtorek sprzed 11 lat | niepokój → pokusa | ręka nad mechanizmem |
| III | 1 (sc. 4) | wybór należy do Tomasa | konsekwencja odmowy | palec blokuje balance wheel | pokusa → decyzja | „We go forward.” |

**Wątki i setup/payoff:** tabela `Wątek | Otwarcie (rozdz.) | Rozwinięcie | Payoff (rozdz.) | Status`. Np. `dwa nazwiska na drzwiach` → otwarte w rozdz. 1, payoff w rozdz. 1 (wspomnienie). Powieść wielotomowa: jedna tabela na tom + `Series canon` (co musi zostać prawdą między tomami).

---

## 6. Łuk rozdziałów

### 6.1 Karta rozdziału — szablon

| Pole | Co wpisać | Mapowanie OpenManga |
|---|---|---|
| Numer / tytuł / źródło | rozdział książki, zakres stron | `storyRevisions` |
| POV / czas / miejsce | kto patrzy, kiedy, gdzie | scena: `time`, `weather`, `locationKey` |
| Obietnica rozdziału | 1 zdanie: co czytelnik ma poczuć/odkryć | `purpose` sceny |
| Streszczenie | 3–5 zdań: co się zmienia | `chapterSummary` |
| Stan otwarcia → zamknięcia | co jest prawdą na starcie i na końcu | `openingState` / `closingState` |
| Zmiany postaci / miejsc | „kto: co się zmieniło” | `characterStateChanges`, `locationStateChanges` |
| Ujawnione fakty | czego dowiaduje się czytelnik | `revealedFacts` |
| Beaty scen | 4–8 beatów na scenę, każdy zmienia informację/emocję | `beats[]` |
| Nowe elementy | nowe postacie/miejsca/rekwizyty/pojęcia | nowe wiersze w sekcjach 3–4 |
| Wątki | co otwarte, co zamknięte | tabela z sekcji 5 |
| Hook końcowy | obraz ostatniego panelu / pytanie | ostatni beat + strona |
| Adaptacja | `Cut` / `Keep` / `Visualize`, ile stron/paneli | plan stron i paneli |
| Continuity | notatki, stan początkowy/końcowy scen | `continuityNotes`, `initialState`, `finalState`, `continuityDeltas` |

### 6.2 Przykład — rozdział 1 `The Backward Hour` (4 sceny)

| Scena | Streszczenie | Stan otwarcia → zamknięcia | Kluczowe beaty | Ujawnione fakty |
|---|---|---|---|---|
| S1 `No Note, No Owner` | poranek, paczka bez nadawcy, pierwsze „wrong way” | zwykły poranek → zegar na blacie, śrubki poluzowane | paczka; blaty; dźwięk; otwieranie | zegar przyszedł bez notatki; tyka w lewo |
| S2 `The Case Opens` | mechanizm wstecz, kurz, szyba, mantel clock, quarter hour | ciekawość → niepokój | escapement; czysty mechanizm; kurz; szyba; mantel clock | cofanie czasu obejmuje sklep; zegar był czysty |
| S3 `The Quarter Hour` | wspomnienie wtorku sprzed 11 lat i świadomość wyboru | niepokój → pokusa | światło; wskazówka; drzwi z dwoma nazwiskami; pamięć | sklep miał dwa nazwiska; była druga osoba |
| S4 `We Go Forward` | palec blokuje balance wheel; świat wraca; „No.” | pokusa → decyzja | palec; kurz opada; szyba pęka; „We go forward.” | Tomas wybiera czas do przodu |

**Cut / Keep / Visualize — praktycznie:**
- `Keep` (jako narracja): „Tomas repaired four thousand clocks…” → jedna linia narracji + rutynowy kadr przy blacie.
- `Visualize`: „the room begins to un-age” → kurz unsiący się, szyba zasklepiająca się, mantel clock chodzący; bez tłumaczenia w dialogu.
- `Cut`: powtórzone wyjaśnienia wewnętrzne; „He could let it run” → dłoń zawieszona nad mechanizmem, nie akapit.

### 6.3 Log rozdziałów (dla książki)

| Rozdz. | Tytuł | Co się zmienia (1 zdanie) | Nowe fakty | Wątki: otwiera / zamyka | Hook ostatniej strony |
|---|---|---|---|---|---|
| 1 | The Backward Hour | Tomas wybiera czas do przodu | R1–R4 | zamyka: wybór; otwiera: „co wie zegar” | „…whatever sent that clock now knows his answer.” |

Dla powieści: wiersz na rozdział; jeśli rozdział ma >1 scenę, w karcie rozdziału trzymaj tabelę scen (tytuł, `time`, `weather`, `characterKeys`, `locationKey`, `purpose`, `beats`). **Każda scena musi mieć 1 zdanie `purpose`.**

### 6.4 Rytm komiksowy (orientacyjnie)

- 1 strona = jeden wyrazisty moment / zwrot; 2–4 strony = krótka wymiana lub prosty beat; 5–8 stron = zwarta scena z eskalacją; 8–16 stron = rozdział-dowód.
- Pierwsza strona = obietnica; ostatni panel = hook (nowa informacja, pytanie, decyzja).
- **Każdy panel musi zmienić wiedzę, emocję, akcję lub napięcie.** Nie zamieniaj akapitu na panel 1:1.
- Manga/inne: więcej zbliżeń i ciszy; webtoon: jeden beat na sekcję pionową.

---

## 7. Adaptacja prozy na obraz

| Narzędzie prozy | Dlaczego nie działa wprost | Ruch komiksowy |
|---|---|---|
| Myśl wewnętrzna | czytelnik jej nie widzi | postawa, pauza, gest, zbliżenie dłoni, kadr na przedmiot |
| Długi opis | panel się przepełnia | wybierz **jeden** sygnał wizualny istotny dla fabuły |
| Streszczenie czasu | komiks nie ma trybu „minęło 5 lat” | jedna zmiana pokazana wizualnie + krótka captions |
| Backstory | stopuje stronę | rekwizyt, miejsce, flash, jedna linia narracji |
| Głos / rytm | nie da się oddać w kadrze | dialog + narracja + kontrast obrazów |

**Zasady warstwy tekstowej:**
- Obraz nie zawiera czytelnego tekstu, szyldów, napisów ani dymków — to warstwa wektorowa (`lettering`).
- Narracja: bez wymieniania paneli/stron/obrazów, z hookiem na start i zwrotem na końcu, TTS-friendly (bez nawiasów/symboli, jeśli planujesz wideo).
- Dialog = głos postaci; narracja = narrator; nie duplikuj tego samego w obu.
- Wymagania sprzeczne (np. „dwa nazwiska na szybie”) rozwiązuj symbolem (dwie mosiężne tabliczki) albo `promptOverride`/`layout guide`, nie tekstem w sztuce.

**Minimum przed startem rozdziału:** 1 zdanie zmiany, 1 obraz-hook, 1 powtarzalny rekwizyt, 1 emocja → postawa/kadr, wybrany format.

---

## 8. Od książki do komiksu w OpenManga — kolejność

| Krok | Co zrobić | Gdzie / artefakt | Definition of done |
|---|---|---|---|
| 1 | Zapisz tekst książki jako rewizję (nie nadpisuj) | `Story` → rewizja 1 | tekst + `inputKind` (`story`/`chapter`/`outline`/`screenplay`/`idea`) |
| 2 | Analiza → **Review** → **Apply** | `story_analysis` (`story-analysis` v3) | cast, lokacje, propsy, rozdziały; opisy „drawable” |
| 3 | Uzupełnij **Bible**: fakty `fixed`/`visual`, tajemnice, `states` | `Bible` (ręcznie lub `bible/extract`) | R1–R… z zakresami rozdziałów; brak sprzeczności |
| 4 | Uzupełnij `timeline` (jeśli retrospekcje/urodziny) | `Timeline` | zdarzenia w kolejności czasu fabuły |
| 5 | **Cast / World**: wygeneruj i **Approve** referencje | `Cast`, `World` | `full_body` (identyfikacja), `portrait`/`multi_angle`/`expression_sheet`, `outfit`, lokalizacje + stany, `prop_multi_angle`, `style_reference` |
| 6 | **Plan chapter** → sprawdź sceny, beaty, `memory` | `Chapters` (`page-planning`/`shot-planning`) | sceny, strony, panele, dialogi, negative space; braki = 0 |
| 7 | Sprawdź pokrycie i ciągłość | `Story coverage`, `Continuity check`, `Bible` | brak pominiętych akapitów; reguły pass |
| 8 | **Prepare page prompts** → artwork | `Page editor` / `Generate all missing panels` | każdy panel ma aktywny artwork; identity z zatwierdzonych referencji |
| 9 | Domykaj: `layout guide` dla trudnych kadrów, `Check all panels` | `Panel` / `Storyboard` | brak „needs review”; brak tekstu w obrazie; twarze zgodne |
| 10 | Lettering i/lub narracja | `Page editor` (dymki, SFX); `Narration` | dialogi/SFX lub captions; narracja + audio (Kokoro); Narration QA + Timing |
| 11 | Eksport + preflight | `Exports`: PDF/CBZ/EPUB/webtoon/print preflight lub wideo/YouTube package | `Health` = gotowe do publikacji; backup `zip_package` |

**Gdy książka się zmienia:** nowa rewizja → analiza dyfuzyjna → zatwierdź listę zmian → **Update production**; dla zmienionych rozdziałów wybierz **Keep current** albo **Re-plan** (re-plan wymienia strony i artwork). Nie nadpisuj zatwierdzonych wersji — OpenManga tworzy nowe wersje.

---

## 9. Checklista jakości i anty-wzorce

**Przed planowaniem rozdziału (10 pytań):**
1. Co się zmienia w tym rozdziale? (1 zdanie)
2. Co czytelnik wie na końcu, czego nie wiedział na starcie?
3. Który obraz jest hookiem ostatniej strony?
4. Który rekwizyt/miejsce wraca i ma referencję?
5. Jaka emocja musi przetrwać — i w jakiej postawie/kadrze?
6. Co można wyciąć, bo obraz to już mówi?
7. Które fakty są `fixed`, a które tylko `visual`?
8. Kto wie co i od którego rozdziału?
9. Jaki jest format i rytm (strony/panele/sekcje)?
10. Co jest `PLAN`, a co już `CANON`?

**Anty-wzorce:**
- ❌ `immutableTraits: ["samotny", "boi się czasu"]` — to nie jest widoczne; przenieś do `personality`/łuku.
- ❌ Akapit → panel; ❌ 1 panel = 3 postaci i 2 akcje; ❌ ściana tekstu w dymkach.
- ❌ Rekwizyt bez referencji (`props: []`), choć występuje w 80% paneli.
- ❌ Lokacja zmienia wygląd w fabule, a ma tylko jeden stan/referencję.
- ❌ Czytelne napisy w promptcie obrazu zamiast letteringu/symbolu.
- ❌ Bible „na koniec książki” zamiast stanu „na ten rozdział”.
- ❌ Mieszanie pomysłów z faktami; ❌ nadmierne planowanie przed pierwszym rozdziałem.

**Utrzymanie:** aktualizuj po każdym rozdziale (fakty z numerem rozdziału, stany z `fromChapter`/`fromScene`), przeglądaj bible przed nowym rozdziałem, trzymaj `PLAN` osobno, zapisuj „co się zmieniło i dlaczego”.

**Minimum viable bible (1 strona):** logline + tematy, 5–8 reguł `fixed`, główny bohater z `immutableTraits`, 1 lokacja + 1 rekwizyt z zasadami, tabela stanów, łuk całej książki, karta bieżącego rozdziału.

---

## 10. Źródła

- **Wewnętrzne (OpenManga):** `docs/AI_PIPELINE.md` (Story bible, Story timeline, Continuity, Target runtime), `docs/ANSWER_FORMATS.md` (`StoryAnalysis`, `ChapterOutline`, `BibleExtraction`, `TimelineExtraction`), `docs/PROMPT_SYSTEM.md`, `docs/IMAGE_REFERENCES.md`, `imports/openmanga-sample-comic/project.json`, `imports/openmanga-samples-master.zip` (`story.json`, `README.md`).
- **Zewnętrzne — story bible / komiks:** [Story Bible for a Graphic Novel or Comic](https://storybible.pro/story-bible-for-a-graphic-novel); [How to Build a Comic Book Series Bible — NarrInk](https://narrink.com/blog/comic-series-bible); [Story Bible Template — StoryClerk](https://storyclerk.app/story-bible-template.html).
- **Zewnętrzne — adaptacja prozy na komiks:** [Novel to Comic Adaptation: What to Cut, Keep, and Visualize — LlamaGen](https://llamagen.ai/blogs/novel-to-comic-adaptation); [Turn One Novel Chapter into Comic Beats — LlamaGen](https://llamagen.ai/blogs/novel-chapter-to-comic-beats).
