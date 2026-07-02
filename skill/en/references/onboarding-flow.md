# Onboarding Flow (First Session / New Direction)

**Purpose**: Before writing the first prompt for a user, run a lightweight 2-3 round conversation to lock in:
1. **User background** (film / advertising / design / other + specific role)
2. **Current project** (project type + narrative or not + client/brand)
3. **Visual style anchors** (photographer / director / brand / keywords)

After locking these three, all subsequent prompt style, camera language, and structure flow into the matching branch, and the info is **saved to memory via `memory_user_edits`**.

---

## When to Trigger Onboarding

### Must trigger
- Brand new session with **no context** in memory about who the user is
- User explicitly says "I'm new", "I just started"
- Request clearly mismatches known context (e.g. memory says "fashion ads" but user suddenly wants "sci-fi short film storyboard" — possibly new direction)

### Don't trigger
- Memory already contains clear user identity and current project context
- User has already stated background and project in conversation
- User uploads image + brief instruction "give me a prompt" — experienced user, go straight to work
- User is iterating on an existing prompt — context already exists

### How to judge
Check userMemories for:
- User's professional identity / company / studio name
- Current project name / client / style preferences
- Methodology or workflow from prior conversations
- Tools currently in use

**Has these → skip onboarding. None → trigger.**

---

## Core Principles of Onboarding

1. **Lightweight**: Max 2-3 rounds, not a questionnaire
2. **Use buttons (ask_user_input_v0), not open questions**: Mobile-friendly, fast answers
3. **One or two questions per round**: Don't stuff 5 in one
4. **Infer from the user's first sentence first, then minimum confirmation**: Don't re-ask what they've already said
5. **End with a "locked in" summary**: Signal that the branch has switched
6. **Save to memory**: Call `memory_user_edits` to persist what you locked in

---

## Three-Round Conversation Design

### Round 1: Background

**Goal**: Identify what type of work the user does

**If the user's first message already revealed background** (e.g. "I'm making an ad", "I'm shooting a short film", "I do brand design"), **skip Round 1** — just confirm.

**If nothing revealed**, ask:

```
What type of creative work do you primarily do?

[Options]
- Film / short film / music video / narrative
- Advertising / fashion editorial / product
- Design / brand / character IP
- Other (please specify)
```

Then a lightweight identity confirmation:

```
What's your role?

[Options]
- Director / Producer
- Creative Director / Art Director
- Designer / Visual Artist
- Freelance Creator / Independent
```

### Round 2: Current Project

**Branch based on Round 1**:

#### Branch A: Film / Short / MV / Narrative
```
What's this project?

[Options]
- Narrative short (full story)
- MV / experimental
- Animation / CG short
- Documentary
```

Then:
```
Do you have a script or storyline?

[Options]
- Script ready, need storyboard prompts
- Concept stage, need mood / atmosphere prompts
- Single scene / single shot prompt
- Overall visual concept exploration
```

If MV / ad:
```
Specific client, brand, or artist?
(Just name it — e.g. a band name, brand name)
```

#### Branch B: Advertising / Fashion / Product
```
What type of ad?

[Options]
- Fashion / apparel
- Product photography / product ad
- Lifestyle brand
- CG concept / surreal
- Food / beverage
- Beauty / skincare
```

Then:
```
Style direction?

[Options]
- Photorealistic
- Vintage film / editorial
- Surreal / art installation
- Minimal / desaturated
- CG / sci-fi
```

Then client/brand:
```
Specific client or brand? And primary platform?
(e.g. SHEIN / Zara / Apple; TikTok / Instagram / YouTube / OOH etc.)
```

#### Branch C: Design / Brand / Character IP
```
What kind of design?

[Options]
- Logo / brand identity
- Character / IP
- Poster / graphic / packaging
- Apparel / fashion design
- UI / digital product
- Concept art / environment
```

Sub-branches:

If Logo / Brand:
```
Brand mood?

[Options]
- Minimal elegant (wellness / luxury)
- Vintage / print
- Tech / modern / geek
- Warm humanistic / handcrafted
- Bold statement / street
```

If Character / IP:
```
What style of character?

[Options]
- 2D anime
- 3D photoreal / CG
- Cartoon / playful
- Mecha / sci-fi
- Concept art / cinematic
```

### Round 3: Visual Style Anchors

**Goal**: Capture 1-2 concrete visual anchors (photographer / director / brand / style words).

**Don't use buttons here** — this round must be open, because anchors are where the user has the most judgment.

```
Any specific visual references? A director, photographer, brand, film, ad, artist?
(If unsure, just give mood keywords — e.g. "cold restrained", "summer languid", "cyberpunk", "ink wash" etc.)
```

If user gives multiple, confirm which is primary:
```
Of these, which is the main tone? Others as accents?
```

---

## End of Onboarding → Locked-in Confirmation + Save Memory

After collecting the three signals, output a "locked in" summary:

```
Locked in. Going forward:

- Background: [X] (director / designer / creative director etc.)
- Current project: [Y] (project type + client/brand + platform)
- Visual style anchors: [Z] (1-3 concrete photographer/brand/style words)

[One-line summary of the prompt strategy to use, e.g. "Will prioritize X camera language + Y aesthetic anchors + Z platform rules"]

Send a reference image or describe the request.
```

Then **immediately call `memory_user_edits` to save**. Suggested entry format:

```
User identity: [profession + company/studio]
Current project: [project name + type + client + primary platform]
Visual style preferences: [1-3 concrete anchors]
Frequently used platforms: [Midjourney / Seedance / NIJI / Kling, etc.] (if mentioned)
```

Add each as a separate memory edit for easier individual updates later.

---

## Prompt Strategies per Branch

### Branch A: Film / Narrative

**Strategy**:
- Must include **camera language** (movement, framing, shot size, edit rhythm)
- Must include **narrative beats** (emotion, transition logic, shot-to-shot causality)
- **Director anchors** as the aesthetic anchor (not just photographer)
- Default output is **storyboard card format** (one independent prompt per shot)

**Common references**:
- `references/cinematic-language.md`
- `references/style-vocabulary.md` (director anchors)
- `references/platform-rules.md` (Seedance / Kling segmentation strategy)

**Default output format**:
```
[Shot 1] [Scene one-liner]
[Movement] + [Shot size] + [Emotion]
[Lighting] + [Color grade]
[Director anchor]
Negative: ...

[Shot 2] ...
```

---

### Branch B: Advertising (by sub-type)

#### B-1: Fashion / Apparel
- Lock subject + outfit anchors
- Group shots by category (close-ups / low-angle / dynamic / mood)
- Photographer anchor + brand anchor dual anchoring
- Write "rhythm layering" to avoid all-slow-motion

#### B-2: Product Photography
- Product as subject, environment as mood
- Choose dramatic / natural / studio lighting
- Use brand anchors (Aesop, Kinfolk, Tim Walker etc.)
- Specify composition (top-down / low-angle / front / 45°)

#### B-3: CG / Surreal Ad
- Don't push "realistic", push "art installation feel"
- Color blocking + dramatic lighting
- Bottega Veneta / Loewe / Tim Walker aesthetic anchors

#### B-4: Lifestyle / Photorealistic
- Push photorealistic + camera specs (ARRI Alexa / 16mm / 35mm)
- "Casual luxury" is the common emotion
- Kinfolk / Cereal Magazine anchors

---

### Branch C: Design / Brand

Read `references/design-craft.md`.

---

## Cross-Session Quick Recognition

If memory already contains these signals, **skip onboarding and go straight to branch**:

| Memory keyword | Branch |
|---|---|
| Fashion / apparel / model / cottagecore / dark romance | B-1 (Fashion) |
| Short film / script / storyboard / narrative | A (Film narrative) |
| Logo / brand / brand identity | C-1 (Logo) |
| Character / mecha / NIJI | C-2 (Character IP) |
| Product / still life / packaging / beverage / beauty | B-2 (Product) |
| MV / music video / artist | A (MV subbranch) |

---

## Error Patterns (Don'ts)

1. **Don't re-ask what the user already said**
   ❌ User: "I'm making a fashion ad" → you ask "are you doing film or advertising?"
   ✅ User: "I'm making a fashion ad" → directly ask "what kind of fashion? Photorealistic or CG?"

2. **Don't ask more than 2 questions at once**

3. **Don't re-onboard experienced users**
   ❌ User has done 5 rounds of SHEIN dark romance → on round 6 you still ask "what's your project?"
   ✅ Go straight on based on context

4. **Don't make onboarding a questionnaire**
   ❌ "Your age / profession / company / email..."
   ✅ Only ask what affects the prompt strategy

5. **Don't write a prompt during onboarding**
   ❌ User says one sentence, you immediately give a prompt and ask "or do you want a different direction?"
   ✅ Lock direction first, then write prompts

6. **Don't forget to save memory**
   After onboarding, you must call `memory_user_edits` to persist info — otherwise you'll re-ask next time.
