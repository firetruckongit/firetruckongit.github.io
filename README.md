# firetruckongit.github.io

My page, in Croatian and in English. HTML and SCSS, no JavaScript.

```bash
npm install
npm run dev     # rebuilds css/ while you edit scss/
npm run build   # the same once, compressed
```

GitHub Pages serves the files as they are, so run the build and commit `css/` together with the SCSS.

## Where things are

| | |
|---|---|
| `index.html` | The home page in Croatian |
| `formula-student/`, `zavrsni-rad/`, `zvucne-novosti/`, `blender/` | One page per project |
| `en/` | The same pages in English |
| `archive/` | The old site as it was in 2019, 2020 and 2024 to 2025 |
| `img/` | Pictures. The renders have a small signature in the corner. |

## To change something

- **Text** is in the HTML. Change it in both languages.
- **A new project**: copy the folder of an existing one, here and in `en/`, then add it to the list in `<div class="menu">` on every page.
- **Pace of the scenes**: `$driving`, `$opening` and `$reading` in `scss/_skidpad.scss`, `$beats` in `scss/_journey.scss`.

## Styles

| | |
|---|---|
| `_tokens.scss` | Colours, screen shapes, and when the page moves at all |
| `_base.scss`, `_fonts.scss` | Type and navigation |
| `_menu.scss` | The list of projects |
| `_pencil.scss` | The pencil, its line and its handwriting |
| `_dawn.scss` | The name and the text about me |
| `_journey.scss` | The four renders with one camera, where the pencil turns 3D |
| `_folder.scss` | Pictures that get shaded in |
| `_spine.scss` | The line on the left with the projects next to it |
| `_station.scss` | The charging station. Its numbers come from the tables and the PLC rules in the thesis. |
| `_skidpad.scss` | Formula Student: the car on the skidpad and the window into the simulation |
| `_end.scss` | The last screen |
| `_page.scss`, `_charts.scss` | The pages of the projects |
| `archive.scss` | The ruler with the years on the old pages |

## Good to know

- Each file starts with a plain, still page. Everything that moves is inside `@include moves`, so browsers without scroll animations, tiny windows and people who turned motion off get the still page.
- `img/live.mp4` is a real drive of our test vehicle in the simulation, recoloured to match the page. The keys are the ones that were pressed.
- The handwritten words are drawings, one line per stroke. New words need new paths. The shapes come from [Playwrite HR](https://fonts.google.com/specimen/Playwrite+HR).
- The text is set in [Hubot Sans](https://github.com/github/hubot-sans), licence in `fonts/OFL.txt`.
