# Signal Box No. 9 — a haunted 404

**404 Hackathon · team Void (solo: Aman Rane) · built 30 Nov 2026, inside the sprint window.**

## The place

**Murkund Halt** — an invented station on the fictional Western Ghost Line, closed in 1987.
The 404 page is its signal box. A visitor who lands on any missing address is told plainly,
in human language, that the page doesn't exist and how to get back — and is then invited to
sweep a receiver tuner through static to recover the last signalman's final log entry,
which is hidden at one frequency in the band. The closer the dial gets, the clearer the log.

World: **Haunted**. The sample places from the brief (lunar station, Clover Lane, Side B)
were not used; Murkund Halt, Signal Box No. 9 and signalman S. K. Verma are original.

## How the true 404 works

- `404.html` at the site root. On GitHub Pages (and Netlify/Vercel static hosting), any
  request for a path that doesn't exist — top-level (`/xyz`) or nested (`/a/b/c`) — is
  answered with the contents of `404.html` **and an HTTP 404 status**. No redirect,
  no SPA catch-all, no 200.
- Everything (CSS, JS, the static-noise canvas) is inline in the single `404.html` file,
  so the page works identically at any path depth — no relative asset can break.
- Verified locally with a Pages-semantics test server: `/` → 200 (index), `/xyz` → 404
  with this page, `/a/b/c` → 404 with this page.

## The interaction

- One hidden interaction: the **receiver tuner**. A brass dial (a real range input —
  keyboard-operable with arrow keys, screen-reader labelled) sweeps 88.0–108.0.
  Signal strength, decoding log text and (optional) generated static all track proximity
  to one hidden frequency, randomised per visit from five spots. On lock, the full
  transmission is revealed and stamped SIGNAL LOCKED.
- **Starts silent.** Sound is off by default; a visible toggle turns on WebAudio-generated
  static (no audio files) whose volume follows the static level, plus a soft tone on lock.
- **Reduced motion:** `prefers-reduced-motion` disables the lamp flicker and the animated
  static entirely; the tuner and decoding still work with static frames.
- **Escape first:** the plain-language explanation and working links (Home, back with a
  zero-history fallback) sit above the story and never depend on the interaction.

## Disclosure (per the brief's honesty gate)

- **Assets:** none external. No images, no webfonts, no icon packs, no libraries, no audio
  files. Fonts are system stacks (Georgia / Courier New). The static is generated at
  runtime on a canvas; the noise is generated in WebAudio.
- **AI tools:** Muse (Meta AI assistant) was used to write code and text drafts under the
  builder's direction. The concept, the place, the structure and all verification are the
  builder's own. No other person's code or assets are used.
- **Built:** 30 Nov 2026, within the hackathon sprint window (opened 29 Nov, 17:17 IST).

## Files

- `index.html` — the station home page (the only real page besides the 404 itself).
- `404.html` — the submission: the haunted signal box.
