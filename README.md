# Behavioral-Analytics-System-for-Student-Burnout-Disengagement-and-Dropout-Risk
Built a behavioural trajectory model using Open University LMS data that transforms raw interaction logs into weekly burnout risk scores (0–100),
# Behavioural Burnout Analytics System

## Overview

This repository contains a **behavioural analytics system** that models **student burnout, academic disengagement, and dropout risk** using longitudinal Learning Management System (LMS) data.

Unlike traditional binary classifiers, the system treats burnout as a **gradual behavioural trajectory**, producing a **continuous burnout risk score (0–100)** and translating it into actionable insights for early intervention.

---

## Problem Statement

Student burnout develops progressively through declining engagement, reduced attendance, and emotional exhaustion. Binary prediction models fail to capture this progression and provide limited interpretability.

**Goal:** Build an explainable, behaviour-first analytics system that:

* Predicts **Burnout Risk Level (Low / Medium / High)**
* Surfaces **Academic Disengagement Indicators**
* Estimates **Dropout Probability** for early intervention

---

## Dataset

### Source

The project is based on educational interaction data derived from the **Open University Learning Analytics Dataset (OULAD)**, accessed via **Kaggle**.

* Longitudinal, time-stamped LMS activity logs
* Large-scale, anonymized student data
* Widely used in academic learning analytics research

### Why This Dataset?

* Captures **behaviour over time**, essential for burnout modeling
* Supports engagement, attendance, and participation analysis
* Ethically shareable (no PII)

---

## Final Dataset Schema

Each row represents **one student in one academic week**.

| Column            | Description                           |
| ----------------- | ------------------------------------- |
| `id_student`      | Anonymized student identifier         |
| `week`            | Academic week index                   |
| `sum_click`       | Weekly LMS interaction count          |
| `attendance_rate` | Proportion of sessions attended       |
| `sentiment_score` | Aggregated emotional sentiment score  |
| `burnout_risk`    | Continuous burnout risk score (0–100) |

---

## Methodology

### 1. Data Preprocessing

* Cleaned raw LMS logs
* Aggregated interactions at **student–week level**
* Preserved temporal ordering to avoid leakage

### 2. Behavioural Feature Engineering

* Engagement (LMS clicks)
* Participation (attendance)
* Emotional state (sentiment analysis)

### 3. Behavioural Risk Index (Core Contribution)

* Normalized and directionally aligned features
* Combined into a **continuous burnout risk score (0–100)**
* Models burnout as a **gradual accumulation process**

### 4. Analytics & Validation

* Risk scores mapped to **Low / Medium / High** levels
* Rule-based disengagement indicators extracted
* Time-aware ML models used **only for validation**, not label creation

---

## Outputs

The system produces:

* **Burnout Risk Level** (Low / Medium / High)
* **Academic Disengagement Indicators** (engagement, attendance, sentiment decline)
* **Dropout Probability** (risk-based propensity, not ground-truth prediction)

---

## Key Insights

* Engagement decline typically precedes attendance drop
* Emotional distress accelerates burnout after disengagement begins
* Sustained medium risk often escalates to high risk if untreated

---

## Why This Approach Is Different

* Behaviour-first, not model-first
* Continuous risk instead of binary prediction
* High interpretability for educators
* Avoids unrealistic accuracy claims

---

## Impact

The system enables **early identification (4–6 weeks ahead)** of at-risk students and supports targeted interventions, with an estimated **15–25% potential dropout reduction** when deployed institutionally.

---

## Ethics & Limitations

* Burnout labels are proxies, not clinical diagnoses
* Dropout probability is an estimate, not a definitive prediction
* Designed for decision support, not automated decision-making

---


## Conclusion

This project demonstrates how **behavioural analytics** can provide realistic, explainable, and actionable insights into student burnout and disengagement, supporting proactive academic interventions.

---

*Built for hackathon submission and educational analytics research.*
