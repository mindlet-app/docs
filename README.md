# Documentation Template

[![Built with Starlight](https://astro.badg.es/v2/built-with-starlight/tiny.svg)](https://starlight.astro.build)

A documentation template built with [Astro Starlight](https://starlight.astro.build), ready to deploy on Cloudflare Pages.

## Features

- Astro Starlight documentation framework
- Mermaid diagram support
- Image zoom plugin
- Cloudflare Pages deployment
- Bun package manager

## Getting Started

```bash
# Install dependencies
bun install

# Start dev server
bun dev

# Build for production
bun build

# Preview production build
bun preview
```

## Project Structure

```
.
├── public/
├── src/
│   ├── assets/          # Images and other assets
│   ├── content/
│   │   └── docs/        # Documentation pages (.md / .mdx)
│   └── content.config.ts
├── astro.config.mjs     # Starlight & Astro configuration
├── package.json
└── tsconfig.json
```

## Commands

| Command         | Action                                      |
| :-------------- | :------------------------------------------ |
| `bun install`   | Install dependencies                        |
| `bun dev`       | Start local dev server (`localhost:4321`)    |
| `bun build`     | Production build to `./dist/`               |
| `bun preview`   | Preview the build                           |
| `bun astro ...` | Astro CLI commands (`astro add`, `astro check`) |

## Links

- [Starlight docs](https://starlight.astro.build)
- [Astro docs](https://docs.astro.build)
