# 1150 Innovation Center

Leasing microsite for 1150 Broken Sound Parkway NW, Boca Raton.
Twenty industrial flex condominiums for sale. A Leasing Room build.

## Structure

    wrangler.toml      Cloudflare Worker config (static assets only, no server code)
    public/            everything served
      index.html       the whole site: one file, fonts inlined
      assets/          renderings, plans, PDFs, QR code
      assets/mat/      generated finish-selector material tiles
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
- The interior photograph in the Finishes section is from a separate car
  condo project and is captioned as such.
