# Autonomous Conversational Workflow

Use this workflow when the agent should progress without asking the user to open the Electron/browser app.

## 1. Establish The Session

Before starting an autonomous session, verify that the target project has an approved creative
direction brief. If it is missing or unapproved, do not start a generation session; return the
direction intake/proposal and wait for confirmation. `--approval major_changes` is not a
substitute for this pre-generation gate.

For new screens and redesigns, show the full-screen concept after direction approval. Wait for explicit approval of the exact image before making its wireframe. Record the image and any constraints the user added. An already approved, unchanged concept can go straight to structure.

Start a bounded session and retain the returned `sessionId`:

```sh
npm run agent:session -- start /path/to/creative [screen-id] \
  --mode autonomous --max-iterations 5 --approval major_changes
```

Use `hybrid` instead of `autonomous` when the user will finish in the app. Approval policies:

- `major_changes`: ask before changing world direction, screen structure, or layout coordinates.
- `every_iteration`: ask after every assembled-screen review.
- `completion_only`: proceed through targeted visual changes and report at completion.

## 2. Gate Structure Before Generation

Prepare the [screen-specific checklist](review-gates.md#create-the-screens-checklist-before-the-first-wireframe) before drawing the wireframe. Then run:

```sh
npm run validate:project -- /path/to/creative [screen-id]
npm run structure:preview -- /path/to/creative [screen-id] --out /tmp/structure.svg
```

Complete the separate [wireframe review and correction loop](wireframe-review-checklist.md) before asset handoff. Its default budget is five inspections total and does not consume the assembled-screen session budget. Record each part's role, shape, anchor or position, visual prominence, and text or decoration constraints in the inventory and material spec. Hand off those requirements with the asset. Fix missing parts, changed semantics, and failing checks before generating raster assets.

## 3. Generate Through The Shared Contract

Create the handoff:

```sh
npm run imagegen:handoff -- /path/to/creative [screen-id]
```

Read the emitted job JSON. For each asset, use the installed `imagegen` Skill with `generationContract.inputImages`, `change`, `preserve`, transparency plan, and acceptance checks. Save the inspected raster exactly to `outputPath`. After all outputs are present:

```sh
npm run imagegen:handoff -- /path/to/creative [screen-id] --adopt
```

Track adoption per asset or dependent asset family. Reject the failed candidate and continue generation and review for unaffected assets. Try a targeted regeneration or a valid native-pixel construction for the affected family. Inspect already available parts in a clearly marked internal assembly if that helps diagnose layout; leave required missing assets unresolved. Hold only the dependent work and the completed-preview decision while a required asset is missing. If the generation path cannot honor the required dimensions after targeted attempts, report the evidence and ask for a project policy decision when the remaining routes require an exception.

## 4. Render And Inspect The Assembled Screen

Capture the first iteration:

```sh
npm run screen:snapshot -- /path/to/creative [screen-id] \
  --session SESSION_ID --iteration 1
```

Open the emitted `screen.png` with the environment's image viewer. Read the adjacent `snapshot.json`; `fallbackAssetIds` identifies placeholder-backed layers that must not be mistaken for generated art.

Review the approved concept, latest wireframe, and actual assembly side by side using the [screen review checklist](screen-review-checklist.md). Evaluate the mechanical results and the rendered image. For each finding, identify whether it starts in the wireframe, asset brief, produced raster, or final assembly. Record affected region and part IDs, visible evidence, required change, and what to preserve.

## 5. Record A Review

Write a small JSON file matching `schemas/agent-review.schema.json`. Use:

```json
{
  "iteration": 1,
  "decision": "continue",
  "summary": "The primary CTA needs stronger separation; the rest is stable.",
  "findings": [
    {
      "severity": "warn",
      "scope": "btn_primary",
      "message": "The CTA edge merges with its parent panel.",
      "action": "Increase edge contrast without changing geometry."
    }
  ],
  "preserve": ["layout coordinates", "accepted background", "runtime text slot"],
  "change": ["btn_primary edge contrast"],
  "nextActions": ["Regenerate btn_primary only"]
}
```

Record it:

```sh
npm run agent:session -- review /path/to/creative SESSION_ID \
  --iteration 1 --file /tmp/review.json
```

## 6. Iterate Minimally

For `continue`, fix findings at their source. Rebuild and validate the wireframe for structure or text-slot defects. Update the asset requirements for missing fidelity constraints. Keep accepted geometry and assets for raster-only changes. Stay within the approved composition and ask before a change that requires additional approval.

Generate only the named assets that need new pixels:

```sh
npm run imagegen:handoff -- /path/to/creative [screen-id] --assets btn_primary
```

Use the current asset as `edit_target`, preserve unaffected invariants, then adopt with the same target list:

```sh
npm run imagegen:handoff -- /path/to/creative [screen-id] --assets btn_primary --adopt
```

Capture and review the next iteration after adoption or a layout-only fix. The snapshot command requires the previous review before accepting another iteration. Under the normal first-preview flow, keep these passes internal. Show the first assembled result after this loop, or report a stop condition and the remaining findings when the review cannot pass within the budget.

Stop when:

- `decision` is `complete`;
- a major change requires user approval;
- `decision` is `needs_user`;
- the session reaches `maxIterations`;
- a project-wide generation or validation blocker leaves no independent review or repair work available.

Apply the [review gate decision rules](review-gates.md) before adopting assets or marking an assembled screen complete. Reaching the iteration limit with a blocker leaves the review incomplete. Report the final screenshot path, session ID, completed iterations, remaining warnings, and changed assets. Add recurring or newly confirmed user feedback to the project review checklist and promote transferable checks to the bundled skill when maintaining this repository.
