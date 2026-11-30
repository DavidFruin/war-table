---
status: active
repo: https://github.com/DavidFruin/pigeon-intel (NOT YET CREATED: code is in a git bundle, see Handoff)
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
- **2026-11-30: the code is written and tested but is NOT on GitHub and NOT deployed.**
  - It exists only in the building session's container and in a git bundle given to Dave, `pigeon-intel-9a9ceed.bundle` (branch `main`, commit `9a9ceed`).
  - The repo can't be created from a cloud session; GitHub access there is bound to already-attached repos.
  - 54 tests pass against MariaDB 10.11, and a browser check of every page passed.
- **Done:**
  - Phase 1 foundation plus the §15 first milestone: ring identity, pedigree claims, siblings, races, auctions, family report, a source on every record.
  - Auction collectors for three sites, with a deal email.
  - A multi-generational breeding-value model (Dave's second brief, "Multi-Generational Family Performance & Progeny Valuation").
- **Live test, 2026-11-30, local database:**
  - About 1,950 lots and 680 completed sale prices collected, 1,660 seller-named parent links, 2,209 birds scored, 0 errors.
  - No deals yet: that needs race results with field sizes, and more sale history in the same currency.
- **Biggest gap: historical one-loft-race results with field sizes.** The main US archives don't allow automated reading. Next steps are permission requests to the operators and a PDF/CSV result importer.

## Handoff: how another agent takes this over
1. **Get the code.** Dave creates the private repo `DavidFruin/pigeon-intel` (no README, empty) and pushes the bundle:
   ```sh
   git clone pigeon-intel-9a9ceed.bundle pigeon-intel && cd pigeon-intel
   git remote set-url origin git@github.com:DavidFruin/pigeon-intel.git
   git push -u origin main
   ```
   A cloud agent can't run `gh repo create`. Dave (or a session on his machine, e.g. Citadel) does steps 1–2, then attaches the repo to a cloud session with push access.
2. **Deploy** following the repo's `docs/deploy.md`:
   - subdomain and SSL on el1, then a DirectAdmin MariaDB database;
   - clone outside `public_html`, `rm -rf tests`, set `config.php` (DB credentials, `alert_to`, `alert_from`, `app_url`);
   - `php bin/migrate.php`, `php bin/create-user.php dave`;
   - load sale history: `php bin/collect.php toppigeon --history --no-email` and `php bin/collect.php ipigeon --history --pages=30 --no-email`;
   - cron every 3 h: `php bin/collect.php`; weekly history refresh.

   **Never run `bin/demo-data.php` on the server** (it loads fictional birds). Deploying is Dave's call: no agent deploys or touches the server without his explicit go.
3. **el1 requirements:**
   - PHP 8.1+ with `pdo_mysql`, `mbstring` and `curl`; MariaDB 10.6+; HTTPS.
   - Outbound HTTPS to the three auction sites.
   - PHP `mail()` working, or swap in SMTP.
4. **Tests run locally only:** `PIGEON_DB_USER=… PIGEON_DB_PASS=… php tests/run.php`. They need an empty `pigeon_test` database and refuse any database not ending in `_test`.
5. **Read first:** `README.md`, `docs/deploy.md`, `docs/sources.md` (which sites allow automated reading, and why), `docs/breeding-model.md` (statistics and every setting), `docs/roadmap.md`.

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
- **Collectors (2026-11-30):**
  - Only sites whose robots rules and terms allow it. Robots.txt is checked on every request, with at least 3 s between requests to a host, an identified user agent, no logins and no bot-challenge bypassing. Bidder names are never stored.
  - Seller-written parentage goes in as low-confidence, unverified claims, so conflicts reach Review.
  - The per-site verdicts live in the private repo (`docs/sources.md`), not here.
- **Deal email:** a lot is flagged when its price is at most 50% of its estimate and it ends within 72 h. The estimate is the weighted median of siblings' completed sales (full siblings count 1, half siblings ½; at least 3 sales; same currency). If there are none, the breeding model's cautious maximum price is used instead. Every threshold is a setting.
- **Breeding model (2026-11-30):**
  - Results are compared with the expectation for the same race and field.
  - Relatives are weighted 2r, with r the exact relationship.
  - Siblings from one pairing are deflated (ICC 0.1).
  - Gamma–Poisson "lift" with a 90% interval: family potential A, then proven value B (A as a discounted prior, offspring at double weight), then per-mate value C.
  - Near-top-100 means 101–150 *and* the top 10% of the field. 5% was tried first, but the category then couldn't exist in finals under about 2,000 birds.
  - All weights are starting assumptions, to be calibrated against the fall 2027 finals.
- **Tests:** after a near miss, the runner ignores `config.php` and refuses to wipe any database not ending in `_test`.
- **Collection rule (from the brief):** respect each site's terms, robots rules and rate limits; never bypass logins or anti-bot measures. Where automatic access isn't allowed, use the import workflow.

## Phases
1. **Foundation: done 2026-11-29.**
2. **Race and auction records: mostly done.** Left: currency normalization, editing existing race and auction rows, per-stage counts by event.
3. **Automated collection: started.** Three auction collectors, a run log and the deal email are done. Left: a race-result importer (PDF/CSV), and data-access requests to race-result archives.
4. **Family and progeny analysis: done** (breeding-value model, Discovery queries, breeder track records). Left: per-distance and per-organization effects, and calibration.
5. **Auction intelligence and valuation: first version.** Expected value per offspring and a cautious maximum price, once realized prices per category exist. Left: currency conversion, separate youngster and breeder markets.
6. Physical in-hand evaluation.
7. Advanced genetics and statistics.

Details are in the repo's `docs/roadmap.md`.

## Next steps
- [ ] Dave: create the `DavidFruin/pigeon-intel` repo and push the bundle (Handoff step 1).
- [ ] Dave: deploy to el1 (Handoff step 2). The first cron run takes about 15 min.
- [ ] Draft data-access emails to the US one-loft-race result archive operators (WinCompanion, oneloftrace.live).
- [ ] A race-result importer for result-sheet PDFs and spreadsheets (needs one sample sheet from Dave).
- [ ] Load 3–5 years of past finals with field sizes. Family insights become usable 1–3 months after that. Without the backfill, expect 2028–2029.

## Links
- Repo (pending): https://github.com/DavidFruin/pigeon-intel
