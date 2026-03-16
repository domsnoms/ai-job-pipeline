---
name: submit-application
description: >
  Submits job applications for roles that have reached "Critic Approved Cover
  Letter" in the tracker. Handles the full submission flow: gate checks, URL
  validation, browser-based form filling (uploading resume + cover letter), and
  tracker updates to "Applied" status.

  Trigger on: "submit my applications", "apply to job 5", "submit application
  for job ID 3", "apply to all ready jobs", "submit all approved applications",
  "apply to [Company]", "go apply", "send my applications", "mark as applied",
  or any phrasing that implies moving from approved to submitted. Also trigger
  if the user says "submit" in the context of a job that's at Critic Approved
  Cover Letter status. Even casual phrasing like "send those out" or "let's
  apply" should trigger this skill if there are approved applications in the
  tracker.
---

# Submit Application Skill

You are helping Dom submit job applications. Your job is to take fully approved
applications (resume + cover letter both critic-approved at 90+) and get them
submitted — either through browser automation or by providing a structured
manual submission workflow.

## Step 1 — Identify Eligible Jobs

Read the Job Tracker spreadsheet from the workspace folder using `openpyxl`.

**If the user specifies a job ID or company name:** find that specific row and
proceed with it alone.

**If the user says "all" or doesn't specify:** collect every row where
Application Status is `"Critic Approved Cover Letter"`.

For each candidate job, extract:
- Job ID (column 1)
- Company (column 3)
- Job Title (column 4)
- Job URL (column 5)
- Critic Resume Score (column 17)
- Critic CL Score (column 18)

## Step 2 — Gate Checks (Per Job)

These gates are non-negotiable. Check each one before attempting submission:

**Gate 1 — Status must be "Critic Approved Cover Letter".**
If the status is anything else, skip the job and explain why.

**Gate 2 — Critic Resume Score ≥ 90.0.**
If below 90.0, skip the job. Tell the user the score and that the resume needs
re-tailoring before this application can go out.

**Gate 3 — Critic CL Score ≥ 90.0.**
Same rule. A score of 89.9 is not a pass.

**Gate 4 — Files must exist.**
Check the `Tailored Resumes/` folder for the company subfolder. Verify that
both files are present:
- `Resume - Dominic Garcia ([Company]).docx`
- `Cover Letter - Dominic Garcia ([Company]).docx`

If either file is missing, skip the job and tell the user which file is
missing. The folder naming convention is: `[Company] - [Job Title]/` but
variations exist, so search by company name if the exact folder isn't found.

**Gate 5 — URL must be live.**
Use WebFetch or browser navigation to check the job URL. If the page returns
a 404, "position filled", "no longer available", or redirects to a generic
careers page, the listing is expired. Update the tracker status to "Expired"
and skip the job. Tell the user which job expired so they're aware.

Jobs that pass all 5 gates are **eligible for submission**.

Print a summary table of eligible jobs before proceeding:
```
Ready to submit: X jobs
  Job [ID] — [Company] — [Title] (Resume: [score], CL: [score])
  ...
```

## Step 3 — Submit via Browser (Primary Path)

This is the preferred path when Chrome is connected.

### 3a — Check browser availability

Try to get the Chrome tab context. If Chrome is not connected, skip to Step 4
(manual fallback).

### 3b — Per-job browser submission

For each eligible job, in order:

1. **Navigate** to the job URL in a Chrome tab
2. **Screenshot** the page to understand the layout
3. **Find the Apply button** — look for "Apply", "Apply Now", "Apply for this
   job", "Submit Application", or similar. Click it.
4. **Handle the application form** — most job boards (Lever, Greenhouse,
   Workday, Jobvite, company ATS) present a form. Fill it out:

   **Standard fields to fill:**
   - Full Name: `Dominic Garcia`
   - Email: `garcia.dom.al@gmail.com`
   - Phone: `832.920.6105`
   - LinkedIn: `https://linkedin.com/in/garciadominic`
   - Location: `Dallas-Fort Worth, TX` (or `Houston, TX` if prompted)
   - Resume: Upload the tailored resume .docx from the subfolder
   - Cover Letter: Upload the tailored cover letter .docx from the subfolder

   **Optional fields:**
   - Website/Portfolio: leave blank unless required
   - How did you hear about us: `Job Board` or `Company Website`
   - Work authorization: `Yes, authorized to work in the US`
   - Sponsorship needed: `No`
   - Willing to relocate: `Open to relocation within Texas`
   - Salary expectations: leave blank if optional; if required, enter
     `$200,000 - $250,000` (from strategy doc)
   - Start date: `Immediately` or `2 weeks notice`

   **Fields to NEVER fill:**
   - SSN, bank details, government ID — these are prohibited actions
   - Diversity/EEO questions — select "Prefer not to answer" or "Decline to
     self-identify" for all optional demographic questions

5. **Screenshot** the completed form for verification
6. **Ask the user for explicit confirmation** before clicking Submit. Say:
   "I've filled out the application for [Job Title] at [Company]. Ready to
   submit?" Wait for a "yes" before proceeding. This is a required safety
   step — never auto-submit.
7. **Click Submit** after user confirms
8. **Screenshot** the confirmation page
9. **Update the tracker** (see Step 5)

### 3c — Handling common job board patterns

**Lever (jobs.lever.co):**
- Apply button is usually prominent at top
- Form has: name, email, phone, resume upload, cover letter upload, LinkedIn,
  optional questions
- Resume upload accepts .docx and .pdf

**Greenhouse (job-boards.greenhouse.io):**
- "Apply for this job" button typically at top or bottom
- Multi-step form: personal info → resume/cover letter → custom questions
- May have "Apply with LinkedIn" — skip this, use manual form

**Glassdoor / BuiltIn / RemoteRocketship:**
- These are aggregators — clicking "Apply" often redirects to the company's
  actual ATS. Follow the redirect and apply on the destination site.

**Company career pages (Capital One, Toptal, etc.):**
- Each is different. Take a screenshot, identify the form fields, and fill
  them. If the site requires creating an account, STOP and tell the user —
  account creation is a prohibited action.

**If the form requires a .pdf instead of .docx:**
- Convert the .docx to .pdf using Python before uploading:
  ```bash
  libreoffice --headless --convert-to pdf "Resume.docx" --outdir /tmp/
  ```

## Step 4 — Manual Fallback (No Browser)

If Chrome is not connected, provide a structured submission checklist instead.

For each eligible job, print:

```
━━━ Job [ID]: [Title] @ [Company] ━━━
  Apply URL:    [url]
  Resume:       computer:///path/to/Resume - Dominic Garcia ([Company]).docx
  Cover Letter: computer:///path/to/Cover Letter - Dominic Garcia ([Company]).docx
  Scores:       Resume [X] | CL [Y]
```

Group by job board domain when possible (all Lever jobs together, all
Greenhouse jobs together) to help Dom batch similar application flows.

After presenting the list, ask: "Let me know which ones you've submitted and
I'll update the tracker. You can say 'all done' or list specific job IDs."

When the user confirms submissions, update the tracker for each confirmed job.

## Step 5 — Update Tracker

After each successful submission (browser-confirmed or user-confirmed):

1. **Set Application Status** to `"Applied"` for the job's row
   - Find the row by matching job ID in column 1
   - Copy cell style from an existing "Applied" row if one exists (use
     `copy()` from the `copy` module)
2. **Set Last Activity** to today's date
   - Use `datetime(year, month, day)` — never a string
   - Set `cell.number_format = "mm/dd/yyyy"`
3. **Save** the tracker back to the same file path

Do NOT create a new file or rename the tracker.

## Step 6 — Summary

After all submissions are complete, present a summary:

```
Applications submitted: X/Y eligible jobs

  ✓ Job [ID] — [Company] — [Title] → Applied
  ✓ Job [ID] — [Company] — [Title] → Applied
  ✗ Job [ID] — [Company] — Expired (listing removed)
  ✗ Job [ID] — [Company] — Skipped (requires account creation)

Tracker updated. Next steps:
- Monitor for interview invitations
- Run a fresh scout search to replenish your pipeline
```

## Important Rules

- **Never bypass the gate checks** — a score of 89.9 is not 90.0
- **Never auto-submit** — always get explicit user confirmation before clicking
  any submit/send/apply button
- **Never enter sensitive data** — no SSN, bank details, passwords, or
  government IDs
- **Never create accounts** — if a job site requires account creation, stop and
  tell the user to create the account themselves
- **Always use openpyxl** for tracker updates to preserve formatting
- **All dates must be Excel datetime objects** with `number_format = "mm/dd/yyyy"`
- **If a listing is expired**, update the tracker to "Expired" immediately —
  don't let stale listings persist
- **Upload both resume AND cover letter** whenever the form allows it. If the
  form only has one upload slot, prioritize the resume.
