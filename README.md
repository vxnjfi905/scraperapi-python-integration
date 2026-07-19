# How to Use ScraperAPI With Python: Step-by-Step From Signup to Your First Scrape — API Endpoint, SDK, Proxy Port, Scrapy Integration, and Async Explained (With Plan Breakdown and Latest Discount Codes)

If you've ever tried to scrape a modern website with plain Python `requests`, you already know the shape of the pain. One day your script works, the next morning every request comes back with a 403. Then you rotate proxies and half of them are dead. Then you add a headless browser and your laptop fan sounds like a small aircraft. Then a CAPTCHA shows up and your pipeline quietly stops collecting data while you sleep.

That's the gap ScraperAPI is built to fill. Instead of running your own proxy fleet, browser farm, and CAPTCHA solver, you send a URL to a single endpoint and let someone else handle the messy infrastructure. The trick is wiring it into Python correctly — and not getting blindsided by how the credit system actually works. This guide walks through every integration method I could verify from the official docs, plus the pricing math that most tutorials conveniently skip. You can sign up and follow along 👉 [here](https://www.scraperapi.com/?fp_ref=coupons).

## What ScraperAPI Actually Does (and What It Doesn't)

ScraperAPI is a proxy-rendering API. You hand it a target URL, optionally flip some flags (`render`, `premium`, `country_code`, `session_number`), and it returns HTML — or parsed JSON, if you use one of its structured data endpoints for sites like Amazon, Google, Walmart, eBay, or Redfin. Behind the scenes it rotates through a large proxy pool, runs headless Chromium when you ask for JavaScript rendering, retries failed requests for up to 60 seconds, and only charges you for successful (200/404) responses.

What it is **not** is a hosted scraping platform. There's no scheduling, no dataset storage, no workflow automation, no pre-built spiders for arbitrary sites. You own the scraper logic, the parsing, the storage, and the cron job. ScraperAPI owns the proxy layer. That distinction matters when you're choosing between this and a heavier tool like Apify or Bright Data — but for a Python developer who already has working code that just keeps getting blocked, it's exactly the right shape of solution.

The company was founded in 2018 by Daniel Ni, bootstrapped to roughly $3M in revenue and 10,000 customers, and was acquired by SaaS.group in 2020. As of 2026 it advertises being trusted by over 10,000 brands and offers a 99.9% uptime guarantee on all plans.

## Step 1: Sign Up and Grab Your API Key

Everything in this article starts with an API key. ScraperAPI offers a free tier of 1,000 API credits per month (5 concurrent threads) plus a 7-day trial that bumps you up to 5,000 credits — no credit card required. That's enough runway to actually test against your real target site before you commit to a paid plan.

Once you register, head to the Dashboard. Your API key appears in multiple places there. Keep it private; if it leaks, you can regenerate it from the same screen. The full signup flow lives 👉 [here](https://www.scraperapi.com/?fp_ref=coupons).

## Method 1: The API Endpoint (Plain `requests`, No Dependencies)

The most transparent way to use ScraperAPI is to hit its HTTP endpoint directly with `requests`. There's nothing to install beyond `requests` itself, and you can see exactly what's being sent.

python
import requests
from urllib.parse import urlencode

API_KEY = 'YOUR_API_KEY'
list_of_urls = [
    'http://quotes.toscrape.com/page/1/',
    'http://quotes.toscrape.com/page/2/',
]

for url in list_of_urls:
    params = {'api_key': API_KEY, 'url': url}
    response = requests.get(
        'http://api.scraperapi.com/',
        params=urlencode(params)
    )
    print(response.text)


A few things worth knowing about this mode:

- **Timeouts**: ScraperAPI will retry with a different proxy/header combination for up to 60 seconds before returning a 500. Set your client timeout to at least 60 seconds, or leave it unset.
- **SSL**: When you eventually switch to proxy mode, you'll need `verify=False`. With the API endpoint mode that's not necessary.
- **Request size**: There's a 2 MB cap per request. Fine for HTML, not fine for scraping large PDFs or images directly through the API.

This is the right method when you want zero magic — when something breaks, you can read the request and the response and understand what happened.

## Method 2: The Python SDK (The Cleanest Option)

If you'd rather not write the URL-encoding boilerplate, ScraperAPI maintains an official Python SDK. Install it:

bash
pip install scraperapi-sdk


Then a basic scrape is three lines:

python
from scraperapi_sdk import ScraperAPIClient

client = ScraperAPIClient('YOUR_API_KEY')
content = client.get('https://example.com/')
print(content)


The SDK wins on two counts. First, **retries are built in** — the default is 3 retries, and you can override it (`retry=5`). When you used the raw API endpoint above, you had to write that retry loop yourself. Second, **parameters are first-class**:

python
# JavaScript rendering
content = client.get('https://example.com/', params={'render': True})

# Premium residential proxies + JS rendering (25 credits)
content = client.get(
    'https://example.com/',
    params={'render': True, 'premium': True}
)

# Country geotargeting (no extra credit cost)
content = client.get(
    'https://example.com/',
    params={'country_code': 'us'}
)


The SDK also exposes structured-data helpers that return parsed JSON instead of HTML — handy for Amazon, Google, eBay, Walmart, and Redfin:

python
# Amazon product by ASIN
result = client.amazon.product('B0CHVR5K7C')

# Google SERP
result = client.google.search('wireless mouse')

# Walmart search
result = client.walmart.search('hoodie')


These structured endpoints cost more credits than a raw request (Amazon is 5 credits, Google SERP is 25), but they save you from writing and maintaining a parser. For small teams without a lot of engineering bandwidth, that trade is usually worth it. For teams scraping at high scale, the per-request credit premium is harder to justify and a custom parser becomes cheaper.

If you prefer the response object instead of the content string, use `make_request`:

python
response = client.make_request(
    url='https://example.com/',
    headers={'Content-Type': 'application/json'}
)
# response is <Response [200]>


And there's a typed exception to catch:

python
from scraperapi_sdk import ScraperAPIClient
from scraperapi_sdk.exceptions import ScraperAPIException

client = ScraperAPIClient(api_key='YOUR_API_KEY')
try:
    result = client.get('https://example.com/')
except ScraperAPIException as e:
    print(e.original_exception)


This is the method I'd reach for by default. The code reads cleanly, the retry logic is handled, and the structured-data methods are right there when you need them. You can grab the SDK and try it against your own targets 👉 [here](https://www.scraperapi.com/?fp_ref=coupons).

## Method 3: The Proxy Port (Drop-In for Existing Proxy Code)

If you already have a Python codebase that uses proxies — say, a Scrapy project with a `proxies` dict — ScraperAPI exposes a standard HTTP proxy front-end. You don't change your request logic at all; you just point the proxy at ScraperAPI.

The username is always `scraperapi` and the password is your API key:

python
import requests

proxies = {
    'http': 'http://scraperapi:YOUR_API_KEY@proxy-server.scraperapi.com:8001'
}

r = requests.get(
    'https://www.example.com',
    proxies=proxies,
    verify=False  # required in proxy mode
)
print(r.text)


To enable extra features in proxy mode, you append parameters to the **username**, separated by dots. So JavaScript rendering + US geotargeting looks like this:

python
proxies = {
    'http': 'http://scraperapi.render=true.country_code=us:YOUR_API_KEY@proxy-server.scraperapi.com:8001'
}


The two important caveats: you must disable SSL verification (`verify=False` in `requests`), and you should manually trust ScraperAPI's CA certificate if you'd rather keep SSL verification on. The official docs walk through installing that certificate on Windows, macOS, and Linux.

This is the method to pick when migrating an existing proxy-based scraper. You're not rewriting anything — you're swapping one proxy string for another.

## Method 4: Scrapy Integration

If you're running Scrapy spiders, ScraperAPI gives you three ways in. The simplest is the SDK's `scrapyGet` helper, which formats a URL for a Scrapy `Request`:

python
import scrapy
from scraperapi_sdk import ScraperAPIClient

client = ScraperAPIClient('YOUR_API_KEY')

class QuotesSpider(scrapy.Spider):
    name = 'quotes'

    def start_requests(self):
        urls = [
            'https://quotes.toscrape.com/page/1/',
            'https://quotes.toscrape.com/page/2/',
        ]
        for url in urls:
            yield scrapy.Request(
                url=client.scrapyGet(url, render=True),
                callback=self.parse
            )


You can also use the API endpoint method (build the URL yourself with `urlencode`) or the proxy port method (set the `proxy` key in the request's `meta` dict). All three work; the SDK is the least typing.

Then there are a few `settings.py` tweaks that genuinely matter:

python
# settings.py
ROBOTSTXT_OBEY = False          # otherwise Scrapy fetches robots.txt through the API
CONCURRENT_REQUESTS = 20        # match this to your plan's thread cap
RETRY_TIMES = 3                 # the API returns 500 on failure; retry handles it
# DOWNLOAD_DELAY                # leave disabled — unnecessary with ScraperAPI
# RANDOMIZE_DOWNLOAD_DELAY      # same


`CONCURRENT_REQUESTS` is the one to set carefully. It should match the concurrent-thread cap of your plan (5 on Free, 20 on Hobby, 50 on Startup, 100 on Business, 200 on Scaling, 300 on Professional, 500 on Advanced/Enterprise). Set it higher than your plan allows and you'll get throttled; set it lower and you're leaving throughput on the table.

## Method 5: Async Scraping for Millions of Requests

For very high-volume jobs, ScraperAPI has an asynchronous API. You submit a job, get a request ID back, then poll (or get a webhook callback) for the result. The SDK exposes this through `ScraperAPIAsyncClient`:

python
from scraperapi_sdk import ScraperAPIAsyncClient, ScraperAPIException

client = ScraperAPIAsyncClient('YOUR_API_KEY')
request_id = None

try:
    job = client.create('https://example.com/')
    request_id = job.get('id')
except ScraperAPIException as e:
    print(e.original_exception)

if request_id:
    result = client.get(request_id)


You can pass a `webhook_url` to receive the result automatically instead of polling:

python
job = client.create(
    'https://example.com/',
    webhook_url='https://your-endpoint.com/webhook'
)


Or use `client.wait` to block until the result is ready, with sensible defaults (5-second cooldown, 10 retries):

python
result = client.wait(
    request_id,
    cooldown=5,
    max_retries=10,
    raise_for_exceeding_max_retries=False
)


The async client also supports the structured-data endpoints — `client.amazon.products([...])`, `client.google.search(...)`, etc. — so you can submit batches of Amazon ASINs or Google queries and collect results as they finish. This is the right mode when you're collecting millions of pages per day and you'd rather not hold thousands of long-polling HTTP connections open yourself.

## Handling Retries, Concurrency, and Errors Like a Grown-Up

Three patterns separate a hobby scraper from a production one.

**Retries.** ScraperAPI returns a 500 status code for failed requests and does **not** charge you for them. The official guidance is to retry at least 3 times — at that point, 99.9% of requests succeed unless the site itself is down. With the SDK this is built in. With the raw API endpoint you write the loop:

python
NUM_RETRIES = 3
for _ in range(NUM_RETRIES):
    try:
        response = requests.get(
            'http://api.scraperapi.com/',
            params=urlencode({'api_key': API_KEY, 'url': url})
        )
        if response.status_code in [200, 404]:
            break
    except requests.exceptions.ConnectionError:
        response = ''


**Concurrency.** Use `concurrent.futures.ThreadPoolExecutor` to spread requests across the threads your plan allows:

python
import concurrent.futures

NUM_THREADS = 20  # match to your plan

with concurrent.futures.ThreadPoolExecutor(max_workers=NUM_THREADS) as executor:
    executor.map(scrape_url, list_of_urls)


**Errors.** Catch `ScraperAPIException` from the SDK, or `requests.exceptions.ConnectionError` from the raw endpoint. Don't let one bad URL kill the whole batch. And remember: **404 responses consume credits**. ScraperAPI charges for both 200 and 404 status codes. If you're scraping a list of URLs that may have gone stale, that matters.

## Understanding the Credit Multiplier (The Part Most Tutorials Skip)

Here's where most "how to use ScraperAPI" guides stop, and where most users get burned. ScraperAPI bills on **API credits**, not requests. A plain request costs 1 credit, but harder requests cost more — sometimes much more — and the multipliers stack non-linearly.

| Request type | Credits per request |
|---|---|
| Standard request (no parameters) | 1 |
| `premium=true` (residential/mobile proxies) | 10 |
| `render=true` (JS rendering) | 10 |
| `screenshot=true` | 10 |
| `premium=true` + `render=true` | **25** (not 20) |
| `ultra_premium=true` | 30 |
| `ultra_premium=true` + `render=true` | **75** (not 40) |
| Cloudflare / Turnstile / Datadome / PerimeterX bypass | 10 |

And then there are **fixed domain multipliers** that apply automatically the moment ScraperAPI detects the domain:

| Domain | Credits per request |
|---|---|
| Amazon | 5 |
| Google / Bing SERP | 25 |
| LinkedIn | 30 |

Parameters that cost **zero** extra credits: `country_code`, `device_type`, `wait_for_selector`, `session_number`, `output_format`, `keep_headers`, `autoparse`.

The practical consequence: a Hobby plan that advertises "100,000 credits" can deliver anywhere from **1,333 actual requests** (ultra-premium + JS rendering on a protected site) to **100,000 requests** (plain HTML on an easy site). Same plan, 75× swing in real capacity. Run the math for your specific use case before committing.

The good news is ScraperAPI gives you tools to estimate cost before you commit. There's an in-dashboard Domain Multiplier lookup, an API Playground for testing URLs, and a programmatic endpoint at `https://api.scraperapi.com/account/urlcost?api_key=…&url=…&render=true` that returns the credit cost of a specific request. Every API response also includes a `sa-credit-cost` header showing exactly what that request consumed.

## Full Plan Comparison Table

Here are all the plans currently on the ScraperAPI pricing page, with everything verified from the official site and docs. Annual billing takes 10% off every paid plan. Pay-As-You-Go overage is available only on Scaling and above; on Hobby, Startup, and Business, exhausting credits forces an upgrade.

| Plan | Monthly Price | Annual (per month) | API Credits / Month | Concurrent Threads | Geotargeting | Pay-As-You-Go | Purchase |
|---|---|---|---|---|---|---|---|
| Free | $0 | — | 1,000 (5,000 during 7-day trial) | 5 | No | No |  [Get started free](https://www.scraperapi.com/?fp_ref=coupons) |
| Hobby | $49 | $44 | 100,000 | 20 | US & EU only | No |  [Choose Hobby](https://www.scraperapi.com/?fp_ref=coupons) |
| Startup | $149 | $134.10 | 1,000,000 | 50 | US & EU only | No |  [Choose Startup](https://www.scraperapi.com/?fp_ref=coupons) |
| Business | $299 | $269 | 3,000,000 | 100 | Country-level (50+ countries) | No |  [Choose Business](https://www.scraperapi.com/?fp_ref=coupons) |
| Scaling (Most popular) | $475 | $427 | 5,000,000 | 200 | Country-level | Yes |  [Choose Scaling](https://www.scraperapi.com/?fp_ref=coupons) |
| Professional | $975 | $877.50 | 10,500,000 | 300 | Country-level | Yes |  [Choose Professional](https://www.scraperapi.com/?fp_ref=coupons) |
| Advanced | $1,975 | $1,777.50 | 21,500,000 | 500 | Country-level | Yes |  [Choose Advanced](https://www.scraperapi.com/?fp_ref=coupons) |
| Enterprise | Custom | Custom | 22,000,000+ | 500+ | Country-level + dedicated | Yes |  [Contact sales](https://www.scraperapi.com/?fp_ref=coupons) |

Two plan features worth flagging that don't fit cleanly in a table cell: the Professional and Advanced tiers add **priority support** and **priority routing** respectively, and the Enterprise tier comes with a dedicated support team plus a shared Slack channel.

## Real Cost Calculation Examples

The headline credit count doesn't tell you what you'll actually pay per page. Here are two worked examples.

**Example 1: Hobby user scraping JS-rendered pages.** You're on Hobby ($49/month, 100,000 credits) and every page needs `render=true`. Each request costs 10 credits, so you get 10,000 actual scrapes — not 100,000. Effective cost per rendered scrape: about $0.0049. The plan is still cheap, but you should know up front that the "100,000" on the pricing page is 10× your real capacity.

**Example 2: Business user scraping Google SERPs.** You're on Business ($299/month, 3,000,000 credits) and you're pulling Google SERPs. Each SERP request costs 25 credits (the fixed Google domain multiplier), so you get 120,000 SERP pulls per month. Effective cost per SERP: about $0.0025. The domain multiplier — not the headline credit count — is what determines real capacity here.

Both of these are easy to calculate once you know the multiplier table. Both are easy to be wrong about if you only read the pricing page. The dashboard's analytics tab shows you actual credit consumption broken down by domain and feature, so check it during the first week before you scale up.

## Discount Codes That Actually Work

Several coupon codes circulate for ScraperAPI. The ones I could confirm from multiple coupon-aggregator sources:

- **DATALOVER** — 10% off all subscription plans
- **ANWAR10** — 10% off all subscription plans
- **BOOM10** — advertised as up to 30% off
- **BESTCOUPON** — advertised as up to 30% off (one aggregator noted this appears in marketing materials; verify at checkout)
- **SCRAPE14220855** — advertised as up to 30% off

Codes on third-party coupon sites go stale quickly and ScraperAPI doesn't publicly list which are currently active, so the safe move is to try one at the checkout page and confirm the discount applies before paying. Annual billing is the most reliable saving — it's a flat 10% off every paid plan and doesn't depend on a code. You can apply annual billing or a coupon at sign-up 👉 [here](https://www.scraperapi.com/?fp_ref=coupons).

## What Real Users Say

Across the major review platforms the ratings are consistent:

- **Trustpilot**: 4.5/5 (42 reviews) — "extremely easy to use out of the box"
- **Capterra**: 4.6/5 (62 reviews) — Ease of Use 4.9, Customer Service 4.6, Features 4.5, Value for Money 4.5
- **G2**: 4.4/5 (16 reviews)

The praise clusters around ease of setup, the quality of the documentation, and reliable performance on well-supported targets like Amazon and Google. The complaints cluster around the credit multiplier — specifically that combining features costs more than the sum of the individual costs, and that the headline credit count overstates real capacity. One user on Reddit reported being quoted a price for X million credits, then discovering a 5× domain multiplier applied without upfront disclosure, leaving them with an 80% shortfall from what they expected.

The honest takeaway: users who do the credit math before signing up are happy; users who don't are surprised. Read the multiplier table above and you'll be in the first group.

## Where ScraperAPI Shines vs. Where It Falls Short

Independent benchmarks (Scrapeway, April 2026) tell a sharply bimodal story about ScraperAPI's success rates by site category:

| Target | Success Rate | Avg Speed |
|---|---|---|
| Zillow | 100% | 10.5s |
| Etsy | 99% | 4.8s |
| Amazon | 98% | 6.5s |
| LinkedIn | 95% | 17.8s (30 credits) |
| Walmart | 93% | 11.4s |
| Indeed | 90% | 15.8s |
| StockX | 84% | 3.9s |
| Realtor.com | 12% | 11.8s |
| Instagram, Twitter/X, Booking.com | 0% | — |

**Strong on**: e-commerce (Amazon, Walmart, Etsy) and real estate (Zillow). The structured data endpoints for these sites return parsed JSON with high reliability.

**Weak on**: social media. Instagram, Twitter/X, and Booking.com show 0% success rates in independent testing. LinkedIn works but at 30 credits per request, the cost is steep.

**Off-limits**: anything behind a login wall. ScraperAPI supports session persistence via `session_number`, but explicitly forbids scraping data behind authentication. It cannot handle form-filling or two-factor auth. If you need login-required data, a browser-based tool that uses your own session is the more reliable path.

That bimodal profile is the most important thing to know before you commit. Test your specific target with the free 5,000-credit trial before upgrading. If your target is on the "shines" list, you're in good shape. If it's on the "falls short" list, no plan upgrade will save you.

## Practical Tips for Getting the Most Out of ScraperAPI

- **Test on the free tier first.** Use the 1,000 monthly credits plus the 7-day 5,000-credit trial to measure success rates on your actual target sites before paying.
- **Check the dashboard daily during week one.** There are no proactive usage alerts. You have to look. Build intuition for how fast credits burn on your specific targets.
- **Disable premium features unless the target requires them.** `render`, `premium`, and `ultra_premium` are opt-in. But domain-based pricing (Amazon 5, Google 25, LinkedIn 30) is automatic — know which domains you're hitting.
- **Use structured data endpoints for supported sites.** They cost more credits but save you writing and maintaining a parser. For unsupported sites, decide whether a custom parser is worth the engineering time.
- **Have a backup for unreliable targets.** If success rate drops below 90%, route those requests through a different provider or use a browser-based tool.
- **Set `CONCURRENT_REQUESTS` to match your plan.** Otherwise you'll either get throttled or leave throughput unused.

## Getting Started

The path from zero to your first successful scrape is short. Sign up for the free trial, grab your API key from the Dashboard, `pip install scraperapi-sdk`, and run the three-line `client.get(...)` example above against your real target. If the response is what you expect, scale up by adding retries, concurrency, and the feature flags you need. If it isn't, you've spent zero dollars finding out.

You can start that process right now 👉 [here](https://www.scraperapi.com/?fp_ref=coupons). The free trial gives you 5,000 credits and 7 days to figure out whether ScraperAPI's proxy infrastructure solves the specific blocking problem you're hitting — which is, honestly, the only question that matters.
