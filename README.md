# plass-app-manager

## PLASS App Development Standard — startup page

Every existing and future PLASS app must open on Home / Welcome on every fresh launch or reload, not on a category or remembered previous page. Welcome must contain a short app-specific introduction and Navigation instructions. Keep it light, mobile-first and consistent with PLASS Journal. No forced tutorial or popup. Include Home / Welcome in the collapsible menu. Update notes may be added later. PLASS App Manager is the sole exception: open directly to the application directory.

Before adding an app, verify the startup page, category navigation, Get the App, Share This App, PLASS App Manager, and About Me (Michelle Abaya and official YouTube channel). Register the app in apps.json.

## Dedicated navigation pages (mandatory)

About Me, Share This App and PLASS App Manager must each be a dedicated in-flow page replacing the main content, never a modal, dialog, floating panel or overlay. Close the navigation menu on selection. Keep the header and menu accessible, hide other page content, and provide navigation back. About Me contains ownership and YouTube; Share This App contains its own QR, URL and copy button; PLASS App Manager contains the central directory QR, URL and copy button. Verify on mobile and desktop before release. Apply to all existing and future apps, including the manager itself.

## PLASS Piano — mandatory lesson quality standard

- Songs and Children must contain complete, musically coherent, playable single-hand melodies, not opening-line excerpts or arbitrary eight-beat samples. A naturally short complete nursery rhyme is acceptable; do not pad it. For strophic songs, include at least one complete verse and any applicable chorus; original songs should have developed musical phrases and meaningful lyrics.
- Use public-domain music or original compositions. Verify traditional melodies and rhythms against reliable public-domain scores; label simplified arrangements accurately.
- Include synchronized syllable-level lyrics for Songs and Children. Keep notes, beats and lyrics aligned, use existing lyricsStatus Y only when lyrics are present and checked, and do not add duplicate tracking fields.
- Warm-ups may remain short and do not require lyrics. Preserve the existing three categories: Warm-ups, Children, Songs.
- Check for duplicate titles and melodies across categories before adding lessons. No filler or artificial lengthening. Quality takes priority over daily quantity.
- Before release, validate note syntax, positive beat durations, matching array lengths, lyric alignment, musical accuracy, and actual playback/highlighting on mobile. A successful GitHub commit alone does not establish musical or playback quality.
- The 27 targeted lesson extensions (14 Songs, 13 Children) were committed on 2026-12-12; final musical and live playback review remains pending. The temporary hourly upgrade task is not required for ongoing daily additions.
