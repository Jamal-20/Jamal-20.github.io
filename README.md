# Jamaluddin Bin Siraj — Professional Portfolio

Responsive multi-page static website prepared for GitHub Pages.

## Publish to GitHub Pages
1. Create a public repository named exactly `Jamal-20.github.io` under your GitHub account `Jamal-20`.
2. Extract this ZIP and upload the **contents** to the repository root (not just the ZIP file).
3. Open repository **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Visit https://jamal-20.github.io after GitHub finishes deployment. Initial deployment can take a few minutes.

## Review before making public
- Check all job titles, dates and achievements for accuracy.
- Add your preferred professional email to `contact.html`.
- No CV PDF was supplied. To add one, place it at `assets/documents/cv.pdf` and add a download link to `contact.html`.
- Confirm permission to publish company-level commercial metrics and project descriptions. Remove or generalize confidential information.
- Verify certificate details and ensure the linked GitHub repositories are the intended public versions.

## Security
- This is a static site with no server-side code or contact form. A source scan found no API keys, passwords or private-key blocks.
- Each page applies a Content Security Policy allowing local scripts and images, local styles, and Google Fonts.
- Google Fonts is a third-party service and receives requests from visitors' browsers. Remove the font import and use local/system fonts if that is undesirable.
- GitHub Pages does not provide configurable response security headers for this site; the HTML policy cannot set `frame-ancestors`.

## Preview locally
Open `index.html` in a browser, or run `python -m http.server 8000` from this folder and visit http://localhost:8000.

## Edit
Page content is in the HTML files, styling in `css/style.css`, navigation behavior in `js/main.js`, and the profile image in `assets/images/profile.webp`.

Static site; no database, paid hosting or build step required.
