# Viola Cam — Laser Eyes Effect

**Date:** 2025-06-11  
**Status:** Approved  
**Scope:** Single-file HTML app (`viola-cam.html`) — vanilla JS + MediaPipe Face Mesh via CDN.

---

## 1. Goal

When a person moves their eyes (looks left/right/up/down, blinks, or moves their head), **laser beams shoot from their eyes** on the display canvas. The beams are triggered by eye movement detected via MediaPipe Face Mesh.

The effect must be:
- **Reactive** — lasers fire instantly when eyes move
- **Directional** — the laser follows the direction of eye movement
- **Purple-themed** — matches the existing viola aesthetic
- **Non-blocking** — existing purple tint, glitch, and motion-dark-purple effects continue running

---

## 2. Architecture

MediaPipe Face Mesh is loaded from CDN (`@mediapipe/face_mesh`) and initialized at app startup. It processes the hidden video element every 2 frames to extract face landmarks. The frame loop reads the latest landmarks, detects eye movement, spawns laser beams, and renders them on top of the display canvas.

### Data Flow per Frame

```
Video Frame
    ↓
Offscreen Canvas (640×480)
    ↓
Purple tint → Motion dark purple → Glitch → Motion trails
    ↓
drawToDisplay() — letterboxed 4:3 output to display canvas
    ↓
LaserEyes.update(latestLandmarks) — detect eye movement, spawn lasers
    ↓
LaserEyes.render(displayCtx) — draw active lasers on display canvas
```

---

## 3. MediaPipe Integration

### 3.1 Loading

```html
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh/face_mesh.js" crossorigin="anonymous"></script>
```

Loaded in the `<head>` section, after the existing `<title>`.

### 3.2 Initialization

```javascript
const faceMesh = new FaceMesh({locateFile: (file) => {
  return `https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh/${file}`;
}});
faceMesh.setOptions({
  maxNumFaces: 1,
  refineLandmarks: true,
  minDetectionConfidence: 0.5,
  minTrackingConfidence: 0.5
});
faceMesh.onResults((results) => {
  if (results.multiFaceLandmarks && results.multiFaceLandmarks.length > 0) {
    window.latestFaceLandmarks = results.multiFaceLandmarks[0];
  }
});
```

Initialized after `videoCapture` is created, inside `<script>`.

### 3.3 Frame Processing

MediaPipe processes every **2nd frame** to balance accuracy and performance:

```javascript
let frameCount = 0;
// Inside processFrame():
frameCount++;
if (frameCount % 2 === 0 && isRunning) {
  faceMesh.send({image: videoEl});
}
```

This yields ~15fps detection on a 30fps loop — sufficient for eye movement detection.

---

## 4. Component: LaserEyes

### 4.1 Eye Landmark Indices

MediaPipe Face Mesh returns 468 landmarks. We use the following indices for each eye:

| Eye | Landmarks |
|---|---|
| Left eye | 33, 133, 157, 158, 159, 160, 161, 162, 163 |
| Right eye | 362, 382, 384, 385, 386, 387, 388, 390, 398 |

The **center** of each eye is computed as the average of its landmarks:

```javascript
function getEyeCenter(landmarks, indices) {
  let x = 0, y = 0;
  for (const idx of indices) {
    x += landmarks[idx].x;
    y += landmarks[idx].y;
  }
  return { x: x / indices.length, y: y / indices.length };
}
```

Coordinates are normalized `[0.0, 1.0]`, relative to the video frame (640×480).

### 4.2 Eye Movement Detection

Each frame, compare current eye center with the previous frame:

```javascript
const dx = currentLeft.x - previousLeft.x;
const dy = currentLeft.y - previousLeft.y;
const distance = Math.sqrt(dx * dx + dy * dy);
```

**Threshold:** `distance > 0.015` (1.5% of screen size).  
If exceeded, spawn a laser from that eye in direction `(dx, dy)`.

The same logic applies independently to the right eye.

### 4.3 Laser Beam Object

```javascript
class LaserBeam {
  constructor(screenX, screenY, dirX, dirY, intensity) {
    this.x = screenX;      // Origin X (pixels)
    this.y = screenY;      // Origin Y (pixels)
    this.dirX = dirX;      // Normalized direction X
    this.dirY = dirY;      // Normalized direction Y
    this.intensity = intensity;  // 0.0 → 1.0 based on movement speed
    this.life = 1.0;       // 1.0 → 0.0 over lifetime
    this.maxLength = 80 + intensity * 150;  // 80px → 230px
    this.framesAlive = 0;
    this.maxFrames = 8;    // 8 frames at 30fps ≈ 0.27s
  }

  update() {
    this.framesAlive++;
    this.life = 1.0 - (this.framesAlive / this.maxFrames);
    return this.life > 0;
  }

  render(ctx) {
    if (this.life <= 0) return;

    const endX = this.x + this.dirX * this.maxLength * this.life;
    const endY = this.y + this.dirY * this.maxLength * this.life;
    const alpha = this.life;
    const width = 2 + this.intensity; // 2px → 3px

    // Glow effect: draw wide, low-opacity line first
    ctx.beginPath();
    ctx.moveTo(this.x, this.y);
    ctx.lineTo(endX, endY);
    ctx.strokeStyle = `rgba(168, 85, 247, ${alpha * 0.3})`; // Purple glow
    ctx.lineWidth = width * 4;
    ctx.lineCap = 'round';
    ctx.stroke();

    // Core beam: bright white-violet
    ctx.beginPath();
    ctx.moveTo(this.x, this.y);
    ctx.lineTo(endX, endY);
    ctx.strokeStyle = `rgba(200, 150, 255, ${alpha})`;
    ctx.lineWidth = width;
    ctx.lineCap = 'round';
    ctx.stroke();
  }
}
```

### 4.4 LaserEyes Manager

```javascript
class LaserEyes {
  constructor() {
    this.beams = [];
    this.previousLeft = null;
    this.previousRight = null;
    this.leftEyeIndices = [33, 133, 157, 158, 159, 160, 161, 162, 163];
    this.rightEyeIndices = [362, 382, 384, 385, 386, 387, 388, 390, 398];
    this.movementThreshold = 0.015;
  }

  update(landmarks, videoWidth, videoHeight) {
    if (!landmarks) return;

    const left = getEyeCenter(landmarks, this.leftEyeIndices);
    const right = getEyeCenter(landmarks, this.rightEyeIndices);

    // Convert normalized to screen coordinates (accounting for letterboxing)
    const leftScreen = this.toScreen(left, videoWidth, videoHeight);
    const rightScreen = this.toScreen(right, videoWidth, videoHeight);

    // Check left eye movement
    if (this.previousLeft) {
      const dx = left.x - this.previousLeft.x;
      const dy = left.y - this.previousLeft.y;
      const dist = Math.sqrt(dx * dx + dy * dy);
      if (dist > this.movementThreshold) {
        const dirLen = Math.sqrt(dx * dx + dy * dy) || 1;
        this.spawnBeam(leftScreen.x, leftScreen.y, dx / dirLen, dy / dirLen, dist / 0.05);
      }
    }

    // Check right eye movement
    if (this.previousRight) {
      const dx = right.x - this.previousRight.x;
      const dy = right.y - this.previousRight.y;
      const dist = Math.sqrt(dx * dx + dy * dy);
      if (dist > this.movementThreshold) {
        const dirLen = Math.sqrt(dx * dx + dy * dy) || 1;
        this.spawnBeam(rightScreen.x, rightScreen.y, dx / dirLen, dy / dirLen, dist / 0.05);
      }
    }

    this.previousLeft = left;
    this.previousRight = right;

    // Update all beams
    this.beams = this.beams.filter(beam => beam.update());
  }

  toScreen(normalized, videoWidth, videoHeight) {
    // Account for letterboxing: the 640×480 frame is centered in the display
    const targetAspect = 4 / 3;
    const windowAspect = displayCanvas.width / displayCanvas.height;
    let drawWidth, drawHeight, offsetX, offsetY;

    if (windowAspect > targetAspect) {
      drawHeight = displayCanvas.height;
      drawWidth = drawHeight * targetAspect;
      offsetX = (displayCanvas.width - drawWidth) / 2;
      offsetY = 0;
    } else {
      drawWidth = displayCanvas.width;
      drawHeight = drawWidth / targetAspect;
      offsetX = 0;
      offsetY = (displayCanvas.height - drawHeight) / 2;
    }

    // Scale from video coordinates to display coordinates
    const scaleX = drawWidth / videoWidth;
    const scaleY = drawHeight / videoHeight;

    return {
      x: offsetX + normalized.x * videoWidth * scaleX,
      y: offsetY + normalized.y * videoHeight * scaleY
    };
  }

  spawnBeam(x, y, dirX, dirY, intensity) {
    intensity = Math.min(1.0, Math.max(0.2, intensity));
    this.beams.push(new LaserBeam(x, y, dirX, dirY, intensity));
  }

  render(ctx) {
    for (const beam of this.beams) {
      beam.render(ctx);
    }
  }
}
```

---

## 5. Integration with Existing Frame Loop

Inside `processFrame()`, after `drawToDisplay(imageData)` and before `checkPerformance()`:

```javascript
      // Draw frame to display
      updateFrameBuffer(imageData);
      drawToDisplay(imageData);

      // Update and render laser eyes
      if (!window.laserEyes) {
        window.laserEyes = new LaserEyes();
      }
      if (window.latestFaceLandmarks) {
        window.laserEyes.update(window.latestFaceLandmarks, videoCapture.width, videoCapture.height);
      }
      window.laserEyes.render(displayCtx);

      checkPerformance();
```

The lasers are drawn **on top** of the display canvas after the purple video frame, so they appear as an overlay.

---

## 6. MediaPipe Frame Sending

Inside `processFrame()`, before any image processing:

```javascript
    function processFrame(timestamp) {
      if (!isRunning) return;

      requestAnimationFrame(processFrame);

      // Send frame to MediaPipe every 2nd frame
      frameCount++;
      if (frameCount % 2 === 0) {
        faceMesh.send({image: videoEl});
      }

      // ... rest of existing frame loop
```

A module-level `let frameCount = 0;` is declared near `let isRunning = false;`.

---

## 7. Performance Considerations

| Component | Estimated Cost |
|---|---|
| MediaPipe inference | ~15-25ms every 2nd frame (~12.5ms avg) |
| Laser update + render | ~0.5-1ms (few beams at a time) |
| Total overhead | ~5-8% frame budget on MacBook Air M1 |

If performance drops below 25fps, MediaPipe can be throttled to every 3rd frame without significant loss of reactivity.

---

## 8. Error Handling

- **MediaPipe fails to load:** Silently skip laser effect, app continues with existing effects. Log to console.
- **No face detected:** No landmarks saved, no lasers spawned. Normal operation continues.
- **Face lost mid-stream:** `previousLeft`/`previousRight` are reset on next detection to avoid false triggers.

---

## 9. Testing Strategy

- **Manual browser test:** Open app, allow webcam, look left/right. Confirm laser beams fire from eyes.
- **Blink test:** Blink rapidly — should trigger lasers.
- **Head move test:** Move head without moving eyes — lasers should NOT fire (threshold is on eye movement only).
- **Performance check:** Open DevTools → Performance tab. Confirm frame rate stays >25fps.

---

*Spec approved by user on 2025-06-11.*
