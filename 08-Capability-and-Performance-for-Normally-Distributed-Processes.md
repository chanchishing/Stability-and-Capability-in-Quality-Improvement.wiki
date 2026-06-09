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