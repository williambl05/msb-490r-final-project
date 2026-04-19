# Video Script — Itinera

Target: 7–9 minutes (rubric allows up to 10). Four acts, roughly proportioned. Keep it conversational — don't read this verbatim; treat it as a scaffold.

## Pre-recording checklist

- Open `index.html` in Chrome; make sure the Gemini key is already saved so you don't type it on camera.
- Have a second tab open with `DEVELOPMENT_LOG.md` or the raw `index.html` to show code briefly during Act 3.
- Do one dry-run of the sample trip so you know how long Gemini takes today (free tier varies).
- Close Slack, email, notification popups. Close extra tabs.
- Record in 1080p, screen + mic. Webcam optional but helps personality come through.

## Act 1 — The hook (≈ 45 sec)

**On camera, then cut to the Itinera landing page.**

> "Last summer I spent three hours building a Lisbon itinerary in a spreadsheet. By the time I'd picked restaurants, I'd already lost the energy to actually plan the trip. For my final project in MSB 490R, I built the thing I wished had existed that night: Itinera — an AI trip planner that takes you from 'I want to go to Lisbon' to a full day-by-day plan in under a minute."

## Act 2 — Live demo (≈ 2.5 min)

**Click "Try a sample trip" (pre-filled Lisbon) → talk over the loading animation → walk through the result.**

Things to point out, in order:

1. The form — what it's asking for and *why* those are the right inputs. "Budget and pace matter more than destination. A $500 trip and a $5,000 trip to the same city are completely different experiences."
2. Click **Plan my trip**. While it loads: "The rotating messages here aren't just for fun — this is a 15 to 40-second wait and filling that space is part of why the experience doesn't feel broken."
3. When the result appears, scroll through:
   - Trip title + overview (note: AI personalized it to the interests you selected).
   - A day card — call out morning/afternoon/evening + meals + estimated day cost.
   - Packing essentials and local tips — the kind of thing a human travel agent would mention.
   - Budget breakdown.
4. Show **Print / Save as PDF** and **Download JSON**. The JSON download is the nerdy but important bit — this isn't a black box; the structured data is right there.

## Act 3 — How GenAI actually works here (≈ 2.5 min)

**Cut to the code or the DEVELOPMENT_LOG.md file.**

Make two distinct points — this is where the rubric is looking for depth:

### "GenAI as a collaborator"

> "I didn't just ask an AI 'build me a trip planner.' I used Claude as a pair programmer across roughly a dozen decision points — what to build, what stack, what color palette, what the system prompt should look like. The AI writes fast, but every prompt is a decision I had to make first."

Show one or two specific examples from `DEVELOPMENT_LOG.md`:
- The original color palette being too SaaS-y; you pushed back and got a warm travel-magazine aesthetic.
- The system prompt originally being vague; you added the "never invent restaurant names" guardrail after seeing hallucinations.

### "GenAI as a feature"

Cut to `index.html` and highlight three things:

1. The `SYSTEM_INSTRUCTION` constant — "This is the prompt that defines Itinera's personality and guardrails. It's about 100 words and it's doing more work than the other 500 lines of CSS."
2. The `RESPONSE_SCHEMA` object — "I'm using Gemini's structured-output mode. Instead of asking for markdown and parsing it, I define the exact shape I want: required fields, required keys, types. The API refuses to return invalid JSON. That's how I can render those day cards cleanly."
3. The `generateItinerary` function — "One `fetch` call. The user's API key lives only in their browser — there's no backend. It's a 180-line HTML file that replaces what a travel agent does."

## Act 4 — Reflection (≈ 1.5 min)

**Back to camera. Be specific. This is where the rubric scores "learning."**

Pick 2 or 3 of these honest takeaways — don't list all of them:

- **"The prompt is the product."** The most valuable hours I spent on this weren't on CSS or API plumbing — they were on the system instruction and response schema. When GenAI is at the core of a product, the prompt architecture *is* the engineering.
- **Guardrails > code.** One sentence added to the system prompt ("never invent names you aren't sure about") did more to improve output quality than any code change I made. That was surprising. I'd assumed you'd write validation logic to catch hallucinations; turns out you just ask the model not to hallucinate.
- **Free-tier is real.** I expected to need a premium model (GPT-4, Claude Opus) to get this quality. Gemini 2.0 Flash on the free tier is shockingly good. The cost curve for GenAI products is collapsing faster than I realized.
- **GenAI is a layer, not a product.** Itinera isn't valuable because it calls an LLM. It's valuable because the form asks for the right inputs and the UI renders the output cleanly. The AI is the middle third of the stack; the product design is the other two thirds.
- **What I'd do next.** If I took this further: cache results so the same trip isn't regenerated; add a "regenerate this day" button; add a real backend so the key isn't in the browser; map pins for each day's activities.

**Closing line, on camera:**

> "Thanks for watching. The full source is in a single HTML file — I'd rather you read 600 lines of human-curated AI work than 60,000 lines of framework boilerplate. If you have feedback, I'd love to hear it."

## Things to NOT do

- Don't apologize for the project. It's good.
- Don't read the code line-by-line. Pick the 3 interesting parts.
- Don't show the API key on screen.
- Don't say "as you can see" — show, don't narrate the obvious.
- Don't over-produce. The rubric rewards authenticity over polish.

## Filler lines if you have extra time

- Show what happens with different inputs — a 2-day Paris weekend vs. a 10-day Japan trip — same product, dramatically different output.
- Show the JSON download and open it in a text editor to prove the structured output is real.
- Talk through one failure mode — what happens if you enter a fake destination, or leave the key field blank.
