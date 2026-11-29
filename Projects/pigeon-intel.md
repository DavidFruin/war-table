---
status: active
repo: https://github.com/DavidFruin/pigeon-intel (to be created, private)
---

# pigeon-intel

## Summary
Racing Pigeon Intelligence & Valuation Platform. It applies value-investing ideas to pigeon genetics: find young birds, breeders and pairs whose family and genetic evidence is worth more than their market price.

The foundation is an evidence-and-relationship database:
- every bird is identified by its ring number;
- every fact links to its source;
- conflicting sources are kept, never overwritten.

Collection, valuation and physical evaluation are built on top of it. Dave's full product brief (sections 1–15) is the spec.

## Status
- **2026-11-29: Phase 1 is written and tested, plus the race and auction records the first milestone needs.**
  - 33 tests pass against MariaDB 10.11.
  - A browser run against fictional demo data covered: login, every page, creating a pigeon with new parents, the refusal of a duplicate ring, and phone width.
  - The commit (`2c64dea`) is in the building session's container only. **The GitHub repo doesn't exist yet.** Dave creates `DavidFruin/pigeon-intel` (private), then it gets pushed.
- **Not yet deployed.** Dave deploys to el1 following `docs/deploy.md` in the repo.
- First-milestone checklist (brief §15), all done:
  - enter a pigeon by ring number;
  - enter or import its pedigree;
  - sire and dam;
  - full siblings and nestmates;
  - half siblings through the sire or the dam;
  - race results;
  - results linked to auctions;
  - family performance report;
  - a source on every record.

## Decisions
- **Stack: plain PHP 8.1+ with MariaDB, server-rendered pages, no JavaScript and no Composer dependencies.**
  - It runs on el1's DirectAdmin by upload, with no build step.
  - The build container couldn't reach npm or Packagist anyway.
  - React (as in ssreact) was considered and rejected: it's a data-entry and reporting app for one user.
- **Hosting:** el1, a new subdomain, its own DirectAdmin MariaDB database, login required. Only a two-line `index.php` shim sits in `public_html`; the code lives outside the web root.
- **Plan location:** the repo is private. The plan lives here, in war-table, by Dave's choice (2026-11-29), even though war-table is public. Keep business specifics (price data, target birds, sources' access terms) in the private repo, not here.
- **Parentage:**
  - Every statement is a *claim* row with its source, confidence and verification.
  - `pigeons.sire_id` and `pigeons.dam_id` are derived from the claims.
  - When claims disagree, the parent is unknown (flagged) unless exactly one parent is verified. A review item opens. Resolving it verifies one claim and rejects the others, which are kept.
  - This makes "no silent overwrite" structural rather than a habit.
- **Ring identity:**
  - Exact key: letters and digits only, with a 4-digit year shortened to 2.
  - Fuzzy key (country prefix and leading zeros dropped): only *suggests* duplicates for review. Merges never happen automatically.
  - A merge keeps the old record (marked merged) and its ring as an alternative ring.
- **Siblings:** "shares the sire, dam unknown" is its own group and is never shown as a full or half sibling.
- **Family statistics:**
  - Final races only, each bird's best placement counted once.
  - Mutually exclusive categories (bounds configurable in `settings`).
  - Rates shown against both entrants and all known birds.
  - A bird with no result counts as "no result recorded", never as a failure.
  - A small-sample warning when there are fewer than 5 entrants.
  - A toggle limits results to race years that meet all three qualification rules (annual, 1,000 or more starting training, top birds auctioned). Qualification is judged per year, and missing evidence counts as "unknown", not as a fail.
- **Auctions:** a sale price can't be saved unless the status is "sold". Markets are summarized separately, and currencies are never mixed. There is no FX conversion yet.
- **Inbreeding:** pedigree F through the coancestry recursion. Tested against the reference values: full sibs 25%, half sibs 12.5%, parent–offspring 25%, first cousins 6.25%, and an inbred-ancestor case. Always shown with pedigree completeness.
- **Collection rule (from the brief):** respect each site's terms, robots rules and rate limits; never bypass logins or anti-bot measures. Where automatic access isn't allowed, use the import workflow.

## Phases
1. **Foundation: done 2026-11-29.**
2. **Race and auction records: mostly done.** Left: currency normalization, editing existing race and auction rows, per-stage counts by event.
3. **Automated collection: next.**
   - A job table and cron runner.
   - CSV and PDF adapters first, then OCR.
   - Investigate each candidate source's terms and access before coding: USA OLR Tracker, OLRs.online, PIPA, GPS-Auctions, the Gannis family auction.
4. Family and progeny analysis: leaderboards, performance by distance and by organization, enrichment in the UI (the calculation already exists).
5. Auction intelligence and expected value. Only after real completed-sale data exists.
6. Physical in-hand evaluation.
7. Advanced genetics and statistics.

Details are in the repo's `docs/roadmap.md`.

## Next steps
- [ ] Dave: create the private repo `DavidFruin/pigeon-intel` and attach it to the building session (or a new one) with push access, so the code gets pushed.
- [ ] Dave: deploy to el1 per `docs/deploy.md` (subdomain + SSL, DB, clone outside public_html, `config.php`, migrate, create user).
- [ ] Phase 3 plan, starting with a source-by-source access review.

## Links
- Repo (pending): https://github.com/DavidFruin/pigeon-intel
