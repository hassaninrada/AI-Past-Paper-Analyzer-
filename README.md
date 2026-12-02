# AI Past Paper Analyzer — Sindh Board

A responsive front-end starter for Classes 9–12. Branding: **Created by hassanain rada**.

## Current status
- Responsive selection interface for class, subject, chapter and study mode.
- No fabricated questions, repetition counts or exam years.
- **Not yet connected** to Supabase, OCR, a paper archive or an AI analysis service. The interface deliberately reports this instead of showing fake results.
- Chapter list currently defaults to “All chapters”; verified chapter metadata still needs to be imported.

## Required next integration
1. Collect permitted Sindh Board past-paper PDFs/images and record their year, class, subject, source URL and page information in `paper_sources`.
2. Run OCR on scanned papers, retain page references and normalize extracted questions.
3. Match questions to the correct current textbook chapter and store verified matches with provenance.
4. Expose read-only verified results through a secure backend/API connected to Supabase.
5. Keep privileged Supabase keys server-side; never commit service-role keys or secrets to this repository.

## Important syllabus rule
The new Class 11 and Class 12 Computer Science textbooks have changed. Do not match old Computer Science papers to the new syllabus. Until the relevant 2027 paper is added, label any questions from the new textbook as **textbook-based study questions**, not verified past-paper predictions. After that class's 2027 paper is added, switch that class to actual-paper analysis only.

## Run
Open `index.html` in a browser. This is a front-end starter, not a functioning past-paper analysis engine.
