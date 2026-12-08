# Building from Source

The book is a static web app, built with Vite, React and TanStack Router, and
written in TypeScript. It has no server of its own: the build is a folder of
files that any web host will serve.

## What is needed

- [Node.js](https://nodejs.org) 22.6 or newer. The tests are run by Node itself,
  which reads TypeScript directly from that version on.
- For the two smoke tests and the screenshots only, a copy of Chromium for
  Playwright, fetched once with `npx playwright install chromium`.

## The first run

```bash
git clone https://github.com/MaxNoStar/americanprayerbook.git
cd americanprayerbook
npm install
npm run dev
```

The development server prints its address, and reloads the page as the code is
changed. Once `npm install` has run, nothing else touches the network.

For the book as it will be hosted, build it and serve the build:

```bash
npm run build && npm run serve
```

That serves the book at <http://localhost:4173>, with its service worker, so
that offline use and updates may be tried as they will work in earnest.
Opening `dist/index.html` directly will not work, because browsers block
modules, `fetch` and service workers on the `file://` scheme.

## The commands

| Command | What it does |
| --- | --- |
| `npm run dev` | The development server, with hot reloading |
| `npm run build` | The production build, in `dist/` |
| `npm run serve` | Serves `dist/` at <http://localhost:4173> |
| `npm run typecheck` | Checks the types with `tsc` |
| `npm run lint` | Lints with ESLint |
| `npm test` | The tests of the liturgical logic: the calendar, the lectionaries, the psalter and the office |
| `npm run test:offline` | Visits a served build once, cuts the network, and checks that every tab still renders |
| `npm run test:update` | Serves a run of builds as GitHub Pages would, and checks that an update keeps the settings and the saved texts |
| `npm run screenshots` | Redraws every picture in `docs/screenshots/` from a served build |

`test:offline` and `screenshots` expect `npm run serve` to be running.
`test:update` serves the builds itself. The tests are run in the time zone of
New York, so that a date falls on the same day wherever they are run.

## The screenshots

Every picture in the README and in this wiki is drawn by
`scripts/screenshots.mjs`, on a fixed date and with fixed settings, so that a
second run draws the same book. To redraw them after a change to the page:

```bash
npm run build && npm run serve &
npm run screenshots
```

To redraw only some, give part of their name:

```bash
npm run screenshots -- rosary
```

The prayer lists in the pictures hold intentions, such as *all who travel*, and
never a name.

## Hosting

`npm run build` writes static files that any host will serve. It also writes
`404.html`, a copy of `index.html`, so that a deep link such as
`/office/2026-12-25` survives a refresh on GitHub Pages, and `.nojekyll`.

If the book will not live at the root of its domain, build it with the path it
will be served from, and serve it locally with the same path:

```bash
BASE_PATH=/americanprayerbook/ npm run build
BASE_PATH=/americanprayerbook/ npm run serve
```

## The workflows

| Workflow | When it runs | What it does |
| --- | --- | --- |
| `.github/workflows/ci.yml` | Every push to any branch, and every pull request | Installs, checks the types, lints, runs the tests, builds, and runs both smoke tests |
| `.github/workflows/deploy.yml` | Every push to `main` | Builds the book with its path and deploys it to GitHub Pages |

## The layout of the code

```
index.html              the document shell
src/routes/             one file per URL; navigation lives here
src/components/         the views: office, bible, hymnal, rosary, rsvp, settings, …
src/components/ui/      what the views share: sheets, headers, toggles, verses
src/lib/                how content is fetched, and what is open over the page
src/lib/office/         the liturgical engine: calendar, lectionary, psalter, office
src/data/               the texts, as TypeScript modules and JSON
public/bible/           the King James and World English Bibles, and the 1928 Psalter
public/homilies/        the two Books of Homilies
public/confessions/     the six confessions
public/readings/        the Readings, with their manifest
public/sw.js            the service worker (its shell list is injected at build)
scripts/                the content pipeline, the smoke tests and the screenshots
scripts/data/           the parsers for the lectionary tables and the Psalter
docs/                   notes on liturgical questions, and the screenshots
.github/workflows/      the checks on every push, and the deploy to GitHub Pages
```

## Where to begin reading

The liturgical engine is the part worth understanding first, and the part with
tests.

| File | What it does |
| --- | --- |
| `src/lib/office/calendar.ts` | Reckons the Christian year. Everything else hangs off the `weekKey` it gives each day |
| `src/lib/office/office-document.ts` | The order of service. From a date, an office and the settings, it gives a list of blocks, which the view only draws |
| `src/lib/office/compact-office.ts` | Which parts of the office are said, in the full office and the shorter one |
| `src/lib/office/settings.ts` | Every setting, its default, and how a stored value is checked before it is used |
| `public/sw.js` | The service worker: the offline copy, the saved texts, and updates |

The questions met in making the book, and how each was settled, are set down
in `docs/liturgical-questions.md`.

## Where settings and place are kept

Preferences are kept in local storage, and checked field by field when they are
read, so that a stale or damaged value falls back to its default. Where the
reader is in the book, the office, the date, the chapter or the homily, is kept
in the address, so that it may be linked, bookmarked, and walked back through
with the browser's own Back button.

## Tips

- After a change to the office, run `npm test` first. The tests cover the
  calendar and the tables, where a slip is easiest to make and hardest to see.
- Before a release, run `npm run build`, then `npm run serve`, and then
  `npm run test:offline`, to be sure that the book still works without a
  connection.
- The texts under `public/` and `src/data/` were made by the scripts described
  in [The Texts and Their Sources](The-Texts-and-Their-Sources). They are
  committed, so the scripts are not needed for a build.
