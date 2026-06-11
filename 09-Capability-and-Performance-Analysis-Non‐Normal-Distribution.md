# 1. Foundations of Non-Normal Capability Analysis

## 1.1 The Breakdown of the Central Limit Theorem

### 1.1.1 Why Control Charts Tolerate Non-Normality
When monitoring a process using traditional Shewhart control charts (such as $\bar{X}$ and $R$ or $\bar{X}$ and $s$ charts), the mathematical validity of the control limits relies on the sampling distribution of the subgroup averages rather than the individual measurements. The Central Limit Theorem (CLT) guarantees that as long as the subgroup size is sufficiently large, the distribution of the subgroup means approaches a normal distribution, even if the underlying process data is highly skewed or non-normal. Even when dealing with individuals and moving range ($X$/MR) charts, control charts primarily evaluate process stability over time rather than exact population fractions, giving them a level of empirical robustness. The CLT effectively buffers control charts from the immediate consequences of non-normality.

### 1.1.2 Why Process Capability Metrics Fail Under Non-Normal Individual Observations
Unlike control charts, process capability analysis evaluated through metrics like **C_p** and **C_pk** focuses entirely on the conformance of individual product units against explicit specification limits. Because capability analysis evaluates individual data points rather than subgroup means, the stabilizing effect of the Central Limit Theorem is completely absent. 

Standard capability calculations assume that the underlying data follows a Gaussian distribution where a total spread of **6-sigma** ($\pm 3\sigma$) captures exactly **99.73%** of the process output. When individual observations stem from a non-normal distribution, the true tail percentiles diverge drastically from these standard normal thresholds. Consequently, utilizing standard normal capability formulas on non-normal data yields highly inaccurate reflections of the process's true operating state.

> **Tutor Insight:** > A common pitfall in professional certification exams and industrial setups is assuming that if a process is "In Control" on a control chart, standard capability formulas apply. Remember: Control charts assess **stability** (using the CLT via averages or empirical limits), whereas capability assesses **conformance to specifications** (using individual measurements). When individuals are non-normal, you must bypass standard normal capability calculations to avoid severe operational errors.

## 1.2 Risk Inflation and Decision Errors

### 1.2.1 Underestimation vs. Overestimation of Defect Rates (PPM)
Process capability indices serve as primary metrics for risk assessment and operational decision-making. Applying normal-distribution formulas to a non-normal process distorts these indices, causing an organization to either underestimate or overestimate its true risk profile. 

For instance, if a process exhibits a positive skew (where data is bunched on the lower end with a long tail extending toward the higher values), the actual probability of exceeding the Upper Specification Limit (USL) is significantly higher than what a normal distribution curve predicts. Erroneously relying on the normal assumption will underestimate the Parts Per Million (PPM) defect rate in the upper tail. This miscalculation leads to unexpected product rejections, high scrap costs, and major distributor or customer claims due to out-of-specification deliverables.

### 1.2.2 The Impact of Skewness and Kurtosis on Tail Risk Evaluation
* **Skewness:** Measures the asymmetry of the peak and tails relative to the center line. In a positively skewed process, the median sits lower than the mean, forcing a larger proportion of actual observations into the upper tail than standard normal theory dictates.
* **Kurtosis:** Measures the "fatness" or thickness of the tails. High kurtosis indicates a leptokurtic distribution with heavy tails, meaning extreme values occur far more frequently than predicted by a normal distribution.

Standard capability indices treat tail risks symmetrically and light-tailed. When evaluating non-normal processes, calculating realistic tail risk requires precise distribution mapping or mathematical transformation to model the exact probabilities at the process boundaries.

| Metric Context | Normal Distribution Assumption | Non-Normal Distribution Reality |
| :--- | :--- | :--- |
| **Statistical Support** | Leverages the Central Limit Theorem for subgroup averages. | Completely dependent on the exact shape of individual observations. |
| **Tail Symmetry** | Assumes perfectly symmetric tails ($\pm 3\sigma$ or $99.73\%$ coverage). | Typically asymmetric (skewed) or heavy-tailed (kurtotic). |
| **Risk Calculation** | Accurately maps the index value straight to a standard Z-score. | Distorts index values, leading to under- or over-reported PPM defect rates. |


# 2. Method 1: Data Transformation Framework (The Log-Normal Approach)

## 2.1 Case Study: Food Distributor Delivery Temperature Problem

### 2.1.1 Process Parameters and Operational Context
In food logistics, maintaining tight control over refrigeration temperatures is critical to preventing microbial growth and ensuring food safety. In this case study, a food distributor monitors the temperature of refrigeration units inside delivery trucks immediately upon arrival at the distribution center. The operational parameters are governed by strict bilateral engineering specification limits:
* **Lower Specification Limit ($LSL$):** $37^\circ\text{F}$ 
* **Upper Specification Limit ($USL$):** $49^\circ\text{F}$ 
* **Nominal Target ($T$):** $43^\circ\text{F}$ 

Any truck arriving with an internal temperature outside the $[37^\circ\text{F}, 49^\circ\text{F}]$ window is rejected immediately. The cargo is declared a total loss due to spoilage, and a financial insurance claim is filed against the distributor. Managing the risk of out-of-specification arrivals is therefore a high-stakes operational priority.

### 2.1.2 Diagnostics and Normality Violation
Initial statistical screening via an Individuals and Moving Range ($X$/MR) control chart established that the process was operating in a state of statistical control over time. However, analyzing individual temperature observations revealed a prominent violation of standard assumptions:
* The data displayed a clear right-skewed (positive skewness) architecture.
* Formal hypothesis testing for skewness confirmed a significant departure from normal distribution criteria.

Because capability indices assess the conformity of individual items rather than subgroup means, relying on traditional Gaussian capability calculations would distort tail-risk assessments and lead to flawed operational decisions.

## 2.2 Non-Normal Parameter and Specification Mapping

### 2.2.1 Logarithmic Transformation Methodology
To rectify the positive skewness and restore mathematical validity to the capability analysis, a parametric data transformation framework is deployed. Since the raw temperature values $X$ follow a log-normal distribution, taking the natural logarithm maps the non-normal dataset into a normal space $Y$:

$$Y = \ln(X)$$

Once transformed, the vector $Y$ meets Gaussian distribution criteria, permitting standard normal quantile evaluations while preserving the underlying probability bounds of the physical process.

### 2.2.2 Specification Boundary Transformation
When shifting analysis to the transformed normal domain, the engineering specification limits must be transformed using identical logarithmic operators. This maps the boundaries directly to the scaled data:

$$LSL_{trans} = \ln(37) \approx 3.6109$$
$$Target_{trans} = \ln(43) \approx 3.7612$$
$$USL_{trans} = \ln(49) \approx 3.8918$$

This transformation preserves the precise probability coverage of the original limits while establishing a symmetric normal workspace for downstream parameter estimations.

## 2.3 Mathematical Derivation of Transformed Capability Indices

### 2.3.1 Quantile-Based Natural Tolerance ($NT$)
Under standard normal assumptions, the natural tolerance ($NT$) equals $6\sigma$. For non-normal architectures, the natural tolerance must be re-anchored to the specific quantiles that contain exactly $99.73\%$ of the individual process output. The tail risks are split evenly with $\alpha/2 = 0.00135$ allocated to each tail.

Using the inverse cumulative distribution function for the log-normal distribution (`qlnorm`), the parameters are extracted from the mean of the logged data ($\mu_{log}$) and the standard deviation of the logged data ($\sigma_{log}$):

$$NT = qlnorm(0.99865, \mu_{log}, \sigma_{log}) - qlnorm(0.00135, \mu_{log}, \sigma_{log})$$

For this specific food delivery dataset, the calculated non-normal natural tolerance evaluates to $NT = 15.8$.

### 2.3.2 Potential Capability ($C_{ccp}$)
The potential capability index for non-normal distributions ($C_{ccp}$ or non-normal $C_p$) measures the maximum performance capability of the process based strictly on its total spread relative to specification widths, independent of centering:

$$
\begin{alignat*}{4}
&& C_{ccp} &= \frac{USL - LSL}{NT} && \text{Define non-normal potential capability}  \\
&& &= \frac{49 - 37}{15.8} && \text{Substitute project constraints and derived NT}  \\
&& &= \frac{12}{15.8} && \text{Simplify numerator values} \\
&& &\approx 0.7595 && \text{Compute final index value}  \\
\end{alignat*}
$$

### 2.3.3 Equivalent $C_{pk}$ Synthesis via Standard Normal $Z$-Scores
Standard asymmetric indices ($C\_{pk}$) cannot be reliably computed on transformed data using basic delta-to-sigma ratios. Instead, an equivalent $C_{pk}$ is synthesized using a probability-to-Z mapping strategy:

1. Compute the expected non-conformance proportions in the lower and upper tails using the exact parametric distribution ($plnorm$):

   $$p_{lower} = P(X < LSL) = plnorm(37, \mu_{log}, \sigma_{log}, \text{lower.tail} = \text{TRUE})$$

   $$p_{upper} = P(X > USL) = plnorm(49, \mu_{log}, \sigma_{log}, \text{lower.tail} = \text{FALSE})$$

2. For this positive-skew process, the upper tail carries significantly higher risk ($p_{upper} > p_{lower}$), making it the binding constraint.
3. Map this binding out-of-specification tail area back into a standard normal $Z$-score using the standard inverse normal function (`qnorm`):
   $$Z_{upper} = qnorm(1 - p_{upper})$$
4. Normalize the $Z$-score against the standard 3-sigma scaling factor:

$$
\begin{alignat*}{4}
&& C_{pk} &= \frac{Z_{upper}}{3} && \text{Apply standard 3-sigma normalization denominator}  \\
&& &= \frac{qnorm(1 - p_{upper})}{3} && \text{Substitute inverse standard Gaussian mapping}  \\
&& &\approx 0.6829 && \text{Derived value via R capability execution}  \\
\end{alignat*}
$$

### 2.3.4 Modified Taguchi Capability ($C_{pm}$) for Skewed Distributions
The Taguchi capability index ($C_{pm}$) incorporates a penalty for deviation from the nominal target ($T$). For non-normal and heavily skewed distributions, the process median ($\tilde{x}$) replaces the process mean ($\mu$) as a more robust estimator of central tendency. The formula scales the spread by substituting a modified variance stand-in anchored around the natural tolerance:

$$C_{pm} = \frac{USL - LSL}{6 \sqrt{\left(\frac{NT}{6}\right)^2 + (\tilde{x} - T)^2}}$$

For this process, the median temperature matches the nominal target exactly ($\tilde{x} = T = 43^\circ\text{F}$), reducing the centration penalty term to zero:

$$
\begin{alignat*}{4}
&& C_{pm} &= \frac{49 - 37}{6 \sqrt{\left(\frac{15.8}{6}\right)^2 + (43 - 43)^2}} && \text{Substitute parameters into non-normal Taguchi equation}  \\
&& &= \frac{12}{6 \cdot \left(\frac{15.8}{6}\right)} && \text{Eliminate null target deviation term}  \\
&& &= \frac{12}{15.8} && \text{Cancel coefficients across numerator and denominator} \\
&& &\approx 0.7595 && \text{Yields identity where } C_{pm} = C_{ccp} \text{ under perfect alignment}  \\
\end{alignat*}
$$

> **Tutor Insight:** > In industrial data science deployment, always look for structural identity between metrics. When $C_{pm} = C_{ccp}$ in non-normal systems, it indicates that your distribution's median aligns closely with the engineering target. However, if the process exhibits significant skewness, the median can mask tail behavior. This is precisely why $C_{pk}$ ($0.6829$) drops lower than $C_{ccp}$ ($0.7595$) here—the positive tail stretches past the USL, which is captured by the quantile-based $C_{pk}$ calculation but missed by the centered median metric.

## 2.4 Deconvolution of Process Performance Measures ($P_p$, $P_{pk}$, $P_{pm}$)

### 2.4.1 Impact of Out-of-Control States on Standard Deviation Tracking
Process performance measures ($P_p$, $P_{pk}$, $P_{pm}$) quantify the historical compliance of a system over a given timeframe, rather than projecting future probabilities. If a process suffers from instability or shifts due to special cause variation, its distribution changes over time. 

To calculate capability ($C_p$), you must use a parametric distribution derived from an in-control state. For performance ($P_p$), however, you track the total actual variation using the sample standard deviation ($s$) computed across the entire raw un-grouped data pool, completely ignoring the underlying distribution model.

### 2.4.2 Calculations Leveraging Raw Total Sample Variance
By using the raw sample standard deviation ($s \approx 2.6615$), the performance metrics default back to traditional standard normal equations. The resulting performance parameters summarize historical output as follows:
* **Total Performance ($P_p$):** Calculated directly from the overall sample standard deviation, yielding a total natural tolerance of $6s = 15.969$.
  $$P_p = \frac{USL - LSL}{6s} = \frac{49 - 37}{15.969} \approx 0.7515$$
* **Asymmetric Performance ($P_{pk}$):** Evaluated by tracking the distance from the empirical sample mean ($\mu$) to the nearest specification limit.
  $$P_{pk} = \min\left(\frac{USL - \mu}{3s}, \frac{\mu - LSL}{3s}\right) \approx 0.7055$$
* **Taguchi Performance ($P_{pm}$):** Formulated using traditional mean-to-target penalty architectures:
  $$P_{pm} = \frac{USL - LSL}{6\sqrt{s^2 + (\mu - T)^2}} \approx 0.7444$$

| Metric Category | Potential Capability (Parametric Log-Normal) | Process Performance (Empirical Standard Normal) |
| :--- | :--- | :--- |
| **Statistical Orientation** | Predictive capacity of an in-control system. | Historical summary of overall data collection. |
| **Variance Basis** | Transformed parameters ($\mu_{log}, \sigma_{log}$). | Raw overall sample standard deviation ($s$). |
| **Spread Value ($NT$)** | Derived via `qlnorm` $= 15.8000$. | Derived via $6s$ equation $= 15.9690$. |
| **Potential Index ($C_p$ / $P_p$)**| $0.7595$  | $0.7515$  |
| **Directional Index ($C_{pk}$ / $P_{pk}$)**| $0.6829$  | $0.7055$  |
| **Taguchi Index ($C_{pm}$ / $P_{pm}$)**| $0.7595$  | $0.7444$  |

```mermaid
graph TD
    A[Raw Temperature Observations X] --> B{Diagnostics Screen}
    B -->|Check Skewness & Normality| C[Failed Normality / Positive Skew]
    C --> D[Apply Parametric Log-Transformation Y = ln X]
    D --> E[Transform Specifications: ln 37, ln 43, ln 49]
    E --> F[Calculate Quantile-Based NT via qlnorm]
    F --> G[Extract Potential Capability Ccp = 0.7595]
    F --> H[Determine Tail-Risk Mappings via plnorm]
    H --> I[Map Max Binding Tail Risk via qnorm]
    I --> J[Synthesize Equivalent Cpk = 0.6829]
    F --> K[Apply Median-Centered Taguchi Formula]
    K --> L[Compute Robust Cpm = 0.7595]
```