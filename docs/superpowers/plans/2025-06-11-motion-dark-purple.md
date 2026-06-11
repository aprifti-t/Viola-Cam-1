# Motion Dark Purple Effect Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a pixel-level effect where moving areas of the webcam frame become a darker near-black purple, with smooth intensity-based blending and temporal decay.

**Architecture:** The `MotionDarkPurple` class maintains a per-pixel motion accumulator and a copy of the previous frame. It computes continuous motion strength per pixel, curves it quadratically, and blends normal purple toward a dynamically-computed dark purple. The effect is inserted into the existing frame loop immediately after `applyPurpleTint()` and before `GlitchEngine.process()`.

**Tech Stack:** Vanilla JavaScript, single-file HTML (`viola-cam.html`), no dependencies.

---

## File Structure

| File | Action | Purpose |
|---|---|---|
| `viola-cam.html` | Modify | Add `MotionDarkPurple` class and wire it into `processFrame()` |

---

### Task 1: Add the `MotionDarkPurple` class

**Files:**
- Modify: `/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html`
  - Insert the new class immediately after the existing `MotionTrailRenderer` class (around line 509).

- [ ] **Step 1: Insert the `MotionDarkPurple` class**

Insert the following class definition **after** the closing `}` of `class MotionTrailRenderer` and **before** the `function processFrame(timestamp)` declaration:

```javascript
    class MotionDarkPurple {
      constructor(width, height) {
        this.width = width;
        this.height = height;
        this.previousFrame = new Uint8ClampedArray(width * height * 4);
        this.tempFrame = new Uint8ClampedArray(width * height * 4);
        this.motionAccumulator = new Float32Array(width * height);
        this.hasPrevious = false;
      }

      process(imageData) {
        const data = imageData.data;
        const totalPixels = this.width * this.height;

        // Backup current frame (pre-modification) for next frame's comparison
        this.tempFrame.set(data);

        if (!this.hasPrevious) {
          this.previousFrame.set(data);
          this.hasPrevious = true;
          return;
        }

        for (let i = 0; i < totalPixels; i++) {
          const idx = i * 4;

          // Compute raw motion strength vs previous frame
          const rDiff = Math.abs(data[idx] - this.previousFrame[idx]);
          const gDiff = Math.abs(data[idx + 1] - this.previousFrame[idx + 1]);
          const bDiff = Math.abs(data[idx + 2] - this.previousFrame[idx + 2]);
          const motionStrength = (rDiff + gDiff + bDiff) / (255 * 3);

          // Accumulate with temporal smoothing (decay when motion stops)
          this.motionAccumulator[i] = Math.max(motionStrength, this.motionAccumulator[i] * 0.85);

          // Quadratic curve for punchy response
          const curve = this.motionAccumulator[i] * this.motionAccumulator[i];

          // Blend toward dark purple if curve is significant
          if (curve > 0.01) {
            const darkR = data[idx] * 0.15;
            const darkG = data[idx + 1] * 0.05;
            const darkB = data[idx + 2] * 0.35;

            data[idx] = data[idx] + (darkR - data[idx]) * curve;
            data[idx + 1] = data[idx + 1] + (darkG - data[idx + 1]) * curve;
            data[idx + 2] = data[idx + 2] + (darkB - data[idx + 2]) * curve;
          }
        }

        // Set the backup (pre-modification frame) as the next previousFrame
        this.previousFrame.set(this.tempFrame);
      }
    }
```

Verify: the new class sits between `MotionTrailRenderer` and `processFrame`, keeping the same indentation level as the other classes.

---

### Task 2: Wire `MotionDarkPurple` into the frame loop

**Files:**
- Modify: `/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html`
  - Inside `function processFrame(timestamp)`, after `applyPurpleTint(imageData)` and before the glitch-engine block.

- [ ] **Step 2: Add the motion-dark-purple call inside `processFrame()`**

Locate this existing block in `processFrame`:

```javascript
      // Apply purple tint
      applyPurpleTint(imageData);

      // Apply glitch effects
      if (!window.glitchEngine) {
```

Insert the motion-dark-purple block between them so it becomes:

```javascript
      // Apply purple tint
      applyPurpleTint(imageData);

      // Apply motion dark purple
      if (!window.motionDarkPurple) {
        window.motionDarkPurple = new MotionDarkPurple(offscreenCanvas.width, offscreenCanvas.height);
      }
      window.motionDarkPurple.process(imageData);

      // Apply glitch effects
      if (!window.glitchEngine) {
```

Verify: the order of operations is now:
1. `applyPurpleTint`
2. `MotionDarkPurple.process`
3. `GlitchEngine.process`
4. `MotionDetector.detect`
5. `MotionTrailRenderer.render`

---

### Task 3: Commit the changes

- [ ] **Step 3: Commit**

```bash
cd "/Users/andreaprifti/Desktop/CODING/VIOLA CAM"
git add viola-cam.html
git commit -m "feat: add motion dark purple effect"
```

---

### Task 4: Manual testing

- [ ] **Step 4: Open the app in a browser**

```bash
open "/Users/andreaprifti/Desktop/CODING/VIOLA CAM/viola-cam.html"
```

- Click **"Attiva Viola Cam"** and allow webcam access.
- **Test 1 — Slow motion:** Move your hand slowly. Observe that the hand area smoothly darkens toward near-black purple.
- **Test 2 — Fast motion:** Wave your hand quickly. Observe that the hand area becomes almost instantly very dark.
- **Test 3 — Stop:** Hold your hand still. Observe that the dark area fades back to normal purple over roughly 0.2–0.3 seconds.
- **Test 4 — Background:** Keep completely still. Observe that the background stays normal purple with no spurious darkening.
- Open DevTools console and confirm there are no JavaScript errors.

---

## Self-Review Checklist

**1. Spec coverage:**
- ✅ Pixel-level motion detection with continuous intensity (not binary) — implemented in `MotionDarkPurple.process()`
- ✅ Temporal smoothing with 0.85 decay — `this.motionAccumulator[i] = Math.max(motionStrength, this.motionAccumulator[i] * 0.85)`
- ✅ Quadratic curve for punchy response — `const curve = this.motionAccumulator[i] * this.motionAccumulator[i]`
- ✅ Dynamic dark purple per pixel — `darkR = data[idx] * 0.15`, etc.
- ✅ Blend between normal and dark purple via LERP — `data[idx] = data[idx] + (darkR - data[idx]) * curve`
- ✅ Integration order: purple tint → dark purple → glitch → trails — wired correctly in `processFrame()`
- ✅ Feedback loop prevention — `tempFrame` backup saves pre-modification frame as `previousFrame`

**2. Placeholder scan:**
- ✅ No TBD, TODO, or vague instructions
- ✅ All code is complete and copy-paste ready

**3. Type / name consistency:**
- ✅ Class name: `MotionDarkPurple`
- ✅ Global instance: `window.motionDarkPurple`
- ✅ Constructor signature matches other classes: `(width, height)`
- ✅ Method name: `process(imageData)` matches convention of `GlitchEngine.process()`
