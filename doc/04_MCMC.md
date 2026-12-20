# Assignment 4 — Markov Chain Monte Carlo

[Open the original notebook](../assignments/04_MCMC/04_MCMC.ipynb).

## How the method works

**Markov chain Monte Carlo (MCMC)** builds a sequence of samples whose long-run frequencies approximate a target distribution. This notebook uses **random walk Metropolis** on 30 states. It proposes a move up to `s` positions to either side. For a valid destination, acceptance is the smaller of 1 and the new state's weight divided by the current state's weight. Rejection, including a proposal outside the allowed range, leaves the chain where it is.

For example, suppose states 0 and 1 have weights 3 and 1, and the step size is 1. From 0, the proposal goes to 1 half the time and is then accepted one third of the time. The overall chance of moving from 0 to 1 is `1/6`. The chance of moving in reverse is `1/2` because that proposal always passes the weight check. You can use weights 3 and 1 directly because any common normalization factor cancels in their ratio.

## Task walkthrough

### Task 1 — Build the transition kernel

In `metropolis_kernel`, give each valid off-diagonal entry the probability of proposing that move, `1 / (2s)`, times its acceptance probability. Put whatever remains on the diagonal as the chance of staying. Every row must sum to 1. At `s = 1`, the notebook checks a move `K[7, 8] ≈ 0.46157810`, a stay `K[7, 7] ≈ 0.07686778`, and the boundary value `K[0, 0] = 0.5`.

### Task 2 — Check detailed balance and stationarity

**Detailed balance** says the probability flowing from state `x` to state `y` equals the reverse flow when the starting distribution is `p`. Compare `p[x] K[x, y]` with `p[y] K[y, x]` for all pairs. **Stationarity** means one transition leaves `p` unchanged, so check `p @ K = p`. Both checks hold for the target with `s = 1` and `s = 6`. For the plain walk that accepts every in-range proposal, the uniform distribution is stationary because the kernel is symmetric.

### Task 3 — Follow the whole distribution

In `evolve`, start with all probability on state 0 and repeatedly multiply the probability row by `K`. Use `kl_divergence` to measure the difference from the target with the sum of `q[x] × log(q[x] / p[x])`. Terms where `q[x]` is zero contribute zero. With `s = 1`, the divergence at step 100 is about `0.35000175`. The plots show how step size affects movement between the target's two peaks.

### Task 4 — Run one chain and count its visits

In `metropolis_sample`, draw proposals and apply the acceptance rule directly using the target weights. Record the starting state and the state after every step, including repeats after rejection. Run 100,000 steps with `s = 6` and compare the frequency of each state to the exact target. The notebook's largest absolute difference is about `0.004808`, below the requested `0.01`.
