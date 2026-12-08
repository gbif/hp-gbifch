[![GBIF Hosted Portal](https://docs.gbif.org/style/gbif-hosted-portal.svg)](https://github.com/gbif/hosted-portals)
[![Build Status](https://builds.gbif.org/job/hp-swiss-bif/badge/icon)](https://builds.gbif.org/job/hp-swiss-bif/lastBuild/console)
<!-- License badge example: [![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY%2D-SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/) -->

# GBIF Hosted Portal: GBIF Switzerland (gbif.ch)

_Last updated: 2026-12-08_

This Jekyll website — **[gbif.ch](https://gbif.ch/)** ([staging](https://swiss-bif.hp.gbif-staging.org/)) — uses a theme and biodiversity widgets developed by the GBIF network.
General editing documentation: [gbif/hosted-portals](https://github.com/gbif/hosted-portals).

## Languages

**French is the root language** (`rootLang: fr`): French pages have no language prefix (`/about`), other languages do (`/en/about`).

| Language | Pages | Online (production) |
|---|---|---|
| Français | [`fr/`](fr/) | ✓ |
| English | [`en/`](en/) | ✓ (English news excluded) |
| Deutsch | [`de/`](de/) | staging only |
| Italiano | [`it/`](it/) | staging only |

Languages excluded in production are listed under `exclude:` in `_config.yml` and re-included for staging in `_config_staging.yml`.

## Repository map

| Folder / file | What it contains |
|---|---|
| [`fr/`](fr/) · [`en/`](en/) · [`de/`](de/) · [`it/`](it/) | Site pages, one folder per language |
| [`_data/`](_data/) | Menus, footer, home page blocks, images, colours, translations (YAML) |
| [`_posts/`](_posts/) | News items, per language |
| [`_includes/`](_includes/) | Reusable HTML snippets (figures, zoom, back-to-top) |
| [`_sass/`](_sass/) | Custom styles |
| [`assets/`](assets/) | Images, logos, favicons |
| `_config*.yml` | Site settings. `_config.yml` = production, `_config_staging.yml` = staging |
| `404.md` | "Page not found" page |

## Quick "where do I edit…?"

- **Top menu** → `_data/<lang>/navigation.yml` (e.g. [`_data/fr/navigation.yml`](_data/fr/navigation.yml))
- **Home page** → [`fr/home.md`](fr/home.md) + [`_data/fr/home.yml`](_data/fr/home.yml)
- **Footer** → [`_data/fr/footer.yml`](_data/fr/footer.yml)
- **Banner images** → [`_data/images.yml`](_data/images.yml) + [`assets/images/`](assets/images/)
- **Add a news item** → [`_posts/fr/`](_posts/fr/)

> Powered by [GBIF](https://www.gbif.org/)
