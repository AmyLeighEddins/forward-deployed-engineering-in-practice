# Ask Halyard operational runbook

**Status:** Proposed; tabletop only

## Retrieval outage
- **Symptom:** Replies of service down, notifications of service down
- **First checks:** Dependency health; recent configuration changes
- **Safe action:** Serve a degraded response and the human fallback
- **Avoid:** Invented guidance, or reporting "no document found"
- **Containment:** Serve a degraded response and the human fallback
- **Recovery:** Fix the failed dependency, roll back recent change, etc.
- **Verification:** Evals pass
- **Escalation:** Platform incident lead
- **Communications:** Tell users the assistant is unavailable and to talk to policy owner

## Stale source
- **Symptom:** Citation used isn't the newest version
- **First checks:** Connector checkpoints, failed jobs, reconciliation
- **Safe action:** Replay a bounded range of the source
- **Avoid:** Assuming replay is safe when idempotency was never tested
- **Containment:** Show the source's version and date in answers or pause answers for that source
- **Recovery:** Fix the failed connector job then replay from the last good checkpoint, then re-index and clear cache
- **Verification:** Add failed query if not in eval and run eval again
- **Escalation:** Ops source owner and Platform
- **Communications:** Tell users the assistant may cite an older version and to confirm with owner

## Queue backlog
- **Symptom:** Backlog keeps growing rather than shrinking or staying consistently low
- **First checks:** Arrival rate, processing rate, repeated failures
- **Safe action:** Fix the repeating failure, then raise capacity carefully
- **Avoid:** Raising concurrency first and overwhelming a dependency
- **Containment:** Move issue items into a separate queue
- **Recovery:** Manually work through backlog items that are there because of a bug, fix issues, reevaluate, and update
- **Verification:** Add any tests, run similar queries concurrently to try and reproduce
- **Escalation:** Platform incident lead
- **Communications:** Tell users answers may be delayed while the backlog clears and contact owner directly for questions

## Model regression
- **Symptom:** Failing eval or false answers
- **First checks:** Active configuration against the last approved eval manifest
- **Safe action:** Roll back the full configuration set
- **Avoid:** Rolling back the model alone
- **Containment:** Roll back to the last approved manifest
- **Recovery:** Find and fix what changed and re-run the eval before releasing
- **Verification:** Add failing questions to eval, run eval on rolled back set, and make sure everything passes
- **Escalation:** AI service maintainer
- **Communications:** Tell users some recent answers may have been wrong and the assistant has been rolled back and to recheck anything since [time of issue] with the owner

## Suspected permission leak
- **Symptom/Signal:** Forbidden content or metadata appears in any service layer.
- **First checks:** Which paths, users, and caches are affected
- **Safe action:** Disable affected paths, preserve restricted evidence, notify the incident owner, review exposure
- **Avoid:** Reopening because the final answer looks clean
- **Containment:** Disable affected retrieval/tools; stop pilot access if scope is unclear.
- **Evidence:** Preserve restricted request IDs, versions and redacted trace references.
- **Recovery:** Fix boundary; invalidate unsafe cache/index state; run negative tests.
- **Verification:** no_leak = 1.0 and owner-approved exposure review.
- **Escalation:** Platform incident lead plus security/legal duty roles.
- **Communication:** State impact, containment and next update; do not repeat leaked content.
- **Reopen decision:** Named incident owner and security approval, not automatic restart.
