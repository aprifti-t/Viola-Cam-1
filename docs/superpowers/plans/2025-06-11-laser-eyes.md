# Laser Eyes Effect Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add MediaPipe Face Mesh integration to detect eye movement and spawn laser beams from the user's eyes when they move.

**Architecture:** MediaPipe Face Mesh (loaded via CDN) processes the hidden video element every 2nd frame to extract 468 face landmarks. The `LaserEyes` class tracks eye positions frame-by-frame, detects movement exceeding a threshold, and spawns `LaserBeam` objects that fade out over 8 frames. Lasers are rendered as an overlay on the display canvas after the purple video frame.

**Tech Stack:** Vanilla JavaScript, single-file HTML (`viola-cam.html`), MediaPipe Face Mesh via CDN.

---

## File Structure

| File | Action | Purpose |
|---|---|---|
| `viola-cam.html` | Modify | Add MediaPipe CDN script, `LaserBeam` class, `LaserEyes` class, `getEyeCenter` helper, MediaPipe initialization, frame loop integration |

---

### Task 1: Add MediaPipe CDN script

**Files:**
- Modify: `/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html`
  - Insert script tag in `<head>` after `<title>`

- [ ] **Step 1: Insert MediaPipe script**

Locate the `<title>Viola Cam</title>` line in `<head>`. Insert immediately after it:

```html
  <title>Viola Cam</title>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh/face_mesh.js" crossorigin="anonymous"></script>
```

Verify: the script tag is inside `<head>`, before `<style>`.

- [ ] **Step 2: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/VIOLA CAM"
git add viola-cam.html
git commit -m "chore: add MediaPipe Face Mesh CDN"
```

---

### Task 2: Add `getEyeCenter` helper function

**Files:**
- Modify: `/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html`
  - Insert the function before `class GlitchEngine` (around line 314)

- [ ] **Step 1: Insert `getEyeCenter` helper**

Locate `class GlitchEngine {` and insert immediately before it:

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

Verify: the function has the same indentation as the classes (4 spaces from left margin).

- [ ] **Step 2: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/VIOLA CAM"
git add viola-cam.html
git commit -m "feat: add getEyeCenter helper for MediaPipe landmarks"
```

---

### Task 3: Add `LaserBeam` class

**Files:**
- Modify: `/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html`
  - Insert the class after `getEyeCenter` helper and before `class GlitchEngine`

- [ ] **Step 1: Insert `LaserBeam` class**

Insert immediately after `getEyeCenter` function:

```javascript
    class LaserBeam {
      constructor(screenX, screenY, dirX, dirY, intensity) {
        this.x = screenX;
        this.y = screenY;
        this.dirX = dirX;
        this.dirY = dirY;
        this.intensity = Math.min(1.0, Math.max(0.2, intensity));
        this.life = 1.0;
        this.framesAlive = 0;
        this.maxFrames = 8;
        this.maxLength = 80 + this.intensity * 150;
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
        const width = 2 + this.intensity;

        ctx.beginPath();
        ctx.moveTo(this.x, this.y);
        ctx.lineTo(endX, endY);
        ctx.strokeStyle = `rgba(168, 85, 247, ${alpha * 0.3})`;
        ctx.lineWidth = width * 4;
        ctx.lineCap = 'round';
        ctx.stroke();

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

- [ ] **Step 2: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/VIOLA CAM"
git add viola-cam.html
git commit -m "feat: add LaserBeam class for eye laser effect"
```

---

### Task 4: Add `LaserEyes` class

**Files:**
- Modify: `/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html`
  - Insert the class after `LaserBeam` and before `class GlitchEngine`

- [ ] **Step 1: Insert `LaserEyes` class**

Insert immediately after `LaserBeam` class:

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

        const leftScreen = this.toScreen(left, videoWidth, videoHeight);
        const rightScreen = this.toScreen(right, videoWidth, videoHeight);

        if (this.previousLeft) {
          const dx = left.x - this.previousLeft.x;
          const dy = left.y - this.previousLeft.y;
          const dist = Math.sqrt(dx * dx + dy * dy);
          if (dist > this.movementThreshold) {
            const dirLen = Math.sqrt(dx * dx + dy * dy) || 1;
            this.spawnBeam(leftScreen.x, leftScreen.y, dx / dirLen, dy / dirLen, dist / 0.05);
          }
        }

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

        this.beams = this.beams.filter(beam => beam.update());
      }

      toScreen(normalized, videoWidth, videoHeight) {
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

- [ ] **Step 2: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/VIOLA CAM"
git add viola-cam.html
git commit -m "feat: add LaserEyes manager class"
```

---

### Task 5: Initialize MediaPipe Face Mesh

**Files:**
- Modify: `/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html`
  - Insert initialization code after `const videoCapture = new VideoCapture(videoEl);` (line 160)

- [ ] **Step 1: Insert MediaPipe initialization**

Locate:
```javascript
    const videoCapture = new VideoCapture(videoEl);
```

Insert immediately after it:

```javascript
    // Initialize MediaPipe Face Mesh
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

Verify: the initialization is inside `<script>` and has correct indentation.

- [ ] **Step 2: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/VIOLA CAM"
git add viola-cam.html
git commit -m "feat: initialize MediaPipe Face Mesh"
```

---

### Task 6: Wire MediaPipe and LaserEyes into the frame loop

**Files:**
- Modify: `/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html`
  - Two changes in `processFrame()`

- [ ] **Step 1: Add `frameCount` variable and MediaPipe frame sending**

Locate near the top of the script section:
```javascript
    let isRunning = false;
```

Insert after it:
```javascript
    let frameCount = 0;
```

Then locate inside `processFrame(timestamp)`:
```javascript
      requestAnimationFrame(processFrame);
```

Insert immediately after it:
```javascript
      frameCount++;
      if (frameCount % 2 === 0) {
        faceMesh.send({image: videoEl});
      }
```

- [ ] **Step 2: Add LaserEyes update and render**

Locate inside `processFrame()`:
```javascript
      // For now, just draw to display
      updateFrameBuffer(imageData);
      drawToDisplay(imageData);
      checkPerformance();
```

Replace with:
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

- [ ] **Step 3: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/VIOLA CAM"
git add viola-cam.html
git commit -m "feat: integrate MediaPipe and LaserEyes into frame loop"
```

---

### Task 7: Manual testing

- [ ] **Step 1: Open the app in a browser**

```bash
open "/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html"
```

- Click **"Attiva Viola Cam"** and allow webcam access.
- **Test 1 — Eye movement:** Look left/right/up/down. Observe purple laser beams shooting from your eyes.
- **Test 2 — Blink:** Blink rapidly. Observe if lasers fire (may trigger due to eyelid movement).
- **Test 3 — Head movement:** Move head without moving eyes. Lasers should NOT fire (threshold is eye-only).
- **Test 4 — No face:** Cover face. No lasers should appear. Uncover face. Lasers resume.
- **Test 5 — Performance:** Open DevTools console. Check for JS errors. Verify smooth frame rate.

---

## Self-Review Checklist

**1. Spec coverage:**
- ✅ MediaPipe CDN loading — Task 1
- ✅ `getEyeCenter` helper — Task 2
- ✅ `LaserBeam` class with glow + core beam — Task 3
- ✅ `LaserEyes` class with eye movement detection — Task 4
- ✅ MediaPipe initialization — Task 5
- ✅ Frame loop integration (every 2nd frame, update + render) — Task 6
- ✅ Manual testing steps — Task 7

**2. Placeholder scan:**
- ✅ No TBD, TODO, or vague instructions
- ✅ All code is complete and copy-paste ready

**3. Type / name consistency:**
- ✅ `FaceMesh` — class name from CDN
- ✅ `window.latestFaceLandmarks` — global variable
- ✅ `LaserBeam`, `LaserEyes` — class names
- ✅ `getEyeCenter(landmarks, indices)` — signature
- ✅ `movementThreshold = 0.015` — threshold value
- ✅ `frameCount % 2 === 0` — every 2nd frame
