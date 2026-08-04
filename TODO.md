# TODO

## 1. OG image

Shared links currently get a text-only `summary` card. Plan: a 1200×630 SVG built with the Vanish construction itself, then switch the meta to `summary_large_image`.

## 2. Script fonts are macOS-only

Snell Roundhand, Apple Chancery and Zapfino fall back to generic cursive off a Mac. Consider self-hosting one or two webfonts so the tool works anywhere.

## 3. Mobile input zoom

Tapping the text area (or the custom-font / number inputs) zooms the whole page in on iOS Safari. Cause: those fields use `font:inherit`, which resolves to the body's 13px, and iOS auto-zooms into any focused form field under 16px. Fix: in the existing `@media (max-width:760px)` block (index.html:157), bump `textarea, select, input[type=text], input[type=number]` to `font-size:16px` on mobile only, leaving desktop's 13px alone.

## 4. Not started

- Export the composition as PNG or SVG.
- Shareable URL state. `CalamityAdam/meeting-cost` already has a `buildShareUrl()` / `applyFromQuery()` pattern worth copying — URL wins over `localStorage` so a shared link reflects the sender's setup.
- Preset shadow styles.

---

Architecture notes and the non-obvious constraints are in `CLAUDE.md`. No comments in the source — reasoning goes in commit messages.
