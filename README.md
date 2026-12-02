# IMZLUO

[![Netlify Status](https://api.netlify.com/api/v1/badges/81c9ef12-92e4-408e-83f3-baea66db5f39/deploy-status)](https://app.netlify.com/sites/optimistic-fermat-10c9ae/deploys)

Source for my personal website, [imzluo.com](https://www.imzluo.com/), built with [Hugo](https://gohugo.io/) and the [Cactus](https://github.com/monkeyWzr/hugo-theme-cactus) theme.

## Getting Started

Requires [Hugo extended](https://gohugo.io/installation/) (the theme compiles SCSS).

```sh
# Clone with the theme submodule
git clone --recurse-submodules https://github.com/zhaoyiluo/IMZLUO.git
cd IMZLUO

# Or, in an existing clone
git submodule update --init

# Preview locally at http://localhost:1313/ (-D includes drafts)
hugo server -D
```

## Writing a Post

```sh
hugo new posts/<category>/<post-name>.md
```

Front matter:

```yaml
---
title: "Post Title"
subtitle: ""
date: 2021-01-01T00:00:00+08:00
lastmod: 2021-01-01T00:00:00+08:00
draft: false
categories: ["C++"]
---
```

Put images in `static/images/<post-name>/` and reference them as `/images/<post-name>/<file>.webp`.

> Posts are currently hidden: they stay reachable at their URLs but are not listed on the site, RSS, or sitemap (see `content/posts/_index.md`). To list them again, remove that file, restore the "Writings" menu entry in `config.toml`, and delete `layouts/index.html`.

## Project Structure

```
.
├── archetypes/      # Template for `hugo new`
├── content/
│   ├── _index.md    # Home page (intro, news, experience)
│   └── posts/       # Blog posts, grouped by category (hidden)
├── layouts/         # Theme overrides (home page)
├── static/
│   ├── css/         # Custom CSS
│   └── images/      # Images used in posts
├── themes/cactus/   # Theme (git submodule)
└── config.toml      # Site configuration
```

## Deployment

Pushes to `main` are built and deployed automatically by Netlify.

## License

[MIT](LICENSE)
