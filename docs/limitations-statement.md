# Ask Halyard limitations statement

## 1. Source coverage: Covers one approved ops policy only
- **User impact:** Other questions get "cannot answer"
- **Mitigation:** Abstention message names the owner to ask
- **Owner:** Ops owner
- **Removed when:** More sources are approved and pass evals

## 2. Freshness: A policy that is approved won't be current until the daily indexing is ran that night
- **User impact:** If a question about that policy is asked the same day the answer will be wrong
- **Mitigation:** Add an approval date on each policy, and later add indexing when new versions are approved
- **Owner:** Ops owner
- **Removed when:** Add indexing on new version approval

## 3. Formats: Covers the standard formats needed for simulated policies
- **User impact:** If any unsupported document exists, it won't be able to read the data
- **Mitigation:** The simulated policies will be standard format (besides ones not for evaluation) and when the file can't be read the answer says so.
- **Owner:** Ops owner
- **Removed when:** Add ability to read missing document formats that exist in Halyard

## 4. Identity: Covers simulated users only
- **User impact:** There will only be simulated data and users because real user login isn't covered in the pilot
- **Mitigation:** Only synthetic users and data in pilot
- **Owner:** Security owner
- **Removed when:** When SSO is verified and checks are in place and working

## 5. Capacity: Covers only a few questions being ran
- **User impact:** Users would experience slow or refused queries if pilot was put under heavy load
- **Mitigation:** Limit the pilot to a small user group with rate limits
- **Owner:** Platform owner
- **Removed when:** A load test meets the approved latency and cost budget

## 6. Read-only tools: Any changes or deletes are not available for any tools
- **User impact:** If a user wants to try and modify something through the assistant, it is not able to
- **Mitigation:** Every tool the assistant has access to will not be able to make modifications or deletes
- **Owner:** Ops owner
- **Removed when:** Halyard decided to add a modify or delete capability, which will add a lot of complexity and create more evaluations.

## 7. Abstention: Covers only a few cases of missing data or access
- **User impact:** If a user doesn't have access to data or data doesn't exist, they will get the same message that it can't answer from the sources the user has access to
- **Mitigation:** They will get the same message to avoid leaks that the document exists
- **Owner:** Ops owner
- **Removed when:** The app will always give a message to avoid confirming a document exists, only different wording would change.

## 8. Human review: Covers the workflow up until the point of needing human review
- **User impact:** Users can't act on any risky answer without first confirming it with the owner
- **Mitigation:** Answers cite the source and confirming with the owner is part of the workflow already
- **Owner:** Ops owner
- **Removed when:** The owner could approve low risk answers without review, but any risky answers may always have confirmation in the workflow
