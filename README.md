# Plenty of Petals — Wedding & Event Florist Site

Custom appointment-only wedding florist studio in Harrisburg, PA, run by
Devon and Elyse Alleman. Sister business to The Alleman Apiary and
Lawns Plants & Pests LLC.

## Stack

Plain static HTML/CSS, no build step. Hosted as a Cloudflare **Pages**
project (`plenty-of-petals`) connected to this GitHub repo, serving `./public`.
Unlike the LPP and Apiary sites (Cloudflare Workers), there is no
`npx wrangler deploy` step: push to `main` and Pages redeploys on its own.
`functions/_middleware.js` is a Pages Function (visit pings to Elyse).

## Layout

- `public/` — served files (HTML, CSS, images, robots, sitemap)
- `public/articles/` — wedding-flower planning articles
- `public/images/` — photos (add later)
- `functions/` — Pages Functions (`_middleware.js`)

## Local preview

Open `public/index.html` in a browser. No build needed.

## Deploy

Push to `main` on GitHub. Cloudflare Pages builds and publishes it, usually within
a minute. Do not run `npx wrangler deploy` here: this is not a Worker.

## Menu and footer

The site menu and footer are written into every page, so search engines and
AI crawlers see the links without running JavaScript. Edit them in
`partials/header.html` and `partials/footer.html`, then run:

    python3 tools/build_chrome.py

That refreshes the copy in each page (between the `site-header` / `site-footer`
markers). `public/components.js` now only loads analytics, the favicon, and
highlights the current page in the menu.
