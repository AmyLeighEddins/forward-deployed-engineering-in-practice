# Communicate Limits and Negotiate Scope

## Goal
An actionable limitations statement and three scope/date options that keep permission and eval gates fixed. The work is pushed to your public forward-deployed-engineering-in-practice GitHub repository, with docs/06-demos-trade-offs-and-expectations/communicate-limits-and-negotiate-scope.md covering the goal, steps, commands, results and observations and the module tagged module-06.

## Steps taken
1. Wrote limitations-statement.md after reading through the module, production readiness plan and ADR.
2. Wrote the scope response and decision note below.
3. Wrote communicate-limits-and-negotiate-scope.md (this file).
4. Committed changes

## Commands
~~~bash
# Stage files from UI
git commit -m "06-demos-trade-offs-and-expectations: communicate limits and negotiate scope"
git push origin main
git tag module-06
git push origin module-06
~~~

## Results
See [limitations-statement.md](../limitations-statement.md) for the limitations statement.

### Scope response

**Sponsor challenge:** "Can we include every team, shipment updates and ticket-model training in the same pilot date?"

**Response:** 

**Option A: Keep the date and narrow the scope** Keep the pilot the same, but add new requests in a set order decided on.

**Option B: Expand the scope and re-estimate after discovery** Do another discovery on the new items and re-estimate the date after that is completed.

**Option C: Run a separate timeboxed experiment** Have a separate team do a timeboxed experiment on ticket-model training. 

**Gates in all options:** Permission and eval gates stay fixed.

**Recommendation:** If we want to keep the same pilot date we'd have to leave the pilot as it is. If we want to keep the date we can't expand the scope. So I think keeping the pilot date as is and running a separate timeboxed experiment would be the best option.

### Decision note
Running a separate experiment wins. 

#### Requested approval
We need approval from the platform owner, ops owner and sponsor to work on the separate experiment. 

#### Evidence shown
- Brief - shipment mutation is out of scope
- HF-INT-01 Q9 - read-only for pilot
- HF-INT-01 Q4 - each team has different access rules and pilot only covers one
- Eval plan - cases only cover one ops policy
- Training the assistant for tickets and shipment updates is going to be separate work than just answering policy questions.
- Including every team multiplies the scope of the pilot by the number of teams and is not feasible.

#### What it proves
We are not able to keep the date and add this much functionality.

#### What it does not prove
How long it would take

#### Unresolved blockers
- SSO unconfirmed
- No agreement on who runs and maintains the service
- Golden case answers are blocked by owners
- Budget not approved
- Baseline of current workflow not set
- Hosted model not approved

#### Owners
- Sponsor - scope decision
- Ops lead - case answers
- Legal lead - no leak checks
- Platform lead - running the service possibly

#### Next review date
One week after pilot is complete

## Observations

### Limitation a user is most likely to be surprised by
A policy that is approved won't be current until the daily indexing is ran that night

### Surprises
- How much a customer would want to add to scope and keep the date
- How long they would still need a human to review answers

### Follow-ups
Evaluate feedback on limitations statement and work out any disagreements. 
