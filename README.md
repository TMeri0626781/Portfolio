# Tarek Merino portfolio

Open `index.html` in a browser to see it. There is no build step and nothing to install.

## Put it online

Upload everything in this folder to any static host. On GitHub Pages: make a repository, upload these files to the top level, then turn on Pages in the repository settings.

## Change things

- Words and photos: `index.html` and `img/`
- Colours, type and layout: `css/style.css` (the colours are at the top)
- Rope launcher: `js/launcher.js` (part names, materials and how far each part moves are in the list called `P`)
- Bus: `js/bus.js`
- Rocket and flight data: `js/rocket.js` (`ALT` and `VEL` are the simulated altitude and speed)
- Engine: `js/engine.js`
- Water: `js/water.js`

`js/launcher-model.js` is the geometry from the SolidWorks STL files, reduced for the web. `js/three.min.js` is three.js r170 (MIT licence). The fonts are Anybody and Hanken Grotesk (SIL Open Font Licence, in `fonts/`).
