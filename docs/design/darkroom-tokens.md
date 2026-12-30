# Darkroom tokens — the style guide for the Media Workbench dark field

Status: **governing** for all `macos/screens/*.media.prompt` comps (restyle 2026-11-11) and for SwiftUI implementation of the dark surfaces. Implements the locked direction (`macos/design-direction/CHOSEN.md`, Gate B 2026-09-16) and v1 §5.4 "Tokens (Darkroom)". This is the single source every screen prompt cites; prompts carry inline hex so the image model needs nothing else.

Design intent in one line: **artifact dominant, chrome recedes** — a near-black warm-neutral field so generated colour is the brightest thing on screen; brass is the only brand accent; depth comes from layered shadows and hairlines, not colour.

Arithmetic: every ratio below is WCAG 2.1 relative luminance — `L = 0.2126·R + 0.7152·G + 0.0722·B` with channels linearised via `((c+0.055)/1.055)^2.4` (or `c/12.92` below the 0.03928 cutoff) — ratio `(L1+0.05)/(L2+0.05)`, computed by script, not eyeballed.

---

## 1. Palette

### 1.1 Core tokens

| token | hex | role |
|---|---|---|
| `canvas` | `#0A0A0B` | window field, everything sits on it |
| `well` | `#101012` | recessed artifacts (diff pane, thumbnail wells, code) |
| `panel` | `#141415` | drawer, context bar, sidebar glass base, cards |
| `elevated` | `#1C1C1F` | sheets, popovers, form groups, hover-raised rows |
| `text` | `#E8E6E3` | primary ink (warm white, never pure `#FFFFFF`) |
| `muted` | `#8A8785` | secondary ink, metadata, captions |
| `brass` | `#C9A227` | THE accent — selection, focus, primary action, winner |
| `pass` | `#4ADE80` | gate verdicts only |
| `fail` | `#F87171` | gate verdicts only |
| `warn` | `#FBBF24` | verdicts + cautionary status only (not decoration) |
| `data-teal` | `#2EC4B6` | charts/data series only — never chrome |
| `data-violet` | `#8B7FD4` | charts/data series only — never chrome |

### 1.2 Neutral ramp (canvas → text, 10 steps)

Warm-neutral (hue ≈ 60° yellow, saturation ≤ 4%) so the field reads "darkroom", not "OLED blue-black".

| step | hex | use |
|---|---|---|
| `n0` | `#0A0A0B` | = `canvas` |
| `n1` | `#101012` | = `well` |
| `n2` | `#141415` | = `panel` |
| `n3` | `#1C1C1F` | = `elevated` |
| `n4` | `#232327` | hover raise on cards/rows |
| `n5` | `#2B2B30` | active/pressed fills, selected-row base |
| `n6` | `#38383D` | scroll-edge, heavy inset fills |
| `n7` | `#4A4A50` | disabled control fill, slider tracks |
| `n8` | `#5C5A57` | disabled ink (see §2 flags) |
| `n9` | `#8A8785` | = `muted` |
| `n10` | `#E8E6E3` | = `text` |

Adjacent-step deltas are small (1.03–1.93:1) **by design** — the ramp is a surface hierarchy, not a communication channel. Steps must never be used to distinguish semantics (that is what §7 verdict colours are for).

### 1.3 Hairlines & borders

| token | value | use | contrast |
|---|---|---|---|
| `hairline` | `rgba(232,230,227,0.08)` | row separators, pane dividers — decorative only | 1.20:1 (exempt: not a component boundary) |
| `hairline-strong` | `rgba(232,230,227,0.16)` | inset table rules inside a card | 1.52:1 (decorative) |
| `border` | `#2E2E32` | card/pane outlines that accompany a shadow | 1.79:1 on panel (decorative companion) |
| `border-strong` | `#6E6C68` | the boundary of an interactive control that must be identifiable without its shadow (fields, toggles off-state, segmented controls) | **3.51:1** on panel, **3.24:1** on elevated — passes WCAG 1.4.11 |

---

## 2. Contrast table (real ratios, computed)

**Verdict: every body/UI ink pair passes.** Body threshold 4.5:1 (WCAG 1.4.3), UI/non-text threshold 3:1 (1.4.11). Muted is the tightest ink at 4.76:1 on elevated — it passes everywhere but must never be darkened further; if a darker secondary ink is ever needed, it is a new token with new math, not `muted` at 80% opacity.

| ink ↓ / surface → | canvas `#0A0A0B` | panel `#141415` | elevated `#1C1C1F` | well `#101012` |
|---|---|---|---|---|
| `text` #E8E6E3 | 15.89 | 14.78 | 13.65 | 15.26 |
| `muted` #8A8785 | 5.55 | 5.16 | **4.76** | 5.33 |
| `brass` #C9A227 | 8.18 | 7.61 | 7.03 | 7.86 |
| `pass` #4ADE80 | 11.36 | 10.57 | 9.76 | 10.91 |
| `fail` #F87171 | 7.15 | 6.66 | 6.15 | 6.87 |
| `warn` #FBBF24 | 11.85 | 11.03 | 10.18 | 11.39 |
| `data-teal` #2EC4B6 | 9.13 | 8.49 | 7.84 | 8.77 |
| `data-violet` #8B7FD4 | 5.73 | 5.33 | 4.93 | 5.51 |
| `border-strong` #6E6C68 (UI) | 3.78 | 3.51 | 3.24 | 3.63 |

### 2.1 Flagged pairs and the corrected tokens

| pair | ratio | status | correction |
|---|---|---|---|
| `text` ON a `brass` fill (primary button label) | **1.94** | FAIL 4.5 | **Corrected: use `canvas` ink on brass fills — `#0A0A0B` on `#C9A227` = 8.18.** Never `text` or `muted` on brass (1.94 / 1.48). |
| `panel` vs `elevated` as surfaces | **1.08** | below 3:1 non-text | Not a defect to fix with colour — rungs differ by shadow + hairline (§3). A bare edge between panel and elevated without `hairline` + shadow is a rendering bug. |
| `hairline` 8% blended on panel (`#252525`) | 1.20 | below 3:1 | Intentional: separators are decoration, not component boundaries. Component boundaries use `border-strong`. |
| `text-disabled` `#5C5A57` on panel | 2.68 | below 3:1 | Exempt (WCAG 1.4.3 inactive/disabled exception). Disabled state is also signalled by fill (`n7`) and loss of elevation. |
| `muted` on `elevated` | 4.76 | passes, tightest pair | Reserved for captions ≥ 11pt; no derived-opacity variants of `muted` below this. |

### 2.2 Tinted fills (chips, selected rows, verdict pills)

Fill = accent at 14% over `panel`; text = the accent itself. All pass:

| chip | fill (blended) | ink | ratio |
|---|---|---|---|
| brass chip / selected row | `#2D2818` | `brass` | 6.08 (row: `text` on it = 11.80) |
| pass pill | `#1B3326` | `pass` | 8.05 |
| fail pill | `#342424` | `fail` | 5.47 |
| warn pill | `#38301A` | `warn` | 8.28 |

Blends computed over `#141415`; over `elevated` all remain above 4.5.

---

## 3. Elevation ladder

Shadow ink is **warm black** `rgba(10,7,4,α)` — black with a faint amber bias so shadows sit in the darkroom's warm field. Every raised surface also carries the **inner top highlight**: `inset 0 1px 0 rgba(255,255,255,0.06)` — the light catch on a top edge that sells the lift on a near-black surface.

| rung | name | shadow stack | inner highlight | sits on it |
|---|---|---|---|---|
| E0 | **field** | none — flush on `canvas` | none | Library/Runs/Styles content areas, document pane, table bodies |
| E0r | **recessed well** (negative elevation) | `inset 0 1px 3px rgba(10,7,4,0.60)` + `inset 0 0 0 1px rgba(255,255,255,0.04)` | — (it is the hole) | artifact well behind the hero, diff/code pane, thumbnail tiles, search fields |
| E1 | **card** | `0 1px 2px rgba(10,7,4,0.44)`, `0 2px 8px rgba(10,7,4,0.28)` | yes, 1px | Suitability card, form groups, queue-rail rows, chips resting state |
| E2 | **raised** | `0 1px 3px rgba(10,7,4,0.40)`, `0 4px 12px rgba(10,7,4,0.46)` | yes | glass toolbar + sidebar (floating above content), hover-raised buttons, popovers, selected candidate thumbnail |
| E3 | **overlay** | `0 4px 16px rgba(10,7,4,0.44)`, `0 16px 40px rgba(10,7,4,0.58)` | yes, plus `0 0 0 1px rgba(255,255,255,0.04)` outer rim | sheets (New Request), the Grade drawer, modals, the two Settings windows on the desktop |

**Winner treatment (brass glow):** the selected candidate carries a `2pt` brass ring plus a soft outer glow — `0 0 0 2pt #C9A227, 0 0 12px rgba(201,162,39,0.35), 0 0 2px rgba(201,162,39,0.45)` — and nothing else on the screen is allowed to glow. One glow per screen; it marks the survivor.

Why shadows carry so much weight: §2 shows `panel`↔`elevated` is only 1.08:1. On a dark field, elevation is communicated by (a) the shadow *spilling onto* the darker surface beneath, (b) the 1px inner top highlight, and (c) a `hairline` edge — never by making a surface lighter.

---

## 4. Materials

- **Glass (vibrancy) — toolbar + sidebar.** `rgba(20,20,21,0.72)` base with a heavy backdrop blur (NSVisualEffectView `.headerView` / `.sidebar` semantics; content behind reads as soft light shapes, never legible text). Hairline bottom edge. On the results screen the toolbar is *not* glass — Darkroom chrome there is flat `panel`.
- **Recessed artifact well.** `well` fill + E0r inner shadow. Generated images sit inside it with dark margin, fit-never-fill; the image is always the highest-luminance rectangle on screen.
- **Tactile buttons.** Fill = vertical gradient `elevated` (top) → `panel` (bottom), 1px inner top highlight, `border-strong` hairline, E1 shadow. Pressed: gradient flattens to `n5`, shadow drops to `0 1px 1px`. Primary action = `brass` fill, `canvas` ink, same top highlight at `rgba(255,255,255,0.25)`.
- **Engraved-feel section labels.** Section/caption headings in SF Pro Caption 2, `muted`, letter-spaced +0.6pt, all caps — with a 1px `hairline` rule running out to the pane edge. The engraved read comes from the light-on-dark caption sitting beside a darker rule, not from any bevel.
- **Brass winner ring.** §3 — the only glow in the system.

---

## 5. Type, spacing, radius, focus, motion

**Type (SF Pro / SF Mono, tabular figures for all numerics):**

| style | spec |
|---|---|
| Large title | SF Pro Display 26/32 semibold, `text` |
| Title 2 | SF Pro Display 17/22 semibold, `text` |
| Headline | SF Pro 13/16 semibold, `text` |
| Body | SF Pro 13/18 regular, `text` |
| Caption / engraved label | SF Pro 11/14, `muted`, +0.6pt tracking (labels may be all-caps) |
| Numeric / code / diff | SF Mono 12/16, `text` (diffs per §7 semantics) |

**Spacing (4-tier):** `4 · 8 · 16 · 32` pt. Inter-group space ≥ 2× intra-group (groups separated by ≥ 32 when members are separated by 16; ≥ 16 when members sit 8 apart). Section headers get 32 above / 16 below.

**Radius:** `3` chips' inner pills · `5` buttons, fields, toggles · `8` cards, panes, thumbnails · `12` sheets, popovers, the Grade drawer · `16` artifact well. Continuous-corner curvature on ≥ 8.

**Focus ring:** `0 0 0 2pt #C9A227` + `0 0 0 5pt rgba(201,162,39,0.25)` outer bloom, offset 1pt from the control. Focus always brass; focus and selection may coexist on one control (ring outside, tint within).

**Motion:** press 120 ms · hover/selection 180 ms ease-out · sheet/drawer 240 ms ease-out · popover 160 ms · progress/shimmer 1200 ms linear · nothing animated that isn't state.

---

## 6. Component states (token references)

| component | default | hover | active/pressed | disabled | selected |
|---|---|---|---|---|---|
| **Button (secondary)** | fill grad `elevated→panel`, `border-strong` hairline, E1, ink `text` | fill `elevated`, E2 | fill `n5`, E1→`0 1px 1px` | fill `n7`, ink `text-disabled`, no shadow, `border` only | n/a |
| **Button (primary)** | fill `brass`, ink `canvas`, top highlight, E1 | fill `brass` +8% luminance, E2 | fill `#A8891F` (brass −12%), ink `canvas` | fill `n7`, ink `text-disabled` | n/a |
| **Row (list/table)** | ink `text` on `panel`/`canvas`, hairline separators | fill `n4` | fill `n5` | ink `muted`, content dimmed to `muted` | fill `rgba(201,162,39,0.14)` over `panel`, 2pt brass leading edge, ink `text` |
| **Chip (provenance, style)** | fill accent-tint 14%, ink accent (§2.2); or neutral: fill `elevated`, ink `muted`, hairline | E2 lift | fill accent-tint 28% | ink `text-disabled`, fill `n7` | = the tinted variant; brass only |
| **Toggle (switch)** | off: track `n7`, knob `elevated` + E1 shadow | off-hover: track `n8` | on-press: knob grows 1pt | track `n6`, knob `n4` | on: track `brass`, knob `canvas` |
| **Input / field** | fill `well`, `border-strong` hairline, E0r inset | `border-strong` + focus-strength hairline | caret `brass` | fill `n7`, ink `text-disabled`, no inset | n/a (focus = §5 brass ring) |

Selection across the system is **brass tint + brass edge**, never a blue or grey fill. Verdict pills (§2.2) override component accent colours only where a verdict is being stated.

---

## 7. Semantic-colour rules

1. **`brass` is the only brand accent.** Selection, focus, primary actions, the winner ring — nothing else in chrome may carry saturated colour. No blue, no teal, no purple chrome, no tinted sidebars.
2. **`pass` / `fail` / `warn` are verdicts.** Gate results, reject_if rows, failed-run pills, blocking states. They never decorate: no green accents on progress, no amber "highlighting", no red because a screen felt dull.
3. **`data-teal` / `data-violet` are charts only.** They exist because distribution strips, proportion bars and any future plots need series separation; the moment one of them appears on chrome — a button, a tag, a sidebar icon — the palette has failed.
4. **Composition budget 90 / 7 / 3.** ≥ 90% of any screen is neutrals (canvas/panel/elevated/ramp + text inks); ≤ 7% is `muted`/`brass` tint work (chips, captions, edges); ≤ 3% is full-accent moments (brass fill, verdict pills, the winner glow). If a comp looks colourful, it is wrong.
5. **Diff semantics survive the dark field:** additions = `pass` ink on `rgba(74,222,128,0.10)` fill over `well`; deletions = `fail` ink on `rgba(248,113,113,0.10)`; gutter glyphs in the same ink.
6. **Brass never carries text:** ink on brass fill is `canvas` (§2.1). Brass *text* on tinted/panel surfaces is fine (7.03–8.18).

---

## 8. What NOT to do

- **No full skeuomorphism.** No screws, knurling, brushed metal, leather stitching, rack rails, VU meters, knobs or faders. v1's Instrument Deck failed by drifting into audio hardware; Darkroom borrows the *restraint* of a physical darkroom (a dark field that makes the print glow), not its hardware.
- **No light-mode panels.** Not even "just for contrast". No white cards, no near-white sheets, no light popovers. If something needs to pop, it takes elevation (§3), not luminance.
- **No flat borders without elevation.** A border alone (the light-mode habit) reads as a hairline cage on a dark field; cards get shadow + inner highlight + hairline together (§1.3, §3).
- **No chrome accents outside brass**, and no glow except the winner ring.
- **No pure `#000` or pure `#FFF`.** The field is warm; pure black text-holes and pure white ink both break it.
- **No gradient bars as data.** Distribution strips are discrete cells shaded per-cell (§7 of the grade screen), never a continuous ramp.

---

## 9. Screen → token map

| screen (`macos/screens/`) | surface treatment |
|---|---|
| `mw-screen-request-intake` | Darkroom conventional: canvas field, glass sidebar, sheet on E3, brass primary button |
| `mw-screen-prepare-suitability` | Darkroom document: diff in recessed well (§7.5), Suitability card E1, verdict pills §2.2 |
| `mw-screen-results-grade-v2` | full Darkroom: no sidebar, glass context bar on `panel`, recessed hero well, brass winner ring, Grade drawer E3 |
| `mw-screen-styles` | Darkroom three-pane: source list glass, layer stack, palette editor card E1 (the *edited* palette keeps its own demo swatch hexes — they are content, not chrome) |
| `mw-screen-styles-composite` | Darkroom table: layer-dot tags keep their per-layer hues as data colours (teal/violet family), composite rows E0 with selected row §6 |
| `mw-screen-runs-rail` | Darkroom list + rail: runs table E0, queue rail E1 cards, grade pills §2.2 |
| `mw-screen-settings-accounts` | Darkroom forms: two E3 windows on the canvas desktop, grouped forms `elevated`, brass `Connect` primary |
