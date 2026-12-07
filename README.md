# Cheapest social media scraper API: per call or per result, what 1,000 profiles cost, and who wins on X (full plan table)

The cheapest social media scraper API depends on the unit printed on the invoice. Sorsa sells X tweets from $0.014 per 1,000. LurkAPI's $39 pack works out to $0.93 per 1,000 profile lookups, dropping to $0.59 on its $295 pack. Bright Data charges $1.50 per 1,000 records on pay as you go. Three numbers, three different units: tweets, profile lookups, records.

That mismatch is why the same vendor can appear at $1.50 in one comparison and $14 in another. Below are the full Social Fetch price list as published, the credit multipliers that quietly double or triple a bill, the failure and expiry rules that decide what you actually pay, and a straight answer on when a different vendor is the better buy.

> **If you just want the lowest first payment:** Social Fetch starts at a $14 one-time pack (1,000 credits), or $29/month for 18,000 credits ($1.61 per 1,000). Signup includes 100 free credits, no card. It covers roughly 25 to 26 platforms on one key and ships an MCP server. 👉 [Get 100 free credits and see the $14 pack](https://socialfetch.dev/r/cash20)

## Every Social Fetch pack and plan, with the per-1,000 math

Packs are one-time purchases and the credits never expire. Monthly plans include a credit allowance each month, with 1 seat on Starter, 5 on Growth and 25 on Scale; extra seats cost $5/month on Growth and Scale. All prices in USD.

| Option | Credits | Price | Per 1,000 credits | Get it |
| --- | --- | --- | --- | --- |
| Starter pack (one-time) | 1,000 | $14 | $14.00 | [Buy the $14 pack](https://socialfetch.dev/r/cash20) |
| Project pack (one-time) | 5,000 | $29 | $5.80 | [Buy the $29 pack](https://socialfetch.dev/r/cash20) |
| Growth pack (one-time) | 25,000 | $59 | $2.36 | [Buy the $59 pack](https://socialfetch.dev/r/cash20) |
| Scale pack (one-time) | 230,000 | $379 | $1.64 | [Buy the $379 pack](https://socialfetch.dev/r/cash20) |
| Starter monthly | 18,000 / month | $29 / month | $1.61 | [Start the $29 monthly plan](https://socialfetch.dev/r/cash20) |
| Growth monthly | 50,000 / month | $79 / month | $1.58 | [Start the $79 monthly plan](https://socialfetch.dev/r/cash20) |
| Scale monthly | 150,000 / month | $225 / month | $1.50 | [Start the $225 monthly plan](https://socialfetch.dev/r/cash20) |

Annual billing is the cheapest route if you already know you will stay:

| Plan | Annual price | Credits a year | Effective per 1,000 | Get it |
| --- | --- | --- | --- | --- |
| Starter annual | $310 | 216,000 | about $1.44 | [See annual pricing](https://socialfetch.dev/r/cash20) |
| Growth annual | $850 | 600,000 | about $1.42 | [See annual pricing](https://socialfetch.dev/r/cash20) |
| Scale annual | $2,430 | 1,800,000 | $1.35 | [See annual pricing](https://socialfetch.dev/r/cash20) |

Two footnotes the page states plainly: there is no contractual SLA (uptime is published on the vendor's reliability page), and `GET /v1/whoami` and `GET /v1/balance` are free while everything metered returns `402 insufficient_credits` when the balance hits zero.

## The $29 line appears twice, and one of them is 3.6x better

Spend $29 once on the Project pack and you get 5,000 credits. Spend $29 a month on Starter and you get 18,000 credits a month. Same money, 3.6 times the credits, but the monthly allowance does not roll over the way pack credits do.

The decision rule that follows: if you expect to burn more than about 2,000 credits in a month, take the $29 monthly plan over packs. Two $14 packs cost $28 and buy 2,000 credits; $29 a month buys 18,000. Paying $14 for 1,000 credits only makes sense as a test purchase, which is clearly what that tier is for.

Stay on packs when your usage is genuinely lumpy. A $59 Growth pack holds 25,000 credits that never expire, so at 10,000 credits a month it covers two and a half months and a quiet month costs nothing. Monthly plans do the opposite: you pay whether or not the job runs.

👉 [Compare the $29 pack against the $29 monthly plan](https://socialfetch.dev/r/cash20)

## Why the cheapest social media scraper API looks different in every article

A "credit" is not a call. Almost every vendor on this list prices some endpoints at a multiple, and the headline per-1,000 figure is calculated on the cheapest one.

- **LurkAPI** charges one credit on 83 of its 92 endpoints, but a LinkedIn profile URL costs 5 credits, Meta Ad Library search costs 3 and Instagram post comments cost 3. Its $0.93 headline becomes $4.65 per 1,000 LinkedIn profile URLs.
- **crawlfeed** bills Snapchat, LinkedIn and Telegram at 2 credits, a TikTok transcript at 10, a TikTok audience lookup at 26, and summaries at 4 to 13. Adding `fresh=true` to skip the cache doubles the price, while a cached response costs the same as a fresh fetch without the flag.
- **ScrapeField** charges 3 credits per profile, so its $2.34 per 1,000 credits is about $7.02 per 1,000 Instagram profiles. ScrapeCreators, SocialCrawl and Social Fetch charge 1 credit for the equivalent call.
- **Bright Data** bills per delivered record. One profile is one record; a page of 15 posts is 15 records. Jobs that run past a minute turn into snapshots you collect later.
- **Apify** is two layers: a platform plan plus a separate price set by each actor's author, sometimes per event and sometimes by compute, transfer and proxies.
- **Xpoz** charges 12 credits per query regardless of how many rows come back, which is cheap for a broad search and expensive for a single lookup.
- **Sorsa** bills per request, and one request returns up to 100 tweets, 100 profiles or 200 followers. Brilliant per tweet, wasteful if you need one profile.

Social Fetch sits in the same trap. Each endpoint carries its own credit cost, published on that endpoint's docs page and returned in `meta.creditsCharged` on every response. So $1.50 per 1,000 credits is not $1.50 per 1,000 of anything until you know which endpoints you will call. The vendor does publish a full endpoint list with those costs, which is the document to read before you pick a pack size.

The comparison worth running: cost per 1,000 usable records for your actual mix of calls, not the per-1,000-calls number in a headline.

## What a failed call and an expired credit cost you

Failure rules differ more than prices do, and they decide a real monthly bill.

| Vendor | Failed or empty call |
| --- | --- |
| crawlfeed | Platform errors, timeouts, its own rate limits and invalid requests are refunded automatically, never billed |
| Bright Data | Success-only billing, no charge for failed deliveries |
| Social Fetch | A lookup that completes with `not_found`, `private` or `restricted` still costs credits, because it returns a 200 rather than an error |
| ScrapeCreators | Stated endpoint by endpoint, and some empty answers are charged |
| ScrapeField | Nothing charged on any endpoint, including a profile that does not exist |
| SocialCrawl | Credits refunded on a 502 or 503 |

Social Fetch's `not_found` rule deserves attention if you enrich a list of handles you have not cleaned. Ten thousand lookups where 3,000 accounts are private or deleted still bills 10,000 credits. A third-party comparison also reports that failed lookups and 503s are not charged, which is consistent with the `not_found` distinction but worth confirming with the vendor before you build a budget on it.

Expiry works the same way. LurkAPI's credits never expire, which is why a $39 pack at $0.93 per 1,000 (roughly 42,000 calls) lasts about four months at 10,000 calls a month. EnsembleData sells daily units that reset at 00:00 UTC, so a day you skip is a day you paid for. Social Fetch packs never expire; monthly plan credits are monthly.

## Where Social Fetch is not the cheapest

Per 1,000 credits at volume, it loses to several vendors. Its cheapest published rate is $1.35 on annual Scale, $1.50 on monthly Scale and $1.64 on the $379 pack. ScrapeCreators goes from $1.88 on its $47 pack to $0.99 on its $497 pack. LurkAPI goes from $0.93 to $0.59. crawlfeed's $349 pack is $2.33 per 1,000 calls. On X alone, Sorsa's $0.014 per 1,000 tweets is not close.

| Service | Billing unit | Entry cost | Rate at volume | Where it wins |
| --- | --- | --- | --- | --- |
| Social Fetch | Credit, per endpoint | $14 pack; $29/mo for 18,000 credits | $1.35 per 1,000 credits (annual Scale) | Lowest first payment, widest platform mix on one key, MCP server |
| Sorsa | Per request (up to 100 tweets) | 100 free requests | $0.014 per 1,000 tweets | Pure X work, 20 requests/second on every plan |
| LurkAPI | Credit (1 on 83 of 92 endpoints) | $39 pack | $0.93 to $0.59 | 16 platforms, credits never expire |
| ScrapeCreators | Credit | $47 pack | $1.88 to $0.99 | Cheapest large-pack Instagram and TikTok |
| Bright Data | Delivered record | Pay as you go, 5,000 records/month free | $1.50, $1.30 above the $499 plan | Success-only billing, records landing in your own storage |
| crawlfeed | Credit with multipliers | $19 pack | $7.60 to $2.33 | Automatic refunds on failed calls |
| Apify | Platform plan plus per-actor pricing | $19/month Starter | About $2.30 per 1,000 Instagram profiles | No-code scheduled runs, an actor for almost anything |
| EnsembleData | Daily units | $100/month | $2.22 TikTok to $6.67 Instagram | Steady daily volume on one platform |

Speed numbers in this space need a warning label. Two of the most-cited comparisons are written by vendors that rank their own products first (LurkAPI's says so, and ScrapeField's does too), and both publish their own latency as a selling point. The independent figures available are AIMultiple's tests: an average of 10.9 seconds for Apify and 58 seconds for Bright Data. Social Fetch's roughly 3.2 seconds is its own 90-day average, not a third-party measurement.

Platform counts need the same caution. Third-party comparisons put Social Fetch at about 25 to 26 platforms, while a directory listing supplied by the vendor claims 80+. Read the endpoint list before you assume your platform is covered.

## Which one to buy at your volume

**A few hundred calls, X only.** Sorsa. Its 100 free requests cover up to 10,000 tweets, and nothing else comes close per tweet. If you need profiles from six other networks next week, this is the wrong tool.

**1,000 to 5,000 credits, mixed platforms.** Start with the Social Fetch $14 pack or the 100 free credits. It is the smallest first payment in the table above, and you get one key across the platform list plus an MCP server if an agent is doing the calling. 👉 [Start on the free credits, then the $14 pack](https://socialfetch.dev/r/cash20)

**Tens of thousands a month.** Compare three things: Social Fetch's $79 and $225 monthly plans, ScrapeCreators at $0.99 on the $497 pack, and LurkAPI at $0.59 on the $295 pack. The last two win on unit price; Social Fetch wins if your platform mix is broad and you want to keep the commitment under $100 while you find out.

**Hundreds of thousands and up.** Bright Data at $1.30 above the $499 plan, with success-only billing and records landing in your own storage. crawlfeed's $349 pack is the prepaid alternative if you would rather not carry a monthly contract.

**Transcripts, comments or any operation-heavy mix.** Do the multiplication before you buy anything. A TikTok transcript at 10 credits per call turns a $59 pack into 2,500 transcripts, not 25,000.

## The legal line, in two sentences

US courts have been receptive to scraping public pages: the Ninth Circuit held in hiQ Labs v. LinkedIn that it is likely not access "without authorization" under the Computer Fraud and Abuse Act, and in May 2024 a federal court dismissed X's suit against Bright Data over public posts. That covers data visible before a login wall, and it says nothing about platform terms of service or GDPR obligations once you store personal data, so treat it as a boundary rather than a permission slip.

## FAQ

**How many free credits does Social Fetch give?** 100 on signup with no card required, plus 250 more if you save a card (nothing is charged).

**Do the credits expire?** Pack credits never expire. Monthly plan credits are per month.

**Is it billed per call or per result?** Per credit, and each endpoint has its own credit cost, shown on the endpoint's docs page and returned in `meta.creditsCharged`. A lookup that completes with `not_found`, `private` or `restricted` still costs credits.

**Who is cheapest on X?** Sorsa, from $0.014 per 1,000 tweets, billed per request with up to 100 tweets per request. The official X API charges $5.00 per 1,000 posts and $10.00 per 1,000 profiles.

**Is the $14 pack enough to evaluate?** 1,000 credits is enough to run your real target URLs if most of your endpoints cost one credit. Spend the 100 free credits first and read the `credits_used` value on each response before buying anything larger.

**Can a team share one balance?** Yes. Workspaces share one balance and one bill, with 1 seat on Starter, 5 on Growth and 25 on Scale, and extra seats at $5/month on the two larger plans.

## Final rules

| Your situation | Buy |
| --- | --- |
| Testing one key across many platforms | Social Fetch $14 pack, after the 100 free credits |
| More than 2,000 credits a month, steady | Social Fetch $29 monthly plan (18,000 credits) |
| Sporadic projects, no monthly bill | Social Fetch $59 pack, 25,000 credits that never expire |
| Pure X scraping at volume | Sorsa |
| Cheapest large-pack Instagram or TikTok | ScrapeCreators |
| Records in your own warehouse, no charge for failures | Bright Data |

Two things to confirm before you pay anyone. First, whether your specific endpoints cost one credit or several, which decides whether a per-1,000-credits rate means anything for your workload. Second, whether empty or failed lookups are billed, which decides whether a 40% hit rate on a stale handle list doubles your real cost.

👉 [Check the current Social Fetch packs and plans](https://socialfetch.dev/r/cash20)
