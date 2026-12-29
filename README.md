# One product, one page

A sales page in Arabic for a single product. Each order lands in a Google Sheet.

<img src=".github/assets/poster.svg" width="100%" alt="One product, one page. A sales page in Arabic for a single product. Each order lands in a Google Sheet. The buyer picks an offer and a colour. They leave a name, a phone number, a wilaya and a commune. The order is written as a new row in the sheet, ready to call back.">

## How it works

1. The buyer picks an offer and a colour.
2. They leave a name, a phone number, a wilaya and a commune.
3. The order is written as a new row in the sheet, ready to call back.

## What is inside

- Right-to-left page made for phones
- Delivery price by wilaya
- Unfinished forms are kept too, so they can be followed up
- Small admin: offers, delivery prices, photos, settings
- Ad measurement from the server (Meta Conversions API)

## Good to know

The settings for the sheet are described in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Run it

```bash
npm install
cp .env.example .env      # then fill it in
npm run dev
npm test
```

These commands come from the project files. They have not been tested again for this page.

## Built with

Next.js, Google Sheets API, Vitest, Tailwind CSS.

---

Made by [Selma Haci](https://github.com/selmahacii).
