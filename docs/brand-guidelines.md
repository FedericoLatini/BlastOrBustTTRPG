# Blast or Bust — Brand & Art Guidelines

**"Sun-Bleached Ceramic & Ash"**  
Unified visual identity, typography, design tokens, and Art Bible for *Blast or Bust TTRPG* (inspired by *Ten Earth Shattering Blows* by Nuclearpasta; game design by Federico Latini).

---

## 1. Brand Mark & Seal
- **Primary Mark:** [sigil.svg](../assets/img/brand/sigil.svg) — Geometric hexagonal ceramic mask bisected by a kiln terracotta fracture (`#C43E22`).
- **Usage:** Fixed top navigation bar (web & HTML readers), print cover title headers, Referee Screen centerpiece, and Blank Character Sheet seal.
- **Clearance:** Keep clean vector strokes on dark basalt (`#100E0C`) with light bone ink, or on bone/white paper with deep ink (`#141210`).

---

## 2. Color System
Strict neutral dominance (90–95% neutral ink, bone paper, and basalt grounds) with a single primary terracotta accent and a restrained mineral secondary accent. Zero neon orange, zero rainbow buttons, zero violet/lavender.

| Role | Token | Hex | Usage |
|---|---|---|---|
| Basalt Ash | `--bg-basalt` | `#100E0C` | Website dark canvas, screen reader backdrop |
| Kiln Stone | `--bg-stone` | `#1A1714` | Elevated dark surfaces, nav bars, media bands |
| Warm Border | `--border-dark` | `#2E2924` | Dark mode 1px hairlines and card frames |
| Bone Paper | `--bg-bone` | `#F6F2E9` | Screen A4 sheet paper, calm editorial bands |
| Print White | `--bg-print` | `#FFFFFF` | `@media print` clean paper surface |
| Deep Ink | `--ink` | `#141210` | Primary body text, print borders, solid fills |
| Muted Ink | `--ink-muted` | `#575049` | Subtitles, metadata, secondary labels |
| Kiln Terracotta | `--accent` | `#C43E22` | Primary CTAs, active nav states, focal rules |
| Terracotta Dark | `--accent-dark` | `#8E2914` | Hover states, print emphasis headings |
| Tarnished Ochre | `--ochre` | `#B68A3A` | Campaign secondary tags & mineral accents |
| Physical Pool | `--pool-hp` | `#9E2A1C` | Physical Health (HP) trackers on sheets |
| Mental Pool | `--pool-mp` | `#2C5364` | Mental Composure (MP) trackers on sheets |

---

## 3. Typography
Unified across the launch website, HTML rulebook readers, and compiled A4 PDFs:

- **Display & Headings:** `'Barlow Condensed'` (700, 800) — sharp, condensed, graphic-novel & indie OSR editorial voice.
- **Print Body Copy:** `'Newsreader'` (400, 600, 700, italic) — engineered for crisp legibility at `8.5pt–9.2pt` in print PDFs without hairline drop-out.
- **Web UI & Controls:** `'Inter'` (400, 500, 600) — clean UI labels, buttons, navigation, and web body copy.
- **Mechanics, Dice & Stat Blocks:** `'JetBrains Mono'` (400, 600, 700) — polyhedral dice scales (`d20 → d6`), difficulty thresholds (`14+`, `17+`, `20+`), HP/MP, and encounter matrices.

---

## 4. Hybrid Art Bible

### Track 1 — Monochrome Ink Zine (13 Core & Module Assets)
Used in `core_rules.html`, `module_1.html`, `module_2.html`, and the Survivor strip on `index.html`:
- **Style:** High-contrast black and white India ink linework with crisp crosshatching and subtle halftone dot shading (Mike Mignola / Moebius indie OSR zine aesthetic).
- **Color:** Pure monochrome black ink & white paper only. Zero color bleed.
- **Framing:** Edge-to-edge full-bleed composition. **Zero** borders, **zero** paper margins, **zero** text, **zero** speech bubbles, **zero** sound effects.

### Track 2 — Graphic Novel Muted Color (11 Hero & Campaign Assets)
Used in `index.html` (Hero & World gallery) and `campaign_ash_casket.html`:
- **Style:** Heavy expressive black India ink linework with crisp ink shadows and a strictly unified muted desert watercolor-ink palette (sun-bleached bone, warm dry ochre, kiln terracotta red, ash grey, deep charcoal ink).
- **World Fidelity (*Ten Earth Shattering Blows*):** Masks are worn **only by a rare few highborn nobles** (never by warriors, scouts, clerics, arcanists, guards, raiders, or common wanderers). Sun-bleached monolithic ruins, weathered desert wraps, bronze and scrap-iron gear, giant armored pack-reptiles. Strictly **no** modern cars, **no** WWII gas masks, **no** European medieval castles or plate knights.
- **Framing:** Edge-to-edge full-bleed. **Zero** borders, **zero** inset panels, **zero** titles, captions, or sound effects baked into the artwork.
