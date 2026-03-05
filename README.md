# NormicBrand

Shared brand assets and Bootstrap theme configuration for Normic Shiny applications.

## Contents

| Path | Description |
|---|---|
| `_brand.yml` | Quarto/bslib brand file — colors, typography, logo paths |
| `assets/logo/` | Logo files in SVG and PNG, three sizes |

## Using the brand in a Shiny app

Install [bslib](https://rstudio.github.io/bslib/) and reference the brand file:

```r
bslib::bs_theme(preset = "_brand.yml")
```

Or, if NormicBrand is a submodule or sibling directory:

```r
bslib::bs_theme(brand = "../NormicBrand/_brand.yml")
```

## Logo variants

| File | Source | Use |
|---|---|---|
| `logo-primary` | Logo_Varianter_Final | Full logo, headers |
| `logo-medium` | Logovarianter kopi 5 | Compact layouts |
| `logo-small` | Logovarianter kopi 13 | Favicons, icons |

## Color palette

Defined in [`ggNormic`](https://github.com/Nordic-Microbes/ggNormic). The `_brand.yml` mirrors the same palette for use in Bootstrap/bslib theming.

| Group | Primary | — | — | Light |
|---|---|---|---|---|
| Green | `#006f32` | `#70b78d` | `#a1d1b3` | `#e1efe3` |
| Yellow | `#ffcd00` | `#ffe37e` | `#fff0af` | `#fffbdc` |
| Purple | `#946aab` | `#c7a6cf` | `#e8cae2` | `#f2e1f0` |
| Blue | `#2e5558` | `#408688` | `#b5ddde` | `#e7f4f4` |
| Brown | `#3e3d33` | `#888676` | `#bab9b3` | `#e1e1df` |
| Red | `#e52519` | `#f9afbb` | `#ffe1e7` | `#fef2f6` |

## Typography

**Libre Franklin** (Google Fonts) — regular for body, 700 for headings.
