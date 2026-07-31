# Calligraphy Shadow Studio

A draw-along tool for working out where shadows go on hand-lettered type. Type a word, pick a direction, pick a construction, and read off which edges take shadow before committing ink to paper.

Live at **[shadow.adumb.dev](https://shadow.adumb.dev)**.

Zero dependencies, no build step — one HTML file with inline CSS and JS. Open `index.html` in a browser or serve the folder as static files.

## Constructions

| Mode | What it does |
|------|--------------|
| **Extrude** | Same-size copies stepped along the direction. Parallel walls — the classic block shadow. |
| **Flare** | Copies grow as they recede, so the walls splay outward. |
| **Vanish** | Copies shrink as they recede, so every wall edge converges on one point. True one-point perspective; the marker on the canvas is the vanishing point. |
| **Drop** | One offset copy, meant to be blurred into a cast shadow. |

## Controls

Direction pad (8 directions plus off), depth, flare/converge, blur, opacity, shadow color, font picker plus any locally installed family, fill mode (solid / hollow / open), size, weight, tracking, slant, outline thickness, ink and paper colors, and slant guide lines at an adjustable angle.

Every control has an `i` button with a plain-English description and a link to the relevant MDN page.

**Keys:** arrows move the shadow direction · `3` toggles the 3D effect · `h` hides the panel for clean screenshots · `Esc` closes a tooltip.

State persists to `localStorage` under `calligraphyShadow.v1`.
