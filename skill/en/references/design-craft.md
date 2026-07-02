# Design Prompt Engineering

For Logo, brand visuals, character/IP design, posters/graphics, packaging design scenarios.

---

## Two-Stage Strategy for Design Prompts

Design tasks differ from film / advertising tasks: **users typically upload their own reference images into the image model**. So prompt complexity must adapt to user feedback.

### Stage 1: Detailed structure (default)
Write a full structured prompt using the templates below — including graphic elements, font, layout, color, mood, anchors, negatives, all sections. This is the default starting point.

### Stage 2: Switch to ultra-minimal (when user repeatedly dissatisfied / asks for changes)
If the user is **repeatedly dissatisfied** with the structured prompt, **repeatedly asks for changes**, or explicitly signals "too complex", "I have my own reference", etc., **immediately switch strategy**:

```
[One-line description of user's core need]
[One or two key style/texture words]
```

That's enough. The user will fill visual details with their own reference; the prompt only needs to do "semantic guidance".

**Switch signals**:
- User says "simpler", "too long" 2-3 times in a row
- User says "I have reference", "I'll upload"
- User says "no" to detailed prompts multiple times but can't articulate why (usually means structure is too tight, constraining the model)
- User iterates with one-line descriptions and expects you to also give one line

After switching **don't go back** — this user's design preference is confirmed as "minimal guidance". Save with `memory_user_edits`:
```
User design prompt preference: minimal guidance (one-line need + style words)
```

---

## 1. Logo / Brand Identity

### Standard Logo prompt structure
```
[Brand positioning one-liner — industry + mood],
[Graphic element — symbol / wordmark / combination],
[Font description — serif / sans-serif / hand-lettered / minimal],
[Layout structure — left-right / top-bottom / centered],
[Color],
[Background texture],
[Mood keywords],
[Aesthetic anchors — brand reference],

Negative: [must include forbidden elements]
```

### Anchor selection by brand mood

| Mood direction | Aesthetic anchors | Keywords |
|---|---|---|
| **Minimal elegant / luxury** | Aesop / Apple / Loewe / Hermès | minimalist, refined, restrained |
| **Wellness / healing** | Calm / Headspace / Apple Health | warm, gentle, trusted, dignified |
| **Vintage / print** | Saturday Group / 70s magazine | retro, letterpress, vintage |
| **Tech / modern** | Stripe / Linear / Vercel | modern, geometric, clean |
| **Warm humanistic / handcrafted** | Etsy / indie coffee brands | handcrafted, organic, warm |
| **Bold / street** | Supreme / Off-White | bold, street, statement |
| **Eastern / Chinese** | Tea houses / Forbidden City cultural products | oriental, traditional, ink |

### Industry taboos (must include in negative)

| Industry | Forbidden elements |
|---|---|
| **Medical / health** | medical cross, ECG line, brain icon, syringe, pill |
| **Tech** | gear, atom, circuit board cliché |
| **Finance** | dollar sign, bank pillar, generic upward arrow |
| **Food** | generic leaf, generic apple, oversaturated |
| **Education** | book + apple cliché, graduation cap stock icon |
| **Children** | overly cute clipart, primary rainbow |

### Universal Logo Negative
```
clipart, generic stock icon, 3D bevel, gradient rainbow,
drop shadow, glow effect, lens flare, photographic background
```

---

## 2. Character / IP Design

### Character three-view / four-view template
See "Multi-view character board template" in `references/consistency-rules.md`.

### Branch by style

#### 2D anime
- Platform: NIJI 6 or Midjourney
- Keywords: `clean lineart`, `cel shading`, `flat colors`, `character sheet`
- Anchors: Trigger / Ghibli / Kyoto Animation / Makoto Shinkai

#### 3D photoreal / CG character
- Platform: Midjourney v6
- Keywords: `Pixar style`, `Blizzard cinematic`, `Unreal Engine 5`, `subsurface scattering skin`, `strand-based hair`
- Anchors: Pixar / DreamWorks / Riot Games

#### Cartoon / playful
- Keywords: `flat illustration`, `children's book style`, `soft pastel`
- Anchors: Hayao Miyazaki / Mary Blair / Beatrix Potter

#### Mecha / sci-fi
- Platform: NIJI 6 / Midjourney
- Keywords: `hard-surface mecha design`, `weathered metal`, `reverse-joint legs`, `armor plating`
- Anchors: Bandai MG / Sentinel / threezero / Armored Core

#### Concept art / cinematic
- Platform: Midjourney v6
- Keywords: `concept art`, `production design`, `film still`
- Anchors: ILM / Weta Workshop / specific film names

---

## 3. Poster / Graphic Design

### Standard poster prompt structure
```
[Poster theme / purpose],
[Composition — main visual element position],
[Typography / text layout],
[Color / palette],
[Texture — print feel / digital],
[Style era — 70s swiss / 80s japanese / 2000s grunge etc.],
[Designer / studio anchor],

Negative: blur, photographic background, 3D, illustration cliche
```

### Graphic designer / studio anchors

| Designer / studio | Style |
|---|---|
| **Stefan Sagmeister** | Conceptual experimental |
| **Paula Scher** | Bold typography, NYC street |
| **David Carson** | Deconstructed, irregular layout |
| **Pentagram** | Minimal professional |
| **Saul Bass** | Mid-century modern posters |
| **Massimo Vignelli** | Swiss minimal |
| **Tadanori Yokoo** | Japanese psychedelic 60s |
| **Shigeo Fukuda** | Japanese minimal conceptual |
| **Yusaku Kamekura** | Japanese modern minimal |
| **Wim Crouwel** | Dutch geometric |

### Style keywords

| Style | English |
|---|---|
| Swiss international | `Swiss International Style, Helvetica typography` |
| Japanese minimal | `Japanese minimalism, MUJI aesthetic` |
| Bauhaus | `Bauhaus geometric, primary colors` |
| Deconstruction | `deconstructed typography, layered grid` |
| 90s grunge | `90s grunge collage, distressed type` |
| Y2K | `Y2K chrome, futuristic gradient` |
| Brutalism | `web brutalism, raw typography` |
| Risograph | `risograph print, limited palette, registration offset` |

---

## 4. Packaging Design

### Standard packaging prompt structure
```
[Product type] packaging design, [container type — can / box / bottle / bag],
[Brand positioning],
[Graphic elements],
[Color palette],
[Font],
[Material texture — matte / glossy / textured paper / metallic],
[Mood],
[Brand anchor reference],

[Scene — if environment needed, e.g. lifestyle product photography]

Negative: generic packaging, stock photo style
```

### Packaging anchors

| Type | Aesthetic anchors |
|---|---|
| Luxury beauty | Aesop / La Mer / Augustinus Bader |
| Natural skincare | Drunk Elephant / Glossier |
| Food | Graza / Fly By Jing / Omsom |
| Beverage | Liquid Death / Olipop / Recess |
| Tea / coffee | Counter Culture / Sightglass |

---

## 5. Apparel / Fashion Design Sketches

Not on-body fashion photography — **fashion design technical drawings / single item shots**.

### Flat technical sketch prompt
```
Fashion design flat sketch, [silhouette name],
clean white / off-white background, hanging or laid-flat display,
[Fabric — material + texture],
[Cut details — neckline / sleeve / hem / details],
[Color],
high resolution, sharp focus, no model wearing,
fashion lookbook style,

Negative: model wearing, body, unnatural draping, busy background
```

### Fashion illustration prompt (hand-drawn style)
```
fashion illustration sketch, [silhouette],
[Drawing medium — watercolor / marker / digital],
flowing lines, fashion croquis pose,
[Designer style — Antonio Lopez / David Downton etc.],

Negative: photographic, 3D render
```

---

## 6. UI / Digital Product

### Standard UI mockup prompt
```
[Product type] UI design, [device — iPhone / desktop / iPad],
[Scenario — what user is doing],
[Visual style — iOS / Material / custom],
[Color palette],
[Font — SF Pro / Inter / Pretendard etc.],
mockup style, sharp, high resolution,
[Designer / product anchor — Linear / Notion / Arc browser],

Negative: outdated, Bootstrap default, generic admin panel
```

---

## 7. Brand Identity System (full brand)

Usually requires multiple images:

### Recommended set
1. **Main logo** (centered, clean background)
2. **Logo application** (mockup: business card / packaging / signage)
3. **Color + font pairing page**
4. **Visual extension** (pattern / illustration system)

Each image separate prompt, but share consistent:
- Aesthetic anchors
- Color palette
- Font preferences
- Overall mood keywords

---

## 8. Common Design Pitfalls

### "Minimal ≠ empty"
True minimal has **precise whitespace and proportion**. If you only write "minimalist", the model gives empty pages. Add: "grid composition", "intentional whitespace", "golden ratio", "precise typography".

### "Modern ≠ universal"
"Modern design" is too vague — model gives 2010-2015 design trends (gradient, flat 2.0). Write specific eras: "2024 contemporary", "Y2K revival", "post-internet aesthetic".

### Logos must have negatives
Without negative, model auto-adds: rainbow gradient, 3D bevel, drop shadow, glow, stock icon. All disasters for logos.

### Font descriptions must be specific
"Elegant font" is vague. Write: "thin sans-serif", "display serif", "hand-lettered script", "monospace", "Didone serif".

### Colors via paint names / brand colors
Don't write "red" — write "oxblood red", "Pantone 18-1664", "Hermès orange".
