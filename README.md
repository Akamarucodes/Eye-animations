# Eye Animations

Two self-contained generative eye animations built with HTML Canvas and vanilla JavaScript. The eye surfaces, iris details, and surrounding atmosphere are composed from changing words and short phrases.

> The images below are illustrative artwork previews, not direct screenshots of the running animations. The HTML files contain the original interactive animations.

## The Eye Within Words

A single large eye with luminous cyan, blue, and violet tones. Its iris and surrounding field are built from typographic elements.

![Illustrative single-eye preview](previews/single-eye-preview.svg)

[Launch The Eye Within Words](eye-within-words.html)

## Twin Eyes

A paired-eye composition with a monochrome starting palette and the same word-built visual language.

![Illustrative twin-eye preview](previews/twin-eyes-preview.svg)

[Launch Twin Eyes](twin-eyes.html)

## Controls

| Key | Action |
| --- | --- |
| `Space` | Trigger a blink |
| `B` | Toggle automatic blinking |
| `Z` | Toggle automatic zoom |
| `C` | Cycle the color palette |
| `R` | Generate a new word arrangement |
| `H` | Show or hide help |
| `F` | Toggle fullscreen |

On-screen buttons provide the same actions. Move the pointer to influence eye movement.

## Run locally

No build step, package manager, or external library is required. Open either HTML file in a modern browser, or run:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000/ and choose an animation.

## Project structure

```text
eye-animations/
├── README.md
├── index.html
├── eye-within-words.html
├── twin-eyes.html
└── previews/
    ├── single-eye-preview.svg
    └── twin-eyes-preview.svg
```

Enable GitHub Pages from **Settings → Pages → Deploy from a branch → main → /(root)** to host the landing page.
