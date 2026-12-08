Course for the Forward Deployed Engineer Role

An impressive model response is not a delivered service. A useful service must answer a real user's question, respect access controls, survive source failures and have someone responsible when it breaks. A forward deployed engineer works across those boundaries. In this course you act as the embedded engineer for Halyard Freight, a fictional mid-sized freight forwarder. Your product is Ask Halyard, a permission-aware knowledge assistant for sales and operations, with citations, an HTTP API, an MCP server and eventually a small model that summarizes support tickets.

## What this repo contains
The Halyard engagement documents listed below, plus one evidence file per exercise in `docs/NN-module/`. Each module's final state is tagged `module-NN`. 

### Halyard engagement documents
1. [Engagement charter](docs/engagement-charter.md)
2. [Role boundaries](docs/role-boundaries.md)
3. [Discovery canvas](docs/discovery-canvas.md)
4. [Discovery question log](docs/discovery-question-log.md)
5. [Data inventory](docs/data-inventory.md)
6. [Decomposition memo](docs/decomposition-memo.md)
7. [Eval plan](docs/eval-plan.md)
8. [Production readiness plan](docs/production-readiness-plan.md)
9. [ADR 0001](docs/adr/0001-permission-aware-policy-pilot.md)
10. [Demo script](docs/demo-script.md)
11. [Limitations statement](docs/limitations-statement.md)
12. [Handover pack](docs/handover-pack.md)
13. [Runbook](docs/runbook.md)
14. [Expansion recommendation](docs/expansion-recommendation.md)

### Evidence by module
| Module | Evidence folder | Tag |
|---|---|---|
| 01 The forward deployed engineer role | [docs/01-the-forward-deployed-engineer-role](docs/01-the-forward-deployed-engineer-role/) | `module-01` |
| 02 Discovery for AI engagements | [docs/02-discovery-for-ai-engagements](docs/02-discovery-for-ai-engagements/) | `module-02` |
| 03 Data and feasibility assessment | [docs/03-data-and-feasibility-assessment](docs/03-data-and-feasibility-assessment/) | `module-03` |
| 04 Defining success with evals | [docs/04-defining-success-with-evals](docs/04-defining-success-with-evals/) | `module-04` |
| 05 From prototype to production | [docs/05-from-prototype-to-production](docs/05-from-prototype-to-production/) | `module-05` |
| 06 Demos, trade-offs and expectations | [docs/06-demos-trade-offs-and-expectations](docs/06-demos-trade-offs-and-expectations/) | `module-06` |
| 07 Handover, operations and expansion | [docs/07-handover-operations-and-expansion](docs/07-handover-operations-and-expansion/) | `module-07` |

## Prerequisites
- Git
- A Markdown viewer (GitHub renders everything, including tables and Mermaid diagrams)
- gitleaks (only needed for the secret scan)

## Using this repo
Clone it, then open the documents above in order. To check out a module's final state: `git checkout module-03`.

### Checks
~~~bash
# every module tag is on GitHub (expect module-01 to module-07)
git ls-remote --tags origin 'module-*'

# every evidence file has the five headings (prints nothing when all pass)
for f in docs/[0-9][0-9]-*/*.md; do
  for h in "## Goal" "## Steps taken" "## Commands" "## Results" "## Observations"; do
    grep -q "^$h" "$f" || echo "$f missing: $h"
  done
done

# no secrets in history
gitleaks git .
~~~
