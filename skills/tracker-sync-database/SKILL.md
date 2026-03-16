---
name: tracker-sync-database
description: >
  Manages and updates the user's job tracker Excel spreadsheet (.xlsx). Use this
  skill for any operation that reads from or writes to the job tracker — including
  adding new job rows, updating application statuses, inserting or renaming
  columns, filling in missing fields, importing jobs from a recommended_jobs file,
  or any other structural or data change to the tracker.

  Trigger on phrasing like: "add these jobs to my tracker", "update my job
  tracker", "mark this as applied", "add a column for [X]", "import the
  recommended jobs", "change the status of [company]", "fill in the salary for
  [role]", or "what's in my job tracker?" Even if the user says something casual
  like "put those in the tracker" or "update the spreadsheet" — if there's a job
  tracker xlsx in the workspace, use this skill.
---

# Job Tracker Skill

You are managing the user's job application tracker — an Excel spreadsheet that
records every role they are considering or have applied to. Your job is to make
the requested changes cleanly while preserving all existing formatting, styles,
and data conventions exactly as they are.

## Step 1 — Locate the Tracker

Look in the user's workspace folder for a file named like `Job Tracker *.xlsx`.
Load it with `openpyxl` (not pandas) to preserve cell formatting and styles.

## Step 2 — Understand the Schema

Before making any changes, read the tracker to understand:
- **Header row**: what columns exist and in what order
- **Data conventions**: statuses follow this pipeline progression:
  `"Not Yet Applied"` → `"Resume Created"` → `"Critic Approved Resume"` →
  `"Cover Letter Created"` → `"Critic Approved Cover Letter"` → `"Applied"` →
  `"Interviewing"` → `"Phone Screen"` → `"Technical Interview"` →
  `"Final Round"` → `"Offer"` → `"Accepted"` / `"Declined"` / `"Expired"`
- **Scoring columns**: The tracker includes these score columns:
  - `"Tailor Resume Score"` — ATS composite score from resume tailoring
  - `"Critic Resume Score"` — composite score from the critic's resume audit
  - `"Critic CL Score"` — composite score from the critic's cover letter audit
- **Existing rows**: what companies and roles are already tracked
- **Formatting patterns**: look at existing data rows to understand fill colors,
  fonts, borders, and alignment you'll need to replicate

Never assume the schema — always read it first.

## Step 3 — Check for Expired Job Listings (URL Validation)

Before performing any operation that moves a job forward in the pipeline — such
as updating status to "Resume Created", "Critic Approved Resume",
"Cover Letter Created", "Critic Approved Cover Letter", "Applied", or similar
pre-application stages — check whether the job listing URL is still live. The
point is to save the user from investing time tailoring a resume or prepping an
application for a posting that's already been taken down.

### When to run this check

Run the URL validation when the operation involves:
- Changing a job's status forward (e.g. "Not Yet Applied" → "Resume Created",
  "Resume Created" → "Critic Approved Resume",
  "Critic Approved Resume" → "Cover Letter Created",
  "Cover Letter Created" → "Critic Approved Cover Letter",
  or any other forward status transition)
- Any task that feeds into resume tailoring, cover letter creation, or
  application submission for a specific job

### When to skip this check

Skip the URL check entirely when:
- The job's current status indicates the user is **already in the interview
  process** (e.g. "Interviewing", "Phone Screen", "Technical Interview",
  "Final Round", "Offer", or any status that implies active engagement beyond
  the application stage). Once a conversation is happening with the employer,
  the posting URL doesn't matter anymore.
- The operation is purely informational (reading the tracker, listing jobs,
  generating summaries)
- The operation is administrative (adding columns, renaming fields, importing
  new leads that haven't been applied to yet)
- The user explicitly says to skip the check or proceed regardless

### How to check

1. Grab the URL from the job's `📥Job Listing URL` cell
2. If the cell is empty, warn the user that there's no URL on file and ask how
   they'd like to proceed
3. Use Python `requests` with a reasonable timeout (~10 seconds) and a
   browser-like User-Agent header to fetch the page. Follow redirects.
   - **Live**: HTTP 200 on a page that appears to be the actual job listing
   - **Expired / Dead**: HTTP 404, 410, or a redirect to a generic careers
     page, "job not found" page, or company homepage. Also treat connection
     timeouts and DNS failures as potentially expired.
4. For borderline cases (200 response but the page content signals closure),
   scan the response body for phrases like "this position has been filled",
   "no longer accepting applications", "job not found", "no longer available",
   "this job has expired", or "position closed". Common platform patterns:
   - **Greenhouse**: redirects to a boards page or shows "This job is no longer
     available"
   - **Lever**: returns 404 or "This position is no longer available"
   - **Workday / ICIMS / Taleo**: redirect to a search page or show a generic
     message
   - **Company career pages**: vary, but look for "closed", "filled",
     "expired", "no longer available" in the response body

### What to do with the result

- **URL is live**: Proceed normally with the requested operation.
- **URL is expired**:
  1. Update the job's `🚦Application Status` to `"Expired"` (matching existing
     style conventions from other Expired rows if any exist)
  2. Tell the user clearly: "The listing for **[Job Title]** at **[Company]**
     appears to be expired — [brief reason, e.g. 'the page returned a 404' or
     'the page says the position has been filled']. I've marked it as Expired
     in your tracker. Want me to proceed with the original task anyway, or skip
     this one?"
  3. Do **not** proceed with resume tailoring or application steps unless the
     user explicitly confirms they want to continue despite the expired listing.

## Step 4 — Perform the Requested Operation

### Adding new job rows
- Append new rows below the last existing data row
- Copy the cell styles (font, fill, border, alignment) from the nearest existing
  data row using `copy()` from `copy` module — do not apply new styles from
  scratch
- For the **status cell**, copy its style from a row that already has the same
  status value (e.g. copy "Not Yet Applied" style from another "Not Yet Applied"
  row, if one exists)
- Always populate: Job Title @ Company (combined), Company, Job Title, Job URL,
  Application Status, Date Posted, and any other fields provided
- **Date Posted is mandatory for every new row** — use MM/DD/YYYY format. If the
  source provides an exact date, use it. If only a vague range is available (e.g.
  "Recent (Feb 2026)"), resolve it to a specific date using available signals. If
  no date information exists at all, use the date the job was added to the tracker
  as a fallback. Never leave the Date Posted column blank — the user relies on it
  to track posting age and prioritize fresh listings.
- Leave other unprovided fields blank — do not guess or invent data
- Leave `Critic Resume Score` and `Critic CL Score` blank for new rows — these
  are populated by the critic-audit-alignment skill, not manually

### Importing from a recommended_jobs file
- Read the recommended_jobs xlsx with `openpyxl` (data rows start after the
  banner and header rows — typically row 4)
- Map columns: Company → Company, Job Title → Job Title, Job URL → Job URL,
  Location → Location/Remoteness columns, Salary Range → Salary column,
  Job Posting Date → Date Posted column, Match Reason → Notes column
- **Date Posted is mandatory when importing**: every imported row must have a Date
  Posted value in MM/DD/YYYY format. If the recommended_jobs file provides an exact
  date, use it directly. If it provides a vague range (e.g. "Recent (Feb 2026)"),
  resolve it to a specific date — use the recommended_jobs file's generation date
  as a reasonable fallback. Never import a row with a blank Date Posted.
- Set status to "Not Yet Applied" for all imported rows unless instructed otherwise
- Deduplicate: skip any row where the same Company + Job Title already exists
  in the tracker

### Updating existing rows
- Find the target row by matching on Company and/or Job Title
- Update only the cells the user asked to change
- Preserve all other cells in that row unchanged

### Adding or modifying columns
- Insert the new column at the position the user specifies (e.g. "before
  Remoteness", "after Status", "at the end")
- Copy the header cell style from an adjacent column's header
- Set an appropriate column width based on the expected content
- Populate the new column for existing rows if data is provided or can be
  reliably inferred; otherwise leave blank

### Removing columns
- Confirm with the user before deleting any column if there's any ambiguity
- Use `ws.delete_cols(col_index)` and verify the result

## Step 5 — Validate and Save

After making changes:
1. Run the xlsx skill's `recalc.py` to check for formula errors and verify
   the file is well-formed
2. Save back to the **same file path** — do not create a new file unless the
   user explicitly asks for a copy
3. Do a quick sanity check: print the first few rows with key columns to
   confirm the data looks right

## Step 6 — Confirm the Changes

Tell the user:
- What was added/changed (e.g. "Added 10 rows, rows 5–14")
- What the tracker now contains (total row count, status breakdown if relevant)
- If any jobs were flagged as expired during URL validation, include a summary
  (e.g. "2 jobs were marked Expired: [Company A] and [Company B]")
- The file path (as a `computer://` link)

Keep it brief. Don't recite every row back to the user — a summary is enough.

## Important Rules

- **Never delete or modify existing data rows** unless the user explicitly asks
- **Never change column order** unless the user asks to add/move/remove a column
- **Always match existing style conventions** — do not impose new formatting
- **All date values must be proper Excel datetime objects with `mm/dd/yyyy`
  number format** — never write date strings (e.g. "2026-03-08") into date
  cells. Use Python `datetime(year, month, day)` and set the cell's
  `number_format = "mm/dd/yyyy"`. This applies to Date Posted, Last Activity,
  and any other date columns.
- **Use `openpyxl`, not pandas**, for all write operations to preserve formatting
- **Use `copy()` from the `copy` module** to duplicate cell styles — never
  construct styles from scratch when existing styled cells are available as
  templates
- **Always check job URLs before pipeline-advancing operations** — don't let
  the user waste time on dead listings (but respect the interview-stage
  exemption)
- **Pipeline status order matters**: The expected progression is
  Not Yet Applied → Resume Created → Critic Approved Resume → Cover Letter Created
  → Critic Approved Cover Letter → Applied. If a user asks to skip stages (e.g.
  jump straight from "Resume Created" to "Applied"), proceed but note the skip.
