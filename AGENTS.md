# AGENTS.md

Static site browsing AndroidX release notes. Everything is generated from a JSON cache by one Kotlin script — never hand-edit `site/` or `data/*.json`.

## Layout

- `scripts/androidx-release-notes.main.kts` — the generator (Kotlin script: sync, build, releases). Run from the repo root: `./scripts/androidx-release-notes.main.kts <command>` (see README for commands).
- `data/YYYY-MM-DD.json` — one file per release date; the source of truth for the site and GitHub releases. Produced only by `sync`.
- `static/` — hand-written assets (`site.css`, `site.js`, favicon, theme-init). After changing `site.css`/`site.js`, run `npm run minify`.
- `site/` — generated output. Always rebuild after data/static changes (`build`), or previews are stale.

## Dev loop

- Rebuild: `./scripts/androidx-release-notes.main.kts build` (add `--minified` after `npm ci && npm run minify`). The output is deterministic — re-running with unchanged inputs produces identical files, so a plain diff of `site/` shows what changed.
- Serve: `python -m http.server 8000 --bind 127.0.0.1 --directory site` → http://127.0.0.1:8000/. It reads from disk per request, so no restart is needed after a rebuild; hard-refresh if the browser caches.

## Domain terms (README has the full glossary)

**group** = release page, **artifact** = section of a page, **version** = dated section, **release** = one `data/` file (all versions of a date), **entry** = one artifact version.

## Conventions

- Commit and PR titles start with a leading emoji; PRs via `gh` from a new branch, as draft when appropriate.
- Keep comments minimal: only non-obvious ones. Self-explanatory comments are banned; keep comments that predate your change unless sure they're stale.
- Don't remove or alter anything beyond what was asked — when in doubt, keep it.
- CSS: short class names that say what they are; extract shared values into CSS vars; no layout shift when navigating between pages.
- Pages are keyed by URL: `/dates/YYYY-MM-DD.html`, `/groups/<group>.html`, `/artifacts/<group>/<artifact>.html`.
- Search/filter state is carried across links; keep that behavior consistent on every page.

## CI

- `ci.yml` builds and previews the site on PRs; `rss.yml` syncs `data/` periodically and commits; `drift.yml` runs `sync all-channel` weekly and opens a PR; `pages.yml` deploys to GitHub Pages and syncs GitHub releases.
- Workflows push as a GitHub App (`APP_CLIENT_ID`, `APP_PRIVATE_KEY`) — not the default token.
