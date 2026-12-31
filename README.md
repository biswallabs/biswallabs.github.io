# SeaGuard Firewall website

The public website of SeaGuard Firewall, a product of Biswal Labs: https://biswallabs.github.io

- Main name (owner, Dec 31, 2026): SeaGuard Firewall. "A product of Biswal Labs" stands at the end of every page.
- The home page is the SeaGuard page. `/seaguard/` only leads there (old links).
- Play Console uses this site as the website of Biswal Labs: keep the studio's name, place and email on it, and keep the `google-site-verification` line in `index.html`.

## Changing `site.css`

Phones keep the old style file for some minutes, and a new page with the old styles looks broken.
After every change to `site.css`, run this before committing, so the pages ask for the new file:

```sh
sed -i "s#/site.css?v=[^\"]*#/site.css?v=$(sha1sum site.css | cut -c1-8)#" index.html */index.html 404.html
```
