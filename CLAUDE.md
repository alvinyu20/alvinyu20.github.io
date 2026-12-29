# CLAUDE.md — alvinyu20.github.io

**This repo is public.** Never commit secrets, tokens, internal URLs, database details or personal information here.

## What this repo is
The GitHub Pages user site for alvinyu20 (https://alvinyu20.github.io/). As of 2026-12-15 it holds only:

| Path | What |
|---|---|
| `README.md` | Repo overview and URL map. With no `index.html` at the root, GitHub Pages may render it as the site's homepage, so keep it presentable. |
| `rezscore/index.html` | RezScore home page / city picker (hand-written, self-contained). **The dining room** (Alvin, 2026-12-28), a restaurant's floor plan shaped like the country: a city is a table (`AT`: its center and the room it must stay in, in units of 1/1328 of the plan's width), a chair is a restaurant gone the day its tables open, colored by how fast; `seat()` sizes the tables and keeps them apart; the search covers every city (`/api/names`); data from `GET /api/cities`, and without it both views still link every city. **Two views of the same drawing.** From 1,120 px: the whole room; pointing at a table shows the city on the card (`#book`), a click opens it; tickets below are the next openings. Narrower, phones and tablets (Alvin's pick of three drawings, 2026-12-28): the room as a map app (`room` in the script, the last part of the styles). It scrolls under a finger, two fingers zoom; a tapped table or name glides to the middle and its city comes up in the sheet (the same `#book`); the bar at the bottom has Cities, Opening next (`#next`), My list and Search. It always starts with every city at once (`overview()`, sheet `#about`), in as few words as possible (Alvin, 2026-12-29: "way too wordy"); the button on the sheet and Cities in the bar go back to it. The old city maps are gone from this page; the drawings live in the private repo's `public/index.html` (`DRAWN`), which also makes the link previews. |
| `rezscore/seattle/index.html` | RezScore Seattle scores page + release calculator. |
| `rezscore/portland/`, `rezscore/san-diego/`, `rezscore/los-angeles/`, `rezscore/san-francisco/`, `rezscore/las-vegas/`, `rezscore/new-york/`, `rezscore/chicago/` `index.html` | The same page for the other cities (since 2026-12-18, San Francisco, Las Vegas, New York and Chicago 2026-12-28; Resy + SevenRooms only so far). The page picks its city from the folder name. |
| `rezscore/img/` | Tab icon, phone home-screen icon, and link-preview pictures (`link.png`, `link-<city>.png`, 1200×630, made by the private repo's `tests/site/pictures.py`: headline, the 1–10 bars, a city's map without dots; since 2026-12-24 linked with `?v=2`, raised when they change so apps fetch the new one). |

`/funtasytootball/`, `/hsk-path/`, `/layover-risk/`, `/boba-map/` are project Pages sites deployed from their own repos (checked 2026-12-15: those folders don't exist here; each repo is public with Pages on). Don't create folders with those names here.

## How it deploys
- Static files, published by GitHub Pages from `main` on every push. No build step, no package.json, no GitHub Actions workflow.
- **No `_config.yml`.** Commit 141fd86 removed one that set an unsupported theme (`funtasy_tootball`); it broke every Pages build from 2026-08-19 until 2026-12-12. Do not add a `_config.yml` with a `theme:`. If Jekyll ever has to be configured or disabled, prefer an empty `.nojekyll` file, and only with Alvin's OK.
- **`.nojekyll` (added 2026-12-22, Alvin OK'd it):** GitHub Actions became unavailable for this repo that afternoon although its settings allow it, and the Jekyll step needs Actions. With this file the pages are published as they are, without Actions. Side effect: the bare https://alvinyu20.github.io/ shows a 404, because Jekyll no longer renders `README.md`. Keep the file unless Alvin decides otherwise.
- After pushing, check that the change is live (repo → Deployments, or open the page) before calling it done. Without Actions there is no run to look at. The latest entry under Deployments should be your commit; on 2026-12-23 one publish was cancelled by GitHub a second after it began, and the next push published both.

## Rules
- Pages stay plain static HTML/CSS/JS with no external build. Relative links only between pages here (e.g. the Seattle header links to `../`).
- RezScore pages get all their data at runtime from the RezScore Worker: `fetch("https://rezscore.rezscore.workers.dev/api/scores?city=<folder>")` (see `API_BASE` in the city pages). Nothing here is generated or updated automatically; there is no data in this repo.
- **Do not edit the city pages (`rezscore/<city>/index.html`) directly.** Their source is `public/index.html` in the private repo `alvinyu20/rezscore`. Make the change there, then run that repo's `tools/copy-site.mjs`, which writes every city folder here. Only the `<title>`, the link-preview tags and the name in the header (wrapped in `<a href="../">`) differ.
- A new city: its id in the private repo's `src/cities.js` (`public: true`) is the folder name here; add it to `tools/copy-site.mjs`, a `link-<city>.png`, a place in `AT` on `rezscore/index.html` (the South room is free, a new room needs its floor and walls drawn), and its name in the `<noscript>` list there.
- Commit messages: short and descriptive, prefixed with the page ("RezScore Seattle: …").

## Anything about RezScore itself
Scoring, data, the API, deployment of the Worker and next steps are documented in the `alvinyu20/rezscore` repo (start with its `CLAUDE.md`). Don't copy internals from there into this public repo.
