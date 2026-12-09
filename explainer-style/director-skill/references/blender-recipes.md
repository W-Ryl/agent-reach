# Blender Recipes: bpy Code for Every Direction

Run these through the Blender MCP (`execute_blender_code`). Written for Blender 4.2–5.x; the helpers handle both the old and the new (layered) action APIs. Always check with a viewport screenshot (`get_viewport_screenshot` / look tool) after each pass.

## 0. Setup helpers (run once per session)
```python
import bpy, math
from mathutils import Vector

scene = bpy.context.scene
scene.render.fps = 30
scene.render.resolution_x, scene.render.resolution_y = 1080, 1920

def fcurves_of(id_data):
    """F-curves for an object/data block, working with both the legacy and layered action APIs."""
    ad = id_data.animation_data
    if not ad or not ad.action:
        return []
    try:
        from bpy_extras import anim_utils
        cb = anim_utils.action_get_channelbag_for_slot(ad.action, ad.action_slot)
        if cb:
            return cb.fcurves
    except Exception:
        pass
    return ad.action.fcurves

def kf(obj, attr, frame, value, interp='BEZIER', easing='AUTO', back=None):
    """Set obj.<attr> = value at frame and key it, with interpolation/easing on that key's outgoing segment."""
    setattr(obj, attr, value)
    obj.keyframe_insert(data_path=attr, frame=frame)
    for fc in fcurves_of(obj):
        if fc.data_path == attr:
            for kp in fc.keyframe_points:
                if abs(kp.co.x - frame) < 0.5:
                    kp.interpolation = interp      # 'BEZIER','LINEAR','CONSTANT','SINE','CUBIC','QUART','EXPO','BACK','BOUNCE','ELASTIC'
                    kp.easing = easing             # 'AUTO','EASE_IN','EASE_OUT','EASE_IN_OUT'
                    if back is not None:
                        kp.back = back             # overshoot amount for BACK (1.2–1.7)

def hold(obj, attr, f_from, f_to):
    """Hold the current value from f_from to f_to (a CONSTANT segment)."""
    v = getattr(obj, attr)
    v = v.copy() if hasattr(v, 'copy') else v
    kf(obj, attr, f_from, v, interp='CONSTANT')
    kf(obj, attr, f_to, v)
```
**Interpolation applies to the segment *after* a key.** To make a move ease-out into F20, set the easing on the key *at its start*.

## 1. Anticipation → action → overshoot → settle (e.g. a slide-in)
```python
o = bpy.data.objects['Card']
start, end = Vector((0, 0, 0.30)), Vector((0, 0, 0))
kf(o, 'location', 100, start + Vector((0, 0, 0.01)), 'SINE', 'EASE_IN_OUT')   # anticipation: moves up 1 cm first
kf(o, 'location', 103, start, 'EXPO', 'EASE_OUT')                              # action starts
kf(o, 'location', 110, end - Vector((0, 0, 0.012)), 'SINE', 'EASE_IN_OUT')     # overshoot 4%
kf(o, 'location', 113, end)                                                    # settle
```
Shortcut for overshoot: one segment with `interp='BACK', easing='EASE_OUT', back=1.4`.

## 2. Squash and stretch with constant volume
```python
def squash_stretch(obj, frame, s, interp='SINE', easing='EASE_IN_OUT', axis='Z'):
    k = 1 / math.sqrt(s)
    sc = {'X': (s, k, k), 'Y': (k, s, k), 'Z': (k, k, s)}[axis]
    kf(obj, 'scale', frame, Vector(sc), interp, easing)

d = bpy.data.objects['Dragon']
squash_stretch(d, 47, 1.00)                    # before the pop
squash_stretch(d, 50, 1.30, 'EXPO', 'EASE_OUT')  # pop in 3 frames: stretch up 30%
squash_stretch(d, 52, 0.92)                    # squash on landing
squash_stretch(d, 55, 1.03)
squash_stretch(d, 58, 1.00)
```

## 3. Wobble: 3×, each bigger and closer together
```python
egg = bpy.data.objects['Egg']        # origin at the base so it rocks
f = 0
for amp_deg, period in [(4, 12), (7, 9), (11, 7)]:
    half = period // 2
    kf(egg, 'rotation_euler', f,        Vector((0, math.radians(+amp_deg), 0)), 'SINE', 'EASE_IN_OUT')
    kf(egg, 'rotation_euler', f + half, Vector((0, math.radians(-amp_deg), 0)), 'SINE', 'EASE_IN_OUT')
    f += period
kf(egg, 'rotation_euler', f, Vector((0, 0, 0)))   # back to rest on F28
```

## 4. Arcs (thrown or flying pieces): bake a parabola
```python
def arc(obj, p0, p1, apex_h, f0, f1, spin_deg=360, bounce=0.35):
    p0, p1 = Vector(p0), Vector(p1)
    n = f1 - f0
    for i in range(n + 1):
        t = i / n
        p = p0.lerp(p1, t)
        p.z += 4 * apex_h * t * (1 - t)            # parabola: ease-out up, ease-in down
        kf(obj, 'location', f0 + i, p, 'LINEAR')
        kf(obj, 'rotation_euler', f0 + i, Vector((0, 0, math.radians(spin_deg * t))), 'LINEAR')
    if bounce:                                     # one small bounce after landing
        bf = max(4, int(n * math.sqrt(bounce) * 0.6))
        arc(obj, p1, p1 + (p1 - p0) * 0.15, apex_h * bounce, f1, f1 + bf, spin_deg * 0.2, 0)

arc(bpy.data.objects['Shell_A'], (0, 0, 0.12), (0.25, 0.1, 0), 0.20, 47, 72)
```

## 5. Overlap: eyes lead, head follows 3–4 f later
```python
eyes, head = bpy.data.objects['Eyes_Ctrl'], bpy.data.objects['Head_Ctrl']
kf(eyes, 'location', 58, eyes.location.copy(), 'EXPO', 'EASE_OUT')
kf(eyes, 'location', 60, eyes.location + Vector((-0.004, 0, 0)))        # dart: 2 f
kf(head, 'rotation_euler', 61, head.rotation_euler.copy(), 'SINE', 'EASE_IN_OUT')
kf(head, 'rotation_euler', 70, Vector((0, 0, math.radians(28))), 'SINE', 'EASE_IN_OUT')  # overshoot (25° + 3°)
kf(head, 'rotation_euler', 74, Vector((0, 0, math.radians(25))))                         # settle
```
(For a rigged character, key the pose bones instead: `pb = arm.pose.bones['head']; pb.keyframe_insert('rotation_euler', frame=...)`.)

## 6. Button / phone press with the screen reacting 1–2 f after contact
```python
hand, phone = bpy.data.objects['Hand_R'], bpy.data.objects['Phone']
c = phone.location + Vector((0, 0, 0.012))                      # point just above the screen
kf(hand, 'location', 200, c + Vector((0.06, -0.04, 0.06)), 'SINE', 'EASE_IN_OUT')   # reach start
kf(hand, 'location', 208, c + Vector((0, 0, 0.02)), 'SINE', 'EASE_OUT')             # anticipation: hover/lift
kf(hand, 'location', 212, c + Vector((0, 0, 0.025)), 'QUART', 'EASE_IN')            # strike
kf(hand, 'location', 215, c, 'SINE', 'EASE_OUT')                                    # contact F215
kf(hand, 'location', 217, c + Vector((0, 0, -0.001)))                               # compress 1 mm
kf(hand, 'location', 222, c + Vector((0, 0, 0.03)), 'SINE', 'EASE_IN')              # release

# Screen reacts at F216 (1 f after contact): ramp the emission strength
mat = phone.active_material
em = mat.node_tree.nodes['Principled BSDF'].inputs['Emission Strength']
em.default_value = 0.2; em.keyframe_insert('default_value', frame=216)
em.default_value = 1.5; em.keyframe_insert('default_value', frame=220)
```

## 7. Real screen recordings on virtual screens
```python
def screen_video(obj, path, start_frame=1):
    img = bpy.data.images.load(path)
    img.source = 'MOVIE'
    mat = bpy.data.materials.new(obj.name + '_screen'); mat.use_nodes = True
    nt = mat.node_tree; nt.nodes.clear()
    tex = nt.nodes.new('ShaderNodeTexImage'); tex.image = img
    tex.image_user.frame_duration = img.frame_duration
    tex.image_user.frame_start = start_frame
    tex.image_user.use_auto_refresh = True
    emis = nt.nodes.new('ShaderNodeEmission'); emis.inputs['Strength'].default_value = 1.2
    out = nt.nodes.new('ShaderNodeOutputMaterial')
    nt.links.new(tex.outputs['Color'], emis.inputs['Color'])
    nt.links.new(emis.outputs['Emission'], out.inputs['Surface'])
    obj.data.materials.clear(); obj.data.materials.append(mat)

screen_video(bpy.data.objects['Phone_Screen'], '//recordings/morning_brief.mp4', start_frame=215)
```
(The screen mesh needs UVs that fill 0–1; make it a separate object, e.g. `Phone_Screen`.)

## 8. Camera rig: target, DOF, push / orbit / dolly / rack focus
```python
def make_cam(name, loc, target_obj, lens=85, fstop=2.0):
    cam_data = bpy.data.cameras.new(name)
    cam = bpy.data.objects.new(name, cam_data); scene.collection.objects.link(cam)
    cam.location = loc
    tgt = bpy.data.objects.new(name + '_target', None); scene.collection.objects.link(tgt)
    tgt.location = target_obj.matrix_world.translation
    con = cam.constraints.new('TRACK_TO'); con.target = tgt
    con.track_axis, con.up_axis = 'TRACK_NEGATIVE_Z', 'UP_Y'
    cam_data.lens = lens
    cam_data.dof.use_dof = True; cam_data.dof.focus_object = tgt; cam_data.dof.aperture_fstop = fstop
    return cam, tgt

def push_in(cam, tgt, f0, f1, amount=0.15, interp='SINE', easing='EASE_IN_OUT'):
    """Dolly toward the target by `amount` (fraction of the distance)."""
    p0 = cam.location.copy()
    p1 = p0.lerp(tgt.location, amount)
    kf(cam, 'location', f0, p0, interp, easing)
    kf(cam, 'location', f1, p1)

def snap_zoom(cam, f0, frames=6, lens_to=None, amount=0.5):
    """Fast push via focal length: ease-out, plus a 2-frame micro overshoot."""
    l0 = cam.data.lens; l1 = lens_to or l0 * (1 + amount)
    cam.data.lens = l0;        cam.data.keyframe_insert('lens', frame=f0)
    cam.data.lens = l1 * 1.04; cam.data.keyframe_insert('lens', frame=f0 + frames)
    cam.data.lens = l1;        cam.data.keyframe_insert('lens', frame=f0 + frames + 2)
    for fc in fcurves_of(cam.data):
        for kp in fc.keyframe_points:
            kp.interpolation, kp.easing = 'EXPO', 'EASE_OUT'

def orbit(cam, center, f0, f1, degrees=30):
    """Parent the camera to an empty at the subject and rotate the empty."""
    piv = bpy.data.objects.new(cam.name + '_pivot', None); scene.collection.objects.link(piv)
    piv.location = center
    cam.parent = piv; cam.matrix_parent_inverse = piv.matrix_world.inverted()
    kf(piv, 'rotation_euler', f0, Vector((0, 0, 0)), 'SINE', 'EASE_IN_OUT')
    kf(piv, 'rotation_euler', f1, Vector((0, 0, math.radians(degrees))))

def rack_focus(tgt, obj_a, obj_b, f0, frames=10):
    """Move the DOF focus empty from A to B; keep camera aim with a separate empty if needed."""
    kf(tgt, 'location', f0, obj_a.matrix_world.translation.copy(), 'SINE', 'EASE_IN_OUT')
    kf(tgt, 'location', f0 + frames, obj_b.matrix_world.translation.copy())

def dolly_along(cam, curve_obj, f0, f1):
    con = cam.constraints.new('FOLLOW_PATH'); con.target = curve_obj; con.use_fixed_location = True
    con.offset_factor = 0.0; con.keyframe_insert('offset_factor', frame=f0)
    con.offset_factor = 1.0; con.keyframe_insert('offset_factor', frame=f1)
```
For a rack focus where the camera should keep aiming at A, give TRACK_TO its own empty and use a **second** empty as `dof.focus_object`.

**Camera switching per shot:** add timeline markers and bind cameras:
```python
m = scene.timeline_markers.new('S07', frame=412); m.camera = bpy.data.objects['cam_phone_pushin']
```

## 9. Moving hold (keeps long holds alive)
```python
for fc in fcurves_of(cam):
    if fc.data_path == 'location':
        mod = fc.modifiers.new('NOISE'); mod.scale = 80; mod.strength = 0.004   # ~4 mm slow drift
```

## 10. Pop-in / pop-out
```python
def pop_in(obj, f0):
    kf(obj, 'scale', f0,     Vector((0.0, 0.0, 0.0)), 'BACK', 'EASE_OUT', back=1.6)
    kf(obj, 'scale', f0 + 6, Vector((1.0, 1.0, 1.0)))
def pop_out(obj, f0):
    kf(obj, 'scale', f0,     obj.scale.copy(), 'SINE', 'EASE_OUT')
    kf(obj, 'scale', f0 + 2, obj.scale * 1.1, 'QUART', 'EASE_IN')
    kf(obj, 'scale', f0 + 5, Vector((0.0, 0.0, 0.0)))
```

## 11. Light leak / glow ramp (crack, screen wake)
```python
def emission_ramp(mat, f0, frames, to=8.0, frm=0.0, socket='Emission Strength'):
    s = mat.node_tree.nodes['Principled BSDF'].inputs[socket]
    s.default_value = frm; s.keyframe_insert('default_value', frame=f0)
    s.default_value = to;  s.keyframe_insert('default_value', frame=f0 + frames)
```

## 12. Tracked callouts and graphics: export 2D screen positions for the edit
Do callouts, captions and hero numbers **in the edit layer** (sharper text, easy to change), but track them to 3D points:
```python
import json
from bpy_extras.object_utils import world_to_camera_view
def export_track(obj_name, cam_name, f0, f1, out='//tracks/'):
    obj, cam = bpy.data.objects[obj_name], bpy.data.objects[cam_name]
    pts = {}
    for f in range(f0, f1 + 1):
        scene.frame_set(f)
        co = world_to_camera_view(scene, cam, obj.matrix_world.translation)
        pts[f] = [co.x, 1 - co.y]        # 0–1 from the top-left; multiply by 1080×1920
    path = bpy.path.abspath(out + f'{obj_name}_{f0}_{f1}.json')
    import os; os.makedirs(os.path.dirname(path), exist_ok=True)
    json.dump(pts, open(path, 'w'))
export_track('Phone_Screen', 'cam_phone_pushin', 412, 489)
```

## 13. Render settings: fast previews and finals
```python
def use_eevee():
    for eng in ('BLENDER_EEVEE_NEXT', 'BLENDER_EEVEE'):
        try:
            scene.render.engine = eng; return eng
        except TypeError:
            pass

use_eevee()
scene.render.use_motion_blur = True               # crucial for whips and snaps
scene.render.film_transparent = False
# Preview: half resolution, low samples
scene.render.resolution_percentage = 50
scene.eevee.taa_render_samples = 16
scene.render.image_settings.file_format = 'PNG'
scene.render.filepath = '//renders/preview/'
# bpy.ops.render.render(animation=True)            # or a viewport render: bpy.ops.render.opengl(animation=True)
```
Final: 100% resolution, 64+ samples, the same engine. Use Cycles only for hero shots that need glass/caustics.

## 14. Review sheets (ffmpeg, outside Blender)
```bash
# 4 fps contact sheet with timecodes
ffmpeg -i preview.mp4 -vf "fps=4,scale=270:-1,drawtext=text='%{pts\:hms}':x=4:y=4:fontsize=18:fontcolor=yellow:box=1,tile=8x5" sheet_%02d.jpg
# Frame-by-frame strip of one action (F47–F75)
ffmpeg -i preview.mp4 -vf "select='between(n,47,75)',scale=200:-1,tile=10x3" -frames:v 1 action_strip.jpg
```
Read the sheets and score against the SKILL.md checklist. Fix the 3 worst problems, re-render only those frame ranges (`scene.frame_start/end`), and repeat.

## 15. Flash and whip transitions (in the edit, with ffmpeg)
```bash
# Flash cut between A.mp4 and B.mp4 (white bloom about 7 frames)
ffmpeg -i A.mp4 -i B.mp4 -filter_complex "[0][1]xfade=transition=fadewhite:duration=0.23:offset=<A_len-0.12>" out.mp4
```
For whips: render the motion blur in Blender (camera rotation 40–90° over 4–6 f), then hard-cut inside the blurred frame.

## 16. Fast Cycles renders for hero shots (from the "150× faster render" short)
Eevee stays the default. When a shot needs Cycles (glass, real GI), use these settings:
```python
scene.render.engine = 'CYCLES'
scene.cycles.device = 'GPU'
prefs = bpy.context.preferences.addons['cycles'].preferences
prefs.compute_device_type = 'OPTIX'      # NVIDIA RTX; use 'METAL' on Apple Silicon, 'HIP' on AMD, 'CUDA' for older NVIDIA
prefs.get_devices()
for d in prefs.devices:
    d.use = True
scene.cycles.samples = 256                # 200–300 is enough with a denoiser (the short used 1024)
scene.cycles.use_adaptive_sampling = True
scene.cycles.adaptive_threshold = 0.03    # noise threshold 0.03–0.05 instead of the 0.01 default
scene.cycles.use_denoising = True
scene.cycles.denoiser = 'OPTIX'           # or 'OPENIMAGEDENOISE' (works on any GPU/CPU)
try:
    scene.cycles.denoising_use_gpu = True # Blender 4.1+
except AttributeError:
    pass
scene.cycles.use_fast_gi = True           # fast GI approximation: big speed-up, especially outdoors
scene.render.use_persistent_data = True   # keep the scene cached between frames of an animation (watch VRAM)
```

## 17. Grey "clay" stills from each shot camera (for look references and quick reviews)
```python
def clay_stills(markers=None, out='//refs/clay/', res=(1080, 1920)):
    """Render one grayscale clay still per shot (timeline marker with a bound camera) using Workbench."""
    prev = scene.render.engine
    scene.render.engine = 'BLENDER_WORKBENCH'
    sh = scene.display.shading
    sh.light = 'STUDIO'; sh.color_type = 'SINGLE'; sh.single_color = (0.8, 0.8, 0.8)
    sh.show_shadows = True; sh.show_cavity = True
    scene.render.resolution_x, scene.render.resolution_y = res
    for m in (markers or scene.timeline_markers):
        if not m.camera:
            continue
        scene.frame_set(m.frame + 2)          # a couple of frames after the cut
        scene.camera = m.camera
        scene.render.filepath = bpy.path.abspath(f"{out}{m.name}_{m.camera.name}.png")
        bpy.ops.render.render(write_still=True)
    scene.render.engine = prev
```

## 18. Open the sequence for review (no render) and split it into whole-second sections
```python
def bind_shot(name, frame, cam_name):
    m = scene.timeline_markers.get(name) or scene.timeline_markers.new(name, frame=frame)
    m.frame = frame; m.camera = bpy.data.objects[cam_name]

def review_setup(start, end):
    """Set the range so Willem can press Space and watch the cut; cameras switch at the markers."""
    scene.frame_start, scene.frame_end = start, end
    scene.frame_set(start)
    bpy.ops.wm.save_mainfile()               # Willem opens the .blend (or it's already open via MCP) and presses Space

def split_sections(total_frames, fps, allowed_secs=(5, 8, 10, 13, 15), cut_frames=()):
    """Plan sections whose lengths are whole seconds the generator allows, preferring to end on existing cuts."""
    sections, start = [], 0
    while start < total_frames:
        best = None
        for s in sorted(allowed_secs, reverse=True):
            end = start + s * fps
            if end > total_frames:
                continue
            on_cut = any(abs(end - c) <= 2 for c in cut_frames) or end == total_frames
            if on_cut:
                best = (start, end, s); break
            best = best or (start, end, s)
        if not best:                         # remainder shorter than the shortest option → pad or trim in the edit
            best = (start, total_frames, round((total_frames - start) / fps, 2))
        sections.append(best); start = best[1]
    return sections   # e.g. [(0, 390, 13), (390, 690, 10), ...]; check each ends on a cut, then render each range
```
