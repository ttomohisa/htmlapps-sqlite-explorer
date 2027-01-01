# Changelog

## Unreleased

- Data exports now use the current filters, sort order and visible columns across all pages, including when following a relationship.
- Empty SQL results retain their column names and support header-only CSV and empty JSON exports.
- Database-wide search now includes views. Selecting a view hit opens the filtered view in Data.
- Fixed English text in Japanese health results, Cell Inspector and accessibility labels.
- The release workflow now reads the configured app version and its matching changelog entry.

## v1.1.4 - 2026-12-26

- Keep notifications above mobile navigation, accounting for the safe area and changes to the menu height.
- Place the version and app license in the desktop footer. Make version details, source and the license available offline in Help on phones and desktops.
- Add a version-only copy action with a manual fallback when clipboard access is denied.

## v1.1.3 - 2026-11-13

- Fixed stale table rows after replacing a database and mismatched CSV exports after changing the analysis selection.
- Preserved all SQLite integer digits in the UI, CSV and JSON. Large integers are exported as decimal strings in JSON.
- Warned when opening a WAL-mode database about changes stored in its separate WAL file.
- Tightened read-only SQL and fixed false positives for quoted identifiers.
- Fixed view pagination and filtering, generated-column visibility, SQLite-prefixed user table names, and implicit foreign-key targets.
- Hide the informational footer in the existing phone layout while preserving functional actions and the wider-screen footer.

## v1.1.2 - 2026-10-10

- Wrap long Overview filenames and allow narrow grid/table-scale columns to shrink without page overflow.
- Bound the Columns menu in narrow/short viewports; close it on Escape, outside click, or resize, restoring summary focus on Escape.
- Retain keyboard focus on the replacement sort button after table rerender without changing sort order.
- Lock background scrolling for open modals while preserving existing dialog sizing.
- Close Cell Inspector and Record Relationships on outside-backdrop clicks while preserving inside and keyboard actions and existing preview cleanup.
- Add layout, menu lifecycle, sort-focus, and existing shield-badge regressions.

## 1.1.1 - 2026-10-09

- Normalize the app icon background to `#16624f` with 25% corner radii, and keep the asset, header and favicon consistent without changing the artwork.
- Added a cached 100-row pager for SQL results while keeping complete-result CSV/JSON exports.
- Prevented JSON exports with duplicate column names from silently overwriting values; added bilingual guidance to use unique AS aliases or CSV.

## 1.1.0 - 2026-08-25

- Added database-wide value search.
- Added table filtering, sortable columns, column visibility controls, and resizable headers.
- Added Smart Cell Inspector with JSON/date/URL/UUID/Base64/BLOB detection and image previews.
- Added Record Relationship Explorer for declared and inferred relationships.
- Added Database Health score with structural checks, `quick_check`, and `foreign_key_check`.
- Added ER diagram focus mode and lightweight database fingerprinting.
- Gzip-compressed the embedded `sql-asm.js` payload and removed the outer Base64 layer around the asset bundle, reducing standalone HTML size without changing the UI or offline behavior.
- Added compatibility fallbacks for Windows PowerShell environments without `Get-FileHash` and `::new()` constructor syntax.
- Hardened the self-extract loader against Windows PowerShell 5.1 encoding corruption, inherited the standalone favicon, and added regression verification.
- Reworked the Overview table ranking into a denser Table scale summary with row, column, index, foreign-key, and primary-key status.
- Added direct navigation from Overview table rows to the Data Explorer and a View all tables action.

## 1.0 - 2026-08-15

- Initial SQLite Explorer implementation.
- Added Database Overview.
- Added table browsing and CSV/JSON export.
- Added schema/DDL and ER diagram.
- Added declared and inferred relationships.
- Added column profiler.
- Added read-only SQL and query-plan view.
- Added bilingual and mobile-first navigation.
- Added template-compatible standalone/self-extract build.
