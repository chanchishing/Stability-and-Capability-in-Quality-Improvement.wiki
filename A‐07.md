# 1. Long-Term Measurement Systems Analysis Fundamentals

## 1.1. Differentiating Short-Term and Long-Term Studies

In continuous data quality management, the scope and timeframe of a Measurement Systems Analysis (MSA) fundamentally dictate the types of variation captured by the study.

*   **Short-Term Studies:** Typically focus on estimating precision (Repeatability and Reproducibility) under highly controlled conditions over a brief timeframe. They assume the process is static and minimize external noise.
*   **Long-Term Studies:** Expand the temporal horizon to capture inevitable environmental, operational, and ambient shifts. This approach tests the true stability and capability of the measurement system under actual, continuous production conditions.

## 1.2. Purpose and Guidelines for Data Collection

The primary objective of a long-term study is to assess the capability of one or more measurement processes by estimating measurement error over extended, continuous usage of the gauge. 

To achieve a statistically valid long-term assessment, the data collection protocol must adhere to specific guidelines:
*   **Specimen Count:** Obtain $8$ to $10$ stable specimens (parts).
*   **Appraiser/Gauge Selection:** Select one or more appraisers, gauges, or testing systems depending on the operational setup.
*   **Randomization:** Each specimen must be measured in a completely random order by an appraiser to prevent systematic bias or autocollection effects.

> **Tutor Insight:** In real-world data science pipelines for manufacturing or robotics, failure to randomize measurement order is a classic pitfall. If parts are measured sequentially ($1$ through $8$) every time, you risk confounding temporal drift in the gauge (e.g., sensor heating up) with part-to-part variation. True randomization isolates the measurement error from the sequence.

## 1.3. Periodic Sampling and Randomization Strategies

Unlike short-term studies where repetitions happen back-to-back, long-term studies space out the repetitions at scheduled intervals.

*   **Periodic Intervals:** The measurement sequence of the entire specimen set must be repeated at defined intervals (e.g., once every hour, once every shift).
*   **Sample Size Constraints:** The study must run for a minimum of $25$ consecutive periods (let $j = 25$ represent the number of sample measures/periods, and $n = 8$ to $10$ represent the sample size or number of parts).
*   **Nested Randomization:** Even within the periodic interval, the timing should involve a degree of randomness. For example, if sampling occurs at $1$-hour intervals, the actual measurement should happen at random points *within* each respective hour, rather than exactly on the top of the hour every time.

> **Deep Dive:** Why exactly $25$ periods? In Statistical Process Control (SPC), $25$ subgroups (or sample periods) is generally considered the minimum threshold required to calculate stable, reliable control limits and standard deviations. Fewer than $25$ periods significantly increases the standard error of your variance estimates, leading to unreliable capability metrics.

# 2. Evaluating Measurement Error Normality

Before proceeding to variance analysis and control charting, a critical assumption must be validated: the measurement errors for the specimens must be normally distributed. If the errors deviate significantly from normality, downstream capability indices and variance components will be statistically invalid.

## 2.1. Moment Tests: Skewness ($\gamma_3$) and Kurtosis ($\gamma_4$)

In this long-term study design, each part is measured repeatedly over 25 intervals ($n = 25$). When evaluating the normality of these repeated measures, the specific statistical tests chosen depend heavily on the sample size.

Instead of relying on empirical distribution function tests like Anderson-Darling or regression-based tests like Shapiro-Wilk, we utilize moment tests:
*   **Skewness Test ($\gamma_3$):** Evaluates the symmetry of the measurement error distribution. 
*   **Kurtosis Test ($\gamma_4$):** Evaluates the "tailedness" (heavy or light tails) compared to a standard normal distribution.

> **Tutor Insight:** Why favor moment tests here? In data science quality pipelines, sample size dictates test power. At exactly $n=25$, Anderson-Darling can sometimes be overly sensitive or lack the specific diagnostic clarity of moment tests. Evaluating $\gamma_3$ and $\gamma_4$ separately allows you to pinpoint *how* the measurement system is failing (e.g., is the gauge systematically drifting in one direction causing skew, or are there extreme random shocks causing high kurtosis?).

## 2.2. R Implementation and Interpretation via `lolcat`

The assessment is implemented in R utilizing the `summary.continuous` function from the `lolcat` package. This function conveniently computes multiple summary statistics and statistical tests simultaneously.

To isolate the relevant normality tests and format a clean output, we subset the resulting object and pass it through `flextable` to highlight significant deviations (where $p < 0.05$).

```r
# Summary - Measurement Error should be normally distributed for most parts
# Calculate continuous summaries grouped by Part
norm <- ro(summary.continuous(fx = Value ~ Part, data = lt), 4)

# Remove unneeded columns (missing count, mean, variance) to isolate moment tests
norm <- norm[-c(3,4,5)]

# Generate formatted table highlighting p-values < 0.05 in red
norm %>%
  flextable %>%
  add_header_lines(values = "Normality Test by Part") %>%
  color(~g3test.p < 0.05, ~g3test.p, color = "red") %>%
  color(~g4test.p < 0.05, ~g4test.p, color = "red") %>%
  theme_box()
```

# 3. Analyzing Error vs. Magnitude Relationships

After confirming normality, the next objective in a long-term study is to determine if the measurement error remains constant across different magnitudes of measurement. We must verify that the gauge is equally precise for both small and large specimens.

## 3.1. Scatter Plot Visualizations for Stability

To assess this, we evaluate the relationship between the central tendency and the dispersion of the measurements for each part. 
*   **Independent Variable (x-axis):** The average magnitude of the part, represented by the mean ($\bar{X}$).
*   **Dependent Variable (y-axis):** The measurement error for that part, represented by the standard deviation ($s$).

By generating a scatter plot of $s$ versus $\bar{X}$, we can visually inspect for trends. A random scatter indicates stability, whereas a clear funnel or linear trend suggests the error scales with the part size.

## 3.2. Pearson Product-Moment Correlation Coefficient ($r$)

Visual inspection is subjective, so we quantify the linear relationship using the Pearson Product-Moment Correlation Coefficient ($r$). 

In R, this involves aggregating the long-term data by part to extract the mean and standard deviation, binding them into a new dataframe, and calculating the correlation.

```r
# Calculate Mean and Standard Deviations by Part
lt.part.mean <- aggregate(x = lt$Value, by = list(lt$Part), FUN = mean)
lt.part.sd <- aggregate(x = lt$Value, by = list(lt$Part), FUN = sd)

# Combine into a single Data Frame
lt.data.part <- data.frame(Mean = lt.part.mean$x, Std_Dev = lt.part.sd$x)

# Pearson Product Moment Correlation Coefficient
r.lt <- ro(cor(x = lt.data.part$Mean, y = lt.data.part$Std_Dev), 3)
# Output: r = 0.287
```
## 3.3. Statistical Significance Testing for Correlation

To determine if the calculated correlation ($r = 0.287$) is statistically significant, we perform a one-sample correlation test.

*   **Null Hypothesis ($H_0$):** True correlation is equal to zero ($r = 0$). The measurement error is independent of the measurement magnitude.
*   **Alternative Hypothesis ($H_a$):** True correlation is not equal to zero ($r \neq 0$). The measurement error is a function of the measurement magnitude.

Using the `lolcat` package in R:

```R
# See if r is significantly different than zero
cor.pearson.r.onesample(x = lt.data.part$Mean, y = lt.data.part$Std_Dev)

# Interpretation of Results
# The test yields a p-value of $0.490$. Since $0.490 \ge 0.05$, we fail to reject the null hypothesis. There is no statistically significant
# correlation between the part size and the measurement error. 
```


> **Tutor Insight:** In broader predictive modeling contexts, if the variance of errors changes as the magnitude of the measured value changes, you are dealing with heteroscedasticity. In MSA, a heteroscedastic measurement system is deeply problematic because it implies your gauge capability is not a static property—it depends entirely on what you are measuring. Confirming $H_0$ here proves homoscedasticity, meaning the gauge's precision is reliably uniform and stable across its entire operating range.


# 4. Statistical Process Control (SPC) for Measurement Systems

In a long-term Measurement Systems Analysis (MSA), evaluating gauge capability using ANOVA (as done in Section 5) is only statistically valid if the measurement system is operating in a state of statistical **control/stability**. We verify this temporal stability using Statistical Process Control (SPC) charting techniques over the duration of the study.

**Stability** evaluates the measurement system strictly across the time domain. It answers the question: Is the gauge behaving consistently and predictably over time, without random spikes, drifts, or shifts?  The x-axis of the charts are Time (repetition)


## 4.1. Customizing Nelson's Control Rules for MSA

Standard SPC rules (like Nelson's 1984 ruleset) are designed to detect various non-random patterns in production data. For MSA, we typically evaluate the first four rules:
*   **Test 1:** Points falling outside the control limits (typically $\pm 3$ standard deviations).
*   **Test 2:** Prolonged runs of points on the same side of the center line.
*   **Test 3:** Consistent trends of continuously increasing or decreasing points.
*   **Test 4:** Alternating points moving up and down.

Depending on the specific physical properties of the gauge or the expected natural variance of the sensor, certain rules may trigger false alarms. In the `lolcat` package implementation, the analyst explicitly nullifies the alternating rule (`rules$alternating <- NULL`) to customize the sensitivity of the control assessment.

## 4.2. Individuals Charts (X-Charts) for Specimen Stability

To ensure that the measurement system behaves consistently for each specific part over the study period, we generate individual control charts (X-charts) for every specimen (Parts 1 through 8).

*   **Data Slicing:** The dataset is subsetted to isolate the $25$ temporal repetitions for a single part.
*   **Chart Configuration:** The moving range chart is hidden (`chart2.display = F`) to focus purely on the individual measurement values. 
*   **Matrix Layout:** Using `par(mfrow=c(2,2))` combined with the `combine.charts = "leave.par.alone"` argument allows the visual layout of four distinct specimen charts per frame for efficient review.

When interpreting these charts, the presence of a single out-of-control point (e.g., one point violating Test 1) does not immediately invalidate the entire capability study, provided reasonable statistical control and randomness are maintained overall.

```R
# 4.1 Customizing Nelson's Control Rules
rules <- spc.rulesets.nelson.1984.test.1.2.3.4()
rules$alternating <- NULL

# 4.2 Individuals Charts (X-Charts) for Specimen Stability (Parts 1-4 as an example)
par(mfrow=c(2,2))

spc.chart.variables.individual.and.movingrange.generic.simple(
  individuals = lt$Value[lt$Part == 1],
  combine.charts = "leave.par.alone",
  chart1.control.rules = rules,
  chart1.ylab = "Voltage",
  chart1.main = "Part 1",
  chart2.display = F)

spc.chart.variables.individual.and.movingrange.generic.simple(
  individuals = lt$Value[lt$Part == 2],
  combine.charts = "leave.par.alone",
  chart1.control.rules = rules,
  chart1.ylab = "Voltage",
  chart1.main = "Part 2",
  chart2.display = F)

spc.chart.variables.individual.and.movingrange.generic.simple(
  individuals = lt$Value[lt$Part == 3],
  combine.charts = "leave.par.alone",
  chart1.control.rules = rules,
  chart1.ylab = "Voltage",
  chart1.main = "Part 3",
  chart2.display = F)

spc.chart.variables.individual.and.movingrange.generic.simple(
  individuals = lt$Value[lt$Part == 4],
  combine.charts = "leave.par.alone",
  chart1.control.rules = rules,
  chart1.ylab = "Voltage",
  chart1.main = "Part 4",
  chart2.display = F)

graphics.off()
```

## 4.3. Longitudinal Tracking of Means and Standard Deviations

Beyond analyzing individual parts, we must evaluate the measurement system's overall stability across all parts simultaneously at each sampling interval (Trial/Repetition). 

We achieve this by aggregating the data across the repetitions (intervals $j = 1 \dots 25$):
1.  **Tracking Means ($\bar{X}$):** At each interval, we compute the mean measurement of all $n = 8$ parts. Plotting these means on an individuals chart verifies if the gauge's overall accuracy or baseline calibration is drifting over time.
2.  **Tracking Standard Deviations ($s$):** At each interval, we compute the standard deviation of all $n = 8$ parts. Plotting these on an individuals chart verifies if the gauge's precision remains constant.

> **Tutor Insight:** In the context of automated data engineering pipelines, continuously monitoring the mean ($\bar{X}$) and standard deviation ($s$) of your sensor readings via SPC charts acts as a critical early warning system. If the individuals chart for the standard deviation suddenly violates control limits, it indicates an acute shock to the measurement system's precision. If you do not catch this temporal instability, your downstream predictive models will ingest anomalous, heteroscedastic data, severely degrading model inference accuracy and leading to silent failures in production.

```R
# 4.3 Longitudinal Tracking of Means and Standard Deviations
# Calculate Mean and Standard Deviations by Repetition (Time)
lt.mean <- aggregate(lt$Value, by = list(lt$Rep), FUN = mean)
lt.sd <- aggregate(lt$Value, by = list(lt$Rep), FUN = sd)

# Create Data Frame combining Mean and SD over Time
lt.data <- cbind(lt.mean$x, lt.sd$x)
lt.data <- as.data.frame(lt.data)
names(lt.data) <- c("Mean", "Std_Dev")

# Individuals Chart for Standard Deviation over Time
spc.chart.variables.individual.and.movingrange.normal.simple(
  individuals = lt.data$Std_Dev,
  chart2.display = F,
  chart1.main = "Individual Chart for Std. Dev.")

# Individuals Chart for Means over Time
spc.chart.variables.individual.and.movingrange.normal.simple(
  individuals = lt.data$Mean,
  chart2.display = F,
  chart1.main = "Individual Chart for Means")
```

# 5. Variance Components and Study Variability

After ruling out magnitude-dependent error, the next analytical phase determines exactly where the variation in our data is originating. We achieve this by estimating the components of variance using an Analysis of Variance (ANOVA) framework.

## 5.1. ANOVA Table Construction for Long-Term Data

The ANOVA model partitions the total sum of squares into variation attributable to the parts, the appraiser (if multiple exist), and the inherent equipment variation (repeatability). 

In this specific long-term study, we only have a single appraiser (`Operator 1`). Therefore, the classic Gage R&R model simplifies because Reproducibility (appraiser-to-appraiser variation) is mathematically constrained to zero. We construct the ANOVA table passing the lower and upper specification limits ($LSL = 1.3116$, $USL = 1.5084$) to evaluate gauge capability.

```R
# Long Term MSA ANOVA Calculation
lt.out <- ro(msa.continuous.repeatability.reproducibility(
      measurement = lt$Value,
      part = lt$Part,
      appraiser = lt$Operator,
      stat.lsl = 1.3116,
      stat.usl = 1.5084), 5)

# Extract and Format ANOVA Table
anova.lt.out <- data.frame(lt.out$summary.aov.full[[1]])
anova.lt.out$Source <- c("Part", "Repeatability", "Total")
anova.lt.out <- anova.lt.out[c(6,1,2,3,4,5)]

anova.lt.out %>%
  flextable() %>%
  add_header_lines(values = "ANOVA Source Table") %>%
  colformat_double(j=c('Sum.Sq','Mean.Sq', 'F.value', 'Pr..F.'), digits=4, na_str = '') %>%
  theme_box()
```

## 5.2. Isolating Repeatability in Single-Appraiser Setups

By extracting the variance components, we evaluate how much of the total variation is caused by the measurement system versus the actual parts being measured. 

The results from our study show an extreme scenario:
*   **Part-to-Part Variation:** Contributes $0\%$ to the total variance. The differences between the parts are negligible relative to the gauge error.
*   **Repeatability:** Contributes $100\%$ to the total variance. 

When evaluating the Study Variability table, we look at the `% Tolerance` (often called the Precision-to-Tolerance or $P/T$ ratio). Our resulting $P/T$ ratio is $157.05\%$. A standard rule of thumb in quality control is that this ratio should be under $30\%$ (ideally under $10\%$). A value over $150\%$ unequivocally indicates that the gauge is completely incapable of measuring parts to this specification over the long term; the "noise" of the gauge exceeds the entire tolerance window.

```R
# Components of Variance Table
comp.lt.var <- data.frame(lt.out$ev.full)
comp.var.lt.out <- comp.lt.var[1:2]
comp.var.lt.out$Source <- rownames(comp.var.lt.out)
comp.var.lt.out <- comp.var.lt.out[c(3,1,2)]

comp.var.lt.out %>%
  flextable() %>%
  add_header_lines(values = "Components of Variance") %>%
  colformat_double(j=c('Component'), digits=4) %>%
  theme_box()

# Study Variation (Tolerance Analysis)
study.lt.var <- data.frame(lt.out$ev.full)
study.var.lt.out <- study.lt.var[3:6]
study.var.lt.out$Source <- rownames(study.var.lt.out)
study.var.lt.out <- study.var.lt.out[c(5,1,2,3,4)]

study.var.lt.out %>%
  flextable() %>%
  add_header_lines(values = "Study Variability") %>%
  colformat_double(j=c('StdDev','StudyVar'), digits=4) %>%
  theme_box()
```

## 5.3. Number of Distinct Categories (NDC) and Discrimination Ratio

The capability of the gauge is further quantified by its resolution relative to the process variation, formally evaluated via the Number of Distinct Categories (NDC) and the Discrimination Ratio (DR). 

*   **Number of Distinct Categories (NDC):** Represents the number of distinct, non-overlapping groups the measurement system can reliably distinguish within the process variation. The industry standard requires $NDC \ge 5$.
*   **Discrimination Ratio (DR):** A related metric assessing whether the gauge has adequate resolution.

In this study, $NDC = 1$ and $DR = 1$. The measurement system cannot distinguish between any of the parts; it only sees one uniform category of data.

> **Tutor Insight:** In modern data science pipelines—especially when designing predictive models for robotics or automated manufacturing environments—you must ensure the upstream feature data is valid. If you were to feed voltage readings from this specific ignition module gauge into a Support Vector Machine (SVM) to classify defective versus normal states, the model would fail completely. An $NDC = 1$ means the sensor data is pure noise; the SVM optimizer will chase non-existent patterns in the Lagrangian space because the underlying measurement system cannot even resolve the difference between the actual physical parts. Garbage in, garbage out.

```R
# Number of Distinct Categories (NDC) - Should be >= 5
lt.out$ev.reduced.number.distinct.categories

# Discrimination Ratio (DR)
lt.out$ev.reduced.discrimination.ratio

# Data Visualization - Barplot for Components of Variance
bp.compvar <- comp.var.lt.out[c(1:3,6),]
barplot(height = bp.compvar$Pct_Cont
        , names.arg = c("GR&R", "Repeat", "Reprod","Part")
        , main = "Components of Variation"
        , ylab = "Percent Contribution"
        , col = "light blue")
abline(h = 0)
abline(h = 9, lty = 2)
```

# Appendix: Acceptance Criteria for Measurement Systems Analysis

When evaluating a Gauge R&R study, the below metrics is commonly used to determine whether a measurement system is acceptable.


## 1. Percent Contribution (%Contribution)

**Percent Contribution** represents the proportion of total observed variation that is attributable to the measurement system (Gage R&R).

It is typically taken from the `Component_Pct` column in the MSA output.

| Percent Contribution | Classification | Interpretation |
|---|---|---|
| Less than 1% | Acceptable | The measurement system is considered excellent. |
| 1% to 10% | Acceptable / Marginal | The measurement system is generally acceptable, depending on the application. |
| Greater than 10% | Unacceptable | The measurement system contributes too much variation and should be improved. |

**Interpretation note:**  
A lower %Contribution indicates that most of the variation comes from actual part-to-part differences rather than from the measurement system itself.

## 2. Percent Tolerance (P/T Ratio)

**Percent Tolerance (P/T Ratio)** compares the measurement system variation to the engineering tolerance.

It is typically taken from the `Tolerance_Pct` column in the MSA output.

| Percent Tolerance (P/T Ratio) | Classification | Interpretation |
|---|---|---|
| Less than 10% | Acceptable | The measurement system is considered capable. |
| 10% to 30% | May be acceptable | Acceptability depends on the application, risk, cost, and evidence of stability. |
| Greater than 30% | Unacceptable | The measurement system may need improvement or repeated measurements in use. |

**Interpretation note:**  
A lower P/T Ratio indicates that the measurement system consumes less of the allowed specification tolerance.

## 3. Resolution and Discrimination Metrics
This table evaluates whether the measurement system has sufficient resolution to distinguish between distinct parts within the natural variance of the process.

| Metric | Threshold | Classification | Interpretation |
| :--- | :--- | :--- | :--- |
| **Number of Distinct Categories (NDC)** | $NDC \ge 10$ | **Acceptable** | Demonstrate potential acceptability. |
| | $5 \ge NDC \lt 10$ | **May be acceptable** | May be acceptable based upon application and demonstration of stability |
| | $NDC < 5$ | **Unacceptable** | The resolution is too low. The system cannot adequately distinguish between individual parts, meaning the data output is primarily noise. |
| **Discrimination Ratio (DR)** | $DR > 4$ | **Acceptable** | The gauge's discrimination is adequate to accurately capture the underlying process variance. |
| | $DR \le 4$ | **Unacceptable** | The measurement system lacks the necessary discriminative power. |

> **Tutor Insight:** When auditing automated pipelines, keep in mind that passing the $P/T$ Ratio does not automatically mean the gauge is useful. A gauge might have a highly acceptable $P/T$ Ratio of $8\%$, but if the $NDC = 2$, it means the parts are extremely tight relative to the gauge's physical resolution. You must satisfy *both* sections (variance/standard deviation thresholds and resolution thresholds) before clearing a gauge for production deployment.
