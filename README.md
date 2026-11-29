# lowtidecarbon.com

The minimal public business website for Lowtide Carbon: product, pricing, billing policies, contact, Impressum and privacy policy. Plain static HTML, deployed to GitHub Pages by `.github/workflows/pages.yml`.

## Before the first deploy

The workflow refuses to deploy while placeholders remain. To list them:

    grep -n "TODO-PUBLISH" *.html

- `impressum.html`: full legal name, address that can receive legal post, phone number (or remove that line), and USt-IdNr. (or remove that section until it is issued).
- `datenschutz.html`: the same name and address.

Remove each `<!-- TODO-PUBLISH ... -->` comment once its value is filled in.
