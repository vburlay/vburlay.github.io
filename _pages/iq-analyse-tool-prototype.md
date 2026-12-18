---
title: 'IQ-Analyse-Tool: From Mock-up to Practical Testing'
layout: single
permalink: /blog/iq-analyse-tool-prototype/
author_profile: true
excerpt: 'A project journal entry on testing an operational forecasting prototype with SAP data.'
---

I started the IQ-Analyse-Tool with a practical question: how many cases and gap days have we recorded so far, and how many more might we expect by a selected date? I wanted users to see the observed figures, the additional volume still expected, and the projected total together.

## Agreeing on the Analytical Scope

Before we began work on the prototype, I worked with the customer to define the analytical question and confirm what the tool needed to show. Once the customer approved the scope, I sent it to my manager along with a memo explaining the purpose of the project and my role. With her agreement, we began developing the prototype.

## From Synthetic Data to SAP

I used synthetic data in the first mock-up to explore the workflow and how to present the forecast. The agreed prototype now uses real SAP data and is undergoing practical testing. Its forecasting models run end to end and provide illustrative estimates for this phase.

## What I Am Testing Now

One question is whether the tool counts cases consistently. A case can appear in several data snapshots. Those snapshots show how the recorded figures evolve, while the forecast needs to count each case once. Another question is whether users can interpret the results for a given cutoff date and see how much uncertainty surrounds the projected total.

## What Comes Next

In 2027, I plan to explore the data in Jupyter and compare simple baselines with ARIMA, SARIMA, and suitable machine learning approaches. I want to test the candidates across historical cutoff dates using only data that would have been available at each cutoff. That should help me choose a model based on how consistently it forecasts cases and gap days for the decisions the tool supports.

If the customer requests a wider rollout, the tool could support two or three more users and apply the same analytical approach to another data source. If that wider use calls for an API, FastAPI is one option for the team responsible for integration.
