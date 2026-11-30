# Where kubeai.info is served from (brief v2, section 4)

Checked 30 November 2026.

## Today

| What | Finding |
| :- | :- |
| DNS | Google Cloud DNS (ns-cloud-a1..a4.googledomains.com). `kubeai.info` A records 185.199.108-111.153 (GitHub Pages). `www.kubeai.info` CNAME `saidi-art.github.io`. |
| Host | GitHub Pages (`server: GitHub.com`). |
| Repo serving the live page | **`saidi-art/saidi-art.github.io`**, branch `main`, root folder. Its `index.html` is byte-identical to https://kubeai.info/ (last commit 24 Nov 2026 01:37 UTC, "Sync: videos actually embedded"). It has a `CNAME` file with `kubeai.info`. |
| This repo (`saidi-art/kubeai-website`) | Not serving anything. Its deploy workflow never ran: GitHub rejected the file because `administration: write` is not a valid workflow permission (runs show 0 jobs). Fixed in this branch. |

Also in `saidi-art.github.io`: a `sphere-staging/` folder, served today at https://kubeai.info/sphere-staging/. It disappears when the domain moves unless the Sphere team moves it first.

## Switch to this repo (one-time, needs a repo admin)

1. Ask the Sphere team whether `kubeai.info/sphere-staging/` is still used. If it is, they move it before step 3.
2. In `saidi-art/kubeai-website` > Settings > Pages: Source = **GitHub Actions**.
3. In `saidi-art/saidi-art.github.io` > Settings > Pages: remove the custom domain `kubeai.info` (and delete its `CNAME` file). A custom domain can only be attached to one Pages site.
4. In `saidi-art/kubeai-website` > Settings > Pages: custom domain = `kubeai.info`, then tick "Enforce HTTPS" once the certificate is issued.
5. Merge the approved pull request to `main`. The "Deploy site to GitHub Pages" workflow publishes `index.html`, `404.html`, `robots.txt`, `sitemap.xml`, `llms.txt`, `CNAME`, `.nojekyll` and `assets/` only.
6. Check https://kubeai.info/ shows "AI products you can check." and https://kubeai.info/llms.txt loads.

DNS does not change: both repos belong to the same `saidi-art` account, so the existing A records and the `www` CNAME stay valid.

Steps 3 to 5 cause a gap of a few minutes while the domain moves. Do them together.

After the switch: **host GitHub Pages, repo `saidi-art/kubeai-website`, branch `main`, deployed by `.github/workflows/deploy.yml`.**
