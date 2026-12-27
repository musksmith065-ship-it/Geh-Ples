<div align="center">

<img src="assets/logo.png" alt="Geh Ples logo" width="110">

# GEH PLES

**Fen yu ples.** Find your place.

Homes to rent, houses and land to buy, commercial space and furniture across Freetown and the Western Area, Sierra Leone.

[Live site](https://geh-campos-lodge.vercel.app/) · [Alfred Vandi's Tech Hub](https://alfred-vandi-stechhub.vercel.app/)

</div>

---

## About

**Geh Ples** is Krio for "get a place". It is a property platform where people in Freetown search for places to rent or buy, and where owners, agents and companies list what they offer. Listings that have been confirmed with the owner or company carry a **Verified** badge.

The platform is founded by **Alfred Vandi** and is a product of **Alfred Vandi's Tech Hub**. The **Geh Ples Studio** service builds websites for property, land and furniture businesses that currently sell only through social media.

## Features

- Search and filter by rent or buy, type, area, currency and maximum price, with sorting, "verified only" and "saved only"
- Listing pop-up with photo gallery, full-screen viewer, features list, copy-link button, enquiry form and WhatsApp button
- Save favourites with a live counter
- Partners page for companies, agents and owners, and Studio page for website services
- Contact form that emails the team (retry, backup provider, WhatsApp and email fallback)
- Validated forms with inline errors and a password-strength meter
- Account system (browser-based demonstration) and an Admin area that prepares listing code
- Open-now indicator, FAQ, scam red flags, responsive black editorial design
- No frameworks, no build step: one `index.html`

## Project structure

```text
├── index.html        # The whole site (HTML, CSS and JavaScript)
├── assets/
│   ├── logo.png, favicon.png
│   ├── alfred-portrait.jpg, alfred-full.jpg
│   └── listings/<ID>/1.jpg to 4.jpg   # listing photos (add when publishing)
├── robots.txt, sitemap.xml, vercel.json
├── googled47dfc3ccda821e2.html        # Google Search Console verification
├── LICENSE
└── README.md
```

## Run locally

```bash
git clone https://github.com/musksmith065-ship-it/geh-campos-lodge.git
cd geh-campos-lodge
python -m http.server 8000   # then open http://localhost:8000
```

Open the browser console and run `GPL.selfTest()` to run the built-in automated checks.

## Configuration

Search `index.html` for these names:

| Setting | Name |
|---|---|
| Contact email and WhatsApp numbers | `CONTACT`, `MAIL_TO` |
| Active hours (minutes after midnight, UTC) | `HOURS` |
| Areas, property types, features | `AREAS`, `TYPES`, `FEATURES` |
| FAQ | `FAQ` |
| Backup email provider key (public by design) | `WEB3FORMS_KEY` |
| Admin access code hash | `ADMIN` (`h`) |

## Adding a listing

1. Sign in on **Account → Admin** and complete the **Create a listing** form (tick *Mark as Verified* only after the checks).
2. Copy the generated listing code.
3. Add the photos as `assets/listings/<ID>/1.jpg` to `4.jpg`.
4. Paste the code into the `LIVE` array in `index.html` and commit. The site updates within a minute.

Owner contact details are never included in the public listing code.

## Deployment

Static site, so no build command or environment variables are needed. On **Vercel**: import the repository, framework preset *Other*, leave build settings empty. Every push to `main` redeploys.

## Security notes

This is a front-end site with no server or database. Accounts and the Admin area run in the browser: passwords and the admin code are stored only as salted or plain SHA-256 hashes, and browser storage can be edited by the visitor. They are suitable for a demonstration and for preparing listings, not for protecting sensitive data. A production version should use a real backend with authentication (for example Supabase). The admin access code is never stored in this repository.

## Roadmap

- Database and secure authentication (Supabase) so partners can manage their own listings
- Real listings with photos from partner companies
- Custom domain
- Map view and neighbourhood pages
- Instagram, Facebook and TikTok integration for partner listings

## Contact

**Email:** musksmith065@gmail.com  
**WhatsApp:** +232 72 453619 · +232 73 570802 · +232 79 151473  
**Hours:** Monday to Sunday, 10:00am to 5:30pm

&copy; 2026 Geh Ples. A product of Alfred Vandi's Tech Hub. All rights reserved.
