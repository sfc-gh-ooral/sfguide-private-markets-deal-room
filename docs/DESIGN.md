# Design notes: Private Markets Deal Room

The app and landing page share one identity: a private-markets **letterhead**. It should feel like a
well-kept investment committee binder, not a SaaS dashboard.

## Palette

| Token | Light | Dark | Use |
|---|---|---|---|
| `--ink` | `#1b1714` | `#f3eee6` | Text; the letterhead bar is always ink |
| `--paper` | `#f7f3ec` | `#131110` | Page background (warm ivory / warm black) |
| `--surface` | `#fffdf9` | `#1d1a17` | Ledger cards |
| `--rule` | `#e2d9cb` | `#38322c` | Hairline rules and borders |
| `--brass` | `#7d5a17` | `#d8b26a` | Accent: links, active tab, primary button, chart series 1 |
| `--slate` | `#46607a` | `#9db6cf` | Chart series 2 (plan, prior period) |
| `--breach` | `#a42a1f` | `#f08a7e` | Covenant breach, missed plan |
| `--watch` | `#8f5a00` | `#e6b45a` | Thin headroom, single miss |
| `--ok` | `#2c6a4b` | `#7fcba3` | Within plan / compliant |

Status colors are never the only signal: every status also has a text label (BREACH, WATCH, OK).
Token contrast is checked with `scripts/check-contrast.mjs` (AA for text on paper, surface and pills).

## Type

- **Libre Caslon Text** for page titles, fund names and the wordmark: the binder voice.
- **Hanken Grotesk** for UI text and tables.
- **Spline Sans Mono** for figures in tables (tabular), multiples (`5.15x`) and file names.
- Section labels are small caps with letter spacing, ruled underneath.

## Layout

- A dark **letterhead bar** with the wordmark, horizontal tabs (Funds and pipeline, Document intake,
  Portfolio monitoring, Ask the deal room) and the Sample/Live switch. No sidebar.
- On phones the tabs scroll sideways inside the bar; tables scroll inside their own card.
- Content sits on ivory paper in **ledger cards**: square corners, hairline borders, no drop shadows.
- Document intake is a two-pane reader: the page on the left with citation boxes drawn over it,
  extracted fields on the right. Clicking a field highlights its box.

## Motion

- Tabs and drawers fade and rise 6 px (`animation-fill-mode: backwards` so fixed drawers are not trapped).
- AI calls show a staged progress list with a brass progress rule and elapsed time.
- Loading uses ruled skeleton lines, not spinners.

## What it avoids from other packs

No left navigation rail, no blue or teal primary, no rounded "glass" cards, no gradient hero.
