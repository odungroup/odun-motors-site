# ODUN MOTORS – Static Site

A lightweight, single-page website you can host anywhere (GitHub Pages, Netlify, cPanel, or your domain registrar's web hosting). Built 2025-08-14T00:37:33.575357.

## Files
- `index.html` – main page
- `assets/css/styles.css` – minimalist utility CSS (no external CDNs)
- `assets/js/app.js` – navigation, filters, and inventory rendering
- `assets/img/` – logos and placeholder images

## Quick Edit
- Inventory lives inside `<script id="inventory-data" type="application/json">` in `index.html`. Edit titles, prices, years, and image paths.
- Contact form currently uses `mailto:info@odungroup.co.nz`. Replace with your email or integrate a form handler (e.g., Netlify Forms).
- Replace images in `assets/img/cars/*.jpg` with your photos (same filenames or update paths in the inventory JSON).

## Deploy Options
### 1) GitHub Pages
1. Create a new repo, upload these files.
2. Settings → Pages → Deploy from `main` branch `/root`.
3. Your site goes live at `https://<username>.github.io/<repo>`.

### 2) Netlify (very easy)
1. Drag & drop the folder at https://app.netlify.com/drop
2. Add your custom domain `odungroup.co.nz` in Netlify → Domains.

### 3) Direct on your host
- Upload all files to your server's `public_html` (or equivalent) directory.

## Custom Domain (odungroup.co.nz)
- Set the DNS A record to your hosting provider's IP (or use CNAME to Netlify).
- Remove leftover/old DNS records that point to other services.
- DNS propagation can take up to 24 hours.

## Notes
- No external fonts or libraries used.
- SEO: basic Open Graph + JSON-LD `AutoDealer` schema.
- Map uses OpenStreetMap embed (no API keys).
