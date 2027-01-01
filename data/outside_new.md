# Outside reports needing review (2027-01-01)

## Crawl failures
These publishers could not be crawled this run, so their new reports (if any) are missing from the list below:

- fpi: zero qualifying items since 2025-01-01
- cnycaffairs: HTTPError HTTP Error 404: Not Found
- furman: zero qualifying items since 2025-01-01

6 candidate reports published since 2026-03-30 are not yet summarized or ruled out:

## Center for an Urban Future (4)
- 2026-12-01 [State of the Chains, 2026](https://nycfuture.org/research/state-of-the-chains-2026)
  - automated triage suggests ruling out (no recommendations): The report is an annual data tally of national chain store counts in New York City by retailer, borough and zip code, and the text contains no recommendations to city government. To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.
- 2026-12-01 [5 Ideas to Tackle the Affordability Crisis Facing New York City’s Artists and Cultural Organizations](https://nycfuture.org/research/5-ideas-to-tackle-the-affordability-crisis-facing-new-york-citys-artists)
  - automated draft failed its checks; draft and problems in data/drafts/2026-12-01-cuf-5-ideas-tackle-affordability-crisis-facing.json
- 2026-12-01 [Beyond the Commie Corridor: Where Cycling Could Grow Next in New York City](https://nycfuture.org/research/where-cycling-could-grow-next-in-new-york-city)
  - automated triage suggests ruling out (not a report): The source text repeatedly describes itself as a commentary ("This commentary, part of the Center for an Urban Future's Project for Livable Streets"), a short publication type that this layer excludes even though the landing page tags it "Report". To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.
- 2026-11-01 [Hidden Digital Skills: Training Resource Guide](https://nycfuture.org/research/hidden-digital-skills-training-resource-guide)
  - automated triage suggests ruling out (no recommendations): The text is a resource guide that lists 29 youth and 43 adult digital skills training programs with descriptions and contact details, and it makes no recommendations to New York City government. To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.

## 5BORO Institute (1)
- 2026-11-16 [The Economic Value of Free Child Care in New York City](https://fiveboro.nyc/the-economic-value-of-free-child-care-in-new-york-city/)
  - automated drafting could not judge it from the text it could fetch: only 34 characters of text could be fetched

## Citizens Union (1)
- 2026-11-16 [Record breaking Super PAC spending hit New York’s 2026 State Elections; Millions of Dark Money Dollars Remain Hidden from Public View](https://citizensunion.org/document/2026-11-16/record-breaking-super-pac-spending-hit-new-yorks-2026-state-elections-millions-of-dark-money-dollars-remain-hidden-from-public-view/)
  - automated triage suggests ruling out (not nyc government): The report is about New York State elections and its seven recommendations are addressed to Albany (the state legislature, the governor and the State Board of Elections), not to New York City government. To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.

## Needs a browser pass (Cloudflare-blocked, not crawled here)
cbc

These cannot be fetched headlessly, so they go stale silently unless checked by hand. Run the browser collector for them.

## Needs a manual pass (reports not mechanically separable)
fpi, mi, rikerscommission, vitalcity

These publishers mix reports with commentary in one stream, so the crawl cannot tell which items clear the reports-only bar. Review their listings by hand rather than trusting an empty worklist here.
