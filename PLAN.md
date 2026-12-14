# Khai's Mac — build plan

1. ✅ Assets: original lock/home wallpapers, profile photo, Photo Booth
   selfie, project photos, original dock/folder icon art — all in `public/`
   or `src/components/os/icons.tsx`. (The real Avengers/Baymax images,
   Apple-style icon PNGs, SF Pro font files, and the literal Apple logo
   that were in the first draft have been removed/replaced — they're not
   ours to redistribute.)
2. ✅ Liquid-glass design system and device frames (phone, iPad
   portrait/landscape, MacBook) in `src/components/os/os.css`.
3. ✅ Content data (profile, projects, folders, documents, notes, calendar,
   music) in `src/data/content.ts`.
4. ✅ Window manager context, draggable windows / full-screen touch sheets.
5. ✅ Apps: Finder, document viewer, Preview, About, Mail + Messages
   (anonymous messages via a generic API route), Photo Booth, Photos,
   Notes, Browser, Music, Calendar.
6. ✅ Home screen component (menu bar, widgets, desktop icons, dock, touch
   home grid).
7. ✅ Lock screen component (`LockScreen.tsx`): original wallpaper, live
   clock, Khai's avatar, drag/swipe-up or tap to unlock, home-indicator
   hint.
8. ✅ Root `Desktop` shell (`Desktop.tsx`): measures screen size, picks
   `desktop` vs `touch` mode, wraps in `OsProvider`, renders device frame +
   lock + `HomeScreen`. Wired into `src/routes/index.tsx`.
9. ✅ Netlify Forms replaced with `src/routes/api.anonymous-message.ts`,
   which forwards to `ANONYMOUS_MESSAGE_WEBHOOK_URL` if set (see README).
10. ⬜ Typecheck, lint, test on phone / iPad / laptop sizes and fix issues,
    and run a real `pnpm install && pnpm run build` — neither was possible
    while finishing this (no network access). Do this before/while
    deploying; Claude Code can do it end-to-end if anything breaks.
