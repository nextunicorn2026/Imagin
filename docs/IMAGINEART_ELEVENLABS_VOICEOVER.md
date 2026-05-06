# Imagine.Art ElevenLabs Voiceover

Use this when a campaign actually needs spoken narration, dialogue, announcer copy, accessibility narration, or a voiced product demo. Do not add voiceover by default.

## Field Test Notes

Browser preflight on 2026-05-05 reached the public Imagine.Art Audio surface. A later signed-in workflow paste test on the same date verified the workflow node schema and canvas rendering, but generation/download was not launched.

The public Audio Studio modal exposed:

- mode: `Text to Speech`
- model: `ElevenLabs v3`
- script field: `Type your script...`
- default voice: `Roger`
- parameter: `Stability`, default `0.5`
- action: `Generate`

The workflow canvas `Audio` toolbar creates a node with:

- node type: `audio`
- visible model label: `ElevenLabs TTS`
- copied JSON model id: `1001`
- endpoint: `/audio/speech/upload`
- text input handle: `prompt`, label `Text`
- output handle: `audio`, label `Audio`
- default voice: `Roger`
- default Stability: `0.5`
- default Similarity Boost: `0.75`
- default Speed: `1`
- default Timestamps: off

Paste test result: a materialized audio node using that schema pasted successfully into a blank workflow and rendered as `Voice 2 / ElevenLabs TTS` with the script visible. An older guessed schema using `/audio/upload`, `modelName: "ElevenLabs v3"`, and separate `voice`/`stability` input handles failed with `Invalid JSON`.

Treat these as observed UI controls and a successful node-paste test, not a completed audio export test. Before final delivery, generate the take, download it, and verify the file with `ffprobe`.

## Use Rule

Default campaign audio is still an original Music Studio bed. Use ElevenLabs voiceover only when at least one of these is true:

- the user asks for narration, voiceover, spoken lines, founder/host copy, dialogue, explainer copy, demo narration, or accessibility narration
- the product category needs claims, setup, or a compliance-safe explanation that visuals and captions cannot carry alone
- the creative spine is sound-first and explicitly uses a spoken fragment as the hook
- the platform cut needs a short voice tag, mnemonic phrase, or spoken CTA

Do not use voiceover for luxury, fashion, beauty, fragrance, or cinematic mood work unless the brief or treatment justifies it. A weak voiceover usually flattens the film and makes the campaign feel generic.

## Script Standard

Write the voiceover after the director's treatment, not before the film idea exists.

The script must be short enough to breathe:

- 6s bumper: 8-14 words
- 10-15s social cut: 14-32 words
- 30s campaign: 45-75 words

Use one idea per sentence. Prefer concrete image-led lines over ad-speak. Avoid tutorial cadence, rhyming slogans, fake urgency, and overexplained benefit stacks.

Bad:

```text
Introducing the revolutionary solution designed to elevate your everyday lifestyle with premium quality and effortless performance.
```

Better:

```text
It does not ask for attention. It earns the room before the label turns.
```

## Voice Direction

Every voiceover plan must define:

- voice role: narrator, founder, overheard line, product voice, whispered tag, demo guide, legal/readout
- delivery: restrained, intimate, dry, documentary, precise, warm, deadpan, urgent, playful, or clinical
- pace: slow, conversational, clipped, breath-led, or energetic
- mic feel: close studio, clean commercial booth, documentary room, phone/radio texture, or whispered proximity
- pronunciation notes for brand/product names
- emotional ceiling: what the voice must not become
- silence windows where visuals or music must own the cut

Default workflow settings observed in Imagine.Art are `ElevenLabs TTS`, voice `Roger`, Stability `0.5`, Similarity Boost `0.75`, Speed `1`, and Timestamps off. Keep Stability near `0.45-0.6` for most commercial narration. Move lower only for more expressive performance; move higher only when the read must stay very controlled.

## Prompt Pattern

Use a paste-ready block:

```text
MODEL: ElevenLabs TTS
MODE: Text to Speech
VOICE: Roger
STABILITY: 0.5
SIMILARITY BOOST: 0.75
SPEED: 1
TIMESTAMPS: false

VOICE ROLE:
DELIVERY:
PACE:
MIC FEEL:
PRONUNCIATION:
EMOTIONAL CEILING:
SILENCE WINDOWS:

SCRIPT:
```

Do not ask for celebrity imitation, recognizable living-person mimicry, or copyrighted character voices. Use descriptive vocal direction instead.

## Workflow Use

When voiceover is required:

1. Create `script.md` in the campaign workspace with final spoken lines, pronunciation notes, intended time window, and silence windows.
2. Add a `VOICEOVER / ElevenLabs TTS` node or note in the workflow plan after treatment and before final edit assembly.
3. Generate the voiceover in Imagine.Art Audio Studio or the live workflow audio node, using the verified `ElevenLabs TTS` workflow control.
4. Download the generated audio locally and save it under the campaign workspace, usually `assets/generated/voiceover/`.
5. Verify the file with `ffprobe` and record duration, codec, source node/item, model, voice, stability, and selected take in QA.
6. Build the Music Studio bed around the voiceover, leaving room for intelligibility. If music was already generated, duck or edit it under the read.

The paste-first helper supports canonical `audio` nodes for ElevenLabs voiceover direction. The node must materialize to `/audio/speech/upload`, `modelId: 1001`, a `Text` prompt input, and an `Audio` output. If the pasted audio node does not resolve correctly, use the Audio toolbar to create a native node, copy it, compare the JSON, update the helper, and retry before generation.

## Paste-First Example

Canonical input:

```json
{
  "nodes": [
    {
      "id": "vo-01",
      "type": "audio",
      "name": "VOICEOVER / ElevenLabs TTS",
      "modelKey": "elevenlabs_v3",
      "settings": {
        "prompt": "Fresh confidence, without making a scene.",
        "voice": "Roger",
        "stability": 0.5,
        "similarityBoost": 0.75,
        "speed": 1,
        "timestamps": false
      },
      "position": { "x": 1250, "y": 390 }
    }
  ],
  "edges": []
}
```

Materialize and paste:

```bash
node scripts/imagineart_workflow_clipboard.mjs \
  --input path/to/voiceover.canonical.json \
  --out path/to/voiceover.live-clipboard.json

osascript -e 'set the clipboard to ""'
cat /absolute/path/to/voiceover.live-clipboard.json | pbcopy
```

Paste once into the focused workflow canvas. A valid paste should render as an `ElevenLabs TTS` node with a `Text` input, an `Audio` output, voice `Roger`, Stability `0.5`, Similarity Boost `0.75`, Speed `1`, and the script visible in the node body.

## QC Gate

A voiceover take fails if:

- it sounds robotic, monotone, over-compressed, or generic announcer-like
- the pacing ignores the cut points or leaves no silence for visual memory
- product/brand names are mispronounced
- music masks intelligibility
- the read explains what the picture already proves
- it introduces claims that the brief does not support

Do not call the campaign `finished` when planned voiceover is missing, unverified, or unusable. Use `blocked`, `audio pending`, or `needs revision` with the exact reason.
