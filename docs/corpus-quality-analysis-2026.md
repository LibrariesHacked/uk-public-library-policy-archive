# Corpus Quality Analysis & Common Structure Proposal (150 Reports)

*Analysis conducted: December 2026 across all 150 archived reports in `archive/reports/`.*

## 1. Executive Summary

The archive now holds **150 reports** spanning 1995–2026 (`96` at `review_level: converted`, `53` at `reviewed`, `1` at `verified`). While all 150 pass the existing `scripts/validate_all.py` checks, a deep programmatic audit reveals widespread structural inconsistency, conversion artifacts, and edge cases where specific document genres or elements ("things") lack a uniform representation.

This document records the empirical findings across all 150 `report.md` files, proposes a **canonical common structure** covering every document genre and content element in the corpus, and outlines a **three-phase remediation plan** that feeds back into `docs/markdown-specification.md`, `prompts/pdf-conversion.md`, `prompts/qa-review.md`, and `scripts/validate_markdown.py`.

---

## 2. Empirical Audit Findings (150 Reports)

### A. Front Matter Drift & Corruption
Across the 150 `report.md` files, **30 distinct YAML front matter keys** are in use:
- Core keys present in all 150: `id`, `title`, `publisher`, `year`, `review_level`.
- Inconsistent / partially populated keys: `subtitle` (148), `document_type` (140), `country` (135), `source_url` (134), `pages` (122), `language` (118), `creators` (114) vs `author` (18), `publication_date` (114) vs `date` (26), `identifier` (105) vs `identifiers` (4), `source_pdf` (104), `pdf_sha256` (23), `topics`/`sectors`/`coverage` (5 each).
- **Critical defect found**: In `dcms-barnet-library-inquiry-decision-2019`, a global search-and-replace injected Markdown image syntax (`![Michael Ellis MP Signature](assets/signature-michael-ellis.jpg)`) directly inside the YAML `creators:` field.
- `document_type` in `catalogue/reports.yaml` has **26 overlapping values** (e.g. `research-report` vs `research`, `policy-report` vs `policy-paper` vs `policy`, `evaluation-report` vs `evaluation`, `briefing` vs `briefing-paper`).

### B. Heading Hierarchy & Title Page Defects
- **Multiple H1 (`#`) headings**: **25 reports** use `#` for chapter headings rather than reserving `#` strictly for the document title (e.g. `libraries-connected-test-and-learn-guide-2026` has 19 H1s; `libraries-connected-strategic-plan-2023-2027` has 10 H1s).
- **Missing H1 (`#`) heading**: **3 reports** have no `#` title at all (`high-court-gloucestershire-somerset-libraries-judgment-2011`, `slic-forward-public-library-strategy-2021`, `welsh-public-library-standards-sixth-framework`).
- **No subheadings (`##`/`###`) at all**: **2 reports** (`slic-forward-public-library-strategy-2021`, `welsh-public-library-standards-sixth-framework`) are essentially flat text extractions lacking structural headings.
- **Skipped heading levels** (`H1` → `H3` or `H2` → `H4`): **31 reports** skip heading levels (e.g. `carnegie-engaging-libraries-phase-1-2019` jumps from `#` title directly to `### Acknowledgements`).

### C. Formatting, Whitespace & PDF Extraction Artifacts
| Defect Type | Reports Affected | Examples / Scale |
| :--- | :---: | :--- |
| **Trailing spaces** | **109** | `ace-bop-economic-review-2014` (3,036 lines), `ace-health-and-wellbeing-benefits-2015` (1,693 lines) |
| **Bare / unlinked URLs** | **50** | URLs in prose/footnotes not wrapped in `<...>` or `[...](...)` |
| **Multiple blank lines (`\n{3,}`)** | **35** | `carnegie-engaging-libraries-phase-1-2019` (35), `carnegie-making-a-difference-2020` (32) |
| **Unreferenced assets in `assets/`** | **35** | `carnegie-engaging-libraries-phase-1-2019` (33 unused files), `ambition-and-opportunity-2015` (15) |
| **Heavy hard-wrapping in prose** | **18** | `cms-committee-library-closures-2012` (4,790 lines), `carnegie-making-a-difference-2020` (2,388 lines), `ace-bop-economic-review-2014` (2,339 lines) |
| **Empty table cells (`\| \|`)** | **17** | `dcms-lofe-innovation-fund-evaluation-2018` (35), `cms-committee-public-libraries-2005` (5) |
| **False-positive footnotes (`N.[^M]`)** | **11** | `ace-bop-economic-review-2014` has **54** section numbers (`1.1`, `1.2`, `5.1`) misparsed as `1.[^1]`, `1.[^2]`, `5.[^1]` |
| **Unconverted Unicode bullets (`•`)** | **10** | **549 lines total**: `slic-forward-public-library-strategy-2021` (198), `single-digital-presence-programme-report` (115), `welsh-government-wpls-sixth-framework-analysis-2026` (78) |
| **Literal tab characters (`\t`)** | **6** | `slic-forward-public-library-strategy-2021` (238), `welsh-public-library-standards-sixth-framework` (106), `expert-review-public-libraries-wales-2014` (79) |
| **Non-breaking spaces (`\xa0`)** | **5** | `expert-review-public-libraries-wales-2014` (238), `slic-forward-public-library-strategy-2021` (30) |
| **Soft hyphens (`\xad`)** | **2** | `dcms-wirral-public-library-inquiry-2009`, `welsh-public-library-standards-sixth-framework` |
| **`<br>` tags in body** | — | **2,253** inside pipe tables (valid multiline cells); **1** outside tables |

### D. Structural Inconsistency Across Common Elements
- **Table of Contents (58 reports)**: Currently formatted in at least 7 incompatible ways: `- Section (1)`, GFM pipe tables, `- [Section](#slug)` without pages, `- Section (Page 1 / Page 5)`, `- [Section](#slug) (page 3)`, `- **3** Introduction`, and raw tab-separated lines. Only 2 reports follow the `markdown-specification.md` example (`- [Section](#page-N) (p. N)`).
- **Case Studies (22+ reports)**: 17 use bare `### Case Study: ...` headings, 5 use blockquoted `> ### Case Study: ...`, and others use bold inline labels.
- **Figures & Captions**: 18 reports use italic captions below images, 8 leave plain `Figure N:` captions, and 32 reports have no embedded images at all (even when PDFs have cover art or charts).

---

## 3. Canonical Common Structure & Representation of All "Things"

Every `report.md` should follow a single predictable skeleton while accommodating the specialized genres present in the corpus:

### A. Canonical Document Skeleton
1. **YAML Front Matter** (minimal, standardized, synced with `metadata.yaml`):
   - Required: `id`, `title`, `publisher`, `year`, `review_level`.
   - Recommended standard set: `subtitle`, `creators`, `publication_date`, `country`, `language`, `document_type`, `pages`, `source_url`.
   - No Markdown syntax, image embeds, or raw newlines inside YAML string values.
2. **Page 1 — Cover / Title Block**:
   - `<!-- PAGE: 1 -->`
   - Cover image (if present): `![Cover: <Title>](assets/cover.jpg)`
   - `# <Document Title>` (the **only** H1 in the file)
   - `## <Subtitle>` (if present; otherwise omit)
   - `**<Issuing Body / Author(s)>**`
   - `*<Publication date, place, command/ISBN/reference details>*`
3. **Prelims & Table of Contents**:
   - `## Contents` (or `## Table of Contents` matching source heading)
   - Formatted consistently as a Markdown list: `- Section Title (p. N)` (or nested `-   Sub-section (p. N)`), never a flat paragraph or tab-separated dump.
   - `## Foreword` / `## Preface` / `## Acknowledgements` / `## Executive Summary`
4. **Main Body Hierarchy**:
   - `##` strictly for top-level chapters / major parts.
   - `###` for section subheadings (never skip from `#` to `###`).
   - `####` for sub-sections; avoid `#####` unless source genuinely has 5 levels.
   - Unwrapped prose paragraphs (no mid-sentence hard line breaks from PDF column widths).
5. **Back Matter**:
   - `## Appendices` / `## Appendix A: ...`
   - `## Glossary`
   - `## References` / `## Bibliography`
   - `## Footnotes` (all `[^N]: ...` definitions consolidated at the very end, after the last `<!-- PAGE: N -->` marker).

### B. Standard Representation for Every "Thing" in the Corpus

| "Thing" / Element | Canonical Markdown Representation | Notes / Edge Cases |
| :--- | :--- | :--- |
| **Numbered policy paragraphs** | `**1.** Paragraph text...` separated by blank lines | Never bare `1. ` across headings. |
| **Genuine ordered lists** | `1. Item`, `2. Item` (starting at 1, contiguous) | No intervening headings. |
| **Unordered lists** | `- Item` (standard hyphen-space) | Never raw `•`, `◦`, `▪`, or tabs. |
| **Callouts / Case Studies / Action Boxes** | Blockquote `> ### Case Study: Title` or `> ### ACTION` | Every line prefixed with `> `. Categorized actors use `> <u>Actor</u>`. |
| **Pull quotes & Epigraphs** | `> “Quote text...”` + `\n> — Attribution` | Distinct from case study boxes (no `###` heading). |
| **Tables** | GFM pipe table with blank lines before/after | Empty cells use `—`. Multiline cells may use `<br>`. Complex merged cells (`rowspan`/`colspan`) use clean HTML `<table>`. |
| **Charts, Graphs & Infographics** | `![Descriptive alt text](assets/figure-NNN.jpg)` + `*Verbatim caption.*` | If the chart contains key numerical data not in the prose, include a concise GFM data table or structured summary in a blockquote/collapsible or caption note beneath it. |
| **Glossaries / Directories** | `- **Term** — Definition` (or GFM table for multi-column directories) | Avoid undifferentiated walls of plain text. |
| **Footnotes & Endnotes** | Inline `[^N]` + consolidated `## Footnotes` at end | Never attach to section numbers (`1.1` ≠ `1.[^1]`). Wrap URLs in `<...>`. |
| **Parliamentary Q&A (Select Committees)** | `**Q1 Chair (Name):** Question...` / `**Witness Name:** Answer...` | Each speaker turn as its own unwrapped paragraph. |
| **Legal Judgments** | `# Case Title` (Page 1) + `**1.**` or `**[1]**` numbered paragraphs + blockquote for party/counsel caption block | Preserves neutral citation `[2011] EWHC 2687 (Admin)` and sub-clauses (`(i)`, `(a)`). |
| **Correspondence / Decision Letters** | Letterhead/address block (`> ` or clean line-separated metadata), `# Subject / Title`, unwrapped body paragraphs, embedded `![Signature](assets/...)` | Never inject signature images into YAML front matter. |
| **OCR Uncertainty** | `[UNCERTAIN]` inline at exact ambiguous token | Never silently guess degraded numbers/words. |

---

## 4. Retrospective Impact on Prompts & Validation

To ensure future conversions and reviews enforce this common structure automatically:
1. **`docs/markdown-specification.md`**:
   - Codify the `#` (single H1) rule, no heading-level skips, unwrapped prose paragraphs, `<br>` permitted *only* inside pipe tables, and add explicit sections for **Parliamentary Q&A**, **Legal Judgments**, **Correspondence**, and **Charts/Infographics**.
   - Standardize Table of Contents format to `- Section Title (p. N)` (or `- [Section Title](#page-N) (p. N)` where anchor links are used).
2. **`prompts/pdf-conversion.md`**:
   - Add explicit prohibitions against: (a) multiple `#` H1s, (b) skipping heading levels, (c) leaving PDF hard line-wraps inside paragraphs, (d) leaving `•` Unicode bullets or `\t` / `\xa0`, (e) converting decimal section numbers (`1.1`, `1.2`) into `1.[^1]` footnotes, (f) bare unbracketed URLs.
   - Add genre-specific instructions for Q&A evidence, legal judgments, letters, and chart data transcription.
3. **`prompts/qa-review.md`**:
   - Expand the 12 audit criteria to check single-H1 discipline, heading level continuity, prose unwrapping, Unicode bullet/whitespace cleanliness, and false-positive footnotes.
4. **`scripts/validate_markdown.py`**:
   - Add automated checks (warnings first, then errors once cleaned) for:
     - Multiple `#` H1 headings or missing `#` H1
     - Skipped heading levels (`H1` → `H3`, `H2` → `H4`)
     - Unconverted Unicode bullets (`•`, `◦`, `▪`)
     - Literal tabs (`\t`), non-breaking spaces (`\xa0`), soft hyphens (`\xad`), trailing whitespace, and `\n{3,}`
     - `<br>` outside pipe tables
     - Empty table cells (`| |`)
     - Suspicious section-number footnotes (`\b[1-9]\.\[\^\d+\]` in headings/TOCs)
     - Unreferenced files in `assets/`
     - Bare URLs outside `<...>` / `[...](...)`

---

## 5. Phased Remediation Plan

- **Phase 1 — Deterministic Automated Cleanup (Safe Scripted Pass)**:
  - Strip trailing whitespace (109 reports), collapse `\n{3,}` (35 reports), replace `\xa0` and `\xad`, convert `\t` in prose/lists, convert `•` bullets to `- ` (10 reports), wrap bare URLs in `<...>` (50 reports), fill empty table cells `| |` with `| — |` (17 reports), and fix `dcms-barnet-library-inquiry-decision-2019` front matter.
- **Phase 2 — Structural & Semantic Remediation (Targeted Batches)**:
  - Fix the **11** false-positive `N.[^M]` footnote reports (especially `ace-bop-economic-review-2014` with 54 instances).
  - Demote extra H1s (`#` → `##`) in the **25** multi-H1 reports and fix heading skips in **31** reports.
  - Unwrap hard-wrapped PDF prose in the **18** affected reports (preserving intentional line breaks in poetry/addresses/lists/tables).
  - Reconcile the **35** reports with unreferenced `assets/` images (embed missing figures or delete unused thumbnails).
  - Re-format the **2** flat-text reports (`slic-forward-public-library-strategy-2021`, `welsh-public-library-standards-sixth-framework`) and standardize Contents sections across the **58** reports with TOCs.
- **Phase 3 — Spec, Prompts & Validator Update**:
  - Update `docs/markdown-specification.md`, `prompts/pdf-conversion.md`, `prompts/qa-review.md`, and `scripts/validate_markdown.py`, then run `python scripts/validate_all.py` to lock in zero regressions.
