# FontExtractor

A modern landing page for a font extraction web app, built with [Astro](https://astro.build) and [Tailwind CSS v4](https://tailwindcss.com).

## Stack

- **Astro 5** — file-based routing, zero-JS by default
- **Tailwind CSS v4** — via the official `@tailwindcss/vite` plugin
- **Web fonts** — Inter + JetBrains Mono via Google Fonts

## Getting started

```bash
npm install
npm run dev
```

Visit http://localhost:4321.

## Build

```bash
npm run build
npm run preview
```

## Project structure

```
src/
├── components/      # Astro components (Navbar, Hero, Features, …)
├── layouts/         # Layout wrappers
├── pages/           # File-based routes (index.astro)
└── styles/
    └── global.css   # Tailwind import + theme tokens
```

## Customizing

- Theme colors and fonts live in `src/styles/global.css` under `@theme { … }`.
- Each section is its own component under `src/components/`.
- The default export format is OTF/TTF/WOFF/WOFF2 — change in `src/components/Hero.astro`.
