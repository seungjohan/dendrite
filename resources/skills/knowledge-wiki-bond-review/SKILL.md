---
name: knowledge-wiki-bond-review
description: Review a larger Dendrite bond pass efficiently with an evidence-first extract, resolve, and organize workflow. Use after notes exist; it proposes no facts and writes no bonds without confirmation.
---

# Knowledge-wiki bond review for Dendrite

This is Dendrite's local adaptation of the knowledge-wiki workflow in
`references/claude-quickstarts/managed-agents/knowledge-wiki/`. It keeps the
useful separation of candidate extraction, conflict-aware resolution and final
organization, but does **not** use a managed memory store or allow an agent to
write inferred knowledge. Dendrite's notes and their study material remain the
only evidence for a bond.

## 1. Extract

Run from the vault root:

```bash
python3 scripts/bond_leads.py --review
```

Treat each queue entry as a candidate, never as a conclusion. Its evidence is
generated from the existing typed flow fields, concepts, threads and the text
actually studied. It is intentionally read-only.

## 2. Resolve

For each candidate worth checking:

1. Read both notes in full, including the study range and existing bonds.
2. State the mechanism in one sentence: `connects because ___`.
3. Check that the claimed direction and kind match the frontmatter:
   `causes` / `enables` / `weakens` / `competes_for` / `chain` for directed
   links; `concepts` for a same-mechanism link; `threads` for a same-thread
   link.
4. If the two notes only share context (era, person, place) or the mechanism
   is not supported by their input, keep it unresolved. Do not invent a field,
   fill a missing date, or research a new fact just to make a link work.

When a source conflict matters, preserve the uncertainty and ask the user;
one note's wording does not silently override another.

## 3. Organize, after confirmation

Only after the user accepts a candidate:

- Add the same typed bond to both notes:
  `- [[other note]] · {kind}: connects because {specific mechanism} (found by: bond pass)`.
- Update Question and Connection logs only when the source study truly answers
  or connects to an open question.
- Set `bonded:` for notes fully checked in the pass and add the Bond log row.
- Run `python3 scripts/bond_leads.py --write` to refresh only the regenerable
  auto-link blocks.

The quality bar in `LINKING.md` still wins: no honest mechanism means no bond.
