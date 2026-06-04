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

*(See the accompanying Mermaid diagram for the visual representation of this diagnostic workflow).*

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

*(See the accompanying R script block for the precise automation of this transformation, handling, and re-verification).*