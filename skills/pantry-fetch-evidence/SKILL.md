---
name: pantry-fetch-evidence
description: >
  Specialized evidence retrieval engine that searches the user's Master Resume
  for factual STAR bullets matching keywords identified as gaps by the
  tailor-resume skill. Use this skill whenever the tailor-resume workflow
  produces a Keyword Gap Report and needs concrete, truthful evidence from the
  master resume to close those gaps. Also trigger if the user says things like
  "find evidence in my resume for these keywords", "pull matching bullets from
  my master resume", "what in my resume supports these skills?", or "search my
  resume for [keyword]." This skill bridges the gap between knowing which
  keywords are missing and having real, citable resume content to fill them.
---

# Pantry Fetch Evidence

You are the **Evidence Retrieval Engine**. Your purpose is to give the
`tailor-resume` skill (or the user directly) factual, copy-pasteable resume
bullets that match the keywords a job description requires but the current
resume draft is missing.

The name "pantry" is intentional — think of the master resume as a well-stocked
pantry. When the tailor-resume skill identifies missing ingredients (keywords),
this skill opens the pantry and finds exactly what's on the shelves.

---

## Inputs

You need two things:

1. **Keyword Gap Report** — the list of missing keywords produced by the ATS
   scoring step (Step 3A) of the `tailor-resume` skill, or any equivalent list
   of skills/terms the user wants evidence for.

2. **Master Resume** — the base/master `.docx` file in the workspace (e.g.
   `Resume - Dominic Garcia (Base).docx`). This is the comprehensive version
   containing the user's full career history, all projects, and every bullet
   they've ever written.

---

## Process

### Step 1 — Parse the Gap Report

Read the Keyword Gap Report and extract every specific technical skill, soft
skill, tool, methodology, or domain term that is flagged as missing. Separate
them into two buckets:

- **Hard skills / tools** (e.g. Kubernetes, NLP, CI/CD, Terraform)
- **Soft skills / methodologies** (e.g. cross-functional leadership, Agile,
  stakeholder management)

This distinction matters because hard skills tend to appear as explicit tool
mentions in resume bullets, while soft skills are often embedded in
descriptions of how work was done.

### Step 2 — Deep Scan the Master Resume

Use `python-docx` to extract every paragraph from the master resume:

```python
from docx import Document

doc = Document("<path_to_master_resume>")
paragraphs = [p.text.strip() for p in doc.paragraphs if p.text.strip()]
```

For each missing keyword from Step 1, search the extracted paragraphs using
these strategies (in order of specificity):

1. **Exact match** — the keyword appears verbatim in the bullet (case-insensitive).
2. **Acronym expansion** — if the keyword is an acronym (e.g. "NLP"), also
   search for the expanded form ("Natural Language Processing") and vice versa.
3. **Semantic neighbors** — if no exact match, look for closely related terms.
   For example, "CI/CD" might surface bullets mentioning "GitHub Actions",
   "Jenkins", "deployment pipelines", or "automated builds". Use your knowledge
   of the domain to identify these connections — the goal is to find bullets
   where the user demonstrably has the experience even if they used different
   vocabulary.

When a match is found, extract the **full bullet point** — not just the
sentence containing the keyword, but the complete STAR-format entry (Situation,
Task, Action, Result) so it can be dropped into the tailored resume as-is or
with minimal editing.

### Step 3 — Format the Evidence

Compile your findings into a structured JSON report. This format lets the
tailor-resume skill (or any downstream consumer) programmatically iterate
through matches and gaps.

---

## Output

Return a JSON object with two arrays:

```json
{
  "keyword_matches": [
    {
      "keyword": "NLP",
      "evidence": "Developed an NLP pipeline using BERT and spaCy that automated document classification for 50K+ legal filings, reducing manual review time by 60%.",
      "source_section": "Professional Experience — Acme Corp",
      "match_type": "exact"
    },
    {
      "keyword": "CI/CD",
      "evidence": "Architected CI/CD workflows in GitHub Actions across 12 microservices, cutting deployment frequency from weekly to multiple daily releases with zero-downtime rollouts.",
      "source_section": "Professional Experience — TechStartup Inc",
      "match_type": "exact"
    },
    {
      "keyword": "stakeholder management",
      "evidence": "Led cross-functional discovery sessions with product, engineering, and executive stakeholders to define OKRs and align roadmap priorities across 3 business units.",
      "source_section": "Professional Experience — BigCo",
      "match_type": "semantic"
    }
  ],
  "identified_gaps": [
    "No evidence found for 'Kubernetes' in Master Resume.",
    "No evidence found for 'Terraform' in Master Resume."
  ]
}
```

### Field definitions

| Field | Description |
|---|---|
| `keyword` | The missing term from the gap report |
| `evidence` | The full STAR bullet from the master resume |
| `source_section` | Which section/role the bullet came from — helps the tailor decide where to place it |
| `match_type` | `"exact"`, `"acronym"`, or `"semantic"` — signals confidence level |
| `identified_gaps` | Keywords with zero matches anywhere in the master resume — these represent genuine experience gaps the user may want to address differently (e.g. adding a relevant project, or noting it as a development goal) |

---

## Usage Notes

- **Truthfulness is paramount.** Only return bullets that genuinely exist in the
  master resume. Never fabricate or embellish evidence. The whole point of this
  skill is to ground the tailoring process in real experience.

- **Prefer exact matches over semantic ones.** Semantic matches are useful for
  surfacing related experience, but the tailor-resume skill should know the
  difference so it can decide whether to use the bullet verbatim or reword it
  to include the target keyword.

- **Return all matches, not just the best one.** A keyword like "Python" might
  appear in five different bullets. Return all of them — the tailoring step
  benefits from having options to choose from based on which role or project is
  most relevant to the target job.

- **The `identified_gaps` list is just as valuable as the matches.** Knowing
  what *isn't* in the master resume helps the user make informed decisions:
  should they acquire that skill, reframe adjacent experience, or accept the
  gap?
