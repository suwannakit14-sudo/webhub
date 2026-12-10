# WebHub

A responsive website directory and personal start page. Built with plain HTML, CSS and JavaScript for GitHub Pages.

## Features
- 369 curated website shortcuts across 9 categories
- Search by name, description, tag or category
- Category filters, favorites and recently visited
- Custom website entries saved in browser LocalStorage
- Daily recommendation, quick links and sorting
- Dark / light theme
- JSON backup export and import
- Responsive mobile and desktop layout
- No build tools, backend, API key or server required

## Deploy to GitHub Pages
1. Create a GitHub repository (for example `webhub`).
2. Upload `index.html`, `style.css`, `app.js`, `data.js`, `README.md`, and the `assets` folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish and open the URL shown in Pages settings.

## Local preview
Open `index.html` in a modern browser. For best results, use a simple local static server, but no build step is required.

## Data and privacy
Favorites, recent history, custom sites and preferences are stored in the current browser's LocalStorage. They do not sync between devices. Use **ส่งออกข้อมูล** to create a backup and **นำเข้าข้อมูล** to restore it.

## Notes
- External websites may change their URLs, availability, terms or features. Check links before relying on them.
- WebHub is an independent directory and does not own or endorse third-party services.
- A few external services may require accounts or paid plans.
