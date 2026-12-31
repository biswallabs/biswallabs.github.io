# SeaGuard Firewall website

The public website of SeaGuard Firewall, a product of Biswal Labs: https://seaguardfirewall.com

- Main name (owner, Dec 31, 2026): SeaGuard Firewall. "A product of Biswal Labs" stands at the end of every page.
- The home page is the SeaGuard page. `/seaguard/` only leads there (old links).
- Play Console uses this site as the website of Biswal Labs: keep the studio's name, place and email on it, and keep the `google-site-verification` line in `index.html`.

## Changing `site.css`

Phones keep the old style file for some minutes, and a new page with the old styles looks broken.
After every change to `site.css`, run this before committing, so the pages ask for the new file:

```sh
sed -i "s#/site.css?v=[^\"]*#/site.css?v=$(sha1sum site.css | cut -c1-8)#" index.html */index.html 404.html
```

## The address

- `seaguardfirewall.com`, bought at Hostinger on Dec 31, 2026 (one year; renew it before Dec 31, 2027).
- The file `CNAME` tells GitHub Pages the address: never delete it.
- DNS at Hostinger: four `A` records for `@` (185.199.108.153 to 185.199.111.153), `CNAME` `www` to `biswallabs.github.io`,
  the `TXT` record `_github-pages-challenge-biswallabs` (GitHub's proof of ownership) and Hostinger's `MX` records (email).
- `support@seaguardfirewall.com` is a mailbox at Hostinger; its mail is also forwarded to the owner's Gmail. It stops when the domain or the email plan ends.
- `biswallabs.github.io` and `www.seaguardfirewall.com` lead to `seaguardfirewall.com`.
- `google8e184fadfc68645f.html` is Google's proof for Search Console: never delete or change it.

## The privacy policy

- `privacy/index.html` holds the official policy of SeaGuard Firewall: the app and Google Play link to `https://seaguardfirewall.com/privacy/`. Never move or remove this page.
- The text between the two `policy` comments is written by the app repo: `python3 tools/privacy_site.py ../biswallabs.github.io ../seaguard-privacy`. Change the policy in the app first, then run it; do not edit it here.

## The SeaGuard logo

- The shield is the app's own icon (three waves, thin orange edge). Its one source is `tools/icon/icon.py` in the app repo: never draw a simpler one here.
- It is in `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `android-chrome-512.png`, `img/seaguard-logo.svg` and `img/share.jpg`. Change all of them together.
