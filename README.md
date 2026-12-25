# AIR CANVAS

![A flower drawn with the neon brush](preview.webp)

Browser-based hand-tracking drawing app. Draw in the air with your hand using the webcam — no stylus, no touch needed.

## Live Demo

[ibahaaaldin.github.io/AIR-CANVAS](https://ibahaaaldin.github.io/AIR-CANVAS/)

## Features

- Real-time hand tracking via MediaPipe Hands
- Pinch gesture to draw, release to lift pen
- 4 brush types: Pencil, Marker, Neon Glow, Spray
- Eraser, undo/redo (Ctrl+Z / Ctrl+Y), clear canvas
- Symmetry/mirror mode — draws reflected strokes simultaneously
- 5 hand gestures: pinch draw, peace sign eraser, thumbs up cycle brush, fist undo, rock on symmetry
- Color picker + 4 preset palettes (Neon, Cyber, Pastel, Gray)
- Recently used colors tracked automatically
- Dark/Light canvas theme toggle
- Screenshot (PNG) and screen recording (WebM)
- Pressure simulation based on hand speed
- Lucide icons, glassmorphism UI
- Mobile support with front/rear camera toggle

## Gestures

| Gesture | Action |
|---|---|
| Pinch (thumb + index) | Draw |
| Peace sign (hold) | Toggle eraser |
| Thumbs up (hold) | Cycle brush type |
| Fist (hold) | Undo |
| Rock on (hold) | Toggle symmetry |

## Run Locally

Requires a local server (ES modules need CORS headers):

```bash
npx serve .
```

Then open `http://localhost:3000`.

## Stack

Vanilla HTML, CSS and JavaScript with no build step. Two libraries load from a CDN, so you need an internet connection: [MediaPipe Hands](https://github.com/google-ai-edge/mediapipe) for hand tracking and [Lucide](https://lucide.dev) for icons.

## Project Structure

```text
index.html        Page and toolbar
style.css
js/main.js        Starts the app and connects the parts
js/mediapipe.js   Camera and hand tracking
js/gestures.js    Gesture detection
js/drawing.js     Drawing strokes
js/brushes.js     Brush types
js/cursor.js      Cursor
js/palette.js     Colours
js/history.js     Undo and redo
js/capture.js     Screenshot and recording
```

## Author

**Bahaa Mohammed** — Full-Stack Developer & AI-Augmented Engineer, Dubai UAE

- Portfolio: [ibahaaaldin.github.io](https://ibahaaaldin.github.io)
- GitHub: [@IBahaaaldin](https://github.com/IBahaaaldin)
- LinkedIn: [ibahaaaldin](https://www.linkedin.com/in/ibahaaaldin)
- Instagram: [@ibahaaaldincoding](https://www.instagram.com/ibahaaaldincoding)
