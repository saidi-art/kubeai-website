# kubeai.info makeover: build notes (brief v2)

## What is in the build

- `index.html`: the one page, static HTML and CSS, no framework, no build step. One small script for the Sphere day colour.
- `assets/logos/`: official kubeAI logo files copied unchanged from `saidi-art/publications-website/assets/logos/`.
- `assets/fonts/`: Inter (normal), Space Grotesk and Source Serif 4 (normal and italic) plus `fonts.css`, files copied unchanged from publications. Inter italic was dropped because the hub never uses it (decision D5, 1 Dec 2026). Two product faces were added, both SIL OFL and self-hosted from @fontsource 5.3.0 (latin subset): Caveat 600 for the InkPerfect and Visual Encyclopedia tiles, and IBM Plex Mono 400 for the Agent Assurance tile.
- `assets/img/`: the two November covers, copied unchanged from publications, and `og-kubeai.png`, the share image. **It needs Yacine's approval before launch.**
- `llms.txt`, `robots.txt`, `sitemap.xml` (lastmod 2026-12-01), `404.html`.
- `tools/og-image.html` + `tools/render.js`: the source of the share image. Run `node tools/render.js` to rebuild it (needs Playwright).

## Checks run on the local build (30 Nov 2026)

| Check | Result |
| :- | :- |
| Horizontal scroll at 360, 390, 720, 1080, 1440 px | None |
| Product grid columns at those widths | 1, 1, 2, 3, 3 |
| Network requests to other domains | 0 |
| Fonts loaded from the site itself | Inter, Space Grotesk, Source Serif 4, Caveat, IBM Plex Mono |
| Page weight excluding fonts | about 83 KB (target under 300 KB). Fonts about 404 KB. |
| The removed product name anywhere in the repo | Not found. The deploy workflow fails the build if it ever comes back. |
| "KubeAI" with a capital K | Only in the @KubeAI YouTube handle |
| Sphere day | "Day 334" on 30 Nov, the same formula as sphere.kubeai.info |
| Card facts vs product sites | Play "Starting at $65", Assurance "Have your agent validated" (pill: "Validations on request"), Sphere "Join the list": all match. Visual Encyclopedia pill has no season count (decision D2). |

Lighthouse 12.2.1 on the local build: Accessibility 100, SEO 100, Best practices 100, Performance 85. Performance is held back by about 400 KB of fonts on a throttled mobile connection. The brief sets no target for it.

Not run yet: Lighthouse and link checks on the live domain. Run both after the switch (brief section 14).

## Differences from the reference zip

- Fonts are self-hosted. There are no Google Fonts requests.
- Inline styles were moved into one stylesheet. The look is unchanged.
- The issue summaries use each issue's own standfirst from `data/issues/*-2026-11.json`, shortened to fit.
- The 12 Play Testers tile shows the full 12 × 14 grid the brief asks for. The reference showed 6 rows.
- The Sphere orb uses the exact day and gradient code of sphere.kubeai.info. The reference counted the day slightly differently and could be one day off around clock changes.
- The page adds a skip link, a `main` landmark, focus outlines, Twitter tags, RSS `<link>` tags and a 404 page.

## Monthly upkeep (brief section 12)

The block between the `MONTHLY BLOCK` comment and the Products section, plus the hero button label "Read the November issues", the two cover files and the two cover links in the hero.
