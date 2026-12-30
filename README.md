# BEASTHUB MMA ACADEMY website

A responsive, single-page marketing website for BEASTHUB MMA ACADEMY. Built with semantic HTML, CSS and vanilla JavaScript so it can be hosted on any static hosting provider without a build step.

## Run locally

- Open `index.html` in a browser, or
- From this directory run `python -m http.server 5173` and visit `http://localhost:5173`.

## Project structure

- `index.html` — page content, metadata and verified LocalBusiness/SportsActivityLocation details.
- `styles.css` — responsive visual system, layout, animations and mobile styles.
- `script.js` — mobile navigation, scroll reveals, gallery lightbox and WhatsApp enquiry form.
- `assets/` — supplied authentic BEASTHUB photographs and logo, plus the original AI-generated hero visual.

## Before publishing

1. Replace `YOUR-DOMAIN-HERE` in `robots.txt` and `sitemap.xml` after choosing a domain.
2. Add the canonical URL and social preview URL in `index.html` once the domain is live.
3. Confirm the exact address pin in Google Maps and update the directions search link if needed.
4. Confirm all membership details and training days with the academy before launch.
5. Add verified certificates only when real documents and issuing details are supplied.

## Edit content and images

- Update text directly in `index.html`.
- Replace images in `assets/` while keeping the filenames referenced by `index.html`, or update the corresponding `src` and CSS paths.
- The gallery uses `data-full` for its lightbox image. Update both the thumbnail `src` and `data-full` when replacing gallery images.
- The membership pricing is currently: ₹500 one-time admission + ₹1,000 first month = ₹1,500 first payment; subsequent monthly membership is ₹1,000.

## Contact integrations

- Phone: `tel:+918638944705`
- WhatsApp: `https://wa.me/918638944705`
- The enquiry form opens WhatsApp with a prefilled message. It does not claim to store submissions in a database.

## Deploy

Upload the contents of this folder to Netlify, Vercel static hosting, GitHub Pages, or any standard static web host. No server or database is required for the current functionality.
