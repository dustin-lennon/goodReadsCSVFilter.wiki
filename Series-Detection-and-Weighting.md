# Series Detection & Weighting

## The Problem with Naive Weighting

Weighting every book in a series equally lets prolific series (30+ books) dominate a selection wheel — even books you have no intention of reading next. This system instead identifies which series you're **actively engaged with** and weights only the **next sequential book** in each.

## Active Series Detection

A series counts as "active" if it appears in:
- `currently-reading`
- `reading-next`
- `read`, **and** finished within the last 2 years

`ActiveSeriesService.detectActiveSeries()` scans these shelves from your GoodReads CSV export to build the active-series set.

## Series Pattern Matching

`SeriesDetector` recognizes common GoodReads title formats:

```
"Cross Fire (Alex Cross, #17)"            → Alex Cross, book 17
"The Hunger Games (The Hunger Games, #1)" → The Hunger Games, book 1
"Harry Potter: Chamber of Secrets"        → Harry Potter series
"Book Title (Series Name)"                → Series Name
```

## Weighting Algorithm

For every book on your `to-read` shelf:

```typescript
const activeSeries = await ActiveSeriesService.detectActiveSeries(csvFilePath);

for (const book of toReadBooks) {
  if (ActiveSeriesService.isNextInActiveSeries(book, activeSeries)) {
    weight = 5; // next book in an active series
  } else {
    weight = 1; // everything else
  }
}
```

- **5x weight** — the book is the next sequential entry in a series you're currently reading, about to read, or recently finished
- **1x weight** — everything else (mid-series books you haven't reached, standalones not next in line, etc.)

This produces a wheel that's meaningfully weighted toward continuity without one series swallowing every slot.

## Curated Reading Sheet

A second, decluttered sheet (`BookWeightingService` + `GoogleSheetsService`) shows only:
- **First books** in any series — good entry points
- **Next books** in active series — ready to continue right now
- **Standalone books**

Mid-series books you haven't started are filtered out, making it much easier to actually pick something.

## Progressive Series

Some light-novel series (e.g. Sword Art Online) have a "Progressive" retelling that must be finished before the main series unlocks — even though the main series' numbering restarts at #1. See **[Progressive Series](Progressive-Series)** for how that's handled.
