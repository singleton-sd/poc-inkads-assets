# Agent working agreements — InkAds assets

Cross-agent instructions for work in `poc-inkads-assets`.

## Scope

This repo owns **InkAds product mark binaries** (SVG masters + generated
favicons / rasters / OG). It is not the Singleton SD company assets package
(`@singleton-sd/assets`).

## Source of truth

- Edit masters under `src/` only.
- Do not hand-edit `dist/`.
- Keep root `svg/` in sync with `src/` via `npm run sync:legacy-svg` (jsDelivr /
  marketing pin compatibility until consumers move to Pages CDN).

## Commits / PRs

- Branch from latest `origin/main` in a dedicated worktree:
  `feat/<issue>-<kebab-title>` (or `fix/` / `docs/`).
- Prefer conventional commits with the GitHub issue: `feat: #1 …`.
- Open the PR as a draft and mark it ready once CI is green. The agent that
  opened it merges it after its review rounds, as the handbook
  `rules/agent-pr-workflow.md` "Merge your own PR" says (Pato, 24 Dec 2026,
  on #17): CI green, 2 clean rounds in a row (or 5 rounds with no serious
  finding open), every thread answered and resolved, merge commit. A PR that
  needs Pato's OK (security, cost, irreversible) is left for him.

## Build / verify

```sh
pnpm install
pnpm validate
pnpm test
pnpm build
```

CI must leave `src/` and `svg/` unchanged (`git diff` clean after build).
Releases (`.github/workflows/release.yml`) follow the shared Singleton
asset-repo flow (singleton-sd/.github#112): `release-version.yml` versions
from conventional commits and pushes the release commit and tag with the
singleton-release App (key from Key Vault over OIDC, no repo secret), then
`assets-publish.yml` publishes npm (Trusted Publishing; do not add
`NPM_TOKEN`), the gh-pages catalog and the `/releases/<version>/` snapshot.
Do not add a release tool (release-it, a semantic-release config) and do not
rename `release.yml`. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Related

- [BRAND.md](BRAND.md)
- [docs/logo-asset-workflow.md](docs/logo-asset-workflow.md)
- Issue [#1](https://github.com/singleton-sd/poc-inkads-assets/issues/1)
- Company blueprint: `singleton-sd/design-system/assets`
