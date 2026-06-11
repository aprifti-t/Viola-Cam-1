# Pollo Cam Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-file HTML webcam app that renders live video in purple CRT/glitch style with motion trails.

**Architecture:** Vanilla JS + HTML5 Canvas 2D. One file `pollo-cam.html` with no external dependencies. Hidden video element feeds an offscreen 640×480 canvas for pixel processing, then outputs to a fullscreen display canvas with 4:3 letterboxing.

**Tech Stack:** HTML5, CSS3, JavaScript (ES6+), Canvas 2D API, getUserMedia.

---

## File Structure

| File | Responsibility |
|------|--------------|
| `pollo-cam.html` | **Single self-contained file.** Contains: HTML structure, CSS styles, and all JavaScript modules inline. No external files. |

---

### Task 1: HTML/CSS Shell

**Files:**
- Create: `pollo-cam.html`

**Goal:** Create the base HTML structure, CSS reset, and fullscreen canvas layout.

- [ ] **Step 1: Write the HTML skeleton with CSS**

Write the following into `/Users/andreaprifti/Desktop/CODING/POLLO CAM/pollo-cam.html`:

```html
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pollo Cam</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html, body {
      width: 100%;
      height: 100%;
      background: #000;
      overflow: hidden;
      font-family: 'Courier New', monospace;
      color: #a855f7;
    }
    #start-screen {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      width: 100vw;
      height: 100vh;
      position: absolute;
      top: 0;
      left: 0;
      z-index: 10;
    }
    #start-screen h1 {
      font-size: 2rem;
      margin-bottom: 2rem;
      text-shadow: 0 0 10px #a855f7;
    }
    #start-btn {
      padding: 1rem 2rem;
      font-size: 1.2rem;
      background: transparent;
      border: 2px solid #a855f7;
      color: #a855f7;
      cursor: pointer;
      font-family: inherit;
      text-transform: uppercase;
      letter-spacing: 2px;
      transition: all 0.3s;
    }
    #start-btn:hover {
      background: #a855f7;
      color: #000;
      box-shadow: 0 0 20px #a855f7;
    }
    #video-hidden {
      display: none;
    }
    #display-canvas {
      position: absolute;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      image-rendering: pixelated;
      cursor: none;
    }
    #error-msg {
      display: none;
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      text-align: center;
      font-size: 1.2rem;
      z-index: 20;
    }
    #info-overlay {
      display: none;
      position: absolute;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(0, 0, 0, 0.8);
      border: 1px solid #a855f7;
      padding: 1rem 2rem;
      font-size: 0.9rem;
      z-index: 15;
      text-align: center;
    }
  </style>
</head>
<body>
  <div id="start-screen">
    <h1>POLLO CAM</h1>
    <button id="start-btn">Attiva Webcam</button>
  </div>
  <div id="error-msg"></div>
  <div id="info-overlay">Tap/click per nascondere • Pollo Cam v1.0</div>
  <video id="video-hidden" autoplay playsinline muted></video>
  <canvas id="display-canvas"></canvas>

  <script>
    // JavaScript will be added in subsequent tasks
    console.log('Pollo Cam shell loaded');
  </script>
</body>
</html>
```

- [ ] **Step 2: Verify the file opens**

Run:
```bash
open "/Users/andreaprifti/Desktop/CODING/POLLO CAM/pollo-cam.html"
```

Expected: Browser opens showing black screen with "POLLO CAM" in purple and "Attiva Webcam" button.

- [ ] **Step 3: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/POLLO CAM"
git init
git add pollo-cam.html
git commit -m "feat: add HTML/CSS shell for Pollo Cam"
```

---

### Task 2: VideoCapture Module

**Files:**
- Modify: `pollo-cam.html` (inside `<script>` tag)

**Goal:** Implement webcam capture via getUserMedia with error handling and start button logic.

- [ ] **Step 1: Add VideoCapture class and start button handler**

Replace the entire `<script>` content in `pollo-cam.html` with:

```javascript
class VideoCapture {
  constructor(videoElement) {
    this.video = videoElement;
    this.stream = null;
    this.onError = null;
    this.onSuccess = null;
  }

  async start() {
    try {
      const constraints = {
        video: {
          width: { ideal: 640 },
          height: { ideal: 480 },
          facingMode: 'user'
        },
        audio: false
      };

      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        throw new Error('Browser non compatibile. Usa Chrome, Firefox o Safari.');
      }

      this.stream = await navigator.mediaDevices.getUserMedia(constraints);
      this.video.srcObject = this.stream;
      await this.video.play();

      if (this.onSuccess) this.onSuccess();
    } catch (err) {
      let msg = err.message;
      if (err.name === 'NotAllowedError') {
        msg = 'Abilita la webcam per continuare';
      } else if (err.name === 'NotFoundError') {
        msg = 'Nessuna webcam trovata';
      }
      if (this.onError) this.onError(msg);
    }
  }

  stop() {
    if (this.stream) {
      this.stream.getTracks().forEach(track => track.stop());
      this.stream = null;
    }
  }

  get width() {
    return this.video.videoWidth || 640;
  }

  get height() {
    return this.video.videoHeight || 480;
  }
}

// DOM elements
const startScreen = document.getElementById('start-screen');
const startBtn = document.getElementById('start-btn');
const errorMsg = document.getElementById('error-msg');
const videoEl = document.getElementById('video-hidden');

const videoCapture = new VideoCapture(videoEl);

videoCapture.onError = (msg) => {
  errorMsg.textContent = msg;
  errorMsg.style.display = 'block';
  startBtn.disabled = false;
  startBtn.textContent = 'Riprova';
};

videoCapture.onSuccess = () => {
  startScreen.style.display = 'none';
  errorMsg.style.display = 'none';
  // Frame loop will start here in later tasks
  console.log('Webcam active, resolution:', videoCapture.width, 'x', videoCapture.height);
};

startBtn.addEventListener('click', () => {
  startBtn.disabled = true;
  startBtn.textContent = 'Attendere...';
  videoCapture.start();
});
```

- [ ] **Step 2: Test webcam capture**

Open the file in browser and click "Attiva Webcam".
Expected: Browser asks for webcam permission. After granting, start screen disappears and console logs resolution.

- [ ] **Step 3: Test error handling**

Deny webcam permission and reload. Click button.
Expected: "Abilita la webcam per continuare" appears, button becomes "Riprova".

- [ ] **Step 4: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/POLLO CAM"
git add pollo-cam.html
git commit -m "feat: add VideoCapture with getUserMedia and error handling"
```

---

### Task 3: Offscreen Canvas and Frame Loop

**Files:**
- Modify: `pollo-cam.html` (inside `<script>` tag)

**Goal:** Set up the processing pipeline: offscreen canvas, frame buffer, and throttled 30fps loop.

- [ ] **Step 1: Add canvas setup and frame loop**

Append the following code at the end of the `<script>` tag (after the existing code), before the closing `</script>`:

```javascript
// Canvas setup
const displayCanvas = document.getElementById('display-canvas');
const displayCtx = displayCanvas.getContext('2d');

let offscreenCanvas, offscreenCtx;
let frameBuffer = [];
const MAX_BUFFER_SIZE = 5;
let lastFrameTime = 0;
const TARGET_FPS = 30;
const FRAME_INTERVAL = 1000 / TARGET_FPS;

function resizeDisplay() {
  displayCanvas.width = window.innerWidth;
  displayCanvas.height = window.innerHeight;
  displayCtx.imageSmoothingEnabled = false;
}

window.addEventListener('resize', resizeDisplay);
resizeDisplay();

function initOffscreen(width, height) {
  offscreenCanvas = document.createElement('canvas');
  offscreenCanvas.width = width;
  offscreenCanvas.height = height;
  offscreenCtx = offscreenCanvas.getContext('2d', { willReadFrequently: true });
}

function updateFrameBuffer(imageData) {
  frameBuffer.unshift(imageData);
  if (frameBuffer.length > MAX_BUFFER_SIZE) {
    frameBuffer.pop();
  }
}

let isRunning = false;

function processFrame(timestamp) {
  if (!isRunning) return;

  requestAnimationFrame(processFrame);

  const elapsed = timestamp - lastFrameTime;
  if (elapsed < FRAME_INTERVAL) return;
  lastFrameTime = timestamp - (elapsed % FRAME_INTERVAL);

  // Draw current video frame to offscreen canvas
  offscreenCtx.drawImage(videoEl, 0, 0, offscreenCanvas.width, offscreenCanvas.height);

  // Get pixel data
  const imageData = offscreenCtx.getImageData(0, 0, offscreenCanvas.width, offscreenCanvas.height);
  const data = imageData.data;

  // TODO: Color processing, glitch, motion detection will be added here

  // For now, just draw to display
  updateFrameBuffer(imageData);
  drawToDisplay(imageData);
}

function drawToDisplay(imageData) {
  // Clear display
  displayCtx.fillStyle = '#000';
  displayCtx.fillRect(0, 0, displayCanvas.width, displayCanvas.height);

  // Calculate letterbox dimensions (4:3 aspect ratio)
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

  // Create temporary canvas for pixel data
  const tempCanvas = document.createElement('canvas');
  tempCanvas.width = imageData.width;
  tempCanvas.height = imageData.height;
  const tempCtx = tempCanvas.getContext('2d');
  tempCtx.putImageData(imageData, 0, 0);

  displayCtx.drawImage(tempCanvas, offsetX, offsetY, drawWidth, drawHeight);
}

// Override onSuccess to start the loop
const originalOnSuccess = videoCapture.onSuccess;
videoCapture.onSuccess = () => {
  originalOnSuccess();
  const w = videoCapture.width;
  const h = videoCapture.height;
  initOffscreen(w, h);
  isRunning = true;
  lastFrameTime = performance.now();
  requestAnimationFrame(processFrame);
};
```

- [ ] **Step 2: Test frame loop**

Open in browser, click "Attiva Webcam".
Expected: Video appears in letterbox 4:3 on screen. No effects yet, just raw webcam feed.

- [ ] **Step 3: Verify 30fps throttling**

Open browser DevTools console and run:
```javascript
let frameCount = 0;
const origProcess = processFrame;
window.processFrame = function(ts) { frameCount++; origProcess(ts); };
setInterval(() => { console.log('FPS:', frameCount); frameCount = 0; }, 1000);
```
Expected: FPS hovers around 30 (not 60).

- [ ] **Step 4: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/POLLO CAM"
git add pollo-cam.html
git commit -m "feat: add offscreen canvas, frame buffer, and 30fps loop"
```

---

### Task 4: ColorProcessor (Purple Tint)

**Files:**
- Modify: `pollo-cam.html` (inside `<script>` tag)

**Goal:** Convert every pixel to purple while preserving luminosity.

- [ ] **Step 1: Add RGB-to-HSL and purple conversion functions**

Insert the following code **before** the `processFrame` function definition:

```javascript
// Color conversion helpers
function rgbToHsl(r, g, b) {
  r /= 255; g /= 255; b /= 255;
  const max = Math.max(r, g, b);
  const min = Math.min(r, g, b);
  let h, s, l = (max + min) / 2;

  if (max === min) {
    h = s = 0;
  } else {
    const d = max - min;
    s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
    switch (max) {
      case r: h = (g - b) / d + (g < b ? 6 : 0); break;
      case g: h = (b - r) / d + 2; break;
      case b: h = (r - g) / d + 4; break;
    }
    h /= 6;
  }
  return [h * 360, s * 100, l * 100];
}

function hslToRgb(h, s, l) {
  h /= 360; s /= 100; l /= 100;
  let r, g, b;
  if (s === 0) {
    r = g = b = l;
  } else {
    const hue2rgb = (p, q, t) => {
      if (t < 0) t += 1;
      if (t > 1) t -= 1;
      if (t < 1/6) return p + (q - p) * 6 * t;
      if (t < 1/2) return q;
      if (t < 2/3) return p + (q - p) * (2/3 - t) * 6;
      return p;
    };
    const q = l < 0.5 ? l * (1 + s) : l + s - l * s;
    const p = 2 * l - q;
    r = hue2rgb(p, q, h + 1/3);
    g = hue2rgb(p, q, h);
    b = hue2rgb(p, q, h - 1/3);
  }
  return [Math.round(r * 255), Math.round(g * 255), Math.round(b * 255)];
}

function toPurple(r, g, b) {
  const [h, s, l] = rgbToHsl(r, g, b);
  // Force hue to purple (270°), keep high saturation, preserve lightness
  const newS = Math.min(100, Math.max(80, s));
  return hslToRgb(270, newS, l);
}

function applyPurpleTint(imageData) {
  const data = imageData.data;
  for (let i = 0; i < data.length; i += 4) {
    const [nr, ng, nb] = toPurple(data[i], data[i + 1], data[i + 2]);
    data[i] = nr;
    data[i + 1] = ng;
    data[i + 2] = nb;
    // Alpha stays as is
  }
}
```

- [ ] **Step 2: Integrate into processFrame**

Find this comment in `processFrame`:
```javascript
  // TODO: Color processing, glitch, motion detection will be added here
```

Replace it with:
```javascript
  // Apply purple tint
  applyPurpleTint(imageData);
```

- [ ] **Step 3: Test purple tint**

Open in browser, activate webcam.
Expected: Everything on screen is tinted purple (skin, background, objects). Colors may vary in lightness but all have purple hue.

- [ ] **Step 4: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/POLLO CAM"
git add pollo-cam.html
git commit -m "feat: add purple color processor (HSL hue shift to 270°)"
```

---

### Task 5: GlitchEngine

**Files:**
- Modify: `pollo-cam.html` (inside `<script>` tag)

**Goal:** Add CRT-style glitch effects: scan lines, chromatic aberration, digital noise, block distortion, flicker.

- [ ] **Step 1: Add GlitchEngine class**

Insert the following code **before** the `processFrame` function definition (after ColorProcessor functions):

```javascript
class GlitchEngine {
  constructor(width, height) {
    this.width = width;
    this.height = height;
    this.flickerCounter = 0;
    this.nextFlicker = Math.floor(Math.random() * 4) + 2; // 2-6 frames
    this.flickerAmount = 1.0;
  }

  applyScanLines(data) {
    for (let y = 0; y < this.height; y += 2) {
      const rowStart = y * this.width * 4;
      for (let x = 0; x < this.width; x++) {
        const idx = rowStart + x * 4;
        data[idx] = 0;
        data[idx + 1] = 0;
        data[idx + 2] = 0;
      }
    }
  }

  applyChromaticAberration(imageData) {
    const data = imageData.data;
    const width = this.width;
    const height = this.height;
    const shift = 2;
    const newData = new Uint8ClampedArray(data);

    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width; x++) {
        const idx = (y * width + x) * 4;

        // Red shift right
        const rX = Math.min(width - 1, x + shift);
        const rIdx = (y * width + rX) * 4;
        newData[idx] = data[rIdx];

        // Blue shift left
        const bX = Math.max(0, x - shift);
        const bIdx = (y * width + bX) * 4;
        newData[idx + 2] = data[bIdx];

        // Green stays
        newData[idx + 1] = data[idx + 1];
      }
    }

    data.set(newData);
  }

  applyNoise(data) {
    const totalPixels = this.width * this.height;
    const noiseCount = Math.floor(totalPixels * 0.05); // 5% noise

    for (let i = 0; i < noiseCount; i++) {
      const idx = Math.floor(Math.random() * totalPixels) * 4;
      const isPurple = Math.random() > 0.3;
      if (isPurple) {
        data[idx] = 150 + Math.floor(Math.random() * 105);     // R
        data[idx + 1] = 50 + Math.floor(Math.random() * 50);   // G
        data[idx + 2] = 200 + Math.floor(Math.random() * 55);  // B
      } else {
        data[idx] = 0;
        data[idx + 1] = 0;
        data[idx + 2] = 0;
      }
    }
  }

  applyBlockDistortion(imageData) {
    const data = imageData.data;
    const width = this.width;
    const height = this.height;
    const blockSize = 8;
    const newData = new Uint8ClampedArray(data);

    for (let by = 0; by < height; by += blockSize) {
      for (let bx = 0; bx < width; bx += blockSize) {
        if (Math.random() > 0.92) { // ~8% of blocks affected
          const shift = Math.floor(Math.random() * 9) - 4; // -4 to +4

          for (let y = 0; y < blockSize; y++) {
            for (let x = 0; x < blockSize; x++) {
              const srcY = by + y;
              const srcX = bx + x;
              const dstX = Math.max(0, Math.min(width - 1, srcX + shift));
              const dstY = srcY;

              if (srcY < height && dstY < height) {
                const srcIdx = (srcY * width + srcX) * 4;
                const dstIdx = (dstY * width + dstX) * 4;
                newData[dstIdx] = data[srcIdx];
                newData[dstIdx + 1] = data[srcIdx + 1];
                newData[dstIdx + 2] = data[srcIdx + 2];
              }
            }
          }
        }
      }
    }

    data.set(newData);
  }

  applyFlicker(data) {
    this.flickerCounter++;
    if (this.flickerCounter >= this.nextFlicker) {
      this.flickerAmount = 0.9 + Math.random() * 0.2; // 0.9 to 1.1
      this.flickerCounter = 0;
      this.nextFlicker = Math.floor(Math.random() * 4) + 2;
    }

    for (let i = 0; i < data.length; i += 4) {
      data[i] = Math.min(255, Math.floor(data[i] * this.flickerAmount));
      data[i + 1] = Math.min(255, Math.floor(data[i + 1] * this.flickerAmount));
      data[i + 2] = Math.min(255, Math.floor(data[i + 2] * this.flickerAmount));
    }
  }

  process(imageData) {
    const data = imageData.data;
    this.applyScanLines(data);
    this.applyChromaticAberration(imageData);
    this.applyNoise(data);
    this.applyBlockDistortion(imageData);
    this.applyFlicker(data);
  }
}
```

- [ ] **Step 2: Instantiate and integrate GlitchEngine**

Find this line in `processFrame`:
```javascript
  // Apply purple tint
  applyPurpleTint(imageData);
```

Replace it with:
```javascript
  // Apply purple tint
  applyPurpleTint(imageData);

  // Apply glitch effects
  if (!window.glitchEngine) {
    window.glitchEngine = new GlitchEngine(offscreenCanvas.width, offscreenCanvas.height);
  }
  window.glitchEngine.process(imageData);
```

- [ ] **Step 3: Test glitch effects**

Open in browser, activate webcam.
Expected:
- Horizontal black scan lines visible
- Slight color fringing (chromatic aberration) at edges
- Random purple/black speckles (noise)
- Occasional horizontal block shifts
- Subtle brightness flickering every few frames

- [ ] **Step 4: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/POLLO CAM"
git add pollo-cam.html
git commit -m "feat: add GlitchEngine with scan lines, chromatic aberration, noise, blocks, flicker"
```

---

### Task 6: MotionDetector

**Files:**
- Modify: `pollo-cam.html` (inside `<script>` tag)

**Goal:** Detect motion by comparing current frame to previous frame.

- [ ] **Step 1: Add MotionDetector class**

Insert the following code **before** the `processFrame` function definition (after GlitchEngine):

```javascript
class MotionDetector {
  constructor(width, height) {
    this.width = width;
    this.height = height;
    this.previousFrame = null;
    this.motionThreshold = 30;
    this.subsample = 4; // Check every 4th pixel for performance
  }

  detect(imageData) {
    const data = imageData.data;
    const totalPixels = this.width * this.height;
    const motionMask = new Uint8Array(totalPixels); // 0 = no motion, 1 = motion

    if (!this.previousFrame) {
      this.previousFrame = new Uint8ClampedArray(data);
      return motionMask; // No motion on first frame
    }

    for (let i = 0; i < data.length; i += 4 * this.subsample) {
      const pixelIdx = i / 4;
      const rDiff = Math.abs(data[i] - this.previousFrame[i]);
      const gDiff = Math.abs(data[i + 1] - this.previousFrame[i + 1]);
      const bDiff = Math.abs(data[i + 2] - this.previousFrame[i + 2]);

      if (rDiff > this.motionThreshold || gDiff > this.motionThreshold || bDiff > this.motionThreshold) {
        motionMask[pixelIdx] = 1;
      }
    }

    // Update previous frame
    this.previousFrame.set(data);

    return motionMask;
  }
}
```

- [ ] **Step 2: Integrate motion detection into processFrame**

Find this code in `processFrame`:
```javascript
  // Apply glitch effects
  if (!window.glitchEngine) {
    window.glitchEngine = new GlitchEngine(offscreenCanvas.width, offscreenCanvas.height);
  }
  window.glitchEngine.process(imageData);
```

Replace it with:
```javascript
  // Apply glitch effects
  if (!window.glitchEngine) {
    window.glitchEngine = new GlitchEngine(offscreenCanvas.width, offscreenCanvas.height);
  }
  window.glitchEngine.process(imageData);

  // Detect motion
  if (!window.motionDetector) {
    window.motionDetector = new MotionDetector(offscreenCanvas.width, offscreenCanvas.height);
  }
  const motionMask = window.motionDetector.detect(imageData);
```

- [ ] **Step 3: Test motion detection**

Open in browser, activate webcam. Stand still, then move your hand.
Expected: Console can log mask if you add debug, but visual effect comes in next task.

- [ ] **Step 4: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/POLLO CAM"
git add pollo-cam.html
git commit -m "feat: add MotionDetector with pixel diff and subsampling"
```

---

### Task 7: MotionTrailRenderer

**Files:**
- Modify: `pollo-cam.html` (inside `<script>` tag)

**Goal:** Overlay decaying previous frames where motion is detected.

- [ ] **Step 1: Add MotionTrailRenderer class**

Insert the following code **before** the `processFrame` function definition (after MotionDetector):

```javascript
class MotionTrailRenderer {
  constructor() {
    this.alphas = [0.6, 0.4, 0.2, 0.1]; // Decay for frame-1, frame-2, frame-3, frame-4
  }

  render(currentImageData, frameBuffer, motionMask) {
    const data = currentImageData.data;
    const width = currentImageData.width;
    const height = currentImageData.height;

    // We need at least 2 frames in buffer to render trails
    if (frameBuffer.length < 2) return;

    // Apply trails from older frames
    for (let f = 1; f < Math.min(frameBuffer.length, this.alphas.length + 1); f++) {
      const alpha = this.alphas[f - 1];
      const oldData = frameBuffer[f].data;

      for (let i = 0; i < data.length; i += 4) {
        const pixelIdx = i / 4;
        if (motionMask[pixelIdx]) {
          // Blend old frame with current using alpha
          data[i] = Math.min(255, data[i] + oldData[i] * alpha);
          data[i + 1] = Math.min(255, data[i + 1] + oldData[i + 1] * alpha);
          data[i + 2] = Math.min(255, data[i + 2] + oldData[i + 2] * alpha);
        }
      }
    }
  }
}
```

- [ ] **Step 2: Integrate motion trails into processFrame**

Find this code in `processFrame`:
```javascript
  // Detect motion
  if (!window.motionDetector) {
    window.motionDetector = new MotionDetector(offscreenCanvas.width, offscreenCanvas.height);
  }
  const motionMask = window.motionDetector.detect(imageData);
```

Replace it with:
```javascript
  // Detect motion
  if (!window.motionDetector) {
    window.motionDetector = new MotionDetector(offscreenCanvas.width, offscreenCanvas.height);
  }
  const motionMask = window.motionDetector.detect(imageData);

  // Apply motion trails
  if (!window.motionTrailRenderer) {
    window.motionTrailRenderer = new MotionTrailRenderer();
  }
  window.motionTrailRenderer.render(imageData, frameBuffer, motionMask);
```

- [ ] **Step 3: Test motion trails**

Open in browser, activate webcam. Move your hand across the frame.
Expected: You see ghosting/trails behind moving objects. The faster you move, the longer the trail.

- [ ] **Step 4: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/POLLO CAM"
git add pollo-cam.html
git commit -m "feat: add MotionTrailRenderer with alpha-decay ghosting"
```

---

### Task 8: UI/UX Polish

**Files:**
- Modify: `pollo-cam.html` (inside `<script>` tag)

**Goal:** Add info overlay toggle, cursor management, and performance monitoring.

- [ ] **Step 1: Add UI interactions and performance monitor**

Append the following code at the very end of the `<script>` tag, before `</script>`:

```javascript
// UI / UX
const infoOverlay = document.getElementById('info-overlay');
let infoVisible = false;

function toggleInfo() {
  infoVisible = !infoVisible;
  infoOverlay.style.display = infoVisible ? 'block' : 'none';
  if (infoVisible) {
    displayCanvas.style.cursor = 'default';
    setTimeout(() => {
      if (infoVisible) toggleInfo();
    }, 3000);
  } else {
    displayCanvas.style.cursor = 'none';
  }
}

displayCanvas.addEventListener('click', toggleInfo);

// Performance monitoring
let perfFrameCount = 0;
let perfLastTime = performance.now();
let currentResolution = { width: 640, height: 480 };

function checkPerformance() {
  perfFrameCount++;
  const now = performance.now();
  if (now - perfLastTime >= 1000) {
    const fps = perfFrameCount;
    perfFrameCount = 0;
    perfLastTime = now;

    if (fps < 15 && currentResolution.width === 640) {
      // Downgrade to 320x240
      currentResolution = { width: 320, height: 240 };
      initOffscreen(320, 240);
      window.glitchEngine = new GlitchEngine(320, 240);
      window.motionDetector = new MotionDetector(320, 240);
      console.log('Performance low, downgraded to 320x240');
      // Show brief toast (optional)
      infoOverlay.textContent = 'Low performance - downscaled';
      infoOverlay.style.display = 'block';
      setTimeout(() => { if (!infoVisible) infoOverlay.style.display = 'none'; }, 2000);
    }
  }
}

// Hook performance check into processFrame
// Add at the end of processFrame, after drawToDisplay:
// checkPerformance();
```

- [ ] **Step 2: Hook performance check into processFrame**

Find this code in `processFrame`:
```javascript
  updateFrameBuffer(imageData);
  drawToDisplay(imageData);
}
```

Replace it with:
```javascript
  updateFrameBuffer(imageData);
  drawToDisplay(imageData);
  checkPerformance();
}
```

- [ ] **Step 3: Test UI interactions**

Open in browser, activate webcam.
- Click/tap on canvas: info overlay appears for 3 seconds, cursor visible
- Wait 3 seconds: overlay auto-hides, cursor hidden
- Click again: overlay reappears

- [ ] **Step 4: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/POLLO CAM"
git add pollo-cam.html
git commit -m "feat: add UI polish - info overlay, cursor toggle, performance auto-downgrade"
```

---

### Task 9: Reconnection and Error Recovery

**Files:**
- Modify: `pollo-cam.html` (inside `<script>` tag)

**Goal:** Handle webcam disconnection with auto-retry logic.

- [ ] **Step 1: Add reconnection logic**

Insert the following code **after** the `VideoCapture` class definition (but before the DOM elements section):

```javascript
let reconnectAttempts = 0;
const MAX_RECONNECT_ATTEMPTS = 5;
const RECONNECT_INTERVAL = 3000;

function scheduleReconnect() {
  if (reconnectAttempts >= MAX_RECONNECT_ATTEMPTS) {
    errorMsg.textContent = 'Webcam disconnessa. Ricarica la pagina per riprovare.';
    errorMsg.style.display = 'block';
    return;
  }

  reconnectAttempts++;
  console.log(`Reconnect attempt ${reconnectAttempts}/${MAX_RECONNECT_ATTEMPTS}`);

  setTimeout(() => {
    videoCapture.stop();
    videoCapture.start();
  }, RECONNECT_INTERVAL);
}

// Monitor video element for ended/errors
videoEl.addEventListener('ended', () => {
  console.log('Video stream ended');
  isRunning = false;
  scheduleReconnect();
});

videoEl.addEventListener('error', (e) => {
  console.log('Video error:', e);
  isRunning = false;
  scheduleReconnect();
});
```

**Note:** This code references `videoEl` and `errorMsg` which are declared later. Move the `const videoEl = ...` and `const errorMsg = ...` declarations **above** this block, or add the event listeners after the DOM element declarations.

The correct placement is: after all DOM element `const` declarations, add the event listeners.

- [ ] **Step 2: Test reconnection (simulated)**

Hard to test real disconnection, but verify:
- Open browser, start webcam
- Check console logs if you manually disable webcam in OS settings
- Error message should appear after max attempts

- [ ] **Step 3: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/POLLO CAM"
git add pollo-cam.html
git commit -m "feat: add webcam disconnection detection and auto-retry logic"
```

---

### Task 10: Manual Testing & Verification

**Files:**
- Test: `pollo-cam.html` (manual browser testing)

**Goal:** Run through all success criteria from the design spec.

- [ ] **Step 1: Test on desktop (Chrome)**

Open `pollo-cam.html` in Chrome:
1. Click "Attiva Webcam" → grant permission
2. Verify screen is purple-tinted
3. Verify scan lines visible
4. Move hand → verify motion trails/ghosting
5. Verify chromatic aberration at edges
6. Verify noise speckles
7. Verify block distortion occasionally
8. Verify flicker
9. Click canvas → info overlay appears, hides after 3s
10. Resize window → letterbox adjusts

- [ ] **Step 2: Test on mobile (if available)**

Open same file on phone browser:
1. Grant camera permission
2. Verify same effects work
3. Verify tap toggles info overlay
4. Verify performance is acceptable

- [ ] **Step 3: Test error scenarios**

1. Deny permission → "Abilita la webcam per continuare"
2. Block webcam in OS → verify retry attempts in console, then error message
3. Open in very old browser → "Browser non compatibile"

- [ ] **Step 4: Verify single-file, offline, no dependencies**

```bash
# Verify no external requests
grep -n "http" pollo-cam.html || echo "No external HTTP references found"
grep -n "src=" pollo-cam.html | grep -v "srcObject" || echo "No external src attributes"
```

Expected: No external HTTP references, no external script/css links.

- [ ] **Step 5: Final commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/POLLO CAM"
git add pollo-cam.html
git commit -m "chore: final manual testing verification complete"
```

---

## Self-Review Checklist

- [ ] **Spec coverage:** Each section of the design spec is implemented:
  - Single file ✓
  - 640×480 resolution ✓
  - Purple tint (hue 270°) ✓
  - Scan lines ✓
  - Chromatic aberration ✓
  - Digital noise (5%) ✓
  - Block distortion ✓
  - Flicker ✓
  - Motion detection ✓
  - Motion trails with decay ✓
  - 30fps throttling ✓
  - 4:3 letterbox ✓
  - Error handling ✓
  - UI/UX (start screen, info overlay) ✓
  - Performance auto-downgrade ✓

- [ ] **Placeholder scan:** No TBD, TODO, or "implement later" in the plan.

- [ ] **Type consistency:** All classes and functions use consistent naming and signatures throughout tasks.

- [ ] **No external dependencies:** The final file contains everything needed.

---

**Plan saved to:** `docs/superpowers/plans/2025-06-09-pollicam-plan.md`

**Execution options:**

1. **Subagent-Driven (recommended)** — I dispatch a fresh subagent per task, review between tasks, fast iteration
2. **Inline Execution** — Execute tasks in this session using `executing-plans`, batch execution with checkpoints

Which approach do you want?