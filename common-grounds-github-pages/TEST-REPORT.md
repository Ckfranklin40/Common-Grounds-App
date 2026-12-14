# Common Grounds verification

Tested December 14, 2026 using Playwright with installed desktop Google Chrome in headless mode. Final test run passed.

## Functional checks — passed

- All six place cards and map markers render without JavaScript errors.
- Local `file://` launch and HTTP hosting under `/Common-Grounds-App/` both render correctly.
- Case-insensitive, trimmed, accent-insensitive search (including `akadi` → `AKÂDI`).
- Category and neighborhood filters combine correctly; map markers match results.
- Empty search state and reset restore the expected results.
- HTML/script-like search text is handled as text, without execution.
- Place details open from map markers; historic-site notices display.
- Map zoom and reset operate.
- Saved places persist across reloads; removal and empty saved states work.
- Saved-place text download contains the expected address.
- Curated routes contain the expected intermediate address in the Google Maps link.
- Save-all-stops adds the three Eastside stops.
- Neighborhood links apply their intended filter.
- Calculator: 2,000 people × $25 × 52 weeks = $2,600,000.
- Source and privacy dialogs open; Escape closes dialogs.
- Internal section anchors resolve.
- Browser storage denial produces a session-only save notice; malformed storage does not break startup.
- The app makes no external network requests during these interactions.

## Layout and document checks — passed

- No horizontal page overflow at 320, 390, 768, and 1440 pixels wide.
- Mobile detail dialog does not overflow horizontally.
- Desktop and mobile screenshots inspected; final refinements move map controls away from the Northeast marker.
- Unique static element IDs and all nine filter options present.
- The script, styles, and artwork are embedded in one HTML file.

## Limits of verification

This is not a full accessibility conformance audit, a Safari/Firefox test, or a test on physical phones. Native dialogs, focus styling, labels, reduced-motion support, and a skip link are included, but comprehensive screen-reader testing was not performed.

The repository was not changed and GitHub Pages was not deployed. The project-subdirectory test reproduces the URL structure locally, not the GitHub deployment service. External navigation URLs were inspected for structure; no bookings, live journey validation, or exhaustive external-link availability test was performed. Source pages were reviewed during creation, but operating status, ownership, accessibility, and site access were not independently confirmed with owners or on site. The map is intentionally schematic, with approximate positions.
