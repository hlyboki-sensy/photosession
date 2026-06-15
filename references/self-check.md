# Self-check (QA gate)

Run this after writing the prompt and before generating. The point is to catch errors while they are free to fix — once you spend a generation, a wrong metal color or a missing camera block costs time and credits.

**Best practice: two pairs of eyes.** Have the prompt checked by a pass (or a separate reviewer / subagent) that did **not** write it. The author is blind to their own assumptions; a fresh reviewer reading against this list catches contradictions and omissions. Return either `PASS` or a specific fix list, fix to `PASS`, then proceed.

## Checklist (PASS = every item "yes")

1. **Language** — the final prompt is entirely in English.
2. **Camera** — a camera/optics block is present (mandatory).
3. **All blocks present** — composition, pose, hair, skin, makeup, detail, scene light, light×material, background, camera, grade, avoid — none dropped, in order.
4. **Detail card** — all 10 points covered, or unknowns marked as assumptions.
5. **Light × material** — present and consistent with the scene light (one source, one temperature).
6. **Filter × camera** — no contradiction; material color protected; not both a named LUT/film stock and "neutral true-to-life".
7. **Avoid list** — complete (wrong material, extra/missing stones, wrong placement, "no heavy color filter that shifts material/skin", plastic/airbrushed skin, CGI/3D/illustration, distorted fingers, low-res).
8. **Skin realism** — pores/texture requested, plastic/airbrushed forbidden.
9. **No internal contradictions** — e.g. "everything tack-sharp" vs "dreamy shallow blur"; "low-contrast airy" vs "high-contrast cinematic"; "clean digital" vs "heavy film grain".
10. **Identity** — if using a trained character/face model, don't over-specify facial geometry that fights the trained identity; correct model + character id.
11. **Format / quality** — aspect ratio and quality tier set.
12. **(Reverse-prompting)** — the card matches what is actually visible in the reference, and the user approved it.

## Escalation (optional)

- For high-value / expensive shoots: convene a small panel of independent reviewers (different lenses: realism, brand accuracy, anatomy) instead of one reviewer.
- For large batches (a whole shoot of many looks): run an orchestrated pipeline that applies *write → review → fix* to each frame automatically.
