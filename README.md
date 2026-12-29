# Wanichester Design

## 1. Backend (Google Apps Script)
1. At script.google.com, create a project with the Google account that owns your Drive folder. (If you already made one, reuse it.)
2. Replace its Code.gs with the Code.gs from this package and save.
3. Project Settings → Script properties, add:
   - `PAYMENT_CODE`: your four-digit code
   - `QR_FILE_ID`: the Drive file ID of your QR image (JPG/PNG, not shared)
   - `MOOD_FOLDER_ID`: the last part of your mood board folder link (folder not shared)
4. Deploy → New deployment → Web app. Execute as: **Me**. Who has access: **Anyone**. Authorize, then copy the URL ending in `/exec`.

## 2. Website (GitHub Pages)
1. In `index.html`, find `const APPS_SCRIPT_URL = '';` and paste the URL between the quotes.
2. Create a public GitHub repository and upload `index.html` and `README.md`.
3. Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save.
4. Wait a few minutes, then open the link GitHub shows. Test an upload, a wrong code and the right code.

Never upload your QR image or your code to GitHub.

After editing Code.gs, use Deploy → Manage deployments → Edit → New version, so the URL stays the same.
