# AI Past Paper Analyzer — Sindh Board

Responsive multi-class frontend and Supabase Edge Function for Classes 9–12. Branding: **Created by hassanain rada**.

## Current integration
- The GitHub Pages frontend and the Supabase `analyzer-api` Edge Function use the same multi-class, multi-subject interface.
- The Edge Function provides catalog, chapter-list, and verified past-paper report actions.
- The frontend only displays questions from verified exam-question and paper-source records; it does not fabricate questions, years, answers, or repetition counts.
- Supabase project: `pnaefpuwfyvnazvjhxfb` (`AI-Past-Paper-Analyzer`).

## Current data limitations (checked 2026-12-08)
- `paper_sources`: 4 verified Class 11 English sources (2023–2026), plus 6 user-verified Class 11 Maths source sections from the uploaded 24-page scan: Science Pre-Engineering and Science General groups for 2024, 2025, and 2026.
- `exam_questions`: 75 verified Class 11 English records and 15 verified Class 11 Maths question appearances extracted so far. Maths rows are grouped into chapter/method patterns, not compared by exact numerical values.
- `textbook_chapters`: 90 verified chapter records across Class 11 English, Class 11 Islamiat, Class 11 Maths, and Class 12 Islamiat.
- `textbook_content`: 423 Class 11 Maths page records from `Math XI.pdf`; 387 pages are mapped to the 12 textbook units. Some OCR/transcription placeholders remain and are not treated as verified textbook content.
- `pdf_documents`: 0 records. The uploaded Maths scan is referenced in the source register by its existing file name and scanned-page ranges; no outside paper archive is used as a substitute source.
- The accessible Maths scan contains year-labelled sections for 2024, 2025, and 2026. Do not claim full ten-year coverage until the remaining years are present and checked.
- The available English source register covers selected visible year-labelled pages for 2023–2026 from a 34-page scan. It is not a complete ten-year distribution.

## Analysis rules
1. Respect the user's verification of the uploaded Maths scan; do not reject it solely because of its printed heading. Do not import outside paper archives as substitute sources.
2. Match questions to textbook chapters only when supported by source evidence.
3. Count a repeated question once in the unique-question list, show all distinct verified years, and preserve alternate recorded wording/options for review. The report now separately tracks raw question-paper record appearances and distinct source papers, so repeated-year labels do not get mistaken for raw appearances.
4. Display repeat status separately from question importance; do not call a one-year question “repeated.”
5. Do not label textbook-only content as verified past-paper questions.
6. Do not mark unreviewed OCR content as verified.

## Next work
1. Review and verify the existing Maths textbook page content.
2. Add the actual Maths past-paper source scans and extract/verify their questions before generating Maths importance and repetition reports.
3. Import the complete Class 11 English textbook PDF and map all pages, sections, units, exercises, poems, and play content.


## Mathematics question matching

Class 11 Maths uses a separate pattern-matching path. It groups questions only within the same textbook chapter, compares mathematical-method cues and a normalized question structure, and replaces ordinary coefficient values and variable names before similarity matching. This is intended to recognize the same mathematical exercise pattern when numbers or variable letters change. It does not treat exact wording or exact numeric equality as the only repetition test.

Only rows linked to verified actual past-paper sources and marked verified are eligible for the report. Model papers are excluded. A pattern is not promoted as a verified repeated-year question unless the source rows provide the years. The currently accessible user-verified Maths scan contains 2024, 2025, and 2026 sections for Science Pre-Engineering and Science General. It is not a complete ten-year set. Only question appearances extracted from this uploaded scan are used; no outside paper archive is used.



## Maths textbook candidate workflow

The Maths report now has a separate textbook-candidate display. It reads extracted Class 11 textbook question candidates from `textbook_questions` and displays them chapter-wise as unverified candidates while waiting for actual year-wise exam-question records. These candidates are not counted as past-paper appearances or assigned exam years.

When verified Maths paper questions are present, the analyzer compares mathematical-method tags and number/variable-normalized structures. If a paper question has no chapter assigned, it can compare against textbook question candidates to suggest a chapter. A suggested chapter is not treated as verified until the source question and chapter are checked.

Current Class 11 Maths database status: 423 textbook page records; 24 pages have usable extracted text; 6 textbook question candidates are stored (all unverified); 0 year-wise Maths paper-question records are imported. Therefore no year-wise Maths importance ranking can yet be asserted.


## Model-paper exclusion

The analyzer excludes verified source records whose `paper_sources.source_title` contains “model” from past-paper question results and source counts. The uploaded 24-page Mathematics scan is explicitly headed “MODEL PAPERS XI” and is not used as a past-paper source. The 34-page ten-year book scan contains only its opening pages; its contents list Mathematics past-paper pages 316–340 and Mathematics year-question distribution pages 368–383, which are not present in that scan. Current Class 11 Maths counts remain 6 unverified textbook candidates, 0 exam-question records, and 0 Maths paper-source records.

## Textbook solutions in the Maths report

The Class 11 Maths textbook candidate records now support `solution_text` and `solution_status`. The analyzer fetches these fields and displays worked answers beneath textbook candidates where a solution has been checked. Two readable textbook items currently have solutions: the powers-of-`i` identity from printed page 7 and the skew-Hermitian diagonal MCQ from printed page 71. These remain textbook questions, not year-wise past-paper matches. The full book OCR is still incomplete; 24 of 423 page records currently have usable text.

## Maths annual-paper source queue (2021–2024)

Eight external annual-paper links have been added to `paper_sources` as `pending`: objective and subjective papers for 2021, 2022, 2023, and 2024. They are listed as source leads only; they are not counted as verified papers and no questions or years are reported from them until each PDF is opened, checked for board/class/subject/session, and its questions are extracted and reviewed. Model-paper links are not included. The analyzer API now returns pending source links separately and displays them in the empty-state report, while the verified-question query remains restricted to verified source records.


### First extracted Maths pattern findings (uploaded scan only)
- **Matrices & Determinants — Gauss-Jordan/Gaussian elimination systems:** 5 appearances across 2024–2026, including both Pre-Engineering and General groups.
- **Miscellaneous Series — odd-product infinite series leading to x² + 2x − 2 = 0:** 3 appearances across 2024 and 2025, in Pre-Engineering and General groups.
- **Linear Programming — graphical objective/constraint setup:** 3 appearances across 2024–2026 Pre-Engineering.
- **Linear Programming — maximize an objective at feasible-region corner points:** 2 appearances across 2024 and 2026 General Group.
- **Trigonometric Identities — sum-to-product ratio yielding tan(5θ):** 2 appearances across 2024 Pre-Engineering and 2025 General Group.

These are the patterns extracted and checked so far, not a claim that every question on the scan has already been transcribed. Maths matching keeps the chapter fixed, then compares the problem template/method and ignores changed coefficients or numerical values where appropriate. Each source appearance retains its year and group.
