THE LITTLE GREEN BOOK — EPB TRACKER | VERSION 2.0
UPDATE YOUR EXISTING GITHUB PAGES APP (NOT A NEW REPOSITORY)

IMPORTANT: This is an update package, not a standalone website. Keep your
existing style.css, icon-192.png and icon-512.png in the repository.
The five files supplied replace the existing files with the same names.

1. Before updating, open the current app on each device that has records.
   Go to Settings > Backup & transfer > Download JSON backup. Keep that
   private backup somewhere approved and secure. If an existing draft is
   important, export it as well. Do not upload any backup or records to GitHub.
2. Download and extract Little_Green_Book_v2_Update.zip on your computer.
3. Sign into GitHub and open your existing Little Green Book repository.
   Expected repository (if you used our original suggested name):
   https://github.com/postmaster03261992-cmyk/Little-Green-Book-EPB-Tracker
   If you chose a different name, open that repository instead.
4. Open the Code tab. Use Add file > Upload files. Drag the five extracted
   files into the same directory where the existing index.html lives
   (normally the root of main). Do not upload the ZIP or a new subfolder.
   Replace: index.html, app.js, manifest.webmanifest, sw.js, README.txt.
   Leave style.css and both icon PNG files in place. Commit changes to the
   existing publishing branch (normally main). Use a message such as
   "v2.0 - Live EPB and open coaching tools".
5. Open Actions to check the Pages deployment succeeded. The existing site
   address, QR code and installation can remain unchanged. Settings > Pages
   shows the actual publishing URL. The expected site URL is:
   https://postmaster03261992-cmyk.github.io/Little-Green-Book-EPB-Tracker/
   The repository name and actual deployment were not independently verified.
6. Open the app online. Reload, then close and reopen the browser or home
   screen app and reload again if it still shows the old interface. The new
   version shows v2.0 in the header and a Live EPB navigation tab. The service
   worker uses a new cache version. Do not clear site data to force an update.
7. Verify that your records are still present. The existing storage key is
   retained. If your records are missing, use Settings > Restore / import
   backup and select the JSON backup from step 1. Restore replaces current
   records and draft; back up any new entries before restoring. Different
   browser profiles, devices or site origins have separate local storage.
8. Check Settings > About & offline status, then try opening the app in
   airplane mode after the online cache is ready. Test with a fictional
   accomplishment and remove it when finished.

WHAT'S NEW
- No Supervisor Mode or privilege toggle. All users can access the impact
  analyzer, performance dashboard, awards inputs, live draft and coaching.
- Each save or edit refreshes unlocked EPB sections automatically. Deleting
  a record refreshes unlocked sections as well. Eligible records require a
  result or impact and must fit the character limits; an action-only entry
  is still saved, with a rough statement and coaching in My records.
- Live EPB shows four Major Performance Areas, working character limits,
  optional duty description, source records, alternative suggestions and
  standout evidence for reviewer discussion. The HLR assessment is not
  generated automatically; only authorized input belongs there.
- Edit any MPA section to lock it automatically. Lock manually if desired.
  Unlocking asks for confirmation and regenerates the section. A locked
  section preserves the text even if its original source changes or is
  deleted. Review accuracy before sharing. An alternative can replace an
  entire block with confirmation, locking the new text.
- Choose sources to exclude entries from drafting without deleting them.
  New records are considered by default. Set the EPB reporting period;
  awards and impact filters are independent. Changing the EPB period
  resets the current draft; confirmation is required if manual text is
  present. Export or back up the old draft before changing periods. All
  accomplishment records remain searchable in My records.
- Existing v1 nonempty draft blocks are locked on migration to preserve
  prior edits. Old source IDs are conservatively reserved until all legacy
  locks are released, as v1 did not preserve source-to-section mappings.
- Copy, download and print the personal rough draft. Export JSON backups
  and accomplishment inputs. Keep backups private; they are unencrypted.

OFFLINE AND LIMITATIONS
This is an independent, unofficial coaching aid, not an official evaluation
or a requirement for Airmen to draft their own official reports. No accounts,
analytics, cloud AI, record transmission or myEval submission. Normal hosting
requests may be logged. Never enter classified information, CUI, PII, patient
information or sensitive operational information. Use only approved devices
and methods. Data is local and may be lost if site data is removed.

The draft engine uses the existing local category/keyword and evidence-score
heuristics, not generative AI. It compares combinations of records and joins
supplied facts; it cannot verify claims or reliably rewrite complex prose.
It does not invent impacts, issue ratings or predict promotion. Review facts,
wording, acronyms, official rules and limits. Existing working limits retained:
350 characters per MPA, 450 duty description, 250 HLR; verify current official
form requirements yourself. No official PDF or multi-year draft archive is
included; use exports/backups for prior drafts.

TESTING
JavaScript syntax and simulated local-storage tests passed for auto-drafting,
locks, reload persistence, source exclusions, date filters, rendered views,
and v1 migration. Browser navigation was blocked in the test environment;
real-device appearance, service worker activation and GitHub deployment
must be verified after upload. Original stylesheet and icons are not included
because this is an in-place update, preserving the existing assets.
