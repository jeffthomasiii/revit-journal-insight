# Revit Journal Insight
Local-first Revit journal analysis and troubleshooting proof of concept.

## Run
Open index.html in a modern browser, or publish the repository root through GitHub Pages (Settings > Pages > Deploy from a branch > main / root). No build or dependencies required.

## Features
Local file reading, 15 diagnostic filters plus all entries, literal/regex search, configurable context, paginated timeline, color-coded tokens, rule-based explanations and text export. The initial sample is synthetic. No journal data is transmitted by the app.

## Limitations
Heuristic rules are not verified root causes. Counts overlap and can include benign references. Regex uses JavaScript syntax, not Notepad++ Boost syntax. Intended for Revit 2023–2026; real-version fixtures and browser testing are pending. Very large files and expensive regexes can block the UI; future work should use a Web Worker, cancellation and virtual scrolling. UTF-8 and BOM-marked UTF-16 supported. No AI service, PWA offline cache, or persistent storage yet. Do not publish client journals in the repository.

## Roadmap
1. Sanitized journal fixtures per Revit version, automated parser and browser tests.
2. Structured event grouping, timestamp parsing, deduplication, session summary, worker-based search.
3. Versioned diagnostic rule catalog with Autodesk source links, confidence and evidence.
4. Optional redaction and report export, offline PWA, opt-in AI interpretation with explicit consent.

Independent project; not affiliated with Autodesk.

## v0.2.0 — Diagnostic workbench
- Shared diagnostic colors in navigation, timeline and numbered context excerpts.
- Literal and regex match spans highlighted independently of syntax colors.
- Best-effort version/build and timestamp extraction; nearest preceding command correlation (not causal attribution).
- UTF-8, UTF-16 and Windows-1252 decoding; merged context ranges.
- JavaScript syntax and synthetic parser smoke test passed. Browser rendering and real Revit 2023–2026 journals remain unvalidated.
- Remaining parser roadmap: operation lifecycle grouping, background workers, virtualized rendering and broader timestamp/header fixtures.
