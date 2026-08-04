# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page tool for visualizing shadow placement on hand-lettered / calligraphic type. Deployed at shadow.adumb.dev via Vercel (Cloudflare DNS on a Squarespace-registered domain), same setup as cost.adumb.dev. Zero dependencies, no build step — one HTML file (`index.html`) with inline CSS and JS.

## Architecture

Read the `<script>` block top-to-bottom. What follows is what a single pass won't tell you.

**Shadows are stacked DOM copies, not `text-shadow`.** Each shadow is a full copy of the text in an absolutely-positioned `.layer`. This costs up to 90 nodes per render, and it buys two things `text-shadow` cannot: per-copy `scale()` (which is what makes the perspective modes possible at all), and correct hollow letters — a face filled with the paper color paints over the extrusion inside the counters, which is the view you actually draw from.

**One formula covers all three stacked modes.** For a copy at fraction `t` of the depth, offset is `unit(dir) * depth * t` and scale is `copyScale(t)`. Extrude returns 1, Flare returns `1 + amount/100 * t`, Vanish returns `1 - amount/100 * t`. Vanish is genuine one-point perspective: a point at radius `r` from the letter centre maps to `centre*t + (1 - amount/100 * t) * r`, which is exactly the projection of `r` toward a vanishing point at distance `depth / (amount/100)` along the direction. The convergence is emergent — nothing anchors a transform to the vanishing point, and the `.vpMark` crosshair is drawn from that same distance formula.

**Diagonal directions are normalized.** `unit()` divides by the vector length so a diagonal shadow travels the same distance as an orthogonal one at equal depth. Without it, diagonals would read as ~41% deeper.

**Opacity and blur live on the wrapper, never on the copies.** Per-copy opacity bands visibly wherever copies overlap. Blur belongs to the group for the same reason.

**`.shadowGroup` must stay `position:absolute; inset:0`.** A non-`none` `filter` makes an element a containing block for absolutely-positioned descendants. When the group was an unpositioned block it had zero height (all children are absolute), so the moment blur was applied every layer's `top:50%` resolved against a 0px box and the whole shadow jumped above the word. Pinning the group to `.word`'s box is what keeps blur and no-blur geometry identical. `opacity` alone never triggered this, which is why the bug only appeared with blur.

**`apply` split:** `set(key, value)` mutates state, then always runs `paint()` (writes state into the controls) and `build()` (rebuilds the canvas) and `save()`. `paint()` never reads the DOM as a source of truth — state is the single source, controls are downstream. Adding a control means adding to `DEFAULTS` plus either `SLIDERS` or an explicit listener; the wiring loops handle the rest.

**Mode-dependent slider.** Flare and Vanish share one `amount` value with different labels and maxes (`MODE_SPECS`). Switching modes clamps `amount` down to the new max, so going Vanish 95 → Flare yields 40, not an out-of-range value.

**Reset clears the state key, not all of localStorage.** `resetBtn` calls `localStorage.removeItem(STORE)` and reassigns `state` back to `DEFAULTS`, rather than `localStorage.clear()`. `STORE` is the only key this app owns today, so the effect is identical either way — but the moment there's a second key (saved presets, say), a blanket clear would take those out too. Scoping the reset to `STORE` now means presets can land later without a reset button that quietly deletes them.

**`load()` migrates old persisted state.** The `perspective` mode was renamed to `flare` and `growth` to `amount`; both are translated on read, and an unrecognized mode falls back to the default. Keep migrations here rather than versioning the storage key — the state is small and disposable enough that a rename is cheaper than a schema bump.

**Mobile height uses `dvh`, not `vh`.** `.app`'s height and the mobile panel-row track both declare `vh` first, then `dvh` — the second wins wherever it's supported, and browsers that don't understand `dvh` just keep the `vh` value (an invalid value never overwrites a valid one). Mobile Safari resolves `100vh` against the chrome-hidden viewport, taller than what's actually on screen whenever the address bar is showing, so a `100vh` box ran off the bottom of the visible area — the reset button (and the last few sliders above it) sat behind the address bar / home indicator. `dvh` tracks the viewport that's actually visible. `viewport-fit=cover` plus `env(safe-area-inset-bottom)` on `.panel`'s padding covers the home-indicator inset on notched phones the same way.

**Info tooltips are generated, not authored inline.** Any element carrying `data-info="<key>"` gets an `i` button injected into its `<label>`, and the copy plus MDN links come from the `INFO` map. To document a new control, add a `data-info` attribute and an `INFO` entry — never hand-write a button.

**`.app.isBare` is a single grid column, not a zeroed-out one.** `.app` has exactly two children, `.panel` and `.stage`. `.app.isBare .panel{display:none}` removes `.panel` from the grid entirely, leaving `.stage` as the sole item — with no explicit `grid-column`, it's auto-placed into the *first* column track. `grid-template-columns:0 1fr` used to put that lone item in the 0px track, collapsing the whole composition to zero width the moment you pressed `h`. `grid-template-columns:1fr` (one track) is what actually works, and it's what the mobile override already did — desktop just hadn't matched it.

**`og.png` is a screenshot of the tool, not a hand-drawn asset.** It's `Shadow` in Snell Roundhand, Vanish mode, dir `br`, depth 46, amount 78, size 220, captured from bare mode (`h`) at a 1200×630 viewport and downsampled with `sips`. Regenerate the same way after any change to the Vanish math, the default palette, or bare mode's layout — don't hand-edit the PNG.

## Workflow

- Default branch is `master`. Push directly; no PRs unless asked.
- No comments in the source. The reasoning lives here and in commit messages.
- Deploy is `vercel --prod` (or a push, if the project is git-linked). `.vercel/` is gitignored.
