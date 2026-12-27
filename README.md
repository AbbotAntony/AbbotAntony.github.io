# Abbot Antony: GIS portfolio

Source of <https://abbotantony.github.io>. Plain HTML and CSS, so there is nothing to install or build.

| To change | Edit |
|---|---|
| About me, skills, project list | `index.html` |
| A project page | the file in `projects/` |
| Colours and type | the top of `style.css` |
| Your photo | save it as `images/profile.jpg` (square, about 640 px) |
| Your resume | replace `documents/Abbot_Antony_Resume.pdf`, keeping the same name, and update the Resume section in `index.html` |

## Add a project

1. Export the map from QGIS as JPG, about 1,500 px wide and under 1 MB, into `images/`. Add a 900 x 675 px crop for the home page.
2. Copy `projects/dodoma-land-cover.html`, rename it and replace the text.
3. In `index.html`, copy one `PROJECT` block and change its image, link and text. Add `wide` to its class for a half-width project; without it, three fit in a row.

## Credits

Boundaries: geoBoundaries (CC BY 4.0). Interactive map: Leaflet (BSD-2). Typeface: Archivo (SIL Open Font License). Each project page lists its own data sources.
