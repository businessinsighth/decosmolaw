# DeCosmo Law website

Responsive static website built with HTML, CSS and vanilla JavaScript. No build step or backend is required.

## Files
- `index.html` — website content and structure
- `styles.css` — responsive styling
- `script.js` — mobile navigation and footer year
- `logo.webp` — supplied DeCosmo Law logo
- `firebase.json` — Firebase Hosting configuration
- `netlify.toml` — Netlify configuration
- `_headers` — Cloudflare Pages security headers

## Deploy on GitHub Pages
1. Create a GitHub repository.
2. Upload **all files in this folder** to the repository root (not the ZIP itself).
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.

## Deploy on Cloudflare Pages
1. Open Cloudflare Dashboard → **Workers & Pages** → Create application → Pages.
2. Connect the GitHub repository.
3. Framework preset: **None**.
4. Build command: leave blank. Build output directory: `/` (repository root).
5. Deploy.

## Deploy on Netlify
1. Open Netlify → Add new site → Import an existing project.
2. Connect the GitHub repository, or drag and drop this folder in the Netlify deploy area.
3. Build command: leave blank. Publish directory: `.`.
4. Deploy.

## Deploy on Firebase Hosting
1. Install Node.js and Firebase CLI: `npm install -g firebase-tools`
2. In this folder, run `firebase login`.
3. Create/select a Firebase project, then run `firebase use --add` and select your project.
4. Run `firebase deploy --only hosting`.

The `firebase.json` file is already configured to publish this folder.

## Content and contact details
The practice-area links point to the four URLs supplied in the request. Office locations and current phone number are based on the live DeCosmo Law website. The supplied footer screenshot shows an older/different phone number; the live website currently displays **856-361-2122**, which is used throughout this build. Please confirm with the firm before publishing if the older number should be retained.

This is a static informational website. The contact buttons link to the firm's website/contact page and phone number; no form submissions are collected by this static site.
