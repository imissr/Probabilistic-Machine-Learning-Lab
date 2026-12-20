# Assignment 2 — Markov Chains

[Open the original notebook](../assignments/02_Markov_Chains/02_Markov_Chains.ipynb).

## How the method works

A **Markov chain** models a sequence of states. In this weather chain, once you know today's weather, the model uses it to predict tomorrow. The day can change the transition probabilities. In `T[t][i, j]`, row `i` is today's weather and column `j` is tomorrow's weather.

Take a two-state example. Today has a 0.60 chance of sun and a 0.40 chance of rain. Tomorrow is sunny with chance 0.80 after sun and 0.20 after rain. There are two ways to get sun tomorrow, so the total chance is `0.60 × 0.80 + 0.40 × 0.20 = 0.56`. The specific path sunny today and sunny tomorrow has probability `0.60 × 0.80 = 0.48`. These are different questions about the same chain.

## Task walkthrough

### Task 1 — Check the model inputs

Load the starting distribution from `p0.npy` and the daily transition matrices from `T.npy`. Check that entries are valid probabilities and that the starting vector and each transition row sum to 1. Each row lists every possible next state for one current state.

### Task 2 — Compute the full joint distribution for eight days

In `joint_tensor`, give each day an axis. For every path, multiply the probability of its first state by the probabilities of its successive moves. `P8` holds all `3^8 = 6561` paths and sums to 1. The number of entries grows by a factor of three for every extra day.

### Task 3 — Get daily probabilities without listing paths

In `chain_marginals`, start from `p0` and multiply the current probability row by that day's transition matrix. The result is the probability row for the next day. Check the first eight rows by summing `P8` over all axes except the target day. The December 31 probability of sun is about `0.20029599`.

### Task 4 — Use weather observed on other days

In `chain_conditional`, assign each day a vector of ones. On an observed day, put a 1 at the observed state and 0 at the others. Move forward to the query day, multiplying by these vectors to keep paths that match observations. Work backward from the end to get the likelihood of later observations for each state at the query day. Multiply the two vectors and normalize. This lets a known rainy day update our belief about earlier days too.

For example, compare the distribution at day 3 given sun at day 1 and rain at day 6 with the same query on `P8`. The year-long check gives `0.17057201` for rain on day 195 given rain on day 200.
