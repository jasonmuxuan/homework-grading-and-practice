# Homework Grading & Practice Builder Skill

English | [简体中文](./README_CN.md)

A universal AI Agent Skill (`SKILL.md`) for K-12 teachers and educators to **batch-grade multi-student homework**, **diagnose per-student per-question error causes**, **export interactive print-ready HTML grading reports**, and **match similar practice questions from local reference books (PDFs)** to assemble targeted HTML practice papers with cropped original diagrams.

## Highlights

- **All K-12 Subjects Supported**: Works across Mathematics, Physics, Chemistry, Biology, Chinese, English, History, Geography, and Politics, adapting error taxonomy to each discipline.
- **Visual Handwriting Verification**: Splits multi-student PDFs into high-DPI pages and inspects handwritten answers, units, erasures, and derivation steps directly — while independently verifying teacher answer keys.
- **Handles Huge Scanned Reference Books**: Supports both text-layer PDFs and 100–500 MB scanned reference books via TOC-guided selective high-DPI rendering (zero full-book bloat).
- **Authentic Cropped Original Diagrams**: Crops rulers, instruments, geometry figures, charts, and photos directly from scanned reference books and embeds them offline as Base64 images.
- **Print-Ready Interactive HTML Deliverables**:
  - **Grading & Error-Analysis Report**: KPI summary cards, verified answer key, full-class grading matrix, student filter tabs, and `@media print` A4 pagination.
  - **Targeted Practice Paper**: Standard exam header, book source badges (edition/page/item), targeted remediation tags, and a one-click show/hide answer key toggle for clean printing.

## Workflow Overview

```text
Homework PDF / Images
   │
   ├─► 1. Page Rendering & Standard Answer Verification
   ├─► 2. Visual Per-Student Per-Question Grading & Error Diagnosis
   ├─► 3. Reference Book Lookup (Text-Layer or Scanned TOC Offset) & Diagram Cropping
   └─► 4. Print-Ready HTML Grading Report + Offline-Embedded Practice Paper
```

## Repository Structure

```text
homework-grading-and-practice/
├── SKILL.md        # Core Agent Skill specification and workflow
├── README.md       # English documentation
├── README_CN.md    # Chinese documentation (中文说明)
└── LICENSE         # MIT License
```

## Requirements (macOS)

- **Ghostscript (`gs`)**: Used for fast selective PDF page rendering (`brew install ghostscript`).
- **Swift (`PDFKit` & `CoreGraphics`)**: Built into macOS for fast PDF text probing and lossless diagram cropping.
- **Python 3**: Used for assembling self-contained Base64 HTML practice papers.

## Installation

1. Copy or clone this repository into your agent's skills directory (or import `SKILL.md` directly via your AI assistant's Skills Manager):
   ```bash
   git clone https://github.com/jasonmuxuan/homework-grading-and-practice.git
   ```
2. Ensure the skill is enabled in your assistant's skill settings.

## Example Prompts

- *"Grade every student's homework in `@physics_hw.pdf`, give per-question error analysis, export an HTML report, and match 10 similar practice questions from `@reference_book.pdf`."*
- *"Batch-grade `@math_test.pdf`, summarize the top 4 class-wide mistakes, and assemble a 10-question targeted drill sheet from our local workbook PDF."*
- *"Grade `@chemistry_quiz.pdf` and output a printable HTML review report for class."*

## License

MIT License. See [LICENSE](./LICENSE) for details.
