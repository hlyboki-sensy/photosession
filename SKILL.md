---
name: photosession
description: >-
  Build photorealistic AI "photoshoot" image prompts with faithful reproduction
  of jewelry, accessories, materials and fine details. Use this skill whenever the
  user wants to reverse-engineer a prompt from a reference photo ("reverse prompt
  this", "make a photo one-to-one like this", "recreate this portrait/shot"), or to
  write a photoshoot/editorial/portrait/product image prompt from a text brief —
  ESPECIALLY when a specific ring, watch, necklace, fabric, logo, car, or material
  must look exactly right. Also trigger on: "describe the jewelry/detail in the
  prompt", "why does the metal/diamond/color look wrong", "detail-faithful prompt",
  "turn this reference into a prompt", "Midjourney/Flux/Higgsfield/Nano Banana
  portrait prompt". The skill outputs a single English image prompt assembled from
  fixed blocks (composition, pose, hair, skin realism, detail/jewelry card, scene
  light, light×material, background, MANDATORY camera, color grade), keeps light and
  material color consistent, and runs a self-check QA gate before any generation.
---

# Photosession — detail-faithful image prompting

This skill helps you write image-generation prompts that survive contact with reality: the face reads as a real person, the skin looks like skin, and **the jewelry / watch / fabric / logo actually matches the thing you meant** instead of a generic look-alike.

It works in two situations:
- **Reverse-prompting** — you have a reference photo and want a prompt that recreates it.
- **From a brief** — you (or the user) describe the shot in words and want a clean prompt.

It is model-agnostic: the same method works for Higgsfield (Soul / Nano Banana), Midjourney, Flux, SDXL, GPT-Image, etc. Only the final syntax differs slightly per model.

## Why details break (the core problem)

Text-to-image models do not copy a detail from your head — they **reconstruct it from the words you give**. So a ring's accuracy is capped by how precisely you described it. And the *color* of metal or a gem is almost entirely **reflected light**, not an intrinsic property: rose gold under warm soft light looks honey-warm; under neutral light it looks cooler. If the prompt describes the detail and the lighting as two unrelated facts, the model renders the detail with a flat default look that falls out of the scene.

This skill fixes that by (1) describing details on a fixed checklist, (2) explicitly linking the scene light to each material, and (3) verifying the prompt before you spend a generation.

## Base rules (always apply)

1. **Language.** Think and discuss in any language, but write the **final prompt in English** — that is the native language of image models and avoids translation drift on technical terms (`specular highlights`, `pavé setting`, `bezel`, `subsurface scattering`). Exception: text that must literally appear *inside* the image is written in the language it should display.
2. **Two modes.**
   - *Reverse-prompting (a photo exists):* read the detail card from the photo → **present the filled card to the user for approval** → only then generate. Showing the card first is cheap and stops a wrong reading from reaching an expensive render.
   - *From a brief:* build the prompt straight from this method.
3. **Camera block is mandatory** in every prompt, both modes. It anchors realism and optics; without it the model drifts to a generic "AI" look.
4. **Self-check before generating** — run the QA gate in `references/self-check.md`. Ideally a second pass (or a separate reviewer) that did not write the prompt checks it, because fresh eyes catch contradictions the author misses.

## Step 1 — Pick the goal, then the tool

| Goal | Approach |
|---|---|
| "Looks like that style" | Text-only prompt (works on any model). Recognizable, not pixel-exact. |
| "Exactly that specific item" | Attach the item's image as a reference (image-conditioned models / reference elements). Near-pixel copy. |
| Maximum fidelity | **Two layers**: text description **plus** a cropped photo of the item as reference. Text drives form, the image locks detail. |

State this choice up front — it determines whether you lean on words or on an attached reference.

## Step 2 — Assemble the prompt from fixed blocks

Always in this order. Keep each as its own clause so the model does not blur them together.

1. **Composition / frame** — aspect ratio, crop, what is in frame.
2. **Pose / expression** — head angle, gaze, what the hands do, finger placement.
3. **Hair** — texture (wet/dry), styling, face-framing strands.
4. **Skin realism** — visible pores, fine peach-fuzz, freckles, subsurface scattering; explicitly **no** plastic/airbrushed/smoothed look. See why in `references/light-material.md`.
5. **Makeup / lips** — naturalness, lip texture, brows hair-by-hair.
6. **Detail / jewelry** — the card. See `references/jewelry-card.md`.
7. **Scene light** — source, direction, softness, contrast, catchlights. In reverse-prompting, take this *from the reference* — do not invent a new scheme.
8. **Light × material** — bind the scene light to each material so colors are consistent. See `references/light-material.md`.
9. **Background** — color, seamless/scene, blur, vignette.
10. **Camera / optics** — format, lens (e.g. ~100mm for portraits), focus, grain. **Mandatory.**
11. **Color grade / "filter"** — the mood. Must not fight the camera block (see below).
12. **Avoid list** — the usual failure modes.

### Filter × camera — keep one color language

The grade (block 11) and the camera/film stock (block 10) both carry implied color and optics. If they disagree, the model averages them into mud and your carefully-set metal color shifts. So:
- Decide the look **once** (from the reference or brief); don't stack two color systems.
- Camera block = physics only (format, lens, focus, grain) — almost no color words. Grade block = mood. Different jobs, no collision.
- **Material color wins.** A grade *tints*, it does not *repaint*. Real jewelry/skin color (blocks 6 + 8) outranks the grade.
- If you name a film stock or LUT with a strong cast, drop any "neutral true-to-life" line — pick one.
- Conflict priority: **material color → scene light → grade.** The grade is the thinnest top layer.

## Step 3 — Reverse-prompting: read the detail from the photo

1. Mentally crop the detail and look at it in isolation, zoomed.
2. Fill the card in `references/jewelry-card.md` top to bottom.
3. Separately note **the light on the item** (where the highlight is, what color) and carry it into block 8.
4. Mark anything unclear as an assumption.
5. **Present the filled card to the user for approval, then generate.**

## Step 4 — Self-check, then generate

Run `references/self-check.md`. Fix until it passes. Then (in reverse-prompting) get approval, then generate. After generation, compare the result to the source **against the same card**, point by point; allow one or two correction rounds.

## Prompt skeleton (final output, English)

> [Frame] · [Pose] · [Hair] · [Skin-realism] · [Makeup/lips] · DETAIL: [type] in [material+finish], [stones+setting], [signature feature], at [placement]; LIGHT×MATERIAL: the same [scene light] gives [highlight color/placement] on [material], [shadow side], [stone sparkle] · [Scene light] · [Background] · CAMERA: [format, lens, focus, grain] · [Color grade].
>
> **Avoid:** [wrong material/metal], [extra/missing stones], [wrong placement], no heavy color filter that shifts material or skin color, plastic/airbrushed skin, CGI, 3D render, illustration, oversaturated, distorted fingers, low resolution.

## Worked example — a sculptural rose-gold ring

**Card:** type: ring · material: 18k rose/pink gold, polished · stones: none · form: wide articulated band · signature: rows of small pyramid studs + beads · scale: covers the phalanx · placement: ring finger, slightly turned to camera.

**Detail line (EN):**
> *on the ring finger a sculptural ring in polished 18k rose pink gold, a wide articulated band of small geometric pyramid studs and cone-spike beads, no gemstones.*

**Light × material line (EN):**
> *the same soft warm key light gives warm honey specular highlights on the tips of the rose-gold spikes, a soft reflection of the bright pale background across the polished facets, and a cooler muted gold on the shadow side for depth.*

**Avoid for this case (EN):**
> *gemstones or diamonds on the ring, yellow gold or silver, flat metal without reflections, ring on the wrong finger.*

See `references/jewelry-card.md` for the full card and more material recipes, and `references/self-check.md` for the QA gate.
