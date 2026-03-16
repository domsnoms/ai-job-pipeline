# AI Job Application Pipeline

An AI-powered job application system built on Anthropic's Claude that scouts, tailors, audits, and submits applications end-to-end. Nine modular skills chain together to take a job search from "what roles are out there?" to "application submitted" — with quality gates, semantic integrity checks, and a critic audit at every stage.

This isn't a chatbot wrapper. It's a multi-agent pipeline with enforced quality gates, feedback loops, and an optimization layer that detects drift across the system. I built it to solve a real problem: applying to 50+ AI/PM roles while keeping every resume genuinely differentiated and every cover letter company-specific.

## Why This Exists

Job searching at scale creates a brutal tension: volume vs. quality. Mass-applying with a generic resume gets you filtered by ATS. Hand-tailoring each application takes 2-3 hours. I wanted both — high volume *and* high quality — so I built a pipeline that:

- **Scouts** the web for fresh, relevant openings matched to my resume and strategy
- **Tailors** each resume at the XML level, swapping in real STAR bullets from my career history (not hallucinated ones)
- **Audits** every tailored resume with a 4-dimension scoring rubric that catches keyword gaps, fluff, and buried metrics
- **Blocks advancement** unless the resume scores 90+ out of 100 — a hard gate, not a suggestion
- **Creates** company-specific cover letters that complement (not duplicate) the resume
- **Submits** via browser automation with human-in-the-loop confirmation

The critic found that **52% of my early tailored resumes were Hard Fails** (score < 70) — mostly because metrics were buried mid-sentence and JD keywords were missing from the top half of the resume. Without the audit layer, I would have submitted all of them.

## Architecture

The pipeline is a linear chain with quality gates and a monitoring layer:

```
scout-jobs → tracker-sync → tailor-resume ⇄ pantry-fetch-evidence
                                    ↓
                          critic-audit (resume)
                            ↓ (≥90: GO)        ↺ (<90: re-tailor)
                      tailor-cover-letter
                            ↓
                      critic-audit (cover letter)
                            ↓ (≥90: GO)        ↺ (<90: re-tailor)
                      submit-application
                            ↓
                      tracker updated → "Applied"

        architect-optimize-workflow (monitors entire pipeline for drift)
        run-pipeline (orchestrator: chains all skills for N jobs)
```

> See [`architecture/pipeline-flow.mermaid`](architecture/pipeline-flow.mermaid) for the full diagram.

## The Nine Skills

### 1. `scout-jobs` — Job Discovery

Runs 4-6 parallel web searches with varied angles (title + AI + remote, stretch titles, industry-specific, job boards), then filters, deduplicates against the existing tracker, and ranks by fit. Resolves aggregator URLs (Glassdoor, BuiltIn) to direct ATS links (Greenhouse, Lever, Workday) and verifies all 10 finalists are still live before outputting a color-coded `.xlsx`.

**Scoring dimensions:** Title alignment, industry fit (Tier 1/2/3), AI/LLM focus (core product vs. bolt-on), location match, seniority fit.

### 2. `tracker-sync-database` — Central State Store

The single source of truth. Manages a 24-column Excel tracker with a defined status progression: `Not Yet Applied → Resume Created → Critic Approved Resume → Cover Letter Created → Critic Approved Cover Letter → Applied → Interviewing → ... → Offer`. Every other skill reads from and writes to this tracker. Handles imports, column operations, URL validation, and date normalization.

### 3. `tailor-resume` — Resume Customization Engine

The most complex skill. Unpacks the base resume `.docx` as XML, runs an ATS keyword analysis to produce a gap report, calls the Pantry for real evidence, then makes surgical edits: rewriting the tagline, reordering highlights, swapping bullets, and injecting JD-specific terminology — all while preserving formatting at the `<w:rPr>` (run properties) level. Includes an ATS format validation pass.

**Key constraint:** Never fabricates experience. Every bullet must trace back to the Master Resume.

### 4. `pantry-fetch-evidence` — Evidence Retrieval

A specialized search engine over the user's Master Resume (comprehensive career history). When the tailor identifies keyword gaps, the Pantry scans for matching STAR bullets using three strategies: exact match, acronym expansion (e.g., "NLP" ↔ "Natural Language Processing"), and semantic neighbors. Returns a JSON block with evidence ranked by confidence level, giving the tailor options to choose from.

### 5. `critic-audit-alignment` — Quality Gate

The gatekeeper. Adopts a Lead Recruiter persona with "6 seconds to scan" and scores every tailored document on four dimensions:

**Resume audit:**

| Dimension | Weight | What it measures |
|-----------|--------|-----------------|
| Semantic Integrity | 25% | Are claims traceable to the Master Resume? (Verified / Rephrased / Embellished / Hallucinated) |
| Keyword Saturation | 30% | Are the JD's top 10 mandatory keywords placed in the top half of the resume? |
| Action-to-Fluff Ratio | 20% | Blocklist scan for "passionate," "cutting-edge," AI-sounding patterns |
| "So What?" Test | 25% | Does every bullet lead with a quantified outcome, not just a task? |

**Cover letter audit:**

| Dimension | Weight | What it measures |
|-----------|--------|-----------------|
| Specificity Check | 30% | Company name 2x+, exact role title, specific product/initiative mentioned |
| Resume Complement | 20% | Does it add narrative value or just duplicate resume bullets? |
| Tone & Voice | 25% | Human-sounding or ChatGPT-sounding? Matches stated voice preferences? |
| "Would I Read This?" | 25% | Hook quality, achievement-to-JD mapping, CTA specificity, scanability |

**Verdict scale:** GO (90-100) → advance. ITERATE (70-89) → re-tailor with specific fixes. HARD FAIL (<70) → significant rework needed.

**The 90.0 threshold is a hard gate.** A score of 89.9 does not pass. This is enforced across the pipeline.

### 6. `tailor-cover-letter` — Cover Letter Engine

Creates a one-page, company-specific cover letter that references the company's mission, products, and role-specific priorities. Maps 2-3 achievements directly to JD requirements. Requires the resume to have passed the critic (status: "Critic Approved Resume") before it will run — this is Gate 1.

### 7. `submit-application` — Application Submission

Takes fully critic-approved applications (both resume and cover letter scored 90+) and submits them via browser automation. Handles Lever, Greenhouse, Workday, and custom ATS form patterns. Converts `.docx` to `.pdf` when required. Always requires explicit human confirmation before clicking Submit.

### 8. `run-pipeline` — Orchestrator

The entry point for batch processing. Takes a number (e.g., "pipeline 3") and chains all skills sequentially for N jobs: scout → import → (per job: verify listing → tailor resume → critic → tailor cover letter → critic). Supports up to 2 re-tailor iterations per document before flagging for manual review.

### 9. `architect-optimize-workflow` — System Optimizer

The meta-layer. Audits the entire pipeline for data contract violations, quality drift, and systemic weaknesses. Detects when tailored resumes start looking like templates (the "genericization" problem), when keyword saturation drops across batches, or when handoff data is getting lost between skills. Produces a System Impact Report with prioritized fixes.

## What the Audits Found

The `audits/` folder contains real pipeline diagnostics. Key findings:

**Pipeline Handoff Audit** — Analyzed all 6 skill-to-skill handoffs. Found 3 data columns being silently dropped at the scout→tracker boundary, JD text going through 4 lossy conversions (URL → WebFetch → reportlab PDF → pdfplumber → text), and the critic writing results to a JSON sidecar file that was never synced back to the tracker — meaning the quality gate was functionally disconnected from the pipeline.

**Critic Executive Summary** — Detailed 4-dimension audit of tailored resumes showing the "optimization for readability over relevance" problem: resumes were polished and smooth-reading but buried their metrics mid-sentence and missed critical JD keywords in the top half of the page.

**System Impact Report** — Full pipeline audit revealing that 0 out of 25 audited resumes achieved a GO verdict on first pass, with a 52% Hard Fail rate. Root cause: the tailor was producing near-identical language across different companies ("Shipped 5 AI-powered products..." appeared verbatim in 4 different tailored resumes). Led to adding a Differentiation Gate.

## Repo Structure

```
ai-job-pipeline/
├── README.md
├── .gitignore
├── architecture/
│   └── pipeline-flow.mermaid          # Full pipeline diagram
├── skills/
│   ├── scout-jobs/SKILL.md            # Job discovery
│   ├── tracker-sync-database/SKILL.md # Central state store
│   ├── tailor-resume/SKILL.md         # Resume customization
│   ├── pantry-fetch-evidence/SKILL.md # Evidence retrieval
│   ├── critic-audit-alignment/SKILL.md # Quality gate
│   ├── tailor-cover-letter/SKILL.md   # Cover letter engine
│   ├── submit-application/SKILL.md    # Browser submission
│   ├── run-pipeline/SKILL.md          # Orchestrator
│   └── architect-optimize-workflow/SKILL.md # System optimizer
├── prompts/
│   ├── job-search-prompt.md           # Initial scout instructions
│   └── resume-tailoring-prompt.md     # Original tailoring prompt (v1)
├── audits/
│   ├── pipeline-handoff-audit.md      # 6-handoff analysis
│   ├── system-impact-report.md        # Full pipeline audit
│   ├── critic-executive-summary.txt   # Critic scoring deep-dive
│   ├── architect-eval-viewer.html     # Interactive eval dashboard
│   ├── critic-eval-viewer.html        # Critic results viewer
│   ├── run-pipeline-eval-viewer.html  # Pipeline run viewer
│   ├── tailor-resume-eval-viewer.html # Resume tailor eval viewer
│   └── tailor-cover-letter-eval-viewer.html # CL tailor eval viewer
└── examples/                          # (Redacted sample outputs)
```

## Tech Stack

- **AI backbone:** Claude (Anthropic) via Cowork — skills are SKILL.md prompt definitions that Claude executes
- **Document manipulation:** python-docx for XML-level resume editing, openpyxl for tracker management, reportlab + pdfplumber for JD PDF creation and extraction
- **Browser automation:** Claude's computer use capabilities for application form filling
- **Web scraping:** WebFetch + WebSearch for JD retrieval and job scouting
- **File format:** `.docx` resume/cover letter templates, `.xlsx` job tracker, `.pdf` JD archives

## Key Design Decisions

**Why XML-level editing instead of template substitution?** Formatting fidelity. Resume formatting is make-or-break for ATS parsing. By unpacking the `.docx` as XML and editing individual text runs while preserving their `<w:rPr>` (run properties) formatting tags, the tailored resume is pixel-identical to the original in font, size, color, and spacing. Template-based approaches lose this.

**Why a 90-point hard gate?** Because ITERATE-quality resumes (70-89) still have issues a recruiter would catch in a 6-second scan — missing keywords, buried metrics, generic language. The 90 threshold forces the tailor to actually differentiate the resume for each company, not just swap in a few JD keywords.

**Why separate the Pantry from the Tailor?** Separation of concerns. The Tailor knows *what keywords are missing*. The Pantry knows *what evidence exists in your career history*. By making evidence retrieval its own skill, the Tailor can't hallucinate bullets — it can only use what the Pantry finds in the Master Resume.

**Why a Differentiation Gate?** The first system audit found near-identical language across 4 tailored resumes. Without an explicit check, the tailor optimizes for "sounds good" and converges on the same phrasing every time. The gate compares against recent outputs and forces rewrites when similarity exceeds 90%.

## What I'd Build Next

- **Interview prep skill** — Parse the JD + tailored resume to generate likely behavioral and technical questions with STAR-formatted answers from career history
- **Networking skill** — Cross-reference target companies with LinkedIn connections for warm intros
- **Offer comparison engine** — Structured comparison of comp packages (base, equity, benefits, growth trajectory) with a decision framework
- **Feedback loop from interviews** — Track which tailored resumes led to interviews vs. rejections to tune the critic's scoring weights with real-world signal

## Running This Pipeline

This pipeline runs on [Claude Cowork](https://claude.ai) (Anthropic's desktop agent). To use it:

1. Set up a workspace folder with your base resume (`.docx`), master resume, job search strategy doc, and a cover letter template
2. Install the skills by copying the `skills/` folder contents into your Cowork skills directory
3. Run `pipeline N` to scout N jobs and process them end-to-end, or run individual skills (`scout jobs`, `tailor my resume for job 5`, `critic job 5`, etc.)

The skills are modular — you can run any of them independently or let the orchestrator chain them.

## License

MIT

---

*Built by Dominic Garcia — AI Product Manager exploring how agentic AI systems can automate complex, multi-step workflows while maintaining quality at scale.*
