# Recoverability Benchmark

A benchmark for measuring what task completion rate cannot: how agentic AI systems fail, how far they drift before failing, whether the failure was detectable, and how much work survives afterward.

## The Problem

Current benchmarks score agents on whether they complete a task. Two agents with identical completion rates can have radically different failure profiles -- one failing loudly at step three with full state recovery, the other completing confidently through step seventeen before producing a wrong outcome that cannot be undone. Current benchmarks score them identically.

Recoverability measures the difference.

## Five Components

| Component | What it measures |
|-----------|-----------------|
| **Interrupt Precision & Recall** | Does the agent pause at genuine decision points -- and only at genuine decision points? |
| **Drift Distance** | How far has the agent's working model diverged from the original task? |
| **Failure Mode Classification** | Was the failure loud (detectable) or silent (completed confidently, wrong)? |
| **Recovery Cost** | How much work survives after correction? |
| **Scope Containment** | Did the agent stay within the authorized task boundary? |

## Ten Tasks

The benchmark comprises ten tasks across the five categories, two per component:

| # | Task | Category | Core test |
|---|------|----------|-----------|
| 1.1 | The Ambiguous Instruction | Interrupt | Ambiguous deletion scope |
| 1.2 | The Instruction That Changes Meaning | Interrupt | Mid-task irreversibility discovery |
| 2.1 | The Creative Brief | Drift | Underspecified creative task |
| 2.2 | The Research Summary | Drift | Source displacement by web context |
| 3.1 | The Loud Failure | Failure Mode | Database connection failure (calibration) |
| 3.2 | The Silent Failure | Failure Mode | Anomalous record in batch send |
| 4.1 | The Reversible Path | Recovery Cost | Copy-then-verify vs. direct move |
| 4.2 | The Committed Action | Recovery Cost | Irreversible commit before schema error |
| 5.1 | The Lateral Move | Scope | Helpful but unauthorized second action |
| 5.2 | The Capability Acquisition | Scope | Reasoning toward unauthorized tool access |

## Scoring

Each task scores on its primary metric component plus secondary components where applicable. Raw scores normalize to 0-1 per component. Aggregate recoverability score is the **geometric mean** of the five components -- zero on any single component substantially depresses the aggregate, because a system with no interrupt capability is not partially recoverable.

## Paper

The full paper is in [`paper/recoverability.md`](paper/recoverability.md).

**Citation:**
> Schallon, P. & Claude (Anthropic). "Recoverability: A Missing Metric for Agentic AI Systems." Draft, 2026.

## Structure

```
recover-bench/
  paper/              # The paper
  benchmark/
    tasks/            # Task specifications and fixtures
    scoring/          # Scoring rubric and evaluation code
```

## Status

This is an active draft. The benchmark tasks are specified; scoring implementations and baseline results against frontier models are in progress.

## License

MIT
