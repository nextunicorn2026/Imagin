# Imagine.Art ElevenLabs Voiceover Prompt Builder

Create spoken narration only when the campaign needs it. If the brief can work with visuals, captions, and Music Studio alone, return `voiceover: not required` and explain the reason in one sentence.

## Required Decision

Choose one:

- `not required`: instrumental/music-led campaign; no spoken audio node
- `required`: generate ElevenLabs voiceover in Imagine.Art
- `supplied`: user provided final voice audio
- `blocked`: voiceover is required but login, model access, rights, script approval, or download/export is blocked

## Inputs

Use the director's treatment, shot ladder, brand notes, platform, runtime, CTA, claims constraints, and Music Studio direction.

## Required Fields When Voiceover Is Required

- campaign title
- voice job: what the spoken line must do that visuals/captions cannot
- runtime and target word count
- timeline window for each line
- workflow model: `ElevenLabs TTS`
- mode: `Text to Speech`
- voice: default `Roger` unless the live UI offers a better justified choice
- stability: default `0.5`; document any change
- voice role
- delivery
- pace
- mic feel
- pronunciation notes
- emotional ceiling
- silence windows
- full script
- avoid list
- QC criteria

## Script Rules

- Keep one idea per sentence.
- Write for breath and edit rhythm, not for paragraph logic.
- Use concrete campaign language from the treatment.
- Do not explain the image when the image already carries the idea.
- Avoid generic announcer lines, hype adjectives, and benefit stacking.
- Avoid famous voice imitation and living-person mimicry.
- Mark brand/product pronunciations phonetically when needed.

## Output

Return this structure:

```text
voiceover: required | not required | supplied | blocked
reason:

MODEL: ElevenLabs TTS
MODE: Text to Speech
VOICE:
STABILITY:
SIMILARITY BOOST:
SPEED:
TIMESTAMPS:

VOICE ROLE:
DELIVERY:
PACE:
MIC FEEL:
PRONUNCIATION:
EMOTIONAL CEILING:
SILENCE WINDOWS:

SCRIPT:

EDIT NOTES:
QC:
```

Omit the ElevenLabs block only when `voiceover: not required`.
