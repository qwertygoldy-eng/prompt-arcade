---
name: prompt-arcade
description: Turn a game idea into an instantly playable arcade mini-game with AI-designed rules and backdrop. Use when the user wants to prototype a game, play a quick custom game, or turn "imagine a game about X" into something playable in the browser.
---

# Prompt Arcade

Turns any game idea into a playable arcade mini-game: Pollinations writes the rules
JSON and paints the backdrop, a fixed safe engine executes them. The model output is
never executed — only whitelisted fields within bounded ranges are read.

## When to use

- "make a game about X", "invent a game where you dodge/collect/defend X"
- "I want to play something like X"
- Quick game prototyping without a game engine.

## The three mechanics

| Mechanic | Goal | Fallback |
|---|---|---|
| `dodge` | avoid falling hazards, +2 each second survived | score floor 0 |
| `collect` | grab falling pickups, +10 each | — |
| `defend` | shield the base from hazards, shield meter 0–100 | score floor 0 |

## Workflow (agents)

### 1. Design the game

```
POST https://gen.pollinations.ai/v1/chat/completions
{"model":"openai/gpt-5.4-nano","messages":[
  {"role":"system","content":"Output ONLY JSON: {\"theme\":\"...\",\"mechanic\":\"dodge|collect|defend\",\"speed\":1..3,\"items\":3..9,\"seconds\":30|45|60,\"palette\":[\"#hex\"...],\"backdrop\":\"image prompt\"}"},
  {"role":"user","content":"<GAME IDEA>"}],"max_tokens":220}
```

### 2. Validate — never trust the model

Clamp every field: `mechanic` ∈ whitelist, `speed` ∈ [1,3], `items` ∈ [3,9],
`seconds` ∈ {30,45,60}, palette hex-checked, strings length-capped. This is the
security boundary — model output is data, not code.

### 3. Paint the backdrop

```
GET https://gen.pollinations.ai/image/{backdrop}?model=black-forest-labs/flux.1-schnell&width=640&height=400&nologo=true
```

### 4. Play

Run the engine (canvas, keyboard ←/→ or pointer, touch supported). On game over a
share link is produced: `arcade.html#g=<base64-config>` — friends play the exact
same game with **no API call and no sign-in**, the config is fully self-contained.

## Error handling

- `402` → user's budget exhausted; keyless tier also flaps, retry once.
- `429` → wait 10s, retry once.
- Malformed JSON from the model → re-ask once with "Output ONLY valid JSON", else fall back to `dodge`, speed 1.5.

## Example

"a cat on the Moon dodging meteor showers and collecting fish" → mechanic `collect`,
moon-stone backdrop in cool blues, 7 items, 45s. Playable immediately, share link
sent to a friend who plays the same Moon-cat level.
