# Meter Installation Daily Tracker

Dashboard for daily meter installation (Level-2 verification) counts for 10 team members.

- Upload the consumer meter installation CSV (read in the browser, nothing is sent anywhere)
- Date-wise daily count per person, totals, grand total, target and gap
- Sortable tables (high to low / low to high), date range filter, CSV export

## Run
Open `index.html` in a browser, or enable GitHub Pages (Settings > Pages > Deploy from branch > main / root).

## Note
Outside claude.ai the page runs in "Local only" mode: data lives in the browser until refresh.
For a shared live database, add Firebase Firestore to the `save()` and `boot()` functions in `index.html`.
