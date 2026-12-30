# AURA — Task-Agent Research Prototype

### Check Before You Trust: Independent Verification and Bounded Retry in a Small Task-Agent Prototype

**Author:** Al Muhimen Sieam  
**Affiliation:** BSc in Computing and Information System, Daffodil International University

---

## Abstract

AURA is a small task-agent prototype designed to improve the reliability of task execution through independent verification and bounded retry.

The system follows a six-stage workflow: Plan, Approve, Execute, Verify, Retry, and Remember.

It checks whether an executed result is correct using a second verification route. If verification fails, the system attempts to recover the task using an alternative number-reading method.

Experiments were conducted on 200 synthetic CSV tasks. Without verification, 18.5% of results were silently incorrect. With verification and retry, all 200 tasks were completed correctly in the tested setup.

The experiments also revealed an important limitation: two independent-looking parsers can share the same incorrect assumption.

## Research Objectives

This research investigates:

1. Can independent verification reduce silently incorrect results?
2. Can a bounded retry mechanism recover failed tasks?
3. Can remembering previous outcomes reduce unnecessary retries?

## AURA Architecture

AURA follows six stages:

| Stage | Description |
|---|---|
| 1. Plan | Creates a task plan using keyword-based rules. |
| 2. Approve | Waits for user approval before execution. |
| 3. Execute | Runs the permitted tool. |
| 4. Verify | Checks the result using a second parsing route. |
| 5. Retry | Attempts recovery when verification fails. |
| 6. Remember | Stores previous outcomes for adaptive decisions. |

## Experimental Methodology

- Total tasks: 200
- Random seeds: 5
- Tasks per seed: 40
- Input format: Synthetic CSV files
- Operations: Sum, Average, Maximum, and Minimum
- Verification tolerance: 1 part in a billion
- Maximum attempts: 2

The experiments included plain numeric values, formatted numbers, and unreadable cells.

## Experimental Results

| Configuration | Correct Results | Silently Wrong | Visible Failures |
|---|---:|---:|---:|
| No Verification | 81.5% | 18.5% | 0% |
| Verification, No Retry | 75% | 0% | 25% |
| Fixed Retry | 100% | 0% | 0% |
| Adaptive Retry | 100% | 0% | 0% |

Adaptive retry reduced retries from 10 to 1 per 40 tasks in the tested configuration.

## Key Findings

- Independent verification eliminated silently wrong results in the main experiment.
- Verification alone did not increase the number of correctly completed tasks.
- Bounded retry recovered the failed tasks in the tested setup.
- Adaptive memory reduced unnecessary retries.
- Shared assumptions between parsers can still cause verification failures.

## Limitations

- Experiments used synthetic CSV data.
- The prototype used keyword-based planning rather than a language model.
- The format probe was small.
- The correction was developed after observing the initial results.
- No real-user study or production deployment was conducted.
- The results should not be generalized beyond the tested setup.

## Reproducibility

The research code is organized around the following scripts:

```bash
python research/benchmark.py
python research/stress_formats.py
pytest
```

The experiments use fixed random seeds to make the generated tasks reproducible.

## Future Research

Possible future directions include:

- Testing AURA with real user tasks and files.
- Comparing rule-based and model-based planning.
- Using independently developed verification components.
- Testing more complex task-agent architectures.
- Investigating stronger error detection and recovery mechanisms.

## Research Paper

The full research paper will be available in the `paper/` directory.

## Acknowledgement

Claude (Anthropic) was used to help build the prototype, run experiments, and draft the research paper.

## Keywords

Task Agents, Independent Verification, Bounded Retry, Self-Correction, Reproducibility, AI Systems.
