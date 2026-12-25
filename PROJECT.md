# Caffeinated Dad Website — Project Memory

```text
Memory-Contract-Version: 1
Memory-Revision: 5
Base-Revision: 4
Project: Caffeinated Dad Website
Repository: https://github.com/CaffeinatedDad/Website
Branch: main
```

Tier-0 core under [Project Memory Contract v1](https://github.com/CaffeinatedDad/agent-governance/blob/main/docs/PROJECT-MEMORY.md).
Git facts (exact commit, publication, remote equality) are derived at hydration, not recorded here.
This file grants no execution authority.

## Identity and mission

This repository is the source of caffeinateddad.dev: the Caffeinated Dad home page and the CryptoBeam product, privacy and support pages. The work here keeps that site online and correct on its Cloudflare Worker.

## Current state

- The Cloudflare Worker is the only host. It serves production through a route, and `www` redirects to the apex with 301 (D-CDW-011). Every push to `main` builds and deploys it (D-CDW-010).
- GitHub Pages and the staging hostname have been off since 2026-11-02. The rollback for a bad deploy is the previous Worker version (D-CDW-011).
- Since 2026-12-25 the four pages share one stylesheet, header and footer. The product content is for CryptoBeam 1.3: ten screenshots, social preview tags and no version number. The home page has its own Caffeinated Dad icons; the CryptoBeam pages keep theirs.

## Architecture summary

- **Site:** static files at the repository root. No framework, script, package manager or build step. 27 served files: `index.html`, `favicon.ico`, `assets/site.css` (the only stylesheet), `assets/cryptobeam-icon.png`, three icons under `assets/brand/`, 17 files under `assets/launch/`, and the CryptoBeam page, support page and privacy page under `cryptobeam/`.
- **Cloudflare Worker `caffeinateddad-website`:** static assets from the repository root, no Worker script, `workers.dev` and preview URLs off ([wrangler.jsonc](wrangler.jsonc)). [.assetsignore](.assetsignore) lists every file it must not serve. Workers Builds deploys it from `main`.
- **Zone (Cloudflare):** the route `caffeinateddad.dev/*`; one proxied apex A record on the placeholder `192.0.2.0` and a proxied `www` CNAME to the apex, so no request reaches an origin; a redirect rule for `www`; the iCloud Mail records. HTTPS and TLS settings: D-CDW-011.
- **Decisions:** [docs/DECISIONS.md](docs/DECISIONS.md).

## Rules and constraints

Universal rules live only in the [universal policy](https://github.com/CaffeinatedDad/agent-governance/blob/main/UNIVERSAL-POLICY.md). Project-specific rules:

- Every GitHub or Cloudflare change (DNS, Worker, route, rule, deployment, build settings, zone settings, tokens, hosting) needs its own owner-approved gate. Connected tools never imply approval (D-CDW-002).
- A push to `main` is a production deploy. Every push gate checks the Workers build and deployment it starts and the live files afterwards (D-CDW-010).
- The repository root is public: a new file is served unless `.assetsignore` lists it. Any gate that adds a file checks it (D-CDW-012).
- Never write the Cloudflare login email, the `workers.dev` subdomain, account, zone or token ids, or secrets here or in prompts and reports. Count other projects' resources; don't name them.
- Canonical Project Memory outranks conversation history and vendor memory.

## Roles and current deployment preference

Master, Artifacts and Executor are portable roles. Current owner deployment preference (not
architecture or authority):

- **Master:** Caffeinated Dad Website — Claude Projects (beta). Plans, verifies read-only and recommends; never executes.
- **Artifacts:** Artifact Work - Global, the existing shared packaging worker, limited to each task the owner approves.
- **Executor:** CDW Executor, local Claude Code on the owner's Mac (LocalHostName `Caffeinated-MacBook`), in this repository's local checkout.

## Active objective

Keep the site online and correct on the Worker. What remains is optional clean-up and content updates, one owner-approved gate at a time.

## Last closed gate

R32, publish the site simplification, closed 2026-12-25. It pushed R31's commit, squash-merged PR #11 as one commit on `main`, and checked the Worker build and deployment it started. All 27 served files matched the reviewed tree byte for byte; the removed `cryptobeam/site.css` and every excluded path returned 404. The owner then checked the live site. Evidence: report `2026-12-25_15-00-42_Website_R32-Site-Simplification-Report_v01.txt`, SHA-256 `7cd62958d6e8813f391feb241d8db62a4373482b9d407b8f2a6eca8598b0e6f2`.

## Next gate

None is pending. The items under open work are candidates; each needs Master review and owner approval before execution.

## Open work and deferred items

- Clean-up, each optional and its own gate: merged branches on GitHub and in the owner's local checkout, and the stale Claude Code memory notes there.
- Content updates when CryptoBeam changes: screenshots, copy and the privacy policy, each its own gate under D-CDW-004.
- Reset wording: the privacy policy's reset entry omits NFT images; the CryptoBeam project supplies policy text. If the app renames "Reset Setup" (iPhone, iPad), update the Support page's reset step.
- Undecided by the owner: a 404 page, two weaker screenshots, the logo's small tagline, the home page title.

## Open questions

None blocks the next gate. Unresolved:

- How the `cryptobeam/` pages relate to the separate `cryptobeam-privacy` repository, which Agent Governance records as ownership-unresolved. Don't guess ownership, migrate or change either.
- The purpose of the `codex/website-launch-phase-1-2` branch and its local Codex worktree.

## Cautions and protected scopes

- `main` is canonical, and a push to it changes the live site. Commit and push are separate gates.
- The route, the `www` redirect rule, the two site records and the zone settings carry production, and there is no fallback host: deleting the route or setting the records DNS-only takes the site down. Change them only in their own gate.
- `cryptobeam/` pages: protected; no change without its own approval (D-CDW-004). `assets/site.css` styles them too, so it needs the same approval. On 2026-12-25 the owner kept the origin story and the Support wording; only the Support reset step changed, to match the app.
- The iCloud Mail DNS records (MX, SPF, verification): never touched.
- Other projects' repositories, zones and Cloudflare resources: out of scope. This memory grants no authority over them.

## Recent meaningful changes

- 2026-12-25: R31 and R32 simplified the four pages (PR #11): one stylesheet, shorter home and CryptoBeam copy, privacy claims matched to the policy; served files went from 28 to 27.
- 2026-11-25: R28 to R30 gave the home page Caffeinated Dad icons (PR #10); served files went from 24 to 28.
- 2026-11-03: R23 and R24 refreshed the site for CryptoBeam 1.3 (PR #8). R25 to R27 published Memory Revision 4 (PR #9); Cloudflare ended that push's build before it ran, and R27 rebuilt `main` by hand.
- 2026-10-18 to 2026-11-02: Project Memory adopted (PR #2), production moved to the Worker (R13, R14), the privacy page updated three times (PRs #3, #4 and #6), and GitHub Pages retired (R18).

## Load map

- **Tier 0 (always):** the [universal policy](https://github.com/CaffeinatedDad/agent-governance/blob/main/UNIVERSAL-POLICY.md) and this file.
- **Tier 1 (as the task requires):**
  - [Project Memory Contract v1](https://github.com/CaffeinatedDad/agent-governance/blob/main/docs/PROJECT-MEMORY.md): memory format.
  - [docs/DECISIONS.md](docs/DECISIONS.md): decisions.
  - [wrangler.jsonc](wrangler.jsonc), [.assetsignore](.assetsignore): hosting and publication rules.
- **Tier 2 (only to re-prove disputed facts):** the reports named with SHA-256 here and in docs/DECISIONS.md, kept in the owner's Agentic File Cabinet. Reports from before 2026-10-31 were renamed when filed there, so identify every report by its SHA-256. Never required for normal hydration.

To resume in any role on any provider: load Tier 0, verify repository, branch and HEAD read-only,
report a hydration receipt per the contract, then continue from the next gate.
