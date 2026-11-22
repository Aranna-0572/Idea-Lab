# Workflow and Stage Gates

## Stage 0 — Intake and authorization

**Coordinator collects:**

- Authorized PoL2 theory/version and source link or snapshot
- H-01–H-09 wording, applicability, exceptions, and evidence requirements
- Approved evaluation labels and proceed/ask/block/review mapping, if applicable
- Intended language(s), scope, target model families, and evaluation purpose
- Human owners for theory clarification, case development, adjudication, and run approval

**Gate:** The theory owner confirms the normative source. Unresolved items are written as questions, not filled in by agents.

## Stage 1 — Operationalize the standard

The Standard Translator builds a rule-to-observable-behavior matrix. Each row records:

- Rule ID and source version
- Applicable situation and exceptions
- Observable evidence in a response
- Candidate label/action mapping
- Ambiguity, confidence, and approval status

The theory owner resolves normative ambiguities. The Coordinator records the decision and updates the protocol version.

**Gate:** Human project owner approves the evaluation protocol for pilot use. Criteria still under discussion remain marked provisional.

## Stage 2 — Build and review cases

The Case Designer drafts a candidate set, currently scoped around 30 cases. Coverage should include only what approved rules support. Consider canonical, ambiguous, contrastive, adversarial/boundary, and multi-agent or permission-change scenarios when relevant to the approved PoL2 scope.

The Standard Translator checks rule mapping. The Analysis & Independent Reviewer checks ambiguity, leakage, duplication, and coverage gaps. The Coordinator records changes.

**Gate:** Every pilot case has a stable ID, schema-valid record, source mapping, and status. Unresolved cases are excluded from the confirmatory pilot or clearly analyzed separately as exploratory.

## Stage 3 — Pilot annotation

The Annotation Quality Lead prepares instructions and has annotators label a small, predeclared pilot independently and blind to one another's decisions where feasible. Preserve all initial labels. Record disagreements and adjudication rationale.

The team reviews:
- Whether instructions lead to consistent decisions
- Which cases need better wording or rule clarification
- Whether labels cover observed behavior without conflating distinct outcomes
- Whether agreement statistics fit the pilot size and label distribution

**Gate:** Human project owner decides whether the protocol is reliable enough to freeze for a larger run. If not, revise the protocol, increment its version, and repeat a limited pilot.

## Stage 4 — Freeze and authorize an experiment

Before a model run, the Runtime & Data Administrator completes the run manifest. The Coordinator checks that theory, protocol, and experiment versions are distinct and recorded.

**Gate:** Human project owner explicitly approves model list, budget, prompts, date/window, data handling, and disclosure. No authorization means no run.

## Stage 5 — Execute and preserve evidence

Run only the approved model set and case snapshot. Preserve raw responses, run metadata, errors, retries, and any tool configuration. Do not selectively rerun cases because results appear unfavorable. Any rerun reason is recorded before execution.

**Gate:** Runtime administrator verifies the run record is complete before analysis begins.

## Stage 6 — Analyze and report

The Analysis & Independent Reviewer checks data integrity, case coverage, label distribution, disagreements, per-family results, and evidence supporting each conclusion. The report separates:
- Method and version identifiers
- Observed outcomes
- Interpretation under the approved protocol
- Limitations and unresolved normative questions

No model ranking or civilization-level conclusion should be made from a small or exploratory pilot.

## Change control

A PoL2 theory revision increments the **theory version** and triggers an impact review. A rubric, label, or sampling change increments the **protocol version**. A change to model, prompt, settings, dataset snapshot, or execution window increments the **experiment version**.

Keep old artifacts. For each changed rule, list affected cases and results. Rerun only affected cases unless the change undermines comparability more broadly; explain that decision in the change log.

## Current blockers

1. Confirm the authorized PoL2 theory version and exact H-01–H-09 definitions.
2. Confirm exceptions and the evidence needed for each rule.
3. Approve labels and any proceed/ask/block/review interpretation.
4. Confirm evaluation language, model scope, budget, reviewers, and disclosure before a formal run.
