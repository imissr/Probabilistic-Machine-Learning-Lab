# Assignment 3 — The Ising Model

[Open the original notebook](../assignments/03_Ising_Model/03_Ising_Model.ipynb).

## How the methods work

An **Ising model** gives probabilities to grids whose cells, called spins, take values `+1` or `-1`. Here, neighbors share a horizontal or vertical edge. Matching neighbors lower the energy. A positive field `h` favors `+1`. A grid's weight is `exp(-energy / T)`, where `T` is the temperature. Dividing by the sum of all weights gives probabilities. Lower temperatures give more weight to low-energy grids.

On a 2 × 2 grid with field 0, an all-up pattern has four matching edges and energy `-4`. A checkerboard has four opposite edges and energy `+4`. At temperature 1, the weights are `exp(4)` and `exp(-4)`, so the all-up pattern is much more likely.

**Gibbs sampling** updates one spin at a time using its neighbors. Calculate the probability of `+1` given those neighbors, draw a uniform number from 0 to 1, and set the spin to `+1` if the draw is smaller. For instance, a probability of 0.80 and a draw of 0.60 give `+1`. One sweep updates every spin once, using the latest values of already updated neighbors.

## Task walkthrough

### Task 1 — Calculate energy

In `energy`, add the spins for the field contribution. Separately, add the products of edge neighbors, counting each horizontal or vertical edge once. Negate the field contribution and the neighbor sum. The 4 × 4 checkerboard has 24 edges, all opposite, and its spin sum is zero. Its energy is `24` at field `0.5`.

### Task 2 — List all grids and calculate their probabilities

In `full_distribution`, use `itertools.product` to list all spin choices in the required order, reshape each choice into a grid, and compute its energy and weight. Normalize the weights. Subtracting the smallest energy before exponentiation keeps the weights numerically manageable while preserving their ratios. For a 2 × 2 grid at `T = 1` and `h = 0`, the all-up probability is `0.45035742`.

### Task 3 — Sample independently from the probability table

In `sample_from_probs`, use the normalized probabilities to draw configuration indices with replacement. Draw 10,000 indices at `T = 2` and `h = 0.5` for a 2 × 2 grid. Divide the number of times each index appears by the total draws and compare to the exact probabilities. Each draw uses the same table and is independent of the previous draw.

### Task 4 — Sample by updating local spins

In `gibbs_sweep`, visit every cell and calculate its chance of being `+1` using the sum of its neighbors, the field, and the temperature. For the 2 × 2 check, run 20,000 sweeps at the same parameters as Task 3, record the grid after each sweep, and compare the resulting frequencies to Task 2. Successive Gibbs grids can be similar because each one starts from the previous grid. The notebook also uses sweeps to visualize 40 × 40 grids, where listing the `2^1600` possible configurations is impractical.
