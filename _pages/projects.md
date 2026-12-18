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

# Projects

A selection of technical and analytical projects developed over the last years,
covering computer vision, forecasting, predictive analytics,
API development, and operational analytics.

The projects combine machine learning,
time-series analysis, analytical system design,
and decision-oriented data workflows.

---

## Operational Analytics and Forecasting

### [IQ-Analyse-Tool]({{ '/blog/iq-analyse-tool-prototype/' | relative_url }})

An operational analytics and forecasting prototype developed at AOK
Rheinland/Hamburg. It analyzes cases and gap days, compares weekly forecasts
with SAP HANA actuals, and lets users trace unusual weeks, differences
between archived snapshots, and data quality findings to the underlying records.

The prototype uses **Python, DuckDB, and Dash** and is undergoing practical
testing with SAP data. I lead the analytical design, model evaluation, and
interpretation of results.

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

---

## Decision Intelligence

### [IQ Early Warning System](https://github.com/vburlay/risk-forecast-intelligence)

Operational decision intelligence prototype designed
to detect emerging risks, forecast instability,
and support proactive decision-making under uncertainty.

The system combines:

- operational monitoring
- forecasting and baseline modeling
- anomaly detection
- probabilistic risk assessment
- scenario simulation
- intervention analysis

Core focus areas include:

- temporal risk dynamics
- early warning signals
- operational steering
- team-level risk prioritization
- time-to-risk estimation
- decision-support logic

The public prototype uses synthetically generated operational data
and explores how analytical systems can transform
operational signals into structured decision intelligence.
