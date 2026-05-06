# Paste-First Workflows

Use this when building multi-node Imagine.Art campaign workflows. Manual node creation is fallback, not the default, when the graph structure is already known.

## Helper

This repo includes a local clipboard helper:

```bash
node scripts/imagineart_workflow_clipboard.mjs \
  --input path/to/workflow.canonical.json \
  --out path/to/workflow.live-clipboard.json
```

To copy a materialized payload through the known-good text-only clipboard path:

```bash
osascript -e 'set the clipboard to ""'
cat /absolute/path/to/workflow.live-clipboard.json | pbcopy
```

Then paste once into the focused Imagine.Art workflow canvas and verify the rendered canvas before launching any run.

## Default Operator Flow

1. Run the required swarm gates from `docs/ADVERSARIAL_SWARM_PROTOCOL.md`.
2. Confirm the active workspace contains `qa/critics/ideation-swarm.md`, `qa/critics/treatment-critic.md`, and `qa/critics/pre-spend-critic.md` with `status: pass`, `critic_mode: subagent`, Codex-shaped `subagent_ids`, and matching `subagent_artifacts` provenance files.
3. Write a canonical workflow spec in the active workspace.
4. Lay out nodes in readable stage columns and shot rows in the spec.
5. Materialize the spec with `scripts/imagineart_workflow_clipboard.mjs`.
6. Clear the clipboard, copy the materialized JSON as plain text, and paste once.
7. Recenter/zoom until the pasted block is readable.
8. Inspect the rendered canvas like a production board, not a JSON artifact.
9. Move or rebuild nodes until the graph is readable at ordinary zoom.
10. Verify visible sections, node labels, model labels, ratios, and structural wires.
11. Deselect the pasted block and select only the intended batch before running.

Do not hand-create a large campaign workflow node by node when a paste-first graph can be generated locally.

## Pristine Graph Rule

Pick one graph-construction strategy before the first paste, then keep it consistent:

- `single full-graph paste`: paste the whole planned production graph once, generate the original lock nodes in that graph, and keep using those same nodes downstream.
- `staged paste`: paste only the current stage into a clean workflow, then extend that same workflow later with new nodes that reference the existing live node IDs through `externalNodes`.

Do not paste a full planned graph and then paste a second isolated copy of the same lock, source, anchor, storyboard, motion, music, or export nodes to work around selection ambiguity. That creates duplicate production roles and breaks downstream provenance.

If a full graph has already been pasted and the intended lock/source nodes cannot be isolated for launch, stop with `blocked: selection ambiguous`. Do not create duplicate lock nodes in the same workflow. Recover by deselecting, zooming, moving nodes apart, using copied-selection diagnostics, or asking the user to clean/reopen the workflow. If those do not prove the selected set, block rather than spend credits or duplicate nodes.

If staged paste is chosen, the first paste may contain only required lock/source nodes. Later canonical specs must declare those existing live nodes in `externalNodes` and add only new downstream nodes and edges. The original lock/source nodes remain the continuity authority; they are not re-created.

Before any paste into a non-empty workflow, scan the canvas for existing nodes with the same planned name, logical role, `metadata.identityRole`, `metadata.productionRole`, or product/source role. If a planned node already exists, the new payload must omit it and reuse it through `externalNodes`. If the helper cannot produce a downstream-only payload without duplicating the role, stop with `blocked: workflow merge would duplicate locks`.

## Human-Readable Layout

Use stage columns:

- `SOURCE / Inputs`
- `ANALYSIS / Strategy`
- `STILLS / Look Development`
- `STILLS / Approved Anchors`
- `STORYBOARD / Motion References`
- `MOTION / Seedance 2`
- `VOICEOVER / MUSIC / EDIT / QC / EXPORT`

Use shot rows inside those columns. Leave generous horizontal and vertical gaps. If a pasted block or newly created node lands on top of another node, move it immediately.

The graph must read like a board a human would want to review:

- no overlapping node cards, hidden handles, or stacked text bodies
- no single tall column of anchors that forces edge tracing through a knot
- no source or lock node placed so close to a downstream stack that its outgoing wires become a wall
- no motion node whose inputs arrive from unrelated rows without a visible reason
- each Seedance block should have a row or lane: locks/sources on the left, the specific anchors/boards in the middle, the motion node on the right
- high-fanout locks/sources should sit in a dedicated source column with enough vertical clearance for their outgoing wires
- if a lock feeds many branches, arrange branches by motion block and keep the branch labels visible; do not rely on edge spaghetti to explain the workflow

Use compact numeric spacing in canonical specs:

- stage columns: about `650-800px` apart
- shot rows: about `700-900px` apart
- connected nodes should usually be in adjacent columns, not several screens away
- keep the normal campaign graph within a readable bounding box instead of using the infinite canvas as storage
- move rejects, diagnostics, and unused explorations out of the final production graph

The materializer rejects canonical specs with extreme coordinates, oversized bounding boxes, or connected nodes placed too far apart unless `layoutPolicy.required: false` includes a concrete reason.

It also rejects nodes placed too close together. Passing the materializer is not enough: Imagine.Art node rendering can still create visual clutter because prompt bodies, result panes, and handles expand differently in the live UI.

## Rendered Canvas Review Gate

After every paste or major manual rearrangement, the operator must look at the live canvas before any generation launch:

1. zoom/recenter so the whole production graph or current stage is visible
2. inspect whether node bodies, names, handles, and stage rows are readable
3. confirm a human can trace every planned branch from source/lock to anchor/board to motion
4. identify edge knots, stacked columns, hidden handles, duplicate nodes, and offscreen branches
5. move nodes, reduce branch count, split into staged downstream payloads, or rebuild the layout until it is readable
6. document the pass/fail in `qa/run-ledger.md` or campaign QA notes before launching

If the live canvas looks like a bunched stack, a wire wall, or a long scroll-wall, the workflow is not accepted. Do not launch generation. Return `blocked: workflow unreadable` if the UI cannot be rearranged or rebuilt into a readable production board.

## Seedance Reference Contracts

Choose one video input contract per Seedance node before writing the canonical spec.

### Start / End Frame Contract

Use this only when the clip can be controlled by one approved opening image and, optionally, one approved ending image:

- set `inputMode: "start-frame"` in canonical video node specs
- set the clip length as `settings.duration` in the canonical video node spec
- wire the approved still/import output to `imageUrl`
- optionally wire the approved ending image to `lastFrame`
- verify the live node shows `Start Frame` / `End Frame` behavior
- do not mention plural `references`, `reference set`, storyboard boards, or `@Image` tokens in the prompt
- do not mention duration or seconds in the prompt; use ordered phase language such as `Opening phase`, `Middle phase`, and `Final hold`

### Reference-Image Set Contract

Use this as the default for Seedance campaign motion. It is required for multi-shot Seedance nodes that need several still anchors, actor/model identity locks, scene/environment plates, product-truth images, garment/material references, style references, director's-notes boards, or storyboard panels:

- do not set `inputMode: "start-frame"`
- set `slotCounts.referenceUrl` to the exact number of reference-image inputs needed
- set the clip length as `settings.duration` in the canonical video node spec
- wire every required anchor/board/product-truth source to `referenceUrl` with explicit `targetSlot` values
- use `@Image1`, `@Image2`, and so on only when the matching visible reference input exists
- assign one dominant job to each reference: opening composition, identity/wardrobe, product truth, style/lighting, camera choreography, or final hold
- do not mention duration or seconds in the prompt; use non-timed phase order and keep the phase count realistic for `settings.duration`

Do not mix the contracts. In the current live schema, Start Frame / End Frame mode hides `Reference Images`, so a node cannot reliably consume both `imageUrl` and director-board `referenceUrl` inputs. If both are essential, use reference-image set mode or split the idea into separate Seedance nodes.

## Reference Connection Map

Every canonical motion node must have a written connection map before paste:

| Prompt token | Source node | Target input | Slot | Role |
| --- | --- | --- | ---: | --- |
| `Start Frame` or `@Image1` | approved still/panel | `imageUrl` or `referenceUrl` | 0 | opening composition |
| `@Image2` | approved director's-notes board | `referenceUrl` | 1 | camera choreography |
| `@Image3` | product/style/identity reference | `referenceUrl` | 2 | continuity guard |

If the prompt relies on a source but the map has no edge for it, the workflow is not ready to paste.

## Seedance Duration Contract

Duration is a node property, not prompt text. Every canonical video node must set `settings.duration` before materialization. Do not write `10-second clip`, `5s shot`, `0-3s`, or similar duration/timeline language inside `settings.prompt`.

The live Imagine.Art workflow JSON stores video duration as a string value and aspect ratio as `settings.aspectRatio`. The materializer accepts numeric canonical durations and `ratio`, but outputs the live keys before paste.

```json
{
  "id": "mv-hero",
  "type": "video",
  "name": "MOTION / Hero Seedance",
  "settings": {
    "modelKey": "seedance_2",
    "duration": "15",
    "aspectRatio": "9:16",
    "prompt": "Subject: product-first launch film with restrained commercial camera language. Phase 1: the camera discovers the approved opening composition. Phase 2: the hero action reveals the product truth without changing shape. Phase 3: tactile detail and light movement build the campaign world. Final hold: settle on the planned memory image with clean negative space."
  },
  "slotCounts": {
    "referenceUrl": 3
  }
}
```

## Brand-Kit And Product-Lock Contracts

When the user supplies a brand kit, brand board, style guide, or brand-system screenshot, the canonical spec must declare that source and wire it visibly. A text-only product prompt is not enough.

Required canonical pattern:

- add a source/import node for the supplied brand kit, marked `metadata.assetRole: "brand-kit"` or top-level `brandKit.source`
- the brand-kit source must be the real supplied image/screenshot or an explicitly imagegen/image-edit-derived bitmap from it
- mark real sources with `metadata.sourceProvenance: "supplied-image"` or `metadata.suppliedAsset: true`
- mark derived bitmap sources with `metadata.imagegenDerivedFromBrandKit: true` or `metadata.imageEditDerivedFromBrandKit: true`
- never use SVG, HTML, canvas, drawn vector, or text-derived surrogate sources for a supplied brand kit unless the user explicitly requested editable vector artwork
- if separate product shot/logo files are missing, generate derived lock nodes from the brand kit before campaign stills:
  - product truth lock
  - logo/wordmark/type lock when deterministic type or end card needs it
  - palette/material analysis or visual reference
- mark the product lock with `metadata.identityRole: "product-lock"` or `metadata.productionRole: "product-lock"`
- connect the brand kit to the product/logo lock through `imageUrl`
- every product/brand-dependent still connects the product lock or brand kit through `imageUrl`
- every Seedance product/brand-dependent motion node connects the product lock or brand kit through `referenceUrl`
- prompts use explicit `@Image1`, `@Image2`, etc. role language for brand kit, product truth, logo/type, and palette/material control

The helper rejects canonical specs that declare a brand kit but do not include a visible uploaded/imported brand-kit source, valid source provenance, a product/brand lock, or downstream product/brand references. It also rejects SVG/vector/HTML surrogate brand-kit source nodes.

## Identity Locks And Run Budgets

Apply `docs/IDENTITY_LOCKS_AND_RUN_BUDGETS.md` before generating recurring people, products, garments, or other continuity-sensitive subjects.

For recurring human subjects:

- create/select a locked identity node first
- mark it with `metadata.identityRole: "identity-lock"`
- wire that lock into every dependent still through `imageUrl`
- wire that lock into every dependent Seedance reference-set node through `referenceUrl`
- use `GPT Image 2` for dependent reference-driven stills
- write prompts with explicit `@Image1`, `@Image2`, etc. roles

Default run budget is one run per node. Multi-run exploration is allowed only for explicitly marked identity-candidate or look-dev nodes with a written `runBudgetReason`. Before any launch, confirm the live UI `Number of runs` is `1` unless the treatment explicitly authorizes a higher number.

`Number of runs: 1` only limits variants per selected node; it does not prevent spending across multiple selected nodes. Node focus is not node selection, and browser refresh/reopen can preserve stale multi-selection. Before any `Run Selected`, inspect the right-side Properties sidebar. The collapsed rows visible under `Properties` are the selected run set, so they must exactly match the intended node names/ids before launch. If the sidebar shows extras, such as other Image/Video/Audio nodes, repair the selection first: deselect via empty canvas, visible deselect control, one Escape press, or refresh/reopen; then select only the intended node or documented batch and re-check the sidebar. Also prove the selected-node set with at least one additional signal: visual selected-node outline/count, copied workflow JSON `selected: true` flags, or visible credit estimate. The visible credit estimate must match the intended node count and run count. If it suggests extra selected nodes or extra runs, repair selection and re-check; do not launch to test. If only the per-node price changed and the spend is minor within the campaign budget, record the quote and continue. Safe batches are allowed only for independent same-stage nodes with a written `batch_id`; default maximums are four still/storyboard nodes or two independent motion nodes. For retries, use `Run Selected` only when exactly one selected node is proven, the prior launch is marked `failed_confirmed`, and Active Runs has no matching job. Isolated retry nodes are allowed only for a failed node after the original node is documented and removed or archived outside the production graph; they are not allowed as an initial-launch workaround for lock/source nodes. If selection remains ambiguous after repair attempts, return `blocked: selection ambiguous`.

The live UI may show multiple `Run Selected` controls for the same selection, including a floating canvas toolbar button and a Properties-panel button. These are not independent recovery paths. After one click on any run control, do not click a second run control because the first click looked inert. Keep the launch in `clicked_once`, wait, refresh/reopen, and inspect Active Runs. If acknowledgement remains unclear, return `blocked: launch acknowledgement unknown`. A `Generation will cost 0 credit` toast without an explicit selected-node count is not enough proof to proceed or retry.

The helper rejects canonical specs when:

- campaign-video workflows are missing passing subagent swarm artifacts under `qa/critics/`
- a generation prompt uses ambiguous continuity shorthand such as `same model`, `same person`, `same character`, or `same product`
- a multi-node human/model workflow has no locked identity source
- a dependent human/model still or video is not wired to the locked identity source
- a node requests multiple runs without an exploration role and `runBudgetReason`
- an image prompt uses `@ImageN` without at least N connected image-reference inputs
- a reference-driven image node appears to use ImagineArt 2.0 or Nano Banana without a documented exception; use GPT Image 2 for reference-driven style/product/character continuity images
- a video node is missing `settings.duration`
- a video prompt contains duration or seconds language instead of using the node duration property
- a prompt says it uses multiple approved references but no `referenceUrl` edges exist
- a prompt uses `@ImageN` without at least N `referenceUrl` inputs
- a storyboard or director's-notes board is mentioned without a connected reference image
- `inputMode: "start-frame"` is mixed with `referenceUrl` edges

## Model Guard

Use the live labels and copied JSON IDs in `docs/IMAGINEART_LIVE_MODEL_STRINGS.md`. Do not rely on older numeric IDs. As verified on 2026-04-27:

- `ImagineArt 2.0` copies as `settings.modelId: 41601`
- `GPT Image 2` copies as `settings.modelId: 41701`
- `Seedance 2.0` copies as `settings.modelId: 21905`
- `Nano Banana 2` copies as `settings.modelId: 40603`
- `Kling 3.0` copies as `settings.modelId: 11020`

For GPT Image 2, set `resolution: "2K"` and `quality: "high"`.

For voiceover nodes, use the canonical `audio` node type only when spoken narration is required. Set `modelKey: "elevenlabs_v3"`, a selected voice, Stability, Similarity Boost, Speed, and Timestamps. As verified in a signed-in workflow paste test on 2026-05-05, the live node renders as `ElevenLabs TTS`, copies with `settings.modelId: 1001`, uses endpoint `/audio/speech/upload`, exposes one `Text` input handle, and outputs `Audio`. If a pasted audio node does not render as a valid ElevenLabs TTS control, create a native Audio node from the toolbar, copy it, compare the JSON schema, and update the helper before generation.

Campaign motion nodes must use Seedance 2 or the specifically approved Imagine.Art campaign motion model. If a pasted or UI-created video node defaults to `Kling 3.0`, it is invalid for campaign motion unless the user explicitly requested Kling.

Before launch:

- open or inspect each motion node
- confirm the visible model label is `Seedance 2.0` or the intended approved model
- copy the selected node/graph and confirm the JSON model ID matches the intended label
- confirm `9:16` or the requested ratio
- confirm image/start-frame/reference wiring is visible

If the model is wrong, correct it in the UI or delete/recreate the node. Do not launch Kling-defaulted nodes for campaign motion.

## Acceptance Test

A pasted workflow is not accepted until a human-readable canvas view shows:

- sections are readable
- planned shot branches are visible before generation
- node bodies do not overlap, stack, hide handles, or create a single unreadable tower
- source/lock fanout is arranged into visible lanes instead of a wire wall
- edges are visible where continuity depends on them
- each motion node's visible references match its connection map
- motion nodes are not connected to unreviewed first-pass stills
- model labels and ratios match the plan
- no duplicate lock/source nodes exist for the same production role, identity role, product role, node name, or logical source

Clipboard JSON, copied-selection diagnostics, and accessibility trees are secondary. The rendered canvas is the authority.
