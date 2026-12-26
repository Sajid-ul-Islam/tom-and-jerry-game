# Tom & Jerry — Classic Parlor Chase

A fast, responsive, single-file HTML5 Tom & Jerry chase game built with classic 1950s Hanna-Barbera styling, synthesized cartoon foley, mobile-first thumb controls, and a **Hybrid 2.5D Three.js** parlor backdrop with automatic SVG fallback.

## Highlights

- **Single standalone file:** Everything (HTML, CSS, SVG art, audio engine, game loop, and Three.js scene setup) lives inside [`index.html`](index.html).
- **Play both sides:**
  - **Jerry:** Collect all cheese wedges (Golden Cheese refills your dash) and escape through the mousehole while dodging Tom.
  - **Tom:** Cut off Jerry, pounce to catch him before the timer expires, and watch out for banana peels.
- **Hybrid 2.5D Three.js parlor (`2.5D` / `2D` toggle):**
  - Procedural wood floor, wallpaper, braided oval rug, volumetric sunlit window beam, drifting clouds, swaying curtains, ticking wall clock, flickering mousehole lantern, floating dust motes, dynamic chase light, and 3D burst sparkles.
  - Automatically falls back to the animated SVG/CSS parlor if offline or WebGL is unavailable.
- **Authentic cartoon presentation:** Hand-illustrated SVG Tom & Jerry characters with squash-and-stretch, dizzy stars, slapstick bonuses, level-up banners, iris wipes, and built-in Web Audio cartoon foley + custom MP3/WAV upload studio.
- **Responsive screen modes (`Fit` / `Max` / `Edge` / `Fullscreen`):** Maximizes playfield size on desktop and landscape while strictly preserving aspect ratio in portrait so characters never stretch.

## Controls

### Desktop
- **Move:** `WASD` or `Arrow` keys (or tap/drag directly on the stage)
- **Dash / Pounce:** `Space`, `Shift`, or `Right-Click` on the stage
- **Pause / Settings:** `P` or `Escape`
- **Mute SFX:** `M`
- **Restart:** `R`
- **Fullscreen:** `F`

### Mobile Portrait
- **Split (default):** `[ Left Pad (▲ ◀ ▼ + ↖ ↙) | Center POUNCE/SPEED | Right Pad (▲ ▶ ▼ + ↗ ↘) ]`
- **One-Handed Modes (`1H Left` / `1H Right`):** Switch via the pill in the portrait objective banner or inside Pause Settings to combine a full 4-way pad and boost button on one thumb side.
- **Objective Banner:** Shows your active role, remaining cheese/goal, and speed preset without stretching the 16:9 stage.

### Mobile Landscape
- **5-column mirrored layout:** `[ POUNCE/SPEED | ▲ ◀ ▼ | Stage | ▲ ▶ ▼ | POUNCE/SPEED ]` with zero overlap over the playfield.

## Gameplay Tips

- **Speed Presets:** `Normal`, `Fast`, and `Turbo` (saved automatically).
- **Difficulty Tiers:** `Chill`, `Classic`, and `Chaos` (`1.5×` score multiplier).
- **Milk Saucer:** Triggers a `ZOOM BOOST!` for quick escapes or catches.
- **Slapstick Bonuses:** Bait Tom into walls, Level 2+ parlor ottomans, or banana peels for extra points and dizzy stars.

## Running Locally

Open `index.html` directly in any modern browser, or serve the folder locally:

```bash
python -m http.server 8765
```

Then visit `http://localhost:8765/index.html`.

## External Dependencies

- **Google Fonts:** `Bangers` and `Fredoka` (gracefully falls back to system fonts offline).
- **Three.js (`0.160.0`):** Loaded via jsDelivr CDN for the optional Hybrid 2.5D parlor layer (gracefully falls back to the animated SVG parlor offline).
