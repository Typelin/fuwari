<div align="center">

# Typelin Blog

**Personal tech blog built with Astro, customised from Fuwari.**

[![Site](https://img.shields.io/badge/site-typelin.me-1f6feb)](https://typelin.me)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![Astro 7](https://img.shields.io/badge/Astro-7-bc52ee)
![Svelte 5](https://img.shields.io/badge/Svelte-5-ff3e00)
![Tailwind CSS 3](https://img.shields.io/badge/Tailwind%20CSS-3-38bdf8)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-f38020)

[Live site](https://typelin.me) · [正體中文](README.zh-TW.md) · [Features](#features) · [Getting started](#getting-started)

</div>

![Site preview](public/images/preview.png)

## Overview

The source of [typelin.me](https://typelin.me), a Traditional Chinese blog on AI models, frontend engineering, embedded systems and coursework. It is based on the [Fuwari](https://github.com/saicaca/fuwari) Astro theme and reworked into a three-column layout with collapsible widgets, an edge-hosted view counter and several custom pages.

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Changes from upstream](#changes-from-upstream)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## Features

- **Three-column layout** on 2XL screens, with a sticky table of contents
- **Collapsible sidebar widgets**: profile, categories, tags, calendar, schedule, time and weather
- **Markdown with KaTeX** math and Expressive Code syntax highlighting
- **Full-text search**, reading time, tags and four category pillars
- **Light and dark themes** with an adjustable theme hue
- **Smooth page transitions** powered by Swup
- **Edge view counter** on Cloudflare Workers and D1
- **SEO**: sitemap, RSS feed and `robots.txt`

## Tech stack

| Layer | Implementation |
| --- | --- |
| Framework | Astro 7 |
| Interactive islands | Svelte 5 |
| Styling | Tailwind CSS 3 |
| Page transitions | Swup |
| Code blocks | Expressive Code |
| Math | KaTeX |
| Lint and format | Biome |
| Hosting | Cloudflare Pages |
| View counter | Cloudflare Workers + D1 |

## Getting started

**Prerequisites:** Node.js 22.12+ and pnpm 9 (enabled through Corepack).

```bash
git clone https://github.com/Typelin/fuwari.git
cd fuwari
corepack enable
pnpm install
pnpm dev                      # http://localhost:4321/
```

| Script | Description |
| --- | --- |
| `pnpm dev` | Start the dev server |
| `pnpm build` | Build the static site into `dist/` |
| `pnpm preview` | Serve the production build locally |
| `pnpm type-check` | Run `astro check` |
| `pnpm verify` | Type-check, build and check every internal link in the output |
| `pnpm new-post <slug>` | Create a new post skeleton |
| `pnpm lint` / `pnpm format` | Check or format `src/` with Biome |

## Deployment

The site is deployed by Cloudflare Pages on every push to `main`.

| Setting | Value |
| --- | --- |
| Build command | `pnpm build` |
| Build output directory | `dist` |
| Node.js version | `22.12` or later |

To run your own copy, update `site` in `astro.config.mjs` and `siteConfig`, `profileConfig` and `cfCounterUrl` in `src/config.ts`, then replace the posts in `src/content/posts/`. The view counter is optional and requires a separately deployed Worker with a D1 database.

## Project structure

```text
fuwari/
├── src/
│   ├── components/           # Astro and Svelte components (navbar, search, widgets)
│   │   └── widget/           # Sidebar widgets: profile, categories, tags, TOC, calendar
│   ├── content/posts/        # Blog posts (Markdown)
│   ├── layouts/              # Page layouts
│   ├── pages/                # Routes: posts, archive, about, schedule, friends, RSS
│   ├── plugins/              # Remark and Rehype plugins
│   └── config.ts             # Site configuration
├── public/                   # Static assets, favicons, _headers, _redirects
├── scripts/                  # Authoring, link checking and browser verification scripts
├── docs/maintenance/         # Maintenance notes
└── astro.config.mjs
```

## Changes from upstream

Forked from [Misakimei233/fuwari](https://github.com/Misakimei233/fuwari), which builds on [saicaca/fuwari](https://github.com/saicaca/fuwari) and [afoim/fuwari](https://github.com/afoim/fuwari).

| Area | Upstream | This project |
| --- | --- | --- |
| Language | English | Traditional Chinese (`zh_TW`) |
| Layout | Two columns | Three columns with sticky TOC |
| Sidebar | Always expanded | Collapsible widgets |
| Categories | Free-form | Four pillars: tech, coursework, life, announcements |
| Banner | Enabled | Disabled |
| Background | None | Random background image |
| Analytics | Umami | Self-hosted counter on Cloudflare Workers + D1 |
| Pages | Home, archive, about | Adds schedule, calendar, friends and sponsors |

Other changes include a Discord handle copy button, a mobile back-to-top button, a customised footer and a per-post license notice.

## Acknowledgements

- [saicaca/fuwari](https://github.com/saicaca/fuwari): the original Astro blog theme
- [afoim/fuwari](https://github.com/afoim/fuwari): the approach behind the edge view counter
- [Misakimei233/fuwari](https://github.com/Misakimei233/fuwari): the fork this repository is based on

## License

The code is released under the [MIT License](LICENSE), inherited from the upstream theme. Blog posts and their images under `src/content/` are not covered by the MIT License; they are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), as stated on each post.
