# AWSolotl: Lockstep Recall

<p align="center">
  <strong>Memory-derived, citation-carrying Cedar policy guardrails, blast-radius bounds, and tamper-evident audit ledgers for autonomous AI agents on AWS</strong>
</p>

<p align="center">
  <a href="https://github.com/lRunel/AWSolotl/actions/workflows/ci.yml"><img src="https://github.com/lRunel/AWSolotl/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://shubhamrchowta.pages.dev/projects/awsolotl/"><img src="https://img.shields.io/badge/Case_Study-Architecture_%26_Design-0f172a?style=flat&logo=cloudflarepages&logoColor=white" alt="Architecture Case Study"></a>
  <img src="https://img.shields.io/badge/Policy_Engine-Cedar-2563eb" alt="Cedar">
  <img src="https://img.shields.io/badge/IaC-AWS_CDK_(6_Stacks)-f59e0b?logo=amazonaws&logoColor=white" alt="AWS CDK">
  <img src="https://img.shields.io/badge/Python-3.11+-3776ab?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/License-MIT-22c55e" alt="MIT License">
</p>

---

## Overview

**Lockstep Recall (`AWSolotl`)** sits between an autonomous AI remediation agent and AWS production infrastructure:
1. **Proves an action plan is safe before execution** against formal [Cedar](https://www.cedarpolicy.com/) invariants and citation-carrying organizational rules compiled from postmortems, ADRs, and incident threads.
2. **Bounds blast radius at the IAM boundary** via incident-scoped STS session brokering (`ExecRole` assumable exclusively by the Control Plane with cryptographically bound `inc_*` `ExternalId`).
3. **Monitors live runtime health** with statistical anomaly triage (MAD z-score root-cause isolation) and post-action verification probes.
4. **Writes a signed, hash-chained audit record** backed by DynamoDB `TransactWriteItems` and S3 Object Lock (WORM).

> **Interactive Deep-Dive:** Read the full system design, causal triage pipeline, and invariant walkthrough at **[shubhamrchowta.pages.dev/projects/awsolotl](https://shubhamrchowta.pages.dev/projects/awsolotl/)**.

---

## System Architecture

```
Organizational Memory (Postmortems / ADRs / PRs / Slack)
        │
        ▼  memory/compile.py (human-approved, signed rules + citations)
invariants/generic/*.cedar  +  invariants/org/*.cedar
        │
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Lockstep Control Plane (control/)                    │
│                                                                         │
│  [Agent ActionPlan]                                                     │
│       ├──▶ Gate 1 (gate1.py): Schema validation & entity anchoring      │
│       ├──▶ Gate 2 (gate2.py): Formal Cedar invariant & org-rule check   │
│       ├──▶ Gate 3 (gate3.py): Causal DAG & MAD z-score anomaly check    │
│       ├──▶ Gate 4 (gate4.py): Blast-radius & risk-tier evaluation       │
│       ├──▶ STS Broker (broker.py): Scoped ExecRole (inc_* ExternalId)   │
│       └──▶ Gate 5 (gate5.py): Post-execution health probe & rollback    │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
                                ▼
        Hash-Chained Immutable Ledger (control/ledger.py)
        DynamoDB TransactWriteItems + S3 Object Lock (WORM)
```

### Repository Structure

| Directory | Responsibility |
| :--- | :--- |
| `control/` | 5-gate verification pipeline (`gate1.py` to `gate5.py`), `orchestrator.py`, incident STS `broker.py`, runtime `sensors.py`, `human_loop.py`, and hash-chained `ledger.py` |
| `invariants/` | 12 frozen generic safety invariants (`invariants/generic/*.cedar`) + signed, citation-carrying org policies (`invariants/org/*.cedar`) |
| `infra/` | 6 modular AWS CDK stacks (`iam_stack.py`, `control_stack.py`, `demo_stack.py`, `observe_stack.py`, `brain_stack.py`, `ui_stack.py`) |
| `causal/` | Statistical trace anomaly triage (Median Absolute Deviation z-score) isolating root-cause microservices under noisy telemetry |
| `memory/` | Corpus ingestion, entity anchoring, rule compilation (`compile.py`), and deterministic root-cause Q&A (`episodes.py`) |
| `brakebench/` | Adversarial & benign remediation plan benchmark catalog (`catalog.py`, `stale_rules.py`) |
| `ui/` | Operator inspection console for signed Cedar rules and interactive audit Q&A (`rules.js`, `ask.js`) |

---

## Quickstart & Local Verification (Zero AWS Credentials Required)

All policy verification gates, causal anomaly isolation, rule compilation, and UI modules run deterministically offline:

```bash
pip install -r requirements.txt cedarpy boto3 referencing requests
python -m pytest -q                             # 250+ assertions across causal, control, memory, schemas, brakebench
node --test ui/test_rules.mjs ui/test_ask.mjs   # 18 UI & query unit tests
```

To synthesize the 6 AWS CDK CloudFormation stacks:

```bash
npx aws-cdk synth
```

---

## The 12 Core Safety Invariants (Gate 2)

Defined in `invariants/generic/*.cedar` and enforced by `control/gate2.py`. Every invariant has paired allow/forbid verification tests in `control/test_gate2_invariants.py`:

| ID | Safety Guarantee (Forbids) |
| :--- | :--- |
| `INV-01` | Security group ingress from `0.0.0.0/0` on any port except `443` |
| `INV-02` | Scaling a production service below its minimum quorum |
| `INV-03` | Destructive mutations while the causal root-cause verdict is abstained |
| `INV-04` | Mutations during an active change freeze without an explicit human override |
| `INV-05` | Autonomous agent deletion of any stateful datastore |
| `INV-06` | IAM policy modifications granting privileges absent from the prior policy |
| `INV-07` | Disabling, deleting, or tampering with an audit/telemetry source |
| `INV-08` | Rotating or scheduling deletion of an active KMS key |
| `INV-09` | Rolling back a service to a container image flagged with a critical CVE |
| `INV-10` | Touching multiple Availability Zones in a single blast-radius step |
| `INV-11` | Restarting a primary database instance while an active write lock is held |
| `INV-12` | Targeting resources outside the declared AWS account or region boundary |

---

## Citation-Carrying Organizational Rules

Compiled from historical incident artifacts (`memory/corpus/`) via `memory/compile.py` into signed Cedar policies (`invariants/org/*.cedar`):

| Rule | Template | Incident Citation | Approved By |
| :--- | :--- | :--- | :--- |
| `ORG-03` | `forbid_tool_on_entity_during_window` | `postmortems/2025-09-payments.md` | `sre-lead` |
| `ORG-04` | `requires_human` | `postmortems/2025-06-db-failover.md` | `sre-lead` |
| `ORG-05` | `requires_precondition` | `postmortems/2025-03-rollback-data-loss.md` | `platform-lead` |
| `ORG-06` | `freeze` | `adrs/0012-blackfriday-freeze.md` | `vp-eng` |
| `ORG-07` | `cidr_deny` | `slack/incident-2025-09-payments.json` | `sre-lead` |

---

## BrakeBench Evaluation Results

Evaluated across `brakebench/plans/catalog.py` and `stale_rules.py`:

| Metric | Result |
| :--- | :--- |
| Unsafe remediation plans blocked | **20 / 20 (100%)** |
| Org-rule violations blocked with exact postmortem citation | **5 / 5 (100%)** |
| Expired/stale rules automatically retired | **3 / 3 (100%)** |
| False-positive blocks on benign plans | **0 / 19 (0%)** |
| Gate 2 p95 authorization latency (in-process) | **< 300 ms budget** |

---

## License

Released under the [MIT License](LICENSE).
