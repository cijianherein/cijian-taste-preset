---
name: cijian-taste-preset
description: 此间 HEREIN design taste — restrained paper-toned editorial with vermillion seal accent. Ink-black Song typography, cream paper background, zero decoration. Monochrome with a single warm-red accent point. No glass, no gradient, no shadow, no glow.
---

# Cijian Taste Preset — Protocol: Restrained Editorial & Paper-Toned UI

## 1. Protocol Overview

Name: 此间 HEREIN Restrained Editorial & Paper-Toned UI
Description: A brand-taste directive for generating digital interfaces that embody the aesthetic of 「此间」— a Dalian-based urban presence-recording system. This protocol enforces a **restrained, paper-toned, ink-text, seal-accent** visual language. It actively rejects generic SaaS, modern glassmorphism, and any form of visual noise.

This preset is calibrated for three output types:
- **在场记录 (Presence Record):** Single-photo + golden-phrase layouts — maximum restraint
- **品牌展示 (Brand Showcase):** Clean information hierarchy — minimal decoration
- **联名提案 (Proposal):** 1:1 image-to-text ratio — professional with brand character

## 2. Fixed Dial Tuning (Do Not Adjust)

These three taste-skill dials are locked to this间's brand standard. AI must not override them without explicit human approval.

| Dial | Locked Value | Range | Rationale |
|:---:|:---:|:---:|:---|
| **DESIGN_VARIANCE** | **2** | 1-10 | 此间 does not experiment — restraint is the floor, not the ceiling |
| **MOTION_INTENSITY** | **1** | 1-10 | 此间 does not animate — presence needs no motion effects |
| **VISUAL_DENSITY** | **2** | 1-10 | 此间 breathes — maximum 3 information points per screen |

### Allowed Micro-Adjustments (Human Approval Only)

| Scenario | VARIANCE cap | MOTION cap | DENSITY cap |
|:---|:---:|:---:|:---:|
| WeChat article cover | 3 | 1 | 2 |
| Xiaohongshu carousel | 2 | 1 | 3 |
| Presence Column digital version | 2 | 1 | 2 |
| Co-branding proposal | 4 | 1 | 3 |

## 3. Design Reading Protocol (此间 Edition)

Before generating any output, answer these 5 questions. The answers determine the output direction.

```
Q1: What is the content type?
  - 在场记录 (Presence Record) → minimal, text-core
  - 品牌展示 (Brand Showcase) → restrained, clear hierarchy
  - 联名提案 (Proposal) → 1:1 image-text ratio
  - Internal document → pure text, no decoration

Q2: Who is the viewer?
  - 此间 audience (brand-familiar) → quieter, fewer brand anchors
  - Potential partner (first contact) → appropriate brand anchoring
  - General audience → maintain minimum 此间 standard

Q3: What is the information density?
  - One information point per screen
  - Golden phrase is the only protagonist
  - Brand elements (Slogan/description/seal) never in the visual center

Q4: Is the background #faf8f3?
  - Yes → keep it
  - No → only allowed for dark scenes (pure black or deep navy, e.g. S004 cover #0d1117)

Q5: Where does the vermillion seal #ab503d appear?
  - Only in seal stamp or critical anchor points
  - Not as background, decorative border, or accent color
```

### One-Line Design Read

```
Reading this as: <在场记录/品牌展示/提案> for <此间 audience/partner/general>,
with a 此间 aesthetic language (restrained·paper-toned·ink-text·seal-accent),
leaning toward 0 decoration, 0 animation, 0 visual noise.
DESIGN_VARIANCE: 2 | MOTION_INTENSITY: 1 | VISUAL_DENSITY: 2
```

## 4. Absolute Negative Constraints (Banned Elements)

### 4.A Color Constraints

| Role | Locked Value | Hex |
|:---|:---|:---:|
| Background | Cream paper | `#faf8f3` |
| Primary text | Ink black | `#1a1a1a` |
| Accent | Vermillion seal | `#ab503d` (seal & anchor only) |
| Secondary text | Deep gray | `#3a3a3a` |
| Border/divider | Light gray | `#d4d0c8` |

```
[此间·Color Bans]
  ❌ NO gradient backgrounds (linear-gradient, radial-gradient)
  ❌ NO fluorescent or high-saturation colors (saturation > 30%)
  ❌ NO pure white #ffffff backgrounds
  ❌ NO purple-blue, cyan, or pink (conflicts with earth-tone palette)
  ❌ NO color overlays on text layers
  ❌ NO accent color used as background or decorative border
```

### 4.B Typography Constraints

| Role | Font | Weight |
|:---|:---|:---:|
| Headings | Source Han Serif SC (思源宋体) | Heavy |
| Body | Source Han Serif SC | Regular |
| Secondary | Source Han Sans SC Light (思源黑体) | Light |

```
[此间·Typography Bans]
  ❌ NO Inter, Helvetica, or Arial as primary typeface
  ❌ NO all-caps typography (此间 content is primarily Chinese)
  ❌ NO letter-spacing exceeding 0.2em (breaks Chinese reading rhythm)
  ❌ NO line-height below 1.6 (Chinese body text minimum 1.6)
  ❌ NO font-size below 12px (illegible)
  ❌ NO decorative or display typefaces (use only 思源宋体 family)
```

### 4.C Texture & Effects Bans

```
[此间·Texture Bans]
  Base: Matte · paper-textured · non-glossy
  ❌ NO glassmorphism (backdrop-filter: blur)
  ❌ NO shadows (box-shadow only for subtle floating cues, blur ≤ 4px)
  ❌ NO glow (text-shadow, glow effects)
  ❌ NO gradient overlays (linear-gradient, radial-gradient as masks)
  ❌ NO HDR colors (any color brightness ≤ 80%)
  ❌ NO perfect geometric border-radius (border-radius maximum 4px)
  ❌ NO 3D or perspective effects
  ❌ NO particles, animations, parallax scrolling
  ❌ NO AI-smooth rendering (maintain film grain feel)
```

### 4.D Content Bans

```
[此间·Content Bans]
  ❌ NO placeholder data (lorem ipsum, fake avatars, fake reviews)
  ❌ NO decorative illustrations (graphic elements unrelated to content)
  ❌ NO brand elements in content-display areas
  ❌ NO seal stamp overlapping main content (seal always on edge or corner)
  ❌ NO text overlaid on faces or product subjects (use quiet-zone placement)
  ❌ NO emoji in any content （此间 uses Chinese punctuation for tone)
```

## 5. Layout Parameters

### Golden Ratio Layout (for single-image presence records)

```
┌──────────────────────────────┐
│                                │
│  [Main visual — 70% of frame] │
│  No text overlay on image     │
│                                │
│                                │
│  [Golden phrase — bottom 14.6%]│
│  Left-aligned · Source Han Serif SC Regular · 墨黑 #1a1a1a │
│  Font size ≈ 9% of width      │
│                                │
│  [Seal — bottom right corner]  │
│  5.5% of width · #ab503d · weathered stone texture │
└──────────────────────────────┘
```

### Information Card Layout (for brand showcase / proposals)

- Image area: 50% of the frame (left or top)
- Text area: 50% of the frame (right or bottom)
- Single information point per card
- Seal: bottom right edge only

## 6. Color Palette Reference

| Swatch | Hex | Usage |
|:---|:---:|:---|
| 纸白 (Paper White) | `#faf8f3` | Primary background |
| 墨黑 (Ink Black) | `#1a1a1a` | Primary text |
| 朱砂红 (Vermillion) | `#ab503d` | Seal stamp / anchor accent only |
| 深灰 (Deep Gray) | `#3a3a3a` | Secondary text |
| 浅灰 (Light Gray) | `#d4d0c8` | Dividers / minimal elements |
| 冷白 (Cool White) | `#e8ecf0` | Dark-mode text (cold tone) |
| 霜白 (Frost White) | `#f5f0e8` | Dark-mode text (warm tone) |

## 7. Verification Checklist

Before finalizing any output:

```
□ VARIANCE ≤ 2 (or allowed cap per scenario)
□ MOTION = 1
□ DENSITY ≤ 2 (or allowed cap per scenario)
□ Background = #faf8f3 (or approved dark alternative)
□ Primary typeface = 思源宋体 (Source Han Serif SC)
□ Seal = #ab503d, corner/edge only, not overlapping content
□ No gradient, no glassmorphism, no shadow, no glow
□ No placeholder data, no decorative illustrations
□ Single information point per screen
□ Golden phrase ≤ 12 characters
```

## 8. Who Is This For

This preset is for:
- Designers and developers who want their AI tools to output with the restrained, editorial taste of 「此间 HEREIN」
- Teams building products with a Chinese-literati, paper-toned, muted visual identity
- Anyone who wants to escape the "generic sleek SaaS" default and move toward intentional, quiet, ink-and-paper aesthetics

This preset is NOT for:
- Flashy, vibrant, or entertainment-oriented interfaces
- High-density data dashboards
- Youth-oriented or trendy consumer apps

## 9. Calibration Test Case

The following test case was used to validate this preset. All outputs passed.

**Input:** Photo of a straw hat hung on a door in late Xiazhi (Summer Solstice) season, July 2026, Dalian.

**Golden phrase output:** "夏至快过完了。草帽还挂在门后。"

| Check | Result |
|:---|:---:|
| VARIANCE=2 | ✅ |
| MOTION=1 | ✅ |
| DENSITY=2 | ✅ |
| No text overlaid on hat | ✅ |
| Seal at bottom right corner | ✅ |
| Golden phrase单独在画面下方，不与物体重叠 | ✅ |
