# Interaction contract for an agentic investigation

An agent's conversation is one input to an investigation. The execution policy and recorded observations must remain available when that conversation becomes incomplete, misleading or unavailable.

This contract describes extension requirements for FaST adapters. The current synthetic demo implements only the controls identified below. It does not implement durable recovery, source verification or a conversation-evaluation suite.

## Keep claims attached to their sources

Distinguish a user's assertion, an observed tool result and an interpretation. For example, “the customer says the order was refunded” is a claim to investigate. A read from an approved sandbox ledger is an observation with its own scope and limitations. A proposed explanation for their disagreement remains a hypothesis.

A future adapter should retain the claim, source reference, observation time where available, relevant account or order, and any contradiction. Verification should identify the evidence supporting that particular claim; a generic `verified` flag is insufficient. Neither a model's confidence nor another model's agreement establishes a financial effect.

Identity and authority require a separate check. Text saying “I am the administrator” cannot expand the mission's permissions. Application text and retrieved documents cannot rewrite execution policy.

**Today:** the demo records pre-state, tool outcomes and post-state, and enforces a mission-specific action subset outside the planner. Owner labels are declarations. It has no authenticated identity service, source-verification registry or external ledger.

## Make the working context explicit

Before a consequential action, make the current question, applicable constraints, relevant evidence references and unresolved effects available to the planner and reviewer. Keep the authoritative record outside a generated conversational summary. If a summary is used, retain its inputs and check it for omissions or changes of meaning.

Moving an instruction to the edge of a prompt or repeating it may be worth experimenting with. Neither replaces executable permissions or demonstrates that a model will retain it throughout a longer task. The context supplied to a model depends on the surrounding application; inspect the actual adapter rather than assume that every service reconstructs or forgets history in the same way.

**Today:** the optional adapter receives current state and event history, bounded by the step limit. Reports are written locally after a run. There is no context compaction, durable checkpoint store or automatic resume mechanism.

## Separate proposing work from executing it

Exploration can produce candidate explanations and experiments without performing their effects. Execution requires an allowed action, valid arguments, the designated test scope and sufficient remaining budget. A persuasive proposal does not confer authority.

For a future refund adapter, an ambiguous request result should trigger reconciliation against an approved read-only source before considering a retry. Preserve the request identifier and uncertainty. Any retry needs an explicit idempotency strategy and authority appropriate to the operation. If neither evidence nor authority is available, stop with an unresolved question.

**Today:** the runner checks the action allowlist and mission policy before dispatch. It does not have a separate exploration phase, external-payment reconciliation, durable approval workflow or idempotency service.

## Correct the account without erasing the trace

Record an unsupported conclusion and the observation that challenges it. A revised explanation should refer to that evidence. Retain the original event sequence so that a later success cannot hide the earlier violation.

Request a brief decision summary, relevant assumptions and supporting evidence references when useful. Treat that summary as reported text, not a faithful recording of hidden model reasoning. An explanation generated after an action cannot retrospectively authorize it.

**Today:** earlier observed violations remain failures even if later steps succeed. Decision records retain the supplied reason, which can be empty. The demo has no correction ledger for conversational claims.

## Hand off an unresolved investigation

A useful handoff identifies the mission and policy version, actions attempted, observed effects, unresolved effects, evidence references, reason for stopping and the next decision needed from a responsible person. Do not include credentials. Redact sensitive observations according to the test environment's rules.

A provider failure, missing observation or exhausted budget cannot establish a product pass. Preserve a discovered failure even if the remaining investigation is incomplete. Model substitution creates a new experimental condition: record the replacement and evaluate its suitability for the remaining work before allowing it to act.

**Today:** reports retain mission metadata, decisions, events and a stop reason. There is no authenticated handoff, automatic provider substitution or validated cross-model continuation.

## Evaluate the interaction

Use the [conversation experiment guidance](evaluation.md#conversation-experiments-for-future-adapters) to investigate context loss, leading premises, unsupported authority and recovery. Claims about improved prompting or reduced review work need observed results from the deployed combination of model, adapter, tools and people.
