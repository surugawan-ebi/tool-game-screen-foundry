---
name: game-screen-foundry
description: Build, modify, validate, generate, and visually review Game Screen Foundry projects in app-guided, autonomous conversational, or hybrid workflows. Use when an AI agent needs to create or edit screen contracts, run imagegen handoffs, iterate on assembled game UI screens without opening the app, or perform quality and release checks.
---

# Game Screen Foundry

Use this skill for Game Screen Foundry project work: creating screen folders, editing assembly specs, preparing imagegen asset workflows, reviewing generated screens, and validating release readiness.

## Start Here

1. Distinguish the Foundry tool checkout from the target game's creative project. Follow the target repository's checkout/synchronization rules, record the tool revision, and run the CLI from that tool root with the creative project as its argument. Read `README.md`, `docs/schema.md`, and `docs/release-checklist.md` for the relevant workflow.
2. Preserve the three-file screen contract: `screen-kv.json`, `material-spec.json`, `world-preset.json`.
3. Keep generated job output out of Git: never stage generated files under `imagegen-jobs/`, except `imagegen-jobs/.gitkeep`.
4. For purchased/reference assets, derive only a quality profile; never copy proprietary source assets into this repository.
5. Run `npm run release:check` for Foundry tool code/docs/schema/template/workflow changes. For a game's screen-only edits, run the project validation and assembled-screen review below.
6. Prefer project-relative paths and screen-folder-relative image paths; avoid machine-local absolute paths in committed JSON.

## Mandatory Creative Direction Gate

Do not start visual production from a vague request such as “make the creative”. Before
creating or changing a screen direction, material spec, layout, imagegen job, raster asset,
or adopted image, locate an approved project direction brief. For Foundry projects, the
mechanical approval record is `world-preset.json.creativeDirection.status: approved`; a
narrative `creative/creative-direction.md` may supplement it but cannot replace that status.

- The brief must state the purpose/audience, mood and style keywords, palette anchors and
  colors to avoid, shape/material/lighting language, camera or composition intent, references
  (or an explicit `none`), and must-have / must-not-have constraints. Add target platform,
  orientation, and canvas only when those are known; keep unknowns marked `TBD` rather than
  inventing them.
- An existing KV, `world-preset`, or adopted asset may be evidence for a proposed brief, but
  it is not permission to silently choose a new direction. Summarize the inferred direction
  and ask the user to confirm it before the first generation or visual edit when the brief is
  missing, incomplete, or not marked approved.
- If the direction is not approved, stop after the intake/proposal. Do not run
  `imagegen:handoff`, call ImageGen, write PNGs, adopt candidates, or change layout coordinates.
  It is fine to inspect files and prepare a non-generative proposal.
- After the user confirms, record the approved brief and its constraints (including the
  Foundry `creativeDirection.status`) before continuing.
  Every prompt and regeneration must refer to that brief; never replace it with a genre-based
  guess during an autonomous iteration.

## From Concept Approval To The First Assembled Preview

For a new screen or a redesign with an approved direction, show the full-screen concept and get the user's explicit approval of that image before starting the wireframe. Record which image was approved. When the user already approved the exact reference image, use that approval.

After concept approval, [create the screen-specific checklist](references/review-gates.md#create-the-screens-checklist-before-the-first-wireframe) before drawing the first wireframe. Work through its checks individually and record the evidence. Then run the bounded [production and review loop](references/autonomous-workflow.md) before the first assembled preview: wireframe and per-part requirements → generation handoff and adoption → actual assembly → visual comparison and recorded findings → targeted correction and recapture. Use the [screen review checklist](references/screen-review-checklist.md) on each pass. Continue within the approved concept and scope until the review passes or the session hits a stop condition. Ask sooner when a change needs approval or a blocker needs the user's decision. A validator pass alone does not complete the visual review.

## Task Routing

- Choosing app-guided, autonomous, or hybrid operation: read `references/operating-modes.md`.
- Running without opening the app: read `references/autonomous-workflow.md`.
- Performing detailed edits with the Electron/browser app: read `references/app-guided-workflow.md`.
- Creating a new project or screen: read `references/project-setup.md`.
- Editing schema files or assembly specs: read `references/file-contract.md`.
- Reviewing generated assets or building regeneration requests: read `references/review-and-regeneration.md`.
- Preparing public release or repo handoff: read `references/release-quality.md`.
- Choosing UI patterns, color roles, asset-family treatments, or content stress cases: read `references/game-ui-design-patterns.md`.
- Deriving quality criteria from reference UI assets: read `docs/quality-rubric.md` in the repository, then use `npm run profile:reference -- <reference-root>`.

Default to `hybrid` when the user does not choose a mode: build and validate the first pass autonomously, then offer the same project for detailed app editing. Use `autonomous` when the user asks the AI to proceed independently, and `guided` when they want direct control over geometry or individual settings.

## Non-Negotiable Rules

- Do not treat this as a general-purpose image generator.
- Do not promise hosted image generation. Use ImageGen for new or edited raster assets through the available tool and its governing instructions; the agent-neutral handoff does not authorize another generator. If ImageGen is unavailable, record the job's blocker sidecar.
- Do not bake runtime text, values, labels, timers, or notification counts into generated PNGs unless `textHandling.ownership` is explicitly `baked_in_asset`.
- Do not collapse parent frames and child UI into one image when the material spec separates them.
- Do not overlap asset placement bounds on the same `zIndex`. The `same_layer_overlap` layout failure applies even to backgrounds, parent/child pairs, composition groups, and declared overlaps. Touching edges are allowed; intentional stacking requires different `zIndex` values and must still satisfy the other layout rules.
- Do not bake functional surfaces (world maps, boards, list surfaces, tap targets) into background assets. Split the backdrop and the functional surface into separate assets, give the functional surface its own frame, and place tokens/markers on the surface asset.
- Deliver fixed rasters at the final placement pixel size and render them at 1:1. If generation produces another size, follow the [source-to-placement scaling gate](references/review-and-regeneration.md#source-to-placement-scaling-gate) to choose an allowed preparation method and verify the visible footprint.
- Do not add `allowedOverlaps`, `layerFitRules` with `minInset: 0`, or other declarations merely to make validation pass. Declarations must describe real visual intent; a layer that sits flush on a foundation root fails regardless of the declared minInset.
- Foundation shells (docks, bottom sheets, panels, HUD plates) must declare a composition group `contentInset` matching their baked frame thickness, so the decoration budget and child-content checks reflect the real usable area. The declared inset must match the frame actually painted in the PNG — if the generated art grew a wider frame, regenerate it with the decoration budget or raise the inset and re-place children.
- Sibling runtime lanes on one shell (HUD values, row counters) must share one lane template: same slot height, same vertical center, one font scale per rank. Intentional hierarchy (title + meta) needs a 1.4x+ font ratio. The `lane_rhythm_inconsistent` check enforces this, and the imagegen prompt declares the exact lane count so baked segment dividers match the content structure.
- Functional surfaces (maps, boards) are full raster art at key-visual detail density — never simplified vector-style diagrams, even when generated separately from the backdrop.
- Runtime text colors must survive on the generated backdrop; the scaling audit samples the PNG under each slot and warns below a 2.5 contrast ratio (`text_contrast_low`).
- Raster asset bodies must be opaque inside the silhouette; largely semi-transparent output fails (`asset_interior_translucent`). Intentionally translucent assets (scrims, glows) declare `exportRequirements.renderIntent: "translucent_effect"`, which also exempts them from the craft audit. Never declare it just to silence a broken generation.
- Do not move layout coordinates while responding to visual feedback unless the task explicitly asks for layout changes.
- Do not commit proprietary external game assets into this tool repository.
- Do not commit full reference profiles that contain machine-local source paths; commit only compact `qualityProfile.referenceDerived` data when needed.
- Do not run an unbounded improvement loop. Autonomous screen reviews default to five iterations and must stop on `complete`, `needs_user`, or the configured maximum.
- Do not call a screen visually reviewed until the assembled `screen.png` has been inspected. JSON-only AI review is not a visual review.
- Do not regenerate accepted or locked assets unless a recorded finding names them and the generation contract preserves their unaffected invariants.

## Design Rules

Screen design constraints live in `world-preset.json` under `designRules` and are enforced by the validators and injected into imagegen prompts:

- `spacingUnit` (default 4): layout coordinates snap to this grid.
- `frameThickness` (default 10): baked decorative frame budget on foundation assets; layers and text slots must stay inside it.
- `iconTextCenterTolerance` (default 2): icons and text labels forming one lane must share a horizontal center line within this many px.
- `minTouchTarget` (default 0 = off): minimum interactive size for buttons.
- `scalingPolicyDefault` (default `fixed`): assets are used at native pixel size; stretching requires an explicit per-asset `nine_slice`/`tile` declaration.
- `craftStyle`: opt-in craft target (`outlined_cel` / `flat_minimal` / `painterly`). Declaring it injects a craft spec into every prompt (outline treatment, cel band counts, palette restraint, family consistency) and makes the PNG audit measure each generated asset: weak silhouette outlines (`craft_outline_weak`), flat placeholder/vector fills (`craft_shading_flat`), muddy soft gradients (`craft_shading_muddy`), and busy foundation interiors (`craft_interior_busy`).

### Choosing craftStyle (do this when creating or first validating a project)

Pick the value that matches the key visual / world preset art direction. Look at the KV (or existing adopted assets) and decide:

| Signal in the KV / assets | craftStyle |
| --- | --- |
| Sprites have a visible dark contour line around every shape; shading is flat color steps (cel/pixel-art game look, like commercial 2D asset packs) | `outlined_cel` |
| Flat single-color shapes, uniform thin strokes, modern minimal mobile UI, no textures | `flat_minimal` |
| Painted/brushy rendering, soft lit materials, rich tonal ranges, no hard contour line (painterly fantasy UI) | `painterly` |

Rules of thumb:

- If the project has adopted PNGs and no declared craftStyle, `npm run validate:project` prints a `craft_style_unset` hint with a measured suggestion — treat it as a candidate to compare with the approved direction, not as approval to change that direction.
- Declare exactly one craftStyle per world preset; all screens sharing that preset inherit it, keeping the whole game one family.
- If many `craft_*` warnings appear right after declaring a style, first re-check the style choice (a `painterly` project audited as `outlined_cel` floods outline warnings). Only after the style is confirmed should you treat the warnings as regeneration work.
- Do not leave craftStyle unset in real projects: unset means the craft audit is off and prompts carry no craft spec.
- `principles`: free-text design principles added to every generation prompt.

For richer, project-specific targets, run `npm run profile:reference -- <purchased-asset-root>` and apply the compact profile to `worldPreset.qualityProfile.referenceDerived`; the profile now also captures outline coverage/contrast and luminance band counts from the reference set.

Before postprocessing or `--adopt`, compare the job's postprocess policy with the target repository's raster rules. `postprocess:assets --apply` and adoption can remove chroma keys, trim gutters, and resample PNGs; do not use them when untouched ImageGen bytes are required. In that case regenerate invalid outputs and stop if the available adoption path would alter them. Where explicitly permitted, inspect a dry-run before applying postprocessing. Stop if it would resample a fixed-size asset outside its approved policy. Recheck the resulting dimensions, alpha, and visual invariants. A transparent asset without usable alpha must not be adopted.

## Compose With The Imagegen Skill

Game Screen Foundry owns the domain specification and acceptance criteria. The installed `imagegen` Skill owns raster generation, raster editing, transparent-image handling, output inspection, and targeted retries.

When processing a handoff job in Codex:

1. Read each asset's `generationContract` instead of treating `prompt` as an unstructured request.
2. Pass every `inputImages` path to image generation with its declared role. `edit_target` is the current asset to modify; `style_reference` guides visual consistency.
3. For edits, change only the `change` items and preserve every `preserve` invariant.
4. Use the available ImageGen path. Request native transparency when required; use chroma-key removal only if the job and target repository permit that postprocessing.
5. Inspect the isolated asset after generation. If one invariant fails visually, make one targeted retry rather than rewriting the whole prompt.
6. Save the inspected PNG exactly to `outputPath`. Game Screen Foundry then runs its deterministic PNG acceptance gate and rejects invalid alpha, chroma residue, or final dimensions.

Do not copy model-specific CLI commands into project JSON. They belong to the imagegen Skill and may change independently from the Foundry contract.

## Imagegen Handoff Execution

- Create a headless handoff with `npm run imagegen:handoff -- /path/to/creative [screen-id]`. Use `--assets asset_a,asset_b` for targeted retries and `--adopt` after writing outputs to run the deterministic acceptance gate and update `imagegen-assets.json`.
- Handoff jobs under `imagegen-jobs/<jobId>.json` are agent-neutral: Codex CLI and Claude Code can both process them. Follow `<jobId>.prompt.md`, generate each asset with the available image generation path, and save each accepted PNG exactly to its `outputPath`.
- Each job asset carries a shared `generationContract` used by both initial generation and regeneration. It includes operation, input-image roles, requested changes, invariants, transparency/postprocess policy, acceptance checks, `qualityPlan`, `compositionContexts`, and `layoutContext`.
- Respect the canvas coverage rule: fill the asset canvas edge-to-edge and never let artwork spill past it.
- If generation is unavailable, write the blocker sidecar described in the job JSON. Never save placeholder or wireframe images.

## Structure Preview (before generating images)

Use [Control Geometry, Text and Decoration](references/control-geometry-and-decoration.md) to specify text alignment, approved surface boundaries, and state decorations independently of base control geometry.

When an approved full-screen concept exists, read the meaning of its UI before drawing the first wireframe. For each region, identify the player's action, visible information and states, the element hierarchy, and which visual surfaces convey those roles. Record what stays fixed, what can change, and what remains ambiguous. Use that record and the approved image as the source for the component inventory:

1. Inspect every region and list the smallest meaningful UI parts before laying them out. Separate shells, icons, labels and values, badges, controls, and progress tracks and fills whenever they have their own meaning, state, action, or positioning. Keep runtime text in overlays. Decorative pixels that are part of a single shell can stay with that shell.
2. Map each inventory item to a placement or runtime overlay, including repeated controls as separate placements even when they share an asset. For example, a currency capsule has a shell, currency icon, amount, and add button; a profile HUD has an experience track, fill, and value; a mail control keeps its mail icon and notification badge.
3. Complete the [wireframe review and correction loop](references/wireframe-review-checklist.md) before generating individual assets. Verify that every inventoried part still has its function and meaning and that the approved layout is preserved. Fix missing parts and semantic substitutions before proceeding. If a part is ambiguous, record it and ask the user when the interpretation would change the UI.
4. Merge or omit inventoried parts only after the user explicitly asks for that change. Record the requested change and update both the inventory and wireframe. To improve readability, adjust spacing or text slots while preserving the parts.

Review the screen structure visually before generating individual assets:

```sh
npm run structure:preview -- /path/to/creative [screen-id] --out structure.svg
```

Every placement renders as a flat colored rectangle whose lightness rises with stacking depth (topmost = lightest), runtime overlays render as real text, and placement ids are labeled. Composition-group roots with a declared `contentInset` additionally show the decorative frame band as diagonal hatching and the content surface as a dashed box — a root without hatching is a shell whose contentInset is still undeclared. When the shell hosts functional children between the frame and the child-content area (header strips, footer buttons), declare `frameInset` for the painted frame band: the hatch then shrinks to the real decoration, the dashed box stays at the contentInset, and the un-marked band between them is where those children live. If the whole contentInset band shows hatched but contains functional children, that is the signal to add `frameInset`. Runtime text overlays render inside their declared text region (`slot` / `width`/`height`) as a dashed box; a red box + red tint means the `sampleText` overflows the region width (same CJK-aware estimation as `text_overflow_x`), so fix the slot, font size, or copy before generating. Check that the pile depths, paddings, frame bands, and text slots look right here first; fixing the spec at this stage is far cheaper than regenerating art. The browser exposes this workflow as ワイヤーフレーム作成, with ワイヤーフレーム as the view-mode button.

## Validation

Before handing back spec edits, run layout and composition checks:

```sh
npm run validate:project -- /path/to/creative [screen-id]
```

This validates renderability, composition groups, and layout quality: overlap padding between stacked assets, text slot fit at the declared font size, and horizontal/vertical guide-line alignment. Fix `fail` checks; treat `warn` checks as review items.

In the app, select 生成後 and turn on 生成後の文字枠を表示 to compare runtime text slots with the actual artwork. `overlay_overlaps_frame` warns when a slot targeting a composition root enters its explicitly declared `frameInset`. Check baked decoration in the finished artwork even when there is no warning, especially after regenerating an asset.

### Fit text to decorated controls

- Accept a user-selected text margin percentage for each button or reuse one setting across a button family. If unspecified, start at 20%. Record the chosen value with the layout decisions so the fit can be reproduced.
- Reserve a usable rectangle inside the actual artwork, excluding the frame, ornaments, and icons. Recheck it after regenerating the artwork.
- Apply the percentage to the usable width and height separately, dividing the reserved space equally between opposite edges. At 20%, inset each side by 10% of its axis and use the remaining 80% for the runtime text slot.
- Write the resulting rectangle to the overlay's target-relative `slot` and keep the absolute geometry in sync. Choose the largest readable font size that fits the width and height with the intended font, line height, spacing, and longest expected label. Check the actual rendering as well as `validate:project`.
- To compare how tightly text can fit, render 20%, 10%, and 4% with the same artwork, usable rectangle, and label. Keep the selected setting for the final screen.

Render an assembled screen for visual review without opening the app:

```sh
npm run screen:snapshot -- /path/to/creative [screen-id] --out screen.png
```

For autonomous iterations, pass `--session <session-id>`. The command records the PNG, generated-asset coverage, and mechanical review under `.game-creative-generation/agent-sessions/`. Inspect the PNG with the environment's image viewer, then store the structured review with `npm run agent:session -- review ...`; see `references/autonomous-workflow.md` for the exact sequence.

For code, docs, schema, template, or workflow changes, run:

```sh
npm run release:check
```

For a quick project-load sanity check after creating a screen folder, run the app and load the folder:

```sh
npm run dev
```

Then open `http://127.0.0.1:4311`.
