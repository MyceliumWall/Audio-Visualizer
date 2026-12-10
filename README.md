# Audio Visualizer

A real-time audio visualizer in a single HTML file. Play an audio file or capture your system audio and watch it as glowing red-on-black visuals. Everything runs locally in your browser; nothing is uploaded.


## Quick start

1. Download zip, open .exe shortcut
2. Click **Open audio file** (WAV, FLAC, OGG, MP3) or **Capture system audio**.
3. Pick a view from **Mode ▾**.

When capturing, tick **Share audio** in the browser dialog. Full system audio works in Chrome/Edge on Windows; macOS and Linux can capture a browser tab only. If capture isn't offered, serve the folder with `python -m http.server` and open `http://localhost:8000`.

## Modes

- **Waves**: three oscilloscope lines for highs, mids and lows, toggleable in **Waves ▾**.
- **Bars**: 144 spectrum bars, 20 Hz–20 kHz.
- **Mountain**: the spectrum as a smooth skyline.
- **Spectrogram**: a scrolling 1-second view of highs and lows, coloured by dBFS.
- **Lissajous**: stereo X/Y figures, or 1–10 curves per frequency range, set in **Lissajous ▾**.
