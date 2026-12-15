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

## Release checklist
- [ ] Read this canonical README.
- [ ] Match PLASS Journal content design and PLASS Stock Market navigation drawer.
- [ ] Verify PWA installation, both QR codes, links and copy controls.
- [ ] Verify ownership and YouTube information.
- [ ] Test mobile and desktop layouts and applicable landscape views.
- [ ] Register new app in central PLASS App Manager.
- [ ] Verify live deployment and existing functionality.
- [ ] Apply these standards to recurring updates; do not claim completion until verified.

Maintain this file as the authoritative standard. Existing apps should be brought into compliance without removing their unique features.


## Universal Connections page
Every PLASS app must provide a Connections navigation entry opening a dedicated in-app page, never a popup or modal. Preserve the regular header and navigation menu. Show applicable service checks, error details, a Reconnect button, and last checked time in Pacific Time. Retry failed checks without deleting offline data. Selecting another navigation entry leaves the Connections page. Only report services actually tested.
