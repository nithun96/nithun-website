# nithun.no — Personal Website

Personal website for Nithun Manoharan. Built as a hobby project to learn modern frontend development and establish a personal presence online. Live at [nithun.no](https://nithun.no).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 19 + Vite 8 |
| Styling | Tailwind CSS v4 |
| Routing | React Router v7 |
| Internationalisation | react-i18next |
| Fonts | DM Sans, self-hosted |
| Hosting | Hetzner VPS (Nginx + SSL) |

---

## Project Structure

```
nithun-website/
├── index.html                      # Entry point — homepage meta, Open Graph, JSON-LD schema, dark mode init
├── vite.config.js                  # Vite config — React plugin, Tailwind plugin, build date injection
├── nginx/
│   └── nithun-website              # Nginx site config — copied to the server on every deploy
├── scripts/
│   ├── generate-sitemap.js         # Auto-generates public/sitemap.xml at build time
│   ├── build-sw.js                 # After prerender: writes dist/sw.js (Silence offline) with the files to save
│   ├── check-site.js               # Last build step: stops the build if translations, pages, file paths or JSON-LD drift out of step
├── public/
│   ├── favicon.svg                 # Custom NM favicon
│   ├── robots.txt                  # Allows all crawlers, points to the sitemap
│   ├── sitemap.xml                 # Generated at build time — not committed (gitignored)
│   ├── fonts/                      # Self-hosted DM Sans WOFF2 files
│   └── images/                     # og-nithun.jpg (1200×630 link-preview crop of the archway portrait) + about/ (About page and hero photos) + writing/ (photos in posts, one folder per slug, noindex)
└── src/
    ├── main.jsx                    # Bootstrap — i18n init + the routes (data router, lazy pages)
    ├── App.jsx                     # Root layout — Navbar, page outlet, Footer, scroll restoration
    ├── i18n.js                     # i18next config — EN/NO, language detection, keeps <html lang> in sync
    ├── sw.js                       # Service worker template — lets Silence work offline (built by scripts/build-sw.js)
    ├── styles/
    │   └── global.css              # Tailwind import, fonts, design tokens, all component classes (`.shell` aligns top bar, pages and footer)
    ├── components/
    │   ├── Navbar.jsx              # Top bar — wordmark, section links, language + theme pills
    │   ├── Footer.jsx              # LinkedIn, GitHub, Instagram, Play (play.nithun.no), build date, ©
    │   ├── PyreMark.jsx            # Pyre triangle logo (SVG)
    │   ├── ReadWithSound.jsx       # "Read with" row under a post's title: plays a Silence sound while reading
    │   ├── YourSound.jsx           # Silence's "Your sound": tone slider, Match my tinnitus dialog, Focus on my pitch
    │   ├── PitchGuide.jsx          # Match my tinnitus, step by step (shown the first time)
    │   └── OctaveOptions.jsx       # The octave check's options (used by the slider and the guide)
    ├── sections/
    │   └── Hero.jsx                # Home page — contents page: name, standfirst, 4 numbered section rows
    ├── pages/
    │   ├── AboutPage.jsx           # /about — heading, bio beside portraits, travel photos, Instagram link
    │   ├── ShelfPage.jsx           # /shelf — bookcase of real and drawn spines (Games/TV hidden for now)
    │   ├── SilencePage.jsx         # /silence — sound rows, player band, Your sound, hearing charities
    │   ├── SilencePrivacyPage.jsx  # /silence/privacy — privacy policy for Silence (website + iOS app)
    │   ├── SilenceSupportPage.jsx  # /silence/support — help and contact for Silence (website + iOS app)
    │   ├── WritingPage.jsx         # /writing — heading, posts as rows, RSS line
    │   ├── WritingPostPage.jsx     # /writing/:slug — individual post renderer
    │   └── NotFoundPage.jsx        # Any unknown URL — "page not found", marked noindex
    ├── audio/
    │   ├── noisePlayer.js          # Silence player — makes the sound live (Web Audio), shared EQ, matching tone
    │   ├── yourSound.js            # Your sound — tone/pitch settings, their maths, kept in localStorage
    │   └── noiseRecipes.js         # The four sounds as recipes, levelled to the same loudness
    ├── data/
    │   ├── shelf.json              # Shelf content — 58 books, 50 games, 8 TV entries
    │   ├── bookCovers.json         # Pre-fetched cover URLs (generated — see CLAUDE.md)
    │   ├── bookCoversOverride.json # Manual cover fixes
    │   └── charities.json          # Charity links shown on Silence page
    ├── lib/
    │   ├── parseFrontmatter.js     # Parses YAML frontmatter from .md writing files
    │   ├── parseFootnotes.js       # Parses [^N: type: text] footnote syntax from post body
    │   ├── markdownPost.js         # Build time: turns a post's Markdown into a ready-made tree
    │   └── usePageMeta.js          # Sets title, description, canonical and Open Graph tags per page
    ├── utils/
    │   └── bookCovers.js           # Looks up a book's cover in bookCovers.json
    ├── writing/
    │   └── *.md                    # Writing posts — YAML frontmatter + markdown body
    └── locales/
        ├── en/translation.json     # English strings
        └── no/translation.json     # Norwegian strings
```

---

## Pages & Routes

| Route | Component | Description |
|---|---|---|
| `/` | `Hero` | Home — contents page: name, standfirst, numbered section rows |
| `/writing` | `WritingPage` | List of writing posts |
| `/writing/:slug` | `WritingPostPage` | Individual writing post |
| `/silence` | `SilencePage` | Tinnitus noise tool |
| `/silence/privacy` | `SilencePrivacyPage` | Privacy policy for Silence; the iOS app and App Store Connect link here |
| `/silence/support` | `SilenceSupportPage` | Support for Silence: contact email and Q&A; App Store Connect's Support URL |
| `/shelf` | `ShelfPage` | Bookcase of recommended books |
| `/about` | `AboutPage` | Bio and photography |
| `/books` | → `/shelf` | Redirect |
| anything else | `NotFoundPage` | Page not found (noindex) |

### Old addresses

| URL | What |
|---|---|
| `/lab/act-natural/` | **Act Natural** moved to its own repo, [github.com/nithun96/act-natural](https://github.com/nithun96/act-natural), and lives at [play.nithun.no/act-natural/](https://play.nithun.no/act-natural/). The old address redirects there (Nginx). |

---

## How It Fits Together

### Startup (`main.jsx`)
React mounts into `<div id="root">` in `index.html`. `i18n.js` is imported first to initialise language detection. The routes are defined here with `createBrowserRouter` (a React Router "data router"): every page except Home is a `lazy` route, loaded before the switch, so links with `viewTransition` can cross-fade between pages without flashing an empty page.

### Layout (`App.jsx`)
Every page shares: `Navbar` (top bar with links to the four sections), `<main>` with the page (`<Outlet />`), and `Footer`. `<ScrollRestoration />` starts each new page at the top and returns you to your place on Back. A translated skip-to-content link is the first element in the page (visible on keyboard focus), and `<main>` can take focus so the skip lands correctly. All three use the `.shell` container class from `global.css` so their edges line up.

### Theme and language (`Navbar.jsx`)
The theme pill toggles a `.dark` class on `<html>`; the preference is saved in `localStorage` and restored before React boots via an inline script in `index.html` (prevents a flash of the wrong theme). The language pill calls `i18n.changeLanguage()`. `i18n.js` keeps `<html lang>` in sync with the active language, both on first load and whenever it changes.

### Home page (`Hero.jsx`)
A "contents page": the name as a large two-line `<h1>` (surname in purple), a standfirst (Pyre link, role, location, intro with a purple drop cap, headshot), then four numbered rows for Writing, Silence, Shelf and About (order and colours in `lib/sections.js`). Hovering or focusing a row fills it with the section's colour. Each row has a thumbnail that is always visible: the newest post's `thumbnail`, a real brown-noise player for Silence, the Shelf artwork, and the flower-field photo. A donation nudge closes the page.

### Shelf (`ShelfPage.jsx`)
A bookcase of the books Nithun recommends: one plank per series, labelled underneath. Books photographed on his own shelves show their real spine (`data/bookSpines.json`, images in `public/images/shelf/spines/`); the rest get a drawn spine. Tapping a spine lifts it and opens a panel with its title, author and series position; for drawn spines the panel shows the front cover from `bookCovers.json` (loaded from Open Library). Escape or "Put it back" closes it. Games and TV are hidden until they have cover art. Spine and cover art is kept out of Google Images (`noimageindex` tag, and `noindex` on the image files).

### About (`AboutPage.jsx`)
A large "About / Nithun Manoharan" heading, then the bio (linking Pyre, Writing, Silence and Shelf; first paragraph as a serif lead) beside two photos of Nithun with a caption, six travel photos with translated locations, and an Instagram link. Every photo has smaller copies (`-sm`, `-600`, `-700`) and `srcset`, so phones and laptops download only the size they need. Photos are © Nithun Manoharan, like everything else on the site.

### Silence (`SilencePage.jsx`)
Sound tool for tinnitus and sleep: four large sound rows (brown noise, pink noise, rain, ocean) that fill green while playing, a player band with a play/pause button, sleep timer countdown (30/60/90 min, 60-second fade-out) and volume, and hearing charity rows. The volume slider works everywhere, iPhone included. A short "How to use it" section (volume, sleep, phone) sits between the player and the charities; its volume tip follows Tinnitus UK's sound therapy leaflet, which it links to.

**Your sound** (`components/YourSound.jsx`, the same feature and wording as the iOS app) sits between the player band and "How to use it". A **Tone** slider tilts the sound from Darker to Brighter. **Match my tinnitus** opens a dialog where you choose the **sound to compare**: a quiet sine **Tone** or a **Hiss** (white noise through a band-pass one-third of an octave wide, centred on the pitch, made as loud as the tone at the same setting). Then a pitch slider (250 Hz–12 kHz, log scale) with one-semitone − and + buttons, and a volume slider that always starts at −50 dBFS and can't go above −20 dBFS. These limits live in `shared/silence-pitch-spec.json`, which the iOS app reads too (one source of truth; checked by `scripts/test-pitch-spec.mjs`). Playing stops any sound; closing the dialog (Cancel, Escape) stops it. **Use this pitch** leads to a short octave check (Lower / This one / Higher, each playable; options outside the range are hidden; Skip keeps the pitch), then keeps it and turns on **Focus on my pitch** ("Sound centred around …"), which lifts the octave around it; **Match again** and **Forget my pitch** sit below. The first time you tap **Match my tinnitus**, the dialog opens a **step-by-step guide** instead (`components/PitchGuide.jsx`, the same as the app, about two minutes): Before you start (headphones, quiet room, volume down) → Set a comfortable level (a soft sound from −50 dBFS, capped at −20) → Whistle or hiss? (sets Tone or Hiss; Not sure → Hiss) → Get close (seven sounds, 250 Hz–12 kHz, one at a time, each playing for 3 s; pick the closest) → Narrow it down (four rounds of "1 or 2?", half an octave apart at first, then 3, 1.5 and 1 semitones; Not sure keeps the pitch) → the octave check → Done ("Sound centred around …": Use this pitch, Fine-tune with the slider, Start again). Skip to the slider is on every step; Cancel or Escape stops the sound. The numbers, the rule and example answers with the pitch they must give are in `shared/silence-pitch-spec.json`; `pitchFromAnswers()` in `yourSound.js` and its Swift twin are both tested against them. After the guide is finished or skipped, Match my tinnitus (and Match again) open the slider, which has a **Guide me again** link. A line says Silence isn't a medical device and to see a doctor if tinnitus is new, changes or is in one ear only. Settings are kept in the browser only (`localStorage`: `silence.tone`, `silence.matchedHz`, `silence.focusOn`, `silence.matchSound`, `silence.pitchTutorialDone`); nothing is sent anywhere.

### Player (`audio/noisePlayer.js`) and sounds (`audio/noiseRecipes.js`)
The sound is made live in the browser with the Web Audio API: no sound files. Each sound is a 50-second loop built from a recipe in `noiseRecipes.js` when you tap it: brown noise (leaky integrator), pink noise (Paul Kellet filter), rain (three filtered layers with swell, patter and random drops) and ocean (waves of 9–14 s that build, break and wash out: a low-pass on pink noise that opens as each wave breaks, with foam and a low rumble; levelled so breaking waves peak under −1 dBFS). Slow rhythms repeat a whole number of times per loop and the last second is crossfaded into the first, so there is no seam or gap. Each is levelled to −20 LUFS (gains measured with ffmpeg). Before the sound starts the page sets `navigator.audioSession.type = "playback"` (Safari 16.4+), so on an iPhone it ignores the mute switch, keeps playing when locked and shows lock-screen controls (tested Nov 2026). The sleep timer runs on the audio clock: a 60-second fade, then stop, exactly on time even while the phone is locked. One audio engine is shared by the homepage and Silence. If another app takes over the sound (a call, a video), Silence counts that as stopped. Every sound goes through one shared EQ on that engine (`yourSound.js` has the numbers, the same as the app): a low shelf at 300 Hz (−6t dB) and a high shelf at 3 kHz (+6t dB) for the tone t (−1…1), a peaking filter at the matched pitch (+6 dB, one octave) for the focus, and a gain that takes back half the boost, and 4 dB more with the focus on, so nothing clips. Changes glide over a few milliseconds, so there are no clicks. So the settings apply on Silence, the homepage player and Read with sound alike. `noiseRecipes.js` is unchanged. Until Nov 2026 Silence played rendered sound files with several `<audio>` copies; the recipes are the same, so the sound is the same.

**Offline:** after a first visit to Silence, a service worker (`src/sw.js`) keeps the page, its code and fonts, so Silence works without a connection (e.g. on a plane). Tested on an iPhone in flight mode (Nov 2026). See CLAUDE.md, Silence Offline.

### Writing (`WritingPage.jsx` + `WritingPostPage.jsx`)
Posts are `.md` files in `src/writing/` with YAML frontmatter (title, date, summary, tags, readTime, language, spotify). `parseFrontmatter.js` strips and parses frontmatter; `parseFootnotes.js` processes inline footnote syntax `[^N: type: text]` before markdown rendering. Posts are sorted by date. The Markdown (with GFM and raw HTML) is turned into a tree at build time by the `posts` plugin in `vite.config.js` and `lib/markdownPost.js`; the page only turns that tree into React elements (`hast-util-to-jsx-runtime`), so visitors don't download a Markdown parser.

Footnote system: two types — `clarification` (quiet aside) and `wry` (warm left border). Desktop: hover or keyboard focus shows the tooltip, click or Enter/Space pins it, Escape closes it. Mobile: tap opens a bottom sheet portal rendered directly on `document.body`; it is a dialog that takes focus when opened, closes on Escape, returns focus to the marker, and is hidden from the tab order when closed.

Language pill: each post carries a `language` field (`"en"` or `"no"`, defaults to `"en"`). Shown as a coloured pill on the list page and in the post header. The post's title and body are also marked with that `lang` attribute.

Read with sound (`components/ReadWithSound.jsx`): under each post's title, a "Read with" row of four pills (Rain, Ocean, Brown noise, Pink noise) plays that Silence sound quietly (60% volume) while you read, made live by the same player as `/silence`. Tap a pill again to stop. Once the row has scrolled away, a small "Rain is playing · Stop" pill sits in the bottom-right corner (portalled to `document.body`). Leaving the post stops the sound.

Photos: post images (raw HTML `<img>` with a `data-full` full-resolution file) open full screen on click via `ImageLightbox`; files live in `public/images/writing/<slug>/` and are kept out of image search by an Nginx `X-Robots-Tag: noindex`.

Spotify embed: if a post has a `spotify` URL in its frontmatter, an embedded Spotify player is rendered below the post body with a translated caption (`writing.spotifyCaption`) and a translated title for screen readers (`writing.spotifyTitle`).

### Translations (`locales/`)
All user-facing text lives in `en/translation.json` and `no/translation.json`. Nothing is hardcoded in JSX.

To add or edit a string:
1. Add the same key to both locale files
2. Use it in JSX: `const { t } = useTranslation()` → `{t('your.key')}`

### SEO
- `index.html` holds the homepage's title, description, Open Graph tags and the JSON-LD `Person` schema (with Pyre affiliation and LinkedIn, GitHub and Instagram profiles).
- `lib/usePageMeta.js` sets each page's own title, description, canonical URL and Open Graph tags when it loads. Page titles and descriptions live under `meta` in the translation files; posts use their frontmatter title and summary.
- `public/robots.txt` points crawlers to the sitemap. `scripts/generate-sitemap.js` lists every page and post, plus image entries for the photos of Nithun, and runs on every build. Other images (Shelf covers, post photos, About travel photos) are kept out of image search by Nginx. **When adding a new page, add it to the sitemap script too.**
- Unknown URLs show `NotFoundPage`, marked `noindex`.
- The last step of `npm run build` is `scripts/check-site.js`. It stops the build (so a broken push fails in GitHub Actions instead of going live) if: a translation key is in `en` but not `no` or the other way round; a route in `src/main.jsx` has no per-page HTML (missing from `PAGES` in `prerender.js`) or is missing from the sitemap; an `/images` or `/fonts` path (or a root icon) in `src/`, `index.html` or the manifest points to a file that doesn't exist, including paths built from a variable and the spine photos in `bookSpines.json`; or JSON-LD in a generated page doesn't parse. It prints what to fix.

---

## Accessibility

- **Contrast:** the accent colours (`--sage`, `--dusty`, `--stone`, `--honey`, `--wheat`) and the muted text colour (`--fgm`) are darker in light mode so text in them reaches 4.5:1 on both page backgrounds; dark mode uses the original lighter values. Check contrast when adding a new colour token.
- **Focus:** a global `:focus-visible` outline in `global.css`. Don't add `outline: none` without a replacement.
- **Motion:** `prefers-reduced-motion` switches off animations, transitions, page transitions and smooth scrolling, including their delays, so staggered entrances (homepage rows, Silence rows, Shelf spines) show at once instead of popping in.
- **Known gaps:** The game prototype is English-only. Silence needs iOS 16.4 or later to keep playing when an iPhone is locked (older iPhones stop the sound when they lock).

---

## Dark Mode

Default is dark. Tailwind's dark mode uses the `.dark` class on `<html>`:

```css
@custom-variant dark (&:where(.dark, .dark *));
```

The html background colour is also set in plain CSS (not just Tailwind) to prevent a white flash on mobile overscroll.

---

## Deploy

Merge a pull request into `main`; `main` only accepts changes through PRs. Every push to `main` runs `.github/workflows/deploy.yml`, in order:
1. **build** job (no secrets): `npm ci` and `npm run build` (including sitemap generation), then keeps `dist/` as an artifact
2. **deploy** job (holds the deploy key, runs no npm code): uploads `dist/` to the Hetzner VPS via `scp`, removes retired files, copies `nginx/nithun-website` to the server, tests it and reloads Nginx, then checks the live site

An hourly **Site check** (`.github/workflows/site-check.yml`) compares the live site with the last deploy and fails if anything differs. Docs-only pushes (`README.md`, `CLAUDE.md`) are skipped. Watch runs under the repo's **Actions** tab.

Nginx serves `dist/` with `try_files $uri $uri.html =404`: the `.html` step picks up the per-page copies `scripts/prerender.js` writes after the build (each with its own title, description, canonical and Open Graph tags, for link previews; posts also get BlogPosting JSON-LD). Anything else gets `dist/404.html` with status 404, so every page needs an entry in `PAGES` in `prerender.js`. Trailing slashes redirect (`/writing/` → `/writing`) and `/books` → `/shelf`. www.nithun.no and nithunmanoharan.com both redirect to nithun.no. Security headers (CSP with a hash for the inline theme script, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, Cross-Origin-Opener-Policy) are configured in Nginx. Files removed from the site are deleted from the server via `.github/retired-files.txt`. `manifest.webmanifest` and the PNG icons give the site a proper icon and name when added to a home screen.

**CSP note:** the `Content-Security-Policy` must explicitly allow external domains. Currently permitted: `covers.openlibrary.org`, `archive.org` and `*.archive.org` (img-src, for book covers) and `open.spotify.com` (frame-src, for Spotify embeds). Fonts, scripts and data requests are same-origin only.

---

## What's Live

- [x] Project scaffolded (Vite + React + Tailwind)
- [x] i18n configured (EN + NO)
- [x] Dark/light theme toggle (no flash on load)
- [x] Home page — name, standfirst, four numbered section rows with thumbnails (incl. a working brown-noise player), donation nudge
- [x] Redesign (Oct 2026) — contents-page homepage, purple identity colour, section colours, motion that switches off with reduced motion
- [x] Shelf page (`/shelf`) — bookcase of 58 books, 34 with real spines from Nithun's shelves; Games and TV hidden until they have covers
- [x] Silence privacy policy (`/silence/privacy`) — linked from the bottom of the Silence page and from the iOS app
- [x] Silence support page (`/silence/support`) — contact email, questions and answers, health note; linked from the Silence and privacy pages
- [x] Silence page (`/silence`) — sound rows and player band with sleep timer; Your sound (tone, tinnitus pitch match, focus on that pitch, kept in the browser); sound made live (no files); keeps playing on a locked iPhone and with the mute switch on
- [x] Writing page (`/writing`) — markdown posts with language pills, footnotes, Spotify embeds, "Read with" sound
- [x] About page (`/about`) — bio, portraits, travel photos, Instagram link
- [x] Top bar with section links; page transitions; footer with LinkedIn, GitHub, Instagram, a Play link to play.nithun.no, build date, ©
- [x] SEO — per-page titles, descriptions and canonicals (also in prerendered per-page HTML, so link previews work); Open Graph; JSON-LD; robots.txt; auto-generated sitemap; noindex not-found page
- [x] RSS feed at `/rss.xml`, linked at the bottom of `/writing` (moved from the footer, Oct 2026)
- [x] Pages other than Home load on demand, so the first visit downloads about half as much script
- [x] WCAG AA accessibility — translated skip link, aria-labels, keyboard-accessible footnotes, visible focus, AA contrast in both themes, reduced-motion support, `<html lang>` follows the language (known gaps listed under Accessibility)
- [x] Act Natural party game: moved to its own repo (github.com/nithun96/act-natural) and play.nithun.no/act-natural/ (Nov 2026); `/lab/act-natural/` redirects there
- [x] Security headers on Nginx
- [x] Deployed to Hetzner VPS — live at nithun.no
- [x] SSL active (Let's Encrypt)
- [x] Git repository on GitHub
