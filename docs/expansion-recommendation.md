# Ask Halyard expansion recommendation

Assumes no new access approvals.

## Candidate slices

### More approved ops policies
- **User value:** Same users, more questions answered
- **Evidence readiness:** Needs an owner list per policy
- **Permission complexity:** Same ops boundary
- **Operating cost:** Low
- **Reversibility:** Easy: remove sources
- **Verdict:** Recommend, after owners are named

### Account-specific rate-card lookup
- **User value:** High, sales users
- **Evidence readiness:** Risk of a spreadsheet cell citation being wrong
- **Permission complexity:** Sales boundary (unconfirmed if in sales folder)
- **Operating cost:** Low-Medium
- **Reversibility:** Easy to disable tool, but a wrong rate could have financial consequences
- **Verdict:** Only recommend once spreadsheet risks are low

### Read-only CRM tools
- **User value:** Sales users, value added to a new group of users
- **Evidence readiness:** Needs access to CRM system
- **Permission complexity:** Unknown
- **Operating cost:** Medium
- **Reversibility:** Easy: disable tool or sales folder access
- **Verdict:** Not now, needs CRM access

### Ticket summarization
- **User value:** Likely Ops, so likely same users, more value added
- **Evidence readiness:** Needs standard ticket summary process
- **Permission complexity:** Likely same ops boundary
- **Operating cost:** Low-Medium
- **Reversibility:** Easy: disable ticket summary tool
- **Verdict:** Not now, too many unknowns, needs a separate experiment

## Recommendation
- **Slice:** More approved ops policies
- **Hypothesis:** The more policies we add the faster the user's workflows will go
- **Source owner:** Ops lead
- **Timebox:** 5 policies in 2 weeks and then another review
- **Acceptance gates:** Eval run of current plan passes and add more tests for owner approved policies
- **Stop rule:** Stop once the deployment doesn't beat the baseline on the same tasks, if a leak occurs, or we can't get answers on policy owners
- **Original user problem:** Users spend too much time trying to find policy rules
- **Current blockers:** Current pilot blockers plus new policy approvals by owners
