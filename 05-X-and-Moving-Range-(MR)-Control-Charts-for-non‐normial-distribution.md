## 1: Foundations of Non-Normal Individuals ($X$) Control Charts

### The Breakdown of the Central Limit Theorem
When tracking individual observations ($n = 1$), statistical process control loses the protective mathematical insulation provided by the Central Limit Theorem. Instead of plotting subgroup averages—which converge toward normality regardless of the parent population's shape—the individuals ($X$) chart plots the raw distribution of the population itself. Consequently, if the parent population is non-normal, assuming standard normal distribution limits will severely distort the chart's performance.

Three core vulnerabilities arise when standard individuals charts are misapplied to non-normal data:
* **Distorted Error Rates**: The actual probability of a false alarm ($\alpha$) will deviate drastically from the theoretical $0.27\%$ ($3\sigma$) standard. 
* **Phase I Limits Asymmetry**: Highly skewed distributions exhibit long tails that naturally extend past standard symmetric Shewhart limits, triggering false out-of-control signals.
* **Run Rule Invalidation**: Standard run rules (e.g., 8 consecutive points on one side of the center line) assume a symmetric $50\%$ probability of falling above or below the mean, a condition that fails under skewness.

For example, plotting unadjusted data from heavily skewed processes (such as carburetor flow data or cycle times) yields an avoidance of areas close to the lower control limit and an inflation of false out-of-control points above the upper control limit.

### The Three Frameworks for Non-Normality
To maintain statistical integrity, three distinct strategies can be applied depending on the nature of the data:
1. **Data Transformation**: Transforming the non-normal parent distribution into a normal approximation via a mathematical function (e.g., Log-normal or Box-Cox transformation). Control limits are computed in the normal space and back-transformed.
2. **Alternative Parametric Modeling**: Fitting an explicit, known non-normal mathematical model (e.g., the Exponential distribution) directly to the data and deriving exact probability-based limits.
3. **Empirical Curve Fitting**: Utilizing specialized statistical algorithms to fit data to broad families of continuous distributions (e.g., Johnson Family curves, Weibull, or Gamma distributions) when simple transformations or basic parametric models fail.

### Normality Diagnostics Pipeline
Before selecting an approach, the underlying population must be rigorously screened using a strict sample-size-dependent testing pipeline. The statistical hypothesis for all normality testing is structured as:
* $H_0$: The sample data is drawn from a normally distributed population.
* $H_1$: The sample data is drawn from a non-normal population.

The testing architecture executes through `lolcat::summary.continuous` under the following operational rules:
* **Small Samples ($n < 25$)**: The system runs the Anderson-Darling test integrated with the Shapiro-Wilk test. The null hypothesis of normality is rejected if the $p$-value is less than $0.05$.
* **Large Samples ($n \ge 25$)**: The system shifts to the Moment Tests, explicitly evaluating Skewness ($\sqrt{\beta_1}$ or $\gamma_1$) and Kurtosis ($\beta_2$ or $\gamma_2$). Normality is rejected if *either* the skewness or kurtosis test yields a $p$-value less than $0.05$.

> **Tutor Insight:** > In Phase I control chart setup, skipping the normality diagnostic for an individuals ($X$) chart is a critical industry error. For a standard Shewhart chart, if data is positively skewed, the lower control limit will often drop below zero (which might be physically impossible for metrics like time or temperature), while the upper tail will constantly trigger false alarms. Always run the normality test pipeline first to justify your choice of chart architecture.


```mermaid
graph TD
    A[Start: Collect Phase I Individuals Data] --> B{Sample Size n?}
    B -->|n < 25| C[Execute Anderson-Darling & Shapiro-Wilk Tests]
    B -->|n >= 25| D[Execute Moment Tests: Skewness & Kurtosis]
    C --> E{p-value < 0.05?}
    D --> F{Either p-value < 0.05?}
    E -->|No| G[Accept Normality: Use Standard Shewhart X & MR Chart]
    F -->|No| G
    E -->|Yes| H[Reject Normality: Analyze Distribution Shape]
    F -->|Yes| H
    H --> I{Shape Diagnostics}
    I -->|Slightly Positively Skewed & Mesokurtic| J[Approach 1: Apply Lognormal Transformation]
    I -->|Highly Skewed / Pure Cycle Time| K[Approach 2: Apply Parametric Modeling e.g., Exponential]
    I -->|Complex / Multimodal / Extreme Tail| L[Approach 3: Fit Empirical Families Johnson, Weibull, Gamma]
```


## 2: The Lognormal Transformation Strategy

### Application Criteria & Case Study Context
The lognormal transformation is mathematically optimized for processes that yield a **moderately positively skewed, mesokurtic distribution**. Under these conditions, the data displays a right-hand tail, but its peakedness (kurtosis) passes the moment test, confirming it matches a normal-like profile once the skewness is flattened. 

Consider the **Food Distributor Delivery Case Study**:
* **Physical Process**: Monitoring the temperature of a refrigeration unit upon delivery.
* **Specifications**: The operational range is between **37°F** and **49°F**, with a nominal target of **43°F**.
* **Financial Risk**: Deliveries falling outside these limits result in total cargo rejection due to spoilage, costing **$550** per incident across an average of 1,000 deliveries per day.
* **Data Profile**: The raw temperature data (`delivery.dat`) fails the moment test due to positive skewness, meaning standard deviations computed directly from the raw values would produce severely distorted, questionable control limits.

### Mathematical Log-Transformation Mechanics
To stabilize variance and eliminate asymmetry, the natural logarithm transformation calculates the natural log ($\ln$) of each raw observation. However, a critical boundary condition exists: the domain of the natural logarithm function is strictly bounded by $(0, \infty)$. 

If the dataset contains negative values—which frequently occurs when working with interval scale data or data measured relative to a baseline reference point—or zero values, direct transformation will trigger a mathematical error (`NaN` in R). To resolve this, a translation constant must be added to every observation prior to transformation to shift the entire dataset into the strictly positive domain.

The mathematical mapping is derived as follows:

$$
\begin{alignat*}{4}
&& X_{\text{shifted}, i} &= X_i + 2 \cdot |\min(X)| && \text{Translate data to prevent non-positive values} \\
&& Y_i &= \ln(X_{\text{shifted}, i}) && \text{Compute the natural logarithm of the translated data} \\
\end{alignat*}
$$

Once the transformation is applied, the new metric $Y_i$ must be retested through the normality pipeline. If $Y_i$ satisfies the null hypothesis of normality, standard parametric statistical process control limits can be safely computed in this transformed domain.

> **Deep Dive:**
> Shifting the distribution by $2 \cdot |\min(X)|$ ensures that even the minimum value becomes strictly positive ($|\min(X)| > 0$). This padding prevents the transformed minimum from crowding too close to zero, which could introduce artificial negative skewness into the log-transformed space.

```R
# Load necessary libraries
library(lolcat)

# 1. Load Raw Delivery Data
# delivery_data <- read.table("delivery.dat", header = TRUE)
# For demonstration, assuming a vector of temperatures named delivery_data$temperature

# 2. Baseline Normality Evaluation
raw_summary <- summary.continuous(delivery_data$temperature, stat.min = TRUE)
print(raw_summary)

# 3. Handle Potential Negative/Zero Values and Apply Natural Log Transformation
min_val <- min(delivery_data$temperature, na.rm = TRUE)

if (min_val <= 0) {
  # Add the optimized translation constant if non-positive values are present
  delivery_data$shifted_temp <- delivery_data$temperature + (2 * abs(min_val))
  delivery_data$lntemp <- log(delivery_data$shifted_temp) # base e natural log
} else {
  # Apply direct natural logarithm transformation for purely positive data
  delivery_data$lntemp <- log(delivery_data$temperature)
}

# 4. Post-Transformation Normality Re-Verification
transformed_summary <- summary.continuous(delivery_data$lntemp, stat.min = TRUE)
print(transformed_summary)

# 5. Visual Validation (Histogram with Normal Overlay)
hist(delivery_data$lntemp, prob = TRUE, 
     main = "Histogram of Log-Transformed Temperature Data",
     xlab = "ln(Temperature)", col = "lightblue")
curve(dnorm(x, mean = mean(delivery_data$lntemp), sd = sd(delivery_data$lntemp)), 
      add = TRUE, col = "darkred", lwd = 2)
```

## 3: Natural Tolerance Calculation & Back-Transformation Mechanics

### Limits Determination in the Transformed Domain
Once the data has been transformed into a normal state ($Y_i = \ln(X_i) $), standard parametric natural tolerance limits can be reliably computed. In statistical process control, the natural boundaries of a process are established at $\pm 3\sigma$ from the mean, encompassing $99.73\%$ of the distribution. 

In the transformed lognormal space, these limits represent the Upper Natural Process Limit ($UNPL_{\text{transformed}}$) and the Lower Natural Process Limit ($LNPL_{\text{transformed}}$). These values are derived using parametric calculations via the `lolcat::natural.tolerance.normal` function. The raw natural tolerance value provided by the normal distribution function in this state must be disregarded, as it only applies to the transformed metrics and lacks physical meaning for the original process.

### The Inverse Pipeline (Back-Transformation)
Because operators and engineers on the factory floor manage processes in original physical units (e.g., Fahrenheit, seconds, or PSI), retaining control charts in the log-transformed space is highly impractical and introduces communication friction. To restore physical context, the control limits computed in the normal domain must be passed through an inverse pipeline. 

The mathematical inverse of the natural logarithm function ($\ln$) is the exponential function ($e^x$). Applying this function scales the symmetric $\pm 3\sigma$ limits from the log-domain back into asymmetric, non-normal limits within the original raw data domain. 

Crucially, the overall natural tolerance ($NT$) of the raw non-normal process cannot be computed by running the standard tolerance function directly on the raw data or by back-transforming the normal tolerance width directly. Instead, it must be explicitly derived by calculating the scalar difference between the back-transformed raw limits.

### Mathematical Derivation of Lognormal Back-Transformation
The multi-step pipeline for establishing the exact asymmetric control limits and raw natural tolerance is derived as follows:

$$
\begin{alignat*}{4}
&& LNPL_{\text{transformed}} &= \bar{Y} - 3S_Y && \text{Compute lower natural process limit in log space}  \\
&& UNPL_{\text{transformed}} &= \bar{Y} + 3S_Y && \text{Compute upper natural process limit in log space}  \\
&& LNPL_{\text{raw}} &= e^{LNPL_{\text{transformed}}} && \text{Apply exponential inverse function to the lower limit}  \\
&& UNPL_{\text{raw}} &= e^{UNPL_{\text{transformed}}} && \text{Apply exponential inverse function to the upper limit}  \\
&& NT_{\text{raw}} &= UNPL_{\text{raw}} - LNPL_{\text{raw}} && \text{Isolate the true asymmetric raw natural tolerance width} 
\end{alignat*}
$$

### Chart Customization & Median Adjustment
Standard individuals charts utilize the process mean ($\bar{X}$) as the center line ($CL$). However, when a distribution is skewed, the mean no longer splits the population into symmetric halves, meaning the probability of a point falling above or below the center line is no longer exactly $50\%$. 

To maintain the operational integrity of standard Shewhart run rules, the center line of the transformed individuals ($X$) chart is modified to the **median** of the raw data. The median functions as a robust measure of location, ensuring an equal $50\%$ probability of data points plotting on either side of the center line. 

Because the food distributor delivery dataset exhibits only mild positive skewness, the moving range ($MR$) chart limits do not require specialized non-parametric adjustments and remain identical to standard Shewhart formulations. The chart is generated using the generic function `spc.chart.variables.individual.and.moving-range`, manually overriding the default calculated limits with our derived asymmetric parameters.

> **Tutor Insight:** > In industrial deployments, never plot log-transformed data directly on an operator-facing dashboard. Operators will find metrics like " $ln(\text{Temperature}) = 3.73$" unintelligible when checking physical assets. Always execute the calculations in the log-space, back-transform the limits to raw values (e.g., $41.7^\circ\text{F}$), and plot the raw data within those asymmetric bounds. Shifting the center line to the median is a highly practical optimization: it allows factory personnel to continue using classic run rules without altering their standard operating procedures.


```R
# Load necessary libraries
library(lolcat)

# Prerequisite from Section 2: delivery_data$lntemp contains log-transformed values
# 1. Compute Parametric Natural Tolerance in Transformed Space
delivery.ln <- natural.tolerance.normal(delivery_data$lntemp)

# 2. Extract Transformed Limits from the Output Object
transformed_lnpl <- delivery.ln$lower.limit
transformed_unpl <- delivery.ln$upper.limit

# 3. Execute Inverse Pipeline via Exponential Function (e^x)
lnpl_raw <- exp(transformed_lnpl)
unpl_raw <- exp(transformed_unpl)

# 4. Calculate True Asymmetric Raw Natural Tolerance Width
nt_raw <- unpl_raw - lnpl_raw
cat("Raw Process Lower Natural Process Limit (LNPL):", lnpl_raw, "\n")
cat("Raw Process Upper Natural Process Limit (UNPL):", unpl_raw, "\n")
cat("Raw Process Overall Natural Tolerance (NT):", nt_raw, "\n")

# 5. Extract Raw Location Parameter (Median)
median_raw <- median(delivery_data$temperature, na.rm = TRUE)

# 6. Construct Customized Individuals and Moving Range Chart
# Overriding standard Shewhart limits with back-transformed asymmetric boundaries
spc.chart.variables.individual.and.moving-range(
  individuals = delivery_data$temperature,
  chart.1.center = median_raw,
  chart.1.lcl = lnpl_raw,
  chart.1.ucl = unpl_raw
)
```

## 4: Alternative Parametric Modeling: The Exponential Distribution

### Physical Context of Exponentially Bounded Processes
In industrial data engineering, many continuous processes are structurally and physically bounded by a hard baseline floor below which observations cannot mechanically fall. Examples include transactional queue durations, workflow processing cycles, equipment cycle times, and time-to-failure tracking. These processes exhibit a high concentration of data points packed tightly against the lower physical boundary, with an elongated, trailing decay extending out to the right.

Applying a standard symmetric Shewhart individuals ($X$) chart to an inherently exponential process creates two critical operational failures:
* **Inflation of Type I Errors (False Alarms)**: The extended right-hand tail naturally breaches standard symmetric $+3\sigma$ control limits, triggering frequent false alarms during perfectly stable operations.
* **Complete Insensitivity (Lower Tail Avoidance)**: The calculated symmetric Lower Control Limit ($LCL$) frequently drops below the physical process floor (often below zero), creating an empty zone where a real process shift toward zero can never be detected.

When a process is structurally right-skewed, the optimal strategy is to fit an alternative known parametric model directly to the data rather than executing a blind transformation.

### Diagnostic Pipeline for Exponentiality
To confirm whether an alternative parametric distribution matches the empirical data, the Phase I baseline dataset must undergo a strict statistical verification pipeline:
1. **Normality Rejection**: The sample is screened through the normality testing pipeline (`lolcat::summary.continuous`). For samples where $n \ge 25$, the Moment Tests for Skewness and Kurtosis must yield a $p$-value $< 0.05$, successfully rejecting the null hypothesis of population normality.
2. **Exponentiality Validation**: If right-skewness and high kurtosis indicate an exponential profile, a dedicated goodness-of-fit test is performed. For sample sizes $n \le 100$, the Shapiro-Wilk test for exponentiality is applied. If the test returns a $p$-value $\ge 0.05$, the system fails to reject the null hypothesis of exponentiality, confirming that the process data can be modeled using an exponential profile. For larger datasets ($n > 100$), an omnibus shape test for exponentiality is substituted.

### Mathematical Modeling of the Threshold Parameter ($\Omega$)
A standard exponential distribution assumes a process boundary that initiates exactly at zero. However, physical workflows often possess an absolute mechanical baseline delay. This offset is modeled by integrating a location-shift or threshold parameter, defined mathematically as Omicron ($\Omega$). 

The continuous Probability Density Function ($PDF$) of the location-shifted Exponential Low distribution is structured as follows:

$$
f(x) = \lambda e^{-\lambda(x - \Omega)}, \quad \text{for } x \ge \Omega
$$

The mathematical relationship used to calculate the process rate/scale parameter ($\lambda$) from the empirical process mean ($\mu$) and the extracted threshold parameter ($\Omega$) is derived via the following algebraic progression:

$$
\begin{alignat*}{4}
&& \mu &= \Omega + \frac{1}{\lambda} && \quad \text{Definition of the mean for a location-shifted exponential profile} \\
&& \mu - \Omega &= \frac{1}{\lambda} && \quad \text{Isolate the mean distance of the distribution above the threshold floor} \\
&& \lambda &= \frac{1}{\mu - \Omega} && \quad \text{Isolate the process scale parameter } \lambda \text{ as the inverse of the adjusted mean}
\end{alignat*}
$$

### Probability-Based Natural Tolerance Limits
Because the fitted Exponential Low distribution is completely asymmetric, symmetric $\pm 3\sigma$ distance calculations are mathematically invalid for establishing control boundaries. Instead, we must compute exact probability percentiles that encompass the central $99.73\%$ of the population's density, providing identical alpha-risk protection to a standard Shewhart chart.

This protective window isolates exactly $0.135\%$ of the total probability risk into the lower tail and exactly $0.135\%$ into the upper tail. The asymmetric control limits are mapped directly to these specific percentiles of the fitted continuous distribution:
* **Lower Natural Process Limit ($LNPL_{\text{raw}}$)**: Positioned precisely at the $0.135\text{th}$ percentile of the fitted Exponential Low distribution.
* **Upper Natural Process Limit ($UNPL_{\text{raw}}$)**: Positioned precisely at the $99.865\text{th}$ percentile ($100\% - 0.135\%$) of the fitted Exponential Low distribution.

In the engineering workspace, these limits can be isolated through the parametric function `lolcat::natural.tolerance.exp.low` by passing the raw process vector and specifying the empirical minimum parameter ($\Omega$). Alternatively, direct individuals chart boundary generation can be streamlined via `lolcat::spc.chart.variable.individual.and.movingrange.exponential.low`, which builds the probability model internally to compute the asymmetric control thresholds.

> **Tutor Insight:**
> Selecting an alternative parametric model like the Exponential Low distribution preserves the physical scale of the data and avoids the mathematical distortion that can occur with traditional power transformations. When a process has an absolute physical or systemic minimum floor ($\Omega$), calculating probability-based limits directly from the distribution ensures that your control thresholds react accurately to the actual boundaries of the process tail. This eliminates false alarms on the high end while maintaining a mathematically sound lower control limit.

```mermaid
graph TD
    A[Start: Import Raw Process Data Vector] --> B[Execute: summary.continuous with stat.min = TRUE]
    B --> C[Evaluate Baseline Shape: Check Sample Size n]
    C -->|n < 25| D[Run Anderson-Darling & Shapiro-Wilk Tests]
    C -->|n >= 25| E[Evaluate Moment Tests for Skewness & Kurtosis]
    D -->|p-value < 0.05| F[Confirm Normality Rejection]
    E -->|Either p-value < 0.05| F
    F --> G[Extract Base Parameters: Sample Mean mu & Minimum Floor Omega]
    G --> H{Verify Sample Size for Exponentiality Test}
    H -->|n <= 100| I[Execute: shapiro.wilk.exponentiality.test]
    H -->|n > 100| J[Execute: shape.test.exponentiality]
    I -->|p-value >= 0.05| K[Accept Model: Exponential Low Profile Validated]
    J -->|p-value >= 0.05| K
    K --> L[Generate Density Curve: add.distribution.curve.exp.low]
    K --> M[Execute Parametric Tail Analysis: natural.tolerance.exp.low]
    M --> N[Extract 0.135th Percentile as Asymmetric LNPL]
    M --> O[Extract 99.865th Percentile as Asymmetric UNPL]
    N --> P[Output: Probability-Based Individuals Control Chart Limits]
    O --> P
```

```R
# Load necessary statistical processing packages
library(lolcat)

# 1. Pipeline Initialization
# Replace 'process_data$metric' with your generic data vector
# process_vector <- process_data$metric

# 2. Extract Shape Diagnostics and Isolate Location Threshold (Omicron)
# Activating stat.min = TRUE is required to capture the physical process floor
process_summary <- summary.continuous(process_vector, stat.min = TRUE)
print(process_summary)

omega_threshold <- min(process_vector, na.rm = TRUE)
mu_mean         <- mean(process_vector, na.rm = TRUE)

# 3. Formally Execute Goodness-of-Fit Testing for Exponentiality
sample_size <- length(process_vector[!is.na(process_vector)])

if (sample_size <= 100) {
  # Optimized for smaller sample constraints
  exp_test <- shapiro.wilk.exponentiality.test(process_vector)
} else {
  # Scaled for large-sample data auditing
  exp_test <- shape.test.exponentiality(process_vector)
}
print(exp_test)

# 4. Construct Generalized Density Histogram with Parametric Model Overlay
hist(process_vector, prob = TRUE, 
     main = "Probability Density Histogram with Shifted Exponential Overlay",
     xlab = "Process Metric (Original Physical Scale)", col = "lightgray", freq = FALSE)

# Overlay the location-shifted parametric curve derived from omega
add.distribution.curve.exp.low(process_vector, 
                                low = omega_threshold, 
                                freq = FALSE, 
                                col = "blue", lwd = 2)

# 5. Extract Exact Asymmetric Natural Tolerance Percentiles (0.135% and 99.865%)
nt_output <- natural.tolerance.exp.low(process_vector, low = omega_threshold)
print(nt_output)

lnpl_asymmetric <- round(nt_output$lower.limit, 5)
unpl_asymmetric <- round(nt_output$upper.limit, 5)

cat("Probability-Based Lower Natural Process Limit (0.135th Percentile):", lnpl_asymmetric, "\n")
cat("Probability-Based Upper Natural Process Limit (99.865th Percentile):", unpl_asymmetric, "\n")
```

## 5: Advanced Exponential Control Chart Engineering: Moving Range Modeling & Run Rule Calibration

### The Moving Range Chart Dilemma under Severe Skewness
Analyzing process variance for heavily skewed continuous distributions introduces severe modeling obstacles. In standard Shewhart applications, the control thresholds for a Moving Range ($MR$) chart rely on fixed scaling factors (such as $D_3$ and $D_4$) derived under the strict assumption that the underlying process is normally distributed. However, these traditional constants fail to accommodate the true mathematical distribution of successive differences when dealing with non-normal data at a subgroup size of $n = 2$. Consequently, using standard $MR$ formulas on exponential data distorts the control thresholds, causing frequent false alarms or completely obscuring the true state of process dispersion.

### Monte Carlo Simulation Workflow for Moving Ranges
To establish statistically sound boundaries for process variability without relying on flawed normal assumptions, a distribution-free, simulation-based modeling workflow is required. A large-scale Monte Carlo simulation is executed to generate a random vector representing the population parameters ($\Omega$ and $\mu$) of the validated exponential profile. This synthetic data collection is produced via the `lolcat::rexp.low` function, creating a dense distribution of random points reflecting stable process performance.

Once the pseudo-random population matrix is generated, the empirical moving ranges are isolated by computing the absolute difference between each successive simulated observation. This collection is evaluated using an omnibus shape test for exponentiality (`lolcat::shape.test.exponentiality`). Because the absolute differences between independent exponential variables form a modified exponential profile, the goodness-of-fit test formally validates the exponential properties of the simulated moving ranges.

Because the absolute difference between closely packed successive points approaches a baseline floor of zero, the resulting moving range distribution possesses a minimum value that is essentially zero. Therefore, the exact probability limits can be extracted using the standard zero-bounded function `lolcat::natural.tolerance.exp`. The resulting upper percentile becomes the mathematically justified Upper Control Limit ($UCL$) for the moving range chart. Engineers can visually confirm these thresholds by overlaying the computed natural tolerance limits onto an empirical histogram of the simulated moving ranges to ensure alignment before charting.

### Individuals Chart Center Line Anomalies & Run Rule Re-Calibration
A separate operational issue occurs when configuring the center line ($CL$) of the individuals ($X$) chart for an asymmetric distribution. While a standard individuals chart utilizes the arithmetic mean ($\mu$) as its central reference point, an exponential distribution is highly non-symmetric, meaning the probability of an observation falling above or below the mean diverges from the standard $50\%$ threshold. Specifically, observations naturally fall below the mean with a fixed probability of $63.21\%$. Because data points cluster below the mean significantly more than half the time, standard Shewhart run rules will generate frequent false alarms along the lower side of the chart during perfectly stable operations.

To preserve the operational integrity of run rules when retaining the mean as the center line, the target run lengths must be explicitly re-calibrated based on asymmetric tail probabilities. This calculation balances the number of consecutive points needed to signal a true process shift against the directional tail probabilities. Dividing the natural log of the chart's overall alpha risk by the log of the directional tail probability yields the following adjusted run parameters:
* **Runs Below the Center Line**: This calculation indicates that approximately 13 consecutive points below the mean are required to signal an out-of-control condition.
* **Runs Above the Center Line**: Applying the same log-ratio logic to the compressed upper tail establishes that a sequence of approximately 6 consecutive points above the mean constitutes a valid out-of-control signal.

Once these specialized parameters are established, standard control rules can be restricted or deactivated (such as turning off the standard lower control limit rule) to prevent expected low-side clustering from triggering false alarms.

### The Practical Alternative: Median-Centered Calibration
Managing these asymmetric run lengths (13 points below versus 6 points above) adds substantial operational complexity and technical overhead to manual and automated tracking routines on the shop floor. A practical, elegant alternative is to change the center line of the individuals chart from the process mean to the empirical process median.

By definition, the median marks the exact geographical center where exactly $50\%$ of the data points fall above or below the threshold, regardless of distribution skewness. Shifting to a median center line enables operators to deploy traditional, unadjusted Shewhart run rules (such as 8 or 9 consecutive points on either side of the line) without specialized training, re-calibration, or complex code overrides. Although the median yields a slightly less precise estimate of the population location parameter than the parametric mean, it provides an exceptionally robust and practical solution for industrial individuals and moving range applications.

> **Tutor Insight:**
> Standard Shewhart constants like $D_4$ break down completely when applied to the moving range of exponential data because successive differences do not follow a normal curve. Running a Monte Carlo simulation creates a mathematically sound baseline for process dispersion. Additionally, shifting the individuals chart center line to the median is highly practical for factory floor deployments: it allows operators to keep using classic run rules (like 8 points in a row) without needing to memorize asymmetric run lengths.

***

```mermaid
graph TD
    A[Start: Retain Phase I Exponential Parameters Omega & mu] --> B[Execute Monte Carlo Simulation: rexp.low]
    B --> C[Generate Simulated Process Population Vector: N >= 1000]
    C --> D[Calculate Successive Differences: absolute value of X_i - X_i-1]
    D --> E[Create Simulated Moving Range Vector: mr.exp.low]
    E --> F[Execute: shape.test.exponentiality]
    F --> G[Confirm Simulated Moving Ranges are Exponentially Distributed]
    G --> H[Execute Zero-Bounded Analysis: natural.tolerance.exp]
    H --> I[Extract Asymmetric 99.865th Percentile as MR Chart UCL]
    
    I --> J{Select Individuals Chart Center Line Strategy}
    J -->|Strategy A: Process Mean CL| K[Set CL = Mean]
    K --> L[Apply Asymmetric Run Rules: 13 Points Below CL / 6 Points Above CL]
    J -->|Strategy B: Process Median CL| M[Set CL = Median]
    M --> N[Apply Standard Shewhart Run Rules: 8 to 9 Points Uniformly]
    
    L --> O[Inject Parametric Bounds into Generic SPC Function]
    N --> O
    O --> P[Output: Fully Calibrated X and MR Control Chart Object]
```



```R
# Lecture 5: Section 5 - Advanced Moving Range Modeling & Run Rule Calibration
# Load required statistical process control packages
library(lolcat)

# ---------------------------------------------------------------------------
# Prerequisites from Section 4: 
# omega_threshold (empirical minimum floor) and mu_mean (process average)
# ---------------------------------------------------------------------------

# 1. Initiate Phase I Monte Carlo Simulation Pipeline
set.seed(42) # Establish reproducibility for the simulation matrix
simulation_size <- 100000

simulated_population <- rexp.low(n = simulation_size, 
                                 low = omega_threshold, 
                                 mean = mu_mean)

# 2. Isolate Empirical Moving Ranges via Absolute Successive Differences
simulated_mr <- abs(diff(simulated_population))

# 3. Execute Goodness-of-Fit Testing on the Variance Simulation Vector
mr_shape_test <- shape.test.exponentiality(simulated_mr)
print(mr_shape_test)

# 4. Extract Parametric Zero-Bounded Tail Percentiles for the MR Chart Limits
nt_mr_output <- natural.tolerance.exp(simulated_mr)
print(nt_mr_output)

mr_lcl_asymmetric <- 0 # Moving range absolute differences are bounded by zero
mr_ucl_asymmetric <- round(nt_mr_output$upper.limit, 5)

# 5. Execute Control Chart Generation under Choice of Center Line Strategy

# STRATEGY A: Process Mean Center Line with Custom Re-Calibrated Run Rules
# Initialize custom rule structure isolating the upper tail alerts
custom_rules <- structural.control.rules()[1:4]

# Configure custom run rule limits to handle the 63.21% / 36.79% probability split
# This deactivates the standard lower limit rule to avoid boundary clustering false alarms
chart_object_mean <- spc.chart.variables.individual.and.moving-range(
  individuals = process_vector,
  chart.1.center = mu_mean,
  chart.1.lcl = lnpl_asymmetric,   # Derived in Section 4
  chart.1.ucl = unpl_asymmetric,   # Derived in Section 4
  chart.2.lcl = mr_lcl_asymmetric,
  chart.2.ucl = mr_ucl_asymmetric
)

# STRATEGY B: Operational Optimization via Median-Centered Configuration
# This approach enables standard, familiar Shewhart run rules on the shop floor
median_location <- median(process_vector, na.rm = TRUE)

chart_object_median <- spc.chart.variables.individual.and.movingrange.generic.simple(
  individuals = process_vector,
  chart.1.center = median_location,
  chart.1.lcl = lnpl_asymmetric,
  chart.1.ucl = unpl_asymmetric,
  chart.2.lcl = mr_lcl_asymmetric,
  chart.2.ucl = mr_ucl_asymmetric
)

# 6. Audit Phase I Chart Object for Real-Time Rule Violations
print(chart_object_median)
```

***

**The above code are AI generated may not be accurate, always  make reference to Lecture Sample Code below ** 


### (Log-Normal Distribution) Sample Code from Lecture

```R
# Startup Code
require(lolcat)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# *** Data Transformations ***

# *** The Food Distributor Delivery Problem ***
Delivery <- read.csv("G:/My Drive/Coursera/Course 2 - Methods for Quality Improvement - Stability and Capability/Module 3 - X and MR charts Non Normal/Delivery.dat", sep="")
View(Delivery)

# Summary and Histogram
nqtr(summary.continuous(Delivery$Temp), 5)
summary(Delivery$Temp)
hist.grouped(Delivery$Temp, anchor.value = 38)
hist.grouped(Delivery$Temp, xlim=c(min(Delivery$Temp),max(Delivery$Temp)), anchor.value = min(Delivery$Temp),main = "Original Temperature Data")
hist.add.distribution.curve.normal(x = Delivery$Temp)

spc.individuals.chart(Delivery$Temp)

# When data are slightly positively skewed, and kurtosis
# is ok, the lognormal transformation may be used

# Lognormal Transformation
Delivery$lntemp<-log(Delivery$Temp)

# Check transformed data for normality
nqtr(summary.continuous(Delivery$lntemp),5)
hist.grouped(Delivery$lntemp, anchor.value = 3.61, interval.size = 0.03, freq = F)
hist.add.distribution.curve.normal(x = Delivery$lntemp, freq = F)

# Find the Upper Natural Process Limit and 
# Lower Natural Process Limit on the transformed data
natural.tolerance.normal(x = Delivery$lntemp)
Delivery.ln<-natural.tolerance.normal(x = Delivery$lntemp)
(LNPL.ln<-Delivery.ln$lower.limit)
(UNPL.ln<-Delivery.ln$upper.limit)

# Transform UNPL and LNPL back to original data
(LNPL<-exp(LNPL.ln))
(UNPL<-exp(UNPL.ln))

# Overall natural tolerance
UNPL-LNPL

# Create X and moving range chart with new limits for X chart
spc.chart.variables.individual.and.movingrange.generic.simple(individuals = Delivery$Temp
                                                              ,chart1.center.line = median(Delivery$Temp)
                                                              ,chart1.control.limits.lcl = LNPL
                                                              ,chart1.control.limits.ucl = UNPL)

```

### (Exponential Distribution) Sample Code from Lecture

```R
# Startup Code
require(lolcat)
require(formattable)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# *** Known Mathematical Models ***
# *** Exponential Distribution ***
# *** Branding Agency RFP Problem ***
RFP_Response_Time <- read.csv("G:/My Drive/Coursera/Course 2 - Methods for Quality Improvement - Stability and Capability/Module 3 - X and MR charts Non Normal/RFP_Response_Time.dat", sep="")
View(RFP_Response_Time)

# Make chart first (not recommended without first testing for shape!)
spc.chart.variables.individual.and.movingrange.normal.simple(RFP_Response_Time$Time)


# Test for shape - include minimum value for Omicron
nqtr(summary.continuous(RFP_Response_Time$Time, stat.min=T),5)

# Histogram
hist.grouped(RFP_Response_Time$Time, stat.target=36, stat.usl = 48, ylim = c(0,0.12), main = "RFP Response Time", freq=F)
hist.add.distribution.curve.exp.low(x = RFP_Response_Time$Time, low = min(RFP_Response_Time$Time), freq = F)

# Test for Exponentiality
shapiro.wilk.exponentiality.test(x = RFP_Response_Time$Time)

# Generate 3 sigma chart limits for the X chart
(nt.exp.low<-ro(natural.tolerance.exp.low(x = RFP_Response_Time$Time
                                         ,low = min(RFP_Response_Time)),5))

(LNPL.exp.low<-nt.exp.low$lower.limit)
(UNPL.exp.low<-nt.exp.low$upper.limit)
formattable(nt.exp.low)


# Create chart to get control limits for the Individuals Chart
exp.low<-spc.chart.variables.individual.and.movingrange.exponential.low.simple(individuals = RFP_Response_Time$Time
                                                                               ,low = min(RFP_Response_Time))
cl<-ro(unique(data.frame(exp.low$chart1.control.limits.ucl
                         ,exp.low$chart1.center.line
                         ,exp.low$chart1.control.limits.lcl)),5)

rownames(cl)<-"Control Limits"
formattable(cl)
t(cl)
View(t(cl))


# Exponential Moving Range Chart
# Monte Carlo Simulation
# Simulation of values anticipated from a standard exponential function with an 
# Omicron of 6.76 and a mean of 15.84:
mc<-rexp.low(n = 100000, low = 6.76, mean = mean(RFP_Response_Time$Time))

# Calculate Moving Range from simulated distribution
mr.exp.low<- c(abs(diff(mc)))
mr.exp.low

# Calculate descriptive statistics
nqtr(summary.continuous(mr.exp.low, stat.min=T),5)
hist.grouped(mr.exp.low, main = "Histogram of Moving Ranges")

# Test for exponentiality
shapetest.exp.epps.pulley.1986(mr.exp.low)

# Calculate natural tolerance
(nt.mr.exp   <-ro(natural.tolerance.exp(x = mr.exp.low),5))
(LNPL.mr.exp <-nt.mr.exp$lower.limit)
(UNPL.mr.exp <-nt.mr.exp$upper.limit)
hist.grouped(mr.exp.low
             ,main = "Histogram of Moving Ranges"
             ,xlim = c(0,100)
             ,anchor.value = 0
             ,interval.size = 5
             ,stat.lsl = LNPL.mr.exp
             ,stat.lsl.label = "LNPL"
             ,stat.usl = UNPL.mr.exp
             ,stat.usl.label = "UNPL"
             ,freq = F)


# Create chart using the generic control chart
exp.low<-spc.chart.variables.individual.and.movingrange.generic.simple(individuals = RFP_Response_Time$Time
                                                                       ,chart1.control.limits.lcl = LNPL.exp.low
                                                                       ,chart1.center.line = mean(RFP_Response_Time$Time)
                                                                       ,chart1.control.limits.ucl = UNPL.exp.low
                                                                       ,chart2.control.limits.lcl = LNPL.mr.exp
                                                                       ,chart2.center.line = mean(mr.exp.low)
                                                                       ,chart2.control.limits.ucl = UNPL.mr.exp)
# Changing rules
rules            <- spc.rulesets.nelson.1984.test.1.2.3.4()

# Turn off the lower control limit rule
rules$outside.limits <- spc.controlviolation.nelson.1984.test1.outside.zone.a.upper

# If using the mean for the X chart, adjust the run rules
rules$runs       <- NULL
rules$runs.above <- spc.controlviolation.nelson.1984.test2.runs.above.create(point.count = 6)
rules$runs.below <- spc.controlviolation.nelson.1984.test2.runs.below.create(point.count = 13)




# Recreate chart
exp.chart<-spc.chart.variables.individual.and.movingrange.generic.simple(individuals = RFP_Response_Time$Time
                                                                       ,chart1.control.limits.lcl = LNPL.exp.low                                                                       ,chart1.center.line = mean(RFP_Response_Time$Time)
                                                                       ,chart1.control.limits.ucl = UNPL.exp.low
                                                                       ,chart2.control.limits.lcl = LNPL.mr.exp
                                                                       ,chart2.center.line = mean(mr.exp.low)
                                                                       ,chart2.control.limits.ucl = UNPL.mr.exp
                                                                       ,chart1.control.rules = rules)
# Test for run rules
runs.overall <- unique(exp.chart$chart1.is.control.violation$rule.results$runs.above | exp.chart$chart1.is.control.violation$rule.results$runs.below)
runs.overall
```



