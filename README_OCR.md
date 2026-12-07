# PDF → Markdown Conversion Benchmark — Dataset Pack

## Files
- `medical_guideline_benchmark.pdf` — the 20-page test document
- `ground_truth.md` — hand-authored ground-truth Markdown, one section per page,
  marked with `<!-- PAGE: N -->` comments so you can split it to match PDF pages
- (this file)

## Document
A fictional clinical practice guideline, **"Management of Acute Ischemic Stroke"**
(Meridian General Hospital — entirely synthetic, no real patient data), built to
exercise every element your pipeline (Docling / Marker / PyMuPDF4LLM + OCR + VLM
fallback) needs to handle.

## Page map (what each page tests)

| Page | Type | Challenge |
|---|---|---|
| 1 | Digital | Title page, centered layout, no body text |
| 2 | Digital | Table of contents — dotted leaders, nested entries |
| 3 | Digital | Plain prose + bulleted list |
| 4 | Digital | Prose with a sub-heading, smart quotes, % signs |
| 5 | Digital | Clean 3-column data table |
| 6 | Digital | Mixed: heading + checklist + table on one page |
| **7** | **Scanned** | Consent form, signature lines, image-only (OCR required) |
| **8** | **Scanned** | Lab report with a tabular layout baked into the image |
| **9** | **Scanned** | Radiology report, structured headings (HISTORY/FINDINGS/IMPRESSION) inside a scan |
| 10 | Digital | Two sub-sections, long checklist |
| 11 | Digital | 5-column dosing table + nested worked-example list |
| 12 | Digital | ASCII-art flowchart (`Preformatted` block) — hard reading-order / layout case |
| **13** | **Scanned** | "Handwritten-style" progress note (italic font), SOAP format, no table lines |
| **14** | **Scanned** | Physician order form, numbered list baked into a scan |
| 15 | Digital | Four H3 subsections each with its own bullet list (nested structure) |
| 16 | Digital | Checklist + small table + closing paragraph |
| **17** | **Scanned** | Dense multi-paragraph case study, scanned, no headings |
| 18 | Digital | Numbered reference list (8 citations) |
| 19 | Digital | Long, narrow-column technical table (NIHSS scoring, 15 rows) |
| 20 | Digital | Two-column index layout (tests column/reading-order detection) |

- **Scanned pages (7, 8, 9, 13, 14, 17):** rendered to images, then degraded
  (slight rotation/skew, Gaussian noise, blur, contrast/brightness shift,
  grayscale) to mimic real paper scans. These pages contain **zero extractable
  text** — confirmed with `pypdf.extract_text()` — so any tool that doesn't
  fall back to OCR will return nothing for them. Good candidates for your
  "cannot extract text normally → OCR" branch.
- **Hardest pages for baseline tools** (good VLM-fallback candidates):
  - Page 12 — ASCII flowchart (spatial/graphical logic, not naturally linear text)
  - Page 13 — italic "handwriting-style" scan with no visual table lines
  - Page 20 — two-column index (reading-order ambiguity)
  - Page 8 — scanned tabular data (OCR has to additionally recover table structure)
- **Page numbers**: every page has a footer `Page N of 20`, baked directly into
  both the digital pages and the scanned images (so OCR must also recover it).

## Suggested evaluation workflow
1. Run Docling, Marker, and PyMuPDF4LLM on `medical_guideline_benchmark.pdf`.
2. For each output page, detect pages with little/no extracted text (or compare
   against this known scanned-page list: 7, 8, 9, 13, 14, 17) → route to OCR.
3. Score OCR/VLM output confidence per page (e.g. low text density, garbled
   output, missing table structure) → route the worst pages to a VLM fallback.
4. Compare every tool's final Markdown against `ground_truth.md` (split by the
   `<!-- PAGE: N -->` markers) using metrics such as:
   - Text similarity (e.g. Levenshtein / ROUGE / BLEU on normalized text)
   - Table structure accuracy (cell-level F1, e.g. via TEDS)
   - Heading/structure detection accuracy
   - Reading-order correctness (especially pages 12, 20)
   - Page-number / footer recall
