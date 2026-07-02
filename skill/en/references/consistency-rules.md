# Consistency Rules: Character / Multi-View / Multi-Asset Composite

For any request involving "consistency across multiple images" or "multi-asset fusion".

---

## 1. Three Character Consistency Anchors

Any character prompt must lock three layers:

### Layer 1: Character anchor
```
Character: [age] [gender], [skin tone], [hair color & style],
[facial features], [body type], [vibe — one or two keywords]
```

### Layer 2: Outfit anchor
```
Outfit (must be identical in all views):
[cut] [fabric] [color],
[neckline / sleeve / hem / length] specifics,
[accessories: gloves / necklace / shoes]
```

### Layer 3: Style anchor
```
[Photography style], [lighting type], [camera specs], [aesthetic anchor]
```

**Key**: outfit layer must list neckline, sleeves, hem, accessories **item by item** — not just "floral dress".

---

## 2. Multi-View Character Sheet Template

### Standard four-view
```
Character reference sheet, four-view character board layout, clean off-white background,
Same [character] in all four views, face and identity consistent:
(1) frontal close-up portrait, shoulders up
(2) side profile, upper body
(3) front-facing upper body, waist-up
(4) full-body front standing

Character: [Layer 1]

Outfit (must be identical in all four views): [Layer 2]

[Layer 3: lighting + camera + aesthetic]

Negative: outfit inconsistency, outfit variation, color drift, different hairstyles,
different faces, multiple characters, blurry, low resolution
```

### Three-view (mecha / product figure)
```
Three views arranged horizontally:
(1) front view
(2) side view (90° profile)
(3) back view
Identical character across all three views, unified pose
```

---

## 3. Multi-Asset Composite (Character × Outfit × Scene)

### Core problem
Three images each have their own lighting (studio flat / product / scene dramatic) — direct composite = pasted-in look.

### Solution: forced unified lighting section

Prompt must have a dedicated unified-lighting paragraph:

```
Unified lighting: all light comes from [specified source] direction,
[character] and [scene] both lit from same direction by [source],
[model face / object surface] catches same-direction [color temp] side/back light,
back-lit sides fall into soft shadow consistent with [scene] overall light direction
```

### Required Negatives
```
Inconsistent light direction, pasted-in look, composite look,
[features that source assets shouldn't retain], e.g.: toy retains plastic look (if scene should be real material)
```

---

## 4. Cross-Shot Consistency (Video Storyboards)

For multi-shot video prompts:

### Lock the character once
Define character + outfit once at the top, subsequent shots share by default:

```
Model: @image1 [detailed description]
Outfit: @image2 [detailed description]

Shot combination:
- [Shot 1 description] (don't repeat character/outfit)
- [Shot 2 description]
- ...
```

### Midjourney cross-shot locking
- `--cref [character image URL] --cw 80~100` — character consistency
- `--sref [outfit image URL]` — style consistency
- For multi-shot, generate separately, not all in one

### Backup if multi-view doesn't all generate
If four views don't all come out:
1. Split into "front+side" / "upper+full" two passes
2. Use same anchor prompts
3. Composite in post

---

## 5. Fixing Multi-Edit Blur (Nano Banana etc.)

### Cause
Many image edit tools (Nano Banana etc.) actually regenerate each time, causing resolution degradation.

### Fixes

**A. Add sharpness terms + camera spec anchors**:
```
ultra sharp focus, crisp details, native 4K resolution,
visible skin texture and pores, fabric weave detail, wood grain texture,
shot on ARRI Alexa, 50mm prime lens, f/2.8 aperture,
natural window light, photographic clarity, no AI blur artifacts
```

**B. Negative to ban blur**:
```
blurry, blur, low resolution, AI artifacts, over-smoothed skin, plastic look, repeated edit traces
```

**C. Workflow recommendation**:
Use the blurred image as reference into Midjourney with `--cref` + redraw/restyle mode, plus image-to-image low denoise strength (0.3-0.4).

---

## 6. Style / Character Dual Anchor Priority

When user uploads multiple images (one character, one outfit, one pose/lighting reference):

| Purpose | Treatment |
|---|---|
| **Character face + identity** | Strong-weight anchor, top of prompt |
| **Outfit** | Strong-weight anchor, dedicated section, item-by-item |
| **Pose / composition reference** | Medium weight, write "ref @imageX for pose, expression" |
| **Lighting / color reference** | Low weight, extract terms into lighting paragraph, don't strong-bind |
| **Scene / background** | Medium weight, redescribe rather than paste |

**Key**: more reference images = more important to specify what each reference is for (pose vs face vs light), not just attach `@image1 @image2`.
