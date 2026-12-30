# Architecture decision records

An architecture decision record (ADR) keeps one decision that applies across Stakater's repositories, with its reasons, so that it outlives the people who made it. A decision that belongs to one repository stays in that repository.

## How we write them

- One file per decision: `ADR-NNN-short-title.md`, numbered in order.
- Sections: Status, Date, Owner, References (what we copy, and where we read it), Context, Decision, Alternatives considered, Consequences. Add "Not doing" or "Open questions" when they help.
- An ADR is accepted by review of the pull request that adds it, before the work it decides starts.
- We never rewrite history. To change a decision, either revise it (copy the old version to `archive/ADR-NNN-short-title.vN.md` and raise the revision in its header), or supersede it (set the old record's status to "Superseded by ADR-NNN").
- A fact we have not checked is marked ⚠️, with what would check it. The mark goes once it is checked, with the date.

The format follows ["Documenting Architecture Decisions"](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (2011).

## Records

| ADR | Decision | Status |
|---|---|---|
| [ADR-001](ADR-001-one-catalog-for-stakater-operators.md) | One OLM catalog, `stakater-operators`, for Stakater's public operators | Proposed |
