# CanoQy Measure — Chrome installable app (PWA)

## Publish with GitHub Pages
1. Create a GitHub repository, for example `canoqy-measure`.
2. Upload all files **inside this folder** to the repository root: `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg`.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then select **Save**.
6. Open the GitHub Pages URL after it is published, for example `https://your-account.github.io/canoqy-measure/`.
7. In Chrome, select the install icon in the address bar, or open **⋮ → Cast, save, and share → Install page as app**.

## Notes
- The app must be opened through HTTPS (GitHub Pages qualifies) before Chrome offers installation.
- The Scan Library is browser/device-local. Installing on a second device starts a separate library.
- The first visit must be online. Afterwards, the app shell can work offline.
