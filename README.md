# Bon-Homie

**A multi-agent rental search that reads the listings nobody else parses, and ranks them by the only thing that actually matters: how long it takes you to get to work.**

![Demo: a live search for Kothrud and Karve Nagar returns 20 NoBroker listings ranked by metro distance](docs/demo.gif)

*Live run, 19 Dec 2026: Kothrud and Karve Nagar, ₹15,000–35,000. 62 NoBroker listings scraped, 20 ranked by distance to the nearest metro station; the scrape is sped up 12×. NoBroker doesn't publish owner numbers, so the WhatsApp button is disabled in this clip and it ends on the listing's NoBroker page.*

---

## The problem

Finding a rental in Pune means running the same search six times.

NoBroker, 99acres, MagicBricks, SquareYards and Housing.com each have their own filters, their own idea of what "semi-furnished" means, and heavy overlap in inventory — the same flat appears on four of them at three different prices. Alongside them sit dozens of Facebook groups where owners post in free text (*"2bhk baner 25k no brokers call me"*) with no structure at all, and where a large share of genuinely broker-free listings live.

So the renter does this:

1. Runs the same filter set across five portals, manually.
2. Mentally de-duplicates listings that are the same flat.
3. Scrolls Facebook groups where nothing is filterable.
4. For anything promising, opens Google Maps separately to work out the commute.
5. Copies a phone number into WhatsApp and types the same enquiry again.

That is three to four hours per search cycle, repeated for weeks. And step 4 — the commute — is the factor people actually optimise for, yet it is the one no portal ranks on. Every portal sorts by price or recency. Nobody sorts by *"how long will I spend on the metro every morning for the next two years"*.

**Bon-Homie collapses that loop into one search.**

## Who it is for

The primary user is a **working professional relocating within or into Pune**, searching for themselves, on a budget band rather than a single number, who commutes to a fixed workplace and cares more about the commute than about a 2,000-rupee difference in rent.

Secondary characteristics that shaped the design: they do not want brokers, they are willing to deal with Facebook-group listings to avoid brokerage, and they are searching in the evenings around a full-time job — so the thing has to work unattended and present a shortlist, not another search interface.

## User stories

| As a renter, I want to… | So that… | Status |
|---|---|---|
| Enter my requirements once and search every portal at the same time | I stop running the same filter five times | ✅ |
| See listings from Facebook groups alongside portal listings | I do not miss the broker-free inventory | ⚠️ Brittle |
| Have the same flat posted on four sites shown to me once | My shortlist is actually the size it looks | ✅ |
| Give a locality in plain language and have it understood | "Baner" matches "Baner Pashan Link Road" without me listing every variant | ✅ |
| Give my office address and rank results by commute | I optimise for the thing I will feel every day | ✅ |
| Exclude broker listings | I do not pay a month's rent as a finder's fee | ✅ |
| See a ranked shortlist, not 400 results | I can act on it tonight | ✅ |
| Send an enquiry without retyping the same message | Contacting 20 owners takes minutes, not an evening | ✅ |
| Save the ones I like | I can compare across sessions | ✅ |

## Feature matrix

| Capability | Implementation | State |
|---|---|---|
| Typed preference capture | `agents/input_agent.py` — Pydantic model with validators | ✅ Working |
| Cache-first orchestration | `agents/scraper_orchestrator.py` | ✅ Working |
| NoBroker | Direct internal JSON API — no browser, no bot detection | ✅ Most reliable source |
| MagicBricks | Server-rendered + `Sec-Fetch` headers | ✅ Working |
| SquareYards | `curl_cffi` Chrome TLS impersonation | ✅ Working |
| 99acres | `curl_cffi` + city-wide supplement | ✅ Working |
| Housing.com | Internal GraphQL endpoint (the public path IP-blocks) | ⚠️ Brittle |
| Facebook groups | Camoufox (patched Firefox) — Meta removed the Graph API group feed in Apr 2024 | ⚠️ Brittle, needs a logged-in session |
| Near-duplicate removal | Fuzzy address match + price within 10% | ✅ Working |
| Hard filtering | Price, furnishing, brokerage, occupancy, renter type | ✅ Working |
| Fuzzy locality matching | LLM (Groq / Gemini) resolves listed area names against requested areas | ✅ Working |
| Commute scoring | Haversine to nearest metro, then Maps walking distance, with a geocode cache | ✅ Working |
| Ranking | Weighted model, see below | ✅ Working |
| Contact extraction | Regex first, LLM fallback for messy free text | ✅ Working |
| Image filtering | `agents/image_filter_agent.py` | ✅ Working |
| WhatsApp enquiry | `whatsapp/` — templated, rotating phrasing | ✅ Working |
| Web UI | React: search form, results list, listing cards, favourites | ✅ Working |
| Auth | Facebook OAuth, JWT sessions, Fernet-encrypted PII | ⚠️ Built, brittle |
| Scheduled refresh | GitHub Actions cron | ✅ Working |
| Automated tests | — | ❌ Not built (see *Honest status*) |
| Deployment | Runs locally | ❌ Not built |

## How it works

```
Preferences ──► Orchestrator ──► Dedupe ──► Hard filter ──► LLM area match
                    │                                              │
          ┌─────────┴─────────┐                                    ▼
          │                   │                            Metro / commute
    5 portal scrapers   Facebook (Camoufox)                        │
     (parallel, 5 min)      (90 s cap)                             ▼
                                                              Ranking ──► Shortlist
                                                                   │
                                                                   ▼
                                                      Contact extraction ──► WhatsApp
```

**Cache-first.** The orchestrator queries Postgres before it scrapes anything. If the cache holds enough recent listings, the expensive portal scrapers are skipped entirely and only Facebook runs — Facebook being the one source that cannot be meaningfully cached, because its listings vanish fastest. On a cold cache, portal scrapers and Facebook run in parallel on separate threads with independent timeouts (300 s and 90 s), so one slow source cannot hold the whole search hostage.

**Two-stage filtering.** A cheap deterministic pass first — price, furnishing, brokerage, occupancy, renter type — then an LLM call only on the survivors, to resolve locality names. Running the LLM on everything would be slower and cost more for no gain.

### The ranking model

Lower score is better. Two weightings, depending on whether the user gave a destination:

| Factor | With a destination | Without |
|---|---|---|
| Price against budget ceiling | 35% | 50% |
| Metro travel time to destination | 35% | — |
| Walking distance to nearest station | 20% | 35% |
| Preference match score | 10% | 15% |

Normalisation: price as a percentage of the budget ceiling; walking distance capped at 2 km; travel time capped at 50 minutes. Anything beyond those is treated as equally bad, because it is.

**Why commute carries 35%** — equal to price — is the central product decision. Portals rank on price because price is the number they have. The user optimises on commute. Weighting them equally is the entire reason this tool produces a different shortlist from the sites it reads.

## Design decisions

**LLaMA 3.3-70B on Groq rather than a hosted frontier model.** The pipeline makes a per-listing LLM call for locality matching and again for contact extraction on unstructured text. At a hundred listings that is two hundred calls per search. Groq's LPU inference makes per-item calls fast enough to stay inside a single search, and cheap enough that a search does not have a meaningful unit cost. A slower or pricier provider would have forced batching, which would have degraded the extraction quality it exists to provide.

**Regex before LLM for contact extraction.** Indian mobile numbers follow a small set of formats. Regex catches most of them for free and deterministically; the LLM only runs on what regex misses. Same shape of decision as the two-stage filter: cheap deterministic path first, expensive probabilistic path for the remainder.

**Haversine before the Maps API.** Great-circle distance is free and accurate enough to pick the nearest metro station out of a list. The Maps API is only called once that choice is made, for the actual walking route — and the result is cached to disk, because the same addresses recur constantly across searches. One API call where a naive version would make dozens.

**Row Level Security on every table, with a service-role key on the backend.** Policies live in Postgres rather than in application code, so a bug in an endpoint cannot leak another user's saved searches. The backend deliberately bypasses RLS with a service-role key, which is correct for trusted server code and catastrophic if that key ever reaches the browser — hence the hard split between `SUPABASE_KEY` and `SUPABASE_SERVICE_KEY`.

**Fuzzy dedupe on address *and* price together.** Address similarity alone produces false positives — two genuinely different flats in the same building. Requiring prices within 10% as well makes collisions much less likely, at the cost of occasionally keeping a true duplicate that got repriced. The wrong error to make here is hiding a real listing, so the threshold leans toward keeping both.

## How I would measure it

Nothing below is instrumented yet. If this were a product rather than a personal tool, these are the numbers I would want:

- **Time to shortlist** — minutes from submitting preferences to a ranked list. The headline, against a ~3-hour manual baseline.
- **Shortlist precision** — of the top 10, how many the user actually contacts. The real quality measure; everything else is a proxy.
- **Source yield and source decay** — listings per source per run, tracked over time. This is the number that would have told me the scraping strategy was failing months before I concluded it myself.
- **Duplicate rate after dedupe** — manual audit of a sample, to tune the threshold.
- **Contact extraction accuracy** — split by regex path and LLM path, so the fallback's value is visible.
- **Enquiry-to-reply rate** — whether the templated messages actually work, and whether rotating the phrasing matters.

## What I would do differently

**I treated an adversarial data source as if it were infrastructure.**

Most of this project's elapsed time went into bot detection, not into product. TLS fingerprinting, `navigator.webdriver` leaks, residential IP proxying, Housing.com returning 406 security alerts against every approach, Facebook's login flow breaking repeatedly after Meta removed the Graph API group feed. The commit history is largely a record of that fight, and `tests/` contains 28 `probe_*.py` files that are not tests — they are forensics on why a given site had started blocking me.

Every fix worked, and every fix had a shelf life of weeks.

The conclusion I eventually reached is the one I should have reached at the start: **scraping is a good way to validate a thesis and a bad foundation to build a product on.** The right structural answer was to build properly on NoBroker's API — the one source with a real interface, which has needed no maintenance — accept narrower coverage, and treat the other portals as a nice-to-have that degrades gracefully. Narrower and reliable beats comprehensive and broken, and I spent months paying an engineering tax to avoid admitting that.

The second thing: **I should have instrumented source yield from day one.** A simple chart of listings-per-source-per-run would have made the decay visible as a trend rather than as a series of individually surprising failures.

## Honest status

This is a working personal tool, not a product. Specifically:

- **No automated tests.** The `probe_*.py` files under `tests/` are exploratory debugging scripts kept deliberately — they document the bot-detection investigation — but they are not a suite.
- **Facebook scraping is fragile** and needs a logged-in session; expect it to break.
- **Housing.com is fragile** and depends on an internal GraphQL endpoint that could change without notice.
- **Runs locally only.** No deployment, no monitoring, no alerting on scraper failure.
- **Single city.** The area data and metro graph are Pune-specific.
- **~2,000 lines of April 2026 work** were uncommitted for eight months before being recovered; treat the commit history before that point as an incomplete record.

## Stack

Python · FastAPI · Pydantic · Supabase (Postgres, RLS) · Groq (LLaMA 3.3-70B) · Gemini · Google ADK · Playwright / Camoufox · `curl_cffi` · Apify · Google Maps API · React + Vite · Node.js · GitHub Actions

## Running it

```bash
# 1. Environment
cp .env.example .env     # then fill in the keys listed below
pip install -r requirements.txt

# 2. Database — paste db/schema.sql into the Supabase SQL editor, then verify
python db/client.py      # expects: Supabase connection OK. Rows in listings table: N

# 3. API
uvicorn api.main:app --reload --port 8000
#    http://localhost:8000/docs  — all endpoints, runnable in the browser

# 4. Frontend
cd frontend && npm install && npm run dev
#    http://localhost:5173
```

Required keys: `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, `GROQ_API_KEY`, `GOOGLE_MAPS_KEY`.
Optional: `GEMINI_API_KEY`, `APIFY_KEY` (residential proxying), `FACEBOOK_APP_ID` / `FACEBOOK_APP_SECRET`.

To skip the auth gate in local development, set `VITE_SKIP_AUTH=true` in `frontend/.env`.
