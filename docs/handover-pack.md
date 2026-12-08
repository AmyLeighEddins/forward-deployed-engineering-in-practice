# Ask Halyard handover pack

**Status:** Planned service, tabletop evidence only

## Service description
- **Users:** Sales and Ops staff
- **Supported workflow:** Ask question, service answers with citation, worker gets risky answers approved by Ops owner
- **Excluded actions:** No writes (read-only) and no legal advice
- **Source coverage:** One approved Ops policy
- **Trust boundaries:** SSO, permissions boundaries, no hosted models
- **Deployment assumptions:** local with synthetic data

## Configuration set

| Item | Identifier or version | Recorded where |
|---|---|---|
| Application commit | Planned | Not yet created |
| Prompt version | Planned | Not yet created |
| Model identifier | Planned | Not yet created |
| Embedding configuration | Planned | Not yet created |
| Source snapshot | Planned | Not yet created |
| Index version | Planned | Not yet created |
| Permission mapping | Planned | acl.json |
| Eval manifest | Version 1 | eval-plan.md |

**Rolled back together after a model regression:**
Model, prompts, index, cache (cleared), and eval manifest set back all together because they depend on each other. Old cache could show old answers, index could change with the embedding model, prompt could change with the answer model, etc. 

**Secrets:**
- **Stored in:** Planned secret manager
- **Who can rotate them:** Platform lead

## Linked artifacts
- [Engagement charter](engagement-charter.md)
- [Discovery canvas](discovery-canvas.md)
- [Data inventory](data-inventory.md)
- [Decomposition memo](decomposition-memo.md)
- [Eval plan](eval-plan.md)
- [Production readiness plan](production-readiness-plan.md)
- [ADR 0001](adr/0001-permission-aware-policy-pilot.md)
- [Demo script](demo-script.md)
- [Limitations statement](limitations-statement.md)

## Role names
Earlier documents use different names for the same roles:
- **Ops source owner:** also "Ops lead", "Ops owner" (Tom Reyes)
- **Legal lead:** Lena Vogel
- **Customer security:** also "Security lead", "Security owner", "Client Security"
- **Platform duty role:** also "Platform lead", "Platform owner", "Client Technical Team"

## Responsibilities and coverage
All pending approval

### Business acceptance
- **Proposed owner:** Sponsor
- **Handover evidence:** Signed scope and success review, pending in this lab
- **Backup:** Product owner
- **Coverage hours:** Business hours
- **Escalation channel:** Email or teams message
- **Response expectation:** 1 business day

### Service operation
- **Proposed owner:** Platform duty role
- **Handover evidence:** Runbook rehearsal and escalation acknowledgement
- **Backup:** Secondary platform role plus Legal lead for leak
- **Coverage hours:** 24/7
- **Escalation channel:** On-call pager
- **Response expectation:** Within 30 min for a leak, 1 business day otherwise

### Source authority
- **Proposed owner:** Ops source owner
- **Handover evidence:** Approved-version list and review cadence
- **Backup:** Secondary Ops source owner
- **Coverage hours:** Business hours
- **Escalation channel:** Email or teams message
- **Response expectation:** 1 business day

### Access policy
- **Proposed owner:** Security/legal
- **Handover evidence:** Negative tests and revocation process reviewed
- **Backup:** Secondary Legal lead
- **Coverage hours:** Business hours, 24/7 for leaks
- **Escalation channel:** Email or teams message, on-call pager for leaks
- **Response expectation:** Within 30 min for a leak, 1 business day otherwise

### Model/prompt release
- **Proposed owner:** AI service maintainer
- **Handover evidence:** Frozen eval results and rollback rehearsal
- **Backup:** Platform lead
- **Coverage hours:** Business hours
- **Escalation channel:** Email or teams message
- **Response expectation:** 1 business day

### Cost and capacity
- **Proposed owner:** Platform plus sponsor
- **Handover evidence:** Budget, load review and alert response agreed
- **Backup:** Secondary platform lead
- **Coverage hours:** Business hours
- **Escalation channel:** Email or teams message
- **Response expectation:** 1 business day

## Open risks

### 1. User named by a typed request header
- **Severity:** High
- **Owner:** Customer security
- **Due:** Before pilot release
- **Mitigation now:** Synthetic user
- **If overdue:** Blocks pilot

### 2. Citation cache without permission checks
- **Severity:** High
- **Owner:** Platform lead, Legal lead approves
- **Due:** Before pilot release
- **Mitigation now:** Cache disabled
- **If overdue:** Blocks pilot

### 3. Logs keep confidential text
- **Severity:** High
- **Owner:** Platform lead, Legal lead approves
- **Due:** Before pilot release
- **Mitigation now:** No logging of any document text
- **If overdue:** Blocks pilot

### 4. Source Authority
- **Severity:** High
- **Owner:** Ops lead
- **Due:** Before pilot release
- **Mitigation now:** Synthetic data
- **If overdue:** Blocks pilot

### 5. Unapproved service operator
- **Severity:** High
- **Owner:** Platform team
- **Due:** Before pilot release
- **Mitigation now:** None
- **If overdue:** Blocks pilot

### 6. Runbook rehearsal was self review only
- **Severity:** High
- **Owner:** Platform team
- **Due:** Before pilot release
- **Mitigation now:** Gaps recorded and fixed where possible
- **If overdue:** Blocks "Operations ownership acknowledged" acceptance

## Acceptance

### Business workflow accepted
- **Accountable role:** Sponsor
- **Evidence required:** Signed scope and success review
- **Status:** Approval pending
- **Next action:** Sponsor reviews the scope and success plan

### Source authority accepted
- **Accountable role:** Ops source owner
- **Evidence required:** Approved version list and review cadence
- **Status:** Approval pending
- **Next action:** Write up plan with sources and owners

### Security boundary reviewed
- **Accountable role:** Security/Legal
- **Evidence required:** Negative tests and revocation process reviewed
- **Status:** Approval pending
- **Next action:** Security and legal review the negative tests and revocation process

### Operations ownership acknowledged (runbook walkthrough)
- **Accountable role:** Platform duty role
- **Evidence required:** Runbook rehearsal
- **Status:** Approval pending
- **Next action:** Schedule rehearsal

### Recovery rehearsed (Rollback rehearsal)
- **Accountable role:** Platform duty role
- **Evidence required:** Rollback rehearsed with result recorded
- **Status:** Approval pending
- **Next action:** Schedule a rollback rehearsal with the platform team

### Known limitations understood
- **Accountable role:** Product owner
- **Evidence required:** Limitations statement reviewed
- **Status:** Approval pending
- **Next action:** Discuss limitations statement
