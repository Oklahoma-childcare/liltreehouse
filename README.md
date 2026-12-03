# Lil’ Treehouse Learning Center — Complete Website

A five-page, responsive, self-contained static website concept created using the Oklahoma public Child Care Locator and the user's master sheet. This is an **independent design concept** and is not an official center publication.

## Pages
- Home — `/`
- Age Groups — `/programs/`
- Our Center — `/about/`
- FAQs — `/faq/`
- Contact — `/contact/`

## Start locally (Local + Network access)
```bash
npm run dev
```
The server listens on `0.0.0.0:5173` and prints both your localhost and local-network IPs. On a phone, use the Network URL when connected to the same Wi-Fi; ensure your firewall permits the port.

## Build
```bash
npm run build
```
The deployable static output is generated in `dist/`.

## Vercel
- Framework preset: **Other**
- Build command: `npm run build`
- Output directory: **`dist`** (also defined in `vercel.json`)
- Root directory: folder containing `package.json`

## Logo / graphics
- Original vector treehouse logo concept: `assets/treehouse-mark.svg`
- Original illustration: `assets/treehouse-hero.svg`
- Original leaf illustration: `assets/leaf-path.svg`
- No images are claimed to show the actual center. All illustrations are decorative and included locally.

## Sources and review
- Oklahoma Child Care Locator: https://childcarefind.okdhs.org/providers/K830057781
- Master spreadsheet row 122: use as supplied reference only, corrected against official records where necessary.
- The supplied Wonderland Preschool page is **not used as the provider's website** because the exact business identity cannot be established.
- Please review `UNVERIFIED-ITEMS-AUDIT.md` carefully, including the public licensing and complaint history, before publishing anything.
- No licensed capacity is displayed on public pages.
- No unverified Facebook or Instagram account is linked.
