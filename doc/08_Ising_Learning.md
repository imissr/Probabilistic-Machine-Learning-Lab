# Assignment 8 — Learning the Ising Model

[Open the original notebook](../assignments/08_Ising_Learning/08_Ising_Learning.ipynb).

## How the methods work

[Assignment 3](03_Ising_Model.md) gives the field and temperature and uses them to sample grids. Here, you start with observed grids and estimate the field and temperature. The two **canonical parameters** are the numbers used in the model's exponent, `θ₁ = h / T` and `θ₂ = 1 / T`. The first gives weight to the total of all spins, and the second gives weight to agreement between neighboring spins.

Each grid is summarized by two **sufficient statistics**, the sum of its spins and the sum of its edge-neighbor products. For example, an all-up 2 × 2 grid has four up spins and four matching edges, so its statistics are `[4, 4]`. A 2 × 2 checkerboard has statistics `[0, -4]`. The model uses these two numbers to score each grid.

**Gradient ascent** adjusts the parameters in small steps. Each step adds the step size times the difference between the average statistics in the data and the expected statistics under the current model. For instance, at `θ = [0, 0]` the model expects `[0, 0]`. With data statistics `[4.972, 6.788]` and step size `0.01`, the first step moves to `[0.04972, 0.06788]`. On a small grid you can compute the expectation exactly. On a large grid you estimate it by sampling.

## Task walkthrough

### Task 1 — Write the coin model in canonical form

Load `flips.npy`. For a heads probability `μ`, the canonical parameter is the log of the heads-to-tails odds, `log(μ / (1 - μ))`. The probability of the observations in this form is `exp(θ × heads) / (1 + exp(θ))^M` for `M` flips. Taking the log and setting the derivative to zero gives `log(heads / tails)` when both outcomes occur. In `ml_canonical_parameter`, estimate `μ` with the observed heads fraction and convert to log odds. The 100 flips give `θ ≈ 0.12014431`, which converts back to `μ = 0.53`. With three heads and no tails, the likelihood increases as `θ` grows, so the notebook reports the limit `+∞`.

### Task 2 — Measure the statistics of the observed grids

In `sufficient_statistics`, sum every spin, then sum products across each vertical and horizontal edge once. Load the 500 grids in `ising.npy`, calculate the two values for each grid, and average the results. This gives the target `s_data = [4.972, 6.788]`.

### Task 3 — Compute exact expected statistics

List the 512 possible 3 × 3 grids and put their statistics in the rows of `S`. In `expected_statistics`, calculate one score per row with `S @ theta`. Exponentiate the scores after subtracting their maximum to avoid overflow. Divide the weights by their sum and take the probability-weighted average of the rows. For `θ = [0.1, 0.3]`, this gives about `[2.18743, 4.25762]`. At `θ = [0, 0]`, every grid is equally likely. The spins are independent and equally likely to be up or down, so both a single spin and the product of two neighbors have mean zero.

### Task 4 — Fit the small grid exactly

In `ml_ising`, start at `[0, 0]`. For each of 500 steps, compute the exact model expectation from `S` and update with step size `0.01`. The last parameter pair, `theta_hat_3`, is about `[0.19460260, 0.39708052]`, and the fitted expectation matches `s_data`. Convert with `h = θ₁ / θ₂` and `T = 1 / θ₂` to get about `h = 0.49008` and `T = 2.51838`, close to the generating values of 0.5 and 2.5.

### Task 5 — Estimate model statistics with Gibbs sampling

In `sampled_statistics`, start from a random 3 × 3 grid. After each full Gibbs sweep, compute the current grid's statistics. Average the values over 20,000 sweeps at `θ = [0.1, 0.3]`. The notebook gets `[2.1522, 4.2306]`, close to the exact result in Task 3. Because configurations come from a chain with random updates, the sampled average can vary.

### Task 6 — Learn using sampled gradients

In `ml_ising_sampled`, use the same gradient update as Task 4, with `sampled_statistics` supplying the model expectation. Keep the current grid between updates so each new round of sweeps can continue where the last one ended. Use 10 sweeps per step for 2,000 steps with step size `0.01`. The parameters fluctuate, so average steps 1001 through 2000 to get about `[0.19815, 0.38320]`. Compare this with the exact fit from Task 4 to see the effect of using samples.

### Task 7 — Update the grid in two color groups

In `checkerboard_sweep`, color cells like a checkerboard. Each cell only touches the opposite color, so, given the other color, all cells of one color can be updated together. Use `neighbor_sum` to compute the neighbor totals, update the first color, recompute the totals, and update the second color. Checking the sampler with 20,000 sweeps like Task 5 gives about `[2.158, 4.254]`. The timing cell compares a sweep on a 40 × 40 grid for the two samplers.

### Task 8 — Learn from 40 × 40 grids

Load the 50 grids in `ising_40.npy` and compute `s_data_40 = [575.92, 1108.16]`. Run sampled gradient ascent with the checkerboard sampler, 5 sweeps per step, 1,000 steps, and step size `0.00005`. Use a smaller step because the larger grid gives much larger sums. Average the last 500 updated parameter pairs and convert them to a field of about `0.37120` and temperature of about `3.92911`. The generating values were 0.4 and 4. The final plot compares the fitted parameter path with the true parameters and shows one observed grid next to the grid at the end of sampling.
