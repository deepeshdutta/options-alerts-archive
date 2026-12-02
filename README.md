# Options Alerts Archive

A public, read-only archive of the weekday **options profit alerts + market briefs** for two Robinhood accounts (individual and Roth IRA). Each day has one JSON file in `data/`, and `index.html` is a simple date-picker page that renders it.

## What's here

- `index.html` — static viewer page (plain HTML/CSS/JS, no build step, no external calls). Pick a date to see that day's runs.
- `data/YYYY-MM-DD.json` — one file per weekday, Oct 13 – Dec 1, 2026 to start. Each file holds that day's runs (3:30 PM and 9:45 PM; 7:30 PM only from Dec 2, 2026), per account: open short options (premium received vs. cost to close, profit, % captured, flags), the 100+ share watchlist, the market brief, stock news, and an honest list of gaps where data is missing.
- The data is the user's public portfolio history. Nothing here is investment advice.

## View it

Open the GitHub Pages site and pick a date. Dates with data are listed under the picker. Weekends have no runs; a few weekdays (Nov 4 and Nov 9, 2026) have no saved records — the page says so rather than inventing anything.

## Nightly updates

Each weekday the 7:30 PM run writes the new day's JSON locally and uploads it to Google Drive. New days reach this repo by adding `data/YYYY-MM-DD.json` and pushing — every push needs the user's approval tap, same as the Robinhood cash portal. No auto-push is set up.
