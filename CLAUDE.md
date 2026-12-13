# my runD+ — guidance for Claude Code sessions

Static trail running race log for several athletes, published with GitHub Pages at
`https://mattiantonini.github.io/myrun-dplus/`. See README.md for the full data model.

## Hard constraints (do not break)

1. No build step, bundler, framework, `package.json` or `npm install`. Plain HTML, CSS and vanilla ES modules.
2. The only runtime dependency is Leaflet 1.9.4 from unpkg, pinned, with SRI hashes (in `index.html`). GPX parsing, charts, sorting, filtering and routing are hand-written.
3. All persistence is in `data/`, one folder per athlete: `data/athletes/<athlete-id>/`. The site only reads it with `fetch()`.
4. Relative URLs only (the site is served from `/myrun-dplus/`).
5. Pages deploys from branch `main`, folder `/`. Keep `.nojekyll`. No GitHub Actions deploy workflow.
6. Dev tooling uses Node built-ins only, run with plain `node`.
7. Small readable modules, JSDoc on exported functions, no dead code.

## Data contract

- `data/site.json`: `{ title, locale, defaultAthlete, athletes: [folder names in display order] }`.
- `data/athletes/<id>/athlete.json`: `id` (= folder name), `name`, optional `bio`, `club`, `avatar`, `color`, `links`.
- `data/athletes/<id>/races.json`: array. Required per race: `id`, `name`, `date` (YYYY-MM-DD), `status` (`finished | dnf | dns | dq`). Everything else is optional and the UI must degrade without it. Paths (`gpx`, `photos[].src`) are relative to the athlete folder.
- `event`: the same value in two athletes' races means the same race. It drives the event page, "Also ran this race" and compare.
- Derived values (seconds, pace, effort-km, percentiles, inferred type, year, resolved paths) are computed in `js/data.js` at load time. **Never store them in JSON.**
- Home and athlete maps use `location.lat/lon` only. GPX files are fetched only by the race and event views.

## Recipe: add an athlete

```bash
node scripts/new-athlete.mjs <id> "<Full Name>"
```

Then fill in `athlete.json`. `<id>` is a kebab-case slug such as `mario-rossi`.

## Recipe: add a race (given a GPX file and a few facts)

1. Run the script (it copies the GPX into `data/athletes/<id>/gpx/<race-id>.gpx`):
   ```bash
   node scripts/new-race.mjs <athlete-id> <gpx-path> --id <yyyy-race-name-course>
   ```
2. In `races.json`, fill in the facts the user gave (official `time`, `status`, `ranking`, name, course, place, country) and replace every `TODO`. The pre-filled `time` is only the GPS elapsed time. Prefer official distance and D+ over the GPS values when known. Add `startTime` with the UTC offset (`2025-06-27T23:00:00+02:00`) if the start time is known.
3. Reuse a teammate's `event` key when they ran the same race: the script prints a suggestion (same date, start within 5 km), or pass `--event <key>` up front. Otherwise invent one as `<race-name>-<course>-<year>`.
4. Do not invent results: leave unknown optional fields out rather than guessing.
5. Verify, then commit the JSON and the GPX together:
   ```bash
   node scripts/validate.mjs
   ```
   ```bash
   node --test tests/
   ```

Without a GPX: append the entry to `races.json` by hand, with `location.lat/lon` if known.

### Lessons from earlier races

- **FIT files are not supported.** `new-race.mjs` reads GPX only. Ask for a Strava "Export GPX" (activity page on strava.com, ⋯ menu; only the activity's owner sees it, and exports from other accounts may have no timestamps). If only a FIT file exists, convert it to GPX first, keeping position, altitude, time and `gpxtpx:hr`, or add FIT import to the script with tests.
- **Check the track is the race.** Compare the GPX's first timestamp with the race date before using it: a file once turned out to be a training run from months earlier. A GPX without timestamps still works (map, profile, GPS stats), but the race page then has no splits, clock times or moving time.
- **Finding official results.** Results can come from many portals: timing companies such as iRunning or Datasport, ITRA and UTMB, or the organiser's own site. Use the link the user gives; otherwise search for the race name and year. Whatever the source:
  - Prefer the full results list (often a PDF or CSV export) over a winners page, so you can count totals. `pdftotext -layout` reads PDFs.
  - `overallTotal` is the number of finishers. If the source gives no gender or category rank, compute it from the list (gender often from the category's first letter).
  - Use the source's category name as written.
  - ITRA and UTMB pages may also give `itraPoints`, `itraScore`, `utmbIndex` and `utmbStones`.
  - Official distance and D+ usually come from the organiser's website.
  - If a host is blocked, propose adding it to the environment.
  - iRunning specifics: `www.irunning.it/gara.php?id=<id>`, one id per course (other courses of the same event may be on neighbouring ids); the overall PDF is `cla_pdf.php?id=<id>&man_id=<man>`, linked from the race page.
- **Course naming.** Use the organiser's course name in `course` (e.g. "Short Trail") and the distance the athlete or organiser confirms. Never rename an existing race `id` or `event`, because links depend on them.
- **Athletes shown under an alias** (e.g. `af86`, displayed as "AF86"): never put their real name anywhere in `data/`, and leave out `links.results` when the results page shows the real name.
- **Different courses are different events.** Runners on the 12K and 25K of the same day get different `event` keys.
- **After publishing**, the live site can take up to 10 minutes to show new data in a browser that already loaded it (GitHub Pages caching). A forced reload shows it at once.

## Working on the code

- Serve locally with `python3 -m http.server 8000` (`file://` cannot `fetch()`).
- `js/gpx.js`, `js/format.js` and `js/data.js` are pure and unit-tested; put logic there and add a test. They run in Node too (`gpx.js` uses `DOMParser` in the browser and a regex reader in Node).
- Build HTML with the `html` tagged template in `js/ui.js`; it escapes every interpolation. Use `raw()` only for trusted markup.
- View state that should be shareable goes in the hash query through `ctx.setQuery()`.
- After UI changes, check every route in both colour schemes and at phone width, with no console errors.
- Before committing: `node --check` on changed modules, `node scripts/validate.mjs`, `node --test tests/`.
- Privacy: everything in `data/` is public. Only add a person's data when the user confirms that person agreed.
