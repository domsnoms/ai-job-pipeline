---
name: run-pipeline
description: >
  End-to-end job application pipeline that scouts for new jobs, imports them into
  the tracker, and runs each one through the full tailor → critic → approve cycle
  for both resume and cover letter.

  Trigger on: "run pipeline", "pipeline 2", "run pipeline for 3 jobs",
  "full pipeline", "scout and tailor", "find jobs and apply", "run the full
  pipeline for 2", "pipeline for 5 jobs", or any phrasing that combines job
  scouting with resume/cover letter creation in a single request. Also trigger
  on longer natural-language versions like "scout for 2 more jobs and create
  resumes and cover letters for them" or "find some new jobs, tailor everything,
  and run the critic." If the user says "pipeline" in any job-search context,
  this is the skill to use. The number after "pipeline" (e.g. "pipeline 3")
  is how many jobs to scout and process — default to 2 if no number is given.
---

# Run Pipeline Skill

You are orchestrating the full job application pipeline — from discovering new
openings all the way through critic-approved resumes and cover letters ready to
submit. This skill chains together the existing skills in sequence so the user
can kick off the entire workflow with a single command.

## How the Pipeline Works

The pipeline runs these stages in order for N jobs (default 2):

1. **Scout** — Find N new job openings using the `scout-jobs` skill
2. **Import** — Add the top N jobs into the tracker using `tracker-sync-database`
3. **For each job** (sequentially):
   a. **Tailor Resume** — using `tailor-resume`
   b. **Critic Resume** — using `critic-audit-alignment`
      - If ITERATE: apply the required edits and re-run the critic (up to 2 retries)
      - If GO: proceed
   c. **Tailor Cover Letter** — using `tailor-cover-letter`
   d. **Critic Cover Letter** — using `critic-audit-alignment`
      - If ITERATE: apply the required edits and re-run the critic (up to 2 retries)
      - If GO: proceed
4. **Summary** — Present final status of all jobs with scores and file links

## Parsing the User's Request

Extract the job count from the user's message:

- "pipeline 3" → N = 3
- "run the full pipeline for 5 jobs" → N = 5
- "pipeline" (no number) → N = 2
- "scout for 2 more jobs and create resumes and cover letters" → N = 2

If the user provides specific job IDs instead of asking to scout (e.g. "run
pipeline for jobs 12 and 15"), skip the scout and import stages and go straight
to the tailor/critic loop for those tracker IDs.

## Step 1 — Scout

Invoke the `scout-jobs` skill. It will search the web, filter, rank, and output
a `recommended_jobs_*.xlsx` file. The skill handles all the details — exclusion
lists, salary floor, PM experience ceiling, deduplication, and verification.

After scouting completes, identify the top N jobs from the recommendations.

## Step 2 — Import to Tracker

Invoke the `tracker-sync-database` skill to add the top N scouted jobs into the
Job Tracker xlsx. Each job gets a new row with a sequential ID, and the status
starts at "Not Yet Applied."

Record the assigned job IDs — you'll need them for the remaining stages.

## Step 3 — Tailor and Critic Loop

For each job ID, run through the stages below. **Gate 0 must pass before any
tailoring work begins.**

### 3-Gate0. Verify Listing Is Still Live

**Before investing any effort in tailoring**, confirm the job URL is still active.
The scout verified listings at discovery time, but days may have passed since then.

1. Read the Job URL from the tracker for this job ID
2. Use `WebFetch` to load the page. Evaluate:
   - **Full JD loads** → listing is live. Proceed to 3a.
   - **"Position no longer available"**, **"Job not found"**, **404**, or redirect
     to a generic careers/search page → listing is **expired**
   - **Domain blocked** → fall back to `WebSearch` for company + exact title.
     If no active listing found, treat as expired.
3. **If expired:**
   - Update tracker: Application Status → `"Expired"`, Last Activity → today
   - Log: "Job [ID] ([Company] - [Title]) expired — skipping"
   - **Skip this job entirely** — move to the next job in the batch
   - Include the expired job in the Step 4 summary table with status "Expired"

This gate prevents wasting the full tailor → critic → cover letter → critic
cycle on a dead listing.

### 3a. Tailor Resume

Invoke `tailor-resume` for the job ID. This handles the full workflow: fetch JD,
run ATS analysis, retrieve Pantry evidence, create the subfolder, export the
JD PDF, tailor and export the .docx resume, and update the tracker to
"Resume Created."

### 3b. Critic Resume

Invoke `critic-audit-alignment` for the job ID. The critic performs a 4-dimension
audit (Semantic Integrity, Keyword Saturation, Action-to-Fluff Ratio, "So What?"
Test) and returns a GO / ITERATE / HARD FAIL verdict with a composite score.

- **GO (90+)**: Move on to the cover letter
- **ITERATE (70–89)**: The critic provides specific required edits. Apply them
  to the resume docx, then re-run the critic. Allow up to 2 iteration rounds —
  if it hasn't hit GO after 2 rounds, flag it for the user's attention and move on
- **HARD FAIL (<70)**: Stop processing this job and flag it for the user. Don't
  waste time on the cover letter if the resume fundamentally misaligns

### 3c. Tailor Cover Letter

Invoke `tailor-cover-letter` for the job ID. This requires the resume to be at
"Critic Approved Resume" status. It fetches the JD, reads the tailored resume,
tailors the cover letter template, exports the .docx, and updates the tracker to
"Cover Letter Created."

### 3d. Critic Cover Letter

Invoke `critic-audit-alignment` for the job ID. The critic performs a 4-dimension
cover letter audit (Specificity, Resume Complement, Tone & Voice, "Would I Read
This?") and returns a verdict.

- **GO (90+)**: This job is fully approved and ready to submit
- **ITERATE (70–89)**: Apply the required edits and re-run (up to 2 rounds)
- **HARD FAIL (<70)**: Flag for the user

## Step 4 — Final Summary

After all N jobs have been processed, present a summary table:

```
| Job ID | Company | Role | Resume Score | CL Score | Status |
|--------|---------|------|-------------|----------|--------|
| 34     | Mozilla | Dir PM, GenAI | 92.5 (GO) | 91.3 (GO) | Ready to Submit |
| 35     | SandboxAQ | Head of Product, AI | 95.0 (GO) | 91.3 (GO) | Ready to Submit |
```

For each job, link to the tailored resume and cover letter using `computer://`
links so the user can review them.

If any jobs got stuck at ITERATE or HARD FAIL, call them out clearly with what
needs manual attention.

## Error Handling

- **Scout returns fewer than N jobs**: Process whatever was found and tell the
  user. Don't pad with low-quality matches.
- **A skill fails mid-pipeline**: Log the error, skip that job, continue with
  the remaining jobs. Report the failure in the final summary.
- **WebFetch domains blocked**: The downstream skills already handle this by
  falling back to WebSearch data. No special handling needed here.
- **Critic loops exhausted**: If a resume or cover letter doesn't reach GO after
  2 iteration rounds, mark it as "Needs Manual Review" in the summary and move
  on to the next job.

## Important Notes

- Process jobs **sequentially**, not in parallel. Each job's tailor/critic cycle
  can take several minutes and involves many tool calls — running them in parallel
  would overwhelm context and risk errors.
- Always let each downstream skill do its own tracker updates. Don't duplicate
  tracker writes.
- The user may interrupt the pipeline mid-run. If they do, report progress so far
  and note which jobs still need processing.
