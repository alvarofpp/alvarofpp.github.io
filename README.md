# alvarofpp.github.io

Portfolio and online resume — [alvarofpp.github.io](https://alvarofpp.github.io). Astro, static, deployed to
GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`.

## Where things live

| What | Where |
|---|---|
| Resume + open-source projects | `src/data/*.yaml` — **generated**. Source of truth is the private `resume` repo: edit there, then `task site:sync` there. |
| Case studies (`/work/<slug>`) | `src/content/work/*.md` — one file per achievement; `order` sets position on the home page; `highlights` lists the start of each resume bullet that should link to the post |
| Rich blocks inside a post | Raw HTML in the `.md`, styled in `src/pages/work/[slug].astro`: `.figure` + `.figure-scroll` (inline SVG diagram, scrolls sideways on phones), `ol.steps` with `.where` chips, `.mr-note` (mock comment). Example: `ai-code-review.md` |
| UI copy | `src/i18n/en.ts` (a `pt-br.ts` with the same keys comes later) |
| Design tokens | `src/styles/global.css` (`:root`) |
| "Hire me through" (Zazmic, Toptal) | `src/pages/index.astro`, section `#hire`; Zazmic logo in `public/partners/`. The Toptal badge is their embed code with classes renamed and scoped, minus the Typekit `@import`, so it can't leak styles into the rest of the page |

## Dev

```bash
task dev:up     # prints http://site.<instance>.<tailnet-ip>.sslip.io/ (shared Traefik, no published ports; opens on the phone)
task dev:down
task build      # same static build the CI publishes, into dist/
```
