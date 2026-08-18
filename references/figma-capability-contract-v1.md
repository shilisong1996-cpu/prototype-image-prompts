# Figma Capability Contract v1

Use this contract only after a user-approved visual draft requires an editable Figma file or an interactive demonstration. Prompt-only and static-visual delivery has no Figma dependency.

## Preflight

Before creating or editing anything, determine the actual capabilities of the current client. Tool names vary by AI product; verify the capability, not the name.

| Capability | Required when | Evidence of availability |
| --- | --- | --- |
| Target access | Always | An existing file can be opened with write permission, or a new design file can be created in the intended workspace. |
| Native-node writing | Always | The client can create/edit text, frames, shapes, components and images as editable Figma nodes. |
| SVG import | An icon is needed | The client can add a supplied SVG as a vector node, or can reuse an existing design-system icon component. |
| Inspection/capture | Always | The client can inspect the written Frames or capture a current screenshot/export for visual verification. |
| Interaction linking | The agreed scope includes a clickable path | The client can link prototype hotspots and verify destination/return paths. |

On Codex, load the current Figma instructions for the capability actually used: `figma-use` for Figma operations, `figma-create-new-file` before a new file, and `figma-generate-design` for page-to-Figma generation. On another client, use its native Figma connector only when it meets the same table.

## Decision table

| User decision | Preflight result | Required outcome |
| --- | --- | --- |
| Figma not required | Not run | End with accepted visuals and prompt package. Never probe or create Figma merely to complete a workflow. |
| Figma required | All applicable capabilities available | Write the editable prototype and complete the two recorded verification rounds. |
| Figma required | Any applicable capability unavailable or unknown | Do not claim a Figma delivery. Record `status: blocked`, the missing capability and its check evidence; then ask the user whether to connect an eligible Figma provider or stop at a Figma handoff package. |

Do not substitute a screenshot, flattened image, or guessed file URL for an unavailable native-node capability.

## Figma handoff package

When an explicit Figma request is blocked and the user chooses a handoff package, deliver a portable package with:

1. accepted visual assets and their source/crop/re-generation notes;
2. one Frame specification per page: locked initial width and height, allowed over-height rule, grid, component hierarchy, text and image references;
3. SVG/icon inventory with sources and target size;
4. component/token list: colors, typography, spacing, radius, elevation and states;
5. interaction map: start Frame, clickable controls, target Frame, return/close behavior; and
6. verification checklist plus unresolved Figma-only work.

This package is an explicit handoff artifact, not an editable prototype and not evidence that Figma verification happened.

## Delivery receipt

Record a compact `figma_delivery/v1` receipt in the final output or workflow event:

```json
{
  "format": "figma_delivery/v1",
  "decision": "required",
  "status": "delivered",
  "provider": "current-client Figma connector",
  "capabilities": ["target_access", "native_node_writing", "svg_import", "inspection", "interaction_linking"],
  "file_ref": "https://www.figma.com/design/...",
  "verification_refs": ["frame-01-round-1.png", "frame-01-round-2.png"]
}
```

Use `status: blocked` with `missing_capabilities` and `blocker` instead of `file_ref` when preflight fails. Never include credentials, workspace IDs not supplied for delivery, or a fabricated Figma URL.
