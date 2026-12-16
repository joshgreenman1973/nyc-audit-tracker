# Outside reports needing review (2026-12-16)

## Crawl failures
These publishers could not be crawled this run, so their new reports (if any) are missing from the list below:

- fpi: zero qualifying items since 2025-01-01
- cnycaffairs: HTTPError HTTP Error 404: Not Found

12 candidate reports published since 2026-03-30 are not yet summarized or ruled out:

## NYU Furman Center (8)
- 2026-12-10 [Slipping Into and Out of Arrears: The Dynamics of Arrears Spells in Subsidized Housing](https://www.furmancenter.org/publication/lihtc-rent-arrears-deep-rental-subsidies-tenant-protections/)
  - automated triage suggests ruling out (no recommendations): The paper is an empirical study of rent arrears in a multi-state affordable housing portfolio and makes no formal recommendations, only a call for future work to test whether patterns hold more broadly, and none are addressed to New York City government. To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.
- 2026-11-17 [How Accident-Prone Is America’s Housing Finance System? The Unnoticed Erosion of Stability Since 2022 (Part 2 of 2)](https://www.furmancenter.org/publication/us-housing-finance-system-stability-part-2/)
  - automated triage suggests ruling out (not nyc government): The report examines the stability of the U.S. housing finance system and directs its recommendations to federal bodies such as the Financial Stability Oversight Council, Treasury and the Federal Reserve, not to New York City government. To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.
- 2026-11-09 [Built to Last: Designing a Financially Sustainable, Long-Term Operating Model to Maintain the Nation’s Aging Housing Stock](https://www.furmancenter.org/publication/operational-sustainability-aging-housing-stock/)
  - automated triage suggests ruling out (not nyc government): The white paper is a national analysis whose policy considerations are addressed to local, state and federal governments in general, not to New York City government, and New York City is mentioned only in passing. To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.
- 2026-10-13 [Delays, Discretion, and Denials: State Legislative Reforms to Local Land Use Processes](https://www.furmancenter.org/publication/state-land-use-process-reforms-housing-delays/)
  - automated triage suggests ruling out (not nyc government): The brief surveys state legislative reforms across many states and offers considerations to state policymakers, with no recommendations addressed to New York City government. To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.
- 2026-10-13 [The Builder’s Remedy: Key Considerations for Enforcing Pro-Housing Policies](https://www.furmancenter.org/publication/builders-remedy-pro-housing-policy-enforcement/)
  - automated triage suggests ruling out (not nyc government): The brief reviews builder's remedy policies in eight other states and offers considerations for states weighing such a policy; it is not substantially about New York City and addresses no recommendations to city agencies, the mayor or the City Council. To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.
- 2026-10-13 [State-Level Reforms to Local Land Use Planning: Strategies for Addressing Housing Needs](https://www.furmancenter.org/publication/state-land-use-planning-housing-reforms/)
  - automated triage suggests ruling out (not nyc government): The brief reviews state-level land use planning reforms in other states and offers considerations to state policymakers; it is not substantially about New York City and makes no recommendations to New York City government. To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.
- 2026-05-29 [Tackling Homelessness in all its Complexity](https://www.furmancenter.org/publication/tackling-homelessness-in-all-its-complexity/)
  - automated triage suggests ruling out (not a report): The text is a first-person essay ("After three years leading the nation's largest homeless services agency, I believe...") that offers general reflections and themes rather than a report with findings and formal recommendations to New York City government, so it reads as commentary. To confirm, move the entry from data/outside_triage.json to data/outside_no_recs.json.
- 2026-04-30 [The Impact of Natural Disasters on Rental Markets: Heterogeneous Effects, Rental Subsidies, and Equity in Disaster Recovery](https://www.furmancenter.org/publication/the-impact-of-natural-disasters-on-rental-markets-heterogeneous-effects-rental-subsidies-and-equity-in-disaster-recovery/)
  - automated drafting could not judge it from the text it could fetch: only 1213 characters of text could be fetched

## Center for an Urban Future (2)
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
