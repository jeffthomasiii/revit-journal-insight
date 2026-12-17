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


## v0.2.1 — Advanced journal parsing
- Session investigation views: incident candidates, command segments, chronological events, add-in references.
- Explicit outcome evidence for synchronization, save, open and upgrade command segments; recovered, completed, degraded, failed, terminated and undetermined classifications.
- Clickable investigation entries and color-coded outcome evidence in the interpretation panel.
- Simple negative counters excluded from incident candidates; original diagnostic searches retained.
- Synthetic smoke test passed for recovered sync, failed save, undetermined exception, zero-error exclusion and add-in reference extraction. JavaScript syntax checked.
- Limitations: command boundaries and outcomes are heuristic, not causal attribution; add-in references are not an installed inventory; investigation lists display first 500 entries; real journal and browser validation pending. Next: worker processing and large-file rendering.


## v0.2.2 — Performance and scalability (initial)
- Background Web Worker decodes files, parses metadata and lifecycle, and counts diagnostic categories. Stage indicators and cancellation retain the previous journal.
- Journal rendering bounded to 150 lines per page; search input debounced by 250 ms. Timed-out messages included in potential issue category.
- Synthetic parser/index benchmark (10k/100k/500k lines): 24/206/1049 ms in development runtime, excluding browser rendering and worker transfer. Not a browser benchmark.
- Remaining: true virtual scrolling, worker-based interactive search, memory profiling and live browser/cancellation tests. Regex search still runs on main thread; large or pathological patterns may block it.


## v0.3.0 — Diagnostic knowledge base (draft)
- `knowledge-base/rules.json`: 18 independently editable rules across 12 domains, with stable IDs, severity, patterns, possible causes, verification, actions, precautions, target versions and reference status.
- Searchable rule browser and multiple matching rule cards in line interpretation. Hosted app loads JSON; bundled snapshot supports local/offline use.
- Synthetic matching tests passed for access violation, sync failure, timeout, graphics failure and negative/routine lines. JavaScript syntax checked.
- Rules are draft heuristics; Autodesk Help links are general starting points, not rule-specific verified sources. Real journal validation and browser testing remain pending. Update bundled snapshot when editing JSON for offline parity.


## v0.4.0 — Advanced investigation (initial)
- Retain multiple journals in memory, switch active sessions, compare version/build, incident counts and command outcomes.
- Aggregate diagnostic rule matches across sessions; compare referenced add-in filenames in session order.
- Per-session investigation notes and clickable evidence bookmarks.
- Synthetic aggregation test and JavaScript syntax check passed. Browser and real-journal tests pending.
- Limits: sequential file loading, no persistent storage, no synchronized side-by-side raw log panes, no semantic incident deduplication. Rule aggregation runs on the main thread; retained journals increase memory usage. Sample is included until removed. Switch away before removing active session. Next: reporting and privacy.


## v0.5.0 — Support reporting and privacy (initial)
- Local report snapshot for active or all retained sessions, case reference, symptoms, environment, findings, outcomes, recurring matches and draft troubleshooting guidance.
- Optional notes, add-in references and bookmarked excerpts with configurable context; off by default.
- Best-effort redaction of filenames (session aliases), Windows/UNC paths, emails, GUIDs, IPv4-like strings, URLs and custom literal terms. Not anonymization or secret detection; review manually.
- Preview and explicit review confirmation before HTML, Markdown or JSON export. HTML can be printed to PDF using browser print. Raw findings export remains explicitly unredacted.
- Syntax and synthetic redaction smoke test passed; browser/export and actual journal validation pending. Snapshot must be regenerated after changes to underlying investigation. No direct PDF generator or persistence yet.


## v0.5.1–0.6.0
Professional formatted reports with prioritized guidance; executive, technical and escalation profiles. Executive JSON contains profile and report text only. PWA manifest, SVG icon and service worker cache app assets. Explicit opt-in IndexedDB storage saves one unredacted investigation snapshot, replacing the previous snapshot; restore and delete supported. No encryption, automatic saving, named history or update UI. Browser installation, offline operation, storage and report rendering require end-to-end validation. Existing diagnostic rules remain draft.


## v0.7.0 — Bring Your Own AI
Optional provider-independent prompt preparation from a reviewed report snapshot. Select a task, edit and review the exact prompt, then copy or download it and manually paste into an approved AI assistant. External links open provider homepages without transmitting journal content. No API keys, embedded login, automatic response import, or paid backend. Prompt preparation is local; external inference requires provider access. Redaction is incomplete and AI guidance requires verification. Syntax checks passed; browser clipboard, offline and end-to-end tests pending.


## v0.7.1 — AI response and validation workspace
Manually record individual AI recommendations, provider, verification evidence, investigator conclusions and investigator-assigned status. Reviewed statuses require evidence and conclusion text; this is not automatic verification. Optional redacted appendix in technical/escalation HTML, Markdown and JSON reports; executive reports omit it. Reviews apply to the retained session set at entry time, and are memory-only (not included in IndexedDB snapshots). No API or external transmission. Syntax checks passed; browser and report integration tests pending. Next: v0.8 quality assurance.


## v0.7.4 — AI Diagnostic Workbench
Readable imported summary and finding cards, expandable evidence, session/line navigation for explicit Session N, line N references, review progress, in-progress status, recommendation copy, and targeted follow-up prompts with ±20 lines around cited starting lines. Import requires a prompt prepared in the current session; users must paste the corresponding response. References are AI-supplied and range-checked, not independently verified. Reviews remain memory-only. Existing optional report appendix retained. Custom redaction regex escaping corrected. Syntax and synthetic import/reference tests passed; live browser testing pending.


## v0.8.0 — QA baseline
Run `node --test tests/regression.test.mjs` (Node 22). GitHub Actions runs the suite on pushes and pull requests. Synthetic tests are not real Revit validation. Manual release gates: Edge/Chrome/Firefox load and search; AI copy/import/jump/follow-up; report preview and export; offline reload and snapshot restore/delete; large-file responsiveness; sanitized real journals from 2023–2026 including successful, recovered and failed sessions. Verify rule guidance against issue-specific authoritative documentation before production approval. No paid AI dependencies. Custom literal redaction and journal navigation refresh corrected. CI and live browser results not yet confirmed.


## Mobile PWA design standard / v0.8.1-mobile-poc
Approved ten-screen mockup governs mobile layout: navy top bar, white rounded cards, blue primary actions, red/amber diagnostic severity, purple AI icon, five bottom tabs in exact order Home / Analyze / AI / Reports / More. Home uses a 2×2 tile grid and Quick Status. Analyze separates results, findings, journal and detail; AI and reports reuse existing controls; More exposes storage, privacy and installation. Desktop workbench retained above 760 CSS pixels. No simulated device chrome. This is a first functional layout pass, not pixel-perfect: splash, dedicated report cards, native-style installation sheet and detailed finding screens require further refinement. Browser and visual comparison tests pending.


## Desktop redesign — v0.8.2 desktop POC
Approved blue architectural dashboard reference: fixed navy sidebar, seven destinations, welcome/upload area, four diagnostic metrics, prioritized findings, recent sessions and purple AI workbench entry. Dashboard uses loaded non-demo sessions, counts distinct matched rules rather than confirmed incidents, and links to existing evidence. Existing desktop diagnostic controls remain in dedicated destinations; mobile shell unchanged. Architectural illustration is an original simplified SVG approximation. Recent list is loaded sessions, not persistent snapshot history. Settings currently exposes local storage controls. Syntax checked; live browser and visual acceptance pending.
