---
title: 'When Can We Forecast a Total as Count × Average Size?'
layout: single
permalink: /blog/forecasting-random-totals/
blog_section: applied-methods
blog_date: '2026-12-20'
author_profile: true
excerpt: 'A conditional expectation result for random sums, with a counterexample and implications for forecasting.'
---

*Methods note 01 · 20 December 2026*

To forecast next week's service workload, it is tempting to multiply the
expected number of requests by the usual handling time per request. The
same approach turns expected orders into sales volume or expected cases
into total gap days. When does this product give the expected total?

## Result and Proof

Let `N` be the number of events in the period and `X_i` the contribution
of event `i`. The total `S` is zero when `N` is zero. Let `I` be the
information available when the forecast is made. Assume the expectations
below are finite. For positive counts with positive conditional probability,
define `m(n, I)` as the expected contribution per event given `N = n` and
`I`.

```text
S = sum(i = 1 to N) X_i
m(n, I) = E[S | N = n, I] / n, for n > 0
```

By the law of total expectation, each possible positive count contributes
its conditional probability times its expected total:

```text
E[S | I] = sum(n >= 1) P(N = n | I) * n * m(n, I).
```

If `m(n, I)` has the same value `m(I)` for every such count, it can be
factored out of the sum:

```text
E[S | I] = m(I) * E[N | I].
```

A constant conditional mean per event is sufficient. The individual
contributions may be dependent.

## Counterexample

Suppose next week is equally likely to be quiet or busy given the available
information. A quiet week brings 10 requests of 2 minutes each. A busy week
brings 30 requests of 4 minutes each.

| Week | Requests | Minutes per request | Total minutes |
|---|---:|---:|---:|
| Quiet | 10 | 2 | 20 |
| Busy | 30 | 4 | 120 |

The expected workload is **70 minutes**. Multiplying the expected count
of 20 by the equally weighted weekly mean of 3 minutes gives **60 minutes**.
The difference arises because busy weeks have both more requests and
longer handling times.

## What Determines the Error?

Let `A = S / N` denote the average contribution in a nonempty period. When
a nonempty period has positive probability given `I`, the identity below
holds for finite terms:

```text
E[S | I] - E[N | I] * E[A | N > 0, I]
  = P(N > 0 | I) * Cov(N, A | N > 0, I).
```

To see this, condition on `N > 0` on both sides. The zero-count periods
contribute zero to both `E[S | I]` and `E[N | I]`. Within nonempty periods,
`S = N * A`, so subtracting the product of means leaves the covariance.
Positive covariance means the product of the expected count and the
mean of the nonempty-period averages underestimates the total. Negative
covariance reverses the direction.

The way the average is computed matters. Pooling all requests in the
example gives 140 minutes across 40 requests, or 3.5 minutes per request.
Multiplying that request-weighted average by 20 recovers 70 minutes for
this mixture of weeks. A forecast using a historical pooled average still
depends on whether that mixture represents the future period.

## Applying the Result

Before choosing a count-and-average forecast, I would examine how average
contributions vary with counts within comparable periods. I would then
compare the separate approach with a direct forecast of the total at the
same historical cutoffs. The numbers above are an illustrative example.
The [IQ-Analyse-Tool research note]({{ '/blog/iq-analyse-tool-forecast-target/' | relative_url }})
sets out the planned backtest for cases and gap days.

The proof uses conditional expectation as taught in
[MITx 6.431x, Probability - The Science of Uncertainty and Data](https://openlearning.mit.edu/courses-programs/mitx-courses/probability-science-uncertainty-and-data).
