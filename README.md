# Saajha website

Static marketing site (no build step): `index.html`, `privacy.html`, `terms.html`, `styles.css`, `assets/`. Same shape as the StaffStream site in `../bizos/website`.

- Preview: `python3 -m http.server 8080` in this folder, then open http://localhost:8080
- Public URL: `https://saajha.kartavyatech.com` is used in the canonical, Open Graph and Twitter tags and the JSON-LD (`grep -rn saajha.kartavyatech.com .`).
- "Sign in" and "Get started" link to the app at https://affiliate.kartavyatech.com/login.html.
- Share card: `assets/og-image.png` (1200x630), generated from `assets/og.html`:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --virtual-time-budget=8000 --window-size=1200,630 --screenshot=assets/og-image.png file://$PWD/assets/og.html`
- The WhatsApp bot and voice chat sections are marked "Early access". Remove the badge when they ship.
- `privacy.html` and `terms.html` are drafts: have them reviewed before launch.
