# Per Pain LLC — Website

Official website for **Per Pain LLC**, a personal and business development consultancy.
*Transforming challenges into opportunities for growth.*

![Per Pain LLC](public/assets/logo.jpg)

---

## Overview

A responsive, dark black-and-gold website led by the Per Pain tree logo, with:

- **Pages:** Home, About, Services, Our Approach, Contact, Payment Success, Checkout Cancelled, Booking, Privacy Policy, Terms & Conditions, Refund & Cancellation Policy, and a custom 404
- **Stripe Checkout:** one-time payments for all four services. Prices are set on the server, the payment is checked with Stripe on the server, and webhook events aren't processed twice
- **Google Calendar booking:** every "Book a Consultation" button opens the booking calendar, and the "Schedule Your Session" step after payment uses it too ([calendar.app.google/6dJRuZ9phK7dJyZFA](https://calendar.app.google/6dJRuZ9phK7dJyZFA)). Each service can have its own link
- **Contact form:** checked in the browser and on the server, with spam protection (hidden trap field, minimum time to submit, limit per visitor), sent by SMTP email
- **SEO:** a unique title and description for each page, Open Graph tags, a canonical link, `sitemap.xml` and `robots.txt`
- **Motion:** slow background drift, floating gold specks in the top section, and a shine and glow on buttons. All of it turns off for visitors who prefer reduced motion

### Services and pricing

| Service | Price (USD, one-time) |
|---|---:|
| Strategy Consultation (one hour) | $150 |
| Business Development Package | $500 |
| 30-Day Transformation Program | $1,000 |
| 90-Day Personal & Business Development Program | $2,000 |

### Contact

📞 (855) 736-4328 · ✉️ consultus@perpainsolutions.com · 📅 [Book a consultation](https://calendar.app.google/6dJRuZ9phK7dJyZFA)

---

## Tech stack

- **Server:** Node.js 18+ and Express
- **Payments:** Stripe (official `stripe` SDK, Checkout Sessions, webhooks)
- **Email:** Nodemailer (SMTP, e.g. Google Workspace)
- **Front end:** static HTML, CSS and plain JavaScript, with no front-end framework
- **Fonts:** Cinzel, Cormorant Garamond and Inter (Google Fonts)

---

## Project structure

```
.
├── server.js               # Express server: pages, checkout, webhook, contact API
├── package.json
├── .env.example            # Environment variable template (copy to .env)
├── public/                 # Everything served to the browser
│   ├── index.html          # Home
│   ├── about.html  services.html  approach.html  contact.html
│   ├── success.html  cancel.html  booking.html  404.html
│   ├── privacy.html  terms.html  refund-policy.html
│   ├── css/styles.css
│   ├── js/main.js
│   ├── assets/             # Logo and background images
│   ├── robots.txt  sitemap.xml
├── scripts/
│   ├── build_pages.py      # Generates all HTML pages from shared templates
│   └── build_single_file.py # Bundles the site into static-preview/index.html
├── static-preview/index.html  # Single-file preview (GitHub Pages friendly)
├── data/                   # Runtime data (git-ignored): webhook log, saved messages
└── docs/
    ├── DEPLOYMENT.md       # Hosting, Stripe, Google Calendar, DNS
    └── LAUNCH-CHECKLIST.md
```

---

## Getting started

```bash
git clone https://github.com/<your-account>/<repo-name>.git
cd <repo-name>
npm install
cp .env.example .env     # then add your Stripe TEST keys
npm start                # http://localhost:3000
```

Use `npm run dev` to restart the server automatically when files change.

### Environment variables

| Variable | Purpose |
|---|---|
| `PORT` | Server port (default 3000) |
| `SITE_URL` | Public URL without a trailing slash, e.g. `https://perpainsolutions.com` |
| `STRIPE_SECRET_KEY` | Stripe secret key (`sk_test_…` for testing, `sk_live_…` for real payments) |
| `STRIPE_PUBLISHABLE_KEY` | Stripe publishable key |
| `STRIPE_WEBHOOK_SECRET` | Webhook signing secret (`whsec_…`) |
| `BOOKING_URL_DEFAULT` | Google Calendar booking page for all services (default: `https://calendar.app.google/6dJRuZ9phK7dJyZFA`) |
| `BOOKING_URL_STRATEGY` / `_BUSINESS` / `_30DAY` / `_90DAY` | Optional booking link for each service |
| `SMTP_HOST` `SMTP_PORT` `SMTP_USER` `SMTP_PASS` | Email delivery for the contact form |
| `CONTACT_TO` / `CONTACT_FROM` | Address that receives messages, and the sender address |

> ⚠️ **Never commit `.env`** or put secret keys in front-end code. `.gitignore` already excludes it.

---

## Editing content

All pages are generated from **`scripts/build_pages.py`**, which holds the shared menu, footer, SEO tags and page content.

```bash
python3 scripts/build_pages.py        # rebuild every page in public/
python3 scripts/build_single_file.py  # rebuild the single-file static-preview/index.html
```

- **Styles:** `public/css/styles.css` (colour variables are at the top)
- **Prices:** change them in both `server.js` (`SERVICES`, the amounts actually charged) and `scripts/build_pages.py` (the prices shown on the pages)
- **Logo:** `public/assets/logo.jpg` and `logo-square.jpg`
- **Booking link:** change the link in `scripts/build_pages.py` (search for `calendar.app.google`), the default in `server.js`, and `BOOKING_URL_DEFAULT`

---

## Payment flow

```
Services page → Purchase button → POST /api/checkout → Stripe Checkout
  → success: /success?session_id=…  (payment checked with Stripe on the server)
       → "Schedule Your Session" → Google Calendar booking page
  → cancel: /cancel
Stripe → POST /api/stripe/webhook (signature checked; each event recorded once)
```

The success page shows the booking link only when Stripe reports the payment as `paid`. Payment and scheduling are separate steps, and an appointment is confirmed only by Google Calendar.

**Booking without payment:** the "Book a Consultation" buttons in the menu, the hero, the closing section and the Contact page go straight to the Google Calendar booking page, with no payment first. The paid services, including the $150 Strategy Consultation, go through Stripe checkout on the Services page.

Test card: `4242 4242 4242 4242`, any future expiry date and any CVC.

---

## Deployment

The site needs a host that runs **Node.js**, such as Render, Railway, Fly.io or a VPS. Squarespace can't run the server code, but it can keep managing the domain.

See **[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)** for step-by-step hosting, Stripe, Google Calendar and DNS instructions.

### GitHub Pages (preview only)

`static-preview/index.html` is a self-contained, single-file version of the site, with all pages, styles and images built in. To publish it:

1. In the repository, open **Settings → Pages**.
2. Set the source to the main branch and the `/static-preview` folder (or copy `index.html` to the repository root and use `/ (root)`).
3. Save. GitHub gives you a `https://<account>.github.io/<repo>/` link.

Booking buttons work there because they link to Google Calendar. Stripe checkout and the contact form **don't**, because they need the Node server, so the checkout buttons ask visitors to call or email instead.

---

## Status

See **[docs/LAUNCH-CHECKLIST.md](docs/LAUNCH-CHECKLIST.md)** for items still needed before launch: Stripe live keys, booking link(s), legal policy wording, founder introduction, and domain.

---

## License

© 2026 Per Pain LLC. All Rights Reserved. See [LICENSE](LICENSE).
