# Contributing

Please read `AGENTS.md` and `APP_SPEC.md`.

- Make changes in `src/index.template.html`.
- Preserve no-runtime-network behavior.
- Keep SQLite Explorer read-only.
- Test Japanese and English.
- Test desktop and mobile widths.
- Run `scripts\check-repository.ps1` and the standalone build before submitting changes.

Repository validation also requires Node.js 22 or later for the built-in test
runner (no npm packages). `node --test scripts/test-query-results.cjs` runs the
ordinary result-rendering and replacement regressions against the source.
The repository check repeats them against the built standalone HTML and the
root `sqlite-explorer.html`, checking application-source parity. When changing
the app, rebuild and copy `dist/index.html` to `sqlite-explorer.html` before the
final check. The standalone builder itself still works without Node.js.

These tests use synthetic data, UI doubles and in-memory databases with the
bundled SQLite engine. The PR preview job also runs
`scripts/mobile-layout.browser.cjs` in Chromium to exercise file loading,
desktop and mobile layouts, and downloads.

## Releases

Keep pending changes under `## Unreleased`. For a release, set `version` in
`app.config.json` to `X.Y.Z` and move the release notes to a matching
`## vX.Y.Z - YYYY-MM-DD` heading in `CHANGELOG.md` in the same change.
The release workflow runs on `main` when the config changes and can also be
started manually on `main`. It skips published versions and refuses to reuse
an unpublished tag pointing at a different commit.
