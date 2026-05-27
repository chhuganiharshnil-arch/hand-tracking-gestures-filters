# MediaPipe Hand Tracking Gestures & Filters

A real-time, browser-based computer vision framework that dynamically applies visual filters and effects based on hand gestures. Built using **MediaPipe**, **TensorFlow.js**, and HTML5 Canvas, this project detects hands in real-time through your webcam and triggers specific cinematic and glitch-art visual effects mapped directly to your hand signs.

## Features

- **Real-Time Hand Tracking:** Utilizes MediaPipe's lightweight, high-performance Hand Landmarker model.
- **Gesture Recognition:** Accurately classifies single-hand and dual-hand gestures.
- **Dynamic Visual Filters:** Applies complex pixel-manipulation filters and compositing effects in real-time.
- **Face Mesh Overlay:** Triggers a cyberpunk-style MediaPipe Face Mesh overlay with specific dual-hand gestures.
- **No Installation Required:** Runs entirely in the browser using client-side JavaScript.

## Setup Instructions

This project runs entirely on the client side without needing any build tools or package installations.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/chhuganiharshnil-arch/hand-tracking-gestures-filters.git
   cd hand-tracking-gestures-filters
   ```

2. **Serve the project locally:**
   Because the project requests access to your webcam, modern browsers require the file to be served over `http://localhost` or `https://`. You cannot simply open the HTML file using the `file://` protocol.

   You can use any local web server. For example, using Python 3:
   ```bash
   python3 -m http.server 8000
   ```
   Or using Node.js `http-server`:
   ```bash
   npx http-server -p 8000
   ```

3. **Open your browser:**
   Navigate to `http://localhost:8000/handtrackinggesture.html`.

4. **Grant Webcam Permissions:**
   When prompted by your browser, click "Allow" to grant webcam access.

## Gesture-to-Filter Mapping

The core feature of this framework is the direct mapping of specific hand gestures to visual effects. Gestures are classified using the 3D coordinates of the finger landmarks detected by MediaPipe.

Here is the exact documentation of how gestures map to real-time visual filters based on the application's source code:

### Single-Hand Gestures

| Gesture | Visual Filter / Effect | Description |
| :--- | :--- | :--- |
| **FIST** | Bayer Dithering (Grayscale) | Converts the video feed into a retro, pixelated black-and-white dithered image using a 4x4 Bayer matrix. |
| **PEACE** | VHS Chromatic Aberration & Scanlines | Creates a retro VHS tape aesthetic with horizontal chromatic shift (separating red and blue channels), subtle horizontal jitter, and CRT scanlines. |
| **THUMBS_UP** | Teal-Orange Cinematic Grade | Applies a classic Hollywood teal and orange color grade. Boosts reds and blues while tweaking the green channel for cinematic contrast. |
| **INDEX** | Spotlight | Dims the entire video feed except for a soft, circular spotlight centered directly around the index fingertip. |
| **POINT_APPROVE** *(Index + Thumbs Up)* | Punchy Contrast + Vignette | Increases image contrast significantly and applies a dark vignette around the edges of the frame. |
| **ROCK** *(Index + Pinky)* | Reddish Cinematic Filter | Heavily boosts the red color channels while reducing greens and blues, creating an intense, aggressive red hue. |
| **OPEN_HAND** | Animated Water Waves | Applies a spatial remapping effect that distorts the pixels, creating a continuous, animating fluid/underwater ripple effect across the screen. |

### Dual-Hand Gestures (Two Hands Detected)

| Gesture | Visual Filter / Effect | Description |
| :--- | :--- | :--- |
| **DOUBLE_FIST** | Glitch Slices + RGB Split | Slices the video feed horizontally and displaces alternating bands, combined with an RGB channel split for a digital corruption effect. |
| **DOUBLE_INDEX** | Heavy Cyberpunk Glitch | Aggressive horizontal glitch displacement bands that shift over time, high-frequency random micro-jitters, severe chromatic aberration, and faint CRT scanlines. Colors are boosted to make neon elements pop. |
| **DOUBLE_OPEN** | Dreamy Aesthetic | Applies a soft glow bloom and ethereal wash using a combination of heavy Gaussian blur (`12px`), increased contrast/brightness, and global alpha blending (`screen` composite operation). |
| **DOUBLE_PEACE** | Hot Barbie Pink | Overlays the screen with a vibrant, semi-transparent pink hue (`rgba(255, 50, 180, 0.35)`) using color and screen composite operations to tint the entire feed. |
| **DOUBLE_PINKY** | Face Mesh Overlay | Activates the MediaPipe Face Landmarker model. Draws a cyberpunk green/cyan dot matrix mapping your facial landmarks directly onto your face in real-time, complete with a UI panel overlay. |

## Technical Implementation Notes

- **Performance:** Complex spatial and pixel-manipulation effects (like Bayer Dithering and Animated Waves) are implemented via raw JavaScript `ImageData` array manipulation.
- **Blending:** Filters like `DOUBLE_OPEN` and `DOUBLE_PEACE` utilize HTML5 Canvas `globalCompositeOperation` and CSS-like `ctx.filter` properties for efficient, hardware-accelerated rendering.
- **Anchor Tracking:** Certain filters, such as the `INDEX` Spotlight, dynamically track the unmirrored `[x, y]` coordinates of the detected fingertip to anchor the visual effect.

## License
MIT License
