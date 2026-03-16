# Pipeline Handoff Audit — Job Pursuit OS

**Date:** March 7, 2026
**Auditor:** System Architect
**Pipeline State:** 33 tracked jobs | 22 Resume Created | 3 Applied | 8 Expired
**Average Critic Score:** 70.6 | **Hard Fail Rate:** 52% (13/25)

---

## Executive Summary

The pipeline has a well-defined skill chain but is losing data, duplicating work, and failing to close its own feedback loops. The critic skill writes results to a JSON file but **never syncs them to the tracker** — the Critic Status and Critic Notes columns are 100% empty across all 33 rows. This means the entire quality gate is functionally disconnected from the rest of the pipeline. Meanwhile, 52% of audited resumes score below 70 (Hard Fail), primarily due to weak keyword placement (40–70% saturation) and a "So What?" test pass rate of only 47–56%. The system is producing volume but not quality.

Below are the six handoffs analyzed, followed by a prioritized fix list.

---

## Handoff 1: scout-jobs → tracker-sync-database

### Data Flow

The scout produces a `recommended_jobs_[timestamp].xlsx` with 10 columns: Rank, Company Name, Job Title, Location, Job Type, Experience Level, Salary Range, Job Posting Date, Job URL, Match Reason.

The tracker-sync skill imports these into a 24-column tracker, mapping 7 columns directly (Company, Title, Location, Job Type → Remoteness, Salary, URL, Match Reason → Notes).

### Observed Issues

**Three columns are dropped at handoff:**

- **Experience Level** — The scout captures "Director", "Senior Director", "VP" etc. but the tracker has no column for it. This data is useful for strategy scoring and filtering, yet it vanishes on import. Fix: add an "Experience Level" column to the tracker.

- **Job Posting Date** — Critical for freshness. A role posted 3 weeks ago behaves differently than one posted yesterday. This data is captured by the scout but discarded at import. Fix: add a "Date Posted" column.

- **Rank** — The scout's fit ranking (1–10) is lost. The tracker's "Job Strategy Score" column could receive this, but no mapping exists. Fix: map Rank → Job Strategy Score during import.

**The import is manual, not automatic.** After the scout runs, Dom must separately trigger `tracker-sync-database` with "import the recommended jobs." There's no auto-chain. This adds friction and risks the recommended_jobs file sitting unimported.

**Banner row handling is fragile.** The scout's output file has a title banner in row 1 and headers in row 3. The tracker-sync skill says "data rows start after the banner and header rows — typically row 4." The word "typically" is a data contract violation. If the scout ever changes its banner layout, the import silently reads junk.

### Failure Points

If the scout produces a file with a different column order or extra columns, the tracker import has no schema validation — it maps by column name, which is resilient, but there's no error thrown if a column is missing. A failed or partial scout run could produce a file with 3 rows instead of 10, and the import would silently accept it.

### Recommendations

1. Add "Experience Level" and "Date Posted" columns to the tracker schema
2. Map scout Rank → tracker Job Strategy Score during import
3. Hard-code the scout header row position (row 3) instead of "typically"
4. Add a row-count validation: if the scout file has fewer than 5 rows, warn before importing
5. Consider auto-triggering tracker import after scout completes

---

## Handoff 2: tracker-sync-database → tailor-resume

### Data Flow

The tailor-resume skill reads a job by ID from the tracker, extracting Company, Job Title, and Job URL. It then fetches the JD from that URL, reads the Base Resume, reads the Strategy doc, and proceeds.

### Observed Issues

**JD fetching is the biggest fragility in the entire pipeline.** The tailor skill's Step 2 says "Try WebFetch on the job URL first. If the domain is blocked... fall back to WebSearch." Many major job boards (LinkedIn, Greenhouse, Lever) are blocked. This means the JD fetch has a high failure rate on the first attempt, adding latency and sometimes producing incomplete JD text from search snippets instead of the full posting.

**No JD caching.** Every skill that needs the JD (tailor-resume, critic-audit-alignment) fetches it independently. The tailor saves a PDF of the JD to the subfolder, but the critic reads it back from that PDF using pdfplumber — meaning the JD goes through: URL → WebFetch/WebSearch → text → reportlab PDF → pdfplumber extraction → text. Each conversion is lossy. The original JD text should be cached as a `.txt` alongside the PDF.

**URL validation is duplicated.** The tracker-sync skill checks if URLs are live before advancing status (Step 3). The tailor skill fetches the URL anyway. If tracker-sync already confirmed the URL is live, the tailor doesn't need to re-validate — and if the URL went stale between those two steps (unlikely within the same session), the tailor's fetch will fail naturally. This is redundant work.

**8 Expired jobs are still in the pipeline.** The tracker shows 8 jobs marked "Expired" but they're still occupying tracker rows and mental space. These should be archived or visually deprioritized.

### Failure Points

If the job URL returns a generic careers page (common with Greenhouse/Lever redirects after expiry), the tailor may proceed with garbage JD text and produce a poorly tailored resume. The tailor has no validation that the fetched text is actually a job description vs. a generic page.

### Recommendations

1. Cache JD text as `JD_text.txt` in the subfolder alongside the PDF — all downstream skills read this instead of re-fetching or re-extracting
2. Add a JD quality gate: if the fetched text is under 200 words or doesn't contain typical JD markers (responsibilities, requirements, qualifications), flag it as suspect
3. Skip URL re-validation in tailor if tracker-sync confirmed it within the same session
4. Add an "Archived" status or filter to visually separate expired jobs from the active pipeline

---

## Handoff 3: tailor-resume → pantry-fetch-evidence

### Data Flow

The tailor's ATS scoring (Step 3A) produces a Keyword Gap Report listing missing JD terms. This report is passed to the pantry skill, which scans the Master Resume for STAR bullets matching those terms and returns a JSON Evidence Block.

### Observed Issues

**The handoff is well-defined but synchronous and blocking.** The tailor must wait for the pantry to finish before proceeding to Step 7 (the actual resume editing). Since the pantry does a full text extraction and multi-strategy search (exact → acronym → semantic) for every gap keyword, this adds non-trivial latency.

**Redundant Master Resume reads.** Both the tailor (Step 1) and the pantry (Step 2) independently extract text from the Base Resume using python-docx. This is the same file read twice in the same workflow. The tailor should pass the already-extracted text to the pantry.

**The user checkpoint in Step 4 is valuable but adds friction.** The tailor shows retrieved evidence and asks "Should I proceed with these?" For the 5-per-day target, this confirmation step runs 5 times daily. If the pantry's evidence retrieval is consistently high quality (which semantic integrity scores of 100% across all 25 critic audits suggest it is), this checkpoint could be made optional or auto-approved after the first few runs.

### Failure Points

If the Master Resume is missing or corrupted, the pantry returns empty results but the tailor proceeds anyway — there's no explicit failure mode for "pantry returned zero matches." The tailor should distinguish between "pantry found no evidence for these keywords" (genuine gaps) and "pantry couldn't read the master resume" (system error).

### Recommendations

1. Pass pre-extracted resume text from tailor to pantry instead of re-reading the docx
2. Make the user checkpoint configurable: auto-approve if the user has approved the last N runs without changes
3. Add an explicit error path for "pantry could not read master resume"

---

## Handoff 4: pantry-fetch-evidence → tailor-resume

### Data Flow

The pantry returns a JSON object with `keyword_matches` (keyword, evidence bullet, source section, match type) and `identified_gaps` (keywords with no evidence). This is saved to `/tmp/pantry_evidence.json` and consumed by the tailor's Step 7.

### Observed Issues

**Evidence is ephemeral.** The JSON is saved to `/tmp/`, which doesn't persist between sessions. If the tailor needs to be re-run (e.g., after a critic ITERATE verdict), the pantry must run again from scratch. The evidence should be saved to the job's subfolder.

**No evidence quality scoring.** The pantry returns all matches, but doesn't rank them by relevance to the specific job. A keyword like "Python" might return 5 bullets — the tailor must decide which one to use based on context, with no guidance from the pantry about which bullet is strongest for this particular role.

**Semantic matches lack confidence scores.** The `match_type` field distinguishes exact/acronym/semantic, but semantic matches vary wildly in relevance. "stakeholder management" matching a bullet about "cross-functional discovery sessions" is strong; "Kubernetes" matching a bullet about "cloud infrastructure" is weak. A confidence score (0–1) would help the tailor prioritize.

### Failure Points

If the pantry returns a very large evidence block (many keywords × many matches each), the tailor's XML editing step becomes complex and error-prone. There's no cap on how many replacements the tailor should attempt in a single pass.

### Recommendations

1. Save `pantry_evidence.json` to the job's subfolder, not `/tmp/`
2. Add a relevance score (0–1) to each match so the tailor can prioritize
3. Cap the number of bullet replacements per tailoring pass (e.g., max 8) to avoid over-editing
4. For re-tailoring (after critic ITERATE), load cached evidence instead of re-running the pantry

---

## Handoff 5: tailor-resume → critic-audit-alignment

### Data Flow

The tailor saves a tailored resume `.docx` and a JD `.pdf` to a subfolder under `Tailored Resumes/`. It also writes the Tailor Resume Score and "Resume Created" status to the tracker. The critic then looks up the job by ID, finds the subfolder, and reads both files independently.

### Observed Issues

**The critic re-extracts text from files the tailor just created.** The tailor already has the JD text and tailored resume text in memory. If these were cached as `.txt` files, the critic could skip the extraction step entirely.

**The critic does its own keyword extraction instead of reusing the tailor's.** The tailor's ATS scoring (Step 3A) already extracted top keywords and ran TF-IDF analysis. The critic intentionally ignores this and does its own extraction from the JD. While the critic's keyword analysis focuses on *placement* (top half vs. bottom half) rather than presence, it still extracts the same keywords redundantly. The tailor could save its keyword list to a file in the subfolder.

**No automatic critic trigger after tailoring.** The tailor finishes and the critic must be manually invoked. The tailor's description says "offer to run the critic" — but this is a suggestion, not a guaranteed chain. For the 5-per-day target, the tailor → critic → (iterate if needed) loop should be seamless.

**Score discrepancy between tailor and critic.** Tailor scores range 44.1–74.2, while critic scores range 64.8–77.8 for the same resumes. The critic consistently scores higher than the tailor for the same resume. This is confusing — the "stricter" quality gate produces higher scores than the initial assessment. The root cause: the tailor uses a composite ATS score (keyword 50%, TF-IDF 30%, format 20%) while the critic uses a different composite (semantic integrity 25%, keyword saturation 30%, fluff ratio 20%, "so what" 25%). These are measuring different things with different scales. The user sees two numbers and doesn't know which to trust.

### Failure Points

If the tailor creates the subfolder but fails during the docx export (e.g., XML validation error), the subfolder exists with only a JD PDF and no resume. The critic would then fail silently trying to find the resume file. There's no status that represents "Tailor In Progress" vs. "Tailor Failed" — it jumps straight to "Resume Created."

**The batch_critic_results.json contains 25 audit results that are NOT reflected in the tracker.** The Critic Status column is 100% empty. The Critic Notes column is 100% empty. The batch run wrote to a JSON sidecar file but never called tracker-sync to persist the results. This is the single biggest data integrity failure in the pipeline.

### Recommendations

1. Cache `jd_text.txt`, `resume_text.txt`, and `keywords.json` in the subfolder for downstream reuse
2. Unify or clearly label the two scoring systems — rename the tailor's score to "ATS Match Score" and the critic's to "Recruiter Readiness Score" so the user knows they measure different things
3. Auto-trigger the critic after every tailor run (don't just offer — do it)
4. Add a "Tailor Failed" status to handle partial completions
5. **Fix the batch critic → tracker sync immediately** — the 25 audit results need to be written to the Critic Quality Score, Critic Status, and Critic Notes columns

---

## Handoff 6: critic-audit-alignment → tracker-sync-database

### Data Flow

The critic is supposed to write three things to the tracker: (1) Critic Score to the "Critic Quality Score" column, (2) Critic Status (GO/ITERATE/HARD FAIL), and (3) for GO verdicts, update Application Status to "Critic Approved." The critic also updates Last Activity to today's date.

### Observed Issues

**This handoff is completely broken in practice.**

The evidence:
- Critic Quality Score column: 76% populated (25/33 rows have scores)
- Critic Status column: **0% populated** (every single cell is empty)
- Critic Notes column: **0% populated** (every single cell is empty)

The batch critic run on March 7 produced `batch_critic_results.json` with 25 detailed audits, but only the numeric score made it to the tracker. The verdict (GO/ITERATE/HARD FAIL) and the required_edits were never synced.

**No job has ever been marked "Critic Approved."** Despite 12 resumes scoring in the ITERATE range (70–89), none has been promoted to "Critic Approved" status. The Application Status column shows only "Resume Created", "Applied", or "Expired" — meaning the critic's status update logic either never ran or failed silently.

**The critic's ITERATE → re-tailor loop doesn't close.** The critic skill's Step 6 says: for ITERATE verdicts, "relay the required_edits to the tailor-resume skill as explicit instructions." But this relay is manual — the user must read the edits, invoke the tailor again, and pass them as constraints. There's no automated re-tailoring loop. With 13 Hard Fails and 12 Iterates out of 25 audits, this means **zero** resumes have cleared the quality gate as defined.

**The "So What?" test is a systemic weakness, not a per-resume issue.** Across all 25 audits, the So What pass rate is 47–56%. This suggests the Base Resume itself may lack quantified outcomes in many bullets, or the tailor is stripping metrics during the XML editing process. This is a source-data problem that individual re-tailoring won't fix — the Master Resume needs a metrics audit.

### Failure Points

The critic uses `openpyxl` to write to the tracker directly. If the tracker file is locked (the `.~lock.Job Tracker 2026.xlsx#` file exists in the directory), the write will fail silently. This could explain why the batch run's scores landed but the status updates didn't — a partial write where the score column succeeded but subsequent columns failed.

### Recommendations

1. **Immediate: Sync batch_critic_results.json to the tracker** — populate Critic Status and Critic Notes for all 25 audited jobs
2. Add write validation: after updating the tracker, read back the cells to confirm the values landed
3. Build an ITERATE → re-tailor auto-loop: if critic returns ITERATE, automatically re-invoke tailor with the required_edits as constraints, then re-run the critic
4. Audit the Master Resume for the "So What?" problem — do a pass adding quantified outcomes to bullets that currently lack them. This will improve every downstream tailor run.
5. Handle file locking: check for `.~lock` files before writing; if locked, wait or warn the user

---

## Cross-Cutting Issues

### State Management

The tracker is the central state store, but updates are inconsistent. The tailor reliably writes its score and status. The critic writes the score but fails to write status and notes. The scout produces a separate file that must be manually imported. There is no transaction log — if a write fails, there's no record of what was attempted.

**Recommendation:** Add a `pipeline_log.json` that records every state change attempted, with timestamp, skill name, job ID, field, old value, new value, and success/fail. This becomes the audit trail for debugging.

### Parallelization Opportunities

Currently everything runs sequentially: scout → (manual import) → tailor → (manual pantry checkpoint) → (manual critic trigger) → (manual re-tailor if needed). For the 5-per-day target, the following could run in parallel:

- **Scout can run concurrently with tailoring.** While you're tailoring job 5, the scout can be finding new leads for tomorrow.
- **Multiple tailor runs could overlap** if each job's subfolder is independent (they are).
- **The critic batch already runs in parallel** — the batch_critic_results.json covers 25 jobs at once. This is good.

### Caching Strategy

No caching exists. Every skill re-reads the Base Resume, re-extracts text, and re-fetches JDs. A simple cache layer would eliminate redundant work:

- Cache Base Resume text extraction (changes only when the base resume is updated)
- Cache Strategy doc extraction (changes only on pivot)
- Cache JD text per job (save as `JD_text.txt` in subfolder)
- Cache Pantry evidence per job (save as `pantry_evidence.json` in subfolder)
- Cache ATS keyword list per job (save as `keywords.json` in subfolder)

---

## Prioritized Fix List

Ranked by impact on the 5-apps/day target × implementation effort.

| # | Fix | Impact | Effort | Handoff |
|---|-----|--------|--------|---------|
| 1 | **Sync batch critic results to tracker** — populate Critic Status + Notes for all 25 jobs | Critical — quality gate is currently disconnected | Low — one tracker-sync run | 6 |
| 2 | **Cache JD text as .txt in subfolder** — stop re-fetching/re-extracting across skills | High — eliminates the #1 source of latency and data loss | Low — one line in tailor and critic | 2, 5 |
| 3 | **Auto-trigger critic after every tailor run** — remove manual step | High — closes the tailor→critic loop automatically | Low — add to tailor Step 11 | 5 |
| 4 | **Audit Master Resume "So What?" bullets** — add quantified outcomes to weak bullets | High — fixes the systemic 47–56% So What pass rate at the source | Medium — requires reviewing and editing ~15-20 bullets | 3, 4 |
| 5 | **Save pantry evidence to subfolder** — persist between sessions | Medium — enables re-tailoring without re-running pantry | Low — change /tmp/ path to subfolder | 4 |
| 6 | **Add Experience Level + Date Posted columns to tracker** — capture scout data that's currently dropped | Medium — better filtering and strategy decisions | Low — add columns + update import mapping | 1 |
| 7 | **Build ITERATE → re-tailor auto-loop** — critic feeds edits back to tailor automatically | High — currently zero resumes have cleared the quality gate | Medium — requires skill-to-skill orchestration | 5, 6 |
| 8 | **Unify scoring language** — rename Tailor score to "ATS Match" and Critic score to "Recruiter Readiness" | Medium — removes user confusion about two different numbers | Low — rename columns and update skill descriptions | 5 |
| 9 | **Add JD quality gate** — validate fetched JD text is actually a job description (>200 words, contains JD markers) | Medium — prevents tailoring against garbage text | Low — add validation in tailor Step 2 | 2 |
| 10 | **Add pipeline_log.json transaction log** — record every state change with success/fail | Medium — enables debugging of silent failures | Medium — add logging to all 6 skills | All |
| 11 | **Add write-back validation in tracker updates** — read cells after writing to confirm values landed | Medium — would have caught the critic sync failure | Low — add read-after-write check | 6 |
| 12 | **Auto-import scout results to tracker** — chain scout → tracker-sync automatically | Low-Medium — removes one manual step per scout run | Low — add to scout Step 8 | 1 |
| 13 | **Make pantry checkpoint configurable** — auto-approve after N consistent approvals | Low — saves ~30 seconds per tailor run, adds up at 5/day | Low — add a config flag | 3 |
| 14 | **Pass pre-extracted text from tailor to pantry** — eliminate redundant docx read | Low — saves a few seconds per run | Low — parameter addition | 3 |

---

## Bottom Line

The pipeline's **architecture is sound** — the skill chain is well-designed and the data contracts are mostly clean. But the **feedback loops are broken**: the critic never writes back to the tracker properly, the ITERATE loop is manual, and 52% of resumes are Hard Failing without any automated path to fix them. The single highest-impact fix is syncing the critic results to the tracker and building the auto-ITERATE loop. That alone would transform the pipeline from "produce 33 resumes and hope" to "produce, audit, fix, and ship."
