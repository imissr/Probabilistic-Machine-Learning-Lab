# Assignment 1 — Inference Queries

[Open the original notebook](../assignments/1/01_Inference/01_Inference.ipynb).

## How the methods work

A **joint distribution** gives a probability to each complete combination of values. A **marginal distribution** answers a smaller question by adding over the variables you leave unspecified. A **conditional distribution** uses known values, called evidence. Keep only the entries that match the evidence, then divide by their total so the result sums to one.

Suppose this is a joint distribution for rain and carrying an umbrella.

| Weather | Umbrella | No umbrella |
| --- | ---: | ---: |
| Rain | 0.30 | 0.10 |
| No rain | 0.20 | 0.40 |

The marginal probability of carrying an umbrella is `0.30 + 0.20 = 0.50`. Given that it rains, the probability of carrying an umbrella is `0.30 / (0.30 + 0.10) = 0.75`.

A **most probable explanation (MPE)** picks the most probable complete combination that matches the evidence. A **maximum a posteriori (MAP)** query picks the most probable value of the variables you ask about after adding over the other unknown variables. In the table, with no evidence, the most probable complete combination is no rain and no umbrella, with probability 0.40. A MAP query about weather adds across the two umbrella columns and picks no rain, with probability 0.60. The two methods can also give different choices for the variable of interest. For instance, joint masses of `[0.26, 0.25]` for one value and `[0.48, 0.01]` for another give the largest single entry to the second value and the largest total to the first.

## Task walkthrough

### Task 1 — Load the probability table

Load `prob_table.npy`. Each row has 12 feature values followed by the probability of that combination. The array has shape `(86016, 13)`.

### Task 2 — Build the probability tensor

A tensor is an array with several axes. Give each feature its own axis. Use the first 12 entries of each row as indices and put the probability in that matching cell of `P`. Check the expected shape `(4, 3, 4, 2, 2, 2, 2, 2, 2, 2, 2, 7)` and confirm that all cells sum to 1.

### Task 3 — Marginalize

In `marginal`, keep the axes for Vomit and Vertigo and sum over the other ten. The resulting 2 × 2 table includes every combination of those two features. Its entry for both values equal to 0 is about `0.25076552`.

### Task 4 — Condition on observations

In `conditional`, use the entries where Nausea is 1 and Tinnitus is 0. Add up the matching probabilities for each Type, then divide each by their total. The entry for Type 0 is about `0.14188566`.

### Task 5 — Ask for one probability

Use `prob_of_evidence` to find the probability of Duration 0 given Age 0 and Vertigo 1. Compute the conditional distribution of Duration and select entry 0. The expected result is about `0.333`.

### Task 6 — Find a most probable full explanation

In `most_prob_explanation`, fix the supplied Age, Duration, Phonophobia, Photophobia, Tinnitus, and Type. Find the largest joint probability among the matching full rows and read Intensity from the winning row. The expected Intensity is `3`.

### Task 7 — Find the most probable Type

In `max_a_posteriori`, keep only Age 0 and Tinnitus 1. Sum over the remaining unknown features other than Type, then pick the Type with the highest conditional probability. The expected Type is `1`.
