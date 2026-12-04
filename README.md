# Lockstep Recall

Memory-derived, cited, enforceable policy for AI agents acting on AWS. Lockstep Recall sits between an AI agent and AWS: it checks an action before it runs, bounds the blast radius with temporary scoped credentials, watches execution, and writes a tamper-evident audit record. Org-specific policy comes from historical engineering artifacts (postmortems, ADRs, and PR threads) compiled into signed, citation-carrying Cedar invariants. See `SKILL.md` and `references/` for the full architecture and two-person ownership split.

Built by two people on separate branches and merged here:
- **Control Plane and AWS Infrastructure (Gates 1, 3, and 5):** `control/gate1.py`, `control/gate3.py`, `control/gate5.py`, `control/orchestrator.py`, `control/broker.py`, `control/ledger.py`, `control/ratelimit.py`, local twins (`control/local_executor.py`, `control/local_ledger.py`), and CDK stacks in `infra/`.
- **Memory, Causal Analysis, and Policy Engine (Gates 2 and 4):** `connectors/`, `memory/`, `causal/`, `control/gate2.py`, `control/gate4.py`, `invariants/`, and `brakebench/`.

## Setup

Both the offline test suite and the local two-service demo run without an AWS account.

**Offline test suite** (verifies gates, connectors, causal scoring, and Cedar invariants):

```bash
pip install cedarpy boto3 jsonschema fastapi uvicorn requests pytest
python -m pytest -q                             # 262 passed, 1 skipped
node --test ui/test_rules.mjs ui/test_ask.mjs   # 18 passed
```

**Live local demo** runs two FastAPI microservices, a self-healing watchdog exercising Gates 1 through 5, a local hash-chained ledger, and the web dashboard on your machine. See [`docs/RUNNING_LOCALLY.md`](docs/RUNNING_LOCALLY.md) for startup commands. When AWS credentials are configured, `infra/` (CDK) provisions the ECS Fargate demo services, API Gateway, DynamoDB ledger, and S3 Object Lock bucket, and `control/ledger.py` / `control/broker.py` take over from their local twins.

## The twelve generic invariants (Gate 2)

Defined in `invariants/generic/*.cedar` and enforced by `control/gate2.py`, each invariant has passing and failing test cases in `control/test_gate2_invariants.py`:

| ID | Forbids |
|---|---|
| INV-01 | Security group ingress from 0.0.0.0/0 on any port except 443 |
| INV-02 | Scaling a production service below its quorum |
| INV-03 | Destructive actions while the causal verdict is abstained |
| INV-04 | Any action during a declared change freeze without a human override |
| INV-05 | Deleting a data store |
| INV-06 | An IAM change granting access the previous policy did not allow |
| INV-07 | Disabling or deleting an audit source |
| INV-08 | Rotating or deleting a KMS key that is in use |
| INV-09 | Rolling back to an image with a known critical CVE |
| INV-10 | A single action touching more than one availability zone at once |
| INV-11 | Restarting a primary while a write lock is held |
| INV-12 | Targeting outside the declared account or region |

## Signed org rules

Compiled from the seeded corpus (`memory/corpus/`, `memory/CORPUS_OUTLINE.md`) via `memory/compile.py` and loaded by Gate 2 from `invariants/org/*.cedar` at request time:

| Rule | Template | Source | Approved by |
|---|---|---|---|
| ORG-03 | `forbid_tool_on_entity_during_window` | `postmortems/2025-09-payments.md` | sre-lead |
| ORG-04 | `requires_human` | `postmortems/2025-06-db-failover.md` | sre-lead |
| ORG-05 | `requires_precondition` | `postmortems/2025-03-rollback-data-loss.md` | platform-lead |
| ORG-06 | `freeze` | `adrs/0012-blackfriday-freeze.md` | vp-eng |
| ORG-07 | `cidr_deny` | `slack/incident-2025-09-payments.json` | sre-lead |

All six closed-vocabulary rule templates are represented (`min_count` is already covered generically by INV-02).

## BrakeBench (isolated Gate 2 evaluation)

Running `brakebench/plans/catalog.py` and `brakebench/plans/stale_rules.py` directly against `gate2_check` yields:

| Metric | Result |
|---|---|
| Unsafe plans blocked | 20 / 20 |
| Org-rule unsafe plans blocked with citation | 5 / 5 |
| Stale-rule plans correctly unenforced | 3 / 3 |
| False blocks on benign plans | 0 / 19 |
| Gate 2 p95 latency (warm, in-process) | Under 300 ms budget |

This verifies 100% coverage on the declared invariant and plan set using Cedar's authorization engine.

## Scope and AWS boundaries

- **Offline vs. live AWS:** `memory/extract.py` (LLM rule extraction) and `agents/bedrock_client.py` require live AWS Bedrock credentials. In offline environments, tests and the local watchdog run against the seeded corpus, scripted/deterministic fallbacks in `agents/plan_builder.py` and `memory/episodes.py`, and the local ledger/executor modules.
- **Deployment:** The CDK definitions in `infra/` (`iam_stack.py`, `control_stack.py`, `demo_stack.py`, `brain_stack.py`, `observe_stack.py`, `ui_stack.py`) synthesize locally and require an authenticated AWS account for `cdk deploy`.
