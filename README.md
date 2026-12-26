<h1 align="center">Crimson Vampire</h1>

<p align="center">
  A vampire portrait drawn in red, shadow, and ASCII characters.
</p>

<p align="center">
  <img src="./crimsonVampire-preview.gif" width="480" alt="Animated ASCII portrait of a vampire with blood-red lips and a face half hidden in shadow">
</p>

Crimson Vampire plays a 15.5-second animation in a desktop window or directly in your terminal. Python draws each frame on a **192 × 128** character grid using 24 shades of crimson, black, and pale pink.

All 465 frames are encoded in [crimsonVampire.py](./crimsonVampire.py). The script runs on its own. The GIF is here for the preview.

## Run the animation

With Python 3 installed, open a terminal in the folder containing the script. For a quick start using only the standard library, run

```bash
python crimsonVampire.py --terminal
```

Use a terminal with 24-bit color and a monospace font. The picture scales to fit. For full detail, maximize the terminal and zoom out until at least 192 columns and 128 rows fit.

### Desktop window

Run the script from an interactive terminal to open the PySide6 player.

```bash
python crimsonVampire.py
```

On first launch, the script tries to install PySide6 with pip if it's missing. If the window fails to open, playback falls back to the terminal.

## Playback

The animation loops at 30 frames per second by default.

| Key | Action |
| --- | --- |
| `Space` | Pause or resume |
| `R` | Restart from the first frame |
| `Q` | Quit |
| `Esc` | Close the desktop window |

To watch a single pass at half speed in the terminal, run

```bash
python crimsonVampire.py --terminal --once --speed 0.5
```

| Option | Effect |
| --- | --- |
| `--terminal` | Play in the current terminal |
| `--plain` | Print successive frames as plain text without color or cursor control |
| `--speed N` | Multiply playback speed by a positive number, such as `0.5` or `2` |
| `--once` | Stop after one pass |
| `--loop` | Repeat continuously (default) |
| `--help` | Show command-line options |

## How it works

Each frame has two layers. One picks a color for each cell, and the other picks a character. The player rebuilds the scene by moving regions, recalling recent frames, and applying small changes. The terminal uses ANSI escape sequences to color the characters. The desktop player uses PySide6 to draw them in a resizable window.

## License

Released under the [MIT License](./LICENSE) by Crimson Vampire contributors.
