# 🏥 Medical No-show Analysis

### Reproducing Prediction Limits & Evaluating Actionable Causality

---

## 1. Project Motivation

No-show (missed appointments) is a well-known problem in healthcare operations and is often addressed using machine learning–based prediction models.

However, **high predictive performance does not necessarily imply practical usefulness**.

This project aims to reproduce a previous analysis and critically examine whether no-show prediction models can identify **actionable causal factors** that support real operational decisions.

---

## 2. Problem Definition

### Core Question

> Can we identify **intervenable (actionable) factors** that causally influence patient no-shows?

### Key Perspective

- Prediction accuracy is **not** the primary goal
- The primary goal is **causal interpretability from an operational perspective**

---

## 3. Dataset

- Public healthcare appointment dataset (Brazilian medical no-show data)
- Includes:
  - Patient demographics
  - Appointment scheduling information
  - Medical conditions
  - Communication indicators (e.g., SMS reminders)
  - No-show label

This dataset has been widely used in prior studies, making it suitable for reproducibility-focused analysis.

---

## 4. Experimental Design

This project follows a **stepwise, model-agnostic experimental design**.

### Step 1. Exploratory Data Analysis (EDA)

- No-show rate distribution
- Time gap between scheduling and appointment
- Basic correlation analysis (non-causal)

### Step 2. Predictive Modeling (Reproducibility Phase)

Multiple model families will be evaluated to avoid model-specific bias:

- Baseline statistical models (e.g., Logistic Regression)
- Tree-based models (e.g., Decision Tree, Gradient Boosting)
- Additional models may be included as experiments progress

Model selection is **not fixed in advance** to ensure fair reproduction.

---

## 5. Interpretation & Causality Assessment

Model outputs will be analyzed from an **actionability perspective**, not solely by feature importance rankings.

Key questions include:

- Are influential features controllable by hospital operations?
- Can these features be modified through policy or intervention?
- Do correlations indicate causal levers or merely patient characteristics?

---

## 6. BI-based Validation (Planned)

To complement model-based interpretation, BI tools will be used for structural and visual analysis, including:

- Group-wise no-show rate comparisons
- Temporal and categorical breakdowns
- Multi-dimensional slicing to assess operational controllability

The objective is to verify whether the absence of actionable causal relationships is consistent across analytical approaches.

---

## 7. Expected Outcomes

Two outcomes are considered equally valid:

### Case 1. Actionable causal factors are identified

- Enables intervention-driven operational recommendations

### Case 2. No actionable causal factors are found

- Indicates that no-show prediction alone does not support meaningful operational improvement
- Justifies shifting focus toward automation and scheduling resilience strategies

---

## 8. Project Philosophy

This project emphasizes:

- Negative or null results
- Reproducibility
- Decision-oriented analysis

Rather than optimizing metrics, the focus is on whether analysis leads to **actionable decisions**.

---

## 9. Current Status

- [x] Problem formulation
- [ ] Data preprocessing
- [ ] Model experimentation
- [ ] BI-based analysis
- [ ] Final conclusion & discussion

---

## 10. Notes

This repository is structured as an **analytical decision log**, not as a benchmark or competition-style project.
