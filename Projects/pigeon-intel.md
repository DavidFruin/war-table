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
- **2026-11-30: on GitHub and deployed to el1.**
  - Repo: `DavidFruin/pigeon-intel`, private, `main` at `9a9ceed`, pushed from the bundle on Citadel.
  - Live on el1 as a Virtualmin sub-server of davidfruin.com, login required (the address is in the repo's `docs/deploy.md`). HTTPS works on IPv4 and IPv6.
  - First server run: toppigeon sale history, 800 completed sales, 0 errors, 1,125 birds scored, no deals yet. The ipigeon history load was skipped (see below).
  - Cron jobs added: collect every 3 h, weekly history refresh, daily backup kept 14 days. The backup line was tested by hand; the first scheduled collect run wasn't watched.
  - **newipigeon.com refuses el1:** 403 even for robots.txt, while Citadel gets 200. The site sits behind AWS, so el1's datacenter address is most likely blocked. The ipigeon collector will log an error on every run from el1. Not worked around.
  - Tests: 54 passed in the building session (MariaDB 10.11). They couldn't be rerun on Citadel (see Handoff 5).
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
2. **Server: el1 runs Virtualmin, not DirectAdmin.** The repo's `docs/deploy.md` still describes DirectAdmin; follow the shape below instead.
   - The site is a Virtualmin sub-server of davidfruin.com, set up like [[aprender]]: PHP 8.3 fcgid, the shared `*.davidfruin.com` certificate, and the IPv6 fix (`modify-domain --shared-ip6`).
   - Database `davidfruin_pigeon` with its own Virtualmin database-only login. Its password exists only in the server's `config.php` and the site user's `~/.my.cnf` (both mode 600).
   - Code lives in the site user's home, `~/pigeon-intel`, outside the web root. The sub-server's `public_html` holds only the two-line `index.php` shim and the `.htaccess`.
3. **Updating:** el1 can't pull from GitHub (the site user's key isn't on the account). Upload from Citadel instead, the same way as ssapi and aprender (see [[aprender]] for the address that works from Citadel):
   - `rsync -rltz --no-owner --no-group --exclude=.git --exclude=/tests/ --exclude=/config.php --exclude=/storage/ --exclude=/bin/demo-data.php ./ el1:/home/davidfruin/pigeon-intel/`
   - then `chown -R davidfruin:davidfruin` on it, and run `php bin/migrate.php` as the site user.
4. **Never run `bin/demo-data.php` on the server** (it loads fictional birds; it isn't uploaded). Deploying is Dave's call: no agent deploys or touches the server without his explicit go.
5. **Tests run locally only:** `PIGEON_DB_USER=… PIGEON_DB_PASS=… php tests/run.php`. They need an empty `pigeon_test` database and refuse any database not ending in `_test`. Citadel can't run them yet: its PHP lacks `pdo_mysql`, `mbstring` and `curl`, and there's no MariaDB login for Dave's account.
6. **Read first:** `README.md`, `docs/deploy.md`, `docs/sources.md` (which sites allow automated reading, and why), `docs/breeding-model.md` (statistics and every setting), `docs/roadmap.md`.

## Decisions
- **Stack: plain PHP 8.1+ with MariaDB, server-rendered pages, no JavaScript and no Composer dependencies.**
  - It runs on el1 by upload, with no build step.
  - The build container couldn't reach npm or Packagist anyway.
  - React (as in ssreact) was considered and rejected: it's a data-entry and reporting app for one user.
- **Hosting:** el1, a new subdomain, its own MariaDB database, login required. Only a two-line `index.php` shim sits in `public_html`; the code lives outside the web root.
- **Deploy choices (2026-11-30):**
  - Files are uploaded from Citadel, not cloned on el1. The site user's key isn't on GitHub, and a deploy key would be a new access key; uploading is also how ssapi and aprender are deployed. The cost: updates are a re-upload, not `git pull`.
  - The app connects to MariaDB over `127.0.0.1`: the site user is jailed and the jail has no MariaDB socket (same as ssapi on dev).
  - `alert_to` is left empty until Dave sets it, so no mail goes to the placeholder address. Each 3-hourly run logs "email not sent" until then.
  - Cron lines are exactly as in `docs/deploy.md`, ipigeon included, even though el1 can't reach that site (Dave's choice, 2026-11-30).
  - Passwords were typed by Dave into a one-off script on el1 that wrote them straight to the files; no agent saw them.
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
- [ ] Dave: set `alert_to` in the server's `config.php` to receive deal emails. Until then each 3-hourly run logs "email not sent".
- [ ] Decide what to do about newipigeon.com refusing el1: ask the site, or drop `ipigeon` from el1's cron lines.
- [ ] Update the repo's `docs/deploy.md` for Virtualmin (it still describes DirectAdmin).
- [ ] A way to run the tests on Citadel: PHP's `pdo_mysql`, `mbstring` and `curl` and a MariaDB login (system installs, Dave's call).
- [ ] Draft data-access emails to the US one-loft-race result archive operators (WinCompanion, oneloftrace.live).
- [ ] A race-result importer for result-sheet PDFs and spreadsheets (needs one sample sheet from Dave).
- [ ] Load 3–5 years of past finals with field sizes. Family insights become usable 1–3 months after that. Without the backfill, expect 2028–2029.

## Links
- Repo (private): https://github.com/DavidFruin/pigeon-intel
- Related: [[aprender]] (same el1 sub-server setup), [[ssapi]] (same database-login and upload approach)
