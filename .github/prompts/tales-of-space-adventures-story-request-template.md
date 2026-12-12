# Tales Of Space Adventures Story Request Template

Use this non-public template to prepare a high-quality story generation request before calling SAT writing prompts.

How to use:

1. Copy the template.
2. Fill each section with concrete choices.
3. Keep exactly one selected value where marked `[choose one]`.
4. Pass the completed template together with:
   - `.github/prompts/tales-of-space-adventures-writer.prompt.md`
   - `TALES-WRITING-HANDBOOK.md`
   - `docs/manifesto/story-modes.md`
   - `docs/manifesto/editorial-gate.md`
   - `docs/manifesto/canon-policy.md`
   - `docs/manifesto/natural-human-prose-guide.md`

---

## 1) Metadata and parameters (structured)

```yaml
request_id: ""
working_title: ""

outcome_type: "" # [choose one] concept_pack | outline | scene_spine | opening_chapter | short_story_draft | movie_treatment | scene_rewrite | revision_diagnosis
story_category: "" # [choose one] adventure_romance | rescue | pursuit | mystery | heist | siege | voyage | frontier | political

target_length:
  unit: "" # [choose one] words | scenes | pages
  value: 0

timeline_slot:
  date_or_range_sa: "" # e.g. 312 SA or 312-313 SA
  timeline_anchor_reference: "" # link to docs/encyclopedia/history/timeline.md anchor

story_mode_primary: "" # [choose one from docs/manifesto/story-modes.md]
story_mode_secondary: "" # [choose one from docs/manifesto/story-modes.md]
classic_pattern: "" # [choose one] quest | rival_lovers | mystery | heist | siege | voyage_and_return | rebirth | other

pov_mode: "" # [choose one] single_pov | dual_pov | rotating_pov
tense: "" # [choose one] past | present
romance_intensity: "" # [choose one] low | medium | high
humor_level: "" # [choose one] none | light | dry | playful | sparkling_under_pressure

target_audience_tone: "" # short label for reading feel
language_constraints:
  prose_style: "simple, natural, expressive English"
  avoid_stock_phrases: true
  canon_strictness: "strict"
```

## 2) Canon anchors and scope boundaries

- Canon references to use (required):
  - `docs/encyclopedia/history/timeline.md`:
  - `docs/encyclopedia/tales-and-movies/overview.md`:
  - Other specific encyclopedia pages:
- Canon facts that must remain unchanged:
- Allowed new elements:
- Forbidden additions/retcons:

## 3) Core plot and key events

- One-sentence logline:
- External adventure objective:
- Stakes if the objective fails:
- Key events (ordered):
  1.
  2.
  3.
  4.
  5.
- Required reversal:
- Required standout set piece:
- Ending payoff (hope-forward and earned):

## 4) Main ideas to deliver

- Theme or question #1:
- Theme or question #2:
- Moral friction axis (security vs freedom, law vs mercy, etc.):
- What readers should argue about after reading:
- What emotional aftertaste we want:

## 5) Character roster (story-specific)

For each required character:

- Name:
- Role in story:
- Personal objective now:
- Competence:
- Vulnerability:
- Relationship to romance arc:
- Moral line they might cross:
- Voice notes (speech rhythm, vocabulary, restraint level):

## 6) Places used in this story

For each place:

- Name:
- Type (station, world, corridor, ship, habitat, district, etc.):
- Why it matters to this plot:
- Visual anchors (2-4 concrete details):
- Operational constraints (travel, law, environment, logistics):

## 7) Technologies that must appear

For each technology:

- Name:
- Canon source (if known):
- What it can do:
- What it cannot do:
- Story function in this tale:

## 8) Animals and plants to mention

For each item:

- Name:
- Origin world/region:
- Function in story (setting texture, plot trigger, hazard, symbol):
- Constraints to keep realism:

## 9) Factions, worlds, institutions, ideologies

For each entry:

- Name:
- Type:
- Position in this conflict:
- Visible pressure they create:
- Non-cartoon logic behind their stance:

## 10) Historical or current events tied to the story

- Event name:
- Date/range in SA:
- Relation to present plot:
- Public memory vs hidden truth:
- How this event changes character choices:

## 11) Starships, devices, tools, infrastructure

For each item:

- Name:
- Class/type:
- Owner/operator:
- Capability relevant to the plot:
- Limitation or failure mode:
- Scene(s) where it matters:

## 12) Scene pressure design

- Opening pressure in first paragraph/scene:
- Escalation #1:
- Escalation #2:
- Escalation #3:
- Midpoint complication:
- Major reversal:
- Final decision under pressure:

## 13) Romance engine

- Attraction trigger:
- Core obstacle:
- Trust fracture:
- Choice where love and mission collide:
- Visible action proving emotional change:

## 14) Anti-generic safeguards

Use `docs/manifesto/natural-human-prose-guide.md`.

- Phrases/constructions to avoid in this specific draft:
- Voice differences required between leads:
- Concrete detail anchors the prose must include:
- Allowed humor style:
- Forbidden tone mistakes (melodrama, sermonizing, parody, etc.):

## 15) Deliverable format

- Expected output structure:
- Section headers required:
- Whether to include a compact canon-risk note:
- Whether to include a follow-up self-critique checklist:

## 16) Validation checklist before acceptance

- [ ] Opening has immediate pressure.
- [ ] Adventure movement stays active.
- [ ] Romance changes decisions.
- [ ] Reversal is foreshadowed and changes choices.
- [ ] At least one memorable set piece is present.
- [ ] Ending is hopeful and earned.
- [ ] Canon continuity is intact.
- [ ] Prose sounds natural, specific, and human.
- [ ] No heavy stock-phrase or repetitive AI rhythm.

## 17) Post-story encyclopedia sync plan (required)

After story generation and revision, perform a canon sync pass.

Recommended prompt:

- `.github/prompts/tales-of-space-adventures-encyclopedia-sync.prompt.md`

- Discrepancy check:
  - Existing canon pages checked:
  - Conflicts found:
  - Conflict resolution decision:
- New canon candidates from this story:
  - Characters:
  - Places:
  - Technologies:
  - Animals/plants:
  - Factions/institutions/ideologies:
  - Worlds/territories:
  - Historical/current events:
  - Starships/devices/tools:
- Encyclopedia update targets:
  - File path(s) to update:
  - New page(s) to create:
  - Cross-links to add:
- Canon-risk notes to review before publishing:

## 18) Optional iteration notes

- Known weak spots to recheck after first draft:
- Priority order for revision pass:
- Prompt for second-pass rewrite:

