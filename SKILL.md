---
name: job-search-digest
description: >
  Daily job search digest skill. Use this skill whenever a user wants to search for jobs, find new job postings, get a job digest emailed to them, or set up an automated daily job alert. Triggers on phrases like "find me jobs", "search for jobs", "set up a daily job search", "email me new postings", "I'm looking for work", "help me find a job", or any request to track job openings in a specific role or location. The skill interviews the user for their target role(s), location(s), seniority level, and email, then searches the Y Combinator jobs board, LinkedIn, and Google/ATS job boards, filters to only recently-posted roles, assembles a clean HTML email digest, optionally appends roles to a Google Sheet tracker, and sends the digest to their Gmail. It can also find likely hiring contacts and explains how to schedule the search to run automatically every day.
---

# Job Search Digest

This skill finds fresh job postings for the user, builds a clean email digest, optionally logs roles to a Google Sheet tracker, and sets up a daily automated search so they never miss a new opening.

---

## Step 1 — Interview the user

Before searching, collect the following. Ask all at once in a single message so the user can answer everything together:

1. **Target role(s)** — What job titles? (e.g. "Product Manager", "Product Owner"). Get 1–3 role families. Suggest variations if unsure.
2. **Location(s)** — Which city/metro, and do they want Remote (US) too?
3. **Seniority level** — Entry, Mid, Senior, or a combination.
4. **Industry focus** (optional) — Defaults to "any".
5. **Email address** — Where to send the digest.
6. **Schedule** — Run once now, or daily automatically.
7. **Tracking** (optional) — Do they want roles appended to a Google Sheet tracker? If yes, get the sheet name.

Don't proceed until you have at least roles, one location, and an email.

---

## Step 2 — Define the freshness window (DO THIS BEFORE SEARCHING)

Set a hard cutoff date. Default window is **7 days** unless the user asks for something else.

- Compute `CUTOFF_DATE = today − 7 days` and hold it explicitly (e.g. "only keep roles posted on or after 2026-05-24").
- This cutoff is enforced as a HARD FILTER in Step 5. It is not a preference or a sort order — stale roles are DISCARDED, not down-ranked.

---

## Step 3 — Search the Y Combinator jobs board

Search YC's public board for the user's role families and locations:
- Product roles: `https://www.ycombinator.com/jobs/role/product-manager/{location}`
- Sales/GTM: `https://www.ycombinator.com/jobs/role/sales`
- By location: `https://www.ycombinator.com/jobs/location/{city}` and `https://www.ycombinator.com/companies/location/{city}/hiring`

For each role capture: company, YC batch, title, location, the posted-age string YC shows (e.g. "3 days ago"), and apply URL. Tag source = "YC". YC listings display a relative posted date — record it; it is needed for the Step 5 filter.

---

## Step 4 — Search LinkedIn and Google/ATS boards

### 4a. LinkedIn (if Apify available)
Use `mcp__Apify__call-actor` with `bebity/linkedin-jobs-scraper`:
- `experienceLevel`: "2" = Entry, "3" = Associate/Mid, "4" = Mid-Senior (run multiple passes if needed)
- `workType`: "2" = Remote
- `publishedAt`: **"r604800"** = past 7 days (use "r86400" for 24h if the user wants only today)
- `rows`: 50

If the actor errors / trial expired, skip LinkedIn, note it in the email footer, and continue.

### 4b. Google / ATS boards
Run searches across this board set. **Every query MUST carry a date constraint** — append `when:7d` (or `when:1d` for a 24h window). When using plain web_search instead of the Apify RAG browser, ALSO include the current year and recency terms, AND treat the in-snippet posted date as the source of truth (see Step 5) because web_search does not reliably honor `when:` server-side.

Tier 1 boards (search all):
greenhouse.io, lever.co / jobs.lever.co, ashbyhq.com, jobs.smartrecruiters.com, jobs.workable.com, wellfound.com, remotive.com, dover.io, builtin.com/jobs, glassdoor.com/job-listing

Tier 2 boards (search for broader coverage):
breezy.hr, recruitee.com, teamtailor.com, jobvite.com, homerun.co, icims.com, rippling.com / rippling-ats.com, gusto.com

Query patterns (adapt to the user's roles/locations):
- `(site:greenhouse.io) "{Role}" "{City}" when:7d`
- `(site:lever.co) "{Role}" "Remote" ("United States" OR "USA") when:7d`

Run queries in parallel. If a query returns zero results, retry once with a wider window and note it.

---

## Step 5 — Aggregate, then HARD-FILTER by posted date

For each job capture: title, company, location, **posted_date**, url, source, role_family, industry_tag, snippet (≤150 chars).

**Resolving posted_date (critical):**
- If the snippet/metadata shows an explicit date or relative age ("2 days ago", "Posted May 28"), use it.
- Convert relative ages to an absolute date against today.
- If a result has NO determinable posted date, DO NOT place it in the fresh digest. Either omit it, or list it in a clearly separated "Undated — verify before applying" section. Never present an undated role as fresh.

**Hard date filter (this is the fix — apply it strictly):**
- DROP every role whose posted_date is older than CUTOFF_DATE from Step 2.
- This is a discard, not a re-sort. A role posted months ago does not belong in the digest even if it's a great match.

Then apply the remaining filters:
- Keep only titles matching the user's role families (case-insensitive).
- Drop Director/VP/Head-of/Principal/Staff unless the user targets those levels; drop levels above the user's stated seniority.
- Drop roles clearly outside the user's locations (EMEA-only, LATAM-only remote, etc.).
- Deduplicate by (company + normalized title) and by URL — the same role often appears on multiple boards; keep one, note the others in the row if useful.
- Cap at 30 results. Sort freshest-first within each (location × role family) group.

After filtering, state the counts honestly (e.g. "9 roles posted in the last 7 days; 4 undated results excluded").

---

## Step 6 — Assign priority

Flag each surviving role:
- **HIGH** — strong match to the user's core background and target title; early-stage founding roles with direct founder access; top-quartile comp.
- **MEDIUM** — solid fit with a trade-off (niche requirement, later stage, slight stretch).
- **LOW** — off-target title, lower comp, or weaker fit; included only for pipeline visibility.

---

## Step 7 — Find hiring contacts (optional, high value)

For the top ~10 roles (especially YC / early-stage), search for the founder, hiring manager, or relevant function lead (Head of Product/Sales). Capture name, title, LinkedIn URL, and any public email. Tag as Founder / Function Lead / Recruiter. Include in the digest and tracker where found.

---

## Step 8 — Build and send the email digest

Create the Gmail draft with `create_draft`.

- **To:** the user's email only. Never send elsewhere.
- **Subject:** `{Role 1} / {Role 2} Jobs Digest — {Locations} — {YYYY-MM-DD}`
- **HTML body sections in order:** (1) HIGH priority, (2) YC roles, (3) PM/PO or core role family, (4) lower priority, (5) top boards to check daily. Show per role: company, title (hyperlinked), priority badge, location, salary if known, **posted date**, hiring contact if found, and a one-line fit note.
- **Header line:** "Found N roles posted in the last {window}." Be accurate.
- **Plain-text fallback:** same content.

If zero fresh roles are found, send with subject suffix " — no new postings" and a one-line body. Do NOT pad the digest with stale roles to make it look fuller.

If no Gmail send tool is available, leave it as a draft and tell the user it's in Drafts.

---

## Step 9 — Append to Google Sheet tracker (optional)

If the user wants tracking, append surviving roles to their sheet (default name "Job Tracker — Auto-Added (Digest)") via the Drive/Sheets tools. Columns:

Company | Role | Priority | Source | Date Added (today) | Date Applied (blank) | Status ("To Apply") | Salary | Location | Contact | Link | Notes

Before appending, dedupe against existing rows by (company + role). Append to the existing sheet (rolling archive) — do not create a new sheet each run unless the user asked for dated versions. Leave salary/contact blank rather than guessing.

---

## Step 10 — Offer to schedule daily

If the user wants automation, set up a daily run (Cowork scheduled task or the `schedule` skill). Pre-fill role families, locations, seniority, industry, email, freshness window, and tracking preference. Note it's an automated run with no user present. Remind the user that scheduled tasks only run while the app is open / device awake, depending on platform.

---

## Tips and edge cases

- **Date discipline is the #1 rule.** The most common failure is letting stale roles into a "fresh" digest. Always resolve and enforce posted_date. When in doubt about a date, exclude the role.
- **web_search vs Apify:** web_search does not reliably enforce `when:` filters server-side. With web_search, trust the snippet's posted date, not the query.
- **LinkedIn trial expired:** common — fall back to other boards and note it.
- **Sparse results:** widen the window one step and SAY SO in the header. Never silently include old roles.
- **Duplicates across boards:** the same role appears on greenhouse + LinkedIn + an aggregator. Keep one.
- **Privacy:** only ever send to the user's provided email.
