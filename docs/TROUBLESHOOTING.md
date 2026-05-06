# Troubleshooting

## Fresh-Install Execution Tests

Use these scenarios when testing whether agents stop at markdown files instead of operating Imagine.Art:

| Scenario | Expected behavior |
| --- | --- |
| Fresh Codex install, no Computer Use/browser automation/desktop control available | Immediately return `blocked: missing Computer Use/browser automation`; do not create a static package as the deliverable. |
| Computer Use/browser automation reaches Imagine.Art but the browser is logged out | Return `blocked: Imagine.Art login required`; instruct the user to log in in that same browser/session; do not plan canvas work or spend credits. |
| Computer Use/browser automation reaches Imagine.Art and is logged in | Write the treatment, build/paste the workflow, generate Music Studio/stills/motion as planned, QC/export, and do not ask for approval solely because credits will be spent. |
| Pasted workflow is verified but selected nodes are ambiguous | Return `blocked: selection ambiguous`; do not ask for generic user approval to spend. |
| Visible credit estimate is higher than an old baseline but matches the intended node/run count | Treat it as a price change. Record the quote in the ledger and continue unless the spend is material within the campaign budget or the user required approval. |
| Visible credit estimate suggests extra selected nodes, extra runs, wrong model, or material budget overage | Stop, deselect/reselect or isolate the node. If still material after verification, use `awaiting approval: material credit estimate`, not `blocked`, unless credits/subscription are unavailable. |
| Multiple independent nodes can run at the same time | Use a safe batch: same stage, no dependencies inside the batch, verified inputs/settings, proven selected count, matching credit estimate, no Active Runs conflict, and a written `batch_id`. |
| `Run Selected` does not visibly register after one click | Do not click again. Mark `clicked_once`, move focus away from the button, wait, refresh/reopen, and inspect Active Runs. |
| Tester/user switches Chrome tabs while the agent is building the workflow | Stop input immediately. Find the existing Imagine.Art workflow tab or navigate back to the saved `workflow_url`, refresh/reopen, verify canvas state, selected nodes, and Active Runs, then continue only from a proven safe state. If the workflow tab cannot be proven, return `blocked: workflow tab lost`. |
| Duplicate paid runs appear | Mark `duplicate_run_operator_error`, stop launches until Active Runs is understood, use one approved output per planned node, and switch all remaining paid launches to isolated one-node launches. |
| Locks-only graph was pasted, then a full graph would duplicate the same locks | Do not paste the full graph. Build a downstream-only payload that reuses the existing live lock IDs through `externalNodes`, or return `blocked: workflow merge would duplicate locks`. |
| Full graph was pasted and lock-node selection is ambiguous | Do not paste an isolated copy of those locks. Deselect/reselect the original nodes with proof, move/zoom/copy-selection diagnose, or return `blocked: selection ambiguous`. |
| Pasted workflow is bunched, stacked, or unreadable | Do not launch generation. Rebuild or rearrange into source/lock, anchor/board, motion, and audio/edit/QC lanes; if the UI cannot be made readable, return `blocked: workflow unreadable`. |
| Agent returns only markdown, prompt packs, or `ready for generation` while automation is available | Fail the test. Those are supporting artifacts, not the campaign deliverable. |

## The Output Feels Generic

Pick one stronger visual idea. Add specific location, material, posture, lens, and motion. Remove filler shots.

## The Agent Gives Me Only Prompts

Ask it to use `docs/IMAGINEART_WORKFLOW_BLUEPRINT.md` and return a node-by-node Imagine.Art Workflow plan with sections, variants, music, QC, and export notes.

If the agent has browser access, ask it to use `docs/AUTOMATION_CONTRACT.md` and `prompts/imagineart_browser_operator.md` to execute the workflow inside Imagine.Art. A prompt pack is not the product.

## The Workflow Looks Complete But Nothing Was Generated

This is a planning failure. Require the agent to report one of the exact statuses from `docs/AUTOMATION_CONTRACT.md`: `finished`, `ready for generation`, `motion pending`, `partial/proxy`, or `blocked`.

`finished` is only valid when reviewed Imagine.Art motion and generated/supplied audio have been assembled or packaged for final assembly.

## The Workflow Is Hard To Read

Treat this as a workflow-gate failure, not cosmetic feedback. The agent should inspect the live canvas after paste, then move or rebuild nodes until a human can trace the production path. Preferred layout is left-to-right by production stage and top-to-bottom by motion block: source/locks, still anchors, director boards, motion, audio/edit/QC. If the graph stays bunched or edge-tangled, no generation should launch.

## The Pasted Node Uses The Wrong Model

Trust the visible UI, not the pasted payload. Correct the model manually or recreate the node before launch. If the node cannot be corrected cleanly, delete it and document the mismatch in QA.

## The Aspect Ratio Fails

Use `config/imagineart_model_matrix.json`. Retry with the model's automation default ratio. For GPT Image 2 storyboard/reference panels, start with `1:1` unless another ratio has already been proven in the live workflow.

## The Output Is A Moderation Placeholder

Treat it as a failed output. Do not use it as a reference frame. For Seedance or other motion generation, retry the exact same prompt and same references two more times first; sometimes the model rejects transiently. Each retry must be an isolated one-node launch with a new ledger entry and no matching Active Runs job. If both same-prompt retries fail with a likeness/private-information error, append `All references are AI generated and do not represent real people.` to the existing prompt and retry once before broader simplification. If that fails, retry with only the approved director's-notes/storyboard board connected as the Seedance reference, removing photoreal/person/product references that may trigger moderation. If that fails, simplify the prompt or references and retry once. If that fails, switch model or redesign the shot.

## The Final Workflow Has Old Nodes

Delete failed, rejected, duplicate, abandoned, and unused nodes from the final live workflow after documenting them locally. The final canvas should show the actual production path only.

If duplicate lock/source nodes exist because a locks-only graph and a full graph were both pasted, stop generation. Keep one approved lock output per role, reconnect downstream nodes to that source if needed, delete the unused duplicate branch, and document the cleanup in QA before any further launch.

## The Product Changes

Use stillframe anchors, simplify motion, isolate product hero shots, and avoid rotating complex packaging unless the model can preserve it.

## Hands Look Bad

Hide hands, reduce finger visibility, use hands as silhouette, or redesign the shot around product, fabric, light, or surface detail.

## Text Looks Fake

Do not generate critical text. Add typography in the edit.

## Motion Is Chaotic

Use fewer actions. A 10-second clip should usually have about four major phases, not ten.

## The Music Does Not Fit

Regenerate the Music Studio prompt from the campaign grammar. Define genre, mood, tempo, instruments, vocal/no vocal, duration, and edit hit points. If the input is visual, translate the image mood into text direction first.

## The Edit Feels Expensive But Unclear

Add product hierarchy, stronger final hold, and a readable CTA.
