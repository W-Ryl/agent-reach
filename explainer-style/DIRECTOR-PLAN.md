# Plan: Teach the Video Chat to Direct (Not Describe) Every Shot

*Written Dec 8, 2026, for the Claude chat that makes Willem's "Here's How" explainer videos.*

**Goal:** Claude writes **frame-exact directions** for every scene (motion, stretch, timing, camera, transitions, sound) and builds them **in Blender (free)**, so the shots look alive without burning Higgsfield credits.

**Trigger reel:** @thinxai.channel, ["Your Claude animations feel dead"](https://www.instagram.com/reel/DgtAyLsg4Vs/). The same egg and the same model: one **prompted** ("Make a baby dragon hatch from an egg"), one **directed** with 6 numbered lines:
1. **Wobble** 3 times, each one bigger and closer together.
2. **Crack:** one crack races up in 4 frames; light leaks out.
3. **Hold:** freeze, 15 frames of nothing before the pop. "That pause is the tension."
4. **Pop** in 3 frames: stretch up 30%; the shell flies on arcs.
5. **Look:** eyes move first, the head follows 3 frames later.
6. **Payoff:** the cap lands right on its head.

"Same Claude. Same egg. Just directed. **Don't describe it. Direct it.**"

---

## What's been built (give these to the video chat)
All files are in the repo folder `explainer-style/`:

| File | What it is |
|---|---|
| `director-skill/SKILL.md` | **The Director skill.** The core rule, a 6-step workflow (beats → frames → shot spec → Blender in 3 passes → animator review → lessons), the intent → shot table, the review checklist, and channel style defaults. |
| `director-skill/references/timing.md` | Frame counts at 30 fps for every common action (blink, eye dart, head turn, press, tap, pop-in, slide, wobble, crack, burst, landing, counter roll, flash). Hold and overlap rules, physics formulas (fall time, bounce), squash-stretch volume math, and an easing cheat sheet mapped to Blender interpolation names. |
| `director-skill/references/camera-and-transitions.md` | Framing sizes, lenses, DOF. **Every camera move with "use when / don't use when"** (locked, slow push, snap zoom, pull-back reveal, dolly, orbit, crane, rack focus, whip, micro-shake, moving hold). **The approved transition list** with lengths and when to use each. An intent → framing → move → transition mapping table. |
| `director-skill/references/shot-spec.md` | **The exact YAML shot-spec format**, plus 2 worked examples: the egg hatch made frame-exact (F0–F125), and a 3-shot Willem desk sequence (monitor calendar → phone brief → gym moved because of rain). |
| `director-skill/references/blender-recipes.md` | **bpy code** for every direction: keyframes with easing/overshoot, anticipation → settle, squash/stretch, wobble, parabolic arcs with a bounce, eyes-lead-head overlap, phone press with the screen reacting 1 f after contact, real screen recordings on virtual screens, a camera rig (push, snap zoom, orbit, dolly, rack focus, per-shot camera markers), moving holds, pop-in/out, glow ramps, 3D-tracked callout export for the edit, Eevee preview/final settings, ffmpeg review sheets, and flash transitions. All code blocks are syntax-checked. |
| `director-skill/references/blender-claude-workflow.md` | Added Dec 9 from two YouTube tutorials (Code And Create, Lucas AI) and Curious Refuge: 3 MCP setup options (official Blender MCP, Higgsfield bridge, ahujasid), a scene-build prompt template and refinement prompts, common first-pass failures, ⚠️ credit safety, playblast settings, and **Route A (Blender final) vs Route B (Blender previz → Seedance 2.5)** with the motion-vs-look prompt rules. |
| `director-skill/references/sound-design.md` | Added Dec 13 (@artem.novitckii reel): the sound pass. Blender `sfx:` markers become the cue list, Openverse supplies candidates, **Earshot** ranks or generates them, and **Real SFX** places them frame-exact with voice ducking and a separate SFX stem. |
| `director-skill/lessons.md` | An empty log where Willem's notes become permanent rules. |
| `HANDOFF-video-chat.md` | The earlier digest (Cocobot style, @raycfu workflow, Higgsfield, Virality Predictor). |

---

## Phase 1: Install (about 30 min, Willem)
1. **Blender MCP** (free): install the Blender add-on from `ahujasid/blender-mcp` (GitHub). In Blender: N-panel → BlenderMCP → "Connect to Claude". Add the MCP server to Claude Desktop or Claude Code (`uvx blender-mcp`). Check that Claude can run `get_scene_info` and `get_viewport_screenshot` (this is the "look tool").
2. **Load the skill into the video chat:**
   - **Claude Code:** copy `director-skill/` to `.claude/skills/director/` in the video project's repo, or to `~/.claude/skills/director/`.
   - **Claude.ai Project:** upload `SKILL.md` and the 4 reference files as Project knowledge. Add to the project instructions: *"For any shot, follow the Director skill. Never animate from a description; always write a shot spec first."*
3. **Scene prep** (Willem's Blender desk): name every object (`Desk`, `Monitor_L`, `Monitor_R`, `Phone`, `Phone_Screen`, `Keyboard`, `Mouse`, `Hand_R`, `Char_Willem`). Real-world scale. Screens as separate meshes with UVs filling 0–1. Save as `desk_master.blend`.

## Phase 2: Calibration drills (teach by doing; about 1–2 h in the video chat)
Run these **in order**. Each one has a pass condition. Claude writes the spec, builds it, renders a preview, makes the contact sheet and self-reviews before Willem looks.

| # | Drill | What it teaches | Pass when |
|---|---|---|---|
| D1 | **Bouncing ball** (a sphere drops 1 m, 3 bounces) | physics timing, squash/stretch, easing, decay | the first fall is about 14 f; each bounce is about 55% of the last; squash on contact only; it reads as "rubber" not "floating" |
| D2 | **Egg hatch** (copy the reel exactly: the 6 lines) | sequencing, hold-for-tension, pop with stretch, arcs, overlap, payoff | side-by-side with a "prompted" version, the directed one is obviously alive; the frame strip shows the 15 f hold and the 3 f pop |
| D3 | **Phone press on Willem's desk** | anticipation → contact → screen reacts 1 f later → release | the strip shows a hover, a fast strike, the contact frame, the screen changing on the very next frame, and a soft release |
| D4 | **Camera grammar reel** (one 4 s shot each: slow push on the monitor, snap zoom on a notification, pull-back from a key to the full desk, rack focus monitor → phone, zoom-through into the phone screen) | when each move is used, easing, DOF | every move is eased, starts 2–4 f after the cut, and each shot's reason can be stated in one sentence |
| D5 | **Transition set** (hard cut on a word, flash reveal, match cut round → round, zoom-through, camera-move transition) | the approved transitions and their lengths | all ≤ 12 f except the camera-move one; sound marks each one |
| D6 | **A full 3-shot beat** (worked example 2 in `shot-spec.md`, with Willem's real calendar and phone recordings) | the whole pipeline end to end | it passes the review checklist with no ❌ |

After each drill, Willem writes 1–3 notes; Claude turns them into lines in `lessons.md`.

## Phase 3: Reference library (ongoing)
Every reel Willem sends for style gets a **REFERENCE.md** with the same breakdown as Cocobot: cuts with frame numbers, camera move per shot, transitions, graphics, sound cues, and "steal this / skip this".
- Done so far: **Cocobot** (`cocobot-breakdown.md`), **@raycfu** (`raycfu-2.5d-claude-blender.md`), and **@thinxai egg** (this plan and `shot-spec.md`, example 1).
- The video chat reads the relevant reference before writing specs ("make this feel like Cocobot shot 7").

## Phase 4: Episode pipeline (every video), with gates
1. **Script and voice:** Willem records, or Claude writes and Willem approves. Get word timestamps (Wispr Flow / Whisper) → `vo_words.json` in frames.
2. **Beat sheet:** tag every sentence with an intent (HOOK, CLAIM, NUMBER, PROCESS, REVEAL…). **Gate: Willem approves the beat sheet** (2 min read).
3. **Shot specs:** a full YAML spec per shot (format in `shot-spec.md`). Claude self-checks against the spec checklist. **Gate: Willem skims the specs** for any shot he cares about.
4. **Build in Blender** in 3 passes (layout → motion → look), with viewport screenshots after each pass.
5. **Preview render** (Eevee, 50%), then a 4 fps contact sheet plus frame strips of key actions.
6. **Animator review:** score every shot against the checklist, fix the 3 worst problems, re-render only those ranges, and repeat until clean.
7. **Edit:** captions on word frames, hero numbers, tracked callouts (from the exported 2D tracks), transitions, SFX on physical events only, music ending on the last frame, −14 LUFS. Tools: Remotion/ffmpeg (automatable) or an NLE.
8. **Hook check:** a Virality Predictor-style look at the first 3 s.
9. **Gate: Willem watches the final.** Notes go into `lessons.md`.

## Phase 5: Keep it improving
- `lessons.md` is read at the start of every session. Lessons beat defaults.
- Every 5 episodes, Claude reviews `lessons.md` and folds repeated lessons into `SKILL.md` / `timing.md` (and tells Willem what changed).
- Keep a "best shots" folder: when a shot comes out great, save its spec and render as a reusable template (`templates/phone_press.yaml`, `templates/monitor_reveal.yaml`…).

## Credit policy (Blender first, Higgsfield last)
- **Blender (free):** everything on the virtual desk, every object animation, camera move and UI-on-screen shot.
- **Higgsfield (paid):** only for what Blender can't do well (photoreal humans or live action, a realistic AI presenter, product UGC ads). Always state the credit cost before generating (e.g. Marketing Studio ≈ 105 credits per 15 s). Never batch-generate to "find" a good shot; direct it first, generate once.
- **Directing also saves Higgsfield credits:** when a paid generation *is* needed, write the prompt with the same frame-exact direction (beats, timing, camera move), not a description.

## How Claude should recognise *where* each move goes (summary rules)
- **Read the sentence's intent first**, then pick from the mapping table in `camera-and-transitions.md`. Never pick a move because it "looks cool".
- **Importance → push-in. Context → pull-back. Inside → zoom-through. Two things → rack focus. Topic change → whip. Answer/reveal → flash plus a hold.**
- **Text or UI on screen → lock the camera.** Readability beats motion.
- **Big moment → silence first** (a 12–18 f hold, music dips), **then the event fast** (3–6 f), **then hold** (15–20 f).
- **Anything organic → arcs, overlap and squash/stretch. Anything mechanical (phone, monitor) → no squash; use overshoot and settle.**
- **Every beat gets a number.** If a direction has no number, it isn't finished.
