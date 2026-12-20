# Assignment 7 — Maximum Likelihood and Bayesian Estimation

[Open the original notebook](../assignments/07_ML_and_Bayes/07_ML_and_Bayes.ipynb).

## How the methods work

**Maximum likelihood (ML)** fits parameters using the observed data. **Bayesian estimation** starts with a **prior** that describes how plausible different parameter values are before seeing the data. Combining the prior with the likelihood gives a **posterior**, an updated distribution over the parameter. This notebook summarizes it with the **posterior mean**.

For a coin with a `Beta(2, 2)` prior, the two parameters act like two heads and two tails when calculating the posterior mean. If you see three heads, add those to get `Beta(5, 2)`. Its mean is `5 / 7 ≈ 0.714`, while the ML estimate from the observed flips is 1. The prior has a larger effect when the data contains only a few observations.

The same idea works for a row of weather probabilities. With transition counts `[0, 1, 0]`, ML gives `[0, 1, 0]`. Add prior counts `[2, 1, 1]` and the row becomes `[2, 2, 1]`. Dividing by 5 gives the posterior mean `[0.4, 0.4, 0.2]`. A **Dirichlet prior** provides one prior count for each possible outcome.

## Task walkthrough

### Task 1 — Estimate transitions with maximum likelihood

Load `weather.npy`. In `ml_transition_matrix`, count each consecutive pair of days. Row `i` holds counts for transitions starting in weather state `i`. Divide each row by the number of outgoing transitions observed for that state. All the data gives a sunny-to-sunny probability of about `0.67982727`. In the first ten days, the one observed transition from sunny went to cloudy, giving the extreme row `[0, 1, 0]`. For a state with no observed outgoing transitions, every probability row fits the likelihood equally well, and the notebook chooses a uniform row.

### Task 2 — Update the coin prior

In `coin_posterior`, count heads and tails and add them to the two prior parameters. With 53 heads and 47 tails, `Beta(2, 2)` becomes `Beta(55, 49)`, with mean `55 / 104 ≈ 0.52885`, close to the ML estimate of `0.53`. With three heads, the posterior is `Beta(5, 2)` and the mean is about `0.71429`. Use the plot to compare the width and location of both posterior distributions.

### Task 3 — Update each weather transition row

In `bayes_transition_matrix`, add observed counts to the Dirichlet prior counts, then divide each row by its new total. The prior adds two counts for staying in the same state and one for each change. The first ten days give the sunny row `[0.4, 0.4, 0.2]`. With no outgoing observations, the whole row comes from the prior, so the chance of staying is `0.5` and each change has chance `0.25`. With all the data, the posterior means sit close to the ML estimates because observed counts outweigh the prior counts.
