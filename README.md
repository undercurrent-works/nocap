# $NOCAP site

The whole site is one file, `index.html`: HTML, CSS and JavaScript, with no build step.

- Live at https://www.nocapmeme.fyi. Pushing to `main` deploys it.
- `vercel.json` sets the security headers on Vercel. `_headers` does the same on Cloudflare Pages, ready for a move.
- The page never connects to a wallet. Its trade buttons open Reef (swap) and Handshake (fixed-price offers) with
  $NOCAP already filled in.
- Vesting dates on the page come from the vesting contract `0x432eA11c05cF8aa673c6E312c074584a2DA0E6f1`: start
  19 Sep 2026, 90-day cliff (18 Dec 2026), fully unlocked 19 Sep 2027. What has been withdrawn is read live.

The token, vesting and lock contracts are listed on the page with their addresses.
