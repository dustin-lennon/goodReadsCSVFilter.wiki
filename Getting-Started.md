# Getting Started

## Prerequisites

- Node.js 18+
- pnpm package manager
- A Google Cloud Project with the Sheets API enabled

## Install

```bash
git clone https://github.com/dustin-lennon/goodReadsCSVFilter.git
cd goodReadsCSVFilter
pnpm install
```

## Google Sheets API Setup

The app exports your weighted reading list to Google Sheets, so it needs OAuth credentials before first run.

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or pick an existing one)
3. Enable the **Google Sheets API**
4. **Credentials** → **Create Credentials** → **OAuth 2.0 Client IDs**
5. Choose **Desktop Application** as the type
6. Download the credentials JSON and rename it to `client_secret.json`

### Where to put `client_secret.json`

**Running from source (CLI/GUI):**
- Project root, alongside `package.json`

**Running an installed build (.dmg / .exe / .AppImage):**

| OS | Path |
|----|------|
| macOS | `~/Library/Application Support/GoodReads Book Weighting System/client_secret.json` |
| Windows | `%APPDATA%\GoodReads Book Weighting System\client_secret.json` |
| Linux | `~/.config/GoodReads Book Weighting System/client_secret.json` |

If you have a `sheet-id.txt` from a previous run, place it in the same directory to keep writing to the same sheet.

## First Run

1. Launch the app (`pnpm start` for CLI, `pnpm run start:gui` for GUI)
2. A browser window opens for Google OAuth — sign in and grant Sheets access
3. The app saves a `token.json` so you only authenticate once
4. Select your GoodReads CSV export (Export your library from `goodreads.com/review/import`)
5. The app analyzes your shelves, applies weighting, and writes results to a new (or existing) Google Sheet, then gives you a link to it

## Optional: AI Book Chat (Anthropic API key)

The GUI's **Book Chat** tab is a spoiler-aware discussion companion powered by Claude. It is **not** bundled with or proxied through the app — it calls the Anthropic API directly using a key **you provide and pay for yourself**.

1. Get a key at [console.anthropic.com](https://console.anthropic.com/)
2. In the GUI, click the gear icon → **Settings**, paste your key, save
3. Usage is billed to your own Anthropic account

If you skip this, every other feature (CSV analysis, weighting, Google Sheets export) still works fully — only Book Chat requires it.

See **[Usage](Usage)** for the differences between the CLI, GUI, and standalone-executable modes, and **[Troubleshooting](Troubleshooting)** if something goes wrong.
