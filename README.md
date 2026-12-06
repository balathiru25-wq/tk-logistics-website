# T.K Logistics — Company Website

Corporate website for **T.K Logistics**, a licensed customs broker and freight forwarder based in Chennai, India (Customs Broker Licence R98/2010).

**Live site:** https://tk-logistics-website.vercel.app

## Features

- **Multi-page site**: Home, About, Services (overview + one page per service), Industries, Network, Contact
- **Request a Quote**: 6-step form with per-step validation, service-specific fields and a review screen before sending
- **Contact form** with optional shipment details
- **Email delivery through Formspree**: loading, success and error states, duplicate-submission guard, spam honeypot; success is shown only after Formspree confirms
- **Central content config**: all company details live in one file (`src/config/site.ts`)
- **Brand theme** taken from the company logo (navy and sky blue)
- **Animated hero**: seeded canvas route animation that pauses off-screen and in background tabs
- **Accessibility**: `prefers-reduced-motion` respected everywhere, skip link, labelled form fields
- **Responsive** layouts for phone, tablet and desktop

## Tech stack

| Area | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| UI | React 19, TypeScript 5 |
| Styling | Tailwind CSS v4 |
| Icons | lucide-react |
| Forms | Formspree (`@formspree/core`) |
| Hosting | Vercel |

## Project structure

```
src/
  app/                 Pages (App Router): /, /about, /services, /services/[slug],
                       /industries, /network, /contact, /quote
  components/          Header, Footer, Logo, HeroCanvas, shared page blocks
  components/forms/    QuoteForm, ContactForm, form fields
  config/site.ts       All company content: details, services, industries, network
  lib/formspree.ts     Formspree submission logic
public/images/         Logo, photos and industry illustrations
content/               Notes collected while writing the site content
```

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3000
```

Production build:

```bash
npm run build
npm start
```

## Environment variables

Copy `.env.example` to `.env.local`. Never commit `.env.local`.

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_FORMSPREE_ENDPOINT` | Formspree form endpoint (`https://formspree.io/f/<id>`) used by the Quote and Contact forms |
| `NEXT_PUBLIC_FORMSPREE_CONTACT_ENDPOINT` | Optional separate endpoint for the Contact form |
| `NEXT_PUBLIC_COMPANY_EMAIL` | Optional company email shown on the site |

Without an endpoint the forms show a "not configured" notice instead of sending.

## Deployment

The repository is connected to Vercel. Every push to `main` deploys to production automatically. Add the environment variables above under **Vercel → Project → Settings → Environment Variables**.

## Editing content

Company details, services, industries, network locations, owners and statistics are all in `src/config/site.ts`. Images go in `public/images/`.

---

© T.K Logistics. All rights reserved.
