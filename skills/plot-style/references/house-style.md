# House style (house-v1)

Quiet editorial: white paper, light value-axis gridlines, no frame, left-aligned
title block, direct labels, one accent colour. Values are in
`assets/tokens.yaml`; the themes in `assets/themes/` apply them.

## Layout

- No panel border, no axis lines, no ticks on a single chart. When a figure has
  two or more panels side by side, give each one a faint background
  (`panel_fill`: `#F2F2F2`, dark `#1A1A1A`) so they read as separate plots. The
  grey lowers contrast, so inside panels draw the null line in
  `panel_reference_line`, set direct labels in ink rather than the series
  colour, and use the `mark_safe` red (`#E26171`), yellow and cyan. A house
  preference, not a tested rule.
- Gridlines on the value axis only (`#CCCCCC`, 0.5 pt / 1 px), never minor
  gridlines.
- The zero or null line is drawn under the data in `#949494` (3:1), 1 pt.
- Title block flush left with the whole figure: headline (1.4×, semibold),
  descriptive subtitle (1.1×), caption and source at the bottom left (0.85×,
  `#595959`).
- Legends only when direct labels will not fit: top left, horizontal, no title.
- Sentence case everywhere. True minus sign (−). Signed effects (+1.8pp).

## Colour

  | Role           | Light     | Dark      | Use                                                |
  | ---            | ---       | ---       | ---                                                |
  | Paper          | `#FFFFFF` | `#121212` | Background                                         |
  | Ink            | `#222222` | `#E6E6E6` | Titles, labels                                     |
  | Secondary ink  | `#595959` | `#A6A6A6` | Axis titles, captions                              |
  | Gridline       | `#CCCCCC` | `#2E2E2E` | Value-axis gridlines                               |
  | Reference line | `#949494` | `#6B6B6B` | Zero / null line                                   |
  | Context grey   | `#B3B3B3` | `#4A4A4A` | De-emphasised series in highlight designs          |
  | Control        | `#767676` | `#767676` | Control or baseline arm (labels `#7F7F7F` on dark) |
  | Accent         | `#4477AA` | `#4477AA` | The one series the figure is about                 |

Categorical sequence: Paul Tol's "bright" scheme, in this order: blue `#4477AA`,
red `#EE6677`, purple `#AA3377` (dark `#AD397B`), green `#228833`, yellow
`#CCBB44`, cyan `#66CCEE`. At most 6; beyond that, facet, highlight or group
into "Other". The order is ours, not Tol's: yellow and cyan are below 2:1 on
white, so they come last.

Blue and green look nearly the same under tritanopia, a rare form of colour
blindness, which is a known exception to PAL-1. That is why green is fourth.
Never let blue against green carry the message without labels or shapes.

Direct labels use the text-safe colour for their series (≥ 4.5:1): on white, red
`#C05260`, yellow `#82772B`, cyan `#3F7E94`; on dark, blue `#5886B3`, purple
`#BE6497`, green `#379447`. The rest use their base colour. Positions 4--6
always need direct labels or shapes (COL-3, COL-4).

Sequential: Tol's iridescent, whose lightness changes evenly; YlOrBr for few
ordered classes. Both run light to dark, and reversed on dark paper. Diverging:
Tol's BuRd (blue low, red high) with the midpoint at the null, only when the
midpoint means something. Good/bad is blue/red, never red/green.

## Type

IBM Plex Sans (fallbacks Source Sans 3, Helvetica, Arial). Tabular figures.

  | Target                                               | Base  | Title   | Floor |
  | ---                                                  | ---   | ---     | ---   |
  | Document (`doc_full` 6.5×4 in, `doc_half`, `square`) | 9 pt  | 12.6 pt | 7 pt  |
  | Web (`web` 760 px, `mobile`, `social`)               | 14 px | 20 px   | 12 px |
  | Slides (`slide` 1920×1080)                           | 18 px | 25 px   | 14 px |

In documents (`title_mode: document`), the headline and subtitle go in the
caption and the image carries no title. Slides and standalone images carry the
title block.

## Estimates

Points with nested 66% (thick) and 95% (thin) intervals, sorted by estimate,
horizontal, the null line drawn and labelled on the axis. The accent colour
marks the arm the headline is about; the rest are control grey. The caption
names the interval: "Points: estimates. Thick and thin bars: 66% and 95%
confidence intervals for the mean difference (Welch t)." Say credible interval
when the analysis is Bayesian; the label follows the method.

## Dark mode

Generated from the same tokens: swap paper and inks, use the `dark` categorical
values and `dark_text_safe` label colours. Sequential ramps are reversed in dark
mode, so low values stay closest to the paper; check maps by eye.
