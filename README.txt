THE LITTLE GREEN BOOK — EPB TRACKER | VERSION 2.3
UPDATE YOUR EXISTING GITHUB PAGES APP (NOT A NEW REPOSITORY)

IMPORTANT: This is an update package, not a standalone website. Keep your
existing style.css, icon-192.png and icon-512.png in the repository.
The five files supplied replace the existing files with the same names.

1. Before updating, open the current app on each device that has records.
   Go to Settings > Backup & transfer > Download JSON backup. Keep that
   private backup somewhere approved and secure. If an existing draft is
   important, export it as well. Do not upload any backup or records to GitHub.
2. Download and extract Little_Green_Book_v2_3_Visible_AFSC_Update.zip on your computer.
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
   "v2.3 - AFSC picker on Home".
5. Open Actions to check the Pages deployment succeeded. The existing site
   address, QR code and installation can remain unchanged. Settings > Pages
   shows the actual publishing URL. The expected site URL is:
   https://postmaster03261992-cmyk.github.io/Little-Green-Book-EPB-Tracker/
   The repository name and actual deployment were not independently verified.
6. Open the app online. Reload, then close and reopen the browser or home
   screen app and reload again if it still shows the old interface. The new
   version shows v2.3 in the header and a Live EPB navigation tab. The service
   worker uses a new cache version. Do not clear site data to force an update.
7. Verify that your records are still present. The existing storage key is
   retained. If your records are missing, use Settings > Restore / import
   backup and select the JSON backup from step 1. Restore replaces current
   records and draft; back up any new entries before restoring. Different
   browser profiles, devices or site origins have separate local storage.
8. Check Settings > About & offline status, then try opening the app in
   airplane mode after the online cache is ready. Test with a fictional
   accomplishment and remove it when finished.

WHAT'S NEW IN V2.3
- The AFSC selector is now the first control on Home, before Quick entry.
- Tap the prominent Choose your AFSC button to open a dedicated search and
  selection screen. Once selected, the current specialty remains visible
  at the top with a compact Change control. Selection remains optional.
- Settings now displays career-field personalization before the full notice.
- All V2.2 features, the security acknowledgment and record storage remain.

RETAINED V2.2 AFSC UPDATE
- Choose an optional AFSC in Settings. Search by name, common terms (finance,
  supply, crew chief), or a skill-level code such as 2A574. Selecting a
  specialty personalizes the quick-entry examples and suggested metrics.
- 202 selectable U.S. Air Force base specialties and duty roles, including
  occupational special duty and reporting identifiers. Skill levels and
  shredouts are combined into base specialties. Status-only reporting
  identifiers and Space Force-only codes are not treated as job specialties.
  Enter a custom code or choose a broad career field if a code is missing.
- A selection is saved in existing local settings and backups; no account or
  additional entry step is required. Existing records and draft data stay
  intact. Specialty examples are fictional cues, never inserted as claims.
- Examples change when the entry category changes without erasing your typed
  description. Only describe non-sensitive, supportable achievements.

DIRECTORY SOURCE & LIMITATIONS
Public October 31, 2026 DAFECD-based secondary directory:
https://www.militarytoolkit.com/air-force-asvab
Cross-check sources: public October 31, 2025 DAFECD (Texas Military Department)
and 2026 Air Force duty identifier list:
https://tmd.texas.gov/Data/Sites/1/media/tmd-jobs/ang-dsg-vacancy/fy26/quarter-1/5763-dafecd--31-october-25-v2.5-final.pdf
https://www.af.mil/Portals/1/documents/2026SAF/Duty_Identifier_List.pdf
The current authenticated myFSS DAFECD was not directly available, so this
is a coaching snapshot, not a guaranteed complete or authoritative AFSC list.
Specialty titles are directory labels; all prompts are original generic
examples, not instructions for operations or claims about the user's work.

RETAINED V2.1 SECURITY UPDATE
- A mandatory security and acceptable-use acknowledgment appears before
  entry to the app, including for existing users after the update. It is
  stored locally in a separate key; clearing browser data prompts again.
- The full notice is available in Settings, with a reminder before entry.
- No records, draft storage, account requirements or hosting URL changed.
- The notice is not a security authorization or guarantee of legal immunity.
  Seek local security and legal review before wider distribution.

RETAINED V2.0 FEATURES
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
JavaScript syntax and simulated local-storage/UI tests passed for Home
placement, opening the dedicated AFSC picker, selecting and clearing a
preference, returning to Home, preserving quick entry and Settings order,
and the 202
profiles, name/code/alias search, skill-level and shredout normalization,
custom fallback, category-specific examples without erasing typed text,
settings persistence, old backup migration, existing records, the security
gate, and the updated service worker cache revision. Full browser and
offline testing was unavailable in the test environment.
The update retains the existing stylesheet and icons (not included).
Deploy to the existing repository and verify the selector, records,
security acknowledgment and offline access on a real device. No deployment
is performed by this ZIP; an online reload may be needed.
