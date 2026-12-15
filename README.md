# alvinyu20.github.io

This is the GitHub Pages user site for **alvinyu20**, served at https://alvinyu20.github.io/.

## What lives where

| URL | Served from |
|---|---|
| https://alvinyu20.github.io/rezscore/ | this repo, `rezscore/index.html` (RezScore city picker) |
| https://alvinyu20.github.io/rezscore/seattle/ | this repo, `rezscore/seattle/index.html` (RezScore Seattle) |
| https://alvinyu20.github.io/funtasytootball/ | its own repo, [alvinyu20/funtasytootball](https://github.com/alvinyu20/funtasytootball) |
| https://alvinyu20.github.io/hsk-path/ | its own repo, [alvinyu20/hsk-path](https://github.com/alvinyu20/hsk-path) |
| https://alvinyu20.github.io/layover-risk/ | its own repo, [alvinyu20/layover-risk](https://github.com/alvinyu20/layover-risk) |
| https://alvinyu20.github.io/boba-map/ | its own repo, [alvinyu20/boba-map](https://github.com/alvinyu20/boba-map) |

The last four are GitHub Pages project sites. They are built and deployed from their own repositories, not from this one, so don't add folders with those names here.

## RezScore

RezScore rates how hard it is to get a restaurant reservation and when a date's tables are released. The pages here are static HTML. The Seattle page loads its data in the browser from the RezScore API at `https://rezscore.alvinyu20.workers.dev/api/scores`. The page source and the data collection live in a separate repository; changes to the Seattle page are made there first and copied here.

## Editing

Plain static files, published by GitHub Pages from `main`. There is no build step and no `_config.yml`. See [CLAUDE.md](CLAUDE.md) for the rules agents follow in this repo.
