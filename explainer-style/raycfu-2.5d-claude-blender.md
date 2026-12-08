# "How to make 2.5D motion graphics with Claude" (@raycfu)

**Reel:** https://www.instagram.com/reel/DgrMqlmB3QG/ (posted Dec 8, 2026; 67 s; @raycfu has about 283K followers)

**Why Willem sent it:** a workflow for choreographing explainer videos with Claude and Blender. He's taking the method and some of the animation tips, not the flat 2D/2.5D paper look: he wants his version more 3D.

## Format of the reel itself
- A talking head in front of his desk (the Cocobot "presenter" idea we want, done with a real person).
- B-roll screenshots of the Claude chat and the Blender viewport pop in on the top half of the screen while he keeps talking underneath. Words get highlighted in red boxes.
- Captions are 1–2 words at a time, in a serif font with yellow keywords. A punch-in on his face marks each new step.
- Structure: hook stat → "3 steps" → step 1, 2, 3 → CTA ("comment TOON for the guide").

## What he says (cleaned transcript)
> Most people don't realize a 65-second cartoon about a bronze jar got 27 million views, and almost every part of this format can now be made with Claude and Blender. Here's how to make your own 2.5D motion graphics in three steps.
>
> **1.** Pull one frame from every half second of a viral short using ffmpeg, and have Claude break down the format: a new shot every 2 seconds, captions every 1–2 words, and no random camera movements. The secret: it times every beat in **frame numbers, not seconds**. A ball falling about 30 cm takes 7–8 frames.
>
> **2.** Build the world in Blender. Connect Claude to Blender using the **Blender MCP**, which has a **look tool** so Claude can actually see its viewport instead of guessing. It builds each set in **3 passes**. The characters are **flat 2D cutouts with a shader that ignores the set's lights**, plus a soft shadow under their feet so they stand on the floor. Then give every shot an **acting note**: the eyes move **4 frames before anything else**, and the character holds a look for **10 frames** so it reads.
>
> **3.** Make Claude review its own work. Record the voice yourself; **Wispr Flow** times every caption to the exact word. Then an open-source tool called **Earshot** lets Claude *listen* to the mix: voice on top, a sound only when something physical happens, and the music ending on the final frame. Claude puts **one frame per second on a single sheet** and reviews it like an animator. It **fixes only the 3 worst problems** and re-renders just those 3 seconds.

## What the screen shows (his examples)
1. **Format breakdown in Claude:** `ffmpeg -i viral_short.mp4 -t 6 -vf fps=2 frames/f_%02d.png`, giving 12 frames (one every 0.5 s). Claude labels them as Shot 1 / 2 / 3, about 2.0 s each. Three rules cards: ① new shot every ~2 s, ② captions 1–2 words popped on exactly when spoken, ③ **no random camera drift** (camera "locked ✓").
2. **"The secret: time every beat in frame numbers, not seconds."** A 30 fps frame strip F0–F8. The ball drops 30 cm: t = √(2h/g) = 0.247 s × 30 ≈ 7.4 frames, so the impact lands between F7 and F8 and the caption pops on F9. Tags: "F0 release · F7–8 impact · F9 caption pop". He says not to write "drop the ball in about a quarter second".
3. **Blender MCP passes:**
   - *Pass 1:* layout. The look tool catches "sofa is poking through the back wall by 20 cm, nudge it forward".
   - *Pass 2:* colour and light. `mat.diffuse_color = PALETTE[name]`, an area light "Window_Sun", a point light "Lamp_Point" at energy 800.
   - *Pass 3:* characters. The outliner shows Plant, Window, Rug, Window_Sun, Lamp_Point, Char_Mia, Shadow_Mia, Char_Leo, Shadow_Leo.
4. **Acting notes timeline:** "Shot 3 · Both look up as it drops: eyes F0 → head F4 → look lands F8 → hold F8–F17 (10f)". A colour-coded frame bar shows eyes leading by 4 frames, head turns, and a 10-frame hold.
5. **Voice panel (Wispr Flow):** waveform with word timestamps mapped to frames, e.g. "Wait 0.20 s → F6, watch 0.70 s → F21, ball 1.30 s → F39, drop 1.64 s → F49, Seven 2.60 s → F78, frames 3.00 s → F90".
6. **Self-review fix:** `shot2.eyes.move_key(4 -> 0); shot3.hold = 10`, then "Re-checked: all three shots pass. Eyes lead by 4 frames, every look holds for 10."
7. **Guide prompt:**
   ```
   ffmpeg -i reference.mp4 -vf "fps=2,scale=540:-2" frames/ref-%04d.jpg
   Analyze reference.mp4 as a format, not as content to copy. First report its size, frame rate and duration with ffprobe. Open the frames in frames/ and look at them. Save REFERENCE.md with: every cut with timestamp and frame number; what is 2D and what is 3D in each shot; camera move per shot (static / push-in / dolly / pan) and its direction…
   ```
   It's the same thing we just did for Cocobot.

## What to steal for Willem's 3D presenter + virtual-desk videos
1. **Reference-first workflow.** For every style we like, make a `REFERENCE.md` (cuts, frame numbers, 2D vs 3D, camera move per shot). The Cocobot breakdown is our first one. Build a reference library.
2. **Time in frames, not seconds.** Write shot lists like "F0 hand starts → F6 finger contacts phone → F7 screen lights → F9 caption pops". Physical beats use real physics (a drop of h metres takes √(2h/9.81) × fps frames).
3. **Shot every ~2 s; captions 1–2 words, popped on the exact word** (from Wispr Flow or Whisper word timestamps).
4. **Locked cameras, deliberate moves only.** No random drift. When the camera moves, it's motivated (a push-in on the phone, a pull-back reveal), the same as Cocobot.
5. **Blender MCP + the look tool:** Claude builds and checks the virtual desk scene itself in 3 passes (layout → colour/light → characters). Name every object (Char_Willem, Shadow_Willem, Phone, Monitor_L) so prompts can target them.
6. **Acting rules for the avatar:** eyes lead 4 frames before the head and body, and hold any look for 10 frames. Apply the same to his virtual hand reaching for the phone: anticipation, then action, then hold.
7. **Sound rules** (Earshot check): voice always on top, a sound effect only when something physical happens (a click on the phone press, a whoosh on a camera move), and music that ends on the final frame.
8. **Self-review loop:** render a contact sheet at 1 frame per second, have Claude review it like an animator, fix only the 3 worst problems, and re-render only those seconds. That's cheap iteration.
9. **2D cutouts in a 3D world** (shadeless shader plus a soft contact shadow) is a cheap hybrid. Willem prefers full 3D, but the same trick works for UI cards floating in his 3D room (flat screenshots that still cast a shadow).

## Tools named
- Claude
- Blender with the **Blender MCP** (ahujasid/blender-mcp style, with a viewport "look" tool)
- ffmpeg
- **Wispr Flow** for voice dictation and word timing
- **Earshot** (open-source audio "listening" tool for Claude, not verified)
