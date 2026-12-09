# Scene-Locked: The Milo Animation Formula

A repeatable formula for making a short animated story that holds together from the
first frame to the last. It was written for one story — *Milo the Orange Cat and
the Rain Lantern* — but the locks, the template and the workflow work for any
short in the same style. Follow it in order and you will get the same cat, the
same light and the same sound in every scene, instead of a new cat in every shot.

## 1. The Character Lock — Milo

Milo is an orange tabby cat. His design is fixed once, here, and never changed
again. Every prompt in this document reuses the same description, word for word,
so no generation step can quietly redesign him.

**Fixed description phrase (reuse verbatim in every scene prompt):**

> "Milo, a small orange tabby cat with dark ginger stripes on his back, a cream
> belly, round amber eyes, and a thin red collar with one small brass bell"

Rules that guard the lock:

- The phrase above is copied, not paraphrased. If a single word is changed, the
  lock is broken and the shot must be regenerated.
- Milo is always small next to doors, stalls and lanterns. His height is about
  one third of a shop doorway. If he comes out the size of a dog, reject the frame.
- His stripes run along his back and tail only. No stripes on the belly, no
  stripes on the face.
- The red collar and the brass bell are visible in every shot. If the bell is
  missing, the frame fails the lock, however good it looks otherwise.
- Milo's eyes are amber, round, and open. Half-closed or glowing eyes are a fail.

## 2. The Look Lock

The whole film lives in one lighting idea: cold rain blue against warm lantern
gold. That contrast is what makes the story readable at a glance — blue is the
world Milo walks through, gold is the light he follows.

**Fixed style phrase (reuse verbatim in every scene prompt):**

> "cinematic animated film still, soft volumetric light, gentle rain haze, warm
> lantern glow against cool blue night, rich colour, clean shapes, 16:9"

Rules that guard the lock:

- Aspect ratio is 16:9 in every shot. No vertical or square frames.
- Rain is present in every scene except the final one. It can be heavy, light
  or just wet pavement, but the wet ground and the rain haze never disappear
  before the ending.
- The only warm light source is lantern light. No sunset, no neon, no fire.
- Colour temperature: streets and sky stay blue-grey; lanterns, windows lit by
  lanterns, and Milo's fur where the lantern touches it stay warm gold.
- Framing is cinematic: Milo is never dead centre unless he is walking toward
  the camera. Keep him in the lower third while he walks, and give the lantern
  the upper third whenever it is in frame.

## 3. The Sound Lock

Sound is designed before any picture is generated, and it is locked the same way
as the picture: three layers that never change, mixed at fixed levels.

- **Rain bed:** steady rain on rooftops and pavement, the base layer of the
  whole film. Level: -18 dB. It never stops until the final scene, where it
  drops to -30 dB.
- **Bell:** Milo's brass bell, a soft high ping, once per step when he walks,
  once when he stops and looks. Level: -12 dB, short, never louder than the rain.
- **Lantern hum:** a low warm tone that only exists near a lit lantern. Level:
  -24 dB at arm's length from a lantern, silent when no lantern is in frame.

Per-scene rule: every scene lists its sound cue next to its prompt. A scene
whose bell is missing while Milo moves, or whose rain bed is gone before the
final scene, fails the sound lock.

## 4. The Prompt Template

Every scene prompt is assembled from the same slots, in the same order. Fill
every slot; leave none blank, and never add a slot of your own.

```
[CHARACTER LOCK] + [SCENE ACTION] + [SETTING] + [LIGHT] + [CAMERA] + [STYLE LOCK]
Negative: [NEGATIVE PROMPTS]
Sound: [SOUND CUE]
```

Slot guide:

- **CHARACTER LOCK:** the fixed description phrase from Section 1, copied verbatim.
- **SCENE ACTION:** one sentence, one verb. What Milo does in this shot and
  nothing else. Example: "Milo trots down the wet street, tail up, following a
  small warm glow."
- **SETTING:** where he is, in one sentence. Name the street, the stall or the
  bridge, and one detail of wet ground or rain.
- **LIGHT:** name the light in the shot. Always one of: "cool blue street light",
  "warm lantern glow", or both, with the lantern as the warmer of the two.
- **CAMERA:** one shot description. Use only: wide shot, medium shot, close-up,
  low angle, or over-the-shoulder. State the lens feel in plain words, for
  example "low angle, Milo small against the tall street".
- **STYLE LOCK:** the fixed style phrase from Section 2, copied verbatim.
- **NEGATIVE PROMPTS (same for every scene):** "no extra cats, no people, no
  text, no watermark, no blurry fur, no glowing eyes, no second collar, no
  daytime, no snow".
- **SOUND CUE:** the three sound layers with their levels, as in Section 3.

**Worked example — one complete prompt:**

> "Milo, a small orange tabby cat with dark ginger stripes on his back, a cream
> belly, round amber eyes, and a thin red collar with one small brass bell,
> trots down the wet street, tail up, following a small warm glow. A narrow old
> street at night, rain falling, puddles reflecting blue shop signs. Cool blue
> street light with one warm lantern glow ahead. Low angle, Milo small against
> the tall street. Cinematic animated film still, soft volumetric light, gentle
> rain haze, warm lantern glow against cool blue night, rich colour, clean
> shapes, 16:9. Negative: no extra cats, no people, no text, no watermark, no
> blurry fur, no glowing eyes, no second collar, no daytime, no snow. Sound:
> rain bed -18 dB, bell ping -12 dB with each step, lantern hum -24 dB."

## 5. The Workflow

Do the steps in order. Do not generate pictures before step 2 is finished, and
do not move to the next scene before the current one passes its check.

1. **Story beat to shot list.** Write the story as 7 beats (Section 8). One
   beat is one scene and one shot. If a beat needs two shots, split it into
   two beats first.
2. **Assemble the prompt.** Fill the template from Section 4 for the scene.
   Read the character lock and the style lock back against Sections 1 and 2,
   word for word. Any difference is a mistake — fix it before generating.
3. **Generate.** Run the model with the settings in Section 6. Generate 4
   candidates for the scene, no more. Picking from more than 4 hides a bad lock
   behind luck.
4. **Consistency check.** Compare the best candidate against the three locks,
   in this order: character (stripes, belly, amber eyes, red collar, bell),
   look (16:9, blue against gold, rain present, warm light only from
   lanterns), sound (the cue is written and matches the shot). A frame that
   fails any single item is rejected, even if it is the prettiest of the four.
5. **Fix loop.** If all 4 candidates fail, change one thing only and generate
   again: first strengthen the character lock by moving it to the front of the
   prompt; if that fails, add one negative phrase for the exact defect (for
   example "no missing bell"); if that fails, change the seed offset (Section
   6). Never change two things at once, or you will not know what fixed it.
   After 3 failed rounds, drop the scene's hardest detail (a reflection, a
   second lantern) and try again.
6. **Sound pass.** Once the picture passes, lay the three sound layers over
   the scene at the levels in Section 3. Listen once with the picture: the bell
   must land on Milo's steps, and the hum must rise only when a lantern is in
   frame.
7. **Final assembly.** Put the scenes in order, 3–5 seconds each, with a
   0.5-second cross-dissolve between scenes. No title card inside the film;
   the story opens on rain and closes on the lantern's glow.

## 6. The Tool Chain and Settings

Use one chain for the whole film. Do not switch models halfway — a new model
is a new look, and the look lock will break.

- **Image model:** any diffusion image model that accepts a fixed seed and a
  negative prompt. Keep the same model and the same version for all 7 scenes.
- **Video model (if animating the stills):** any image-to-video model that
  takes a still as the first frame. Animate at 24 fps, 3–5 seconds per scene,
  with motion strength low (0.3–0.4 on a 0–1 scale) so Milo's shape does not
  warp between frames.
- **Seeds:** one fixed base seed for the whole film, for example 3407. Each
  scene adds its scene number as the offset: scene 1 uses seed 3407, scene 2
  uses 3408, and so on. Write the seed next to every scene prompt. If a scene
  must be regenerated after a fix, add 100 to its seed (scene 1 becomes 3507)
  so the new try is a fresh draw, not a repeat of a failed one.
- **Sampler and steps:** 28–32 steps, CFG scale 6.5–7.5. Higher CFG holds the
  character lock tighter but flattens the light; lower CFG gives better light
  but lets the cat drift. If Milo's stripes wander, raise CFG by 0.5. If the
  lantern glow looks flat, lower CFG by 0.5.
- **Upscaler:** upscale the chosen frame once, 2x, with a gentle detail
  upscaler. Upscale after the consistency check passes, never before — upscaling
  a frame that fails the lock only makes the failure sharper.
- **When a frame breaks a lock:** do not paint over it by hand and do not keep
  it "because it is close". Run the fix loop in Section 5, step 5. A frame
  that passes after a fix is better than a frame that was kept by hand, because
  the next scene will be built on the same prompt and the same lock.

## 7. Scene-by-Scene: Milo the Orange Cat and the Rain Lantern

Seven scenes, one continuous story. Milo follows a small warm light through the
rain, and at the end he reaches the lantern it came from.

### Scene 1 — The First Rainy Street

Milo steps out into the rain for the first time tonight and notices a small warm
glow far down the street.

**Filled prompt:** the worked example in Section 4, with seed 3407.

**Lock checklist:** stripes on back only; cream belly; amber eyes; red collar
and brass bell visible; 16:9; blue street with one warm glow ahead; rain and
wet pavement present.

**Sound cue:** rain bed -18 dB; bell ping -12 dB with each step; lantern hum
silent (no lantern in frame yet, only its distant glow).

### Scene 2 — The Alley

Milo turns into a narrow alley. Puddles mirror the blue sky-light, and the glow
is closer now, bouncing off the wet walls.

**Filled prompt:** character lock verbatim; "Milo walks slowly through a narrow
alley, ears forward, watching the warm glow reflected in a puddle." Setting: a
narrow alley at night, rain dripping from eaves, puddles reflecting blue light.
Light: cool blue alley light with warm lantern glow reflected in the puddle.
Camera: medium shot, Milo in the lower third, puddle in the foreground. Style
lock verbatim. Negative prompts as in Section 4. Seed 3408.

**Lock checklist:** bell visible and ringing; reflection in the puddle is warm,
not blue; alley walls stay blue-grey; no second cat in the reflection.

**Sound cue:** rain bed -18 dB; bell ping -12 dB, slower, one per step; lantern
hum -24 dB, faint, rising.

### Scene 3 — The Bridge

Milo crosses a small wooden bridge over a rain-swollen stream. The glow waits
on the far side, and for the first time he can see it is a lantern.

**Filled prompt:** character lock verbatim; "Milo trots across a small wooden
bridge, tail up, toward a paper lantern waiting on the far side." Setting: a
wooden footbridge at night, rain on dark water below, wet planks. Light: cool
blue night with warm lantern glow on the far bank. Camera: wide shot, bridge
diagonal across the frame, Milo small in the middle. Style lock verbatim.
Negative prompts as in Section 4. Seed 3409.

**Lock checklist:** bridge planks wet and dark; lantern shape clear on the far
side; Milo's stripes and bell unchanged; water reflects blue, not gold, except
where the lantern touches it.

**Sound cue:** rain bed -18 dB; bell ping -12 dB; lantern hum -24 dB; add soft
water under the bridge at -26 dB.

### Scene 4 — The Night Market

Milo slips through a quiet night market. Shuttered stalls stand in the blue
dark, and the lantern now hangs above a stall awning, close enough to warm his
fur.

**Filled prompt:** character lock verbatim; "Milo weaves between shuttered
market stalls, pausing to look up at a paper lantern above an awning." Setting:
a quiet night market, closed stalls, wet cobblestones, rain easing. Light: cool
blue market dark with one warm lantern glow above Milo. Camera: medium shot,
low angle, lantern in the upper third, Milo in the lower third. Style lock
verbatim. Negative prompts as in Section 4. Seed 3410.

**Lock checklist:** lantern is the only warm light; stalls stay shuttered and
blue; Milo's fur is warm only where the lantern touches it; bell visible.

**Sound cue:** rain bed -18 dB, lighter now; bell ping -12 dB once as Milo
stops; lantern hum -24 dB, steady.

### Scene 5 — The Lantern Shop

Milo reaches a tiny shop whose whole window glows with lanterns. He presses
his paws to the glass and counts the lights inside.

**Filled prompt:** character lock verbatim; "Milo stands on his hind legs
against a small shop window full of glowing paper lanterns, paws on the glass."
Setting: a tiny lantern shop at night, window full of paper lanterns, rain on
the glass. Light: warm lantern glow from the window against cool blue street.
Camera: close-up on Milo and the window, lanterns soft behind the glass. Style
lock verbatim. Negative prompts as in Section 4. Seed 3411.

**Lock checklist:** many lanterns, all the same warm gold; Milo's face and
collar unchanged; no lantern is a different colour; glass shows rain drops,
not a mirror image of a second cat.

**Sound cue:** rain bed -18 dB; bell ping -12 dB once; lantern hum -24 dB,
warmest so far; shop interior silent.

### Scene 6 — Following the Glow

One lantern detaches from the shop and floats ahead, and Milo follows it out
of the market, down the last wet street, his bell keeping time with his steps.

**Filled prompt:** character lock verbatim; "Milo follows a single floating
paper lantern down the last wet street, tail high, bell ringing softly."
Setting: a last wet street at night, rain thinning, the floating lantern ahead
of Milo. Light: cool blue street with the warm floating lantern as the only
gold. Camera: over-the-shoulder, Milo in the foreground, lantern ahead in the
upper third. Style lock verbatim. Negative prompts as in Section 4. Seed 3412.

**Lock checklist:** exactly one lantern floats; it stays the same shape and
colour as in scenes 3–5; Milo's size and markings unchanged; street stays
blue except the lantern's pool of gold.

**Sound cue:** rain bed -18 dB, thinning; bell ping -12 dB with each step;
lantern hum -24 dB, clear and close.

### Scene 7 — The Lantern's Glow

Milo arrives. The lantern settles low, its glow opens around him, and the rain
stops. He curls up inside the warm light, bell quiet, home at last.

**Filled prompt:** character lock verbatim; "Milo curls up asleep inside the
warm glow of the paper lantern, bell quiet, rain gone." Setting: a small dry
circle of warm light at the end of the street, night sky clearing above. Light:
warm lantern glow filling the frame, cool blue only at the far edges. Camera:
wide shot, Milo small and curled in the centre of the gold, blue night at the
frame's edge. Style lock verbatim. Negative prompts as in Section 4. Seed 3413.

**Lock checklist:** Milo asleep with eyes closed (the one scene where closed
eyes are correct); collar and bell still visible; warm gold dominates the
frame; rain absent for the first time; no new objects in the gold.

**Sound cue:** rain bed drops to -30 dB, then silent; bell silent; lantern hum
-24 dB, soft and steady, the only sound left.

---

## How to know the formula worked

Watch the finished film once with the sound off and once with the picture off.
With the sound off, you should still recognise the same cat, the same blue
world and the same gold light in every scene. With the picture off, you should
still hear the rain fall, the bell walk, and the hum arrive with the lantern.
If both tests pass, the formula held. If either fails, the scene that broke is
the scene to fix — run the fix loop on that scene alone, and leave the rest
untouched.
