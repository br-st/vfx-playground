# BR_ST // VFX Playground: Design Bible

The shared visual and interaction language for every app in this repo. The reference implementations are **Analog Modulation** (`apps/analog-modulation/`) and **DepthCloud v2** (`apps/pointcloud-photo/`). Frame Stack and Pixel Sort already follow it closely. When in doubt, copy from Analog Modulation.

---

## 1. Tokens

Paste this verbatim at the top of every app's `<style>`.

```css
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap');
:root{
  --bg:#080B14;      /* page / canvas background            */
  --surf2:#131920;   /* raised surfaces: buttons, segs       */
  --border:#1E2A38;  /* hairlines, slider tracks             */
  --cyan:#00F5FF;    /* primary accent                       */
  --violet:#8B5CF6;  /* tab accent 2                         */
  --gold:#FFD700;    /* tab accent 3                         */
  --coral:#FF6B6B;   /* tab accent 4 / destructive           */
  --text:#E8EDF5;    /* primary text                         */
  --dim:#6B7A8D;     /* labels, secondary text               */
  --sans:'Space Grotesk',sans-serif;
  --mono:'Space Mono',monospace;
  --safe-t:env(safe-area-inset-top,0px);
  --safe-b:env(safe-area-inset-bottom,0px);
}
```

### Colour rules
- **Cyan is the default accent.** Use it for the primary action, active states, slider thumbs and value readouts.
- **Violet, gold and coral** are only for *per-tab* accents (tab 1 cyan, tab 2 violet, tab 3 gold, tab 4 coral). Don't introduce other hues into the UI chrome. The canvas/artwork itself can be any colour.
- **Translucent accent fills:** use `rgba(0,245,255,.04–.15)` for backgrounds and `.25–.5` for borders. Never use a solid cyan fill behind text.
- **Legibility:** violet (`#8B5CF6`) is only legible at ≥13px or bold mono on `--bg`. For small violet text, use the lighter `#A78BFA`. Body text is always `--text`. Never put `--dim` text on `--surf2` below 11px.
- Glass panels: `rgba(8,11,20,.88–.98)` + `backdrop-filter:blur(16–24px)`.

### Type
| Role | Font | Size | Weight | Extra |
|---|---|---|---|---|
| Landing headline | Space Grotesk | `clamp(28px,8vw,42px)` | 700 | gradient `--text`→`--cyan` |
| Badge / section label | Space Mono | 10px | 700 | `.15–.2em` tracking, UPPERCASE |
| Control label | Space Mono | 11px | 400 | `--dim` |
| Value readout | Space Mono | 11px | 400 | accent colour, right-aligned, tabular |
| Buttons | Space Grotesk | 12px | 600 | `.04em` tracking |
| Body / hints | Space Grotesk | 12–13px | 400 | `--dim`, line-height 1.6 |

No Manrope, Inter, Helvetica or system-ui in app chrome.

### Shape
- Radii: landing card 24px, upload zone 16px, buttons/chips/segs 10px, sliders 2px track.
- Borders: always 1px, `--border`, or an accent at reduced alpha.
- Slider: 4px track in `--border`, 22px round thumb in the accent with an `0 0 8px` glow of the same colour.

---

## 2. Layout skeleton

Every app moves through three states.

### A. Landing card (before a source is chosen)
Centered `.card`, max-width 380px, glass background, 24px radius, faint cyan→violet corner gradient (`.card::before`).
1. `.badge`: `APPNAME // BR_ST` in mono cyan
2. `.headline`: 2-line title, the second word coloured cyan by the gradient
3. `.sub`: one sentence describing what the app does
4. `.upload-zone`: dashed cyan box, icon + "Tap to choose source" + format hint (`camera · photo · video`)
5. Optional secondary link ("Try a sample", "explore the demo")
6. `.credit`: `Visual experiment by **BR_ST.GFX**` / `coded with Claude`

Camera-only apps still use the card, with "Tap to start camera" in the upload zone.

### B. Top bar (after start)
`#topbar`, fixed at the top: left `.chip` with a status `.dot` (cyan glow when live) + mode text. On the right `.tbtn`s: `tbtn-dim` (secondary), `tbtn-cyan` (primary, e.g. Export/REC), `tbtn-violet` (☰ controls toggle).

### C. Bottom sheet (controls)
`#sheet`, which slides up from the bottom:
`drag-row` (pill) → `#tabbar` (2–5 `.tab`s, 9px, active = accent top border) → `#panel` (max-height 52vh, scrolls).
Inside each `.page`: `.sec` heading → `.row` (`.lbl` | range | `.val`) → `.seg` button groups → `.toggle-row` with `.track/.thumb` switches → `.preset-grid` of `.pbtn`.

On desktop, the sheet can be docked as a 300–320px right-side panel. It keeps the same components and colours.

### Back button
Every app and remix has `<a id="br-st-back" href="../../index.html">← INDEX</a>` as the first child of `<body>`, styled by `<style id="br-st-back-css">` in `<head>`. It's a mono cyan pill fixed at the top centre, above everything, and respects the safe area. Keep the top centre clear of other UI.

### HUD
Bottom-left, Space Mono 11px, `--dim`, tabular numbers (fps, resolution, sample count).

---

## 3. Interaction
- Every control is reachable on mobile: thumbs ≥22px, tap targets ≥36px, `touch-action:none` on the canvas only.
- The `H` key toggles the controls sheet. `Space` pauses where meaningful.
- Exports (PNG / video / sequence) live in the top bar as `tbtn-cyan`.
- Toasts: a glass chip at the top centre in mono 11px. Errors use the coral border.
- Respect `--safe-t`/`--safe-b` on all fixed UI.

---

## 4. Landing page (`/index.html`)
Terminal aesthetic, same palette:
- Primary text / links: `--cyan`. Prompt + headers: `--text`. Secondary: `--dim` raised to `#8A9BB0` for legibility.
- The highlight / hover row uses a cyan 8% fill with a cyan left border.
- Violet only for large decorative ASCII, never for small text.

---

## 5. New-app checklist
- [ ] Tokens block pasted verbatim
- [ ] Title `<title>APPNAME // BR_ST</title>`, `<meta name="theme-color" content="#080B14">`
- [ ] Landing card → top bar → bottom sheet structure
- [ ] Tabs use the cyan / violet / gold / coral order
- [ ] Credit line present
- [ ] `← INDEX` back button (copy the `#br-st-back` block)
- [ ] Lives at `apps/<slug>/<slug>.html`, with an entry added to `/index.html`

---

## 5b. Remixes
Apps built on someone else's base go in `remixes/<slug>/<slug>.html`, not `apps/`.
- Title: `<title>NAME // BR_ST REMIX</title>`; badge `REMIX // BR_ST`
- Credit line: `Remixed from <original, linked>` + `remix by BR_ST.GFX · coded with Claude`
- On the landing page they're listed under the gold **REMIX ARCHIVE** header (`.link-entry.remix`, id `remix-N`), below the main directory
- Same tokens and components as everything else. Don't publish the original's copied page, only your remix.

## 6. Audit status (2026-11-29)

| App | Status | Notes |
|---|---|---|
| analog-modulation | ✅ Reference | |
| pointcloud-photo (DepthCloud) | ✅ Reference | |
| frame-stack | ✅ Compliant | |
| pixel-sort | ✅ Compliant | |
| edge-detect-3d | ✅ Tokens normalised | Off-by-one hex values replaced with canonical tokens |
| remixes/logo-lab-3d | 🟡 Theme layer | Right-docked panel (allowed desktop variant); `#br-st-theme` override block |
| ascii-emit | 🟡 Theme layer | Still a floating left panel; reskinned via `#br-st-theme`. TODO: migrate to landing card + bottom sheet |
| hands | 🟡 Theme layer | Same as ascii-emit |
| magnetosphere | ✅ Compliant | |
| remixes/verdant-city | ✅ Compliant | Right-docked panel |
| edge-fire | ✅ Compliant | Bottom sheet, docks right ≥900px |
| recgrid | 🟡 Theme layer | Start overlay restyled as a landing card; bottom controls strip kept |

🟡 = looks consistent but is structurally different. The override block (`<style id="br-st-theme">`) sits last in `<head>`, so deleting it restores the original look.
