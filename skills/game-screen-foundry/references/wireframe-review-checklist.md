# Wireframe Review Before Asset Generation

Start after the user approves the exact concept image and the [screen-specific checklist](review-gates.md#create-the-screens-checklist-before-the-first-wireframe) has been prepared. Review the rendered Foundry wireframe on the same canvas scale as the approved concept. This budget is separate from assembled-screen iterations.

## Run and repeat

1. Record the approved image, target canvas, and candidate revision. Run `validate:project` and `structure:preview`, then open the resulting SVG. Export alone does not count as an inspection.
2. Use the checklist below on the full screen and on each major region. Record the result for each check, including evidence for passing regions. For a difference, record the region or placement ID, expected and actual layout, impact, and proposed fix. Use normalized bounds or a marked-up comparison where it clarifies the difference.
3. Fix the affected geometry, layer order, grouping, or text slots within the approved design. Revalidate and render the entire candidate. Compare **approved concept → previous wireframe → revised wireframe**. Verify both that the finding is resolved and that unchanged regions still match.
4. Use up to five inspections, including the initial pass and up to four correction passes. Stop early when the gate passes. Ask for approval before a material departure from the approved concept. If blocking findings remain at the limit, or the actual wireframe cannot be inspected, report them and hold asset generation.

Apply the [review gate decision rules](review-gates.md) before issuing the asset handoff. Use the passed candidate's inventory and material spec for the handoff.

## Checklist

| Check | Evidence to inspect |
| --- | --- |
| Screen composition | At equal scale, compare major panels, rail and CTA bounds, normalized positions, sizes, anchors, gaps and negative space. Check the intended focal element and reading order before inspecting smaller parts. |
| UI meaning and state roles | Record what each region lets the player see or do, and identify its content face, frame, changing state surface, and independent decoration. Flag interpretations that would change behavior or layout. |
| Grouping and ownership | Compare which region owns each timer, value, icon, badge and action, and where each sits within that region. A timer moved from a header to a footer is a layout difference even when its text is present. |
| Component coverage | Map the smallest meaningful parts to placements or overlays. Verify control roles, states, counting and repeated groups. In Star Port Atlas, an event frame, illustration, ribbon and headline can all exist while the banner still differs if the ribbon leaves the upper-left corner or the headline moves off the illustration. |
| Outer spacing of repeated groups | Measure the whole row, column or grid against its declared usable parent region on all four sides. Count stable content, including labels, and check optional decoration separately. Apply the [repeated group spacing check](repeated-group-spacing.md). |
| Repeated geometry and stacking | Compare column and row alignment, repeated slots, layer order, and intended overlap. Verify that exceptions describe actual design intent and that no unrelated region changed during a repair. |
| Text and reserved space | Explicitly specify and check horizontal and vertical alignment, shared text guides, longest expected labels, and non-overlapping lanes. Mark the content face center for centered labels and the safe area after accounting for asymmetric ornament. Check glyph appearance and actual painted decorations later in the assembled image. |
| Surface hierarchy | Distinguish flat grouping tints and row dividers from visible frames. Record the intended boundary and clearance from the outer shell in the material spec. |
| Base and optional attachments | Establish shared bare control geometry. Place markers and badges separately and review a bare and an annotated wireframe. Preserve body dimensions, spacing and text/icon guides across states. If the approved state change affects only the fill, specify one shared frame and interchangeable inner faces. Use the [control geometry and attachment rules](control-geometry-and-decoration.md). |

For each control family, record its role, priority and frame thickness. For the primary action, record the visual cues that should give it priority in the assembly and reserve a clear face for the label.
