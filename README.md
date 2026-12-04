# myterminalcv

Source of my terminal-style online CV at **<https://fadi.asbih.com>**, built with
[Hugo](https://gohugo.io) and the
[TerminalCV](https://github.com/coolapso/hugo-theme-terminalcv) theme.

## Layout

| Path | Purpose |
|---|---|
| `config.yml` | All CV content (whois, work, education, languages, …) and theme settings |
| `themes/terminalcv/` | Theme, as a git submodule |
| `layouts/` | Site-level template overrides (take precedence over the theme) |
| `static/` | Files copied verbatim into the site (e.g. `CNAME`) |
| `.github/workflows/gh-pages.yml` | Build on every PR; build + deploy to GitHub Pages on `main` |

## Local development

```bash
git clone --recurse-submodules https://github.com/iFadi/myterminalcv.git
cd myterminalcv
hugo server            # http://localhost:1313
```

Without a local Hugo install, use the official image (same version as CI):

```bash
docker run --rm -it -p 1313:1313 -v "$PWD":/src -w /src \
  ghcr.io/gohugoio/hugo:v0.171.0 server --bind 0.0.0.0
```

`public/` is build output and is git-ignored — never commit it.

## Deployment

Pushing to `main` builds the site with the Hugo version pinned in the workflow
(`HUGO_VERSION`) and publishes it via `actions/deploy-pages` (no personal
token, no `gh-pages` branch). The build runs with `--panicOnWarning`, so
deprecated template calls fail CI instead of breaking a future deploy.

Repository setting: **Settings → Pages → Source: GitHub Actions**.

## Maintenance

- **Bump Hugo:** change `HUGO_VERSION` in the workflow, build locally with the
  matching image, merge if green.
- **Bump the theme:** `git submodule update --remote themes/terminalcv`, compare
  `themes/terminalcv/exampleSite/config.yml` for renamed options, build, commit.
- `layouts/_default/rss.xml` overrides a deprecated call in the theme; delete it
  once upstream fixes `.Site.LanguageCode`.
