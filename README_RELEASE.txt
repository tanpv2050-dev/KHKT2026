AEL 2.5.8 – Adaptive First Impression & Individual Growth

This is an incremental upgrade from AEL 2.5.7. It preserves the existing architecture and core learning workflows.

Contents:
- Code.gs_2.5.8 and backend/Code.gs: Apps Script backend
- frontend/: existing AEL frontend plus welcome flow, growth report and teacher research analytics
- AEL2026_Sheet_2.5.8.xlsx: workbook template with the two additional sheets
- docs/: migration guide, research protocol, changelog and test report
- tests/: existing regression suites plus AEL 2.5.8 integration checks

Important:
- Back up the live spreadsheet and Apps Script before deployment.
- Do not overwrite the live Google Sheet with the workbook template.
- Preserve existing Script Properties and the current /exec URL.
- Before publishing, check `frontend/js/config.js`. If it still contains `PASTE_APPS_SCRIPT_WEB_APP_URL`, replace it with the existing approved Web App `/exec` URL. Never put secret keys in frontend files.
- The build has not been live-tested on Apps Script/Sheets/Cloudflare.
- Status: staging-ready, not production-approved.
