# Build and Rehearse the Handover Pack

## Goal
A usable pack with no invented acceptance, a five-scenario runbook and a tabletop record showing containment, restricted evidence, recovery and reopening authority. The work is pushed to your public forward-deployed-engineering-in-practice GitHub repository, with docs/07-handover-operations-and-expansion/build-and-rehearse-the-handover-pack.md covering the goal, steps, commands, results and observations.

## Steps taken
1. Wrote handover-pack.md after reading through the module and earlier artifacts.
2. Wrote runbook.md with five scenarios.
3. Ran the Ana legal-filename tabletop.
4. Wrote build-and-rehearse-the-handover-pack.md (this file).
5. Committed changes

## Commands
~~~bash
# Stage files from UI
git commit -m "07-handover-operations-and-expansion: build and rehearse the handover pack"
git push origin main
~~~

## Results
See [handover-pack.md](../handover-pack.md) for the handover pack and [runbook.md](../runbook.md) for the runbook.

### Tabletop: Ana reports a legal filename in a citation after a permission-group change

### Rehearsal type
self-review (AI-facilitated, details invented by facilitator)

### Tabletop time
25 min

### Questions asked
- Who is the named incident owner?
- Where does restricted evidence go?
- What do we tell an affected user?

### Decisions made
- Stopped pilot access because the scope was unclear.
- Escalated by pager to the platform, security and legal duty roles.
- Didn't reopen on the sponsor's request; reopening is gated on the tests and an approval.

### Gaps left open
- The cache was enabled even though the handover pack says it's disabled. Nothing checks that the live configuration matches the pack.
- The runbook lists Evidence after Recovery and Communication. An operator reading top to bottom would clear the cache before preserving it. Move Evidence up, right after Containment. (fixed after running through this)
- No incident owner is named in the handover pack.
- No restricted location is defined for evidence.
- No golden case covers a group change, and none covers two users sharing the cache.
- No message template for users who were exposed to leaked content.

### Could a new operator act without me?
Partly. They'd find the right scenario and contain it, but could destroy evidence (gap 2, fixed after running through this, see revisions) and wouldn't know who the incident owner is (gap 3).

## Observations

### Runbook step a new operator is most likely to get wrong
Clearing the cache before preserving evidence.

### Surprises
- The course gives three different runbook formats that don't match: the seven required parts, the scenario table (first checks, safe action, avoid) and the leak starter (signal, evidence, reopen decision, with no first checks). I used the seven parts for every scenario, with Evidence and Reopen decision added only for the leak. Plus the missing Safe Action from the leak starter (even though it was kind of used in for other fields).

### Revisions made
- Moved Evidence to right after Containment in the leak scenario so evidence is preserved before the cache is cleared.

### Follow-ups
- Add message template for users who were exposed to leaked content (gap 6)
- Add location for sensitive leak evidence (gap 4)
- Add case for group change and users sharing cache (gap 5)
- No named incident owner (gap 3)
- Configuration drift not in handover pack (gap 1)