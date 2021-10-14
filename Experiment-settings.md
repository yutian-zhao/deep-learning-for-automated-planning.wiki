# Goal
Minimizing time of solving n test problem (include training time).

The heuristic after improvement is better than the original one.

# Parameters
Search algorithm: A*, IDA*, GBFS...

Heuristic: STRIPS-HGN, Hff, Hmax, lm-cut, operator counting...

# Training
Using A* with consistent heuristics to guarantee the goodness and the amount of the training data for STRIPS-HGN. The planner will try to solve k problems of smallest sizes within time t for each. This can be replaced with other settings for comparison later.

# Solving
Using GBFS with STRIPS-HGN to speed up the solving while identifying and collecting good data it encounters, which will be passed to STRIPS-HGN for learning in batches.

# Learning
Further train STRIPS-HGN to get better heuristics.

# （Generating）
Generate more problems for self-playing/learning.

# Baseline setting: Self-supervised STRIPS-HGN vs. STRIPS-HGN