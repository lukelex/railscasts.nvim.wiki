# Accessibility

Railscasts balances historical fidelity with readable modern editing surfaces.
Contrast measurements use the default `#2B2B2B` background and the WCAG
relative-luminance formula.

| Token | Contrast | Typical role |
| --- | ---: | --- |
| `beige_grey` | 10.90:1 | Primary text |
| `white` | 12.86:1 | Strong text |
| `light_orange` | 9.14:1 | Functions |
| `yellow` | 10.93:1 | Search |
| `moss` | 7.07:1 | Numbers |
| `light_green` | 5.61:1 | Strings and additions |
| `blue` | 4.83:1 | Booleans and info |
| `cyan` | 4.82:1 | Changes and visual mode |
| `dark_orange` | 4.25:1 | Keywords and warnings |
| `red` | 3.37:1 | Errors and deletions |
| `light_brown` | 3.32:1 | Comments and metadata |

Enable `high_contrast` when muted text needs more separation. Diagnostics and
diffs also use signs, underlines, or distinct groups so color is not their sole
carrier of meaning. Supported UI integrations inherit the same semantic groups
in high-contrast, transparent, and dimmed-inactive configurations.
