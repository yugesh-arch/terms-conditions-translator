# Terms & Conditions Translator — Hidden Trap Finder

A lightweight, single-file (`index.html`) web application that helps students, employees, tenants, and everyday consumers understand agreements with exact evidence quotes and plain-English explanations.

## Features
- **Evidence-First Findings:** Organized into **Hidden Charges**, **Data / Privacy**, and **Lock-in / Exit**, always quoting the exact supporting clause before the explanation.
- **No Guessing:** Displays `"Not mentioned in the provided document."` when a category has no supporting text.
- **Guardrailed AI (V1), Raw AI (V0) & Side-by-Side Comparison:** Compares strict grounded analysis against a basic summary on the same source text.
- **Offline Fallback & Sample Mode:** Works 100% locally without an API key using deterministic rule-based detection, plus 5 built-in fictional sample agreements.
- **TXT & Selectable-Text PDF Support:** Local File API extraction (via pinned `pdf.js` when online), with clear rejection of scanned/image-only PDFs.
- **Optional Session-Only Gemini Key:** Memory-only key handling (no `localStorage`, no cookies, no analytics) with XSS-safe DOM rendering and print/PDF report export.

## Quick Start
Open `index.html` directly in a modern browser, or serve locally:
```bash
python3 -m http.server 8080
```
Then visit `http://localhost:8080/index.html`.

## Legal Disclaimer
This tool provides an informational summary of text you supply. It is not a lawyer, does not provide legal advice, and does not determine whether a term is lawful or enforceable. AI and rule-based analysis can miss context or make mistakes. Read the original document and consult a qualified legal professional before making important decisions.
