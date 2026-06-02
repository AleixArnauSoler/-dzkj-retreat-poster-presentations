# DZKJ Retreat — Single-Slide Zoom Presenter

A lightweight, browser-based tool for **3-minute flash talks** at scientific retreats.  
Each presenter uses **one slide** and defines **zoom frames** that the audience sees as smooth pan/zoom transitions — similar to Prezi, but radically simpler.

Built for the [DZKJ — German Center for Child and Adolescent Health](https://dzkj.org/) retreat.

![Editor screenshot](https://img.shields.io/badge/status-MVP-blue) ![No backend](https://img.shields.io/badge/backend-none-green) ![Single file](https://img.shields.io/badge/file-single%20HTML-orange)

---

## How it works

1. **Export your poster or slide as a single PNG or JPEG image.**
2. **Open the tool** → Editor tab → upload your image.
3. **Draw zoom frames** by dragging rectangles on the slide.
4. **Reorder, rename, resize, or delete** frames as needed.
5. **Export** your talk as a `.zoomtalk.json` file and send it to the organizer.
6. On the day of the retreat, the organizer **imports all talks** in the Collection tab and presents them one by one in fullscreen.

A full-slide overview is automatically shown as the first and last frame of every talk.

---

## Features

- **Editor mode** — upload a slide image, draw rectangular zoom frames, move/resize them with edge handles, reorder by drag-and-drop, rename, delete.
- **Player mode** — smooth CSS-transform zoom transitions between frames, keyboard and clicker support, 3-minute countdown timer with play/pause/restart.
- **Collection mode** — import multiple `.zoomtalk.json` files, reorder them, and present any talk with one click.
- **Fully offline** — single HTML file, no backend, no build step, no dependencies. Works by opening `index.html` in any modern browser.
- **High-quality rendering** — devicePixelRatio-aware editor canvas, high-quality image interpolation in the player.

---

## Keyboard shortcuts (Player mode)

| Key | Action |
|-----|--------|
| `→` or `Space` | Next frame |
| `←` | Previous frame |
| `F` | Toggle fullscreen |
| `T` | Start / pause timer |
| `Esc` | Exit fullscreen |

---

## For presenters

1. Prepare your research as a **single slide or poster** (PowerPoint, Keynote, Figma, etc.).
2. **Export it as PNG or JPEG** — the higher the resolution, the better the zoom quality.
3. Open the tool in Chrome/Firefox/Edge → **Editor** tab.
4. Enter your name and talk title.
5. Upload your slide image.
6. **Draw frames** by clicking and dragging rectangles on the areas you want to zoom into. Aim for **4–6 frames** to fit comfortably in 3 minutes.
7. To **resize a frame**: click it (or press ✎ in the list) to select it, then drag the cyan edge handles.
8. To **move a frame**: click inside it and drag.
9. To **reorder frames**: drag them up/down in the sidebar list.
10. Click **Export .zoomtalk.json** and send the file to your session organizer.

### Tips

- Keep frames large enough to be readable on a projector.
- The tool automatically adds a full-slide overview at the start and end of your talk.
- You can re-import your `.zoomtalk.json` later to make edits.

---

## For organizers

1. Collect `.zoomtalk.json` files from all presenters before the event.
2. Open the tool → **Collection** tab.
3. Click **Import talk file(s)** and select all the JSON files at once.
4. **Reorder** the talks with the ↑/↓ buttons to match your program.
5. Click **▶ Present** on the first talk → go fullscreen (`F`).
6. Advance through frames with `→` or a presentation clicker.
7. When a talk ends, press `Esc` to exit fullscreen, open the collection sidebar (🗂), and select the next talk.

The 3-minute timer starts automatically when you advance past the opening overview. It turns yellow at 30 seconds and red when time is up.

---

## File format

Exported `.zoomtalk.json` files contain:

```json
{
  "version": "0.1",
  "presenter": "Dr. Jane Smith",
  "title": "My Research Topic",
  "imageDataURL": "data:image/png;base64,...",
  "imageWidth": 1920,
  "imageHeight": 1080,
  "frames": [
    { "id": 1234567890, "name": "Frame 1", "x": 0.1, "y": 0.15, "w": 0.4, "h": 0.35 }
  ],
  "exportedAt": "2026-06-02T12:00:00.000Z"
}
```

Coordinates are normalized (0–1) relative to the image dimensions.  
The slide image is embedded as a base64 data URL, so each file is fully self-contained.

---

## Deployment

This is a single static HTML file. To host it:

- **GitHub Pages**: push to a repo, enable Pages on the `main` branch → done.
- **Any web server**: just serve `index.html`.
- **Local use**: double-click `index.html` to open it in your browser.

No server, no database, no login, no build step required.

---

## Technical details

- Pure HTML + CSS + JavaScript — no frameworks, no dependencies.
- Editor uses a `<canvas>` element at `devicePixelRatio` resolution for crisp rendering.
- Player uses CSS `transform: translate() scale()` for smooth GPU-accelerated zoom transitions.
- Frame coordinates stored as normalized values (0–1) for resolution independence.
- DZKJ branding with the official logo embedded as a base64 data URL for fully offline operation.

---

## License

MIT

---

Built for the DZKJ scientific retreat. Questions? Open an issue or contact the organizer.
