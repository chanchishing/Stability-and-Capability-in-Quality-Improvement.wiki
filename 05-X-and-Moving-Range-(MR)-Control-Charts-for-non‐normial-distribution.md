## Section 1: Foundations of Non-Normal Individuals ($X$) Control Charts

### The Breakdown of the Central Limit Theorem
[cite_start]When tracking individual observations ($n = 1$), statistical process control loses the protective mathematical insulation provided by the Central Limit Theorem[cite: 6]. [cite_start]Instead of plotting subgroup averages—which converge toward normality regardless of the parent population's shape—the individuals ($X$) chart plots the raw distribution of the population itself[cite: 6]. [cite_start]Consequently, if the parent population is non-normal, assuming standard normal distribution limits will severely distort the chart's performance[cite: 5, 8].

Three core vulnerabilities arise when standard individuals charts are misapplied to non-normal data:
* [cite_start]**Distorted Error Rates**: The actual probability of a false alarm ($\alpha$) will deviate drastically from the theoretical $0.27\%$ ($3\sigma$) standard[cite: 9]. 
* [cite_start]**Phase I Limits Asymmetry**: Highly skewed distributions exhibit long tails that naturally extend past standard symmetric Shewhart limits, triggering false out-of-control signals[cite: 9].
* [cite_start]**Run Rule Invalidation**: Standard run rules (e.g., 8 consecutive points on one side of the center line) assume a symmetric $50\%$ probability of falling above or below the mean, a condition that fails under skewness[cite: 189].

[cite_start]For example, plotting unadjusted data from heavily skewed processes (such as carburetor flow data or cycle times) yields an avoidance of areas close to the lower control limit and an inflation of false out-of-control points above the upper control limit[cite: 7, 9, 107].

### The Three Frameworks for Non-Normality
To maintain statistical integrity, three distinct strategies can be applied depending on the nature of the data:
1. [cite_start]**Data Transformation**: Transforming the non-normal parent distribution into a normal approximation via a mathematical function (e.g., Log-normal or Box-Cox transformation)[cite: 11, 12]. [cite_start]Control limits are computed in the normal space and back-transformed[cite: 11, 38, 70].
2. [cite_start]**Alternative Parametric Modeling**: Fitting an explicit, known non-normal mathematical model (e.g., the Exponential distribution) directly to the data and deriving exact probability-based limits[cite: 13, 16].
3. [cite_start]**Empirical Curve Fitting**: Utilizing specialized statistical algorithms to fit data to broad families of continuous distributions (e.g., Johnson Family curves, Weibull, or Gamma distributions) when simple transformations or basic parametric models fail[cite: 14, 15, 16].

### Normality Diagnostics Pipeline
[cite_start]Before selecting an approach, the underlying population must be rigorously screened using a strict sample-size-dependent testing pipeline[cite: 17]. The statistical hypothesis for all normality testing is structured as:
* [cite_start]$H_0$: The sample data is drawn from a normally distributed population[cite: 18].
* $H_1$: The sample data is drawn from a non-normal population.

The testing architecture executes through `lolcat::summary.continuous` under the following operational rules:
* [cite_start]**Small Samples ($n < 25$)**: The system runs the Anderson-Darling test integrated with the Shapiro-Wilk test[cite: 19]. [cite_start]The null hypothesis of normality is rejected if the $p$-value is less than $0.05$[cite: 19].
* [cite_start]**Large Samples ($n \ge 25$)**: The system shifts to the Moment Tests, explicitly evaluating Skewness ($\sqrt{\beta_1}$ or $\gamma_1$) and Kurtosis ($\beta_2$ or $\gamma_2$)[cite: 21]. [cite_start]Normality is rejected if *either* the skewness or kurtosis test yields a $p$-value less than $0.05$[cite: 22].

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


## Section 2: The Lognormal Transformation Strategy

### Application Criteria & Case Study Context
[cite_start]The lognormal transformation is mathematically optimized for processes that yield a **moderately positively skewed, mesokurtic distribution**[cite: 30, 34]. [cite_start]Under these conditions, the data displays a right-hand tail, but its peakedness (kurtosis) passes the moment test, confirming it matches a normal-like profile once the skewness is flattened[cite: 31, 33, 34]. 

[cite_start]Consider the **Food Distributor Delivery Case Study**[cite: 24]:
* [cite_start]**Physical Process**: Monitoring the temperature of a refrigeration unit upon delivery[cite: 25].
* [cite_start]**Specifications**: The operational range is between **37°F** and **49°F**, with a nominal target of **43°F**[cite: 25].
* [cite_start]**Financial Risk**: Deliveries falling outside these limits result in total cargo rejection due to spoilage, costing **$550** per incident across an average of 1,000 deliveries per day[cite: 26, 27, 28].
* [cite_start]**Data Profile**: The raw temperature data (`delivery.dat`) fails the moment test due to positive skewness, meaning standard deviations computed directly from the raw values would produce severely distorted, questionable control limits[cite: 29, 30, 35].

### Mathematical Log-Transformation Mechanics
[cite_start]To stabilize variance and eliminate asymmetry, the natural logarithm transformation calculates the natural log ($\ln$) of each raw observation[cite: 36, 37]. However, a critical boundary condition exists: the domain of the natural logarithm function is strictly bounded by $(0, \infty)$. 

[cite_start]If the dataset contains negative values—which frequently occurs when working with interval scale data or data measured relative to a baseline reference point—or zero values, direct transformation will trigger a mathematical error (`NaN` in R)[cite: 50, 51, 53]. [cite_start]To resolve this, a translation constant must be added to every observation prior to transformation to shift the entire dataset into the strictly positive domain[cite: 51, 52, 53].

The mathematical mapping is derived as follows:

$$
\begin{alignat*}{4}
&& X_{\text{shifted}, i} &= X_i + 2 \cdot |\min(X)| && \text{Translate data to prevent non-positive values} \\
&& Y_i &= \ln(X_{\text{shifted}, i}) && \text{Compute the natural logarithm of the translated data} \\
\end{alignat*}
$$

[cite_start]Once the transformation is applied, the new metric $Y_i$ must be retested through the normality pipeline[cite: 44]. [cite_start]If $Y_i$ satisfies the null hypothesis of normality, standard parametric statistical process control limits can be safely computed in this transformed domain[cite: 38, 47].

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

## Section 3: Natural Tolerance Calculation & Back-Transformation Mechanics

### Limits Determination in the Transformed Domain
[cite_start]Once the data has been transformed into a normal state ($Y_i = \ln(X_i) $), standard parametric natural tolerance limits can be reliably computed[cite: 36, 38]. [cite_start]In statistical process control, the natural boundaries of a process are established at $\pm 3\sigma$ from the mean, encompassing $99.73\%$ of the distribution[cite: 58, 65]. 

[cite_start]In the transformed lognormal space, these limits represent the Upper Natural Process Limit ($UNPL_{\text{transformed}}$) and the Lower Natural Process Limit ($LNPL_{\text{transformed}}$)[cite: 58, 59]. [cite_start]These values are derived using parametric calculations via the `lolcat::natural.tolerance.normal` function[cite: 60, 61]. [cite_start]The raw natural tolerance value provided by the normal distribution function in this state must be disregarded, as it only applies to the transformed metrics and lacks physical meaning for the original process[cite: 64, 73].

### The Inverse Pipeline (Back-Transformation)
[cite_start]Because operators and engineers on the factory floor manage processes in original physical units (e.g., Fahrenheit, seconds, or PSI), retaining control charts in the log-transformed space is highly impractical and introduces communication friction[cite: 73]. [cite_start]To restore physical context, the control limits computed in the normal domain must be passed through an inverse pipeline[cite: 70]. 

[cite_start]The mathematical inverse of the natural logarithm function ($\ln$) is the exponential function ($e^x$)[cite: 71, 72]. [cite_start]Applying this function scales the symmetric $\pm 3\sigma$ limits from the log-domain back into asymmetric, non-normal limits within the original raw data domain[cite: 70, 71, 72]. 

[cite_start]Crucially, the overall natural tolerance ($NT$) of the raw non-normal process cannot be computed by running the standard tolerance function directly on the raw data or by back-transforming the normal tolerance width directly[cite: 75]. [cite_start]Instead, it must be explicitly derived by calculating the scalar difference between the back-transformed raw limits[cite: 76].

### Mathematical Derivation of Lognormal Back-Transformation
The multi-step pipeline for establishing the exact asymmetric control limits and raw natural tolerance is derived as follows:

$$
\begin{alignat*}{4}
[cite_start]&& LNPL_{\text{transformed}} &= \bar{Y} - 3S_Y && \text{Compute lower natural process limit in log space} [cite: 58] \\
[cite_start]&& UNPL_{\text{transformed}} &= \bar{Y} + 3S_Y && \text{Compute upper natural process limit in log space} [cite: 58] \\
[cite_start]&& LNPL_{\text{raw}} &= e^{LNPL_{\text{transformed}}} && \text{Apply exponential inverse function to the lower limit} [cite: 71] \\
[cite_start]&& UNPL_{\text{raw}} &= e^{UNPL_{\text{transformed}}} && \text{Apply exponential inverse function to the upper limit} [cite: 72] \\
[cite_start]&& NT_{\text{raw}} &= UNPL_{\text{raw}} - LNPL_{\text{raw}} && \text{Isolate the true asymmetric raw natural tolerance width} [cite: 76]
\end{alignat*}
$$

### Chart Customization & Median Adjustment
Standard individuals charts utilize the process mean ($\bar{X}$) as the center line ($CL$). However, when a distribution is skewed, the mean no longer splits the population into symmetric halves, meaning the probability of a point falling above or below the center line is no longer exactly $50\%$. 

[cite_start]To maintain the operational integrity of standard Shewhart run rules, the center line of the transformed individuals ($X$) chart is modified to the **median** of the raw data[cite: 79, 84]. [cite_start]The median functions as a robust measure of location, ensuring an equal $50\%$ probability of data points plotting on either side of the center line[cite: 206, 207]. 

[cite_start]Because the food distributor delivery dataset exhibits only mild positive skewness, the moving range ($MR$) chart limits do not require specialized non-parametric adjustments and remain identical to standard Shewhart formulations[cite: 30, 79]. [cite_start]The chart is generated using the generic function `spc.chart.variables.individual.and.moving-range`, manually overriding the default calculated limits with our derived asymmetric parameters[cite: 80, 81].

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

## Section 4: Alternative Parametric Modeling: The Exponential Distribution

### Physical Context and Case Study Architecture
[cite_start]In many continuous industrial and business settings, data distributions are inherently and structurally skewed due to physical boundaries[cite: 90, 91]. [cite_start]For instance, measurements tracked in time durations, cycle lengths, or failure rates cannot fall below zero or a specific operational floor, causing a heavy clustering of data points near the lower boundary and an elongated tail stretching to the right[cite: 91, 108, 191]. 

Consider the **Request for Proposal (RFP) Cycle Time Case Study**:
* [cite_start]**Process Nature**: A top-tier brand marketing agency tracks the complete turnaround time required to process and answer incoming client RFPs[cite: 92, 93, 94, 95].
* [cite_start]**Operational Constraints**: The agency faces a rigid contract boundary where proposals must be fully processed and submitted within an Upper Specification Limit ($USL$) of 48 hours, or the business opportunity is automatically forfeited[cite: 96]. [cite_start]The internal, optimized target for the workflow is 36 hours[cite: 97, 111].
* [cite_start]**Data Auditing**: Operational tracking records the total completion time (in hours) for a historical sequence of $n = 75$ processed RFP responses, saved under the file `RFP_Response_Time.dat`[cite: 98, 99].

### Diagnostic Framework for Exponentiality
[cite_start]When establishing Phase I control chart structures for this type of dataset, assuming normality is a critical operational error[cite: 99]. [cite_start]Because the sample size $n = 75$ exceeds the small-sample threshold ($n \ge 25$), the data is pushed through the Moment Tests diagnostic framework[cite: 21, 100]. [cite_start]The process fails both the skewness and kurtosis tests, mathematically establishing that the parent population is highly non-normal and heavily right-skewed[cite: 100, 101].

[cite_start]Applying a standard symmetric Shewhart individuals ($X$) chart to this heavily skewed distribution introduces severe operational errors[cite: 99]:
* [cite_start]**False Alarms**: The long right-hand tail naturally extends far beyond standard symmetric $3\sigma$ upper boundaries, generating frequent false out-of-control alarms at the top of the chart[cite: 9, 107].
* [cite_start]**Insensitivity**: The lower tail of the skewed distribution curves asymptotically away from zero, causing plotted data points to heavily cluster and avoid the area near the calculated lower control limit ($LCL$)[cite: 9, 107].

[cite_start]To formally validate an alternative continuous parametric model, the dataset is evaluated using the Shapiro-Wilk test for exponentiality, which is statistically optimized for sample sizes $n \le 100$[cite: 102]. [cite_start]A resulting $p$-value greater than or equal to $0.05$ (such as the case study's $p$-value of $0.9287$) fails to reject the null hypothesis of exponentiality, confirming that the process matches an exponential distribution profile[cite: 103, 118].

### Mathematical Modeling of the Threshold Parameter ($\Omega$)
[cite_start]A standard exponential distribution profile assumes that the process boundary initiates exactly at zero[cite: 128]. [cite_start]However, physical workflows often possess an absolute baseline floor below which completion is mechanically impossible[cite: 109, 124]. [cite_start]This baseline is defined as the threshold parameter, or location-shifted parameter, Omicron ($\Omega$)[cite: 124, 154]. 

[cite_start]In the agency's process, descriptive statistics generated via `lolcat::summary.continuous` (with `stat.min = TRUE`) reveal a structural minimum floor of $\Omega = 6.76$ hours[cite: 108, 109, 116]. [cite_start]This minimum must be explicitly incorporated into the probability density function ($PDF$) calculations to avoid corrupting the estimated control boundaries[cite: 109]. 

The mathematical framework modeling the continuous Probability Density Function of the location-shifted Exponential Low distribution is derived as follows:

$$
f(x) = \lambda e^{-\lambda(x - \Omega)}, \quad \text{for } x \ge \Omega
$$

The structural relationship linking the empirical process mean ($\mu$), the scale parameter ($\lambda$), and the threshold parameter ($\Omega$) is defined as:

$$
\begin{alignat*}{4}
&& \mu &= \Omega + \frac{1}{\lambda} && \text{Definition of the mean for a location-shifted exponential profile} \\
&& \mu - \Omega &= \frac{1}{\lambda} && \text{Subtract the threshold to isolate the average distance above the floor} \\
&& \lambda &= \frac{1}{\mu - \Omega} && \text{Isolate the process rate parameter } \lambda \\
\end{alignat*}
$$

### Probability-Based Natural Tolerance Limits
[cite_start]Because the distribution is inherently asymmetric, standard symmetric $\pm 3\sigma$ calculations cannot be used to locate control limits[cite: 153, 189]. [cite_start]Instead, we must calculate the exact probability boundaries that isolate the center $99.73\%$ of the distribution, mirroring the coverage of standard Shewhart limits[cite: 122, 123]. [cite_start]This positions exactly $0.135\%$ of the total probability density into the lower tail and $0.135\%$ into the upper tail[cite: 133]:

* [cite_start]**Lower Natural Process Limit ($LNPL_{\text{raw}}$)**: The $0.135\text{th}$ percentile of the fitted Exponential Low distribution[cite: 133].
* **Upper Natural Process Limit ($UNPL_{\text{raw}}$)**: The $99.865\text{th}$ percentile of the fitted Exponential Low distribution[cite: 133].

[cite_start]These exact limits are isolated via `lolcat::natural.tolerance.exp.low`, passing the raw data vector alongside the designated empirical minimum parameter ($\Omega$)[cite: 126, 131]. [cite_start]Alternatively, direct limit extraction can be automated via `spc.chart.variable.individual.and.movingrange.exponential.low`, which handles the mathematical distribution modeling to calculate the asymmetric limits for the individuals chart[cite: 138, 140].

> **Tutor Insight:** > In real-world data science engineering, fitting an alternative parametric model like the Exponential Low distribution is far superior to blind data transformations when the physical nature of the process explains the skewness. Cycle times, ticketing queues, and response delays are physically bounded by a minimum execution speed ($\Omega$). Modeling this explicitly allows you to build highly accurate, asymmetric individuals limits that eliminate false alarms on long tails while respecting the true physical operational floor.


```mermaid
graph TD
    A[Start: Import RFP_Response_Time.dat] --> B[Execute: summary.continuous with stat.min = TRUE]
    B --> C[Evaluate Moment Tests: Confirm Normality Rejection n = 75]
    C --> D[Extract Parameters: Mean mu & Minimum Floor Omega = 6.76]
    D --> E[Execute: Shapiro-Wilk Test for Exponentiality]
    E -->|p-value >= 0.05| F[Confirm Exponential Low Distribution Model]
    E -->|p-value < 0.05| G[Reject: Shift to Johnson/Weibull Curve Fitting]
    F --> H[Plot Probability Density: hist with freq = FALSE]
    H --> I[Overlay Fit: add.distribution.curve.exp.low]
    I --> J[Execute: natural.tolerance.exp.low]
    J --> K[Extract Asymmetric Bounded Tail Percentiles: 0.135% & 99.865%]
    K --> L[Output: Exact Probability-Based Individuals Control Limits]
```