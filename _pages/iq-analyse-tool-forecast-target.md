---
title: 'Defining the Forecast Target for IQ-Analyse-Tool'
layout: single
permalink: /blog/iq-analyse-tool-forecast-target/
blog_section: project-research
blog_date: '2026-12-20'
author_profile: true
excerpt: 'Research note 01 on forecast targets, conditional expectation, and a planned model comparison.'
---

*Project Research · Research note 01 · 20 December 2026*

[Research timeline and reading order]({{ '/blog/' | relative_url }}#iq-analyse-tool-research-timeline)

The [IQ-Analyse-Tool project]({{ '/blog/iq-analyse-tool-prototype/' | relative_url }})
asks how many additional cases might become visible by a selected date and
how many gap days (*Lückentage*, days without AOK coverage) those cases might
add. These are two related forecasts. This note defines their relationship
and sets out how I plan to test whether modeling them separately is useful.

## Data and Problem Formulation

For a cutoff date `t` and a forecast horizon `h`, let `I_t` denote the
information available at the cutoff. Let `N` count distinct cases first
observable in the window `(t, t+h]`. For each such case, let `L_i` be its
recorded gap days under a fixed measurement rule. Their sum `S` is the
contribution of newly observed cases. Revisions to cases already observable
at the cutoff are outside this target and could be modeled separately.

I will confirm which case identifier and first-availability rule to use
with the customer. I will also document whether gap days are measured at the
end of the horizon or at a fixed later reporting lag. The choice determines
when the actual target becomes available for training and evaluation.

### Synthetic Snapshot Example

Suppose the forecast is made on 4 December for the period through 18 December.
For this example, a case becomes observable when it first appears in a snapshot,
and gap days are taken from the last snapshot available by 18 December.

| Snapshot | Case | Recorded gap days |
|---|---|---:|
| 4 December | A | 5 |
| 11 December | A | 7 |
| 11 December | B | 4 |
| 18 December | B | 6 |
| 18 December | C | 3 |

The realized target is **two new cases** and **nine gap days**. B appears
twice and contributes six days at the horizon, C contributes three, and
A was already known at the cutoff. The later snapshots are used to construct
the outcome. The forecast itself can use only information available on
4 December.

## Mathematical Derivation

The total is a sum with a random number of terms. Take the empty sum to be
zero and assume the relevant expectations are finite. Conditioning first
on the number of cases gives:

```text
S = sum(i = 1 to N) L_i

E[S | I_t] = sum(n >= 0) P(N = n | I_t) E[S | N = n, I_t]
```

By linearity, for any positive count `n` with positive conditional
probability, the conditional expectation of the sum is:

```text
E[S | N = n, I_t] = sum(i = 1 to n) E[L_i | N = n, I_t].
```

Suppose the average of those `n` conditional means equals a common value
`m_t` across all such counts. The inner expectation is then `n * m_t`.
Substituting it into the first identity gives:

```text
E[S | I_t] = m_t * sum(n >= 0) n P(N = n | I_t)
           = m_t * E[N | I_t].
```

The product follows under that conditional mean assumption. The derivation
allows dependence among case-level values. If higher-count periods tend to
have a different average number of days per case after accounting for the
available information, the product formula may no longer be appropriate.
The [companion methods note]({{ '/blog/forecasting-random-totals/' | relative_url }})
gives a counterexample and shows how to determine the direction of the error.

The framework uses conditional distributions and expectation from
[MITx 6.431x, Probability - The Science of Uncertainty and Data](https://openlearning.mit.edu/courses-programs/mitx-courses/probability-science-uncertainty-and-data).

## Hypothesis and Planned Jupyter Evaluation

**Hypothesis.** At a four-week horizon, a separate count-and-days forecast
will yield lower mean absolute error for total gap days than a direct
forecast of the total built from comparable historical baselines.

1. Reconstruct the information available at each historical cutoff. Include
   training labels only once they would have been observable, using the
   agreed gap-day measurement rule. Report missing snapshot coverage and
   exclusion rules.
2. Compare two simple approaches on the same cutoffs. The direct baseline
   averages prior eligible four-week totals. The separate baseline multiplies
   the average prior case count by the average of days per case across
   eligible nonempty windows, giving each such window equal weight. Both
   approaches use the same historical window definitions and lookback.
3. Examine days per case across count ranges to see whether the conditional
   mean assumption is plausible. Record total-gap-day absolute errors for
   both forecasts at each cutoff, then report their mean absolute errors and
   the number of matched cutoffs. Check whether any apparent improvement is
   concentrated in a small number of periods.

## Results Status

The synthetic example illustrates the target definition. The SAP backtest
is planned, and there are no model comparison results to report here yet.
The next note will document the observed distributions, the paired forecast
errors, and what they imply for the choice of statistical or machine
learning models. The definitions and evaluation protocol here will form
part of the methodology for the planned white paper.
