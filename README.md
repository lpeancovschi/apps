# Apps

Privacy policies and support pages for my apps, served by GitHub Pages at
https://lpeancovschi.github.io/apps/

Publish or update a policy:

```sh
bin/publish-policy <slug> "<App name>" path/to/privacy-policy.md
```

It checks the text, commits, pushes and waits until the page is live at
`https://lpeancovschi.github.io/apps/<slug>/privacy-policy`. The support page is
`https://lpeancovschi.github.io/apps/<slug>/`.

Never rename a slug once a store or an app links to it. This repository is
public, so commit nothing private.
