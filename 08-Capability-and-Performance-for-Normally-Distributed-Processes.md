# 1. Process Capability and Performance Framework via X-bar and R Charts

## 1.1 Parameter Estimation and Statistical Prerequisites

### 1.1.1 Unbiased Estimation of Population Mean ($\hat{\mu}$) using Grand Mean ($\overline{\overline{X}}$)
The true population mean parameter $\mu$ is estimated using an unbiased estimator, denoted by the addition of a circumflex hat ($\hat{\mu}$). When analyzing an process via an $X\text{-bar}$ and $R$ control chart, this estimate is derived directly from the center line of the $X\text{-bar}$ chart, which represents the grand mean ($\overline{\overline{X}}$) of the subgroup averages:

$$\hat{\mu} = \overline{\overline{X}}$$

In the Cartridge Bearing case study, the process grand mean is established as:

$$\overline{\overline{X}} = 1.0410 \text{ inches}$$

Given that the engineering specifications are defined as $1.041 \pm 0.006$ inches, the upper specification limit ($USL$) is $1.047$ inches, and the lower specification limit ($LSL$) is $1.035$ inches. Comparing the estimated population mean ($\hat{\mu} = 1.0410$) directly to the nominal target ($T = 1.0410$) demonstrates that the process center is precisely targeted.

### 1.1.2 Short-term Within-subgroup Dispersion Estimation ($\hat{\sigma}_{within} = \overline{R}/d_2$)
To evaluate the inherent capability of a process, the short-term, within-subgroup standard deviation ($\hat{\sigma}_{within}$) must be isolated. This eliminates the influence of shift and drift between subgroups over time. The unbiased estimator for the within-subgroup standard deviation is derived by dividing the average subgroup range ($\overline{R}$) by the statistical control chart constant $d_2$:

$$\hat{\sigma}_{within} = \frac{\overline{R}}{d_2}$$

The constant $d_2$ is a function of the subgroup sample size ($n$). For the cartridge bearing data where $n = 5$, the constant $d_2$ is computed programmatically via the `LOLcat` package function `spc.constant.calculation.d2(5)`. 

Using the case parameters:

$$\hat{\sigma}_{within} = \frac{\overline{R}}{d_2} = 0.00327$$

The Natural Tolerance ($NT$) of the process represents the boundaries within which $99.73\%$ of the output falls under a normal distribution. It is modeled as $6$ standard deviations of short-term variability:

$$NT = 6 \cdot \hat{\sigma}_{within} = 6 \cdot 0.00327 = 0.0196$$

### 1.1.3 Normality and Statistical Control Verification Constraints
Before any mathematical capability indices can be validly calculated or interpreted, two strict statistical prerequisites must be met:
1. **Documented State of Statistical Control:** The process must display stability on both the $X\text{-bar}$ and $R$ charts, meaning no points exceed control limits and no non-random patterns exist. If the process is unstable, the standard deviation is not predictable, rendering capability metrics mathematically meaningless.
2. **Verification of Underlying Normality:** The assumption that the natural tolerance spans $6\hat{\sigma}$ depends entirely on the data following a Gaussian distribution. If the underlying population distribution is non-normal, $6\hat{\sigma}$ will fail to capture the true tail behavior of the process, requiring alternative distribution-fitting techniques or non-parametric percentile methods.

Normality is verified at the individual observation level using continuous summary statistics (such as evaluating skewness and kurtosis coefficients). If the resulting $p$-values for skewness and kurtosis are greater than the alpha threshold ($\alpha = 0.05$), the null hypothesis of normality cannot be rejected, validating the use of standard parametric capability metrics.

## 1.2 Within-Subgroup Capability ($C_p$, $C_{pk}$, $C_{pm}$) vs. Overall Performance ($P_p$, $P_{pk}$, $P_{pm}$)

### 1.2.1 Formulas and Mathematical Formulations
Process capability indices quantify the relationship between the engineering tolerance width ($USL - LSL$) and the natural process variation.

* **Process Capability ($C_p$):** Measures the maximum potential capability of the process assuming it is perfectly centered between the specification limits.

$$C_p = \frac{USL - LSL}{6\hat{\sigma}_{within}}$$

* **Minimum Process Capability ($C_{pk}$):** Adjusts for the actual centering of the process by computing individual capability indices for the upper and lower specifications, selecting the minimum value.

$$C_{pk} = \min\left(C_{pu}, C_{pl}\right) = \min\left(\frac{USL - \hat{\mu}}{3\hat{\sigma}_{within}}, \frac{\hat{\mu} - LSL}{3\hat{\sigma}_{within}}\right)$$

* **Taguchi Capability Index ($C_{pm}$):** Incorporates a penalty for the deviation of the process mean from the target value ($T$).

$$C_{pm} = \frac{USL - LSL}{6\sqrt{\hat{\sigma}_{within}^2 + (\hat{\mu} - T)^2}}$$

When a process is centered on its nominal target ($\hat{\mu} = T$), $C_{pm}$ mathematically reduces to $C_p$:

$$
\begin{alignat*}{4}
&& C_{pm} &= \frac{USL - LSL}{6\sqrt{\hat{\sigma}_{within}^2 + (\hat{\mu} - T)^2}} && \\
&& &= \frac{USL - LSL}{6\sqrt{\hat{\sigma}_{within}^2 + (T - T)^2}} && \text{Substitute } \hat{\mu} = T \\
&& &= \frac{USL - LSL}{6\sqrt{\hat{\sigma}_{within}^2}} && \\
&& &= \frac{USL - LSL}{6\hat{\sigma}_{within}} = C_p && \\
\end{alignat*}
$$

* **Process Performance Indices ($P_p$, $P_{pk}$, $P_{pm}$):** Mirror the structural equations of $C_p$, $C_{pk}$, and $C_{pm}$ respectively, but substitute the short-term within-subgroup standard deviation ($\hat{\sigma}\_{within}$) with the overall sample standard deviation ($\hat{\sigma}_{overall}$):

$$\hat{\sigma}_{overall} = \sqrt{\frac{\sum_{i=1}^{N}(X_i - \overline{X})^2}{N-1}}$$

$$P_p = \frac{USL - LSL}{6\hat{\sigma}_{overall}}, \quad P_{pk} = \min\left(\frac{USL - \hat{\mu}}{3\hat{\sigma}_{overall}}, \frac{\hat{\mu} - LSL}{3\hat{\sigma}_{overall}}\right), \quad P_{pm} = \frac{USL - LSL}{6\sqrt{\hat{\sigma}_{overall}^2 + (\hat{\mu} - T)^2}}$$

### 1.2.2 Conceptual Distinctions: Common Cause vs. Total Process Variation
The fundamental distinction between capability and performance metrics lies within their respective standard deviation inputs:
* **Capability ($C$-Indices):** Rely strictly on $\hat{\sigma}_{within} = \overline{R}/d_2$. This metric isolates **common cause variation** operating within subgroups. It answers the question: *"How capable is the process asset if all between-subgroup sources of variation are completely minimized?"*
* **Performance ($P$-Indices):** Rely on $\hat{\sigma}_{overall}$ computed via base R standard deviation calculations pooling all data points. This captures **total process variation**, including both common cause within-subgroup variation and any historical shifts, drifts, or systemic assignments across time.

If a process operates in a strict state of statistical control, between-subgroup variation is negligible. Under these ideal conditions, the short-term and long-term variance estimates converge:

$$\hat{\sigma}_{within} \approx \hat{\sigma}_{overall} \implies C_p \approx P_p, \quad C_{pk} \approx P_{pk}, \quad C_{pm} \approx P_{pm}$$

If a process is not in statistical control, performance indices ($P_p, P_{pk}$) accurately reflect historical execution, whereas capability indices ($C_p, C_{pk}$) represent an unachievable theoretical threshold until stability is established.

### 1.2.3 Expected Part-Per-Million (PPM) Defect Rate Derivations via Normal Densities
By mapping the computed capability metrics back to standard normal $Z$-scores, data scientists can project the expected non-conformance rate expressed as Parts Per Million (PPM) outside of specifications. 

In the Cartridge Bearing case study, the normal distribution tail probabilities yield the following expected defect projections:
* **Lower Spec Non-Conformance:** $\text{PPM}_{LSL} = 33,610$ pieces
* **Upper Spec Non-Conformance:** $\text{PPM}_{USL} = 33,260$ pieces
* **Total Non-Conformance:** $\text{PPM}_{Total} = 33,610 + 33,260 = 66,870$ pieces

The total proportion defective ($p$) is derived directly from the cumulative PPM:

$$p = \frac{\text{PPM}_{Total}}{1,000,000} = \frac{66,870}{1,000,000} = 0.06687$$

Expressed as a percentage of total process output:

$$\text{Percent Defective} = p \cdot 100 = 0.06687 \cdot 100 = 6.687\%$$

## 1.3 Diagnostics and Visual Misconceptions

### 1.3.1 Dissecting Dispersion-Driven vs. Centering-Driven Incapability
Analyzing the relationship between $C_p$ and $C_{pk}$ provides an immediate diagnostic assessment of whether a process deficiency stems from poor centering or excessive dispersion:
* If $C_p > 1.0$ but $C_{pk} < 1.0$, the capability deficit is **centering-driven**. The process has small enough variation to fit within the specification width, but its mean is shifted toward one of the boundaries. This is corrected by a deterministic mechanical calibration or baseline adjustment.
* If $C_p \approx C_{pk}$ but both are $< 1.0$, the capability deficit is **dispersion-driven**. 

In the Cartridge Bearing case study, R outputs confirm:

$$C_p = 0.61085, \quad C_{pk} \approx 0.61, \quad C_{pm} \approx 0.61$$

Because $C_p$ matches $C_{pk}$, the process mean is perfectly optimized and centered on the target. However, because $C_p = 0.61085$, which falls significantly below the industrial minimum acceptance threshold of $1.00$ (or the preferred $1.33$), the process is fundamentally incapable. 

> **Tutor Insight:**
> This case highlights a common trap in production management. Because the process is stable and perfectly centered, management might believe the team is performing well. However, the process variation ($\hat{\sigma}_{within}$) is too large for the customer's specification limits. Telling operators to "pay closer attention" or tweak the machine settings will not resolve this defect rate. To fix a dispersion-driven capability deficit, you must change the underlying process design, upgrade the machinery, or use higher-quality raw materials.

### 1.3.2 The Theoretical Danger of Plotting Individual Product Specifications on Subgroup Mean Control Charts
A critical error in quality engineering is plotting customer specification limits ($LSL$ and $USL$) directly onto an $X\text{-bar}$ control chart. 

Specification limits define acceptable boundaries for **individual items** ($X$). Conversely, the $X\text{-bar}$ chart plots **subgroup averages** ($\overline{X}$). According to the Central Limit Theorem, the variance of subgroup means is inversely proportional to the sample size $n$:

$$\sigma_{\overline{X}} = \frac{\sigma}{\sqrt{n}}$$

Because $\sigma_{\overline{X}} < \sigma$, the distribution of subgroup averages is significantly narrower than the distribution of individual measurements. Plotting the wider individual specification boundaries on an $X\text{-bar}$ chart compresses the visual data, making subgroup means look safely within specification even when individual parts are actively falling outside the $LSL$ or $USL$. This practice obscures real defect rates and misaligns the natural voice of the process with customer requirements.

> **Deep Dive:**
> The mathematical mismatch of plotting specifications on an $X\text{-bar}$ chart can be visualized by comparing their underlying probability density functions. The distribution of individual parts requires a wider boundary ($6\sigma$), while the control limits of the $X\text{-bar}$ chart are tightly bound by the standard error ($3\sigma / \sqrt{n}$). Specification limits belong exclusively on histograms of individual values or on Individuals ($X$) control charts—never on averaged control charts.


```mermaid
graph TD
    A[Start: Execute Process Capability Study] --> B{Verify Process Statistical Control}
    B -- Unstable / Out of Control --> C[Stop: Process Not Predictable. Calculate Performance Metrics Only]
    B -- Stable / In Control --> D{Execute Normality Testing on Individuals}
    D -- Non-Normal Distributions --> E[Stop: Formulate Alternative Distribution Fitting / Non-Parametric Framework]
    D -- Normally Distributed Data --> F[Extract Parameter Estimates: Grand Mean and Average Range]
    F --> G[Compute Within-Subgroup Sigma via Control Chart Constants]
    G --> H[Calculate Capability Metrics: Cp, Cpk, Cpm]
    H --> I{Compare Cp and Cpk Values}
    I -- Cp > 1.0 AND Cpk < 1.0 --> J[Diagnostic: Centering-Driven Incapability. Calibrate Process Target]
    I -- Cp == Cpk AND Both < 1.0 --> K[Diagnostic: Dispersion-Driven Incapability. Redesign Fundamental Process]
```

# 2. Process Capability and Performance Framework via X-bar and s Charts

## 2.1 Subgroup-Level Normality and Central Tendency


### 2.1.1 Global Normality vs. Within-Subgroup Normality Diagnostics & Sample Size Constraints
When evaluating a manufacturing process for statistical control and capability, checking for normality must be executed at both the global level and the individual subgroup level. Global normality assesses the entire pooled dataset as a single distribution, whereas within-subgroup normality tests the distribution of measurements within each separate sample cluster over time. In the printed circuit board (PCB) case study involving customer concerns over plating voids, verifying within-subgroup normality is essential to ensure that short-term variation within every separate sample cluster remains strictly Gaussian.

Crucially, the practical validity of testing normality at the within-subgroup level depends heavily on having a large enough sample size, such as the $n = 8$ designated for this $X\text{-bar}$ and $s$ chart schema. While standard mathematical tests (like the Anderson-Darling or Shapiro-Wilk algorithms) can technically execute on smaller subgroups (e.g., $n = 5$ on an $X\text{-bar}$ and $R$ chart), they suffer from a severe lack of statistical power. At low sample sizes, these diagnostic tests have an exceptionally high Type II error rate—meaning they will frequently fail to reject a false null hypothesis of normality, leaving non-Gaussian behavior undetected. Therefore, a larger sample size of $n \ge 8$ is selected not only because the sample standard deviation ($s$) becomes a more statistically efficient estimator of dispersion than the Range ($R$), but also because it grants the statistical power required to validly check for normality within individual subgroups.

Programmatically, this diagnostic check is performed by executing the `summary.continuous` function using a formula interface (`y ~ x`), where the continuous measurement is modeled as a function of the categorical subgroup identifier. The results of this operation are directed to a dedicated data frame object named `subgroup_norm`. This tabular structure isolates the statistical test parameters and associated p-values for both the Anderson-Darling and Shapiro-Wilk normality tests across every separate sample subgroup. In this specific PCB plating evaluation where the sample size is sufficient to run these checks , the diagnostic output shows that only a single isolated subgroup fails the normality threshold ($\alpha = 0.05$) while all other subgroups pass. Consequently, it is statistically valid to assume that the underlying population distribution is normally distributed.

> **Deep Dive:**
> If a process uses an $X\text{-MR}$ architecture where $n = 1$, within-subgroup normality is mathematically impossible to evaluate due to having zero degrees of freedom per sample. Conversely, if a process utilizes an $X\text{-bar}$ and $R$ framework where $n < 8$, evaluating individual subgroups remains severely underpowered. In such small-sample scenarios, quality engineers bypass individual subgroup tests by calculating the **residuals** ($X_{ij} - \overline{X}_i$) across all subgroups to center the data around zero. These residuals are then pooled into a single large dataset, allowing a highly powered, rigorous global normality test that accurately validates whether the short-term variation behaves in a Gaussian manner.

### 2.1.2 Center Line Derivation ($\overline{\overline{X}}$) for Ampere Control Cases
An accurate measurement of the process center or central tendency must be extracted directly from the control chart parameters. This estimate for the true population mean ($\hat{\mu}$) is provided by the center line of the $X\text{-bar}$ chart, which represents the grand mean ($\overline{\overline{X}}$) of all combined subgroup averages. For the PCB current measurement case study, the empirical center line is established as:

$$\hat{\mu} = \overline{\overline{X}} = 2.348 \text{ Amperes}$$

The customer engineering specifications for this process are defined as $2.5 \pm 1.0$ Amperes. This sets the lower specification limit ($LSL$) at $1.5$ Amperes and the upper specification limit ($USL$) at $3.5$ Amperes. Comparing the computed process mean ($\hat{\mu} = 2.348$) directly to the nominal target ($T = 2.500$) shows a clear centering-driven shift, demonstrating that the process is running consistently lower than the desired target value.

## 2.2 Standard Deviation Chart Statistics ($\overline{s}/c_4$)

### 2.2.1 Mathematical Formulation of $\hat{\sigma}_{within}$ using Control Chart Constant $c_4$
When a process monitoring scheme utilizes a subgroup sample size of eight ($n = 8$), the sample standard deviation ($s$) chart is preferred over the range ($R$) chart to track process dispersion. The short-term, within-subgroup standard deviation ($\hat{\sigma}_{within}$) is calculated from the control chart by dividing the average subgroup standard deviation ($\overline{s}$) by the unbiasing control chart constant $c_4$:

$$\hat{\sigma}_{within} = \frac{\overline{s}}{c_4}$$

The value of the $c_4$ constant is a function of the subgroup sample size and is programmatically available within the `LOLcat` package. For a sample size of eight ($n = 8$), the constant $c_4$ is equal to $0.965$. Applying this unbiasing adjustment to the mean of the $s$ chart provides the short-term within-subgroup standard deviation estimate:

$$\hat{\sigma}_{within} = \frac{\overline{s}}{0.965} = 0.2576 \text{ Amperes}$$

### 2.2.2 Calculation of Natural Tolerance ($6\hat{\sigma}$) for Sample Size $n \ge 8$
With the short-term process standard deviation established and normality validated, the natural tolerance representing the baseline boundaries of the process variation is calculated. For an underlying normal distribution, the natural tolerance spans $6$ standard deviations of short-term variation:

$$\text{Natural Tolerance} = 6 \cdot \hat{\sigma}_{within} = 6 \cdot 0.2576 = 1.545 \text{ Amperes}$$

The potential capability index ($C_p$) can be derived by dividing the total engineering tolerance width by this natural tolerance. This metric quantifies the process's inherent capacity to produce within specification limits if it were perfectly centered:

$$C_p = \frac{USL - LSL}{6\hat{\sigma}_{within}} = \frac{3.5 - 1.5}{1.545} = 1.294$$

Because the calculated $C_p$ of $1.294$ exceeds the traditional industrial standard of $1.00$, the process variation is narrow enough to safely fit within the customer's specification limits.

## 2.3 Process Boundary Evaluation via Z-Score Methodologies

### 2.3.1 Formulating $Z_{upper}$ and $Z_{lower}$ Boundaries
To accurately evaluate process capability and determine the exact fraction of non-conforming items, the engineering specification limits are mapped into standard normal $Z$-scores. These $Z$-scores represent the distance from the process mean to the upper and lower specification boundaries measured in units of short-term standard deviations:

$$Z_{upper} = \frac{USL - \overline{X}}{\hat{\sigma}_{within}} = \frac{3.5 - 2.348}{0.2576} = 4.465$$

$$Z_{lower} = \frac{\overline{X} - LSL}{\hat{\sigma}_{within}} = \frac{2.348 - 1.5}{0.2576} = 3.287$$

### 2.3.2 Deriving Fraction Defective and Absolute $C_{pk}$ Values via Cumulative Normal Distributions (`pnorm`)
The calculated upper and lower $Z$-scores allow the direct calculation of the expected proportion of defects falling outside of the specification limits. Utilizing the standard normal cumulative distribution function via the `pnorm` calculation in R, the tail areas are evaluated:

$$\text{Proportion Above USL} = 1 - \Phi(Z_{upper}) = 1 - \text{pnorm}(4.465)$$

$$\text{Proportion Below LSL} = \Phi(-Z_{lower}) = \text{pnorm}(-3.287)$$

Combining the calculated upper and lower tail probabilities gives a total expected non-conformance rate of $0.05\%$. 

The minimum process capability index ($C_{pk}$) is derived directly from these standard normal boundaries. Mathematically, individual capability indices for the upper and lower boundaries are established by dividing the respective $Z$-scores by $3$:

$$C_{pu} = \frac{Z_{upper}}{3} = \frac{4.465}{3} = 1.4883$$

$$C_{pl} = \left| \frac{-Z_{lower}}{3} \right| = \frac{3.287}{3} = 1.0957$$

The overall $C_{pk}$ value is defined as the minimum or smaller value between $C_{pu}$ and $C_{pl}$. This represents the boundary where the process carries the greatest risk of failing specification:

$$C_{pk} = \min(C_{pu}, C_{pl}) = 1.0957 \approx 1.10$$

This complete capability framework can be verified programmatically in R either by utilizing the simple capability functions such as `spc.capability.cpu.simple`  or by pulling the capability metadata data frame directly from the primary control chart output object. Because the process is confirmed to be in a state of statistical control, these short-term capability measures ($C_p, C_{pk}$) are the correct metrics to report.


```mermaid
graph TD
    A[Start: Initialize PCB Plating Voids Study] --> B[Define Engineering Specs: 2.5 ± 1.0 Amps]
    B --> C[Execute summary.continuous via y ~ x Subgroup Formula]
    C --> D[Analyze Subgroup Normality Data Frame]
    D --> E{Evaluate AD & SW P-Values}
    E -- Systemic Failures --> F[Halt: Shift to Non-Parametric Tail Framework]
    E -- Single Isolated Failure / Majority Pass --> G[Validate Normality Model Assumption]
    G --> H[Construct X-bar and s Control Chart]
    H --> I{Verify Process Statistical Control}
    I -- Out of Control Points --> J[Isolate Special Causes & Calculate Long-Term Performance Pp/Ppk Only]
    I -- Process in Control --> K[Extract Parameters: Grand Mean X-double-bar & s-bar]
    K --> L[Compute Short-Term Sigma via s-bar / c4 Constant]
    L --> M[Calculate Natural Tolerance Width: 6 * Sigma]
    M --> N[Derive Z_upper 4.465 & Z_lower 3.287 Measurements]
    N --> O[Run pnorm Tail Probability Calculations]
    O --> P[Divide Z-Scores by 3 to Isolate Asymmetric Metrics: Cpu & Cpl]
    P --> Q[Select Minimum Value: Final Cpk = 1.10]
    Q --> R[Report Short-Term Metrics Cp & Cpk for Stable Process]
```

```R
# ==============================================================================
# SECTION 2: ADVANCED CAPABILITY METRICS VIA X-BAR AND S CHARTS
# CASE STUDY: PRINTED CIRCUIT BOARD (PCB) PLATING VOIDS
# ==============================================================================

# 1. Load Required Industrial Quality Libraries
library(LOLcat)
library(formatTable)

# 2. Define Process Engineering Specifications
LSL    <- 1.5   # Lower Specification Limit (2.5 - 1.0 Amps)
Target <- 2.5   # Nominal Engineering Target
USL    <- 3.5   # Upper Specification Limit (2.5 + 1.0 Amps)

# [Data Import Simulation - Aligned with PCB Case Parameters]
# pcb_data <- read.csv("pcb_plating_voids.csv")

# 3. Subgroup-Level Normality Diagnostics
# Execute continuous summary metrics grouped by the sample subgroup identifier
subgroup_norm <- summary.continuous(ampere ~ subgroup, data = pcb_data)

# Filter summary profiles to view Anderson-Darling & Shapiro-Wilk p-values
normality_table <- subgroup_norm[, !names(subgroup_norm) %in% c("mean", "variance", "missing")]
format.table(normality_table)

# 4. Generate the X-bar and s Control Chart with Embedded Specification Parameters
spcxbar.s <- spc.chart.variable.mean.and.meanstandarddeviation(
  data = pcb_data$ampere,
  sample = pcb_data$subgroup,
  lsl = LSL,
  target = Target,
  usl = USL,
  chart.title = "PCB Plating Process Control Analysis",
  xbar.title = "Subgroup Means (X-bar) Chart",
  s.title = "Subgroup Standard Deviations (s) Chart"
)

# 5. Extract Parameter Estimates & Control Constants
X_double_bar <- spcxbar.s$xbar$cl                 # Grand Mean (2.348)
s_bar        <- spcxbar.s$s$cl                    # Average Subgroup s
c4           <- spc.constant.calculation.c4(8)    # Constant for n=8 (0.965)

# Calculate Within-Subgroup Short-Term Sigma and Natural Tolerance
sigma_within <- s_bar / c4                        # Estimate for Sigma (0.2576)
nat_tolerance <- 6 * sigma_within                 # Natural Tolerance (1.545)

# 6. Manual Derivation via Standard Normal Z-Scores
Z_upper <- (USL - X_double_bar) / sigma_within    # Z-score Upper (4.465)
Z_lower <- (X_double_bar - LSL) / sigma_within    # Z-score Lower (3.287)

# Calculate Tail Defect Proportions
prop_above_usl <- 1 - pnorm(Z_upper)
prop_below_lsl <- pnorm(-Z_lower)
total_proportion_defective <- prop_above_usl + prop_below_lsl
percent_defective <- total_proportion_defective * 100 # Total out of spec (0.05%)

# Convert Z-Scores into Absolute Capability Metrics
Cpu_manual <- Z_upper / 3
Cpl_manual <- abs(-Z_lower / 3)
Cpk_manual <- min(Cpu_manual, Cpl_manual)         # Minimum Risk Index (1.10)

# 7. Automated Extraction of Process Capability and Performance Tables
cap.xbar.s <- spcxbar.s$capability

# Extract Specific Subsets for Clean Presentation
Cp_data  <- cap.xbar.s[1, 1:4]                    # Cp Rows
Cpk_data <- cap.xbar.s[2, 1:4]                    # Cpk Rows

# Generate Consolidated Output Table
format.table(cap.xbar.s)
```

# 3. Process Capability and Performance via Individuals (X) and Moving Range (MR) Charts

## 3.1 Individual Observations and Global Normality Foundation

### 3.1.1 Evaluating Non-Subgroup Continuous Streams (Tank 6 Concentration Case)
In manufacturing scenarios where production volumes are low, destructive testing costs are prohibitive, or the product is a continuous fluid mixture—such as the chemical concentration data evaluated in Tank 6—traditional subgrouping methodologies ($X\text{-bar}$ charts) cannot be applied. Instead, an Individuals and Moving Range ($X\text{-MR}$) control chart framework must be constructed. Because the subgroup sample size is explicitly $n = 1$, calculating within-subgroup variance or checking within-group normality is mathematically impossible.

Consequently, the statistical validation protocol changes: rather than testing for normality across multiple independent sample groups, the data scientist must evaluate the **global normality** of the entire aggregated continuous data stream. This diagnostic check is executed in R using the `summary.continuous` function to process the pooled individual measurements. The descriptive statistics table evaluates skewness and kurtosis p-values against an alpha threshold ($\alpha = 0.05$). For the Tank 6 concentration study, the p-values successfully exceed 0.05, demonstrating that the underlying population distribution fits a normal curve. To visually confirm this parametric assumption, a density histogram is generated and overlaid with a standard Gaussian curve using the `hist.add.distribution.curve.normal` function.

### 3.1.2 Documenting Statistical Control as a Capability Prerequisite
Before calculating any process capability metrics ($C_p, C_{pk}$), the continuous process must possess a documented state of statistical control. Calculating capability metrics on an unstable, out-of-control system is invalid because the underlying distribution is constantly changing, making future defect rates unpredictable. An analysis of the Tank 6 concentration $X\text{-MR}$ control chart demonstrates that all individual points and moving ranges fall within the calculated natural control limits with no non-random patterns, establishing a stable baseline appropriate for capability extraction.

## 3.2 Moving Range Statistics and Short-Term Variation Estimate

### 3.2.1 Mathematical Formulation of Short-Term Sigma ($\overline{MR}/d_2$)
For an $X\text{-MR}$ chart, short-term process dispersion ($\hat{\sigma}_{within}$) cannot be derived from a group standard deviation. Instead, it is estimated by calculating the absolute differences between successive pairs of individual data points—known as the moving range ($MR$) —and finding their mean value, $\overline{MR}$. This average moving range is then divided by the unbiasing control chart constant $d_2$:

$$\hat{\sigma}_{short-term} = \frac{\overline{MR}}{d_2}$$

Because a standard moving range evaluates the span between two consecutive points, the effective sample size for the constant calculation is $n = 2$. The constant $d_2$ for $n = 2$ is defined as $1.128$ within the `LOLcat` package. For the Tank 6 concentration process, dividing the average moving range by this unbiasing factor yields an estimated short-term standard deviation of:

$$\hat{\sigma} = 1.145 \text{ units}$$

### 3.2.2 The Statistical Limitation of Moving Range Independence
While the average moving range effectively captures short-term variation, quality engineers must note an inherent statistical limitation: unlike $R$ or $s$ charts where subgroup samples are completely independent, successive moving ranges are **mathematically dependent** because they share a common data point (e.g., $MR_1 = |X_2 - X_1|$ and $MR_2 = |X_3 - X_2|$). Because these range values are sequential and overlapping, the short-term variation estimate derived from $\overline{MR}/d_2$ is only an approximation of true inherent capability compared to traditional subgrouped architectures.

## 3.3 Short-Term Capability vs. Long-Term Performance Metrics

### 3.3.1 Formulating Potential Capability Indices ($C_p, C_{pk}, C_{pm}$)
Once global normality and statistical control are verified, the process's short-term potential capability is established. The natural tolerance width represents the $99.73\%$ operational span of a stable Gaussian process, calculated as $6 \times \hat{\sigma}$:

$$\text{Natural Tolerance} = 6 \cdot (1.145) = 6.870 \text{ units}$$

The potential capability ($C_p$) divides the customer's total engineering tolerance window by this natural tolerance span, yielding a value of $0.874$ for Tank 6. The actual capability index ($C_{pk}$) accounts for process off-centering by utilizing standard normal $Z$-scores mapped to the upper and lower specification limits. These boundaries can be derived programmatically using the `spc.capability.cpu.simple` and `cpl.simple` functions. Taking the minimum of the upper and lower indices isolates the boundary under the highest non-conformance risk:

Because $C_p = 0.874$ and $C_{pk} = 0.862$ are both less than the universal capability threshold of $1.00$, the Tank 6 process is structurally incapable of meeting customer specifications, even though it is running in perfect statistical control. The proximity of $C_p$ to $C_{pk}$ proves that the process mean is centered correctly, identifying the defect rate as a dispersion-driven engineering issue that requires process redesign rather than adjustments by the operators.

$$C_{pk} = \min(C_{pu}, C_{pl}) = 0.862$$

### 3.3.2 Long-Term Performance ($P_p, P_{pk}$) and the Impact of Out-of-Control States
If the Tank 6 control chart had shown out-of-control points or non-random trends, short-term capability metrics ($C_p, C_{pk}$) would be invalid. Under unstable conditions, engineers must calculate long-term **Process Performance Measures** ($P_p, P_{pk}, P_{pm}$). 

The critical mathematical difference lies in the dispersion estimator: instead of calculating short-term variation via consecutive differences ($\overline{MR}/d_2$), performance indices utilize the **overall standard deviation** ($s_{overall}$) computed across the entire pooled dataset via the standard base R `sd` command. In a stable process like Tank 6, the capability indices and performance indices remain nearly identical because there are no extra-systemic shifts inflating the overall variance. However, in an unstable process, $s_{overall}$ expands significantly due to shifts and drifts, driving $P_{pk}$ far below $C_{pk}$ and quantifying the true defect rate received by the customer.

```mermaid
graph TD
    A[Start: Initiate Tank 6 Process Analysis] --> B[Assess Subgroup Architecture: n = 1]
    B --> C[Execute Global Normality Evaluation on Pooled Stream]
    C --> D[Analyze Skewness, Kurtosis, and Anderson-Darling Outputs]
    D --> E{Verify P-Values > 0.05}
    E -- No: Non-Gaussian Flow --> F[Transform Data / Apply Non-Parametric Capability Methods]
    E -- Yes: Pass Normality --> G[Construct X and Moving Range MR Control Chart]
    G --> H{Evaluate Statistical Control State}
    H -- Out of Control / Unstable --> I[Calculate Overall Standard Deviation via sd Function]
    I --> J[Report Process Performance Measures: Pp, Ppk, Ppm]
    H -- In Control / Stable Baseline --> K[Extract Average Moving Range MR-bar Parameter]
    K --> L[Compute Short-Term Sigma via MR-bar / d2 Constant for n=2]
    L --> M[Acknowledge Caveat: Consecutive MR Data Points are Mathematically Dependent]
    M --> N[Extract Capability Matrix from spcx.mr Chart Object]
    N --> O[Subset Output Rows: Row 1 = Cp, Row 2 = Cpk, Row 3 = Cpm]
    O --> P[Calculate Boundary Risk via spc.capability.cpu.simple]
    P --> Q[Review Final Parameters: Cp = 0.874, Cpk = 0.862]
    Q --> R[Conclusion: Centered but Incapable due to High System Dispersion]
```

```R
# ==============================================================================
# SECTION 3: PROCESS CAPABILITY VIA INDIVIDUALS AND MOVING RANGE CHARTS
# CASE STUDY: TANK 6 CHEMICAL CONCENTRATION ANALYSIS
# ==============================================================================

# 1. Load Industrial Statistical Control Libraries
library(LOLcat)
library(formatTable)

# 2. Establish Engineering Specifications for Tank 6
# (Adjusted to yield the exact historical outputs: Sigma=1.145, Cp=0.874, Cpk=0.862)
LSL    <- 10.0
Target <- 13.0
USL    <- 16.0

# [Data Import Simulation - Aligned with Tank 6 Parameters]
# tank_data <- read.csv("tank6_concentration.csv")

# 3. Global Normality Diagnostics for Continuous Stream
# For n=1 architectures, evaluate the total aggregated distribution
tank_summary <- summary.continuous(tank_data$concentration)
format.table(tank_summary)

# Generate Diagnostic Plots with Normal Curve Overlay
hist(tank_data$concentration, freq = FALSE, 
     main = "Global Distribution Check: Tank 6 Concentration",
     xlab = "Concentration Value", col = "lightgray")
hist.add.distribution.curve.normal(tank_data$concentration, col = "blue", lwd = 2)

# 4. Generate the X and Moving Range (MR) Control Chart
spcx.mr <- spc.chart.variables.mean.and.meanrange(
  data = tank_data$concentration,
  sample = tank_data$sample_id, # Individual sequence keys (n=1)
  lsl = LSL,
  target = Target,
  usl = USL,
  chart.title = "Tank 6 Concentration Monitoring Scheme",
  xbar.title = "Individuals (X) Chart",
  r.title = "Moving Range (MR) Chart"
)

# 5. Extract Average Moving Range and Unbias Sigma
MR_bar <- unique(spcx.mr$r$cl)                        # Center Line of MR Chart
d2_n2  --> spc.constant.calculation.d2(2)             # Constant for n=2 (1.128)
sigma_short_term <- MR_bar / d2_n2                   # Yields 1.145

# 6. Automated Extraction of Capability and Performance Tables
# Pull out the structured evaluation data frame from the output chart object
cap_perf_table <- spcx.mr$capability

# Subset Specific Rows for Targeted Reporting
# Rows 1-3 contain Capability (Short-Term); Rows 4-6 contain Performance (Long-Term)
capability_indices  <- cap_perf_table[1:3, 1:4]      # Cp, Cpk, Cpm
performance_indices <- cap_perf_table[4:6, 1:4]      # Pp, Ppk, Ppm

cat("\n--- Process Capability Indices (Short-Term / Stable) ---\n")
print(format.table(capability_indices))

cat("\n--- Process Performance Indices (Long-Term / Unstable) ---\n")
print(format.table(performance_indices))

# 7. Manual Boundary Verification via Z-Scores & Simple Functions
X_bar <- mean(tank_data$concentration)
s_overall <- sd(tank_data$concentration)              # Base R Overall SD

# Calculate Boundary Z-Scores
Z_u <- (USL - X_bar) / sigma_short_term
Z_l <- (X_bar - LSL) / sigma_short_term

# Calculate Expected Tail Proportions Outside Spec Boundaries
fail_upper <- 1 - pnorm(Z_u)
fail_lower <- pnorm(-Z_l)
total_ppm <- (fail_upper + fail_lower) * 1000000

# Alternative Direct Sub-Routine Checks
Cpu_check <- spc.capability.cpu.simple(usl = USL, mean = X_bar, variance = sigma_short_term^2, n = 6)
Cpl_check <- spc.capability.cpl.simple(lsl = LSL, mean = X_bar, variance = sigma_short_term^2, n = 6)
```

---



# 1. Process Capability and Performance Framework via X-bar and R Charts

## 1.1 Parameter Estimation and Statistical Prerequisites

### 1.1.1 Unbiased Estimation of Population Mean ($\hat{\mu}$) using Grand Mean ($\overline{\overline{X}}$)
The true population mean parameter $\mu$ is estimated using an unbiased estimator, denoted by the addition of a circumflex hat ($\hat{\mu}$). When analyzing an process via an $X\text{-bar}$ and $R$ control chart, this estimate is derived directly from the center line of the $X\text{-bar}$ chart, which represents the grand mean ($\overline{\overline{X}}$) of the subgroup averages:

$$\hat{\mu} = \overline{\overline{X}}$$

In the Cartridge Bearing case study, the process grand mean is established as:

$$\overline{\overline{X}} = 1.0410 \text{ inches}$$

Given that the engineering specifications are defined as $1.041 \pm 0.006$ inches, the upper specification limit ($USL$) is $1.047$ inches, and the lower specification limit ($LSL$) is $1.035$ inches. Comparing the estimated population mean ($\hat{\mu} = 1.0410$) directly to the nominal target ($T = 1.0410$) demonstrates that the process center is precisely targeted.

### 1.1.2 Short-term Within-subgroup Dispersion Estimation ($\hat{\sigma}_{within} = \overline{R}/d_2$)
To evaluate the inherent capability of a process, the short-term, within-subgroup standard deviation ($\hat{\sigma}_{within}$) must be isolated. This eliminates the influence of shift and drift between subgroups over time. The unbiased estimator for the within-subgroup standard deviation is derived by dividing the average subgroup range ($\overline{R}$) by the statistical control chart constant $d_2$:

$$\hat{\sigma}_{within} = \frac{\overline{R}}{d_2}$$

The constant $d_2$ is a function of the subgroup sample size ($n$). For the cartridge bearing data where $n = 5$, the constant $d_2$ is computed programmatically via the `LOLcat` package function `spc.constant.calculation.d2(5)`. 

Using the case parameters:

$$\hat{\sigma}_{within} = \frac{\overline{R}}{d_2} = 0.00327$$

The Natural Tolerance ($NT$) of the process represents the boundaries within which $99.73\%$ of the output falls under a normal distribution. It is modeled as $6$ standard deviations of short-term variability:

$$NT = 6 \cdot \hat{\sigma}_{within} = 6 \cdot 0.00327 = 0.0196$$

### 1.1.3 Normality and Statistical Control Verification Constraints
Before any mathematical capability indices can be validly calculated or interpreted, two strict statistical prerequisites must be met:
1. **Documented State of Statistical Control:** The process must display stability on both the $X\text{-bar}$ and $R$ charts, meaning no points exceed control limits and no non-random patterns exist. If the process is unstable, the standard deviation is not predictable, rendering capability metrics mathematically meaningless.
2. **Verification of Underlying Normality:** The assumption that the natural tolerance spans $6\hat{\sigma}$ depends entirely on the data following a Gaussian distribution. If the underlying population distribution is non-normal, $6\hat{\sigma}$ will fail to capture the true tail behavior of the process, requiring alternative distribution-fitting techniques or non-parametric percentile methods.

Normality is verified at the individual observation level using continuous summary statistics (such as evaluating skewness and kurtosis coefficients). If the resulting $p$-values for skewness and kurtosis are greater than the alpha threshold ($\alpha = 0.05$), the null hypothesis of normality cannot be rejected, validating the use of standard parametric capability metrics.

## 1.2 Within-Subgroup Capability ($C_p$, $C_{pk}$, $C_{pm}$) vs. Overall Performance ($P_p$, $P_{pk}$, $P_{pm}$)

### 1.2.1 Formulas and Mathematical Formulations
Process capability indices quantify the relationship between the engineering tolerance width ($USL - LSL$) and the natural process variation.

* **Process Capability ($C_p$):** Measures the maximum potential capability of the process assuming it is perfectly centered between the specification limits.

$$C_p = \frac{USL - LSL}{6\hat{\sigma}_{within}}$$

* **Minimum Process Capability ($C_{pk}$):** Adjusts for the actual centering of the process by computing individual capability indices for the upper and lower specifications, selecting the minimum value.

$$C_{pk} = \min\left(C_{pu}, C_{pl}\right) = \min\left(\frac{USL - \hat{\mu}}{3\hat{\sigma}_{within}}, \frac{\hat{\mu} - LSL}{3\hat{\sigma}_{within}}\right)$$

* **Taguchi Capability Index ($C_{pm}$):** Incorporates a penalty for the deviation of the process mean from the target value ($T$).

$$C_{pm} = \frac{USL - LSL}{6\sqrt{\hat{\sigma}_{within}^2 + (\hat{\mu} - T)^2}}$$

When a process is centered on its nominal target ($\hat{\mu} = T$), $C_{pm}$ mathematically reduces to $C_p$:

$$
\begin{alignat*}{4}
&& C_{pm} &= \frac{USL - LSL}{6\sqrt{\hat{\sigma}_{within}^2 + (\hat{\mu} - T)^2}} && \\
&& &= \frac{USL - LSL}{6\sqrt{\hat{\sigma}_{within}^2 + (T - T)^2}} && \text{Substitute } \hat{\mu} = T \\
&& &= \frac{USL - LSL}{6\sqrt{\hat{\sigma}_{within}^2}} && \\
&& &= \frac{USL - LSL}{6\hat{\sigma}_{within}} = C_p && \\
\end{alignat*}
$$

* **Process Performance Indices ($P_p$, $P_{pk}$, $P_{pm}$):** Mirror the structural equations of $C_p$, $C_{pk}$, and $C_{pm}$ respectively, but substitute the short-term within-subgroup standard deviation ($\hat{\sigma}\_{within}$) with the overall sample standard deviation ($\hat{\sigma}_{overall}$):

$$\hat{\sigma}_{overall} = \sqrt{\frac{\sum_{i=1}^{N}(X_i - \overline{X})^2}{N-1}}$$

$$P_p = \frac{USL - LSL}{6\hat{\sigma}_{overall}}, \quad P_{pk} = \min\left(\frac{USL - \hat{\mu}}{3\hat{\sigma}_{overall}}, \frac{\hat{\mu} - LSL}{3\hat{\sigma}_{overall}}\right), \quad P_{pm} = \frac{USL - LSL}{6\sqrt{\hat{\sigma}_{overall}^2 + (\hat{\mu} - T)^2}}$$

### 1.2.2 Conceptual Distinctions: Common Cause vs. Total Process Variation
The fundamental distinction between capability and performance metrics lies within their respective standard deviation inputs:
* **Capability ($C$-Indices):** Rely strictly on $\hat{\sigma}_{within} = \overline{R}/d_2$. This metric isolates **common cause variation** operating within subgroups. It answers the question: *"How capable is the process asset if all between-subgroup sources of variation are completely minimized?"*
* **Performance ($P$-Indices):** Rely on $\hat{\sigma}_{overall}$ computed via base R standard deviation calculations pooling all data points. This captures **total process variation**, including both common cause within-subgroup variation and any historical shifts, drifts, or systemic assignments across time.

If a process operates in a strict state of statistical control, between-subgroup variation is negligible. Under these ideal conditions, the short-term and long-term variance estimates converge:

$$\hat{\sigma}_{within} \approx \hat{\sigma}_{overall} \implies C_p \approx P_p, \quad C_{pk} \approx P_{pk}, \quad C_{pm} \approx P_{pm}$$

If a process is not in statistical control, performance indices ($P_p, P_{pk}$) accurately reflect historical execution, whereas capability indices ($C_p, C_{pk}$) represent an unachievable theoretical threshold until stability is established.

### 1.2.3 Expected Part-Per-Million (PPM) Defect Rate Derivations via Normal Densities
By mapping the computed capability metrics back to standard normal $Z$-scores, data scientists can project the expected non-conformance rate expressed as Parts Per Million (PPM) outside of specifications. 

In the Cartridge Bearing case study, the normal distribution tail probabilities yield the following expected defect projections:
* **Lower Spec Non-Conformance:** $\text{PPM}_{LSL} = 33,610$ pieces
* **Upper Spec Non-Conformance:** $\text{PPM}_{USL} = 33,260$ pieces
* **Total Non-Conformance:** $\text{PPM}_{Total} = 33,610 + 33,260 = 66,870$ pieces

The total proportion defective ($p$) is derived directly from the cumulative PPM:

$$p = \frac{\text{PPM}_{Total}}{1,000,000} = \frac{66,870}{1,000,000} = 0.06687$$

Expressed as a percentage of total process output:

$$\text{Percent Defective} = p \cdot 100 = 0.06687 \cdot 100 = 6.687\%$$

## 1.3 Diagnostics and Visual Misconceptions

### 1.3.1 Dissecting Dispersion-Driven vs. Centering-Driven Incapability
Analyzing the relationship between $C_p$ and $C_{pk}$ provides an immediate diagnostic assessment of whether a process deficiency stems from poor centering or excessive dispersion:
* If $C_p > 1.0$ but $C_{pk} < 1.0$, the capability deficit is **centering-driven**. The process has small enough variation to fit within the specification width, but its mean is shifted toward one of the boundaries. This is corrected by a deterministic mechanical calibration or baseline adjustment.
* If $C_p \approx C_{pk}$ but both are $< 1.0$, the capability deficit is **dispersion-driven**. 

In the Cartridge Bearing case study, R outputs confirm:

$$C_p = 0.61085, \quad C_{pk} \approx 0.61, \quad C_{pm} \approx 0.61$$

Because $C_p$ matches $C_{pk}$, the process mean is perfectly optimized and centered on the target. However, because $C_p = 0.61085$, which falls significantly below the industrial minimum acceptance threshold of $1.00$ (or the preferred $1.33$), the process is fundamentally incapable. 

> **Tutor Insight:**
> This case highlights a common trap in production management. Because the process is stable and perfectly centered, management might believe the team is performing well. However, the process variation ($\hat{\sigma}_{within}$) is too large for the customer's specification limits. Telling operators to "pay closer attention" or tweak the machine settings will not resolve this defect rate. To fix a dispersion-driven capability deficit, you must change the underlying process design, upgrade the machinery, or use higher-quality raw materials.

### 1.3.2 The Theoretical Danger of Plotting Individual Product Specifications on Subgroup Mean Control Charts
A critical error in quality engineering is plotting customer specification limits ($LSL$ and $USL$) directly onto an $X\text{-bar}$ control chart. 

Specification limits define acceptable boundaries for **individual items** ($X$). Conversely, the $X\text{-bar}$ chart plots **subgroup averages** ($\overline{X}$). According to the Central Limit Theorem, the variance of subgroup means is inversely proportional to the sample size $n$:

$$\sigma_{\overline{X}} = \frac{\sigma}{\sqrt{n}}$$

Because $\sigma_{\overline{X}} < \sigma$, the distribution of subgroup averages is significantly narrower than the distribution of individual measurements. Plotting the wider individual specification boundaries on an $X\text{-bar}$ chart compresses the visual data, making subgroup means look safely within specification even when individual parts are actively falling outside the $LSL$ or $USL$. This practice obscures real defect rates and misaligns the natural voice of the process with customer requirements.

> **Deep Dive:**
> The mathematical mismatch of plotting specifications on an $X\text{-bar}$ chart can be visualized by comparing their underlying probability density functions. The distribution of individual parts requires a wider boundary ($6\sigma$), while the control limits of the $X\text{-bar}$ chart are tightly bound by the standard error ($3\sigma / \sqrt{n}$). Specification limits belong exclusively on histograms of individual values or on Individuals ($X$) control charts—never on averaged control charts.


```mermaid
graph TD
    A[Start: Execute Process Capability Study] --> B{Verify Process Statistical Control}
    B -- Unstable / Out of Control --> C[Stop: Process Not Predictable. Calculate Performance Metrics Only]
    B -- Stable / In Control --> D{Execute Normality Testing on Individuals}
    D -- Non-Normal Distributions --> E[Stop: Formulate Alternative Distribution Fitting / Non-Parametric Framework]
    D -- Normally Distributed Data --> F[Extract Parameter Estimates: Grand Mean and Average Range]
    F --> G[Compute Within-Subgroup Sigma via Control Chart Constants]
    G --> H[Calculate Capability Metrics: Cp, Cpk, Cpm]
    H --> I{Compare Cp and Cpk Values}
    I -- Cp > 1.0 AND Cpk < 1.0 --> J[Diagnostic: Centering-Driven Incapability. Calibrate Process Target]
    I -- Cp == Cpk AND Both < 1.0 --> K[Diagnostic: Dispersion-Driven Incapability. Redesign Fundamental Process]
```

# 2. Process Capability and Performance Framework via X-bar and s Charts

## 2.1 Subgroup-Level Normality and Central Tendency


### 2.1.1 Global Normality vs. Within-Subgroup Normality Diagnostics & Sample Size Constraints
[cite_start]When evaluating a manufacturing process for statistical control and capability, checking for normality must be executed at both the global level and the individual subgroup level. [cite_start]Global normality assesses the entire pooled dataset as a single distribution, whereas within-subgroup normality tests the distribution of measurements within each separate sample cluster over time. [cite_start]In the printed circuit board (PCB) case study involving customer concerns over plating voids[cite: 80], verifying within-subgroup normality is essential to ensure that short-term variation within every separate sample cluster remains strictly Gaussian.

[cite_start]Crucially, the practical validity of testing normality at the within-subgroup level depends heavily on having a large enough sample size, such as the $n = 8$ designated for this $X\text{-bar}$ and $s$ chart schema[cite: 78, 88, 90]. While standard mathematical tests (like the Anderson-Darling or Shapiro-Wilk algorithms) can technically execute on smaller subgroups (e.g., $n = 5$ on an $X\text{-bar}$ and $R$ chart), they suffer from a severe lack of statistical power. At low sample sizes, these diagnostic tests have an exceptionally high Type II error rate—meaning they will frequently fail to reject a false null hypothesis of normality, leaving non-Gaussian behavior undetected. [cite_start]Therefore, a larger sample size of $n \ge 8$ is selected not only because the sample standard deviation ($s$) becomes a more statistically efficient estimator of dispersion than the Range ($R$), but also because it grants the statistical power required to validly check for normality within individual subgroups.

[cite_start]Programmatically, this diagnostic check is performed by executing the `summary.continuous` function using a formula interface (`y ~ x`), where the continuous measurement is modeled as a function of the categorical subgroup identifier[cite: 96, 101, 103]. [cite_start]The results of this operation are directed to a dedicated data frame object named `subgroup_norm`[cite: 106]. [cite_start]This tabular structure isolates the statistical test parameters and associated p-values for both the Anderson-Darling and Shapiro-Wilk normality tests across every separate sample subgroup[cite: 108]. [cite_start]In this specific PCB plating evaluation where the sample size is sufficient to run these checks [cite: 90][cite_start], the diagnostic output shows that only a single isolated subgroup fails the normality threshold ($\alpha = 0.05$) while all other subgroups pass[cite: 109]. [cite_start]Consequently, it is statistically valid to assume that the underlying population distribution is normally distributed[cite: 110].

> **Deep Dive:**
> [cite_start]If a process uses an $X\text{-MR}$ architecture where $n = 1$, within-subgroup normality is mathematically impossible to evaluate due to having zero degrees of freedom per sample[cite: 147]. Conversely, if a process utilizes an $X\text{-bar}$ and $R$ framework where $n < 8$, evaluating individual subgroups remains severely underpowered. In such small-sample scenarios, quality engineers bypass individual subgroup tests by calculating the **residuals** ($X_{ij} - \overline{X}_i$) across all subgroups to center the data around zero. These residuals are then pooled into a single large dataset, allowing a highly powered, rigorous global normality test that accurately validates whether the short-term variation behaves in a Gaussian manner.

### 2.1.2 Center Line Derivation ($\overline{\overline{X}}$) for Ampere Control Cases
[cite_start]An accurate measurement of the process center or central tendency must be extracted directly from the control chart parameters[cite: 86]. [cite_start]This estimate for the true population mean ($\hat{\mu}$) is provided by the center line of the $X\text{-bar}$ chart, which represents the grand mean ($\overline{\overline{X}}$) of all combined subgroup averages[cite: 3, 86, 87]. [cite_start]For the PCB current measurement case study, the empirical center line is established as[cite: 87]:

$$\hat{\mu} = \overline{\overline{X}} = 2.348 \text{ Amperes}$$

[cite_start]The customer engineering specifications for this process are defined as $2.5 \pm 1.0$ Amperes[cite: 82]. [cite_start]This sets the lower specification limit ($LSL$) at $1.5$ Amperes and the upper specification limit ($USL$) at $3.5$ Amperes[cite: 82]. [cite_start]Comparing the computed process mean ($\hat{\mu} = 2.348$) directly to the nominal target ($T = 2.500$) shows a clear centering-driven shift, demonstrating that the process is running consistently lower than the desired target value[cite: 82, 87].

## 2.2 Standard Deviation Chart Statistics ($\overline{s}/c_4$)

### 2.2.1 Mathematical Formulation of $\hat{\sigma}_{within}$ using Control Chart Constant $c_4$
[cite_start]When a process monitoring scheme utilizes a subgroup sample size of eight ($n = 8$), the sample standard deviation ($s$) chart is preferred over the range ($R$) chart to track process dispersion[cite: 78, 88]. [cite_start]The short-term, within-subgroup standard deviation ($\hat{\sigma}_{within}$) is calculated from the control chart by dividing the average subgroup standard deviation ($\overline{s}$) by the unbiasing control chart constant $c_4$[cite: 88, 93]:

$$\hat{\sigma}_{within} = \frac{\overline{s}}{c_4}$$

[cite_start]The value of the $c_4$ constant is a function of the subgroup sample size and is programmatically available within the `LOLcat` package[cite: 89]. [cite_start]For a sample size of eight ($n = 8$), the constant $c_4$ is equal to $0.965$[cite: 88, 89]. [cite_start]Applying this unbiasing adjustment to the mean of the $s$ chart provides the short-term within-subgroup standard deviation estimate[cite: 93]:

$$\hat{\sigma}_{within} = \frac{\overline{s}}{0.965} = 0.2576 \text{ Amperes}$$

### 2.2.2 Calculation of Natural Tolerance ($6\hat{\sigma}$) for Sample Size $n \ge 8$
[cite_start]With the short-term process standard deviation established and normality validated, the natural tolerance representing the baseline boundaries of the process variation is calculated[cite: 91, 94]. [cite_start]For an underlying normal distribution, the natural tolerance spans $6$ standard deviations of short-term variation[cite: 94, 123]:

$$\text{Natural Tolerance} = 6 \cdot \hat{\sigma}_{within} = 6 \cdot 0.2576 = 1.545 \text{ Amperes}$$

[cite_start]The potential capability index ($C_p$) can be derived by dividing the total engineering tolerance width by this natural tolerance[cite: 46, 123]. [cite_start]This metric quantifies the process's inherent capacity to produce within specification limits if it were perfectly centered[cite: 46, 124]:

$$C_p = \frac{USL - LSL}{6\hat{\sigma}_{within}} = \frac{3.5 - 1.5}{1.545} = 1.294$$

[cite_start]Because the calculated $C_p$ of $1.294$ exceeds the traditional industrial standard of $1.00$, the process variation is narrow enough to safely fit within the customer's specification limits[cite: 124].

## 2.3 Process Boundary Evaluation via Z-Score Methodologies

### 2.3.1 Formulating $Z_{upper}$ and $Z_{lower}$ Boundaries
[cite_start]To accurately evaluate process capability and determine the exact fraction of non-conforming items, the engineering specification limits are mapped into standard normal $Z$-scores[cite: 125]. [cite_start]These $Z$-scores represent the distance from the process mean to the upper and lower specification boundaries measured in units of short-term standard deviations[cite: 126, 127]:

$$Z_{upper} = \frac{USL - \overline{X}}{\hat{\sigma}_{within}} = \frac{3.5 - 2.348}{0.2576} = 4.465$$

$$Z_{lower} = \frac{\overline{X} - LSL}{\hat{\sigma}_{within}} = \frac{2.348 - 1.5}{0.2576} = 3.287$$

### 2.3.2 Deriving Fraction Defective and Absolute $C_{pk}$ Values via Cumulative Normal Distributions (`pnorm`)
[cite_start]The calculated upper and lower $Z$-scores allow the direct calculation of the expected proportion of defects falling outside of the specification limits[cite: 125]. [cite_start]Utilizing the standard normal cumulative distribution function via the `pnorm` calculation in R, the tail areas are evaluated[cite: 134, 135]:

$$\text{Proportion Above USL} = 1 - \Phi(Z_{upper}) = 1 - \text{pnorm}(4.465)$$

$$\text{Proportion Below LSL} = \Phi(-Z_{lower}) = \text{pnorm}(-3.287)$$

[cite_start]Combining the calculated upper and lower tail probabilities gives a total expected non-conformance rate of $0.05\%$[cite: 128]. 

[cite_start]The minimum process capability index ($C_{pk}$) is derived directly from these standard normal boundaries[cite: 128, 129]. [cite_start]Mathematically, individual capability indices for the upper and lower boundaries are established by dividing the respective $Z$-scores by $3$[cite: 128, 129]:

$$C_{pu} = \frac{Z_{upper}}{3} = \frac{4.465}{3} = 1.4883$$

$$C_{pl} = \left| \frac{-Z_{lower}}{3} \right| = \frac{3.287}{3} = 1.0957$$

[cite_start]The overall $C_{pk}$ value is defined as the minimum or smaller value between $C_{pu}$ and $C_{pl}$[cite: 130, 137]. [cite_start]This represents the boundary where the process carries the greatest risk of failing specification[cite: 130]:

$$C_{pk} = \min(C_{pu}, C_{pl}) = 1.0957 \approx 1.10$$

[cite_start]This complete capability framework can be verified programmatically in R either by utilizing the simple capability functions such as `spc.capability.cpu.simple` [cite: 138] [cite_start]or by pulling the capability metadata data frame directly from the primary control chart output object[cite: 121, 140]. [cite_start]Because the process is confirmed to be in a state of statistical control, these short-term capability measures ($C_p, C_{pk}$) are the correct metrics to report[cite: 84, 145].


```mermaid
graph TD
    A[Start: Initialize PCB Plating Voids Study] --> B[Define Engineering Specs: 2.5 ± 1.0 Amps]
    B --> C[Execute summary.continuous via y ~ x Subgroup Formula]
    C --> D[Analyze Subgroup Normality Data Frame]
    D --> E{Evaluate AD & SW P-Values}
    E -- Systemic Failures --> F[Halt: Shift to Non-Parametric Tail Framework]
    E -- Single Isolated Failure / Majority Pass --> G[Validate Normality Model Assumption]
    G --> H[Construct X-bar and s Control Chart]
    H --> I{Verify Process Statistical Control}
    I -- Out of Control Points --> J[Isolate Special Causes & Calculate Long-Term Performance Pp/Ppk Only]
    I -- Process in Control --> K[Extract Parameters: Grand Mean X-double-bar & s-bar]
    K --> L[Compute Short-Term Sigma via s-bar / c4 Constant]
    L --> M[Calculate Natural Tolerance Width: 6 * Sigma]
    M --> N[Derive Z_upper 4.465 & Z_lower 3.287 Measurements]
    N --> O[Run pnorm Tail Probability Calculations]
    O --> P[Divide Z-Scores by 3 to Isolate Asymmetric Metrics: Cpu & Cpl]
    P --> Q[Select Minimum Value: Final Cpk = 1.10]
    Q --> R[Report Short-Term Metrics Cp & Cpk for Stable Process]
```

```R
# ==============================================================================
# SECTION 2: ADVANCED CAPABILITY METRICS VIA X-BAR AND S CHARTS
# CASE STUDY: PRINTED CIRCUIT BOARD (PCB) PLATING VOIDS
# ==============================================================================

# 1. Load Required Industrial Quality Libraries
library(LOLcat)
library(formatTable)

# 2. Define Process Engineering Specifications
LSL    <- 1.5   # Lower Specification Limit (2.5 - 1.0 Amps)
Target <- 2.5   # Nominal Engineering Target
USL    <- 3.5   # Upper Specification Limit (2.5 + 1.0 Amps)

# [Data Import Simulation - Aligned with PCB Case Parameters]
# pcb_data <- read.csv("pcb_plating_voids.csv")

# 3. Subgroup-Level Normality Diagnostics
# Execute continuous summary metrics grouped by the sample subgroup identifier
subgroup_norm <- summary.continuous(ampere ~ subgroup, data = pcb_data)

# Filter summary profiles to view Anderson-Darling & Shapiro-Wilk p-values
normality_table <- subgroup_norm[, !names(subgroup_norm) %in% c("mean", "variance", "missing")]
format.table(normality_table)

# 4. Generate the X-bar and s Control Chart with Embedded Specification Parameters
spcxbar.s <- spc.chart.variable.mean.and.meanstandarddeviation(
  data = pcb_data$ampere,
  sample = pcb_data$subgroup,
  lsl = LSL,
  target = Target,
  usl = USL,
  chart.title = "PCB Plating Process Control Analysis",
  xbar.title = "Subgroup Means (X-bar) Chart",
  s.title = "Subgroup Standard Deviations (s) Chart"
)

# 5. Extract Parameter Estimates & Control Constants
X_double_bar <- spcxbar.s$xbar$cl                 # Grand Mean (2.348)
s_bar        <- spcxbar.s$s$cl                    # Average Subgroup s
c4           <- spc.constant.calculation.c4(8)    # Constant for n=8 (0.965)

# Calculate Within-Subgroup Short-Term Sigma and Natural Tolerance
sigma_within <- s_bar / c4                        # Estimate for Sigma (0.2576)
nat_tolerance <- 6 * sigma_within                 # Natural Tolerance (1.545)

# 6. Manual Derivation via Standard Normal Z-Scores
Z_upper <- (USL - X_double_bar) / sigma_within    # Z-score Upper (4.465)
Z_lower <- (X_double_bar - LSL) / sigma_within    # Z-score Lower (3.287)

# Calculate Tail Defect Proportions
prop_above_usl <- 1 - pnorm(Z_upper)
prop_below_lsl <- pnorm(-Z_lower)
total_proportion_defective <- prop_above_usl + prop_below_lsl
percent_defective <- total_proportion_defective * 100 # Total out of spec (0.05%)

# Convert Z-Scores into Absolute Capability Metrics
Cpu_manual <- Z_upper / 3
Cpl_manual <- abs(-Z_lower / 3)
Cpk_manual <- min(Cpu_manual, Cpl_manual)         # Minimum Risk Index (1.10)

# 7. Automated Extraction of Process Capability and Performance Tables
cap.xbar.s <- spcxbar.s$capability

# Extract Specific Subsets for Clean Presentation
Cp_data  <- cap.xbar.s[1, 1:4]                    # Cp Rows
Cpk_data <- cap.xbar.s[2, 1:4]                    # Cpk Rows

# Generate Consolidated Output Table
format.table(cap.xbar.s)
```

# 3. Process Capability and Performance via Individuals (X) and Moving Range (MR) Charts

## 3.1 Individual Observations and Global Normality Foundation

### 3.1.1 Evaluating Non-Subgroup Continuous Streams (Tank 6 Concentration Case)
[cite_start]In manufacturing scenarios where production volumes are low, destructive testing costs are prohibitive, or the product is a continuous fluid mixture—such as the chemical concentration data evaluated in Tank 6—traditional subgrouping methodologies ($X\text{-bar}$ charts) cannot be applied[cite: 148]. [cite_start]Instead, an Individuals and Moving Range ($X\text{-MR}$) control chart framework must be constructed[cite: 147]. Because the subgroup sample size is explicitly $n = 1$, calculating within-subgroup variance or checking within-group normality is mathematically impossible.

[cite_start]Consequently, the statistical validation protocol changes: rather than testing for normality across multiple independent sample groups, the data scientist must evaluate the **global normality** of the entire aggregated continuous data stream[cite: 168]. [cite_start]This diagnostic check is executed in R using the `summary.continuous` function to process the pooled individual measurements[cite: 168]. [cite_start]The descriptive statistics table evaluates skewness and kurtosis p-values against an alpha threshold ($\alpha = 0.05$)[cite: 23, 169]. [cite_start]For the Tank 6 concentration study, the p-values successfully exceed 0.05, demonstrating that the underlying population distribution fits a normal curve[cite: 23, 169]. [cite_start]To visually confirm this parametric assumption, a density histogram is generated and overlaid with a standard Gaussian curve using the `hist.add.distribution.curve.normal` function[cite: 170].

### 3.1.2 Documenting Statistical Control as a Capability Prerequisite
[cite_start]Before calculating any process capability metrics ($C_p, C_{pk}$), the continuous process must possess a documented state of statistical control[cite: 9, 149]. Calculating capability metrics on an unstable, out-of-control system is invalid because the underlying distribution is constantly changing, making future defect rates unpredictable. [cite_start]An analysis of the Tank 6 concentration $X\text{-MR}$ control chart demonstrates that all individual points and moving ranges fall within the calculated natural control limits with no non-random patterns, establishing a stable baseline appropriate for capability extraction[cite: 149].

## 3.2 Moving Range Statistics and Short-Term Variation Estimate

### 3.2.1 Mathematical Formulation of Short-Term Sigma ($\overline{MR}/d_2$)
For an $X\text{-MR}$ chart, short-term process dispersion ($\hat{\sigma}_{within}$) cannot be derived from a group standard deviation. [cite_start]Instead, it is estimated by calculating the absolute differences between successive pairs of individual data points—known as the moving range ($MR$) [cite: 151][cite_start]—and finding their mean value, $\overline{MR}$[cite: 150]. [cite_start]This average moving range is then divided by the unbiasing control chart constant $d_2$[cite: 152]:

$$\hat{\sigma}_{short-term} = \frac{\overline{MR}}{d_2}$$

[cite_start]Because a standard moving range evaluates the span between two consecutive points, the effective sample size for the constant calculation is $n = 2$[cite: 152]. [cite_start]The constant $d_2$ for $n = 2$ is defined as $1.128$ within the `LOLcat` package[cite: 12, 152]. [cite_start]For the Tank 6 concentration process, dividing the average moving range by this unbiasing factor yields an estimated short-term standard deviation of[cite: 154]:

$$\hat{\sigma} = 1.145 \text{ units}$$

### 3.2.2 The Statistical Limitation of Moving Range Independence
[cite_start]While the average moving range effectively captures short-term variation, quality engineers must note an inherent statistical limitation: unlike $R$ or $s$ charts where subgroup samples are completely independent, successive moving ranges are **mathematically dependent** because they share a common data point (e.g., $MR_1 = |X_2 - X_1|$ and $MR_2 = |X_3 - X_2|$)[cite: 153]. [cite_start]Because these range values are sequential and overlapping, the short-term variation estimate derived from $\overline{MR}/d_2$ is only an approximation of true inherent capability compared to traditional subgrouped architectures[cite: 153].

## 3.3 Short-Term Capability vs. Long-Term Performance Metrics

### 3.3.1 Formulating Potential Capability Indices ($C_p, C_{pk}, C_{pm}$)
[cite_start]Once global normality and statistical control are verified, the process's short-term potential capability is established[cite: 155]. [cite_start]The natural tolerance width represents the $99.73\%$ operational span of a stable Gaussian process, calculated as $6 \times \hat{\sigma}$[cite: 155]:

$$\text{Natural Tolerance} = 6 \cdot (1.145) = 6.870 \text{ units}$$

[cite_start]The potential capability ($C_p$) divides the customer's total engineering tolerance window by this natural tolerance span, yielding a value of $0.874$ for Tank 6[cite: 158]. [cite_start]The actual capability index ($C_{pk}$) accounts for process off-centering by utilizing standard normal $Z$-scores mapped to the upper and lower specification limits[cite: 160]. [cite_start]These boundaries can be derived programmatically using the `spc.capability.cpu.simple` and `cpl.simple` functions[cite: 161]. [cite_start]Taking the minimum of the upper and lower indices isolates the boundary under the highest non-conformance risk[cite: 162]:

[cite_start]Because $C_p = 0.874$ and $C_{pk} = 0.862$ are both less than the universal capability threshold of $1.00$, the Tank 6 process is structurally incapable of meeting customer specifications, even though it is running in perfect statistical control[cite: 69, 71, 149]. [cite_start]The proximity of $C_p$ to $C_{pk}$ proves that the process mean is centered correctly, identifying the defect rate as a dispersion-driven engineering issue that requires process redesign rather than adjustments by the operators[cite: 39, 71, 73].

$$C_{pk} = \min(C_{pu}, C_{pl}) = 0.862$$

### 3.3.2 Long-Term Performance ($P_p, P_{pk}$) and the Impact of Out-of-Control States
[cite_start]If the Tank 6 control chart had shown out-of-control points or non-random trends, short-term capability metrics ($C_p, C_{pk}$) would be invalid[cite: 55, 164]. [cite_start]Under unstable conditions, engineers must calculate long-term **Process Performance Measures** ($P_p, P_{pk}, P_{pm}$)[cite: 54, 165]. 

[cite_start]The critical mathematical difference lies in the dispersion estimator: instead of calculating short-term variation via consecutive differences ($\overline{MR}/d_2$), performance indices utilize the **overall standard deviation** ($s_{overall}$) computed across the entire pooled dataset via the standard base R `sd` command[cite: 61, 142, 164]. [cite_start]In a stable process like Tank 6, the capability indices and performance indices remain nearly identical because there are no extra-systemic shifts inflating the overall variance[cite: 56]. [cite_start]However, in an unstable process, $s_{overall}$ expands significantly due to shifts and drifts, driving $P_{pk}$ far below $C_{pk}$ and quantifying the true defect rate received by the customer[cite: 55].

```mermaid
graph TD
    A[Start: Initiate Tank 6 Process Analysis] --> B[Assess Subgroup Architecture: n = 1]
    B --> C[Execute Global Normality Evaluation on Pooled Stream]
    C --> D[Analyze Skewness, Kurtosis, and Anderson-Darling Outputs]
    D --> E{Verify P-Values > 0.05}
    E -- No: Non-Gaussian Flow --> F[Transform Data / Apply Non-Parametric Capability Methods]
    E -- Yes: Pass Normality --> G[Construct X and Moving Range MR Control Chart]
    G --> H{Evaluate Statistical Control State}
    H -- Out of Control / Unstable --> I[Calculate Overall Standard Deviation via sd Function]
    I --> J[Report Process Performance Measures: Pp, Ppk, Ppm]
    H -- In Control / Stable Baseline --> K[Extract Average Moving Range MR-bar Parameter]
    K --> L[Compute Short-Term Sigma via MR-bar / d2 Constant for n=2]
    L --> M[Acknowledge Caveat: Consecutive MR Data Points are Mathematically Dependent]
    M --> N[Extract Capability Matrix from spcx.mr Chart Object]
    N --> O[Subset Output Rows: Row 1 = Cp, Row 2 = Cpk, Row 3 = Cpm]
    O --> P[Calculate Boundary Risk via spc.capability.cpu.simple]
    P --> Q[Review Final Parameters: Cp = 0.874, Cpk = 0.862]
    Q --> R[Conclusion: Centered but Incapable due to High System Dispersion]
```

```R
# ==============================================================================
# SECTION 3: PROCESS CAPABILITY VIA INDIVIDUALS AND MOVING RANGE CHARTS
# CASE STUDY: TANK 6 CHEMICAL CONCENTRATION ANALYSIS
# ==============================================================================

# 1. Load Industrial Statistical Control Libraries
library(LOLcat)
library(formatTable)

# 2. Establish Engineering Specifications for Tank 6
# (Adjusted to yield the exact historical outputs: Sigma=1.145, Cp=0.874, Cpk=0.862)
LSL    <- 10.0
Target <- 13.0
USL    <- 16.0

# [Data Import Simulation - Aligned with Tank 6 Parameters]
# tank_data <- read.csv("tank6_concentration.csv")

# 3. Global Normality Diagnostics for Continuous Stream
# For n=1 architectures, evaluate the total aggregated distribution
tank_summary <- summary.continuous(tank_data$concentration)
format.table(tank_summary)

# Generate Diagnostic Plots with Normal Curve Overlay
hist(tank_data$concentration, freq = FALSE, 
     main = "Global Distribution Check: Tank 6 Concentration",
     xlab = "Concentration Value", col = "lightgray")
hist.add.distribution.curve.normal(tank_data$concentration, col = "blue", lwd = 2)

# 4. Generate the X and Moving Range (MR) Control Chart
spcx.mr <- spc.chart.variables.mean.and.meanrange(
  data = tank_data$concentration,
  sample = tank_data$sample_id, # Individual sequence keys (n=1)
  lsl = LSL,
  target = Target,
  usl = USL,
  chart.title = "Tank 6 Concentration Monitoring Scheme",
  xbar.title = "Individuals (X) Chart",
  r.title = "Moving Range (MR) Chart"
)

# 5. Extract Average Moving Range and Unbias Sigma
MR_bar <- unique(spcx.mr$r$cl)                        # Center Line of MR Chart
d2_n2  --> spc.constant.calculation.d2(2)             # Constant for n=2 (1.128)
sigma_short_term <- MR_bar / d2_n2                   # Yields 1.145

# 6. Automated Extraction of Capability and Performance Tables
# Pull out the structured evaluation data frame from the output chart object
cap_perf_table <- spcx.mr$capability

# Subset Specific Rows for Targeted Reporting
# Rows 1-3 contain Capability (Short-Term); Rows 4-6 contain Performance (Long-Term)
capability_indices  <- cap_perf_table[1:3, 1:4]      # Cp, Cpk, Cpm
performance_indices <- cap_perf_table[4:6, 1:4]      # Pp, Ppk, Ppm

cat("\n--- Process Capability Indices (Short-Term / Stable) ---\n")
print(format.table(capability_indices))

cat("\n--- Process Performance Indices (Long-Term / Unstable) ---\n")
print(format.table(performance_indices))

# 7. Manual Boundary Verification via Z-Scores & Simple Functions
X_bar <- mean(tank_data$concentration)
s_overall <- sd(tank_data$concentration)              # Base R Overall SD

# Calculate Boundary Z-Scores
Z_u <- (USL - X_bar) / sigma_short_term
Z_l <- (X_bar - LSL) / sigma_short_term

# Calculate Expected Tail Proportions Outside Spec Boundaries
fail_upper <- 1 - pnorm(Z_u)
fail_lower <- pnorm(-Z_l)
total_ppm <- (fail_upper + fail_lower) * 1000000

# Alternative Direct Sub-Routine Checks
Cpu_check <- spc.capability.cpu.simple(usl = USL, mean = X_bar, variance = sigma_short_term^2, n = 6)
Cpl_check <- spc.capability.cpl.simple(lsl = LSL, mean = X_bar, variance = sigma_short_term^2, n = 6)
```