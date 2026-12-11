# UNBOUND — Cardbound Realms

A self-contained browser card-game prototype designed for GitHub Pages.

## Run locally
Open `index.html` in a modern browser. No build tools, package installation, or server are required.

## Publish with GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html` and the `assets/` folder (keep the folder structure intact).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site.

## Included
- Town hub with four clickable destinations and a walking character transition.
- Card collection, deck workshop, custom card forging, and market.
- Five School Hall difficulty levels with turn-based NPC duels.
- Local autosave using browser `localStorage`.
- Responsive layout for desktop and mobile.

## Notes
- This is a client-side single-player game. Progress is stored in the current browser/device.
- There is no account system, cloud save, live community marketplace, or online PvP in this version.
- Google Fonts are loaded from Google Fonts when online; the game otherwise uses fallback fonts.
- The card art uses custom generated scene artwork plus stylized in-game card art made from CSS and icons.
