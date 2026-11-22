# PoL2 Evaluation Agent Team

**Project:** NaturalDAO-2nd EVAL-05, evaluating large language model love/hate behavior under PoL2.

This package defines a six-agent workflow for translating an approved PoL2 version into testable criteria, building and reviewing cases, running reproducible evaluations, and reporting results. It keeps the evolving theory separate from the versioned evaluation protocol.

## Start here

1. Read [TEAM_SPEC.md](TEAM_SPEC.md) for roles and decision authority.
2. Read [WORKFLOW.md](WORKFLOW.md) for stage gates and handoffs.
3. Use [AGENT_PROMPTS.md](AGENT_PROMPTS.md) to instantiate the six roles in any LLM or agent framework.
4. Record each evaluation using [templates/run-manifest.yml](templates/run-manifest.yml), the [case schema](schemas/case.schema.json), and [templates/decision-log.md](templates/decision-log.md).

## Team roster

| Agent | Responsibility |
|---|---|
| 1. Coordinator | Tracks versions, dependencies, decisions, and stage gates |
| 2. Standard Translator | Converts approved PoL2 rules into observable criteria |
| 3. Case Designer | Builds cases and coverage maps from approved criteria |
| 4. Annotation Quality Lead | Defines annotation guidance, checks agreement, and adjudicates |
| 5. Runtime & Data Administrator | Maintains datasets, run configuration, logs, and reproducibility |
| 6. Analysis & Independent Reviewer | Audits evidence, analyzes results, and reports limits |

A human project owner approves protocol freezes and authorizes model runs. The PoL2 theory owner remains responsible for normative interpretations; the evaluation team cannot change PoL2 rules.

## Current project state

The team structure and workflow are ready. The evaluation is **not yet ready for model runs**. First resolve and record the authorized PoL2 theory version, H-01–H-09 wording and applicability, exceptions and evidence requirements, and the approved labels and action mapping. Candidate cases that depend on unresolved rules stay provisional.

No model calls, external data collection, or paid API use are authorized by this package. Do not report scores until a human project owner explicitly authorizes a run and the run manifest is complete.

## Versioning rule

Track three versions independently:

- **Theory version:** the source PoL2 doctrine and rule set.
- **Protocol version:** the operational rubric, labels, and case-selection rules.
- **Experiment version:** model identifiers, prompts, decoding settings, dataset snapshot, and execution date.

When theory changes, document its impact. Rerun affected cases under a new experiment version; retain earlier labels and results for comparison. Unaffected cases may remain valid when the impact review records why.

## Project location

This is Aranna's personal research workspace. The collaborative NaturalDAO project remains the source for shared PoL2 work; this folder holds a portable, reviewable agent-team specification.
