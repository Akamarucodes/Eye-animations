# Eye Animations

![Eye Animations: eyes written entirely out of words](docs/banner.svg)

Two interactive HTML Canvas artworks in which the lids, iris, pupil and background are all built from words and phrases. The eyes blink and zoom, and you can change colours or generate a new arrangement.

## At a glance

| | |
|---|---|
| Platform | A modern browser |
| Built with | Plain HTML, JavaScript and Canvas 2D; one file per animation |
| Dependencies | None. No build step and no external libraries. |
| Animations | Single eye (3 palettes) and twin eyes (4 palettes, starting in monochrome) |
| Controls | Keyboard or the on-screen buttons |

## Screenshots

Real captures taken on 5 December 2026 in headless Google Chrome at 1280 x 800, with auto zoom switched off (`Z`).

### The Eye Within Words

![Single eye in its starting palette](docs/screenshots/single-full.jpg)

| After pressing `C` (next palette) | After pressing `H` (help panel) |
|---|---|
| ![Single eye in the second palette](docs/screenshots/single-colour.jpg) | ![Single eye with the help panel open](docs/screenshots/single-help.jpg) |

### Twin-eye variation

| Starting monochrome palette | After pressing `C` |
|---|---|
| ![Twin eyes in monochrome](docs/screenshots/twin-full.jpg) | ![Twin eyes in colour](docs/screenshots/twin-colour.jpg) |

## Controls

| Key | Action |
|---|---|
| Space | Blink |
| B | Toggle automatic blinking |
| Z | Toggle automatic zoom |
| C | Next colour palette |
| R | New word arrangement |
| H | Show or hide help |
| F | Toggle full screen |

## How it works

```mermaid
flowchart LR
  W["Word and phrase lists"] --> B["build()<br/>draws layers: lids, iris, pupil, background"]
  P["Palette and random seed"] --> B
  B --> F["frame()<br/>blink, zoom, pulse"]
  K["Keys and buttons"] --> F
  K --> B
  F --> C["Canvas"]
```

## Run it

Open [`eye animation 1.html`](eye%20animation%201.html) or [`eye_two.html`](eye_two.html) in a browser, or serve the folder and use the landing page:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Project layout

| File | What it is |
|---|---|
| `eye animation 1.html` | The Eye Within Words |
| `eye_two.html` | Twin-eye variation |
| `index.html` | Landing page |
| `previews/` | Image used by the landing page |
| `docs/` | Banner and screenshots |

## Known limits

- It has been captured here only in headless Chrome; other browsers were not tested for this README.
- This repository has no license file.
