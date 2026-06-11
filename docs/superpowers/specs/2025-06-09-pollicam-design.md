# Pollo Cam — Design Specification

**Date:** 2025-06-09  
**Status:** Draft (pending review)  
**Scope:** Personal/artistic webcam app that renders live video in purple CRT/glitch style with motion trails.

---

## 1. Overview

Pollo Cam is a single-file HTML app that captures the device webcam, processes each frame in real time, and displays a heavily stylized output:
- **Color palette:** everything is tinted purple (hue 270°)
- **Resolution:** forced to 640×480 (480p) for a lo-fi look
- **Effects:** CRT-style glitch (scan lines, chromatic aberration, digital noise, block distortion, flicker)
- **Motion:** areas of movement leave decaying "ghost" trails from previous frames
- **Target:** runs in any modern browser (desktop + mobile) via URL

---

## 2. Architecture

Single file `pollo-cam.html` containing HTML, CSS, and vanilla JavaScript. No external dependencies.

### Layers

| Layer | Element | Purpose |
|-------|---------|---------|
| Video Input | Hidden `<video>` | Receives `getUserMedia` stream, constrained to 640×480 |
| Offscreen Canvas | `<canvas>` (640×480, hidden) | Captures raw frame pixels for analysis and processing |
| Frame Buffer | Array of `ImageData` | Stores last 5 frames for motion trail rendering |
| Motion Detector | Pixel diff engine | Compares current vs previous frame, produces motion mask |
| Color Processor | Per-pixel HSL conversion | Forces hue to 270°, preserves luminosity |
| Glitch Engine | Sequential pixel manipulations | Applies CRT-style artifacts |
| Motion Trail Renderer | Alpha-blended overlay | Draws decaying previous frames only where motion is detected |
| Display Canvas | Fullscreen `<canvas>` | Final output, 4:3 letterboxed |

### Frame Loop

Runs at **~30 fps** (not 60) to maintain a stuttery, analog feel.

```
getUserMedia → hidden <video>
     ↓
offscreen canvas drawImage(video)
     ↓
getImageData() → Uint8ClampedArray
     ↓
MotionDetector: diff vs previous frame → motion mask
     ↓
ColorProcessor: RGB → purple HSL
     ↓
GlitchEngine: scan lines, noise, aberration, blocks, flicker
     ↓
MotionTrailRenderer: blend previous frames where mask=true
     ↓
putImageData() → display canvas (scaled to fullscreen, 4:3 letterbox)
     ↓
requestAnimationFrame (throttled to ~30fps)
```

---

## 3. Components

### 3.1 VideoCapture
- Requests `getUserMedia` with constraints `{ video: { width: 640, height: 480 } }`
- Falls back to nearest available resolution if exact not supported
- Handles permission denial and device errors

### 3.2 FrameBuffer
- Circular buffer of last 5 `ImageData` objects
- Oldest frame dropped when new one arrives
- Used by MotionTrailRenderer

### 3.3 MotionDetector
- Compares current frame pixel-by-pixel to previous frame
- Threshold: RGB difference > 30 on any channel = motion
- Output: boolean mask array (640×480) or inline alpha channel
- Optimized: subsample to every 4th pixel to reduce CPU load

### 3.4 ColorProcessor
- Converts each pixel to purple:
  - RGB → HSL
  - Set hue to 270°
  - Saturation clamped to 80–100%
  - Preserve original lightness
  - HSL → RGB

### 3.5 GlitchEngine (applied in this order)

| Effect | Implementation |
|--------|---------------|
| **Scan lines** | Horizontal black lines every 2px (alternate rows set to 0) |
| **Chromatic aberration** | Shift R channel +2px right, B channel -2px left, G unchanged |
| **Digital noise** | 5% of pixels replaced with random purple/black values |
| **Block distortion** | Random 8×8 blocks shifted horizontally by ±4px |
| **Flicker** | Global brightness multiplier: `1.0 ± rand(0.1)` applied every N frames (N random 2–6) |

### 3.6 MotionTrailRenderer
- For each pixel where motion mask = true:
  - Overlay previous frame with alpha = 0.6
  - Frame-2 alpha = 0.4
  - Frame-3 alpha = 0.2
  - Frame-4 alpha = 0.1
- Blend mode: `screen` or simple alpha composite

### 3.7 DisplayManager
- Canvas sized to window inner dimensions
- Maintains 4:3 aspect ratio via letterboxing (black bars)
- Listens to `resize` event and recalculates
- Pixelated scaling: `imageSmoothingEnabled = false` for crisp blocky edges

---

## 4. Error Handling

| Scenario | Behavior |
|----------|----------|
| Webcam permission denied | Show centered message: "Abilita la webcam per continuare" |
| `getUserMedia` not supported | Show: "Browser non compatibile. Usa Chrome, Firefox o Safari." |
| Webcam disconnected | Attempt reconnection every 3s, max 5 attempts, then show error |
| Performance < 15fps | Auto-downgrade resolution to 320×240, show brief "Low performance" toast |

---

## 5. UI/UX

- **Start screen:** black background, centered button "Attiva Webcam"
- **Running state:** fullscreen canvas, zero UI overlays
- **Info toggle:** single tap/click shows version + instructions overlay, auto-hides after 3s or hides on next tap
- **Cursor:** hidden during normal operation, restored on overlay

---

## 6. Deployment

- **Format:** single file `pollo-cam.html`
- **No build step:** open directly in browser, or serve via any static server (`python -m http.server`, `npx serve`, etc.)
- **Mobile:** works on Chrome Android and Safari iOS (requires HTTPS for non-localhost)
- **Git:** project tracked in git; add `.superpowers/` to `.gitignore` if using brainstorm server

---

## 7. Testing Strategy

| Test | Method |
|------|--------|
| Desktop browsers | Manual: Chrome, Firefox, Safari (latest stable) |
| Mobile browsers | Manual: Chrome Android, Safari iOS |
| Different webcams | Test built-in, USB, and phone cameras |
| Low light / bright light | Verify motion detection and purple tint |
| Performance | Monitor fps, verify auto-downgrade triggers below 15fps |
| Permission denial | Verify error messages display correctly |
| Offline | Open file:// directly, verify no external dependencies |

---

## 8. Success Criteria

- [ ] Opens in browser and requests webcam successfully
- [ ] Video output is dominantly purple (all objects, skin, background)
- [ ] CRT glitch effects visible: scan lines, noise, chromatic aberration, blocks, flicker
- [ ] Motion trails (ghosting) appear when user moves
- [ ] Runs at stable 30fps on modern laptop and phone
- [ ] Single file, no dependencies, works offline

---

## 9. Open Questions / Notes

- Motion trail blend mode: simple alpha composite chosen for performance; `screen` blend can be tested later if look is too muddy.
- Flicker timing: random interval 2–6 frames prevents rhythmic pattern.
- Block distortion may cause edge artifacts at block boundaries; acceptable for glitch aesthetic.
- Pixelated scaling (`imageSmoothingEnabled = false`) reinforces the lo-fi 480p feel.
