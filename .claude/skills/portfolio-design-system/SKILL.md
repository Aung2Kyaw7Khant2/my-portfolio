---
name: portfolio-design-system
description: Aung Kyaw Khant's personal design system (color, typography, layout) for his developer portfolio and personal brand. Use this skill whenever building, styling, or reviewing ANYTHING visual for Aung — portfolio pages or sections, project cards, hero sections, dashboards, HTML/CSS/React components, resume-style sites, slide decks about him, or whenever choosing colors, fonts, spacing, or layout for his work. Apply it even if he doesn't say "design system" — any request like "build my portfolio page", "make a projects section", "style this component", or "make this look good" should use these tokens and rules.
---

# Aung Kyaw Khant — Portfolio Design System

A modern developer brand for a fullstack/backend developer: dark, precise,
terminal-inspired but polished. The feel to aim for is "quietly technical" —
generous space, restrained color, monospace accents that signal *engineer*
without turning the page into a code editor.

Copy-paste tokens live in `assets/tokens.css` — link or inline that file
instead of re-deriving values. This document explains how to use them.

## Brand personality

Three words drive every decision: **precise, calm, engineered.**
When choosing between two options, pick the quieter one. One accent color
doing real work beats three fighting for attention. If a design feels flat,
add space or type contrast before adding color or decoration.

## Color

Dark theme is the default brand expression. A light variant exists for
documents and print-adjacent contexts.

### Core palette (dark, default)

| Token | Value | Use |
|---|---|---|
| `--bg` | `#0B0F14` | Page background (deep blue-black, not pure black) |
| `--surface` | `#11161D` | Cards, panels |
| `--surface-2` | `#161D26` | Hover states, nested surfaces |
| `--border` | `#232B36` | 1px hairlines, card borders |
| `--text` | `#E6EDF3` | Headings, primary text |
| `--text-2` | `#9FB0C0` | Body copy, descriptions |
| `--text-3` | `#5D6B7A` | Meta text, timestamps, disabled |
| `--accent` | `#22D3EE` | THE brand color (electric cyan): links, active states, key highlights |
| `--accent-2` | `#818CF8` | Gradient partner (soft violet): decorative only |
| `--accent-ink` | `#06222A` | Text/icon color placed on accent backgrounds |

### Semantic colors

Success `#34D399` · Warning `#FBBF24` · Error `#F87171` — only for actual
status meaning (build passing, form errors), never decoration.

### Light variant

`--bg #FAFBFC` · `--surface #FFFFFF` · `--border #E3E8EE` · `--text #0B0F14`
· `--text-2 #47525E` · accent darkens to `#0891B2` to keep contrast.

### Rules of use

- Cyan is earned, not sprinkled. Links, one primary CTA per view, active nav
  item, and small signals (tags, focus rings). If more than ~5% of a screen
  is cyan, pull back.
- The cyan→violet gradient (`--gradient: linear-gradient(135deg, #22D3EE, #818CF8)`)
  appears in at most one place per page — hero headline text, an avatar ring,
  or a thin top border. Never on body text or buttons-with-text.
- Never place `--text-3` on `--surface-2` or accent text below 16px — contrast
  drops under WCAG AA. All listed text/background pairs pass AA; keep them paired
  as listed.
- Elevation comes from borders and background steps (`--surface` → `--surface-2`),
  not heavy drop shadows. Max shadow: `0 8px 24px rgb(0 0 0 / 0.35)` on hover.

## Typography

Three faces, each with one job (all on Google Fonts):

| Face | Role | Weights |
|---|---|---|
| **Space Grotesk** | Headings, display, logo/name | 500, 700 |
| **Inter** | Body, UI, nav, forms | 400, 500, 600 |
| **JetBrains Mono** | Eyebrow labels, tags, numbers, dates, code | 400, 500 |

The mono face is the brand signature. Section eyebrows are always
JetBrains Mono, uppercase, letter-spaced — e.g. `01 // PROJECTS` — echoing
the letter-spaced headers of Aung's resume. Dates, tech tags, GPA-style
figures, and metrics also render in mono so data reads as data.

### Type scale (rem, 16px base)

| Token | Size / line-height | Use |
|---|---|---|
| `display` | 3.5–4rem / 1.05, Grotesk 700, -0.02em | Hero name only |
| `h1` | 2.5rem / 1.15, Grotesk 700 | Page titles |
| `h2` | 1.75rem / 1.25, Grotesk 700 | Section titles |
| `h3` | 1.25rem / 1.35, Grotesk 500 | Card titles |
| `body` | 1rem / 1.65, Inter 400 | Paragraphs |
| `small` | 0.875rem / 1.5, Inter 400 | Secondary copy |
| `mono` | 0.8125rem / 1.4, JetBrains Mono 500, +0.08em when uppercase | Eyebrows, tags, dates |

Body text column never exceeds ~65ch. Headings are sentence case
(uppercase belongs to mono eyebrows only). On screens under 640px,
`display` drops to 2.5rem and `h2` to 1.5rem.

## Layout

### Grid and page frame

- Content max-width **1120px**, centered; side padding 24px mobile, 48px ≥1024px.
- 12-column mental grid. Common splits: 5/7 (hero text/visual), 4/8
  (section label/content), 3-up card grids collapsing 3→2→1.

### Spacing scale

4px base: `4, 8, 12, 16, 24, 32, 48, 64, 96, 128`. Never invent
in-between values. Key rhythms:

- Between page sections: **96–128px** vertical (64px on mobile).
- Section eyebrow → title: 12px. Title → body: 16–24px.
- Card padding: 24px (32px for feature cards). Card grid gap: 24px.

### Components

- **Cards**: `--surface`, 1px `--border`, radius **12px**. Hover: border
  brightens toward accent at 40% opacity, translateY(-2px), 200ms ease.
- **Buttons**: radius 8px, 12px×20px padding. Primary = accent bg +
  `--accent-ink` text; secondary = transparent + 1px border + `--text`;
  ghost/link = accent text only. One primary per view.
- **Tags/chips**: mono 0.75rem, 4px×10px, radius 6px, `--surface-2` bg,
  `--text-2` text; active/tech-highlight variant uses accent at 12% bg +
  accent text.
- **Nav**: sticky, `--bg` at 85% opacity + backdrop-blur, 1px bottom border.
- **Focus**: 2px accent outline, 2px offset — never remove.

### Motion

Fast and subtle: 150–250ms, `cubic-bezier(0.2, 0, 0.2, 1)`. Animate
opacity/transform only. Scroll-reveals: 12px rise + fade, once, no loops.
Respect `prefers-reduced-motion` by disabling transforms.

## Quick-start checklist

When building any page or component for Aung:

1. Inline or link `assets/tokens.css`; use variables, never raw hex in markup.
2. Load the three Google Fonts with the listed weights only.
3. Dark theme unless the context is a document/print.
4. Mono uppercase eyebrow on every major section.
5. One cyan CTA, one gradient moment, borders-not-shadows.
6. Check text contrast pairs and focus states before calling it done.
