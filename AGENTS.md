<!-- BEGIN Coriolis process pointer (keep at top) -->
# Read the process first

This repo follows the Coriolis AI Studio process. At the start of every session, read these on `main` in `CoriolisAgency/coriolis` (local `C:\dev\coriolis` or `/coriolis`; `git pull` first). Read the live copy each time; don't work from a pasted or remembered copy.

1. `docs/process/coriolis-ai-studio-process.md` (and the short `docs/process/coriolis-ai-studio-quickstart.md`)
2. `docs/rules.md`: standing rules (page ownership, prices, where ads land, what we don't claim, security)
3. `docs/decisions/`: one file per decision; don't work against a `locked` one
4. `docs/board.md`: the work list

Then:
- Status words, and only these: decide, locked, parked, queued, coding, verifying, shipped. Only Paul locks, unlocks, queues or parks.
- Build only a board line that is `queued`, `coding` or `verifying`. Work moves `queued` → `coding` (branch start to an open PR) → `verifying` (PR open through merge until "done when" is checked) → `shipped`. One item in coding or verifying, plus one urgent fix if production is broken. If there's no line for the work, you're deciding, not building.
- Code goes on a branch and through a PR that names the decision and the board line. Never push code to `main`. Paul merges unless he says "merge N".
- Done means merged and "done when" checked. Board edits are doc-only commits on coriolis main.
- Hard stops need Paul's explicit OK: migrations or prod data writes, sends of any kind, anything that costs money, secrets or env changes, force-push, prod flag flips.

This block wins over anything below it, including any "push it" or work-on-main instructions. `BATTLEPLAN.md` and `BATTLEPLAN-ARCHIVE.md` in coriolis are a read-only archive now.
Lane for this repo: Docs / Coriolis (board prefix DOCS).
<!-- END Coriolis process pointer -->

# Coriolis Docs — agent notes

Operator docs for `docs.coriolisagency.com`: Mintlify, Git-backed MDX. `docs.json` at the repo root is the nav. Push to `main` deploys once Mintlify is connected (see `DEPLOY.md`).

Read `LOCK.md` before any change. It is the frozen v0.1 lock; do not reopen platform, host, or the title blocklist without Paul. Board line: DOCS-1 (decision `2026-10-08-operator-docs-v0-1` in coriolis `docs/decisions/`).

## Rules from the lock

- Operator and troubleshooting tasks only. Commercial intents stay on the SEO lattice owners on coriolisagency.com.
- Every page links up once to its ranking owner (table in `LOCK.md`).
- Check every title, H1 and meta description against `TITLE-BLOCKLIST.md`.
- Do not add `llms.txt` or `llms-full.txt`. Mintlify emits them.
- Do not restate the plan ladder. If a task must name a rung, use the frozen strings in `LOCK.md` and link to `/ecommerce`.
- No links to `gunsearchagent.com` or `2abetsy.com`. Links to `fflaccelerator.com` only per DOCS-2 (offer-name anchors only, never /lp/). Docs links to coriolisagency.com, gunsearchengine.com, and fflaccelerator.com carry the D-N6 docs UTM `utm_source=docs&utm_medium=referral&utm_campaign=docs-{guide}` (2026-10-21-paul-answers-901 answer 8; 2026-10-26-seo-handoffs-gse-agency call (d)). The navbar Coriolis link uses `docs-footer` (call (c)). The logo href stays untagged. `scripts/check-links.py` checks the tag.

## Hard no

- Stand-alone bound-book pages, Form 4473 how-to, 4473 automation claims
- "RetailBI alternative" / "switch off RetailBI"
- Saying or implying Coriolis builds or sells its own POS
- Inventing Demand Intelligence prices
- Secrets or customer license images in any page

## Deploy

`DEPLOY.md`. Do not mount the docs at `coriolisagency.com/docs`; that host owns the commercial lattice.

## Coriolis stack and product data rules (public-safe summary)

Coriolis builds and runs a dealer-owned stack:
- **WooCommerce** on the dealer's domain, hosted on WP Engine.
- **FFL Cockpit** for distributor catalogs and FFL checkout.
- A product feed into **GunSearchEngine.com** for consumer search and FFL Analytics.
- **Managed services**: Coriolis people install, run and support it.

The dealer keeps the register they already run (MicroBiz, AIM, Trident 1, Rapid Gun Systems) and their bound book.

Rules for this public repo:
- Describe only those layers. Don't add unreleased products, codenames or internal plans here; ask Paul before naming anything not already on the live site.
- Keep the existing hard-nos: no claim that Coriolis builds or sells its own POS, and no 4473/NICS/bound-book automation claims.

Product data rules (safe to state publicly):
- **UPC (GTIN) is the product key.** Match products by normalized UPC (digits only, valid check digit), never by SKU or URL.
- **Coriolis never receives serial numbers, Form 4473 data or bound-book records.** They stay in the dealer's store and bound book. Private SKUs aren't shared either. Never write copy or code that implies otherwise.
- Don't describe search-data collection beyond what the live privacy policy says, and don't claim "including empty searches" data (that copy was removed).
- Internal stack notes live in the private `CoriolisAgency/coriolis` repo.

## Studio reporting

Studio reporting: `.github/workflows/studio.yml` posts CodeFab sprint-row events only (Coding / Verification / Shipped) via `CoriolisAgency/botopticon/.github/workflows/studio-report.yml` (reporter inlined in that workflow; no private checkout). GitHub Actions never merge and never write to repos (`contents: read`, `pull-requests: read`). Merging stays with the agents/Paul. See the reporting rule in CoriolisAgency/botopticon AGENTS.md.
