# firetruckongit.github.io

My page. HTML and SCSS, no JavaScript.

```bash
npm install
npm run dev     # rebuilds css/ while you edit scss/
npm run build   # the same once, compressed
```

GitHub Pages serves the files as they are, so run the build and commit `css/` together with the SCSS.

## Where things are

| | |
|---|---|
| `index.html` | All the text. College projects wait in a comment, ready to fill in. |
| `scss/_tokens.scss` | Colours, screen shapes, and when the page moves at all |
| `scss/_fonts.scss` | The two font files |
| `scss/_base.scss` | Type and navigation |
| `scss/_pencil.scss` | The pencil, its line and its handwriting |
| `scss/_dawn.scss` | The name, the line under it, about me |
| `scss/_journey.scss` | The five renders. `$beats` is the pace, `$wide`, `$tall` and `$square` are the camera stops for each shape of screen. |
| `scss/_folder.scss` | The other renders |
| `scss/_projects.scss` | College projects |
| `scss/_skidpad.scss` | Formula Student |
| `scss/_history.scss` | Commit messages and the signature |
| `archive/` | The old site as it was in 2019, 2020 and 2024 |
| `scss/archive.scss` | The ruler with the years on those pages |

## Good to know

- Each SCSS file starts with a plain, still page. Everything that moves is inside `@include moves`, so browsers without scroll animations, tiny windows and people who turned motion off get the still page.
- The handwritten words are drawings, one line per stroke. New words need new paths. The shapes come from [Playwrite HR](https://fonts.google.com/specimen/Playwrite+HR).
- The text is set in [Hubot Sans](https://github.com/github/hubot-sans), licence in `fonts/OFL.txt`.
