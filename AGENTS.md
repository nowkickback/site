## Learned User Preferences
- Prefer CRM-agnostic product copy: replace explicit `Housecall Pro`/`HCP` mentions with `your CRM`.
- Prefer UI labels and navigation text in Title Case.
- Prefer simpler, harder-hitting marketing copy over verbose phrasing.
- Prefer outcomes-focused copy for home-service owners (busywork, weekends, burnout) over AI-literacy or chatbot framing; AI should feel background and anticipatory, not ChatGPT-style prompting.
- Prefer platform-wide product framing (not Job Costing only): eliminate busywork and surface only what needs owner action. Everything is framed around the platform: Kickback Platform (run it yourself), Kickback Build (custom blocks on the platform) and Kickback Labs (fully custom work by the team behind the platform, no platform needed).
- Prefer Book a Demo as the primary CTA on platform surfaces (accounts are invitation-only; no Start Free, no free tier) and Talk to Us (`site.salesUrl`) as the primary CTA on Build and Labs, with Sign In in the nav. The homepage runs hero → platform → three ways in → apps → How It Works → pricing glance → FAQ, without repeating app deep dives.
- Prefer a static hero headline (no rotating or switching H1).
- Prefer marketing surfaces that feature only released apps (Costing, Follow-Up and Warehouse), the platform, and the Build and Labs services; never HUD, Coach or Foreman; no status badges; homepage app lineup tiles link to each product page.
- Labs case studies stay anonymized until the client approves being named; Labs may claim the team's expertise, never the platform's technology.
- Do not write automated tests for the marketing site; verify by building and looking at pages (390px and 1280px, light and dark).
- Prefer respecting the system color scheme; do not add a manual theme switcher.
- Prefer reusable section templates (hero, features, etc.) so pages can be reused across Kickback apps.
- Use `Kickback` in marketing copy; use `Kickback, LLC` in footer and legal; never `Kickback Group`.
- Prefer the homepage layout/nav template on every page (no alternate legal-page chrome).

## Learned Workspace Facts
- Site is built with Eleventy via `@awesome.me/buildawesome`; page sources live under `src/` (e.g. `src/index.njk`) with shared styles in `css/site.css` and mockup styles in `css/shots/<page>.css`.
- Shared site and product config lives in `src/_data/` (notably `site.json` for nav and URLs, `products/<slug>.json` for product pages, `platform.json` for /platform, `build.json` and `labs.json` for /build and /labs, and `pricing.json`, the only place prices live).
- Product pages render from their data file through `layouts/product.njk` in one fixed section order: hero, works-with, how, capabilities, automation, other-apps, faq, pricing, demo. /build and /labs compose the same section templates directly, plus `sections/price-band.njk` and `sections/case-studies.njk`.
- The Phosphor icon font in `assets/phosphor/` is a subset; run `node scripts/subset-icons.mjs` (needs `pip install fonttools brotli`) after adding a new `ph-*` icon class. The script scans `src/` for every class itself.
- Visual system is the platform's Liquid Glass "paper under glass" (from `nowkickback/platform` `next`, `DESIGN.md` and `docs/design/kb-glass.css`): glass (`.kb-glass`) only on the nav capsule and menus or toolbars inside product shots; solid cards on warm paper; radius ladder `--radius-sm` 12 / `--radius-md` 18 / `--radius-lg` 20 / `--radius-xl` 24 / pill; pill buttons; no eyebrows above headings and no uppercase mono labels.
- Spacing and design tokens live in `css/tokens.css`; prefer tokens over hardcoded spacing values on the homepage.
- Product and auth links use `https://platform.nowkickback.com` (not the old `costing.nowkickback` host).
- Company branding in the footer and legal is Kickback, LLC, based in Richmond, VA; marketing surfaces use Kickback without LLC.
- Pages use pretty URLs/permalinks.
- The nav is a floating glass capsule on every page, middle links always visible: Platform menu (Overview, Costing, Follow-Up, Warehouse), Build, Labs, Pricing, FAQ. Pages set `dataProduct` (front matter or product data) to tint the accent: costing, follow_up, warehouse, build (ochre), labs (dusk).
