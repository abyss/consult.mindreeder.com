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

`name` is the [Simple Icons](https://simpleicons.org/) slug. The build downloads the icon from jsDelivr, so it needs network access.

## Commands

You need [Hugo](https://gohugo.io/) 0.158 or later and [Task](https://taskfile.dev/).

| Command | Does |
|---|---|
| `task` | List the tasks |
| `task serve` | Start the Hugo dev server, with drafts |
| `hugo --minify` | Build into `public/` |

## Deploy

A push to `main` deploys the site through Cloudflare Pages, which runs `hugo --minify` and publishes `public/`. The `web-infra` repository manages the Pages settings, including `HUGO_VERSION`.
