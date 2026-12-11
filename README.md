# MCT — Multimedia & Creative Technology | DIU

A student-designed creative **departmental website concept** for the Multimedia & Creative Technology (MCT) department at Daffodil International University (DIU).

**Source website:** https://diu-mct-creative.vercel.app/

## Included files

- `index.html` — the complete website. Its HTML, CSS, JavaScript, responsive design, navigation, interactive content and department information are bundled into this single file.
- `README.md` — project details and publishing guide.
- `.nojekyll` — ensures GitHub Pages serves the static files directly.

**There are no additional locally referenced asset files in the source deployment.** Faculty, lab, university and news images and links are loaded from external DIU and third-party URLs, while fonts are loaded from Google Fonts. Their availability depends on those external services.

## Public publishing with GitHub Pages

1. Open the repository at https://github.com/251-40-030-cloudasif/MCT-
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Set branch to **main**, folder to **/(root)**, and click **Save**.
5. After GitHub Pages has deployed the website, the expected URL is:
   https://251-40-030-cloudasif.github.io/MCT-/

No build command, package manager, backend, authentication token or database is required to publish the current static version.

## Project status

**Unofficial student project — not operated or endorsed by Daffodil International University.** University names and links are provided for an educational website concept. Visitors should use the linked official DIU websites for verified academic information and services.

The current site may contain externally hosted content. Publishing this copy does not grant control over third-party data, photos, faculty profiles, or linked pages.

## Local testing

Run `python -m http.server 8000` from the repository directory, then open http://localhost:8000/.
