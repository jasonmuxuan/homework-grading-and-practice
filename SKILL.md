---
name: homework-grading-and-practice
description: Grade multi-student homework PDFs or images across any K-12 subject (Math, Physics, Chemistry, Biology, Chinese, English, History, Geography, Politics), diagnose per-student per-question error causes, export interactive print-ready HTML grading reports, and match similar practice questions from local reference books (教辅 PDFs) to assemble targeted HTML practice papers with cropped original diagrams. Use whenever the user asks to batch-grade student homework, analyze per-question mistake causes, export grading reports to HTML, or pick similar/variant questions from a textbook or reference book to build a practice test.
allowed-tools: client
---
# homework-grading-and-practice

A reusable end-to-end workflow for batch-grading student homework across any subject, diagnosing individual and class-wide error causes, and assembling targeted similar-question practice papers directly from local reference books.

## When to Use

- The user provides a multi-student homework PDF or image set and asks to grade each student and explain error causes per question.
- The user wants grading results and class-wide mistake diagnostics exported as a clean, printable HTML report.
- The user points to a local textbook or reference book PDF (教辅书/真题汇编) and asks to match similar questions by weak knowledge points and compose a practice test (for example, 10-question or 15-question drills).

## Steps

### Phase 1: Inspect Homework Structure and Verify the Answer Key

1. Locate the target homework file in the user's connected folder using `client:find_by_name`.
2. Check total page count before viewing (do not open large PDFs directly in one shot). Use Ghostscript (`gs -q -dNODISPLAY --permit-file-read="<path>" -c "(<path>) (r) file runpdfbegin pdfpagecount = quit"`) or Swift `PDFKit` to get the page count.
3. Render all homework pages into `$GEMINI_WORKSPACE_DIR/hw_pages/page_%02d.png` at 180 DPI via `gs -q -dNOPAUSE -dBATCH -sDEVICE=png16m -r180`.
4. View the first 2-4 pages via `client:view_file` to identify:

   - Pages per student (for example, 1 page or 2 pages per paper).
   - Whether the leading pages are a teacher reference answer key (红笔样卷/空白姓名卷).
   - Exact questions, sub-questions, scoring points, units, and required calculation or proof steps.

5. Independently verify every standard answer against subject conventions (flagging any missing units, omitted steps, or typos even if present in a teacher sample key).

### Phase 2: Batch-Grade Every Student Visually

1. Inspect all remaining student pages directly in the main loop in parallel batches of 4-5 `client:view_file` calls so every handwritten digit, symbol, unit, erasure, and solution step is visually verified.
2. For each student, record:

   - Basic metadata (name, class, ID, page range).
   - Verbatim answer per question and judgment (`正确` / `部分正确` / `错误` / `未作答`).
   - Concrete, subject-specific error diagnosis rather than generic labels (for example: concept confusion, formula misuse, calculation slip, rounding/significant-figure error, missing unit, missing required derivation steps, misread condition, or vocabulary/grammar error).

3. Synthesize a class-wide overview matrix and group recurring mistakes into 3-5 actionable classroom review points with concrete remediation tips.

### Phase 3: Locate and Match Similar Questions from Reference Books

1. Locate the specified reference book PDF in the connected folder.
2. Probe text extractability first using a short Swift `PDFKit` script (`doc.pageCount`, sample page text lengths, and keyword search for target concepts).
3. Handle both PDF types cleanly:

   - **Text-layer PDF**: Use `PDFKit` keyword search to jump straight to candidate pages.
   - **Scanned PDF (text length 0)**: Render the first 8-10 pages at 120 DPI to read the Table of Contents (目录), locate the exact book page numbers for matching chapters and thematic drills (专题突破/当堂检测), compute the PDF-to-book page offset, and render only those target pages at 200-220 DPI.

4. View the rendered candidate pages and select the requested number of high-similarity questions mapped directly to the class's top error causes, recording exact book title, edition, page number, and question label for every item.
5. For questions containing diagrams, charts, apparatus, maps, or photos:

   - Crop each diagram cleanly from the high-DPI rendered page using Swift `CoreGraphics` (`CGImage.cropping(to:)`) into `$GEMINI_WORKSPACE_DIR/ref_crops/`.
   - Visually inspect every cropped diagram via `client:view_file` to verify clean borders and 100% accurate readings, values, and answers before writing the answer key.

### Phase 4: Generate Print-Ready HTML Deliverables

Save final HTML deliverables directly into the user's connected folder (never leave user deliverables only inside `$GEMINI_WORKSPACE_DIR`).

1. **Grading and Error-Analysis Report HTML**:

   - Include KPI summary cards, verified standard answer table, full-class grading matrix, class-wide error diagnosis cards, and per-student detailed tables.
   - Add client-side student filter tabs (`全部学生` + individual student buttons) and `@media print` CSS that hides interactive controls and avoids splitting student cards across pages.

2. **Targeted Practice Paper HTML**:

   - Include a standard exam header (name, class, time, score), section headings, original source badges (教辅页码与题号), and targeted error-fix tags.
   - Embed all cropped original diagrams as offline `data:image/png;base64,...` data URIs so the single HTML file works anywhere with zero broken links.
   - Place the full answer key and step-by-step explanations in a toggleable bottom section (hidden by default for clean student printing, with a one-click show/hide button and `page-break-before: always` when printed visible).

3. **Pre-Delivery Verification**:

   - Verify both HTML files exist in the connected folder, close cleanly (`</html>`), and contain the exact expected count of embedded base64 images.
   - Share clickable `file://` links to both deliverables in the final response.

## Gotchas

- **Do not delegate local workspace image reads to background subagents**: Subagents cannot access the parent's `$GEMINI_WORKSPACE_DIR`, and automated subagent wakeups can lose local Mac file-tool access. Keep page inspection in the main loop using parallel batches of 4-5 `client:view_file` calls.
- **Do not open massive reference PDFs directly**: Scanned textbooks are often 100-500 MB. Always inspect page count and TOC pages first, then render only the specific pages you need with `gs`.
- **Always zoom-verify diagram-based answers**: Never guess scale readings, instrument ticks, geometric labels, or chart values from low-res full pages. Inspect the cropped high-DPI figure directly before finalizing the answer key.
- **Match subject grading standards**: Adapt error taxonomy to the subject (for example, calculation steps and units for STEM; text evidence and logic for Chinese/History/Politics; grammar, tense, and collocation for English) while keeping the HTML structure uniform.
