# Shot Spec Format, with Worked Examples

Every shot gets one spec block before anything is built. Frames are **absolute** project frames at 30 fps. Words in quotes are voice lines with their start frame from the word timestamps.

```yaml
shot: 07
intent: CLAIM                      # HOOK | PROBLEM | CLAIM | NUMBER | PROCESS | COMPARE | REVEAL | GLUE | CTA
frames: F412–F489                  # 77 f = 2.6 s
vo: "My phone tells me my whole day before I'm even up."
vo_word_frames: {My: 412, phone: 418, whole: 441, day: 446, up: 476}
subject: Phone                     # Blender object name; must exist
framing: CU, 85 mm, f/2.0, focus=Phone
camera:
  move: slow push-in
  from: cam_phone_pushin @ dist 0.45 m
  to: dist 0.38 m                  # −15%
  start: F414                      # 2 f after cut
  end: F489
  easing: SINE EASE_IN_OUT
action:                            # every beat numbered, in order
  - F418 Phone screen wakes: emission 0 → 1 over 4 f (EASE_OUT), on "phone"
  - F420 Notification card slides down from top of screen: 7 f EXPO EASE_OUT, overshoot 4%, settle 3 f
  - F441 Hand_R enters frame-right: anticipation lift 3 f, reach 8 f (arc, not straight)
  - F452 finger contact on card (on "day" +6 f); card compresses 2% for 2 f; UI ripple starts F453
  - F457 hand releases 5 f, exits frame-right over 8 f (EASE_IN)
  - F465–F489 hold on the screen (24 f); 1% drift continues
graphics:
  caption: karaoke, top, words pop on vo_word_frames
  callout: {target: Phone.screen, label: "MORNING BRIEF", sub: "auto, 6:30 am", draw_on: F441, draw_frames: 6}
  hero_number: none
transition_in: match cut (previous shot ended on the round alarm-clock face; this opens on the round phone camera bump)
sfx:
  - F418 soft screen-wake tone
  - F452 tap click (on contact frame)
  - F441 low hit on "whole day"
checks: [hold ≥10 f on read moments, hand on arc, screen reacts 1 f after contact, nothing starts on the same frame]
```

---

## Worked example 1: the egg hatch from @thinxai.channel, fully directed
This is the reel's "6 lines" made frame-exact. Use it as a model of the level of detail required.

**Prompted (bad):** "Make a baby dragon hatch from an egg." The result looks dead: everything moves at once, at constant speed, with no pauses.

**Directed:**
| # | Beat | Frames | Direction |
|---|---|---|---|
| 1 | **Wobble** | F0–F28 | 3 wobbles on the egg's Y-rotation, **each bigger and closer together**: ±4° over 12 f (F0–F12), ±7° over 9 f (F12–F21), ±11° over 7 f (F21–F28). Pivot at the base. SINE ease each swing. A tiny 1–2 f pause at each extreme. |
| 2 | **Crack** | F28–F32 | One crack line **races up in 4 frames** (shape-key or mask reveal from bottom to top, EXPO EASE_OUT). **Light leaks out**: crack emission 0 → 8 over the same 4 f, warm orange; a point light inside the egg 0 → 300 W. |
| 3 | **Hold** | F32–F47 | **Freeze. 15 frames of nothing.** Only the glow flickers ±10%. All sound drops out. "That pause is the tension." |
| 4 | **Pop** | F47–F50 | **Pop in 3 frames:** the dragon scales Z to 1.30 (X/Y to 0.877) as it bursts up; the top shell flies off. **Shell pieces fly on arcs** (parabolas, 18–28 f airtime, spin 180–360°), landing around F70–F75 with one bounce at 35% height. The dragon settles: Z 1.30 → 0.92 (squash, F50–F52) → 1.03 (F52–F55) → 1.00 (F58). |
| 5 | **Look** | F58–F80 | **Eyes move first:** pupils dart left at F58 (2 f). **The head follows 3 frames later:** head turns 25° left, F61–F70 (SINE ease-in-out), overshoot 3°, settle by F74. Blink at F76 (close 2 f, open 3 f). |
| 6 | **Payoff** | F80–F105 | **The cap lands right on its head:** the top shell piece (kept in the air longer on a higher arc) falls from above (≈ 0.3 m, about 8 f per physics), lands F96. The dragon squashes 15% over 2 f, rebounds over 3 f, settles. Hold F100–F125 for the beat. A small "puff" of particles from the impact. |

**Why it works:** every line has a number. Beats are sequenced, not simultaneous. There's anticipation (the wobble), a silence before the big event (the hold), an exaggerated pop (stretch), overlap (eyes before head), and a comedic payoff that closes the shot.

---

## Worked example 2: a Willem-style explainer beat (a full 3-shot sequence)
**Script:** "Every morning JARVIS reads my calendar. It texts me the three things that matter. And it already moved my gym session because of rain."

| Shot | Frames | Intent | Spec summary |
|---|---|---|---|
| 01 | F0–F75 | CLAIM | **WS → CU:** opens on the dark desk at dawn (window light rising 0 → 0.6 over 60 f). **Camera-move transition**: the camera pushes from WS (28 mm) to a CU of `Monitor_L` over F10–F55 (CUBIC EASE_IN_OUT). F30: the monitor wakes (emission 4 f) showing the **real calendar screen recording**. On "calendar" (F48), a callout draws to the event list ("TODAY · 7 events"). Hold F55–F75. |
| 02 | F75–F140 | PROCESS | **Rack focus:** locked MCU with the monitor sharp in the back and the phone soft in front. F78: the phone vibrates (±0.5 mm X at 2 f per cycle, 10 f) and the screen wakes. F82–F92: focus racks to `Phone` (10 f). F90: a text bubble slides up on the phone screen (7 f, EXPO EASE_OUT, 4% overshoot). Three lines appear one by one at F96, F104, F112 (4 f each, offset 8 f). Hero number lower third: **"3"**, label "THINGS THAT MATTER", sub "out of 7 events". Hold to F140. |
| 03 | F140–F215 | REVEAL | **Flash cut** (F138–F145). A CU of the phone shows the calendar: the "Gym 7:00" card lifts (anticipation: dips 1 mm over 2 f), slides to 18:00 over 10 f (EASE_OUT + BACK 1.4), lands with a 2% squash and settles 4 f. F160: a rain icon pops in beside it (pop-in recipe). **Snap zoom** (6 f) to the card on "because of rain". Low hit on "rain". Hold 20 f. |

---

## Spec-writing checklist (before you build)
- [ ] Every shot has intent, frames, subject (a real object name), framing with lens and focus, a camera move with a reason, numbered action beats, graphics, transition in, and sfx.
- [ ] No two action beats start on the same frame unless they're the same object.
- [ ] Every big move has anticipation + settle; every key moment has a hold of ≥ 15 f.
- [ ] Camera moves match the intent table; transitions come from the approved list.
- [ ] The total of the frames matches the voice track length.
