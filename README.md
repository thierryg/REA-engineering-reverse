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

## Table of contents

Plan of the document ([PDF](docs/rea-technical-reference-report.pdf)). Links open the matching section of the [Markdown source](docs/rea-technical-reference-report.md).

- [1. Executive Summary](docs/rea-technical-reference-report.md#1-executive-summary)
- [2. Technical Presentation](docs/rea-technical-reference-report.md#2-technical-presentation)
  - [2.1 Identity Card](docs/rea-technical-reference-report.md#21-identity-card)
  - [2.2 Operating Principle](docs/rea-technical-reference-report.md#22-operating-principle)
  - [2.3 Engines Driven](docs/rea-technical-reference-report.md#23-engines-driven)
  - [2.4 Functional Scope by Domain](docs/rea-technical-reference-report.md#24-functional-scope-by-domain)
  - [2.5 Catalog Size](docs/rea-technical-reference-report.md#25-catalog-size)
  - [2.6 Project Status](docs/rea-technical-reference-report.md#26-project-status)
- [3. Architecture and Internals](docs/rea-technical-reference-report.md#3-architecture-and-internals)
  - [3.1 Overview](docs/rea-technical-reference-report.md#31-overview)
  - [3.2 Repository Layout](docs/rea-technical-reference-report.md#32-repository-layout)
  - [3.3 Architecture Rules](docs/rea-technical-reference-report.md#33-architecture-rules)
  - [3.4 The Evidence Model](docs/rea-technical-reference-report.md#34-the-evidence-model)
  - [3.5 Session and Lifecycle](docs/rea-technical-reference-report.md#35-session-and-lifecycle)
  - [3.6 Budgets, Limits, and Delivery](docs/rea-technical-reference-report.md#36-budgets-limits-and-delivery)
  - [3.7 MCP Transports](docs/rea-technical-reference-report.md#37-mcp-transports)
  - [3.8 Bridges and Inter-Process Authentication](docs/rea-technical-reference-report.md#38-bridges-and-inter-process-authentication)
  - [3.9 Tool Catalog and Context Cost](docs/rea-technical-reference-report.md#39-tool-catalog-and-context-cost)
- [4. Installation, Build, and Configuration](docs/rea-technical-reference-report.md#4-installation-build-and-configuration)
  - [4.1 Prerequisites](docs/rea-technical-reference-report.md#41-prerequisites)
  - [4.2 The Four Ways to Install](docs/rea-technical-reference-report.md#42-the-four-ways-to-install)
  - [4.3 What `setup` Does](docs/rea-technical-reference-report.md#43-what-setup-does)
  - [4.4 Automation Options](docs/rea-technical-reference-report.md#44-automation-options)
  - [4.5 Supported Agents](docs/rea-technical-reference-report.md#45-supported-agents)
  - [4.6 Configuring a Native Engine](docs/rea-technical-reference-report.md#46-configuring-a-native-engine)
  - [4.7 Useful Environment Variables](docs/rea-technical-reference-report.md#47-useful-environment-variables)
  - [4.8 Verify, Update, Uninstall](docs/rea-technical-reference-report.md#48-verify-update-uninstall)
- [5. Usage Reference](docs/rea-technical-reference-report.md#5-usage-reference)
  - [5.1 CLI-Specific Commands](docs/rea-technical-reference-report.md#51-cli-specific-commands)
  - [5.2 Global Output Options](docs/rea-technical-reference-report.md#52-global-output-options)
  - [5.3 Exit Codes](docs/rea-technical-reference-report.md#53-exit-codes)
  - [5.4 MCP Tools by Domain](docs/rea-technical-reference-report.md#54-mcp-tools-by-domain)
  - [5.5 Tools with Side Effects](docs/rea-technical-reference-report.md#55-tools-with-side-effects)
  - [5.6 Guided Prompts](docs/rea-technical-reference-report.md#56-guided-prompts)
  - [5.7 Error Codes](docs/rea-technical-reference-report.md#57-error-codes)
  - [5.8 Three Typical Workflows](docs/rea-technical-reference-report.md#58-three-typical-workflows)
- [6. Usage Scenarios](docs/rea-technical-reference-report.md#6-usage-scenarios)
  - [Scenario 1 — Triage of a Suspicious Binary](docs/rea-technical-reference-report.md#scenario-1--triage-of-a-suspicious-binary)
  - [Scenario 2 — Hardening Audit of a Fleet of Binaries](docs/rea-technical-reference-report.md#scenario-2--hardening-audit-of-a-fleet-of-binaries)
  - [Scenario 3 — Dependency Inventory and SBOM](docs/rea-technical-reference-report.md#scenario-3--dependency-inventory-and-sbom)
  - [Scenario 4 — Pre-Release Exposure Audit](docs/rea-technical-reference-report.md#scenario-4--pre-release-exposure-audit)
  - [Scenario 5 — Reverse Engineering of a Native Function](docs/rea-technical-reference-report.md#scenario-5--reverse-engineering-of-a-native-function)
  - [Scenario 6 — Firmware Analysis](docs/rea-technical-reference-report.md#scenario-6--firmware-analysis)
  - [Scenario 7 — Android Application Audit](docs/rea-technical-reference-report.md#scenario-7--android-application-audit)
  - [Scenario 8 — Electron Application Analysis](docs/rea-technical-reference-report.md#scenario-8--electron-application-analysis)
  - [Scenario 9 — Incident Response: Network and Logs](docs/rea-technical-reference-report.md#scenario-9--incident-response-network-and-logs)
  - [Scenario 10 — Comparison of Two Versions](docs/rea-technical-reference-report.md#scenario-10--comparison-of-two-versions)
  - [Scenario 11 — Dynamic Analysis and Instrumentation](docs/rea-technical-reference-report.md#scenario-11--dynamic-analysis-and-instrumentation)
  - [Scenario 12 — Continuous Integration](docs/rea-technical-reference-report.md#scenario-12--continuous-integration)
- [7. Security Analysis](docs/rea-technical-reference-report.md#7-security-analysis)
  - [7.1 Threat Model Declared by the Project](docs/rea-technical-reference-report.md#71-threat-model-declared-by-the-project)
  - [7.2 Attack Surface](docs/rea-technical-reference-report.md#72-attack-surface)
  - [7.3 Prompt Injection by the Target](docs/rea-technical-reference-report.md#73-prompt-injection-by-the-target)
  - [7.4 Usage Risks](docs/rea-technical-reference-report.md#74-usage-risks)
  - [7.5 Recommended Hardening](docs/rea-technical-reference-report.md#75-recommended-hardening)
  - [7.6 Project Vulnerability Management](docs/rea-technical-reference-report.md#76-project-vulnerability-management)
  - [7.7 Scope of Use and Legal Framework](docs/rea-technical-reference-report.md#77-scope-of-use-and-legal-framework)
- [8. Integration and Advanced Capabilities](docs/rea-technical-reference-report.md#8-integration-and-advanced-capabilities)
  - [8.1 The Investigation Skill](docs/rea-technical-reference-report.md#81-the-investigation-skill)
  - [8.2 Reducing Context Cost](docs/rea-technical-reference-report.md#82-reducing-context-cost)
  - [8.3 Resuming and Sharing Work](docs/rea-technical-reference-report.md#83-resuming-and-sharing-work)
  - [8.4 Feeding Other Tools](docs/rea-technical-reference-report.md#84-feeding-other-tools)
  - [8.5 Verified Reconstruction](docs/rea-technical-reference-report.md#85-verified-reconstruction)
  - [8.6 Agent Environments (AgentEnv)](docs/rea-technical-reference-report.md#86-agent-environments-agentenv)
  - [8.7 Integration Ideas for a Security Team](docs/rea-technical-reference-report.md#87-integration-ideas-for-a-security-team)
- [9. Limits, Points of Attention, and Alternatives](docs/rea-technical-reference-report.md#9-limits-points-of-attention-and-alternatives)
  - [9.1 Functional Limits](docs/rea-technical-reference-report.md#91-functional-limits)
  - [9.2 Operational Points of Attention](docs/rea-technical-reference-report.md#92-operational-points-of-attention)
  - [9.3 What This Report Did Not Verify](docs/rea-technical-reference-report.md#93-what-this-report-did-not-verify)
  - [9.4 Alternatives and Positioning](docs/rea-technical-reference-report.md#94-alternatives-and-positioning)
  - [9.5 When to Choose REA](docs/rea-technical-reference-report.md#95-when-to-choose-rea)
- [10. Glossary](docs/rea-technical-reference-report.md#10-glossary)
- [11. Lexicon](docs/rea-technical-reference-report.md#11-lexicon)
  - [11.1 REA-Specific Vocabulary](docs/rea-technical-reference-report.md#111-rea-specific-vocabulary)
  - [11.2 Acronyms and Abbreviations](docs/rea-technical-reference-report.md#112-acronyms-and-abbreviations)
  - [11.3 Tools Mentioned](docs/rea-technical-reference-report.md#113-tools-mentioned)
- [12. Appendices](docs/rea-technical-reference-report.md#12-appendices)
  - [12.1 Cheat Sheet](docs/rea-technical-reference-report.md#121-cheat-sheet)
  - [12.2 Quick Decision Tree](docs/rea-technical-reference-report.md#122-quick-decision-tree)
  - [12.3 Sources Consulted](docs/rea-technical-reference-report.md#123-sources-consulted)
  - [12.4 Method](docs/rea-technical-reference-report.md#124-method)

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
