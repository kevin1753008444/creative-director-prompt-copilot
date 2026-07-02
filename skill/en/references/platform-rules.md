# Platform-Specific Rules

Different image/video generation platforms have different prompt preferences and syntax. Indexed by platform.

---

## 1. Midjourney (v6 / v7)

### Syntax basics
- English prompt preferred
- Natural language paragraph form; commas optional
- Parameters with `--` at the end

### Common parameters
| Parameter | Function | Example |
|---|---|---|
| `--ar` | Aspect ratio | `--ar 16:9`, `--ar 3:4`, `--ar 9:16` |
| `--v 6` / `--v 7` | Model version | `--v 6` |
| `--niji 6` | Anime model | See NIJI section |
| `--cref [URL]` | Character consistency reference | Lock identity |
| `--cw 0-100` | Character weight | `--cw 80` balanced, `--cw 100` locked too tight |
| `--sref [URL]` | Style reference | Lock visual style |
| `--sw 0-1000` | Style weight | Default 100 |
| `--stylize 0-1000` | Stylization | Default 100 |
| `--no [word]` | Negative | `--no logo, text` |

### Midjourney prompt template
```
[Subject], [details], [style description],
[Photographer / aesthetic anchor], [lighting], [camera specs]
--ar [ratio] --v 6 [--cref URL] [--sref URL]
```

### Midjourney practical tips
- The more specific the better, but first 60 words have highest weight
- Photographer names (Petra Collins, Paolo Roversi, etc.) are extremely strong
- Don't use overly long prompts (under 200 words best)
- Comma-separated keywords sometimes more stable than connected sentences

---

## 2. NIJI (Midjourney's anime model)

### Application
- 2D animation, anime, mecha design
- Character concept art, character sheet

### Prompt template
```
[2D anime / mecha character design], [character details],
[outfit / armor], [color palette], [pose],
[flat cel shading], [clean black lineart],
[specific anime aesthetic]
--ar [ratio] --niji 6
```

### Common aesthetic anchors
- `Trigger studio aesthetic` (mecha, action)
- `Gurren Lagann vibes` (hot-blooded mecha)
- `Overwatch concept art influence` (Western + Japanese fusion)
- `Ghibli aesthetic` (warm)
- `Makoto Shinkai style` (young)
- `Kyoto Animation` (KyoAni slice-of-life)
- `Studio Pierrot` (shonen)

---

## 3. Seedance (ByteDance video generation)

### Core characteristics
- **Chinese prompt preferred** (default Chinese first, English after)
- Prefers structured, segmented description
- Strong understanding of camera and rhythm instructions
- Big motions plasticize easily

### Seedance prompt standard template
**Shot combination is the main body, placed first**. Other elements unfold around it.

```
[Scene and subject one-liner]

[Shot combination — main body, list multiple shots]
- Shot 1: [shot size + subject action + movement]
- Shot 2: [...]
- Shot 3: [...]
(rhythm notes can be placed at end of this section or right after)

[Character detailed description]

[Outfit detailed description]

[Scene description]

[Lighting description — use terminology]

[Color grade description]

[Overall movement notes]
[Background music / sound notes]

[Aesthetic anchors — photographer/director/brand 1-3]

Negative: [standard negatives — frame, HDR, dialogue, subtitles, etc.]
```

### Seedance key recognitions
- Shot combination is the prompt's soul — place at front with bullets
- Use `micro movements` rather than "running"
- Multi-camera, multi-shot-size alternation written explicitly

### Segmentation strategy (for complex transitions only, no strict time)
For very long or complex transition shots, suggest splitting into a few segments and compositing in post.
**Don't strictly enforce segment durations** — split by content naturally:
- Opening segment: establish scene and subject
- Transition segment: connect via action or visual medium
- Reveal segment: target scene unfolds

### About slow motion
Seedance defaults to all slow motion in certain scenes. **Only when your prompt content tends to trigger all slow motion** (atmosphere films, lyrical scenes, beautiful fashion films), add "all slow motion" to negative. Don't emphasize or warn in every prompt.

---

## 4. Image generation models

The image generation models most commonly used in actual work are **GPT Image** and **Nano Banana / Nano Pro**. These both have **strong enough multilingual and natural language understanding** — **no need to design differentiated strategies for them**.

- **GPT Image**: natural-language paragraph form, strong abstract concept understanding, suits most static image tasks
- **Nano Banana / Nano Pro**: supports image-to-image, image editing, face swap, multi-asset composite

When writing image prompts, **default to general high-quality structure** (subject + lighting + camera specs + aesthetic anchors + negative) — don't think "is this GPT or Nano".

### Nano Banana usage notes
- Multiple consecutive edits cause progressive blur (resolution degradation)
- Single edits fine; don't exceed 3 consecutive edits
- If blurred, export → Midjourney or regenerate

---

## 5. Video generation models

The video generation model most commonly used in actual work is **Seedance** (default). For scenes with **lots of facial expression**, use **Kling** instead (Kling supports natural expressions better). Pika / Luma occasionally used.

**Default all video prompts to the Seedance structure** (see section 3). Kling's prompt structure is nearly identical to Seedance — reuse directly.

**No need to build a platform decision tree**. Just distinguish **image vs video** and understand the user's intent.

---

## 6. Cross-Platform Universal Rules

For any platform:

### Always include
- Clear subject
- Lighting description (use terminology)
- Camera specs (focal + aperture)
- Aesthetic anchors (photographer / brand)
- Negative

### Never
- Use "suggest", "perhaps" — soft words
- Use emoji (unless brand calls for it)
- Repeat words with the same meaning
- Internally contradictory descriptions (e.g. "bright + low-key")

### Chinese vs English

**Step 1: Detect user's language**
- Entirely English → English-only output (no Chinese)
- Chinese → bilingual output

**Step 2: Decide which goes first**
- **Midjourney**: English first, Chinese after
- **Seedance / Kling / GPT Image / Nano Banana**: Chinese first, English after

---

## 7. Common Parameter Quick Reference

### Midjourney aspect ratio per platform
- TikTok / Instagram Reels → `--ar 9:16`
- Instagram square → `--ar 1:1`
- YouTube / horizontal video → `--ar 16:9`
- Pinterest / magazine → `--ar 3:4` or `--ar 2:3`
- Character sheet (horizontal multi-view) → `--ar 16:9` or `--ar 21:9`
- Character sheet (single full body) → `--ar 3:4`
- Cinema widescreen → `--ar 2.39:1`

---

## 8. Common "Image Editing" Tasks

| Task | Tool + method |
|---|---|
| Outfit swap | Nano Banana / Midjourney `--cref` |
| Face swap | Nano Banana face swap |
| Scene swap | Nano Banana / Midjourney i2i |
| Blurred after edits | Export → Midjourney `--cref` regenerate |
| Multi-asset composite | Nano Banana / Midjourney multi-image ref |
