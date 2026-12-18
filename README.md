# Maison Levain

[Explore the bakery](https://maison-levain-yhrd.netlify.app/) · [Youssef Lehroud](https://www.youssefhrd.com/)

Walk through a fictional Paris bakery from the front door to the ovens. Switch the lights, open the door, or tap a pastry to build a breakfast box. Reservations are simulated.

[![Roofless model of Maison Levain](docs/cover.jpg)](https://maison-levain-yhrd.netlify.app/)

## Controls

| Action | Input |
| --- | --- |
| Visit a room | Select a room label or use the floor plan |
| Walk forward or backward | W / S, up / down arrows or scroll wheel |
| Look around | Drag, A / D or left / right arrows |
| Inspect a product | Tap a round hotspot |
| Close a panel or return to the model | Escape |

## Run locally

From the repository root, start a static server with Python 3.

```sh
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). No build step or API keys are required.

## Implementation

The HTML entry point includes the interface, styles and JavaScript. WebGL blends aligned photos and video frames. Web Workers use MP4Box.js and WebCodecs to decode six H.264 clips for forward and reverse travel. Reduced motion or missing decoder support switches navigation to still images.

Keep the assets directory alongside index.html when deploying. Use HTTPS for WebCodecs in production.

## Credits

Typography uses Archivo and Figtree under the SIL Open Font License. License files are included in the assets directory. [MP4Box.js](https://github.com/gpac/mp4box.js) handles MP4 demuxing.
