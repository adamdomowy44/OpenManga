# Story Bible — przykład poglądowy: „The Backward Hour" (komiks)

> Wypełniony wzorzec z `story_bible.md` na podstawie sample `openmanga-sample-comic` (`imports/openmanga-sample-comic/project.json` + `story.json`).
> Wariant: **komiks** (`comic`), 1 rozdział, 4 sceny, 8 stron, 29 paneli, narracja audio ~3:51.

---

## 1. Karta książki i adaptacji

| Pole | Wartość |
|---|---|
| Tytuł / seria | `The Backward Hour` · one-shot |
| Gatunek / ton | dramat obyczajowy z elementem fantastyki · ciepły, cichy, napięty, refleksyjny |
| Logline | Zegarmistrz naprawia zegar chodzący wstecz, a sklep zaczyna się odmładzać wokół niego. |
| Premisa | Tomas od 11 lat prowadzi sam warsztat ojca. Bezimienny zegar powozowy cofa czas w sklepie: kurz unosi się, pęknięcie szyby się zasklepia, martwy zegar kominkowy rusza. Tomas widzi pokusę i wybiera czas do przodu. |
| Pytanie centralne | Czy wolno cofnąć czas, żeby odzyskać kogoś? |
| Tematy / motywy | żałoba, wybór, „do przodu"; kurz, pęknięcie szyby, zegary, dłoń na blacie |
| Obietnica dla czytelnika | jeden zamknięty epizod; cichy zwrot zamiast walki; zwycięstwo wyboru, nie zegara |
| Narracja / czas | 3. osoba, przeszły; jeden wtorkowy poranek + wspomnienie wtorku sprzed 11 lat |
| Format docelowy | `comic`: strony **1600×2400**, `full_color`, `ltr`, styl `manhwa` |
| Długość docelowa | 1 rozdział, 4 sceny, 8 stron, 29 paneli; narracja 722 słowa |
| Ograniczenia | bez przemocy i drastycznych scen; budżet `$5`; obraz bez tekstu i dymków |

**Kierunek artystyczny:** `manhwa` — polish digital, cienka równa linia z tapered ends, two-tone cel shading + miękki airbrush, czyste płaskie kolory z delikatnymi gradientami, cinematic rim light; ciepłe brązy/mosiądz/kremowa ściana + jedno głębokie zielone akcentowanie; unikać: photo, 3D render, tekst, lettering, watermark, logo, podpis.

---

## 2. Kanon: reguły, fakty, tajemnice

| ID | `kind` | Temat | Fakt / reguła | Od–do | `fixed` | `visual` |
|---|---|---|---|---|---|---|
| R1 | `rule` | — | Cofanie czasu obejmuje wyłącznie wnętrze `Halloway & Son Clock Repair`. | rozdz. 1 | tak | nie |
| R2 | `rule` | — | Zegar nie daje nic za darmo: po zatrzymaniu mechanizmu sklep wraca do swojego wieku, łącznie z pęknięciem szyby i kurzem. | rozdz. 1 | tak | nie |
| F1 | `object` | `Carriage clock` | Mosiężny zegar powozowy: mieści się w jednej dłoni, dekiel na 3 śrubki, mechanizm chodzi w lewo, tarcza bez czytelnych cyfr. | rozdz. 1 | tak | tak |
| F2 | `place` | `Halloway & Son Clock Repair` | Wysokie okno ma pęknięcie na starcie; zasklepia się tylko w cofniętej godzinie i wraca na końcu. | rozdz. 1 | tak | tak |
| F3 | `object` | `Mantel clock` | Zegar kominkowy stoi martwy od 11 lat; rusza z idealnym rytmem tylko wtedy, gdy zegar cofa czas. | rozdz. 1 | tak | tak |
| F4 | `character` | `Tomas Halloway` | Naprawił cztery tysiące zegarów; od 11 lat sam pracuje w warsztacie ojca; sklep wciąż nosi nazwę `Halloway & Son`. | rozdz. 1 | tak | nie |
| F5 | `character` | `Tomas Halloway` | Zasada życiowa: „We go forward. That is the entire job." | rozdz. 1 | tak | nie |
| S1 | `secret` | `Tomas Halloway` | 11 lat temu przy blacie był ktoś jeszcze; dziś już go nie ma. Ujawnienie: scena 4 (strona 5). | rozdz. 1 | nie | nie |

**Pytania otwarte (poza kanonem = `PLAN`):** kto przysłał zegar? czy zegar wróci? kim była druga osoba? — nie dopisuj odpowiedzi do faktów, dopóki nie ma ich w książce/komiksie.

---

## 3. Świat: lokacje i rekwizyty

### 3.1 Lokacja — `Halloway & Son Clock Repair`

| Pole | Wartość |
|---|---|
| Rodzaj | small shop interior |
| Architektura / układ | wąski sklep na parterze, wysokie pressed-tin ceiling, jedno wysokie okno uliczne nad długim blatem; regały z zegarami po bokach; zasłonięte przejście do zaplecza |
| Paleta / światło / atmosfera | ciepłe brązy, mosiądz, stara kremowa ściana, jedna głęboka zieleń; pojedyncza lampa warsztatowa + chłodne światło okna; cicho, gęsto od tykania, kurz w snopie światła |
| `keyFeatures` | długi blat pod oknem; ściany różnych zegarów; mosiężna lampa na wysięgniku; pęknięcie szyby w dolnej części okna |
| `immutableTraits` | tall street window above the bench · walls of mismatched clocks · pressed-tin ceiling · one deep green wall |
| Referencja | `location` (wide view), 1536×1024, zatwierdzona |

**Stany w czasie (rekomendowane; w sample jest 1 referencja):**

| Stan | Kiedy | Co się zmienia wizualnie | Referencja |
|---|---|---|---|
| `ordinary` | S1, S4 | pęknięta szyba, kurz osiadły, mantel clock stoi | design bazowy |
| `un-aged` | S2–S3 | szyba cała, kurz unosi się, drewno jaśniejsze, mantel clock chodzi | [ADDITION] osobna referencja stanu |

### 3.2 Rekwizyty

| Rekwizyt | Wygląd (drawable) | Funkcja / reguły | Kiedy / gdzie | Typ ref. |
|---|---|---|---|---|
| `Carriage clock` | mały mosiężny zegar powozowy; szklany dekiel; 3 śrubki z tyłu; prosta tarcza bez cyfr | chodzi w lewo; cofa czas tylko w sklepie; po zatrzymaniu staje | od S1 na blacie, potem w dłoniach Tomasa | `prop_multi_angle` |
| `Mantel clock` | ciemny drewniany zegar kominkowy z wahadłem, na półce wśród innych | martwy od 11 lat; rusza tylko w `un-aged` | S2 (P4), wzmianka w S4 | `prop` |
| `window crack` | cienka rysa w dolnej szybie wysokiego okna | zasklepia się w `un-aged` (P4), wraca w S4 (P7) | S1–S4 | element lokacji / stanu |
| `two names door` | szklane drzwi z dwiema mosiężnymi tabliczkami (bez czytelnych liter) | symbol dwóch nazwisk sprzed 11 lat | S3 (P5) | `prop` lub wariant lokacji |

> **Zasada:** żadnych czytelnych napisów na obrazie — litery/szyldy należą do warstwy letteringu albo są symbolami. W sample rekwizyty nie mają referencji (`props: []`) → ryzyko dryfu detali.

---

## 4. Persony

### 4.1 Tomas Halloway — pełna karta

| Pole | Wartość |
|---|---|
| Rola / aliasy / pierwsze pojawienie | `protagonist` / brak / S1 P1 |
| Chce / potrzebuje / boi się / skrywa | chce naprawić zegar / potrzebuje pogodzić się ze stratą / boi się nadziei / skrywa żal po osobie sprzed 11 lat |
| Łuk | od „rutyna i tłumiony żal" → przez „pokusa cofnięcia czasu" → do „świadomej zgody na czas do przodu" |
| Głos | metodyczny, suchy, krótkie zdania; „No."; „We go forward. That is the entire job." |
| `genderPresentation` / `ageRange` | man / late thirties |
| `height` / `build` | average height / lean and wiry, slightly stooped from years of bench work |
| `faceShape` / `skinTone` | narrow, square jaw, hollow cheeks / light olive |
| `eyes` / `eyebrows` | deep-set grey eyes, fine lines at corners / straight, dark, heavy |
| `nose` / `mouth` | straight, slightly long, once broken / thin, usually pressed closed |
| `hair` / `facialHair` | dark brown, short, pushed back, greying at temples / 3–4 days dark stubble |
| `distinctiveFeatures` | pale burn scar across back of left hand; ink-stained right index finger |
| `wardrobe` (Default) | charcoal work apron with many pockets over rolled-sleeve cream shirt, dark trousers, brown leather boots |
| `outfitVariants` | brak w sample (opcjonalnie: płaszcz wyjściowy) |
| `accessories` / `props` | watchmaker's loupe on forehead; thin steel wristwatch worn face-inward / fine brass tweezers |
| `personality` | methodical, dry, unsentimental in speech and deeply sentimental in fact |
| `visualMannerisms` / `defaultExpression` | keeps both hands flat on the bench when thinking / calm, attentive, faintly tired |
| `immutableTraits` | `male` · `grey eyes` · `short dark hair greying at temples` · `dark stubble` · `loupe on forehead` · `charcoal apron` · `burn scar on left hand` |
| `summary` | A careful, tired clockmaker running his father's shop alone for eleven years. |
| Referencja | `full_body`, 1024×1536, `approved`, primary |

### 4.2 Persona drugoplanowa — „druga osoba sprzed 11 lat"

Nie występuje fizycznie w teraźniejszości (tylko ślad w S3: drzwi z dwoma nazwiskami, wspomnienie przy blacie).

- **Rola / pierwsze pojawienie:** `minor` (wspomnienie) / S3 P5 (sylwetka lub dłoń przy blacie — kadr nieobecności).
- **Cel w scenie:** ucieleśnić stawkę wyboru Tomasa; **sekret:** dlaczego nie ma jej już w sklepie — poza kanonem.
- **Wygląd:** decyzja projektowa (np. silhouette only, bez twarzy) — nie dodawaj pełnej bible, jeśli nie pojawia się w kadrze wprost.
- **Głos:** brak (milczenie).

### 4.3 Stany postaci w czasie

| Postać | `kind` | Stan | Od / scena | Do | `outfit` |
|---|---|---|---|---|---|
| Tomas Halloway | `outfit` | charcoal apron, cream rolled-sleeve shirt, dark trousers, brown boots | 1 / 1 | ∞ | `Default` |
| Tomas Halloway | `item` | fine brass tweezers (na blacie / w dłoni) | 1 / 1 | ∞ | — |
| Tomas Halloway | `knowledge` | wie, że zegar tyka wstecz | 1 / 1 | ∞ | — |
| Tomas Halloway | `knowledge` | rozumie, że cofanie czasu obejmuje sklep | 1 / 2 | ∞ | — |
| Tomas Halloway | `knowledge` | pamięta, kim była druga osoba | 1 / 4 | ∞ | — |

---

## 5. Łuk całej książki

| Akt | Sceny / strony | Obietnica | Napięcie rośnie, bo… | Punkt zwrotny | Zmiana bohatera | Hook |
|---|---|---|---|---|---|---|
| I — „No Note, No Owner" | S1, P1–P2 (str. 1–2) | zwykły poranek w warsztacie | zegar tyka w złą stronę | otwiera dekiel | ciekawość → niepokój | „whatever is in there is still ticking wrong" |
| II — „The Case Opens / The Quarter Hour" | S2–S3, P3–P6 (str. 3–6) | cofanie czasu może być pokusą | kurz, szyba, mantel clock, wspomnienie | wskazówka na quarter hour = wtorek sprzed 11 lat | niepokój → pokusa | dłoń zawieszona nad mechanizmem |
| III — „We Go Forward" | S4, P7–P8 (str. 7–8) | wybór należy do Tomasa | konsekwencja odmowy | palec blokuje balance wheel | pokusa → decyzja | „whatever sent that clock now knows his answer" |

**Wątki:** `wybór czasu` (otwarte S3 → payoff S4); `dwa nazwiska` (otwarte S3 → payoff P5, wspomnienie); `zegar jako sprawdzian` (S1 → S4). Brak wątków otwartych po zakończeniu.

---

## 6. Łuk rozdziałów

### 6.1 Karta rozdziału 1 — `The Backward Hour`

| Pole | Wartość |
|---|---|
| Źródło | 10 akapitów opowiadania `The Backward Hour` (rewizja 1) |
| POV / czas / miejsce | 3. osoba / wtorek rano + wspomnienie / warsztat |
| Obietnica rozdziału | zwykły dzień pęka, gdy przedmiot łamie zasady czasu |
| Streszczenie | Bezimienny zegar cofa czas w sklepie; Tomas widzi w tym szansę na powrót do przeszłości i świadomie ją odrzuca. |
| Stan otwarcia → zamknięcia | zwykły poranek, pęknięta szyba, martwy mantel clock → sklep znowu „stary", zegar zatrzymany, zasada wypowiedziana |
| Zmiany postaci | Tomas: rutyna → niepokój → pokusa → decyzja |
| Zmiany miejsca | sklep przechodzi `ordinary` → `un-aged` → `ordinary` |
| Ujawnione fakty | F1–F5, S1 |
| Nowe elementy | `Carriage clock`, `Mantel clock`, `window crack`, `two names door` |
| Hook końcowy | „whatever sent that clock now knows his answer" |

**Sceny:**

| Scena | Strony | `purpose` | Beaty | Continuity |
|---|---|---|---|---|
| S1 `No Note, No Owner` | P1–P2 | zwykły poranek + pierwszy „wrong way" | paczka bez notatki → zegar na blacie → tyka w lewo → śrubki i otwieranie | pęknięta szyba; kurz osiadły; mantel clock martwy; Tomas w Default |
| S2 `The Case Opens` | P3–P4 | pokazać odwrócony mechanizm i pierwsze skutki | mechanizm wstecz → czysty → kurz unosi się → szyba się zasklepia → mantel clock rusza → quarter hour | stan `un-aged`; kurz w świetle okna |
| S3 `The Quarter Hour` | P5–P6 | wspomnienie i świadomość wyboru | światło zawieszone → wskazówka na quarter → drzwi z dwoma nazwiskami → pamięć → dłoń nad mechanizmem | szyba wciąż cała; kurz unosi się |
| S4 `We Go Forward` | P7–P8 | odmowa i powrót porządku | palec na balance wheel → kurz opada → szyba pęka → „No." → „We go forward." | powrót `ordinary`; zegar zatrzymany |

### 6.2 Strony i panele (stan sample)

| Strona | Scena | Szablon | Panele | Beaty paneli | Hook strony |
|---|---|---|---|---|---|
| P1 | S1 | `four-asymmetric` | 4 | extreme-wide warsztat → medium-close parcel → close zegar → insert/pov wskazówki w lewo | „The tick is going the wrong way…" |
| P2 | S1 | `two-small-large` | 3 | nasłuch → ostatnia śrubka → palce pod deklem | „whatever is in there is still ticking wrong" |
| P3 | S2 | `four-grid` | 4 | Tomas nad deklem → escapement wstecz → czysty mechanizm → kurz unosi się | drewno wygląda na nowe |
| P4 | S2 | `four-asymmetric` | 4 | szyba się zasklepia → dłonie na blacie → mantel clock rusza → quarter mark | „waiting, as if it knows exactly what it has found" |
| P5 | S3 | `four-asymmetric` | 4 | światło stoi → wskazówka na quarter → drzwi z dwoma nazwiskami → wspomnienie | „someone … who isn't there anymore" |
| P6 | S3 | `three-cinematic` | 3 | oczy Tomasa → powrót do blatu → dłoń nad mechanizmem | „sixteen thousand beats an hour, all of them backward" |
| P7 | S4 | `four-grid` | 4 | dłoń w otwartej kopercie → palec blokuje balance wheel → kurz opada, szyba pęka → wydech | zwykły dźwięk sklepu wraca |
| P8 | S4 | `two-small-large` | 3 | „No." → „We go forward." → sklep taki, jaki był | „whatever sent that clock now knows his answer" |

### 6.3 Cut / Keep / Visualize — w tym rozdziale

| Element prozy | Decyzja | W komiksie |
|---|---|---|
| „Tomas repaired four thousand clocks…" | `Keep` jako narracja | otwierająca linia narracji + rutynowy kadr przy blacie (P1) |
| opis mechanizmu „tooth by patient tooth" | `Visualize` | insert escapementu (P3) + jedna linia narracji |
| „He watched the dust lift off the bench" | `Visualize` | kurz w snopie światła (P3), bez tłumaczenia |
| „The crack in the shop window drew itself closed" | `Visualize` | P4 panel 1 |
| „He could let it run" | `Visualize` | dłoń zawieszona nad mechanizmem (P6) + krótka narracja |
| „No." / „We go forward." | `Keep` jako tekst | w sample narracja (P8); rekomendacja: finałowe zdanie jako dymek |
| powtarzane wyjaśnienia wewnętrzne | `Cut` | zastąpione obrazem/pauzą |

### 6.4 Log rozdziałów (dla książki)

| Rozdz. | Tytuł | Co się zmienia | Nowe fakty | Wątki | Hook |
|---|---|---|---|---|---|
| 1 | The Backward Hour | Tomas wybiera czas do przodu | R1–R2, F1–F5, S1 | otwiera i zamyka wybór; otwiera „kto przysłał zegar" | „…knows his answer." |

---

## 7. Adaptacja i warstwa tekstowa (stan sample)

- **Narracja:** 29 linii (po 1 na panel), 722 słowa, 218 s audio + pauzy ≈ 3:51; głos Kokoro `am_adam`, speed `1.0`; przerwy `350 ms` / `700 ms` na końcu sceny.
- **Dialogi / SFX:** w sample **0**; wszystkie linie mają `showOnPage: false` i `box: null` → strony są bez letteringu.
- **Obraz:** brak tekstu, dymków, ramek i znaków wodnych w artworku; ramki i składy stron są deterministyczne.
- **Rekomendacja dla wersji samodzielnej:** finałowe „No." i „We go forward. That is the entire job." jako dymki; 1–2 SFX (tykanie, trzask szyby) opcjonalnie; pozostała narracja jako captions albo audio do wideo.

---

## 8. Proces w OpenManga — jak powstał ten sample

| Krok | Co zrobiono / co zrobić | Artefakt w sample |
|---|---|---|
| 1 | Rewizja 1: tytuł `The Backward Hour`, `inputKind: chapter`, 10 akapitów | `story/revision_001.txt` |
| 2 | Analiza → Review → Apply | 1 rozdział, 4 sceny, 1 postać, 1 lokacja, 0 propsów |
| 3 | Cast/World: bible + referencje | `full_body` 1024×1536 (`approved`), `location` 1536×1024 (`approved`); brak outfit/props/style refs |
| 4 | Plan chapter (`page-planning` v7); szablony: 3× `four-asymmetric`, 2× `two-small-large`, 2× `four-grid`, 1× `three-cinematic` | 8 stron × 1600×2400, 29 paneli |
| 5 | Generate artwork | 29 `panel_art`; OpenAI `gpt-image-2`, quality `low` (29/29) |
| 6 | Narration → Synthesize | 29 linii, 29 WAV; Kokoro-82M `am_adam` |
| 7 | Eksport paczki | 60 zasobów (2 referencje + 29 paneli + 29 audio), 0 ostrzeżeń przy imporcie |
| 8 | Proweniencja | plan/narracja: DeepSeek `deepseek-flash`; artwork: OpenAI; TTS: Kokoro; obraz + tekst łącznie **$0,73** (para sample) |

**Jeśli książka się zmieni:** nowa rewizja → analiza dyfuzyjna → zatwierdź zmiany → `Update production`; zmienione rozdziały: `Keep current` albo `Re-plan` (re-plan wymienia strony i artwork).

---

## 9. Checklista tego przykładu

- [x] 1 zdanie zmiany na rozdział i hook na końcu
- [x] `fixed` vs `visual` vs `secret` oddzielone; `PLAN` poza kanonem
- [x] `immutableTraits` tylko widoczne (7 cech Tomasa — do rozważenia skrócenie do 3–6)
- [x] stany wiedzy/outfitu z numerem sceny
- [x] każdy panel zmienia informację lub emocję
- [x] narracja bez odwołań do paneli/obrazów; TTS-friendly
- [ ] dialogi/SFX lub captions na stronie — do dodania przy wersji samodzielnej
- [ ] referencje rekwizytów, outfit, stany lokacji, stylu — do dodania ([ADDITION])
- [ ] cover, PDF/CBZ/EPUB/webtoon, print preflight — do wygenerowania

## [ADDITION] — doposażenie sample do pełnego komiksu

| Obszar | Co dodać | Dlaczego |
|---|---|---|
| Lettering | dymki dla „No." / „We go forward.", 1–2 SFX, `showOnPage: true` dla captions | strony bez tekstu są nieczytelne w PDF/CBZ |
| Props | referencje `Carriage clock`, `Mantel clock`, `two names door` | powtarzalne detale dryfują bez referencji |
| Cast | `outfit` ref, `portrait`/`multi_angle`/`expression_sheet` | 13 zbliżeń/close-upów w 29 panelach |
| World | location state `un-aged` z referencją | szyba/kurz/mantel clock zmieniają się fabularnie |
| Style | `style_reference` + `worldNotes` | spójność palety i światła |
| Publikacja | cover, eksporty, preflight | gotowość do dystrybucji |
| QA | `Check all panels`, Narration QA, Timing | brak weryfikacji twarzy, tekstu w obrazie i głośności |

---

## 10. Źródła

- `story_bible.md` (wzorzec), `imports/openmanga-sample-comic/project.json`, `imports/openmanga-samples-master.zip` (`README.md`, `story.json`), `docs/AI_PIPELINE.md`, `docs/ANSWER_FORMATS.md`, `docs/IMAGE_REFERENCES.md`, `docs/PROMPT_SYSTEM.md`, `docs/PRINT.md`.
- Zewnętrzne: [Story Bible for a Graphic Novel or Comic](https://storybible.pro/story-bible-for-a-graphic-novel), [Comic Book Series Bible — NarrInk](https://narrink.com/blog/comic-series-bible), [Novel to Comic Adaptation — LlamaGen](https://llamagen.ai/blogs/novel-to-comic-adaptation), [Chapter to Comic Beats — LlamaGen](https://llamagen.ai/blogs/novel-chapter-to-comic-beats).
