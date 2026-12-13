# Sound design pass (Openverse → Earshot → Real SFX)

Source: @artem.novitckii reel Dg5INU_g2tY (2026-12-13). All repos were checked on GitHub.

**Core problem:** Claude cannot hear. It picks sounds by file name, so you get "tasteless" sounds: a quack on a can opening, a generic whoosh on everything. The second problem is sync: a sound **12 frames (0.40 s) late** reads as wrong even when it's the right sound.

## The three tools (all free)

| # | Tool | Job | Install |
|---|---|---|---|
| 1 | **Openverse** (WordPress/openverse) | Finds real recordings: 5M+ openly-licensed audio files (whooshes, clicks, foley, music). Claude searches and downloads through the API (`api.openverse.org/v1/audio/?q=...`). | No install. Prefer the CC0 / CC-BY licences, and log attribution for CC-BY. |
| 2 | **Earshot** (Leonxlnx/earshot) | Gives Claude "ears". `earshot rank "<description>"` scores the candidate files against the words. `earshot make "<description>"` renders a sound from 922 coded designs. `earshot build` assembles one from recorded parts and listens to the result. It also describes any file in words and numbers (duration, peak time, LUFS). Runs on the CPU. CLI + MCP + Claude plugin. | `npx skills add Leonxlnx/earshot` and `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"` (**not** `pip install earshot`: that name on PyPI is a different project) |
| 3 | **Real SFX** (Clipwing/skills → `skills/real-sfx`) | Places sounds. It reads a cue list, or finds the moments from the frames. Each sound lands on the exact frame, and SFX duck under the voice. Music and voice are kept. Outputs a new MP4, a **separate SFX WAV**, a cue report and a critique scoreboard. It never synthesizes; with no fitting sound it leaves silence and reports it. | `git clone https://github.com/Clipwing/skills`, then copy `skills/real-sfx` into `~/.claude/skills/` |

## How it plugs into our pipeline (Step 5b, after the Blender render)

1. **The cue list comes from the shot spec, not guesswork.** Every `sfx:` line in the shot spec already has a frame. Export the cues from the Blender timeline markers and the contact frames, so a phone press makes its click on the contact frame, not on the frame the hand starts moving:
   ```python
   import bpy, json
   s = bpy.context.scene; fps = s.render.fps / s.render.fps_base
   cues = [{"t": round(m.frame / fps, 3), "frame": m.frame, "what": m.name}
           for m in sorted(s.timeline_markers, key=lambda m: m.frame) if m.name.startswith("sfx:")]
   json.dump(cues, open(bpy.path.abspath("//cues.json"), "w"), indent=1)
   ```
   Name the markers like `sfx:click soft phone tap` and `sfx:whoosh airy short`, so the words after `sfx:` double as the Earshot query.
2. **Gather 3–6 candidates per cue** from Openverse, or from the Real SFX library.
3. **Rank them with Earshot** using the marker's words. Keep the top match. If nothing scores well, run `earshot make`. Never pick by file name alone.
4. **Mix with Real SFX** (`from_cues.py` → `mix.py --plan` → `mix.py` → `critique.py` / `levels.py`). Voice stays on top; SFX duck about 6 dB under speech.
5. **Report honestly.** Claude says what it checked by measurement (peak time, LUFS, offset from the cue frame) and lists the moments Willem should listen to. It never claims to have "listened".

## Rules (these override older vaguer lines)
- A sound only on a **physical event**: contact, a fast move, a reveal, a counter tick. Nothing on plain hard cuts.
- **The sound's peak** (not its file start) lands on the event frame. Earshot reports `peak at X s`, so shift the start earlier by that amount.
- Up to **±1 frame** off is fine. More than 2 frames off is a bug, and 12 frames is a visible failure.
- One sound per event. Never stack a synthesized layer under a real one ("doubling").
- Keep a separate SFX stem (WAV) for every episode, so the levels can be fixed without a re-render.
- Final loudness about −14 LUFS integrated (matches the Cocobot reference: −14.3).

## Layout worth stealing for Here's How tool explainers
A big tool name at the top left, with the repo in small blue text under it. A "01 / 02 / 03" counter at the top right. A single dark card with a waveform or a terminal line as the hero. The presenter stays in the bottom half, behind a pixel-dissolve border. Word-by-word captions sit between the two halves. A counter that rolls up (3,058,317 → 5,257,601) carries a "big number" beat.
