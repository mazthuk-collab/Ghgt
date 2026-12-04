# UAE Job Hunt — Shared Brief for Every Search Agent

Today is **2026-12-04**. You are one of many agents searching in parallel, each in its own "lane".
Stay in your lane (given in your prompt) so the team does not duplicate work. Overlap at the edges is OK.

## The candidate (anonymised — never put a name, phone or email into any search or web request)
- 8+ years in food & beverage. Currently based in Amman, Jordan; wants to relocate to **Dubai / anywhere in the UAE**.
  Will most likely need an **employer-sponsored UAE employment visa** (roles that hire from abroad / provide visa are a big plus).
- Languages: Arabic (native), English (fluent). Some schooling in Ireland (High School Diploma in Restaurant & Hotel Mgmt / F&B Service).
- Certifications: HACCP Levels 1 & 2; Advanced Course in Restaurant & Café Management; Customer Service & Team Leadership workshop.
- Experience:
  - **Line Cook / Kitchen Chef**, busy pub + fine-dining kitchen, Ireland (Jul 2025 – Jul 2026): grill, fryer, pasta stations;
    burgers, steaks to temperature, fish & chips, fresh pasta & sauces; mise en place, portion control, HACCP, allergens.
  - **Cloud Kitchen Founder & Owner** (2022–2025), two brands: a waffle/crepe/coffee/breakfast brand and a smash-burger /
    crispy-chicken brand. Recipe & signature-sauce development, procurement, QC, hiring and training staff.
  - **Coffee Shop Manager** (2020–2022): opened a coffee shop from scratch — menu design, recruiting, training, marketing, ops.
  - **Barista & Chef** (2018–2020), coffee shop: hot & cold beverages, customer service, menu development.
  - **Waffle & Crepe Chef** (2017–2018).

## Target roles (any of these)
- Coffee: Barista, Senior/Head Barista, Barista Trainer, Coffee Bar Supervisor, Café Supervisor
- Kitchen: Line Cook, Grill Cook, Burger Chef, Commis I/II/III, Demi Chef de Partie, Chef de Partie (hot kitchen / grill / breakfast / all-day dining),
  Breakfast/Brunch Chef, **Waffle / Crepe / Dessert-station chef**, Cook for cafés, casual dining, burger joints, cloud kitchens
- Management: Café Manager, Assistant Café/Restaurant Manager, Outlet Supervisor/Manager, Kitchen Supervisor/Junior Sous Chef (casual concepts),
  Cloud-kitchen / Dark-kitchen Manager or Head Chef, pre-opening team roles

## Fit rating
- **High**: barista/coffee roles; waffle/crepe/dessert/breakfast/brunch stations; burger/grill/line cook; commis–CDP in cafés, casual dining,
  burger or all-day-dining concepts; café supervisor/manager/assistant manager. Extra credit if visa/accommodation provided or "hiring from abroad".
- **Medium**: hotel commis/CDP in unrelated sections, kitchen supervisor, sous chef at casual concepts, F&B attendant/supervisor.
- **Low**: needs a degree, executive/head chef of large ops, specialised patisserie/sushi/etc., strict "UAE experience only" or
  "must be inside UAE on own visa" (still record it, just mark Low and note it).
Note any nationality / gender / age restrictions, and "UAE driving licence required", in `requirements`.

## Freshness
Prefer postings from roughly **Oct–Dec 2026**. Older postings only if the page still shows them as open. Always record the posted date
(YYYY-MM-DD) or "unknown". Company careers pages that are always hiring are fine — note that.

## Scam check (UAE hospitality has many)
Put a note in `red_flags` if: they ask the candidate to pay any fee (visa, processing, training, medical) — UAE law forbids charging
workers recruitment fees; WhatsApp/Gmail-only contact with no identifiable company; salary far above market (e.g. barista > AED 10k);
"agency" with no trade licence or web presence. Don't drop such leads silently — flag them.

## Rules
- **Research only.** Do NOT apply, submit forms, create accounts, or message anyone.
- **Never invent** a listing, URL, salary, date or employer. If you only saw it in a search snippet and could not open the page,
  set `verified: false`. Quality over quantity — but do dig: aim for **15–40 real leads** in your lane if they exist.
- Web access: use the `WebSearch` tool a lot (vary queries: role × emirate × board; use `site:` operators; `mode: "standard"` first,
  `"extended"` when results are thin or stale). If you have a `WebFetch` tool, use it to open listings and confirm details.
  Do NOT use curl/wget/Bash for the web — the network proxy blocks job sites from the shell.
- Prefer the most direct link (the posting itself or the employer's careers page) over aggregator search pages.

## Output — write exactly one file
Write a JSON array to `/home/user/Ghgt/job-hunt/leads/<your-lane-id>.json` (lane id is in your prompt). One object per lead:

```json
{
  "title": "Barista",
  "employer": "Company name (or 'Undisclosed via <agency>')",
  "location": "Dubai — Jumeirah Lake Towers",
  "category": "barista | kitchen | waffle-crepe-dessert | management | other",
  "source": "Bayt / LinkedIn / company careers page / ...",
  "url": "https://...direct link...",
  "posted": "2026-11-20 or unknown",
  "salary": "AED 3,500–4,500 + accommodation (or empty)",
  "benefits": "visa, accommodation, transport, meals, flight ... (what's stated)",
  "apply_method": "online form | email: hr@... | walk-in: date, venue | via board",
  "fit": "High | Medium | Low",
  "fit_reason": "one line why",
  "requirements": "key requirements & restrictions",
  "red_flags": "",
  "verified": true
}
```
Use only plain double-quoted JSON (no comments, no trailing commas). Validate it parses before finishing
(e.g. `python3 -c "import json;json.load(open('<file>'))"`).

## Final reply to the coordinator (keep it short — under 250 words)
1. Number of leads written (and how many High fit).
2. Top 5 leads: title — employer — emirate — URL.
3. One or two lane-specific insights (e.g. "Hotel X is running a mass hiring drive", "Bayt listings mostly require UAE residence").
