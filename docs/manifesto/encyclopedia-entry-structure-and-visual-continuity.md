# Encyclopedia Entry Structure And Visual Continuity

Use this standard when creating or updating encyclopedia pages for characters, factions, places, worlds, technologies, devices, events, and starships.

Goal:

- pages stay easy to reference in later writing sessions
- canon details stay stable over time
- image generation stays consistent across sessions

## Global entry structure (all entity types)

Every new canon entry should include:

1. **Summary** (2-5 lines, concrete, no hype language)
2. **Canon status** (`draft` | `candidate` | `canon` | `deprecated`)
3. **Timeline placement** (date or range in SA, with anchor references)
4. **Classification** (entity type + subtype)
5. **Core facts** (only stable facts, not speculative notes)
6. **Operational constraints** (limits, costs, risks, legal limits)
7. **Relationships and cross-links** (linked entities in other encyclopedia sections)
8. **Story relevance** (why this entry matters narratively)
9. **Continuity notes** (known ambiguities, conflict handling notes)
10. **Reference profile** (structured block for reuse in generation prompts)

## Reference profile requirements

Each entry must contain a reusable **Reference Profile** section that can be copied into story/image prompts.

Use concise bullet points and stable wording.

### Character reference profile

Required fields:

- full name and known aliases
- age at baseline date (SA)
- age progression notes (if shown across multiple eras)
- biometric identity anchors:
  - face geometry cues (jawline, nose profile, eye spacing, cheek structure)
  - skin tone range
  - eye color
  - hairline and natural hair texture
  - persistent marks (scar, mole, asymmetry, etc.)
- body frame and movement signature
- voice and speech signature
- personality anchors (3-6 stable traits)
- wardrobe baseline (default silhouette/material palette)
- role/function in universe
- do-not-change anchors for visual continuity
- allowed variation zone (haircut/clothes/age context, but same person identity)

Rule:

- If the same character appears in multiple images, preserve identity anchors first. Clothing and styling may vary only inside the allowed variation zone.

### Place/world reference profile

Required fields:

- official name and aliases
- environment class and scale
- layout anchors (key skyline, geology, architecture logic)
- color/lighting baseline
- atmosphere/weather baseline
- cultural/operational signals (traffic, signage style, crowd behavior)
- era-sensitive state (how it differs by timeline period)
- do-not-change anchors
- allowed variation zone (time of day, weather, local activity)

### Device/technology/starship reference profile

Required fields:

- name and class
- manufacturer/owner/faction affiliation
- silhouette anchors (shape language)
- proportion anchors (relative dimensions)
- material and surface language
- functional signature (what it does on-screen)
- failure/limit signature (what it cannot do)
- cockpit/control/user-interface style cues (if relevant)
- era-sensitive variants
- do-not-change anchors
- allowed variation zone (wear, paint, local modifications)

### Faction/institution reference profile

Required fields:

- name and aliases
- core ideology/mission in one sentence
- governance/command style
- visual identity anchors (emblems, uniforms, architecture, color language)
- operational footprint (where/how they appear)
- public narrative vs internal reality
- do-not-change anchors
- allowed variation zone

## Age consistency rule for characters

When generating content across different dates:

- map each appearance to timeline date in SA
- compute expected age range from baseline
- reflect age changes in face and posture gradually, not randomly
- keep identity anchors constant even when age changes

If age is uncertain, mark uncertainty explicitly in continuity notes.

## Cross-session consistency rule

To keep output consistent between AI sessions:

- avoid replacing stable anchor terms with synonyms each time
- keep one canonical baseline description per major entity
- update the baseline only through explicit canon revision notes
- link derivative entries back to the baseline page

## Markdown quality requirements

For long-term reuse in prompts and image generation:

- use clear headings with predictable order
- keep paragraph blocks short and factual
- separate stable facts from optional flavor details
- avoid contradictory adjectives in the same section
- avoid generic wording such as "advanced", "iconic", or "legendary" without specifics

## Recommended heading template

Use this order when practical:

1. `# <Entity Name>`
2. `## Summary`
3. `## Canon Status`
4. `## Timeline Placement`
5. `## Classification`
6. `## Core Facts`
7. `## Constraints And Limits`
8. `## Relationships`
9. `## Story Relevance`
10. `## Reference Profile`
11. `## Continuity Notes`

