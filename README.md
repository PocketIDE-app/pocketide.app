# pocketide.app

The website for PocketIDE™, a coding IDE for Android with an AI assistant that works with the model you choose.

- Live site: https://pocketide.app
- The page is one file, `index.html`. `privacy.html` and `delete-data.html` are linked from its footer and from Google Play,
  `refund-policy.html` from its footer and its Help.
  `CNAME` sets the custom domain for GitHub Pages.
- Contact: help@pocketide.app

## Ads on the page

`index.html` has two labelled ad places (`ad-mid`, `ad-end`). They are out of the page until an ad network id is set:

1. Sign up for Google AdSense with pocketide.app. It gives a publisher id, `ca-pub-` and 16 digits.
2. In `index.html`: put the id in `POCKETIDE_ADS = { pub: "" }` near the end, and add
   `<meta name="google-adsense-account" content="ca-pub-…">` inside `<head>` (AdSense reads it to connect the site).
3. Add a file `ads.txt` beside `index.html` with one line: `google.com, pub-…, DIRECT, f08c47fec0942fa0` (the same 16 digits).
4. After AdSense approves the site, make two display ad units there and put their slot numbers in the two `data-slot=""`
   attributes. Leave Auto ads off, and switch on the consent messages under Privacy & messaging.

## The sponsor line

`pc/sponsor.json` is read by PocketIDE for PC (one line in its status bar) and by this page (a sponsor's line under Support).
Each line has `id`, `kind` ("sponsor" or "house"), `text` (one line, at most 90 characters), `link` (https) and `until`
(yyyy-mm-dd, or empty). A "house" line is PocketIDE's own notice and may only link to pocketide.app; the page shows only
"sponsor" lines. The same file is kept in the app's repository as `desktop/sponsor.json`, where a test checks it.

© 2026 Daniel Joseph Ball. PocketIDE™ and the PocketIDE icon are trademarks of Daniel Joseph Ball. All rights reserved: the
text and design of this site are not open source, and neither is the app.
