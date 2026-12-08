# Timing: frame counts for real motion (at 30 fps)

All numbers are **starting points**. Adjust by ±20% for character (heavier = slower, lighter = snappier), but never drop the structure: anticipation → action → follow-through → settle → hold.

At 60 fps, double every number. At 24 fps, multiply by 0.8.

## Core rules
| Rule | Frames | Why |
|---|---|---|
| Minimum readable hold (a pose, a number, a UI state) | **10 f** | The eye needs about 1/3 s to register |
| Key-moment hold (payoff, reveal, punchline) | **15–20 f** | Lets it land; the "pause is the tension" |
| Dramatic freeze before a big event | **12–18 f** | The egg reel: "15 frames of nothing" |
| Max static hold before it feels dead | **45 f** | After that, add a moving hold: 1–2% scale or drift, or a blink |
| Offset between related parts (overlap) | **2–4 f** | Eyes → head → body → hair/cloth/props |
| Eyes lead the head | **3–4 f** | The egg reel uses 3, @raycfu uses 4 |
| Overshoot past the target | **+5–15%** of the move, back over **4–6 f** | Gives weight and life |
| Settle after overshoot | **4–8 f** | |
| Anticipation length | **20–40%** of the action length | A small opposite move first |

## Common actions
| Action | Breakdown (frames) |
|---|---|
| **Blink** | close 2 f → shut 1–2 f → open 3 f (6–7 f total) |
| **Eye dart** (look somewhere) | 2–3 f, ease-out; hold ≥ 10 f on the new target |
| **Head turn** (45–90°) | anticipation 2 f (slight opposite) → turn 8–12 f ease-in-out → overshoot 3° → settle 4 f |
| **Nod** | down 4 f → up 5 f → small down 3 f → settle 3 f |
| **Finger/hand press a button or phone** | lift/anticipation 4 f (up 1–2 cm) → strike 3 f (ease-in) → contact frame → compress 2 f (button down 1–2 mm) → **screen reacts 1–2 f after contact** → release 5 f (ease-out) → hand settles 6 f |
| **Tap on a phone screen** | hover 3 f → down 2 f → contact → ripple/UI change starts 1 f later → up 4 f |
| **Typing burst** | 2–3 f per keystroke, alternate hands, uneven rhythm (2,3,2,4,2) |
| **Pick up an object** | reach 8–10 f → grip 2 f (fingers close) → lift 8 f with a slight drag on the object (it starts 1–2 f after the hand) |
| **Object slides into place** | 8–12 f ease-out, overshoot 3–5% → settle 4 f |
| **Pop-in** (object appears) | scale 0 → 110% in 4–5 f → 95% in 3 f → 100% in 3 f |
| **Pop-out** | 100% → 110% in 2 f → 0 in 3 f (ease-in) |
| **UI card slides in** | 6–8 f ease-out (fast in, soft landing) + 2–3 f micro-overshoot |
| **Text/caption pop** | scale 80 → 100% plus opacity 0 → 1 in 3–4 f; on the word's first frame |
| **Counter roll** (number counts) | 15–30 f, ease-out (fast start, slows into the final number), then hold ≥ 15 f |
| **Wobble before an event** | 3 wobbles, each **bigger and closer together**: e.g. ±4° over 12 f, ±7° over 9 f, ±11° over 7 f |
| **Crack/line races across** | 4 f (fast = energetic); light or emission ramps up over the same 4 f |
| **Burst / explode / hatch pop** | 3 f; stretch +30% along the motion axis with volume kept (see squash/stretch) |
| **Debris/shell pieces flying** | parabolic arcs, 18–30 f in the air, spin 180–540°, hit the ground and bounce once at 30–40% height |
| **Landing (thing lands on head/table)** | fall per physics → squash 2 f (−15 to −25%) → rebound 3 f → settle 4 f |
| **Glow/light leak on** | 4–6 f ramp up, slight flicker (±10%) for 6 f, settle |
| **Camera flash transition** | 2 f ramp to white → 1–2 f full white → 3–4 f fade into the new shot (6–8 f total) |

## Physics (use real numbers so motion feels right)
- **Fall time:** `t = √(2h / 9.81)` seconds, so frames = `t × fps`.
  - 10 cm drop ≈ 0.143 s ≈ **4 f**
  - 30 cm ≈ 0.247 s ≈ **7–8 f** (@raycfu's ball)
  - 1 m ≈ 0.452 s ≈ **14 f**
- **Bounce:** each bounce reaches about **50–60%** of the previous height. Time in the air scales with √height. Squash on contact 2 f, stretch while fast.
- **Thrown arc:** a parabola. Up is ease-out (slowing), down is ease-in (speeding up). The apex holds about 2 f of "hang".
- **Heavy vs light:** heavy objects have longer anticipation, smaller overshoot and less bounce. Light objects are snappy, overshoot more and bounce more.

## Squash and stretch (volume must stay constant)
If the Z scale is `s`, then the X and Y scale = `1/√s`.
- Stretch +30%: Z = 1.30, X = Y = 0.877
- Squash −20%: Z = 0.80, X = Y = 1.118

Stretch **along the direction of motion** while moving fast; squash **on impact**. Never on rigid mechanical things like phones or monitors; use overshoot and settle for those instead.

## Easing cheat sheet (Blender interpolation names)
| Motion type | Easing |
|---|---|
| Starts from rest, comes to rest | `BEZIER` (auto-clamped) or `SINE` / `CUBIC` with `EASE_IN_OUT` |
| Arrives and lands softly (UI in, camera push stops) | `EASE_OUT` (`QUART` / `EXPO` for snappy) |
| Departs and accelerates away (UI out, falling) | `EASE_IN` |
| Overshoot and settle (pop-in, slide-in) | `BACK` with `EASE_OUT` (back ≈ 1.2–1.7) |
| Bouncy landing | `BOUNCE` with `EASE_OUT` (only for cartoony, light things) |
| Elastic wobble | `ELASTIC` with `EASE_OUT` (use sparingly) |
| Mechanical tick, counter digits, constant travel | `LINEAR` or `CONSTANT` |
| A hold | duplicate the key, or use `CONSTANT` |

## Readability of text
- Caption: 1–2 words on screen at a time, popping on the word.
- Any other text card: on screen for at least `(words × 7) + 15` frames.
- Hero number: hold ≥ 20 f after the counter lands.

## Pacing of a 30–60 s explainer
- New shot every **60–90 f** (2–3 s); fast sections 40–50 f, payoff 90–120 f.
- Breathing room: after every 3 fast shots, give one held beat (≥ 20 f) so the viewer catches up.
- Stop the music or tick bed for 10–20 f right before the reveal (tension), then hit on the reveal frame.
