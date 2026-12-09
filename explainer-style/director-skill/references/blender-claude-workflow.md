# Claude + Blender: Setup, Building Rules, and the Previz → AI Video Route

*Sources:*
- Code And Create, ["Blender + Claude + Higgsfield: Next Level AI Workflow"](https://www.youtube.com/watch?v=f6Tp1jQq-EE) (14 min, Sep 2026, sponsored by Higgsfield)
- Lucas AI, ["I Built Cinematic AI Videos in Blender Without Knowing Blender"](https://www.youtube.com/watch?v=vMgV_Us8CnY) (7 min, Sep 2026, sponsored by Higgsfield)
- Curious Refuge, ["How to Control AI Video Camera Movements With Blender and Claude"](https://curiousrefuge.com/blog/how-to-control-ai-videos-with-blender-and-claude) (Oct 2026)

All three were read from their full transcripts or text on Dec 9, 2026.

---

## 1. The core idea (all three sources agree)
**Design the shot in 3D first, then render it.** Generating straight from text is "gambling on every generation": the framing, camera and positions come out wrong and you burn credits. Instead:
- **Claude builds the scene in Blender** from a plain-language prompt: environment, characters/objects, motion, camera rig and timing.
- You **refine it by talking to Claude** ("keep the path and timing, improve the environment"), with no credits spent.
- Then either:
  - **Route A, pure Blender (free):** render the final in Blender (Eevee). This is **our default** for "Here's How" desk shots.
  - **Route B, previz → AI finish (paid):** render a quick playblast as a **motion reference**, then give it plus a **look reference image** to Seedance 2.5 (on Higgsfield), which keeps the motion and makes it photoreal.

Each part has one job: **Claude builds and iterates, Blender controls motion and composition, and Seedance only does the final look.**

## 2. When to use which route (for Willem's videos)
| Shot type | Route | Why |
|---|---|---|
| Virtual desk, phone, monitor, UI on screens, props, callouts, counters | **A: Blender final** | Fully controllable, exact, consistent across episodes, free |
| Stylised 3D character (Willem's avatar) acting at the desk | **A** | Consistency matters more than realism |
| Photoreal B-roll (a real-looking city, car, product hero shot, a "cinematic" cold open) | **B: previz → Seedance** | Blender locks camera and timing; Seedance supplies realism |
| Photoreal human doing an action | **B** (or film it for real) | Blender humans look game-like |
| Product UGC ads | Higgsfield Marketing Studio (template) | Not a previz job |

**Rule:** Route B is used only when Willem approves the shot and its credit cost. Default to Route A.

## 3. Setup options (pick one MCP bridge)
1. **Official Blender MCP (free; best for Route A).** In Blender: Edit → Preferences → find the official Blender MCP add-on on the Blender Labs site, drag the install link into Blender, allow online access, approve the Blender Labs repository and enable it. Then in Claude Desktop: Settings → Connectors → search "Blender" → install and enable. *(Curious Refuge)*
2. **Higgsfield Blender plugin + bridge (free plugin; needed for Route B in one place).**
   - On higgsfield.ai: Plugins → Blender → **Download** the zip; scroll to the MCP section and **copy the bridge URL**.
   - In Claude: Customize → Connectors → Add → **Add custom connector** → paste the URL, name it (e.g. "Higgsfield + Blender") → Continue → Add → Connect → approve.
   - In Blender: drag the zip into the window → OK → **N-panel → Higgsfield tab → Sign in / Continue in browser** → check the device code → Allow.
   - The panel then offers **Scene builder, 3D model, Character animation, Image, Video (Seedance from the viewport), Camera** (including a *phone camera mode*: aim and move the Blender camera with your phone), and Assets.
   - Works from **Claude Desktop or Claude Code**. Code And Create used Claude Code, with a working folder selected, on the strongest model with high effort.
3. **Community `ahujasid/blender-mcp`** (free), with a viewport-screenshot "look" tool. Already described in `DIRECTOR-PLAN.md`.

Use only **one** bridge per session so Claude isn't confused about which tools to call.

## 4. ⚠️ Credit safety (read this)
- The videos say the **Blender stage costs no Higgsfield credits**, and credits are spent only at the final Seedance generation.
- **But a viewer with an Ultra plan reported credits "dropping like crazy"** after asking the plugin to build a model from photos. The Blender panel didn't show the spend until the job finished. The plugin's **AI generators** (3D model, character animation, image, video, and possibly Scene builder's AI parts) **use credits**. Plain Blender geometry built by Claude in code doesn't.

**Rules for Claude:**
1. Build with **Blender primitives and bpy code** (the recipes in `blender-recipes.md`) or Sculta, **never** the Higgsfield generator tools, unless Willem explicitly approves that call.
2. **Check the Higgsfield credit balance before and after** any Higgsfield tool call, and report the difference.
3. Always state the expected cost before a generation, and **draft at 480p first** (Curious Refuge) before a 1080p final.

## 5. How to prompt Claude to build a scene (template)
Adapted from the Curious Refuge starter-kit template and both videos. Fill in every field, and follow the Director skill (frames, numbers).

```
Connect to Blender through <bridge name>. Build a <N>-second previs at <fps> fps (<frames> frames), <resolution>, aspect <9:16 | 16:9>.

SCENE: <environment, with real-world scale and key props, all named: Desk, Monitor_L, Phone, ...>
CHARACTERS/OBJECTS: <who/what, their roles, start positions, what each does and when (frame numbers)>
SHOTS (in order, with frames):
  S1 F0–F59: <framing, lens mm, camera move with direction and easing, subject>
  S2 F60–F119: ...
MOTION RULES: anticipation → action → settle; eyes lead the head by 3–4 f; arcs for organic motion; nothing starts on the same frame; holds ≥ 10 f.
CAMERA RULES: one motivated move per shot; no random drift; follow the 180° rule between characters.
REFERENCES (for the later AI pass, if Route B): Image 1 = environment, Image 2 = <character sheet>, ...
OUTPUT: render settings ready; name every object; when finished, list objects, cameras, shot frame ranges, and anything you could not do.
Do NOT use any Higgsfield generation tools (they cost credits). Build with primitives/bpy only.
```

**Refinement prompts** change one thing at a time and protect the rest:
```
Preserve the existing <car path / track layout / overall timing / camera progression>. Do not rebuild.
Only improve: <environment detail: natural terrain, vegetation variation, cleaner barriers> and <motion: wheel spin, vehicle dynamics, the rear-pursuit section, the final close-up>.
```

**First-pass problems seen in the wild** (fix them in a refinement pass): unnatural wrist/hand motion, characters twisting awkwardly, **characters sliding instead of walking**, interactions in the wrong place (a bottle knocked over at the wrong spot), and **no camera movement even when asked**. Check for these every time.

## 6. Reviewing the build
- Ask Claude for a **viewport screenshot** (look tool) after each pass, and for frame strips of key moments (see `blender-recipes.md` §14).
- Play it in camera view. Check that the camera starts and ends where the spec says, the timing matches the frame plan, and there's no sliding or clipping.
- Fix the 3 worst problems, then re-check.

## 7. Rendering
- **Route A final:** Eevee at 1080×1920 at 30 fps (or Cycles with the fast settings in recipe §16 for hero shots).
- **Route B motion reference:** a **playblast** (View → Viewport Render Animation, "render playblast"). It's quick and needs no production render. Output: **MPEG-4 / H.264, high quality**, 1080p, the same fps as the plan. If you change fps, change the end frame too (20 s = 600 f at 30 fps = 480 f at 24 fps).

## 8. Route B: the Seedance 2.5 prompt (separate motion from look)
Give **each reference one job**, and say it explicitly:
- **Blender playblast** = locked **motion blueprint**: camera movement, framing, timing, object/vehicle trajectory, choreography.
- **Image reference(s)** = the **look**: appearance of the subject, environment, materials, lighting, photoreal style. Character turnaround sheets go on a neutral grey background with no small text.
- **Prompt:** write out the shot-by-shot timing even though the cuts are in the video (it helps Seedance follow), and add constraints such as **"no extra cuts, no new camera moves, no scene changes"**.
- If Seedance copies the previz's stiff, game-like body motion, add:
  > "Use the reference video as a guide for camera positions and movements. Treat the 3D figures as placeholders rather than copying their exact poses or body mechanics." *(Curious Refuge)*

Ask Claude to **write the Seedance prompt** from the shot specs plus the reference roles. Both videos did this, and the result was a detailed, timed prompt.

**Settings seen:** Seedance 2.5, 10–20 s, 16:9 (use 9:16 for Reels), audio optional, **480p draft first**, then 1080p and a high bitrate for the final.

## 9. Where this slots into the Director workflow
In SKILL.md Step 3 (shot specs), every shot gets a `route: A | B` line. For Route B shots, the spec also lists `look_refs:` (images and their roles) and a `seedance_prompt:` that Claude writes after the previz is approved. Route B is never run without Willem's go-ahead and a stated credit cost.

---

## 10. Improvements from Thomas Lundström, "Claude + Blender Is The Best Way To Make AI Commercials"
*[YouTube, Nov 20, 2026](https://www.youtube.com/watch?v=jc0Qh09Qrlo), 283K views. Sponsored by Artlist. A 47 s headphone ad made from **one Blender blockout plus 3 Seedance generations, for about $32**. His free "blockout skill", "image prompt helper" and "shortlist director" skills sit behind a Skool sign-up and weren't read; the lessons below come from the video transcript.*

### 10.1 Concept before Blender (his biggest lesson)
- **15–30 min of your own brainstorm first** (speak it with dictation), then **build it out with Claude piece by piece**, like talking to a creative director. Don't hand the whole creative job to Claude. Concept to a 31-shot list took him 45–60 min.
- **Mistake #1:** his first blockout was "kind of terrible" because the concept was messy and he **didn't specify style, camera movement or lenses**. Hence his skill **asks about camera motion, lenses and style first**. → Our rule: the **Intake questions** in SKILL.md Step 0.
- You are the **director**; Claude is the **film crew** placing cameras, characters and locations.

### 10.2 Reviewing the blockout: don't render, scrub
- **Claude doesn't render the sequence every time.** It **opens the .blend at the right frame range with the right cameras bound**, and Willem presses **Space** to play it in Blender. Faster, and no wasted renders.
- **Give feedback by exact frame numbers** read off the Blender timeline: "between frames 685 and 697, slow the push-in and keep the phone centred." Claude must accept and use frame-range notes.
- **Review shot by shot from the start.** He cut beats that felt too fast and changed camera angles "so it's easier for the viewer to follow". Example: the opening close-up became a **wide establishing shot that moves quickly down to the computer**, because "we need an establishing shot of where we are."
- **Keep the sequence alive:** you can always go back and change one detail while everything else stays the same. So **never rebuild; always edit in place** (say what to preserve).

### 10.3 Blockout fidelity: the AI copies what it sees
- In section 2, **the flowers came out as weird diamond shapes in the AI video, exactly as they looked in the blockout.** The fix was in Blender, not in the prompt.
- Rule: **proxy shapes must already have the right silhouette.** Use enough segments for round things (spheres and cylinders ≥ 24–32 segments, Subdivision Surface on organic forms), rough but correct proportions, and no low-poly "crystal" stand-ins for flowers, leaves, faces or food.

### 10.4 Location references that match the blockout
- Have **Claude render grayscale clay stills from the Blender shot cameras** (recipe 17 in `blender-recipes.md`), then turn them photoreal with an image model (he used Seedream 5.5). The look reference then matches the blockout's layout and angle exactly.
- In prompts for interiors, say the space should **"feel lived in"**, and name a real camera plus "professional commercial style". Otherwise rooms look stale.
- Make **state variants** when the story needs them (a clean room and a destroyed room, outside, a neighbour's room). Characters: a full character sheet for the lead, simple sheets for side characters.
- **Give every asset a clear name** and reuse the exact names in the video prompt so the tags auto-match.

### 10.5 Splitting long sequences for generation
- Generators cap duration, so split the blockout into sections, and **each section must be a whole number of seconds that the generator offers** (13 s, not 13.5 s). Claude places the split on a cut and sets each section's frame range to `seconds × fps` exactly (recipe 18).
- Set the generation duration to exactly the section length.

### 10.6 The video prompt
- Use a **shot-list director** style prompt: overall style, character and location details, **each shot exactly as it plays in the Blender sequence**, plus a dedicated section telling the model **how to use the Blender video** (motion blueprint only; see §8).
- **Always draft first** (Seedance 2.5 draft mode), then 1080p.

### 10.7 Error triage after the draft (fix at the right layer)
| Symptom in the draft | Layer to fix | Example from the video |
|---|---|---|
| Extra or missing objects | **Prompt** | two computer mice instead of one → state "one mouse" |
| Background is grey or blank | **Asset**: the location ref is missing for that shot | the drummer upstairs inherited the grey character-sheet background → make a location ref |
| Scene feels empty or static | **Asset** | leaves not blowing → edit the location image to have more leaves |
| Wrong shapes or odd forms | **Blender blockout** | diamond-shaped flowers → remodel the proxies |
| Angle drift, stray elements | Regenerate, or **cut it in the edit** | leaves blowing inside the window → cut that part |

### 10.8 Finishing
- **Motion graphics last, made by Claude with [HyperFrames](https://github.com/heygen-com/hyperframes)** (free, HeyGen's HTML-to-video tool) once the edit is locked: e.g. an "Apple Liquid Glass" notification and a smooth end-text animation. Keep motion graphics **out** of the AI generation so they stay crisp and editable. *(For our desk shots, callouts and numbers are also done in the edit layer; see recipe 12.)*
- **Audio:** mute the generator's default music (Seedance tends to add the same piano). Use **Ultimate Vocal Remover** (free) to split stems and keep only the useful SFX or vocal reactions. Add stock music and SFX.
- **A little film grain** on the final to soften the look.
- **Client or Willem approval gate before spending credits:** show the blockout plus the assets first and get feedback, then generate.

### 10.9 Cost reference
4 draft generations plus 3 full 1080p generations in Seedance 2.5 came to **about $32** (on Artlist; images were included in the yearly plan).
