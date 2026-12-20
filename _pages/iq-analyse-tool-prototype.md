---
title: 'IQ-Analyse-Tool: From Mock-up to Practical Testing'
layout: single
permalink: /blog/iq-analyse-tool-prototype/
blog_section: project-journal
blog_date: '2026-12-18'
author_profile: true
excerpt: 'A year of developing IQ-Analyse-Tool, from the first mock-up to weekly customer feedback and practical testing with SAP data.'
---

*Project journal, 18 December 2026*

At AOK Rheinland/Hamburg, I began exploring whether years of SAP BW data could answer new operational questions. The turning point came when I started working with the customer each week to shape the tool around those questions.

The feature overview below is in German.

## 2014-2025: The SAP BW Project

The original project began in SAP BW in 2014. Its purpose was to calculate Lücken Target, a measure based on cases involving periods when a person was without AOK coverage. In this article, gap days are days without that coverage.

## December 2025: Assessing the Opportunity

As the original SAP BW project approached completion, I began assessing whether we could use the data accumulated between 2014 and 2025 to give the customer more insight into the cases and how they develop over time. That became the starting point for IQ-Analyse-Tool, with data analysis and forecasting as its first priorities.

## January to June 2026: The First Prototype

From January through June, I built a substantial first prototype. It gave us a concrete starting point, but the functionality I had built did not fit the customer's workflow. By June, I could see where my approach had gone wrong. I had brought the customer a finished solution before involving him in deciding what it should do.

## July 2026: Working With the Customer

In July, the customer told me he liked the [IQ Early Warning System mock-up]({{ '/decision_intelligence/' | relative_url }}) I had shown using SAP data. He found it too complex for his workflow and would not use the functionality I had developed. I stopped work on the mock-up as a standalone project and began working with him on the analytical questions that mattered most to him. Reading Barbara Minto's *The Pyramid Principle* helped me organize our discussions around those questions.

We set up weekly 30-minute meetings so the customer could review the latest results, try the tool himself, and give feedback for the next iteration. We also met in person. That feedback shaped the tool while its design was still open and helped us converge on a workflow the customer could use.

## September to Mid-October 2026: Mock-up and Agreement

In September, I started a new mock-up with synthetic data. By mid-October, the customer and I had formulated the analytical problem together: how many cases and gap days have we recorded so far, how many more might we expect, and what is the projected total by a selected date?

Once the customer approved the analytical scope, I sent it to my manager along with a management memorandum explaining the project's purpose and my role. With her agreement, we moved into prototype development.

The customer and I agreed to start with the first block of tasks and see how it worked in practice.

### My Role in the Project

As the project developed, I clarified the responsibilities I want to retain as the analytical owner. In line with the management memorandum, I plan to remain responsible for the analytical concept, the mathematical formulation, the forecasting models, and the validation and interpretation of the results. Jupyter notebooks will remain my working environment for exploring data, testing assumptions, and comparing models. I plan to hand over production engineering and deployment architecture to the engineers responsible for running the application in production.

## December 2026: Practical Testing With SAP Data

The current prototype uses real SAP data and working illustrative forecasting models. The prototype and its current functionality meet the customer's needs for this phase, and we are continuing to test and develop it.

I use Python for data analysis and forecasting, DuckDB for analytical queries, and Dash for the interactive interface.

### What the Prototype Supports Today

- **Forecasting.** View actuals, forecasts, and saved calculations for cases and gap days. Compare weekly forecasts with SAP actuals and review average errors alongside the number of matched weeks. Saved values and confirmed differences can be checked against the SAP DSO.
- **Analysis.** Explore KPIs and trends by first load date (ELAD), snapshot date (IPL), or anchor year, with a cross-tab that links to details in the SAP DSO.
- **Anomaly investigation.** Review weeks with unusually high gap days among new cases, inspect the largest case's contribution and its source records, or compare two archived IPL snapshots to see which cases explain the difference.
- **Data quality.** Review errors, check findings, and time coverage for a selected period, then open the affected source records.

{% include figure image_path="/images/iq-tool-feature-overview.png" alt="German diagram of the four IQ-Analyse-Tool functions: forecasting, analysis, anomaly investigation, and data quality." caption="IQ-Analyse-Tool prototype feature overview (German). It covers forecasting, operational analysis, anomaly investigation, and data quality." %}

### What I Am Testing Now

One question is whether the tool counts cases consistently. A case can appear in several data snapshots. Those snapshots show how the recorded figures evolve, while the forecast needs to count each case once. Another question is whether users can interpret the results for a given cutoff date and see how much uncertainty surrounds the projected total.

### Parallel Work: MITx Methods Track

Alongside my work on IQ-Analyse-Tool, I am pursuing the MITx Statistics and Data Science program (Methods Track). My first course in the program is MITx 6.431x, *Probability - The Science of Uncertainty and Data*. I use the project as a practical test bed for applying what I learn about probability to forecast uncertainty and the interpretation of results.

## 2027 Roadmap

The first [research note on the forecast target]({{ '/blog/iq-analyse-tool-forecast-target/' | relative_url }})
defines the quantities I want to predict and sets out the first model
comparison I plan to run in Jupyter. The
[research timeline]({{ '/blog/' | relative_url }}#iq-analyse-tool-research-timeline)
shows the order of the notes and the stages planned for 2027.

### January 2027: Exploratory Data Analysis

I plan to begin in Jupyter by checking snapshot coverage, repeated records, missing values, and when cases and their gap-day values become observable. I will examine the distributions of weekly case counts and gap days per case, and investigate how their means and variances change over time. This work will help me formulate hypotheses about data quality, seasonality, and changes in the series before choosing candidate models.

### Spring 2027: Forecast Development and Validation

I plan to compare direct forecasts of total gap days with separate forecasts of case counts and days per case. I will establish simple baselines, then evaluate ARIMA, SARIMA, and suitable machine learning methods on the same historical cutoff dates. At each cutoff, I will use only data available at the time. I plan to compare errors across forecast horizons and check predictive interval coverage where intervals are available. I will agree with the customer on the forecast horizons and what level of accuracy would be useful in practice.

### Target by Summer 2027: Prototype Integration and Handover

My aim is to select and integrate the strongest validated candidate into the working prototype and demonstrate it to the AI and Machine Learning team. I will bring the evaluation results, data requirements, and known limitations to that review. The handover discussion will cover how the model is updated, how forecast quality is monitored, and who owns deployment and operation. I intend to remain responsible for the analytical design, validation, and interpretation of the results. The production engineering team would own deployment once the approach is agreed.

These are target stages. The timing depends on historical data coverage, the backtest results, and agreements with the customer and the deployment team.

## Longer-Term Plans: Extending the Scope

If the first block proves useful in testing, we plan to add the second. Its results would then inform whether we extend the tool to the remaining parts of the original project.

Our longer-term plan is to extend the tool into prescriptive analytics. The early mock-up explored ideas we may revisit, including risk assessment, scenario simulation, and intervention analysis. After forecasting, the next analytical step would be to assess where targets are at risk. A decision-support component could then compare scenarios and possible interventions, including how each measure might reduce the risk of missing a target or address a risk in the process itself.

If the customer requests a wider rollout, the tool could support two or three more users and apply the same analytical approach to another data source. The engineers responsible for production integration could consider FastAPI for an API and Redis if the application needs caching.
