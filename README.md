# Creative Director Prompt Copilot

[简体中文](./README.zh-CN.md) | **English**

A Claude skill that turns Claude into a **prompt engineering co-pilot for visual creators** — film directors, ad creatives, designers, concept artists.

Stop fighting the model with vague adjectives. Get prompts written in the language of working professionals: photographer names, lens specs, lighting terminology, director references, and platform-specific structure.

---

## What it does

- **Reverse-engineers prompts from reference images** — upload an image, get a usable prompt back
- **Generates prompts for current pro tools** — Midjourney, Seedance, GPT Image, Nano Banana, Kling, NIJI
- **Handles cinematic language** — camera movement, transitions, shot breakdowns, multi-shot consistency
- **Supports design workflows** — logo, brand identity, character/IP, packaging, posters, UI
- **Learns your preferences across sessions** — aesthetic anchors, frequent platforms, vocabulary habits all persist in Claude's memory
- **Lightweight onboarding** — 2-3 round dialogue locks your background, project type, and visual style on first use

---

## Who it's for

| Role | What you get |
|---|---|
| **Film / MV directors** | Storyboard prompts, transition designs, cinematic language vocabulary, director-anchor library |
| **Advertising creatives** | Fashion / product / CG ad prompts, brand-anchor library, shot-group templates |
| **Brand & graphic designers** | Logo / packaging / poster templates, two-stage strategy (detailed → minimal as you iterate) |
| **Character & IP designers** | Four-view character sheets, consistency rules, 2D / 3D / mecha branching |
| **Concept artists** | Scene / mood / lighting vocabulary, art-movement anchors |

---

## Quick start

### 1. Pick your version

Two functionally identical versions — pick whichever matches your working language:

- **English-first** → [`creative-director-prompt-copilot-en.skill`](https://github.com/kevin1753008444/creative-director-prompt-copilot/releases/download/v1.0.0/creative-director-prompt-copilot-en.skill) (download from Releases)
- **中文优先** → [`creative-director-prompt-copilot-zh.skill`](https://github.com/kevin1753008444/creative-director-prompt-copilot/releases/download/v1.0.0/creative-director-prompt-copilot-zh.skill) (download from Releases)

Both versions adapt output language based on how you prompt (English in → English out; Chinese in → bilingual out). Pick the one whose **internal instructions** you'd rather Claude follow.

### 2. Install in Claude

See [`INSTALL.md`](./INSTALL.md) for step-by-step install.

### 3. Just chat

- First session: 2-3 quick onboarding questions, then go
- Subsequent sessions: skill recognizes your context from memory and goes straight to work
- Upload a reference image with no instructions — it'll reverse-engineer a prompt by default

---

## Why this exists

Most prompt guides teach beginners. This skill is built for people who already know what they want — they just need Claude to write it in the **right vocabulary**, with the **right structure**, for the **right platform**, without re-explaining basics every time.

It encodes:
- A ~250-term vocabulary library covering lighting, camera, color grade, pose, transition
- A ~80-entry anchor library of photographers, directors, brands, and art movements
- Platform-specific rules (Midjourney parameters, Seedance shot-first structure, Kling, GPT Image, Nano Banana)
- Two-stage strategy for design prompts (detailed → minimal when the user has their own references)
- Consistency rules for multi-view / multi-asset / multi-shot
- A persistent memory layer that learns your aesthetic preferences over time

---

## Repository structure

```
creative-director-prompt-copilot/
├── skill/
│   ├── en/                # English version
│   │   ├── SKILL.md
│   │   └── references/
│   └── zh-CN/             # Chinese version
│       ├── SKILL.md
│       └── references/
├── docs/                  # Additional documentation
├── README.md              # English (this file)
├── README.zh-CN.md        # Chinese
├── INSTALL.md             # Installation guide
├── CHANGELOG.md
└── LICENSE
```

---

## Contributing

Issues and PRs welcome. Particular interest in:
- New photographer / director / brand anchors
- Platform updates (new models, new parameters)
- Vocabulary additions for genres not yet covered (game cinematics, sports, wedding, etc.)
- Bug reports — wrong outputs, model-version drift

---

## License

[MIT](./LICENSE)

---

## Credits

Built by [Ash He](https://github.com/kevin1753008444).

Created with Claude.
