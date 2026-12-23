# consult.mindreeder.com

The one-page Hugo site for [Mindreeder Consulting](https://consult.mindreeder.com).

## Content

| File | Holds |
|---|---|
| `content/_index.md` | Headings and text for the hero, about, services pricing, and contact sections |
| `data/services.yaml` | Service cards |
| `data/social.yaml` | Social links in the nav and footer |
| `hugo.toml` | Site title, and `description` and `formspree_id` under `[params]` |

A service card in `data/services.yaml`:

```yaml
- title: "Service name"
  tagline: "One line under the title."
  description: "A short paragraph."
  bullets:
    - "First item"
    - "Second item"
```

A social link under `items` in `data/social.yaml`:

```yaml
items:
  - name: "instagram"
    url: "https://instagram.com/username"
```

`name` is the file name of an SVG in `assets/icons/`. To add a link, also add its icon there, from [Simple Icons](https://simpleicons.org/). A link with no icon file shows nothing, and the build gives no error.

## Link preview image

`static/og-image.png` comes from `design/og-preview.html`, which holds its own copy of the headline and subheading. After you change either file or that text, run `task og-image`.

## Commands

You need [Hugo](https://gohugo.io/) 0.158 or later and [Task](https://taskfile.dev/). `task og-image` also needs `playwright-cli` and `python3`.

| Command | Does |
|---|---|
| `task` | List the tasks |
| `task dev` | Start the Hugo dev server on port 8000, with drafts |
| `task build` | Build into `public/` |
| `task clean` | Remove build output and caches |
| `task og-image` | Regenerate the link preview image |

## Deploy

A push to `main` deploys the site through Cloudflare Pages, which runs `hugo --minify` and publishes `public/`. The `web-infra` repository manages the Pages settings, including `HUGO_VERSION`.
