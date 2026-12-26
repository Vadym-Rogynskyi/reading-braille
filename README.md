# Six Dots

A boy of fifteen squeezed the whole alphabet under one fingertip. Learn the trick behind braille and read your first words.

**Live site:** https://vadym-rogynskyi.github.io/reading-braille/

![Screenshot of Six Dots](cover.jpg)

## What it does

- Type and see it in braille with the pattern explained
- Six-key writer like a real brailler
- Reading lessons that build letter by letter
- Finger mode with sound and vibration
- The twelve-dot code it replaced

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
