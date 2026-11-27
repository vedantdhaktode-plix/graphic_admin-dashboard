# PLIX Graphics Manager Dashboard

A Google Apps Script web app for the existing **Graphics Tasklist 2026** tab.

## Logo and interactive individual progress chart

The supplied PLIX / The Plant Fix logo is embedded unchanged into the dashboard header and browser favicon for the hosted/static preview. `assets/plix-logo.png` is an exact copy of the supplied asset. No logo redraw or external font is required. Embedded images keep the sidebar logo available in the standalone Apps Script HTML without uploading extra files.

Below the bar chart in the right column, Individual work progress shows a selectable designer's current task-status distribution. Hover or keyboard-focus a slice to see its count and percentage; click a slice or legend item to select it; View tasks opens the task register filtered to that designer and status. Clear selection returns to the whole non-cancelled assignment set. POC and Brand SPOC filters apply. A global designer-filter change updates the pie selection; its own selector can inspect another designer independently.

This pie uses all assignments since 1 September, not only completions within the top date filter. Cancelled tasks are excluded from its denominator. Shared tasks count once for the selected designer. This is task-status composition, not a measured percentage of creative effort or quality. Zero-count categories are shown in the legend and disabled; empty selections show an empty state rather than a fabricated chart.

### Browser tab icon in the Google Apps Script deployment

Google Apps Script ignores favicon links inside its HTML iframe. Its top-level tab icon must be configured through `HtmlOutput.setFaviconUrl`, which is wired to the optional `CONFIG.faviconUrl` setting in Code.gs. If you want the same tab icon on your Google `/exec` URL, host the supplied `assets/plix-logo.png` at a publicly reachable HTTPS image URL ending in `.png`, set `faviconUrl` to that URL, and redeploy. Do not use a private Drive sharing page or the private Sites preview asset URL as if it were a public image URL. Leaving the setting blank keeps Google's default top-level icon; the actual dashboard still displays your supplied logo.

The static/hosted preview's favicon already uses the supplied image directly and needs no extra setup. Live Apps Script favicon behavior has not been tested in your Google account. Official API reference: https://developers.google.com/apps-script/reference/html/html-output#setFaviconUrl(String).

## September scope and separate people roles — updated version

The source task section starts at **row 2283: 1 September 2026**. The backend reads task bodies and tracking metadata only from that section downward, then excludes any rows dated before `2026-09-01`. It does not read January–August task bodies and does not delete them. Headers are read for schema validation. Setup creates the named range `GRAPHICS_DASHBOARD_START` to keep the boundary aligned during normal row insertions. If your source layout changes or the September boundary moves, adjust that named range / `CONFIG.startRow` and verify the scope before use. Do not move newer tasks above this section.

The cutoff is fixed at **1 September 2026**, not a moving 60-day window. A year report for 2026 therefore covers only the in-scope September–December dates. New tasks dated in later years are included when their explicit dates identify that year. Date strings without a year use `CONFIG.sourceYear: 2026` for this 2026 source tab.

Graphic spoc (C) identifies the designer(s) actually doing the task. Solo, duo and larger groups contribute to each individual designer. POC (E) identifies who requested it. Brand SPOC (F) identifies who owns approval, changes and feedback. These are independent, possibly overlapping role lists; POC is never filled from Brand SPOC or counted as a designer unless that name also appears in Graphic spoc. Blank fields remain unspecified.

The UI now has three separate person filters, a People & roles directory, explicit POC and Brand SPOC task columns, and a live parsing preview in the assignment form. Designer charts include every designer found in scope, not a top-ten subset. Person-level brand counts describe tasks associated with that person, not tasks that person designed. Merely listing a Brand SPOC does not establish who actually approved a task; this version does not invent approval/feedback events.

Group parsing covers commas, slashes, ampersands, plus signs, semicolons, newlines, “and”, and separator-free sequences of known names, including `Aarti Khushi Rupesh`, `Neha -2 Khushi -1`, and `vishakha-1 vedantee-1`. Trailing allocation numbers are not treated as extra task records. Case variants merge; the explicit spelling alias Vishkha → Vishakha merges. Vedant, Vedantee and Vedanti remain separate pending confirmation. Sid, Siddhartha, Siddhartha M, Sidhartha and Sidharthha in brand roles remain separate pending confirmation. Placeholders such as `3` and `p0` are flagged instead of treated as people. Unknown names are retained and flagged; unclear separator-free groups need cleanup rather than guessed identity assignments.

Source dates support `01 Sep`, `03 Sept`, `22nd Sept`, `14th oct`, and explicit years / ISO dates. A blank date inherits the preceding valid scheduled date in the September section, and a bare day such as `30th` inherits the preceding month/year; this basis is displayed. Invalid dates are excluded with a visible warning count. Scope uses scheduled dates; completed-per-period output still requires captured completion timestamps. These are deliberately different measures.

### Applying this update to an already deployed app

1. Replace Code.gs and Index.html in the same Apps Script project. Preserve your configured admin emails and spreadsheet ID.
2. Confirm CONFIG.startRow is 2283 and CONFIG.startDate is 2026-09-01 for the current original sheet.
3. Run setupDashboard once. On the first change to this scope, the state baseline is rebuilt for in-scope tasks without fabricating creation/completion timestamps or treating the excluded older tasks as deleted. Existing tracking cells and historical activity are retained; the UI displays activity for in-scope tasks only (including their recorded removals).
4. Deploy → Manage deployments → Edit → New version → Deploy.
5. Refresh /exec and check People & roles and all three role filters. Test a duo and a three-person task, then confirm that January–August tasks do not appear in the register or workload.

## What is ready, and what is not live yet

The package contains the dashboard UI and server implementation, configured to the spreadsheet ID supplied by Vedant. The separately hosted interactive preview uses fictional tasks. It does not read or write your spreadsheet. Your original spreadsheet was only inspected during preparation; no columns, rows, permissions or script triggers were changed.

You must install, authorize and deploy this package in Google Apps Script to activate two-way sync. Offline tests and preview checks cannot establish that your Workspace permits Apps Script or that the live triggers will deliver reliably. Complete the acceptance test below before team use.

## Files

- `Code.gs`: sheet access, admin checks, writes, timestamps, triggers, audit and retry protection.
- `Index.html`: responsive dashboard, reports, task register, assignment form and activity viewer. Open locally for a fictional-data preview, or install as the Apps Script HTML file named `Index`.
- `appsscript.json`: V8 runtime, India timezone, OAuth scopes and deployment defaults.
- `tests/engine.test.cjs`: offline simulation tests. Optional: run `node tests/engine.test.cjs`.

## Installation — recommended standalone project

A separate Apps Script project avoids giving every spreadsheet editor permission to modify your dashboard code. Keep project edit access limited to the administrators who maintain the app.

1. Download and extract the ZIP. Make a backup of your Google spreadsheet before installation. A backup is for recovery; the configured app continues to target your original spreadsheet ID.
2. Sign into the Google account that owns or administers the tasklist. It must have edit access to the spreadsheet and permission to manage protections.
3. Visit https://script.google.com/ and choose **New project**. Name it `PLIX Graphics Manager Dashboard`.
4. Open the default `Code.gs`, delete its sample content and paste the supplied `Code.gs`.
5. At the top, replace the placeholder in `CONFIG.adminEmails` with your exact Google login email. Add each manager's real email to the array. Include the account performing installation. Example:

   ```javascript
   adminEmails: ['vedant@your-company-domain.com', 'manager@your-company-domain.com'],
   ```

   Those addresses are examples, not known PLIX email addresses. Do not leave the placeholder. The source spreadsheet ID and exact source tab name are already configured. If testing on a copy first, replace `spreadsheetId` with that copy's ID before running setup.
6. Click **+ beside Files → HTML**, enter `Index` (Apps Script adds `.html`), and paste the full supplied `Index.html`.
7. In **Project Settings**, enable **Show appsscript.json manifest file in editor**. Return to the editor, open `appsscript.json`, and replace it with the supplied JSON. Set timezone to Asia/Kolkata if needed. Save all files.
8. Select **setupDashboard** from the function dropdown and click **Run**. Review and grant Google's requested permissions. Only authorize the project you created from this package. If your organization blocks authorization, ask its Workspace administrator to enable the required access; the dashboard cannot bypass that restriction.
9. Wait for execution to finish successfully. This step adds six metadata columns after the current used columns in the main tab, assigns stable IDs to in-scope tasks, creates three hidden helper tabs, applies protections and installs three triggers. It preserves columns A:M and existing task values.
10. Open **Triggers** (clock icon) and confirm these handlers exist once each:
    - `captureSheetEdit_` — From spreadsheet / On edit.
    - `captureSheetChange_` — From spreadsheet / On change.
    - `reconcileChanges_` — Time-driven / Every minute.
11. Google documents a view-access requirement for standalone-script trigger participants. Give sheet editors **Viewer** access to this standalone Apps Script project if needed for their edits to trigger; keep script edit access limited to maintainers. Confirm actual behavior with a designer account in the acceptance test. The minute-level reconciliation provides a fallback for changes not captured by edit events.
12. Managers using the dashboard need edit access to the source spreadsheet, and their emails must also appear in `CONFIG.adminEmails`. Add them as editors to the protected dashboard metadata/helper ranges if setup did not do so. Re-running setup after changing the allowlist updates the configured protections and repairs the installer's triggers; it does not erase existing activity.
13. Click **Deploy → New deployment → Select type → Web app**.
14. Set **Execute as: User accessing the web app**. Do not choose “Me” for this implementation: it relies on the signed-in user's identity and permissions.
15. Set **Who has access** to your organization/domain when available. If your account offers only other options, choose a setting requiring a signed-in Google account. Do not choose anonymous access. The server allowlist remains required. The supplied manifest defaults to `DOMAIN`; adjust through deployment settings if your Google account is not a Workspace domain account.
16. Click **Deploy**, complete any authorization, and copy the returned **Web app URL** ending in `/exec`. Open that URL in a new browser tab using an allowlisted manager account. Each manager may have to authorize the app individually.
17. Verify that the dashboard shows your real task rows and the “Synced” indicator. If it still shows “INTERACTIVE PREVIEW”, you opened the HTML file or hosted preview rather than the deployed Google Apps Script URL.

### Alternative: spreadsheet-bound project

You can install through **Extensions → Apps Script** inside the source spreadsheet instead of a standalone project. The files, setup function and deployment settings are the same. Reloading the spreadsheet adds a Design Dashboard menu. However, spreadsheet editors can generally also edit its bound script. The email allowlist is therefore not a strong role boundary against someone who can change the code. Use the standalone approach when managers must control the dashboard implementation.

## How synchronization actually works

| Direction | Mechanism | Expected behavior |
| --- | --- | --- |
| Dashboard → sheet | `google.script.run` invokes `saveTask` | Writes during Save; success is shown after the server completes |
| Manual sheet edit → metadata / history | Installable on-edit trigger | Usually shortly after edit; trigger scheduling can delay it |
| Row insert/remove → history | Installable on-change trigger | Reconciles stable IDs and records removals |
| Missed / API / script edits → metadata | One-minute reconciliation | Records the observed state when it runs; scheduling may be delayed |
| Sheet → open dashboard | Polling every 10 seconds | Refreshes while the tab is visible and no edit modal is open |

This is **near-real-time synchronization**, not a guaranteed instant push channel. Google quotas, authorization failures, network issues and trigger scheduling can cause longer delays. If you need guaranteed sub-second push behavior and atomic concurrent edits, use an application database/backend as the primary system and integrate Sheets separately.

Polling pauses while a task form is open so the form does not silently change. Clicking Refresh re-reads the current sheet. Returning to the visible tab refreshes automatically. A failure leaves the last data on screen with a stale-data warning. The UI never automatically retries a write.

## Source column mapping

The implementation verifies C, H and M headers before installation. Do not reorder the source columns without updating the code.

| Column | Existing field | Dashboard use |
| --- | --- | --- |
| A | Week / grouping | Preserved |
| B | Day or scheduled date | Displayed as scheduling context, never treated as completion time |
| C | Graphic spoc | Assigned designer(s) |
| D | Function | Brand / Performance / etc. |
| E | Requesting POC | Requested by |
| F | Brand SPOC | Brand contact |
| G | Priority | Assignment priority |
| H | Task | Task title; one sheet row is one task record |
| I | Details | Brief / notes |
| J | Content file link | Required by dashboard before In progress / Review / Done |
| K | Referencing link | Reference |
| L | Delivery links | Required by dashboard before Done |
| M | Status (till 6:30 PM) | Original status plus normalized dashboard status |

The existing sheet can contain rich file chips. The dashboard displays their readable text; editing and saving those link fields writes plain text or URLs. It does not preserve a rich chip object in an edited link cell. Unchanged source columns outside the explicitly saved fields are not rewritten. The UI accepts document references as well as URLs because the original sheet contains both; it does not verify Google Drive delivery contents.

New metadata headers:

- Dashboard Task ID
- Dashboard Created At
- Dashboard Updated At
- Dashboard Completed At
- Dashboard Due Date
- Dashboard Effort Hours

Helper tabs:

- `_Graphics_Activity`: observed timestamp, actor, source, action, task ID/title, field changes and request ID.
- `_Graphics_State`: comparison snapshot for each stable task ID.
- `_Graphics_Requests`: save request IDs and Pending/Done outcomes to prevent replay of a submitted request.

Metadata/helper ranges are protected for configured managers. Hiding a tab is not confidentiality protection. Spreadsheet owners retain control, and spreadsheet sharing remains the underlying data-access boundary. The audit is operational history, not tamper-proof compliance storage.

## Reporting rules and honest limits

1. Day/week/month/year reports use captured **completion timestamps in India Standard Time**. A week is Monday–Sunday. Months and years are calendar periods.
2. Installation does not invent timestamps for existing tasks. Existing Done rows remain “Unknown” and are excluded from period counts until a future observed completion transition. This means the first deployment cannot provide reliable historical completed-per-day results from the current sheet alone. The full register still shows existing Done rows.
3. Created and updated timestamps are observed from installation onward, not original historical events. An edit trigger or reconciliation timestamp can differ from when a human actually edited a cell.
4. Exact Done / Completed / Complete are considered complete. WIP/revision → In progress; approval/review/upload → Review; blocked/hold/waiting → Blocked. Partial completion such as “7 Done. 5 left” and unknown wording → Needs review. Review and Needs review remain open workload.
5. Done → open clears the current completion timestamp. Re-completion captures a new timestamp, while old transition events remain in activity. Reports show the current completed state, not all completion/rework events in history.
6. One row is one task, even if its brief asks for six creatives. The app does not interpret deliverable quantities from free text. Add structured deliverable quantity/type fields if you want asset-level productivity reporting.
7. Shared tasks contribute once to each listed designer; the headline team completion total counts unique task rows. Member totals can therefore exceed the team total. Shared estimated remaining effort is split equally, an estimate rather than actual timesheet data.
8. Names separated by comma, slash, ampersand, plus sign, semicolon, new line or “and” are split; contiguous known names are also split. Trailing allocation numbers such as “Aarti - 3” are stripped for owner identity; those numbers are not interpreted as output quantities. Case differences merge, and Vishkha maps to Vishakha. Ambiguous aliases, including Vedanti vs Vedantee, remain separate. Standardize the source names.
9. Current workload includes only open rows within the September-onward scope, across all report periods. A past scheduled day is not a due date. Overdue requires an explicit Dashboard Due Date.
10. Effort hours mean **estimated remaining effort**, not actual hours worked or a capacity commitment. Missing estimates are visible. Completed tasks are excluded from remaining-work totals. Keep estimates updated when work progresses.
11. Task counts alone cannot fairly rank performance. Brief complexity, asset count, quality, revisions, leave, dependencies and approval delays differ. This version deliberately does not create a performance score.
12. Google does not always provide an editor email. Logs show “Unavailable” instead of inventing an actor. If several people edit quickly, reconciliation may consolidate intermediate changes into the latest observed state; actor attribution is best effort.
13. Direct sheet edits do not enforce the dashboard's content/delivery rules. The dashboard flags missing delivery references and unclear statuses for managers to resolve.
14. The UI shows the latest 250 activity events, but the helper tab retains all events. There is no automatic deletion. Archive older events periodically if volume grows; do not delete Pending request records during uncertain writes.
15. Script locks serialize script actions; they cannot stop a person typing in Sheets simultaneously. A version check rejects edits that were already stale before the dashboard writes, but this is not an atomic transaction against human edits. Avoid simultaneous editing of the same task. Script/API changes do not generally fire edit triggers, so the minute reconciliation is necessary.
16. Sort entire rows, including metadata. Sorting C:M alone can attach the wrong task ID to a task. Preserve helper tabs and metadata headers; deleting metadata can break identity/history.
17. All browser-supplied text is HTML-escaped; sheet writes use literal text to avoid formula execution. CSV export escapes formula-like values. No provider tokens or API keys are embedded in the client.

## Acceptance test — perform after deployment

Use an explicitly named test task and remove or cancel it afterwards as appropriate. Complete these using the Google Apps Script `/exec` URL, not the fictional preview.

1. In the dashboard, assign `DASHBOARD SYNC TEST` to a real designer. Set status To do, priority Normal, due date tomorrow, effort 1 hour. Save. Confirm exactly one new task row appears in the source sheet with a stable Task ID and Created At timestamp.
2. Edit that row's priority directly in Sheets. Wait for the next trigger and dashboard refresh (normally seconds; allow the reconciliation fallback). Confirm the task reflects the new priority and an activity event appears.
3. In the dashboard, change status to In progress without content. Confirm it refuses. Add a valid content reference; save. Confirm the sheet shows In progress.
4. Set Done without delivery. Confirm it refuses. Add delivery and save. Confirm the sheet shows Done, Completed At is captured, open workload decreases and today's completion count increases.
5. Change Done back to WIP directly in Sheets. Confirm the dashboard shows In progress, the current Completed At clears and the activity preserves the old completion event.
6. Open a dashboard edit form. In Sheets, change the same task's title. Return to the still-open form and save a different change. Confirm the app rejects the stale form. Close, Refresh, then reopen it.
7. Open two manager browser tabs. Save a change in one, then confirm the other reflects it on its next refresh. Do not edit the same task simultaneously for this test.
8. Try a signed-in non-allowlisted account. Confirm access is denied. Confirm a designer can continue editing their normal source-sheet fields but cannot edit protected metadata/helper ranges unless explicitly allowed.
9. Confirm Day/Week/Month/Year, designer filters, search, status filter, activity details and CSV export operate on the real dataset.
10. Inspect Apps Script Executions for errors and test a direct edit from a designer account. Do not assume installer-account success proves other users' trigger/authorization behavior.

If these checks fail, do not treat the installation as a working live deployment. Preserve the failing error message and inspect Executions before retrying writes.

## Updating or removing the installation

For a code update, edit the same Apps Script project, save, then Deploy → Manage deployments → Edit → New version → Deploy. Keep the existing source spreadsheet ID and helper tabs. Re-running setup is safe for repairing the current installer's triggers and protections; do not have multiple maintainers separately install duplicate triggers in the same project.

If removing the app, first delete its three triggers in the installer account's Apps Script project. Retain or back up the helper tabs and metadata if history matters. This package does not provide a destructive cleanup function.

## Troubleshooting

- Access denied: verify the active Google account, exact lowercase-insensitive allowlist email and Execute as User accessing the web app. Reload `/exec` after deploying a new version.
- Run setupDashboard first: installation did not complete, you changed the spreadsheet ID, or metadata headers were deleted.
- Cannot edit protected cell: verify the manager has spreadsheet edit permission and is added to metadata/helper protections. Run setup as the same original installing administrator.
- Sheet changes not appearing: inspect trigger executions, confirm triggers target the correct spreadsheet, verify standalone project viewer access for participants, and wait for reconciliation. Click Refresh. No trigger can run if the installer account loses access or authorization.
- Partial source edits after a failed save: refresh and inspect the actual row. Sheets does not offer atomic multi-cell writes with manual editors. Never create a replacement task until you know whether the original was written.
- Previous save uncertain / Pending: refresh the register and inspect the row and request record. Do not manually replay the request or delete the record without resolving the outcome.
- Historical counts are zero: expected if old Done rows have no captured completion timestamps. Scheduled dates cannot establish historical completion.
- Blank or broken app after update: check Index is named exactly `Index`, script syntax, scopes, authorization and whether you deployed a new version.
- Large-volume slowdown or quota failures: reduce polling frequency in Index.html, reduce trigger frequency, or move to a backend/database. The app scans the September-onward source section; it is intended for this team sheet, not unlimited scale.

## Validation performed before delivery

- JavaScript syntax checks for backend and UI.
- Offline simulated tests for baseline IDs/unknown dates, trigger installation, direct-edit completion, writeback, stale-form rejection, reopening, validation, retries/new task deduplication, partial status handling, copied-ID repair, deletion history, repeated setup and access denial.
- Browser preview: assignment form, completion validation, save/result counts, task search and timestamp rendering; updated scope, all three person filters, role directory and multi-person parsing. Logo rendering, embedded favicon source, designer-specific pie updates, slice/legend selection and matching task-register filtering were also checked.
- Added offline regressions for September cutoff, ordinal/month date formats, inferred dates, group parsing, distinct roles, aliases, placeholders and untouched old rows.
- Not verified: actual Google Apps Script deployment, organizational consent, production triggers, live Google Sheets reads/writes, permissions under your manager/designer accounts. Those require the deployment and acceptance tests above.

## Official implementation references

- https://developers.google.com/apps-script/guides/web
- https://developers.google.com/apps-script/guides/triggers/installable
- https://developers.google.com/apps-script/guides/html/communication
- https://developers.google.com/apps-script/guides/services/quotas
