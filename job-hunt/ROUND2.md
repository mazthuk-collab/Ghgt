# Round 2 — Verify & Harvest (read BRIEF.md first; this file adds to it)

Round 1 produced ~445 unique leads, but **none were verified** (the job sites were blocked). The session can now open these
hosts with the **WebFetch** tool:
www.bayt.com, ae.indeed.com, www.gulftalent.com, www.naukrigulf.com, www.talentmate.com, www.founditgulf.com, www.linkedin.com,
jobs.kerzner.com, careers.accor.com, careers.marriott.com, jobs.hilton.com, www.emiratesgroupcareers.com, jobsearch.alshaya.com,
careers.ounass.com, apply.workable.com, jobs.lever.co, app.qureos.com, www.catererglobal.com, jobxdubai.com, www.harri.com.
Some of them (Bayt, Indeed, GulfTalent) may still refuse automated fetches with 401/403 — if so, say so and move on; do NOT try to
get around a site's blocking (no fake user-agents, no curl, no proxies). Any other host is not reachable at all.

## Extra rules for round 2
- **WebFetch first, WebSearch sparingly.** All agents share ~200 web searches in total. Site agents: at most ~8 WebSearch calls.
  Gap-search agents: at most ~20.
- **Write your output file early and often** — rewrite the full JSON array after every ~5 leads, so nothing is lost if you are
  interrupted (a usage limit stopped most round-1 agents mid-run).
- Output: `/home/user/Ghgt/job-hunt/round2/<your-id>.json` — same lead objects as BRIEF.md, plus two fields:
  - `"status"`: `"open"` (page shows it active / accepting applications) | `"closed"` (expired, removed, "no longer accepting")
    | `"unknown"` (could not load or unclear)
  - `"origin"`: `"existing"` (a lead from your input file, re-checked) | `"new"` (found this round)
- `verified: true` only when you opened the actual posting page yourself and it is open. Fill `posted`, `salary`, `benefits`,
  `apply_method` and `requirements` from the page itself. Correct the employer/title/location if the page differs.
- Keep `url` the posting's canonical URL (for existing leads keep the same URL unless it redirects to a canonical one).
- Re-rate `fit` from the real requirements (e.g. "must be in UAE / own visa" → note it; nationality/gender limits → note it).
- Include closed leads too (status "closed") so we know not to apply — but don't spend long on them.
- Final reply: under 200 words — counts (checked / open / closed / unknown / new), top 5 open High-fit leads (title — employer —
  emirate — URL), and one insight.
