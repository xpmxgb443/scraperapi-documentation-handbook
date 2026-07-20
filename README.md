# ScraperAPI Documentation Complete Guide: From Quick Start to SDK Integration, Async API, JavaScript Rendering, Structured Data, and DataPipeline Explained

If you've ever spent a weekend building a scraping stack — rotating proxies, juggling headless browsers, writing retry logic, then watching half your requests get blocked by Cloudflare anyway — you already understand why a managed API like ScraperAPI exists. What's less obvious is where you actually start reading the documentation, which endpoints matter for your use case, and how the credit system turns a flat "$49/month" into a number that depends entirely on what you're scraping.

This guide walks through the ScraperAPI documentation the way you'd actually use it: top-down, from your first API call to the advanced features (Async API, Structured Data Endpoints, DataPipeline, the new MCP server for LLMs). Along the way it covers the SDKs in Python, Node.js, PHP, Ruby, and Java, the parameters that change both behavior and cost, and the full plan lineup so you can match the docs to the tier that fits your project. 👉 [Grab your API key and follow along with the live docs](https://www.scraperapi.com/?fp_ref=coupons)

---

## What ScraperAPI Actually Is, in One Paragraph

ScraperAPI is a web scraping API that handles the unglamorous infrastructure work — proxy rotation, headless browser rendering, CAPTCHA solving, retries — so you can send one API call and get back a clean HTML or JSON response instead of building and babysitting your own scraping stack. It routes requests through a pool of more than 40 million IPs spread across 50+ countries, and it's used by companies doing e-commerce monitoring, SEO tracking, market research, and AI training data collection.

That's the pitch. The documentation is where you figure out which of those capabilities you actually need, and what each one costs in credits.

---

## How the Documentation Is Organized

The official docs at `docs.scraperapi.com` split into a handful of top-level sections, and the order is not random — it mirrors the path most developers follow from "I just signed up" to "I'm running production jobs":

1. **Getting Started** — Overview, Quick Start, grabbing your API key, and the Credits and Requests costs page (read this one twice)
2. **Synchronous APIs** — the default `https://api.scraperapi.com` endpoint for real-time requests
3. **Asynchronous API** — `https://async.scraperapi.com` and the batch endpoint at `/batchjobs` for high-volume jobs
4. **JavaScript Rendering** — the `render=true` parameter, the Render Instruction Set for in-page actions
5. **Structured Data Endpoints** — pre-built parsers for major domains that return JSON instead of raw HTML
6. **AI Parser** — schema-based extraction for sites without a dedicated structured endpoint (closed beta)
7. **DataPipeline** — no-code scheduled scraping via `https://datapipeline.scraperapi.com/api/projects`
8. **ScraperAPI Crawler v2.0** — follow and scrape URLs across a target domain automatically
9. **Control & Optimization** — the full parameter reference, geotargeting, cost control
10. **Responses & Formats** — status codes, output formats (`markdown`, `text`, `json`, `csv`)
11. **Integrations** — LLM integrations (MCP Server, LangChain) and automation (n8n community node)
12. **Account Management** — dashboard, billing, plan changes
13. **Resources** — SDKs, FAQ, release notes

One thing worth flagging early: the docs ship a plain-text `llms.txt` index and Markdown versions of every page. If you're wiring ScraperAPI into an agent or LLM workflow, that's a quiet but genuinely useful detail — you can pull the whole documentation set into a retrieval pipeline without parsing HTML.

---

## Six Ways to Send a Request

The Welcome page of the documentation lists six integration paths, and which one you pick depends less on personal preference and more on your workload shape:

- **API endpoint** — `https://api.scraperapi.com` (synchronous, real-time)
- **Async API endpoint** — `https://async.scraperapi.com` (submit jobs, receive callbacks)
- **Proxy port** — `http://scraperapi:APIKEY@proxy-server.scraperapi.com:8001` (drop-in proxy replacement)
- **Structured Data Endpoints** — `https://api.scraperapi.com/structured/` (pre-parsed JSON for major domains)
- **DataPipeline service** — `https://datapipeline.scraperapi.com/api/projects` (scheduled, no-code)
- **SDKs** — available for Python, Node.js, PHP, Ruby, and Java

The proxy port option is the one that surprises people — if you already have a scraping codebase that uses HTTP proxies, you can point it at ScraperAPI without changing request logic. The same parameters (`render`, `country_code`, `premium`, etc.) work across all six paths, which is why the Control & Optimization section is the single most-referenced page in the docs.

Two operational notes that the docs call out but are easy to miss:

- There's a **50 MB request size limit** regardless of which path you use.
- ScraperAPI **recommends a 70-second timeout** in your application for the best success rates, especially on hard-to-scrape domains. Set it lower and you'll cancel requests that would have succeeded.

---

## Quick Start: Your First Request

The Quick Start page is genuinely short — sign up, copy your API key from the dashboard, send a request. The minimum viable call looks like this with cURL:

bash
curl "https://api.scraperapi.com?api_key=API_KEY&url=https://example.com/"


That returns the raw HTML of `example.com` as if you'd fetched it through a normal HTTP client, except ScraperAPI has already handled proxy rotation, retries, and CAPTCHA challenges behind the scenes. From there, you layer in parameters as needed. 👉 [Get your API key and run your first request](https://www.scraperapi.com/?fp_ref=coupons)

### Credits and Requests Costs — Read This Before You Scrape at Scale

This is the page most people skip and then regret it. Every request consumes API credits, but **not every request costs the same**. The cost depends on the domain and the parameters you add.

**Domain-based credit multipliers:**

| Domain Type | Credits per Request |
| --- | --- |
| Normal (flat) request | 1 |
| E-Commerce — Amazon | 5 |
| SERP — Google, Bing (all subdomains) | 25 |
| Social Media — LinkedIn | 30 |

**Bot-protection bypasses (added on top of the domain cost):**

| Bypass | Extra Credits |
| --- | --- |
| Cloudflare Bypass | +10 |
| Cloudflare Turnstile Bypass | +10 |
| Datadome Bypass | +10 |
| PerimeterX / Human Bypass | +10 |

**Parameter-based extra costs:**

| Parameter | Extra Credits |
| --- | --- |
| `premium=true` | +10 (or 25 total with `render=true`) |
| `render=true` (JS rendering) | +10 (or 75 total with `ultra_premium=true`) |
| `screenshot=true` | +10 |
| `ultra_premium=true` | +30 (or 75 total with `render=true`) |

**Parameters with no extra cost:** `wait_for_selector`, `country_code`, `session_number`, `device_type`, `output_format`, `keep_headers`, `autoparse`, `follow_redirect`.

A genuinely fair detail in the docs: **you're only billed for successful requests** — HTTP `200` and `404` responses — plus requests you cancel before the 70-second window completes. Failed scrapes don't burn credits.

The docs also point to two tools that save you from guessing: the **Domain Multiplier** in your dashboard, and the cost API endpoint:


https://api.scraperapi.com/account/urlcost?api_key=API_KEY&url=https://www.wikipedia.org/&render=true


Every supported parameter works with this endpoint, so you can calculate the exact credit cost of a request before you ever send it. There's also an **API Playground** in the dashboard for testing target URLs against the live service. Use both before scaling up — the difference between "100,000 credits" and "100,000 successful scrapes" can be a factor of 75 depending on what you're hitting.

Every response also returns a `sa-credit-cost` header showing the actual credit cost of that request, which is handy for live monitoring.

---

## SDKs: Python, Node.js, PHP, Ruby, Java

The SDKs page covers five officially supported languages. The pattern is identical across all of them: instantiate a client with your API key, call `.get()` with a URL and optional parameters.

### Python

python
# pip install scraperapi-sdk
from scraperapi_sdk import ScraperAPIClient

client = ScraperAPIClient('API_KEY')
result = client.get(url='https://example.com/', params={'render': True, 'country_code': 'us'})
print(result)


### Node.js

javascript
// npm install scraperapi-sdk --save
import ScraperAPIClient from 'scraperapi-sdk';

const scraperapiClient = new ScraperAPIClient('API_KEY');
const params = { render: true, country_code: 'us' };

scraperapiClient.get('https://example.com/', params)
  .then(response => console.log(response))
  .catch(error => console.error(error));


### PHP

php
<?php
// composer require scraperapi/sdk
require __DIR__ . '/vendor/autoload.php';
use ScraperAPI\Client;

$client = new Client("API_KEY");
$result = $client->get("https://example.com/", ["render" => true, "country_code" => "us"])->raw_body;
echo $result;


### Ruby

ruby
# gem install scraperapi
require "scraper_api"

client = ScraperAPI::Client.new("API_KEY")
result = client.get("https://example.com/", render: true, country_code: "us").raw_body
puts result


### Java

java
// Maven: com.scraperapi/sdk/1.2
package com.example;
import com.scraperapi.ScraperApiClient;

public class Main {
    public static void main(String[] args) {
        ScraperApiClient client = new ScraperApiClient("API_KEY");
        String result = client.get("https://example.com/")
            .render(true)
            .country_code("us")
            .result();
        System.out.println(result);
    }
}


The SDKs are thin wrappers — they handle authentication and parameter passing, but they don't add features the underlying API doesn't have. If you need behavior the SDK doesn't expose, drop down to raw HTTP calls against `api.scraperapi.com` and pass the same parameters as query strings.

---

## The Full Parameter Reference

The Control & Optimization section is the page you'll bookmark. Here's the complete current parameter list, what each one does, and what it costs:

| Parameter | Purpose | Credit Cost |
| --- | --- | --- |
| `render` | Activate JS rendering via headless Chromium | +10 (or 75 with `ultra_premium`) |
| `wait_for_selector` | Wait for a CSS selector to appear before returning (requires `render=true`) | 0 |
| `screenshot` | Take a screenshot of the rendered page (auto-enables `render`) | +10 |
| `country_code` | Geotarget the request (e.g. `country_code=us`) | 0 |
| `premium` | Use residential and mobile IPs | +10 (or 25 with `render`) |
| `ultra_premium` | Advanced bypass mechanisms for hard targets | +30 (or 75 with `render`) — paid plans only |
| `session_number` | Reuse the same proxy IP across requests (sticky sessions) | 0 |
| `keep_headers` | Forward your custom headers with the request | 0 |
| `device_type` | Set User-Agent to `desktop` (default) or `mobile` | 0 |
| `autoparse` | Auto-parse supported domains into JSON | 0 |
| `output_format` | Set response type: `markdown`, `text` (SDEs also support `json`, `csv`) | 0 |
| `follow_redirect` | Follow redirects (default `true`) | 0 |

Two constraints the docs call out: `premium` and `ultra_premium` cannot be combined with each other, and `session_number` cannot be combined with either. If you need sticky sessions on a hard target, you're choosing between session stability and the highest-tier bypass.

The `output_format=markdown` option is quietly powerful — instead of parsing HTML yourself, you can have ScraperAPI return clean Markdown directly, which is particularly useful when feeding scraped content into LLMs.

---

## JavaScript Rendering and the Render Instruction Set

The JS Rendering section covers `render=true` and a more advanced feature called the **Render Instruction Set** — a set of instructions you can attach to a rendered request to tell the headless browser to perform specific actions during page load: clicking elements, scrolling, filling forms, waiting for network idle, and so on. This is what you reach for when the data you need only appears after a user interaction.

A few practical notes from the docs:

- `render=true` always costs +10 credits on top of the domain cost.
- Combine `render=true` with `wait_for_selector` to avoid getting back an empty page because the JS hadn't finished executing.
- `screenshot=true` automatically enables rendering; you don't need both.
- For the hardest targets (aggressive anti-bot plus heavy JS), the `ultra_premium=true + render=true` combination costs 75 credits per request — expensive, but it's the option that actually returns data when nothing else does.

---

## Structured Data Endpoints

Instead of scraping raw HTML and parsing it yourself, ScraperAPI maintains **Structured Data Endpoints** for major domains — Amazon, Google, Bing, and others — that return clean JSON. The base URL is `https://api.scraperapi.com/structured/`, and these endpoints work with both the synchronous and asynchronous APIs.

You can also activate auto-parsing on supported domains via `autoparse=true` on a regular request, which returns JSON instead of HTML at no extra credit cost (the domain multiplier still applies). The `output_format` parameter extends this further: `json`, `csv`, `markdown`, and `text` are all valid for SDEs.

If your target domain doesn't have a dedicated structured endpoint, the docs point to the **AI Parser** (currently closed beta), which uses schema-based definitions to extract structured data from virtually any site.

---

## Asynchronous API and Batch Requests

Once you're past a few thousand requests, the synchronous endpoint becomes a bottleneck — you're holding connections open, managing concurrency, handling timeouts. The Async API at `https://async.scraperapi.com` flips the model: you submit a job, ScraperAPI runs it, and the results are delivered to a callback URL or held for pickup.

The batch endpoint at `https://async.scraperapi.com/batchjobs` lets you submit multiple URLs in a single call, which avoids the overhead of one request per URL. The same parameters (`render`, `country_code`, `premium`, etc.) work in async mode, so you don't rewrite your request logic — you change the endpoint and add a callback URL.

This is the path the docs recommend for production-scale jobs, and it's also what the DataPipeline service builds on top of.

---

## DataPipeline and the ScraperAPI Crawler

**DataPipeline** (`https://datapipeline.scraperapi.com/api/projects`) is the no-code layer: you define a scraping job in the dashboard — URL list, schedule, parameters — and DataPipeline runs it on a recurring basis without you writing or hosting any code. Output is delivered to your storage destination. This is the right choice when the scraping job itself is stable and you just want the data on a schedule.

The **ScraperAPI Crawler v2.0** sits between DataPipeline and the raw API: give it a starting URL and rules, and it follows links and scrapes pages across the target domain automatically. The docs describe it as "extract, follow and scrape URLs across a target domain," which makes it the right tool when you don't know the full URL list up front — just the domain and the page pattern you care about.

---

## LLM Integrations: MCP Server, LangChain, n8n

The Integrations section is where the docs have grown the most recently, and it reflects where a lot of new scraping demand is coming from — feeding live web data into AI agents.

- **MCP Server** — connects your LLM directly to ScraperAPI, making scraping as easy as writing a prompt. Supports both a remote server mode and a local mode. The docs describe it as enabling LLMs to retrieve web data through natural language instructions.
- **LangChain integration** — gives AI agents the ability to browse web pages or pull Google and Amazon search results with a few lines of code. The official LangChain provider docs cover the setup.
- **n8n community node** — for no-code and low-code workflows, lets you drop ScraperAPI into automation pipelines alongside other tools.
- **AI Parser** (closed beta) — schema-based structured extraction from any site.

If you're building an agent that needs real-time web context, the MCP server plus `output_format=markdown` combination is the shortest path from "agent needs to read a page" to "agent has clean text it can reason about."

---

## Full Plan Comparison — What Each Tier Actually Includes

All paid plans include the same core feature set: JS rendering, premium proxies, JSON auto-parsing, rotating proxy pools, custom headers, CAPTCHA/anti-bot bypass, custom sessions, automatic retries, unlimited bandwidth, and a 99.9% uptime guarantee. The differences are volume, concurrency, geotargeting scope, and a couple of operational limits that matter more than they first appear.

| Plan | Monthly Price | Annual Price (10% off) | API Credits / Month | Concurrent Threads | Geotargeting | Purchase Link |
| --- | --- | --- | --- | --- | --- | --- |
| **Free Plan** | $0 | — | 1,000 | 5 | — |  [Start free](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Free Trial** | $0 (7 days) | — | 5,000 (one-time) | 5 | — |  [Start 7-day trial](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only |  [Get Hobby](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only |  [Get Startup](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global |  [Get Business](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Scaling** (Most Popular) | $475/mo | $427.50/mo | 5,000,000 | 200 | Global |  [Get Scaling](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global |  [Get Professional](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global |  [Get Advanced](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global |  [Contact sales](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

A few things from the docs and pricing page that aren't obvious at a glance:

- **Geotargeting is gated by tier.** Hobby and Startup are limited to US & EU proxies only. Country-level targeting anywhere else in the world requires the Business plan at minimum.
- **Pay-as-you-go overflow is only available from Scaling upward.** On Hobby, Startup, and Business, running out of credits mid-cycle means upgrading or contacting support — there's no PAYG overflow option.
- **Analytics history is tiered.** Hobby and Startup cap dashboard history at 30 days; Business and above get unlimited analytics history.
- **Credits don't roll over.** Whatever you don't use resets at renewal, so size your plan to your actual monthly volume rather than overbuying.
- **`ultra_premium` is paid-plan only.** Free and trial accounts don't have access to the advanced bypass mechanism.

The 10% annual discount is applied automatically at checkout when you choose annual billing — no code needed. 👉 [Compare all plans and start your free trial](https://www.scraperapi.com/pricing/?fp_ref=coupons)

---

## Which Plan Should You Pick Based on What You're Scraping?

The honest answer is that the right plan depends on your target domains, not your budget. Here's how the docs and pricing line up with real use cases:

**Pick the Free Trial first.** Always. The 7-day trial gives you 5,000 credits with no credit card required, which is enough to point at your real targets — not toy examples — and see what the actual credit consumption looks like. Run your numbers through the Domain Multiplier and the API Playground before you commit to anything.

**Pick Hobby ($49/mo) if:** You're running a personal project, a small side hustle, or testing an idea — checking competitor prices on a handful of products, monitoring a few dozen pages, building a prototype. 100,000 credits covers a lot of ground on plain unprotected pages, but if your targets are Amazon with rendering, you're looking at ~6,600 successful scrapes, not 100,000.

**Pick Startup ($149/mo) if:** You've outgrown casual scraping and need consistent volume — a small SaaS product, an agency running scraping jobs for a few clients. 1,000,000 credits with 50 concurrent threads is a real step up, but you're still capped at US/EU geotargeting.

**Pick Business ($299/mo) if:** You need global geotargeting, unlimited analytics history, or you're running production-grade infrastructure that other parts of your business depend on. This is the first tier where concurrency (100 threads) starts to matter for parallel jobs.

**Pick Scaling ($475/mo) and above if:** You're past "which plan" and into "how do I keep this predictable at high volume." Scaling and above add pay-as-you-go overflow billing so you're never hard-capped mid-month, and priority support kicks in at the Professional tier.

👉 [Start with the free trial and figure out your real credit usage first](https://www.scraperapi.com/?fp_ref=coupons)

---

## What People Actually Say About ScraperAPI

Independent review aggregation is consistent across platforms: ScraperAPI sits around **4.5/5 on Trustpilot** and **4.4/5 on G2**, with most reviews in five-star territory. The recurring praise points are the same everywhere — clean documentation, genuinely simple integration (drop it into existing code as a proxy replacement), and responsive support. One long-time reviewer specifically called out that upgrading or downgrading plans was painless, which tracks with how the credit system is structured.

On the critical side, the most common complaint isn't about reliability — it's about the credit math being less intuitive than the headline number suggests, especially once you start mixing rendering and premium-proxy parameters on harder targets. Independent benchmarking from third-party testers has noted that performance varies by target: ScraperAPI performs very well on mainstream sites like Amazon, GitHub, and standard e-commerce pages, but less consistently on sites with aggressive, frequently-changing anti-bot systems.

---

## How ScraperAPI Compares to Other Scraping APIs

If you're weighing this against alternatives, here's roughly how the positioning shakes out based on current market comparisons:

- **vs. Bright Data** — Bright Data is the more powerful, more expensive enterprise option, generally starting around $499/mo, aimed at teams that need the highest possible success rates regardless of cost.
- **vs. Scrape.do** — Scrape.do undercuts ScraperAPI on raw entry price (around $29/mo), which appeals to budget-conscious solo developers running simple, unprotected scrapes.
- **vs. ScrapingBee** — Similar developer experience and a comparable $49/mo entry point, generally without the same credit multiplier system, which makes costs more predictable for some workloads.
- **vs. Oxylabs / ScrapingDog** — Strong alternatives if structured, platform-specific JSON output is your priority over raw HTML.

None of these are universally "better" — it depends on whether your priority is price predictability, raw success rate on hard targets, or ease of integration. For most developers running moderate-volume scrapes against mainstream sites, ScraperAPI's balance of price, documentation quality, and simplicity is exactly why it remains one of the most recommended starting points in this category.

---

## Tips for Getting the Most Out of the Documentation

A few habits that will save you time as you work through the docs:

1. **Use the cost API endpoint before scaling.** `https://api.scraperapi.com/account/urlcost` accepts every parameter and returns the exact credit cost for a given URL. Wire it into your job setup so you know the cost per request before you launch thousands of them.
2. **Check the `sa-credit-cost` response header.** Every response includes it, which lets you monitor actual credit consumption in real time rather than discovering it in the dashboard later.
3. **Set a 70-second timeout.** The docs recommend this explicitly — setting it lower means cancelling requests that would have succeeded, and you still get billed for cancellations inside that window.
4. **Use the API Playground for new targets.** It's in the dashboard, it lets you verify results and understand credit usage for a specific URL before running jobs at scale, and it's free to use against your existing credits.
5. **Pull the `llms.txt` index if you're building agent integrations.** The whole documentation set is available in Markdown, which means you can embed it in a retrieval pipeline without parsing HTML.
6. **Read the release notes.** The docs include a release notes section — the May 2026 update, for example, introduced the new Growth plans (Professional, Advanced) with higher credit allowances and higher concurrency limits. Plans change, and the release notes are where you find out before it shows up on the pricing page.

---

## Frequently Asked Questions

**Does one API request always cost one credit?** No. The base rate is 1 credit for a standard page, but the domain (Amazon, Google, LinkedIn, etc.) and any parameters you add (rendering, premium proxies, ultra-premium bypass) multiply that cost. Use the dashboard's cost estimator or the `urlcost` API endpoint to check before scraping at scale.

**What happens if I run out of credits mid-month?** On Hobby, Startup, or Business, you can upgrade to the next tier (which usually comes with a better price-per-credit) or contact support about a custom arrangement. Scaling, Professional, Advanced, and Enterprise customers can keep scraping via pay-as-you-go at a fixed rate instead of being hard-capped.

**Can I cancel anytime?** Yes — cancellation is available anytime from the dashboard or by contacting support, and you won't be charged again after cancelling.

**Is there a refund policy?** ScraperAPI offers a 7-day, no-questions-asked refund if you're not satisfied with the service.

**Do unused credits roll over?** No. Your credit balance resets at each renewal, so it's worth matching your plan size to your actual monthly usage rather than stockpiling unused credits.

**Is there a free plan?** Yes. The permanent free tier gives you 1,000 API credits per month with up to 5 concurrent connections, no credit card required. The 7-day trial on top of that bumps you to 5,000 credits, which is enough to test against real targets before committing.

**Which SDK should I use?** Whichever matches your stack — Python, Node.js, PHP, Ruby, and Java are all officially supported, and they all expose the same parameter set. If you need behavior the SDK doesn't surface, drop down to raw HTTP calls against `api.scraperapi.com` with the same parameters as query strings.

---

## Bottom Line

The ScraperAPI documentation is genuinely well-structured — it mirrors the path you actually follow from first request to production job, and the credit cost rules are spelled out clearly even if the headline numbers on the pricing page don't tell the whole story. The shortest path to knowing whether it fits your use case is to read the Credits and Requests costs page, sign up for the free trial, point it at your real targets, and watch your credit consumption in the dashboard before deciding on a plan. 👉 [Start your free ScraperAPI trial — 5,000 credits, no credit card required](https://www.scraperapi.com/pricing/?fp_ref=coupons)
