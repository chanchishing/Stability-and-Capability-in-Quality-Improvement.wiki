# 3. Method 2: Unilateral Specifications and Shifted Distributions (The Exponential Framework)

## 3.1 Case Study: Request for Proposal (RFP) Response Cycle Time

### 3.1.1 Boundary Conditions and Industrial Context
In the professional services sector, operational efficiency during procurement phases directly impacts customer acquisition. This case study examines a brand marketing agency—the second largest agency in the country—offering specialized services including branding, website design, e-commerce solutions, graphic design, and digital marketing. 

The agency's growth is heavily dependent on its Request for Proposal (RFP) response cycle. Market constraints dictate a strict unilateral upper boundary: proposals must be fully processed and delivered within 48 hours, or the competitive business opportunity is lost entirely. To maintain a strong competitive edge, the internal organization targets an ideal nominal processing time of 36 hours. Because there is no operational penalty or physical restriction on completing a proposal exceptionally fast, a lower specification threshold does not exist ($LSL = \text{NA}$).

### 3.1.2 Non-Zero Boundary Constraints and the Origin Parameter ($\omega$)
Unlike a standard theoretical exponential distribution that initiates directly at zero, empirical transactional workflows generally feature a physical dead-band or minimum baseline execution time. For this marketing agency, the absolute minimum time required to compile a compliant proposal is $6.76\text{ hours}$. 

This baseline boundary constraint is mathematically isolated as the **origin parameter**, denoted as $\omega$ (or omicron). To accurately reflect the true physics of the process, a shifted or low-bounded exponential distribution framework (`exp.low`) must be deployed. This prevents downstream capability models from miscalculating probabilities in the region between 0 and 6.76 hours.

## 3.2 Goodness-of-Fit Testing for Heavy-Tailed Processes

### 3.2.1 Small-Sample Evaluation for Exponentiality
Before calculating capability metrics, the underlying data must be screened to confirm it follows an exponential architecture. Standard normality verification is bypassed due to the inherently heavy-tailed nature of cycle times. Because the historical data tracking pool consists of a relatively small sample size ($n < 100$), the standard Chi-Square goodness-of-fit test lacks sufficient statistical power. Instead, a specialized **Shapiro-Wilk test modified for exponentiality** is conducted to statistically validate that the data fits a shifted exponential distribution curve.

### 3.2.2 Establishing Statistical Control via Specialized Limits
Capability indices are only predictive and meaningful if the underlying process is stable over time. Prior to executing capability calculations, the RFP turnaround data is mapped onto an individuals control chart where the control limits are customized around the shifted exponential distribution bounds. This specialized control limit architecture utilizes the process median as the centerline and establishes asymmetric boundaries to account for the heavy upper tail, verifying that the system is free from special-cause variation.

## 3.3 Mathematical Adjustments for Unilateral Non-Normal Indices

### 3.3.1 Formulations for Unilateral Potential Capability ($C_p$)
Traditional bilateral capability equations scale the total specification width ($USL - LSL$) against a $6\sigma$ spread. When dealing with a single specification limit (unilateral profile), this framework changes. Under standard normal assumptions with an upper-only limit, potential capability is traditionally modeled by comparing the mean-to-specification delta against a $3\sigma$ half-spread:

$$C_{p(\text{normal unilateral})} = \frac{2 \cdot |\bar{X} - USL|}{6\sigma} = \frac{|\bar{X} - USL|}{3\sigma}$$

For a shifted, non-normal unilateral architecture, two vital adjustments must be made: the process median ($\tilde{x}$) replaces the sample mean to prevent skewness from biasing the center point, and the denominator incorporates the full quantile-derived natural tolerance ($NT$) calculated via the `natural.tolerance.exp.low` function:

$$C_{p(\text{non-normal unilateral})} = \frac{2 \cdot |\tilde{x} - USL|}{NT}$$

Substituting the empirical RFP process parameters into this non-normal unilateral formulation yields a potential capability index of **$1.158$**.

### 3.3.2 Tail Risk Quantification and Equivalent $C_{pk}$ Synthesis
Because the lower specification limit is omitted ($LSL = \text{NA}$), the expected lower-tail defect probability is structurally zero ($p_{lower} = \text{NA}$). The upper out-of-specification risk ($p_{upper}$) is evaluated directly from the parametric shifted exponential cumulative distribution function (`pexp.low`), using the upper specification limit ($48\text{ hours}$), the minimum origin parameter ($\omega = 6.76$), and the process sample mean ($\mu$), while configuring the function for upper-tail survival calculation (`lower.tail = FALSE`):

$$p_{upper} = P(X > 48) = \text{pexp.low}(q = 48, \text{min} = 6.76, \text{mean} = \mu, \text{lower.tail} = \text{FALSE})$$

This parametric integration yields an expected out-of-specification proportion of **$0.01067$**, which translates to an estimated **$1.067\%$** defect rate at the 48-hour threshold. 

To synthesize an equivalent $C_{pk}$ value that communicates this risk on a familiar standard scale, this tail probability is mapped into a standard normal $Z$-score using the standard inverse normal function (`qnorm`) and divided by the classical 3-sigma divisor:

$$
\begin{alignat*}{4}
&& C_{pk} &= \frac{Z_{upper}}{3} && \text{Apply standard 3-sigma normalization baseline} \\
&& &= \frac{\text{qnorm}(1 - p_{upper})}{3} && \text{Substitute inverse standard Gaussian mapping} \\
&& &= \frac{\text{qnorm}(1 - 0.01067)}{3} && \text{Inject derived upper-tail risk proportion} \\
&& &\approx 0.7673 && \text{Resulting equivalent capability index} \\
\end{alignat*}
$$

An index of $0.7673$ indicates that while the overall spread capability ($C_p = 1.158$) appears adequate, the heavy tail stretching past the 48-hour mark creates a higher operational risk than a normal distribution would suggest.

### 3.3.3 Unilateral Taguchi Metric ($C_{pm}$) with Non-Normal Penalization
The Taguchi capability index introduces a penalty for any deviation from the nominal engineering target ($T = 36$). For a standard normal unilateral setup, the index modifies the variance denominator around the mean-to-target delta. 

When adapted for a unilateral non-normal distribution, the formula uses the process median ($\tilde{x}$) to establish centration and scales the half-spread by factoring in both the quantile-based natural tolerance ($NT$) and the median-to-target penalty:

$$C_{pm(\text{non-normal unilateral})} = \frac{2 \cdot |\tilde{x} - USL|}{6 \sqrt{\left(\frac{NT}{6}\right)^2 + (\tilde{x} - T)^2}}$$

When evaluated using the RFP dataset, this calculation yields a value of **$0.4661$**. The drop from a potential capability of $1.158$ down to a Taguchi index of $0.4661$ indicates that the process center is significantly misaligned with the competitive 36-hour target, causing a heavy accumulation of penalty risk.

## 3.4 Performance Index Synthesis for Unilateral Exponential Systems

### 3.4.1 Baseline Evaluation of Historical Performance ($P_p$, $P_{pk}$, $P_{pm}$)
Process performance measures ($P_p$, $P_{pk}$, $P_{pm}$) evaluate the actual historical conformance of a system. If a process experiences instability or shifts due to special causes, its distribution can change dynamically over time. 

To calculate historical performance, the underlying exponential distribution model is set aside. Instead, the system's variation is measured using the standard sample standard deviation ($s$) and sample mean ($\mu$) calculated across the entire un-grouped raw data pool:

* **Total Performance ($P_p$):** Reverts to the standard normal unilateral equation, measuring the total observed variation against the upper specification limit:
  $$P_p = \frac{2 \cdot |\mu - USL|}{6s} = \frac{|\mu - USL|}{3s} = 1.2000$$
* **Asymmetric Performance ($P_{pk}$):** Measures directional performance relative to the bounding limit. In a single-specification framework, the directional formula mathematically reduces to the exact same structure as the unilateral $P_p$ equation, yielding an identical value of **$1.2000$**.
* **Taguchi Performance ($P_{pm}$):** Formulated using standard normal performance assumptions, integrating the historical mean-to-target deviation into the denominator:
  $$P_{pm} = \frac{2 \cdot |\mu - USL|}{6\sqrt{s^2 + (\mu - T)^2}}$$

| Metric Context | Shifted Exponential Model (Predictive Capability) | Standard Normal Baseline (Historical Performance) |
| :--- | :--- | :--- |
| **Primary Variable Center** | Process Median ($\tilde{x}$)  | Sample Mean ($\mu$)  |
| **Variance Metric** | `natural.tolerance.exp.low` ($NT$)  | Overall Sample Standard Deviation ($s$)  |
| **Potential Index ($C_p$ / $P_p$)**| $1.1580$  | $1.2000$  |
| **Directional Index ($C_{pk}$ / $P_{pk}$)**| $0.7673$  | $1.2000$  |
| **Taguchi Index ($C_{pm}$ / $P_{pm}$)**| $0.4661$  | Evaluated via standard normal equation  |

```mermaid
graph TD
    A[Raw RFP Cycle Time Observations X] --> B[Identify Process Physical Origin Boundary]
    B --> C[Extract Minimum Execution Metric: omicron = 6.76 hours]
    C --> D{Execute Goodness-of-Fit Screen}
    D -->|Sample Size n < 100| E[Deploy Modified Shapiro-Wilk Test for Exponentiality]
    E --> F[Confirm Shifted Exponential Distribution Fit]
    F --> G[Verify Statistical Control via Asymmetric Control Limits]
    G --> H[Map Unilateral Metrics: LSL = NA, Target = 36, USL = 48]
    H --> I[Calculate Non-Normal Unilateral Cp = 1.158]
    H --> J[Integrate Upper Tail Area via pexp.low: p = 0.01067]
    J --> K[Map Tail Risk via Standard qnorm Inverse Function]
    K --> L[Synthesize Equivalent Cpk = 0.7673]
    H --> M[Apply Unilateral Non-Normal Cpm Formula]
    M --> N[Compute Target-Penalized Cpm = 0.4661]
```