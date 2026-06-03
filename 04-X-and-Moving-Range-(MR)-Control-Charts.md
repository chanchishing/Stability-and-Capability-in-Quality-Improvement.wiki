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

## 4. Capability Indices vs. Performance Measures

Evaluating an $X$ and $MR$ architecture requires calculating two fundamentally distinct categories of process variation: short-term (inherent) variation and long-term (total) variation. 

### 4.1 Short-Term Inherent Variance ($\hat{\sigma}_{ST}$)

> ### ⚠️ Mandatory Operational Prerequisite
> The calculation of short-term inherent variance ($\hat{\sigma}_{ST}$) and Potential Process Capability ($C_p$) **is strictly valid only if the process is in a state of statistical control**. The baseline $X$ and $MR$ charts must be audited and verified free of special-cause variation (outside-of-limits points or valid run-rule violations on the $X$ chart). If the process is unstable or out of control, the process is unpredictable, $\hat{\sigma}{ST}$ becomes an unstable estimator, and calculating $C_p$ is a mathematical error.

Estimated strictly from the moving range chart *after* verifying statistical control, this filters out long-term trends, cycles, or mean shifts to isolate the fundamental, intrinsic capability of the machinery or chemical system:

$$\hat{\sigma}_{ST} = \frac{\overline{MR}}{d_2}$$

Where $d_2 = 1.12838$ for a standard moving range span of $n=2$.

### 4.2 Long-Term Total Variance ($\hat{\sigma}_{LT}$)
Calculated using the standard sample standard deviation ($s$) across all individual points, this captures **all** historical sources of variation that occurred over time. This includes both common-cause white noise and any uncorrected special causes, tool wear, or operator shifts. Unlike $\hat{\sigma}_{ST}$, this metric can always be calculated regardless of process stability:

$$\hat{\sigma}_{LT} = s = \sqrt{\frac{\sum_{t=1}^{k}(X_t - \overline{X})^2}{k-1}}$$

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

### 4.4 Interpreting the Capability Diagnostic "Gap"

In industrial data science workflows, $C_p$ and $P_p$ must be evaluated side-by-side to determine the root engineering cause of poor quality:

* **Scenario A: $C_p > 1.0$ but $P_p \ll C_p$ (The Stability Problem)**
  * *Diagnostic:* The machine possesses the inherent precision to hit the customer's limits ($C_p$ is high), but the actual execution over time is poor ($P_p$ is low). This mathematical gap explicitly signals that the process **lacks statistical control**. 
  * *Engineering Action:* Do not buy new machinery. Focus on operational controls: stabilize standard operating procedures (SOPs), eliminate shift-to-shift setup variation, or isolate environmental disturbances.

* **Scenario B: $C_p \approx P_p$ but both are $< 1.0$ (The Systemic Capability Problem)**
  * *Diagnostic:* The process is running in excellent statistical control, meaning it is highly stable and predictable over time ($P_p$ matches $C_p$). However, the machine's natural, internal physical footprint ($6\hat{\sigma}_{ST}$) is wider than the customer's allowable service limits ($USL - LSL$). This mirrors the **Chrome Plating Case Study** ($C_p = 0.874$, $P_p = 0.731$).
  * *Engineering Action:* Standard control-chart monitoring will not solve this problem. The process will systematically produce scrap until you physically modify, upgrade, or replace the machinery to compress its baseline common-cause variation.

## 5. Advanced Variations: Setup-Dominant vs. Machine-Dominant Systems

Standard variables charts break down completely when a process exhibits stratified, multi-layered variation. The $X$ and $MR$ framework can be adapted to isolate these distinct operational layers.

### 5.1 Setup-Dominant Processes (Hierarchical Cascading Architecture)

In a setup-dominant production environment (e.g., an automated injection molding press manufacturing smartphone cases, or a CNC milling operation), process variation is structurally split into two completely independent layers:

1. **Within-Run Variation ($\sigma_{\text{within}}$):** The piece-to-piece variation occurring *during* an active production run. Because the machine's internal parameters (temperature, pressure, feed rate) stay highly consistent mid-run, this variation is exceptionally small.
2. **Between-Setup Variation ($\sigma_{\text{between}}$):** The variation introduced every time production is halted for a changeover (e.g., a technician unbolts a steel mold, swaps a die, or updates machine settings). Due to physical limitations in human setup replication, each tool change introduces a minor target mean shift.

#### The Boundary Pathology: The "Tight Limit Trap"
If an engineer attempts to monitor this environment using a standard $\overline{X}$ and $R$ chart by sampling back-to-back parts within a run:
* The subgroup range ($R$) only captures the tiny **within-run** variation.
* The average range ($\overline{R}$) becomes artificially compressed.
* Because the control chart calculates its boundaries using $\overline{R}$ ($\overline{X} \pm A_2\overline{R}$), **the control limits on the $\overline{X}$ chart become incredibly tight.**
* When a normal, perfectly safe setup change occurs, the minor mean shift will routinely shoot past these tight boundaries. The chart will generate systemic **Type I errors (False Alarms)**, screaming that the process is out of control when the parts are actually well within engineering specifications.

#### The Solution: The Three-Chart Hierarchical Architecture
To decouple these two distinct layers of variance and eliminate false changeover alarms, the data must be mathematically aggregated and split across three distinct control charts. 

First, collapse the raw piece-to-piece measurements from each setup run into a single subgroup average ($\overline{X}$) using data aggregation commands (e.g., R's `aggregate()`). Then, deploy the following dashboard layout:

```text
# ====================================================================
THE SETUP TRACKING TIER (Monitors Technician Changeovers)

Chart 1: [ Individuals (X) Chart of the Setup Means ]
Chart 2: [ Moving Range (MR) Chart of the Setup Means ]

# ====================================================================
THE RUN TRACKING TIER (Monitors Inherent Machine Run-Time)

Chart 3: [ Standard Within-Setup Range (R) Chart ]
```

##### Chart 1: The Individuals Chart of the Averages ($X_{\overline{X}}$)
* **Plotted Statistic:** The calculated mathematical average ($\overline{X}$) of each separate setup run, treated as a single individual data point ($n=1$).
* **Limit Derivation:** Control limits are calculated from the Moving Range of these setup averages ($MR_{\overline{X}}$). This forces the limits to widen appropriately to accommodate natural setup changeover variation.
* **Engineering Objective:** Monitors **Setup-to-Setup Targeting**. It answers: *"Are our technicians executing tool changeovers consistently, or are our setup targets drifting too far apart over time?"*

##### Chart 2: The Moving Range Chart of the Averages ($MR_{\overline{X}}$)
* **Plotted Statistic:** The absolute sequential difference between the mean of the current setup and the mean of the preceding setup ($|\overline{X}\_t - \overline{X}_{t-1}|$).

* **Engineering Objective:** Monitors **Setup Shift Consistency**. It answers: *"Is the step-change variation between sequential changeovers stable, or did a technician introduce an erratic, destabilizing adjustment during the last setup?"*

##### Chart 3: The Standard Within-Setup Range Chart ($R$)
* **Plotted Statistic:** The traditional range ($X_{\text{max}} - X_{\text{min}}$) computed strictly from individual parts sampled *inside* a single operational run.
* **Engineering Objective:** Monitors **Inherent Machine Stability**. It answers: *"Once a setup is locked in, is the machine remaining stable during the run, or is it suffering from mid-run physical degradation, component wear, or heat spikes?"*


#### Operational Diagnosis Cheat Sheet

By decoupling the data into this specific three-chart matrix, engineers can immediately isolate root causes based on which chart generates a signal:

* **Alarm on Chart 1 or Chart 2 Only:** The machine run is stable, but a setup technician failed to calibrate the tool changeover properly. 
  * *Action:* Halt operations and recalibrate the setup parameters. 
* **Alarm on Chart 3 Only:** The setup changeover was executed perfectly, but the machine itself is physically breaking down or destabilizing mid-run.
  * *Action:* Check for loose components, mechanical wear, fluid leaks, or tool wear.


### 5.2 Multiple-Stream Processes with Differing Targets (Spindle-Dominant Variance)

When a machine-dominant process operates with multiple parallel streams running simultaneously (e.g., a molding or cutting block with 6 independent spindles), a distinct statistical pathology occurs if each stream is set to a slightly different target mean, even if they share an identical standard deviation.

#### 1. The Boundary Pathology: "Hugging the Centerline"
If an engineer attempts to monitor this environment by treating the 6 spindles as a single subgroup ($n=6$) on a standard $\bar{X}$ and $R$ chart:
* The subgroup range ($R$) does not measure pure random noise; instead, it captures the permanent, structural distance between the highest-targeted spindle and the lowest-targeted spindle.
* This structurally inflates the average range ($\overline{MR}$), driving the control limits to become exceptionally wide.
* Because the limits are artificially bloated by these fixed spindle-to-spindle offsets, the true run-to-run variation appears minuscule by comparison. Consequently, the plotted points compress tightly and **hug the centerline**, rendering the chart completely blind to individual stream failures.



#### 2. Distribution Diagnostics
To prove this pathology exists before building charts, run an initial data analysis:
* **The Global Dataset:** Running a global histogram or normality test on all combined spindle data will show a **multimodal distribution** that fails kurtosis testing. It is non-normal because it aggregates distinct process streams.
* **The Isolated Streams:** Running a within-stream diagnostic shows that each individual spindle’s data is perfectly **normally distributed** around its own isolated target.



#### 3. The Multi-Chart Resolution Architecture
To maintain full visibility over the process without losing the ability to catch an out-of-control condition on a single spindle, you must deploy a multi-tiered dashboard consisting of an overall summary model paired with individual stream trackers.

#### 4. Statistical Diagnostics: The ANOVA Indicator
When within-run output variation (due to fixed spindle targets) is structurally larger than the between-run average variation, running a **Random Effects ANOVA** on the dataset will yield **characteristically low $F$-ratios**. This low $F$-ratio mathematically flags that your subgrouping strategy is masking structural internal offsets, confirming that the multi-chart individuals approach is required.

---

#### 5. Operational Diagnosis Cheat Sheet

By decoupling the data into this specific multi-chart matrix, engineers can immediately isolate root causes based on which chart generates a signal:

* **Alarm on Chart 1 or Chart 2 Only:** The global run metrics or overall within-run variability are unstable, pointing to macro environmental or raw material input shifts.
* **Alarm on Charts 3 through 8:** A specific, isolated spindle stream has failed or drifted off its target.
  * *Action:* Halt operations immediately and service only the flagged spindle head.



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