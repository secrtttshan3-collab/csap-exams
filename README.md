# csap-exams

Static student exam site (HTML + JS, no build). It talks to the teacher's Google Apps Script backend through the address in `config.js`. To update the site, edit the files here and `git push`; GitHub Pages republishes in a few minutes.

## GitHub Pages (alternative host)
Netlify and GitHub Pages can run side by side; both call the same Apps Script `/exec` URL.
- **Address:** `https://secrtttshan3-collab.github.io/csap-exams/` (public repo `csap-exams`, Pages from `main` / root).
- **Update the Pages site:** edit the files in the repo, then `git add . && git commit -m "update" && git push`. Wait a few minutes for the Pages deploy before testing.
- **Test:** open `https://secrtttshan3-collab.github.io/csap-exams/?exam=<exam id>` with a test exam.
- **Switch students over:** paste the Pages address in Teacher > Student site, only when no exam is running.
- **Roll back:** paste the Netlify address back in Teacher > Student site.
- `_headers` does not apply on Pages. The Pages copy has a referrer meta tag and a frame guard in `index.html` instead (no `nosniff`).
