# NEW FASHION — social links page

A single static page that holds every account of the salon in one place, so one QR code
printed on the invoice gets a customer to all of them. Hosted on GitHub Pages (free,
permanent, no third-party service that can shut down or start charging).

Live page: https://abdellahelnajar721.github.io/newfashion/

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: styles, icons and the client data block. |
| `logo.jpg` | The salon logo, taken from the salon's own artwork (1080×1080 source, saved at 640×640). |
| `README.md` | This file. |

## Start a page for another client

1. Copy this repository (Settings → *Template repository* is on, so use **Use this template**,
   or fork it) and name it after the client, e.g. `salon-name`.
2. Open `index.html` and edit **only the `CLIENT DATA` block** near the top of the page:
   `nameAr`, `nameEn`, `tagline`, `phones`, `whatsapp`, `address`, `mapsQuery`, `links`.
3. Replace `logo.jpg` with the client's logo (square, black or transparent background works best).
4. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
5. The page is live at `https://abdellahelnajar721.github.io/<repo-name>/`.
6. Generate the QR for that URL and put it on the client's invoices.

Nothing else in the file needs to change. The page has no build step, no dependencies and no
external requests, so it loads in one round trip on a phone.

## Verification notes (17 Dec 2026)

- TikTok `@newfashion612` — resolves, profile name "Newfashion", bio carries the salon address.
- Instagram `nnewfashion_1990` — resolves, profile name "New fashion" (2 followers, no posts yet).
- WhatsApp `+201208827728` — resolves to a WhatsApp chat for that number.
- Facebook — the share link the salon supplied (`facebook.com/share/1Pux98KkbU`) could not be
  resolved without signing in to Facebook, so it is not on the page yet. Add it to `links`
  once the salon's page URL is confirmed.
