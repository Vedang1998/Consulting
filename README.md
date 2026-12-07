# Little Oak Consulting website

Static site for Little Oak Consulting (IVYY LLC), a remote Shopify and Odoo consultancy. Python standard library
only, no frameworks. Hosted on Cloudflare Workers with Static Assets, built and deployed by Cloudflare
Workers Builds from this repository.

## Layout

| Path | What it holds |
| --- | --- |
| `src/config.py` | Every business fact: name, domain, contact, booking link, internal fee ranges (never shown on the site), promises, offer, profiles, and the screen recordings (`CLIPS`) and screenshots (`SCREENS`). Most changes happen here. `# CONFIRM` marks values Vee must supply. |
| `src/build.py` | The build engine: page layout (header, nav, footer, booking block), site files (`_headers`, `_redirects`, `robots.txt`, `sitemap.xml`, `llms.txt`) and the output checks. |
| `src/kit.py` | Shared helpers every page uses: text and Markdown helpers, old-URL remapping (`MOVED`), the call-to-action, the booking block, FAQ lists, schema, and the `clip()` and `shot()` media helpers. |
| `src/pages.py` | Home, Services and each service page (with the tools built into them: ERP readiness check, Shopify plan picker, stock sync model), Industries, How we work, Pricing, About and Book. |
| `src/industries.py` | The five industry pages: each industry's most costly problems, how we fix them, and sources. |
| `src/pages_res.py` | Resources, the guides, Recordings, Questions, Glossary, 404, Privacy and Terms. |
| `src/content.py` | Resources copy: the FAQ answers, the guides (`GUIDES`), the glossary and the ERP check questions. Prices and limits carry the date they were checked. |
| `src/art.py` | Diagrams drawn for this site in SVG, built from each page's own content: the hero art on the industry pages, Industries, Pricing, How we work, Book and 404, and the home page map of who covers which step of an order. Inline SVG on a dark dot-grid canvas, with the spot icons and brand colors. Prices come from config; sample records carry a "Sample data" note. No people, stock art or AI images. |
| `src/spot.py` | Custom spot icons (drawn for this site, no third-party license) and the shapes used on the share image. `SPOT_FOR` maps the Lucide names the pages pass to the custom icon that replaces them. |
| `src/mockups.py` | The Lucide icon helper and the drawn sample documents (roadmap, field map, test log, handover pack). |
| `src/media/odoo/` | Real Odoo 20 Community screen recordings (MP4 and WebM, with posters) and screenshots, made in our own demo database with sample data. Each recording starts on the workflow it names. Listed in `CLIPS` and `SCREENS` in config. Shopify recordings go in `src/media/shopify/` with platform `"shopify"` in `CLIPS`, and the pages pick them up. |
| `src/site.css` | Design system, light only. No inline style attributes anywhere (the CSP is `style-src 'self'`); scripts set positions through `el.style`, which the CSP allows. |
| `src/site.js` | Phone menu, clip autoplay with a play/pause button, the stock sync model, the Shopify plan picker, the ERP check, resource filters, scroll reveals, the first-party visit counter and the privacy opt-out. |
| `src/fonts/` | Self-hosted Archivo, IBM Plex Sans and IBM Plex Mono (OFL). |
| `src/icons/` | Lucide icons (ISC), inlined at build. |
| `src/og.png`, `src/apple-touch-icon.png` | Share image (1200x630) and phone home-screen icon. The share image is drawn by `tools/share_image.py` from the site's fonts, spot icons and shapes; run it, then `node tools/shot.js` to render a new `src/og.png`. No AI images. |
| `worker/index.js` | The Worker on `/api/*` and `/media/*`. Media requests get byte ranges (206), which Safari needs to play video; Cloudflare's static assets ignore Range on their own. On `/api/*` it writes visit events to Workers Analytics Engine, sets one HttpOnly cookie, stores no IP or contact details, honors the opt-out cookie and Global Privacy Control. |
| `wrangler.jsonc` | Workers config: assets from `dist/`, Worker first for `/api/*` and `/media/*`, 404 page, Analytics Engine binding. |
| `dist/` | Build output, git-ignored. |

## Commands

```sh
npm run staging   # python3 src/build.py: builds with a "Staging build" strip, noindex header and Disallow robots.txt
npm run build     # python3 src/build.py --release: the launch build, fails while launch blockers remain
npm run preview   # staging build, then the real Workers runtime on http://localhost:8787
```

A good build ends with `Built N indexable pages`. The build fails on: an em dash, an en dash outside a
number range, a banned buzzword from the project instructions, an exclamation mark in a heading, emoji,
a 555 number, over-sharing phrases, a title over 66 characters, or an offer without an end date, regular
price, capacity and terms.

## Publish on Cloudflare

Tested locally on Nov 10, 2026 with the pinned Wrangler: pages, 301 redirects, the 404 page, security
headers, long-cache headers on `/assets/` and `/fonts/`, and the `/api/e` counter all respond as expected.

1. Merge the site into `main` (Vee says "merge" in the project thread).
2. Cloudflare dashboard, Workers & Pages, Create, Import a repository. Pick this repository.
3. Build settings:
   - Build command: `npm run staging` for a first look, `npm run build` for launch
   - Deploy command: `npx wrangler deploy`
   - Root directory: `/`, production branch: `main`
4. Save and deploy. The site appears at `consulting.<your-subdomain>.workers.dev` (the `name` in wrangler.jsonc must match the Worker). Staging builds tell
   search engines not to index them.
5. Before launch, set the real values in `src/config.py` (see "Launch blockers"), then change the build
   command to `npm run build`.
6. Add the custom domain under the Worker's Settings, Domains & Routes, then apply the zone settings and
   WAF rules in 04-Website-Guide.

Python and Node versions come from `.python-version` and the build image defaults. No secrets or build
variables are needed. The Analytics Engine dataset `site_events` is created on first write.

## Changing things

- Prices: change 08-Service-Catalog first, then 05's math, then `PRICES` in config, in one PR.
- Promises (reply time, call length, proposal time): change `PROMISES` once; every page follows.
- Recordings: add a clip to `CLIPS` in config (platform, app, title, one-line description, file stem, date) and
  put the MP4, WebM and poster JPEG under `src/media/<platform>/`. Each clip starts on the workflow it names, runs
  7 to 20 seconds, has no sound and shows "Sample data". Record only in a demo database or development store,
  never in a client system. Record at 960 by 600 so the text stays readable.
- Screenshots live in `SCREENS`, captured at 900 CSS px wide (2x pixels). Crop personal names and emails out of
  admin screens.
- The sync model on the Shopify and Odoo connection page is a teaching model with one product and sample numbers,
  not a live connector. Its wording lives in `site.js`; keep it in step with how real connectors behave.
- Odoo 20 facts come from Odoo's release notes, checked Nov 11, 2026 (`research/R-Odoo-20-checked.md` in project
  files). Re-check before changing them.
- Guides start with `status: "draft"`. Staging builds show them with a draft note; the release build leaves them
  out, and links to them drop away, until Vee sets `status: "approved"`. Every guide needs a 40 to 60 word
  summary, a "When the other option wins" section and a date on every price; the build stops if one is missing.
- Resource pages (/resources, /guides, /faq, /videos, /glossary) must stay original. The build stops when one shares
  two or more 12-word runs with any other page. Wrap text that is meant to repeat, such as a shared widget, in
  `<!--reuse-->` and `<!--/reuse-->`. Every internal link must point to a built page or file.
- Shopify plan prices for the plan picker live in `SHOPIFY_PLANS` in pages.py, from
  `research/R-Shopify-plans-checked.md`. Connector facts for guide 1 come from
  `research/R-Shopify-Odoo-connectors-checked.md`. Re-check both before changing them.
- Icons: tiles, doors, cards and service links call `spot(name)` in kit.py, which always uses a custom icon from
  `spot.py` on a soft tile in the icon's color family; the build fails if a name has no custom icon. Small inline icons (arrows, checks, chevrons, 16px labels) stay Lucide. A new concept
  icon gets drawn in `spot.py` in the same style (ink outline, 48-unit grid, offset color block) and added to
  `SPOT_FOR`, so no list mixes the two sets.
  Hero art: real screens on the home and service pages, `art.py` diagrams elsewhere. No people illustrations (Vee, Nov 13).
- No prices of ours anywhere on the site (Vee, Nov 13, 2026): packages, what moves the fee, and a fixed quote
  after a free call. Vendor prices in guides are fine with their checked date. The build fails on a `[[price]]` token.
- No eyebrow labels with dots and no uppercase tracked label text: both read as template or AI-made.
- Also out as template tells: icon reassurance rows under buttons, check and cross badges on lists, filled number
  circles, "01" badges, 1-2-3 step strips in the booking band, icon "values" grids, monospace labels. The build
  fails if any `config.PRICES` value appears in a page or llms.txt (`check_fees`).
- Question form (`kit.ask_form`, `/api/ask` in worker/index.js): name, work email, package, systems, question; no
  phone. Honeypot plus a 3-second minimum. Launch builds leave it out until `ASK_INBOX` is set and the
  `send_email` binding in wrangler.jsonc is filled in; staging shows it with sending off. Links use
  `/book?for=<package>#ask` to preselect the package.
- A renamed URL gets a 301 line in `REDIRECTS` in build.py and an entry in `MOVED` in kit.py, so old links in
  guide text point at the new page.
- Work on a branch, open a PR, and nothing merges to `main` until Vee says "merge" in the thread.

## Launch blockers (the release build checks 1 to 4)

1. `BUSINESS_NAME` and `LEGAL_LINE`: thread 03 (name and DBA filing). Rename the Worker in
   `wrangler.jsonc` and `package.json` at the same time.
2. `DOMAIN`: thread 03.
3. `EMAIL` (MX, SPF, DKIM, DMARC tested) or `BOOKING_URL` (books into the CRM): thread 10. Booking
   buttons stay hidden until one is real.
4. `ABOUT_BIO` in Vee's own words, plus any current certifications.
5. Privacy and terms text reviewed by the attorney (06).
