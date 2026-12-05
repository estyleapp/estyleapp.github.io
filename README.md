# eskyna.de

Hugo source for [eskyna.de](https://eskyna.de). GitHub Actions builds the site and publishes it with GitHub Pages.

EStyle, denn du bist einzigartig!

## Local preview

```bash
hugo server
```

## Deployment

Pushes to `main` run [`.github/workflows/hugo.yaml`](.github/workflows/hugo.yaml), which builds the site and deploys the `public` directory to GitHub Pages. Pull requests run [`.github/workflows/ci.yaml`](.github/workflows/ci.yaml), which only checks that the site builds.

In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

The custom domain lives in [`static/CNAME`](static/CNAME). Point the apex `eskyna.de` at GitHub Pages:

| Type | Value |
| --- | --- |
| A | `185.199.108.153` |
| A | `185.199.109.153` |
| A | `185.199.110.153` |
| A | `185.199.111.153` |
| AAAA | `2606:50c0:8000::153` |
| AAAA | `2606:50c0:8001::153` |
| AAAA | `2606:50c0:8002::153` |
| AAAA | `2606:50c0:8003::153` |

## Layout

| Path | Purpose |
| --- | --- |
| `hugo.yaml` | Site configuration, base URL `https://eskyna.de/` |
| `content/` | Pages |
| `layouts/` | Templates |
| `assets/` | Files Hugo processes, such as CSS |
| `static/` | Files copied as-is, including `CNAME` |
| `data/` | Data files |
| `i18n/` | Translations |
| `archetypes/` | Front matter for `hugo new` |
| `themes/` | Optional themes |
