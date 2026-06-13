# linen

A warm, editorial [Zola](https://www.getzola.org) theme for blogs, studios, and personal sites.

## Features

- Homepage with hero, services list, and contact CTA (all front-matter driven)
- Blog section with paginated list, tags taxonomy, and Atom feed
- Static pages: about, services, contact
- Bilingual (zh / en) via Zola's `[languages]` config
- Light / dark mode (system preference + user toggle via `localStorage`)
- Warm neutral palette (`#faf9f7` background, single deep navy accent)
- Syntax highlighting support via Zola's built-in highlighter
- No external fonts; system font stack throughout

## Requirements

Zola ≥ 0.18.0

## Installation

Add as a git submodule:

```bash
git submodule add https://github.com/your-org/linen themes/linen
```

Set `theme = "linen"` in your `config.toml` / `zola.toml`.

## Templates

| Template                 | Used for                    |
| ------------------------ | --------------------------- |
| `base.html`            | Global layout, nav, footer  |
| `index.html`           | Homepage                    |
| `section.html`         | Blog listing                |
| `page.html`            | Blog posts and static pages |
| `taxonomy_list.html`   | Tag index                   |
| `taxonomy_single.html` | Posts under a tag           |
| `404.html`             | Not-found page              |

## Homepage front matter

`content/_index.md` controls the homepage sections via `[extra]`:

```toml
[extra]
hero_title    = "Studio Name"
hero_subtitle = "One-line pitch."
hero_cta      = "Our services"
hero_cta_url  = "/services/"

[[extra.services]]
number = "01"
title  = "Service name"
desc   = "Short description."

[extra.contact_cta]
heading = "Start a conversation"
text    = "Optional supporting sentence."
label   = "Get in touch"
url     = "/contact/"
```

All homepage sections are optional — omit any block to hide it.

## Example `config.toml`

```toml
base_url         = "https://example.com"
title            = "Site Title"
default_language = "zh"
compile_sass     = true
theme            = "linen"

[[taxonomies]]
name        = "tags"
feed        = true
paginate_by = 20

[languages.en]
title = "Site Title"

[[languages.en.taxonomies]]
name        = "tags"
feed        = true
paginate_by = 20
```

See `example-content/` for a full bilingual content structure.

## License

MIT
