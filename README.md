# plass-app-manager

## PLASS App Development Standard — startup page

Every existing and future PLASS app must open on Home / Welcome on every fresh launch or reload, not on a category or remembered previous page. Welcome must contain a short app-specific introduction and Navigation instructions. Keep it light, mobile-first and consistent with PLASS Journal. No forced tutorial or popup. Include Home / Welcome in the collapsible menu. Update notes may be added later. PLASS App Manager is the sole exception: open directly to the application directory.

Before adding an app, verify the startup page, category navigation, Get the App, Share This App, PLASS App Manager, and About Me (Michelle Abaya and official YouTube channel). Register the app in apps.json.

## Dedicated navigation pages (mandatory)

About Me, Share This App and PLASS App Manager must each be a dedicated in-flow page replacing the main content, never a modal, dialog, floating panel or overlay. Close the navigation menu on selection. Keep the header and menu accessible, hide other page content, and provide navigation back. About Me contains ownership and YouTube; Share This App contains its own QR, URL and copy button; PLASS App Manager contains the central directory QR, URL and copy button. Verify on mobile and desktop before release. Apply to all existing and future apps, including the manager itself.

## PLASS Piano — mandatory lesson quality standard

- Songs and Children must contain complete, musically coherent, playable single-hand melodies, not opening-line excerpts or arbitrary eight-beat samples. A naturally short complete nursery rhyme is acceptable; do not pad it. For strophic songs, include at least one complete verse and any applicable chorus; use authentic documented versions without invented verses.
- Use only authentic, documented public-domain compositions and traditional songs. No AI-generated or newly invented compositions, melodies or lyrics. Verify copyright status of the composition, lyrics and source arrangement, and verify melodies and rhythms against reliable public-domain scores. Record source references and label faithful simplified arrangements accurately. Replace existing invented songs with distinct verified public-domain works; do not count replacements as new additions. Warm-ups should use established scales, arpeggios and documented public-domain exercises.
- Include synchronized syllable-level lyrics for vocal Songs and Children; instrumental compositions require no lyrics. Keep notes, beats and lyrics aligned, use existing lyricsStatus Y only when lyrics are present and checked, and do not add duplicate tracking fields.
- Warm-ups may remain short and do not require lyrics. Preserve the existing three categories: Warm-ups, Children, Songs.
- Check for duplicate titles and melodies across categories before adding lessons. No filler or artificial lengthening. Quality takes priority over daily quantity.
- Before release, validate note syntax, positive beat durations, matching array lengths, lyric alignment, musical accuracy, and actual playback/highlighting on mobile. A successful GitHub commit alone does not establish musical or playback quality.
- The 27 targeted lesson extensions (14 Songs, 13 Children) were committed on 2026-12-12; invented children's songs must now be replaced, and final musical and live playback review remains pending. The temporary hourly upgrade task is not required for ongoing daily additions.

### Daily piano repertoire additions

Add exactly one high-quality public-domain Song and one high-quality public-domain Children lesson per daily run. Search multiple historical collections and alternate candidates until both are verified; do not routinely skip categories or add filler. Songs may include authentic instrumental classical compositions by Chopin, Beethoven, Bach, Mozart, Brahms and other public-domain composers. Instrumental works do not require lyrics; never invent them. If a genuine technical or access blocker prevents publication, report it explicitly. Append genuinely new repertoire to the existing catalog; do not overwrite existing lessons except for explicitly authorized corrections or replacements. Compare normalized melodies (interval sequences and rhythm, including transposed versions), alternate titles, shared traditional tunes and existing arrangements across all categories. Reject substantially identical tunes and superficial variations. Choose distinctive, musically valuable pieces that broaden the repertoire. Verify the full playable melody, source, copyright status, rhythm, and lyric alignment before publication; do not invent music or lyrics. Replacements of invented pieces are separate from daily additions.

### Latest piano category standard (supersedes previous category and daily targets)
Use four categories: Warm-ups, Children, Songs, Classical Instrumental. Add exactly one distinct verified public-domain lesson daily in each of Children, Songs and Classical Instrumental (three total); Warm-ups as needed. Songs and Children are vocal repertoire with verified aligned lyrics; Classical Instrumental is documented authentic instrumental repertoire, lyricsStatus N/A. Migrate existing authentic instrumental lessons without duplication; retain vocal classical works in their vocal category. Verify source scores and compare melody intervals and rhythms across all categories. Search alternate candidates until targets are met; report genuine technical blockers. No filler, invented music or arbitrary padding. Replacements of invented pieces do not count as additions.

### Initial piano library minimum
Establish at least 20 authentic, distinct, verified lessons in each of Children, Songs and Classical Instrumental (60 total excluding Warm-ups). Each must contain at least 17 actual playable notes, preferably a complete melody or coherent documented classical section. Audit existing lessons and replace invented or inadequate pieces; no artificial padding, duplicate melodies or filler. Prioritize filling the initial minimum immediately; daily additions of one per category continue thereafter.

## PLASS Math — owner-curated video journal

PLASS Math is Michelle Abaya’s personal mathematics video journal, not an AI-generated problem bank. Its source is the Google Drive PLASS Math folder; use real topic folders, a single-column video feed, and the PLASS Journal navigation style. Do not generate math questions or schedule daily content additions. Preserve original videos and their folder organization.

## Mandatory rolling archive — posts and comments

All existing and future PLASS apps that store posts or comments in Google Sheets must use a rolling archive per record table. At 9,001 data records (excluding headers), move the oldest 3,000 records to a separate archive spreadsheet, leaving 6,001 active records; repeat every additional 3,000 records. Apply independently to posts, comments and case/discussion comments; never reset stable IDs. Preserve original timestamps, status, parent IDs, author and reaction metadata. An archived post remains readable and commentable, and archived comments remain readable and replyable; present one unified, deduplicated feed. Keep archive spreadsheets private and accessible through the authorized backend only. Copy and verify before removing active rows; use locking, idempotent retries, and archive indexing. Do not confuse rollover with disaster-recovery backup, and never delete unverified records. Maintenance must handle both app/API submissions and external scheduled spreadsheet additions. Test the 9,000/9,001/12,001 boundary, failure recovery, and archived interactions before production rollout. Apps without posts or comments need no archive implementation.
