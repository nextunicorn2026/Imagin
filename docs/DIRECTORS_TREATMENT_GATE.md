# Director's Treatment Gate

Use this before touching the Imagine.Art workflow canvas. The campaign should be designed as a film first, then executed as a workflow.

The canvas is not the place to discover the concept. It is the place to execute a nearly deterministic edit plan.

Before this gate, apply `docs/CREATIVE_DIRECTION_GATE.md`. The treatment must execute a selected creative spine, not generic luxury taste language.

For campaign work with subagent support, also apply `docs/ADVERSARIAL_SWARM_PROTOCOL.md`. The treatment critic must pass before canvas work.

## Hard Gate

Do not create, paste, or launch workflow nodes until the active workspace contains a director's treatment with:

- campaign thesis
- selected creative spine and rejected-premise notes
- direction DNA from `docs/REFERENCE_ANALYSIS_METHOD.md`
- controlled flaw
- aesthetic refusals
- audience and platform
- dominant campaign grammar
- visual world
- casting/model/styling continuity
- identity lock plan from `docs/IDENTITY_LOCKS_AND_RUN_BUDGETS.md`
- material and production design system
- color and lighting system
- music direction and rough beat map
- shot-by-shot timeline
- stillframe anchor plan
- director's-notes storyboard plan for complex shots
- Seedance 2 multi-shot node plan
- edit assembly plan
- QC rejection criteria
- final memory image
- directional diversity table from `docs/DIRECTIONAL_DIVERSITY_GATE.md`
- director's-eye contact sheet review requirement from `docs/DIRECTORS_EYE_GATE.md`

If the user gives a vague prompt, apply `docs/VAGUE_PROMPT_RESCUE.md` first, then write the treatment from that expanded direction.

## Shot Justification

Every planned shot must justify its place in the edit. For each shot, document:

- timeline range
- visual job
- why it belongs in the film
- shot size and lens feel
- camera movement
- subject/product/environment action
- source still or reference role
- director's-notes board role when camera choreography is complex
- Seedance 2 prompt role
- transition in and transition out
- music or beat relationship
- artifact risks and simplifications
- aesthetic refusals carried into the shot
- controlled flaw carried into the shot, if applicable

Delete or merge any shot that has the same job, same shot size, same movement, and same subject behavior as another shot.

Apply `docs/DIRECTIONAL_DIVERSITY_GATE.md` before still generation. If the shot ladder or approved anchor contact sheet reads as the same subject in the same location with the same pose language, revise the concept before spending motion credits.

After still anchors are generated, apply `docs/DIRECTORS_EYE_GATE.md`. Do not ask Seedance to invent the performance, blocking, and editorial contrast missing from weak anchors.

## Near-Deterministic Edit Plan

Before generation, define the edit enough that the final assembly is mostly mechanical:

- exact target duration
- ordered shot list
- intended cut points
- major music hits
- transition logic
- crop and framing rules
- caption/type policy, including `no text` when requested
- explicit ending type: `story-memory hold`, `deterministic end-card`, or `hybrid product closeout`
- final 8-second payoff plan with a sequence of beats, not only a final-frame description
- final 3-second hold/action plan, including what changes immediately before the last frame
- b-roll/detail insert locations
- final hold duration
- minimum motion coverage, local export verification, and audio completion requirements from `docs/MOTION_COVERAGE_AND_EXPORT_GATE.md`

If the user did not specify duration, set the target duration to `30s` and choose the shot count from the selected edit form. Use 8-12 shots when the treatment needs a conventional cutdown; use fewer shots when the selected form is single-take, deadpan tableau, sound-led, or procedural proof and the choice is justified.

Generation can change selects, but it should not change the whole edit shape unless QC proves the treatment failed.

## Ending Payoff Plan

The final memory image must be earned by the preceding motion. A treatment cannot rely on a vague exit, walkaway, door open, or beauty hold to carry the ending unless the product/category outcome and status shift are visible in the frame.

Before generation, document:

- the last new visual event before the hold
- the product's exact final job
- which treatment elements must be visible in the last frame
- what the viewer should remember in one sentence
- what would make the ending `needs revision`

Reject or revise the treatment when the last 8 seconds only restate earlier shots, when the status shift is only a new location, or when the final memory image requires production notes to understand. If the final image depends on visible evidence, such as lint, clean fabric, residue, reset, or result proof, that evidence must be planned at thumbnail size and full-resolution review.

## Seedance Planning

Plan Seedance 2 at the clip level before building nodes.

For a 30-second fashion/luxury campaign, prefer:

- 2-4 Seedance 2 multi-shot campaign nodes covering the full edit in planned blocks, plus short dedicated b-roll/detail nodes only when editorially justified
- each Seedance 2 node should use the longest useful available duration for the creative job, up to the live model maximum; 15s nodes are appropriate when one continuous multi-shot phrase improves continuity, mood, or editorial progression
- each Seedance 2 node needs broad internal phases, one hero event per phase, and clear reference roles

For an explicitly 10-second fashion/luxury cutdown, prefer:

- one primary 10-second multi-shot Seedance 2 campaign node with about four broad phases, or
- two 5-second multi-shot Seedance 2 nodes when continuity or risk control needs separation, plus short dedicated b-roll/detail nodes only when editorially justified

Do not plan five isolated one-shot video nodes by default. Use separate motion nodes only when the edit, risk profile, or reference roles require separation.

## Sound-First and Single-Take Treatments

If the selected premise is sound-first, the treatment must place the Music Studio prompt and beat ladder before the shot ladder. The cut points, holds, reveals, and final memory image should answer the audio, not the other way around.

If the selected premise is a single take, write one continuous camera path with blocking, phase ladder, final hold, and failure criteria. A single-take treatment may use one 10-15s Seedance 2 node for short campaigns or a small number of continuous phrases for longer campaigns. Do not add b-roll inserts just because the default campaign ladder expects them.

## Director's Notes Boards

For complicated motion, apply `docs/DIRECTORS_NOTES_STORYBOARDS.md` before Seedance 2 prompting. Use GPT Image 2 to create annotated camera-movement boards with numbered phases, camera arrows, subject/product arrows, phase blocks, shot-size notes, and sequence notes.

The treatment must identify which shots or Seedance 2 nodes need these boards and what each board controls. A director's-notes board should guide motion choreography and phase order; it should not replace identity, product-truth, or final hero still anchors.

## Workflow Translation

After the treatment passes, translate it into the workflow:

- locked identity/product/garment references are created or imported before dependent shot anchors
- every dependent still or motion node that contains the recurring subject has visible edges from the lock reference
- one row per shot or Seedance clip plan
- one column per production stage
- stillframe anchors generated in batches
- approved anchors selected before motion
- GPT Image 2 director's-notes boards created for complex motion before Seedance 2
- Seedance 2 nodes created from the approved multi-shot plan
- edit/QC/export notes matching the treatment

The pasted workflow should visually match the treatment. If a human cannot map the canvas back to the shot plan, the workflow is not ready.
