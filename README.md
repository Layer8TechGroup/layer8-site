# layer8-site

Marketing site for **[layer8techgroup.com](https://layer8techgroup.com)** —
Layer8 Tech Group, a fractional technology leadership and AI advisory firm
(Marietta, Georgia).

Self-contained static HTML — no framework, no build step. Deploys to
layer8techgroup.com via **Cloudflare Pages** (GitHub integration — auto-builds
on push to `main`; serves at both apex and `www`).

## Structure

| Path | Page |
|------|------|
| `index.html` | Homepage — services-led (Advisory · Infrastructure · Automation) |
| `advisory/` | Technology Advisory (fractional CIO/CTO, infrastructure, compliance) |
| `about/` | About Layer8 + AI governance |
| `ai-services/` | **Hub** — orients between the AI service lines, does not sell any one of them |
| `ai-services/ocaas/` | OcaaS — Oversight as a Service (ongoing AI governance) |
| `ai-services/automation/` | Automation — inbound contact, capture, routing, follow-up |
| `404.html` | Not-found page (see "Soft-404" below) |
| `transaction-intelligence/` | Product pages — Exit Readiness, Due Diligence, Franchise *(kept for SEO; the seller-facing products now live on [sellerdiligence.com](https://sellerdiligence.com))* |
| `assets/css/main.css` | Shared design system (navy/teal/gold tokens) |
| `assets/js/main.js` | Nav, dropdown, mobile menu, scroll reveal |
| `_redirects` | 301s for legacy short URLs → canonical two-level paths |
| `docs/screenshots/` | Reference screenshots (below) |

## Nav is hard-coded — do not hand-copy a fourth variant

**The `/ai-services/` hub and `/ai-services/automation/` are linked from
`index.html` and from the hub only. This is deliberate. Do not "fix" it by
hand-editing the nav on the other pages.**

There is no build step and no partial injector, so the `<nav>` block is
hard-coded in full on every page. It has drifted into two incompatible
variants:

1. Fourteen pages (`index.html`, `about/`, `advisory/*`, `infrastructure/`,
   the `/ai-services/` hub) — a "Services" dropdown plus an "Assessment Tools"
   dropdown of the external product domains.
2. Seven pages (`ai-services/ai-implementation/`, `ai-services/automation/`,
   `ai-services/ocaas/`, the four Transaction Intelligence pages) — a
   "Products" dropdown listing Transaction Intelligence plus the external
   product domains.

Every product-list change has to be made in both variants by hand (see #1).
Drift like this ships because nothing in this repo can block a merge or a
deploy (no GitHub Actions, no Cloudflare build command, no branch protection).

Hand-copying the new AI Services links into all eleven pages would create a
fourth variant and a fourth thing to keep in sync by hand. The real fix is to
consolidate the nav behind one injected partial — ported from
`sellerdiligence-site` (`_partials/`, `tools/sync-partials.py`) — and that is
filed as a follow-up issue, not done here. Until it lands, the limited linking
is the correct state, not an oversight.

`404.html` follows the same rule and deliberately carries brand chrome only,
with no `.nav-links` block, for the same reason.

## Soft-404

Cloudflare Pages serves the root `index.html` with **HTTP 200** for any
unmatched path when a project has no `404.html`. `_redirects` contains only
301s — there is no catch-all and no `200` rewrite — so the cause was simply the
missing file. Every mistyped or dead URL was returning a 200 with the homepage
body, which search engines index as duplicate content.

Adding `404.html` at the repo root fixes it. Because `destination_dir` is empty
and the repo root is the deployed artifact, the file needs no build wiring.
When verifying, **curl a nonsense path with a cache-busting query string first**
— a plain path may still be served from Cloudflare's edge cache from before the
fix, and will lie to you.

## Issue convention

Every card carries a **milestone**, at least one **label**, a `## Done when`, and a
`## Depends on` (written `none` where there is none). Milestones are **AI Services**,
**Site Integrity**, and **Site Debt**. Labels follow the sibling repos'
conventions; `decision` marks a card that blocks work until it is resolved.

### The `done` label is retired — do not reintroduce it

A `done` label was created with the first batch of cards and has been **deleted
repo-wide**. It should not come back.

The problem: a card labelled `done` while the work is not in production reads as
evidence, and it is not. It asserts a state of the world that only a production
probe can establish, and it asserts it from inside the tracker, where nothing
checks it. **That is the same trap as the soft-404** — a reading that looks like
an answer and is not. It is the trap this repo has now been bitten by twice
(see the Soft-404 section above, and the HTTP 103 Early Hints note on issue #13).

Issue state already carries that meaning, and carries it honestly: a card is
closed when the work is verified in production, with the merge commit, the
production deployment ID, and the probe results in the closing comment. The
label duplicated that badly, and could contradict it silently.

**Close the card. Do not label it.**

## Screenshots

### Homepage — desktop

<img src="docs/screenshots/home-desktop.png" alt="layer8techgroup.com homepage — desktop" width="800">

### Homepage — mobile

<img src="docs/screenshots/home-mobile.png" alt="layer8techgroup.com homepage — mobile" width="280">
