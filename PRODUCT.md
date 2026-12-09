# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary (Platform and Build): home-services **owner-operators** (painting and related trades) who still own the costing backlog and quote follow-up burden — even when an office manager or bookkeeper clicks day to day. They arrive burned out by busywork and weekend catch-up.

Primary (Labs): owners and operators of businesses the platform doesn't fit, home services or not — especially regulated fields (law firms, medical practices) that need custom dashboards, internal tools, or AI that keeps data on their own network.

Secondary readers: office staff who clear the Invoice Inbox; copy may acknowledge them in how-it-works / FAQ without making them the hero persuasion target.

## Product Purpose

Kickback is the AI-native **platform** for the home-services back office. It connects the CRM and supplier accounts a business already uses, then runs back-office work (job costing, estimate follow-up, warehouse receiving) so owners only see what needs a human decision, and get weekends back.

Everything on the site is framed around that platform. There are three ways to buy:

1. **Kickback Platform: Run It Yourself.** Book a demo, Kickback sets up the account, and the owner runs the apps from there. Most owners never need more.
2. **Kickback Build: We Build On It.** A semi-custom **block** built inside the customer's Kickback account from parts the platform already runs (supplier portal data, CRM sync and write-back, overnight drafts and the Outbox, cadences and digests, scan receiving, payroll and call recordings, roles and audit log, the iPhone app). Same login, connections and team. Needs a platform subscription. One-time build plus a monthly fee on the platform plan.
3. **Kickback Labs: We Build It For You.** Fully custom, bespoke work that doesn't need the platform: dashboards and business intelligence, internal tools, MCP servers that connect a client's AI tools to their systems, data hubs and APIs, and **private on-site AI** that Kickback installs and manages on the client's network so data never leaves it. Priced by scope, with ongoing maintenance fees.

Labs claims are about **expertise**: "built by the team, and on the lessons, behind the platform." Never say Labs work runs on, or is built from, the platform's technology.

This repository is the **marketing site** (`nowkickback.com`): persuade owners to **Book a Demo** (platform) or **Talk to Us** (Build and Labs). Platform accounts are invitation-only: Kickback staff create each organization and invite its owner. There is no self-serve signup and no free plan. Existing customers use **Sign In** to reach `platform.nowkickback.com`.

Success for the site: a clear owner-outcome story with the platform at the center, honest product status, and an obvious path into each of the three offers — not AI-literacy theater.

## Positioning

- **Not a chatbot / not “type prompts.”** AI is background and anticipatory; confirmation is keyboard-first in the product demos. Outcome voice everywhere; Labs may say "AI" plainly where AI is the product (private AI, MCP servers), explained in plain words.
- **CRM-agnostic.** Marketing says “your CRM.” Platform and Build pages never list supported CRMs or name the industries an app is for; help articles cover that. Labs may name industries as examples (law, healthcare).
- **Platform at the center.** One login, one connection, apps that share the same jobs and customers. Costing, Follow-Up and Warehouse are all released and sold; `/platform/` sells what they share; `/build/` sells blocks on it; `/labs/` sells custom work by the team behind it.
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

**CTA hierarchy:** Platform surfaces: **Book a Demo** primary → `site.demoUrl` (opens the booking lightbox). Build and Labs surfaces: **Talk to Us** primary → `site.salesUrl`, with a demo or cross-link secondary. **Sign In** in the nav. No “Start Free.”

**Prices:** `src/_data/pricing.json` is the only place amounts live: platform and app prices (update by hand when Stripe changes) plus the `build.from` and `labs.from` starting prices. /pricing, its package builder, the homepage glance, each product page's pricing line and the Build/Labs price bands read it. Never put a number on the Build monthly fee or Labs maintenance until one is decided.

**Site stack (existing):** Eleventy via `@awesome.me/buildawesome`; sources in `src/`, tokens in `css/tokens.css`, shared data in `src/_data/` (`platform.json`, `products/*.json`, `build.json`, `labs.json`, `pricing.json`). Prefer tokens over hardcoded spacing/color on marketing pages. Respect **system color scheme** only — no manual theme switcher.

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

- Product UI demos in-page (Invoice Inbox / matching shot, product page shots under `src/_includes/shots/`, including the Build launcher and the Labs dashboard and private-AI diagram).
- Vendor logo strip assets under `assets/vendors/`.
- Founder headshot: prefer `assets/troy-headshot.webp`, fall back to `assets/troy-headshot.png` via the `troyHeadshot` macro. “Watch Troy's testimonial” CTA — **video content not shipped** (lightbox placeholder).
- Live privacy policy content; Terms still stub.
- Platform/auth URLs and social links in `src/_data/site.json`.
- Labs case studies, anonymized: a business-intelligence portal for a multi-location painting company, and a CRM data hub for a group of home-improvement businesses. Don't name either client until they approve it.

**Do not fabricate:** customer logos, case studies, benchmarks, review quotes, or metrics not already present and verified in the repo. Treat any numeric proof on the homepage as copy to validate before amplifying.

## Product Principles

1. **Owner outcomes first** — weekends back and cleared backlog beat feature lists and AI jargon.
2. **Honest product status** — only claim what's released; no status labels; never market HUD, Coach or Foreman.
3. **One path per offer** — Book a Demo for the platform, Talk to Us for Build and Labs; Sign In serves existing customers. No self-serve signup exists, so never promise one.
4. **CRM-native trust** — Kickback writes into their world; it doesn’t replace the CRM in the story.
5. **Token-true craft** — marketing stays on the Kickback token system and system theme; stubs stay honest until real.

## Accessibility & Inclusion

No separate contractual standard was set in init. Default bar for future work: meet **WCAG 2.2 AA** on marketing surfaces (contrast, keyboard, names/roles/states), and keep reduced-motion respectful of useful state changes — consistent with the technical audit already run on this site.
