# udani-lseg-sdet

Targeted interview-prep package for **Udani Weerasinghe** (a close friend) for the
**Associate Lead SDET** role at **LSEG (London Stock Exchange Group)**, requisition
R0098555. A separate job-search track from the Associate Lead QA role she landed at Sysco Labs.

## What this is

All prep content lives under `content/`:

- `job_description.md`, `jd_critique.md` — the JD and a critical analysis of it.
- `cv.md`, `cv_critique.md` — her CV (markdown copy) and a critique.
- `interview_guide_udani.md` — personalized strategy guide.
- `interviewer_amy_lee.md`, `interviewer_andy_purtell.md` — interviewer profiles
  (Amy Lee, Director QE; Andy Purtell, QE Manager).
- `interview_prep/` — ~15 numbered topic files (testing fundamentals, automation,
  performance, infra/cloud, financial domain, DevOps, defect management, leadership,
  scenario-based, AI/modern QA, security, general SDET, AWS, etc.).

## Build

Python project managed with `uv` (`pyproject.toml`, `uv.lock`). `src/generate_pdf.py`
renders the content to `output/interview_guide.{html,pdf}` using `src/style.css`.

```bash
uv run python src/generate_pdf.py
```

## Related

- Her CV source: `../udanige-mewwa-eka`. General prep: `../udani-interview-notes`.
- Current freelance work: `../udani-upwork`.
- Knowledge base: `~/knowledge/people/udani/`.
