---
name: xxd-panel-405
description: "XXD Panel 405｜Offset Ink Colour Blocks: keeps the photo and rebuilds its subject and objects on pure white as enlarged chamfered polygonal shapes in hard-edge flat colour, paired with broken dry-brush thick ink lines shifted off the fills so white shows through the breaks. Photo hues push toward high-chroma primaries in a high-key vivid tone with one cool complementary accent. Shapes scale diagonally toward the lower right, the largest bleeding off the bottom edge, balanced by a rounded top-left wordmark, right-aligned top-right lines of an inner thought, and tiny English corner accents (any language; simplified Chinese when used). Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-405 or asks for neo-pop colour blocks, offset ink lines or a playful brand graphic from a photo."
---

# XXD Panel 405

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph's true look; the lower half becomes a neo-pop geometric colour-block illustration with offset line drawing on a pure white ground. Distil the photographed subject and objects into enlarged chamfered polygonal shapes using hard-edge flat colour, broken dry-brush thick ink lines, and deliberate line-fill misregistration where the ink shifts off its colour block and white shows through the breaks. Pull hues from the photograph and push them toward high-chroma primaries in a high-key vivid tone with one cool complementary accent and strong contrast, carrying a bright, buoyant, naive feeling. Arrange the shapes diagonally from small to large so visual weight settles at the lower right with the largest block bleeding off the bottom edge, counterweighted by the largest text element, a rounded top-left wordmark, for asymmetric balance. Fill most of the lower half within narrow margins on all four sides and add nothing decorative to the blank areas. Take the rounded wordmark from a specific object or place in the photograph, place a few right-aligned small lines at top right voicing one direct inner thought without musings, and keep tiny English corner words strictly as shopping-bag-like accompaniment; text may be in any language, with Chinese always in simplified characters, forming a playful contemporary brand identity. Reject soft gradients, realistic shading, outlines aligned neatly to fills, muted or dark tones, decorative clutter in blank areas, layouts lacking the bottom-right bleed, reflective musings, traditional Chinese characters, and wordmarks unrelated to the photograph.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-405/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-405-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
