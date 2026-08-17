# SEEDANCE 2.5 — THE COMPLETE GUIDE

*Compiled by K-SAMPLER · July 2026*

---

## 1. WHAT CHANGED FROM 2.0

| | Seedance 2.0 | Seedance 2.5 |
|---|---|---|
| Single-pass duration | 15s | **30s** (beta long mode up to 180s) |
| Multimodal references | 12 (9 img / 3 vid / 3 audio) | **50 mixed inputs** |
| New reference types | — | **Style refs + low-fidelity 3D white models** |
| Region editing | ✗ | **✓** |
| Audio | Synced, generated alongside video | **Same latent space as video** — sound and image generated as one signal |
| Resolution | Up to 4K (Pro variant only) | Native 4K, 10-bit color *(platform-dependent)* |
| Aspect ratios | — | 6 supported |

### The three that actually matter

**1. 30 seconds in one pass.** Not two 15s clips stitched. Scene changes and tempo shifts happen inside a single generation. This kills the seam-management problem.

**2. Region-level editing.** Select a region, describe the fix, keep everything else. ByteDance's live demo swapped a lipstick shade mid-ad while the performance, camera move, and lighting stayed identical. This changes the economics — one bad face no longer costs you the whole clip.

**3. 3D white-model references.** A previz blockout can control the final render's framing and camera path. No other shipping video model offers this control surface.

### What did NOT change

Native audio and lip-sync were already in 2.0 across 8+ languages. 2.5 improves coherence, it didn't introduce the category.

### Should you upgrade?

Not automatically. **2.0 is the version that independently topped the Artificial Analysis Video Arena** for both text-to-video and image-to-video. If your work fits inside 15 seconds and already looks right, 2.0 remains proven and cheaper.

Move to 2.5 when: you're fighting stitching, you need heavy references, you need to fix one element without a full re-roll.

⚠️ Duration, resolution, and reference limits are **platform-level settings**. Dreamina's published maximums do not automatically apply to your account, tier, or region. Check before you plan a shoot around them.

---

## 2. THE PHYSICS OF PROMPTING

### Rule 1 — The first 20–30 words carry the most weight

The model weighs the opening most heavily. If your subject isn't pinned immediately, the multi-shot engine will hallucinate new characters during transitions.

**Wrong:** opening with color grade, film stock, and grain description.
**Right:** opening with who, where, and what kind of footage.

Hierarchy for the opening:
1. **Subject anchor** — exactly who or what is in frame
2. **Kinetic action** — the movement that must persist through cuts
3. **Camera logic** — lens, shot size, movement path

### Rule 2 — 30 to 100 words is the sweet spot

Community testers and template guides land on this range consistently. Clarity beats length every time. A 150-word prompt is not three times better than a 50-word one — it's usually worse.

*(Multi-shot sequences necessarily run longer. Keep each shot line under 25 words.)*

### Rule 3 — Write instructions, not descriptions

Stop describing a picture. A prompt lands when it describes **change over time**. Motion and sound have to be written in, because the model animates and scores in one pass.

---

## 3. MULTI-SHOT: THE PART ALMOST NOBODY USES WELL

Seedance renders multiple shots **inside a single generation**. Most video models give you one uninterrupted clip. This is enormously useful and enormously fragile — if your prompt doesn't signal where the cut goes, the model either smears the transition or invents a random cut that breaks your beat.

### Two syntaxes that work

**Timecode brackets:**
```
[00:00-00:05] Shot 1 description
[00:05-00:10] Shot 2 description
[00:10-00:15] Shot 3 description
```
The model treats these as **editorial cut markers**, not descriptive labels.

**Explicit shot labels:**
```
Shot 1: ...
Shot 2: ...
```

### The `lens switch` keyword

Add `lens switch` to signal multi-shot intent. This is the dedicated cue for producing a wide-to-close-up transition within the same render while preserving character, wardrobe, and background across the cut.

### Don't distribute time evenly

Real editing isn't 3s + 3s + 3s. Hook short, breathe on the wide, staccato through the turn, hold on the ending. Vary shot length deliberately.

---

## 4. THE REFERENCE SYSTEM

### Syntax
`@Image1` / `@Video1` / `@Audio1` — or `[Image N]` / `[Video N]` / `[Audio N]`

Bind assets to specific beats:
```
@Image1 close-up, @Image2 wide
```

### Division of labor

| Input | Controls |
|---|---|
| **Text** | The world, the action, the pacing |
| **Image** | Identity — face, product, environment |
| **Video** | Movement, camera language, editing rhythm |
| **Audio** | Rhythm and sound |

**If you can show it, don't describe it.** Reserve prompt text for what the reference cannot tell the model.

### Start small

One product or character image, one style or environment cue, one motion direction. Add more only when a test proves the extra asset improves accuracy. 50 slots available does not mean 50 slots used — overloading blurs the result.

---

## 5. FIXING CHARACTER DRIFT

The single most common failure: the protagonist morphs halfway through.

### Anchor with color blocking, not faces

For text-to-video without references, **lock identity by color and silhouette**, not facial features:

> Mara wears a cobalt trench over a cream blouse. Noah wears a rust knit polo. The attendant wears faded green workwear.

Four characters, four distinct color masses. This survives cuts. Facial description doesn't.

### Give characters names

A name gives the model a token to hold across 30 seconds. "Girl A" and "Girl B" bind weakly.

### Anchor line, repeated every shot

Describe: dominant accessories, hair length and color, distinctive marks, dominant hand, one personality trait that informs expression.

Omit: micro-gestures, subtle clothing variation, background props — unless they matter to continuity. Omitting reduces the model's temptation to re-balance the output.

### State consistency explicitly

> "Consistent character across all shots, same face and outfit throughout."

It sounds redundant. It isn't.

### With references: 3+ angles

One angle leaves the model guessing what the other side of the face looks like — and it guesses differently every time. Front, profile, 3/4. Clean, well-lit, high resolution. A blurry or filtered source gives the model less to lock onto and the drift follows.

### Don't stack changes

Drift often happens when a workflow mixes one hero character with too many environment or style changes at once. Stabilize face and outfit first, then introduce variation.

### Negative anchors work

The model respects explicit negatives well:
> "No mirrored features, no missing piercings."

---

## 6. DRIFT PATTERNS TO WATCH FOR

- **Pose flip** — hands, dominant side, or gaze mirror between shots. Usually from a neutral pose prompt being reinterpreted.
- **Stylization shift** — saturation, line weight, or facial proportion changes. A clip starts photoreal and ends slightly cartoonish by shot 3.
- **Identity blend** — with two references, the model averages features into a hybrid that's neither A nor B. Most common when the two headshots have different lighting.

---

## 7. AUDIO PROMPTING

Audio generates alongside picture, so write sound in rather than adding it later.

**Name the soundscape:** "gentle café ambience," "quiet room tone," "soft wind and distant waves," "subtle studio hum."

**Match audio to action.** If your prompt sequences a pour, a footstep, a door — the synchronized audio tracks it. Describe the action clearly and the sound follows.

**Keep it subtle for B-roll.**

---

## 8. MOTION & CAMERA

**Specify speed explicitly:** "slowly," "quickly," "gently," "violently," "with large amplitude."

**Use specific camera actions,** not "dynamic": `handheld shake`, `gimbal smooth`, `slow pan left`, `tracking shot`. If handheld reads too shaky, switch to gimbal. If too smooth, add subtle handheld.

**Describe physics, not events.** Not "car turns" — "the tires smoke as the car drifts 90 degrees." Being specific about physical reaction is what makes it read as real.

**Bracket camera specs:**
```
[Camera: medium shot, low-angle tracking, 50mm lens]
```

---

## 9. NEGATIVE PROMPTING

For any scene with a human character: **always** include negatives.

Baseline set:
```
no distortion, no plastic skin, no extra fingers, no warped 
hands, no gibberish text, no artificial camera acceleration, 
no floating objects, no oversharpening
```

**But prefer positive phrasing where possible.** Replace "no blur" with "sharp, in-focus, high clarity." Replace "don't show hands" with a framing instruction that naturally excludes them — "close-up on face, shoulders up."

---

## 10. WORKFLOW

### Test small before you commit

Don't burn credits on 30s until the risky part is proven. Isolate the single shot most likely to break — the unusual physics, the creature, the transition — and test it at 10s first.

### Shot table → JSON

For 3+ shots that must stay consistent:

1. Write your shot table in a doc (shot # / duration / angle / action / dialogue / sound)
2. Have an LLM convert it to JSON
3. Generate

Draft in bullets, promote to JSON when the shot grows. The signal to refactor: when you find yourself writing commentary inside bullets like "make the lighting match shot two."

JSON is worth it when you need surgical control over audio, lighting, camera, and style independently — or when you're building a reusable template.

### QA checklist before committing to a longer render

- **Consistency** — same face, outfit, props across frames
- **Readability** — action is clear, nothing important happens too fast
- **Artifacts** — eyes, hands, edges, background warping, flicker
- **Camera** — movement feels intentional, not drifting
- **Audio** — transitions land on beat, mood matches

When troubleshooting, keep everything else constant and rerun 2–3 variants so you can see which single change fixed it.

### Cost thinking

Compare **cost per usable output**, not cost per generation. Record retries, seconds kept, queue time, post-production required. A more expensive generation is cheaper overall if it replaces several failed clips.

Note: Volcano Engine states only successful generations are billed — moderation failures aren't charged.

---

## 11. QUEUE & ACCESS NOTES

- Free-tier waits can exceed two hours during peak (weekday evenings, weekends in major time zones)
- Generate during off-peak (early morning UTC)
- Don't resubmit the same request — it only adds to congestion
- Paid tier typically under 5 minutes

---

## 12. COPY-PASTE TEMPLATE

```
[Subject anchor: who, where, what kind of footage]. 
Lens switch between shots.

[00:00-00:03] Shot 1 — action, camera move
[00:03-00:06] Shot 2 — action, camera move
[00:06-00:10] Shot 3 — action, camera move

[Look: film stock, grade, grain]
[Consistency: same face and outfit throughout]
Audio: [named soundscape, action-matched sounds]
Negative: [drift offenders, artifacts]
```

---

*This document compiles publicly available information as of July 2026. Platform capabilities change — verify current limits in your own account before planning production around them.*

**K-SAMPLER** · Korean AI aesthetics, sampled.
