<!-- README.md is hand-maintained. Do not overwrite it from export-github-repos.ts without porting these changes into the template first. -->

# Travel Skills for AI Agents: Airbnb, Booking.com, Vrbo and Google Hotels

> Search stays, compare prices across booking sites, watch for drops, and pull reviews. From any AI agent.

**14 portable `SKILL.md` files** that teach an AI agent to work with accommodation data. Every platform is normalized to one schema, so a single integration covers Airbnb, Booking.com, Vrbo and Google Hotels. Reach it over REST with an API key, or over the MCP server with OAuth and no key in the prompt.

Works with Claude Code, Cursor, Codex, Cline, OpenClaw, Hermes, and any runtime that reads the [Agent Skills](https://skills.sh) format.

**Free key · no credit card · sandbox calls cost nothing**

[StayingAPI.com](https://stayingapi.com) · [Docs](https://stayingapi.com/docs) · [API reference](https://api.stayingapi.com/openapi.json) · [Status](https://status.stayingapi.com)

---

## 🚀 Where do I start

**1. Install all 14 skills**

```bash
npx skills add stayingapi/travel-skills
```

**2. Get a free key** at [stayingapi.com/signup](https://stayingapi.com/signup), then put it in your shell

```bash
export STAYINGAPI_KEY="stay_test_your_key_here"
```

A `stay_test_` sandbox key returns deterministic fixtures, answers synchronously, and is always free. Swap in a `stay_live_` key when you want real listings.

**3. Ask your agent, in plain English**

```
Compare prices for the Hotel Bellevue in Dubrovnik, 12 to 15 June, 2 adults.
Tell me the cheapest booking site and how much that saves against the median.
```

> **Not a developer?** Paste this into Claude, ChatGPT, OpenClaw or any agent and let it do the setup:
>
> ```
> Install the travel skills from this GitHub repo: https://github.com/stayingapi/travel-skills
> I want to search stays, compare hotel prices across booking sites, and track price drops.
> Set it up for me.
> ```

---

## The skills

Click any line for the install command and an example prompt.

### Start here

<details>
<summary><b>Search stays and price them across four booking sites from one REST call</b> · <code>stayingapi-search</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-search
```

Covers Bearer auth, the async job contract, the unified response envelope, and the error codes. This is the one to install if you install only one.

Ask your agent: *"Find 2-bedroom stays in Lisbon for 3 to 7 September, under 200 EUR a night."*

[Read SKILL.md](skills/stayingapi-search/SKILL.md)

</details>

<details>
<summary><b>Connect the MCP server once and your agent gets seven read-only tools, with no API key in the prompt</b> · <code>stayingapi-mcp</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-mcp
```

OAuth 2.1 with PKCE and dynamic client registration. Add `https://mcp.stayingapi.com/mcp` as a custom connector, authorize once in the browser, and `search_stays`, `check_availability`, `get_listing`, `get_price`, `compare_prices`, `get_reviews` and the job poller become callable tools.

[Read SKILL.md](skills/stayingapi-mcp/SKILL.md) · [MCP docs](https://stayingapi.com/docs/mcp)

</details>

### Shopping for a stay

<details>
<summary><b>Price one property on every booking site and report the cheapest, with the savings against the median</b> · <code>stayingapi-cross-ota-price-comparison</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-cross-ota-price-comparison
```

Ask your agent: *"Which site is cheapest for Hotel Bellevue in Dubrovnik, 12 to 15 June, and by how much?"*

[Read SKILL.md](skills/stayingapi-cross-ota-price-comparison/SKILL.md)

</details>

<details>
<summary><b>Turn a property plus dates into a single cheapest bookable link, as clean JSON</b> · <code>stayingapi-cheapest-link-resolver</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-cheapest-link-resolver
```

Keeps only offers that carry a bookable URL, sorts by total, returns one object: site, price, currency, deep link, savings against the median. Built for a concierge bot, a book-now button, or an internal tool.

[Read SKILL.md](skills/stayingapi-cheapest-link-resolver/SKILL.md)

</details>

<details>
<summary><b>Watch a stay and get pinged the moment its total drops below your number</b> · <code>stayingapi-price-drop-watcher</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-price-drop-watcher
```

Tracks the last price it alerted on, so it fires on a genuinely new drop and never twice for the same number.

Ask your agent: *"Watch this listing for my dates and tell me if it goes under 900 EUR total."*

[Read SKILL.md](skills/stayingapi-price-drop-watcher/SKILL.md)

</details>

<details>
<summary><b>Watch a listing over a date window and get pinged the moment a date opens up</b> · <code>stayingapi-availability-alert</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-availability-alert
```

Polls day-by-day availability on a schedule and diffs against the previous run, so you hear about a real change and nothing else.

[Read SKILL.md](skills/stayingapi-availability-alert/SKILL.md)

</details>

<details>
<summary><b>Scout stays inside the conversation: search, compare, check dates, no keys pasted</b> · <code>stayingapi-mcp-agent-scouting</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-mcp-agent-scouting
```

The conversational counterpart to the MCP skill above. Connect once, then shortlist and compare stays by talking to the agent.

[Read SKILL.md](skills/stayingapi-mcp-agent-scouting/SKILL.md)

</details>

### Running a listing

<details>
<summary><b>Catch any booking site underselling your listing against the market median</b> · <code>stayingapi-rate-parity-monitor</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-rate-parity-monitor
```

Ranks every offer for your property on a schedule, measures each against the median, and hands you a parity-exception digest: which sites sit below, by how much, and the total spread.

[Read SKILL.md](skills/stayingapi-rate-parity-monitor/SKILL.md)

</details>

<details>
<summary><b>Rank your rate and your open dates against a comp set you define</b> · <code>stayingapi-comp-set-benchmark</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-comp-set-benchmark
```

Prices every listing in the set, checks how many dates each one still has open, and reports where you sit against the cheapest and the median.

[Read SKILL.md](skills/stayingapi-comp-set-benchmark/SKILL.md)

</details>

<details>
<summary><b>One daily readout across all your listings: price, rating and the latest reviews</b> · <code>stayingapi-portfolio-feed</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-portfolio-feed
```

Same shape for every listing whichever platform it is on, so it drops straight into Slack, email, a Sheet or a BI feed.

[Read SKILL.md](skills/stayingapi-portfolio-feed/SKILL.md)

</details>

<details>
<summary><b>Weekly reputation digest: the average, the recurring themes, and the newest complaints</b> · <code>stayingapi-review-intelligence-digest</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-review-intelligence-digest
```

Native rating scales are preserved and echoed rather than silently rescaled, so a 5-point score never gets quietly compared to a 10-point one. No LLM key required for the aggregation.

[Read SKILL.md](skills/stayingapi-review-intelligence-digest/SKILL.md)

</details>

### Reading a market

<details>
<summary><b>Scan a short-term-rental market into a spreadsheet, one normalized row per listing</b> · <code>stayingapi-str-market-scan</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-str-market-scan
```

Discovers listings across platforms, re-prices the top N precisely for your dates, and appends name, platform, beds, occupancy, rating and scale, nightly and total price, and URL. Re-run it on a cadence to build a time series.

[Read SKILL.md](skills/stayingapi-str-market-scan/SKILL.md)

</details>

<details>
<summary><b>Re-run a saved search, diff it, and push only the brand-new listings into a CRM as leads</b> · <code>stayingapi-new-inventory-lead-gen</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-new-inventory-lead-gen
```

The first run seeds the baseline quietly, so you are never flooded with the whole market on day one.

[Read SKILL.md](skills/stayingapi-new-inventory-lead-gen/SKILL.md)

</details>

<details>
<summary><b>Watch supply and prices around an event window and get alerted when demand tightens</b> · <code>stayingapi-event-radar</code></summary>

```bash
npx skills add stayingapi/travel-skills --skill stayingapi-event-radar
```

Tracks available supply and the median price for a city and date window against the previous run, deep-checks a bellwether listing, and alerts only when your threshold is crossed.

[Read SKILL.md](skills/stayingapi-event-radar/SKILL.md)

</details>

---

## Good to know

<details>
<summary><strong>Which skill should I install?</strong></summary>

- **Just browsing, want everything** → install the whole repo: `npx skills add stayingapi/travel-skills`
- **Building against the API** → `stayingapi-search` first. It carries auth, the job contract and the error codes.
- **On Claude, Cursor or another MCP runtime** → `stayingapi-mcp`, and skip API-key handling entirely.
- **Booking a trip** → `stayingapi-cross-ota-price-comparison` and `stayingapi-price-drop-watcher`.
- **You own or manage listings** → `stayingapi-rate-parity-monitor`, `stayingapi-comp-set-benchmark`, `stayingapi-portfolio-feed`.
- **Underwriting a market** → `stayingapi-str-market-scan` and `stayingapi-new-inventory-lead-gen`.

Smaller skills mean a smaller context window, which usually means better agent performance on a specific task. Install the whole set only if you want the agent to pick for itself.

</details>

<details>
<summary><strong>How the API key works</strong></summary>

Create a free account and make a key at [stayingapi.com/dashboard/keys](https://stayingapi.com/dashboard/keys).

| Key | Behaviour |
|---|---|
| `stay_test_…` | Deterministic fixtures. Always free. Answers synchronously. Use it to build and test. |
| `stay_live_…` | Real cross-platform lookups. Live credits unlock after a one-click email verification. |

Send it as a Bearer token on every request:

```bash
export STAYINGAPI_KEY="stay_test_your_key_here"
```

`STAYINGAPI_KEY` is the only auth surface. A missing or invalid key returns `401 authentication_error` and is never billed. Failed and empty calls are free, and sandbox calls cost nothing. Credit costs live on the [pricing page](https://stayingapi.com/pricing).

</details>

<details>
<summary><strong>The one contract that trips people up: live calls are asynchronous</strong></summary>

Sandbox calls and live cache hits answer synchronously with HTTP `200`. A live call that has to go and fetch returns HTTP `202` with a job handle instead:

```json
{
  "data": {
    "jobId": "job_…",
    "status": "pending",
    "pollUrl": "/v1/jobs/job_…",
    "estimatedSeconds": 25
  },
  "meta": { "requestId": "req_…", "creditsCharged": 0 }
}
```

Poll `GET /v1/jobs/{jobId}` (free) until `data.status` is `completed`, then read the payload from **`data.result`**, not from `data`. Honour the `Retry-After` header on each poll. A failed job comes back with `data.status` of `failed`, an `error`, and 0 credits charged.

The official SDK, `@stayingapi/sdk`, polls for you, so you always get the synchronous shape back.

</details>

<details>
<summary><strong>Skills for one platform only</strong></summary>

Prefer keyword-named skills for a single platform? Each one has its own repo with search, availability, prices, price comparison and reviews:

- [airbnb-skills](https://github.com/stayingapi/airbnb-skills)
- [booking-com-skills](https://github.com/stayingapi/booking-com-skills)
- [vrbo-skills](https://github.com/stayingapi/vrbo-skills)
- [google-hotels-skills](https://github.com/stayingapi/google-hotels-skills)

</details>

<details>
<summary><strong>Other ways to install</strong></summary>

Every skill is a self-contained `SKILL.md` folder under [`skills/`](skills/), so a copy works anywhere.

```bash
git clone https://github.com/stayingapi/travel-skills.git
cp -r travel-skills/skills/stayingapi-search ~/.claude/skills/
```

The set is also published as a machine-readable index at [stayingapi.com/.well-known/agent-skills/index.json](https://stayingapi.com/.well-known/agent-skills/index.json).

</details>

<details>
<summary><strong>Related repositories</strong></summary>

Part of the StayingAPI open resource set: one accommodation-data API across Airbnb, Booking.com, Vrbo and Google Hotels, with a REST API, a native MCP server, and importable workflows.

| REST references | MCP and workflows | Per-platform skills |
|---|---|---|
| [airbnb-api](https://github.com/stayingapi/airbnb-api) | [hotel-mcp](https://github.com/stayingapi/hotel-mcp) | [airbnb-skills](https://github.com/stayingapi/airbnb-skills) |
| [booking-com-api](https://github.com/stayingapi/booking-com-api) | [hotel-vacation-rental-mcp](https://github.com/stayingapi/hotel-vacation-rental-mcp) | [booking-com-skills](https://github.com/stayingapi/booking-com-skills) |
| [vrbo-api](https://github.com/stayingapi/vrbo-api) | [travel-workflows](https://github.com/stayingapi/travel-workflows) | [vrbo-skills](https://github.com/stayingapi/vrbo-skills) |
| [google-hotels-api](https://github.com/stayingapi/google-hotels-api) | | [google-hotels-skills](https://github.com/stayingapi/google-hotels-skills) |
| [hotel-api](https://github.com/stayingapi/hotel-api) | | |
| [travel-api](https://github.com/stayingapi/travel-api) | | |

</details>

<details>
<summary><strong>Contributing</strong></summary>

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for what gets accepted and the ground rules.

</details>

---

**[Get a free key, no card →](https://stayingapi.com/signup)** · [Docs](https://stayingapi.com/docs) · [Pricing](https://stayingapi.com/pricing) · [Status](https://status.stayingapi.com)

Powered by [StayingAPI](https://stayingapi.com): accommodation data across Airbnb, Booking.com, Vrbo and Google Hotels, normalized to one schema. REST plus a native MCP server.

Released under [MIT No Attribution](LICENSE).

<sub>StayingAPI is an independent product and is not affiliated with or endorsed by Airbnb, Booking.com, Vrbo, Expedia Group or Google. Built with <a href="https://crhq.ai">crhq.ai</a>.</sub>
