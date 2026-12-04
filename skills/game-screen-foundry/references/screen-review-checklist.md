# Screen Review Checklist

Compare the approved concept, wireframe, and actual assembly at the intended display size. Use this checklist after each assembly to catch rendering and asset quality issues.

For each correction pass, compare the approved concept, previous assembly, and updated assembly at the same display scale. Record two separate conclusions: whether the finding was fixed and whether the result moved closer to the approved concept. Check reference fidelity across the full screen, then inspect the changed regions at 1×. Record meaningful departures, their reasons, and whether they have user approval. A resolved local finding does not close an unresolved reference mismatch.

Use the [review gate decision rules](review-gates.md) to decide when the result is ready to show as complete.

Finish the separate [wireframe review](wireframe-review-checklist.md) before asset handoff.

## Screen review

| Check | What to verify |
| --- | --- |
| Component coverage | Every meaningful component has a placement or overlay. Check progress tracks, fills and values, resource icons and add controls, mail/notice/menu icons and badges, reward icons, and navigation backing and tabs. Keep the intended action, visual meaning, and state for each. |
| Visual hierarchy and fidelity | Compare each region's size, shape, position, contrast and prominence against the concept. Preserve the distinct treatment of focal elements, such as an event's dedicated frame, upper-left ribbon, and large headline over its illustration. Compare frame widths within controls of the same role and priority. Compare the primary action with its approved concept crop at display size. Verify the silhouette, frame profile, material, ornament shapes and their positions, then compare its prominence against secondary controls. Verify that the label stays centered on the usable face. |
| State agreement | Compare the displayed number, visible progress fill and available action for empty, partial and complete states. Measure visible pixels after transparent gutters and clipping. A complete value such as 1/1 must read as full; a ready-to-claim state must agree with both. |
| Information grouping | Compare what each label, timer, and value visually belongs to in the concept and assembly. When moving a value out of a gauge or a reset timer out of a header, verify that its relationship stays clear at the intended size and record the reason. |
| Requirements to artwork | Check that the asset brief names the decoration, material, silhouette, clear text area, and any required separate parts. Compare the generated artwork with those requirements before adoption. |
| Text placement | Check that text slots fit their target and the actual decoration-free area. Inspect the assembled pixels for collisions with frames, ornaments, icons, and progress bars. Apply the chosen text margin and verify the longest expected label at the target display size. For centered labels, compare the rendered glyph bounds and top/bottom gaps against the actual face and the approved concept. |
| Small detail readability | Inspect small badges, timers, counters, and rewards at 1×. Reserve enough width for longer amounts, and check contrast and spacing between icon and text. |
| Color and control states | Check that primary, secondary, promotional and disabled controls have distinct emphasis. Verify that a state remains identifiable through text, icon or shape even when color is hard to distinguish. |
| Browsing and comparison | For card or list screens, try the player's main task with realistic entries. Check that artwork helps recognition in cards and comparable fields line up in rows. |
| Content stress cases | Where relevant, test sparse and dense content, longer localized labels, large numbers, additional categories, and alternate banner sizes. Check glyph coverage, wrapping, safe areas, and preserved action priority. |
| Purchase comprehension | On shop screens, verify that the item, quantity, price, currency, bonus and purchase control can be associated at a glance. |
| Repeated group spacing | Compare the visible bounds of the whole group against the parent content region. Review all four outer gaps separately from item gaps and test marker states. See [repeated group spacing](repeated-group-spacing.md). |
| Visible body and state variants | Check repeated body edges, icon and text guides, and the separation of tint, divider and frame surfaces. Compare representative absent, single and dense badge states, and selection at each valid position. If only the face should change, compare the rest of the control across states, including frame pixels and icon/text guides. Record the state renders using the [control geometry and attachment rules](control-geometry-and-decoration.md). |
| Native-size fidelity | Check that the source-to-output scaling gate passed. Compare placed silhouettes, corners and border widths at 1×, including state variants. Check the recorded processing steps even if the final PNG matches the placement. |
| Actual assembly | Confirm generated asset coverage, layering, transparency and gutters. Review every relevant validator warning alongside the image. Treat remaining exceptions as explicit findings or accepted decisions. |

Record each actionable finding with the affected region and IDs, visual evidence, where the defect began, and what the next pass should preserve or change. Add confirmed feedback that could recur as a check for future iterations. Keep screen-specific details in the project review record.

See [Game UI Design Patterns](game-ui-design-patterns.md) for design choices and source reading.
