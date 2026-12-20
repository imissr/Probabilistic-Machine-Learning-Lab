# Assignment 6 — Maximum Likelihood

[Open the original notebook](../assignments/06_Maximum_Likelihood/06_Maximum_Likelihood.ipynb).

## How the methods work

**Maximum likelihood (ML)** chooses the parameter whose model gives the highest likelihood to the observed data. For independent observations, multiply their model probabilities or densities to get the likelihood. Taking the logarithm turns this product into a sum and keeps the same maximizing parameter. You can then use a derivative to find a maximum inside the parameter range, or check a boundary when the best value lies there.

For a coin, `[1, 1, 0, 1]` means three heads in four flips. At a heads probability of 0.50, the likelihood of this sequence is `0.50^3 × 0.50 = 0.0625`. At 0.75, it is `0.75^3 × 0.25 ≈ 0.1055`. The best estimate is the observed fraction, `3/4`.

For **linear regression** with independent Gaussian errors of the same variance, the log-likelihood decreases as squared prediction errors increase. Maximizing it gives the line or plane with the smallest total squared error. The notebook uses a model through the origin, meaning all-zero features predict zero.

## Task walkthrough

### Task 1 — Inspect the coin data

Load `flips.npy`, where 1 is heads and 0 is tails. Sum the entries to count 53 heads and divide by the 100 flips. The observed fraction of heads is `0.53`.

### Task 2 — Estimate the coin probability

In `ml_mean_parameter`, take the mean of the values. With both heads and tails, setting the derivative of the Bernoulli log-likelihood to zero gives the observed heads fraction. For three heads the likelihood is `θ³`, so the maximum on the interval from 0 to 1 is at `θ = 1`. Three observations give limited evidence about the coin. [Assignment 7](07_ML_and_Bayes.md) shows how a prior changes this estimate.

### Task 3 — Fit a slope to one feature

Load `x.npy` and `y.npy`. For the prediction `β × x`, differentiating the sum of squared errors gives `β = sum(x × y) / sum(x²)`. If `x = [1, 2]` and `y = [2, 4]`, this is `(2 + 8) / (1 + 4) = 2`. Implement that calculation in `ml_slope`. The notebook's estimated slope is `0.70162632`.

### Task 4 — Fit coefficients for several features

Load `X2.npy` and `y2.npy`. Each row of `X` is one observation and each column is a feature. For example, features `[3, 4]` and coefficients `[2, -1]` give a prediction of `3 × 2 + 4 × (-1) = 2`. In `ml_linear_regression`, form `X.T @ X` and `X.T @ y` and solve the resulting linear system with `np.linalg.solve`. This calculation assumes the feature columns are linearly independent. The notebook estimates `[1.91148270, -0.83575196]`.
