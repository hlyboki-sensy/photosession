# photosession

A Claude skill for writing **detail-faithful, photorealistic image prompts** — for AI photoshoots, portraits, beauty and product shots.

It is built for one stubborn problem: text-to-image models don't copy a detail from your head, they **rebuild it from your words**, and the *color* of metal, gems, wet hair or dewy skin is mostly **reflected light** from the scene. So a ring described in isolation comes out as a generic look-alike with the wrong color. `photosession` fixes that with a fixed prompt structure, a detail "card", a light×material bridge, a mandatory camera block, and a self-check gate.

## What it does

- **Reverse-prompting** — turn a reference photo into a faithful prompt (read the detail card from the photo → confirm → generate).
- **From a brief** — build a clean photoshoot prompt from a text description.
- Works with any image model (Higgsfield Soul / Nano Banana, Midjourney, Flux, SDXL, GPT-Image…). Only the final syntax differs.

## Key ideas

- **Final prompt in English** — the native language of image models; avoids drift on terms like *pavé*, *bezel*, *specular highlights*.
- **The detail card** — 10 points (type, material, finish, stones, setting, form, signature feature, scale, light, placement) so nothing is left vague.
- **Light × material** — the scene light is described again on each material, so metal and gem color stay consistent with the shot.
- **Camera block is mandatory** in every prompt — it anchors realism.
- **Filter × camera coherence** — the color grade tints, it never repaints; material color wins.
- **Self-check QA gate** — a fresh pass checks the prompt against a 12-point list before any generation.

## Install

Copy the skill into your Claude skills directory:

```bash
git clone https://github.com/hlyboki-sensy/photosession.git
cp -r photosession ~/.claude/skills/photosession
```

Then in Claude, just describe what you want — e.g. *"reverse-prompt this portrait and keep the ring exact"* or *"write a beauty photoshoot prompt for a rose-gold ring"* — and the skill triggers.

## Structure

```
photosession/
├── SKILL.md                    # the skill: rules, prompt anatomy, workflow
└── references/
    ├── jewelry-card.md         # the 10-point detail card + material recipes
    ├── light-material.md       # binding scene light to material color; skin realism
    └── self-check.md           # the QA gate checklist
```

## Author

Created by **Olena Dubytska**.

## License

MIT — see [LICENSE](LICENSE).
