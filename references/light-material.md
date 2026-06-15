# Light × material — making color obey the scene

The color of metal, gems, wet hair, glossy lips and dewy skin is mostly **reflected light**, not an intrinsic color. If the prompt describes the light only for the face and leaves the jewelry with a generic "realistic reflections", the model lights the detail from a different imaginary scene and the color falls apart.

The fix: describe the **same** light again, on the material, with five things.

## The five lines

1. **One source for the whole scene.** The light that hits the face also hits the metal — say so. Don't let the detail have its own light.
2. **Color / temperature.** Warm soft light → warm honey highlights on rose gold. Cool light → cooler reflections. Match the scene.
3. **Where the highlight lands.** "Bright specular on the tips of the spikes / on the crown of the stone; a soft reflection of the bright background across the polished facets."
4. **The shadow side.** "Cooler, muted metal on the side away from the light." This is what gives a piece its three-dimensional weight.
5. **Stone behavior.** Refraction and sparkle come from a *directional* source — name it: "sharp pin-point sparkle and small fire from the key light."

Apply the same idea to other materials: wet hair = sharp specular streaks following the strands; glossy lips = a small soft highlight in the center; dewy skin = soft broad sheen, not a hard plastic shine.

## Realistic skin (why "no plastic")

Default beauty renders smooth skin into wax. Real skin has **visible pores, fine vellus peach-fuzz that catches light, subtle freckles, faint redness, and subsurface scattering** (light glowing through the skin). Ask for these explicitly and forbid airbrushing/smoothing. A medium-format look plus a touch of grain reads as "photo", not "render".

## One-line template

> *the same [soft warm / cool] [source] gives [highlight color] specular highlights on [where] of the [material], a soft reflection of the [background] across the polished facets, and a [cooler/warmer] [muted color] on the shadow side for depth; [stone: sparkle/fire from the key light].*

## Keep it consistent with the grade

The color grade is a thin top layer — it tints, it does not repaint. If the grade and this light×material line disagree on temperature, the metal color becomes unpredictable. Decide one temperature for the whole image and keep scene light, material reflections, and grade aligned. Priority on conflict: **material color → scene light → grade.**
