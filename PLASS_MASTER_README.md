# PLASS Master App Development Standard
Owner: Michelle Abaya. Applies to all existing and future PLASS apps and recurring development tasks.

## Read before creating or modifying an app
Use PLASS Journal as the design reference: light, clean, mobile-first, collapsible menu, one row per navigation label, single-column face cards on content pages, details only after selection. No content cards inside the menu. Support portrait and landscape where appropriate.

## Mandatory navigation
- Home
- App-specific categories (individual menu rows)
- Get the App: working PWA installation, manifest and icons; explain browser-specific installation when necessary.
- Share This App: dedicated page with the app's own QR code, verified URL and copy-link control.
- PLASS App Manager: dedicated page with ecosystem introduction, central directory QR code, verified URL, open-directory link and copy-link control.
- About Me: Michelle Abaya ownership, PLASS branding and verified official YouTube channel.

## Architecture and content
Prefer Google Drive for growing content libraries and GitHub for code and deployment. Separate content from UI. Preserve existing content, avoid duplicates and filler, verify accuracy and licensing. Never expose credentials. Avoid mandatory registration unless essential; support offline use where practical.

## Release checklist
- [ ] Read this canonical README.
- [ ] Match PLASS Journal design and mandatory navigation.
- [ ] Verify PWA installation, both QR codes, links and copy controls.
- [ ] Verify ownership and YouTube information.
- [ ] Test mobile and desktop layouts and applicable landscape views.
- [ ] Register new app in central PLASS App Manager.
- [ ] Verify live deployment and existing functionality.
- [ ] Apply these standards to recurring updates; do not claim completion until verified.

Maintain this file as the authoritative standard. Existing apps should be brought into compliance without removing their unique features.
