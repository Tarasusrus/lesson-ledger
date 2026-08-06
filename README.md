# Lesson Ledger

**Probation period for agent memory.**

Your code has CI. Your agent's memory doesn't. This is that CI.

## The problem

A self-improving agent processes a stream of tasks, makes mistakes, and writes itself notes: *"next time in this situation, do X."* Those notes go straight into the prompt and shape every future decision.

Nobody ever checks them.

The agent failed once, invented a rule on the spot, and now believes it forever. A month later the notebook holds two hundred rules, half of them superstition — *"don't deploy on Fridays, because that one time..."*. The notebook is bloated, ships with every request, costs money, and confuses the agent more than it helps.

## The idea

A new lesson does not enter memory immediately. It serves a probation period.

The lesson is applied to a fraction of incoming tasks. The delta accumulates on the live stream. Promotion happens by sequential test — and only then does it become part of how the agent behaves.

- Didn't help → rejected, with the numbers on record.
- Helped, then stopped helping (the project moved on) → retires on its own.

Lesson lifecycle: `candidate → probation → active → deprecated → retired`

## The claim

> A lesson an agent extracts from its own mistake is a **hypothesis, not a fact**. A significant share of such lessons are neutral or harmful. Memory that admits by evidence beats memory that merely accumulates.

## What gets measured

Three branches over the same task stream:

| Branch | Memory |
|---|---|
| A | empty (baseline) |
| B | accumulate everything (what most systems do today) |
| C | probation-gated |

Beating **B** is the point. Beating A is trivial.

| Metric | What it says |
|---|---|
| macro-F1 on forward-holdout (tasks strictly later in time) | cold vs trained memory |
| **lesson precision** — share of promoted lessons whose delta stayed positive on the final holdout | how many "lessons" were false discoveries |
| gate reject rate + mean delta of rejected | proof the garbage existed and got caught |
| active memory size over time | B grows linearly; C plateaus |
| success rate at a fixed token budget | guards against the degenerate "inject everything" solution |

## Task stream

GitHub issue triage on a live OSS repository — component, severity, duplicate.

Chosen for four properties, all required:

1. **Free objective ground truth.** Labels and duplicate links come from real maintainers. No LLM-as-judge, whose noise is the same order of magnitude as the effect we're measuring.
2. **Replay is cheap and side-effect free.** Re-running a task is one classification call.
3. **Volume and a natural temporal split.** Thousands of tasks; train/holdout cuts by date.
4. **Real drift.** Repos rename components and change labeling policy, so lesson staleness gets demonstrated on genuine data rather than a staged example.

## Evaluation protocol (proposed, not yet validated)

Working hypothesis for how the stream is replayed. Everything here is subject to change once we look at real label data — the point of writing it down now is that the failure modes below decide whether any measured delta means anything.

**What the agent sees.** An issue as it existed at creation time: title, body, author, timestamp. It predicts component, severity, and duplicate-of. Ground truth is what maintainers eventually assigned, and it is never shown, before or after the prediction.

**What must be stripped, or the answer leaks.** Labels and the events that added them. Every comment posted after issue creation — maintainers routinely write *"this is component X, dup of #123"* in plain text. The closing PR link and the fact of closure. Later edits to the issue body. Anything authored by bots.

**Which issues count.** Unlabeled and sloppily labeled issues are excluded up front, by a formal rule fixed before the run — never because the agent did badly on them. Otherwise the eval set gets fitted to the result.

**Time.** The stream runs in chronological order. Lessons form on earlier issues, scoring happens on later ones the agent has not seen. No shuffling: a lesson derived from the future would "predict" the past and the whole delta would be an artifact.

**Floor.** A dumb baseline (tf-idf + logistic regression) runs on the same split. If the agent cannot beat it, the memory question is moot and we say so.

**Open.** Label discipline varies by repository and is unverified. If it turns out to be noisy, the fix is a different repository, not a rescued metric.

## Built on prior work

Assembled openly, with attribution:

- **Write admission gating** — [SEDM](https://arxiv.org/abs/2509.09498)
- **Per-item helpful/harmful counters and retirement** — [ACE](https://arxiv.org/abs/2510.04618)
- **Per-component credit instead of task-level reward** (the Memory-Reward Trap) — [RoMeRL](https://arxiv.org/html/2608.02508)

**What's ours:** online probation on the live stream instead of offline counterfactual replay. SEDM replays N tasks per candidate lesson — thousands of runs. Probation gets the same signal at roughly zero additional cost, which is what makes the mechanism buildable in two weeks. Plus the provenance ledger: which mistake each lesson came from, what it cost in tokens, what it changed, how often it has fired since, and when it died.

## Memory schema

Entities: `Task, Outcome, Lesson, Scope, Trial`
Edges: `derived_from, validated_by, supersedes, contradicts, applied_to, retired_by`

## Status

Early. Built for [Hacker Sprint 2](https://podlodka.io/aiclub) (Podlodka AI Club), autumn 2026.

## License

MIT
