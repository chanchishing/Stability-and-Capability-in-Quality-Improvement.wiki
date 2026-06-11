# 1. Foundations of Non-Normal Capability Analysis

## 1.1 The Breakdown of the Central Limit Theorem

### 1.1.1 Why Control Charts Tolerate Non-Normality
When monitoring a process using traditional Shewhart control charts (such as $\bar{X}$ and $R$ or $\bar{X}$ and $s$ charts), the mathematical validity of the control limits relies on the sampling distribution of the subgroup averages rather than the individual measurements. The Central Limit Theorem (CLT) guarantees that as long as the subgroup size is sufficiently large, the distribution of the subgroup means approaches a normal distribution, even if the underlying process data is highly skewed or non-normal. [cite_start]Even when dealing with individuals and moving range ($X$/MR) charts, control charts primarily evaluate process stability over time rather than exact population fractions, giving them a level of empirical robustness[cite: 4]. [cite_start]The CLT effectively buffers control charts from the immediate consequences of non-normality[cite: 6].

### 1.1.2 Why Process Capability Metrics Fail Under Non-Normal Individual Observations
[cite_start]Unlike control charts, process capability analysis evaluated through metrics like **C_p** and **C_pk** focuses entirely on the conformance of individual product units against explicit specification limits[cite: 5]. [cite_start]Because capability analysis evaluates individual data points rather than subgroup means, the stabilizing effect of the Central Limit Theorem is completely absent[cite: 6]. 

Standard capability calculations assume that the underlying data follows a Gaussian distribution where a total spread of **6-sigma** ($\pm 3\sigma$) captures exactly **99.73%** of the process output. [cite_start]When individual observations stem from a non-normal distribution, the true tail percentiles diverge drastically from these standard normal thresholds[cite: 5]. [cite_start]Consequently, utilizing standard normal capability formulas on non-normal data yields highly inaccurate reflections of the process's true operating state[cite: 5, 6].

> **Tutor Insight:** > A common pitfall in professional certification exams and industrial setups is assuming that if a process is "In Control" on a control chart, standard capability formulas apply. [cite_start]Remember: Control charts assess **stability** (using the CLT via averages or empirical limits), whereas capability assesses **conformance to specifications** (using individual measurements)[cite: 5, 6]. [cite_start]When individuals are non-normal, you must bypass standard normal capability calculations to avoid severe operational errors[cite: 39, 41].

## 1.2 Risk Inflation and Decision Errors

### 1.2.1 Underestimation vs. Overestimation of Defect Rates (PPM)
[cite_start]Process capability indices serve as primary metrics for risk assessment and operational decision-making[cite: 40]. [cite_start]Applying normal-distribution formulas to a non-normal process distorts these indices, causing an organization to either underestimate or overestimate its true risk profile[cite: 41]. 

[cite_start]For instance, if a process exhibits a positive skew (where data is bunched on the lower end with a long tail extending toward the higher values), the actual probability of exceeding the Upper Specification Limit (USL) is significantly higher than what a normal distribution curve predicts[cite: 10, 49]. [cite_start]Erroneously relying on the normal assumption will underestimate the Parts Per Million (PPM) defect rate in the upper tail[cite: 41, 42]. [cite_start]This miscalculation leads to unexpected product rejections, high scrap costs, and major distributor or customer claims due to out-of-specification deliverables[cite: 9].

### 1.2.2 The Impact of Skewness and Kurtosis on Tail Risk Evaluation
* [cite_start]**Skewness:** Measures the asymmetry of the peak and tails relative to the center line[cite: 10]. [cite_start]In a positively skewed process, the median sits lower than the mean, forcing a larger proportion of actual observations into the upper tail than standard normal theory dictates[cite: 10, 49].
* **Kurtosis:** Measures the "fatness" or thickness of the tails. High kurtosis indicates a leptokurtic distribution with heavy tails, meaning extreme values occur far more frequently than predicted by a normal distribution.

Standard capability indices treat tail risks symmetrically and light-tailed. [cite_start]When evaluating non-normal processes, calculating realistic tail risk requires precise distribution mapping or mathematical transformation to model the exact probabilities at the process boundaries[cite: 11, 42].

| Metric Context | Normal Distribution Assumption | Non-Normal Distribution Reality |
| :--- | :--- | :--- |
| **Statistical Support** | [cite_start]Leverages the Central Limit Theorem for subgroup averages[cite: 6]. | [cite_start]Completely dependent on the exact shape of individual observations[cite: 5, 6]. |
| **Tail Symmetry** | Assumes perfectly symmetric tails ($\pm 3\sigma$ or $99.73\%$ coverage). | [cite_start]Typically asymmetric (skewed) or heavy-tailed (kurtotic)[cite: 10]. |
| **Risk Calculation** | [cite_start]Accurately maps the index value straight to a standard Z-score[cite: 43]. | [cite_start]Distorts index values, leading to under- or over-reported PPM defect rates[cite: 41]. |


# 2. Method 1: Data Transformation Framework (The Log-Normal Approach)

## 2.1 Case Study: Food Distributor Delivery Temperature Problem

### 2.1.1 Process Parameters and Operational Context
[cite_start]In food logistics, maintaining tight control over refrigeration temperatures is critical to preventing microbial growth and ensuring food safety[cite: 8]. [cite_start]In this case study, a food distributor monitors the temperature of refrigeration units inside delivery trucks immediately upon arrival at the distribution center[cite: 8]. The operational parameters are governed by strict bilateral engineering specification limits:
* [cite_start]**Lower Specification Limit ($LSL$):** $37^\circ\text{F}$ [cite: 8]
* [cite_start]**Upper Specification Limit ($USL$):** $49^\circ\text{F}$ [cite: 8]
* [cite_start]**Nominal Target ($T$):** $43^\circ\text{F}$ [cite: 8]

[cite_start]Any truck arriving with an internal temperature outside the $[37^\circ\text{F}, 49^\circ\text{F}]$ window is rejected immediately[cite: 9]. [cite_start]The cargo is declared a total loss due to spoilage, and a financial insurance claim is filed against the distributor[cite: 9]. Managing the risk of out-of-specification arrivals is therefore a high-stakes operational priority.

### 2.1.2 Diagnostics and Normality Violation
[cite_start]Initial statistical screening via an Individuals and Moving Range ($X$/MR) control chart established that the process was operating in a state of statistical control over time[cite: 4, 26]. However, analyzing individual temperature observations revealed a prominent violation of standard assumptions:
* [cite_start]The data displayed a clear right-skewed (positive skewness) architecture[cite: 10].
* [cite_start]Formal hypothesis testing for skewness confirmed a significant departure from normal distribution criteria[cite: 10].

[cite_start]Because capability indices assess the conformity of individual items rather than subgroup means, relying on traditional Gaussian capability calculations would distort tail-risk assessments and lead to flawed operational decisions[cite: 5, 6, 39, 41].

## 2.2 Non-Normal Parameter and Specification Mapping

### 2.2.1 Logarithmic Transformation Methodology
[cite_start]To rectify the positive skewness and restore mathematical validity to the capability analysis, a parametric data transformation framework is deployed[cite: 11]. [cite_start]Since the raw temperature values $X$ follow a log-normal distribution, taking the natural logarithm maps the non-normal dataset into a normal space $Y$[cite: 1, 12]:

$$Y = \ln(X)$$

[cite_start]Once transformed, the vector $Y$ meets Gaussian distribution criteria, permitting standard normal quantile evaluations while preserving the underlying probability bounds of the physical process[cite: 12].

### 2.2.2 Specification Boundary Transformation
[cite_start]When shifting analysis to the transformed normal domain, the engineering specification limits must be transformed using identical logarithmic operators[cite: 13]. [cite_start]This maps the boundaries directly to the scaled data[cite: 13]:

$$LSL_{trans} = \ln(37) \approx 3.6109$$
$$Target_{trans} = \ln(43) \approx 3.7612$$
$$USL_{trans} = \ln(49) \approx 3.8918$$

[cite_start]This transformation preserves the precise probability coverage of the original limits while establishing a symmetric normal workspace for downstream parameter estimations[cite: 13, 14].

## 2.3 Mathematical Derivation of Transformed Capability Indices

### 2.3.1 Quantile-Based Natural Tolerance ($NT$)
Under standard normal assumptions, the natural tolerance ($NT$) equals $6\sigma$. [cite_start]For non-normal architectures, the natural tolerance must be re-anchored to the specific quantiles that contain exactly $99.73\%$ of the individual process output[cite: 16, 19]. [cite_start]The tail risks are split evenly with $\alpha/2 = 0.00135$ allocated to each tail[cite: 17, 18].

[cite_start]Using the inverse cumulative distribution function for the log-normal distribution (`qlnorm`), the parameters are extracted from the mean of the logged data ($\mu_{log}$) and the standard deviation of the logged data ($\sigma_{log}$)[cite: 19, 65]:

$$NT = qlnorm(0.99865, \mu_{log}, \sigma_{log}) - qlnorm(0.00135, \mu_{log}, \sigma_{log})$$

[cite_start]For this specific food delivery dataset, the calculated non-normal natural tolerance evaluates to $NT = 15.8$[cite: 61].

### 2.3.2 Potential Capability ($C_{ccp}$)
[cite_start]The potential capability index for non-normal distributions ($C_{ccp}$ or non-normal $C_p$) measures the maximum performance capability of the process based strictly on its total spread relative to specification widths, independent of centering[cite: 37]:

$$
\begin{alignat*}{4}
&& C_{ccp} &= \frac{USL - LSL}{NT} && \text{Define non-normal potential capability} [cite: 37] \\
&& &= \frac{49 - 37}{15.8} && \text{Substitute project constraints and derived NT} [cite: 8, 61] \\
&& &= \frac{12}{15.8} && \text{Simplify numerator values} \\
&& &\approx 0.7595 && \text{Compute final index value} [cite: 63] \\
\end{alignat*}
$$

### 2.3.3 Equivalent $C_{pk}$ Synthesis via Standard Normal $Z$-Scores
[cite_start]Standard asymmetric indices ($C_{pk}$) cannot be reliably computed on transformed data using basic delta-to-sigma ratios[cite: 39]. [cite_start]Instead, an *equivalent $C_{pk}$* is synthesized using a probability-to-Z mapping strategy[cite: 43]:

1. [cite_start]Compute the expected non-conformance proportions in the lower and upper tails using the exact parametric distribution ($plnorm$)[cite: 22, 42]:
   $$p_{lower} = P(X < LSL) = plnorm(37, \mu_{log}, \sigma_{log}, \text{lower.tail} = \text{TRUE})$$
   $$p_{upper} = P(X > USL) = plnorm(49, \mu_{log}, \sigma_{log}, \text{lower.tail} = \text{FALSE})$$
2. [cite_start]For this positive-skew process, the upper tail carries significantly higher risk ($p_{upper} > p_{lower}$), making it the binding constraint[cite: 46, 49, 69].
3. [cite_start]Map this binding out-of-specification tail area back into a standard normal $Z$-score using the standard inverse normal function (`qnorm`)[cite: 43, 50, 51]:
   $$Z_{upper} = qnorm(1 - p_{upper})$$
4. [cite_start]Normalize the $Z$-score against the standard 3-sigma scaling factor[cite: 43, 52]:

$$
\begin{alignat*}{4}
&& C_{pk} &= \frac{Z_{upper}}{3} && \text{Apply standard 3-sigma normalization denominator} [cite: 43, 52] \\
&& &= \frac{qnorm(1 - p_{upper})}{3} && \text{Substitute inverse standard Gaussian mapping} [cite: 43, 50] \\
&& &\approx 0.6829 && \text{Derived value via R capability execution} [cite: 52] \\
\end{alignat*}
$$

### 2.3.4 Modified Taguchi Capability ($C_{pm}$) for Skewed Distributions
[cite_start]The Taguchi capability index ($C_{pm}$) incorporates a penalty for deviation from the nominal target ($T$)[cite: 59]. [cite_start]For non-normal and heavily skewed distributions, the process median ($\tilde{x}$) replaces the process mean ($\mu$) as a more robust estimator of central tendency[cite: 58]. [cite_start]The formula scales the spread by substituting a modified variance stand-in anchored around the natural tolerance[cite: 55, 56, 57]:

$$C_{pm} = \frac{USL - LSL}{6 \sqrt{\left(\frac{NT}{6}\right)^2 + (\tilde{x} - T)^2}}$$

[cite_start]For this process, the median temperature matches the nominal target exactly ($\tilde{x} = T = 43^\circ\text{F}$), reducing the centration penalty term to zero[cite: 8, 62]:

$$
\begin{alignat*}{4}
&& C_{pm} &= \frac{49 - 37}{6 \sqrt{\left(\frac{15.8}{6}\right)^2 + (43 - 43)^2}} && \text{Substitute parameters into non-normal Taguchi equation} [cite: 8, 60, 61, 62] \\
&& &= \frac{12}{6 \cdot \left(\frac{15.8}{6}\right)} && \text{Eliminate null target deviation term} [cite: 62] \\
&& &= \frac{12}{15.8} && \text{Cancel coefficients across numerator and denominator} \\
&& &\approx 0.7595 && \text{Yields identity where } C_{pm} = C_{ccp} \text{ under perfect alignment} [cite: 62, 63] \\
\end{alignat*}
$$

> **Tutor Insight:** > In industrial data science deployment, always look for structural identity between metrics. When $C_{pm} = C_{ccp}$ in non-normal systems, it indicates that your distribution's median aligns closely with the engineering target. However, if the process exhibits significant skewness, the median can mask tail behavior. This is precisely why $C_{pk}$ ($0.6829$) drops lower than $C_{ccp}$ ($0.7595$) here—the positive tail stretches past the USL, which is captured by the quantile-based $C_{pk}$ calculation but missed by the centered median metric.

## 2.4 Deconvolution of Process Performance Measures ($P_p$, $P_{pk}$, $P_{pm}$)

### 2.4.1 Impact of Out-of-Control States on Standard Deviation Tracking
[cite_start]Process performance measures ($P_p$, $P_{pk}$, $P_{pm}$) quantify the historical compliance of a system over a given timeframe, rather than projecting future probabilities[cite: 83]. [cite_start]If a process suffers from instability or shifts due to special cause variation, its distribution changes over time[cite: 75, 76, 77]. 

[cite_start]To calculate capability ($C_p$), you must use a parametric distribution derived from an in-control state[cite: 19, 87]. [cite_start]For performance ($P_p$), however, you track the total actual variation using the sample standard deviation ($s$) computed across the entire raw un-grouped data pool, completely ignoring the underlying distribution model[cite: 75, 189].

### 2.4.2 Calculations Leveraging Raw Total Sample Variance
[cite_start]By using the raw sample standard deviation ($s \approx 2.6615$), the performance metrics default back to traditional standard normal equations[cite: 79, 80]. The resulting performance parameters summarize historical output as follows:
* [cite_start]**Total Performance ($P_p$):** Calculated directly from the overall sample standard deviation, yielding a total natural tolerance of $6s = 15.969$[cite: 78, 79].
  $$P_p = \frac{USL - LSL}{6s} = \frac{49 - 37}{15.969} \approx 0.7515$$
* [cite_start]**Asymmetric Performance ($P_{pk}$):** Evaluated by tracking the distance from the empirical sample mean ($\mu$) to the nearest specification limit[cite: 80, 191].
  $$P_{pk} = \min\left(\frac{USL - \mu}{3s}, \frac{\mu - LSL}{3s}\right) \approx 0.7055$$
* [cite_start]**Taguchi Performance ($P_{pm}$):** Formulated using traditional mean-to-target penalty architectures[cite: 80]:
  $$P_{pm} = \frac{USL - LSL}{6\sqrt{s^2 + (\mu - T)^2}} \approx 0.7444$$

| Metric Category | Potential Capability (Parametric Log-Normal) | Process Performance (Empirical Standard Normal) |
| :--- | :--- | :--- |
| **Statistical Orientation** | [cite_start]Predictive capacity of an in-control system[cite: 19, 83]. | [cite_start]Historical summary of overall data collection[cite: 75, 83]. |
| **Variance Basis** | [cite_start]Transformed parameters ($\mu_{log}, \sigma_{log}$)[cite: 19, 65]. | [cite_start]Raw overall sample standard deviation ($s$)[cite: 75, 189]. |
| **Spread Value ($NT$)** | [cite_start]Derived via `qlnorm` $= 15.8000$[cite: 18, 61]. | [cite_start]Derived via $6s$ equation $= 15.9690$[cite: 78, 79]. |
| **Potential Index ($C_p$ / $P_p$)**| [cite_start]$0.7595$ [cite: 63] | [cite_start]$0.7515$ [cite: 80] |
| **Directional Index ($C_{pk}$ / $P_{pk}$)**| [cite_start]$0.6829$ [cite: 52] | [cite_start]$0.7055$ [cite: 80] |
| **Taguchi Index ($C_{pm}$ / $P_{pm}$)**| [cite_start]$0.7595$ [cite: 62] | [cite_start]$0.7444$ [cite: 81] |