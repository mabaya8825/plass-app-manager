# IMPORTANT — USE GOOGLE SHEETS TO ADD APPS

The Google spreadsheet is the only authoritative PLASS App Manager catalog.

[PLASS Application Registry — Apps tab](https://docs.google.com/spreadsheets/d/14Mt0S4wxu7pnN_4s78GysqjSCVD_a5n6Smuvf5Xf8Qk/edit#gid=0)

## Adding, editing or removing applications

1. Edit the Apps tab in the existing spreadsheet.
2. Use columns A–G: App ID, App Name, Description, Icon, App URL, Default Page, Category.
3. Use a unique app ID and the correct GitHub Pages URL. Preserve the category dropdown. Use the standard green background and white symbol for custom icons; update icon rendering separately if necessary.
4. Verify the spreadsheet row and refresh PLASS App Manager.
5. To remove an app, delete its spreadsheet row.

**Do not add apps to apps.json or recreate a hardcoded fallback catalog in index.html.** The old apps.json is obsolete and must not be used. The current app reads the Google Sheet directly. If the sheet is unavailable, fix the connection rather than restoring a second catalog.
