# Module 02: Control Charts — Foundations, Selection, and Analysis

This module establishes the mathematical, architectural, and operational foundations of Statistical Process Control (SPC) charts. It transitions from understanding pure process variation to implementing structured real-time monitoring workflows, rational sub-grouping configurations, algorithmic pattern evaluation, and data pipeline preparation.

---

## 1. Control Chart Anatomy and Foundations

Control charts are time-series analytical tools engineered to detect through-time changes in a process. They provide an objective statistical baseline to differentiate between **Common Cause Variation** (inherent to the system) and **Special Cause Variation** (assignable to specific external disruptions).

### 1.1 The Anatomy of a Control Chart
A control chart projects structural process metrics over sequential time series or subgroup samples ($k$).

* **Data Scale (Y-Axis):** Represents the continuous variable value or discrete attribute count/proportion of interest.
* **Time/Sequence Scale (X-Axis):** Tracks chronologically ordered observations or sequential sample subgroup indices.
* **Center Line ($CL$):** The statistical measure of location or central tendency ($\bar{\bar{X}}$, $\bar{R}$, $\bar{p}$, or $\bar{c}$).
* **Upper Control Limit ($UCL$):** The boundary representing $+3$ standard errors ($\sigma_{\bar{X}}$) from the center line.
* **Lower Control Limit ($LCL$):** The boundary representing $-3$ standard errors ($\sigma_{\bar{X}}$) from the center line.

The region bounded between $[LCL, UCL]$ defines the **Expected Natural Variation** of a stable process. Under standard normal parameters, exactly $99.73\%$ of all calculated subgroup metrics must fall within these boundaries if the process is stable.

### 1.2 Minimizing Decision Errors (Type I vs. Type II)
Invented by Dr. Walter Shewhart at Bell Laboratories in 1924, the primary statistical goal of the control chart is to balance and minimize two competing errors: