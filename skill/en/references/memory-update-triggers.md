# Memory Update Triggers

One of this skill's core values is **learning user preferences through ongoing interaction**. After each prompt, scan interaction signals to decide whether to update memory.

## Core Principle

- **Don't memorize from a single task** (one dark romance shoot ≠ user always does dark romance)
- **Do memorize repeating patterns** (3 consecutive corrections of the same kind = preference signal)
- **Do memorize explicit preferences** ("I always use Seedance" — direct signal)
- **Do memorize project context changes** (new client, new phase, new collaborators)
- Use `memory_user_edits`, add each as a separate edit

---

## Signals That Trigger Memory Update

### Signal 1: User explicitly states a preference

| User says | Memory entry |
|---|---|
| "I prefer platform X" | `User's go-to platform: X` |
| "I usually write Chinese prompts" | `User preference: Chinese prompts` |
| "I work in [industry]" | `User industry: X` |
| "Our studio is X" | `User studio: X` |
| "My client is X" | `Current client: X` |
| "We're targeting TikTok" | `Primary platform: TikTok` |
| "No emoji" | `User preference: no emoji` |
| "Never write slow motion" | `User preference: always exclude slow motion (added to default negative)` |
| "I like [photographer] style" | `User aesthetic anchor: [photographer name]` |

Call `memory_user_edits` immediately.

---

### Signal 2: User repeatedly corrects the same issue

If user **consecutively corrects** the same type of issue 2-3 times in one session or across sessions, that's a hidden preference.

**Examples**:
- User says "shorter" 3 times in a row → record `User preference: short prompt output`
- User says "don't write photorealistic" twice → record `User preference: avoid "photorealistic", use specific equipment instead`
- User says "add [photographer] style" twice → record `User common anchor: [photographer]`

**How to determine "consecutive"**:
- 2+ within same session → record
- Same type of correction across sessions → record (even if once each time)

---

### Signal 3: Project context change

| Signal | Memory entry |
|---|---|
| "Now working on new project X" | `Current project: X (replace old)` |
| "Working with [name]" | `Current collaborator: [name] (role)` |
| "Client changed to Y" | `Current client: Y` |
| "Project delayed / completed" | `Project status: [status]` |
| Switching trend / style phase | `Current phase: [trend]` |

---

### Signal 4: Aesthetic anchor change

- User references a photographer / director / brand not used before → add to user's "aesthetic library"
- User explicitly says "no more X style" → mark as anti-preference

---

### Signal 5: Tool chain change

- User mentions new platform / new tool
- User switches primary platform
- User says "X platform isn't working"

---

## When NOT to Update Memory

### Single-task preferences
User doing one retro project ≠ always retro. Unless they **explicitly say** "all my projects are retro", don't record.

### Temporary debugging
User saying "try A, try B" while debugging — that's exploration, not preference.

### One-off corrections
User saying "not this time" — that's just this time. Need 2+ consecutive corrections of the same item to record.

### Already recorded
Run `memory_user_edits view` before updating to avoid duplicates.

### Don't record sensitive personal info
- Email, phone, address
- Client confidential info (contract amounts, internal conflicts)
- Personal life details irrelevant to project

---

## How to Write Memory Entries

### Good entries (specific, actionable)
- ✅ `User studio: Continuous Tracks, focuses on AI film projects`
- ✅ `Current project: [Brand] FW26 ad, cottagecore trend, primary TikTok`
- ✅ `User aesthetic anchors: Petra Collins, Christy Dawn, Sofia Coppola`
- ✅ `User preference: avoid all slow motion (added to default negative)`
- ✅ `User go-to platforms: Seedance (video), Midjourney (image)`

### Bad entries (vague, not actionable)
- ❌ `User likes art` — too vague
- ❌ `User did cottagecore once` — single task
- ❌ `User was rushed last time` — subjective speculation

---

## When to Merge / Update Existing Entries

If memory already has related entries, **prefer replace over add**:

| Situation | Operation |
|---|---|
| User changed client | `replace` old "current client" entry |
| User added new photographer anchor | `replace` old "aesthetic anchors" entry, merge old + new |
| User switched from Seedance to Kling | `replace` platform entry |
| User project phase advances | `replace` phase entry |

---

## Timing of Memory Updates

When in the flow to trigger update?

### Must update
1. **After onboarding** — save locked background, project, style
2. **When user explicitly says "I prefer / I always / don't / please remember"** — immediately
3. **When project context has major change** — immediately

### Should update
4. **After 2-3 consecutive corrections of same type** — update after this round's reply
5. **When user mentions new collaborator / tool / client** — update after this round's reply

### Don't update
6. Small adjustments within a single task
7. Trial-and-error during exploration
8. Info already recorded

---

## Error Patterns

### Don't update every turn
After 5 prompt tasks in a row, maybe only 1-2 memory updates needed. Not every turn.

### Don't update without checking first
Before updating, run `memory_user_edits view` to avoid duplicates or conflicts.

### Don't lock in too tightly
User preferences change. Leave room for "can be overridden" — next time if user clearly says "different direction", boldly replace.

### Don't treat conversation content as facts
Character dialogue user wrote in script, fictional scenes in prompt testing — **these are not user's real identity**. Distinguish "what the user is doing" from "who the user is".
