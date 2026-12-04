# Review Gate Decisions

Wireframe and assembled-screen reviews each allow up to five passes, including the first inspection. Treat individual asset corrections as targeted work within the applicable review pass. Stop as soon as the stage passes. The fifth pass is a stopping point, never evidence of acceptance.

## Create the screen's checklist before the first wireframe

After the user approves the exact concept image, read its regions, actions, visual hierarchy, and states. Create a screen-specific checklist from the bundled wireframe, asset, and assembled-screen checks before drawing the first wireframe. Include all three stages at the outset, with the actual regions, expected states, asset families, and approved examples. Add precise placement and asset IDs as the wireframe is written, then record file names, captures and measurements as each stage produces evidence. Add newly discovered requirements without deleting earlier rows.

Use a table in the screen review record or session workspace. Start every row as **unverified**. A row covers one observable thing in one stage; split it when different regions or states could independently fail.

| ID | Stage | Target and check | Expected result | Evidence to collect | Result / next action |
| --- | --- | --- | --- | --- | --- |
| W-NAV-01 | Wireframe | Navigation row within the dock | Approved outer margins and stable tab geometry across selection | Same-scale wireframe comparison and four measured outer gaps | Unverified |
| A-FRAME-01 | Asset adoption | Frames in the same control family | Approved outline, straight-edge width, corner and bevel treatment | Native-size family strip and top/right/bottom/left measurements on undecorated segments | Unverified |
| S-STYLE-01 | Assembled screen | Related buttons, icons and panels | Agreed palette roles, light direction, depth and ornament density | Same-scale asset strip and full assembled image, with a recorded decision by family | Unverified |

Define style families and their expected frame widths or ranges before asset generation. Measure straight sections separately from corner ornaments. Use project-defined tolerances and distinguish families with deliberately different visual emphasis. Run the craft audit when configured, and record whether it ran and what it found. Keep the family comparison as separate evidence.

Work through the rows individually at each gate. Record the actual file, region, state or measured values that justify the result. A summary such as “the screen looks good” or “validator passed” does not close individual rows. Inspect all applicable rows at the final screen gate, including those outside the latest fix. If retaining evidence from an earlier pass, identify its revision and verify that the affected input and its relationships have not changed. Reopen any row invalidated by a change.

For each required check, record the evidence and one outcome:

- **Pass** — inspected evidence satisfies the check.
- **Not applicable** — the screen does not contain the feature or state. Record why.
- **Acceptable warning** — inspected evidence shows a non-blocking difference or advisory warning. Record its impact and why it can remain. A material change from the approved concept needs explicit user approval.
- **Blocking or unverified** — there is a failed requirement, required evidence is missing, or an approval is outstanding. Keep the stage open and name the next fix or decision.

A stage passes only when every applicable required check has evidence and there are no blockers. Advisory warnings can remain after review. Unknown critical behavior, missing required states, and unwitnessed visual checks cannot be treated as acceptable warnings.

| Stage | Evidence required to proceed | What holds the stage |
| --- | --- | --- |
| Wireframe → asset handoff | Inspect the rendered wireframe against the approved concept at the same scale. Verify composition, UI meaning and ownership, text guides and clearance, and bare and decorated state geometry. Mechanical validation has zero failures. | Missing or substituted parts, unapproved material layout differences, text overflow or obstructed lanes, body movement caused by state decoration, or a required comparison that was not performed. |
| Candidate asset → adoption | Review the PNG at its native size against the asset brief. Confirm real silhouette, approved visual treatment, separate state parts, and a clear content face. Confirm the deterministic adoption result and the [source-to-placement scaling evidence](review-and-regeneration.md#source-to-placement-scaling-gate). | Rejected candidate, unapproved or unverified resampling or stretching, incorrect silhouette or clipping, unintended decoration or baked content in a text lane, or artwork that changes an agreed invariant. An asset can fail visually after a successful import. |
| Assembled screen → complete | Inspect the actual screenshot and required state variants. Compare the approved concept, previous assembly, and current assembly. Confirm required fixes, no regressions, and zero mechanical failures. | Required assets shown as fallbacks, unreadable or obstructed text, inconsistent states, unapproved material fidelity differences, or missing captures for required checks. |

A blocker belongs to the smallest affected unit: a candidate, dependent asset family, region, or final screen. Continue independently reviewable rows in the checklist. Pending required assets prevent a completed preview. An internal diagnostic assembly can locate other problems if missing or substitute layers are clearly recorded as unverified.

When a blocker remains, fix it at its source and rerun the affected gate. Report the unresolved items at pass five and keep the result marked incomplete. An interim image may illustrate the blocker when requested.
