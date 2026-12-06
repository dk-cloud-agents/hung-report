# Hung's Report — Design Guide (derived from the live implementation)

**Purpose.** This is the canonical visual language of Hung's report, extracted from the current
template (`/opt/data/hung_endurance_report.html`). Any feature must **extend this design** — reuse the
tokens and components below — never introduce a redesign. When you need to show a UX variant, start
from THIS report's look, change only what the new feature requires, and say so in the mockup note.

Source on the term: a **style/design guide** is the documentation of a product's visual language
(colors, typography, components, patterns) used to keep interfaces consistent (Nielsen Norman Group,
"Design Systems vs. Style Guides" — the design *system* is the parent of the style *guide*;
nngroup.com/articles/design-systems-vs-style-guides/).

---

## 1. Canvas & layout
- **Full-bleed colored header** (the page's status color is the header background): fixed at top,
  centered stack = avatar → tagline → big metric. Collapses to a slim single line on scroll
  (avatar left / metric right) via the approved w3schools `position:fixed` + `window.onscroll` /
  `scrollTop > 50` pattern — **never** height animation or a nested overflow container.
- **White content card** below: `background:#fff`, top corners radius `24px`, soft drop shadow.
- Page `padding-top: 340px` reserves the fixed header's space.

## 2. Color tokens (status = binary, never restated as a text badge)
| Role | Hex |
|---|---|
| Background / status **goal hit** | `#1aa263` (green) |
| Background / status **goal missed** | `#e0553f` (red) |
| Text on the colored header | `#ffffff` |
| Base text (on white) | `#1f2421` |
| **Accent / selection / active** (bar-tap outline, weekbox frame, active pill fill) | `#1f2421` |
| Bar "good" | `#22c55e` |
| Bar "bad" | `#e0553f` |
| Dashed goal line on a chart | `#16a34a` |
| Muted label (chart titles, readouts) | `#8a8f8a` |
| Faint label (x-axis, table heads, empty-state) | `#a5aba5` |
| Eval glyph good / flat / bad | `#16a34a` / `#c4c8c4` / `#e0553f` |
| Dividers & hairline rows | `#e6e8e6` (divider), `#eef1ee` (table rows) |
| Segmented-pill idle border | `#d8dcd8` |

A new quantity that has its own goal/status (e.g. VO₂max peak) uses the SAME binary rule: green when
its target is met, red when missed — do not invent a third status color.

## 3. Typography
- Font stack: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`.
- Headline metric: `92px`, weight `800`, `letter-spacing:-3px`; the inline goal `32px`/`700`
  ("230 min / 180 goal" — number + goal together, never a separate goal block).
- Chart titles: `10px`, `uppercase`, `letter-spacing:1.3px`, weight `800`, `#8a8f8a`, centered.
- X-axis labels: `8.5px`, `#a5aba5`.
- Bar-chart readout / stats: `14px`, weight `700`.
- Eval table: headers `9.5px` uppercase `#a5aba5`; cells `13px` `#333`.

## 4. Components (reuse, don't recreate)
- **Segmented pill filter** (e.g. `Total` / `Strict Z2`): white buttons, `2px` `#d8dcd8` border,
  rounded `999px` ends, active segment = `#1f2421` fill + white text. New filters are ADDED as
  another segment to this pill — never a separate control.
- **Bar chart**: bars `flex:1`, radius `6px 6px 2px 2px`, `#22c55e` good / `#e0553f` bad, dashed
  goal line positioned in the same content box as the bars; x-labels row underneath; centered title
  above the chart. Empty state = one centered muted line.
- **Interaction**: tapping a bar adds a black `#1f2421` outline + a small black tooltip with the
  number; tapping elsewhere clears. Rolling-7-day bars link to a black **weekbox** frame (#1f2421
  border, translucent fill) that highlights the 7 constituent days in the daily chart below.
- **Eval table**: flat grid, right-aligned status column, colored glyphs (✓/✗/→).

## 5. Number & copy rules
- Whole minutes, no decimals. Goal for the base = `180`. Green/red follows the shown value vs goal.
- **Peak goal (Zone 5 intervals view): 24 min hard intervals/week** — the Attia reconciliation (4×4 = 16 hard min, 4×6 ≈ 24; the "30–60 min" figure is session time including warm-up/recovery, not hard minutes). The headline and the dashed goal line switch to this only on the Zone 5 intervals segment; Total and Zone 2 keep 180.
- Micro-labels are uppercase, letter-spaced, muted — never shouty.
- **Naming is plain language, not abbreviations** (D K, 05.12.26): "Zone 2" not "Strict Z2", "Zone 5 intervals" not "VO₂max"/"Z5" — if a label needs decoding, it's wrong.
- When offering variants, **name them in-page** (visible label) and repeat the names in chat.

## 6. Change discipline (the rule that makes this a "guide" and not decoration)
1. **Derive before you draft:** read the live template, reconcile this guide to it, and make any new
   feature match the tokens above verbatim.
2. **Add, don't redesign:** a feature touches only the elements it needs; everything else stays
   pixel-identical. If a mockup winds up changing layout/colors to "fit" the feature, that's a
   redesign — stop and make it smaller.
3. **Reuse components:** a new toggle joins the existing pill; a new series joins the existing bar
   chart; a new stat uses the readout/charttitle styling.
4. **Name the variants in-page** so D K can pick them from the picture.