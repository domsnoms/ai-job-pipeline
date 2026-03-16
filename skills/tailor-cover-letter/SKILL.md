---
name: tailor-cover-letter
description: >
  Tailors the user's cover letter to a specific job from their job tracker (by job ID) or from a direct URL — producing a polished, company-specific .docx cover letter. Requires resume to be critic-approved (status "Critic Approved Resume") before running.
  Trigger on: "tailor my cover letter for job 5", "write a cover letter for job ID 3", "create a cover letter for [Company]", "customize my cover letter for this role", "draft a cover letter for this posting." Also trigger if the user pastes a job URL and asks for a cover letter, or says "cover letter" in the context of a job application. Runs end-to-end: look up job, fetch JD, read tailored resume, tailor cover letter template, export .docx, update tracker to "Cover Letter Created."
---

# Cover Letter Tailoring Skill

Tailors the user's cover letter template to a specific job posting, producing a
company-specific cover letter that complements the tailored resume and speaks
directly to the role's priorities.

## Inputs

The user provides one of:
- A **job ID** from the Job Tracker xlsx (e.g. "job 4")
- A **job URL** directly

If a job ID is given, look up the URL and details from the tracker first.

---

## Step 1 — Gather Context (in parallel)

Find the workspace folder — it contains the cover letter template, resume,
strategy doc, and tracker. Look for it under the mounted path (e.g. a folder
like `2026 Job Search`).

Read these files at the same time:

**1. Job Tracker** (`Job Recommendations and Tracker/Job Tracker *.xlsx`)
- Find the row matching the given job ID
- Extract: Company, Job Title, Job URL

### Gate Check 0 — Verify Job Listing Is Still Live

**Before checking any other gate**, confirm the listing hasn't expired since the
resume was tailored. Time may have passed between resume approval and cover
letter creation — listings can close in the interim.

1. **Navigate to the Job URL** using `WebFetch`. Evaluate the response:
   - **Full JD visible** → listing is live. Continue to Gate Check 1.
     (Cache the content for Step 2 — no need to re-fetch.)
   - **"Position no longer available"**, **"Job not found"**, **"Posting expired"**,
     or redirect to a generic careers/search page → listing is **expired**.
   - **404 / page fails** → try `WebSearch` for company + exact title. If no
     active listing found, it's expired.
   - **Domain blocked** → fall back to `WebSearch`. If results confirm active
     listing on another URL, update the tracker URL and proceed. If results
     suggest removed/filled, mark expired.

2. **If expired:**
   - Update tracker: set Application Status to `"Expired"`, Last Activity to
     today (openpyxl datetime, `mm/dd/yyyy` format)
   - Tell the user: "The listing for [Job Title] at [Company] has expired since
     the resume was approved. I've updated the tracker."
   - **Stop.** Do not create a cover letter for an expired listing.

### Gate Check 1 — Critic Approved Resume Required

Before proceeding, verify the job's Application Status in the tracker:

- If status is **"Critic Approved Resume"** → proceed with cover letter tailoring
- If status is **"Resume Created"** → stop and tell the user: "The resume for this job hasn't been critic-approved yet. Run the critic first: 'critic job [ID]'"
- If status is **"Not Yet Applied"** or blank → stop and tell the user: "No tailored resume exists for this job yet. Run tailor-resume first: 'tailor my resume for job [ID]'"
- If status is already **"Cover Letter Created"** or later → warn the user a cover letter already exists, ask if they want to overwrite

These gates ensure the pipeline runs in order and no effort is wasted on dead listings.

**2. Cover Letter Template** (`Cover Letter - *.docx` — the template version)
- Use `python-docx` to extract all paragraph text and understand the structure

**3. Base Resume** (`Resume - *.docx` — the base/master version, not a tailored one)
- Use `python-docx` to extract all paragraph text

**4. Tailored Resume** (if one exists for this company)
- Check `Tailored Resumes/[Company Name] - */Resume - *.docx`
- If found, read it — this is the best source for company-specific framing
- If not found, use the base resume

**5. Job Search Strategy** (`Job_Search_Strategy_*.docx`)
- Use `pandoc` to extract tone preferences, key strengths to lead with, and
  positioning priorities

---

## Step 2 — Fetch the Job Description

Try `WebFetch` on the job URL first. If the domain is blocked (many job boards
are), fall back to `WebSearch` using `"[Company]" "[Job Title]" job description`
and fetch from a mirror site (The Muse, Remotech, WorkingNomads, euremotejobs, etc.).

Extract and retain:
- Role overview / about the role
- Responsibilities (what you'll do)
- Requirements / qualifications
- Team and culture signals
- Company mission, values, and recent initiatives
- Key vocabulary and terminology used repeatedly — these are the words to mirror

---

## Step 3 — Draft the Cover Letter Content

Before touching any files, draft the cover letter content in your working
memory. The template has a specific structure with placeholder instructions —
you need to replace each placeholder section with tailored content.

The cover letter template structure is:
1. **Header**: Name and contact info (keep as-is)
2. **Date**: Replace `[Date]` with today's date (e.g. "March 4, 2026")
3. **Salutation**: Replace `[Company – Hiring Team (if applicable)]` with the
   company name and hiring team if known
4. **Opening paragraph**: A confident, specific hook naming the role and company
5. **Achievement paragraph**: 2-3 bullet points mapping directly to the JD's
   top requirements
6. **Closing paragraph**: Tie experience to the company's goals, show enthusiasm,
   call to action
7. **Sign-off**: "Sincerely," + name (keep as-is)

### Writing guidance

**Opening paragraph:**
- Name the exact role and company in the first sentence
- Connect Dominic's headline identity ("Director-level Product leader with 10+
  years in AI-native products") to the company's mission or a specific challenge
  they're solving
- Show genuine knowledge of the company — reference a specific product, recent
  initiative, or market position
- Keep it to 2-3 sentences; confident but not generic

**Achievement bullets:**
- Select 2-3 achievements from the resume (preferably the tailored resume if
  available) that map most directly to this role's top priorities
- Lead each bullet with a quantified result, not a duty
- Mirror the JD's vocabulary — if they say "agentic AI", use "agentic AI", not
  "AI agents"
- Choose different achievements than the ones in the template if the JD calls
  for it; draw from the full resume

**Closing paragraph:**
- Reference something specific about the company — a product, value, or recent
  initiative that resonates
- Tie your experience to their specific goals (not generic "I'd be a great fit")
- End with a confident call to action: "I'd welcome the chance to discuss how
  my experience in [X] can help [Company] achieve [Y]."
- Close with "Thank you for your time and consideration."

### Tone and style
- Professional but warm — not stiff or formulaic
- Confident without arrogance — let the metrics speak
- Specific to this company — a reader should immediately know this wasn't a
  mass-mailed letter
- Concise — the full letter should fit comfortably on one page
- Mirror the tone from the Job Search Strategy document

### Guardrails
- **Never fabricate** experience, titles, companies, dates, or metrics
- All achievements must come from the actual resume
- Don't repeat the resume verbatim — the cover letter should complement it, not
  duplicate it
- Keep the letter to one page

---

## Step 4 — Tailor the Cover Letter File

Tailor by unpacking the docx XML, making surgical text edits, and repacking.
This preserves all original formatting, fonts, and layout.

**Find the docx skill scripts** by looking for `unpack.py` in the skills
directory (usually under `.skills/skills/docx/scripts/office/`). Use `glob`
or `find` if needed.

```bash
# Unpack to a temp directory
python <docx_scripts_path>/unpack.py \
  "<workspace>/Cover Letter - Dominic Garcia (Template).docx" \
  /tmp/cover_letter_unpacked/

# Edit /tmp/cover_letter_unpacked/word/document.xml (see below)

# Pack and validate
python <docx_scripts_path>/pack.py \
  /tmp/cover_letter_unpacked/ \
  "<output_path>/Cover Letter - Dominic Garcia ([Company Name]).docx" \
  --original "<workspace>/Cover Letter - Dominic Garcia (Template).docx"
```

### XML editing approach

The template contains placeholder text in brackets (e.g. `[Date]`,
`[Company – Hiring Team (if applicable)]`, and longer instruction blocks in
square brackets). Replace each placeholder with the drafted content.

**Editing rules:**
- Use the `Edit` tool for each change — not a Python script
- Make the smallest possible change to each target string; don't restructure runs
- Preserve all `<w:rPr>` formatting on every edited run
- Special chars in XML: `&` -> `&amp;`, `<` -> `&lt;`, `>` -> `&gt;`
- Use smart quote entities: `&#x2019;` for apostrophes, `&#x201C;`/`&#x201D;`
  for double quotes
- Never use `\n` in text — use separate `<w:p>` paragraphs
- The bullet points in the template (`•  Designed an agentic AI workflow...`)
  should be replaced with the selected achievement bullets
- After packing, confirm validation PASSED before saving to output path

### What to replace

1. `[Date]` -> today's date (e.g. "March 4, 2026")
2. `[Company – Hiring Team (if applicable)]` -> e.g. "Zoom Hiring Team" or
   just "Zoom"
3. The opening paragraph placeholder (the text starting with `[Open with a
   confident...`) -> your drafted opening paragraph
4. The achievement section placeholder (starting with `[Deliver 2–3
   achievement...`) -> your drafted lead-in sentence
5. The 4 template bullet points -> your 2-3 selected achievement bullets
   (remove the extra bullet if using fewer than 4)
6. The closing paragraph placeholder (starting with `[Close by tying...`)
   -> your drafted closing paragraph

---

## Step 5 — Save to Company Subfolder

Save the cover letter into the existing company subfolder under
`Tailored Resumes/`. The subfolder should already exist if a resume was
previously tailored. If it doesn't exist, create it:

```
Tailored Resumes/[Company Name] - [Job Title]/
```

Filename:
```
Cover Letter - Dominic Garcia ([Company Name]).docx
```

---

## Step 6 — Update the Job Tracker

After the cover letter is complete, update the Job Tracker spreadsheet.
Use `openpyxl` (not pandas) to preserve existing formatting.

1. **Set Application Status** to `"Cover Letter Created"` for this job's row
   - Find the row by matching the job ID in column 1
   - Copy the cell style from another row if possible
   - The status should progress from 'Critic Approved Resume' to 'Cover Letter Created'. The next step in the pipeline is to run the critic on the cover letter.

2. **Update Last Activity** to today's date as a proper Excel datetime object
   with `number_format = "mm/dd/yyyy"` (use `datetime(y, m, d)`, not a string)

3. **Save** the tracker back to the same file path — do not create a new file

If the status is already "Resume Created" or a later stage, update it to
"Cover Letter Created" (this indicates both resume and cover letter are done).

---

## Step 7 — Present Outputs

Finish with:
1. `computer://` link to the cover letter .docx
2. A brief summary of the tailoring choices made (which achievements were
   selected and why, what company-specific details were referenced)
3. Confirmation that the tracker was updated
4. After confirmation that tracker was updated, offer to run the critic on the cover letter: "Would you like me to audit this cover letter? Run: critic job [ID]"

Keep it concise — the user can open the file to inspect the details.

---

## Guardrails

- **Never fabricate** experience, titles, companies, dates, or metrics
- **Always unpack/edit/pack** — never write a cover letter from scratch with
  docx-js; always start from the template to preserve formatting
- **Validate** the packed docx before saving; fix errors if found
- **Naming**: `Cover Letter - Dominic Garcia ([Company Name]).docx`
- **One page max** — the cover letter must not exceed one page
- **Complement, don't duplicate** — the cover letter should add context and
  narrative that the resume can't convey, not restate bullet points verbatim
- If the job has no URL in the tracker, ask the user before proceeding
