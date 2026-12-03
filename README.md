# ORBITAL
Vanilla HTML/CSS/JS (native ES Modules) + Supabase (Auth, Postgres + RLS, Realtime, Storage). No build step.

```
orbital/
├── index.html
├── css/   base · layout · navigation · chat · orbital · animations · responsive   (load order matters; responsive last)
├── js/    app · supabase · auth · profile · conversations · chat · realtime · reactions · orbital · state
├── assets/{icons,avatars,backgrounds}/
├── schema.sql
└── README.md
```
Import graph (no cycles): `state` ← `supabase` ← `realtime` ← `reactions` ← `chat` ← `conversations`; `profile` feeds `chat`/`conversations`; `app.js` imports everything and nothing imports it.
`state.js` holds the shared state object and DOM helpers (the one file beyond the requested list; it exists to avoid circular imports).

## Setup
1. Create a Supabase project, then SQL Editor → run `schema.sql`.
2. Authentication → Providers → Email (disable "Confirm email" for quick testing).
3. Put your Project URL and **anon/publishable** key in `js/supabase.js`. Never use the service-role key.

## Run locally
ES modules do not load from `file://`. Serve the folder: `npx serve .` or `python3 -m http.server 8000`.

## Deploy to GitHub Pages
Push to GitHub → Settings → Pages → deploy from branch `main`, folder `/ (root)`. All paths are relative, so it works under `/orbital/`.
Then add `https://<user>.github.io/<repo>/` to Supabase → Authentication → URL Configuration (Site URL + Redirect URLs).

## Known limitations
Latest 50 messages only (no "load older"); not end-to-end encrypted; avatar upload UI and message edit/delete UI not built yet (RLS allows them).

## Design system
Palette: Deep Space `#090A14`, Midnight Navy `#101225`, Dark Violet `#17132C`; accents Electric Purple `#875BFF`, Neon Violet `#A16BFF`, Electric Blue `#43B9FF`, Soft Cyan `#65D9FF`; surfaces are translucent white glass (`.045 / .075 / border .09`). All tokens live in `css/base.css`.
Orbital geometry lives in `css/orbital.css` and the SVG in `index.html` (`#orbitBg`: fixed, `z-index:-1`, `pointer-events:none`). Motion is interaction-driven (`js/orbital.js`, `css/animations.css`) and respects `prefers-reduced-motion`.
Dock: Messages · Contacts · Discover · Profile · Settings · Log out.
