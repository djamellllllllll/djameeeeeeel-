# Tulips Animation

A Python-generated animated tulip scene. The program renders frames to a local HTML file and opens it in your browser.

## Attribution and sharing

The original source identifies **@ascthitics** as its creator and asks users not to repost the animation. This repository keeps that attribution. Before publishing or redistributing the source or rendered animation publicly, check the original creator’s permission and terms. Do not claim the artwork as your own.

## Requirements

- Python 3.10 or newer
- NumPy
- SciPy
- A modern browser with WebGL 2 and `DecompressionStream` support (Chrome or Edge recommended)

## Run on Windows

```powershell
py -m venv .venv
.venv\Scripts\activate
py -m pip install -r requirements.txt
py tulips.py
```

The first full render can take several minutes. The renderer is configured to use at most two worker processes to reduce memory and CPU pressure on modest computers.

## Preview a single frame in the terminal

```powershell
py tulips.py 8
```

## Terminal animation

```powershell
py tulips.py --terminal
```

Press `Ctrl+C` to stop terminal playback.

## Output

A file named `tulips_play.html` is created next to the script. Open it in a modern browser to replay the animation.
