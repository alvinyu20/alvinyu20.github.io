# CLAUDE.md — alvinyu20.github.io

**This repo is public.** Never commit secrets, tokens, internal URLs, database details or personal information here.

## What this repo is
The GitHub Pages user site for alvinyu20 (https://alvinyu20.github.io/). As of 2026-12-15 it holds only:

| Path | What |
|---|---|
| `README.md` | Repo overview and URL map. With no `index.html` at the root, GitHub Pages may render it as the site's homepage, so keep it presentable. |
| `rezscore/index.html` | RezScore landing page / city picker (hand-written, self-contained HTML + CSS). |
| `rezscore/seattle/index.html` | RezScore Seattle scores page + release calculator. |

`/funtasytootball/`, `/hsk-path/`, `/layover-risk/`, `/boba-map/` are project Pages sites deployed from their own repos (checked 2026-12-15: those folders don't exist here; each repo is public with Pages on). Don't create folders with those names here.

## How it deploys
- Static files, published by GitHub Pages from `main` on every push. No build step, no package.json, no GitHub Actions workflow.
- **No `_config.yml`.** Commit 141fd86 removed one that set an unsupported theme (`funtasy_tootball`); it broke every Pages build from 2026-08-19 until 2026-12-12. Do not add a `_config.yml` with a `theme:`. If Jekyll ever has to be configured or disabled, prefer an empty `.nojekyll` file, and only with Alvin's OK.
- After pushing, check the Pages build (repo → Actions / Pages) succeeded before calling a change done.

## Rules
- Pages stay plain static HTML/CSS/JS with no external build. Relative links only between pages here (e.g. the Seattle header links to `../`).
- RezScore pages get all their data at runtime from the RezScore Worker: `fetch("https://rezscore.alvinyu20.workers.dev/api/scores")` (see `API_BASE` in `rezscore/seattle/index.html`). Nothing here is generated or updated automatically; there is no data in this repo.
- **Do not edit `rezscore/seattle/index.html` directly.** Its source is `public/index.html` in the private repo `alvinyu20/rezscore`. Make the change there, then copy the file here with exactly two differences: the `<title>` starts with "RezScore Seattle", and the `<h1>` is wrapped in `<a href="../">`. Check with `diff` that nothing else differs (in sync as of 2026-12-15).
- New RezScore cities get their own folder (`rezscore/<city>/index.html`, copied the same way) and a link on `rezscore/index.html`, which currently shows "More cities — coming". City folder names are a plan from Alvin's chats, not yet built.
- The landing page subtitle lists "Resy, OpenTable, Tock" though Seattle also covers SevenRooms; update it if you touch that page.
- Commit messages: short and descriptive, prefixed with the page ("RezScore Seattle: …").

## Anything about RezScore itself
Scoring, data, the API, deployment of the Worker and next steps are documented in the `alvinyu20/rezscore` repo (start with its `CLAUDE.md`). Don't copy internals from there into this public repo.
