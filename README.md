# ats-adapter

An agent skill for reviewing, scoring, and rewriting resumes to pass Applicant Tracking Systems (ATS) and match a target job description.

## Install via skills.sh

```bash
npx skills add carllosnc/ats-adapter
```

## What It Does

1. **Audits** your resume against real-world ATS parsing rules (Workday, Greenhouse, Lever, iCIMS, Taleo).
2. **Identifies** formatting traps (two-column layouts, tables, icons, contact info in headers/footers, non-standard section names, inconsistent dates).
3. **Targets 25–35 exact keywords** from the job description without keyword stuffing.
4. **Rewrites** your resume into a clean, single-column, ATS-safe format with the exact job title from the posting.

## Structure

```text
ats-adapter/
├── SKILL.md                 # Skill instructions and workflow
├── references/
│   └── ats-rules.md         # Full ATS parsing rules and quick-fix checklist
├── README.md
├── LICENSE
└── .gitignore
```
