[README (1).md](https://github.com/user-attachments/files/36289540/README.1.md)
# E-Shelf — Digital Bookshelf

A cozy digital bookshelf web app. Create named cabinets, add books, view book details, and back up or restore your library.

## Files

- `index.html` — page structure
- `styles.css` — styling and layout
- `script.js` — app behavior

## Run locally

1. Keep all three files in the same folder.
2. Open `index.html` in a modern browser.
3. For camera access, use `https://` (for example, GitHub Pages) or `http://localhost`. Browsers generally block camera access on ordinary insecure network URLs.

## Publish with GitHub Pages

1. Create a GitHub repository.
2. Upload `index.html`, `styles.css`, and `script.js` to the repository's root folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your main branch and the `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish and open the URL shown in the Pages section.

## Important: book photo scanning

The supplied app calls `claude.use("sample")` to interpret book photos. That is a Claude-hosted runtime integration, not a standard browser API, and it is not configured by GitHub Pages. Therefore, camera preview/photo selection can be available on the published site, but automatic book recognition may report that scanning is unavailable unless the app is run in an environment that provides that Claude integration. A public website should not contain private API keys; to support recognition on GitHub Pages, connect a secure backend service instead.

## Privacy and storage

The app stores its library in the browser's local storage. The library is specific to the browser/device unless the user exports a backup and imports it elsewhere.
