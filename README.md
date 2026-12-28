# TOSS

A minimal, browser-based 3D coin toss app. TOSS is a personal project for exploring interactive frontend design, procedural 3D rendering, and accessible browser interactions. It was built with AI-assisted development.

## Features

- Interactive Three.js coin with procedural engraving, metallic lighting, and a flip animation.
- Click or tap the coin to toss; drag to inspect it.
- Keyboard controls (Enter and Space), visible focus, and a result announced through an ARIA live region.
- Light and dark appearance following the system color preference, and reduced-motion support.
- The result is selected separately from the animation using Web Crypto where available, with a JavaScript random fallback.

## Run locally

Clone or download the repository:

```sh
git clone https://github.com/SAURABH-4444/TOSS.git
cd TOSS
```

Open `index.html` in a modern browser. No npm installation or build step is required.

Alternatively, if Python is installed, run a local server:

```sh
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser. An internet connection is needed to fetch Three.js and the web fonts. A WebGL-capable browser is recommended for the 3D experience; the app can still display toss results if rendering is unavailable.

## How it works

The project is a single HTML file containing the styles, rendering code and interaction logic. The toss selects Heads or Tails first, then chooses an animation ending on that face. The coin textures are drawn procedurally using Canvas 2D and rendered using Three.js.

## Contributing

Bug reports, accessibility improvements, and ideas for the UI are welcome. Open an issue describing the behavior, browser and reproduction steps, or propose a focused change by pull request.

Before proposing a change, try the app with a mouse, touch or keyboard, check both face results, and test the layout at narrow widths and with reduced motion enabled.

## Dependencies and credits

- [Three.js r128](https://github.com/mrdoob/three.js/tree/r128), MIT license.
- [Inter](https://github.com/rsms/inter) and [Cinzel](https://github.com/google/fonts/tree/main/ofl/cinzel), SIL Open Font License 1.1, loaded through Google Fonts.

These dependencies retain their respective licenses. This repository's project code and documentation are available under the [MIT License](LICENSE).

## Maintainer

[Saurabh Thakur](https://github.com/SAURABH-4444).
[Uday Sharma](https://github.com/udaysharma-18).
