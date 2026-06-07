# Troubleshooting

## macOS: "App is damaged and can't be opened"

Released `.dmg` builds aren't code-signed or notarized (no Apple Developer ID). macOS quarantines apps downloaded from the internet, and Gatekeeper shows this misleading message for **unsigned** apps — it doesn't mean the download is actually corrupted.

**Fix:** after copying the app to `/Applications`, run:

```bash
xattr -cr "/Applications/GoodReads Book Weighting System.app"
```

Then open it normally (or right-click → **Open** on first launch).

## Windows: "Windows protected your PC"

The released `.exe` (NSIS installer) isn't code-signed (no code-signing certificate), so Windows SmartScreen flags it as coming from an "Unknown publisher" — same root cause as the macOS warning above, just Windows' version of it.

**Fix:** click **More info** → **Run anyway** to proceed with installation.

## "client_secret.json not found"

- Confirm the file is in the right location for your run mode — see **[Getting Started](Getting-Started)**
- Confirm the filename is exactly `client_secret.json` (watch out for `client_secret.json.txt` from browser downloads that hide extensions)

## Authentication Issues

- Delete `token.json` (location depends on platform — see `pathResolver.ts` / **[Getting Started](Getting-Started)**) and re-authenticate
- Confirm you're signing in with the Google account that has Sheets API access enabled on the linked Cloud project
- Confirm the **Google Sheets API** is actually enabled in your Cloud project

## GUI Won't Start

1. Try the standalone launcher: `node start-gui.js`
2. Check the Electron install: `pnpm run build:gui && ./node_modules/.bin/electron --version`
3. Fall back to the CLI: `pnpm start` (same underlying logic, identical results)

## Permission Errors (macOS/Linux)

```bash
chmod +x start-gui.js
chmod +x node_modules/.bin/electron
```

Also check your OS's privacy/security settings if the app can't read your CSV file.

## AI Book Chat Errors

- "Anthropic API key not configured" — add your key via the in-app **Settings** modal (GUI → gear icon)
- If responses seem off-topic, note that the chat is intentionally constrained by a system prompt to stay focused on the specific book and redirect tangents back to it
