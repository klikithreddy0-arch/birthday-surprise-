# Project Hansika — 20th Birthday Surprise Experience

A handcrafted, interactive 5-stage birthday web experience celebrating **Hansika Keerthi's 20th Birthday** on **7 December 2026**, created by **Likith Reddy**.

## Experience Stages
1. **Surprise Envelope** — Layered 3D pastel-pink envelope with tactile press, flap rotation, and card reveal.
2. **Birthday Greeting** — Custom `"20"` celebration crest, staggered typography, and smooth auto-advance with an accessible button alternative.
3. **Interactive Birthday Cake** — Custom SVG 3-tier frosted cake with ignition spark, organic flickering flame, smoke wisp, and canvas confetti burst.
4. **Friendship Memories Gallery** — Polaroid-framed photo showcase with finger-tracking swipe, desktop mouse drag, keyboard arrows, pre-decoded zero-flash image loading, and layered desktop neighbor previews.
5. **Grand Finale** — Framed circular portrait, birthday wish banner, floating SVG balloons, dual-plume canvas confetti, and clean full-state replay.

## Replacing Photos
1. Place memory photos in `public/images/` named `memory-01.jpg`, `memory-02.jpg`, `memory-03.jpg`, etc. (supports `.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`; sorted naturally by number).
2. Place Hansika's finale portrait at `public/images/birthday-person.jpg`.
3. Optionally customize captions, `objectFit`, and `objectPosition` per filename in [`src/config/birthday.ts`](src/config/birthday.ts).
4. Run `npm run generate:assets` (runs automatically before `npm run dev` and `npm run build`).

## Adding Background Music
1. Place an audio file at `public/music/birthday-song.mp3` (also supports `.m4a`, `.ogg`, `.wav`).
2. Music starts automatically on the recipient's first envelope tap and persists seamlessly across all five stages with an unobtrusive mute/unmute toggle. If absent, the site runs cleanly without errors.

## Local Development & Verification
```bash
npm install
npm run dev
```
Other scripts:
- `npm run typecheck` — Strict TypeScript validation
- `npm run lint` — ESLint checks
- `npm test` — Vitest unit & 5-stage integration tests
- `npm run build` — Generates asset manifest and builds `dist/`
- `node scripts/verify-browser.mjs` — Runs Playwright verification across 14 viewports, Chrome & Edge, reduced motion, 4x CPU throttle, screenshots, and recordings

## Privacy Note
Personal photos (`public/images/*.jpg|jpeg|png|webp|avif`), audio (`public/music/*`), and `reference/` are excluded in `.gitignore` to prevent accidental Git publication. Note that if a static build (`dist/`) is ever hosted publicly, any image assets inside it are accessible to anyone who obtains their URLs; `noindex` directives do not act as access control. Keep the experience local unless you explicitly choose to share it privately.
