
## 1. Introduction to Parameter-Driven Distribution Fitting

### 1.1 Theoretical Rationale: Beyond Standard Transformations
When process data exhibits substantial non-normality, standard Shewhart control charts can generate misleading signals due to the invalid assumption of underlying normality. If the data cannot be normalized using standard mathematical transformations (such as the Box-Cox family) and does not inherently reflect a known mechanistic mathematical model, a parameter-driven distribution fitting approach must be executed. This approach leverages specialized software to map empirical data to specific continuous parametric families of distributions, including the Gamma, Weibull, and Johnson families.

The selection and parameterization of these distributions is an iterative process. Different statistical software packages utilizing identical estimation techniques (e.g., Maximum Likelihood Estimation or Quantile Matching) may yield slightly varied parameter outputs. Furthermore, in scenarios where no single distribution provides an ideal global fit, practitioners must evaluate and choose a model based on whether accuracy is more critical in the extreme tail regions or the central portion of the distribution.

### 1.2 Case Study Profile: Manifold Absolute Pressure (MAP) Sensor Z-Axis Analysis
To demonstrate the deployment of distribution fitting in statistical process control, we analyze an industrial manufacturing process from a major automobile manufacturer. The process produces a Manifold Absolute Pressure (MAP) sensor, which serves as the critical electronic link between the vehicle's Powertrain Control Module (PCM) and the internal combustion engine.

The physical architecture of the MAP sensor features a ceramic substrate populated with surface-mounted components. The geometric placement of these components is functionally critical and is tracked systematically along the $x$, $y$, and $z$ axes relative to established datum reference points. The tracking dataset, `mapsensor.dat`, contains $z$-axis spatial measurements obtained from 50 consecutive production lots. The physical engineering specifications for this dimensional characteristic are established at $0.9500 \pm 0.4000$, with data coded in thousandths of an inch.

### 1.3 Initial Phase Diagnostics: Normality Analysis and Control Chart Distortion
Constructing an initial Shewhart Individuals ($X$) and Moving Range ($MR$) control chart directly on the raw observed data reveals severe structural anomalies. The initial $X$ chart shows multiple data points breaching the Upper Control Limit ($UCL$) while the remaining data points systematically avoid the Lower Control Limit ($LCL$). A cursory review of this traditional configuration reveals a highly suspicious $LCL$ that fails to align logically with the boundaries of the observed data.

Executing a formal normality analysis and generating a frequency histogram isolates the root cause of this chart distortion: the process data is highly skewed and fails standard statistical thresholds for kurtosis. 

> **Tutor Insight:** Applying standard Shewhart $3\sigma$ control limits to heavily skewed data creates severe operational challenges. Because Shewhart charts assume an underlying symmetric normal distribution, a positively skewed distribution pushes the actual process tail beyond the theoretical $UCL$, triggering false alarms (inflated Type I error). Conversely, the calculated $LCL$ can drop below zero or into a physically impossible zone, rendering it useless for detecting process improvements or systematic shifts (inflated Type II error). Inversion of the cumulative distribution function (CDF) from a fitted parametric family represents the statistically rigorous method to correct these control limit distortions.

While exploratory testing indicates that this specific dataset can pass an exponential goodness-of-fit threshold, evaluating a broader selection of alternative skewed distributions (such as Gamma, Weibull, and Log-Normal) provides the necessary foundation for robust, long-term process optimization.

```mermaid
graph TB
    A[Collect 50 Lots of MAP Sensor Z-Axis Data] --> B[Generate Initial Shewhart X & MR Chart]
    B --> C[Analyze Control Chart Architecture]
    C --> D{Data Points Out of Control & Avoiding LCL?}
    D -- Yes --> E[Execute Normality & Histograms Diagnostics]
    D -- No --> F[Maintain Standard Shewhart Limits]
    E --> G{Data Normally Distributed?}
    G -- Yes --> F
    G -- No --> H[Attempt Mathematical Transformations]
    H --> I{Transformation Successful?}
    I -- Yes --> J[Construct Standard Charts on Transformed Data]
    I -- No --> K[Initiate Parameter-Driven Distribution Fitting]
    K --> L[Evaluate Parametric Families: Exponential, Gamma, Weibull, Log-Normal, Johnson]
```

```R
# Initialization and Diagnostic Phase for Non-Normal Process Data

# 1. Package Installation and Environmental Setup
# fitdistrplus: Used for parametric distribution fitting and estimation
# SuppDists: Supplemental distributions, specifically providing the Johnson family
install.packages("fitdistrplus")
install.packages("SuppDists")

library(fitdistrplus)
library(SuppDists)

# 2. Data Ingestion
# Read the MAP sensor z-axis dimensional values (50 consecutive production lots)
map_data <- read.table("mapsensor.dat", header = FALSE)
colnames(map_data) <- c("Z_Axis")

# Verify data structure and point count
print(str(map_data))
print(length(map_data$Z_Axis))

# 3. Initial Baseline Visualizations (Not Recommended as a Primary Step)
# Constructing a preliminary chart provides a baseline visual of data behavior
plot(map_data$Z_Axis, type = "b", main = "Initial X Chart Baseline", 
     xlab = "Consecutive Production Lots", ylab = "Z-Axis Value (Thousandths of an inch)")

# 4. Diagnostic Phase: Shape and Normality Analysis
# Calculate core descriptive statistics to evaluate Skewness and Kurtosis
summary_stats <- summary(map_data$Z_Axis)
print(summary_stats)

# Generate a frequency histogram to examine empirical distribution shape
hist(map_data$Z_Axis, breaks = 10, col = "lightgray", freq = TRUE,
     main = "Process Frequency Histogram: MAP Sensor Z-Axis",
     xlab = "Coded Z-Axis Dimension")
```

## 2. Goodness-of-Fit (GoF) Framework for Continuous Distributions

### 2.1 Single Distribution Modeling (The Exponential Baseline)
To establish a analytical baseline for non-normal process adjustment, a goodness-of-fit test is performed on a single distribution model. The initial candidate evaluated for the MAP sensor dataset is the Exponential distribution. Parametric modeling is executed using the `fitdistrplus` package via its core `fitdist` function. This function requires two primary arguments: the target empirical vector and a character string defining the target parametric family.

The fitting engine applies the Maximum Likelihood Estimation (MLE) method to determine the distribution parameters. For the Exponential distribution, MLE optimizes the single rate parameter $\lambda$, where:

$$
\lambda = \frac{1}{\mu}
$$

This rate parameter represents the reciprocal of the process mean. The resulting model object is stored systematically as `fit.exp`.

### 2.2 Mathematical and Graphic GoF Evaluators

#### 2.2.1 Statistical Mechanics: Chi-Square, Anderson-Darling, and AIC
Evaluating the accuracy of a fitted distribution requires computing formal goodness-of-fit statistics. These metrics are extracted using specialized functions to isolate specific test behaviors:

* **Chi-Square ($\chi^2$) Distributional Test**: This test categorizes continuous data into bins and tracks departures from expected values, outputting a formal $p$-value. This $p$-value indicates whether the null hypothesis—that the data follows the specified distribution—can be rejected.
* **Anderson-Darling (AD) Test**: This test assesses discrepancies across the entire distribution but places heavy mathematical weight on the tail regions. In this software configuration, rather than providing a continuous $p$-value, it outputs a binary determination of "rejected" or "not rejected" at standard significance thresholds.
* **Akaike Information Criterion (AIC)**: This information-theoretic metric penalizes model complexity against goodness-of-fit. The absolute value has no inherent meaning; instead, a lower relative AIC score indicates a superior parametric fit with minimized information loss.

#### 2.2.2 Graphical Diagnostics
Statistical tests must be verified visually using graphical diagnostics. Four standard distribution plots are generated to analyze different aspects of the fit:

* **Cumulative Distribution Function (CDF) Comparison**: This plot superimposes the theoretical continuous CDF curve against the empirical step-function points. Closer alignment between the empirical points and the theoretical curve indicates a stronger parametric fit.
* **Probability Density Function (PDF) Comparison**: This diagnostic superimposes the theoretical continuous density curve over the empirical process histogram to check for alignment in skewness and peak density.
* **Quantile-Quantile (Q-Q) Plot**: This plot pairs theoretical quantiles calculated from the fitted distribution against the actual sorted empirical quantiles. Deviations from the reference line highlight localized fitting failures.
* **Probability-Probability (P-P) Plot**: This plot maps empirical probabilities against theoretical cumulative probabilities. It is highly sensitive to fitting discrepancies in the central portion of the distribution.

> **Tutor Insight:** In industrial Statistical Process Control (SPC), the selection of a Goodness-of-Fit metric depends heavily on the operational objective. While the Chi-Square test evaluates global structural alignment and the P-P plot monitors the central process mean, quality control engineers prioritize the Anderson-Darling test and Q-Q plots. Control chart limits are calculated from extreme tail percentiles (e.g., the $0.135^{\text{th}}$ and $99.865^{\text{th}}$ percentiles). A distribution that fits the central peak well but fails in the tails will introduce significant error into your control limits, leading to frequent false alarms or missed out-of-control signals.

### 2.3 Multi-Distribution Comparative Analysis (Weibull, Gamma, and Log-Normal)
Because manufacturing variations often display positive skewness, alternative continuous families must be tested simultaneously to identify the optimal model. The evaluation is expanded to include the Gamma, Weibull, and Log-Normal families, all of which are available in base R's `stats` package. 

Each distribution is fitted via MLE, and their respective outputs are assigned to separate objects: `fit.W` for Weibull, `fit.G` for Gamma, and `fit.LN` for Log-Normal. To streamline evaluation, these objects are aggregated into a single list using the collection function `c()` to compute combined summary statistics.

The combined statistical analysis reveals clear performance differences across the models:
* The Chi-Square $p$-values show that all four candidates are mathematically viable models.
* The Anderson-Darling test rejects the Exponential baseline. The Log-Normal computation is omitted due to mathematical boundary constraints, while the Gamma and Weibull families are successfully "not rejected".
* Comparing the Akaike Information Criterion scores reveals that the Gamma distribution achieves the lowest value, identifying it as the mathematically superior model.

Visual confirmation across the multiple models supports these statistical findings. In the aggregated plots, the empirical data points are plotted alongside color-coded curves: a solid red line for Exponential, green dashes for Weibull, small dark blue dashes for Gamma, and an aqua dash pattern for Log-Normal. The multi-model Q-Q and P-P plots confirm that both the Weibull and Gamma distributions follow the empirical data closely, with the Gamma distribution showing the most accurate fit in the critical tail regions.

The rule of thumb is to choose the distribution with the lowest AIC, then conduct statistical test to validate. The selection of fit requires checking three independent layers:

| Layer | Diagnostic Tool | Evaluation Objective | Operational Metric |
| :--- | :--- | :--- | :--- |
| **1. Relative Superiority** | AIC | Ranks the candidate models against each other to find the most parsimonious fit. | **Lowest relative value** indicates the best candidate model. |
| **2. Absolute Feasibility** | Chi-Square ($\chi^2$) & Anderson-Darling (AD) | Validates whether the chosen candidate model is mathematically plausible or fundamentally flawed. | **$\chi^2$ $p$-value > 0.05** and **AD "Not Rejected"** status. |
| **3. Tail Region Fidelity** | Quantile-Quantile (Q-Q) Plots | Inspects localized fit behavior specifically at the extreme tail boundaries. | **Visual alignment** of empirical points along the theoretical reference line at the upper/lower tails. |

```mermaid
graph TB
    A[Initiate GoF Framework for Continuous Distributions] --> B[Fit Exponential Distribution via MLE]
    B --> C[Extract GoF Statistics: Chi-Square p-value, AD Test, AIC]
    C --> D[Generate Graphical Diagnostics: CDF, PDF, Q-Q, P-P]
    D --> E[Expand Analysis to Multi-Distribution Framework]
    E --> F[Fit Weibull fit.W, Gamma fit.G, Log-Normal fit.LN via MLE]
    F --> G[Aggregate Models into a Unified List using c Function]
    G --> H[Execute Consolidated gofstat Calculation]
    H --> I[Analyze Numerical Criteria]
    I --> I1[Chi-Square: All candidates viable]
    I --> I2[AD Test: Rejects Exponential; Gamma & Weibull Not Rejected]
    I --> I3[AIC Score: Gamma distribution achieves minimum value]
    I --> J[Generate Consolidated Visual Curves]
    J --> K[Evaluate Tail Regions on Multi-Model Q-Q & P-P Plots]
    K --> L[Select Gamma Distribution for Individuals Limit Calculation]
```

**IMPORTANT**: For newer version of ```fitdistrplus```, the below code will be needed to call ```mmedist()``` to provide the initial start parameter of search for ```fitdist()``` of respective continuous distribution. 


```R
# Goodness-of-Fit (GoF) Framework Implementation (Single & Multi-Distribution)

# Prerequisites: Ensure map_data object from Section 1 is loaded in environment
# map_data <- read.table("mapsensor.dat", header = FALSE)
# colnames(map_data) <- c("Z_Axis")

# ==========================================
# 2.1 Single Distribution Modeling: Exponential
# ==========================================

# Fit the empirical data to an Exponential distribution using MLE
fit.exp <- fitdist(data = map_data$Z_Axis, distr = "exp", method = "mle")

# Display the maximum likelihood parameter estimate (rate = 1/mean)
print(summary(fit.exp))

# Extract standalone goodness-of-fit statistics for the Exponential model
gof.exp <- gofstat(f = fit.exp, fitnames = "exponential")

# Output individual metrics to console
cat("Exponential Chi-Square p-value:", gof.exp$chisqpval, "\n")
cat("Exponential Anderson-Darling Result:", gof.exp$ad, "\n")
cat("Exponential AIC Score:", gof.exp$aic, "\n")

# Base Single-Distribution Visual Diagnostics
# Generates a 2x2 grid displaying Density, CDF, Q-Q, and P-P comparisons
plot(fit.exp)


# ==========================================
# 2.3 Multi-Distribution Comparative Analysis
# ==========================================

# Fit alternative positively-skewed distributions available in base R stats
fit.W  <- fitdist(data = map_data$Z_Axis, distr = "weibull", method = "mle")
fit.G  <- fitdist(data = map_data$Z_Axis, distr = "gamma", method = "mle")
fit.LN <- fitdist(data = map_data$Z_Axis, distr = "lnorm", method = "mle")

# Consolidate all fitted models into a single collection for evaluation
model_list <- list(fit.exp, fit.W, fit.G, fit.LN)
model_names <- c("exponential", "weibull", "gamma", "lnorm")

# Calculate comprehensive statistical metrics across all 4 candidates
gof.out <- gofstat(f = model_list, fitnames = model_names)

# Display complete GoF summary matrix (Chi-sq, AD, and AIC rankings)
print(gof.out)


# Consolidated Graphical Diagnostics for Multi-Model Selection
# 1. Multi-Model Cumulative Distribution Function (CDF) Comparison
cdfcomp(ft = model_list, 
        legendtext = model_names, 
        main = "Empirical vs. Theoretical CDFs",
        col = c("red", "green", "darkblue", "aquamarine"),
        lty = c(1, 2, 3, 4))

# 2. Multi-Model Probability Density Function (PDF) Comparison
denscomp(ft = model_list, 
         legendtext = model_names,
         main = "Empirical Histograms vs. Theoretical Densities",
         col = c("red", "green", "darkblue", "aquamarine"))

# 3. Multi-Model Quantile-Quantile (Q-Q) Plot (Critical for Tail Inspection)
qqcomp(ft = model_list, 
       legendtext = model_names,
       main = "Theoretical vs. Empirical Quantiles (Q-Q Plot)",
       col = c("red", "green", "darkblue", "aquamarine"))

# 4. Multi-Model Probability-Probability (P-P) Plot (Central Tendency Inspection)
ppcomp(ft = model_list, 
       legendtext = model_names,
       main = "Theoretical vs. Empirical Probabilities (P-P Plot)",
       col = c("red", "green", "darkblue", "aquamarine"))
```

```R
#Example of calling mmedist() before calling fitdist() for Gamma

# 1. Run mmedist() first to get smart, data-driven starting values
mme_results <- mmedist(my_data, "gamma")
smart_starts <- mme_results$estimate

# 2. Pass those exact smart_starts into fitdist() 
final_fit <- fitdist(my_data, "gamma", start = as.list(smart_starts))

```


## 3. Advanced Parametric Modeling: The Johnson Family of Distributions

### 3.1 Mathematical Architecture and Transformation Mechanics
The Johnson system of distributions represents a highly versatile empirical framework capable of modeling a wide array of non-normal continuous data structures. Rather than deriving a probability density function from underlying physical principles, the Johnson system operates by applying a monotonic transformation to map a non-normal process variable $X$ directly to a standard normal variable $Z \sim N(0, 1)$. 

The general architectural equation for the Johnson transformation is expressed as:

$$
Z = \gamma + \delta \cdot f\left(\frac{X - \xi}{\lambda}\right)
$$

Where:
*  $\gamma$ is the first shape parameter.
*  $\delta$ is the second shape parameter ($\delta > 0$).
*  $\xi$ is the continuous location parameter.
*  $\lambda$ is the continuous scale parameter ($\lambda > 0$).

The system organizes the mathematical universe into distinct functional families based on the choice of the transformation function $f(y)$:
1. **Unbounded Family ($S_U$):** Designed for data fields whose values can theoretically extend to infinity in both directions ($-\infty < X < \infty$). 
2. **Bounded Family ($S_B$):** Tailored for data sets constrained by explicit physical boundaries on the lower tail, upper tail, or both tails ($\xi < X < \xi + \lambda$).
3. **Log-Normal Family ($S_L$):** Maps directly to a standard log-normal profile ($X > \xi$).

> **Tutor Insight:** Note an important correction regarding a common transposition error found in introductory literature and lecture delivery. The unbounded family ($S_U$) uses the inverse hyperbolic sine transformation, $f(y) = \sinh^{-1}(y)$, which allows the domain to span infinitely. Conversely, the bounded family ($S_B$) relies on the logit (logistic) transformation, $f(y) = \ln\left(\frac{y}{1-y}\right)$, which mathematically compresses an infinite normal distribution into a strictly finite interval $[ \xi, \xi + \lambda ]$. Accurate mathematical definition of these functions is essential when deploying automated optimization algorithms to prevent boundary convergence failures.

### 3.2 Quantile Matching Estimation (QME) Implementation in R
When fitting a Johnson distribution to process data, traditional Maximum Likelihood Estimation (MLE) often encounters severe numerical convergence obstacles due to the high inter-dependence of its four parameters. Consequently, Quantile Matching Estimation (QME) is utilized as the preferred optimization framework. 

The implementation process follows a precise two-stage computing model:
1. **Initial Parameter Discovery:** The `johnson.fit` function from the `SuppDists` package performs an exploratory analysis on the empirical dataset to select the most appropriate Johnson family and generate baseline parameter estimates. For the MAP sensor dataset, this function isolates an unbounded ($S_U$) curve layout.
2. **Quantile Matching Optimization:** The calculated initial parameters are passed into the `fitdist` function within the `fitdistrplus` package. Rather than evaluating every individual data point, the optimization engine optimizes parameter matching at four specific percentiles: $25\%$, $50\%$, $75\%$, and $99\%$. The upper limit is set at $0.99$ because setting it exactly to $1.00$ implies a $100^{\text{th}}$ percentile limit, which creates an unresolvable mathematical boundary error in an unbounded continuous distribution.

### 3.3 Boundary Constraints and Physical Feasibility Verification
Once the QME engine finishes optimizing, the resulting mathematical model must be verified against physical process constraints before calculating control limits. In our MAP sensor case study, while the Johnson $S_U$ model may deliver acceptable absolute goodness-of-fit metrics (such as a viable Chi-Square $p$-value and a low AIC score), visual density plots reveal a major flaw. The optimized Johnson $S_U$ curve assigns positive probability density to negative values, resulting in a theoretical lower natural process limit ($LNPL$) that falls below zero ($LNPL < 0$). Because the MAP sensor $z$-axis spatial dimension measures physical thickness coded in positive integers, a negative measurement is physically impossible. This demonstrates that a distribution can be mathematically optimal while remaining physically invalid for factory deployment. As a result, the Johnson $S_U$ distribution is rejected, and the Gamma distribution is selected as the optimal model for the Individuals chart.

```mermaid
graph TB
    A[Execute johnson.fit via SuppDists Package] --> B[Extract Initial Structural Shape Parameters]
    B --> C[Determine Target Johnson Curve Family: S_U Unbounded]
    C --> D[Initialize fitdist Optimization with method='qme']
    D --> E[Define Fixed Quantile Intercepts: 0.25, 0.50, 0.75, 0.99]
    E --> F[Run Quantile Matching Optimization Engine]
    F --> G[Extract Continuous Parameters: Gamma, Delta, Xi, Lambda]
    G --> H[Run Goodness-of-Fit Tests: Chi-Square, AD, AIC]
    H --> I[Conduct Physical Boundary and Feasibility Analysis]
    I --> J{Does Fitted Model Produce LNPL < 0?}
    J -- Yes --> K[Reject Johnson S_U Model: Physically Impossible Zone]
    J -- No --> L[Accept Model for Phase I Limit Superimposition]
    K --> M[Select Gamma Distribution as Optimal Alternative]
```

```R
# Industrial Quality Engineering - Lecture 6 Section 3
# Advanced Parametric Modeling: The Johnson Family of Distributions

# Prerequisites: Ensure map_data from Section 1 is active
# library(fitdistrplus)
# library(SuppDists)

# ==========================================
# 3.2 Quantile Matching Estimation (QME)
# ==========================================

# Step 1: Extract exploratory initial parameters and select Johnson family
initial_parms <- johnson.fit(map_data$Z_Axis)
print(initial_parms) # Outputs recommended family (e.g., SU) and 4 parameter approximations

# Step 2: Define specific quantile targets for the QME routine
# Use 0.99 instead of 1.00 to prevent numerical boundary failure exceptions
quantile_targets <- c(0.25, 0.50, 0.75, 0.99)

# Step 3: Execute final parameter tuning via Quantile Matching Estimation
fit.john <- fitdist(data = map_data$Z_Axis, 
                    distr = "Johnson", 
                    method = "qme",
                    probs = quantile_targets, 
                    start = list(gamma = initial_parms$parms[1],
                                 delta = initial_parms$parms[2],
                                 xi    = initial_parms$parms[3],
                                 lambda = initial_parms$parms[4]))

# Step 4: Extract Statistical Performance Metrics
gof.john <- gofstat(f = fit.john, fitnames = "Johnson")
cat("Johnson Chi-Square p-value:", gof.john$chisqpval, "\n")
cat("Johnson Anderson-Darling Status:", gof.john$ad, "\n")
cat("Johnson AIC Score:", gof.john$aic, "\n")


# ==========================================
# 3.3 Boundary Constraints Verification
# ==========================================

# Construct a density verification plot to check physical feasibility
# Set probability density on the Y-axis to enable curve superimposition
hist(map_data$Z_Axis, breaks = 10, freq = FALSE, col = "lightgray",
     main = "Physical Feasibility Diagnostic: Johnson SU Curve",
     xlab = "Coded Z-Axis Dimension", xlim = c(-2, 10))

# Superimpose the fitted continuous continuous density curve over the histogram
# The dJohnson density evaluation relies on the parameters calculated by the QME tool
curve(dJohnson(x, parms = initial_parms), 
      from = -2, to = 10, 
      col = "darkred", 
      lwd = 2, 
      add = TRUE)

# Visual Inspection Check: Observe whether the dark red curve extends into negative x territory
abline(v = 0, col = "black", lty = 2, lwd = 1.5)
```

## 4. Quantile-Based Control Limits and Non-Normal Individuals / Moving Range Charts

### 4.1 The Statistical Mechanics of Non-Normal Tolerance Limits
In traditional Shewhart control charting, control limits are established at $\mu \pm 3\sigma$ under the assumption that the underlying process follows a symmetric Normal distribution. This standard configuration ensures that exactly $99.73\%$ of the process data falls within the control limits, leaving an alpha risk ($\alpha$) of $0.00135$ (or $0.135\%$) in each tail. 

When dealing with a non-normal, skewed distribution—such as the Gamma model chosen for the MAP sensor individual values—using the standard deviation ($\sigma$) to calculate limits fails completely. Because the distribution is asymmetric, adding and subtracting $3\sigma$ creates incorrect control limits that do not match the true tail areas, resulting in high false alarm rates or missed out-of-control signals.

To maintain the exact standard $\alpha = 0.0027$ error rate across non-normal charts, we replace the standard $\pm 3\sigma$ calculation with exact quantile limits derived from the distribution's Cumulative Distribution Function ($CDF$). These natural tolerance limits represent the two position points on a distribution between which exactly $99.73\%$ of the process data falls. The limits are defined as:
* **Lower Natural Process Limit ($LNPL$):** The $0.135^{\text{th}}$ percentile of the fitted distribution ($p = 0.00135$).
* **Upper Natural Process Limit ($UNPL$):** The $99.865^{\text{th}}$ percentile of the fitted distribution ($p = 0.99865$, calculated by setting $p = 0.00135$ with the argument `lower.tail = FALSE`).

By applying these exact mathematical percentiles, the chart limits adjust perfectly to the skewness of the underlying process curve, ensuring that exactly $99.73\%$ of production data remains bounded during stable operation.

### 4.2 Parameter Extraction and Quantile Function Wrapping
To calculate these non-normal limits in R, the parameters from the fitted maximum likelihood models must be extracted and passed into their respective inverse cumulative distribution functions (the quantile functions). 

For the Gamma distribution modeling the individual measurements, the process follows a structured extraction loop:
1. The estimated parameters are retrieved from the fit object: the first value represents the shape parameter ($\alpha$) and the second value represents the rate parameter ($\beta$).
2. These parameter values are passed directly into the Gamma quantile function (`qgamma`).
3. The target probability values are configured using a baseline $p = 0.00135$ with `lower.tail = FALSE` to isolate both the lower and upper tails.
4. The `natural.tolerance` function within the `llocat` package evaluates this quantile function model to compile the formal limits into a unified object named `nt.gamma`.

To ensure these limits are mathematically sound and align with physical process constraints, they must be validated visually. This is accomplished by plotting the extracted $LNPL$ and $UNPL$ values directly onto the process histogram alongside the fitted continuous density curve (`dgamma`). This verification step ensures that the calculated limits match the actual data distribution and do not extend into physically impossible zones (such as values below zero).

### 4.3 Modeling the Companion Moving Range ($MR$) Distribution
An Individuals ($X$) control chart cannot be used alone on the factory floor; it must always be paired with a companion Moving Range ($MR$) chart to monitor process variability over time. The moving range is calculated by taking the absolute value of the differences between consecutive production lots:

$$
MR_t = |X_t - X_{t-1}|
$$

For the MAP sensor dataset, these calculated moving range values are stored in a dedicated vector named `mr.ms`. 

Even when individual measurements follow a multi-parameter distribution like Gamma or Weibull, the moving ranges represent the magnitude of successive differences. As a result, the moving range data exhibits an extreme positive skew with a high concentration near zero, closely tracking an Exponential profile.

To verify this behavior, a descriptive summary and histogram analysis are performed on the `mr.ms` vector. Once the data is confirmed to be exponential, a goodness-of-fit test is conducted to verify its exponentiality and calculate the single rate parameter ($\lambda_{MR} = 1/\mu_{MR}$). A dedicated function within the `llocat` package is then used to extract the exact exponential natural tolerance limits ($LNPL_{MR}$ and $UNPL_{MR}$). These limits are also checked visually by overlaying the exponential curve using the `hist.add.distribution.curve` function to ensure an accurate fit.

### 4.4 Constructing the Final Non-Normal Control Chart
Once the natural tolerance limits for both individual values and moving ranges are verified, the final non-normal control chart is generated using the specialized package function `spc.chart.variables.individual.and.movingrange.generic.simple`. 

The chart configuration uses a combination of quantile limits and a robust center line:

1. **The Individuals ($X$) Chart:**
   * **Center Line ($CL$):** The process **median** is used instead of the mean. In a highly skewed distribution, the mean is pulled heavily toward the elongated right tail, making it unrepresentative of the central process tendency. The median represents the true $50^{\text{th}}$ percentile checkpoint of the non-normal process.
   * **Control Limits:** The control limits are set directly to the extracted Gamma percentiles ($LCL_X = LNPL_{\text{Gamma}}$ and $UCL_X = UNPL_{\text{Gamma}}$).
2. **The Moving Range ($MR$) Chart:**
   * **Center Line ($CL$):** The center line is set to the standard center line of the exponential moving range distribution.
   * **Control Limits:** The control limits are set to the exact exponential quantile points ($LCL_{MR} = LNPL_{\text{Exponential}}$ and $UCL_{MR} = UNPL_{\text{Exponential}}$).

> **Tutor Insight:** > Pay close attention to why we swap the Mean ($\mu$) for the Median when establishing the Center Line ($CL$) on a non-normal Individuals chart. In a standard Normal chart, the mean and median are identical because the distribution is perfectly symmetric. However, in a heavily right-skewed distribution like Gamma, the long tail pulls the mean upward, positioning it well above the bulk of your data points. If you utilize the mean as your center line, more than half of your stable production points will look like they are running "below average," which distorts run-rule analysis. Using the Median ensures your center line represents the true $50^{\text{th}}$ percentile of your manufacturing process.

```mermaid
graph TB
    A[Extract Best-Fit Gamma Parameters: Shape & Rate] --> B[Configure Quantile Vector: p=0.00135, lower.tail=FALSE]
    B --> C[Execute Gamma Quantile Function qgamma via llocat]
    C --> D[Generate Natural Tolerance Object nt.gamma]
    D --> E[Verify Limits via Histogram Overlay with dgamma Density]
    E --> F["Calculate Raw Moving Ranges: mr.ms = |X_t - X_t-1|"]
    F --> G[Perform Descriptive Summary & Exponential Fit on mr.ms]
    G --> H[Extract Exponential Rate Parameter & Calculate Limits]
    H --> I[Initialize Final SPC Charting Routine]
    I --> J[Configure Individuals Chart: Center Line = Median, Limits = Gamma Quantiles]
    I --> K[Configure Moving Range Chart: Limits = Exponential Quantiles]
    J & K --> L[Generate Completed Non-Normal X / MR Control Chart]
```

```R
# Quantile-Based Control Limits and Non-Normal X / MR Chart Construction

# Prerequisites: Ensure fit.G (Gamma fit) from Section 2 is active in the environment
# library(fitdistrplus)
# library(llocat)

# ==========================================
# 4.2 Quantile Extraction and Gamma Limits
# ==========================================

# Extract the shape and rate parameter estimates from the Gamma fit object
gamma_shape <- fit.G$estimate[1]
gamma_rate  <- fit.G$estimate[2]

# Define the custom quantile evaluation wrapper for the Gamma distribution
# Sets alpha risk at 0.00135 per tail to match the 99.73% standard tolerance
gamma_quantile_fn <- function(p, lower.tail = FALSE) {
  qgamma(p, shape = gamma_shape, rate = gamma_rate, lower.tail = lower.tail)
}

# Compute the exact upper and lower natural process limits using llocat
nt.gamma <- natural.tolerance(f = gamma_quantile_fn, p = 0.00135, lower.tail = FALSE)
print(nt.gamma)

# Extract the specific numeric limits for deployment
lcl_X <- nt.gamma$LNPL
ucl_X <- nt.gamma$UNPL

# Visual Validation: Overlay the calculated limits on the process histogram
hist(map_data$Z_Axis, breaks = 10, freq = FALSE, col = "lightgray",
     main = "Gamma Limits Verification Histogram", xlab = "Coded Z-Axis Values")
abline(v = c(lcl_X, ucl_X), col = "blue", lty = 2, lwd = 2)
curve(dgamma(x, shape = gamma_shape, rate = gamma_rate), col = "darkblue", lwd = 2, add = TRUE)


# ==========================================
# 4.3 Moving Range Vector Modeling
# ==========================================

# Calculate successive absolute differences to extract the process moving ranges
mr.ms <- abs(diff(map_data$Z_Axis))

# Execute descriptive summary to check initial parameters
summary(mr.ms)

# Perform goodness-of-fit testing for exponentiality on the MR vector
fit.mr_exp <- fitdist(data = mr.ms, distr = "exp", method = "mle")
mr_rate <- fit.mr_exp$estimate[1]

# Calculate exact exponential natural tolerance limits for the MR chart
exponential_quantile_fn <- function(p, lower.tail = FALSE) {
  qexp(p, rate = mr_rate, lower.tail = lower.tail)
}
nt.mr_exp <- natural.tolerance(f = exponential_quantile_fn, p = 0.00135, lower.tail = FALSE)

lcl_MR <- nt.mr_exp$LNPL
ucl_MR <- nt.mr_exp$UNPL

# Visual Validation for Moving Range Fit
hist(mr.ms, breaks = 10, freq = FALSE, col = "lightgray",
     main = "Moving Range Exponential Fit Validation", xlab = "Moving Range Values")
abline(v = c(lcl_MR, ucl_MR), col = "red", lty = 2, lwd = 2)
hist.add.distribution.curve(data = mr.ms, distr = "exp", rate = mr_rate, col = "darkred")


# ==========================================
# 4.4 Final Non-Normal Control Chart Construction
# ==========================================

# Establish the process median as the robust individual chart center line
center_median <- median(map_data$Z_Axis)

# Generate the non-normal individuals and moving range control chart
spc.chart.variables.individual.and.movingrange.generic.simple(
  data.x       = map_data$Z_Axis,
  data.mr      = mr.ms,
  cl.x         = center_median,
  lcl.x        = lcl_X,
  ucl.x        = ucl_X,
  lcl.mr       = lcl_MR,
  ucl.mr       = ucl_MR,
  main.x       = "Individuals Chart (Gamma Distributed Limits)",
  main.mr      = "Moving Range Chart (Exponential Distributed Limits)"
)
```

## 5. Calculation of Natural Tolerance Limits for Fitted Distributions

### 5.1 Theoretical Framework of Natural Process Tolerance Limits
When a manufacturing process exhibits non-normal behavior and cannot be effectively transformed, traditional Shewhart control limits calculated via $\mu \pm 3\sigma$ become invalid. To accurately establish Phase I baseline boundaries without distorting tail risks, we compute the **Natural Process Tolerance Limits** ($NTL$). 

The natural tolerance limits are defined mathematically as the two precise quantile points or position points on a probability distribution between which exactly $99.73\%$ of the process data will fall. This threshold ensures that under stable operating conditions, the total alpha risk ($\alpha = 0.0027$) matches standard statistical quality control practices. To determine the final control limits, the natural tolerance of each candidate parametric distribution must be calculated and systematically compared. The engineer must evaluate both the numerical limits produced and how well the distribution models the critical tail regions of the data.

### 5.2 Quantile Estimation and Parameterization of the Johnson Family
To compute the natural tolerance limits for a fitted distribution, we construct a customized quantile function wrapper in R utilizing the specific parameters estimated from the data. For the Johnson family of curves, this involves extracting four distinct parameters:
* **Gamma ($\gamma$):** The first shape parameter.
* **Delta ($\delta$):** The second shape parameter.
* **Xi ($\xi$):** The process location parameter.
* **Lambda ($\lambda$):** The process scale parameter.

To extract both the lower and upper limits simultaneously from the inverse cumulative distribution function, the probability values must be properly isolated. First, a target baseline probability value ($p = 0.00135$) is defined for use within the quantile function. Second, the lower tail area parameter is explicitly configured as `lower.tail = FALSE`. Passing $p = 0.00135$ with `lower.tail = FALSE` through the model parameters instructs R to compute the exact positions for both the lower and upper boundaries.

The custom wrapper passes these configured inputs into the specialized Johnson quantile function (`qJohnson`). This wrapper function is then executed within the `natural.tolerance` engine from the `LOLcat` package. The engine processes the function to generate a unified output object named `nt.john`, from which the explicit Lower Natural Process Limit ($LNPL$) and Upper Natural Process Limit ($UNPL$) are pulled for engineering evaluation.

### 5.3 Visual Boundary Validation and Physical Constraints
Before deploying any calculated natural tolerance limits to a live factory control chart, they must be validated visually against the empirical distribution of the raw process data. This validation is performed by generating an empirical frequency histogram of the `mapsensor` data and plotting the calculated $LNPL$ and $UNPL$ values directly over it. The continuous probability density function of the distribution is then plotted over the top of the histogram using the `plot` function combined with the density function (`dJohnson`). To properly capture and display the full behavior of the curve, the engineer must iteratively adjust the $x$-limit (`xlim`) and $y$-limit (`ylim`) values. For the Johnson unbounded curve, the evaluation range for $x$ must be varied from $-2$ to $10$.

During visual and numerical inspection of the Johnson unbounded curve fit, a fundamental conflict with physical manufacturing reality is revealed:
* The continuous probability density function curve drops below zero on the horizontal axis.
* The model yields a negative value for the Lower Natural Process Limit ($LNPL < 0$).

Because the MAP sensor z-axis dataset represents physical spatial measurements that cannot logistically be less than zero, an $LNPL$ in negative territory makes no sense for the process data. Consequently, despite its mathematical flexibility, the Johnson unbounded distribution is determined to be the wrong fit for this manufacturing process.

### 5.4 Quantile Extraction Loop for Gamma and Alternative Distributions
Because the Johnson curve fails physical boundary validation, the parameter extraction and quantile evaluation loop must be applied to the remaining candidate distributions. For the Gamma distribution, the extraction follows a structured workflow:

1. **Parameter Extraction:** The shape parameter ($\alpha$) and the rate parameter ($\beta$) are isolated from the maximum likelihood estimation output. The first value is extracted for the shape, and the second value is extracted for the rate.
2. **Quantile Function Construction:** These extracted parameter values are passed directly into the standard Gamma quantile function (`qgamma`).
3. **Natural Tolerance Execution:** The target risk profile is set identically to the previous model, using a baseline probability of $0.00135$ and specifying `lower.tail = FALSE`. This quantile function is processed through the `natural.tolerance` function to generate a dedicated output object named `nt.gamma`.
4. **Limit Isolation:** The resulting lower natural process limit is pulled out to serve as the lower control limit ($LCL$) for the individuals chart, and the upper natural process limit is pulled out to serve as the upper control limit ($UCL$).

To verify that these Gamma limits align with physical constraints, a confirmation histogram is constructed. The histogram is configured with its first midpoint explicitly set at $0$ to respect the non-negative boundary, a descriptive title is added, and the vertical axis is configured to output probability density. Finally, the continuous Gamma density function curve is plotted over the top of the histogram to confirm visual alignment. This complete parameterization, limit extraction, and visual validation process is repeated systematically for the exponential distribution, the Weibull distribution, and the Log-Normal distribution to identify the optimal model.

---

### Process Flowchart: Natural Tolerance Limit Calculation and Validation Pipeline

```mermaid
graph TD
    A[Establish Risk Baseline: p=0.00135, lower.tail=FALSE] --> B[Extract Fitted Model Parameters from Phase I Data]
    B --> C[Construct Parametric Quantile Wrapper Function]
    C --> D[Execute LOLcat::natural.tolerance Function]
    D --> E[Extract Numeric Limits: LNPL & UNPL]
    E --> F[Generate Frequency Density Histogram of Process Data]
    F --> G[Overlay Continuous Probability Density Curve via plot/curve]
    G --> H{Verify Tail Alignment & Physical Boundaries}
    H -->|Boundary Mismatch: e.g., LNPL < 0| I[Reject Distribution Model]
    H -->|Valid Boundary & Clean Tail Alignment| J[Retain Limits for Control Chart Comparison]
```

```R
# Industrial Quality Engineering - Lecture 6 Section 5
# Calculation of Natural Tolerance Limits for Fitted Distributions

# Prerequisites: Ensure the fit objects and 'mapsensor' data are loaded
# library(fitdistrplus)
# library(LOLcat)

# ==========================================
# 5.2 Johnson Family Quantile Extraction
# ==========================================

# Extract the four fitted parameters from the Johnson parameters object
j_gamma  <- parms$estimates["gamma"]
j_delta  <- parms$estimates["delta"]
j_xi     <- parms$estimates["xi"]
j_lambda <- parms$estimates["lambda"]

# Define the inverse cumulative distribution (quantile) function for the Johnson curve
johnson_quantile_fn <- function(p, lower.tail = FALSE) {
  qJohnson(p, gamma = j_gamma, delta = j_delta, xi = j_xi, lambda = j_lambda, lower.tail = lower.tail)
}

# Calculate exact Natural Process Tolerance Limits using LOLcat
nt.john <- natural.tolerance(f = johnson_quantile_fn, p = 0.00135, lower.tail = FALSE)
print(nt.john)

# ==========================================
# 5.3 Visual Boundary Validation (Johnson)
# ==========================================

# Generate the validation histogram with extended x-axis limits to inspect the tail
hist(mapsensor$z_axis, freq = FALSE, col = "lightgray", breaks = 10, xlim = c(-2, 10),
     main = "Johnson Distribution Limits Verification", xlab = "Coded Z-Axis Values")

# Add vertical dashed lines indicating the calculated natural tolerance limits
abline(v = c(nt.john$LNPL, nt.john$UNPL), col = "red", lty = 2, lwd = 2)

# Overlay the theoretical continuous probability density function over the range -2 to 10
plot(function(x) dJohnson(x, gamma = j_gamma, delta = j_delta, xi = j_xi, lambda = j_lambda), 
     from = -2, to = 10, add = TRUE, col = "darkred", lwd = 2)


# ==========================================
# 5.4 Gamma Distribution Quantile Extraction
# ==========================================

# Pull out the first parameter value for shape and the second parameter value for rate
gamma_shape <- fit.G$estimate[1]
gamma_rate <- fit.G$estimate[2]

# Define the inverse cumulative distribution function wrapper for the Gamma curve
gamma_quantile_fn <- function(p, lower.tail = FALSE) {
  qgamma(p, shape = gamma_shape, rate = gamma_rate, lower.tail = lower.tail)
}

# Execute the natural tolerance function to establish Gamma process boundaries
nt.gamma <- natural.tolerance(f = gamma_quantile_fn, p = 0.00135, lower.tail = FALSE)
print(nt.gamma)

# Isolate the explicit limits to be used for individuals control charting
lcl_X <- nt.gamma$LNPL
ucl_X <- nt.gamma$UNPL

# Visual Validation Histogram for the Gamma Distribution Model
hist(mapsensor$z_axis, freq = FALSE, col = "lightgray", breaks = 10, 
     include.lowest = TRUE, right = FALSE,
     main = "Gamma Distribution Limits Verification", xlab = "Coded Z-Axis Values")

# Configure the histogram with the first midpoint explicitly forced to zero
# Note: Iterative xlim/ylim adjustments may be applied here for optimal range view
abline(v = c(lcl_X, ucl_X), col = "blue", lty = 2, lwd = 2)

# Overlay the continuous Gamma probability density curve over the histogram
curve(dgamma(x, shape = gamma_shape, rate = gamma_rate), col = "darkblue", lwd = 2, add = TRUE)
```


---

## 1. Introduction to Parameter-Driven Distribution Fitting

### 1.1 Theoretical Rationale: Beyond Standard Transformations
[cite_start]When process data exhibits substantial non-normality, standard Shewhart control charts can generate misleading signals due to the invalid assumption of underlying normality[cite: 9, 12]. [cite_start]If the data cannot be normalized using standard mathematical transformations (such as the Box-Cox family) and does not inherently reflect a known mechanistic mathematical model, a parameter-driven distribution fitting approach must be executed[cite: 3]. [cite_start]This approach leverages specialized software to map empirical data to specific continuous parametric families of distributions, including the Gamma, Weibull, and Johnson families[cite: 3].

[cite_start]The selection and parameterization of these distributions is an iterative process[cite: 16]. [cite_start]Different statistical software packages utilizing identical estimation techniques (e.g., Maximum Likelihood Estimation or Quantile Matching) may yield slightly varied parameter outputs[cite: 16]. [cite_start]Furthermore, in scenarios where no single distribution provides an ideal global fit, practitioners must evaluate and choose a model based on whether accuracy is more critical in the extreme tail regions or the central portion of the distribution[cite: 17].

### 1.2 Case Study Profile: Manifold Absolute Pressure (MAP) Sensor Z-Axis Analysis
[cite_start]To demonstrate the deployment of distribution fitting in statistical process control, we analyze an industrial manufacturing process from a major automobile manufacturer[cite: 4]. [cite_start]The process produces a Manifold Absolute Pressure (MAP) sensor, which serves as the critical electronic link between the vehicle's Powertrain Control Module (PCM) and the internal combustion engine[cite: 4].

[cite_start]The physical architecture of the MAP sensor features a ceramic substrate populated with surface-mounted components[cite: 5]. [cite_start]The geometric placement of these components is functionally critical and is tracked systematically along the $x$, $y$, and $z$ axes relative to established datum reference points[cite: 5, 6]. [cite_start]The tracking dataset, `mapsensor.dat`, contains $z$-axis spatial measurements obtained from 50 consecutive production lots[cite: 7, 20]. [cite_start]The physical engineering specifications for this dimensional characteristic are established at $0.9500 \pm 0.4000$, with data coded in thousandths of an inch[cite: 8].

### 1.3 Initial Phase Diagnostics: Normality Analysis and Control Chart Distortion
[cite_start]Constructing an initial Shewhart Individuals ($X$) and Moving Range ($MR$) control chart directly on the raw observed data reveals severe structural anomalies[cite: 9, 21]. [cite_start]The initial $X$ chart shows multiple data points breaching the Upper Control Limit ($UCL$) while the remaining data points systematically avoid the Lower Control Limit ($LCL$)[cite: 9]. [cite_start]A cursory review of this traditional configuration reveals a highly suspicious $LCL$ that fails to align logically with the boundaries of the observed data[cite: 10].

[cite_start]Executing a formal normality analysis and generating a frequency histogram isolates the root cause of this chart distortion: the process data is highly skewed and fails standard statistical thresholds for kurtosis[cite: 11, 12]. 

> **Tutor Insight:** Applying standard Shewhart $3\sigma$ control limits to heavily skewed data creates severe operational challenges. [cite_start]Because Shewhart charts assume an underlying symmetric normal distribution, a positively skewed distribution pushes the actual process tail beyond the theoretical $UCL$, triggering false alarms (inflated Type I error)[cite: 9]. [cite_start]Conversely, the calculated $LCL$ can drop below zero or into a physically impossible zone, rendering it useless for detecting process improvements or systematic shifts (inflated Type II error)[cite: 10]. [cite_start]Inversion of the cumulative distribution function (CDF) from a fitted parametric family represents the statistically rigorous method to correct these control limit distortions[cite: 15, 127].

[cite_start]While exploratory testing indicates that this specific dataset can pass an exponential goodness-of-fit threshold, evaluating a broader selection of alternative skewed distributions (such as Gamma, Weibull, and Log-Normal) provides the necessary foundation for robust, long-term process optimization[cite: 13, 23].

```mermaid
graph TB
    A[Collect 50 Lots of MAP Sensor Z-Axis Data] --> B[Generate Initial Shewhart X & MR Chart]
    B --> C[Analyze Control Chart Architecture]
    C --> D{Data Points Out of Control & Avoiding LCL?}
    D -- Yes --> E[Execute Normality & Histograms Diagnostics]
    D -- No --> F[Maintain Standard Shewhart Limits]
    E --> G{Data Normally Distributed?}
    G -- Yes --> F
    G -- No --> H[Attempt Mathematical Transformations]
    H --> I{Transformation Successful?}
    I -- Yes --> J[Construct Standard Charts on Transformed Data]
    I -- No --> K[Initiate Parameter-Driven Distribution Fitting]
    K --> L[Evaluate Parametric Families: Exponential, Gamma, Weibull, Log-Normal, Johnson]
```

```R
# Initialization and Diagnostic Phase for Non-Normal Process Data

# 1. Package Installation and Environmental Setup
# fitdistrplus: Used for parametric distribution fitting and estimation
# SuppDists: Supplemental distributions, specifically providing the Johnson family
install.packages("fitdistrplus")
install.packages("SuppDists")

library(fitdistrplus)
library(SuppDists)

# 2. Data Ingestion
# Read the MAP sensor z-axis dimensional values (50 consecutive production lots)
map_data <- read.table("mapsensor.dat", header = FALSE)
colnames(map_data) <- c("Z_Axis")

# Verify data structure and point count
print(str(map_data))
print(length(map_data$Z_Axis))

# 3. Initial Baseline Visualizations (Not Recommended as a Primary Step)
# Constructing a preliminary chart provides a baseline visual of data behavior
plot(map_data$Z_Axis, type = "b", main = "Initial X Chart Baseline", 
     xlab = "Consecutive Production Lots", ylab = "Z-Axis Value (Thousandths of an inch)")

# 4. Diagnostic Phase: Shape and Normality Analysis
# Calculate core descriptive statistics to evaluate Skewness and Kurtosis
summary_stats <- summary(map_data$Z_Axis)
print(summary_stats)

# Generate a frequency histogram to examine empirical distribution shape
hist(map_data$Z_Axis, breaks = 10, col = "lightgray", freq = TRUE,
     main = "Process Frequency Histogram: MAP Sensor Z-Axis",
     xlab = "Coded Z-Axis Dimension")
```

## 2. Goodness-of-Fit (GoF) Framework for Continuous Distributions

### 2.1 Single Distribution Modeling (The Exponential Baseline)
[cite_start]To establish a analytical baseline for non-normal process adjustment, a goodness-of-fit test is performed on a single distribution model[cite: 25, 27]. [cite_start]The initial candidate evaluated for the MAP sensor dataset is the Exponential distribution[cite: 26]. [cite_start]Parametric modeling is executed using the `fitdistrplus` package via its core `fitdist` function[cite: 28]. [cite_start]This function requires two primary arguments: the target empirical vector and a character string defining the target parametric family[cite: 29, 30].

[cite_start]The fitting engine applies the Maximum Likelihood Estimation (MLE) method to determine the distribution parameters[cite: 37]. For the Exponential distribution, MLE optimizes the single rate parameter $\lambda$, where:

$$
\lambda = \frac{1}{\mu}
$$

[cite_start]This rate parameter represents the reciprocal of the process mean[cite: 38]. [cite_start]The resulting model object is stored systematically as `fit.exp`[cite: 36].

### 2.2 Mathematical and Graphic GoF Evaluators

#### 2.2.1 Statistical Mechanics: Chi-Square, Anderson-Darling, and AIC
[cite_start]Evaluating the accuracy of a fitted distribution requires computing formal goodness-of-fit statistics[cite: 39]. [cite_start]These metrics are extracted using specialized functions to isolate specific test behaviors[cite: 42]:

* [cite_start]**Chi-Square ($\chi^2$) Distributional Test**: This test categorizes continuous data into bins and tracks departures from expected values, outputting a formal $p$-value[cite: 43]. [cite_start]This $p$-value indicates whether the null hypothesis—that the data follows the specified distribution—can be rejected[cite: 44].
* [cite_start]**Anderson-Darling (AD) Test**: This test assesses discrepancies across the entire distribution but places heavy mathematical weight on the tail regions[cite: 45]. [cite_start]In this software configuration, rather than providing a continuous $p$-value, it outputs a binary determination of "rejected" or "not rejected" at standard significance thresholds[cite: 45, 46].
* [cite_start]**Akaike Information Criterion (AIC)**: This information-theoretic metric penalizes model complexity against goodness-of-fit[cite: 47]. [cite_start]The absolute value has no inherent meaning; instead, a lower relative AIC score indicates a superior parametric fit with minimized information loss[cite: 47, 48].

#### 2.2.2 Graphical Diagnostics
[cite_start]Statistical tests must be verified visually using graphical diagnostics[cite: 49]. [cite_start]Four standard distribution plots are generated to analyze different aspects of the fit[cite: 49, 52, 53, 54]:

* [cite_start]**Cumulative Distribution Function (CDF) Comparison**: This plot superimposes the theoretical continuous CDF curve against the empirical step-function points[cite: 49]. [cite_start]Closer alignment between the empirical points and the theoretical curve indicates a stronger parametric fit[cite: 51].
* [cite_start]**Probability Density Function (PDF) Comparison**: This diagnostic superimposes the theoretical continuous density curve over the empirical process histogram to check for alignment in skewness and peak density[cite: 52].
* [cite_start]**Quantile-Quantile (Q-Q) Plot**: This plot pairs theoretical quantiles calculated from the fitted distribution against the actual sorted empirical quantiles[cite: 53]. [cite_start]Deviations from the reference line highlight localized fitting failures[cite: 53, 55].
* [cite_start]**Probability-Probability (P-P) Plot**: This plot maps empirical probabilities against theoretical cumulative probabilities[cite: 54]. [cite_start]It is highly sensitive to fitting discrepancies in the central portion of the distribution[cite: 54, 55].

> **Tutor Insight:** In industrial Statistical Process Control (SPC), the selection of a Goodness-of-Fit metric depends heavily on the operational objective. While the Chi-Square test evaluates global structural alignment and the P-P plot monitors the central process mean, quality control engineers prioritize the Anderson-Darling test and Q-Q plots. Control chart limits are calculated from extreme tail percentiles (e.g., the $0.135^{\text{th}}$ and $99.865^{\text{th}}$ percentiles). A distribution that fits the central peak well but fails in the tails will introduce significant error into your control limits, leading to frequent false alarms or missed out-of-control signals.

### 2.3 Multi-Distribution Comparative Analysis (Weibull, Gamma, and Log-Normal)
[cite_start]Because manufacturing variations often display positive skewness, alternative continuous families must be tested simultaneously to identify the optimal model[cite: 57, 61]. [cite_start]The evaluation is expanded to include the Gamma, Weibull, and Log-Normal families, all of which are available in base R's `stats` package[cite: 32, 33, 59, 60]. 

[cite_start]Each distribution is fitted via MLE, and their respective outputs are assigned to separate objects: `fit.W` for Weibull, `fit.G` for Gamma, and `fit.LN` for Log-Normal[cite: 64, 65]. [cite_start]To streamline evaluation, these objects are aggregated into a single list using the collection function `c()` to compute combined summary statistics[cite: 66, 67, 70, 71].

The combined statistical analysis reveals clear performance differences across the models:
* [cite_start]The Chi-Square $p$-values show that all four candidates are mathematically viable models[cite: 74].
* [cite_start]The Anderson-Darling test rejects the Exponential baseline[cite: 75]. [cite_start]The Log-Normal computation is omitted due to mathematical boundary constraints, while the Gamma and Weibull families are successfully "not rejected"[cite: 75].
* [cite_start]Comparing the Akaike Information Criterion scores reveals that the Gamma distribution achieves the lowest value, identifying it as the mathematically superior model[cite: 76, 77, 78].

[cite_start]Visual confirmation across the multiple models supports these statistical findings[cite: 78, 79]. [cite_start]In the aggregated plots, the empirical data points are plotted alongside color-coded curves: a solid red line for Exponential, green dashes for Weibull, small dark blue dashes for Gamma, and an aqua dash pattern for Log-Normal[cite: 83, 84, 85]. [cite_start]The multi-model Q-Q and P-P plots confirm that both the Weibull and Gamma distributions follow the empirical data closely, with the Gamma distribution showing the most accurate fit in the critical tail regions[cite: 86, 91].

The rule of thumb is to choose the distribution with the lowest AIC[cite: 165], then conduct statistical test to validate. The selection of fit requires checking three independent layers:

| Layer | Diagnostic Tool | Evaluation Objective | Operational Metric |
| :--- | :--- | :--- | :--- |
| **1. Relative Superiority** | AIC | [cite_start]Ranks the candidate models against each other to find the most parsimonious fit[cite: 48, 77]. | [cite_start]**Lowest relative value** indicates the best candidate model[cite: 47, 77]. |
| **2. Absolute Feasibility** | Chi-Square ($\chi^2$) & Anderson-Darling (AD) | [cite_start]Validates whether the chosen candidate model is mathematically plausible or fundamentally flawed[cite: 43, 45]. | [cite_start]**$\chi^2$ $p$-value > 0.05** and **AD "Not Rejected"** status[cite: 44, 75]. |
| **3. Tail Region Fidelity** | Quantile-Quantile (Q-Q) Plots | [cite_start]Inspects localized fit behavior specifically at the extreme tail boundaries[cite: 53, 91]. | [cite_start]**Visual alignment** of empirical points along the theoretical reference line at the upper/lower tails[cite: 55, 91]. |

```mermaid
graph TB
    A[Initiate GoF Framework for Continuous Distributions] --> B[Fit Exponential Distribution via MLE]
    B --> C[Extract GoF Statistics: Chi-Square p-value, AD Test, AIC]
    C --> D[Generate Graphical Diagnostics: CDF, PDF, Q-Q, P-P]
    D --> E[Expand Analysis to Multi-Distribution Framework]
    E --> F[Fit Weibull fit.W, Gamma fit.G, Log-Normal fit.LN via MLE]
    F --> G[Aggregate Models into a Unified List using c Function]
    G --> H[Execute Consolidated gofstat Calculation]
    H --> I[Analyze Numerical Criteria]
    I --> I1[Chi-Square: All candidates viable]
    I --> I2[AD Test: Rejects Exponential; Gamma & Weibull Not Rejected]
    I --> I3[AIC Score: Gamma distribution achieves minimum value]
    I --> J[Generate Consolidated Visual Curves]
    J --> K[Evaluate Tail Regions on Multi-Model Q-Q & P-P Plots]
    K --> L[Select Gamma Distribution for Individuals Limit Calculation]
```

**IMPORTANT**: For newer version of ```fitdistrplus```, the below code will be needed to call ```mmedist()``` to provide the initial start parameter of search for ```fitdist()``` of respective continuous distribution. 


```R
# Goodness-of-Fit (GoF) Framework Implementation (Single & Multi-Distribution)

# Prerequisites: Ensure map_data object from Section 1 is loaded in environment
# map_data <- read.table("mapsensor.dat", header = FALSE)
# colnames(map_data) <- c("Z_Axis")

# ==========================================
# 2.1 Single Distribution Modeling: Exponential
# ==========================================

# Fit the empirical data to an Exponential distribution using MLE
fit.exp <- fitdist(data = map_data$Z_Axis, distr = "exp", method = "mle")

# Display the maximum likelihood parameter estimate (rate = 1/mean)
print(summary(fit.exp))

# Extract standalone goodness-of-fit statistics for the Exponential model
gof.exp <- gofstat(f = fit.exp, fitnames = "exponential")

# Output individual metrics to console
cat("Exponential Chi-Square p-value:", gof.exp$chisqpval, "\n")
cat("Exponential Anderson-Darling Result:", gof.exp$ad, "\n")
cat("Exponential AIC Score:", gof.exp$aic, "\n")

# Base Single-Distribution Visual Diagnostics
# Generates a 2x2 grid displaying Density, CDF, Q-Q, and P-P comparisons
plot(fit.exp)


# ==========================================
# 2.3 Multi-Distribution Comparative Analysis
# ==========================================

# Fit alternative positively-skewed distributions available in base R stats
fit.W  <- fitdist(data = map_data$Z_Axis, distr = "weibull", method = "mle")
fit.G  <- fitdist(data = map_data$Z_Axis, distr = "gamma", method = "mle")
fit.LN <- fitdist(data = map_data$Z_Axis, distr = "lnorm", method = "mle")

# Consolidate all fitted models into a single collection for evaluation
model_list <- list(fit.exp, fit.W, fit.G, fit.LN)
model_names <- c("exponential", "weibull", "gamma", "lnorm")

# Calculate comprehensive statistical metrics across all 4 candidates
gof.out <- gofstat(f = model_list, fitnames = model_names)

# Display complete GoF summary matrix (Chi-sq, AD, and AIC rankings)
print(gof.out)


# Consolidated Graphical Diagnostics for Multi-Model Selection
# 1. Multi-Model Cumulative Distribution Function (CDF) Comparison
cdfcomp(ft = model_list, 
        legendtext = model_names, 
        main = "Empirical vs. Theoretical CDFs",
        col = c("red", "green", "darkblue", "aquamarine"),
        lty = c(1, 2, 3, 4))

# 2. Multi-Model Probability Density Function (PDF) Comparison
denscomp(ft = model_list, 
         legendtext = model_names,
         main = "Empirical Histograms vs. Theoretical Densities",
         col = c("red", "green", "darkblue", "aquamarine"))

# 3. Multi-Model Quantile-Quantile (Q-Q) Plot (Critical for Tail Inspection)
qqcomp(ft = model_list, 
       legendtext = model_names,
       main = "Theoretical vs. Empirical Quantiles (Q-Q Plot)",
       col = c("red", "green", "darkblue", "aquamarine"))

# 4. Multi-Model Probability-Probability (P-P) Plot (Central Tendency Inspection)
ppcomp(ft = model_list, 
       legendtext = model_names,
       main = "Theoretical vs. Empirical Probabilities (P-P Plot)",
       col = c("red", "green", "darkblue", "aquamarine"))
```

```R
#Example of calling mmedist() before calling fitdist() for Gamma

# 1. Run mmedist() first to get smart, data-driven starting values
mme_results <- mmedist(my_data, "gamma")
smart_starts <- mme_results$estimate

# 2. Pass those exact smart_starts into fitdist() 
final_fit <- fitdist(my_data, "gamma", start = as.list(smart_starts))

```


## 3. Advanced Parametric Modeling: The Johnson Family of Distributions

### 3.1 Mathematical Architecture and Transformation Mechanics
[cite_start]The Johnson system of distributions represents a highly versatile empirical framework capable of modeling a wide array of non-normal continuous data structures[cite: 277]. [cite_start]Rather than deriving a probability density function from underlying physical principles, the Johnson system operates by applying a monotonic transformation to map a non-normal process variable $X$ directly to a standard normal variable $Z \sim N(0, 1)$[cite: 278]. 

The general architectural equation for the Johnson transformation is expressed as:

$$
Z = \gamma + \delta \cdot f\left(\frac{X - \xi}{\lambda}\right)
$$

Where:
* [cite_start] $\gamma$ is the first shape parameter[cite: 282].
* [cite_start] $\delta$ is the second shape parameter ($\delta > 0$)[cite: 282].
* [cite_start] $\xi$ is the continuous location parameter[cite: 282].
* [cite_start] $\lambda$ is the continuous scale parameter ($\lambda > 0$)[cite: 282].

[cite_start]The system organizes the mathematical universe into distinct functional families based on the choice of the transformation function $f(y)$[cite: 278]:
1. [cite_start]**Unbounded Family ($S_U$):** Designed for data fields whose values can theoretically extend to infinity in both directions ($-\infty < X < \infty$)[cite: 279]. 
2. [cite_start]**Bounded Family ($S_B$):** Tailored for data sets constrained by explicit physical boundaries on the lower tail, upper tail, or both tails ($\xi < X < \xi + \lambda$)[cite: 280].
3. [cite_start]**Log-Normal Family ($S_L$):** Maps directly to a standard log-normal profile ($X > \xi$)[cite: 281].

> [cite_start]**Tutor Insight:** Note an important correction regarding a common transposition error found in introductory literature and lecture delivery[cite: 279, 280]. [cite_start]The unbounded family ($S_U$) uses the inverse hyperbolic sine transformation, $f(y) = \sinh^{-1}(y)$, which allows the domain to span infinitely[cite: 279, 280]. [cite_start]Conversely, the bounded family ($S_B$) relies on the logit (logistic) transformation, $f(y) = \ln\left(\frac{y}{1-y}\right)$, which mathematically compresses an infinite normal distribution into a strictly finite interval $[ \xi, \xi + \lambda ]$[cite: 279, 280]. Accurate mathematical definition of these functions is essential when deploying automated optimization algorithms to prevent boundary convergence failures.

### 3.2 Quantile Matching Estimation (QME) Implementation in R
[cite_start]When fitting a Johnson distribution to process data, traditional Maximum Likelihood Estimation (MLE) often encounters severe numerical convergence obstacles due to the high inter-dependence of its four parameters[cite: 220, 282]. [cite_start]Consequently, Quantile Matching Estimation (QME) is utilized as the preferred optimization framework[cite: 297]. 

The implementation process follows a precise two-stage computing model:
1. [cite_start]**Initial Parameter Discovery:** The `johnson.fit` function from the `SuppDists` package performs an exploratory analysis on the empirical dataset to select the most appropriate Johnson family and generate baseline parameter estimates[cite: 284, 290, 291]. [cite_start]For the MAP sensor dataset, this function isolates an unbounded ($S_U$) curve layout[cite: 293].
2. [cite_start]**Quantile Matching Optimization:** The calculated initial parameters are passed into the `fitdist` function within the `fitdistrplus` package[cite: 294, 296]. [cite_start]Rather than evaluating every individual data point, the optimization engine optimizes parameter matching at four specific percentiles: $25\%$, $50\%$, $75\%$, and $99\%$[cite: 297]. [cite_start]The upper limit is set at $0.99$ because setting it exactly to $1.00$ implies a $100^{\text{th}}$ percentile limit, which creates an unresolvable mathematical boundary error in an unbounded continuous distribution[cite: 298].

### 3.3 Boundary Constraints and Physical Feasibility Verification
[cite_start]Once the QME engine finishes optimizing, the resulting mathematical model must be verified against physical process constraints before calculating control limits[cite: 311]. [cite_start]In our MAP sensor case study, while the Johnson $S_U$ model may deliver acceptable absolute goodness-of-fit metrics (such as a viable Chi-Square $p$-value and a low AIC score), visual density plots reveal a major flaw[cite: 303, 306]. [cite_start]The optimized Johnson $S_U$ curve assigns positive probability density to negative values, resulting in a theoretical lower natural process limit ($LNPL$) that falls below zero ($LNPL < 0$)[cite: 307]. [cite_start]Because the MAP sensor $z$-axis spatial dimension measures physical thickness coded in positive integers, a negative measurement is physically impossible[cite: 191, 306, 308]. [cite_start]This demonstrates that a distribution can be mathematically optimal while remaining physically invalid for factory deployment[cite: 306, 308]. [cite_start]As a result, the Johnson $S_U$ distribution is rejected, and the Gamma distribution is selected as the optimal model for the Individuals chart[cite: 350].

```mermaid
graph TB
    A[Execute johnson.fit via SuppDists Package] --> B[Extract Initial Structural Shape Parameters]
    B --> C[Determine Target Johnson Curve Family: S_U Unbounded]
    C --> D[Initialize fitdist Optimization with method='qme']
    D --> E[Define Fixed Quantile Intercepts: 0.25, 0.50, 0.75, 0.99]
    E --> F[Run Quantile Matching Optimization Engine]
    F --> G[Extract Continuous Parameters: Gamma, Delta, Xi, Lambda]
    G --> H[Run Goodness-of-Fit Tests: Chi-Square, AD, AIC]
    H --> I[Conduct Physical Boundary and Feasibility Analysis]
    I --> J{Does Fitted Model Produce LNPL < 0?}
    J -- Yes --> K[Reject Johnson S_U Model: Physically Impossible Zone]
    J -- No --> L[Accept Model for Phase I Limit Superimposition]
    K --> M[Select Gamma Distribution as Optimal Alternative]
```

```R
# Industrial Quality Engineering - Lecture 6 Section 3
# Advanced Parametric Modeling: The Johnson Family of Distributions

# Prerequisites: Ensure map_data from Section 1 is active
# library(fitdistrplus)
# library(SuppDists)

# ==========================================
# 3.2 Quantile Matching Estimation (QME)
# ==========================================

# Step 1: Extract exploratory initial parameters and select Johnson family
initial_parms <- johnson.fit(map_data$Z_Axis)
print(initial_parms) # Outputs recommended family (e.g., SU) and 4 parameter approximations

# Step 2: Define specific quantile targets for the QME routine
# Use 0.99 instead of 1.00 to prevent numerical boundary failure exceptions
quantile_targets <- c(0.25, 0.50, 0.75, 0.99)

# Step 3: Execute final parameter tuning via Quantile Matching Estimation
fit.john <- fitdist(data = map_data$Z_Axis, 
                    distr = "Johnson", 
                    method = "qme",
                    probs = quantile_targets, 
                    start = list(gamma = initial_parms$parms[1],
                                 delta = initial_parms$parms[2],
                                 xi    = initial_parms$parms[3],
                                 lambda = initial_parms$parms[4]))

# Step 4: Extract Statistical Performance Metrics
gof.john <- gofstat(f = fit.john, fitnames = "Johnson")
cat("Johnson Chi-Square p-value:", gof.john$chisqpval, "\n")
cat("Johnson Anderson-Darling Status:", gof.john$ad, "\n")
cat("Johnson AIC Score:", gof.john$aic, "\n")


# ==========================================
# 3.3 Boundary Constraints Verification
# ==========================================

# Construct a density verification plot to check physical feasibility
# Set probability density on the Y-axis to enable curve superimposition
hist(map_data$Z_Axis, breaks = 10, freq = FALSE, col = "lightgray",
     main = "Physical Feasibility Diagnostic: Johnson SU Curve",
     xlab = "Coded Z-Axis Dimension", xlim = c(-2, 10))

# Superimpose the fitted continuous continuous density curve over the histogram
# The dJohnson density evaluation relies on the parameters calculated by the QME tool
curve(dJohnson(x, parms = initial_parms), 
      from = -2, to = 10, 
      col = "darkred", 
      lwd = 2, 
      add = TRUE)

# Visual Inspection Check: Observe whether the dark red curve extends into negative x territory
abline(v = 0, col = "black", lty = 2, lwd = 1.5)
```

## 4. Quantile-Based Control Limits and Non-Normal Individuals / Moving Range Charts

### 4.1 The Statistical Mechanics of Non-Normal Tolerance Limits
In traditional Shewhart control charting, control limits are established at $\mu \pm 3\sigma$ under the assumption that the underlying process follows a symmetric Normal distribution. This standard configuration ensures that exactly $99.73\%$ of the process data falls within the control limits, leaving an alpha risk ($\alpha$) of $0.00135$ (or $0.135\%$) in each tail. 

When dealing with a non-normal, skewed distribution—such as the Gamma model chosen for the MAP sensor individual values—using the standard deviation ($\sigma$) to calculate limits fails completely. Because the distribution is asymmetric, adding and subtracting $3\sigma$ creates incorrect control limits that do not match the true tail areas, resulting in high false alarm rates or missed out-of-control signals.

To maintain the exact standard $\alpha = 0.0027$ error rate across non-normal charts, we replace the standard $\pm 3\sigma$ calculation with exact quantile limits derived from the distribution's Cumulative Distribution Function ($CDF$). These natural tolerance limits represent the two position points on a distribution between which exactly $99.73\%$ of the process data falls. The limits are defined as:
* **Lower Natural Process Limit ($LNPL$):** The $0.135^{\text{th}}$ percentile of the fitted distribution ($p = 0.00135$).
* **Upper Natural Process Limit ($UNPL$):** The $99.865^{\text{th}}$ percentile of the fitted distribution ($p = 0.99865$, calculated by setting $p = 0.00135$ with the argument `lower.tail = FALSE`).

By applying these exact mathematical percentiles, the chart limits adjust perfectly to the skewness of the underlying process curve, ensuring that exactly $99.73\%$ of production data remains bounded during stable operation.

### 4.2 Parameter Extraction and Quantile Function Wrapping
To calculate these non-normal limits in R, the parameters from the fitted maximum likelihood models must be extracted and passed into their respective inverse cumulative distribution functions (the quantile functions). 

For the Gamma distribution modeling the individual measurements, the process follows a structured extraction loop:
1. The estimated parameters are retrieved from the fit object: the first value represents the shape parameter ($\alpha$) and the second value represents the rate parameter ($\beta$).
2. These parameter values are passed directly into the Gamma quantile function (`qgamma`).
3. The target probability values are configured using a baseline $p = 0.00135$ with `lower.tail = FALSE` to isolate both the lower and upper tails.
4. The `natural.tolerance` function within the `llocat` package evaluates this quantile function model to compile the formal limits into a unified object named `nt.gamma`.

To ensure these limits are mathematically sound and align with physical process constraints, they must be validated visually. This is accomplished by plotting the extracted $LNPL$ and $UNPL$ values directly onto the process histogram alongside the fitted continuous density curve (`dgamma`). This verification step ensures that the calculated limits match the actual data distribution and do not extend into physically impossible zones (such as values below zero).

### 4.3 Modeling the Companion Moving Range ($MR$) Distribution
An Individuals ($X$) control chart cannot be used alone on the factory floor; it must always be paired with a companion Moving Range ($MR$) chart to monitor process variability over time. The moving range is calculated by taking the absolute value of the differences between consecutive production lots:

$$
MR_t = |X_t - X_{t-1}|
$$

For the MAP sensor dataset, these calculated moving range values are stored in a dedicated vector named `mr.ms`. 

Even when individual measurements follow a multi-parameter distribution like Gamma or Weibull, the moving ranges represent the magnitude of successive differences. As a result, the moving range data exhibits an extreme positive skew with a high concentration near zero, closely tracking an Exponential profile.

To verify this behavior, a descriptive summary and histogram analysis are performed on the `mr.ms` vector. Once the data is confirmed to be exponential, a goodness-of-fit test is conducted to verify its exponentiality and calculate the single rate parameter ($\lambda_{MR} = 1/\mu_{MR}$). A dedicated function within the `llocat` package is then used to extract the exact exponential natural tolerance limits ($LNPL_{MR}$ and $UNPL_{MR}$). These limits are also checked visually by overlaying the exponential curve using the `hist.add.distribution.curve` function to ensure an accurate fit.

### 4.4 Constructing the Final Non-Normal Control Chart
Once the natural tolerance limits for both individual values and moving ranges are verified, the final non-normal control chart is generated using the specialized package function `spc.chart.variables.individual.and.movingrange.generic.simple`. 

The chart configuration uses a combination of quantile limits and a robust center line:

1. **The Individuals ($X$) Chart:**
   * **Center Line ($CL$):** The process **median** is used instead of the mean. In a highly skewed distribution, the mean is pulled heavily toward the elongated right tail, making it unrepresentative of the central process tendency. The median represents the true $50^{\text{th}}$ percentile checkpoint of the non-normal process.
   * **Control Limits:** The control limits are set directly to the extracted Gamma percentiles ($LCL_X = LNPL_{\text{Gamma}}$ and $UCL_X = UNPL_{\text{Gamma}}$).
2. **The Moving Range ($MR$) Chart:**
   * **Center Line ($CL$):** The center line is set to the standard center line of the exponential moving range distribution.
   * **Control Limits:** The control limits are set to the exact exponential quantile points ($LCL_{MR} = LNPL_{\text{Exponential}}$ and $UCL_{MR} = UNPL_{\text{Exponential}}$).

> **Tutor Insight:** > Pay close attention to why we swap the Mean ($\mu$) for the Median when establishing the Center Line ($CL$) on a non-normal Individuals chart. In a standard Normal chart, the mean and median are identical because the distribution is perfectly symmetric. However, in a heavily right-skewed distribution like Gamma, the long tail pulls the mean upward, positioning it well above the bulk of your data points. If you utilize the mean as your center line, more than half of your stable production points will look like they are running "below average," which distorts run-rule analysis. Using the Median ensures your center line represents the true $50^{\text{th}}$ percentile of your manufacturing process.

```mermaid
graph TB
    A[Extract Best-Fit Gamma Parameters: Shape & Rate] --> B[Configure Quantile Vector: p=0.00135, lower.tail=FALSE]
    B --> C[Execute Gamma Quantile Function qgamma via llocat]
    C --> D[Generate Natural Tolerance Object nt.gamma]
    D --> E[Verify Limits via Histogram Overlay with dgamma Density]
    E --> F["Calculate Raw Moving Ranges: mr.ms = |X_t - X_t-1|"]
    F --> G[Perform Descriptive Summary & Exponential Fit on mr.ms]
    G --> H[Extract Exponential Rate Parameter & Calculate Limits]
    H --> I[Initialize Final SPC Charting Routine]
    I --> J[Configure Individuals Chart: Center Line = Median, Limits = Gamma Quantiles]
    I --> K[Configure Moving Range Chart: Limits = Exponential Quantiles]
    J & K --> L[Generate Completed Non-Normal X / MR Control Chart]
```

```R
# Quantile-Based Control Limits and Non-Normal X / MR Chart Construction

# Prerequisites: Ensure fit.G (Gamma fit) from Section 2 is active in the environment
# library(fitdistrplus)
# library(llocat)

# ==========================================
# 4.2 Quantile Extraction and Gamma Limits
# ==========================================

# Extract the shape and rate parameter estimates from the Gamma fit object
gamma_shape <- fit.G$estimate[1]
gamma_rate  <- fit.G$estimate[2]

# Define the custom quantile evaluation wrapper for the Gamma distribution
# Sets alpha risk at 0.00135 per tail to match the 99.73% standard tolerance
gamma_quantile_fn <- function(p, lower.tail = FALSE) {
  qgamma(p, shape = gamma_shape, rate = gamma_rate, lower.tail = lower.tail)
}

# Compute the exact upper and lower natural process limits using llocat
nt.gamma <- natural.tolerance(f = gamma_quantile_fn, p = 0.00135, lower.tail = FALSE)
print(nt.gamma)

# Extract the specific numeric limits for deployment
lcl_X <- nt.gamma$LNPL
ucl_X <- nt.gamma$UNPL

# Visual Validation: Overlay the calculated limits on the process histogram
hist(map_data$Z_Axis, breaks = 10, freq = FALSE, col = "lightgray",
     main = "Gamma Limits Verification Histogram", xlab = "Coded Z-Axis Values")
abline(v = c(lcl_X, ucl_X), col = "blue", lty = 2, lwd = 2)
curve(dgamma(x, shape = gamma_shape, rate = gamma_rate), col = "darkblue", lwd = 2, add = TRUE)


# ==========================================
# 4.3 Moving Range Vector Modeling
# ==========================================

# Calculate successive absolute differences to extract the process moving ranges
mr.ms <- abs(diff(map_data$Z_Axis))

# Execute descriptive summary to check initial parameters
summary(mr.ms)

# Perform goodness-of-fit testing for exponentiality on the MR vector
fit.mr_exp <- fitdist(data = mr.ms, distr = "exp", method = "mle")
mr_rate <- fit.mr_exp$estimate[1]

# Calculate exact exponential natural tolerance limits for the MR chart
exponential_quantile_fn <- function(p, lower.tail = FALSE) {
  qexp(p, rate = mr_rate, lower.tail = lower.tail)
}
nt.mr_exp <- natural.tolerance(f = exponential_quantile_fn, p = 0.00135, lower.tail = FALSE)

lcl_MR <- nt.mr_exp$LNPL
ucl_MR <- nt.mr_exp$UNPL

# Visual Validation for Moving Range Fit
hist(mr.ms, breaks = 10, freq = FALSE, col = "lightgray",
     main = "Moving Range Exponential Fit Validation", xlab = "Moving Range Values")
abline(v = c(lcl_MR, ucl_MR), col = "red", lty = 2, lwd = 2)
hist.add.distribution.curve(data = mr.ms, distr = "exp", rate = mr_rate, col = "darkred")


# ==========================================
# 4.4 Final Non-Normal Control Chart Construction
# ==========================================

# Establish the process median as the robust individual chart center line
center_median <- median(map_data$Z_Axis)

# Generate the non-normal individuals and moving range control chart
spc.chart.variables.individual.and.movingrange.generic.simple(
  data.x       = map_data$Z_Axis,
  data.mr      = mr.ms,
  cl.x         = center_median,
  lcl.x        = lcl_X,
  ucl.x        = ucl_X,
  lcl.mr       = lcl_MR,
  ucl.mr       = ucl_MR,
  main.x       = "Individuals Chart (Gamma Distributed Limits)",
  main.mr      = "Moving Range Chart (Exponential Distributed Limits)"
)
```

## 5. Calculation of Natural Tolerance Limits for Fitted Distributions

### 5.1 Theoretical Framework of Natural Process Tolerance Limits
When a manufacturing process exhibits non-normal behavior and cannot be effectively transformed, traditional Shewhart control limits calculated via $\mu \pm 3\sigma$ become invalid. To accurately establish Phase I baseline boundaries without distorting tail risks, we compute the **Natural Process Tolerance Limits** ($NTL$). 

The natural tolerance limits are defined mathematically as the two precise quantile points or position points on a probability distribution between which exactly $99.73\%$ of the process data will fall. This threshold ensures that under stable operating conditions, the total alpha risk ($\alpha = 0.0027$) matches standard statistical quality control practices. To determine the final control limits, the natural tolerance of each candidate parametric distribution must be calculated and systematically compared. The engineer must evaluate both the numerical limits produced and how well the distribution models the critical tail regions of the data.

### 5.2 Quantile Estimation and Parameterization of the Johnson Family
To compute the natural tolerance limits for a fitted distribution, we construct a customized quantile function wrapper in R utilizing the specific parameters estimated from the data. For the Johnson family of curves, this involves extracting four distinct parameters:
* **Gamma ($\gamma$):** The first shape parameter.
* **Delta ($\delta$):** The second shape parameter.
* **Xi ($\xi$):** The process location parameter.
* **Lambda ($\lambda$):** The process scale parameter.

To extract both the lower and upper limits simultaneously from the inverse cumulative distribution function, the probability values must be properly isolated. First, a target baseline probability value ($p = 0.00135$) is defined for use within the quantile function. Second, the lower tail area parameter is explicitly configured as `lower.tail = FALSE`. Passing $p = 0.00135$ with `lower.tail = FALSE` through the model parameters instructs R to compute the exact positions for both the lower and upper boundaries.

The custom wrapper passes these configured inputs into the specialized Johnson quantile function (`qJohnson`). This wrapper function is then executed within the `natural.tolerance` engine from the `LOLcat` package. The engine processes the function to generate a unified output object named `nt.john`, from which the explicit Lower Natural Process Limit ($LNPL$) and Upper Natural Process Limit ($UNPL$) are pulled for engineering evaluation.

### 5.3 Visual Boundary Validation and Physical Constraints
Before deploying any calculated natural tolerance limits to a live factory control chart, they must be validated visually against the empirical distribution of the raw process data. This validation is performed by generating an empirical frequency histogram of the `mapsensor` data and plotting the calculated $LNPL$ and $UNPL$ values directly over it. The continuous probability density function of the distribution is then plotted over the top of the histogram using the `plot` function combined with the density function (`dJohnson`). To properly capture and display the full behavior of the curve, the engineer must iteratively adjust the $x$-limit (`xlim`) and $y$-limit (`ylim`) values. For the Johnson unbounded curve, the evaluation range for $x$ must be varied from $-2$ to $10$.

During visual and numerical inspection of the Johnson unbounded curve fit, a fundamental conflict with physical manufacturing reality is revealed:
* The continuous probability density function curve drops below zero on the horizontal axis.
* The model yields a negative value for the Lower Natural Process Limit ($LNPL < 0$).

Because the MAP sensor z-axis dataset represents physical spatial measurements that cannot logistically be less than zero, an $LNPL$ in negative territory makes no sense for the process data. Consequently, despite its mathematical flexibility, the Johnson unbounded distribution is determined to be the wrong fit for this manufacturing process.

### 5.4 Quantile Extraction Loop for Gamma and Alternative Distributions
Because the Johnson curve fails physical boundary validation, the parameter extraction and quantile evaluation loop must be applied to the remaining candidate distributions. For the Gamma distribution, the extraction follows a structured workflow:

1. **Parameter Extraction:** The shape parameter ($\alpha$) and the rate parameter ($\beta$) are isolated from the maximum likelihood estimation output. The first value is extracted for the shape, and the second value is extracted for the rate.
2. **Quantile Function Construction:** These extracted parameter values are passed directly into the standard Gamma quantile function (`qgamma`).
3. **Natural Tolerance Execution:** The target risk profile is set identically to the previous model, using a baseline probability of $0.00135$ and specifying `lower.tail = FALSE`. This quantile function is processed through the `natural.tolerance` function to generate a dedicated output object named `nt.gamma`.
4. **Limit Isolation:** The resulting lower natural process limit is pulled out to serve as the lower control limit ($LCL$) for the individuals chart, and the upper natural process limit is pulled out to serve as the upper control limit ($UCL$).

To verify that these Gamma limits align with physical constraints, a confirmation histogram is constructed. The histogram is configured with its first midpoint explicitly set at $0$ to respect the non-negative boundary, a descriptive title is added, and the vertical axis is configured to output probability density. Finally, the continuous Gamma density function curve is plotted over the top of the histogram to confirm visual alignment. This complete parameterization, limit extraction, and visual validation process is repeated systematically for the exponential distribution, the Weibull distribution, and the Log-Normal distribution to identify the optimal model.

---

### Process Flowchart: Natural Tolerance Limit Calculation and Validation Pipeline

```mermaid
graph TD
    A[Establish Risk Baseline: p=0.00135, lower.tail=FALSE] --> B[Extract Fitted Model Parameters from Phase I Data]
    B --> C[Construct Parametric Quantile Wrapper Function]
    C --> D[Execute LOLcat::natural.tolerance Function]
    D --> E[Extract Numeric Limits: LNPL & UNPL]
    E --> F[Generate Frequency Density Histogram of Process Data]
    F --> G[Overlay Continuous Probability Density Curve via plot/curve]
    G --> H{Verify Tail Alignment & Physical Boundaries}
    H -->|Boundary Mismatch: e.g., LNPL < 0| I[Reject Distribution Model]
    H -->|Valid Boundary & Clean Tail Alignment| J[Retain Limits for Control Chart Comparison]
```

```R
# Industrial Quality Engineering - Lecture 6 Section 5
# Calculation of Natural Tolerance Limits for Fitted Distributions

# Prerequisites: Ensure the fit objects and 'mapsensor' data are loaded
# library(fitdistrplus)
# library(LOLcat)

# ==========================================
# 5.2 Johnson Family Quantile Extraction
# ==========================================

# Extract the four fitted parameters from the Johnson parameters object
j_gamma  <- parms$estimates["gamma"]
j_delta  <- parms$estimates["delta"]
j_xi     <- parms$estimates["xi"]
j_lambda <- parms$estimates["lambda"]

# Define the inverse cumulative distribution (quantile) function for the Johnson curve
johnson_quantile_fn <- function(p, lower.tail = FALSE) {
  qJohnson(p, gamma = j_gamma, delta = j_delta, xi = j_xi, lambda = j_lambda, lower.tail = lower.tail)
}

# Calculate exact Natural Process Tolerance Limits using LOLcat
nt.john <- natural.tolerance(f = johnson_quantile_fn, p = 0.00135, lower.tail = FALSE)
print(nt.john)

# ==========================================
# 5.3 Visual Boundary Validation (Johnson)
# ==========================================

# Generate the validation histogram with extended x-axis limits to inspect the tail
hist(mapsensor$z_axis, freq = FALSE, col = "lightgray", breaks = 10, xlim = c(-2, 10),
     main = "Johnson Distribution Limits Verification", xlab = "Coded Z-Axis Values")

# Add vertical dashed lines indicating the calculated natural tolerance limits
abline(v = c(nt.john$LNPL, nt.john$UNPL), col = "red", lty = 2, lwd = 2)

# Overlay the theoretical continuous probability density function over the range -2 to 10
plot(function(x) dJohnson(x, gamma = j_gamma, delta = j_delta, xi = j_xi, lambda = j_lambda), 
     from = -2, to = 10, add = TRUE, col = "darkred", lwd = 2)


# ==========================================
# 5.4 Gamma Distribution Quantile Extraction
# ==========================================

# Pull out the first parameter value for shape and the second parameter value for rate
gamma_shape <- fit.G$estimate[1]
gamma_rate <- fit.G$estimate[2]

# Define the inverse cumulative distribution function wrapper for the Gamma curve
gamma_quantile_fn <- function(p, lower.tail = FALSE) {
  qgamma(p, shape = gamma_shape, rate = gamma_rate, lower.tail = lower.tail)
}

# Execute the natural tolerance function to establish Gamma process boundaries
nt.gamma <- natural.tolerance(f = gamma_quantile_fn, p = 0.00135, lower.tail = FALSE)
print(nt.gamma)

# Isolate the explicit limits to be used for individuals control charting
lcl_X <- nt.gamma$LNPL
ucl_X <- nt.gamma$UNPL

# Visual Validation Histogram for the Gamma Distribution Model
hist(mapsensor$z_axis, freq = FALSE, col = "lightgray", breaks = 10, 
     include.lowest = TRUE, right = FALSE,
     main = "Gamma Distribution Limits Verification", xlab = "Coded Z-Axis Values")

# Configure the histogram with the first midpoint explicitly forced to zero
# Note: Iterative xlim/ylim adjustments may be applied here for optimal range view
abline(v = c(lcl_X, ucl_X), col = "blue", lty = 2, lwd = 2)

# Overlay the continuous Gamma probability density curve over the histogram
curve(dgamma(x, shape = gamma_shape, rate = gamma_rate), col = "darkblue", lwd = 2, add = TRUE)
```