# PDF Law to JSON – Extract Legal Document Structure

Extract structured data from legal PDFs (Saudi regulations) using PyMuPDF + Tesseract OCR.

## What it does

- Reads a PDF (scanned or digital)
- Extracts text (OCR for image-based pages using Tesseract)
- Cleans headers/footers (وزارة العدل، المملكة...)
- Parses structure using regex:
  - الباب (Part)
  - الفصل (Chapter)
  - المادة (Article)
- Outputs JSON with nested hierarchy

## Pipeline

1. Load PDF with PyMuPDF
2. Try direct text extraction
3. If failed (scanned page), use OCR with Tesseract (Arabic + English)
4. Clean text (remove headers, footers, diacritics, normalize digits)
5. Parse structure using regex patterns
6. Export to JSON

