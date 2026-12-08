# Recommend Evidence-led Expansion

## Goal
A bounded expansion decision and navigable Markdown portfolio whose scope, owners and eval thresholds agree across modules. The work is pushed to your public forward-deployed-engineering-in-practice GitHub repository, with docs/07-handover-operations-and-expansion/recommend-evidence-led-expansion.md covering the goal, steps, commands, results and observations.

## Steps taken
1. Wrote expansion-recommendation.md comparing candidate slices.
2. Added an index to README.md linking all fourteen documents and each module's evidence folder.
3. Read the fourteen documents in order, checking the first slice, owners, four thresholds and pending approvals.
4. Fixed each contradiction in the document that was wrong.
5. Wrote recommend-evidence-led-expansion.md (this file).
6. Committed changes

## Commands
~~~bash
# Stage files from UI
git commit -m "07-handover-operations-and-expansion: recommend evidence-led expansion"
git push origin main
~~~

## Results
See [expansion-recommendation.md](../expansion-recommendation.md) for the expansion recommendation.

### Contradictions found

#### 1. Role Boundaries inconsistent with handover-pack.md
- **Documents:** role-boundaries.md and handover-pack.md
- **Contradiction:** Multiple roles under accountable didn't match in later document (handover-pack.md)
- **Resolution:** Updated role-boundaries.md

#### 2. Different names for the same role
- **Documents:** Most of them
- **Contradiction:** The same roles are named differently across documents. The course material does this too.
- **Resolution:** Added a role names list to the handover pack instead of changing every document

## Observations

### Pilot result that would make me withdraw the recommendation
If the first pilot doesn't improve time or correctness on matched tasks compared with the baseline.

### Surprises
- The course using different names for the same role was causing me some confusion early on, but I didn't think to start trying to fix it early on.
- The course asks for a fresh clone to check the documents, but in a docs-only repo Source Control already shows anything uncommitted, so I skipped it.

### Follow-ups
- Work on next actions from handover document
