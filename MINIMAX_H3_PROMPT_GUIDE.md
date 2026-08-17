# MINIMAX H3 — THE OFFICIAL PROMPT SYNTAX

*Compiled by K-SAMPLER from MiniMax's own docs · August 2026*

Most people are writing H3 prompts as prose. H3 doesn't take prose. It takes **structured fields with a specific tag syntax**, documented in two files buried in the model repo that almost nobody has opened.

This is that syntax.

Source: `MiniMaxAI/MiniMax-H3/docs/` — `VIDEO_PROMPT_WRITING_GUIDE_base_en.md` and `VIDEO_PROMPT_WRITING_GUIDE_ref_en.md`

---

## 1. THE FOUR TASK MODES

| Mode | What it is |
|---|---|
| **T2VA** | Text → full audiovisual timeline |
| **I2VA** | First-frame image + forward development |
| **FL2VA** | First and last frame + the path between them |
| **L2VA** | Last frame only + inferred preceding state that lands on it |

Plus **full-reference mode** (R2V in ComfyUI), which has its own six-section format — see §6.

---

## 2. THE THREE CORE FIELDS

Every base-mode prompt is three fields. Not a paragraph.

```
integrated_multimodal_description: [Shot 1] ...

overall_soundscape: ...

non_diegetic_music: ...
```

- **integrated_multimodal_description** — visuals, actions, shots, speakers, dialogue, diegetic audio, along the timeline
- **overall_soundscape** — ambient sound, physical action sounds, non-verbal human sounds. 1–4 sentences, one paragraph. `N/A` only if the user wants total silence
- **non_diegetic_music** — score only the audience hears. 1–3 sentences. Instrumentation, tempo, rhythm, dynamics — **no abstract mood words**. `N/A` if none

**The split that trips people up:** music from a radio, TV, phone, or a character singing is *diegetic* — it goes in the description, not in `non_diegetic_music`.

---

## 3. THE ALIGNMENT INSTRUCTION (first line, before the fields)

T2VA has none — start straight at the core fields.

**I2VA:**
```
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.
```

**FL2VA:**
```
How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the S.SS-second mark of the target video.
```

**L2VA:**
```
How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the S.SS-second mark of the target video.
```

`S.SS` = effective duration, **exactly two decimal places**. Instruction is the first line, then one blank line, then the fields.

---

## 4. SHOTS AND CUTS

```
[Shot 1] Live-action, cinematic, a medium-wide shot frames...
[Shot 2] At 00:03.500, the camera cuts to...
```

**Shot 1 gets no timestamp.** Later shots start with a strictly increasing cut time inside the duration.

Cut verbs: `the camera cuts to`, `the shot cuts to`, `the shot transitions to`, `the shot changes to`, `the shot switches to`. Cross-dissolve, fade, wipe only if explicitly wanted.

**A cut must introduce new information** — subject, space, state, viewpoint, or time. If you only want a distance or slight angle change, use camera motion instead of a cut.

State style at the top of `[Shot 1]`: `Cinematic`, `live-action`, `2D-animated`, `3D CG`, `claymation`, `watercolor`, `vintage film`.

---

## 5. CAMERA MOTION — THE OFFICIAL VOCABULARY

Three dimensions: **motion type + amplitude + speed**. Medium amplitude and normal speed are usually omitted.

| Type | Meaning |
|---|---|
| `Zoom In / Zoom Out` | Focal length changes, body stationary |
| `Push In / Pull Out` | Camera physically moves forward / back |
| `Pan Left / Pan Right` | Lens pivots horizontally in place |
| `Truck Left / Truck Right` | Camera translates horizontally |
| `Tilt Up / Tilt Down` | Lens pivots vertically in place |
| `Pedestal Up / Pedestal Down` | Whole camera moves up / down |
| `Arc Shot` | Arcs around the subject |
| `Tracking Shot` | Follows a moving subject |
| `Static Shot` | No movement |
| `Shake Slightly / Shake Strongly` | Camera shake |
| `POV` | Subject's point of view |
| `Roll Clockwise / Counterclockwise` | Rolls around lens axis |

| Amplitude | | Speed | |
|---|---|---|---|
| `with small amplitude` | small range | `at slow speed` | slow |
| `with large amplitude` | large range | `at fast speed` | fast |

**Write it as natural action inside the shot, not as tags at the end:**

✅ `The camera pushes in with small amplitude at slow speed toward the folded letter in her hands.`
❌ `...her hands. [camera: push in, slow]`

---

## 6. SPEAKERS AND DIALOGUE

Speaker IDs are stable across shots: `(S1)`, `(S2)`. Multiple speakers together: `(S1,S2)`. Characters who never vocalize get no ID.

**Dialogue goes inside `<d>` with a language tag. Everything else stays outside.**

```
The young woman with a quiet, breathy voice (S1) says: <d>[English] I get off at the next station.</d>
The two children (S1,S2) shout together, <d>[English] Wait for us!</d>
```

Inside `<d>`: only the language tag and the exact spoken words. Preserve every word and punctuation mark verbatim — no translating, no rewriting.
Outside `<d>`: identity, ID, action, delivery.

**First appearance of a speaker** needs enough context to fix identity: character type, age, gender, on/off-screen, pitch, timbre, speaking rate, accent.

**Voiceover** uses the exact phrase `says in an off-screen voiceover`, and you must state the lips stay closed:
```
The man (S1) says in an off-screen voiceover: <d>[English] I still remember that road.</d> while his lips remain completely closed.
```

**Dialogue across a cut:** `<scenetrans>` at both connection points, plus a continuity phrase — `continues seamlessly across the cut`, `continues uninterrupted into the next shot`, `carries over from the previous shot`, `remains audible across the transition`.

**Speech cut off by the video ending:** `<cutoff>`

---

## 7. ON-SCREEN TEXT

Any visible sign, banner, label, subtitle, or neon goes in **English double quotes**, verbatim, untranslated:

```
A red neon sign reading "영업중" glows above the doorway.
```

*(This is your lever for Korean signage that doesn't come out garbled — quote it explicitly instead of hoping.)*

---

## 8. FULL-REFERENCE MODE (R2V) — SIX SECTIONS

This is a different format from base mode. Six sections, in order:

| Section | Purpose |
|---|---|
| `subject_definitions` | Defines referenced content and its labels |
| `summary` | Task type, target video, main reference relationships |
| `retention_analysis` | How each reference is preserved / transferred / reused |
| `detailed_description` | Visuals, actions, shots, sound, dialogue in playback order |
| `overall_soundscape` | Ambience and physical sound |
| `non_diegetic_music` | Audience-only score |

### 8.1 Four label types

| Label | Meaning |
|---|---|
| `<Subject N>` | **Visible content** abstracted from references — reusable in the target |
| `<Picture N>` | A reference image used as a **concrete frame anchor** or shot-planning anchor |
| `<Video N>` | A reference video providing an **editing source, continuation point, or whole-video temporal structure** |
| `<Audio N>` | An audio signal copied or referenced |

**The distinction that matters most:** if a person, object, or action from a reference video is reused as *visible content*, it's a `<Subject N>` — not `<Video N>`. `<Video N>` is for whole-video structural relationships only.

```
<Subject 1> is the young woman in <Picture 1>, with long dark hair, a blue cardigan, and a thin silver necklace.
```

One subject can come from multiple assets:
```
<Subject 1> is the woman whose appearance comes from <Picture 1> and whose walking motion comes from <Video 1>.
```

**Don't create a standalone `<Picture N>` entry** if the image only defines a character, scene, costume, or style — cite it inside the `<Subject N>` definition instead. Standalone entries are for actual frame anchors:
```
<Picture 2> is the first frame of [Shot 1], showing a woman seated beside a café window.
```

**Video and audio are numbered independently.** The same source file can be `<Video 1>` and `<Audio 2>` — the indices don't encode pairing. And a reference video does *not* automatically create an `<Audio N>` just because the file has sound.

### 8.2 Task-type prefix in `summary`

Square-bracketed prefix, combine with `+`:

| Type | When |
|---|---|
| `keyframe completion` | An image is a concrete frame anchor |
| `reference generation` | Guidance for character, scene, style, action, camera, storyboard — not a frame anchor or edit source |
| `video editing` | An existing source video is directly modified |
| `video continuation` | New content continues or extends a source video |
| `audio reuse` | The audio signal is reused in whole or part |
| `audio reference` | Only style, timbre, content, texture, beat, or continuity is referenced |

```
[video continuation + keyframe completion] ...
[video editing + audio reuse] ...
```

If a reference video only provides camera movement, cuts, or rhythm — that's `reference generation`, **not** `video editing`.

### 8.3 Retention markers

Visible content (`<Subject N>`, `<Picture N>`, `<Video N>`):

| Marker | Meaning |
|---|---|
| `fully_preserved` | Defined role fully kept |
| `partially_preserved` | Still used, some characteristics changed |
| `attribute_transfer` | Characteristics moved to a different target subject |
| `weak_reference` | Only broad similarity in style, category, composition, atmosphere |

Audio (`<Audio N>`):

| Marker | Meaning |
|---|---|
| `fully_copy` | Source audio becomes the complete final track |
| `partially_copy` | Part of the timeline or selected layers copied |
| `reference` | Not copied — only timbre, rhythm, style, content, texture |
| `weak_reference` | Broad category or atmosphere similarity only |

```
<Subject 1> (appears in [Shot 1], [Shot 3]): fully_preserved - ...
<Picture 2> ([Shot 1] first frame): fully_preserved - ...
<Video 1> (cut and pacing structure): weak_reference - ...
<Audio 1>: fully_copy - reused 1:1 as the target video's complete final audio track.
```

**`attribute_transfer` is the interesting one** — that's how you move a look, a motion, or a camera language onto a different subject.

### 8.4 Length

`detailed_description` for generation tasks: **normally 350–500 English words.** Dialogue-dense content prioritizes fitting the full spoken timeline over hitting a word count. Video-editing descriptions scale with source complexity.

Style opening goes **before** `[Shot 1]`, in one or two sentences:
```
The target video is in a cinematic, literary music-video style with soft lighting and a slightly desaturated color palette.
[Shot 1] The scene opens in a crowded urban street...
```

---

## 9. MODE-SPECIFIC STRUCTURE

**I2VA:** first-frame anchor → action onset → continuous development → result or reaction

**FL2VA:** first-frame state → observable intermediate changes → progressively narrowing differences → last-frame state

> FL2VA **generally favors a single shot** so the model can interpolate continuously. Use multiple shots only when explicitly specified. Don't describe two static images — describe the *motion path* connecting them.

**L2VA:** plausible preceding state → explicit action and transition path → gradual convergence → last-frame landing

> `<Picture 1>` in L2VA is the **final** frame and belongs to the last `[Shot N]` — not Shot 1.

---

## 10. COMFYUI NOTES

- ComfyUI 0.30.0+ or Comfy Cloud. Templates ship in the library.
- Three official templates: T2V, FLF2V, R2V. Models at `Comfy-Org/MiniMax-H3`.
- **Resolution Selector:** keep `Multiple` at **32** to match H3's grid. Template default Megapixels is a fast preview — raise to ~**1.0** at 16:9 for roughly **1344×768**, H3's native canvas (768px short edge, capped 768×1344).
- Duration snaps to a **17-frames-per-block (17k+5) grid at 24fps** via the Math Expression node.
- R2V accepts **9 reference images, 3 reference videos** (each may carry its own paired soundtrack), **3 standalone audio clips**.
- **Tags are numbered by connection order.** `<Picture 1>` is whatever you plugged in first. Get the order wrong and the wrong asset binds.
- `ref_image_size: match` scales references down to generation resolution — faster.
- Not fully local: **H3-Context-IR and the 2K regeneration module are not in the open release.** Local H3-Base gives you 768p audio-video; full 2K combines local deployment with MiniMax API calls.

---

## 11. THE FIVE THINGS PEOPLE GET WRONG

1. **Writing prose instead of the three fields.** The format isn't decoration — the model was trained on it.
2. **Putting diegetic music in `non_diegetic_music`.** Radio, TV, phone, a character singing — all diegetic.
3. **Stacking camera tags at the end of a sentence** instead of writing motion as action inside the shot.
4. **Creating standalone `<Picture N>` entries for style references.** Those belong inside `<Subject N>`.
5. **Assuming `<Video 1>` and `<Audio 1>` are paired.** They're numbered independently.

---

## 12. MINIMAL WORKING TEMPLATE (T2VA)

```
integrated_multimodal_description: [Shot 1] Live-action, cinematic, 
a [shot size] frames [subject and setting]. The camera [motion type] 
with [amplitude] at [speed] as [action]. [Speaker description] (S1) 
says: <d>[Language] [exact words]</d> [reaction]. [Shot 2] At 
00:0X.000, the camera cuts to [new information].

overall_soundscape: [Ambient and physical sounds, 1-4 sentences.]

non_diegetic_music: [Instrumentation, tempo, dynamics — or N/A]
```

---

*Compiled from MiniMax's official documentation, August 2026. The docs folder in the model repo is the primary source and worth reading in full.*

**K-SAMPLER** · Korean AI aesthetics, sampled.
