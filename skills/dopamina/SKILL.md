---
name: dopamina
description: Visual and interaction style for dopamine-driven personal UIs (ADHD-friendly). Pixel/CRT/dither aesthetic, 5-tier rarity system with dithered auras, rewards on every action, daily ritual, fast and light. Use when building or restyling UI for the user's "segundo cérebro" or anything they ask "no estilo dopamina".
---

# Dopamina

Goal: every action feels rewarding, nothing is confusing, the app becomes a daily rite. AI does the input; the user mostly looks, drags, and taps.

## Look
- Fonts: `Press Start 2P` (labels, numbers, titles, small sizes) + `VT323` (body, 20-24px).
- Background: full-screen Bayer 4x4 ordered-dither canvas at 1/6 resolution, ~20fps. One field per section (swirl, waves, falling columns, heartbeat rings, plasma), cross-faded on change. Reacts: pointer glow, click ripple, reward pulse.
- CRT overlay on top: scanlines + vignette + slow roll. Scanlines also inside cards.
- Hard shadows (`0 4px 0 #000`), 2px black borders, no soft blur shadows except rarity glow.
- No boxed "containers" for content: pages float on the shader with their own layout. Only floating tools (ritual, side sheet, dock) get a panel.

## Rarity (the heart of it)
| tier | color | effect added |
|---|---|---|
| Comum | #9ba3ae | frame + faint dithered tint |
| Incomum | #3fd16b | breathing dithered aura |
| Raro | #3d8bff | + dithered scan band sweeping the face |
| Épico | #c44df0 | + aura pulse, violet frame glow, pixel embers rising |
| Lendário | #f6c544 | gold only (never rainbow): spinning gold conic frame, faster pulse/scan/embers, gold title, ✦ sparkles |

- Effects live OUTSIDE the card (`.aura`, `inset:-12px`, `z-index:-1`, card has `isolation:isolate`) so text stays readable.
- Dither = CSS masks: 50% checker and 25% sparse SVG data URIs at `4px 4px`. Aura = inset box-shadow bands masked by the dither (dense near edge, sparse outside).
- Embers = `conic-gradient(from 90deg at 2px 2px, transparent 75%, var(--c) 0)` tiles animated upward.
- Rarity applies to everything countable: tasks, money (by amount), workouts (PR = lendário), graph nodes (by connections), agents (gacha roll: 45/28/15/9/3%).

## Motion & feedback
- Buttons: 60ms translate + hard shadow, no springs. Reveals/deals: spring (stiffness ~300).
- Every action responds: sound (WebAudio synth: hover blip, tab, whoosh, coin, pick/drop, fanfare by rarity), `+XP` float text, pixel confetti, background ripple.
- Level = gold progress ring + "Nível N" + XP text. Streak flame. Daily ritual (mood, mission, talk) = biggest reward of the day.
- Respect `prefers-reduced-motion`: kill animations, keep color/state.

## UX rules (tapa-de-ux + ui-ux-pro-max)
- Dock: 3-5 sections, icon + label, sliding colored pill on current. Number keys switch.
- One primary action per screen; title says where you are; tabs of a section live in the top HUD.
- Fewest inputs: one ask/store bar, chat that files everything, drag & drop, click-to-create. Rarity guessed from words.
- Contrast 4.5:1, 44px targets, visible focus, labels on icon buttons.

## Performance
- No three.js. 2D graph via React Flow, radial tree, expand on click, labels hidden when zoomed out.
- Twinkle/sparks via direct DOM class toggles, not React state. Animate only transform/opacity/filter.
