# Bakesoft — Sweet Moments 

Website for **Bakesoft**, a bakery & cake studio in Soan Garden, Islamabad.
Live domain: **bakensoft.com**

Static site — plain HTML/CSS/JS, no build step. Upload the repo contents to any
web root (Hostinger `public_html`, etc.) and it works.

## Structure

```
index.html      # single-page site (hero, story, menu, best sellers, gallery, reviews, contact)
404.html        # not-found page
css/style.css   # theme (chocolate brown / gold / cream, from the shop signboard)
js/main.js      # nav, reveal animations, WhatsApp order form
img/            # photos (Pexels free license — replace with real shop photos anytime)
favicon.svg
robots.txt / sitemap.xml
```

## Business details used

- **Address:** CP‑7, Awan Arcade, Main Shalimar Road, H Block, Soan Garden, Islamabad
- **Phone / WhatsApp:** 0336 8444466 (primary) · 0344 5268180
- **Email:** info@bakensoft.com
- **Hours:** Daily 9:00 AM – 10:00 PM (placeholder — adjust in `index.html` topbar + contact + JSON-LD)

## Common edits

- **Prices / menu items:** search `menu-row` in `index.html`.
- **WhatsApp number:** `wa.me/923368444466` links in `index.html` + `WA_NUMBER` in `js/main.js`.
- **Colors:** CSS variables at the top of `css/style.css`.
- **Photos:** stock photos from Pexels (free for commercial use, no attribution
  needed) live in `img/`. To use real shop photos, replace the files keeping the
  same names — hero is `img/hero-bg.jpg` (1600×900), cards ~900px wide.

## Local preview

```
python3 -m http.server 8083
```
