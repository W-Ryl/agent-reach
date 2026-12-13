---
name: director
description: Use when planning, writing, building or reviewing any shot for Willem's explainer / "Here's How" videos in Blender. Turns a script into frame-exact shot specs (motion, camera, timing, transitions, graphics, sound), then builds and self-reviews them in Blender via the Blender MCP. Use it for every scene; never animate from a vague description.
---

# Director: turn scripts into directed shots

**The one rule:** *Don't describe it. Direct it.* A description says **what** happens ("the dragon hatches"). A direction says **how, how much, how fast, in what order, and what happens after**, in numbers ("wobble 3×, each bigger and closer together; crack races up in 4 frames; freeze 15 frames; pop in 3 frames, stretch up 30%; eyes first, head 3 frames later; the cap lands on its head").

Same model, same scene. The directed version looks alive; the prompted version looks dead. Every motion you write must have **numbers** (frames, %, degrees, cm) and **an order**.

Read these references before your first shot of a session:
- `references/timing.md`: frame counts for every common action, and the physics formulas
- `references/camera-and-transitions.md`: every camera move and transition, and **when** to use each
- `references/shot-spec.md`: the exact shot-spec format you must fill in, plus worked examples
- `references/blender-recipes.md`: bpy code for each motion (easing, squash/stretch, arcs, camera rigs, flashes, callouts)
- `references/blender-claude-workflow.md`: MCP setup options, **§10 lessons from a $32 AI commercial (intake, frame-number feedback, blockout fidelity, clay-still refs, whole-second sections, error triage, HyperFrames motion graphics, audio stems)**,, the scene-build prompt template, credit safety, and **Route A (Blender final, default) vs Route B (Blender previz → Seedance 2.5)**
- `references/sound-design.md`: **the sound pass**. Export `sfx:` markers from Blender as a cue list, pull candidates from Openverse, rank them with **Earshot** (Claude can't hear: never pick by file name), then place and duck them with **Real SFX**. The sound's peak lands on the contact frame (±1 f).

---

## Workflow (always in this order)

### Step 0: Intake (ask before building anything)
Willem brings his own rough concept (he brainstorms 15–30 min first). Then ask, all at once:
1. **Style/look:** reference videos or images, colour palette, realism level.
2. **Camera language:** handheld feel or locked and smooth? Which signature moves? Which lenses (wide 24–28 mm, normal 35–50 mm, tele 85 mm+)?
3. **Pacing:** total length, shot length, where the big beats are.
4. **Route:** A (Blender final) or B (previz → Seedance), and the credit budget.
5. **Must-show objects/UI** and any real screen recordings to use.

Then build the concept **piece by piece together** (Willem directs; Claude is the crew). A messy concept with no style, camera or lens info is the #1 cause of a bad first blockout.

### Step 1: Break the script into beats
Split the voiceover into sentences. Tag each with **one intent**:

| Intent | What the sentence does | Default shot recipe |
|---|---|---|
| HOOK | grabs attention, asks a question | Presenter MCU or hero wide; open-loop graphic ("?? — answer at the end") |
| PROBLEM | names what's wrong | Macro on the failing thing; slow push-in; low hit |
| CLAIM | states one fact about one object | Cut to the object (CU/ECU); slow push or drift; callout on the word |
| NUMBER | a measurable result | Hero number in the lower third with a counter from/to; plain-English comparison |
| PROCESS | step N of how to do it | Locked or slow-dolly medium shot; the action happens on screen with anticipation → action → settle |
| COMPARE | before vs after, A vs B | Split or matched framing; identical camera for both; hard cut between |
| REVEAL / PAYOFF | the answer to the open loop | Flash cut in; pull-back reveal or a counter landing; hold 15–20 f |
| GLUE | presenter talks between claims | Presenter MCU, locked, 1–2 s |
| CTA | ask to comment/follow | Hero bookend (same framing as the first shot); text card |

**One sentence = one shot of exactly the thing named.** If the sentence names an object ("my phone"), the shot is *of that object*.

### Step 2: Time it in frames
- Project fps = **30** unless Willem says otherwise. Write everything as `F<number>`; never seconds.
- Use the voice track's word timestamps (Wispr Flow / Whisper) to put every caption pop, cut and hit **on the frame the word starts**.
- A cut lands on the **first syllable** of the new sentence, or **2 frames before** it (the eye needs a beat).

### Step 3: Write a shot spec for every shot
Use the exact format in `references/shot-spec.md`. No shot gets built without a spec. Every motion in the spec has:
1. **Anticipation**: the small opposite move before the main move
2. **Action**: the main move, with a duration in frames and an easing
3. **Overshoot / follow-through**: goes past, comes back; loose parts lag
4. **Settle**: comes to rest over a set number of frames
5. **Hold**: stays still long enough to read (≥ 10 f; ≥ 15 f for a key moment)

Every spec also gets a `route:` line: **A** (Blender final, free; the default) or **B** (Blender previz → Seedance 2.5; only with Willem's OK and a stated credit cost). See `blender-claude-workflow.md`.

### Step 4: Build in Blender (via the Blender MCP), in 3 passes
1. **Layout:** objects, scale, camera framing for every shot. Take a viewport screenshot (look tool) and check framing against the spec.
2. **Motion:** keyframes from the spec, easing and F-curves (see `blender-recipes.md`). Check by scrubbing key frames with screenshots.
3. **Look:** materials, lighting (key + rim + one accent), DOF, motion blur, graphics.

Name everything (`Phone`, `Monitor_L`, `Hand_R`, `cam_phone_pushin`, `callout_phone`) so every spec line maps to an object.

Build with **Blender primitives and bpy code only**. Never call Higgsfield generator tools (3D model, character animation, image, video) without Willem's approval, because they spend credits. Refinement prompts must say what to **preserve** (path, timing, camera progression) and change only one thing.

### Step 4b: Hand the sequence to Willem for review (no render)
Bind the cameras to shot markers, set the frame range, save, and tell Willem to press **Space** in Blender. Ask for notes **by frame range** ("F685–F697: …"), shot by shot from the start. Apply the notes **in place**: preserve everything not mentioned, never rebuild. Proxy shapes must already have the right silhouette (no low-poly diamonds for organic things), because AI passes copy what they see.

### Step 5: Review like an animator, then fix the worst 3
1. Render a fast preview (Eevee or viewport render) and make a **contact sheet at 4 fps** of each shot, plus a **frame-by-frame strip** of each key action.
2. Score every shot against the **Review Checklist** below.
3. Fix only the **3 worst problems**, re-render only those frames, re-check, and repeat until there are no ❌.

### Review checklist (must all pass)
- [ ] **Every motion has numbers:** frames, distance, angle, %.
- [ ] **Anticipation** before every big move; **settle/overshoot** after it.
- [ ] **Nothing starts at the same frame:** related parts offset by 2–4 f (eyes → head → body → loose parts).
- [ ] **Arcs, not straight lines,** for anything organic or thrown.
- [ ] **Easing on everything:** no linear motion except mechanical/UI ticks and constant-speed travel.
- [ ] **Holds:** every readable moment holds ≥ 10 f, every key pose ≥ 15 f. No hold longer than 45 f without a moving hold (1–2% drift).
- [ ] **One idea per shot,** and the subject is the brightest or highest-contrast thing in frame.
- [ ] **Camera moves are motivated:** each move matches an intent (see the camera table), and there's no random drift.
- [ ] **Text is readable:** on screen for ≥ (words × 7) + 15 frames, and never over busy detail.
- [ ] **Cut on the word;** transitions ≤ 12 frames (except time-passage dissolves).
- [ ] **Sound only for physical events** (click on press, whoosh on a fast move, tick on a counter, low hit on the key word). Each sound is ranked with Earshot, its **peak** sits on the event frame (±1 f), it ducks under the voice, and a separate SFX stem is saved (see `references/sound-design.md`).
- [ ] **Bookend:** the last shot rhymes with the first.

### Step 6: Log lessons
After Willem gives notes, add a dated line to `lessons.md` ("2026-12-09: Willem: callouts too small at phone scale → min 42 px label"). Read `lessons.md` before every session. Lessons override defaults.

---

## Style defaults for Willem's channel
- **9:16, 1080×1920, 30 fps.** About 2–3 s per shot; 30–60 s per video.
- **Presenter (Willem)** in the hook, glue and CTA. **Cutaways go to his 3D virtual desk** (Blender) for every CLAIM, PROCESS and NUMBER.
- Near-monochrome scene, one brand accent colour on the hero object of the shot.
- **Graphics (minimal):**
  - Caption at the top, karaoke style.
  - At most one hero number in the lower third, with a tiny uppercase label above and a plain-English translation below.
  - At most one leader-line callout, tracked to the object.
  - A footer honesty line.
- **Transitions** from the approved list only (see `camera-and-transitions.md`).
- **Free tools first:** everything that can be done in Blender is done in Blender. Paid AI video (Higgsfield) only for what Blender can't do well, such as photoreal humans or live-action B-roll, and only after Willem approves the credit cost.
