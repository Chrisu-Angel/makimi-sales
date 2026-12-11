# Makimi Sales – offline app

Phone app for the Makimi sales team. Works without internet; entries are kept on
the phone and sent to the Google Sheet automatically when the connection returns.

Files in this folder (all go to GitHub):

| File | What it is |
|---|---|
| index.html | The app. **The Google link goes in here** (CONFIG at the top). |
| sw.js | Keeps a copy of the app on the phone so it opens offline. |
| manifest.webmanifest | Name and icon for "Add to Home screen". |
| icon-192.png, icon-512.png, apple-touch-icon.png | App icons. |

`Code.gs` is NOT uploaded here – it goes into Apps Script (Extensions → Apps Script in the Google Sheet).

---

## Setup (one time, about 20 minutes)

### A. Update the Google Sheet script
1. Open the Google Sheet → **Extensions → Apps Script**.
2. Replace everything in `Code.gs` with the new Code.gs.
3. Change the PIN on line 21: `const PIN = '...';` – use **6 or more digits**.
4. Save (Ctrl+S).
5. **Deploy → Manage deployments →** pencil (Edit) → **Version: New version**.
   Check: *Execute as* = **Me**, *Who has access* = **Anyone** → **Deploy**.
6. Copy the **Web app URL** (starts with `https://script.google.com/macros/s/` and ends with `/exec`).

### B. Put the app on GitHub Pages (free)
1. Go to github.com → **Sign up** (free account). Choose a short username, e.g. `makimi-mizoram`.
2. Top right **+ → New repository**. Name: `makimi-sales`. Select **Public**. Click **Create repository**.
3. On the next page click **uploading an existing file**.
4. Drag in all files from this folder (index.html, sw.js, manifest.webmanifest, the 3 icons, README.md). Click **Commit changes**.
5. Click **index.html** in the file list → pencil icon (Edit).
   Find `PASTE_YOUR_WEB_APP_URL_HERE` and replace it with the Web app URL from step A6
   (keep the quotes around it). Click **Commit changes**.
6. **Settings → Pages** (left menu). Under *Build and deployment*: Source = **Deploy from a branch**,
   Branch = **main**, folder **/ (root)** → **Save**.
7. Wait 1–2 minutes and refresh. The page shows your app link:
   `https://YOUR-USERNAME.github.io/makimi-sales/`

### C. Install on each phone (needs internet this one time)
- **Android (Chrome):** open the app link → menu ⋮ → **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** open the app link → Share → **Add to Home Screen**.
- Open the app **from the new icon**, enter the PIN, tap **Allow** for location.
- Test: turn on airplane mode, close the app, open it again from the icon – it should open.
  Save a test entry, turn airplane mode off – the status line should change to
  "● Online · all entries sent" and the line appears in the sheet.

---

## Daily use
- Works with or without signal. The status line at the top shows what is waiting to be sent.
- Shop list, balances and contacts are refreshed whenever there is internet
  (the bottom of the app shows when they were last updated).
- Entries saved offline are sent automatically – the app does not need to be kept open,
  they go the next time it is opened with internet.

## Changing the app later
- Edit `index.html` on GitHub (pencil icon) or upload a replacement file, and raise `VERSION` in CONFIG.
- Phones get the new version automatically the next time the app is opened with internet.
- If you change `Code.gs`, always deploy with **Manage deployments → Edit → New version**
  so the link stays the same.

## Good to know
- The app link and the Google link are public; the **PIN protects the data**. Use 6+ digits.
  After 20 wrong PINs the script refuses everything for 15 minutes.
- If the PIN is changed, phones ask for the new PIN; entries waiting on the phone are kept and sent after.
- **iPhone:** always use the home-screen icon, not a Safari tab – Safari can delete data of
  websites not used for a while, home-screen apps are kept.
- Do not clear the browser's data / site data on a phone that still shows "waiting to send".
