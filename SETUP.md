# Student site (Netlify, free): setup

The student exam page must be served from a real https address so the camera works. This folder is that site. Teacher and Builder pages stay in Apps Script.

## 1. Update Apps Script first (Phase 1 backend)
1. Paste the new `Code.gs` and `appsscript.json` from this zip into your Apps Script project.
2. Run `_selfTest` once. This build needs **no new permission** (Sheets only), so existing approval keeps working.
   - Optional, later: to turn on the start-of-exam photo, add `"https://www.googleapis.com/auth/drive"` to `oauthScopes` in `appsscript.json`, run `_selfTest` and approve the Drive prompt, change `var DRIVE_OK = false;` to `true` in `Code.gs`, then deploy a new version. Do this when no exam is running.
3. **Deploy > Manage deployments > Edit > New version.** The `/exec` URL stays the same. Copy it.

## 2. Point the site at Apps Script
Open `web/config.js` and paste the `/exec` URL between the quotes:
`var API_URL = 'https://script.google.com/macros/s/XXXX/exec';`

## 3. Put the folder on Netlify
1. Create a free account at netlify.com (no card needed).
2. Go to app.netlify.com/drop and drag the whole `web` folder onto the page.
3. Netlify gives you `https://<name>.netlify.app`. Student links are `https://<name>.netlify.app/?exam=<exam id>` (single exam) or `?t=<your class slug>` (class list).
4. After any change to `web/`, drag the folder onto the site's **Deploys** page again.

`_headers` allows the microphone only for this site (used only when an exam has Record audio on) and blocks framing. `faceapi/` holds the face-detection files so nothing loads from a third-party CDN during an exam.

## 4. Check before real students use it
Open the link on the device students will use (laptop and phone):
- Plain exam: start, answer, submit, then see the attempt in Results.
- Camera exam: Enable camera, look at the screen. A held side-glance should warn (Strict) or just count (Lenient); a short glance should not. Talking for a few seconds raises Talks but never locks.
- Camera denied on an optional exam: it still starts and the attempt shows `no camera`.
- Refresh mid-exam: no new selfie, counts kept.

## 5. GitHub Pages (alternative host)
Netlify and GitHub Pages can run side by side; both call the same Apps Script `/exec` URL.
- **Address:** `https://secrtttshan3-collab.github.io/csap-exams/` (public repo `csap-exams`, Pages from `main` / root).
- **Update the Pages site:** edit the files in the repo, then `git add . && git commit -m "update" && git push`. Wait a few minutes for the Pages deploy before testing.
- **Test:** open `https://secrtttshan3-collab.github.io/csap-exams/?exam=<exam id>` with a test exam.
- **Switch students over:** paste the Pages address in Teacher > Student site, only when no exam is running.
- **Roll back:** paste the Netlify address back in Teacher > Student site.
- `_headers` does not apply on Pages. The Pages copy has a referrer meta tag and a frame guard in `index.html` instead (no `nosniff`).
