---
title: 'Projects'
layout: single
permalink: /projects/
author_profile: true

excerpt: >
  Selected projects and analytical experiments in computer vision,
  forecasting, predictive analytics, API engineering,
  and operational decision intelligence.

header:
  overlay_image: /images/piter.jpg
  overlay_filter: 0.5
---

## Operational Analytics and Forecasting

### [Equa Analytics Tools]({{ '/blog/iq-analyse-tool-prototype/' | relative_url }})

**Current prototype at AOK Rheinland/Hamburg.** It analyzes cases and days
without AOK coverage (gap days), compares weekly forecasts
with SAP HANA actuals, and lets users trace unusual weeks, differences
between archived snapshots, and data quality findings to the underlying records.

The prototype uses **Python, DuckDB, and Dash** and is undergoing practical
testing with SAP data. I am responsible for the analytical design, forecast
validation, and interpretation of results. A broader comparison of forecasting
models is planned for 2027.

### [IQ Early Warning System]({{ '/decision_intelligence/' | relative_url }})

**Archived mock-up.** This earlier decision-support concept informed Equa Analytics Tools.
Work on it as a standalone project stopped after customer feedback on its
complexity. Its risk assessment, scenario simulation, and intervention
analysis could inform future extensions of Equa Analytics Tools.

---

## Computer Vision

### [Severstal](https://github.com/vburlay/Severstal)

Detection and localization of surface defects on steel plates
using deep learning methods.

The project combines:

- image segmentation using **U-Net**
- binary defect classification with **ResNet50**
- defect localization workflows
- industrial quality-control use cases

The goal was to improve automation and efficiency
in steel production quality inspection.

---

## Forecasting & Time Series

### [Rossmann Store Sales Forecasting](https://github.com/vburlay/Rossmann)

Time-series forecasting and analytical exploration
of retail sales dynamics based on the Rossmann Kaggle dataset.

The project focuses on:

- exploratory time-series analysis
- trend and seasonality decomposition
- forecasting pipelines
- lag and rolling-window feature engineering
- promotion and calendar effects
- operational sales dynamics

The work combines statistical reasoning,
feature engineering, and forecasting-oriented analytical workflows
using Python, SQL, and DuckDB.

---

## Predictive Analytics

### [Allstate Claim Prediction Challenge](https://github.com/vburlay/allstate_claim_prediction)

Predictive modeling of automobile liability insurance claim payments
based on vehicle and policy characteristics.

The project includes:

- exploratory data analysis
- regression modeling
- insurance risk prediction
- interactive visualization with **R Shiny**

---

## API Engineering

### [FastAPI for Severstal](https://github.com/vburlay/Severstal_API)

REST API and web application
for automated defect detection workflows.

The application provides:

- image upload and processing
- model inference endpoints
- automated defect classification
- integration-ready prediction services using **FastAPI**
