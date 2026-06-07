# Testing

## Running Tests

```bash
pnpm test              # run the full suite
pnpm test:coverage     # generate coverage → coverage/
pnpm test:watch        # watch mode while developing
```

Run a subset by name pattern:

```bash
pnpm test -- SeriesProgressionTimelineService
```

## Conventions

- **Jest** with **ts-jest**; both `.ts` and compiled `.js` test files exist in the tree — **always edit the `.ts` source**, never the compiled `.js`
- **TDD** — write the failing test first, then implement
- Unit tests **mock** external services (Google Sheets, filesystem)
- Integration tests use **real fixtures that simulate the data shape** — never mock Google Sheets there (a past mismatch between mocked and real data shapes caused production issues)
- Shared fixtures live in `tests/fixtures/sampleData.ts`
- **Core business logic** (`src/core/`) targets 100% coverage — it's pure and side-effect-free, so it should be fully testable

## Structure

```
tests/
  unit/             — per-service unit tests
  integration/      — end-to-end flow tests
  fixtures/         — shared test data (sampleData.ts/.js)
```

## Before Opening a PR

```bash
pnpm test
pnpm run lint
pnpm run typecheck
```

Husky's pre-commit hook runs `eslint --fix` + `prettier --write` via lint-staged automatically — don't bypass it with `--no-verify`; fix the underlying issue instead.
