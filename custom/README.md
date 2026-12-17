# Extra Icons (`ex`)

Icons that none of the other collections provide, added by hand. Every `.svg` file of this folder becomes an icon of the **Extra Icons** pack, named after the file: `custom/remarkable.svg` → `#iconClass="ex ex-remarkable"`.

## Asking for an icon

No time to open a pull request? [Open an icon request](https://github.com/Aervorn/Trilium_Color-Icon-Packs/issues/new?template=icon-request.yml) with a link to the SVG and its license.

## Adding an icon

1. Put an SVG file in this folder. The file name (lowercase, `-` between words) becomes the icon name.
2. Optional: add search keywords in `terms.json`:
   ```json
   {
     "remarkable": ["reMarkable", "tablet", "e-ink"]
   }
   ```
   The search of Trilium's icon picker uses these keywords and the file name.
3. Commit and push: the workflow rebuilds the packs and publishes a new release (pushes to `custom/` trigger a build).

## What works

- Colors, gradients and the `currentColor` fill (the icon then takes the text color of the Trilium theme, useful for single-color logos).
- Styles written in a `<style>` element with class selectors (`.cls-1 { fill: #e57000 }`) are applied automatically.
- Not supported: masks, filters, embedded bitmap images (an SVG that only wraps a PNG or JPEG cannot be converted), text (`<text>`: convert it to paths first, for example with Inkscape *Path → Object to Path*). Icons that cannot be converted are listed in `ex.skipped.txt` in the release.

## Licenses

Only add icons you are allowed to redistribute: your own drawings, or icons under a license compatible with this repository (MIT, Apache 2.0, CC0, CC BY). Brand logos remain the property of their owners. Note the source and license of each third-party icon below.

| File | Source | License |
| --- | --- | --- |
| `cairn.svg` | Own app (Aervorn) | MIT |
| `flux.svg` | Own app (Aervorn) | MIT |
| `forkwatch.svg` | Own app (Aervorn) | MIT |
| `glypho.svg` | Own app (Aervorn) | MIT |
| `hookbar.svg` | Own app (Aervorn) | MIT |
| `labpanel.svg` | Own app (Aervorn) | MIT |
| `navloom.svg` | Own app (Aervorn) | MIT |
| `nuvora.svg` | Own app (Aervorn) | MIT |
| `octopus.svg` | Own app (Aervorn) | MIT |
| `vestora.svg` | Own app (Aervorn) | MIT |
| `sales.svg` | Original drawing for this repository | MIT |
| `jdownloader.svg` | [Wikimedia: Jdownloader.png](https://fr.wikipedia.org/wiki/Fichier:Jdownloader.png), vectorized | Public domain (logo of the GPL program, per the file page) |
| `remarkable.svg` | [Dashboard Icons](https://dashboardicons.com/icons/remarkable) (`homarr-labs/dashboard-icons`, contributor JakeEsBigBrain), PNG vectorized | Apache 2.0 |
| `siri.svg` | [Wikimedia Commons: Logo_Apple_Siri_iOS_2024.svg](https://commons.wikimedia.org/wiki/File:Logo_Apple_Siri_iOS_2024.svg) | Public domain (PD-textlogo, below the threshold of originality) |

JDownloader, reMarkable and Siri are trademarks of their respective owners (AppWork, reMarkable AS, Apple).
