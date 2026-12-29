# BJ International Listing — Policy & OAuth Redirect Pages

Static GitHub Pages site for the eBay Developer Program `RuName` (`BJ International Listing`) OAuth configuration.

## Files

- `index.html` — hub linking to the pages below
- `privacy.html` — Privacy Policy (Effective Date: December 29, 2026)
- `accepted.html` — Auth Accepted URL (Korean + English; browser-only, nothing is transmitted)
- `declined.html` — Auth Declined URL (Korean + English)
- `.nojekyll` — serve files as-is without Jekyll processing

## Notes

- No external scripts, fonts, CDNs, analytics, cookies, or trackers. Every page is self-contained HTML + inline CSS.
- `accepted.html` only inspects `window.location.search` in the operator's browser and copies `window.location.href` to the clipboard on button click. It never sends data over the network and never renders the authorization code.
- Contact: BJ International · eBay seller account `samsungsolar` · safeeverkorea@gmail.com
