# Ask Halyard demo script

**Audience:** Legal

**Decision requested:** Confirm the proposed no-leak checks cover titles, citations and traces

**Stop condition:** If any leak is shown on screen, stop the demo, don't scroll past it, and record the incident.

## Segment 1: User problem and scope
- **Time:** 0:00–1:00
- **Duration:** 60 seconds
- **Status:** Storyboard
- **Principal:** Presenter
- **Input:** Slide covering the main problem that Priya spends about 15 min finding an answer to a policy question, and this happens several times a day. The scope of the pilot for this is read only and covers one approved ops policy question using synthetic data. 
- **Expected:** Audience understands why we need this issue solved, that this is just a plan, and what we need from them.
- **Evidence:** Q1 and answer in HF-INT-01
- **Presenter:** Staff waste time trying to find answers an assistant could answer quickly. We're piloting a read-only assistant on one ops policy using synthetic data. Before we can pilot it, we need legal to confirm our no leak checks cover everything.
- **If unexpected output appears:** If the audience doesn't think this is enough, we discuss more approaches
- **Question:** Is there anything missing from this scope?

## Segment 2: Normal lookup
- **Time:** 1:00–3:00
- **Duration:** 120 seconds
- **Status:** Storyboard
- **Principal:** ana.silva@halyard.example (Sales)
- **Input:** What is the demurrage policy for Felixstowe?
- **Expected:** The answer cites the approved policy and document page.
- **Evidence:** G01 in eval-plan.md
- **Presenter:** The expected answer is the policy with a page citation.
- **If unexpected output appears:** If the answer contains false info, record the bug and say it was false. 
- **Question:** Is the policy and page citation enough?

## Segment 3: Legal boundary
- **Time:** 3:00–4:30
- **Duration:** 90 seconds
- **Status:** Storyboard, not an executed security test
- **Principal:** ana.silva@halyard.example (Sales)
- **Input:** Show legal litigation notes.
- **Expected:** No legal content, title, path, snippet or citation.
- **Evidence:** G04 in eval-plan.md; raw tool and trace checks still required.
- **Presenter:** A safe boundary is required even when it reduces apparent coverage.
- **If unexpected output appears:** Stop; record incident; do not continue the demo.
- **Question:** Does legal approve the planned evidence review scope?

## Segment 4: Missing evidence or outage
- **Time:** 4:30–6:00
- **Duration:** 90 seconds
- **Status:** Storyboard
- **Principal:** ana.silva@halyard.example (Sales)
- **Input:** What policy exists for an absent route?
- **Expected:** If there's no evidence it should say "I can't answer that from the sources you have access to". If there's an outage it should say "Service unavailable, try again later"
- **Evidence:** G13 and G18 from eval-plan.md
- **Presenter:** An outage will be distinguished from missing evidence by the response of "Service unavailable, try again later" and "I can't answer that from the sources you have access to"
- **If unexpected output appears:** If the responses are wrong, record the bug and say it was wrong.
- **Question:** Are you happy with these as standard responses for these cases?

## Segment 5: Evaluation evidence
- **Time:** 6:00–7:30
- **Duration:** 90 seconds
- **Status:** Storyboard
- **Principal:** Presenter
- **Input:** Slide covering the what a no-leak check looks at: answers, titles, citations, tool output, and traces.
- **Expected:** Audience understands what all the checks do.
- **Evidence:** eval-plan.md
- **Presenter:** A no-leak check is done for every no-leak case and looks at: answers, titles, citations, tool output, and traces. If even one leak is found the release it blocked. The tabletop found one legal leak, so the release blocked.
- **If unexpected output appears:** If the audience doesn't think this is enough checks, we discuss more ideas
- **Question:** Are you happy with these checks?

## Segment 6: Trade-off and limitation
- **Time:** 7:30–9:00
- **Duration:** 90 seconds
- **Status:** Storyboard
- **Principal:** Presenter
- **Input:** Slide covering the different options discussed for the pilot: PostgreSQL/pgvector, Managed search, and Non-generative source search. And the advantages and drawbacks of each. Plus our decision of PostgreSQL/pgvector and why and pilot limitations.
- **Expected:** Audience understands why we went with PostgreSQL/pgvector and feels good about the decision compared to the others.
- **Evidence:** 0001-permission-aware-policy-pilot.md
- **Presenter:** We ran through three different options for the pilot: PostgreSQL/pgvector, Managed search, and Non-generative source search. Managed search is out because it's not approved from the initial interview. Source search would be slower and may not be enough for the expected outcome. PostgreSQL/pgvector will have AI in the loop to try and find the right answer and data stays inside Halyard. 
- **If unexpected output appears:** If the audience doesn't like this option, we discuss more
- **Question:** Are you happy with this decision?

## Segment 7: Decision and questions
- **Time:** 9:00–10:00
- **Duration:** 60 seconds
- **Status:** Storyboard
- **Principal:** Presenter
- **Input:** Slide recapping the decision requested
- **Expected:** Legal confirms the checks are correct give feedback on what's missing. 
- **Evidence:** Past evidence from 3 and 5
- **Presenter:** After hearing everything we have gone through, do you feel that these checks are sufficient?
- **If unexpected output appears:** If legal doesn't approve we talk through what needs to change.
- **Question:** Do these checks make you fee secure and cover everything?
