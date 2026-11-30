# Ringside Radar data

Show, champion and ranking data for the Ringside Radar app: WWE, AEW, TNA and the other majors, plus about 250 US indie promotions nationwide.

- `data-src/`: the editable sources (see the app project's DATA.md for every field).
- `scripts/build-data.mjs`: validates the sources and writes `data-bundle/ringsideradar-data.json`.
- `data-bundle/ringsideradar-data.json`: the file the app downloads.
- `data-bundle/places.json`: every US and Canadian town (1,000+ people) for the app's town search (wrestler "Based in",
  promoter Find talent). Built once by `scripts/build-places.mjs` from the `cities.json` package; the weekly update doesn't touch it.
- `UPDATE.md`: the weekly update routine (Mondays).
- `data-src/pwi.txt`: the PWI 500 and Women's 250 lists the rankings start from (used in the formula, never shown; the newest edition of each list ranks first).
- `data-src/ranking.json`: ranking settings that override the app's defaults (app 1.2.8+; see below).
- `data-src/photos.tsv`: free-licensed wrestler photos from Wikimedia Commons, credited in the app.
- `scripts/add-shows.mjs`: adds new shows from a pipe-separated list, creating cities and promotions (`npm install` first).
- `docs/`: privacy policy, account deletion page and support page (GitHub Pages).

Rebuild after editing: `node scripts/build-data.mjs`

## How the rankings work (Rankings v3, app 1.2.8)

The formula is `computeRankings` in the app repo (`src/lib/ranking.ts`). Every number in it can be overridden here in
`data-src/ranking.json` (app 1.2.8 and later), so the formula can be tuned with a data push instead of a store release.

- **PWI:** up to 300 points for #1 on a cube curve (`300 × (1 − (rank−1)/size)³`), fading by half every 182 days,
  counted for everyone from the cutoff of the *older* of the current PWI 500 and Women's 250 (both fade together; a new
  edition resets the fade). A placing earned outside WWE/AEW counts a little less: × (0.6 + 0.4 × home program
  strength / the strongest program's).
- **Results:** the last 12 months, scaled so the best wrestler gets 400 points:
  - **record:** a win is worth `1 + 3 × opponent^1.5` (opponent strength 0–1 from a first full ranking, PWI included);
    a loss costs `1 − 0.6 × winner strength`; the total is multiplied by `0.25 + 1.5 × smoothed win rate`, so 6-0 beats 7-4.
  - **titles:** days held × prestige (world 1, secondary 0.15, tag 0.15) × the title's **program strength**, plus 40
    while the reign is current, counted double. A WWE title goes with its current champion's brand
    (`data-src/brands.tsv`).
  - **program strength:** for the majors `20 × (0.15 + 1.1 × (program score / best major score)³)`, where the program
    score is the promotion ranking (half star power, a quarter viewership, a quarter attendance; Raw and SmackDown
    separate) from a first pass. WWE and AEW ≈ 24–25, NJPW ≈ 11, AAA ≈ 10, CMLL ≈ 8, NXT ≈ 7, TNA and ROH ≈ 6. Indies
    keep tier weight (Local 1, Regional 3, National indie 8) × 0.75–1.25 by viewership + attendance. Matches count by
    the same strength.
  - activity (how often they wrestle) and big matches (title matches by prestige).
  - **Recency:** each match, and the days of each reign (at the reign's midpoint), count `0.3 + 0.7 × 0.5^(age/60 days)`.
    The current-champion bonus and activity aren't faded.
- The app's ranking styles (Standard, Hot right now, Champions first, Year in review, Fan favorites) scale the PWI,
  record, titles, activity, big-match and popularity parts. Weekly snapshots over the year give the movement arrows.
