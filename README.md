# Live ASCII Portrait

A real-time webcam portrait that looks like a photo but is built from ASCII characters. Everything runs in your browser. No server, no uploads, no dependencies.

## Features

- Live webcam feed turned into a detailed ASCII portrait
- Real pixel colours show through every character, so skin tones look natural
- Auto-exposure, so dim webcams still look good
- Sliders for Detail, Real look, Brightness, Contrast and Sharpness
- Mirror mode and a mouse ripple effect

## Demo

Live demo: `https://mdighore06.github.io/Live-Ascii-Portrait/`

## Run locally

Browsers only allow camera access on `localhost` or `https`, so do not open the file by double-clicking it.

```bash
git clone https://github.com/mdighore06/Live-Ascii-Portrait.git
cd Live-Ascii-Portrait
python -m http.server 8000
```

Then open `http://localhost:8000` and click **Start Camera**.

## Controls

| Control | What it does |
| --- | --- |
| Detail | Number of characters across the portrait. Higher is sharper but heavier. |
| Real look | Blend of the real photo under the ASCII. 0 is pure ASCII. |
| Brightness | Lower value makes the image brighter. |
| Contrast | Separates light and dark areas. |
| Sharpness | Boosts eyes, nose, lips and jawline. |
| Mirror | Flips the image like a selfie. |

## Tips

- Face a light source, not a window behind you.
- If it lags, lower Detail to about 180.
- If it looks too dark, lower Brightness to about 0.5.

## Privacy

The camera feed is processed locally in your browser and is never sent anywhere.

## License

MIT
