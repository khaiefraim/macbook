# Khai's Mac — interactive portfolio

An interactive portfolio for Khai Efraim styled as a Mac / iPad, with a lock
screen, a home screen, draggable windows, and apps (Finder, Mail, Messages,
Browser, Music, Photos, Notes, Calendar, Photo Booth). Mail and Messages send
anonymous notes to Khai.

## Tech
TanStack Start (React 19), Vite, Tailwind CSS 4, lucide-react.

## Run locally
```bash
pnpm install
pnpm run dev
```

## Deploying to Vercel
This project was originally scaffolded for Netlify (Netlify Forms, Netlify's
Image CDN, a Netlify-specific Vite plugin). All of that has been removed:

- Anonymous messages now go through a plain API route,
  `src/routes/api.anonymous-message.ts`, instead of Netlify Forms.
- Images are served directly from `public/` instead of through Netlify's
  Image CDN (see `src/lib/img.ts`).
- The Netlify Vite plugin and `netlify.toml` are gone; there's a minimal
  `vercel.json` instead.

**One real caveat:** this app uses TanStack Start, which the previous build
relied on a Netlify-specific adapter to deploy. There's no verified
Vercel adapter wired up here — Vercel's zero-config Vite detection *may*
run the server portion correctly, but this hasn't been tested against a
real build (no network access was available while finishing this). If the
deploy fails or server rendering doesn't come up, the fastest fix is
running this through [Claude Code](https://claude.com/product/claude-code)
with network access so it can install dependencies, run a real build, and
adjust the TanStack Start → Vercel wiring if needed.

**To receive anonymous messages**, set an environment variable on Vercel:

- `ANONYMOUS_MESSAGE_WEBHOOK_URL` — a URL that accepts a POST with a JSON
  body. A Discord or Slack "incoming webhook" URL both work out of the box
  (the payload includes a `content` field they understand), or point it at
  a service like Formspree/Web3Forms.

Without that variable, the site still works — messages are just logged on
the server instead of delivered anywhere.

## Content
Edit `src/data/content.ts` to change the profile, projects, folders,
documents, notes and calendar events — the UI reads from it and needs no
other changes.

## Assets
The wallpapers (`public/img/wallpaper-hero.svg`, `wallpaper-minimal.svg`)
and all app icons (`src/components/os/icons.tsx`) are original artwork,
not copies of any film still, character design, or OS's icon set.
