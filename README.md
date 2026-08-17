# K-SAMPLER

ComfyUI workflows and prompt guides for AI video.
Korean visual aesthetics, open weights, and whatever ships next.

---

## Workflows

### `workflows/seedance-vs-h3.json`

**Seedance 2.5 (API) vs MiniMax H3 (open weights)** — same 6 references,
same duration, same seed, running side by side in one graph.

The point isn't picking a winner. It's that the two models want completely
different prompts, and this rig writes both of them for you.

**How it works**

You write one rough prompt — lazy is fine, Korean is fine — and describe
what each reference image is *for*. Two OpenRouter LLM nodes rewrite it
into each model's native format:

| | Seedance 2.5 | MiniMax H3 |
|---|---|---|
| Node | `ByteDance2ReferenceNode` (API) | `MiniMaxH3ReferenceToVideo` (local) |
| Reference tag | `Image 1`..`Image 6` | `<Picture 1>`..`<Picture 6>` |
| Prompt form | shooting script | structured production brief |
| Weights | closed | open |

Both `Preview as Text` nodes show you the rewritten prompt **before** you
spend anything. Read them first.

**Two things that will silently break it**

1. **Connection order is the reference number.** Image 1 is whatever you
   plugged in first. Wire them wrong and every role binding shifts.
2. **H3's `length` is frames at 24fps on a `17k + 5` grid.** The Math
   Expression node handles the snapping — don't hand-type frame counts.

**Groups are bypassable.** Ctrl+B on a group header to skip that model.
Running both costs both.

**Requirements**

ComfyUI 0.30.0+ or Comfy Cloud. H3 weights auto-download from
[Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3) on
first run:

```
ComfyUI/models/
  diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors
  text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
  vae/minimax_h3_video_vae_fp16.safetensors
  vae/minimax_h3_audio_vae_fp32.safetensors
```

Seedance runs through the Comfy API and costs credits. H3 runs locally
and doesn't.

---

## Guides

### `guides/seedance-2.5.md`

What changed from 2.0, the 30–100 word rule, `[00:00-00:05]` timecode cut
syntax, the `lens switch` keyword, the reference system, character drift
fixes, and a QA checklist before committing to a long render.

### `guides/minimax-h3-prompt-syntax.md`

H3 doesn't take prose. It takes structured fields — compiled from
MiniMax's own docs, which almost nobody has opened. Covers the three core
fields, alignment instructions per task mode, the official camera motion
vocabulary, `<d>` dialogue tags, `<scenetrans>`, and the six-section
reference format.

---

## Notes

Everything here is what I actually ran, with the settings left in.
Parameters are visible on purpose — the point is that you can reproduce
it, not that it looks impressive.

Corrections and better approaches welcome. Open an issue.

---

Instagram — [@papermaker97](https://instagram.com/papermaker97) ·
[@ksampler.mag](https://instagram.com/ksampler.mag)
