# Apps

Landing pages, privacy policies and support pages for my apps, served by GitHub Pages at
https://leobuilds.app/

Publish or update a policy:

```sh
bin/publish-policy <slug> "<App name>" path/to/privacy-policy.md
```

It checks the text, commits, pushes and waits until the page is live at
`https://leobuilds.app/<slug>/privacy-policy`. The support page is
`https://leobuilds.app/<slug>/`.

Never rename a slug once a store or an app links to it. This repository is
public, so commit nothing private.

## Add an app

1. Add an entry to `_data/apps.yml`. The comment at the top explains the fields.
2. Put its pictures in `assets/apps/<slug>/`: `icon.webp` (256 px), then `1.webp`,
   `2.webp` and so on, in the order of the store page.
3. Put a 1200 x 630 sharing picture at `assets/og/<slug>.jpg`.
4. Create `<slug>/index.md`, or let `bin/publish-policy` create it.

The home page, the app's own page and the site map pick up the entry. An app
without an entry gets a short support page.
