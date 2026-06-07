# Contributing

## Mandatory Workflow: Every Change Goes Through a PR

No exceptions, including small fixes. Never commit directly to `main` or `dev`.

### Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready, protected. Only receives merges from `dev` (release PRs) |
| `dev` | Integration branch. All feature/fix branches target this |
| `feature/*` / `fix/*` / issue branches | Where actual work happens |

### Steps

```bash
# 1. File an issue
gh issue create --title "..." --label "bug"

# 2. Branch from dev, tied to the issue
git checkout dev && git pull origin dev
gh issue develop <N> --checkout

# 3. Before EVERY commit, confirm you're not on main/dev
git branch --show-current

# 4. Commit (conventional commits — see below), push, open PR → dev
git push -u origin <branch>
gh pr create --base dev
```

### Release Flow

- Feature/fix work merges to `dev`
- A `dev → main` PR triggers `semantic-release`, which determines the version bump from commit history and publishes a GitHub release
- A `sync-main-to-dev` workflow then automatically merges `main` back into `dev`

> ⚠️ **Always merge `dev → main` release PRs with the regular merge method, never squash.** Squashing collapses individual `feat:`/`fix:` commits into one non-conventional title, and `commit-analyzer` then sees "no conventional commits → no release." It also breaks GitHub's "Closes #N" auto-close, which only fires when the closing commits land on the **default branch** (`main`).

## Conventional Commits

| Prefix | Effect |
|---|---|
| `feat:` | New feature → **minor** version bump |
| `fix:` | Bug fix → **patch** version bump |
| `docs:` | Documentation only → no release |
| `chore:` | Maintenance/tooling → no release |
| `refactor:` / `test:` | No release |
| `BREAKING CHANGE:` footer | → **major** version bump |

commitlint + Husky enforce this format on every commit — don't bypass with `--no-verify`.

## Code Conventions

- Pure functions in `src/core/` — no side effects, fully testable
- Static class methods (e.g. `BookWeightingService.applyWeights(...)`)
- `progressCallback?: (message: string) => void` for streaming progress to the GUI
- Named exports only — no default exports
- Edit `.ts` test/source files, never the compiled `.js` outputs

## Before You Open a PR

```bash
pnpm test
pnpm run lint
pnpm run typecheck
```

See **[Testing](Testing)** for more on test conventions and fixtures.
