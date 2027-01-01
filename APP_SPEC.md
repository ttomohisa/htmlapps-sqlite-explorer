# APP_SPEC.md

## Product
SQLite Explorer v1.1.4

## Goal
A privacy-friendly single-HTML app that lets a user open an unfamiliar SQLite database and quickly understand its structure and data without uploading it.

## Non-negotiable constraints
- `src/index.template.html` is the source of truth.
- Release artifact is `dist/index.html`.
- Runtime network access is blocked.
- Must work from `file://` and static hosting.
- Japanese and English live in the same HTML.
- No dark mode.
- v1.1.4 is read-only and never writes back to the source database.
- Third-party dependencies are pinned and embedded by the build.
- The self-extract loader is ASCII-only, inherits the embedded favicon from `dist/index.html`, and restores the standalone HTML byte-for-byte.

## v1.1.0 scope
1. Database Overview
2. Paginated table browser
3. Schema / DDL viewer
4. ER diagram
5. Declared foreign keys
6. Relationship inference
7. Column profiler
8. Read-only SQL editor with cached 100-row result pagination
9. EXPLAIN QUERY PLAN
10. CSV / JSON export (complete SQL results; JSON requires unique column names)
11. Database-wide value search
12. Sort / filter / column visibility in the data browser
13. Smart Cell Inspector for JSON, dates, URLs, UUIDs, Base64 candidates, and common BLOB formats
14. Record Relationship Explorer using declared and inferred relationships
15. Database Health score with quick_check / foreign_key_check and structural warnings
16. ER diagram focus mode

## Relationship inference
Only candidates that look like foreign-key columns are evaluated.
Confidence combines:
- column/table naming match
- SQLite affinity compatibility
- sampled value overlap

Declared foreign keys are solid lines; inferred relationships are dashed lines.
Inference is advisory and must never be presented as guaranteed truth.

## Read-only SQL
Allow:
- SELECT
- WITH
- EXPLAIN
- explicitly whitelisted read-only PRAGMA statements

Block all other statements.

## Mobile UX

- Hide only the informational app footer at the existing 820px mobile breakpoint. Preserve functional navigation/action bars, their safe-area clearance, and the wider-screen footer.

Below 820px:
- no shrunken desktop sidebar
- bottom navigation for Overview / Data / Schema / Analyze / SQL
- file information appears in a compact mobile bar
- primary actions remain touch-friendly

## Acceptance criteria
- Template placeholders each occur exactly once.
- CSP contains `connect-src 'none'`.
- No external runtime script/style URLs.
- Opening a valid SQLite file populates Overview.
- Table data pages without loading the entire table into DOM.
- Data exports include visible columns and all matching rows across pages, respecting the active text or relationship filter and sort order.
- Global search covers tables and views, skips declared BLOB columns, and shows at most 100 hits. View hits open in Data without record relationship controls.
- Relationship inference does not replace declared FK data.
- Write SQL is rejected before execution. The SQLite connection also enables `query_only`.
- Wide SQLite integers retain all digits in the UI and CSV. JSON represents integers outside the safe JavaScript range as decimal strings.
- Databases marked as WAL mode display a persistent warning that uncheckpointed changes are outside the loaded main file.
- SQL result pages render at most 100 cached rows without rerunning queries. New queries, errors, reset, and file replacement clear the previous page state.
- Zero-row SQL results retain their column headers. With known columns, CSV includes the header and JSON exports an empty array when names are unique.
- Duplicate result column names disable JSON export with an EN/JA explanation and a download-handler guard. CSV remains positional; distinct-name JSON keeps its object-array format.
- Language switch updates visible navigation/help text.
- `dist/index.self-extract.html` has readable loader text, the same embedded favicon as `dist/index.html`, and restores `dist/index.html` byte-for-byte.

## Responsive control behavior

Long filenames wrap in Overview. In narrow or short windows, Columns stays inside the viewport and scrolls; Escape closes it and returns focus to Columns. Table sorting retains keyboard focus.
- Opening any modal prevents background page scrolling.
- Cell Inspector and Record Relationships dismiss on an outside-backdrop click; inside and keyboard-activated content stays open, and existing native Close/Escape and preview cleanup remain intact.
- The local-processing badge retains its shared shield/check icon.

## Offline application information

- Keep the app title, language switch and Help in the header. Use the desktop footer for the version, the app license and the configured GitHub link. At 820 CSS pixels or less hide the informational footer, preserving controls and operational notices.
- Finish Help with a collapsed **アプリ情報 / About this app** section. Show the same release version, a UTC build timestamp and the original license. Keep the source address readable offline. A repository link opens only at the user's request.
- Copy only the public app name, version, build time, variant and source revision when available. If clipboard access fails, offer the same text for manual copying. Never read the clipboard or include file paths or user input in this operation.
- Test both languages with a keyboard, a narrow viewport and a clean offline browser. Verify the last line of the license is reachable, Escape closes Help and keyboard focus returns to the trigger.
- Keep `src/app-info.json` aligned with `LICENSE`, the repository configuration and the actual distributed components. The builder reads these files locally through `scripts/expand-app-info.ps1`. Review the original attribution, license, notice, applicable source and distribution terms before changing a component or its recorded digest. Bundled text hashes use UTF-8 without BOM, trimmed and with LF line endings.

## v1.1.4 — Interaction requirements

Keep notifications above mobile navigation, accounting for the safe area and changes to the menu height.
