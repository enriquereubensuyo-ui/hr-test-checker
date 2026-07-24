# HR Assessment Checker — Read Me First

## What this is
A single offline-capable web app (`index.html`) for scanning and grading training answer sheets:
- Dashboard with your exact requested stats and a Recent Scans feed
- **Employee Directory** — keep it matched to your spreadsheet so scanning looks someone up instantly by ID or name, no OCR guessing needed for identity
- Editable Answer Keys (Multiple Choice, True/False, Enumeration, Essay)
- **Two ways to score Multiple Choice:**
  1. **Bubble sheet (auto-scored)** — for printed bubble/optical-mark sheets like ZipGrade forms. The app detects the sheet's 4 corner squares in the photo, corrects for the angle it was photographed at, and reads which bubble is filled in — genuine automatic scoring, not a guess.
  2. **Written/typed sheet (OCR-assisted)** — for plain paper; still reads text and pre-fills answers for staff to verify.
- True/False, Enumeration, and Essay always work the same way (typed in and, for essays, scored manually) regardless of which mode you pick.
- Records view to review/re-grade any sheet later
- Local offline storage, with automatic sync to a Google Sheet once you're online (free, no paid API key — see `setup-google-sheet.md`)

## Setting up Bubble Sheet (OMR) scoring
1. In **Answer Keys**, open the test and set "Multiple-Choice Answer Sheet Type" to **Bubble sheet**.
2. Make sure each Multiple Choice question has the same number of options as your printed sheet (e.g. 5 options A–E to match a ZipGrade-style form).
3. Upload one clear, straight-on photo of the sheet as the **Reference Photo** — the app auto-finds the 4 black corner squares.
4. Click **+ Add Column**, enter the item-number range that block of the sheet covers (e.g. items 1 to 20), then click exactly 3 spots on the photo when prompted: bubble A of the first item, bubble E of the first item, then bubble A of the last item in that block. Repeat for any other columns your quiz uses.
5. That's it — every future scan of this test auto-detects the corners and scores automatically. Multiple Choice questions map to sheet item numbers **in the order they appear in the answer key** (1st MCQ = item 1, 2nd MCQ = item 2, etc.) — True/False, Enumeration, and Essay questions don't take up an item number.
6. Always glance over the auto-filled answers before saving — faint pencil marks or an oddly-angled photo can leave an item blank for manual entry rather than risk guessing wrong.

## Setting up the Employee Directory
Go to **Employees** and either add people one at a time, or paste rows copied straight from your spreadsheet (`EMP-0231, Juan Dela Cruz`, one per line) into the bulk import box. During scanning, start typing an ID or name in the picker and select the match.

## How to run it
**On a computer:** open `index.html` by double-clicking it, or drag it into any browser (Chrome, Edge, Firefox). No installation, no server needed.

**On a phone, as a real installable app icon:** follow `install-as-app.md`. Phones require the app to be hosted at a web address (not opened directly from Downloads) before "Add to Home Screen" will turn it into a proper full-screen app icon — that guide covers a free 2-minute hosting step, then installing on Android and iPhone.

**First run needs internet** once, so the device can download the OCR engine and fonts. After that first load, the app works fully offline (cached automatically). If browser data/cache is cleared, it'll need to redownload those once.

To use it on another device, either host it (see `install-as-app.md`) so everyone installs from the same link, or copy the whole folder locally — data does **not** carry over automatically between devices unless you Export/Import a backup (Settings → Export Backup) or set up Sheets sync.

## Setting up Google Sheets
Follow `setup-google-sheet.md` — takes about 5 minutes, entirely free.

## Honest limitations (please read)
- **This is a browser app, not a compiled desktop program (.exe/.app).** It behaves like offline software — no internet needed for daily use — but it's not something you'd see in Windows "Add/Remove Programs." I can help package it as a real installable desktop app using Electron if that's something you want next; that's a bigger separate build.
- **OCR (for the written/typed sheet mode) is assistive, not perfect**, especially on handwriting. The app pre-fills what it detects, but staff should always glance over each answer before saving.
- **Bubble sheet (OMR) mode is real automatic scoring**, tested against perspective-distorted photos with known answers before shipping — but it depends on: (a) the 4 corner squares being visible and reasonably lit in the photo, (b) calibration being done carefully (the 3-tap column setup), and (c) marks being clearly filled in like the sheet's own instructions ask. Faint, tiny, or double marks are deliberately left blank for manual review rather than guessed.
- **Essays are always graded manually** by design, as you asked — the app just transcribes them for reference (in OCR mode) or is left blank for typing directly (in bubble sheet mode, since bubble sheets don't carry essay text).
- Data lives in the browser's local storage on that specific computer/browser. Exporting backups regularly (Settings) is recommended.

## Files in this package
- `index.html` — the app itself
- `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png` — make the app installable as a home-screen icon with offline support
- `setup-google-sheet.md` — Google Sheets connection guide
- `install-as-app.md` — how to host it for free and install it on Android/iPhone
- `README.md` — this file

**Important: keep every file in the same folder together** — the app references the manifest, service worker, and icons by filename, so if any are separated or renamed, installation to a home screen won't work correctly.
