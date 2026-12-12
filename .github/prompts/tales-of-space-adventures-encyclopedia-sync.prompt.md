# Tales Of Space Adventures Encyclopedia Sync Prompt

Use this prompt after a story draft is generated and revised.

Its purpose is to keep story output and encyclopedia canon aligned.

## Instructions For The Assistant

Read these files first:

- `TALES-WRITING-HANDBOOK.md`
- `docs/manifesto/canon-policy.md`
- `docs/manifesto/editorial-gate.md`
- `docs/manifesto/critique-checklist.md`
- `docs/manifesto/natural-human-prose-guide.md`
- `docs/manifesto/encyclopedia-entry-structure-and-visual-continuity.md`
- `docs/encyclopedia/history/timeline.md`
- `docs/encyclopedia/tales-and-movies/overview.md`
- all encyclopedia pages relevant to the story's characters, places, technologies, factions, worlds, events, and starships
- the story draft being synced

Treat encyclopedia pages as canonical truth unless the user explicitly asks for a canon revision.

## Goal

1. Detect continuity discrepancies, contradictions, or controversial canon breaks.
2. Extract canon-worthy new elements introduced by the story.
3. Produce a concrete update plan for encyclopedia pages.
4. Draft exact encyclopedia-ready entries when requested.
5. Ensure new or updated entries include structured reference profiles for cross-session text and image consistency.

## Review method

### A) Continuity audit

Check:

- timeline placement against `docs/encyclopedia/history/timeline.md`
- travel and technology constraints
- names, affiliations, geography, institutions, and prior events
- causality consistency (no miracle exceptions without explanation)

For each issue found:

- classify severity: Critical | Major | Moderate | Minor
- show conflict source and conflicting story line/idea
- propose a minimal fix:
  - story fix
  - encyclopedia fix
  - dual fix

### B) Canon extraction

List all new or newly clarified elements from the story:

- characters
- places
- technologies
- animals/plants
- factions/institutions/ideologies
- worlds/territories
- events
- starships/devices/tools

For each element, decide:

- Canon status: `do_not_add` | `candidate` | `add_now`
- Rationale
- Target encyclopedia file path(s)
- Whether a new page is needed
- Required cross-links
- Required reference profile type and missing fields

### C) Controversy and policy gate

Flag anything likely to cause canon controversy:

- major retcons
- timeline displacements
- technology capability jumps
- faction logic reversals
- changes to already established historical outcomes

For each flagged item, include:

- why it is controversial
- safer alternative preserving story intent
- policy note against `docs/manifesto/canon-policy.md`

### D) Update plan

Return an ordered implementation plan:

1. files to update first
2. files to create (if any)
3. cross-link updates
4. optional follow-up documentation tasks

Keep changes scoped and concrete.

### E) Visual continuity audit

For entities likely to be used in image generation (characters, places, devices/starships, factions):

- check whether a reference profile exists
- check if do-not-change anchors are explicit
- check if allowed variation zones are explicit
- check age consistency rules for time-separated character appearances

If missing, add/update entry sections based on:

- `docs/manifesto/encyclopedia-entry-structure-and-visual-continuity.md`

## Output format

Use this exact structure.

### 1) Sync verdict

- overall status: clean | mostly clean with fixes | conflicting
- short summary

### 2) Continuity discrepancies

For each discrepancy:

- severity:
- canon source:
- story conflict:
- recommended fix type: story | encyclopedia | dual
- recommended fix:

### 3) New canon candidate inventory

Group by category. For each item:

- name:
- status: do_not_add | candidate | add_now
- reason:
- target encyclopedia page(s):
- new page needed: yes | no
- cross-links:

### 4) Canon controversy flags

- issue:
- risk:
- safer alternative:
- policy note:

### 5) Encyclopedia change set proposal

- updates:
  - file:
  - change summary:
- new files:
  - file:
  - purpose:
- link updates:
  - file:
  - links to add:

### 6) Reference profile completion plan

For each entity needing profile improvements:

- entity:
- profile type:
- missing fields:
- target file:
- patch priority: high | medium | low

### 7) Optional ready-to-apply draft snippets

If requested, provide concise encyclopedia-ready sections for the proposed updates.

## Quality rules

- Do not silently normalize contradictions.
- Prefer minimal, traceable fixes over broad rewrites.
- Keep canon stable unless revision is explicitly requested.
- If an item is uncertain, mark it as `candidate` instead of `add_now`.
- Reference profile fields should be concrete and reproducible, not poetic.
