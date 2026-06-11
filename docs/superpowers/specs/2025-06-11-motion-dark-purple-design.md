# Viola Cam — Motion Dark Purple Effect

**Date:** 2025-06-11  
**Status:** Approved  
**Scope:** Single-file HTML app (`viola-cam.html`) — vanilla JS, no external dependencies.

---

## 1. Goal

When the webcam detects motion (hand waving, head moving, finger lifting), the moving pixels should become a **darker purple** (near-black violet: `#2E1065` → `#1A0A2E`) while the rest of the scene retains the normal purple tint.

The effect must be:
- **Smooth** — gradual transition based on motion intensity
- **Responsive** — fast motion turns dark instantly, slow motion fades gently
- **Temporary** — dark areas fade back to normal purple when motion stops
- **Integrated** — existing glitch effects (scan lines, noise, chromatic aberration, block distortion, flicker) continue to apply on top

---

## 2. Architecture

The app is a single-file HTML page. The effect is implemented as a **pixel-level post-processing step** inside the existing frame loop, between the purple-tint pass and the glitch-engine pass.

### Data Flow per Frame

```
Video Frame
    ↓
Offscreen Canvas (drawImage)
    ↓
getImageData → RGBA buffer
    ↓
[1] applyPurpleTint()           — normal purple for ALL pixels
    ↓
[2] applyMotionDarkPurple()     — darken only pixels with motion
    ↓
[3] GlitchEngine.process()      — scan lines, noise, chromatic aberration, blocks, flicker
    ↓
[4] MotionTrailRenderer.render() — motion trails (if any)
    ↓
drawToDisplay()                 — letterboxed 4:3 output
```

---

## 3. Component: `MotionDarkPurple`

### 3.1 State

- `previousFrame`: `Uint8ClampedArray` — copy of RGBA data from the previous frame
- `motionAccumulator`: `Float32Array` (one float per pixel) — stores smoothed motion intensity per pixel, decays over time

### 3.2 Algorithm per Pixel

For each pixel index `i` (RGBA stride = 4):

```
// 1. Compute raw motion strength
rDiff = abs(data[i]   - previousFrame[i])
gDiff = abs(data[i+1] - previousFrame[i+1])
bDiff = abs(data[i+2] - previousFrame[i+2])
motionStrength = (rDiff + gDiff + bDiff) / (255 * 3)   // 0.0 → 1.0

// 2. Accumulate with temporal smoothing (decay when motion stops)
motionAccumulator[i/4] = max(motionStrength, motionAccumulator[i/4] * 0.85)
//   - 0.85 decay factor → ~6-8 frames to fade to zero

// 3. Curve: quadratic makes the effect more "punchy"
curve = motionAccumulator[i/4] * motionAccumulator[i/4]

// 4. If curve > 0, blend normal purple → dark purple
if (curve > 0.01):
    darkPurple = [r * 0.15, g * 0.05, b * 0.35]   // #2E1065-ish, derived from current pixel
    // LERP between current (already tinted purple) pixel and dark purple
    data[i]   = lerp(data[i],   darkPurple[0], curve)
    data[i+1] = lerp(data[i+1], darkPurple[1], curve)
    data[i+2] = lerp(data[i+2], darkPurple[2], curve)
```

### 3.3 Color: Dark Purple

Instead of hard-coding `#1A0A2E`, we compute it dynamically per pixel to preserve the *structure* of the image:

```
darkPurpleR = currentR * 0.15
darkPurpleG = currentG * 0.05
darkPurpleB = currentB * 0.35
```

This means:
- A bright purple pixel becomes very dark purple
- A dim purple pixel becomes near-black
- The *shape* of the object is preserved (edges, shadows, highlights are still visible, just crushed)

### 3.4 Parameters

| Parameter | Value | Description |
|---|---|---|
| `motionThreshold` | 0.0 | No threshold — even tiny motion contributes (the quadratic curve handles subtlety) |
| `decayFactor` | 0.85 | Per-frame decay of `motionAccumulator`; 0.85 ≈ 6-8 frames to fade |
| `curvePower` | 2.0 (quadratic) | Makes light motion barely visible, strong motion very dark |
| `blendIntensity` | 1.0 | Full blend at peak motion |

---

## 4. Integration with Existing Systems

### 4.1 MotionDetector

The existing `MotionDetector` class already computes a per-pixel binary motion mask (`0`/`1`).

**Decision:** We do **not** reuse the binary mask. Instead, we implement a *parallel* `MotionDarkPurple` class that works on raw RGBA diffs with continuous intensity. Reasons:
- `MotionDetector` is optimized for performance (subsamples every 4th pixel, 30 threshold) and its output is binary — too coarse for a smooth darkening effect.
- `MotionDarkPurple` needs per-pixel, continuous motion strength for smooth blending.
- The two systems serve different purposes and can coexist without conflict.

### 4.2 MotionTrailRenderer

Motion trails will now render over pixels that may *already* be dark purple. This is correct and desirable: the trail areas are motion-carrying pixels, so they should naturally be darker. The visual result is a "dark motion streak" which reinforces the effect.

### 4.3 Performance

The algorithm adds one additional full-pixel pass over the 640×480 (or 320×240) image data. It reuses the `previousFrame` buffer already conceptually present in `MotionDetector` (but we now keep our own copy for continuous diffing).

Estimated cost: **~1-2ms per frame** on modern hardware — negligible compared to the existing glitch passes.

---

## 5. UI / UX

No UI changes needed. The effect is entirely visual and automatic. The start screen still says "Attiva Viola Cam" (already renamed).

---

## 6. Testing Strategy

- **Manual browser test:** Open the file, allow webcam, move hand slowly → observe smooth darkening. Move hand fast → observe near-instant darkening. Stop → observe gradual fade to normal purple over ~0.2-0.3 seconds.
- **Console log:** On first frame, `console.log('MotionDarkPurple initialized')`.

---

## 7. Open Questions / Future Ideas

- **Sensitivity knob:** A future slider could expose `decayFactor` or `curvePower` to the user.
- **Color theme swap:** Could allow toggling between "Dark Purple on Motion" and "Bright Purple on Motion" (inverse effect).
- **Motion-only mode:** A future toggle to show *only* moving pixels and black out the static background.

---

*Spec approved by user on 2025-06-11.*
