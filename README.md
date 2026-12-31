# Quiet Journal

A minimal Hugo journal with a muted, low-glare palette and one shared layout.

## Run locally

```sh
hugo server -D
```

## Add a post

```sh
hugo new content posts/my-entry.md
```

## Layout

- `layouts/_default/baseof.html` — shared site shell, header, navigation and footer.
- `layouts/partials/entry-list.html` — shared list markup for homepage and archive.
- `layouts/index.html` — homepage.
- `layouts/_default/list.html` — section/archive pages.
- `layouts/_default/single.html` — individual pages and posts.
- `assets/css/main.css` — complete site styling.

No JavaScript, external fonts, image dependencies or theme framework.
