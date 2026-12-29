# CLAUDE.md — alvinyu20.github.io

**This repo is public.** Never commit secrets, tokens, internal URLs, database details or personal information here.

## What this repo is
The GitHub Pages user site for alvinyu20 (https://alvinyu20.github.io/). As of 2026-12-15 it holds only:

| Path | What |
|---|---|
| `README.md` | Repo overview and URL map. With no `index.html` at the root, GitHub Pages may render it as the site's homepage, so keep it presentable. |
| `rezscore/index.html` | RezScore home page / city picker (hand-written, self-contained). **Two views.** From 1,120 px: **the dining room** (Alvin, 2026-12-28), a restaurant's floor plan shaped like the country: a city is a table (`AT`: its center and the room it must stay in, in units of 1/1328 of the plan's width), a chair is a restaurant gone the day its tables open, colored by how fast; `seat()` sizes the tables and keeps them apart; pointing at a table shows the city on the card, a click opens it; tickets below are the next openings; the search covers every city (`/api/names`). Narrower (phones, for now): the city maps, described next. Each view is drawn when first on screen; without the API both still link every city. **The top answers what it is, who it's for and what to click** (Alvin, 2026-12-23): headline, one sentence, one button (`.cta`, to Seattle), the 1–10 scale as ten bars; on phones all of it stands above the map. Seattle, the city with scores, leads beside it, with its hardest table and the next opening counting down (`lead()`; Alvin, 2026-12-22), each a link to that restaurant's card (so the leading city is a `div` with links in it, not one link; everything finds cities by `data-city`); the other cities in a row below in alphabetical order (Alvin, 2026-12-21). Each city is a small map: water shapes are inline SVG paths (traced 2026-12-21 from the US Census Bureau's TIGER hydrography, simplified, good to ~100 m, so the page moves a waterfront dot up to 350 m onto shore; faint freeway lines (`.road`, traced the same way from TIGER roads) drawn over the water so bridges show; no neighborhood names (Alvin, 2026-12-21); `data-c` = center lat, lon and half-height in km, 500 SVG units per half-height), restaurant dots and the hardest restaurant come from `GET /api/cities`; without it the page is still a plain city picker. The city pages use copies of these drawings (`DRAWN` in the private repo's `public/index.html`): change both, `data-c` included. |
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
- A new city: its id in the private repo's `src/cities.js` (`public: true`) is the folder name here; add it to `tools/copy-site.mjs`, a `link-<city>.png`, a place in `AT` on `rezscore/index.html` (computers; the South room is free, a new room needs its floor and walls drawn), and a city block there for narrower screens, in alphabetical order after the leading city (seven now, `.more`: seven across, three and then four below 1,241 px, two by two on phones with an odd last one full width; needs a look then).
- Commit messages: short and descriptive, prefixed with the page ("RezScore Seattle: …").

## Anything about RezScore itself
Scoring, data, the API, deployment of the Worker and next steps are documented in the `alvinyu20/rezscore` repo (start with its `CLAUDE.md`). Don't copy internals from there into this public repo.
