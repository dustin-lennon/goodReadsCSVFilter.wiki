# GoodReads CSV Filter Wiki

A TypeScript Electron/CLI app that intelligently weights books on your GoodReads to-read shelf based on **series continuation analysis**, then exports them to Google Sheets for use with a book selection wheel.

## Pages

- **[Getting Started](Getting-Started)** — install, Google Sheets API setup, first run
- **[Usage](Usage)** — CLI vs GUI vs standalone executable, which to pick
- **[Series Detection & Weighting](Series-Detection-and-Weighting)** — how active series detection and the 5x/1x weighting algorithm work
- **[Progressive Series](Progressive-Series)** — how "Progressive" retellings (e.g. Sword Art Online) are sequenced before the main series
- **[Architecture](Architecture)** — project structure, core vs services vs gui layers
- **[Testing](Testing)** — running the test suite, coverage, conventions
- **[Troubleshooting](Troubleshooting)** — common errors, including the macOS "app is damaged" Gatekeeper warning
- **[Contributing](Contributing)** — branch strategy, conventional commits, PR workflow, release process

## Quick Links

- [Repository](https://github.com/dustin-lennon/goodReadsCSVFilter)
- [Releases](https://github.com/dustin-lennon/goodReadsCSVFilter/releases)
- [Issues](https://github.com/dustin-lennon/goodReadsCSVFilter/issues)
