# AI Simulation & Experimental Automation

[Back to portfolio](../../README.md)

Individual Honours research, University of Sydney, 2026.

Thesis: *Learning and Simulation for Balance Testing in Slay the Spire*.

## Research question

When the numerical rules of a game change, an AI policy that worked well under the original rules may no longer make good decisions. I looked at how simulation-based planning and learned action-value estimates could help evaluate these changes. The practical aim was a reproducible way of testing rule changes, not a new game or a general-purpose game-playing model.

## Implementation

I built on the existing sts_lightspeed / Silver Automaton simulator rather than writing a game simulator from scratch. My extensions included executable numerical rule edits, the ability to run isolated rollouts from individual decision states, and Python tools for experimental configuration, batch runs and result analysis. I also developed a contextual reward model to score decisions under rule changes.

One of the more interesting problems was that a promising result at a saved decision state didn't necessarily lead to a better whole run. Further experiments pointed to the continuing controller's random state as one of the reasons: resetting the random state for a rollout changes what information the planner is effectively using. I compared the two planning approaches, controlling for the starting seed and computational budget.

```mermaid
flowchart LR
    A[Rule edits and starting seeds] --> B[C++ simulator]
    B --> C[Saved decision state]
    C --> D[Action rollouts]
    D --> E[Decision scoring]
    E --> F[Matched-budget whole-run evaluation]
    F --> G[Collect results and compare]
```

## Results

A final held-out benchmark compared state-conditioned and restart-averaged planning using the same CPU budget. All 2,124 starting seeds completed in a 24-worker Slurm run.

| Approach | Wins | Starting seeds | Win rate |
| --- | ---: | ---: | ---: |
| State-conditioned | 402 | 2,124 | 18.93% |
| Restart-averaged | 354 | 2,124 | 16.67% |

The paired difference was **+2.26 percentage points**, with a 95% paired confidence interval of +1.22 to +3.34 percentage points. The result is specific to this benchmark and these experimental conditions.

## Reproducibility and debugging

A significant part of the project was getting the experiments to behave consistently. I used frozen build/model manifests, native regression checks, controlled seeds and structured output collection, and investigated cross-platform differences in the C++ policy's random-number behaviour. I used Slurm to run the larger CPU-parallel experiments on the university's computing cluster.

Tools: C++, Python, Bash, Git, CMake and Slurm, in addition to the statistical analysis used for paired evaluation.

This was my individual Honours project. The simulator itself was inherited; the research extensions, experiment workflow and analyses described here were my work. The thesis has not been published as a paper. The original private repository, manuscript and third-party game assets are not included here.
