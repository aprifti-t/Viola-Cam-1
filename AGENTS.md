# Viola Cam — Agent Briefing

> **For new agents:** Read this file BEFORE touching any code. This project is a single-file HTML app with a specific architecture. Follow existing patterns.

---

## 1. Project Overview

**Viola Cam** is a single-file HTML webcam effects app. It captures the device camera, processes each frame in real-time, and displays a heavily stylized purple-themed output with glitch effects, motion detection, and laser eyes.

- **Single file:** `viola-cam.html` (no build step, no external files except MediaPipe CDN)
- **Tech:** Vanilla JavaScript + HTML5 Canvas 2D
- **Language:** Italian UI
- **Performance target:** 30fps on modern devices, 25fps+ on low-end devices
- **Git repo:** `/Users/andreaprifti/Desktop/CODING/VIOLA CAM/`

---

## 2. Architecture

### Frame Pipeline (per frame)

```
Video Frame (320×240 from webcam)
    ↓
Offscreen Canvas (320×240, fixed)
    ↓
1. getImageData() → RGBA buffer
2. Save original frame copy (for motion comparison)
3. applyPurpleTint()           — all pixels → purple
4. MotionDarkPurple.process()  — moving pixels → dark purple (uses ORIGINAL frames)
5. GlitchEngine.process()      — scan lines, chromatic aberration, noise, blocks, flicker
6. MotionDetector.detect()     — binary motion mask
7. MotionTrailRenderer.render() — trails on moving areas
8. putImageData() back to offscreen canvas
    ↓
drawToDisplay() — scale 320×240 to fullscreen with 4:3 letterboxing
    ↓
LaserEyes.update() — check eye movement, spawn beams
LaserEyes.render() — draw laser beams on display canvas (overlay)
    ↓
Performance monitoring (auto-downgrade if <15fps)
```

### Key Design Decisions

- **320×240 resolution:** Fixed low-res for performance. The webcam requests 320×240, and the offscreen canvas is forced to 320×240 regardless of what the camera actually returns.
- **getImageData() returns a COPY:** All pixel effects modify the copy. MUST call `putImageData()` before `drawToDisplay()` or effects won't show.
- **Original frame preservation:** `originalData` is saved before `applyPurpleTint()` so `MotionDarkPurple` can compare real colors (not purple-on-purple).
- **MediaPipe runs every 4th frame:** Face detection at ~7.5fps is sufficient for eye tracking without killing performance.

---

## 3. File Structure

```
/Users/andreaprifti/Desktop/CODING/VIOLA CAM/
├── viola-cam.html          ← THE ONLY CODE FILE. Everything lives here.
├── docs/superpowers/
│   ├── specs/
│   │   ├── 2025-06-11-motion-dark-purple-design.md
│   │   ├── 2025-06-11-laser-eyes-design.md
│   │   └── 2025-06-09-pollicam-design.md
│   └── plans/
│       ├── 2025-06-11-laser-eyes.md
│       └── 2025-06-11-motion-dark-purple.md
└── .git/                   ← Git repo, branch main
```

**Rule:** This is intentionally a single-file app. Do NOT split into multiple files unless the user explicitly asks.

---

## 4. Component Reference

### 4.1 VideoCapture (lines ~100)
- Starts/stops webcam stream
- Requests 320×240 video
- Handles errors (permission denied, no camera)

### 4.2 applyPurpleTint() (helper function)
- Converts all pixels to purple hue (270° HSL)
- High saturation (80-100%)
- Preserves lightness

### 4.3 MotionDarkPurple (class, lines ~320)
- **CRITICAL:** Compares `currentOriginalData` with `previousOriginalFrame` (NOT the purple-tinted frame)
- `previousOriginalFrame` is updated each frame with the current original data
- Motion strength: `abs(rDiff + gDiff + bDiff) / (255 * 3)`
- Curve: `motionStrength * 3.0` (very aggressive)
- Dark purple: `currentPixel * [0.02, 0.0, 0.06]` (near-black)
- Threshold: `0.05` for triggering

### 4.4 GlitchEngine (class, lines ~470)
Applies in this order:
1. **applyScanLines:** Zeroes out every other row (y += 2)
2. **applyChromaticAberration:** Shifts red +2px right, blue -2px left
3. **applyNoise:** 2% random noise pixels (was 5%, reduced for performance)
4. **applyBlockDistortion:** 16×16 blocks, ~8% shifted horizontally (was 8×8, increased for performance)
5. **applyFlicker:** Random brightness multiplier 0.9-1.1 every 2-6 frames

### 4.5 MotionDetector (class, lines ~590)
- Binary mask: 0 = no motion, 1 = motion
- Subsamples every 4th pixel for speed
- Threshold: 30 (RGB diff)

### 4.6 MotionTrailRenderer (class, lines ~620)
- Blends previous 4 frames over current frame where motion mask is 1
- Alphas: [0.6, 0.4, 0.2, 0.1]

### 4.7 LaserBeam (class, lines ~341)
- Tiny beams for performance: maxLength 40-100px, duration 5 frames
- NO glow effect (removed for lag) — single 2px stroke in white-violet
- Fades out linearly

### 4.8 LaserEyes (class, lines ~386)
- Tracks eye centers (left: indices 33,133,157-163; right: 362,382,384-398)
- Movement threshold: `0.005` (very sensitive)
- `toScreen()` converts normalized [0,1] MediaPipe coords to display pixels accounting for letterboxing
- Beams spawned when eye movement exceeds threshold

### 4.9 MediaPipe Face Mesh (external)
- CDN: `https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh/face_mesh.js`
- Initialized after `videoCapture`
- `faceMesh.send({image: videoEl})` called every 4th frame
- Results saved to `window.latestFaceLandmarks` (468 landmarks)

---

## 5. Critical Gotchas

### 5.1 The getImageData() Trap
```javascript
// WRONG — effects won't show:
const imageData = offscreenCtx.getImageData(...); // returns COPY
applyEffects(imageData);                            // modifies copy
drawToDisplay();                                    // draws original canvas!

// CORRECT:
const imageData = offscreenCtx.getImageData(...);   // returns COPY
applyEffects(imageData);                            // modifies copy
offscreenCtx.putImageData(imageData, 0, 0);        // copy BACK to canvas
drawToDisplay();                                    // now shows effects
```
This bug was introduced and fixed in commit `7abd55c`. **Always putImageData before drawing.**

### 5.2 faceMesh.send() Timing
`faceMesh.send()` MUST be called inside `processFrame()` but **AFTER** the frame skip check (`if (elapsed < FRAME_INTERVAL) return;`).

If it's before the return, when the frame is skipped, the laser spawn happens but the render is skipped — lasers never appear.

### 5.3 Original vs Purple Frame Comparison
`MotionDarkPurple` must compare **original** frames (before purple tint). If it compared purple frames, motion differences would be tiny and the effect would be invisible.

---

## 6. Performance Optimizations

| Optimization | Value | Why |
|---|---|---|
| Webcam resolution | 320×240 | Fewer pixels to process |
| Offscreen canvas | Fixed 320×240 | Consistent regardless of camera |
| MediaPipe | Every 4th frame (~7.5fps) | ML inference is expensive |
| Noise | 2% of pixels (was 5%) | Fewer random writes |
| Block distortion | 16×16 blocks (was 8×8) | Fewer blocks to iterate |
| Laser beams | No glow, 5 frames, tiny | Minimal canvas stroke calls |
| drawToDisplay | Direct drawImage (no temp canvas) | Eliminates canvas creation per frame |

**If user reports lag:** Reduce resolution further, skip MediaPipe frames more, or reduce glitch intensity.

---

## 7. How to Test

```bash
# Open in browser
open "/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html"
```

**Manual test checklist:**
1. Click "Attiva Viola Cam" → webcam starts
2. Move hand → should see dark purple areas following motion
3. Move head/eyes → should see tiny laser beams from eye positions
4. Stay still → image stays purple with subtle glitch, no dark areas
5. Check console for JS errors
6. Performance: should feel smooth (>25fps)

**Common issues:**
- No purple effects → forgot `putImageData()`
- No lasers → `faceMesh.send()` before frame skip, or threshold too high
- Lag → reduce resolution or glitch intensity
- Crash on load → check `console.log` accessing MediaPipe properties unsafely

---

## 8. Recent Commit History

```
7abd55c fix: restore purple glitch effects - putImageData before display
2599583 perf: optimize for low-end devices (320x240, skip frames, etc)
66cadde fix: make laser beams tiny and remove glow
cbedb4c fix: move faceMesh.send after frame skip check
0e2e4c4 revert: restore original smaller laser beams
da3034a fix: remove debug logging that caused crash
d0bb295 feat: make laser beams longer and thicker
61858d8 feat: integrate MediaPipe and LaserEyes into frame loop
f495aaf feat: initialize MediaPipe Face Mesh
7727acc feat: add LaserEyes manager class
6c36d24 feat: add LaserBeam class
a2203cd feat: add motion dark purple effect
```

---

## 9. User Preferences

- Wants **extreme** effects when possible, but **understands** performance tradeoffs
- Accepts smaller lasers to avoid lag
- Prefers **single-file** architecture (no splitting)
- Italian language for UI
- **Always** prefers visual feedback — ask to test in browser
- **MediaPipe dependency is accepted** for real face tracking

---

## 10. Future Features (from specs)

- Sensitivity slider for motion dark purple
- Color theme swap (dark vs bright on motion)
- Motion-only mode (black out static background)
- Photo capture mode
- More glitch types

---

**Questions?** Check the design docs in `docs/superpowers/specs/` or run `git log --oneline` for context.

*Last updated: 2025-06-11 by Andrea*
