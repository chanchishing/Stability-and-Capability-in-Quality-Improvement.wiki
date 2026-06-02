# Individuals ($X$) and Moving Range ($MR$) Control Charts

## 1. Foundational Theory & Operational Context
When the sample size per inspection interval is strictly $n = 1$, standard subgrouping charts ($\overline{X}$ & $R$, $\overline{X}$ & $s$) cannot be deployed. The **Individuals ($X$) and Moving Range ($MR$) chart** (or $I-MR$ chart) evaluates process stability by analyzing sequential, individual data points over time. 

### 1.1 Production Environments Requiring $n = 1$
* **Highly Homogeneous / Slow-Changing Processes:** In chemical processing, distillation, or large fluid-mixing operations (e.g., a chrome plating bath), measurements taken close together exhibit near-identical values. Subgrouping sequentially produced items would capture only measurement system error rather than true process variation.
* **Non-Logical Subgrouping:** Automated data acquisition systems where individual measurements arrive sequentially without a rational basis for clustering.
* **Destructive or High-Cost Testing:** Situations where testing an item completely destroys it (e.g., tensile strength evaluation of exotic alloys, vehicle crash safety testing), making large subgroup sizes economically unfeasible.

### 1.2 Core Vulnerabilities & Statistical Vulnerabilities
Despite its flexibility, the $X$ and $MR$ chart is frequently misused due to a fundamental misunderstanding of its structural limitations:

* **Poor Sensitivity to Mean Shifts:** Because the chart plots individual items ($n=1$), it lacks the variance-reducing protection of the **Central Limit Theorem (CLT)**. The standard error of the plotted statistic is the full population standard deviation ($\sigma$) rather than $\sigma / \sqrt{n}$. 
> **Tutor Insight:** If a process mean shifts by exactly $3\sigma$, the new distribution mean rests directly on the historical $UCL$ or $LCL$. Since a normal distribution is symmetrical, the probability of detecting this massive $3\sigma$ shift on the immediate next sample point is exactly $50\%$. Smaller shifts (e.g., $1\sigma$ or $1.5\sigma$) can remain undetected for extended periods unless supplementary run rules are applied.

* **Severe Vulnerability to Non-Normality:** For $\overline{X}$ charts, sample means rapidly converge to normality even if the underlying distribution is highly skewed. For $X$ charts, **you are plotting the raw population distribution itself**. If the underlying distribution is highly skewed (e.g., exponential distribution of cycle times or particle contamination counts), forcing standard $\pm3\sigma$ symmetric limits will truncate tails, generate invalid limits (such as a negative $LCL$ for non-negative metrics), and trigger an unacceptable rate of **Type I errors (false alarms)**.
* **Autocorrelation (The "Tight Limit" Trap):** When successive data points are sequentially dependent over time (e.g., chemical concentrations or temperatures sampled too frequently), the difference between consecutive values ($|X_t - X_{t-1}|$) becomes artificially tiny. Because control limits are functions of these differences, autocorrelation results in compressed control limits. Normal process variation will then cross these tight thresholds routinely, producing systemic false alarms. This must be resolved by adjusting the sampling frequency to allow the process to de-correlate.

---

## 2. Mathematical Mechanics & Formulas

### 2.1 The Moving Range Vector
Because variation cannot be calculated within a single observation, short-term variation is captured by computing the absolute difference between consecutive chronological pairs. For a sequence of $k$ individual observations $X_1, X_2, \dots, X_k$, the moving range at time $t$ ($MR_t$) is defined across a span of $2$ points as:

$$MR_t = |X_t - X_{t-1}|$$

For a sample size of $k$ individuals, the resulting moving range vector contains exactly $k - 1$ elements. Consequently, $MR_1$ is undefined, and the moving range chart begins at $t=2$.

### 2.2 Centerline Calculations
The centerlines for both charts represent the baseline arithmetic means of their respective vectors:

$$\mu_X = \overline{X} = \frac{\sum_{t=1}^{k} X_t}{k}$$

$$\mu_{MR} = \overline{MR} = \frac{\sum_{t=2}^{k} MR_t}{k-1}$$

> **Critical Interpretation Rule:** Because successive moving range values share a common individual data point ($MR_2$ uses $X_2$ and $X_1$; $MR_3$ uses $X_3$ and $X_2$), they are mathematically dependent and highly correlated. Therefore, **standard run, trend, and zone rules (e.g., Western Electric or Nelson rules) must never be applied to the $MR$ chart.** An out-of-control condition on the $MR$ chart is explicitly defined *only* as a point crossing past a control limit. Standard run rules remain fully valid on the individuals ($X$) chart.

---

## 3. The Four Methods for Control Limit Calculation

Control limits can be constructed using four distinct methods depending on process stability, data distribution, and analytical intent.

### Method 1: The Average Moving Range Method (Standard Default)
This method estimates the process standard deviation ($\hat{\sigma}$) using the average moving range scaled by the unbiasing constant $d_2$ (where $d_2 = 1.12838$ for a two-point span):

$$\hat{\sigma} = \frac{\overline{MR}}{d_2}$$

Substituting this into the standard $3\sigma$ individuals chart formulation:

$$UCL_X, LCL_X = \overline{X} \pm 3\left(\frac{\overline{MR}}{d_2}\right) = \overline{X} \pm \left(\frac{3}{d_2}\right)\overline{MR}$$

Defining the control chart factor $E_2 = \frac{3}{d_2}$:

$$E_2 = \frac{3}{1.128379} \approx 2.6587$$

The final control limits are structured as follows:

$$UCL_X = \overline{X} + 2.6587 \cdot \overline{MR}$$
$$LCL_X = \overline{X} - 2.6587 \cdot \overline{MR}$$

For the $MR$ chart, limits are established using constants $D_3$ and $D_4$ (for $n=2$, $D_3 = 0$ and $D_4 = 3.267$):

$$UCL_{MR} = D_4 \cdot \overline{MR} = 3.267 \cdot \overline{MR}$$
$$LCL_{MR} = D_3 \cdot \overline{MR} = 0$$

> **Deep Dive (Custom $A$-Sigma Limit Scalings):** If an operator requires an arbitrary sigma limit (such as $2\sigma$ limits to increase detection sensitivity), the $E_2$ constant must be explicitly scaled down. The general derivation for an $A$-sigma limit is:
> $$\text{Limits} = \overline{X} \pm \left( \frac{A}{3} \times E_2 \right) \cdot \overline{MR}$$
> For $2\sigma$ limits, this evaluates to: $\overline{X} \pm \left( \frac{2}{3} \times 2.6587 \right) \cdot \overline{MR} = \overline{X} \pm 1.7725 \cdot \overline{MR}$.

### Method 2: The Sample Standard Deviation Method
If a process is verified to be fully stable and strictly normal during the baseline phase, the sample standard deviation ($s$) can be computed directly from the individuals to establish limits, bypassing the moving range completely:

$$UCL_X = \overline{X} + 3s$$
$$LCL_X = \overline{X} - 3s$$

Where $s$ is the total historical sample standard deviation:

$$s = \sqrt{\frac{\sum_{t=1}^{k}(X_t - \overline{X})^2}{k-1}}$$

### Method 3: The Robust Median Moving Range Method ($\widetilde{MR}$)
When a baseline process contains extreme outliers or out-of-control conditions, the arithmetic average moving range ($\overline{MR}$) becomes artificially inflated. Because $\overline{MR}$ drives the width of the individuals chart, an inflated range expands $UCL_X$ and $LCL_X$, producing "fat" limits that mask true process shifts.

To insulate the chart from this contamination, swap the average moving range for the **Median Moving Range ($\widetilde{MR}$)**. This robust estimator provides clean limits even in the presence of historical outliers.

$$UCL_X = \overline{X} + \frac{3}{d_2 \text{ (median adjustment)}} \cdot \widetilde{MR}$$
$$LCL_X = \overline{X} - \frac{3}{d_2 \text{ (median adjustment)}} \cdot \widetilde{MR}$$

$$UCL_{MR} = D_4 \text{ (median adjustment)} \cdot \widetilde{MR}$$

### Method 4: The Natural Tolerance / Distribution Area Method
When the underlying population distribution fails normality testing (e.g., an exponential distribution), standard sigma multipliers become invalid. Limits must instead be mapped directly to the tail probabilities matching the standard control chart alpha risk ($\alpha = 0.0027$, corresponding to $99.73\%$ coverage).

* **$UCL_X$** is set exactly to the $(1 - \frac{\alpha}{2}) = 0.99865$ percentile of the verified distribution.
* **$LCL_X$** is set exactly to the $\frac{\alpha}{2} = 0.00135$ percentile of the verified distribution.

---

## 4. Capability Indices vs. Performance Measures

Evaluating an $X$ and $MR$ architecture requires calculating two fundamentally distinct categories of process variation: short-term (inherent) variation and long-term (total) variation. 

### 4.1 Short-Term Inherent Variance ($\hat{\sigma}_{ST}$)
> ### ⚠️ Mandatory Operational Prerequisite
> The calculation of short-term inherent variance ($\hat{\sigma}_{ST}$) and Potential Process Capability ($C_p$) **is strictly valid only if the process is in a state of statistical control**. The baseline $X$ and $MR$ charts must be audited and verified free of special-cause variation (outside-of-limits points or valid run-rule violations on the $X$ chart). If the process is unstable or out of control, the process is unpredictable, $\hat{\sigma}_{ST}$ becomes an unstable estimator, and calculating $C_p$ is a mathematical error.

Estimated strictly from the moving range chart *after* verifying statistical control, this filters out long-term trends, cycles, or mean shifts to isolate the fundamental, intrinsic capability of the machinery or chemical system:

$$\hat{\sigma}_{ST} = \frac{\overline{MR}}{d_2}$$

Where $d_2 = 1.12838$ for a standard moving range span of $n=2$.

### 4.2 Long-Term Total Variance ($\hat{\sigma}_{LT}$)
Calculated using the standard sample standard deviation ($s$) across all individual points, this captures **all** historical sources of variation that occurred over time. This includes both common-cause white noise and any uncorrected special causes, tool wear, or operator shifts. Unlike $\hat{\sigma}_{ST}$, this metric can always be calculated regardless of process stability:

$$\hat{\sigma}_{LT} = s = \sqrt{\frac{\sum_{t=1}^{k}(X_t - \bar{X})^2}{k-1}}$$

### 4.3 Matrix Formulations for $C_p$ and $P_p$

$$\begin{array}{c|c}
\textbf{Potential Process Capability } (C_p) & \textbf{Process Performance Measure } (P_p) \\
\hline \\
\text{"Can the process meet specifications under ideal, } & \text{"What did the process actually deliver to the } \\
\text{perfectly stable operating conditions?"} & \text{customer over a historical period?"} \\
\hline \\
C_p = \frac{USL - LSL}{6\hat{\sigma}_{ST}} = \frac{USL - LSL}{6\left(\frac{\overline{MR}}{d_2}\right)} & P_p = \frac{USL - LSL}{6\hat{\sigma}_{LT}} = \frac{USL - LSL}{6s} \\ \\
\hline
\textbf{Condition:} \text{Strictly requires Statistical Control.} & \textbf{Condition:} \text{Valid in any process state.} \\
\end{array}$$



---

### 4.4 Interpreting the Capability Diagnostic "Gap"

In industrial data science workflows, $C_p$ and $P_p$ must be evaluated side-by-side to determine the root engineering cause of poor quality:

* **Scenario A: $C_p > 1.0$ but $P_p \ll C_p$ (The Stability Problem)**
  * *Diagnostic:* The machine possesses the inherent precision to hit the customer's limits ($C_p$ is high), but the actual execution over time is poor ($P_p$ is low). This mathematical gap explicitly signals that the process **lacks statistical control**. 
  * *Engineering Action:* Do not buy new machinery. Focus on operational controls: stabilize standard operating procedures (SOPs), eliminate shift-to-shift setup variation, or isolate environmental disturbances.

* **Scenario B: $C_p \approx P_p$ but both are $< 1.0$ (The Systemic Capability Problem)**
  * *Diagnostic:* The process is running in excellent statistical control, meaning it is highly stable and predictable over time ($P_p$ matches $C_p$). However, the machine's natural, internal physical footprint ($6\hat{\sigma}_{ST}$) is wider than the customer's allowable service limits ($USL - LSL$). This mirrors the **Chrome Plating Case Study** ($C_p = 0.874$, $P_p = 0.731$).
  * *Engineering Action:* Standard control-chart monitoring will not solve this problem. The process will systematically produce scrap until you physically modify, upgrade, or replace the machinery to compress its baseline common-cause variation.






## 4. Capability Indices vs. Performance Measures

Evaluating an $X$ and $MR$ architecture requires calculating two distinct categories of variation: short-term (inherent) variation and long-term (total) variation.

### 4.1 Short-Term Inherent Variance ($\hat{\sigma}_{ST}$)
Estimated strictly from the moving range chart, this filters out long-term trends or mean shifts to isolate the fundamental, intrinsic capability of the system:

$$\hat{\sigma}_{ST} = \frac{\overline{MR}}{d_2}$$

### 4.2 Long-Term Total Variance ($\hat{\sigma}_{LT}$)
Calculated using the standard sample standard deviation ($s$) across all individual points, this captures all historical sources of variation, including special causes, drifts, and shifts:

$$\hat{\sigma}_{LT} = s = \sqrt{\frac{\sum_{t=1}^{k}(X_t - \overline{X})^2}{k-1}}$$

### 4.3 Matrix Formulations for $C_p$ and $P_p$

$$\begin{array}{c|c}
\textbf{Potential Process Capability } (C_p) & \textbf{Process Performance Measure } (P_p) \\
\hline \\
C_p = \frac{USL - LSL}{6\hat{\sigma}_{ST}} = \frac{USL - LSL}{6\left(\frac{\overline{MR}}{d_2}\right)} & P_p = \frac{USL - LSL}{6\hat{\sigma}_{LT}} = \frac{USL - LSL}{6s} \\ \\
\hline
\end{array}$$

> **Tutor Insight:** The numerical delta between $C_p$ and $P_p$ serves as a mathematical diagnostic tool. If $P_p \ll C_p$, it indicates that the process is highly unstable and penalised by severe special-cause shifts over time. If $C_p = P_p$, the process is in perfect statistical control, meaning total variation consists entirely of inherent white noise. If $C_p < 1.0$, the process is fundamentally incapable of meeting engineering tolerances, even if all special causes are eliminated; the physical system itself must be re-engineered to reduce inherent variation.

---

## 5. Advanced Variations: Setup-Dominant vs. Machine-Dominant Systems

Standard variables charts break down completely when a process exhibits stratified, multi-layered variation. The $X$ and $MR$ framework can be adapted to isolate these distinct operational layers.

### 5.1 Setup-Dominant Processes (Hierarchical Cascading)
In setup-dominant environments (e.g., tool adjustments or production run changeovers), the variation *within* a specific run ($\sigma_{\text{within}}$) is extremely small, but the variation *between* subsequent setups ($\sigma_{\text{between}}$) is quite large due to minor setting variations.

* **The Pathology:** A standard $\overline{X}$ chart calculates limits using within-run ranges. This creates compressed, narrow control limits. Consequently, normal, expected setup changes constantly fall outside the limits, generating a false out-of-control diagnostic pattern.
* **The Solution (Three-Chart Architecture):** 1. Aggregate the within-run measurements into subgroup means ($\overline{X}$) using `aggregate()`.
  2. Plot these group means as **individual points** on an $X$ and $MR$ chart to monitor setup-to-setup targeting stability.
  3. Deploy a separate standard Range ($R$) chart to monitor stability *within* each run.

### 5.2 Machine-Dominant / Multi-Stream Processes (The "Hugging" Trap)
When a machine operates multiple streams simultaneously (e.g., a six-spindle molding or cutting machine), each stream has its own independent target mean but shares a common standard deviation.

* **The Pathology:** If an operator constructs a subgroup by taking one sample from each of the six spindles simultaneously ($n=6$), the subgroup range ($R$) captures the large targeting differences *between the spindles*. This inflates $\overline{R}$, widening the control limits on the $\overline{X}$ chart. The plotted points then cluster tightly around the centerline, a phenomenon known as **"hugging the centerline."** This strips the chart of its diagnostic utility and masks out-of-control conditions on individual streams.
* **The Solution (Multi-Stream Architecture):**
  1. Generate an overall macro-level $X$ and $MR$ chart using the extracted parameter means to monitor long-term run-to-run variation.
  2. Generate a macro-level $X$ and $MR$ chart of the parameter ranges to ensure the spread between streams remains stable.
  3. Transpose the data frame using `transform.dependent.format.to.independent.format()` and deploy **six distinct, dedicated $X$ and $MR$ charts**—one for each individual spindle stream—ensuring localized aberrations are detected instantly.

### 5.3 Diagnostic Fingerprint via Random Effects ANOVA
To determine whether a process is setup-dominant or machine-dominant before deploying these advanced architectures, execute a Random Effects ANOVA using the `aov()` command, treating the subgrouping factor as a random effect:

$$F = \frac{\text{MS}_{\text{Between Groups}}}{\text{MS}_{\text{Within Groups}}}$$

$$\begin{array}{l|l|l}
\textbf{Process State} & \textbf{F-Ratio Signature} & \textbf{Chart Boundary Pathology} \\
\hline
\text{Setup-Dominant} & \text{Extremely Large } F \text{ Ratio} & \text{Limits too narrow; false alarms} \\
\text{Machine-Dominant (Multi-Stream)} & \text{Atypically Low } F \text{ Ratio } (F < 1) & \text{Limits inflated; hugging centerline} \\
\end{array}$$