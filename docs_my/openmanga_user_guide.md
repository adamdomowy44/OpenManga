# OpenManga — przewodnik użytkownika po lewym panelu projektu

> **Zakres:** OpenManga v0.23.0 — lewy panel projektu i wszystkie strony, do których prowadzi.
> **Nazwy dynamiczne:** pozycja **Pages** w filmie nazywa się **Shots**, a w projekcie pionowym (`vertical`) **Strip** — to ta sama strona. **Agent** w panelu to wewnętrzny agent projektu; globalne połączenia MCP (ChatGPT/Claude) są w top-level **Agent access**.

Legenda:
- `WYMAGANE` — bez tego dana funkcja nie zadziała lub produkcja będzie niekompletna.
- `ZALECANE` — mocno poprawia jakość, spójność lub kontrolę kosztów.
- `OPCJONALNE` — dodatek dla wygody, współpracy lub publikacji.
- `ZAAWANSOWANE` — dla doświadczonych użytkowników; domyślnie można pominąć.

---

## 1. Mapa lewego panelu

| Grupa | Strony | Rola w procesie |
|---|---|---|
| Przegląd i kontrola | **Overview**, **Health**, **Generation**, **Cost**, **Settings** | stan projektu, koszty, gotowość do publikacji, konfiguracja |
| Źródło i kanon | **Story**, **Cast**, **World**, **Board**, **Bible**, **Timeline** | tekst, postacie, świat, referencje, fakty i ciągłość |
| Planowanie i produkcja | **Chapters**, **Pages/Shots/Strip**, **Storyboard**, **Narration**, **Timing** | plan → strony/kadry → ilustracje → dźwięk |
| Wsparcie i narzędzia | **Comments**, **Agent**, **Prompt lab**, **Describe**, **Assets** | recenzje, automatyzacja, opisy obrazów, biblioteka plików |
| Publikacja | **Exports**, **Repurpose**, **YouTube stats** | eksporty, wersje krótkie, analityka |

**Uprawnienia:** `viewer` widzi wszystko i może komentować/pobierać eksporty, ale nie zmienia projektu; `editor` pracuje na swoim kluczu w ramach budżetu właściciela; tylko `owner` zmienia budżet, ustawienia właściciela i strefę Danger zone (archiwizacja/trash).

---

## 2. Strony lewego panelu — co, po co i jak

### 2.1. Overview
- **Co to jest / dlaczego:** centrum dowodzenia projektem — liczby (rozdziały, strony, panele z grafiką, postacie, lokacje, generacje, aktywne joby, wydatki), użycie dysku, gotowość (readiness), lista kroków produkcji, ostatnie generacje, karta **Health**, karta **Production run**, miniatura wideo, okładka, profil kanału i metadane projektu.
- **Jak używać (co uzupełnić):**
  - `Members` — zaproś edytorów/widzów; `Share` (owner/admin) — link czytelnika.
  - `Generate cover` / `Generate thumbnail` — podaj tytuł, podtytuł, kompozycję, postacie, stronę nagłówka (dla miniatury); to wymaga klucza obrazowego. Miniatura ma edytowalny nagłówek/podtytuł/stronę i przycisk `1280×720 PNG` (zmiana tekstu nie generuje nowego obrazu).
  - `Production run` / `Update production` — uruchamia cały pipeline (patrz §3.4); `What is out of date` pokazuje nieaktualne etapy.
  - Karta profilu kanału — `Re-apply profile` z podglądem zmian.
- **Wymagane:** poprawne `Title`, `Description`, format i styl z kreatora; **budżet** (`Settings → AI budget cap`) jest wymagany do startu Production run.
- **Opcjonalne:** okładka, miniatura, członkowie, link czytelnika, template/profil kanału, Production run (można prowadzić produkcję ręcznie).

### 2.2. Health
- **Co to jest / dlaczego:** brama jakości przed publikacją — werdykt `Ready to publish` albo `N blocking issues`; dzieli problemy na **Blocking** (eksport wyjdzie niekompletny/błędny) i **Worth knowing** (nieaktualne etapy, zmienione rozdziały, nieaktualny tekst YouTube/miniatura, wiszące/błędne joby, powtarzające się kadry, otwarte komentarze).
- **Jak używać:** kliknij każdą pozycję (link prowadzi do miejsca naprawy). Sekcja **Accessibility** pokazuje: pokrycie `alt text` (brakujące opisy), złą kolejność paneli względem pozycji na stronie, zbyt mały/kontrastowy lettering oraz link do transkryptu narracji.
- **Wymagane:** zero pozycji `Blocking` przed eksportem/publikacją.
- **Opcjonalne:** ręczny `alt text` w zakładce Panel edytora (puste opisy są generowane z beat/dialogue/SFX), korekta kolejności, kontrastu i rozmiaru letteringu.

### 2.3. Story
- **Co to jest / dlaczego:** źródło prawdy tekstowego — rewizje (niezmienne, zablokowane po analizie), analizy (`story_analysis`, `story-analysis` v3), rewrite i skrypty reklamowe. Każda analiza odnosi się do konkretnej rewizji; edycja zablokowanej rewizji tworzy nową.
- **Jak używać:**
  - `New story`: wklej treść → `Save story`; dla nowego projektu kreator pozwala wybrać typ wejścia (`Story`/`Chapter`/`Outline`/`Screenplay`/`Idea`).
  - Edytor autozapisuje; `AI rewrite` (instrukcja + model) tworzy nową rewizję; przeglądarka rewizji pozwala `Restore as new revision`.
  - `Ad from a brief`: wypełnij `Product or service` (wymagane), opcjonalnie audience, message, offer, CTA, tone, notes, length → `Write the script` tworzy rewizję.
  - `Analyze revision N` → w **Analysis review** popraw wygenerowane elementy → `Apply to project` (przy istniejących rozdziałach analiza jest addytywna i pokazuje diff).
  - **Story coverage** — mapuje akapity na sceny/rozdziały; wykrywa pominięte, podwójnie opowiedziane i nierówno rozłożone fragmenty.
  - `Changed chapters` po zmianie tekstu — dla każdego rozdziału wybierz `Keep current` albo `Re-plan`.
- **Wymagane:** co najmniej jedna rewizja z treścią; analiza → review → Apply, żeby powstały postacie/lokacje/rozdziały.
- **Opcjonalne:** AI rewrite, Ad from a brief, wielokrotne rewizje, coverage (zalecane przy dłuższych historiach).

### 2.4. Cast
- **Co to jest / dlaczego:** kanoniczni bohaterowie, ich wersje wyglądu i referencje tożsamości. Bez zatwierdzonej referencji postać nie ma „zakotwiczonej” tożsamości w panelach.
- **Jak używać:**
  - Lista z filtrem po imieniu/aliasie/roli, `Trash`/`Restore`; karta pokazuje status referencji, `stale ref`, ostrzeżenia treści (`wording warnings`) i liczbę wystąpień.
  - `Add character`: wymagane `Name`; opcjonalnie rola (`protagonist`/`antagonist`/`supporting`/`minor`), aliasy i pola bible (wygląd, osobowość, gesty, `immutableTraits`).
  - **Character detail:** edycja imienia/roli/aliasów; **Versions** (nowa wersja, statusy `draft → approved → locked`/`superseded`, `Make current`, usuwanie pustego draftu); `Migrate panels` na inną wersję; **Outfits** (domyślny + warianty, generowanie referencji stroju wymaga zatwierdzonej głównej referencji); **ReferencePanel** — generuj/wgraj, `Approve`, `Lock`, ustaw `Primary`, usuń; `Generate all character references` (rodzaje: `full_body`, `portrait`, `multi_angle`, `expression_sheet`; opcje `only missing` i batch); `Describe image` na karcie.
  - `immutableTraits`: 3–6 **widocznych** cech; osobowość i wiedza nie idą do promptu obrazu. Zmiana opisu oznacza stare referencje jako `stale`.
- **Wymagane:** główni bohaterowie z co najmniej jedną zatwierdzoną referencją (`approved`/`locked`); do paneli wybierana jest **jedna** referencja tożsamości na postać — `Primary` ma pierwszeństwo, potem kolejność typów `portrait → full_body → multi_angle → expression_sheet → outfit`; do tego może dojść referencja stroju.
- **Zalecane:** `outfit` ref, `portrait`/`multi_angle`/`expression_sheet` przy zbliżeniach; `Approve` wersji po sprawdzeniu.
- **Opcjonalne:** `minor` postaci, aliasy, migracje, wersje alternatywne, upload własnych obrazów.

### 2.5. World
- **Co to jest / dlaczego:** cztery zakładki: **Locations** (miejsca i ich stany w czasie), **Props** (powtarzalne rekwizyty), **Style** (kierunek artystyczny, wersje i referencja stylu), **World notes** (reguły świata, frakcje, technologia, magia, mundury — trafiają do planowania i narracji).
- **Jak używać:**
  - `New location` / `New prop` (nazwa + opis); `Trash`/`Restore`; `Generate all locations` (rodzaje: `location` wide, `location_panorama`, `location_sheet`) / `Generate all props` (`prop`, `prop_multi_angle`) z wyceną, `only missing` i batch; pokrycie referencjami wg polityki `referencePolicy`.
  - **Entity detail:** opis (architektura, układ, paleta, światło, atmosfera, `keyFeatures`, `immutableTraits`, summary), wersje, referencje (`Approve`/`Lock`/`Primary`/upload/describe); dla lokacji **States over story time** — nazwa, opis, dopasowanie po czasie/pogodzie i/lub zakresie rozdziałów, własna referencja stanu (używana przez scenę i panele zamiast referencji bazowej).
  - **Style:** wybierz preset lub `No preset`, edytuj pola `Style definition` (Summary, Lines, Color, Shading, Detail, Faces, Backgrounds, Motion effects, Contrast, Screentones, Lighting) i `Avoid` (pozycje po jednej w linii), dodaj `Project-specific style description` → `Apply as new version`; `Take the art style from an image` (Describe) wypełnia edytor do przejrzenia; `ReferencePanel` subject `style`; `Style history` → `Make current`.
  - **World notes:** autozapisywany tekst; dołączany do planowania i narracji.
- **Wymagane:** co najmniej jedna główna lokacja z zatwierdzoną referencją; styl z kreatora (preset) jest wymagany do spójnego wyglądu.
- **Zalecane:** referencje rekwizytów występujących w ≥2 panelach, stany lokacji gdy miejsce zmienia wygląd, `style_reference`, uzupełnione `worldNotes`.
- **Opcjonalne:** props jednorazowe, panorama/sheet lokacji, własne wersje stylu, opisy ze zdjęć.

### 2.6. Board
- **Co to jest / dlaczego:** tablica referencji nastroju/wyglądu (moodboard) — obrazy, z których chcesz czerpać światło, kostium, kompozycję lub styl.
- **Jak używać:** `Add images` (PNG/JPG/WebP, wiele plików), opcjonalna notatka „dlaczego”, `Use as` → referencja dla postaci/outfitu/lokacji/rekwizytu/stylu (do zatwierdzenia), szkic układu panelu z edytora (`layout guide`), albo `Describe` wybrany aspekt obrazu.
- **Wymagane:** brak — strona w pełni opcjonalna.
- **Opcjonalne:** wszystko; przydatne przy szukaniu spójnego looku lub gdy nie masz jeszcze referencji.

### 2.7. Bible
- **Co to jest / dlaczego:** kanon projektu, który planowanie, narracja i prompty obrazów muszą respektować: **Facts** (fakty i twarde reguły z zakresami rozdziałów), **States** (timeline stanów postaci), **Continuity** (kolejka sprzeczności) i **Rule checks** (werdykty dla reguł `fixed`).
- **Jak używać:**
  - `Add fact`: `Kind` (`character`/`relationship`/`power`/`organisation`/`place`/`object`/`term`/`rule`), `Subject` (puste = cała historia), `Fact` (wymagane), `From chapter`/`Through chapter`, checkboxy `Fixed` (reguła twarda) i `Visual` (trafia do promptów obrazu).
  - `Add state`: `Character`, `Kind` (`injury`/`look`/`outfit`/`item`/`location`/`rank`/`knowledge`/`other`), `State` (wymagane), `Outfit` (przy kind `outfit`), `From chapter`/`From scene`, `Through chapter`. Późniejsze `look`/`outfit`/`location`/`rank` zastępują wcześniejsze; reszta trwa do końca zakresu.
  - `Extract from story` — propozycje z tekstu; przejrzyj, zaznacz i `Apply` (albo `Discard`).
  - `Continuity check` — uruchom dla rozdziału lub wszystkich; znajdź sprzeczności i oznacz `fixed` / `ignored` (z powodem) / `explained` (zapisuje nowy fakt bible).
  - `Rule checks` — `Run checks` dla reguł `fixed`.
- **Wymagane:** dla one-shotów opcjonalne; dla wielorozdziałowych **zalecane**: reguły `fixed`, fakty `visual`, stany stroju/obrażeń/wiedzy.
- **Opcjonalne:** ekstrakcja, continuity check, rule checks, filtrowanie i ręczne wpisy.

### 2.8. Timeline
- **Co to jest / dlaczego:** zdarzenia w **kolejności czasu fabuły** (retrospekcja stoi tam, gdzie się wydarzyła), z dniami fabuły, wiekiem postaci (zdarzenie `birth`) i stanami bible widocznymi przy zdarzeniu. Nie trafia do planowania ani narracji — służy autorowi i kontroli ciągłości.
- **Jak używać:** `Extract timeline from story` (wybór rozdziałów, review, `Apply`/`Discard`) albo `Add event`: `What happens` (wymagane), `When`, `Story day`, `Kind` (`event`/`birth`), `Details`, `Told in` (rozdział), `Scene number`; edycja/usuwanie/zmiana kolejności.
- **Wymagane:** brak.
- **Opcjonalne:** zalecane przy retrospekcjach, zagadkach czasu, różnych wiekach bohaterów albo wielotomowej chronologii.

### 2.9. Chapters
- **Co to jest / dlaczego:** planowanie rozdziału w strukturze **rozdział → scena → strona/ujęcie → panel** oraz pamięć rozdziału (stan otwarcia/zamknięcia, zmiany, ujawnione fakty). Tu powstaje plan stron i paneli.
- **Jak używać:**
  - Lista: `New chapter` (`Title` wymagane; `Summary` i `Source text (used for planning)` zalecane), status planu, `Plan chapter`/`Replan` (Replan kasuje obecne sceny, strony, panele i lettering — grafika zostaje w bibliotece, ale odpina się od paneli), skróty `Pages`, `Narration`, `Delete`.
  - **Chapter detail:** `Chapter & memory` (Title, Summary, Source excerpt — wejście planowania, Opening/Closing state, Character/Location state changes, Important revealed facts); **Scenes** (`Add scene`; edytor: Title, Location, Location state, Time, Weather, Summary, Characters present, Purpose, Opening, Progression, Climax, Ending, Continuity notes, Initial/Final state, Continuity deltas, Beats; `Generate scene`; `Save scene`); akcje planu (statusy wersji planu), `Preview` (wideo), `Generate all missing panels`, `Apply layouts` (gdy projekt ma własne layouty), `Check all panels`; **SourceTrace**, **Animate shots** (klipy AI), **Translated lettering** (tłumaczenie dymków na inne języki), grid stron.
- **Wymagane:** rozdział z `sourceExcerpt` (z analizy albo ręcznie) i `Plan chapter`; przed planowaniem warto uzupełnić pamięć/sceny.
- **Zalecane:** sprawdzenie scen i pamięci po planie; status `Approve`/`Lock` planu przed produkcją.
- **Opcjonalne:** ręczne sceny, własne layouty, tłumaczenie letteringu, animacja ujęć, źródłowy trace.

### 2.10. Pages (film: **Shots**, vertical: **Strip**)
- **Co to jest / dlaczego:** siatka stron/ujęć rozdziału — podgląd gotowości, statusów, komentarzy i wejście do edytora. To główne miejsce pracy nad ilustracjami i letteringiem.
- **Jak używać (lista):** wybór rozdziału; `Play chapter`/preview; `Generate chapter` (bulk z wyceną); `Read strip` (tylko vertical); `Add page` (wybór layoutu; w filmie jedna strona = jeden shot `full-page`); zmiana kolejności, usuwanie strony (grafika zostaje w bibliotece).
- **Edytor strony — zakładki:**
  - **Panel:** `Approve`/`Unapprove`/`Lock`, `Alt text`, `Story beat`, `Shot type`, `Camera angle`, `Characters in panel` (wersje, per postać: expression/pose/action/outfit/position, wybór outfitu), `Location`, `Props`, `Composition`, `Foreground`, `Midground`, `Background`, `Lighting`, `Emotion`, `Action`, `Continuity requirements`, `Negative space` (area/purpose), `Directing` (opcjonalne: camera height, lens, DOF, purpose, focus, ustawienia figur), `Save panel spec`, `Effects` (speed/focus/impact/tone/rain/snow/dust/glow/flashback — rysowane przez aplikację, bez AI), `Image tools` (darmowe: upscale 2×, line art, paleta; AI: repair, remove background, colorize, relight, expression, outpaint), `Compare models`, `Coverage sheet`, `Layout guide` (upload/rysowanie, clean up, line art, wybór z Board, strength `loose`/`strict`, pose w słowach, `Describe pose`), `Panel shape`, `Video shot` (camera move, fade, wykluczenie z wideo, własny minimalny hold), `Clip` (klip AI wideo, opcjonalnie), kadrowanie/focal/zoom, `Run check` (vision QA), seamy w pionowym pasku.
  - **Prompt:** `Generate`/`Regenerate`, `Inspect prompt`, `Masked edit` (zaznacz obszar do edycji), `Prepare page prompts`, `Regenerate with change` (operacja + instrukcja), `Prompt override` (`Load compiled prompt`, `Save`, `Clear`, `Regenerate with edited prompt`).
  - **Versions:** lista wersji, `Compare selected (2)`, `Activate`, `Job`, usuwanie nieaktywnej wersji do kosza, `Upload artwork` (własny obraz od razu jako aktywna wersja).
  - **Lettering:** wektorowe dymki, SFX i captions; edycja tekstu, typu dymku, mówcy, kierunku ogona, kolorów, pozycji/rozmiaru, dopasowanie ramki; `Letter from plan` (gdy auto-placement był wyłączony); `Default styles & bulk actions` (`Fit boxes to text`, `Apply styles + fit`, `Move bubbles off faces`, `Check panels`, usuwanie letteringu); zmiany tekstu nie kosztują wywołań obrazu.
  - **Comments:** wątki do panelu ze zdjęciem/znacznikiem, odpowiedziami, rozwiązywaniem, przypisaniem, @mention i kotwicą na obrazie/wideo.
  - **Page:** `Approve page`/`Unapprove`/`Lock`; `Page purpose`, `Pacing`, `Visual emphasis`, `Page-turn hook` → `Save page plan`; krawędzie strony/paneli, szablon layoutu, własne layouty (zapis do biblioteki, podmiana), `Export page PNG`, preview wideo.
- **Wymagane:** dla każdego panelu aktywna grafika i akceptowalny prompt/spec; dla komiksu czytelnego samodzielnie — lettering (dymki/SFX/captions); dla wideo — narration/segmenty.
- **Zalecane:** layout guide na trudnych kadrach, `Check all panels`, ręczne alt texty, ostylowane dymki.
- **Opcjonalne:** AI image tools, porównanie modeli, coverage sheet, klipy AI, własne layouty, krawędzie, tłumaczenia.

### 2.11. Storyboard
- **Co to jest / dlaczego:** przegląd wszystkich paneli rozdziału w jednym miejscu, z filtrami ukierunkowanymi na problemy: `All`, `No artwork`, `Failed`, `Needs review`, `Check mismatch`, `Not checked`, `Repeated shot`.
- **Jak używać:** wybierz rozdział i filtr; klawiatura: strzałki — nawigacja, `Enter` — otwórz panel w edytorze, `C` — check (po potwierdzeniu kosztu), `G` — regeneracja (po potwierdzeniu kosztu). Przyciski: `Check all panels` (wycena przed uruchomieniem, opcja tylko nieoznaczonych), `Near-duplicates` (skan bez AI: near-identical panele, powtórzona poza/ tło, podobne okładki/miniatury).
- **Wymagane:** brak — narzędzie kontroli.
- **Zalecane:** przejście filtrów `No artwork`, `Failed`, `Check mismatch`, `Needs review`, `Repeated shot` przed eksportem.
- **Opcjonalne:** skan near-duplicates.

### 2.12. Comments
- **Co to jest / dlaczego:** kolejka recenzji — wszystkie wątki komentarzy członków projektu i gości (jeśli reader link na to pozwala), z widokami `Open`/`Resolved`/`All`, filtrem rozdziału i `Assigned to me`; link prowadzi do panelu i zakładki Comments.
- **Jak używać:** komentarze powstają w edytorze (zakładka Comments) lub z linku czytelnika; w wątku można odpowiadać, edytować, rozwiązywać, przypisywać, @mentionować, kotwiczyć do miejsca na obrazie lub czasu w wideo; agenci MCP też czytają/piszą/rozwiązują.
- **Wymagane:** brak.
- **Opcjonalne:** współpraca zespołowa; otwarte wątki pokazują się też w Health/Production run.

### 2.13. Agent
- **Co to jest / dlaczego:** wewnętrzny agent projektu (LLM) — dostaje cel, najpierw tworzy **Plan**, nic nie jest wykonywane bez akceptacji planu; wszystko, co wydaje pieniądze lub zmienia projekt, pyta ponownie (Approval needed). Nie mylić z **Agent access** (globalne połączenia zewnętrznych agentów przez MCP/OAuth/PAT).
- **Jak używać:** `Goal` (wymagane, ≥3 znaki), opcjonalny `Budget (USD)` (puste = bez limitu), wybór modelu (`Thinks with`); `Plan it`; przegląd planu → zatwierdź albo `Or send it back` z uwagami o zmianie planu; śledź `Steps`; `Stop`/approve przy akcjach.
- **Wymagane:** klucz tekstowy (albo paste mode), jasno sformułowany cel.
- **Opcjonalne:** budżet, historia runów, ponowne użycie planu.

### 2.14. Generation
- **Co to jest / dlaczego:** dziennik i kolejka każdego wywołania AI: status, koszt, czas, co dokładnie wysłano; tu widać joby `awaiting_input` w trybie paste.
- **Jak używać:** filtry status/rodzaj; `Inspect` (job detail: prompt, parametry, wejścia/referencje, wynik, użycie, retry/cancel); przy paste mode `Compiled prompt` → wklej odpowiedź w `Waiting for your answer` lub plik; `Example` pokazuje poprawny kształt odpowiedzi.
- **Wymagane:** brak do działania (joby i tak się wykonują); przydatne do debugowania i paste mode.
- **Opcjonalne:** retry/cancel, podgląd kosztów, odzyskiwanie nieudanych zadań.

### 2.15. Prompt lab
- **Co to jest / dlaczego:** projektowe nadpisania reguł wbudowanych promptów (tekstowych i obrazowych) bez ruszania formatu odpowiedzi ani danych; każda wersja jest zapisana i używana przez kolejne joby.
- **Jak używać:** wybierz prompt z listy; edytuj `Rules` (lub `Project rules added to every panel image prompt`); `Preview` (dla obrazowych wybierz rozdział i 1–3 panele) → zobacz `Changes from the built-in` i `Compiled prompt`; wpisz `Note for this version` → `Save as vN and use it`; `Versions` → `Use vN` / `Use the built-in`.
- **Wymagane:** brak — domyślne prompty wystarczają.
- **Opcjonalne / ZAAWANSOWANE:** własne reguły (np. „No blood is shown”, „Keep every sky overcast”), testy A/B wersji, powrót do wbudowanej.

### 2.16. Narration
- **Co to jest / dlaczego:** warstwa tekstu i głosu: linie narracji per rozdział i język (osobne ścieżki językowe na tej samej grafice), segmentacja, synteza TTS, odsłuch, import nagrania, eksport audio.
- **Jak używać:**
  - Wybór rozdziału i `Narration language`; `Default voice`, `Default speed`, `Preview voice`; `Narration style (saved for every chapter)`.
  - `Write narration` (tekst z modelu), `Regenerate (replace)` (kasuje linie poza captionami na stronie), `Apply pause settings` (przerwy z Settings), `Synthesize all missing` (Kokoro/chmura), `Import recording` (Whisper tnie nagranie na segmenty), `Cancel queued synthesis`, `Delete audio` (rozdział lub cały projekt; tekst zostaje).
  - Edycja linii: tekst, przypisanie do panelu, `Caption on page`/`showOnPage`, dzielenie/łączenie segmentów, głos/prędkość segmentu, Synthesize/Regenerate pojedynczego segmentu; `Add line`.
  - `ChapterPlayer`, `Download audio`, link `Narration QA`, `Timeline manifest` + `Export timeline JSON`.
- **Wymagane:** linie narracji przypisane do paneli/stron i aktualne audio dla każdego segmentu (dla wideo); dla komiksu bez wideo narracja jest opcjonalna, chyba że chcesz audiobook/wideo.
- **Zalecane:** spójny styl, przerwy 350/700 ms, Narration QA, słownik wymowy (`Settings → Pronunciation`).
- **Opcjonalne:** wiele języków, import nagrania, kasowanie audio, eksport timeline.

### 2.17. Timing
- **Co to jest / dlaczego:** analiza rzeczywistych długości nagrania względem długości ujęć i `targetRuntime`; wskazuje problemy `long`, `flash`, `still`, `silence` i pozwala je naprawić **na istniejącej grafice** (nic nowego się nie rysuje).
- **Jak używać:** tabela rozdziałów (Length / Voiced / Off); wybierz rozdział → `Minimum hold (s)`, wykres `Shots`, `What is off`; poprawki: **Spread** (rozciąga długą linię na kolejne shoty przez `untilPanelId`), **Holds** (zmiana minimalnego holdu ujęcia w granicach min/max), **Trim or expand narration** (przepisanie wybranych linii do budżetu słów → job `narration_retime`, potem re-voice); `Edit in words` (instrukcja → `VideoEditPlan` do zatwierdzenia); `Preview`.
- **Wymagane:** dla filmu zalecane po syntezie narracji; bez tego render użyje domyślnych holdów.
- **Opcjonalne:** word-budget rewrite, edit-in-words.

### 2.18. Describe
- **Co to jest / dlaczego:** analiza przesłanego obrazu przez model z widzeniem: styl, postać, lokacja, outfit, światło, kompozycja, nastrój, rekwizyty, epoka, technika, poza/układ + własne pytanie; wyniki można zastosować do projektu.
- **Jak używać:** wgraj obraz; opcjonalnie `What is this image?` i `Anything else to ask about the image?`; wybierz aspekty (lub własne pytanie) → `Describe image`; wynik: `Use as project style` (nowa wersja stylu), `Create character` (nowa postać), `Create location` (nowa lokacja) lub skopiuj pola ręcznie. `Earlier descriptions` — biblioteka opisów (międzyprojektowa; ponowne użycie nic nie kosztuje).
- **Wymagane:** klucz z modelem vision (DeepSeek nie czyta obrazów).
- **Opcjonalne:** cała strona; przydatna do wyciągnięcia stylu ze zdjęcia lub zbudowania postaci/lokacji z referencji.

### 2.19. Assets
- **Co to jest / dlaczego:** biblioteka wszystkich plików projektu: kanoniczne referencje, panel art, maski, okładki, eksporty, audio i ich pochodne; z filtrami, tagami, kolekcjami, ulubionymi i widokami `All`/`Favourites`/`Unused`/`Duplicates`/`Trash`.
- **Jak używać:** wyszukiwanie i filtry (typ, postać/miejsce/rekwizyt, źródło, model, daty, tag, kolekcja); zaznaczanie i akcje zbiorcze; szczegóły pliku: `Where it came from` (generated/uploaded/derived/made, model, szablon), `Used by`, `Images like this`, `Derivatives`, `Lineage`, `Metadata`, `Tags`, `Collections`, `Licence and source`; usuwanie (do kosza/permanentnie).
- **Wymagane:** brak do tworzenia, ale obowiązkowe miejsce przy sprzątaniu i audycie.
- **Opcjonalne:** tagi, kolekcje, licencje, bulk actions, czyszczenie nieużywanych/duplikatów.

### 2.20. Exports
- **Co to jest / dlaczego:** deterministyczne eksporty ze struktury stron — bez wywołań AI. Zawiera sprawdzenie gotowości, wycenę/ostrzeżenia i listę eksportów z postępem, pobieraniem i usuwaniem.
- **Formaty:** `PNG/JPG page sequence`, `PDF`, `CBZ`, `EPUB`, `Webtoon vertical strip`, `Print cover`, `Print preflight`, `Layered PSD per page`, `Separated art and lettering (ZIP)`, `Narration audio package`, `Timeline manifest (JSON)`, `Project JSON`, `Full project ZIP package`, `Agent hand-off package`, `Narrated video — page cut (MP4)`, `Narrated video — panel cut, Ken Burns (MP4)`, `Shorts (MP4)`, `YouTube package`.
- **Jak używać:** wybierz `Format`, zakres (`Chapter`/`Whole project`), opcje (scale, JPG quality, PDF size/DPI/margin/bleed/RTL/KDP, webtoon width/gap/chunk, lettering language dla translacji, video resolution/shape/fps/min hold/breath/zoom/framing/partial `Only the first … minutes`/page range, opening hook); `Export`; sprawdź readiness/ostrzeżenia; po zakończeniu pobierz pliki. `Preview in browser first` pojawia się po wybraniu konkretnego rozdziału; `YouTube package` korzysta z najnowszego pełnego wideo i tekstu YouTube (bez częściowych renderów).
- **Wymagane:** dla komiksu: wszystkie panele z grafiką (+ lettering jeśli ma być widoczny); dla wideo: panele z grafiką + aktualne audio narracji; dla `youtube_package`: wyrenderowane pełne wideo + tekst YouTube + miniatura.
- **Zalecane:** `Health` przed eksportem; `Print preflight` i `Print cover` przed drukiem; partial render przed pełnym wideo.
- **Opcjonalne:** PSD/warstwy, agent package, audio package, timeline, Shorts, repurpose.

### 2.21. Repurpose
- **Co to jest / dlaczego:** plan i renderowanie wersji pochodnych z paneli z grafiką: Shorts (domyślnie do 10, 9:16, 30–60 s każdy), trailer (16:9), teaser (9:16), karuzela (10 slajdów), grafiki z cytatami.
- **Jak używać:** ustaw liczbę `Shorts` → `Suggest plan`; `Save plan`; `Write titles, captions and hooks` (job `social_copy`); edytuj każdą pozycję: nazwa, długość, frame, captions, wybór paneli, `Quote`, `Hook line`, `Title`, `Caption`; `Preview`; `Render` pojedynczo lub `Render all` (eksporty tworzą się w `Exports`).
- **Wymagane:** panele z grafiką; dla wideo z narracją — audio; do hooków — lokalny TTS (albo brak hooka).
- **Opcjonalne:** cała strona; zalecana po ukończeniu projektu.

### 2.22. YouTube stats
- **Co to jest / dlaczego:** statystyki publikacji (wyświetlenia, czas oglądania, retencja, subskrybenci, źródła ruchu, kraje, urządzenia, impressions/CTR miniatur, pierwsze 48 h) dla filmów i Shorts, per kanał i per release.
- **Jak używać:** po skonfigurowaniu Google OAuth przez admina połącz kanał (`Connect` / OAuth); dodaj wideo przez `Paste a link` (automatyczna detekcja Shorts po `/shorts/` lub czasie ≤3 min) albo `From my channel`; opcjonalnie `Label`; powiąż z `Export files` lub pozycją planu repurpose (`Came from`); przeglądaj zakładki/statystyki, `Unlink`.
- **Wymagane:** konfiguracja zewnętrzna (Google Cloud OAuth) i połączony kanał — bez tego strona nie ma danych; statystyki nie są wymagane do produkcji.
- **Opcjonalne:** cała strona.

### 2.23. Cost
- **Co to jest / dlaczego:** koszt projektu (i ogólny usage): wydatki wg tokenów/modeli/providerów, podział obraz vs tekst, koszt per operacja, dzienny wykres, eksperymenty z rozmiarem referencji, regeneracje/akceptacja.
- **Jak używać:** przeglądaj filtry/okresy; porównuj koszt z budżetem; wracaj tu po produkcji, żeby ocenić, co zjada budżet.
- **Wymagane:** brak.
- **Opcjonalne:** cała strona; ważna przy optymalizacji kosztów i rozliczeniach.

### 2.24. Settings
- **Co to jest / dlaczego:** konfiguracja projektu (autozapis; widok tylko do odczytu dla widza). Zmiany w wielu polach wpływają na wszystkie przyszłe generacje.
- **Sekcje i najważniejsze pola:**
  - **General:** Title, Language, Description, Project type, Reading direction, Color mode, Author (cover); presety stylu w `World → Style`.
  - **Pages & generation / Shots & generation:** `Shot frame` (film 16:9/9:16) albo `Default page width/height`; `AI budget cap (USD)` (tylko owner; puste = brak capu); `Panel generation quality` (`Low` zalecane); `Page margin`/`Panel gutter` (poza filmem); `Reference derivative max width/height` (eksperymenty koszt/spójność).
  - **Narration & webtoon:** `Narration voice`, `Narration speed`, `Narration words per panel`, `Pause after narration`, `Pause at scene/chapter end`, `Narration style`, `Webtoon width/gap/max chunk height`.
  - **Pronunciation:** tabela `Written term → Spoken as`, `Match case`, `Whole word`, `Preview`; zmiana oznacza powiązane audio jako nieaktualne.
  - **Target runtime:** checkbox `Aim for a runtime` (domyślnie po włączeniu 30 min / 150 WPM / 4–8 s), `Minutes`, `Words per minute`, `Shortest shot (s)`, `Longest shot (s)`; tabela budżet vs zaplanowane vs narracja.
  - **Page layouts** (poza filmem/vertical): biblioteka własnych layoutów.
  - **Page and panel edges:** `Page edge`, `Panel borders` (wavy/torn/rough/brush/burnt).
  - **Video:** `Fade to black at scene breaks`, `Logo watermark` (upload, corner, opacity, size), `Music bed` (upload, volume, ducking), `Intro card`, `Outro card`, `Chapter cards`, `Export frame` (16:9/9:16/1:1), `Export resolution` (720/1080/1440).
  - **Storage:** wiek/cap plików expendable, polityka retencji/akcja Apply.
  - **Thumbnail & YouTube text:** `Thumbnail headline side`, `Title rules`, `Description template` (`{hook}`, `{summary}`, `{title}`, `{author}`), `Default tags`.
  - **Production:** `References to generate in bulk` (`All`/`Main cast and recurring places only`), `Production runs spend` (`Everything now`/`Images in batches`/`Text in batches`/`Everything in batches`), `Save as template`, `Save as channel profile`.
  - **Lettering defaults:** czcionki, rozmiary, kolory dla typów dymków/captions/SFX.
  - **(owner) Visual checks (vision QA):** `Check every generated panel automatically`, `Vision provider`, `Model`, tryby dla każdego aspektu (`Off`/`Flag only`/`Regenerate once`/`Regenerate up to budget`), `Budget for automatic redraws`; `Content filter fallback` (retry po blokadzie polityki treści); **Danger zone:** Archive/Unarchive, Move to trash.
- **Wymagane:** format, rozmiar strony/kadru, budżet (dla produkcji), jeśli planujesz wideo — `targetRuntime` i `Video`; jeśli planujesz komiks — marginesy/gutter, lettering defaults.
- **Zalecane:** `Visual checks`, `Production` policy, `Thumbnail & YouTube text`, `Pronunciation`, `Storage`.
- **Opcjonalne:** własne layouty, krawędzie, template/profil, eksperymenty z derivative, content filter fallback.

---

## 3. Właściwa sekwencja tworzenia

### 3.1. Nowy komiks — pełna ścieżka (comic pages / vertical)

| # | Krok | Gdzie | Co zrobić | Bramka / wymagane |
|---|---|---|---|---|
| 1 | Start | Account / Projects | Dodaj klucze tekst/obraz lub wybierz paste mode; włącz Kokoro (`tts`) jeśli chcesz lokalne audio | co najmniej jeden sposób na tekst |
| 2 | Nowy projekt | Projects → New project | Format `Comic pages` (lub `Vertical scroll`), typ, język, kierunek, kolor, styl, opis; wklej Story/Chapter/Outline/Screenplay/Idea | Title wymagane; format niezmienny po powstaniu stron |
| 3 | Ustawienia | Settings | Rozmiar strony, marginesy/gutter, jakość `low`, budżet, głos/prędkość/pauzy, `Narration words per panel`; opcjonalnie `Target runtime` (jeśli będzie wideo), layouty, krawędzie, lettering defaults, visual checks | budżet zalecany; reszta wg potrzeb |
| 4 | Analiza | Story | `Create & analyze` / `Analyze revision 1` → Review → `Apply to project`; popraw opisy, role, lokacje, rozdziały | wymagane przed cast/world/chapters |
| 5 | Kanon | Bible (+ Timeline) | Dodaj/zweryfikuj fakty `fixed`/`visual`, tajemnice, stany postaci; opcjonalnie Timeline, Continuity, Rule checks | zalecane dla wielorozdziałowych |
| 6 | Cast | Cast | Sprawdź bible, wygeneruj referencje (`full_body`/`portrait`/`outfit`/`expression_sheet`), `Approve`/`Lock`, ustaw `Primary`; dodaj drugoplanowe | główni z approved ref |
| 7 | World | World | Lokacje + referencje, `States over story time`, propsy (`prop`/`prop_multi_angle`), `Style` + `style_reference`, `World notes` | główna lokacja z approved ref; styl |
| 8 | Board / Describe | Board / Describe | (opcjonalnie) moodboard → `Use as`; opisy obrazów → `Use as project style` / `Create character` / `Create location` | opcjonalne |
| 9 | Plan | Chapters | `Plan chapter`; sprawdź `Chapter & memory`, sceny (`location`, `time`, `weather`, `characters`, `beats`, continuity), strony/panele; popraw i `Save`; ustaw status planu | plan + źródłowy excerpt |
| 10 | Strony | Pages → edytor | Sprawdź layouty, kadry, `shotType`/`cameraAngle`, `negativeSpace`, `characters`/outfity, `props`, `composition`; `Add page`/podmień szablon; dla trudnych ujęć `Layout guide` | każdy panel ma sensowny spec |
| 11 | Artwork | Pages/Chapter | `Prepare page prompts` (opcjonalnie) → `Generate all missing panels`/`Generate chapter`; w razie potrzeby `Masked edit`, `Image tools`, `Compare models`, `Upload artwork` | aktywny artwork na każdym panelu |
| 12 | QA obrazu | Storyboard / Panel | `Check all panels`, filtry problemów, `Near-duplicates`; poprawki i wersje | brak `No artwork`/`Failed`/`Check mismatch` (lub świadome) |
| 13 | Lettering | Edytor → Lettering | Dodaj dymki/SFX, `Letter from plan` jeśli trzeba, `Move bubbles off faces`, style, korekta kolejności/czytelności | dla czytelnego komiksu: lettering na stronie |
| 14 | Narracja (opcjonalna) | Narration | `Write narration` lub własny tekst → edycja → `Synthesize all missing` (Kokoro); `Narration QA`; `Pronunciation` | wymagane tylko dla wersji audio/wideo |
| 15 | Pierwszy odbiór | Health | Sprawdź blocking/worth knowing + Accessibility | 0 blocking przed eksportem |
| 16 | Eksport | Exports | PNG/JPG, PDF, CBZ, EPUB, webtoon, PSD/layered; `Print cover` + `Print preflight`; opcjonalnie narrated video; backup `zip_package`/`project_json` | readiness spełnione |
| 17 | Wersje pochodne | Repurpose | (opcjonalnie) Shorts/trailer/teaser/karuzela/cytaty; `Render` | tylko panele z grafiką |

### 3.2. Nowy film 16:9 — pełna ścieżka (film)

| # | Krok | Gdzie | Co zrobić | Bramka / wymagane |
|---|---|---|---|---|
| 1 | Start | Account / Projects | Klucze tekst/obraz lub paste mode; Kokoro (`tts`) lub chmura; dla video clipów opcjonalny klucz dostawcy wideo | sposób na tekst |
| 2 | Nowy projekt | New project | Format `Narrated video (16:9 shots)` (lub `9:16`), styl, opis; wklej tekst; utwórz i analizuj | Title wymagane; format niezmienny po powstaniu stron |
| 3 | Ustawienia | Settings | `Shot frame` 16:9, jakość `low`, budżet, głos/prędkość/pauzy; **Target runtime** (np. 2 min / 150 WPM / 4–8 s); `Video` (fade, logo, music, intro/outro, chapter cards, output); `Thumbnail & YouTube text`; `Production` policy; `Visual checks`; `Content filter fallback` | budżet wymagany dla Production run; target runtime mocno zalecany |
| 4 | Analiza | Story | `Analyze revision` → review → Apply; sprawdź rozdział i sceny w pamięci | wymagane |
| 5 | Kanon | Bible / Timeline | Fakty `fixed` i `visual`, stany postaci (outfit/knowledge/injury), continuity; Timeline jeśli retrospekcje | zalecane |
| 6 | Cast | Cast | Referencje: dla zbliżeń ustaw `Primary` jako `portrait`/`multi_angle`; dodaj `outfit` ref; `Approve`/`Lock`; `Generate all character references` | główni z approved ref |
| 7 | World | World | Lokacje + stany, propsy (`prop_multi_angle` dla bohatera-rekwizytu), `Style` + `style_reference`, `World notes` | główna lokacja z approved ref |
| 8 | Board / Describe | Board / Describe | (opcjonalnie) moodboard/referencje; opis stylu/lokacji/postaci z obrazu | opcjonalne |
| 9 | Plan ujęć | Chapters | `Plan chapter` (`shot-outline` + `scene-shots` / `shot-planning` v4); sprawdź `memory`, sceny, liczbę i treść ujęć; `Save`; status planu | plan + source excerpt |
| 10 | Ujęcia (Shots) | Pages/Shots → edytor | 1 strona = 1 pełnoklatkowy shot 1920×1080; dopracuj `Shot type`/`Camera angle`/composition/lighting/emotion, `Video shot` (motion, fade, hold), `Layout guide`, `Effects`; brak dymków w artworku | spec każdego ujęcia |
| 11 | Artwork | Shots/Chapter | `Prepare page prompts` → `Generate all missing panels`/`Generate chapter`; `Masked edit`/`Image tools`/`Compare models`/`Upload artwork`; `Check all panels` | aktywny artwork każdego ujęcia |
| 12 | Narracja | Narration | `Write narration` (1 linia na shot, bez odwołań do obrazów, TTS-friendly) → edycja/pauzy → `Synthesize all missing`; `Narration QA` (run checks, check audio, opcjonalnie AI); `Pronunciation` | linie + aktualne audio każdego segmentu |
| 13 | Timing | Timing | Ustaw/dostrój `targetRuntime`; przejrzyj `long`/`flash`/`still`/`silence`; `Spread`/`Holds`/`Trim or expand narration`; `Preview` | brak rażących problemów; decyzja świadoma |
| 14 | Opcjonalne wideo | Chapter / Panel | `Animate shots` lub per panel `Video clip` (Still motion darmowe; płatne klipy), `Text on screen`, `Music bed` | opcjonalne; wymaga klucza dla płatnych modeli |
| 15 | Preview | Exports / Timing / Shots | `Preview` (`panel cut` Ken Burns lub `page cut`), sprawdź ruch, przejścia, napisy, tempo; opcjonalnie partial render | przed pełnym renderem |
| 16 | Render | Exports | `Narrated video — panel cut, Ken Burns (MP4)` lub `page cut`: rozdzielczość/aspect/fps/minHold/breath/zoom, `Opening` (hook), `Only the first … minutes` dla testu; wynik `.mp4` + `.srt` (+ `.chapters.txt`) | wszystkie shoty z grafiką + audio |
| 17 | Publikacja | Overview / Exports | `Generate thumbnail` (16:9, nagłówek kompozytowany przez aplikację), `Youtube package text` (tytuły/opis/tagi/pinned/thumbnail headlines), `YouTube package` (ZIP z video+srt+thumbnail+tekst); opcjonalnie `Shorts`, `Repurpose`, `Print`/cover | wideo + tekst + miniatura |
| 18 | Odbiór | Health | Sprawdź blocking/worth knowing; napraw nieaktualne etapy (YouTube text/thumbnail, failed jobs, repeated shots, open comments) | 0 blocking |
| 19 | Archiwizacja | Exports | `Full project ZIP package` / `Project JSON` | opcjonalne, ale zalecane |

### 3.3. Production run — skrót automatyzacji
- **Kiedy:** gdy chcesz jednym przyciskiem przejść `analiza → review → apply → referencje → review → planowanie → prompty → grafika → narracja → audio → thumbnail → tekst YouTube → review → render → eksport YouTube`. Działa też **Update production** (tylko nieaktualne etapy od pierwszego stale; analiza zmian czeka na akceptację; zmienione rozdziały → `Keep current`/`Re-plan`).
- **Jak:** Overview → `Production run`; wybierz model tekst/obraz, zaznacz `reviewGates` (pauzy po analizie, referencjach, przed renderem), `preparePrompts`, `render`, `youtube`; zobacz wycenę (`CostPlan`) i budżet; `Start`.
- **Wymagane:** budżet projektu (`AI budget cap`); dla kroków obrazowych/thumbnaila klucz obrazowy (paste mode nie tworzy obrazów); klucze dla wybranych modeli. W paste mode tekstowe kroki czekają na odpowiedzi w `Generation`.
- **Opcjonalne:** wyłącz `reviewGates` tylko gdy ufasz promptom (wtedy najnowszy draft referencji bez approved jest automatycznie zatwierdzany); wyłącz `render`/`youtube` dla samego planu/artworku.

---

