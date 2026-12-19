# Merry Christmas, Meg 🎄

A one-page Christmas gift reveal: three wrapped presents that unwrap into gift vouchers
from Santa.

1. Barry's Arlington: First Timer 3 Pack
2. Neck and back massage at Healthy Land Massage
3. Foot reflexology at Happy Feet

**Live site:** https://matt-cim.github.io/christmas-meg/ (served by GitHub Pages from `main`, root folder).
Every push to `main` redeploys it within a minute or so.

Everything is in `index.html`. It's plain HTML, CSS and JS, with no build step.

## Editing

All the content sits at the top of the `<script>` near the end of `index.html`:

- `TO` / `FROM`: names on the card.
- `GIFTS`: one object for each present (nickname, title, details, venue, address, links).

## Apple Wallet passes

The three passes are in `passes/` (`barrys.pkpass`, `back.pkpass`, `feet.pkpass`). Each
gift's `passUrl` points at its file on the Pages site, which makes an "Add to Apple Wallet"
button show up on that voucher. If a `passUrl` is empty, the button is hidden.

They were made with the free [WalletWallet](https://walletwallet.alen.ro) tool, which signs
passes with its own certificate, so you don't need an Apple Developer account. To change a
pass, make a new one there and replace the file. The full URLs keep the button working when
the page is also viewed as a Claude artifact.
