# _posts/ — News

_Last updated: 2026-12-08_

| Folder | Language | URL pattern | Production |
|---|---|---|---|
| [`fr/`](fr/) | French | `/fr/post/<year>/<slug>/` | ✓ (listed on `/news`) |
| [`en/`](en/) | English | — | excluded |

Root files (`2020-…-welcome-to-jekyll`, `2021-…-for-authors`) are theme examples.

**New item:** file name `YYYY-MM-DD-Title.markdown` in the language folder. Translations of the same item share a `lang-ref`:

```yaml
title: "My news"
date: 2026-12-08
categories: [Annonces, International]
lang-ref: my-news-2026
background: /assets/images/posts/2026-12-08-MyNews.png
```

Post images: [`assets/images/posts/`](../assets/images/posts/).
