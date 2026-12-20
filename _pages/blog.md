---
title: 'Blog'
layout: single
permalink: /blog/
author_profile: true

excerpt: >
  A development journal about operational analytics, forecasting, and
  working with customers to design analytical tools.

header:
  overlay_image: /images/piter.jpg
  overlay_filter: 0.5
---

## Project Journal

### [IQ-Analyse-Tool: From Mock-up to Practical Testing]({{ '/blog/iq-analyse-tool-prototype/' | relative_url }})

*18 December 2026*

How customer feedback reshaped the original idea and led to a forecasting
prototype now being tested with SAP data.

## Mathematical Problem Solving

[How Much Independence Does the Weak Law Need?]({{ '/blog/weak-law-pairwise-independence/' | relative_url }})

*Problem note 01 | 20 December 2026*

A proof of the weak law for pairwise independent random variables and
examples that distinguish pairwise independence, mutual independence,
and identical distributions.

## Applied Mathematics & Statistical Methods

### Methods Notes

[When Can We Forecast a Total as Count × Average Size?]({{ '/blog/forecasting-random-totals/' | relative_url }})

*Methods note 01 | 20 December 2026*

A short proof and a counterexample for forecasting totals such as service
workload, sales volume, and gap days.

### Project Research

#### IQ-Analyse-Tool Research Timeline
{: #iq-analyse-tool-research-timeline}

Read the research notes in numbered order. Each note records its date and
the status of the work. The next stages are planned for 2027, with dates
to be added as the notes become available.

| Note | Date or status | Focus |
|---|---|---|
| 01 | 20 December 2026 | [Defining the Forecast Target for IQ-Analyse-Tool]({{ '/blog/iq-analyse-tool-forecast-target/' | relative_url }}). Target definition, mathematical derivation, and a hypothesis for Jupyter. |
| 02 | Research starts January 2027 | **Exploring the Data.** Check data quality, examine the distributions of case counts and gap days per case, and study changes in their means and variances. |
| 03 | Planned for spring 2027, after note 02 | **Testing the Forecasting Hypothesis.** Compare direct and separate forecasts across historical cutoffs and report the paired errors. |
| 04 | Planned for spring 2027, after note 03 | **Comparing Statistical and Machine Learning Models.** Evaluate candidate models against the baselines and document the choice and its limitations. |

The project [roadmap]({{ '/blog/iq-analyse-tool-prototype/' | relative_url }}#2027-roadmap)
sets out the target for prototype integration and a review with the AI and
Machine Learning team by summer 2027.
