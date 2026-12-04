# REA — Technical Reference Report

A technical reference report on [REA](https://github.com/morluto/rea)
("Reverse Engineer Anything"): an MCP server and CLI that give an AI agent
unified access to reverse-engineering tools for native binaries,
JavaScript/Electron, .NET, Android, websites, firmware, and runtime or
network captures. REA orchestrates existing engines (Hopper, Ghidra, IDA,
Kuna, JADX, Frida, mitmproxy, pwndbg, …) and returns structured results,
each carrying its evidence and limits.

The report covers the architecture and internals, installation and
configuration, a usage reference, usage scenarios, a security analysis,
integration and advanced capabilities, limits, a glossary, a lexicon, and
appendices. It analyzes the `rea-agents` npm package, version 7.0.0,
commit `7c53f21` (December 2, 2026).

## Documents

| File | Description |
| :--- | :--- |
| [docs/rea-technical-reference-report.pdf](docs/rea-technical-reference-report.pdf) | The report, in English (generated) |
| [docs/rea-technical-reference-report.md](docs/rea-technical-reference-report.md) | Its Markdown source |
| [docs/diagrams/](docs/diagrams/) | Figures, as Graphviz `.dot` sources |
| [docs/style.css](docs/style.css) | Print stylesheet (A4, page numbers) |
| [docs/build-pdf.sh](docs/build-pdf.sh) | Markdown → PDF build script |
| [docs/fr/rea-technical-reference-report.fr.pdf](docs/fr/rea-technical-reference-report.fr.pdf) | Original French version |

## Building the PDF

```sh
docs/build-pdf.sh                       # -> docs/rea-technical-reference-report.pdf
docs/build-pdf.sh SOURCE.md OUTPUT.pdf  # any other Markdown file
PDF_ENGINE=weasyprint docs/build-pdf.sh # force WeasyPrint instead of Chrome
```

The pipeline is:

1. `docs/diagrams/*.dot` → SVG with Graphviz `dot`;
2. Markdown + `style.css` → self-contained HTML with pandoc (table of contents,
   syntax highlighting, embedded figures);
3. HTML → PDF with headless Chrome/Chromium (≥ 131 for page numbers), or
   WeasyPrint as a fallback.

Intermediate files go to `docs/build/` (ignored by git).

### Requirements

| Tool | Debian/Ubuntu package |
| :--- | :--- |
| pandoc ≥ 2.9 | `pandoc` |
| Graphviz | `graphviz` |
| Chrome/Chromium, or WeasyPrint | `chromium` / `google-chrome-stable`, or `weasyprint` |
| DejaVu fonts | `fonts-dejavu` |
