# Experiment setting

## Goal
Minimizing the time of solving n test problems (include training time).

The heuristic after retraining is better than the original one.

## Parameters
Search algorithm: A*, IDA*, GBFS...

Heuristic: STRIPS-HGN, Hff, Hmax, lm-cut, operator counting...

## Training

The planner attempts to solve _k_ problems of smallest sizes within time _t_ for each using an optimal search algorithm with admissible/consistent heuristics like Hmax and operator counting. The benefit of this setting is that by using problem size as an indicator of the difficulty (not necessarily accurate), the planner is able to learning gradually from how to solve the easy problems to harder problems. The planner is stopped after the time passes. **All** the optimal costs between states which are found before stopping are collected and passed to the Heuristics Neural Networks (HNN) for improvement. 

At the moment, we suppose it's the best to use setting 1 with A* and consistent heuristics to guarantee the goodness and the amount of the training data for the HNN. This can be replaced with other settings for comparison later.

2 other possible settings:

1. The planner attempts to solve _k_/all problems within time _t-train_ for each and time _T_ in total. This method might be able to be used to measure the difficulty of the problems. By trying solving the problem, the planner has an estimate of how far the state it ends up with from the goal. Later on the difficulty will be used as the solving order. This method introduces the risk that for most problems it will only generate data in the shallow level of the search space thus introduces bias in the training. As in setting 1, all optimal costs will be used as data.

2. The planner is given _k_ solvable problems (probably with increasing difficulty, not necessary) to train. This setting guarantees the training quality. However, it's not practical when it comes to the comparison of the efficiency between the HNN and other non-neural-network-based heuristics.

Remaining challenge:

1. It's not clear how many data we actually need. Too many data may lead to overfitting.

2. How to stop the planner smoothly by the time limit.

## Solving
The problems are ordered by difficulty (measured by problem sizes or something else) and solved by the planner with a search algorithm and the HNN. The planner detects good data it encounters for learning. Each problem will be given a fixed _t-solve_ time limit or an increasing time limit to solve. In this phase, we value the speed more than the data quality and the amount of data. Thus we suppose it's the best to use GBFS with STRIPS-HGN to speed up the solving while identifying and collecting good data it encounters, which will be passed to STRIPS-HGN for learning in batches.

Remaining challenge
1. How to detect useful data when a non-optimal search algorithm is used.

## Learning
In this phase, the current HNN are trained based on the collected data. This can be done in parallel with solving. Notice that usually we should not solve problems using multiple cores. However, we need to be aware that if only one core is available, we need to intervene between solving and learning. Solving is interrupted with learning every time a fixed/self-decided amount of data are collected, after which solving is continued with the new HNN. 

Another possible setting:

The HNN are trained every time a problem is finished (either solved or not). This method is easier to handle but less flexible.

Remaining challenge
1. Online learning may be hard to converge.

## （Generating）
Generate more problems for self-playing/learning.

# Evaluation setting

### Performance measure:

1. Solving time
2. Number of solved problems.
3. Number of expanded nodes.

### Baseline setting: Self-supervised STRIPS-HGN vs. STRIPS-HGN

There are 2 options:

1. The HNN is trained on a set of solvable _k_ problems. This trained HNN will latter solve remaining problems in two ways. One is with learning, the other is not. In this case, training time is not included for comparison.

2. Both use the same setting.

### Self-supervised STRIPS-HGN (A*) vs. A*

Doable but not very meaningful.

### Self-supervised STRIPS-HGN (GBFS) vs. GBFS

The STRIPS-HGN is expected to be slower. But it should be interesting to observe the quality of the heuristics after solving the problem.

### Self-supervised STRIPS-HGN (best) vs. GBFS

## Notes:

1. Heuristics after solving problems can further be compared.