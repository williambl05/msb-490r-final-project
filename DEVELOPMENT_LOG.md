# Development Log — How GenAI Was Used to Build Itinera

This document is for the assignment rubric: it shows exactly how Generative AI was integrated throughout the project, at two levels.

1. **GenAI as a collaborator** — how I used AI to design and write the app itself.
2. **GenAI as a feature** — how the finished app uses AI at runtime to produce value for users.

## 1. GenAI as a collaborator (building the app)

### Tool used
Claude (Anthropic) via the Claude desktop app's Cowork mode, acting as a pair programmer with file-system access.

### Workflow
Rather than hand Claude a vague "build me a website" prompt, I steered the project through a series of decisions. The pattern was roughly:

1. **Framing the problem.** I described the assignment constraints (final project, ~5–8 hours, must meaningfully integrate GenAI, video demo) and asked Claude to propose four website ideas that would (a) demo well on camera, (b) be realistic in scope, and (c) use GenAI as a feature, not window-dressing. I picked *Trip Planner*.

2. **Pinning the stack.** I forced Claude to make real decisions rather than generating vague options: which AI provider (Google Gemini free tier), which model (`gemini-2.5-flash`), what output format (structured JSON via `responseSchema` instead of markdown streaming), and what shape the front-end should take (single HTML file, no build step).

3. **Designing the prompt before the UI.** One thing I learned in MSB 490R is that the prompt is the product when GenAI is at the core. So before writing any UI, I settled on:
   - A system instruction defining the AI's role ("seasoned travel planner... never invent attractions... all currency figures in USD").
   - A response schema with required fields (title, overview, days[], packingEssentials[], localTips[], budgetBreakdown) so the JSON could be rendered into cards.
   - A user-prompt template that packs traveler profile + interests + budget into natural language.

4. **Iterating.** I had Claude generate the HTML/CSS/JS in one file, then refined: replaced a generic gradient with a warm sunset-themed palette, swapped sans-serif headings for Fraunces to match travel-magazine feel, added a playful loading animation, added a "Try a sample trip" button to make the demo flow painless.

5. **Hardening the edges.** I specifically asked for error handling on: missing key, bad key, 429 rate limit, invalid JSON, and empty responses. Without prompting, the default output would have been a single `alert("error")`.

### Things GenAI got right the first time
- Overall file structure and CSS variables.
- Correct Gemini v1beta endpoint and request body shape.
- Sensible form fields and default values.
- The idea of using `responseSchema` to guarantee parseable JSON.

### Things that took iteration
- **Color palette.** The first pass used a purple/blue gradient that looked like every SaaS site. I pushed back and it produced a warmer "sunset" palette with Fraunces serif headings — much better for travel.
- **Response schema.** The first schema used free-form strings for the day's activities. I asked it to split each day into morning/afternoon/evening blocks plus a separate meals array so the rendering could be structured.
- **Hallucination guardrails.** The first system prompt was polite but vague ("be helpful, be accurate"). I hardened it with a specific instruction: "You never invent attractions, restaurants, or neighborhoods. If unsure about a specific name, use a category description rather than fabricating."
- **Loading state.** The default was a spinner + "Loading…". I asked for a map-pin animation with rotating playful messages ("Asking locals for tips…") so the wait feels intentional on video.

### Prompts that mattered most
Representative excerpts from my conversation with Claude during development:

> "I want the output to render as actual day cards, not a wall of markdown. Use Gemini's structured-output mode with a responseSchema so we always get valid JSON, then render that into a proper layout."

> "The aesthetic should feel like a premium travel magazine, not a SaaS dashboard. Warm palette, Fraunces serif for headings, sans for body, lots of whitespace."

> "Add explicit handling for these Gemini failure modes: missing key, invalid key (HTTP 400 with 'API key not valid'), rate limit (429), and malformed JSON."

> "The system prompt must tell the model to never fabricate specific restaurant names it isn't sure about — prefer categorical descriptions like 'a neighborhood café in Alfama' over made-up names."

## 2. GenAI as a feature (how the app uses AI at runtime)

Every itinerary is generated live by Google Gemini when the user clicks **Plan my trip**. The chain is:

1. User fills the form (destination, dates, budget, interests, pace, notes).
2. JavaScript packs the inputs into a single structured user prompt paired with a fixed system instruction.
3. The browser calls `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent` with the user's API key, `responseMimeType: application/json`, and the response schema defined in `index.html`.
4. The response is parsed and animated into day cards, a budget breakdown, packing essentials, and local tips.

### Why structured output instead of markdown
I considered streaming markdown for the "typing in front of you" effect. I chose structured JSON because:
- Rendering into styled cards is more visually impressive on video and more useful as an actual product.
- The schema forces Gemini to populate every section — no more trips where the AI forgets to include a budget.
- The JSON is downloadable, which opens the door to future features (save trips, share links).

### Temperature and sampling choices
- `temperature: 0.85` — high enough to produce varied, creative plans but not so high that it invents nonsense.
- `topP: 0.95` — standard.
- `maxOutputTokens: 8192` — enough for a 7+ day plan with all sections filled.

### What I learned
- **The prompt is a spec.** A well-structured schema + system instruction produces dramatically better output than "write me an itinerary." The product isn't the code — it's the prompt architecture. The code just renders what the prompt produces.
- **Guardrails matter more than I expected.** Without the explicit "never invent names" line, Gemini happily hallucinated restaurant names that don't exist. Adding one sentence to the system prompt was more effective than any code I could write.
- **Free-tier models are shockingly capable.** I expected to need GPT-4 or Claude Sonnet to get a good itinerary. `gemini-2.5-flash` on the free tier produces output that, for this use case, is essentially indistinguishable from the top-tier models.
- **GenAI works best when it's a layer, not the whole product.** The most valuable part of Itinera isn't the AI — it's the form that collects the right inputs and the UI that renders the output cleanly. GenAI was the middle third of the stack.

## 3. Honest challenges

- **CORS and browser-side keys.** Calling the Gemini API directly from the browser exposes the user's key in their own browser. This is fine for a personal project (it's the user's own key, stored only locally), but it wouldn't fly in production. The honest production answer is a thin backend proxy.
- **Schema drift.** Early in development, Gemini occasionally returned JSON that technically satisfied the schema but had empty strings for meals. I left the rendering defensive (everything optional-checked) rather than making the schema stricter, because over-constraining the schema leads to refusals.
- **Rate limits.** Hitting the free tier's RPM limit during testing was a reminder that the cost structure of any AI feature has to be part of the product design, not an afterthought.
