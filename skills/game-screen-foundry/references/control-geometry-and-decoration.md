# Control Geometry, Text and Decoration

Use this in wireframe review, asset briefing and adoption, and assembled-screen review. Maintain evidence for each stage. An item passes only if the applicable checks were observed. A clean bounding-box report cannot close a visual finding.

## Read the approved concept

For each control, identify the action or information it presents, the face that carries text or an icon, the frame that marks its boundary, and the decorations or state cues that attach to it. Identify the stable geometry and the smallest region that actually changes between states. Record the intended relationships in the wireframe and asset briefs. When a visual detail could imply different behavior or materially different layout, confirm its interpretation before committing to one.

## Wireframe and asset requirements

- **Text alignment.** Specify `align` and `valign` for each meaningful text role. Compare the actual left or right edge, center, and where relevant the baseline against the approved concept, neighboring text, and other states. A slot's position and its text alignment are separate decisions. Examples include left-aligned player names, right-aligned balances, and centered button labels.
- **Visual centering on the content face.** For centered labels, mark the intended visible face and use its center as the text guide. Treat wings, crests, seals, shadows, and outboard markers as separate clearance constraints. After rendering, compare the glyph ink and its outline against the actual face and the approved concept, including the top and bottom gaps. If the label reads high or low, adjust its slot or baseline and recapture it. Keep the base fixed; if centering and safe clearance conflict, revise the face or ornament within the approved design, or seek approval for a material change.
- **Clear text lanes.** Define the text lane inside the available face, excluding painted edges, corner ornaments, icons, and nearby markers. Mark any asymmetric intrusions on the wireframe. Separate neighboring lanes such as a timer label and its value. Keep the sample, longest expected copy, padding, font size, and stroke in scope. Use `targetPlacementId` and `slot` for the text. Use `frameInset` and `contentInset` where the contract describes the actual group; a rectangular inset cannot represent every ornament.
- **Surface hierarchy.** Specify the type of boundary the concept shows: a flat tint, divider, light inset, or visible frame. For a tinted grouping surface, request a quiet color step and state that it has no rim, bevel, or corner fittings. For repeated rows on a shared panel, model subtle dividers separately where needed. A separate row placement or text target does not require its own visible frame. Preserve the visible separation from the parent frame, including at the closest edge.
- **Base and attachment.** Lay out repeated controls in their bare state first. Record each control family's base placement box, expected visible body edges and center, spacing, content guides, and the intended hit area if defined by the game. The base raster and its transparent canvas must exclude optional badges, selected-state markers, focus indicators, and other outboard decoration. A selected or pressed skin may change color or treatment while preserving body size, center, and content placement. A layout change affecting the family requires an explicit design decision.

## Specify an optional attachment

Represent the attachment as its own asset and placement above its owner. Use `parentId` to identify the owner, a higher `zIndex`, and explicit screen-space geometry derived from a named edge or corner of the base. Record anchor, offset, size, visibility, and any intended outside clearance. Foundry uses center coordinates here. `parentId` and `anchor` alone do not calculate child offsets or dynamic layout.

For example, three 48 × 48 round buttons can have centers at (100, 80), (160, 80), and (220, 80). For the middle button, a 10 × 10 badge centered at (179, 61) sits near its upper-right edge with its own placement and higher z-order. Use the same offset on any button that can show the badge. The other buttons, icons and hit areas remain on their original guides. For a selected tab, keep the normal and active button bodies on the same base footprint and put the diamond above the selected tab as a separate placement.

When an attachment intentionally crosses an edge, describe the overhang and the nearest neighbor or viewport constraint. In a composition group, use `layerFitRules.fit: "edge_attached"` with a bounded `allowedOverflow` when appropriate. Describe the intended pair and reason for any overlap exception. Same-z overlaps are still invalid. An attachment's visual extent may need clearance or affect clipping, but it does not enlarge the base slot, move other controls, or change the hit area.

## State changes limited to the inner face

When selection or another state should change only the inner fill, declare these parts separately in the wireframe and asset briefs: a common outer frame, exchangeable inner faces, shared icon and text guides, and a separate state marker when present. Use the same frame asset for every state and place it above the face so its inner rim conceals any seam. Generate the faces against the same inner boundary and clearance. The parent link establishes ownership; it does not clip child pixels. Verify that each face fits the opening without gaps, spills, a second baked rim, or loss of the approved color and texture.

Compare registered state renders outside the intended changing areas, including the shared frame and other unchanged positions. A pixel diff can help when the background and render settings are fixed. Preserve the same body, icon and text guides even when the change is animated or applies to only one sibling.

## Verify candidate assets and assembled states

| Stage | Required evidence |
| --- | --- |
| Asset adoption | Inspect the cropped PNG at final size and over the intended background. Check the actual border, ornaments, and quiet text lane against the brief. Compare visible body edges of repeated and state-variant assets on shared guides. Inspect the body away from attached or outlying pixels; an alpha bounding box can include shadows or ornaments. Reject visible frames on tint-only surfaces, baked optional markers, and asset variants that change the agreed base footprint. |
| Text and seams | Inspect real rendered glyphs, including stroke or shadow, against the painted frame and other foreground elements. Verify horizontal alignment, the visual center of centered labels on their actual face, vertical clearance, adjacent labels and values, and the visible boundary between nested surfaces. Use the text-slot overlay as a guide and inspect with it hidden to verify the actual composition. A slot may pass containment and still fail this visual check. |
| Notification and optional decoration | Compare allowed states with none, a single attachment at relevant positions including either end of the row, and the densest allowed combination. Overlay or align renders at 1× and verify base body edges, center, gaps, icon and text positions, and nearby clipping. |
| Selection and focus | Move the selection or focus marker through the family, including the first and last control. Inspect the actual active and inactive bodies on the same top and bottom guides. Check that the attachment never obscures a neighboring control or its own content. |

Record actual state renders, or temporary variant snapshots when the preview does not switch a declared visibility state. `stateVisibility` can communicate intent to the consuming game; a declaration alone is not evidence that the preview or game exercised it. State testing beyond a static review remains open until observed.

Attribute failures to the earliest responsible stage. Fix alignment, grouping, or attachment placement in the wireframe and rerun it. Fix an unintended border or baked marker at the asset stage and re-adopt it. Recapture the relevant states and compare with the approved concept before marking the finding resolved.
