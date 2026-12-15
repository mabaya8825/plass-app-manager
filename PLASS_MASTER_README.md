# PLASS Master App Development Standard
Owner: Michelle Abaya. Applies to all existing and future PLASS apps and recurring development tasks.

## Read before creating or modifying an app
Use PLASS Journal as the content-page design reference and PLASS Stock Market as the mandatory navigation drawer reference: light, clean, mobile-first, collapsible menu, one row per navigation label, single-column face cards on content pages, details only after selection. No content cards inside the menu. Support portrait and landscape where appropriate.

## Mandatory navigation — exactly four universal templates
- Welcome (first; app-specific primary entry button).
- App-specific functional pages (individual menu rows).
- Share This App: one dedicated page combining the current app QR code, verified URL, copy/open link, and PWA installation button or browser-specific instructions.
- PLASS Apps: one dedicated page combining the central PLASS App Manager QR code, verified URL, copy/open link, and installation flow (open manager to install it).
- About Me: one dedicated page identifying Michelle Abaya as owner and creator, showing the verified official YouTube channel URL and Go to Channel link.
No separate Get the App, Install App, QR, or PLASS App Manager navigation entries; no floating panels. Reuse common page components where practical. Preserve app-specific features and the manager launch exception.

## Universal navigation drawer — PLASS Stock Market reference
- Full-height left overlay above the app header; dimmed, clickable backdrop; independently scrollable.
- Width min(320px, 90vw), 18px padding, light eucalyptus #f7faf7 background.
- Bold Menu heading, 24px; compact white navigation rows, 40px minimum height (44px preferred), 8px radius, 5px vertical spacing, left-aligned eucalyptus #335749 text.
- Only the current row has a thin #789588 outline and bold text; no solid dark active fill, unnecessary separators or outlined inactive rows.
- Preserve existing navigation handlers, categories, collection drill-down and app-specific features. Close on selection where appropriate, backdrop click or Escape.
- Hamburger must be three clearly visible white lines on dark eucalyptus #426b59, with a 44px touch target. Verify on mobile and desktop, including installed PWAs.
- This section supersedes earlier conflicting menu styling rules.

## Universal page action styling
Style Open App, Copy Link, Install App, Install PLASS App Manager and Go to YouTube Channel as consistent mobile-friendly buttons with matching borders, padding, typography and minimum 44px touch targets. Keep raw URLs as clickable text links; never place a bare underlined action beside a button. Allow wrapping on narrow screens.

## Welcome page primary action
Every app must open to Home / Welcome on each fresh launch or reload. Place exactly one prominent full-width, mobile-friendly primary action button at the bottom of the Welcome page, modeled on PLASS AI Break Room's Enter Break Room button. Use an app-specific label and route directly to an existing primary content tab, using its normal navigation handler. Keep the menu and all other features intact. PLASS App Manager (the app list/directory) is exempt and must continue opening directly to its app list. Verify the button and fresh-launch behavior before declaring deployment complete.

## Architecture and content
Prefer Google Drive for growing content libraries and GitHub for code and deployment. Separate content from UI. Preserve existing content, avoid duplicates and filler, verify accuracy and licensing. Never expose credentials. Avoid mandatory registration unless essential; support offline use where practical.

## Master application registry — native Google Sheets
- The single authoritative application directory is [PLASS Application Registry](https://docs.google.com/spreadsheets/d/14Mt0S4wxu7pnN_4s78GysqjSCVD_a5n6Smuvf5Xf8Qk/edit), tab `Apps`, in the Google Drive folder PLASS App Manager (folder ID: 1wNcR7iY_LXWoy3vKmRgW2e-RY6-yEu6V).
- Register every new PLASS app and edit existing app metadata directly in this native Google Sheet. Do not create or maintain an Excel/XLSX duplicate registry. The old Excel registry was moved to Trash.
- Preserve columns A:G: App ID, App Name, Description, Icon, App URL, Default Page, Category. Use unique App IDs and verified URLs. Category options: Uncategorized, Education & Learning, Games, Community / Social, Simulations. Blank categories default to Uncategorized.
- GitHub is for source code and deployment. The existing apps.json is a temporary live dependency and may remain as a generated offline fallback after synchronization; it must not become a separately maintained master registry. Until live synchronization is verified, preserve compatibility with the existing directory.
- The manager directory landing page must offer All Apps and By Categories; derive category counts and membership from the registry. Preserve existing app detail, QR, installation and navigation features.
- Prefer native Google Sheets over Excel for ongoing editable PLASS databases. Keep private message boards and moderation data separate from public directory data. Verify the exact native spreadsheet ID before recurring or manual updates.

## Google Drive folder organization — mandatory
- Never create, upload, import, copy, or leave loose files directly in My Drive root. The root must contain folders only.
- Before creating any file, identify and verify its destination folder and pass that folder ID explicitly. Reuse the existing app-specific folder; create an appropriately named folder first only if needed.
- Store standalone Google Apps Script projects in `PLASS GSCRIPTS`. Keep private analytics, moderation, credentials, and other restricted data in appropriate restricted folders under `PLASS Private`; do not broaden sharing permissions to organize files.
- Store native Google Sheets, documents, media, exports, backups and temporary persistent files in the appropriate app or purpose-specific folder (using subfolders where useful). Never use My Drive root as a fallback, even for recurring tasks.
- If an API creates an item at root by default, move it into the verified destination immediately and confirm the parent folder. If the move cannot be verified, report the issue rather than claiming completion. Preserve the original file ID and access settings when moving an existing item.
- Verify that no newly created loose file remains in My Drive root after each task.

## Release checklist
- [ ] Read this canonical README.
- [ ] Match PLASS Journal content design and PLASS Stock Market navigation drawer.
- [ ] Verify PWA installation, both QR codes, links and copy controls.
- [ ] Verify ownership and YouTube information.
- [ ] Test mobile and desktop layouts and applicable landscape views.
- [ ] Register new app directly in the native PLASS Application Registry Google Sheet; verify its category and live directory listing.
- [ ] Verify live deployment and existing functionality.
- [ ] Verify all new Google Drive files are in their intended folders; no loose files in My Drive root.
- [ ] Apply these standards to recurring updates; do not claim completion until verified.

Maintain this file as the authoritative standard. Existing apps should be brought into compliance without removing their unique features.


## Universal Connections page
Every PLASS app must provide a Connections navigation entry opening a dedicated in-app page, never a popup or modal. Preserve the regular header and navigation menu. Show applicable service checks, error details, a Reconnect button, and last checked time in Pacific Time. Retry failed checks without deleting offline data. Selecting another navigation entry leaves the Connections page. Only report services actually tested.

## Message Board standard
Provide an optional dedicated Message Board page for eligible public content apps. App Manager is excluded from the new-board audit (retain its existing board); Community / Social apps, Insights, Backend and Analytics are excluded. Use one native Google Sheet per board with Posts, Comments and Settings tabs matching the existing Poker board schema. Register each app slug in the shared backend server allowlist; never accept arbitrary spreadsheet IDs from clients. Seed new boards with three labeled sample posts and three labeled sample comments per post; no recurring sample generation. Load all posts by default, offer a date index listing only dates with posts and counts, and support posting and commenting without reactions. Use Pacific Time, 120-character titles, 300-character messages/comments, and the existing private moderation and archive rules (backup at 9,000 rows, limit 10,000). Verify the live feed and comment counts after deployment.

New board registry entries: `plass-chess-tutorial` and `plass-world-history` are registered in `plass-backend/open-wall/Code.js` under `MESSAGE_BOARD_IDS_`, the authoritative backend mapping. Include these apps in daily moderation.
