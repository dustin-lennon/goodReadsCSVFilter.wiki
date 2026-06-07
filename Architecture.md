# Architecture

```
src/core/           — Domain types + pure business logic (no side effects)
  types.ts          — Shared interfaces/enums (Book, SeriesInfo, WeightedBook, etc.)
  SeriesDetector.ts — Series pattern matching + Progressive series handling
  BookWeightingApp.ts — Main orchestrator (CLI + GUI variants)

src/services/       — Business logic with external I/O
  GoodreadsCSVService.ts               — CSV parsing, shelf filtering
  ActiveSeriesService.ts               — Active series detection + Progressive logic
  BookWeightingService.ts              — 5x/1x weighting algorithm
  GoogleSheetsService.ts               — OAuth, sheet create/write, Curated Reading sheet
  SeriesProgressionTimelineService.ts  — Timeline generation
  BookChatService.ts                   — AI book-discussion companion (Anthropic API)
  AppSettingsService.ts                — Persisted app settings (e.g. Anthropic API key)

src/gui/            — Electron GUI (main process + renderer)
src/utils/          — errorHandler, pathResolver, timelineFormatter
src/auth.ts         — Google OAuth flow
src/cli.ts          — CLI entry point
```

## Layering Principles

- **`src/core/`** holds pure functions with no side effects — easy to unit test, target 100% coverage
- **`src/services/`** wraps external I/O (filesystem, Google APIs, Anthropic API) around the core logic
- **`src/gui/`** is the Electron presentation layer; it calls into the same services the CLI uses via IPC, so CLI and GUI produce identical results
- Static class methods throughout (e.g. `BookWeightingService.applyWeights(...)`)
- `progressCallback?: (message: string) => void` is the standard pattern for streaming progress to the GUI

## Electron Process Model

- `src/gui/main.ts` — Electron main process; owns the window, registers IPC handlers, talks to services
- `src/gui/renderer.js` / `renderer.html` — renderer process UI; communicates with main via `ipcRenderer.invoke`
- `nodeIntegration: true`, `contextIsolation: false` — renderer can `require()` Node modules directly (e.g. `marked`, `dompurify` for the AI chat's markdown rendering)

## Key Domain Concepts

- **Active series** — series from currently-reading, reading-next, or read within the last 2 years
- **5x weight** — next sequential book in an active series
- **1x weight** — everything else
- **Curated Reading sheet** — only first books, next-in-series continuations, and standalones (no mid-series clutter)
- **Progressive series** — e.g. "SAO: Progressive" must be finished before the main "SAO" series unlocks (see **[Progressive Series](Progressive-Series)**)

## External Dependencies

- `client_secret.json` — Google OAuth credentials (gitignored, must exist to run)
- `token.json` — cached OAuth token after first auth (writable-path logic in `pathResolver.ts`)
- `sheet-id.txt` — persisted Google Sheet ID, so re-runs update the same sheet
