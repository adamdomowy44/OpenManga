## Wyniki wyszukiwania — przewodniki tworzenia contentu w OpenManga

### Oficjalne przewodniki (repozytorium GitHub)

| Dokument | Co zawiera |
|---|---|
| [README](https://github.com/pr0h0/OpenManga) | Pełny opis pipeline'u, presety, formy eksportu, konfiguracja providerów, indeks dokumentacji |
| [docs/WITHOUT_API_KEYS.md](https://github.com/pr0h0/OpenManga/blob/master/docs/WITHOUT_API_KEYS.md) | Krok po kroku cały pipeline ręcznie: paste mode (bez kluczy API), upload artworku, lokalna narracja |
| [docs/ANSWER_FORMATS.md](https://github.com/pr0h0/OpenManga/blob/master/docs/ANSWER_FORMATS.md) | Format każdej odpowiedzi dla paste mode (pola, typy, przykłady) |
| [docs/AI_PIPELINE.md](https://github.com/pr0h0/OpenManga/blob/master/docs/AI_PIPELINE.md) | Analiza → planowanie → panele → narracja, rozwiązywanie providerów per run |
| [docs/PROMPT_SYSTEM.md](https://github.com/pr0h0/OpenManga/blob/master/docs/PROMPT_SYSTEM.md) | Szablony promptów, walidacja, naprawa odpowiedzi |
| [docs/IMAGE_REFERENCES.md](https://github.com/pr0h0/OpenManga/blob/master/docs/IMAGE_REFERENCES.md) | Kanoniczne referencje postaci/lokacji, pochodne, co jest wysyłane w żądaniu |
| [docs/VIDEO_EXPORT_REFERENCE.md](https://github.com/pr0h0/OpenManga/blob/master/docs/VIDEO_EXPORT_REFERENCE.md) | Renderowanie page cut i panel cut (Ken Burns), napisy, przejścia |
| [docs/AI_VIDEO.md](https://github.com/pr0h0/OpenManga/blob/master/docs/AI_VIDEO.md) / [docs/VIDEO_PROVIDERS.md](https://github.com/pr0h0/OpenManga/blob/master/docs/VIDEO_PROVIDERS.md) | Klipy wideo per shot, reklamy z briefu, muzyka, providerzy |
| [docs/PRINT.md](https://github.com/pr0h0/OpenManga/blob/master/docs/PRINT.md) | Druk książki: wnętrze, okładka, preflight, soft proof |
| [docs/COSTS.md](https://github.com/pr0h0/OpenManga/blob/master/docs/COSTS.md) | Zmierzone koszty providerów i kontrola budżetu w aplikacji |
| [docs/REQUIREMENTS.md](https://github.com/pr0h0/OpenManga/blob/master/docs/REQUIREMENTS.md) / [docs/DEPLOYMENT.md](https://github.com/pr0h0/OpenManga/blob/master/docs/DEPLOYMENT.md) | Wymagania sprzętowe, Docker, env, backup |
| [docs/MCP.md](https://github.com/pr0h0/OpenManga/blob/master/docs/MCP.md) / [docs/MCP_TOOLS.md](https://github.com/pr0h0/OpenManga/blob/master/docs/MCP_TOOLS.md) | Praca agentów (ChatGPT/Claude) nad projektami przez MCP |

### Materiały praktyczne / przykłady

- [pr0h0/openmanga-samples](https://github.com/pr0h0/openmanga-samples) — dwa gotowe projekty do importu („The Backward Hour": comic 29 paneli / 8 stron oraz film 16:9 13 shotów), z `story.json`, opisem importu i release assets.
- [pr0h0.me/projects/openmanga](https://pr0h0.me/projects/openmanga) — strona projektowa z opisem workflow.
- [gitdiagram.com/pr0h0/openmanga](https://gitdiagram.com/pr0h0/openmanga) — diagram architektury.
- [repocloud.io/details/openmanga](https://repocloud.io/details/openmanga/) i [madewithwhat.net/hono/project/openmanga](https://madewithwhat.net/hono/project/openmanga/) — strony third-party z podsumowaniem funkcji (hosting/listing, nie tutoriale).

### Poza OpenManga (ogólne, oznaczone jako nieoficjalne)

- [The Complete Guide to AI Manga Production (note.com)](https://note.com/douga_hanbai/n/ne7172d7ea4a6?hl=en) — przewodnik po produkcji mangi z użyciem LLM (prompty do fabuły, postaci, storyboardu, dialogów); nie dotyczy OpenManga, ale pasuje do etapów story/planowanie.

### Wniosek

Nie znaleziono dedykowanych tutoriali wideo ani artykułów krok-po-kroku specyficznych dla OpenManga poza oficjalną dokumentacją w repo. Najbliżej „przewodnika tworzenia contentu" są: `README` + `docs/WITHOUT_API_KEYS.md` + `docs/ANSWER_FORMATS.md` (pełny ręczny pipeline) oraz `openmanga-samples` (do nauki na gotowym projekcie). Te same dokumenty są zdublowane lokalnie w `docs/` tego katalogu.

---
Źródła: [pr0h0/OpenManga](https://github.com/pr0h0/OpenManga), [openmanga-samples](https://github.com/pr0h0/openmanga-samples), [pr0h0.me](https://pr0h0.me/projects/openmanga), [gitdiagram](https://gitdiagram.com/pr0h0/openmanga), [RepoCloud](https://repocloud.io/details/openmanga/), [madewithwhat](https://madewithwhat.net/hono/project/openmanga/), [note.com](https://note.com/douga_hanbai/n/ne7172d7ea4a6?hl=en)