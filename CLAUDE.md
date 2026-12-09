# Easy Chat Maker — project notes for Claude

## Workflow rules (user preference — keep it simple)

- The user runs the app on Windows by double-clicking `Run App.bat`, which does
  `git checkout main && git pull origin main` and then `npm run dev`.
- Because of that, **finished work must always end up on `main`**: after the
  user approves a change, merge the working branch into `main` (fast-forward
  when possible) and push, so `Run App.bat` picks it up with no extra steps.
- Never ask the user to edit `Run App.bat`, switch branches, or run git
  commands manually — they want the simple approach: pull `main`, double-click,
  done.
- `Send Photos.bat` is also part of the user's local workflow; don't break or
  rename either .bat file.

## Environment quirks

- In the remote/cloud container, install dependencies with
  `npm install --ignore-scripts` — the `ffmpeg-static` postinstall download is
  blocked by the proxy (403). ffmpeg is only needed for local video export on
  the user's machine, not for the dev server.
- Start the dev server with `npm run dev` (Astro, port 4321). The Astro config
  already binds all interfaces and allows forwarded hosts.
- Set the git identity before committing:
  `git config user.email noreply@anthropic.com && git config user.name Claude`.

## Deployment (live site)

- Production site: **https://easychatmaker.com** (+ www), served by a
  Cloudflare **Worker** with static assets (`wrangler.jsonc` points at
  `dist/`). Preview URL: easy-chat-maker.silverhexagon-co.workers.dev.
- Deploys automatically on every push to `main` (Cloudflare Workers Builds,
  GitHub integration; build `npm run build`, deploy `npx wrangler deploy`).
  So pushing to `main` updates BOTH the user's local Run App.bat workflow and
  the live website.
- Domain registered at GoDaddy; DNS + nameservers on Cloudflare (free plan).
- Note: this remote container's network policy blocks requests to
  workers.dev / easychatmaker.com, so live-site checks must be done by the
  user in their browser.
- SEO: sitemap auto-generates at build (`@astrojs/sitemap` pinned to 3.2.1
  for Astro 4 — newer versions crash the build). robots.txt points to
  /sitemap-index.xml and disallows /render/. Site is registered in Google
  Search Console with the sitemap submitted (July 2026). Keep H1 wording
  ("chat stories") separate from title/meta wording ("chat mockup", "fake
  chat generator") — intentional split to cover both keyword families.
- Analytics: GA4 tag G-2GLC7YPJLK in Layout.astro, production builds only
  (dev/local sessions are not tracked). Verified working July 2026.
- Editor funnel events live in `src/lib/track.ts` and go to **two** sinks:
  GA4 (segmentable by channel/country/device — prod only) and the Worker's
  Durable Object counter at `/api/event`, which backs `/stats`. Only
  `export_completed` hits the Worker, and its payload shape (`{format,
  platform}`) must stay as-is or the historical `/stats` counters stop being
  comparable. Funnel: `editor_opened` → `template_loaded` → `chat_generated`
  → `consent_accepted` → `export_started` → `export_completed` /
  `export_failed`. Mark `export_completed` as a key event in the GA4 UI.

## Project shape

- Astro 4 + React + Tailwind. Landing page: `src/pages/index.astro` (folds:
  hero, how-it-works, use-cases, platforms, why, faq — header anchor links
  scroll to them). Editor app: `src/pages/editor.astro` →
  `src/components/editor/ChatEditorApp.tsx`.
- Texting-story editor (beta): `src/pages/story-editor.astro` renders the
  same `ChatEditorApp` with `mode="story"`. The store (`editorStore.ts`) is
  configured per page (`configureEditorStore`) and keeps a separate
  localStorage key per mode (`ecm:v1:project` vs `ecm:v1:story-project`);
  `normalizeForMode` forces story on/off, dark theme and a story platform.
  **Currently hidden (Dec 2026):** entry points removed, page still live by
  direct URL. To re-enable, restore the "Texting Story (beta)" card in
  `ScriptPanel.tsx` (under the pre-made scripts, `!isStory`) and point back to
  `/story-editor`: the `index.astro` "Chat stories & memes" tour link and the
  `ctaHref` of `/texting-story-maker` + `/chat-story-video-maker` (now `/editor`).
- Per-message voice tone (story mode only): `TextMessage.tone`, set from the
  🎭 button in a bubble's hover strip (`src/components/chat/ToneControl.tsx`)
  or a `Tone: sad` script line. Kokoro has no emotion control, so a tone is
  approximated (`src/lib/story/tones.ts`): speed multiplier + punctuation
  hints at generation, then an offline Web Audio pass (`src/lib/tts/toneFx.ts`)
  for pitch/gain/filters. Preview and export use the same processed clip.
