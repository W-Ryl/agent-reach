# Camera Moves and Transitions: What Each Does and When to Use It

**A camera move must have a reason.** Before writing a move, finish this sentence: *"The camera moves because the viewer needs to ___."* If you can't, lock the camera. (@raycfu: "no random camera movements".)

## Framing sizes (vertical 9:16)
| Name | What fills the frame | Use for |
|---|---|---|
| **WS** (wide) | the whole desk and room | establishing, hero bookends, "here's my setup" |
| **MS** (medium) | desk area and Willem from the waist up | presenter talking with an object, PROCESS steps |
| **MCU** (medium close-up) | chest and head, or monitor plus phone | presenter glue, a 2-object relationship |
| **CU** (close-up) | one object (the phone) | CLAIM about one object |
| **ECU / macro** | a detail (the phone's notification, a key, a cable port) | the exact detail the sentence names, NUMBER close-ups |

**Lens (Blender focal length):**
- **24–28 mm**: wides; it exaggerates depth.
- **35–50 mm**: natural presenter and desk shots.
- **85–135 mm**: close-ups and macro; it flattens and isolates.

Pair long lenses with **shallow DOF** (f/1.4–2.8) so only the subject is sharp.

## Camera moves
| Move | How (Blender) | Use when the viewer needs to… | Don't use when |
|---|---|---|---|
| **Locked / static** | no keys | **read** text/UI, compare two states, see a precise action | it lasts more than 3 s with nothing moving |
| **Slow push-in** | dolly forward 5–15% of the subject distance over the whole shot, ease-in-out | feel **importance**, a growing realisation, focus on the claim | the shot is a reveal (that's a pull-back) |
| **Fast push / snap zoom** | dolly or focal change of 30–60% in 4–8 f, ease-out, optional 2 f overshoot | get hit by a **punchline**, surprise, "THIS one" | more than once every ~10 s (it loses its punch) |
| **Pull-back reveal** | dolly back 2–5× the distance over 20–40 f, ease-in-out | see the **context or scale** of a detail ("that tiny gap is inside this gearbox") | the context doesn't add information |
| **Dolly along / track** | camera on a Follow Path curve parallel to the object, 30–60 f | follow a **process or path** (cable → charger → phone; arm → tip) | the path is boring or empty |
| **Orbit / arc** | camera parented to an empty at the subject; rotate the empty 15–45° over the shot | see an object's **3D form**; premium hero product shots | text must be read during the move |
| **Crane / pedestal up** | camera rises and tilts down, 30–60 f | a **summary**, ending, "the whole system" | mid-explanation |
| **Rack focus** | animate DOF focus from object A to B over 8–12 f; camera locked | shift attention between **two things in the same frame** (phone → monitor) | the objects are at the same depth |
| **Whip pan** | rotate 40–90° in 4–6 f with heavy motion blur; cut in the blur | **change topic** with energy | calm, explanatory moments |
| **Micro shake** | 2–4 f, 0.5–1° noise | **impact** (something lands, a big number slams in) | anything else, ever |
| **Moving hold drift** | 1–2% slow drift or rotation over the shot | keep long static shots from feeling dead | it competes with on-screen action |

**Rules:**
- **One move per shot.** Push *or* orbit, not both. The exception is a slow drift under a fast snap.
- Moves start **2–4 f after the cut** and end **before** the next cut, or carry straight through into a camera-move transition.
- Ease **every** move (`EASE_IN_OUT`, or `EASE_OUT` for arrivals). A linear camera move only for constant travel.
- The **subject stays on thirds or centre** and is the brightest or highest-contrast thing.
- Vertical video: keep the subject in the **middle 60%**. The top 15% holds captions; the bottom 25% holds the hero number and UI.

## Transitions (approved list)
| Transition | Length | How | Use when |
|---|---|---|---|
| **Hard cut on the word** | 0 f | cut on the first syllable (or 2 f before) | **default**: most cuts |
| **Flash / light-leak cut** | 6–8 f | outgoing shot blooms to white over 2 f → 1–2 f white → new shot fades in from white over 3–4 f | **new section**, a **reveal or payoff**, "and here's the answer" |
| **Match cut** (shape or motion) | 0 f | the last frame's dominant shape or motion matches the next (round hub → round drum; hand moves right → next object moves right) | moving between **related objects**; feels clever and smooth |
| **Zoom-through** | 6–10 f | snap zoom into an object (phone screen, a hole, a dial) until it fills the frame → cut to what's "inside" | going **inside** something: the phone screen becomes the app UI full-screen |
| **Camera-move transition** | 15–40 f | no cut; the camera physically travels to the next subject (pull-back, track along) | the next subject is **in the same space** (desk → monitor) |
| **Whip-pan cut** | 4–6 f each side | outgoing whips out with blur, the cut is hidden in the blur, incoming whips in | **topic change** with energy |
| **Screen-in** | 8–12 f | camera pushes into the phone or monitor; the screen recording scales up to full frame | showing **real UI** from a device in the 3D desk |
| **Cross-dissolve** | 15–30 f | — | **only** for time passing. Otherwise never. |

**Rules:**
- Transitions ≤ 12 f except camera-move transitions and time-passage dissolves.
- Max **2 flash cuts** per minute. Max **1 whip** per 20 s. Variety comes from match cuts and camera-move transitions.
- Sound always marks a transition: a whoosh on whips, zooms and flashes, a low hit on a reveal flash, nothing on plain hard cuts (the voice carries it).

## Mapping cheat sheet (intent → shot → move → transition in)
| Intent | Framing | Move | Transition in |
|---|---|---|---|
| HOOK | MCU presenter or WS hero | slow push-in | cold open |
| PROBLEM | ECU of the failing thing | slow push-in | flash or hard cut |
| CLAIM (object) | CU of the object | drift or slow push; snap on the key word | hard cut on the word, or match cut |
| NUMBER | CU or ECU; hero number lower third | locked or tiny drift (text must be read) | hard cut |
| PROCESS step | MS of the desk, action in frame | locked or slow dolly along | camera-move transition from the previous step |
| COMPARE | identical framing A and B | locked | hard cut (A → B), or a wipe split |
| GOING INTO A DEVICE | CU → full-screen UI | push → zoom-through | zoom-through / screen-in |
| REVEAL / PAYOFF | WS or CU | pull-back reveal or counter landing | flash cut |
| GLUE (presenter) | MCU | locked or 1% drift | hard cut |
| CTA | the same framing as the HOOK | slow push | hard cut |
