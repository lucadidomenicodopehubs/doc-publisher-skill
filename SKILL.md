---
name: doc-publisher
description: >
  Generate publication-ready PDF, DOCX, and LaTeX documents with charts, tables,
  and professional formatting. Use this skill whenever the user asks to create,
  export, or format documents — including scientific papers, business reports,
  technical documentation, presentations converted to PDF, or any content that
  needs to be a well-formatted file (not just markdown). Also trigger when the
  user says "make a PDF", "create a report", "write a paper", "export as doc",
  "generate a document", "impagina", "formatta", "esporta in PDF", "scrivi un
  paper", or mentions LaTeX, academic formatting, or publication-ready output.
---

# Doc Publisher

Generate professional, publication-ready documents in PDF, DOCX, or LaTeX format
with charts, tables, mathematical notation, and proper typography.

## Available Output Formats

| Format | Engine | Best For |
|--------|--------|----------|
| **PDF (LaTeX)** | pdflatex / xelatex | Scientific papers, math-heavy docs, academic submissions |
| **PDF (WeasyPrint)** | weasyprint | Reports with custom design, HTML-to-PDF, branded docs |
| **DOCX** | python-docx | Editable documents, collaboration, Word-compatible output |
| **LaTeX source** | Direct write | When user needs .tex files to compile themselves |

## Decision Flow

```
User wants a document
    ├→ Scientific paper / math / academic → LaTeX → PDF
    ├→ Business report / branded → WeasyPrint HTML → PDF
    ├→ Editable / Word-compatible → python-docx → DOCX
    └→ User specifies format → use that format
```

## How to Generate Documents

### Option A: LaTeX → PDF (scientific papers, academic work)

Write a `.tex` file and compile with pdflatex. This is the best choice for
scientific papers because it handles citations, equations, cross-references,
and professional typesetting automatically.

```bash
# Write .tex file, then compile
pdflatex -interaction=nonstopmode -output-directory=/path/to/output document.tex
# Run twice for cross-references
pdflatex -interaction=nonstopmode -output-directory=/path/to/output document.tex
```

**LaTeX paper template** — use `references/paper-template.tex` as a starting
point for academic papers. It includes:
- Two-column IEEE-style layout (switchable to single-column)
- Abstract, keywords, numbered sections
- BibTeX citations
- Figures, tables, equations
- Author affiliations

**Charts in LaTeX** — generate chart images with matplotlib first, then
include them with `\includegraphics`. Read `references/charts-guide.md` for
the matplotlib integration pattern.

### Option B: WeasyPrint HTML → PDF (reports, branded documents)

Write an HTML file with CSS styling, then convert to PDF. Best for documents
that need custom visual design, logos, or branded layouts.

```python
import weasyprint
weasyprint.HTML(filename='report.html').write_pdf('report.pdf')
```

### Option C: python-docx → DOCX (editable Word documents)

Build a Word document programmatically. Best when the user needs to edit the
output or share with non-technical collaborators.

```python
from docx import Document
from docx.shared import Inches, Pt
from docx.enum.text import WD_ALIGN_PARAGRAPH

doc = Document()
doc.add_heading('Title', 0)
doc.add_paragraph('Content here')
doc.add_picture('chart.png', width=Inches(5))
doc.save('output.docx')
```

## Charts and Figures

Always use matplotlib for generating charts. The pattern is:

1. Generate chart as PNG/PDF with matplotlib (read `references/charts-guide.md`)
2. Include the image in the document (LaTeX: `\includegraphics`, DOCX: `add_picture`, HTML: `<img>`)

**Key principles for publication-quality charts:**
- Use `plt.style.use('seaborn-v0_8-paper')` for clean academic style
- Set figure size explicitly: `fig, ax = plt.subplots(figsize=(6, 4))`
- Use `plt.tight_layout()` before saving
- Save as PDF for LaTeX (`plt.savefig('fig.pdf', dpi=300, bbox_inches='tight')`)
- Save as PNG at 300 DPI for DOCX/HTML
- Always label axes, add legends, use colorblind-friendly palettes

## Scientific Paper Checklist

When generating an academic paper, ensure:
- [ ] Title, authors, affiliations, abstract, keywords
- [ ] Numbered sections (Introduction, Related Work, Method, Results, Discussion, Conclusion)
- [ ] Figures and tables numbered and referenced in text
- [ ] Equations numbered if referenced
- [ ] Bibliography with consistent citation style
- [ ] Page numbers
- [ ] Two-column layout (unless user specifies otherwise)
- [ ] PDF compiled twice for cross-references

## Italian/English

The skill works in both languages. Match the language of the user's request.
If the user writes in Italian, produce Italian documents unless they specify
otherwise (common for scientific papers to be in English).

## File Organization

Save generated documents in a clear structure:
```
docs/output/
├── paper.tex          # LaTeX source
├── paper.pdf          # Compiled PDF
├── figures/
│   ├── fig1.pdf       # Vector figures for LaTeX
│   └── fig1.png       # Raster figures for DOCX/HTML
└── paper.docx         # If DOCX requested
```
