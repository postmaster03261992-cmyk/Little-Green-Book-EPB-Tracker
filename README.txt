THE LITTLE GREEN BOOK — EPB TRACKER | v1.0
Standalone static website / progressive web app

CREATE A NEW GITHUB PAGES SITE
1. Sign into GitHub and create a NEW public repository named Little-Green-Book-EPB-Tracker. Do not change your old Airman-EPB-Tracker repository.
2. Extract the ZIP. Open the new repository, choose Add file > Upload files, and upload the eight files from the extracted folder directly into the repository root. Do not upload the ZIP itself or a containing folder. Commit to main.
3. In the new repository, go to Settings > Pages. Under Build and deployment choose Deploy from a branch, main, / (root), then Save.
4. GitHub will provide the actual HTTPS URL when deployed. For your existing username and this repository name, the expected URL is:
   https://postmaster03261992-cmyk.github.io/Little-Green-Book-EPB-Tracker/
   This URL is a prediction, not a verified live site.
5. Open the actual deployed URL online first. In Settings > About & offline status check that the offline cache is ready. Test in airplane mode before relying on it.

INSTALL ON DEVICES
- iPhone/iPad: open in Safari > Share > Add to Home Screen. If hidden, scroll the share menu or use Edit Actions. Choose Add.
- Android: open in Chrome > three-dot menu > Install app or Add to Home screen.
- Desktop: open in Chrome or Edge > installation icon in address bar, or browser menu > Apps / Install this site as an app. Exact labels vary.

HOW TO USE
Airman mode is default. Log an action with optional result and impact; add details later. Seven categories include work, school/training, leadership, resources, innovation, volunteering/organizations, recognition. Search and edit records. Career field is optional and changes guidance. Rank is optional reference only; responsibility relative to duties is an optional evidence field, not a rank-based judgment.
Tools includes impact scoring, a performance coverage dashboard, and date-filtered awards inputs. Export text or JSON from settings. Supervisor mode is an honor-system UI setting for authorized raters, not identity verification. Select accomplishments within a reporting period, generate a suggested draft, edit the four performance areas, and review standout evidence for the HLR. The HLR field stays blank until authorized input is supplied. Duty description is optional and manually entered. The app uses 350 characters for each MPA, 250 for HLR, and 450 for duty description as working defaults; check your current official form and guidance. It does not submit anything to myEval, render an official Form 716 PDF, or issue official ratings.

ENGINE AND LIMITATIONS
Scores use a disclosed heuristic: mission impact 30%, scope 20%, measurable results 20%, initiative 15%, improvement 10%, clarity 5%. Self-reported details and keywords are signals, not verified facts. The generator uses category and keyword matching plus a bounded beam search to choose strong combinations that fit, with a preference for covering all four areas. It is approximate, not a guaranteed globally optimal solution. Each record can be used only once by the generator. Incomplete, unclassified-by-category, overlength and unused entries are reported. It does not automatically paraphrase complex prose or infer missing impacts; it joins supplied facts using simple punctuation. Review sentence grammar, repetition, scope, relevance and current approved acronyms. The user may edit every draft field. The quality check is heuristic, not a full grammar/acronym validation engine. Awards outputs are inputs, not official Form 1206 packages. Dates support prior-period filtering; no automatic SCOD rules. This version is a single local record collection, not a multi-Airman database. Importing a backup replaces the current collection; export first. Old Airman EPB Tracker backup formats are not supported automatically. Original site stays intact, with separate local storage key. No built-in account, sync, analytics or external AI.

SECURITY / POLICY
Independent, unofficial app. Do not enter classified information, CUI, sensitive operational details, PII or patient information. Local browser storage and downloaded backups are not encrypted by this app; follow approved-device and data-handling guidance. Hosting provider may log page requests. No app record data is transmitted by the code. Back up regularly; clearing browser data, private browsing, storage eviction, or a device change can lose entries. Browser support varies. Supervisor mode is only for authorized evaluators; Airmen provide accomplishment inputs, not their own official evaluations. Review AFI 36-2406 and current local guidance, including any changes to forms and character limits. AFPC performance statements: plain language with action and result or impact; review approved acronym list.
Official references (require internet):
https://static.e-publishing.af.mil/production/1/af_a1/publication/afi36-2406/afi36-2406.pdf
https://www.afpc.af.mil/Career-Management/Acronyms/

UPDATES
Edit files in the new repository. Increment CACHE in sw.js whenever changing cached assets so browsers receive the new release. Keep the same local storage key to preserve this version's records. Always back up before updating.
