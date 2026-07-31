# TODO

## 1. Panel is cut off at the bottom on mobile (next up)

The bottom rows of the config panel sit under the browser address bar / home indicator on a phone.

**Hypothesis:** `.app` is `height: 100vh` with the panel track at `minmax(0, 46vh)` (see the `@media (max-width:760px)` block). Mobile Safari resolves `100vh` against the *unobscured* viewport — it deliberately ignores dynamic browser chrome — so the last rows fall underneath it.

**Likely fix:** `100dvh` for the app height (keep a `100vh` declaration first as a fallback for old Safari), plus `padding-bottom: env(safe-area-inset-bottom)` on `.panel`.

**Verify:**
- Address bar both expanded and collapsed, and in landscape. `dvh` changes as chrome hides/shows, which can make the panel resize while scrolling.
- `applyFit()` already runs on `resize`, so the canvas should follow — confirm it doesn't thrash or fight the panel resize.
- Last control (`Guide gap` slider) must be fully reachable and draggable.

## 2. OG image

Shared links currently get a text-only `summary` card. Plan: a 1200×630 SVG built with the Vanish construction itself, then switch the meta to `summary_large_image`.

## 3. Script fonts are macOS-only

Snell Roundhand, Apple Chancery and Zapfino fall back to generic cursive off a Mac. Consider self-hosting one or two webfonts so the tool works anywhere.

## 4. Not started

- Export the composition as PNG or SVG.
- Shareable URL state. `CalamityAdam/meeting-cost` already has a `buildShareUrl()` / `applyFromQuery()` pattern worth copying — URL wins over `localStorage` so a shared link reflects the sender's setup.
- Preset shadow styles.

---

Architecture notes and the non-obvious constraints are in `CLAUDE.md`. No comments in the source — reasoning goes in commit messages.
