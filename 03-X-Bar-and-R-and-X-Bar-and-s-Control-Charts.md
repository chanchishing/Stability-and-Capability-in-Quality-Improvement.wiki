# $\overline{X}$ & $R$ and $\overline{X}$ & $s$ Control Charts

## 1. Introduction to Variables Control Charts
Variables control charts are deployed exclusively for **continuous or quantitative data** (e.g., dimensions, weights, temperatures, electrical current) where quality characteristics can be measured on a continuous scale. 

Unlike attributes charts, variables charts are implemented as pairs. Process control cannot be determined by location alone; it requires simultaneous tracking of both the process average and its internal variation.
* **Location Chart (Top):** Monitors the central tendency or process mean ($\overline{X}$).
* **Dispersion Chart (Bottom):** Measures process spread, variability, or dispersion ($R$ or $s$).

### Core Advantages
1. **High Information Content:** Continuous variables provide significantly more statistical power than binary attribute data (pass/fail).
2. **Small Subgroup Sizes ($n$):** Due to high statistical efficiency, small sample sizes can detect process shifts quickly.
3. **Diagnostic Capability:** Separating location shifts from dispersion changes provides immediate engineering insights for troubleshooting root causes.


## 2. Mathematical Foundations & Control Limit Derivations
The control limit multiplier constants ($A_2, A_3, D_3, D_4, B_3, B_4$) are not arbitrary numbers; they are mathematically pre-baked combinations of the $\pm 3\sigma$ **Shewhart** limits and the theoretical parameters of the **random sampling distributions** of ranges and standard deviations derived from a standard normal distribution.

## 2. Control Limit Multiplier Table (Uppercase)

For uppercase constants, the subscripts serve as **operational instructions**. The letters tell you which chart target you are calculating lines for (**$A$** for Average, **$D$** for Range/Difference, **$B$** for Standard Deviation), and the subscripts tell you which raw data metric to look up and whether you are drawing an Upper or Lower limit. 

This table is explicitly sorted by **Chart Type** to align chronologically with your lecture notes: **$\bar{X}$ (Average) charts first, followed by $R$ (Range) charts, and concluding with $s$ (Standard Deviation) charts.**

| Target Chart Type | Constant | Letter Family Meaning | Subscript Meaning / Action | Operational Formula & Application |
| :--- | :---: | :--- | :--- | :--- |
| **$\bar{X}$ (Average)** | **$A_2$** | **$A$:** Average Chart | **2:** Powered by Sample Range ($\bar{R}$) | Multiply by $\bar{R}$ to get the symmetrical limit spread for an $\bar{X}$ chart:<br>$\text{Limits} = \bar{\bar{X}} \pm A_2\bar{R}$ |
| **$\bar{X}$ (Average)** | **$A_3$** | **$A$:** Average Chart | **3:** Powered by Sample Std. Dev. ($\bar{s}$) | Multiply by $\bar{s}$ to get the symmetrical limit spread for an $\bar{X}$ chart:<br>$\text{Limits} = \bar{\bar{X}} \pm A_3\bar{s}$ |
| **$R$ (Range)** | **$D_3$** | **$D$:** Dispersion / Range | **3:** Lower Control Limit ($LCL$) | Calculates the lower boundary for the range chart:<br>$\text{LCL}_R = D_3\bar{R}$ *(Defaults to 0 if $n < 7$)* |
| **$R$ (Range)** | **$D_4$** | **$D$:** Dispersion / Range | **4:** Upper Control Limit ($UCL$) | Calculates the upper boundary for the range chart:<br>$\text{UCL}_R = D_4\bar{R}$ |
| **$s$ (Standard Deviation)** | **$B_3$** | **$B$:** Standard Deviation | **3:** Lower Control Limit ($LCL$) | Calculates the lower boundary for the standard deviation chart:<br>$\text{LCL}_s = B_3\bar{s}$ |
| **$s$ (Standard Deviation)** | **$B_4$** | **$B$:** Standard Deviation | **4:** Upper Control Limit ($UCL$) | Calculates the upper boundary for the standard deviation chart:<br>$\text{UCL}_s = B_4\bar{s}$ |




```mermaid
graph TD
    A[Start: Identify Characteristic Data Type] --> B{Is data continuous/variable or attribute?}
    B -->|Attribute Data| C[Stop: Use Attribute Charts p, np, c, u]
    B -->|Continuous Data| D{What is the subgroup size n?}
    
    D -->|n = 1| E[Stop: Use Individual & Moving Range iMR Chart]
    D -->|1 < n < 8| F[Select: X-bar and R Chart]
    D -->|n >= 8| G[Select: X-bar and s Chart]
    
    F --> H[Measure Location via Subgroup Average]
    F --> I[Measure Dispersion via Subgroup Range Max-Min]
    
    G --> J[Measure Location via Subgroup Average]
    G --> K[Measure Dispersion via Subgroup Standard Deviation]
```

### 2.1 Fundamental Statistical Constants (Lowercase)

The fundamental Statistical Constants are in lowercase constants, the subscripts serve as **historical distribution property labels**. These represent theoretical parameters derived directly from a standard normal distribution $N(0,1)$ for a given sample size $n$. They are used to strip away sample bias and estimate the true long-term process standard deviation ($\sigma$).

* $d_2$: The expected value (mean) of the relative range of a sample of size $n$ from a normal population with $\sigma = 1$.
* $d_3$: The standard deviation of the relative range of a sample of size $n$ from a normal population with $\sigma = 1$.
* $c_4$: The bias-correction factor for sample standard deviations, ensuring that $E[s/c_4] = \sigma$.

| Target Chart Type | Constant | Distribution Source | Application & Intuition |
| :--- | :---: | :--- | :--- |
| **$R$ (Range)** | **$d_2$** | Sample Range ($R$) | Represents the expected average distance between the maximum and minimum values in a standard normal sample. Used to calculate process variation: $\hat{\sigma} = \bar{R}/d_2$. |
| **$R$ (Range)** | **$d_3$** | Sample Range ($R$) | Represents the expected standard error (spread) of the range distribution itself. Used to build the dispersion limits for the $R$ chart. |
| **$s$ (Standard Deviation)** | **$c_4$** | Sample Standard Deviation ($s$) | Accounts for the systematic underestimation of variation in small sample snapshots. Used to calculate the unbiased process standard deviation: $\hat{\sigma} = \bar{s}/c_4$. |


### 2.2 Control Limit Multiplier (Uppercase)

The Control Limit Multiplier are in uppercase, the subscripts serve as **operational instructions**. The letters tell you which chart target you are calculating lines for (**$A$** for Average, **$D$** for Range/Difference, **$B$** for Standard Deviation), and the subscripts tell you which raw data metric to look up and whether you are drawing an Upper or Lower limit. 

| Target Chart Type | Constant | Letter Family Meaning | Subscript Meaning / Action | Operational Formula & Application |
| :--- | :---: | :--- | :--- | :--- |
| **$\bar{X}$ (Average)** | **$A_2$** | **$A$:** Average Chart | **2:** Powered by Sample Range ($\bar{R}$) | Multiply by $\bar{R}$ to get the symmetrical limit spread for an $\bar{X}$ chart:<br>$\text{Limits} = \bar{\bar{X}} \pm A_2\bar{R}$ |
| **$\bar{X}$ (Average)** | **$A_3$** | **$A$:** Average Chart | **3:** Powered by Sample Std. Dev. ($\bar{s}$) | Multiply by $\bar{s}$ to get the symmetrical limit spread for an $\bar{X}$ chart:<br>$\text{Limits} = \bar{\bar{X}} \pm A_3\bar{s}$ |
| **$R$ (Range)** | **$D_3$** | **$D$:** Dispersion / Range | **3:** Lower Control Limit ($LCL$) | Calculates the lower boundary for the range chart:<br>$\text{LCL}_R = D_3\bar{R}$ *(Defaults to 0 if $n < 7$)* |
| **$R$ (Range)** | **$D_4$** | **$D$:** Dispersion / Range | **4:** Upper Control Limit ($UCL$) | Calculates the upper boundary for the range chart:<br>$\text{UCL}_R = D_4\bar{R}$ |
| **$s$ (Standard Deviation)** | **$B_3$** | **$B$:** Standard Deviation | **3:** Lower Control Limit ($LCL$) | Calculates the lower boundary for the standard deviation chart:<br>$\text{LCL}_s = B_3\bar{s}$ |
| **$s$ (Standard Deviation)** | **$B_4$** | **$B$:** Standard Deviation | **4:** Upper Control Limit ($UCL$) | Calculates the upper boundary for the standard deviation chart:<br>$\text{UCL}_s = B_4\bar{s}$ |


### 2.3 Derivation of $\overline{X}$ and $R$ Chart Limits (Small Subgroups: $1 < n < 8$)
The range ($R = X_{\max} - X_{\min}$) is highly efficient for small sample sizes but loses precision when $n \ge 8$ due to extreme-value vulnerability.

#### Center Lines

$$
\begin{alignat*}{4}
&&\overline{X}_i &= \frac{\sum_{j=1}^{n} X_{ij}}{n} && \text{Subgroup Average} \\
&&R_i &= X_{i,\max} - X_{i,\min} && \text{Subgroup Range} \\
&&\overline{\overline{X}} &= \frac{\sum_{i=1}^{k} \overline{X}_i}{k} && \text{Center Line (Location)} \\
&&\overline{R} &= \frac{\sum_{i=1}^{k} R_i}{k} && \text{Center Line (Dispersion)} \\
\end{alignat*}
$$

#### Estimating Process Standard Deviation ($\sigma$)

$$
\begin{alignat*}{4}
&&E[R] &= d_2 \cdot \sigma && \\
&&\hat{\sigma} &= \frac{\overline{R}}{d_2} && \\
\end{alignat*}
$$

#### $\overline{X}$ Chart Limit Derivation (Origin of $A_2$)

$$
\begin{alignat*}{4}
&&\text{Limits}_{\overline{X}} &= \overline{\overline{X}} \pm 3 \cdot \text{SE}(\overline{X}) && \\
&& &= \overline{\overline{X}} \pm 3 \cdot \frac{\hat{\sigma}}{\sqrt{n}} && \\
&& &= \overline{\overline{X}} \pm 3 \cdot \frac{\overline{R}}{d_2 \sqrt{n}} && \because \hat{\sigma} = \frac{\overline{R}}{d_2} \\
&& &= \overline{\overline{X}} \pm \left( \frac{3}{d_2 \sqrt{n}} \right) \overline{R} && \\
&& &= \overline{\overline{X}} \pm A_2 \overline{R} && \text{where } A_2 = \frac{3}{d_2 \sqrt{n}} \\
\end{alignat*}
$$

#### $R$ Chart Limit Derivation (Origin of $D_3$ and $D_4$)

$$
\begin{alignat*}{4}
&&\text{Limits}_{R} &= E[R] \pm 3 \cdot \sigma_R && \\
&& &= \overline{R} \pm 3 \cdot (d_3 \cdot \hat{\sigma}) && \because \sigma_R = d_3 \sigma \\
&& &= \overline{R} \pm 3 \cdot d_3 \cdot \left(\frac{\overline{R}}{d_2}\right) && \because \hat{\sigma} = \frac{\overline{R}}{d_2} \\
&& &= \left(1 \pm 3 \frac{d_3}{d_2}\right) \overline{R} && \\
&&\text{UCL}_R &= \left(1 + 3 \frac{d_3}{d_2}\right) \overline{R} = D_4 \overline{R} && \text{where } D_4 = 1 + 3 \frac{d_3}{d_2} \\
&&\text{LCL}_R &= \left(1 - 3 \frac{d_3}{d_2}\right) \overline{R} = D_3 \overline{R} && \text{where } D_3 = \max\left(0, 1 - 3 \frac{d_3}{d_2}\right) \\
\end{alignat*}
$$

*Note: For small samples ($n < 7$), the lower limit $D_3$ evaluates mathematically to a negative value. Because a range cannot be negative, $\text{LCL}_R$ defaults to zero or is omitted entirely.*

### 2.3 Derivation of $\overline{X}$ and $s$ Chart Limits (Large Subgroups: $n \ge 8$)
When sample sizes increase, the range ignores valuable information from inner data points. The sample standard deviation ($s$) uses every measurement, stabilizing the chart against extreme outlier effects.

#### Center Lines

$$
\begin{alignat*}{4}
&&s_i &= \sqrt{\frac{\sum_{j=1}^{n}(X_{ij} - \overline{X}_i)^2}{n-1}} && \text{Subgroup Standard Deviation} \\
&&\overline{s} &= \frac{\sum_{i=1}^{k} s_i}{k} && \text{Center Line (Dispersion)} \\
\end{alignat*}
$$

#### Estimating Process Standard Deviation ($\sigma$)

$$
\begin{alignat*}{4}
&&E[s] &= c_4 \cdot \sigma && \\
&&\hat{\sigma} &= \frac{\overline{s}}{c_4} && \\
\end{alignat*}
$$

#### $\overline{X}$ Chart Limit Derivation (Origin of $A_3$)

$$
\begin{alignat*}{4}
&&\text{Limits}_{\overline{X}} &= \overline{\overline{X}} \pm 3 \cdot \frac{\hat{\sigma}}{\sqrt{n}} && \\
&& &= \overline{\overline{X}} \pm 3 \cdot \frac{\overline{s}}{c_4 \sqrt{n}} && \because \hat{\sigma} = \frac{\overline{s}}{c_4} \\
&& &= \overline{\overline{X}} \pm \left( \frac{3}{c_4 \sqrt{n}} \right) \overline{s} && \\
&& &= \overline{\overline{X}} \pm A_3 \overline{s} && \text{where } A_3 = \frac{3}{c_4 \sqrt{n}} \\
\end{alignat*}
$$

#### $s$ Chart Limit Derivation (Origin of $B_3$ and $B_4$)
Using the statistical definition of the standard error of $s$ ($\sigma_s = \sigma \sqrt{1 - c_4^2}$):

$$
\begin{alignat*}{4}
&&\text{Limits}_{s} &= E[s] \pm 3 \cdot \sigma_s && \\
&& &= \overline{s} \pm 3 \cdot \hat{\sigma} \sqrt{1 - c_4^2} && \\
&& &= \overline{s} \pm 3 \cdot \left(\frac{\overline{s}}{c_4}\right) \sqrt{1 - c_4^2} && \because \hat{\sigma} = \frac{\overline{s}}{c_4} \\
&& &= \left(1 \pm \frac{3}{c_4}\sqrt{1 - c_4^2}\right) \overline{s} && \\
&&\text{UCL}_s &= \left(1 + \frac{3}{c_4}\sqrt{1 - c_4^2}\right) \overline{s} = B_4 \overline{s} && \text{where } B_4 = 1 + \frac{3}{c_4}\sqrt{1 - c_4^2} \\
&&\text{LCL}_s &= \left(1 - \frac{3}{c_4}\sqrt{1 - c_4^2}\right) \overline{s} = B_3 \overline{s} && \text{where } B_3 = \max\left(0, 1 - \frac{3}{c_4}\sqrt{1 - c_4^2}\right) \\
\end{alignat*}
$$


## 3. Operational Workflow for Chart Evaluation
To construct and implement variables control charts correctly, a structured procedural flow must be followed.

### The Seven-Step Selection & Execution Process
1. **Select the Characteristic:** Identify the specific quantitative continuous parameter critical to customer requirements (CTQ). Validate the measurement system.
2. **Formulate the Sampling Plan:** Determine the subgroup size ($n$) and historical measurement interval ($k$ sub-groups). For $1 < n < 8$, $\overline{X}$ and R-chart. For $n \ge 8$, $\overline{X}$ and $s$-chart.
3. **Collect Data & Arrange Order:** Ensure data sequence retains strict chronological time-ordering.
4. **Execute Data Transformation:** Convert records from dependent single-column stacks into structured multi-column independent wide frames where each row represents a unique sample subgroup.
5. **Calculate Core Statistics:** Compute subgroup means, ranges/standard deviations, and determine overall center lines ($\overline{\overline{X}}, \overline{R}, \overline{s}$).
6. **Generate Control Limits:** Apply the corresponding pre-calculated chart constants to construct upper and lower boundaries.
7. **Evaluate Process Control:** Apply statistical rulesets sequentially to isolate special-cause variation.


```mermaid
graph TD
    Step1[1. Select Critical-to-Quality Characteristic] --> Step2[2. Establish Sampling Plan: Determine n and k]
    Step2 --> Step3[3. Collect Chronological, Time-Ordered Samples]
    Step3 --> Step4[4. Transform Data from Dependent to Independent Format]
    Step4 --> Step5[5. Calculate Local Subgroup Statistics & Center Lines]
    Step5 --> Step6[6. Apply Constants to Generate Control Limits]
    Step6 --> Step7[7. Evaluate Dispersion Chart First, then Location Chart]
```


## 4. The Golden Rule of Control Chart Interpretation

> **CRITICAL RULE:** The dispersion chart ($R$ or $s$) must ALWAYS be analyzed and brought into a state of statistical control before the location chart ($\overline{X}$) can be interpreted.

### Theoretical Reason
The calculation of the $\overline{X}$ chart’s control limits relies completely on the calculated average dispersion value ($\overline{R}$ or $\overline{s}$). 
$$\text{Control Limits}_{\overline{X}} = \overline{\overline{X}} \pm A_2\overline{R}$$

If the dispersion chart is out of control:
1. The process variance is unstable, meaning the standard error is shifting unpredictably.
2. Out-of-control extreme variation will artificially inflate the value of $\overline{R}$ or $\overline{s}$.
3. This inflation mathematically widens the control limits on the $\overline{X}$ chart.
4. Overly wide limits cause a high **Type II error rate** (missing actual process mean shifts because the limits are improperly broad), masking true out-of-control conditions on the location chart.

```mermaid
graph TD
    Start[Analyze Control Charts] --> DispChart[Step 1: Evaluate Dispersion Chart R or s]
    DispChart --> DispCheck{Any Rule 1-4 Violations Detected?}
    
    DispCheck -->|Yes: Out of Control| Inflation[Dispersion Limits Artificially Wide]
    Inflation --> Blowback[X-bar Chart Control Limits Blown Up]
    Blowback --> ActionRequired[STOP: Identify Special Causes / Re-calculate Limits]
    
    DispCheck -->|No: In Statistical Control| LocChart[Step 2: Evaluate Location Chart X-bar]
    LocChart --> LocCheck{Any Rule 1-8 Violations Detected?}
    
    LocCheck -->|Yes: Out of Control| MeanShift[Process Mean Stochastically Unstable]
    MeanShift --> ActionRequired
    
    LocCheck -->|No: In Statistical Control| Stable[Process is Thermodynamically Stable]
    Stable --> CapStudy[Proceed to Next Phase: Process Capability Study]
```


## 5. Tutor Insights & Advanced Deep Dives

### 💡 Core Distinctions for Exams: Control Limits vs. Specification Limits
* **Specification Limits (USL / LSL):** Determined externally by design engineers or customer requirements (e.g., $1.041 \pm 0.006$ inches). They dictate **Process Capability** and apply directly to **individual product units**.
* **Control Limits (UCL / LCL):** Derived internally from real-world process data calculations. They dictate **Process Stability** and apply strictly to **subgroup statistics ($\overline{X}, R, s$)**.
* *Warning:* Never plot specification limits on a variables control chart. Subgroup averages have a variance of $\sigma^2/n$, while individual units have a variance of $\sigma^2$. Comparing a subgroup average directly to individual product spec lines is a catastrophic statistical error.

### 💡 Estimating True Sigma ($\sigma$) vs. Calculated Sample Standard Deviation ($s$)
* $s$ represents the sample standard deviation calculated from a local snapshot of a single subgroup.
* $\hat{\sigma}$ is the estimated standard deviation of the **entire continuous process distribution** through time. 
* To perform future capability analysis, we must calculate $\hat{\sigma}$ from the long-term control chart itself using bias correction:
$$\hat{\sigma} = \frac{\overline{R}}{d_2} \quad \text{or} \quad \hat{\sigma} = \frac{\overline{s}}{c_4}$$



## Appendix A - lolcat sample code of using X Bar and R and X Bar and s Control Charts

```R
# ==============================================================================
# Lecture 3: Variables Control Charts Implementation (X-bar/R & X-bar/s)
# Package Requirement: LOLcat
# ==============================================================================

# Load necessary library
library(LOLcat)

# ------------------------------------------------------------------------------
# SECTION 1: X-BAR AND RANGE (R) CHART WORKFLOW (Small Subgroups: 1 < n < 8)
# ------------------------------------------------------------------------------

# 1.1 Load and View Raw Subgroup Data
# Assuming xbar.r.column is imported into your workspace.
# Structure: Contains 'measure' (continuous metric) and 'sample' (subgroup indicator)
head(xbar.r.column)

# 1.2 Generate and Render the X-bar and R Charts
# By default, LOLcat applies Rules 1-4 to both charts.
spc.chart.variables.mean.and.meanrange(
  data = xbar.r.column$measure,
  sample = xbar.r.column$sample,
  chart.1.title = "X-bar Chart: Outside Diameter",
  chart.2.title = "R Chart: Outside Diameter"
)

# 1.3 Extract Explicit Chart Limits and Center Lines
# Capture the extensive statistical output matrix into an evaluation object
xbar.r.eval <- spc.chart.variables.mean.and.meanrange(
  data = xbar.r.column$measure,
  sample = xbar.r.column$sample
)

# Extract uniquely repeating values to isolate standalone boundaries
lims.chart.1 <- unique(data.frame(
  LCL = xbar.r.eval$chart.1.lcl,
  CL  = xbar.r.eval$chart.1.center,
  UCL = xbar.r.eval$chart.1.ucl
))
cat("--- X-bar Chart Limits ---\n")
print(lims.chart.1)

lims.chart.2 <- unique(data.frame(
  LCL = xbar.r.eval$chart.2.lcl,
  CL  = xbar.r.eval$chart.2.center,
  UCL = xbar.r.eval$chart.2.ucl
))
cat("\n--- Range (R) Chart Limits ---\n")
print(lims.chart.2)

# 1.4 Overriding Default Rulesets (Testing Full Western Electric Rules 1-8)
xbar.r.eval.allrules <- spc.chart.variables.mean.and.meanrange(
  data = xbar.r.column$measure,
  sample = xbar.r.column$sample,
  chart.1.control.rules = spc.rulesets.all.rules(),  # Evaluates Rules 1-8
  chart.2.control.rules = spc.rulesets.default()     # Evaluates Rules 1-4
)

# 1.5 Automated Control Violation Inspection
# Logical test to verify if ANY special causes exist
any.xbar.violation <- any(xbar.r.eval$chart.1.is.control.violation)
any.r.violation    <- any(xbar.r.eval$chart.2.is.control.violation)

cat(paste("Any X-bar Chart Violations:", any.xbar.violation, "\n"))
cat(paste("Any Range Chart Violations:", any.r.violation, "\n"))

# Detailed listing of which structural rules were tripped
lapply(xbar.r.eval$chart.1.control.rules.violation, unique)
lapply(xbar.r.eval$chart.2.control.rules.violation, unique)


# ------------------------------------------------------------------------------
# SECTION 2: X-BAR AND STANDARD DEVIATION (s) CHART WORKFLOW (Large Subgroups: n >= 8)
# ------------------------------------------------------------------------------

# 2.1 Importing and Restructuring Dependent Stacks
# Load file with 32 subgroups of size n=8 (stacked structure)
xbar.s.raw <- read.table("xbar-s.txt", header = TRUE)

# Transpose structural layout from dependent format to independent flat format
xbar.s.new <- transform.dependent.format.to.independent.format(xbar.s.raw)

# Clean structural framing: Inject correct time-ordered sample numbers and sort
xbar.s.new$Sample <- rep(1:32, each = 8)
xbar.s.clean <- xbar.s.new[, !names(xbar.s.new) %in% c("cell")] # Drop historical cell tag
xbar.s.clean <- xbar.s.clean[order(xbar.s.clean$Sample), ]

# 2.2 Plotting X-bar and s Chart with Custom Axis Demarcations
spc.chart.variables.mean.and.sigma(
  data = xbar.s.clean$measure,
  sample = xbar.s.clean$Sample,
  chart.1.title = "Mean Chart (Plating Voids)",
  chart.2.title = "S Chart (Plating Voids)",
  chart.1.ylab  = "Amps",
  chart.2.ylab  = "Standard Deviation"
)

# 2.3 Extracting Exact Control Limits for s-Chart Workflow
xbar.s.eval <- spc.chart.variables.mean.and.sigma(
  data = xbar.s.clean$measure,
  sample = xbar.s.clean$Sample
)

lims.s.mean <- unique(data.frame(
  LCL = xbar.s.eval$chart.1.lcl,
  CL  = xbar.s.eval$chart.1.center,
  UCL = xbar.s.eval$chart.1.ucl
))
cat("\n--- X-bar Chart Limits (from s-chart) ---\n")
print(lims.s.mean)

lims.s.disp <- unique(data.frame(
  LCL = xbar.s.eval$chart.2.lcl,
  CL  = xbar.s.eval$chart.2.center,
  UCL = xbar.s.eval$chart.2.ucl
))
cat("\n--- Standard Deviation (s) Chart Limits ---\n")
print(lims.s.disp)

# 2.4 Process Optimization: Long-Term Sigma Estimation (Bias-Corrected)
# Calculation formula: hat(sigma) = bar(s) / c4
# Pull the unique center line value from the dispersion evaluation track
bar.s <- unique(xbar.s.eval$chart.2.center)

# Subgroup size n=8 matches a specific theoretical c4 constant
# Extracting the estimation through explicit calculation in R
sig.est <- bar.s / statistical.constants.c4(n = 8)
cat(paste("\nCalculated Estimate for Process Long-Term Sigma:", round(sig.est, 5), "\n"))
```


## Appendix B - ASCII Art illustrion

```
=============================================================================
             DATA RESTRICTION & TRANSFORMATION ARCHITECTURE
=============================================================================

RAW STACKED FORMAT (Dependent)           FLAT WIDE SUBGROUP FORMAT (Independent)
(LOLcat input: xbar.s.raw)               (LOLcat output: xbar.s.clean)
                                         
   +----------+-----------+                 +--------+------------------------+
   |  Sample  |  Measure  |                 | Subgrp |  Individual Measures   |
   +----------+-----------+                 +--------+------------------------+
   |    1     |   2.45    |                 |   G1   | [2.45, 2.51, ..., 2.38]| --> n=5 or n=8
   |    1     |   2.51    |                 |   G2   | [2.33, 2.41, ..., 2.44]|
   |    1     |   2.38    |  TRANSFORM      |   G3   | [2.60, 2.55, ..., 2.52]|
   |    2     |   2.33    | --------------> |   ..   | [ ...   ...   ...  ...]|
   |    2     |   2.41    |  (Transpose)    |   ..   | [ ...   ...   ...  ...]|
   |    2     |   2.44    |                 |   k    | [2.44, 2.49, ..., 2.41]| --> k=26 or k=32
   +----------+-----------+                 +--------+------------------------+
        |          |                                     |           |
        v          v                                     v           v
   Identical   Individual                            Continuous   Calculated
   Subgroup    Continuous                            Time-Row     Subgroup
   Triggers    Data Point                            Sequence     Statistics
                                                                  (X-bar, R, s)

=============================================================================
             VARIABLES CONTROL CHART DUAL-VIEW INTERPRETATION
=============================================================================

          [LOCATION TRACKING]
          X-bar Chart (Means)
          +-------------------------------------------------------+
      UCL | - - - - - - - - - - - - - - - - - - - - - - - - - - - | = X-double-bar + (A2 * R-bar)
          |       o           o                                   |
       CL | -------\---------\-----------------------------------| = X-double-bar
          |         o         o       o                           |
      LCL | - - - - -\-------/-------\- - - - - - - - - - - - - - | = X-double-bar - (A2 * R-bar)
          +-----------o-----o---------o---------------------------+
                        \ /             \
                         X               \  INFLUENCED BY VARIANCE STABILITY!
                        / \               \
          +------------o---o---------------+----------------------+
      UCL | - - - - - / - - \ - - - - - - - \ - - - - - - - - - - | = D4 * R-bar
          |          o       o               o                    |
       CL | --------/---------\-------------/---------------------| = R-bar
          |                                o                      |
      LCL | - - - - - - - - - - - - - - - - - - - - - - - - - - - | = D3 * R-bar (or 0 if n < 7)
          +-------------------------------------------------------+
          R or s Chart (Dispersion)
          [CRITICAL: MUST BE EVALUATED FIRST!]

```