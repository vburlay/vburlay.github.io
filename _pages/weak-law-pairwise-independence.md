---
title: 'How Much Independence Does the Weak Law Need?'
layout: single
permalink: /blog/weak-law-pairwise-independence/
blog_section: mathematical-problem-solving
blog_date: '2026-12-20'
author_profile: true
excerpt: 'A probability problem on the weak law of large numbers, pairwise independence, and the variance of a sample mean.'
---

*Mathematical Problem Solving · Problem note 01 · 20 December 2026*

## Problem

Let `X_1, X_2, ...` be identically distributed random variables with mean
`mu` and finite variance `sigma^2`. Assume they are pairwise independent.
Does their sample mean converge in probability to `mu`? What can happen
if we assume only that they have the same distribution?

## Finding the Shorter Proof

Convergence in probability asks for the probability of a large deviation
to go to zero. Chebyshev's inequality reduces this to finding the variance
of the sample mean. That variance depends only on individual variances and
covariances between pairs, so joint probabilities for three or more
variables never enter the calculation.

## Proof

Let `M_n = (X_1 + ... + X_n) / n`. Linearity of expectation gives
`E[M_n] = mu`. Expanding the variance gives:

```text
Var(M_n) = [sum(i = 1 to n) Var(X_i)
            + 2 * sum(i < j) Cov(X_i, X_j)] / n^2.
```

For each distinct pair, independence gives
`E[X_i X_j] = E[X_i] E[X_j]`, so its covariance is zero. Each variance
equals `sigma^2`, which leaves `Var(M_n) = sigma^2 / n`. For every
`epsilon > 0`, Chebyshev's inequality gives:

```text
P(|M_n - mu| >= epsilon) <= sigma^2 / (n * epsilon^2) -> 0.
```

This proves convergence in probability. The same proof works when the
variables are pairwise uncorrelated, share a common mean, and have a
uniform upper bound on their variances.

## Where the Assumptions Matter

**Pairwise independence is weaker than mutual independence.** Take two
independent fair bits `U` and `V` and let `W = (U + V) mod 2`. Fixing either
bit still leaves `W` equally likely to be 0 or 1, so each pair is independent.
But the event `U = V = W = 0` has probability `1/4`, whereas mutual
independence would give `1/8`.

**Identical distributions alone do not suffice.** Take one fair bit
`Z` and set `X_i = Z` for every `i`. Each variable has mean `1/2` and
variance `1/4`, yet `M_n = Z` for every `n`. The probability of deviating
from `1/2` by at least `1/4` stays equal to 1.

Together, the examples show why the proof focuses on covariance. The first
has a deterministic relationship among three variables and zero covariance
between each pair. The second repeats the same source of randomness, so
averaging it leaves the variance unchanged.

### Further Reading

The law of large numbers is covered in
[MITx 6.431x, Probability - The Science of Uncertainty and Data](https://openlearning.mit.edu/courses-programs/mitx-courses/probability-science-uncertainty-and-data).
