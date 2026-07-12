# Sankat Mochan Dhaam — website

A fully static, framework-free website (plain HTML/CSS/JS) implementing the
Claude Design mockup for Sankat Mochan Dhaam, Brijghat. No server, database,
or paid subscription is required to run it.

## Running it locally

No build step. From this folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

(Opening `index.html` directly by double-clicking also mostly works, but a
local server is more reliable for testing since the header/footer and
Google Translate widget load via script.)

## What's editable, and where

| What | File |
|---|---|
| WhatsApp number, live-stream URL, mantra bar on/off, Google Sheet URLs | `assets/js/config.js` |
| Seva descriptions, timings, rituals, events (fallback), news, gallery album links | `assets/js/data.js` |
| Nav links, footer links/columns | `assets/js/layout.js` (auto-injected on every page) |
| Page text/copy specific to one page (Home hero, Guruji's story, address, etc.) | the individual `.html` file |
| Colors, spacing, fonts, all visual styling | `assets/css/style.css` |

Editing `config.js` or `data.js` updates every page at once — you don't need
to touch each HTML file individually for that content.

**No-code editing**: Events and the Virtual Darshan video link can instead
be edited by a non-technical admin directly in a Google Sheet, with no code
changes or redeploys — see `google-sheet-cms/README.md` for the 10-minute
setup. Until that's configured, both just use the defaults in `data.js` /
`config.js` as shown above.

Note: seva/booking pricing was deliberately removed — every seva is
customized to the devotee's requirement, confirmed directly on WhatsApp
rather than shown as a fixed price on the site. (Donation preset amounts on
the Donate page are unaffected — those remain fixed suggested amounts.)

## Placeholder content to replace before going live

The design intentionally ships with placeholders so you can launch the
structure now and fill in real details as they're ready:

- **Photos** — every dashed box (temple exterior, Balaji murti, Guruji
  portrait, darshan photos, UPI QR) is a placeholder. Save your real photos
  into `assets/img/` and swap the placeholder `<div class="img-slot">...`
  block for an `<img src="assets/img/your-photo.jpg" alt="...">` in the
  relevant `.html` file.
- **UPI ID** — `donate.html`, currently `sankatmochandhaam@upi`.
- **Bank details** — `donate.html` (A/c name is real; number, IFSC are
  placeholders).
- **YouTube channel link** — `gallery.html` ("Visit our YouTube channel"
  button currently points to youtube.com).
- **YouTube video embeds** — `gallery.html` (two dashed placeholders).
- **Google Photos album links** — `assets/js/data.js`, the `albums` array
  (`href` fields currently point to photos.google.com).
- **Sample event/news dates** — `assets/js/data.js`, entries marked "Sample
  entry — edit with your dates."

## Deploying for free

### Option A — GitHub Pages (this repo, zero extra accounts)

1. On GitHub: Settings → Pages → Build and deployment → Source: **Deploy
   from a branch** → Branch: `main`, folder: `/ (root)` → Save.
2. GitHub builds and publishes automatically on every push to `main`, at
   `https://<username>.github.io/<repo-name>/` by default.
3. To use your own domain (e.g. sankatmochandhaam.com): add a `CNAME` file
   at the repo root containing just the domain name, and point your
   domain's DNS at GitHub Pages as documented at
   [pages.github.com](https://pages.github.com) — free on GitHub's side; a
   domain itself typically costs ~$10–15/year if you don't already own one.

### Option B — Netlify or Vercel (drag-and-drop or via GitHub)

- **Drag-and-drop**: go to [app.netlify.com/drop](https://app.netlify.com/drop)
  and drag this repo's folder onto the page for an instant free
  `*.netlify.app` URL.
- **Via GitHub (auto-deploys on every push)**: "Add new site → Import an
  existing project" (Netlify) or "Add New… → Project" (Vercel), pick this
  repo. No build command and no root-directory override are needed — the
  site is already at the repo root.

Either way, every future `git push` redeploys the live site automatically.

## Enabling the free booking/donation log (optional)

Booking and donation forms work out of the box via WhatsApp — no setup
needed. If you also want every submission saved to a Google Sheet you can
search later, follow `google-apps-script/README.md` (10-minute one-time
setup, still free) and paste the resulting URL into
`assets/js/config.js` → `googleSheetWebhookUrl`.

## Enabling no-code Events & Virtual Darshan link editing (optional)

By default, Events and the Virtual Darshan video link are edited in code
(`assets/js/data.js` / `config.js`). If you'd rather let a non-technical
admin manage those from a Google Sheet instead — no code, no redeploy —
follow `google-sheet-cms/README.md`.

## What this actually costs

| Item | Cost |
|---|---|
| Hosting (Netlify/Vercel free tier) | ₹0 |
| Booking/Donation forms (WhatsApp deep link) | ₹0 |
| Optional submission log (Google Sheets + Apps Script) | ₹0 |
| Google Translate widget (EN/HI/GU/MR) | ₹0 |
| Google Maps embed | ₹0 |
| YouTube embeds | ₹0 |
| UPI payments (shown as QR/ID, paid directly devotee → Trust) | ₹0 platform fee |
| **Custom domain** (e.g. sankatmochandhaam.org) — optional | ~₹800–1,200/year |

The only recurring cost, if you want it, is a custom domain name. Everything
else runs entirely on free tiers with no subscription.

## Note on payments

This site does **not** integrate a payment gateway (Razorpay, Instamojo,
etc.) by design — those charge a transaction fee (typically ~2%) and add a
paid/verified-business setup step. Instead, donations show your UPI ID/QR
and bank details directly, and devotees pay you directly with zero platform
cut; the WhatsApp message serves as the confirmation/receipt trigger. If you
later want in-page card payments or automatic receipts, a gateway can be
added, but it's a deliberate cost/complexity trade-off left out for now.
