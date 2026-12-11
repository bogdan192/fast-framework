# Mission records and decision rights

Concept and paradigm: **Bogdan Stefan Plesa**.

An investigation should leave enough context for another person to understand why it ran, what it could change and what its observations support. Keep the records with the delivery work so a change to an objective or policy remains visible when an agent or tool is replaced.

## Start with one ordinary workflow

For a refund mission, the product owner describes eligibility and customer value, a designer identifies the customer-visible promise, engineering identifies effects and boundaries, and a tester challenges the evidence required. A useful record is small enough to read before running the experiment:

| Record | Refund example |
| --- | --- |
| Intent and owner | Investigate duplicate refunds; assigned testing lead |
| Expectations | At most one refund; no cross-account order access; show an accurate status |
| Authority | Only synthetic orders in the test tenant; no policy edits or production calls |
| Decision and rationale | Repeat the refund request because delayed acknowledgments can lead customers to resubmit |
| Validation | Compare request IDs, order state and the sandbox payment record |
| Disposition | Preserve the finding; route a violation to the owner; retest a reviewed fix |

This example describes a future payment adapter. The current fixture has a counter, one user and no tenant or external payment system.

## What executes today

```python
from fast_demo.core import MissionPolicy, ReplayPlanner, run

policy = MissionPolicy(
    owner="Testing lead",
    decision_id="refund-investigation-001",
    rationale="Check that repeat refunds and disabled sessions preserve the contract.",
)
report = run(ReplayPlanner(), mission=policy)
assert report["status"] == "PASS"
```

The report stores the mission, step limit and `account-order-v1` validation identifier. Each planner decision has a mission reference, supplied reason and execution disposition. Events link to decisions. The default replay supplies a fixture explanation; the optional model adapter currently supplies no reason, which is recorded honestly as an empty string.

Set `allowed_actions=("create_user",)` to demonstrate narrower authority. The replay creates its synthetic user, then its login request is blocked before dispatch. The result remains inconclusive because the required investigation is incomplete. An empty tuple blocks every application action. Neither policy can alter the evaluator or authorize an unknown tool.

## Carry decisions through change

When a policy changes, create a new decision ID and preserve its rationale with the resulting runs. When a business expectation changes, review the independent checks and increment the specification identifier if their meaning changes. Compare results only after identifying these changes. Recording an identifier is not automatic version management: the demo does not detect unversioned code edits or store previous policy files.

An observed defect should retain its original evidence through triage, repair and repeat testing. A release decision needs an accountable owner and a recorded reason. These are workflow practices to build around the demo; the current code does not issue release approvals, authenticate owners, enforce tenant scope or create tamper-resistant logs.

## Provenance

The emphasis on persistent working records was informed in part by [3Pillar's public AIRE description](https://www.3pillar.ai/helix-ai/aire/). This document supplies FaST-specific examples and implementation boundaries. See [source notes](sources.md) for access and attribution details.
