---
status: active
repo: https://github.com/DavidFruin/pigeon-intel (private)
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
- **2026-11-30: on GitHub and deployed.**
  - Repo: `DavidFruin/pigeon-intel`, private, `main` at `9a9ceed`.
  - Deployed and working, login required. First run: 800 completed sales from one auction site, 0 errors, 1,125 birds scored, no deals yet. Scheduled collection and a daily backup are set up.
  - One of the three auction sites refuses the server's requests (403), so its collector logs an error on every run. Not worked around.
  - Tests: 54 passed in the building session. They couldn't be rerun on Citadel (see Handoff).
- **First race results loaded, 2026-11-30:** one 2026 US one-loft final, all top-100 placings plus two extra lots, with the field size, and each bird's auction sale linked to its result.
  - Loaded by hand from the race's own auction listings, through the app's own import code (dry run first, backup before). The server can't read that site itself.
  - Results are stored as medium confidence: they come from the auction listings, not the official result sheet. The field size comes from a lot photo.
  - Seller-named parents went in as low-confidence claims, as the collector does. Two misreads by the ring reader were corrected or dropped by hand.
- **Done:**
  - Phase 1 foundation plus the §15 first milestone: ring identity, pedigree claims, siblings, races, auctions, family report, a source on every record.
  - Auction collectors for three sites, with a deal email.
  - A multi-generational breeding-value model (Dave's second brief, "Multi-Generational Family Performance & Progeny Valuation").
- **Earlier live test, 2026-11-30, the building session's local database:**
  - About 1,950 lots and 680 completed sale prices collected, 1,660 seller-named parent links, 2,209 birds scored, 0 errors.
  - No deals yet: that needs race results with field sizes, and more sale history in the same currency.
- **Biggest gap: historical one-loft-race results with field sizes.** The main US archives don't allow automated reading. Next steps are permission requests to the operators and a PDF/CSV result importer.

## Handoff: how another agent takes this over
1. **Code:** the private repo `DavidFruin/pigeon-intel`. On Citadel it's at `~/dev/pigeon-intel`.
2. **Server details are deliberately not in this note** (war-table is public; Dave, 2026-11-30). Ask Dave before touching the deployment.
3. **Never run `bin/demo-data.php` on the server** (it loads fictional birds). Deploying is Dave's call: no agent deploys or touches the server without his go. One go covers the whole update (Dave, 2026-11-30): the site isn't critical and a short outage is fine, so don't stop for step-by-step approvals. Dave doesn't use the terminal for this app: agents do every server step, and anything that needs his decision goes on the app's Review page.
4. **Tests run locally only:** `PIGEON_DB_USER=… PIGEON_DB_PASS=… php tests/run.php`. They need an empty `pigeon_test` database and refuse any database not ending in `_test`. Citadel can't run them yet (missing PHP extensions and a database login).
5. **Read first:** `README.md`, `docs/deploy.md`, `docs/sources.md` (which sites allow automated reading, and why), `docs/breeding-model.md` (statistics and every setting), `docs/roadmap.md`.

## Decisions
- **Stack: plain PHP 8.1+ with MariaDB, server-rendered pages, no JavaScript and no Composer dependencies.**
  - It deploys by upload, with no build step.
  - The build container couldn't reach npm or Packagist anyway.
  - React (as in ssreact) was considered and rejected: it's a data-entry and reporting app for one user.
- **Hosting:** a subdomain on Dave's server, its own database, login required. The code lives outside the web root.
- **Deploy choices (2026-11-30):**
  - The address deal emails go to is set on the app's Settings page (2026-11-30), not in the config. Until Dave saves one, each scheduled run logs "email not sent". Mail goes out with the From address as envelope sender, because the domain's mail policy rejects mail that doesn't line up.
  - Scheduled jobs follow `docs/deploy.md` exactly, including the collector for the site that refuses the server (Dave's choice).
  - Passwords were typed by Dave into a one-off script that wrote them straight to the server's files; no agent saw them.
  - No server details in this public note (Dave, 2026-11-30).
- **Plan location:** the repo is private. The plan lives here, in war-table, by Dave's choice (2026-11-29), even though war-table is public. Keep business specifics (price data, target birds, sources' access terms) in the private repo, not here.
- **Parentage:**
  - Every statement is a *claim* row with its source, confidence and verification.
  - `pigeons.sire_id` and `pigeons.dam_id` are derived from the claims.
  - When claims disagree, the parent is unknown (flagged) unless exactly one parent is verified. A review item opens. Resolving it verifies one claim and rejects the others, which are kept.
  - This makes "no silent overwrite" structural rather than a habit.
- **Ring identity:**
  - Exact key: letters and digits only, with a 4-digit year shortened to 2.
  - US rings use one standard order, whatever order the seller wrote (Dave, 2026-11-30): club initial, year, loft (club code), number. So `8007-AU17-BON` and `AU 2017 BON 8007` are one ring, `AU17BON8007`. Without the club initial it's year, loft, number. Other countries' rings, and US rings where either number could be the year, keep the order written.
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
- [x] API for scripts and crawlers, 2026-12-02: works like Simple Social's (one address, `action=` plus fields, JSON replies, Bearer token). Every page has a read action and every form a write action; tokens are read or write, made and revoked on Settings; the site's API page documents every action. Tested live: all read actions, safe writes, scopes, revoking. Next phase Dave named: visualization (connected web graphs).
- [ ] Pedigree research loop (started 2026-11-30): reads the published pedigrees of top finishers of the biggest one-loft races into the app, race by race, and flags super birds (birds in several top finishers' pedigrees) on a Super birds page. How: the repo's `top-race-pedigrees` skill. Where it stands: `research/top-race-pedigrees/progress.md` in the repo. First race loaded; the race list is next.
- [x] Settings page, 2026-11-30: deal-email address with a test-email button, change your password, add a login, reset another login's password. Nothing needs the terminal now. Checked on the server by driving every form in a transaction that was rolled back; the new database tests haven't run (same gap as below).
- [ ] Dave: put your email on the Settings page and press "Send a test email". The test email hasn't been sent yet, so delivery is unchecked.
- [ ] Decide what to do about the auction site that refuses the server: ask the site, or drop its collector from the schedule.
- [ ] A way to run the tests on Citadel (needs system installs; Dave's call).
- [x] Ring reader (`Extract`) fixed and on the server 2026-11-30: it now reads rings written number first (e.g. `8007-AU17-BON`), as number-club-year and year first, and no longer swallows nearby words ("AU24 ARZ 2233 was 2024"). Rings with no year ("TENTIL 1081") are still skipped on purpose: they read like bird names.
- [x] Ring identity: US rings keyed in one standard order (club initial, year, loft, number), done and on the server 2026-11-30. A re-key tool updates stored birds and never merges: same-ring pairs go to Review.
- [x] Both ring changes on the server 2026-11-30: 126 stored birds re-keyed with no clashes, and 32 parents added to the first final's birds. The 33rd "parent" was a dam's name ("Pink Gun 202-25"), not a ring; the first load's claim built on it is now marked rejected.
- [ ] Ring reader: a bird's name with a number in it ("Pink Gun 202-25") can still be read as a ring ("Gun 202-25"). Rare; caught by hand so far.
- [ ] The re-key tool's own database test still hasn't run anywhere (no database on Citadel). The real run behaved as expected: a second run changed nothing.
- [ ] Race-year qualification shows "unknown" until "held every year" and "birds that started training" have evidence.
- [ ] Draft data-access emails to the US one-loft-race result archive operators (WinCompanion, oneloftrace.live).
- [ ] A race-result importer for result-sheet PDFs and spreadsheets (needs one sample sheet from Dave).
- [ ] Load 3–5 years of past finals with field sizes. Family insights become usable 1–3 months after that. Without the backfill, expect 2028–2029.

## Links
- Repo (private): https://github.com/DavidFruin/pigeon-intel
