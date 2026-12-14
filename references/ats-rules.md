# ATS Parsing Rules & Checklist

Distilled from real-world ATS parsing tests across Workday, Greenhouse, Lever, iCIMS, and Taleo.

## Core Principles

1. **ATS rarely auto-rejects—it makes you invisible.**
   Recruiters search the ATS like a database using keywords, job titles, and experience ranges. If your resume doesn't parse cleanly or lacks exact search terms, it never surfaces.

2. **Exact job title match (10.6x callback impact).**
   - Put the **exact job title** from the job posting in your resume header or summary.
   - Do not use synonyms or creative variations (e.g., if the posting says `Senior Product Manager`, use `Senior Product Manager`, not `Product Lead`).

3. **Avoid the "pretty resume" tax.**
   - **Single-column layout only.** Two-column layouts scramble reading order (job titles merge with skills).
   - **No tables, graphics, icons, or emojis.** Icons (like a phone symbol) parse as `U+260E` or blank noise.
   - **Standard section headers only:** `Work Experience`, `Education`, `Skills` (not `My Journey` or `Toolkit`).
   - **Contact info in the body, not headers/footers.** Many ATS parsers ignore document headers and footers completely.

4. **Keyword sweet spot: 25–35 exact keywords.**
   - Pull **25–35** relevant, role-specific keywords and phrases directly from the job description.
   - Below 25: insufficient visibility in recruiter searches.
   - Above 35: risks triggering AI/ATS keyword-stuffing detectors.
   - Use **exact wording** from the posting (e.g., `Adobe Creative Cloud` vs `Adobe Creative Suite`).
   - Weave keywords in naturally. Never use white text or hidden blocks—modern AI screening flags and penalizes it.

5. **Consistent date formatting.**
   - Pick one format and use it everywhere.
   - `Month Year` (e.g., `Jan 2020 - Mar 2023`) parses most reliably. Mixing formats (`Jan 2019`, `2019-01`, `January '19`) causes ATS systems to miscalculate total years of experience.

6. **File format & naming.**
   - **`.docx`** is the safest, most reliably parsed format across all major ATS platforms.
   - Use **`.pdf`** only when the application explicitly requests it (and ensure it is a text-based PDF exported from a word processor, never a scanned image).
   - Name the file cleanly: `Firstname-Lastname-Resume.docx` (no spaces, special characters, or `_v3_FINAL` tags).

7. **Acronyms & honest metrics.**
   - **Acronyms:** Introduce key terms as `Full Term (ACRONYM)` on first use (e.g., `Amazon Web Services (AWS)`).
   - **No unnecessary or fabricated measurements:** Only use real numbers provided by the candidate. Avoid inventing arbitrary percentages (e.g., "50% of this", "45% of that") to pad bullet points.

## Quick-Fix Checklist

- [ ] Exact job title from posting in header/summary
- [ ] Single-column layout (no tables, no graphics)
- [ ] Standard section headers (`Work Experience`, `Education`, `Skills`)
- [ ] Contact info in document body (not header/footer)
- [ ] 25–35 exact keywords from the job description
- [ ] Consistent `Month Year` dates throughout
- [ ] No icons, emojis, or decorative elements
- [ ] No keyword stuffing or hidden text
- [ ] Saved as `.docx` (unless PDF is explicitly requested)
