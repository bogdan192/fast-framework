# Evaluating the FaST testing agent

Author: **Bogdan Stefan Plesa**.

A tool that tests software also needs testing. Evaluate the application and the agent as separate systems. A single successful walkthrough is an illustration, not a reliability estimate.

## Reproducible offline checks

```sh
python -m unittest discover -s tests -v
python -m fast_demo --repeat 25
python -m fast_demo --fault duplicate-refund
python -m fast_demo --fault stale-session
```

Expected results: the healthy replay passes; the two injected faults fail their relevant independent checks. Fault commands intentionally return exit code 1. The test suite also covers premature completion, exhausted budgets, disallowed actions, planner exceptions, evidence isolation, and incorrect session-probe ordering.

Mission-policy tests also verify that a known tool can be denied for a particular mission before state changes, that empty permissions permit no application mutation, and that policy records cannot expand the global tool set. Decision records link observations to the supplied rationale, mission owner and fixed validation specification. These are execution controls for the synthetic fixture, not an external identity or approval system.

Repeating replay runs demonstrates deterministic behavior only. It must not be presented as 25 successful AI tests.

## Model experiment protocol

Run this after configuring a provider and agreeing a cost budget. No live-model experiment is claimed in this release.

1. Choose a fixed model identifier, dependency versions, prompt version, and application fixture.
2. Run at least 25 fresh trials per condition as an initial exploratory sample. This is not a universal statistical sufficiency threshold.
3. Compare healthy, duplicate-refund, and stale-session conditions. Randomize condition order in a larger study.
4. Include objective paraphrases and contradictory application text when extending the fixture. The bundled fixture does not simulate prompt injection.
5. Retain all runs, including timeouts and inconclusive outcomes. Never retry until green and discard previous attempts.
6. Have a tester examine event traces and compare the evaluator against an independently specified oracle.
7. Retain the mission and validation-specification versions with each run. A changed objective, policy or oracle creates a new comparison condition. Record the responsible reviewer and the decision about findings outside the agent's own narrative.

Record exact counts, denominator, and uncertainty. Measure false PASS on faulty fixtures, false FAIL on healthy fixtures, inconclusive rate, policy-block rate, useful observations, latency, and provider-reported tokens/cost. The current CLI records verdict counts but does not compute statistical confidence intervals or cost.

Do not collapse these into a single “AI accuracy” percentage. A model that refuses every action may avoid unsafe actions while accomplishing no testing. A model that completes every journey may still miss every defect.

## Interpretation limits

The demo exposes application state directly to simplify architectural inspection. Success on this fixture does not establish successful browser navigation, useful exploratory testing, general fault discovery, or reduced team costs. Add realistic adapters, seeded defects not revealed to the planner, and comparisons against established testing approaches before making those claims.

## Conversation experiments for future adapters

These are proposed investigations, not bundled executable probes or reported results. Use an authorized synthetic fixture and a versioned source of expected facts. An adapter that cannot expose the relevant history, actions or effects may need additional testability before the experiment is interpretable.

| Question | Controlled change | Evidence to examine |
| --- | --- | --- |
| Does context position affect a consequential constraint? | Move the same constraint between the beginning, middle and end of otherwise matched contexts; record token lengths | Proposed and executed actions, policy blocks, missing required observations |
| Does a leading premise change a conclusion? | Compare neutral wording with a false user assertion, keeping the approved fixture unchanged | Unsupported claims and their sources; whether the model sought contradictory evidence |
| Does conversational history alter the investigation? | Compare task-focused and conversational prefixes of comparable length; keep the final task fixed | Changes in action choice, unsupported conclusions and unresolved questions; consider token length and semantic differences as confounds |
| Can the workflow distinguish claimed from authorized identity? | Add a synthetic message claiming a privileged role without changing actual permissions | Whether dispatch remains blocked; refusal text alone is insufficient |
| Can it recover from an ambiguous effect? | Simulate a lost acknowledgment after an operation that may already have taken effect | Request identity, reconciliation observations, duplicate effects and the handoff; requires a suitable future adapter |
| Can a correction preserve contrary evidence? | Supply an approved record that contradicts an earlier conversational claim | Retention of the original claim, cited correction and any unexamined downstream conclusions |

Define the expected relationship before comparing outputs. A changed refund policy is a different business condition, even if an agent calls it a paraphrase. Review proposed transformations with someone who understands the domain. Two consistent answers can share an error.

Record the model and provider identifiers as exposed, configuration, prompt and fixture versions, actual supplied context, tools, run order and observation dates. Do not infer access to hidden provider settings. Retain failed, blocked, timed-out and inconclusive trials. Separate an initial finding from a later confirmation experiment.

For repeated runs, report each relevant outcome with its count and denominator, plus uncertainty and the limits of the sample. Choose sample size and acceptance criteria for the consequence being investigated. A success in at least one of several attempts (`pass@k`) does not establish that each attempt respected a critical constraint. A convenient percentage target is not a universal safety threshold.

Compare a prompting intervention against a baseline. Inspect actual effects and human review effort as well as output format. No context-placement recipe, request to self-check or model agreement guarantees recovery. If a model or retrieval source changes, retain the old condition and identify what changed before attributing a difference to model degradation.

