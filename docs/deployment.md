# Deployment — InkAds assets CDN

Public catalog: <https://assets.inkads.poc.singletonsd.com>

Each release publishes `dist/` to the `gh-pages` branch through the shared
`assets-publish.yml` (called by `.github/workflows/release.yml`; see
[CONTRIBUTING.md](../CONTRIBUTING.md#releases)). The site root is the latest
release and each release adds an immutable snapshot at `/releases/<version>/`
(never overwritten). Merges that release nothing do not touch Pages. Omit
`/dist` from URLs.

## One-time GitHub Pages configuration

Target settings. Until the source is switched from **GitHub Actions** to the
`gh-pages` branch, the site keeps serving the last Actions deploy and
`/releases/<version>/` returns 404. The switch can only happen after the first
release has created `gh-pages` (singleton-sd/.github#112 tracks it):

| Setting | Value |
| --- | --- |
| Build and deployment | **Deploy from a branch** |
| Branch | `gh-pages` / `/` (root) |
| Custom domain | `assets.inkads.poc.singletonsd.com` |
| Enforce HTTPS | enabled (after certificate approved) |

The old Actions deploy used the `github-pages` environment. If its deployment
branches are limited (for example to `main`), allow `gh-pages` there too, or
GitHub's own branch deploy is refused and the site stays on the old deploy.

Do **not** use “GitHub Actions” as the Pages source: `/releases/<version>/`
snapshots sit beside the latest root on the `gh-pages` branch.

`config/product.json` → `publicUrl` must match the custom domain. The build
writes a `CNAME` file into `dist/`, which becomes the `gh-pages` root
`CNAME`.

## AWS Route 53 record

In the public `singletonsd.com` hosted zone (`Z2PHDBJIVYBXRT`), create:

| Name | Type | Value | TTL |
| --- | --- | --- | --- |
| `assets.inkads.poc.singletonsd.com` | `CNAME` | `singleton-sd.github.io` | `300` |

Same pattern as marketing (`inkads.poc.singletonsd.com`).

## Verification

```sh
# DNS
python3 -c "import json,urllib.request; print(json.load(urllib.request.urlopen('https://dns.google/resolve?name=assets.inkads.poc.singletonsd.com&type=CNAME')))"

curl --fail --head https://assets.inkads.poc.singletonsd.com/
```

Expected DNS: `singleton-sd.github.io.`. HTTPS should succeed with a cert for
`assets.inkads.poc.singletonsd.com` once the first Pages deploy completes.
