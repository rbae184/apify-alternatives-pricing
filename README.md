# Apify alternatives: is a $19-a-month page-to-Markdown API enough, who still needs proxies and datasets, and how do you price the switch? (full plan table)

Firecrawl covers the Apify job most teams actually have: send a URL, get clean Markdown or structured JSON back for a model. It charges **1 credit per page**, failed requests are not billed, the free tier gives **1,000 credits a month without a card**, and Hobby is **$19/month, or $16/month billed yearly**. If your scraping only works with residential proxies against Amazon or LinkedIn, or you want pre-collected datasets, it is the wrong tool, and the comparison tables below name what to use instead.

> **Quick pick:** one endpoint for page-to-Markdown, no actors to vet, no proxy bandwidth on the invoice. Start on the free 1,000 credits, then move to Hobby at $19/month once you pass about 1,000 pages a month.
> 👉 [See Firecrawl's current plans and free allowance](https://firecrawl.link/frvps)

## Why people started looking for Apify alternatives in the first place

Apify's list prices are not the sore point. Starter is $19/month, Scale $199, Business $999. The bill gets hard to forecast because of what sits on top: many Store actors add per-event or per-result charges, platform usage is metered in compute units ($0.20 each on Free and Starter, dropping to $0.13 on higher plans), residential proxy traffic runs about $8/GB, and storage is billed separately. Prepaid usage you don't burn by the end of the billing cycle expires.

Two runs of the same job can land on different totals, because memory and runtime move the compute-unit count. A web designer reviewing Apify on G2 in January 2026 put it plainly: "the pricing can become expensive when you run scrapers at scale." The free tier is $5 of monthly usage that doesn't roll over.

The second complaint is reliability. The Store lists 87,000+ actors, most built by independent developers, so maintenance and pricing vary from one to the next. A front-end developer on G2 in August 2026 described a popular actor breaking after an update and the pipeline failing quietly until something downstream errored. Each new site means vetting a new actor.

Speed matters too if you're feeding an agent rather than running a nightly batch. In a July 7–8, 2026 test, Apify's `ai-web-scraper` actor took 27 to 101 seconds per page.

One claim you'll see repeated: that Apify retired its rental Actor pricing model on October 1, 2026 and is moving the remaining rental Actors to usage-based pricing. That comes from a single competitor blog citing Apify's docs. I couldn't confirm it against Apify's own pages, so don't plan a migration around it.

## Firecrawl's full plan lineup

Six tiers, all of them self-serve except Enterprise. The monthly price is the list price; the yearly figure is what the same plan works out to per month when you pay for a year up front.

| Plan | Price | Concurrent browsers and rate limits | Start |
| --- | --- | --- | --- |
| **Free** | $0 | 2 browsers; 10 req/min on /scrape, /map, /search; 2 req/min on /crawl and /agent | [Open the free plan](https://firecrawl.link/frvps) |
| **Hobby** | $19/mo, or $16/mo billed yearly | 5 browsers; 100 req/min on /scrape; 20 req/min on /crawl | [Start Hobby at $19/mo](https://firecrawl.link/frvps) |
| **Standard** | $99/mo, or $83/mo billed yearly | 25 browsers; 500 req/min on /scrape; 100 req/min on /crawl | [Compare Standard](https://firecrawl.link/frvps) |
| **Growth** | $399/mo, or $333/mo billed yearly | 50 browsers; 5,000 req/min on /scrape; 1,000 req/min on /crawl | [See the Growth tier](https://firecrawl.link/frvps) |
| **Scale** | $749/mo, or $599/mo billed yearly | 100 browsers; 10,000 req/min on /scrape; 2,000 req/min on /crawl | [Check the Scale tier](https://firecrawl.link/frvps) |
| **Enterprise** | Custom | Custom limits, SOC 2 Type II, zero data retention, static egress IPs | [Ask about Enterprise](https://firecrawl.link/frvps) |

Three details the pricing table doesn't shout about:

**Rate limits are the real upgrade reason.** Every paid tier shares one credit balance between searches and scraped pages, and you can top up in $5 increments with a monthly cap you set, or switch pay-as-you-go off entirely. What changes between Hobby and Standard is not just volume but throughput: 100 requests a minute versus 500. If your app fires concurrent scrapes on user input, Hobby throttles you before your credits run out.

**Queued jobs.** Free, Hobby and Standard cap the queue at 50,000 jobs. Growth doubles it to 100,000, Scale goes to 200,000+.

**Annual billing is a real discount, not a teaser.** Hobby drops from $19 to $16 per month, Standard from $99 to $83, Growth from $399 to $333, Scale from $749 to $599. On Hobby that's about $36 a year. I found no published refund window, so treat the yearly commitment as a commitment and test on the free tier first.

## What a credit actually buys, including the crawl limit most people misread

Credits are charged per unit of work, not per compute second:

- **/scrape**: 1 credit per page, returning HTML, Markdown, JSON, a screenshot, or parsed fields for supported sites such as Google and Amazon. Runs synchronously, asynchronously, or in batches.
- **/crawl**: 1 credit per page, following links from a starting URL, up to a default 10,000 pages. Always asynchronous.
- **/map**: 1 credit per call, listing URLs on a page and in the site's top-level sitemap, up to 147,000, without fetching content.
- **/search**: 2 credits per 10 results, rounded up. Scraping the results adds the per-page cost on top.
- **/agent**: the autonomous research agent, 5 free runs a day, usage-based after that.
- **Interact**: an interactive browser sandbox at 2 credits per browser minute for code-only sessions and 7 with a prompt, one minute minimum.

Failed requests are free, which changes how you should think about retries. On a per-compute model a retry costs money whether or not it works.

Here's the one that saves people from a bad first invoice: omitting `limit` on a crawl does **not** reserve 10,000 credits. The pre-flight check uses 1 credit, the default limit stays at 10,000 if your balance allows it, and pages are billed as they're processed. If the check fails, Firecrawl tries to lower the limit to your remaining balance before returning a 402. Set `limit` explicitly anyway when you know the site's size.

Worked example for a search-driven pipeline: 50 queries returning 10 results each is 100 credits for the searches (2 credits per 10 results, times 50), and if you scrape every result page that's another 500 credits. Round it to 600 credits for 500 pages of content plus the SERPs, against 1,000 free credits a month.

Ask for the JSON format rather than Markdown and you pay extra credits per page on top of the base rate, so a structured-extraction pipeline costs meaningfully more than a plain text one.

👉 [Test your page count against the free 1,000 credits](https://firecrawl.link/frvps)

## Where Firecrawl is the wrong choice

This is the part most "alternatives" lists skip. Firecrawl has no residential proxy network, no mobile proxies, no site-specific pre-built templates, no pre-collected datasets, and no historical web archive. It's an extraction API, not a data platform.

| If you need | Firecrawl | Where that exists |
| --- | --- | --- |
| Maintained scrapers for named sites (Amazon, LinkedIn, Instagram, TikTok) | Not offered | Bright Data ships 1,400+ scrapers it writes and maintains itself; Oxylabs runs dedicated `/v1/scrape/{target}` parsers for Google, Amazon, YouTube, Walmart, eBay, Etsy and Best Buy |
| Residential or mobile IP pools | Not offered | Bright Data (400M+ IPs across 195 countries, residential around $8/GB) and Oxylabs (175M+ IPs) sell proxy networks separately |
| Ready-made datasets | Not offered | Bright Data Datasets, with a $250 minimum order |
| Page snapshots from past dates | Not offered | Bright Data Web Archive, around $0.20 per 1,000 pages for the last 24 hours and $1 per 1,000 for older snapshots |
| A hosted browser you drive yourself | Yes, over CDP | Bright Data's Browser API hands Playwright and Puppeteer a `wss://` endpoint and Selenium a WebDriver endpoint |

That last row is worth pausing on. Apify's browser Actors run inside Apify's containers and expose no endpoint you can connect to. Firecrawl gives you remote browser access over CDP, which matters if you already have Playwright scripts and just want somewhere to run them without managing Chrome.

If most of your targets are hard-protected sites, budget for a proxy vendor alongside Firecrawl rather than instead of it. Teams that need a pure unblocking layer under their own parser tend to end up on ScraperAPI ($49/month, or $44 annual, for 100,000 requests with a 7-day trial) or ScrapingBee, whose credit cost per request depends on options: 10 credits for a residential proxy without JS rendering, 25 with it, 75 for a stealth proxy.

## Comparing the bills: units matter more than headline prices

The four models below charge for different things, so a straight "who's cheaper" answer depends on your shape of work.

**Firecrawl: per page.** 1 credit per page on scrape and crawl, 2 credits per 10 search results, failures free. Predictable if you know your page count.

**Apify: per compute unit plus extras.** $0.20 per compute unit on Free and Starter, down to $0.13, plus ~$8/GB residential proxy, plus storage, plus per-event actor fees on many Store actors. Predictable only if you've measured runtime and memory for your specific actor.

**Bright Data: per 1,000 records.** $1.50 per 1,000 records, free tier 5,000 records a month. If a listing page yields 20 records, $1.50 buys 50 pages of extraction, which is about 3 cents a page. That's more than Firecrawl's per-page rate, and it buys you the unblocking and the maintained scraper that Firecrawl doesn't have.

**Zyte: per successful response, priced by difficulty.** $0.13 to $1.27 per 1,000 HTTP requests, $1.01 to $16.08 per 1,000 browser-rendered requests. The cheap browser tier is the easy sites; hard targets cost several times more. $5 of credit lasts 30 days.

The practical difference between Firecrawl and Apify isn't the total. It's that one invoice line moves with page count and the other moves with runtime, memory, proxy gigabytes and whichever actor you picked.

## What the reviews actually say

Firecrawl's G2 presence is one review, at 4.5/5. The reviewer highlighted a clean dashboard, clear documentation, and an API that can be white-labelled. One review is not a reputation, and any listicle quoting "users love it" is working with the same single data point.

For scale: Bright Data holds 4.7 on G2 across 340+ reviews, and Octoparse holds 4.7 on Capterra across 106. Those sample sizes are the comparison, not the star ratings. What you can verify yourself before paying is the documentation and the open-source repo, which is a better use of an afternoon than reading ratings.

## Moving an Apify pipeline over

The migration is smaller than the actor marketplace makes it look, because most Apify jobs are one of two shapes.

**A single-page actor** becomes one HTTP request to `/scrape` with a URL and your output format. If you were relying on an actor's parsed output for Amazon or Google, `/scrape` returns parsed data for supported sites, otherwise you take Markdown and parse it, or pass a JSON schema and get structured fields back.

**A site-wide actor** becomes `/crawl` with an explicit `limit`. It's asynchronous, so you poll or take the signed webhook callback. Use `/map` first to see how many URLs exist before committing credits.

Scheduling moves to your side. Apify runs the cron for you; with Firecrawl you keep your own scheduler and call the API. That's a small amount of code and one less metered layer.

Self-hosting is on the table: the main repo is open source (AGPL-3.0), there's an official MCP server for agent frameworks, and the cloud adds features like zero data retention, PII redaction, API-key IP allowlists and static egress IPs.

## FAQ

**Is 1,000 free credits a month enough to judge it?**
It covers about 1,000 pages, which is enough to run your real pipeline on your real targets for a week and count what you'd need. It is not enough for a nightly crawl of a mid-size site.

**How do I estimate the monthly bill?**
Pages per month on scrape and crawl at 1 credit each, plus 2 credits per 10 search results if you use `/search`, plus the JSON or PDF option surcharges, minus failures. Compare that number to the credit allowance of each tier, and remember extra credits are sold in $5 increments with a cap you control.

**Can I self-host it?**
Yes. The main repo is open source. The hosted product adds compliance and network features you'd otherwise build yourself.

**Does it handle JavaScript-heavy sites?**
It renders pages before extraction, so yes for normal SPAs. What it won't do is rotate residential IPs when a target decides to block you. Heavily protected sites need a proxy vendor underneath.

**What breaks first when I leave Apify?**
Actor inputs and output shapes. Map each actor's input schema onto request parameters, decide whether you want Markdown or a JSON schema for the output, and move your scheduling out. Teams pulling from ten platforms into ten actors are the ones who feel it most, because they're replacing ten contracts with one.

## How to decide

- **Your pipeline ends in an LLM and needs pages as Markdown or JSON:** Firecrawl. Free 1,000 credits, then Hobby at $19/month, and only move up when rate limits rather than credits become the constraint.
- **Your targets fight back at volume, or you need ready-made datasets and historical snapshots:** Bright Data or Oxylabs. Budget the proxy layer as a separate line item.
- **Nobody on the team writes code:** Octoparse. Desktop and cloud point-and-click, 500+ templates, $83/month or $69/month billed yearly, free tier of 10 tasks.
- **You have your own parser and only need to stop getting blocked:** ScraperAPI or ScrapingBee. Narrow tools, narrow bills.

Before you pay for anything, count your pages for a month from your existing logs, and check which endpoint dominates your usage. If it's `/agent`, note that only 5 runs a day are free and the rest is usage-based, so a free tier test tells you less than a scrape test would. If it's `/scrape` at more than 100 requests a minute, Hobby's rate limit decides your tier before your credit count does.

👉 [Start on Firecrawl's free 1,000 credits and check the plan that matches your page count](https://firecrawl.link/frvps)
