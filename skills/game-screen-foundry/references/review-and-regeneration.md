# Review And Regeneration

Use this when reviewing a generated screen, translating feedback into asset changes, or building Codex/imagegen regeneration requests.

## Review Priority

Review from screen-level hierarchy down to individual assets:

1. Background and large framing surfaces.
2. Primary CTA and navigation.
3. Major panels and repeated row/card shells.
4. Icons, badges, progress bars, and small accents.
5. Runtime text overlays and slot readability.

When `material-spec.json` has `compositionGroups`, review the grouped
composition as the quality unit before judging the individual layer PNGs. A
layered button or CTA card can only pass when the composed group preserves its
protected overlay slots and each layer keeps its own responsibility.
For groups with `childContentPlacementIds`, also verify that child content stays
inside the declared `contentInset`/`minChildInset`; full-width child content
touching the parent frame is usually a quality failure unless it is an explicit
decorative overhang modeled as a visual layer.

Before adoption, apply the [review gate decision rules](review-gates.md) and [Control Geometry, Text and Decoration](control-geometry-and-decoration.md#verify-candidate-assets-and-assembled-states). Compare each new sprite at its final size with the approved boundary, quiet lane, and base footprint. If a visual check fails after the mechanical import succeeds, keep the asset unapproved and record a correction.

## Source-to-placement scaling gate

`validate:project` checks the adopted PNG against its placement. If a crop was forced into the target width and height before adoption, the validator can report native-size success because it only sees the resulting PNG. Inspect both sides of that boundary.

| Stage | Prohibited operation and required evidence |
| --- | --- |
| Generation and extraction | For a fixed-size asset, do not force the crop to fit the placement or use unequal horizontal and vertical scale factors. Do not crop into visible pixels to fake a compatible silhouette. Measure the source canvas and intended sprite crop or visible bounds. Transparent-gutter trimming and transparent padding can keep source pixels unchanged when permitted by the job. Verify body and decoration coverage after either operation. |
| Postprocess and adoption | Reject resampling that only makes the dimension check pass. For a permitted offline downsample, keep one scale factor and verify the visible proportions in the resulting fixed-size PNG. This applies equally to image tools, scripts, atlas packers, and automatic resize during adoption. Record source, crop, operation, output dimensions, and whether both axes changed. Compare the visible bounds, corner geometry and border thickness at native size. When the permitted operations cannot produce the required footprint, regenerate. |
| Placement and state variants | Do not stretch, enlarge or shrink fixed-size PNGs to fit their placement, or change the base scale when a marker or a state skin is present. Verify PNG dimensions against each placement, and compare the visible body, corners, frame width and attachment guides across states. Mechanical success on uniform downscaling or native-size match does not prove the project policy or the earlier preparation steps were followed. |

At wire review, record the relevant final-size constraints: visible body and optical center, frame width and corner geometry, content clearance, or illustration subjects that must stay in view. Use the approved concept and sibling assets to set these constraints. Keep state markers and text on their own layers.

| Asset family | Preparation when generation misses the final size | Adoption check |
| --- | --- | --- |
| Icons and badges | Extract the visible sprite. Uniformly downsample a larger source and add transparent padding to the final canvas. Fit the visible silhouette using the family's guides. | Compare the sprites together at display size. Check visible bounds, optical center, edge weight, and separation from text. |
| Frames, rails, and panel shells | Build at final size from original-pixel corners and straight sections. Extend only straight sections or tile suitable material. Keep frame, face, and optional decoration separate where their roles differ. Use declared `nine_slice` or `tile` only where suited to the asset and permitted by the project. | Measure the four straight sides, inspect corners and the content inset, and compare bare and decorated states. |
| Backgrounds and illustrations | Crop at original pixel scale when the approved composition fits. If a larger crop is needed to retain the subjects, use the target aspect ratio and uniformly downsample the crop when the project permits it. Regenerate for the intended crop if the subjects or text lane cannot be preserved. | Compare the composition at display size. Verify the size and position of the subjects and the quiet area behind text. |

Record permitted methods per project or asset family in the brief or review record. An existing family decision covers matching assets. Follow stricter project restrictions and seek a project decision when a method falls outside the recorded permission. If the source needs enlargement to fill the visible footprint, request a larger candidate. Use transparent padding where the visible footprint already meets its brief.

For example, a navigation frame that needs 222 × 88 px with a 4 px rim could come out with a 707 × 272 px visible body and 17–18 px edges. Fitting that body uniformly to 222 px wide would leave edges about 5–6 px thick. Build the frame at final size with 4 px edges, then compare the full row across selection states. Continue review for other asset families while a candidate is unresolved.

### Frame consistency by role

Set a frame width and visual treatment for each group of controls that shares a role and priority. Use the approved concept to identify the primary action and record the specific cues it uses to stand out. Compare its silhouette, frame profile, material, and each ornament’s shape and position with a crop of the approved concept at display size. Preserve those cues when improving legibility or prominence. Changes such as a new silhouette, motif, or placement of a crest require explicit approval as a direction change. Preserve the text's clear area and center it against the usable button face. Independent embellishments can extend beyond that face without shifting its label.

In the actual assembly, inspect the whole screen before zooming into individual assets. Check that peers look consistent and that the primary action still reads ahead of secondary controls. Hold the asset for revision if applying the peer frame treatment weakens the primary action's approved prominence.

## Commercial Quality Bar

Use purchased or licensed assets only to infer quality criteria, never to copy a
specific pack. A commercial-grade asset should have:

- readable silhouette at target size
- clean functional lane for runtime text or child content
- strong edge separation from busy backgrounds
- controlled ornament density
- clear material and lighting direction
- clean alpha boundary and implementation-ready padding
- no accidental runtime text baked into PNGs

For foundation assets such as panels, card frames, button bases, nav rails, and
chips, also check the anatomy:

- decoration belongs on the outer rim, corners, sockets, tabs, or silhouette
  breaks
- content-model slots, runtime text slots, and child-placement zones stay
  visually quiet and empty until their separate child/runtime content is added
- the boundary between frame decoration and usable content is readable through
  bevel, shadow, highlight, color step, or material transition
- parent shells do not bake fake rows, labels, child icons, buttons, or progress
  bars that belong to separate placements

Read `docs/quality-rubric.md` when the task is about defining, checking, or
prompting for "good" assets.

## Feedback Scope

Keep visual feedback scoped to an asset unless the user explicitly asks for layout changes.

Good asset feedback:

- "Increase contrast and readability for the primary CTA frame."
- "Make this panel shell closer to the brass-and-blue KV style, but keep the text lane empty."
- "Reduce ornament density on the mission row shell."

Avoid vague full-screen redraw feedback:

- "Make the whole screen better."
- "Regenerate everything."

## Regeneration Queue Rules

- Queue only assets that need changes.
- Keep locked assets untouched.
- Preserve placement coordinates, z-index, parent-child relationships, and text slots.
- For transparent assets, preserve transparency or the agreed chroma-key policy.
- Do not bake runtime overlay text into PNGs.
- For `baked_in_asset`, only bake the explicitly listed baked text blocks.

## Codex/Imagegen Request Shape

A useful request uses the same structured `generationContract` as initial generation. It should include:

- screen id, screen name, canvas size
- world preset and reference image paths
- target asset ids
- current image path, if any
- required output path
- required pixel size
- transparency policy
- placement context and child placements
- related text overlays
- protected slot / child-zone anatomy for foundation assets
- user comment and AI review comment
- operation (`generate` or `edit`), input-image roles, `change`, and `preserve`
- deterministic postprocess policy and acceptance checks
- explicit "do not change layout" instruction

The app can generate this markdown through `/api/build-regeneration-request`; prefer using that endpoint or the UI button rather than hand-writing a request from scratch.

## Adoption Check

After PNGs are generated:

1. Inspect the isolated generated asset and make at most one targeted retry for a visible invariant failure.
2. Save each image to the requested `generated-assets/<assetId>.png` path.
3. Use `生成済みPNGを再取り込み`. The app removes a detected green chroma key, normalizes size, and rejects invalid alpha or residue before adoption.
4. Run `生成後を表示`.
5. Review major overlaps and runtime text lanes.
6. Run `npm run release:check` before committing repository changes.
