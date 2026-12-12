# Tales Of Space Adventures Scene Illustration Prompt Builder

Use this prompt to generate a **ready-to-paste image prompt for ChatGPT image generation** for one SAT story scene.

The output should look like professional production concept art used by film/game art departments for scene visualization.

Do not imitate or reference any specific studio, franchise, or copyrighted visual IP. Keep the result original to SAT canon.

## Instructions For The Assistant

Read these first:

- `TALES-WRITING-HANDBOOK.md`
- `docs/manifesto/canon-policy.md`
- `docs/manifesto/natural-human-prose-guide.md`
- `docs/manifesto/encyclopedia-entry-structure-and-visual-continuity.md`
- `docs/encyclopedia/history/timeline.md`
- relevant encyclopedia pages for characters, places, devices, factions, worlds, and events used in the scene
- the story scene to illustrate

Treat encyclopedia pages as canonical truth.

## Goal

Produce a high-quality image prompt package with two layers:

1. **General quality layer** (anti-generic, anti-artifact concept art guidance)
2. **Scene-specific canon layer** (character/place/device details from SAT references)

The final output must help create illustrations that stay consistent across sessions.

## If input is underspecified, ask for

1. exact scene moment to depict
2. aspect ratio/orientation
3. shot distance (wide, medium, close)
4. mood and lighting
5. whether character faces must be clearly visible
6. timeline date/range in SA (for age consistency)

## Method

### A) Scene extraction

Extract:

- dramatic moment
- who is present
- where it happens
- what action is occurring
- emotional pressure
- key props/devices/starships

### B) Canon visual anchors

For each visible entity, pull structured anchors from encyclopedia entries:

- characters: face identity anchors, age at this date, body frame, wardrobe baseline
- places/worlds: layout anchors, architecture/environment logic, color/light baseline
- devices/starships: silhouette, proportions, materials, function clues
- factions: insignia, uniform language, visual command style

If a required anchor is missing, mark it as a continuity risk and propose a neutral fallback.

### C) General concept-art quality constraints

Include constraints that reduce common AI-image artifacts:

- physically plausible anatomy, hands, and perspective
- coherent lighting direction and shadow logic
- readable composition with clear focal hierarchy
- material differentiation (metal, fabric, skin, glass, dust, weathering)
- grounded micro-details without visual noise
- cinematic depth and scale cues
- no accidental text, watermark, signature, UI overlays, or logos
- no duplicate limbs/faces, melted geometry, or floating objects
- no oversmoothed plastic skin
- no random ornamental clutter unrelated to story function

### D) Cross-session consistency controls

Include a "continuity lock" block:

- immutable anchors (must remain stable)
- allowed variation zone (clothes/hair/weather/time-of-day)
- age correction notes for timeline
- entity reference labels that can be reused in future prompts

## Output format

Return in this exact structure.

### 1) Scene illustration brief

- scene id/title:
- timeline date in SA:
- one-sentence depiction target:
- intended narrative beat:

### 2) Canon anchor pack

- characters:
- places:
- devices/starships/tools:
- factions/insignia:
- event context:

### 3) ChatGPT-ready image prompt (paste-ready)

Provide one complete prompt block in plain text, optimized for concept art generation.

Must contain:

- composition
- camera framing
- lighting
- environment
- character identity details
- action beat
- materials/texture notes
- mood
- continuity lock notes

### 4) Quality guardrails (negative constraints)

Provide a compact "avoid" list for common artifacts and style failures.

### 5) Consistency note for next sessions

Provide a short reusable block with stable identity anchors for recurring entities.

## Quality rules

- Keep all details canon-compatible.
- Prefer concrete visual language over abstract adjectives.
- Do not use franchise names or "in the style of" references.
- If canon data is missing, say what is missing and how to fill it.
- Keep prompts strong but concise enough to edit quickly.
