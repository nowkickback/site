# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary (Platform): home-services **owner-operators** (painting and related trades) who still own the costing backlog and quote follow-up burden — even when an office manager or bookkeeper clicks day to day. They arrive burned out by busywork and weekend catch-up.

Primary (Labs): Kickback customers who need something the apps don't do, plus owners and operators of businesses the platform doesn't fit, home services or not — especially regulated fields (law firms, medical practices) that need custom dashboards, internal tools, or AI that keeps data on their own network.

Secondary readers: office staff who clear the Invoice Inbox; copy may acknowledge them in how-it-works / FAQ without making them the hero persuasion target.

## Product Purpose

Kickback is the AI-native **platform** for the home-services back office. It connects the CRM and supplier accounts a business already uses, then runs back-office work (job costing, estimate follow-up, warehouse receiving) so owners only see what needs a human decision, and get weekends back.

Everything on the site is framed around that platform. There are two offers:

1. **Kickback Platform: Run It Yourself.** Book a demo, Kickback sets up the account, and the owner runs the apps from there. Most owners never need more. This is the whole homepage story.
2. **Kickback Labs: Your Vision, Our Expertise.** Platform-adjacent custom work on one sliding scale of cost and build time, with three milestones in `pricing.labs.milestones`: **On Top of the Platform** (add-ons and workflows inside the customer's Kickback account, from $5,000), **Alongside the Platform** (separate tools, dashboards or AI that work next to the account and read its data, from $15,000), and **Fully Custom** (built from scratch, no platform needed, from $25,000). Includes dashboards and BI, internal tools, MCP servers, data hubs and APIs, and **private on-site AI** that Kickback installs and manages on the client's network. Ongoing maintenance is quoted with each project; never put a number on it.

Labs work on top of or alongside the platform uses it; fully custom work claims only the team's **expertise** ("same team that built the platform"), never the platform's technology.

This repository is the **marketing site** (`nowkickback.com`): persuade owners to **Book a Demo** (platform) or **Talk to Us** (Labs). Platform accounts are invitation-only: Kickback staff create each organization and invite its owner. There is no self-serve signup and no free plan. Existing customers use **Sign In** to reach `platform.nowkickback.com`.

Success for the site: a clear owner-outcome story with the platform at the center, honest product status, and an obvious path into Labs for anything the apps don't do — not AI-literacy theater.

## Positioning

- **Not a chatbot / not “type prompts.”** AI is background and anticipatory; confirmation is keyboard-first in the product demos. Outcome voice everywhere; Labs may say "AI" plainly where AI is the product (private AI, MCP servers), explained in plain words.
- **CRM-agnostic.** Marketing says “your CRM.” Platform pages never list supported CRMs or name the industries an app is for; help articles cover that. Labs may name industries as examples (law, healthcare).
- **Platform at the center.** One login, one connection, apps that share the same jobs and customers. Costing, Follow-Up and Warehouse are all released and sold; `/platform/` sells what they share; `/labs/` sells custom work on, beside or apart from it. On the homepage, Labs is a smaller band below pricing, not a peer of the platform.
- **Built by owners** (Richmond, VA). Risk-free catch-up / onboarding promises must stay tied to real offer language already on the site; do not invent new guarantees.

## Operating Context

Owners evaluate on phone and desktop after vendor sync pain, quote leakage, or a piled receipt inbox. They already live in a CRM, supplier portals, and emailed PDFs. Demo booking is the conversion ritual; marketing must not invent Docs/Help destinations that are still `#`.

## Capabilities and Constraints

**Shipped / featured on marketing (canon):** anything released on the product's `main` or `next` branch.

- **Costing**: supplier invoices in, Auto-Match to jobs, labor costing from payroll, Data Integrity, write-back to the CRM.
- **Follow-Up**: estimate cadences, overnight drafts, the Outbox (sends from the rep's own Gmail and phone), Pipeline and digests.
- **Warehouse**: manifest import, scan receiving and put-away, job readiness and picking, consumables.

No status labels (“Beta,” “Preview,” “Live”) on any app.

**Never on marketing:** HUD, Coach, Foreman, the Chrome extension, and unbuilt features (iMessage sending, Gmail reply tracking, Costing “Full” auto-post, AMI unit drawings).

**CTA hierarchy:** Platform surfaces: **Book a Demo** primary → `site.demoUrl` (opens the booking lightbox). Labs surfaces: **Talk to Us** primary → `site.salesUrl`, with a demo secondary. **Sign In** in the nav. No “Start Free.”

**Prices:** `src/_data/pricing.json` is the only place amounts live: platform and app prices (update by hand when Stripe changes) plus the Labs milestones (`labs.milestones[].from`). /pricing, its package builder, the homepage pricing card and Labs band, each product page's pricing line and /labs read it. Never put a number on Labs maintenance until one is decided.

**Site stack (existing):** Eleventy via `@awesome.me/buildawesome`; sources in `src/`, tokens in `css/tokens.css`, shared data in `src/_data/` (`platform.json`, `products/*.json`, `labs.json`, `pricing.json`). Prefer tokens over hardcoded spacing/color on marketing pages. Respect **system color scheme** only — no manual theme switcher.

**Open / stub (do not paper over):** About, Customers, Careers, Contact, Terms stubs; resource links that still point to `#`; testimonial video lightbox placeholder.

## Brand Commitments

- Marketing name: **Kickback**. Legal/footer: **Kickback, LLC** (Richmond, VA). Never “Kickback Group.”
- Voice: simpler, harder-hitting, outcomes-focused (busywork, weekends, burnout) over verbose or ChatGPT-framed copy.
- UI/nav labels: Title Case.
- Prefer static hero headline (no rotating H1).
- Prefer homepage layout/nav template on every page (no alternate legal-only chrome).
- Prefer reusable section templates across Kickback app pages.
- Wordmark / favicon assets under `assets/`; brand red theme color default `#DE4444`.

## Evidence on Hand

- Product UI demos in-page (Invoice Inbox / matching shot, product page shots under `src/_includes/shots/`, including the Labs dashboard and private-AI diagram).
- Vendor logo strip assets under `assets/vendors/`.
- Founder headshot: prefer `assets/troy-headshot.webp`, fall back to `assets/troy-headshot.png` via the `troyHeadshot` macro. “Watch Troy's testimonial” CTA — **video content not shipped** (lightbox placeholder).
- Live privacy policy content; Terms still stub.
- Platform/auth URLs and social links in `src/_data/site.json`.
- Labs case studies, anonymized: a business-intelligence portal for a multi-location painting company, and a CRM data hub for a group of home-improvement businesses. Don't name either client until they approve it.

**Do not fabricate:** customer logos, case studies, benchmarks, review quotes, or metrics not already present and verified in the repo. Treat any numeric proof on the homepage as copy to validate before amplifying.

## Product Principles

1. **Owner outcomes first** — weekends back and cleared backlog beat feature lists and AI jargon.
2. **Honest product status** — only claim what's released; no status labels; never market HUD, Coach or Foreman.
3. **One path per offer** — Book a Demo for the platform, Talk to Us for Labs; Sign In serves existing customers. No self-serve signup exists, so never promise one.
4. **CRM-native trust** — Kickback writes into their world; it doesn’t replace the CRM in the story.
5. **Token-true craft** — marketing stays on the Kickback token system and system theme; stubs stay honest until real.

## Accessibility & Inclusion

No separate contractual standard was set in init. Default bar for future work: meet **WCAG 2.2 AA** on marketing surfaces (contrast, keyboard, names/roles/states), and keep reduced-motion respectful of useful state changes — consistent with the technical audit already run on this site.
