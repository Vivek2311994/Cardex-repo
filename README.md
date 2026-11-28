# Cardex offers feed

Only `offers.json` needs to be in the public repo. **Never commit a keystore, passwords or API keys.**
Turn on two-factor authentication on the GitHub account that owns this repo: anyone who can edit
`offers.json` can change what the app shows.

The app downloads `offers.json` on launch, on refresh, and before the daily 10 AM alert.
It ignores anything past its `expiry` (YYYY-MM-DD), anything for an unknown card or shopping app,
and files bigger than 256 KB.

## Sections

- `offers` – text tips per card: `id, cardId, title, detail, tag, expiry`
- `bankOffers` – a card discount that applies to **every product** on one shopping app
- `deals` – a specific product with its price; may carry its own `cardOffers`

## Card discount fields (`bankOffers` entries and `cardOffers` entries)

| field | meaning |
|---|---|
| `cardId` | one of: `icici_amazon`, `icici_rubyx_mc`, `icici_rubyx_amex`, `sbi_cashback`, `hdfc_times`, `icici_titanium_dc`, `axis_platinum_dc`, `hdfc_platinum_dc` |
| `app` | (`bankOffers` only) `amazon`, `flipkart`, `meesho`, `nykaa`, `myntra` |
| `pct` | percent off, e.g. `10` |
| `cap` | maximum saving from `pct` (0 = no cap) |
| `flat` | flat amount off, added on top of the percent part |
| `minOrder` | the discount applies only if the price is at least this |
| `note` | short text shown in the card ranking |
| `expiry` | optional, YYYY-MM-DD |

Saving = `min(price x pct / 100, cap) + flat`, only when `price >= minOrder`.

## Deal fields

`id, app, product, detail, price (what you pay), mrp (optional list price), expiry, link, cardOffers`

`link` is kept only if it is `https://` and on that shopping app's own domain
(amazon.in, flipkart.com, meesho.com, nykaa.com, myntra.com). Anything else is dropped.

## How the best card is chosen

For each deal the app works out the saving for every card from (1) the deal's `cardOffers`,
(2) matching `bankOffers`, and (3) each card's typical rate (marked "typical rate - verify" in the app).
The best single source per card is used - they are not added together - then cards are ranked.
Always confirm the offer, limits and eligibility at checkout.

Entries whose ids start with `sample-` are placeholders: replace or delete them.
