# Ringside Radar data

Show, champion and ranking data for the Ringside Radar app: WWE, AEW, TNA and the other majors, plus about 250 US indie promotions nationwide.

- `data-src/`: the editable sources (see the app project's DATA.md for every field).
- `scripts/build-data.mjs`: validates the sources and writes `data-bundle/ringsideradar-data.json`.
- `data-bundle/ringsideradar-data.json`: the file the app downloads.
- `data-bundle/places.json`: every US and Canadian town (1,000+ people) for the app's town search (wrestler "Based in",
  promoter Find talent). Built once by `scripts/build-places.mjs` from the `cities.json` package; the weekly update doesn't touch it.
- `UPDATE.md`: the weekly update routine (Mondays).
- `data-src/pwi.txt`: the PWI 500 and Women's 250 lists the rankings start from (used in the formula, never shown; the newest edition of each list ranks first).

## How the rankings work (Rankings v2, app 1.2.7)

The formula is `computeRankings` in the app repo (`src/lib/ranking.ts`); this repo only supplies the data.

- **PWI:** up to 300 points for #1 on a cube curve (`300 × (1 − (rank−1)/size)³`). It fades by half every 182 days,
  counted for everyone from the cutoff of the *older* of the current PWI 500 and Women's 250, so both lists fade
  together. A new edition resets the fade.
- **Results:** the last 12 months, scaled so the best wrestler gets 300 points:
  - record: wins weighted by promotion strength (tier weight Local 1, Regional 3, National indie 8, Major 20, ×0.75–1.25
    by viewership + attendance) and by the opponent's strength; losses cost a little.
  - titles: days held × prestige (world 1, secondary 0.3, tag 0.25) × the title's **program strength**, plus 25 while the
    reign is current. Program strength = tier weight × (0.75 + 0.5 × program score / 99), where the program score is the
    promotion ranking (half star power, a quarter viewership, a quarter attendance) from a first pass. Raw and SmackDown
    are separate programs; a WWE title goes with its current champion's brand (`data-src/brands.tsv`).
  - activity (how often they wrestle) and big matches (title matches by prestige).
  - **Recency:** each match, and the days of each reign (at the reign's midpoint), count `0.3 + 0.7 × 0.5^(age/60 days)`:
    this week 100%, 2 months 65%, 4 months 48%, a year ago ~31%. The current-champion bonus and activity aren't faded.
- The app's ranking styles (Standard, Hot right now, Champions first, Year in review, Fan favorites) scale the PWI,
  record, titles, activity, big-match and popularity parts. Weekly snapshots over the year give the movement arrows.
- `data-src/photos.tsv`: free-licensed wrestler photos from Wikimedia Commons, credited in the app.
- `scripts/add-shows.mjs`: adds new shows from a pipe-separated list, creating cities and promotions (`npm install` first).
- `docs/`: privacy policy, account deletion page and support page (GitHub Pages).

Rebuild after editing: `node scripts/build-data.mjs`
