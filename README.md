# Merry Christmas, Meg 🎄

A one-page Christmas gift reveal: three wrapped presents that unwrap into vouchers for
the **2027 Athletic Destruction & Recovery Pass**.

1. **The Damage**: Barry's Arlington, First Timer 3 Pack
2. **Upper-Body Rehab**: back massage at Healthy Land Massage
3. **Lower-Body Restoration**: foot reflexology at Happy Feet

Everything is in `index.html`. It's plain HTML, CSS and JS, with no build step.

## Editing

All the content sits at the top of the `<script>` near the end of `index.html`:

- `TO` / `FROM`: names on the card.
- `GIFTS`: one object for each present (nickname, title, details, venue, address, links).

### Adding an Apple Wallet pass

Each gift has a `passUrl`. While it's empty, no Wallet button appears. Set it to a
hosted, **signed** `.pkpass` URL and an "Add to Apple Wallet" button shows up on that
voucher. Signing a pass needs an Apple Developer account, or a pass-builder service.

## Viewing

Open `index.html` in any browser. The live version is published as a Claude artifact.
