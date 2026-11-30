# Bloomin' Ember Website

Shop site for Bloomin' Ember: handcrafted lotions, room sprays, perfume & cologne from Grantsville, UT. Static HTML, so it deploys anywhere (Vercel, Netlify, GitHub Pages) with no build step.

## Editing
Near the bottom of `index.html`:

| Block | What it does |
|---|---|
| `CONFIG` | Email, Instagram, Facebook, shipping price, free-shipping threshold, featured product, backgrounds, checkout + form links |
| `PRODUCTS` | Name, type, scent family, notes (top/heart/base), size, price, color, badge (**sample data**) |
| `BUNDLES` | Gift sets: which products and the set price |

- `checkoutUrl`: paste a Shopify / Square / Stripe checkout link. Until then, checkout emails the order.
- `formEndpoint`: paste a Formspree URL so the contact form and newsletter signups arrive by email.

## Background GIFs / videos
1. Put the file in `assets/bg/` (e.g. `assets/bg/hero.mp4`).
2. Set `heroBackground: 'assets/bg/hero.mp4'` (top section) or `background:` (whole page).

MP4/WebM is recommended over GIF: same look at a fraction of the file size. Keep files under ~5 MB.

## Animations
Powered by [anime.js](https://animejs.com) v4.5.0, loaded from esm.sh in the module at the bottom of `index.html`. If it can't load, the page falls back to simple CSS fades. Animations are skipped for visitors who have "reduce motion" turned on.
