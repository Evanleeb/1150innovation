# 1150 Innovation Center

Leasing microsite for 1150 Broken Sound Parkway NW, Boca Raton.
Twenty light industrial suites for lease, with a suite picker, a letter of intent builder
and a lease to own option. A Leasing Room build.

## Structure

    wrangler.toml      Cloudflare Worker config (static assets only, no server code)
    public/            everything served
      index.html       the whole site: one file, fonts inlined
      assets/          renderings, plans, PDFs, QR code
      _headers         cache policy
      robots.txt

## Deploy

Pushes to `main` deploy automatically through Cloudflare Workers Builds.

Manual deploy:

    npx wrangler deploy

## Notes

- `index.html` is self-contained. Fonts are embedded; only the Google Maps
  embed in the Location section calls out to the network.
- The QR code in `assets/qr.png` and the `og:` / `canonical` tags in
  `index.html` are hardcoded to the live URL. Both must be updated together
  if the domain changes.
- Lease terms (rent, term, escalations, purchase price) are constants at the top of
  the script in `index.html`: RENT, ESC, TERM, PRICE. Suite areas are in ROW.
- The LOI is produced in the browser. Nothing is stored or sent to a server.
