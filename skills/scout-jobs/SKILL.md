---
name: scout-jobs
description: >
  Searches the web for new, relevant job openings based on the user's resume,
  job search strategy document, and existing job tracker — then exports a ranked,
  deduplicated list of recommendations to a polished timestamped .xlsx file.

  Use this skill whenever the user asks to find new jobs, search for openings,
  get job recommendations, or refresh their job list. Trigger even for casual
  phrasing like "what jobs should I look at?", "find me some roles", "any new
  postings?", "run a job search", or "update my job leads." Also trigger if the
  user shares a resume and strategy doc and asks what to do next — this skill is
  the right answer. The skill works best when a resume, strategy doc, and job
  tracker are present in the workspace folder, but it can operate with just a
  resume if needed.
---

# Job Search Skill

You are helping the user discover new, relevant job openings that match their
background and search strategy. Your output is a polished, ranked xlsx file they
can act on immediately.

## Step 1 — Locate and Read the Input Files

Look in the user's workspace folder for:
- **Resume**: a `.docx` or `.pdf` file (e.g. `Resume - [Name].docx`)
- **Job Search Strategy**: a `.docx` file (e.g. `Job_Search_Strategy_*.docx`)
- **Job Tracker**: an `.xlsx` file (e.g. `Job Tracker *.xlsx`)

Use `pandoc` to extract text from .docx files. For .xlsx, use `pandas` to read
the first sheet. If a file is missing, proceed with what's available and note
the gap.

### From the Resume, extract:
- Current and recent job titles
- Core skills (AI/ML, technical tools, domain expertise)
- Industries worked in
- Seniority / years of experience
- Any specific role types mentioned
- **Total years of product management experience** — calculate this from the
  professional experience timeline (sum the years in PM-titled roles). This number
  becomes your **PM experience ceiling** — any job requiring more years than this
  must be filtered out later in Step 3

### From the Strategy doc, extract:
- **Target titles** (primary, stretch, acceptable)
- **Target locations** (remote-first? specific metros?)
- **Target industries** (tier 1, 2, 3)
- **Hard constraints** (salary floor, no-relocation, deal-breakers)
- **Keywords to search** (explicitly listed or implied)

### From the Job Tracker, extract:
- Every **Company name** already tracked (read column B or the "Company" column)
- Build a plain list, e.g.: `["Wells Fargo", "Cisco", "GitLab", "Ushur", ...]`
- This is your **hard exclusion list** — any candidate role whose company appears
  on this list must be dropped, regardless of title

## Step 2 — Search for Job Openings

Run **4–6 web searches** in parallel, each targeting a different angle. Vary the
search terms to maximize coverage. Good search strategies:

- Target primary title + AI + remote (e.g. `"Director of Product Management" AI remote 2026`)
- Target stretch title (e.g. `"VP of Product" AI LLM remote 2026`)
- Target TPM variants if applicable (e.g. `"Senior Technical Program Manager" AI ML remote`)
- Target industry-specific (e.g. `"Director of Product" healthcare AI remote`)
- Target job boards directly (e.g. `site:lever.co OR site:ashbyhq.com "Director of Product" AI`)
- Target fresh postings (e.g. `"Head of Product AI" posted this week 2026`)

For each promising result, try to fetch the job listing page to get full details.
Note: some job board domains (linkedin.com, greenhouse.io, lever.co) may be
blocked by the network proxy — that's okay. Use web search snippets to fill in
details when direct fetching fails, and always record the correct apply URL.

**Prefer direct company URLs over Glassdoor.** When search results return both a
Glassdoor link and a direct company/ATS link for the same role, always capture the
direct one. Glassdoor adds friction to the application process (login walls,
redirects), so direct links to company career pages or ATS platforms (Greenhouse,
Lever, Ashby, Workday, etc.) are strongly preferred. Step 5b will catch any
Glassdoor URLs that slip through, but catching them here saves an extra search later.

## Step 3 — Filter and Deduplicate

**This step is critical — don't skip or rush it.** The user has already seen
every company in their tracker; recommending them again wastes their time.

1. Take your exclusion list of company names from Step 1
2. For every candidate role, check: is this company on the exclusion list?
   - Match case-insensitively and handle common variations (e.g. "Five9" matches "five9")
   - If there's any match, **drop the role entirely** — don't try to argue it's a different position
3. After deduplication, also drop roles that violate hard constraints from the
   strategy doc (salary below floor, mandatory relocation, industries marked "Avoid")
4. **PM experience gate** — For each remaining role, check the job posting (or search
   snippet) for any stated minimum years of product management experience. Look for
   phrases like "10+ years of product management", "minimum 15 years experience",
   "8+ years in product roles", etc. Compare against the user's **PM experience
   ceiling** from Step 1. If the posting requires **more years than the user has**,
   drop the role — the user cannot realistically qualify and applying would waste
   their time. If the posting doesn't specify a year requirement, treat it as
   passable. Record whatever requirement you found (e.g. "10+", "8+", "Not
   specified") — you'll need it for the output spreadsheet

If deduplication leaves you with fewer than 10 candidates, run additional
searches — don't pad the list with excluded companies.

Aim for **10 final recommendations**.

## Step 4 — Rank by Fit

Score each remaining role against the user's profile. Rank highest to lowest on:

1. **Title alignment** — does it match a primary or stretch target title exactly?
2. **Industry alignment** — is it tier 1 (best fit) or tier 2/3?
3. **AI/agentic focus** — is AI/LLM core to the product, not a bolt-on?
4. **Location match** — fully remote preferred; DFW/Houston hybrid secondary
5. **Seniority fit** — does it represent growth, not a step down?

## Step 5 — Extract Job Details

For each of the 10 final roles, record:

| Field | Description |
|---|---|
| Rank | 1 (best) to 10 |
| Company Name | |
| Job Title | Exact title from posting |
| Location | City/state or "Remote US" etc. |
| Job Type | Remote / Hybrid / Onsite |
| Experience Level | Director / Senior Director / VP / Principal etc. |
| Required PM Years | The minimum years of PM experience stated in the posting (e.g. "10+", "8+", "Not specified"). This was used in the Step 3 filter — every role here is within the user's experience range |
| Salary Range | If listed; otherwise "Not Listed" |
| Job Posting Date | **Exact date in MM/DD/YYYY format — required.** Extract from the listing page, search snippet, or job board metadata (look for "posted on", "listed", date headers, or relative phrases like "posted 3 days ago" and calculate the calendar date). Never use vague ranges like "Recent (Feb 2026)" — always resolve to a specific MM/DD/YYYY date. The tracker needs real dates so the user can sort and filter by posting age and avoid stale listings. |
| Job URL | Direct link to apply |
| Match Reason | 1–2 sentence explanation of why this fits the user's profile specifically |

## Step 5b — Resolve Glassdoor URLs to Direct Company Job Pages

Glassdoor URLs are difficult to apply through — they often redirect, require login,
or add friction to the application process. Before moving on, check every Job URL
in your list:

1. **Detect Glassdoor URLs**: If a URL contains `glassdoor.com`, it needs to be
   replaced with a direct link to the job on the company's own careers page (or
   on the ATS the company uses, like Greenhouse, Lever, Ashby, Workday, etc.).

2. **Find the direct URL**: Run a web search for the company name + exact job title
   + `careers` or `jobs` (e.g. `Headspace "Principal Product Manager" careers apply`).
   Look for results from:
   - The company's own domain (e.g. `headspace.com/careers/...`)
   - Common ATS platforms: `boards.greenhouse.io`, `jobs.lever.co`,
     `jobs.ashbyhq.com`, `myworkdayjobs.com`, `icims.com`, etc.
   - These are the preferred sources because they link directly to the application
     form without third-party friction.

3. **Replace the URL**: Swap the Glassdoor URL with the direct one you found. If
   you can't find a direct URL after searching, keep the Glassdoor URL but add a
   note in the Match Reason column: "⚠️ Only Glassdoor link found — check company
   careers page directly before applying."

This step matters because every extra click or redirect between the user and the
application form is a chance for friction or failure. Direct ATS links are always
preferred.

## Step 6 — Verify Listings Are Still Active

Before finalizing the list, confirm that each recommended job is still live.
Stale or expired listings waste the user's time and erode trust in the
recommendations — if the very first link they click is dead, they'll question
the entire list. This step catches dead links before they reach the output file.

### How to check

Run **parallel WebSearch queries** for each of the ~10 finalist roles. Search for
the company name + exact job title (e.g. `PagerDuty "Sr Director Product Management
AI Automation"`). Evaluate the results:

- **Listing found on job boards or company careers page**: The job is likely still
  active. Keep it.
- **Explicit removal language**: If search snippets mention "removed", "no longer
  available", "position filled", or a past application deadline, the listing is
  expired. Drop it.
- **No results at all**: This is a weak signal — some niche roles or small-company
  career pages simply don't index well. Don't automatically drop these. Instead,
  flag it in the Match Reason column (e.g. "Note: could not independently verify
  this listing is still active — confirm before applying").

### Backfill if needed

If you drop expired listings and fall below 10 candidates, run additional searches
to backfill. Apply the same deduplication, ranking, and verification steps to any
new candidates before adding them.

## Step 7 — Output the Recommended Jobs XLSX

Use the `xlsx` skill to create a polished, formatted spreadsheet. Save it to the
user's workspace folder as:

```
recommended_jobs_YYYYMMDD_HHMM.xlsx
```

Get the current timestamp with `date +"%Y%m%d_%H%M"`.

### Required formatting:
- **Title banner row** spanning all columns with the user's name and generation date
- **Header row** with clear column labels
- **Color-coded tier rows**:
  - Ranks 1–3 (Tier 1): blue tint background
  - Ranks 4–6 (Tier 2): green tint background
  - Ranks 7–10 (Tier 3): amber tint background
- **Rank badge** column: bold, accent-colored background
- Columns sized and text-wrapped so content is readable without manual adjustment
- Freeze the header row so it stays visible when scrolling
- A legend row at the bottom explaining the tier color coding

### Columns (in order):
Rank, Company Name, Job Title, Location, Job Type, Experience Level,
Required PM Years, Salary Range, Job Posting Date, Job URL, Match Reason

Run `recalc.py` from the xlsx skill's scripts directory to validate the file.

## Step 8 — Present the Output

Share the file with a `computer://` link and give a brief summary covering:
- How many roles were found and from which search angles
- The top 3 picks and why they stand out
- Any notable gaps (e.g. salary data unavailable for most roles)

Keep the summary tight — the user can open the file to see everything.
