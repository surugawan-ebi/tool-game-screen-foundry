# Repeated Group Spacing

Treat an entire row, column, or grid as a layout unit. Equal gaps between items do not establish balanced spacing around that unit. Use this check in the wireframe and assembled screen.

## Define the region and its members

- Identify the host and the usable region within it. Exclude the painted frame, reserved heading and footer, and any fixed space for neighboring content. Define this region before placing the repeated items and apply each inset once.
- List the stable item roots in reading order. For a composite item, record the footprint of the parts it needs, including labels or icons outside its base. Decide which pieces belong to each item even when the items share a background. Exclude optional badges, focus markers and shadows from the group's stable footprint. Check their overhang separately in all applicable states.
- Record the intended axis, alignment and outer gaps as part of the design. An intentional asymmetry uses explicit per-edge targets or ranges and a reason supported by the approved concept. If group size matters, record target gaps or coverage too. Equal but excessive margins are still a mismatch.

## Detect geometry issues in the wireframe

1. Resolve each member footprint in canvas coordinates. Take the minimum left and top and maximum right and bottom across the whole group. Compare that union with the declared usable region, not with a bounding box that includes the host itself.
2. Measure four signed distances: group left minus region left, group top minus region top, region right minus group right, and region bottom minus group bottom. Negative clearance indicates overflow. Measure the spaces between items separately.
3. Compare the start and end distances against the intended balance or against each declared per-edge target. Report the host, member IDs, measured and expected distances, and the difference. Use the project's spacing tolerance where defined. A placement may fail this check even when the item gaps and all pair-wise alignment checks pass.
4. After moving or resizing the group, rerender the wireframe and compare with the approved concept. Check that member spacing, content alignment and adjacent regions were preserved.

| Group | Usable region and footprint |
| --- | --- |
| Bottom navigation | Interior of the dock. Measure the outer edges of all tab bodies as a group and verify its top and bottom insets. Test the selection marker independently. |
| Player actions | Interior of the tinted action tray. Include the icons and any labels below the individual buttons when determining group height. |
| Mission list | List area between the header and footer action, with the intended side insets. Include each row's task label, progress, reward, and action control. Check dividers and gaps separately from the list's outer margins. |

## Verify the assembled pixels

Compare the actual rendered boundary and optical weight against the approved image. Transparent gutters, painted frames, icon shapes, and label ink can change visible spacing even when rectangle measurements agree. Confirm the stable footprint and adjacent clearance with markers absent and present. Record a blocking issue if group spacing materially differs from the approved composition or the necessary evidence is absent.

A future mechanical check should support explicitly identified item footprints and a host-relative usable region. Test a translated row with identical item gaps, asymmetric approved margins, a list with header/footer reservations, hidden versus visible badges, and a centered but underfilled group.
