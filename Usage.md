# Usage

The system runs in three interchangeable modes — all share the same core series-detection and weighting logic, so results are identical regardless of which you pick.

## 📟 CLI

```bash
pnpm start
```

- Runs entirely in the terminal with text progress output
- Minimal resource usage, good for scripting/automation
- Best on servers or headless systems

## 🖥️ GUI (Electron)

```bash
pnpm run start:gui
```

- Step-by-step desktop wizard with visual progress tracking
- Results shown in organized cards with direct links to the generated Google Sheet
- Includes the **AI Book Chat** tab (requires an Anthropic API key, configured via the in-app Settings modal) — a spoiler-aware discussion companion for whatever book you're currently reading

### Screenshots

**Processing results — total books, high-priority count, weight ratio:**

![Book Processing results](images/gui-results.png)

**High-priority series continuations, ranked by weight:**

![High-priority books list](images/gui-high-priority-list.png)

**Series progression timeline — read/in-progress/to-read breakdown per series:**

![Series progression timeline](images/gui-series-timeline.png)

**AI Book Chat — spoiler-aware discussion companion:**

![Book Chat tab](images/gui-book-chat.png)

**Settings — add your Anthropic API key for AI features:**

![Settings modal](images/gui-settings.png)

## 📦 Standalone Executable

```bash
pnpm run build:executable
# or
node build-executable.js
```

Produces a platform-specific build in `dist-executable/`:
- **macOS:** `.dmg` (arm64)
- **Windows:** `.exe` (NSIS installer)
- **Linux:** `.AppImage`

Install/run it like any desktop app — no Node.js or pnpm required on the target machine. Good for distributing to non-technical users.

> macOS users: see **[Troubleshooting](Troubleshooting)** for the Gatekeeper "app is damaged" warning on unsigned builds.

## Which should I use?

| If you... | Use |
|---|---|
| Are comfortable in a terminal, want to script it | **CLI** |
| Want a visual wizard + the AI book chat feature | **GUI** |
| Want to hand it to someone without dev tools installed | **Executable** |

## Output: Two Sheets

Every run produces:
1. **Main weighted list** — every to-read book with its weight (5x or 1x) and the reasoning behind it
2. **Curated Reading sheet** — a decluttered subset containing only series-openers, next-in-series continuations, and standalone books (no mid-series clutter), ideal for feeding a book-selection wheel

See **[Series Detection & Weighting](Series-Detection-and-Weighting)** for how the weights are computed.
