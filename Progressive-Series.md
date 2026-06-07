# Progressive Series

## The Problem

Some light novel series ship as two related but separately-numbered series:

- A **"Progressive"** retelling — a more detailed version that should be read first (e.g. *"Sword Art Online: Progressive Light Novel #1–9"*)
- The **main series**, whose numbering restarts at #1 (e.g. *"Sword Art Online Light Novel #1–28"*)

Naive series detection would treat these as two unrelated series and might surface main-series book #1 before you've read the Progressive books that precede it chronologically.

## How It's Detected

`SeriesDetector.detectProgressiveSeries(seriesName)` recognizes series names ending in `": Progressive"` (case-insensitive) and extracts the base series name:

```typescript
detectProgressiveSeries("Sword Art Online: Progressive")
// → { isProgressive: true, baseSeries: "Sword Art Online" }
```

`SeriesDetector.isBaseSeriesForProgressive(seriesName, progressiveSeriesName)` then links a candidate base series back to its Progressive variant.

## Reading Order Rules

`ActiveSeriesService.isNextInActiveSeriesWithProgressive()` enforces:

1. **Progressive active** → only surface the next Progressive book
2. **Progressive complete** → unlock main series book #1
3. **Main series active** → surface the next main-series book as usual
4. **No Progressive variant exists** → treat the series normally

```
Reading Order Enforced:
1. Read Progressive #1–9 first
2. Only after Progressive is complete, show SAO #1
3. Continue with SAO #2, #3, ...
```

## Curated Reading Sheet Behavior

The Curated Reading sheet respects the same ordering:
- Shows Progressive #1 if you haven't started the series
- Shows the next Progressive book while you're mid-Progressive
- Only shows main-series #1 once Progressive is finished
- Shows the next main-series book once you've moved on to it

## Relevant Files

- `src/core/SeriesDetector.ts` — Progressive detection + base-series linking
- `src/services/ActiveSeriesService.ts` — Progressive-aware continuation logic
- `src/services/GoodreadsCSVService.ts` — `getAllBooks()` helper used to evaluate Progressive completion
- `tests/unit/SeriesDetector.test.ts` — Progressive detection test coverage
