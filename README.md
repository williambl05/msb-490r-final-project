# Itinera — AI Trip Planner

A single-page web app that generates personalized, day-by-day travel itineraries using Google Gemini's free API. Built as a final project for MSB 490R.

## What it does

Tell Itinera where you're going, when, your budget, and what you're into — it returns a full itinerary with morning/afternoon/evening activities, meal suggestions, a packing list, local tips, and a per-person budget breakdown.

## How to run it

1. Double-click `index.html` (or open it in any modern browser).
2. In the top-right corner, click **Set key**.
3. Paste a Google Gemini API key. Get one free at <https://aistudio.google.com/app/apikey> — sign in with a Google account, click "Create API key", copy, paste. The key is stored only in your browser.
4. Fill out the trip form (or click **Try a sample trip** for a quick demo) and click **Plan my trip**.

Results take 15–40 seconds on the free tier. You can print/save as PDF or download the raw JSON plan.

## Tech

- One static HTML file. No build step, no server.
- Calls Google's Generative Language API directly with `fetch` using the browser key.
- Uses Gemini's structured-output mode (`responseSchema`) so the response is always valid JSON matching a defined schema — that's what makes the clean day-card rendering possible instead of a wall of markdown.
- Model: `gemini-2.5-flash` by default (free tier: ~250 requests/day). You can switch to `gemini-2.5-flash-lite` in the key modal if you want a higher daily limit (~1,000/day), or `gemini-2.5-pro` for best quality but a much lower daily limit (~100/day).
- As of April 2026, `gemini-2.0-flash` is deprecated (shutdown September 2026), which is why this project uses the 2.5 family.

## Privacy

The API key and your trip inputs never leave your browser except for the single request to Google's API endpoint. Nothing is sent to any server I control, because there is no server.

## Files

- `index.html` — the entire app (HTML + CSS + JS inline)
- `DEVELOPMENT_LOG.md` — how GenAI was used to build and run this project
- `VIDEO_SCRIPT.md` — outline for the assignment video

## Known limitations

- AI-generated itineraries can get details wrong (opening hours, prices, occasionally restaurant names). Always verify before booking.
- Free-tier rate limits apply. If you hit one, wait ~60 seconds.
- No multi-city or multi-traveler-profile support yet.
