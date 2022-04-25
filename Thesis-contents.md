# Contents
Acknowledgements

Abstract

1. Introduction (4(-5))
   1. Planning (Background)
   1. Deep learning for planning (what people have done, the difficulty, the problem we what to solve, should I put importance/motivation here?)
   1. Contributions and Research Goals (what we’ve done, why it’s different)

      Instead of learning heuristics offline, we integrate learning with search, improving the heuristic while searching.

      Instead of training on optimal plans, we extract large amounts of data.

      By combining bootstrapping with above contributions, we manage to train a model with more generalizability and scalability. 

      While no existing literature explicitly states, our work shows that training on optimal plans is good for learning, at least empirically for graph-structured regression model.

   1. Thesis Outline
1. Background and related work (15-30)
   1. Planning (concerned with classical planning problems represented in propositional STRIPS (Fikes and Nilsson 1971).)
      1. Representation
      1. Planning as Heuristic search (A\*, BFS, GBFS, (Multiple queue search and Typed GBFS (if used)))
      1. BFWS (introduce definition of novelty)
      1. Heuristics
   1. STRIPS-HGN
      1. Hypergraph Networks
      1. Architecture
      1. Training STRIPS-HGN
      1. Pros and cons of STRIPS-HGN
   1. Related works on Learning for Planning (focus on learning for heuristic prediction and related works in RL)
   1. Machine learning techniques to improve scalability 
      1. Bootstrapping
      1. Leapfrogging
      1. Curriculum learning
1. Sampling data from the search space (10-15)
   1. Biased sampling to form a uniform distribution
   1. Novel data selection
      1. Lifted goal (include or not)
   1. Modified BFWS: Novelty search (pseudocode)
      1. Optimality (under assumption, not sure provable or not)
1. Empirical evaluation for data sampling methods (10-15)
   1. Experimental setup
      1. General configuration (search, STRIPS-HGN)
      1. Experiment settings (baseline (original), different combinations)
      1. Domains and problems
   1. Results and discussion
1. Integrating learning with search (10-15)
   1. Search algorithm
      1. Multiple queue search (pseudocode)
      1. GBFS and Typed-GBFS
   1. Training data generation
   1. Training schedule/curriculum 
1. Empirical evaluation for integrating learning with search (10-15)
   1. Experimental setup
      1. General configuration (search, STRIPS-HGN, training schedule)
      1. Experiment settings (different combinations)
      1. Domains and problems
   1. Results and discussion
1. Conclusion (3(-5))
   1. Summary
   1. Future work
      1. Going beyond STRIPS-HGN (limitation: speed, not admissible, not consistent, not integers, not stable)
      1. Integrating other useful information (landmarks, preferred operators)
      1. Parameter tuning.
   1. Final Remarks

Bibliography (50-80)

