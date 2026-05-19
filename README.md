# SCALEEZY — Coming Soon Page

> Where every boutique becomes a digital empire. AI-powered. India-native. Built to scale.

A premium, cinematic coming soon page for **SCALEEZY** — the full-stack fashion commerce SaaS platform for Indian boutiques, brands and designers.

---

## ✦ What's Inside

A single `index.html` file. Zero dependencies. Zero build step. Deploy anywhere in seconds.

### Features

- **Generative particle canvas** — 120 animated gold & silver particles with mesh connection lines and drifting glow orbs
- **Custom magnetic cursor** — gold dot with trailing ring, expands on hover
- **Cinematic entrance** — staggered reveal animations across 2.3 seconds
- **Live countdown timer** — ticking in real time toward launch
- **Infinite scrolling ticker** — featuring all 8 platform pillars
- **Mouse parallax** — the SCALEEZY logotype tracks cursor movement
- **Email capture form** — with inline validation and success state
- **Grain + vignette overlay** — tactile depth and editorial framing
- **Cormorant Garamond + Syne + DM Mono** — three-typeface editorial system
- **Fully responsive** — mobile, tablet and desktop

### Design Aesthetic

Dark luxury fashion-tech. Obsidian background, warm gold accents, silk cream typography. Inspired by high-end fashion editorial meets cinematic tech.

---

## ✦ Quick Deploy

### Option 1 — Vercel (recommended, free)

```bash
npx vercel --prod
```

Or drag the folder into [vercel.com/new](https://vercel.com/new).

### Option 2 — Netlify (free)

Drag the folder into [app.netlify.com/drop](https://app.netlify.com/drop).

### Option 3 — GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **main branch / root**
4. Your site is live at `https://yourusername.github.io/scaleezy-coming-soon`

### Option 4 — Any static host

Upload `index.html` to any web server. It works standalone with no server-side requirements.

---

## ✦ Customisation

All changes are in `index.html`. Key sections:

| What to change | Where to find it |
|---|---|
| Launch date (countdown) | `const launchDate = new Date()` — set your actual date |
| Email form action | `handleSubmit()` function — connect to your backend or Mailchimp |
| Ticker items | `.ticker-item` elements in the HTML |
| Platform pillars | `.pillar` elements in the `.pillars` section |
| Gold color | `--gold: #c9a84c` in `:root` |
| Particle count | `for (let i = 0; i < 120; i++)` |

---

## ✦ Platform

**SCALEEZY** is built on **DigiWarehouse** — a 10-module fashion commerce SaaS platform:

| Module | Engine | Purpose |
|---|---|---|
| M1 | TOE | Trust Onboarding Engine |
| M2 | DPE | Workspace Provisioning |
| M3 | DRCE | AI Product & Try-On Rendering |
| M4 | DNSE | Inventory & Barcode Sync |
| M5 | DCIG | Fashion CRM Intelligence |
| M6 | DIXE | Virtual Try-On Studio |
| M7 | DCGE | Marketing & Commerce Engine |
| M8 | DBIM | Analytics Intelligence |
| M9 | DFCM | Finance Control |
| M10 | DSRG | Logistics & Fulfillment |

---

## ✦ Tech

- Pure HTML5 + CSS3 + Vanilla JS
- Canvas API (particle system)
- Google Fonts (Cormorant Garamond, Syne, DM Mono)
- No frameworks. No build tools. No npm.

---

## ✦ License

© 2025 SCALEEZY. All rights reserved.
