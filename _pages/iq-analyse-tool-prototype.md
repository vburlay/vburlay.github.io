---
title: 'IQ-Analyse-Tool: From Mock-up to Practical Testing'
layout: single
permalink: /blog/iq-analyse-tool-prototype/
author_profile: true
excerpt: 'A year of developing the IQ-Analyse-Tool, from the first prototype to weekly customer feedback and practical testing with SAP data.'
---

*Project journal, 18 December 2026*

In December 2025, as part of my work at AOK Rheinland/Hamburg, I began assessing whether the IQ-Analyse-Tool was feasible. A year later, we have a prototype running on real SAP data. The most important change over that year was how I worked with the customer.

## December 2025 to June 2026

From January through June, I built a substantial first prototype. It gave us a concrete starting point, but the functionality I had built did not fit the customer's workflow. By June, I could see where my approach had gone wrong. I had brought the customer a finished solution before involving him in deciding what it should do.

## July 2026: Working With the Customer

In July, the customer approached me and said he liked the work, but would not use the functionality I had developed. We began working together from that point. Reading Barbara Minto's *The Pyramid Principle* helped me put the customer's question first and organize our discussions around it.

We set up weekly 30-minute meetings so the customer could review the latest results, try the tool himself, and give feedback for the next iteration. We also met in person. That feedback shaped the tool while its design was still open and helped us converge on a workflow the customer could use.

## September to Mid-October 2026: Mock-up and Agreement

In September, I started a new mock-up with synthetic data. By mid-October, the customer and I had formulated the analytical problem together: how many cases and gap days have we recorded so far, how many more might we expect, and what is the projected total by a selected date?

Once the customer approved the analytical scope, I sent it to my manager along with a management memorandum explaining the project's purpose and my role. With her agreement, we moved into prototype development.

## December 2026: Practical Testing With SAP Data

The current prototype uses real SAP data and working illustrative forecasting models. The prototype and its current functionality meet the customer's needs for this phase, and we are continuing to test and develop it.

## What I Am Testing Now

One question is whether the tool counts cases consistently. A case can appear in several data snapshots. Those snapshots show how the recorded figures evolve, while the forecast needs to count each case once. Another question is whether users can interpret the results for a given cutoff date and see how much uncertainty surrounds the projected total.

## My Role in the Project

As the project developed, I clarified the responsibilities I want to retain as the analytical owner. I plan to remain responsible for the analytical concept, the mathematical formulation of the problem, and the forecasting models. In line with the management memorandum, I will continue to take responsibility for validating the results the application produces and explaining how to interpret them in the operational context. Jupyter notebooks will remain my working environment for exploring the data, testing assumptions, and comparing models.

I plan to hand over production engineering, including deployment architecture, to the engineers responsible for running the application in production.

## What Comes Next

In 2027, I plan to explore the data in Jupyter and compare simple baselines with ARIMA, SARIMA, and suitable machine learning approaches. I want to test the candidates across historical cutoff dates using only data that would have been available at each cutoff. That should help me choose a model based on how consistently it forecasts cases and gap days for the decisions the tool supports.

If the customer requests a wider rollout, the tool could support two or three more users and apply the same analytical approach to another data source. If that wider use calls for an API, FastAPI is one option for the team responsible for integration.
