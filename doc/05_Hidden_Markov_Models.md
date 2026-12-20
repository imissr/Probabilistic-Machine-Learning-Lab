# Assignment 5 — Hidden Markov Models

[Open the original notebook](../assignments/05_Hidden_Markov_Models/05_Hidden_Markov_Models.ipynb).

## How the methods work

A **hidden Markov model (HMM)** has a chain of states you cannot observe directly. Each state gives rise to an observed value, called an **emission**. In the notebook, the observed values are the letters A, C, G, and T. Each position's hidden state is AT-rich or GC-rich. The transition matrix `T` gives the chance of moving between hidden states, and the emission matrix `E` gives the chance of each letter in each state.

Suppose your starting probabilities are 0.60 for AT-rich and 0.40 for GC-rich. In this example, a G has probability 0.20 in AT-rich and 0.50 in GC-rich. Seeing a G gives the two states weights `0.60 × 0.20 = 0.12` and `0.40 × 0.50 = 0.20`. Normalizing gives GC-rich probability `0.20 / 0.32 = 0.625`.

**Filtering** uses letters up to the position being estimated. **Smoothing** also uses later letters. **Viterbi** finds the most probable full sequence of hidden states, taking into account the chance of each change between regions.

## Task walkthrough

### Task 1 — Read and interpret the model

Load `sequence.npy`, `p0.npy`, `T.npy`, and `E.npy`. Check the sequence and the probability arrays. For each hidden state, add the probabilities of G and C in its emission row. The sums are about `0.40678839` in AT-rich and `0.54584877` in GC-rich. The expected length of a GC-rich region is `1 / (1 - T[GC-rich, GC-rich])`, about 8,241 bases. For example, a state with a 10% chance of leaving at every step lasts 10 positions on average.

### Task 2 — Filter with the forward algorithm

In `forward`, multiply the initial probabilities by the emission probabilities for the first letter, then normalize. At each later position, multiply the previous probability row by `T` to predict the next state. Weight that prediction by the new letter's emission probabilities and normalize again. At position 22200, filtering gives GC-rich probability `0.70909600`.

### Task 3 — Smooth using the backward algorithm

In `backward`, start with equal weights at the final position, since there are no later letters. Move backward by multiplying each next-state weight by the probability of the next letter in that state, then summing over next states using `T`. You can rescale each vector to keep the numbers manageable. In `posterior_marginals`, multiply the forward and backward weights for each state at the same position, then normalize. At position 22400, using all the letters gives GC-rich probability `0.99344782`.

### Task 4 — Decode the whole sequence with Viterbi

For each position and each possible state, keep the best score of a path ending there and remember which previous state gave that score. Work in log probabilities so products become sums. At the end, pick the best final state and follow the stored choices backward. The notebook finds seven regions, with changes at zero-based positions `[176, 22499, 31224, 33186, 38365, 46493]`. Picking the highest smoothed probability at each position solves a separate question, since that choice is made individually for each position.
