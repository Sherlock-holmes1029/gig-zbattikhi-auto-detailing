# Zbattikhi Auto Detailing (`auto-master`) — Image Asset Guide

Place your real studio, PPF installation, and vehicle detailing photography into this `assets/images/` directory using the **exact filenames** listed below before deploying.

Until local photos are placed here, `index.html` automatically falls back to curated, high-resolution Unsplash luxury automotive detailing photography (and a bespoke bold condensed `ZBATTIKHI` crimson-accented SVG badge for the brand logo) so the site renders 100% finished immediately.

## Required Filenames & Recommended Dimensions

| Filename | Where It Appears | Recommended Aspect / Resolution | Notes |
| --- | --- | --- | --- |
| `logo.png` | Sticky header & footer brand mark | Horizontal or square transparent PNG, min `400px` wide | Automatically falls back to the bold condensed `ZBATTIKHI` SVG badge if not yet placed. |
| `hero-car.jpg` | Hero showcase card | Landscape `4:3` or portrait `4:5`, min `1400px` wide | Glossy luxury vehicle / supercar finish after PPF or ceramic coating inside the Dabouq studio. |
| `ppf-bay.jpg` | Studio & PPF Precision Bay showcase | Landscape `16:10` or `4:3`, min `1400×1050px` | Clean dust-controlled installation bay showing PPF application, rotary paint correction, or ceramic curing lamps. |

## Optimization & Deployment Checklist

1. **Compress before uploading:** Export `.jpg` files as progressive JPEG under **350 KB** for instant mobile 4G loading.
2. **Keep filenames exact:** Match lowercase filenames (`logo.png`, `hero-car.jpg`, `ppf-bay.jpg`) for case-sensitive Netlify / Cloudflare Pages Linux servers.
3. **Production SEO Note:** `<meta name="robots" content="noindex, nofollow" />` is active for staging previews. Switch to `index, follow` upon live domain launch.
4. **60-Second Cloning (`auto-master`):** Duplicate this folder, adjust `:root` tokens (`--brand-bg`, `--brand-surface`, `--brand-primary`, `--brand-secondary`, `--brand-accent`, `--brand-border`), update the single `AUTO_CONFIG` object at the top of `<script>`, and swap the 3 files in `assets/images/`.
