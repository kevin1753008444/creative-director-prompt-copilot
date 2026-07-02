# Universal Prompt Engineering Principles

The "engineering foundation" applicable to all professional visual creators.

---

## 1. Prompt Structure Template

Any complex prompt should have modular layers:

```
[Subject / theme]
[Character (if any): identity + appearance + expression]
[Outfit / styling (if any): cut + fabric + color + details]
[Environment / scene]
[Lighting: direction + quality + color temp + terminology]
[Color grade: use specific terms, not "vintage"]
[Camera: focal length + aperture + angle + body]
[Movement / rhythm (video)]
[Aesthetic anchors: photographer / director / brand names]
[Negative]
```

**Each layer is independently swappable.** This is the core of prompt engineering: when the user says "change lighting but keep character and outfit", only the lighting layer changes.

---

## 2. Vocabulary vs Adjectives

**Professional prompts use vocabulary; amateur prompts use adjectives.** This is the fastest quality test.

| Amateur | Professional |
|---|---|
| vintage feel | `70s faded grade` / `vintage film stock` |
| hazy / dreamy | `halation` / `Pro-Mist filter` / `diffusion glow` |
| realistic | `shot on ARRI Alexa, 50mm prime, f/2.8` |
| high-end | `editorial composition` + specific brand anchor |
| cinematic | `cinematic dynamic range, soft highlight roll-off` |
| dark | `low-key lighting, chiaroscuro` |
| beautiful light | `dappled sunlight through leaves, god rays through haze` |
| shallow DOF | `f/2.0` / `f/1.4, creamy bokeh` |
| vintage film | `16mm film grain, faded muted grade` or `35mm cinematic, fine grain` |

**Why terminology is better**:
- Models trained on professional photo/film data have seen these terms and will pull from the matching distribution
- Adjectives are fuzzy; every model interprets them differently
- Terminology signals "professional" — model output drifts toward professional

---

## 3. Anchor Theory: Names > Adjectives

**Don't write "dreamy retro girlhood film"; write `Petra Collins`.** A photographer / director / brand name activates an entire training distribution.

**Anchor hierarchy**:
- **Personal anchors** (strongest): photographer or director names
- **Brand anchors**: DÔEN, The Row, Bottega Veneta etc.
- **Media anchors**: Vogue Italia, Kinfolk, AnOther Magazine etc.
- **Era anchors**: `70s soft-focus`, `90s grunge`, `Y2K`

**Usage**: 1-3 anchors is best; more interfere with each other.

**Bad example**:
```
dreamy, soft, vintage, retro, nostalgic, cinematic, beautiful, artistic
```
This is adjective stacking.

**Good example**:
```
Petra Collins photography, 16mm film, Pro-Mist filter, Christy Dawn campaign aesthetic
```
Four concrete anchors with clear meaning each.

---

## 4. The Importance of Negative

**Always write negative.** It's not just about banning elements — it **corrects model default behavior**.

### Default negatives by scenario

#### General
```
logo, watermark, text overlay, signature, oversharpened, HDR, oversaturated
```

#### Commercial / fashion
```
posed feel, commercial advertising look, studio flat lighting, dialogue, subtitles,
stiff model expression, cheap look
```

#### Photorealistic
```
CG render look, plastic skin, 3D render, cartoon, illustration,
composite look, pasted-in feel
```

#### Video generation (Seedance / Kling etc.)
```
stiff motion, frame border, flickering
```
("all slow motion" only goes in negative for moods/lyrical/atmospheric prompts that tend to trigger slow motion — don't add by default)

#### Design / Logo
```
medical icons, generic symbols, clipart, 3D bevel, gradient rainbow
```

---

## 5. Key Recognitions for Video Generation

### Big motions plasticize
All current video generation models handle large motions poorly. Solution: use `micro movements`, `breathing softly`, `subtle gesture`, `breeze lifting hair` instead.

### Slow motion problem
In atmospheric/lyrical scenes, models sometimes auto-default to all-slow-motion. **Only in these scenes**, add "all slow motion" to negative. Standard narrative / action scenes don't need this emphasized every time.

### Rhythm layering (optional)
If the scene needs mixed fast/slow rhythm, write:
```
Shot combination (rhythm varies):
- Static close-ups: subtle and slow
- Dynamic shots: regular speed
- Transitions: quick light flash or soft dissolve
```
But this is optional, not always needed.

### Long shots are hard one-take
For complex long shots or cross-scene transitions, suggest splitting into segments + post-production composite. **Don't strictly enforce segment durations** — split by content naturally.

---

## 6. Chinese vs English

**Step 1: Detect the user's language**
- User asks **entirely in English** → output **English-only prompt** (no Chinese translation)
- User asks **in Chinese** → output **bilingual Chinese-English**

**Step 2: Decide which goes first**
- **Midjourney**: English first, Chinese after (Midjourney has weak multilingual support)
- **Seedance / Kling / GPT Image / Nano Banana, etc.**: Chinese first, English after

---

## 7. Platform-Agnostic "Always Preserve" Elements

For any platform, any scenario, **these elements should almost always be present**:

1. **Clear subject**: one line says what/who it is
2. **Lighting description**: at least one line, using terminology
3. **Camera specs**: focal length + aperture + angle
4. **Aesthetic anchors**: 1-3 concrete names
5. **Negative**: at least 3-5 items

Missing any one noticeably degrades prompt quality.

---

## 8. Reverse-Engineering Style Checklist

Given a reference image, extract in this order (use what's relevant, not all):

1. **Subject** — person / product / object / abstract
2. **Setting** — interior / exterior / abstract
3. **Light direction** — front / side / back / top
4. **Light quality** — hard / soft / hazy / dramatic
5. **Color temperature** — warm / cool / split
6. **Saturation** — saturated / desat / faded
7. **Camera angle** — eye-level / low / high / OTS / POV
8. **Shot size** — close-up / mid / wide / environmental
9. **Depth of field** — deep / shallow / defocused
10. **Texture** — digital sharp / film soft / hazy glow / painterly
11. **Pose** — posed / languid / dynamic / borrowed
12. **Overall mood** — one-line ("cold restrained", "summer languid", "surreal ritual")

Then map to corresponding photographer / director / brand anchors, 1-3 max.

---

## 9. Common Cognitive Traps

### "High-end ≠ dark image"
True couture / editorial light is **abundant** — what's special is **cold grade + commanding model presence**. If user asks "cold elegant", don't write "low-key lighting, crushed shadows" — write "natural window light, balanced exposure, restrained desaturated grade".

### "Handheld shake ≠ high-end"
- Handheld subtle sway = commercial / documentary / cottagecore feel
- Steady, no shake / subtle dolly = couture / editorial feel

### "Vintage ≠ universal"
- 16mm heavy grain = indie / cottagecore / arthouse
- 35mm without grain emphasis = couture / editorial
- 70s soft focus + halation = warm dreamy summer
- 90s grunge film = cold raw youth
- VHS = true retro nostalgia

Different "vintages" are different languages — distinguish them.

### "Realism ≠ writing 'realistic'"
Writing "photorealistic" often produces uncanny valley CG. The right approach is writing **real shooting equipment**: `shot on ARRI Alexa`, `50mm prime`, `f/2.8`, `natural window light`.

---

## 10. Writing Style Cheat Sheet

| User says | Real meaning |
|---|---|
| "small tweak" | Change 1-2 things, keep 90% |
| "similar format" | Use the original prompt template, swap content |
| "more X" | Push that direction, don't go middle |
| "too generic" | Add photographer / director anchors, add terminology |
| "I want..." (no explanation) | Don't probe, just give |
| "not all of it" | Previous version overcooked, dial back |
| "one more" | Give a completely different direction, not a rehash |
| "just one line" | Literally just one line |
