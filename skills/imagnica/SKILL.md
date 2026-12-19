---
name: imagnica
description: >-
  Write XML-lite act scripts and render them into narrated 2D animated
  films with Imagnica. Use when the user wants an explainer, promo,
  shorts or any narrated animated video made from a topic, script or
  product description, or wants a rendered act inspected and edited.
---

# Imagnica - act scripts to narrated films

Use the Imagnica MCP tools:

- `get_script_spec` - the full XML-lite format for this deployment.
- `validate_script` - free dry run: parsed acts, timings, gate errors, auto-fixes.
- `create_project` - draft with locked settings (language, voice, format, aspect, duration, resolution, fps, model).
- `submit_script` / `get_quote` - attach acts and price them.
- `render_film` - render (charges credits), then poll `get_status`.
- `get_act` / `get_act_frame` - one act's script, narration, assets and a PNG frame at any timestamp.
- `request_edit` / `replace_act_script` - fix a rendered act, then re-render.
- `get_usage` - credit balance, pricing profile, phone-verification status.

## Workflow

1. `get_script_spec` once, then draft the acts.
2. `validate_script` and fix every error - it is free, iterate until clean.
3. `create_project` -> `submit_script` -> `get_quote`.
4. `render_film`, poll `get_status` until completed.
5. Inspect acts with `get_act_frame`; fix with `request_edit` or `replace_act_script`.

## Act format

One `<act>` per visual world, id sequential from 1, max 20 acts. Each act
plays 6-60 seconds. Alternate choreography prose with narration:

```xml
<act id="1" title="The Trampoline Universe">
A taut trampoline fabric stretches across a dark stage, a heavy steel marble
resting in a deep dent at its center.
<n>Gravity is not a pull. It is the dent itself, carved into the fabric of space.</n>
A second marble spirals slowly toward the heavy one at the center.
<n>Planets do the same, falling forever without ever landing.</n>
<pause sec="1.0" />
</act>
```

Rules:

- `<n>...</n>` is spoken narration; every `<n>` needs choreography prose beside it describing what the viewer sees.
- `<pause sec="1.0"/>` is a silent beat clamped to 0.5-3.0s, only between complete sentences or at act ends.
- Narration language must match the project language (English, Hindi Devanagari, or Hinglish code-mixed Devanagari). Never Romanised Hindi.
- On-screen text: short English labels only. Never describe Devanagari as picture text (it renders as tofu), and never ask for a wordmark/brand name (including "Imagnica") as scene text.
- Choreography: concrete 2D action and spatial relations. No colors/hex, lighting, typography or camera direction; no invented facts or statistics. No `<`, `>` or `&` inside `<n>` - spell symbols out.
- Sound cues are sparse and optional: `<bgm id="warm-pad" gain="0.16" fade_in="1.0" fade_out="2.0"/>` at most once per film, in act 1 (presets: warm-pad, tension-bed, playful-pluck, corporate-pulse); `<sfx id="whoosh" at="beat:2" gain="0.6"/>` at most 3 per act (ids: whoosh, pop, click, riser, sparkle, thud, chime).
- End the final act on the strongest beat (takeaway/CTA) with a closing `<pause sec="1.0"/>`.

## Writing good acts

- Open act 1 by grounding the topic in one concrete, visual image.
- One idea per act; 2-4 short narration sentences; aim ~2.7 words/sec English, ~1.9 Hindi/Hinglish.
- Show transformations (before -> after) instead of describing abstractions.
- Keep a through-line: a recurring character or object across acts.

## Settings that matter

- `videoFormat`: explainer (16:9); promo and shorts lock 9:16.
- `duration`: 1m, 2m, 5m or 10m.
- `model`: low, medium, high or xhigh - higher tiers cost more per second.
- `fps`: 30 or 60.
- Check `get_usage` and `get_quote` before rendering; renders settle per finished second.
