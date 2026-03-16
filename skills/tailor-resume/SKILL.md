---
name: tailor-resume
description: >
  Tailors the user's resume to a specific job from their job tracker (by job ID)
  or from a direct URL.

  Use this skill any time the user wants to tailor, customize, or adapt their
  resume for a job posting. Trigger on phrasing like: "tailor my resume for job
  5", "run the resume tailoring prompt for job ID 3", "customize my resume for
  this role", "create a tailored resume for [Company]", "match my resume to this
  job", or "apply my resume to this posting." Also trigger if the user pastes a
  job URL and asks for a resume version, or references the resume tailoring
  instructions.

  This skill runs the full workflow end-to-end: look up the job → fetch the JD
  → run ATS keyword analysis → retrieve Pantry evidence → create a subfolder →
  export the JD as PDF → tailor and export the .docx resume → update the job
  tracker status to "Resume Created".
---

# Resume Tailoring Skill

Tailors the user's base resume to a specific job posting. The critic skill
handles scoring separately — this skill focuses purely on producing the best
possible tailored resume.

## Inputs

The user provides one of:
- A **job ID** from the Job Tracker xlsx (e.g. "job 4")
- A **job URL** directly

If a job ID is given, look up the URL and details from the tracker first.

---

## Step 0 — Verify Job Listing Is Still Live (Gate 0)

**This check runs before ANY other work.** Tailoring a resume for an expired
listing wastes time on JD fetching, ATS analysis, Pantry retrieval, and XML
editing — all for nothing. Catch dead listings upfront.

1. If the user provided a **job ID**, read the tracker to get the Job URL.
   If the user provided a **URL directly**, use that.

2. **Navigate to the URL** using `WebFetch`. Evaluate the response:

   - **Page loads with full job description visible** → listing is live. Proceed
     to Step 1. (Bonus: you already have the JD content — cache it for Step 2.)
   - **"This position is no longer available"**, **"Job not found"**,
     **"This job has been filled"**, **"posting has expired"**, or a redirect
     to a generic careers/search page → listing is **expired**.
   - **404 or page fails to load** → try a `WebSearch` for the company +
     exact job title. If search results confirm the listing is gone (no active
     link found, or results say "removed" / "closed"), it's expired. If search
     results show the listing on another URL, update the tracker URL and proceed.

3. **If expired:**
   - Update the tracker: set Application Status to `"Expired"` and Last Activity
     to today's date (use `openpyxl`, `datetime` object, `mm/dd/yyyy` format)
   - Tell the user: "The listing for [Job Title] at [Company] is no longer
     active. I've marked it as Expired in the tracker."
   - **Stop.** Do not proceed to Step 1 or any later step.

4. **If the WebFetch domain is blocked** (LinkedIn, some ATS platforms):
   - Fall back to `WebSearch` for `[Company] "[Job Title]"` and check if recent
     results reference an active listing. If you find the listing on a different
     accessible URL, update the tracker and proceed. If search results suggest
     the role was filled or removed, mark as Expired.

---

## Step 1 — Gather Context (in parallel)

Find the workspace folder — it contains the resume, strategy doc, and tracker.
Look for it under the mounted path (e.g. a folder like `2026 Job Search`).

Read these four files at the same time:

**1. Job Tracker** (`Job Recommendations and Tracker/Job Tracker *.xlsx`)
- Find the row matching the given job ID
- Extract: Company, Job Title, Job URL

**2. Base Resume** (`Resume - *.docx` — the base/master version, not a tailored one)
- Use `python-docx` to extract all paragraph text
- Save the extracted text to a temp file (e.g. `/tmp/resume_text.txt`) for keyword analysis

**3. Job Search Strategy** (`Job_Search_Strategy_*.docx`)
- Use `pandoc` to extract tone preferences, key strengths to lead with, and positioning priorities

**4. Master Resume** (`Master_Resume.docx`, or the Base Resume if no separate master exists)
- This is the primary data source for the Pantry — it contains the user's full
  career history with every bullet, project, and accomplishment ever documented
- The Pantry skill will search this file for evidence to fill keyword gaps
- If no separate `Master_Resume.docx` exists, the Base Resume serves double duty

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
- Key vocabulary and terminology used repeatedly — these are the words to mirror

**Save the full JD text to a temp file** (e.g. `/tmp/jd_text.txt`) for keyword analysis.

---

## Step 3 — ATS Keyword Analysis

Run the ATS keyword analysis script to identify gaps between the resume and JD.
This is not for scoring — it's to produce the **Keyword Gap Report** that drives
the Pantry evidence retrieval and the tailoring edits.

```bash
python <skill_path>/scripts/ats_score.py \
  --resume /tmp/resume_text.txt \
  --jd /tmp/jd_text.txt \
  --output /tmp/ats_analysis.json
```

The script path is the directory containing this SKILL.md. Find it the same way
you find the docx scripts — use `glob` or `find` to locate `ats_score.py` inside
the skills directory.

The key output is the **Keyword Gap Report** — exactly which JD terms are missing
from the current resume. This becomes the shopping list for the Pantry.

**Show the keyword gap list in chat** so the user can see what terms need to be
addressed before tailoring begins.

---

## Step 4 — Evidence Retrieval (The "Pantry" Handshake)

After keyword analysis, call the `pantry-fetch-evidence` skill to find real,
factual resume bullets from the Master Resume that can close the keyword gaps.

### How it works

1. **Feed the Keyword Gap Report** from Step 3 to the Pantry skill. The gap
   report lists every JD keyword missing from the current resume — this becomes
   the Pantry's shopping list.

2. **The Pantry returns a JSON Evidence Block** containing:
   - `keyword_matches` — for each missing keyword, the exact STAR bullet from
     the Master Resume that demonstrates that skill, along with the source
     section and match type (exact, acronym, or semantic)
   - `identified_gaps` — keywords with zero evidence anywhere in the Master
     Resume (genuine experience gaps that can't be filled truthfully)

3. **User Checkpoint**: Display the retrieved evidence to the user before
   proceeding. Show a summary like:

   **Evidence Retrieved from Master Resume:**
   | Keyword | Evidence Bullet (truncated) | Match Type |
   |---|---|---|
   | NLP | "Developed an NLP pipeline using BERT..." | exact |
   | stakeholder management | "Led cross-functional discovery sessions..." | semantic |

   **Genuine Gaps (no evidence found):**
   - Kubernetes
   - Terraform

   Ask: *"I found these stories in your history to cover the gaps. Should I
   proceed with these?"*

   Wait for user confirmation before moving to tailoring. This checkpoint
   ensures the user sees exactly which bullets will be woven into their resume
   and can flag anything that doesn't feel right for this particular role.

4. **Save the JSON Evidence Block** to `/tmp/pantry_evidence.json` for use
   in Step 7 (Tailor the Resume).

---

## Step 5 — Create Subfolder

Create a folder inside `Tailored Resumes/` named:

```
[Company Name] - [Job Title]
```

If it already exists, proceed and overwrite files inside.

---

## Step 6 — Export the Job Description as PDF

Create a clean, readable PDF using `reportlab`. Filename:

```
JD - [Job Title] - [Company Name].pdf
```

Structure:
- Styled header: job title (large, accent color) + company and location
- Sections: Role Overview, Responsibilities, Requirements, Team & Culture
- Source URL footer

Use a professional accent color appropriate to the company (e.g. their brand
color if well-known, otherwise a clean dark blue like `#1A3A5C`). Keep it
readable — this is a reference document to open alongside the resume.

---

## Step 7 — Tailor the Resume (The "Surgical" Edit)

Tailor by unpacking the docx XML, making surgical text edits, and repacking.
This preserves all original formatting, fonts, and layout.

**Find the docx skill scripts** by looking for `unpack.py` in the skills
directory (usually under `.skills/skills/docx/scripts/office/`). Use `glob`
or `find` if needed.

```bash
# Unpack to a temp directory
python <docx_scripts_path>/unpack.py \
  "<workspace>/Resume - Dominic Garcia (Base).docx" \
  /tmp/resume_unpacked/

# Edit /tmp/resume_unpacked/word/document.xml (see below)

# Pack and validate
python <docx_scripts_path>/pack.py \
  /tmp/resume_unpacked/ \
  "<output_path>/Resume - Dominic Garcia ([Company Name]).docx" \
  --original "<workspace>/Resume - Dominic Garcia (Base).docx"
```

### Tailoring guided by the Pantry Evidence Block

The Pantry (Step 4) has already done the hard work of finding real evidence for
each keyword gap. Now you have a concrete, pre-approved list of replacements
instead of guessing whether a keyword can be "legitimately woven in."

**For every `keyword_match` provided by the Pantry:**
- Replace a low-impact or generic bullet in the resume with the `evidence`
  string from the Pantry. Prioritize replacing bullets that the Pantry has
  effectively flagged as generic (vague accomplishments without specifics)
  with the high-impact STAR bullets retrieved from the Master Resume.
- Use the `source_section` field to guide placement — evidence from a matching
  role/context reads more naturally in the corresponding section.
- For `semantic` match types, you may need to lightly rephrase the bullet to
  include the exact target keyword while preserving the factual content.

**For `identified_gaps` (no evidence found):**
- Do NOT fabricate bullets for these keywords
- Note them in the output as genuine experience gaps
- These become talking points for the cover letter or interview prep

### XML editing priority for Pantry evidence

When editing `<w:t>` tags, prioritize replacing phrases that the Pantry has
flagged as generic with the high-impact bullets retrieved from the Master
Resume. The replacement order should be:

1. **Professional Experience bullets** — highest ATS weight, replace generic
   bullets with Pantry evidence first
2. **Key Highlights** — second priority, swap in the strongest Pantry matches
3. **Summary paragraph** — weave in key terms from Pantry evidence
4. **Core Competencies** — add keyword terms that now have backing evidence

### ATS keyword best practices

These patterns matter because ATS parsers match literally. Following them
ensures keywords surface in recruiter searches:

- **Spell out terms AND include acronyms**: Write "Natural Language Processing (NLP)"
  not just "NLP". ATS keyword filters vary — some recruiters search the acronym,
  others the full phrase. Including both guarantees you match either search.
- **Mirror the exact job title**: If the JD says "Senior Product Manager", use
  that exact phrase somewhere in the resume (typically the tagline). Recruiters
  often filter by job title as their first search.
- **Place skills in achievement context**: A keyword in a bullet about what you
  accomplished ("Built CI/CD pipelines reducing deploy time by 40%") scores
  higher in semantic analysis than the same keyword in a flat skills list.
  Prioritize weaving terms into Professional Experience bullets, not just Core
  Competencies.
- **Cover both hard and soft skill terms**: ATS primarily filters on hard skills
  (tools, technologies, methodologies), but don't neglect high-frequency JD
  phrases like "cross-functional", "stakeholder management", or "data-driven"
  — these often appear in recruiter keyword filters too.

### Elements to tailor

**Tagline** (bold centered line with the current job title):
- Rewrite to echo the exact role title or closest variant from the JD
- Example: `"Director of Product Management | AI Platform & Ecosystem Strategy"`

**Subline** (italic centered line with domain tags):
- Replace with 3 key themes drawn directly from the JD
- Example: `"Agentic AI Systems  •  Multi-Agent Interoperability  •  Enterprise Platform Leadership"`

**Summary paragraph**:
- Rewrite to speak directly to this role's priorities
- Mirror 2–3 specific phrases from the JD (their exact language, not paraphrases)
- Include both the spelled-out form and acronym for key technical terms
- Keep factual — never fabricate experience, titles, or credentials

**4 Key Highlights** (top bullet list near the top):
- Reorder to lead with the most JD-relevant accomplishment
- Rephrase 2–3 bullets to use the JD's vocabulary (tool names, patterns, system types)
- Embed missing keywords from the gap report into achievement descriptions
  where they authentically apply

**Core Competencies**:
- Swap in 2–3 that directly echo the JD's key requirements
- Replace the most generic existing ones
- Include acronym variants where relevant (e.g. "Machine Learning (ML)")

**Professional Experience — 2 most recent roles**:
- Reframe 1–2 bullets per role using the JD's language and framing
- Focus on: type of system/platform, cross-functional scope, the *how* not just the *what*
- This is the highest-impact place for keyword placement — terms here get
  weighted higher by semantic ATS scoring because they appear in context
- Never change titles, companies, dates, or metrics

### XML editing rules
- Use the `Edit` tool for each change — not a Python script
- Make the smallest possible change to each target string; don't restructure runs
- Preserve all `<w:rPr>` formatting on every edited run
- Special chars in XML: `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`
- Never use `\n` in text — use separate `<w:p>` paragraphs
- After packing, confirm validation PASSED before saving to output path

---

## Step 8 — ATS Format Validation

After the docx is packed and validated, do a quick ATS-safety check on the
final document. Read the `document.xml` from the packed docx:

```python
import zipfile
with zipfile.ZipFile(tailored_resume_path, 'r') as z:
    docx_xml = z.read('word/document.xml').decode('utf-8')
```

Then run the format check from the ATS scoring script (or just check manually):
- No critical content in headers/footers only (ATS parsers often skip these)
- No text boxes (`<wsp:>` or `<mc:AlternateContent>`) containing important info
- Standard section headings detectable in the text flow
- Contact info (name, email, phone) present in main document body

If any issues are found, note them in the output so the user is aware. The
unpack/edit/pack approach generally preserves ATS-safe formatting, but this
check catches edge cases.

---

## Step 9 — Update the Job Tracker

After tailoring is complete, update the Job Tracker spreadsheet to reflect the
work just done. This keeps the tracker in sync automatically so you never have
to manually update it after tailoring a resume.

Use `openpyxl` (not pandas) to preserve existing formatting.

1. **Set Application Status** to `"Resume Created"` for this job's row
   - Find the row by matching the job ID in column 1
   - Copy the cell style from another row that already has "Resume Created"
     status (use `copy()` from the `copy` module)

2. **Update Last Activity** to today's date as a proper Excel datetime object
   with `number_format = "mm/dd/yyyy"` (use `datetime(y, m, d)`, not a string)

3. **Save** the tracker back to the same file path — do not create a new file

---

## Step 10 — Present Outputs

Finish with:
1. `computer://` link to the JD PDF
2. `computer://` link to the tailored resume .docx
3. The keyword gaps that remain (genuine experience gaps vs. addressable ones)
4. Confirmation that the tracker was updated (status → "Resume Created")
5. Offer to run the critic: "Would you like me to audit this resume before
   creating a cover letter? Run: critic job [ID]"

The next step in the pipeline is always the critic audit. The cover letter
skill will not run until the critic approves the resume (status must be
"Critic Approved Resume"). Keep it concise — the user can open files to
inspect the details.

---

## Guardrails

- **Never fabricate** experience, titles, companies, dates, or metrics
- **Always unpack/edit/pack** — never write a resume from scratch
- **Validate** the packed docx before saving; fix errors if found
- **Naming**: `Resume - Dominic Garcia ([Company Name]).docx` and `JD - [Job Title] - [Company Name].pdf`
- If the job has no URL in the tracker, ask the user before proceeding
- **Keyword placement integrity** — only add keywords for skills/experience the user
  actually has. The gap report should distinguish between "addressable gaps" (the user
  has this skill but the resume doesn't mention it) and "genuine gaps" (the user
  doesn't have this experience)
