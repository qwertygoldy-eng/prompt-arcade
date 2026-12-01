# Prompt Arcade

Describe a game — play it immediately. An **agent skill + web app** built for
[Pollinations quest #20021](https://github.com/pollinations/pollinations/issues/20021):
"describe a game, get a playable game."

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## What it does

Type *"a cat on the Moon dodging meteor showers and collecting fish"* →

1. **Pollinations text model** designs the game: mechanic (`dodge`/`collect`/`defend`), difficulty, palette, backdrop image prompt.
2. **Flux paints** the game backdrop.
3. **A fixed safe engine** runs it: canvas arcade, keyboard + touch, score, timer, game over.
4. **Share link**: `arcade.html#g=<config>` — friends play the exact same game **without signing in and without spending Pollen** (the config is self-contained; no API call on their side).

## Safety model (the part that matters)

The LLM output is **never executed**. The engine reads only a whitelisted JSON
schema — `mechanic` from a 3-value enum, `speed` clamped to [1,3], `items` to
[3,9], palette hex-validated, strings length-capped. Malformed model responses
fall back to a default game rather than breaking the page. Model-as-config,
never model-as-code.

## Files

| Path | What it is |
|---|---|
| `arcade.html` | Frontend-only web app. `<polli-connect>` sign-in → the player spends **their own Pollen** on generation. No server. |
| `SKILL.md` | Agent skill ([Agent Skills format](https://agentskills.io/)) for coding agents — describes the design→validate→paint→play loop. |

## Billing

- Generation (text design + one Flux backdrop) is paid by the signed-in user via
  [Pollinations Pay](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md):
  ~0.003 Pollen text + ~0.002 Pollen backdrop per game.
- Playing and sharing are free — replays are pure client-side.
- Keyless tier works for a quick demo (rate-limited per IP).

## License

MIT.
