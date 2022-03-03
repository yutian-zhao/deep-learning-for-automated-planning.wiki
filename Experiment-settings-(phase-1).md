# Computing resources

Memory: ?

Data generation time: 5min

Training time: 30 min (preferred) ~ 120min (hope to get validation loss below 0.1)

Evaluation time: 10 min

# Hyperparameters

Data amount: 600 (300 for training and 300 for validation)

Fold: 2

Early stopping: 200 (validation loss)

# Validation:

Exclude gripper and Hanoi.

Repeat at most 3 times if the model can’t solve 70% validation problems (2 problems for each size from the test set). Choose the one with best validation loss if none of the models passes validation.

# Domains and instances
Domains: blocksworld, 8-puzzle, sokoban, hanoi, gripper, zenotravel and ferry.
Except the setting with novelty search trained on large instances, the sizes of instances for each domain match the setting in STRIPS-HGN paper.

# Baseline:

GBFS+H_ff

A*+H_add
