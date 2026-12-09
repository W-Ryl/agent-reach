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
