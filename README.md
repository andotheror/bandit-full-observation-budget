# Bandit Optimization with a Budget of Full Observations

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/bandit-optimization-with-a-budget-of-full-observations.html) | [DOI](https://doi.org/10.5281/zenodo.25704747)

How many rounds of full information improve the regret of a learner that usually sees only the loss at its chosen point?

For arbitrary 1-Lipschitz losses on the unit cube in fixed dimension d, the optimal expected regret over T rounds with B inspections is of order √T times (T/(1+B)) raised to d/(2d+4). The algorithm uses its inspections to estimate local differences in regions rarely visited by ordinary bandit play. A matching lower bound allows the learner to request an inspection after observing its own loss. Local moment bounds extend the analysis to discontinuous functions, including losses with a single random jump.

Keywords: bandit optimization, full information, feedback budget, Lipschitz losses, minimax regret
