# Bon Homie — Flat Hunter for Pune

Tell it where you want to live and what you can pay. It searches rental sites live, drops listings without enough photos, matches them to your preferences, finds the nearest Pune Metro station for each flat, and ranks the results.

![Demo: a search for Kothrud and Karve Nagar returns 20 ranked NoBroker listings](docs/demo.gif)

*Recorded on 19 Dec 2026 against live data. The search for Kothrud and Karve Nagar (₹15,000–35,000) scraped 62 listings from NoBroker and ranked 20 of them, each with its nearest metro station and walking distance. The 49-second scrape is sped up 12× in the clip. The WhatsApp button stays disabled because NoBroker doesn't publish owner phone numbers, so the clip ends on the listing's NoBroker page, where you contact the owner.*

## How it works

| Step | Code |
|---|---|
| Scrape (NoBroker API; also MagicBricks, SquareYards, 99acres, Housing.com, Facebook) | `agents/scraper_orchestrator.py`, `agents/scrapers/` |
| Store listings (Supabase) | `db/schema.sql`, `agents/scrapers/base.py` |
| Image filter → preference match → contacts → metro → rank | `agents/*_agent.py` |
| API | `api/main.py` (FastAPI) |
| Web app | `frontend/` (React + Vite + Tailwind) |

Searches are cache-first: listings scraped in the last 6 hours are reused; otherwise the sites are scraped live.

## Run the demo locally

You need a Supabase project with `db/schema.sql` loaded.

```bash
pip install -r requirements.txt
cp .env.example .env        # set SUPABASE_URL and SUPABASE_SERVICE_KEY
LIVE_SCRAPERS=nobroker uvicorn api.main:app --port 8000
```

In a second terminal:

```bash
cd frontend
npm install
VITE_SKIP_AUTH=true npm run dev     # opens http://localhost:5173
```

- `LIVE_SCRAPERS=nobroker` limits live searches to NoBroker's JSON API, the scraper least likely to be blocked. Leave it unset to try every site.
- `VITE_SKIP_AUTH=true` skips the Facebook login screen. Without it you need `FACEBOOK_APP_ID`, `JWT_SECRET` and `ENCRYPTION_KEY` (see `.env.example`).
- Groq, Gemini and Google Maps keys are optional. Without them, matching uses fuzzy text matching and metro distances are straight-line.

## Facebook leads

Facebook groups are collected separately by a groups agent and a daily "Pune Flat Leads" page. See [docs/facebook.md](docs/facebook.md).
