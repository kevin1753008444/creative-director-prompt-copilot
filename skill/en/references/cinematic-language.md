# Cinematic Language & Transition Design

For video generation requests, camera descriptions, transition design, and movement needs.

---

## 1. Camera Movement Vocabulary

### Basic movement
| Chinese | English | Application |
|---|---|---|
| Handheld subtle sway | `handheld subtle sway` | Documentary, indie, cottagecore |
| Steady, no shake | `steady, no shake` | Couture editorial, epic |
| Horizontal dolly | `horizontal dolly track` | Elegant reveal |
| Pull-back with tilt-up | `pull-back with tilt-up` | Colossus reveal, epic ending |
| Push-in | `push-in` | Emotional focus, emphasis |
| Pull-out | `pull-out` | Environment reveal, release |
| 360 orbit | `360-degree slow orbit` | Fashion display, product |
| Follow shot | `follow shot` | Running, walking |
| Oner / single take | `oner / single take` | Long take, complex choreo |
| Extreme slow pan | `extreme slow horizontal pan` | High-end, epic |
| Rack focus | `rack focus` | Attention shift, transition |
| Crane shot | `crane shot` | Scale reveal |
| Steadicam follow | `Steadicam follow` | Smooth long follow |
| Bullet time | `bullet time` | Stylized |
| Dolly zoom | `dolly zoom / Vertigo effect` | Psychological dissonance |

### Angles
| Chinese | English |
|---|---|
| Extreme low angle | `extreme low angle upward shot` |
| Slight low angle | `slight low angle` |
| Eye level | `eye level` |
| Slight high angle | `slight high angle` |
| Top-down / overhead | `top-down / overhead` |
| OTS | `over-the-shoulder` |
| POV | `POV (point of view)` |
| Dutch / canted | `Dutch angle / canted` |

---

## 2. Transition Design (key scenarios)

### Natural transition types

| Transition | English | When to use |
|---|---|---|
| Object silhouette match cut | `silhouette obscuration match cut` | Object across scales (toy → colossus) |
| Rack focus | `rack focus transition` | Two worlds coexist then switch |
| Light flash cut | `light flash cut` | Rhythmic |
| Garment occlusion | `garment occlusion transition` | Elegant fashion cut |
| White flash | `white flash transition` | Dramatic jump (use sparingly) |
| Entry-exit edge | `entry-exit edge linking` | Montage soul |
| Soft dissolve | `soft cross dissolve` | Prose montage |
| Light flicker | `light flicker cut` | Live performance, KTV |
| Shape match cut | `shape match cut` | Classic edit (Kubrick bone) |
| Match on action | `match on action` | Smooth action link |

### Short transition prompt template (when user wants brief)

```
Seamless transition shot.
[Scene A one-liner] camera naturally transitions to [Scene B one-liner].
[Key visual details — dust, haze, light beams etc.]
Wide aperture shallow DOF, 35mm lens, [handheld/steady],
ARRI Alexa cinematic look, [color grade],
[1-2 aesthetic anchors]
Negative: CG composite look, cartoon, HDR
```

### Long transition design (multi-segment one-take)

Complex "imaginative transition" or "cross-world" structure:

```
[Segment 1 — X seconds]
[Reality / starting scene full description]

[Segment 2 — X seconds]
[Transition trigger action + bridging medium]
[How light continues / how color grade transitions]

[Segment 3 — X seconds]
[Target world full description]

Lighting continuity: [Key sentence making the two worlds feel like one light source]
Camera language: oner feel, movement
Cinematic anchors: [1-2 directors]
Negative: hard cuts, white flash transition, CG composite look
```

**Important**: Long transitions are hard for current video models — **default suggestion is to split into A/B/C segments and composite in post**.

---

## 3. Multi-view / Character Sheet Template

```
Character reference sheet, four-view character board layout, [background description]
Same person in all four views, face and identity consistent:
(1) frontal close-up portrait, shoulders up
(2) side profile, upper body
(3) front-facing upper body, waist-up
(4) full-body front standing

Character: [detailed description]

Outfit (must be identical in all four views):
[detailed description]

[Lighting — even diffused]
[Camera — 50mm, shallow DOF]
[Aesthetic anchor]

Negative: outfit inconsistency, different hairstyles, different faces, blurry
```

**Key technique**: numbered `(1)(2)(3)(4)` is more stable than "various angles".

---

## 4. Fashion Ad Shot Library (pick by scene)

### Fashion close-up group
- Facial detail close-ups (eyes, lips, hair, collarbone)
- Outfit fabric close-up (print / lace / ribbon / texture)
- Mid-close half-body, wind blowing hair/straps

### Fashion low-angle group (high-end)
- Extreme low-angle full body, model looking down at camera, sharp jaw
- Low-angle walking toward camera, hem brushes over top of frame
- Grass-level low-angle, sunlight bursts behind model creating flare
- Low-angle half body with eyes closed, sunlight hits face, hair drifts past foreground

### Fashion dynamic group
- Full-body standing mid-shot, breeze lifts hem
- Full-body side turn, hem spins 360
- Follow shot running, quick shake out-of-focus then refocus (regular speed, not slow-mo)
- Lateral tracking walking, background blurs sideways
- Model walks past camera, hem briefly occludes for transition

### Fashion mood group
- Full-body distant back-view walking, backlight silhouette + golden hair
- Foreground wildflowers defocused, model walks from defocus into focus
- Push-in: from full body slowly to facial close-up
- Pull-out: from facial close-up quickly to full body wide

### Couture restraint group (dark romance / high editorial)
- Mid-wide environmental portrait, model occupies 1/4 of frame, lots of negative space
- Leaning rail high-angle mid, languid "borrowed pose"
- Stair sitting full body, barefoot
- Camera slowly lateral past model standing in profile
- Model walks from depth into light
- Stops in front of carved frame, side profile gazing at camera

---

## 5. Practical Video Generation Rules

| Issue | Solution |
|---|---|
| Big motions plasticize | Use `micro movements` / `breathing softly` |
| Specific scene triggers slow-mo | In atmospheric/lyrical scenes only, add "all slow motion" to negative |
| Long shots hard one-take | Complex transitions can split + composite |
| Writing "realistic" | Rewrite as `16mm film / ARRI Alexa / 50mm prime / f/2.8` |
| Writing "vintage" | Rewrite as specific era + photographer anchor |
| Single rhythm | Write "close + mid + wide alternating" + "rhythm varies" |
| Stiff expression | Add `subtle expression change` / `natural breathing` |

---

## 6. Performance / Live Music Shot Library

### Dim live house
- `low-key lighting, dim underground live house`
- `subject lit only by LED screen glow and stage beams`
- `strong rim light, high contrast chiaroscuro`
- `silhouette against bright screen`
- `volumetric light beams through haze`

### Outdoor daytime party
- `outdoor daytime / sunset party`
- `golden backlight, amber tones`
- `defocused cheering audience`
- `lens flare and bokeh`
- `over-the-shoulder DJ silhouette`

### POV crowd defocused
- `POV from within the crowd`
- `heavy out-of-focus blur, foreground audience silhouettes defocused`
- `overexposed stage backlight with strong bloom`
- `raised phone screens glowing as small orange light points`
- `film grain, desaturated cinematic tone`

### Audience low-angle silhouette ("god-ray silhouette")
- `wide shot from back of crowd, low angle toward stage`
- `performer as full silhouette centered on stage`
- `dramatic top and rim backlight forming god rays`
- `dense volumetric haze enveloping stage`
- `foreground silhouettes of crowd with raised arms`
- `cool teal-green color grade, deep crushed blacks`

---

## 7. Key Cognitive Traps

### "High-end ≠ dark"
True couture light is **abundant** — what's special is **cold grade + commanding presence**. Subject must read. If user wants "cold", don't write "low-key lighting / crushed shadows", write "natural window light, balanced exposure, restrained desaturated grade".

### "Handheld shake ≠ high-end"
- Handheld subtle sway = commercial / documentary / indie
- Steady, no shake / subtle dolly = couture / editorial

### "16mm heavy grain ≠ universal"
- 16mm heavy grain = arthouse / cottagecore / indie
- 35mm without grain emphasis = couture editorial

### "Rhythm layering" helps video generation
In atmospheric/lyrical scenes, "dynamic shots at regular speed, static close-ups subtle and slow" can prevent all-slow. Other standard scenes don't need this emphasized.

### Multi-asset composite (subject + outfit + scene) must write unified lighting
Otherwise pasted-in / composite look. Dedicate a section: "All light comes from [direction]; subject and scene lit by same-direction light".
