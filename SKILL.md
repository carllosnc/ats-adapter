---
name: ats-adapter
description: Review, score, and rewrite resumes to pass Applicant Tracking Systems (ATS) and match a target job description. Use when the user wants to tailor a resume for a job posting, check ATS compatibility, fix formatting/parsing issues, or optimize keywords.
license: MIT
metadata:
  author: carllosnc
  version: "1.1.0"
---

# ATS Adapter

Review and rewrite resumes so they parse cleanly in Applicant Tracking Systems (Workday, Greenhouse, Lever, iCIMS, Taleo) and surface in recruiter searches for a specific job description.

## Inputs

Collect or ask for:
1. **Current resume** (text, `.docx`, `.pdf`, or `.md`).
2. **Target job description** (the full posting, including exact job title).

If either is missing, ask the user for it before rewriting.

## Workflow

### 1. Audit the Resume Against ATS Rules

Read [references/ats-rules.md](references/ats-rules.md) for the full rule set. Check the resume for:
- **Exact job title match**: Does the header/summary use the exact job title from the job posting (not a synonym)?
- **Layout & parsing safety**: Single-column only? No tables, text boxes, graphics, icons, or emojis?
- **Contact info placement**: Is name, email, and phone in the main body (not in a document header/footer)?
- **Standard section headers**: Uses `Work Experience`, `Education`, `Skills` (not creative headers like `My Journey` or `Toolkit`)?
- **Consistent date format**: Uses one format throughout, ideally `Month Year` (e.g., `Jan 2020 - Mar 2023`)?
- **Keyword alignment**: Extracts 25–35 exact, role-specific keywords/phrases from the job description. Flags missing keywords and warns if over 35 (keyword-stuffing risk).
- **File format**: Recommends `.docx` as the master format (text-based `.pdf` only if explicitly requested).

### 2. Present the Audit

Give a concise, scannable report:
- **ATS Readiness Score** (e.g., `X/10` or percentage based on formatting + keyword coverage).
- **Critical Fixes** (layout, headers, contact info, date inconsistencies, missing exact title).
- **Keyword Gap**:
  - Present (`N` matched)
  - Missing (prioritized list from the job description)
  - Target: **25–35 exact keywords** woven in naturally.

### 3. Rewrite the Resume

Produce a clean, single-column, ATS-safe rewrite tailored to the job description:
- Place the **exact job title** from the posting in the header/summary.
- Put **contact info in the body** (plain text, no icons/emojis).
- Use **standard section headers**: `Summary`, `Work Experience`, `Skills`, `Education`.
- Standardize all dates to `Month Year` (e.g., `Jan 2020 - Mar 2023` or `Jan 2023 - Present`).
- Naturally weave **25–35 exact keywords** from the job description into the summary, experience bullets, and skills section—never invent experience or stuff keywords.
- Pair acronyms with full terms on first use: `Full Term (ACRONYM)` (e.g., `Search Engine Optimization (SEO)`).
- **No unnecessary or fabricated metrics**: Only include numbers/percentages that the candidate actually provided. Never invent arbitrary stats like "improved X by 50%" or "reduced Y by 45%" just to pad bullets.
- Keep formatting plain and clean (no tables, columns, or decorative symbols).

### 4. Deliver & Advise

- Output the rewritten resume in clean Markdown (and offer to save as `.docx` or `.md` if the user wants).
- Remind the user to submit as `.docx` unless the application specifically requires PDF.
