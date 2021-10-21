# Goal
Minimizing the time of solving n test problems (include training time).

The heuristic after improvement is better than the original one.

# Parameters
Search algorithm: A*, IDA*, GBFS...

Heuristic: STRIPS-HGN, Hff, Hmax, lm-cut, operator counting...

# Training

There are 3 possible settings:

1. The planner attempts to solve _k_ problems of smallest sizes within time _t_ for each using an optimal search algorithm with admissible/consistent heuristics like Hmax and operator counting. The benefit of this setting is that by using problem size as an indicator of the difficulty (not necessarily accurate), the planner is able to learning gradually from how to solve the easy problems to harder problems. The planner is stopped after the time passes. **All** the optimal costs between states which are found before stopping are collected and passed to the Heuristics Neural Networks (HNN) for improvement. 

2. The planner attempts to solve _k_/all problems within time _t_ for each and time _T_ in total. This method might be able to be used to measure the difficulty of the problems. By trying solving the problem, the planner has an estimate of how far the state it ends up with from the goal. Later on the difficulty will be used as the solving order. This method introduces the risk that for most problems it will only generate data in the shallow level of the search space thus introduces bias in the training. As in setting 1, all optimal costs will be used as data.

3. The planner is given _k_ solvable problems (probably with increasing difficulty, not necessary) to train. This setting guarantees the training quality. However, it's not practical when it comes to the comparison of the efficiency between the HNN and other non-neural-network-based heuristics.

Remaining challenge:

1. It's not clear how many data we actually need. Too many data may lead to overfitting.

2. How to stop the planner smoothly by the time limit.

3. Online learning may be hard to converge.

At the moment, we suppose it's the best to use setting 1 with A* and consistent heuristics to guarantee the goodness and the amount of the training data for the HNN. This can be replaced with other settings for comparison later. Without specifically speaking, we use this setting by default.

# Solving
The problems are ordered by difficulty (measured by problem sizes or something else) and solved by the planner with a search algorithm and the HNN. The planner detects good data it encounters for learning. In this phase, we value the speed more than the data quality and the amount of data. Thus we suppose it's the best to use GBFS with STRIPS-HGN to speed up the solving while identifying and collecting good data it encounters, which will be passed to STRIPS-HGN for learning in batches.

# Learning
Further train STRIPS-HGN to get better heuristics.

# （Generating）
Generate more problems for self-playing/learning.

# Baseline setting: Self-supervised STRIPS-HGN vs. STRIPS-HGN