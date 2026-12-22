# Biswal Labs website

The public website of Biswal Labs: https://biswallabs.github.io

## Changing `site.css`

Phones keep the old style file for some minutes, and a new page with the old styles looks broken.
After every change to `site.css`, run this before committing, so the pages ask for the new file:

```sh
sed -i "s#/site.css?v=[^\"]*#/site.css?v=$(sha1sum site.css | cut -c1-8)#" index.html seaguard/index.html 404.html
```
