# Design

The page reads like a tracking record: a career traced as scan events, newest first. Finished work is drawn with solid lines, work in progress with dashed lines.

## Tokens

| Role | Light | Dark |
|---|---|---|
| Ground | `#f3f4f2` | `#14161a` |
| Sheet (cards) | `#ffffff` | `#1b1e23` |
| Ink / soft / faint | `#17191d` / `#44484f` / `#61656d` | `#eceeea` / `#c2c6c1` / `#9a9f9a` |
| Rules | `#dcdfdb`, `#b9bdb8` | `#2c3036`, `#454a52` |
| Done (green: completed, primary action) | `#1c6b55`, tint `#e2efe9` | `#5cc5a3`, tint `#173129` |
| Open (amber: in progress) | `#a8610a`, tint `#fbefdc` | `#f0b35c`, tint `#33270f` |

Type: Schibsted Grotesk (variable, self-hosted), display weight 750 at -0.04em, body 17px/1.6. Tabular figures only on figures and the rail.

## Components

- **Tracking card** (first viewport): status line, four-stage rail (Studied, Analyzed, Building, Next), latest three events.
- **Trace** (experience): date column, 2px green rule with nodes, the lead role filled.
- **Project card**: stack and state on top, title, one-line purpose, three figure rows, links. An in-progress card has an amber dashed border.
- **Ledger** (skills, education): label over value, hairline rules, two columns.
- **Close**: green panel, the email link inverted as the primary action.

## Motion

One moment: the intro rises in, and the rail draws stage by stage. Everything is off under `prefers-reduced-motion`.

The GitHub profile artwork (achalrajyaguru/achalrajyaguru, `tools/make_svgs.py`) uses the same tokens and font.
