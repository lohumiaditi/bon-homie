# Bon-Homie

**A multi-agent rental search for Pune that pulls listings from the portals and Facebook groups into one shortlist, and is built around a single bet: renters care more about the commute than about a small difference in rent.**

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

**Bon-Homie's goal is to collapse that loop into one search.** The sections below say how much of that goal is built today.

## Who it is for

The primary user is a **working professional relocating within or into Pune**, searching for themselves, on a budget band rather than a single number, who commutes to a fixed workplace and cares more about the commute than about a 2,000-rupee difference in rent.

Secondary characteristics that shaped the design: they do not want brokers, they are willing to deal with Facebook-group listings to avoid brokerage, and they are searching in the evenings around a full-time job — so the thing has to work unattended and present a shortlist, not another search interface.

## User stories

Status as of 19 December 2026. ✅ works · ⚠️ partly works or unproven · ❌ not built or broken.

| As a renter, I want to… | So that… | Status |
|---|---|---|
| Enter my requirements once and search every portal at the same time | I stop running the same filter five times | ⚠️ Two of five portals return usable listings (see the feature matrix) |
| See listings from Facebook groups alongside portal listings | I do not miss the broker-free inventory | ⚠️ Built, never run with a real logged-in account |
| Get new Facebook-group offers collected every day without opening Facebook | Broker-free listings reach me before they're taken | ⚠️ Runs daily, but no account is connected yet, so it has collected nothing |
| Have the same flat posted on four sites shown to me once | My shortlist is actually the size it looks | ✅ |
| Give a locality in plain language and have it understood | "Baner" matches "Baner Pashan Link Road" without me listing every variant | ✅ with known false positives |
| Give my office address and rank results by commute | I optimise for the thing I will feel every day | ⚠️ Travel time is shown on each card but not used in the ranking |
| Exclude broker listings | I do not pay a month's rent as a finder's fee | ✅ |
| See a ranked shortlist, not 400 results | I can act on it tonight | ✅ Top 20 |
| Send an enquiry without retyping the same message | Contacting 20 owners takes minutes, not an evening | ⚠️ Only for listings with a phone number, and no NoBroker listing has one |
| Save the ones I like | I can compare across sessions | ❌ Not built |

## Feature matrix

Source checks were run on 19 December 2026 from a cloud server outside India. Sites may block an Indian home connection less, or more.

| Capability | Implementation | State |
|---|---|---|
| Preference capture | The API takes a Pydantic `SearchRequest` with no validation rules. `agents/input_agent.py` has a validated model, but only its command-line flow uses it | ⚠️ Web searches aren't validated |
| Cache-first orchestration | `agents/scraper_orchestrator.py`: reuses listings scraped in the last 6 hours when at least 10 match | ✅ |
| NoBroker | Direct internal JSON API, no browser | ✅ 65 listings for two areas |
| SquareYards | `curl_cffi` Chrome TLS impersonation | ✅ 17 listings for Baner, 16 with 3+ photos |
| MagicBricks | Server-rendered pages + `Sec-Fetch` headers | ⚠️ 30 listings for Baner, but none have photos, so the photo filter drops all of them |
| 99acres | `curl_cffi` + city-wide supplement | ❌ Blocked (HTTP 403) |
| Housing.com | URL resolved through its internal GraphQL type-ahead, page scraped with Camoufox | ⚠️ Not re-tested (Camoufox couldn't be installed for the test) |
| Facebook groups | Logged-in browser session (Camoufox, or Chromium where Camoufox isn't available). Meta removed group access from its API in April 2024 | ⚠️ Built and unit-tested; never run with a real account |
| Facebook groups agent | `agents/fb_groups_agent.py`: finds relevant groups, reads new posts, keeps offers and drops "looking for a flat" posts. A daily Claude routine publishes the results to a "Pune Flat Leads" page | ⚠️ Has run daily since October 2026 with no account connected: 0 leads |
| Near-duplicate removal | Address similarity above 85 and price within 10% | ✅ 65 → 62 in the demo run |
| Photo filter | `agents/image_filter_agent.py`: keeps listings with at least 3 photos. It counts photos; it doesn't look at them | ✅ |
| Hard filtering | Price, furnishing, brokerage, occupancy, renter type | ✅ |
| Locality matching | Fuzzy string match first; LLM (Groq, then Gemini) only when the fuzzy match can't decide | ⚠️ Works, but "Hinjawadi" passes a search for "Balewadi" |
| Distance to metro | Nearest station by straight-line distance; with a Google Maps key, walking distance to every station | ✅ |
| Commute to destination | Metro travel time from the flat's station to the one nearest the user's office (the office address needs a Maps key) | ⚠️ Shown, not ranked on |
| Ranking | Weighted score, top 20 (see below) | ⚠️ Runs, but price dominates |
| Contact extraction | Regex first, Groq LLM for messy free text | ✅ But the portals hide owner numbers, so it rarely finds one |
| WhatsApp enquiry | Web app: one-tap `wa.me` link with a pre-filled message. `whatsapp/`: a separate bot with rotating message templates | ⚠️ The link needs a phone number; the bot isn't connected to the app |
| Web UI | React: search form, live progress, ranked listing cards, Facebook leads page | ✅ |
| Favourites | An empty `favorites` table exists in the database | ❌ Not built |
| Auth | Facebook login, JWT sessions, Fernet-encrypted PII | ⚠️ Built; needs a Facebook app. The demo skips it |
| Scheduled refresh | GitHub Actions cron every 4 hours | ❌ Stopped: 411 runs, the last on 25 June 2026 |
| Automated tests | pytest: 77 tests for the Facebook pipeline | ⚠️ Nothing covers the scrapers, matching or ranking |
| Deployment | Runs locally | ❌ |

## How it works

```
Preferences ──► Orchestrator ──► Dedupe ──► Photo filter ──► Hard filter ──► Area match
             (cache-first, 6 h)              (3+ photos)                   (fuzzy, then LLM)
                    │                                                             │
          ┌─────────┴──────────┐                                                  ▼
   Portal scrapers         Facebook                                     Contact extraction
 (one after another)   (own thread, 4-min cap)                                    │
                                                                                  ▼
                                                    Metro distance ──► Ranking ──► Top 20 ──► WhatsApp link
```

**Cache-first.** The orchestrator queries Postgres before it scrapes anything. If at least 10 matching listings were scraped in the last six hours, the portal scrapers are skipped and only Facebook runs, because Facebook listings vanish fastest. On a cold cache, the portal scrapers run one after another in one thread while Facebook runs in a second. Facebook stops itself after four minutes; the portal scrapers have no overall time limit yet.

**Freshness over volume.** A search only considers listings scraped in the last six hours. Older rows stay in the database but don't reach results, because a listing nobody has seen for weeks is more likely to be let than available.

**Cheap filters first.** A listing has to pass the photo filter and the hard filters before any LLM is involved, and even then the LLM only sees the localities a fuzzy string match couldn't settle.

### The ranking model

What ships today (`agents/ranking_agent.py`). Lower is better:

```
score = 0.5 × (walking metres ÷ 100)
      + 0.3 × (rent ÷ budget ceiling × 100)
      + 0.2 × ((1 − preference match) × 20)
```

An unknown walking distance counts as 1 km, nothing is capped, and the top 20 are returned.

The weights read as "walking counts 50%", but the three terms aren't on the same scale. On a typical search (₹15,000–35,000, flats 300 m–1.5 km from a station), rent moves the score by about 17 points and walking distance by about 6. **Price decides the order by roughly three to one.** Metro travel time to the user's office is calculated and shown on each card, but it isn't in the score.

What I intended, and haven't built yet:

| Factor | With a destination | Without |
|---|---|---|
| Price against budget ceiling | 35% | 50% |
| Metro travel time to destination | 35% | — |
| Walking distance to nearest station | 20% | 35% |
| Preference match score | 10% | 15% |

Normalisation: price as a percentage of the budget ceiling; walking distance capped at 2 km; travel time capped at 50 minutes. Anything beyond those is treated as equally bad, because it is.

**Why commute should carry 35%** — equal to price — is the central product decision. Portals rank on price because price is the number they have. The user optimises on commute. Weighting them equally is the reason this tool should produce a different shortlist from the sites it reads. Until the score matches this table, the shortlist is closer to a price sort than the product intends, and fixing that is the next piece of work.

## Design decisions

**LLaMA 3.3-70B on Groq as a fallback, not the first pass.** Locality matching and contact extraction both try a deterministic method first (fuzzy string matching, regex) and only call the LLM for what that misses. So a search makes at most one LLM call per listing per step, and usually far fewer. Groq is the choice because, at its speed, per-item calls still fit inside a single search, and the cost per search stays negligible. Both LLMs are optional: the December demo ran with no LLM keys at all, on the deterministic paths alone.

**Regex before LLM for contact extraction.** Indian mobile numbers follow a small set of formats. Regex catches most of them for free and deterministically; the LLM only runs on what regex misses. In practice the portals hide owner numbers, so this mostly matters for Facebook posts.

**Walking distance: straight-line by default, Maps when there's a key.** Without a Google Maps key, the nearest station is picked by straight-line distance, which is free and good enough to rank on. With a key, the code asks the Distance Matrix API for the walking distance to every station, in batches of 25, and doesn't cache the answers. That's the expensive way round. The planned fix is to shortlist two or three stations by straight-line distance, ask Maps about only those, and cache by address, because the same addresses recur across searches.

**Row Level Security as a backstop; the API is the real boundary.** RLS is on for the core tables, so the browser's anon key can read listings and nothing else. The backend uses the service-role key, which bypasses RLS. That's correct for server code, and it's why `SUPABASE_KEY` and `SUPABASE_SERVICE_KEY` are kept strictly apart. It also means RLS doesn't protect against an endpoint bug. Today that boundary is thin: searches aren't linked to user accounts, and `/status` and `/results` are open to anyone who has a search's ID. They're protected only by that ID being a random UUID.

**Fuzzy dedupe on address *and* price together.** Address similarity alone produces false positives — two genuinely different flats in the same building. Requiring prices within 10% as well makes collisions much less likely, at the cost of occasionally keeping a true duplicate that got repriced. The wrong error to make here is hiding a real listing, so the threshold leans toward keeping both. In the demo run it removed 3 of 65 listings.

**Facebook through each user's own session.** Since Meta removed group access from its API, the only way to read rental groups is a logged-in browser. Rather than one shared scraping account, each user can connect their own Facebook session, stored encrypted. The agent reads groups and never posts, comments or messages. Joining groups is opt-in and capped at two per run, because those are the actions that get accounts restricted.

**A NoBroker-only mode.** `LIVE_SCRAPERS=nobroker` limits live searches to the one source with a real interface. The December demo runs this way.

## How I would measure it

There is one real measurement so far. On 19 December 2026, a cold-cache, NoBroker-only search for two areas took **49 seconds from submit to shortlist**: 65 listings scraped, 62 after de-duplication, 31 matching the areas and preferences, and the top 20 shown. The baseline it replaces is roughly three hours of manual searching.

If this were a product rather than a personal tool, these are the numbers I would track:

- **Time to shortlist** — minutes from submitting preferences to a ranked list. The headline number, measured once so far.
- **Shortlist precision** — of the top 10, how many the user actually contacts. The real quality measure; everything else is a proxy.
- **Source yield and source decay** — listings per source per run, tracked over time. This is the number that would have told me the scraping strategy was failing months before I concluded it myself. The Facebook agent now records its yield on every run and charts it on the leads page; the portal scrapers still only print counts to their logs.
- **Duplicate rate after dedupe** — manual audit of a sample, to tune the threshold.
- **Contact extraction accuracy** — split by regex path and LLM path, so the fallback's value is visible.
- **Enquiry-to-reply rate** — whether the templated messages actually work, and whether rotating the phrasing matters.

## What I would do differently

**I treated an adversarial data source as if it were infrastructure.**

Most of this project's elapsed time went into bot detection, not into product. TLS fingerprinting, `navigator.webdriver` leaks, residential IP proxying, Housing.com returning 406 security alerts against every approach, Facebook's login flow breaking repeatedly after Meta removed the Graph API group feed. The commit history is largely a record of that fight, and the debugging scripts in `tests/` (`probe_99acres.py`, `diagnose_scrapers.py`) are forensics on why a given site had started blocking me, not tests.

Every fix worked, and every fix had a shelf life of weeks. By December 2026, 99acres was returning 403s, and MagicBricks pages had stopped carrying the photos the pipeline needs.

The conclusion I eventually reached is the one I should have reached at the start: **scraping is a good way to validate a thesis and a bad foundation to build a product on.** The right structural answer was to build properly on NoBroker's API — the one source with a real interface, which still worked unchanged in December 2026 — accept narrower coverage, and treat the other portals as a nice-to-have that degrades gracefully. Narrower and reliable beats comprehensive and broken, and I spent months paying an engineering tax to avoid admitting that.

The second thing: **I should have instrumented source yield from day one.** A simple chart of listings-per-source-per-run would have made the decay visible as a trend rather than as a series of individually surprising failures.

The third: **I let the spec and the build drift apart, and nothing checked one against the other.** I described a commute-first ranking model; the code ranks mostly on price. A parser bug meant NoBroker listings, from the most reliable source, reached the database without coordinates. So their commute signal fell back to geocoding the address text, or, without a Maps key, to a flat 1 km for every flat. Nothing failed loudly, and both problems surfaced only when I recorded the demo in December 2026. Tests on the ranking path, plus one check of a real shortlist against the spec, would have caught them months earlier.

## Honest status

This is a working personal tool, not a product. Specifically:

- **Tests cover only the Facebook pipeline.** There are 77 automated tests for post parsing, sessions, the Facebook API endpoints and the groups agent. Nothing tests the portal scrapers, matching or ranking. `tests/test_pipeline.py` is a live smoke script, not a test.
- **Two portals work.** As of 19 December 2026: NoBroker and SquareYards return usable listings; MagicBricks returns listings without photos, so all of them are filtered out; 99acres is blocked; Housing.com wasn't re-tested.
- **Facebook has never run with a real account.** It's built and unit-tested, and the daily leads routine has run since October 2026, but no account has been connected, so it has collected nothing.
- **The scheduled refresh has stopped.** The GitHub Actions scrape last ran on 25 June 2026, so the cache is only as fresh as the last search.
- **The ranking doesn't yet match the product thesis.** See *The ranking model*.
- **Runs locally only.** No deployment, monitoring or alerting on scraper failure. The one exception is the Facebook leads page, which shows the health of each daily run.
- **Single city.** The area data and metro graph are Pune-specific.

## Stack

Python · FastAPI · Pydantic · Supabase (Postgres, RLS) · rapidfuzz · Groq (LLaMA 3.3-70B, optional) · Gemini (optional) · Playwright / Camoufox · `curl_cffi` · Apify (optional) · Google Maps API (optional) · React + Vite + Tailwind · Node.js (whatsapp-web.js) · GitHub Actions · Claude Code routines

## Running it

```bash
# 1. Environment
cp .env.example .env     # then fill in the keys listed below
pip install -r requirements.txt

# 2. Database — paste db/schema.sql into the Supabase SQL editor, then verify
python db/client.py      # expects: Supabase connection OK.

# 3. API (NoBroker only — the most reliable source)
LIVE_SCRAPERS=nobroker uvicorn api.main:app --reload --port 8000
#    http://localhost:8000/docs  — all endpoints, runnable in the browser

# 4. Frontend
cd frontend && npm install && npm run dev
#    http://localhost:5173
```

Required keys: `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`.

Optional: `GROQ_API_KEY` and `GEMINI_API_KEY` (better locality matching and contact extraction), `GOOGLE_MAPS_KEY` (walking routes and travel time to your office), `APIFY_KEY` (residential proxying for the batch scrape), and `FACEBOOK_APP_ID` / `FACEBOOK_APP_SECRET` / `JWT_SECRET` / `ENCRYPTION_KEY` (Facebook login).

To skip the login screen in local development, set `VITE_SKIP_AUTH=true` in `frontend/.env`. Leave `LIVE_SCRAPERS` unset to try every portal.

Facebook setup — connecting an account, the groups agent and the daily leads page — is in [docs/facebook.md](docs/facebook.md).
