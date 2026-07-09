# Nano Banana 🍌 — Scrollytelling Juice Site

A cinematic, scroll-driven storefront for three cold-pressed juice flavors — Cream Mango,
Dutch Chocolate, and Ruby Pomegranate — built with Next.js 14 (App Router), TypeScript,
Tailwind CSS, and Framer Motion.

## What it does

- **Scroll-scrubbed bottle animation** — each flavor has its own real image sequence
  (extracted from your uploaded zips) painted frame-by-frame onto a `<canvas>` as you scroll,
  like a cinemagraph you control.
- **Kinetic text overlays** that fade/slide in and out in sync with the same scroll progress.
- **Flavor switching** three ways: fixed left/right arrows, the bottom pill menu, or the
  "Continue the Journey" CTA at the end of each flavor's page — all animated with
  `AnimatePresence`.
- **Details, Freshness, and Buy Now sections** per flavor, with real stats and copy.
- Fully responsive, keyboard-accessible controls, static-export ready for Netlify/Vercel.

## Getting started

```bash
npm install
npm run dev
```

Visit `http://localhost:3000`.

## Build for static hosting (e.g. Netlify Drop)

```bash
npm run build
```

This produces a static `out/` folder (thanks to `output: 'export'` in `next.config.mjs`)
you can drag-and-drop onto Netlify, or host on any static file server.

> Note: the first build needs internet access once, to fetch the "Outfit" font from Google
> Fonts via `next/font/google`. After that it's cached locally by Next.js.

## Project structure

```
app/
  layout.tsx        — root layout, loads the Outfit font
  page.tsx           — orchestrates flavor state, transitions, nav controls
  globals.css        — global styles, custom scrollbar/selection, grain overlay
components/
  Navbar.tsx
  Footer.tsx
  ProductBottleScroll.tsx    — the canvas scroll-scrub engine
  ProductTextOverlays.tsx    — scroll-linked text reveals
  ProductDetails.tsx
  FreshnessSection.tsx
  BuyNowSection.tsx
data/
  products.ts        — all copy, pricing, gradients, and frame metadata
public/images/{mango,chocolate,pomegranate}/1.jpg ... N.jpg
```

## Adding/replacing flavor frames

Each product in `data/products.ts` has a `folderPath`, `frameCount`, and `frameExt`.
Drop sequentially-numbered frames (`1.jpg`, `2.jpg`, ...) into `public/images/<folder>/`
and update `frameCount` to match. The canvas engine reads these values directly, so frame
counts don't need to match across flavors (mango & pomegranate ship with 101 frames,
chocolate with 91 — matching what was in your source zips).
