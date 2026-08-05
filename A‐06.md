# 1. Introduction to Short Term Studies

## 1.1. Purpose and Objectives

Measurement Systems Analysis (MSA) for continuous data relies heavily on evaluating short-term behavior to isolate the variation introduced by the measurement device and operators from the actual variation of the parts being produced. The primary objectives of a short-term study include:

* **Verifying Operational Stability:** To establish that the measurement process is operating in a state of statistical control over a relatively short period of time, ensuring that external environmental factors or time-dependent wear do not bias the readings.
* **Evaluating Short-Term Capability:** To determine whether the measurement system possesses adequate precision and discrimination power relative to the product specification tolerance before proceeding to full-scale capability or variance component partitioning.
* **Gating Advanced Analysis:** Acting as a mandatory diagnostic bridge after basic process control assessments are completed, but strictly before executing complex capability studies or precision-to-tolerance ratio analyses.

> **Tutor Insight:** 
> In industrial quality engineering, skipping the short-term study phase and jumping straight to a full Gage R&R or capability study is a critical mistake. If the measurement system is unstable in the short term, all subsequent variance estimates derived from ANOVA will be completely invalid, leading to flawed engineering decisions and wasted capital.

## 1.2. Differentiating Short Term and Potential Studies

Understanding the distinction between a potential study and a short-term study is essential for proper data collection design:

* **Potential Studies:** These studies evaluate the best-case, optimal performance of a measurement system. They typically involve a minimal number of parts and trials evaluated under ideal, controlled conditions, focusing solely on the theoretical lower bound of measurement error.
* **Short Term Studies:** These studies evaluate operational reality. They require a significantly larger sample of specimens (a recommended minimum of $25$ parts) measured across multiple appraisers over repeated trials. Crucially, short-term studies examine both *statistical control* (via R charts) and *system capability* (via ANOVA and variance components), providing a realistic assessment of measurement error under standard production conditions.

The relationship between the true part measurement $X$, the actual physical part size $T$, and the total observed measurement error $\epsilon$ is modeled as:

$$
\begin{alignat*}{4}
&& X &= T + \epsilon && \text{where } \epsilon \sim N(0, \sigma_e^2) &&
\end{alignat*}
$$

In a short-term study, the primary focus is verifying that the error term $\epsilon$ remains independent of the true part magnitude $T$ and stable across all appraisers.

# 2. Experimental Design and Data Collection

## 2.1. Specimen and Appraiser Guidelines

To ensure the statistical validity of the Analysis of Variance (ANOVA) and the subsequent capability metrics, the experimental design for a short-term study must be significantly more robust than a potential study. 

The baseline parameters for a reliable short-term study include:
* **Specimen Count:** A recommended minimum of $25$ distinct parts (specimens). These parts must be randomly selected from the actual production process to accurately represent the true process variation (Part-to-Part variation).
* **Appraiser Selection:** Select one or more appraisers (operators) or multiple gauge systems. These should be the actual personnel or equipment used in standard daily operations.
* **Repeated Trials:** Each specimen must be measured a minimum of $4$ to $8$ times by each appraiser. 
* **Independence of Measurement:** To capture true measurement variance, the part must be completely removed from the measurement fixture and repositioned for each subsequent trial. The appraiser must also be blinded to their own previous measurements and the measurements of other appraisers.

> **Tutor Insight:** 
> Blinding and repositioning are the two most frequently violated protocols in industrial MSA. If an operator leaves a part in a fixture and measures it $5$ times sequentially, or if they can see the read-out from their previous trial, you are only measuring the *noise* of the gauge display, not the true repeatability of the measurement process. This will artificially deflate your error variance, making a poor gauge look capable.

## 2.2. Implementing Randomization Sequences

A core tenet of the short-term study is that parts must be presented to the appraiser in a strictly random order for *every single trial*. 

* **Unique Sequences:** If an appraiser is measuring $25$ parts for $5$ distinct trials, you must generate $5$ unique random orderings. The appraiser measures all $25$ parts in the first random order before beginning the second trial in a completely new random order.
* **Programmatic Implementation:** In R, base functions can easily generate these sequences without replacement. 

For a study with $25$ parts, the random measurement sequence for a single trial is generated as follows:

```r
# Generate a random sequence of integers from 1 to 25
sample.int(n = 25)

```

# 3. Validation of Underlying Assumptions

Before analyzing the variance components via ANOVA, the data must satisfy three critical statistical assumptions. Violating these assumptions invalidates the resulting capability and variance metrics.

## 3.1. Independence of Measurement Errors

As established during the experimental design phase, every measurement must be statistically independent. The measurement error of one trial must not influence, predict, or constrain the error of a subsequent trial. 

If appraisers leave a specimen in the measurement fixture for sequential readings without repositioning, or if they have access to their previously recorded values (lack of blinding), the independence assumption is strictly violated. This failure mode artificially suppresses the observed repeatability variance ($\sigma_{repeatability}^2$), yielding an overly optimistic evaluation of the gauge's performance.

## 3.2. Relationship Between Part Size and Measurement Error (Correlation Analysis)

A fundamental assumption of the additive ANOVA model used in continuous MSA is that measurement error is homoscedastic across the entire operating range. Specifically, the magnitude of the measurement error must not scale (increase or decrease) as the physical size of the measured part changes.

To analytically validate this, we compute the Pearson Product-Moment Correlation Coefficient ($r$) between the part means ($\bar{X}$) and the part standard deviations ($s$) across all trials for each specific operator. We test the following hypotheses:

$$
\begin{alignat*}{4}
&& H_0 &: r = 0 && \text{Error variance is independent of part magnitude} \\
&& H_A &: r \neq 0 && \text{Error variance correlates with part magnitude}
\end{alignat*}
$$

**Validation Protocol:**
1. Aggregate the mean ($\bar{X}$) and standard deviation ($s$) for each part, calculating these metrics independently for each operator's trials.
2. Generate a scatter plot mapping $\bar{X}$ (x-axis) against $s$ (y-axis) with a fitted linear regression line.
3. Calculate the Pearson $r$ and its associated $p$-value.
4. If $p > 0.05$, fail to reject $H_0$; the independence assumption is satisfied.

> **Deep Dive:**
> If $p \le 0.05$, your measurement error is mathematically a function of the part size (e.g., larger parts intrinsically yield proportionally larger measurement errors). When this heteroscedasticity occurs, standard linear ANOVA becomes statistically invalid. To resolve this, a data scientist must either apply a mathematical transformation to the raw data (such as a logarithmic or Box-Cox transformation) to stabilize the variance prior to the MSA, or rely on alternative non-linear assessment methodologies.

## 3.3. Normality Testing by Part and Operator

Standard industrial capability metrics, such as the Precision-to-Tolerance ($P/T$) ratio, rely on multiplying the standard deviation of the gauge by $6$ (i.e., $6\sigma$). This scaling mathematically assumes that the underlying measurement errors follow a Gaussian (Normal) distribution, where $\pm 3\sigma$ safely encapsulates $99.73\%$ of the systemic variation.

If the error distribution is heavily skewed, multimodal, or heavy-tailed, the $6\sigma$ calculation will severely misrepresent the true spread of the measurement system.

**Testing Protocol:**
* Because the sample size of repeated measures per part is exceedingly small (typically $n=4$ to $n=8$ trials), standard normality tests like Kolmogorov-Smirnov lack sufficient statistical power.
* Instead, the **Anderson-Darling (AD)** or **Shapiro-Wilk** tests must be used, as they maintain high sensitivity to deviations in the tails even at very low sample sizes.
* The tests are partitioned and executed for each unique Part-Operator combination.

Evaluate the computed $p$-values:
* **$p \ge 0.05$**: Fail to reject the null hypothesis; the measurement errors can be safely modeled as normally distributed.
* **$p < 0.05$**: Reject the null hypothesis; the normality assumption is violated. 

> **Tutor Insight:** 
> When testing $25$ parts across $3$ operators, you are executing $75$ independent normality tests. By pure statistical chance at a $95\%$ confidence level, you should expect roughly $3$ to $4$ tests to fail (show $p < 0.05$) even if the true underlying distribution is perfectly normal. Do not discard a gauge just because a few combinations flag red. However, if a massive cluster of $p$-values fails the test, you have a systemic normality failure and must abandon the standard $6\sigma$ multiplier, opting instead for empirical natural tolerance limits.

# 4. Statistical Process Control (SPC) Charting

In the context of a Measurement Systems Analysis (MSA), Statistical Process Control (SPC) charts are utilized as diagnostic gates. However, their interpretation differs fundamentally from standard production monitoring. Because the part measurement order is randomized rather than chronological, standard time-series heuristics (runs, trends, and cycles) are completely ignored. We evaluate only whether points fall inside or outside the calculated control limits.  **Note:** The x-axis of the charts are in parts.


## 4.1. Evaluating Measurement Control via R Charts

The Range ($R$) chart evaluates the stability and consistency of the measurement error (repeatability) across all trials and operators.  
* **Diagnostic Goal:** The $R$ chart must demonstrate a state of strict statistical control. 
* **Interpretation:** Each point on the chart represents the range (Maximum - Minimum) of the repeated measurements for a single part by a specific operator. If the measurement system is stable, all plotted ranges will fall within the upper and lower control limits (UCL and LCL).
* **Data Visualization Note:** Because the x-axis represents randomized parts rather than a continuous time series, the discrete points on the chart should *not* be connected by lines. 

If points fall outside the control limits on the $R$ chart, the measurement process is fundamentally unstable. The analysis must be halted, and the physical measurement process investigated before any variance components are calculated.

## 4.2. Evaluating System Discrimination via X-bar Charts

The Average ($\bar{X}$) chart evaluates the discrimination power of the measurement system—its ability to effectively detect physical differences between the parts.

* **Diagnostic Goal:** The $\bar{X}$ chart must demonstrate a state of being significantly **out of statistical control**.
* **Interpretation:** Each point represents the average measured value of a specific part. Crucially, the control limits on this specific $\bar{X}$ chart are calculated using the measurement error derived from the $R$ chart, *not* the variance of the parts themselves. 
* **The Discrimination Mechanism:** If the measurement system has adequate resolution, the true physical variation between the parts will easily exceed the tight control limits established by the gauge's internal noise. Therefore, a highly capable gauge will plot the vast majority of part averages well outside the UCL and LCL.

> **Tutor Insight:** 
> This is often the most counter-intuitive concept for engineers learning MSA. In standard manufacturing, an "out-of-control" $\bar{X}$ chart means your production line is failing. In an MSA short-term study, an "out-of-control" $\bar{X}$ chart means your gauge is succeeding! If all your part averages fall *inside* the control limits, your gauge lacks the resolution to distinguish the parts from each other; it is effectively just measuring its own internal noise.

# 5. Short Term Analysis of Variance (ANOVA)

Once the experimental data has passed the preliminary control chart validations (R chart in-control, X-bar chart out-of-control) and assumptions of homoscedasticity and normality are met, we proceed to quantify the exact sources of measurement error using a Two-Way Analysis of Variance (ANOVA) with interaction.

## 5.1. Constructing the ANOVA Source Table

The ANOVA model partitions the total observed variance into orthogonal components. In a standard Gauge R&R study, this involves a crossed experimental design where every appraiser measures every part. 

The sources of variation in the ANOVA table include:
* **Part:** The true physical variation between the manufactured specimens.
* **Appraiser:** The systemic bias or difference in average measurements between different operators.
* **Part $\times$ Appraiser (Interaction):** The variation occurring if different appraisers measure specific parts differently (e.g., an operator struggles to measure extremely small parts but is accurate on large parts).
* **Repeatability (Error):** The residual variance, representing the internal noise of the gauge itself when the same part is measured by the same appraiser.

## 5.2. Components of Variance (Repeatability, Reproducibility, and Interaction)

ANOVA fundamentally outputs Mean Squares ($MS$), which are variance estimates. However, to isolate the pure variance component ($\sigma^2$) for each factor, we must extract them using the Expected Mean Squares equations. 

Assuming a random-effects model where $p$ is the number of parts, $a$ is the number of appraisers, and $n$ is the number of trials per part, the variance components are derived as follows:

$$
\begin{alignat*}{4}
&& \sigma_{Repeatability}^2 &= MS_{Error} && \text{Estimated directly from residual error} \\
&& \sigma_{Interaction}^2 &= \dfrac{MS_{Interaction} - MS_{Error}}{n} && \text{Solve for interaction variance} \\
&& \sigma_{Appraiser}^2 &= \dfrac{MS_{Appraiser} - MS_{Interaction}}{p \cdot n} && \text{Solve for pure appraiser variance} \\
&& \sigma_{Reproducibility}^2 &= \sigma_{Appraiser}^2 + \sigma_{Interaction}^2 && \text{Total operator-induced variance} \\
&& \sigma_{GageR\\&R}^2 &= \sigma_{Repeatability}^2 + \sigma_{Reproducibility}^2 && \text{Total measurement system variance}
\end{alignat*}
$$

> **Deep Dive:**
> Because we are subtracting Mean Squares to estimate variance components, it is mathematically possible to compute a negative variance (e.g., if $MS_{Error} > MS_{Interaction}$). In real-world data science and statistical software like R or Minitab, any negative variance component is conventionally forced to zero, and the ANOVA model is often refitted without the interaction term (pooling the interaction sum of squares into the error sum of squares) to improve the estimation of repeatability.

## 5.3. Study Variability and Tolerance Analysis

Once the pure variance components ($\sigma^2$) are extracted, they are converted into standard deviations ($\sigma$). These standard deviations are then scaled to evaluate the measurement system against the true process variation and the engineering specifications.

### 5.3.1. Study Variation (SV)
The Study Variation represents the spread that captures $99.73\%$ of the variation for a given normally distributed component.

$$
\begin{alignat*}{4}
&& SV_{component} &= 6 \cdot \sigma_{component} && \text{Standard } 6\sigma \text{ spread}
\end{alignat*}
$$

### 5.3.2. Proportional Metrics
To determine if the gauge is acceptable, we evaluate the Gauge R&R variance as a percentage of Total Variation (process-focused) or Tolerance (customer-focused).

* **% Contribution (Variance based):** Measures the proportion of the total variance. Because variances are additive, these percentages will sum to exactly $100\%$.
* **% Study Variation (Standard Deviation based):** Measures the proportion of the total spread. Because standard deviations do not add linearly ($\sigma_{total} \neq \sigma_1 + \sigma_2$), the % Study Variation column will *not* sum to $100\%$.

$$
\begin{alignat*}{4}
&& \\%Contribution &= \left( \frac{\sigma_{GageR\\&R}^2}{\sigma_{Total}^2} \right) \cdot 100 && \text{Must sum to 100%} \\
&& \\%StudyVariation &= \left( \frac{SV_{GageR\\&R}}{SV_{Total}} \right) \cdot 100 && \text{Will not sum to 100%} \\
&& \\%Tolerance (P/T) &= \left( \frac{SV_{GageR\\&R}}{USL - LSL} \right) \cdot 100 && \text{Precision-to-Tolerance Ratio}
\end{alignat*}
$$

> **Tutor Insight:** 
> For industrial acceptance, the strict rule of thumb is that `%StudyVariation` or `%Tolerance` must be $< 10\%$. A value between $10\%$ and $30\%$ is considered marginally acceptable depending on the application and cost of a better gauge. Any value $> 30\%$ means the measurement system is unacceptable and must be improved or replaced.

# 6. System Discrimination Metrics

While ANOVA provides the raw variance components and proportional metrics (such as % Contribution and Precision-to-Tolerance), system discrimination metrics provide a practical, physical interpretation of the gauge's resolution relative to the actual process variation. These metrics determine if the measurement system can reliably sort parts into distinct groups.

## 6.1. Number of Distinct Categories (NDC)

The Number of Distinct Categories (NDC) is an AIAG-standard metric that calculates the number of distinct, non-overlapping $97\%$ confidence intervals that can span the expected product variation. In practical terms, it answers the question: *"How many different sizes or categories can this gauge reliably sort the current production parts into?"*

The metric is mathematically derived from the ratio of the true part variation to the measurement system error:

$$
\begin{alignat*}{4}
&& NDC &= \sqrt{2} \left( \frac{\sigma_{Part}}{\sigma_{GageR\\&R}} \right) && \\
&&     &\approx 1.41 \left( \frac{\sigma_{Part}}{\sigma_{GageR\\&R}} \right) && \text{Standard AIAG formulation}
\end{alignat*}
$$

**Critical Calculation Rule (Truncation):**
When calculating the NDC, the final value must be **truncated** to the integer (the floor), not rounded to the nearest integer. A gauge cannot possess a fraction of a category. For example, an calculated $NDC$ of $4.98$ must be reported as $4$.

**Acceptance Criteria:**
* **$NDC \ge 5$:** The measurement system is acceptable. It can reliably distinguish between at least 5 different sizes within the process spread.
* **$2 \le NDC \le 4$:** The system is marginally acceptable, often only capable of binary sorting (e.g., pass/fail, large/small) depending on the process capability.
* **$NDC = 1$:** The system is completely unacceptable. The gauge noise completely masks the part-to-part variation, rendering the gauge useless for process control.

> **Tutor Insight:** 
> If your ANOVA yields an $NDC < 5$, immediately check the Part-to-Part standard deviation ($\sigma_{Part}$) from your sample against the historical production standard deviation. As discussed during the experimental design phase, if you sampled $25$ nearly identical parts, $\sigma_{Part}$ will be artificially close to zero, forcing the NDC to fail mathematically regardless of how precise the actual gauge is.

## 6.2. Discrimination Ratio (Signal-to-Noise)

The Discrimination Ratio, often referred to in MSA literature as the Signal-to-Noise Ratio (SNR), provides a direct, unscaled comparison of the "signal" (the true physical differences between parts) versus the "noise" (the error introduced by the measurement system).

$$
\begin{alignat*}{4}
&& SNR &= \frac{\sigma_{Part}}{\sigma_{GageR\\&R}} && \text{Ratio of Part StdDev to Gauge StdDev}
\end{alignat*}
$$

While the NDC mathematically scales this ratio by $1.41$ to represent non-overlapping intervals, the raw SNR is frequently used in broader data science contexts outside of automotive AIAG standards to evaluate the fidelity of continuous data pipelines. A higher SNR indicates a cleaner data stream where the actual phenomena strongly overpower the sensor or collection noise.

# 7. Data Visualization for MSA

While the tabular ANOVA output and the calculated discrimination metrics (such as the Number of Distinct Categories) provide the strict mathematical gating for a measurement system, data visualization is essential for diagnosing the specific root causes of variation. Graphical analysis translates abstract variance components into actionable engineering insights.

## 7.1. Component Contribution Visualization (Bar Plots)

The Component Contribution Bar Plot is the primary reporting tool for summarizing the output of the ANOVA. It visually contrasts the magnitude of the measurement error against the true process variation.

* **Structure:** The x-axis represents the specific variance categories (Total Gage R&R, Repeatability, Reproducibility, Part-to-Part). The y-axis represents the percentage scale ($0\%$ to $100\%$).
* **Dual Metrics:** Typically, two adjacent bars are plotted for each category. One bar represents the `%Contribution` (which sums to $100\%$ across all components) and the second bar represents the `%StudyVariation` (derived from the $6\sigma$ spread).
* **Diagnostic Goal:** In a capable measurement system, the "Part-to-Part" bars will visually dominate the chart, pushing towards $100\%$, while the "Total Gage R&R" bars remain minimized (ideally $< 10\%$).

## 7.2. Distribution and Variance Visualization (Box Plots)

Box plots provide a non-parametric visual assessment of the distribution, median bias, and dispersion (variance) across different categorical groupings. They are highly effective at exposing outlier trials or skewed distributions that might violate the underlying $6\sigma$ normality assumption.

* **Measurement by Appraiser:** By plotting the raw measurements on the y-axis against the specific Appraiser on the x-axis, we assess Reproducibility. If the median lines (the center of the boxes) are misaligned horizontally, there is a systemic bias between operators. If the interquartile ranges (the height of the boxes) differ significantly, it indicates that operators have different levels of precision.
* **Measurement by Part:** By plotting the measurements on the y-axis against the specific Part on the x-axis, we assess the discrimination power. We want to see small, tight boxes (low gauge noise) that are widely dispersed vertically from one another (high part-to-part variation).

## 7.3. Part-Operator Interaction Plots

The interaction term from the two-way ANOVA, $\sigma_{Interaction}^2$, mathematically dictates whether an appraiser's bias changes depending on the specific part being measured. The Part-Operator Interaction Plot visually confirms this calculation.

* **Structure:** The x-axis represents the individual Parts. The y-axis represents the Average Measurement ($\bar{X}$). A distinct line is plotted for each unique Appraiser connecting their average measurements for each part.
* **Parallel Lines:** If the lines are perfectly parallel (maintaining a constant vertical distance from each other across all parts), there is zero interaction. The operators might have a baseline bias, but it is consistent.
* **Intersecting Lines:** If the lines converge, diverge, or cross each other, a strong Part-Operator interaction exists.

> **Tutor Insight:** 
> Intersecting lines on an interaction plot are a massive red flag in industrial metrology. It implies a non-linear failure mode in your process. For example, Appraiser A might measure small parts accurately but heavily overestimate large parts, while Appraiser B does the exact opposite. This cannot be fixed by a simple offset calibration; it usually requires retraining the operators or redesigning the physical fixture holding the parts.


```R
# Startup Code
require(lolcat)
require(dplyr)
require(flextable)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999, digits = 10)
options(show.signif.stars=FALSE)   # Turn off * to indicate significance

# Short Term MSA ----------------------------------------------------------
Short.Term.Study.Data <- read.delim("G:/My Drive/Coursera/Course 3 - Methods for Quality Improvement - Measurement Systems Analysis/Module 4 MSA Continuous Part 2/Short Term Study Data.txt")
View(Short.Term.Study.Data)
st<-Short.Term.Study.Data

# Review structure of file ------------------------------------------------
str(st)

# Change Part and Operator to Factors -------------------------------------
st$Part<-factor(st$Part)
st$Operator<-factor(st$Operator
                    ,labels = c("Op 1", "Op 2", "Op 3"))


# Random Sequence Generator -----------------------------------------------
sample.int(n = 25)

# Summary - Measurement Error should be normally distributed 
# for most parts --------
norm<-ro(summary.continuous(fx = Value~Part*Operator, data = st),4)
norm<-norm[-c(4,5,6)]

norm %>%
  flextable %>%
  add_header_lines(values = "Normality Test by Part / Operator") %>%
  color(~adtest.p < 0.05, ~adtest.p, color = "red") %>%
  color(~swtest.p < 0.05, ~swtest.p, color = "red") %>%
  theme_box()

# Xbar and R Chart --------------------------------------------------------
# Split Data by Operator
Op1<-st[which(st$Operator=="Op 1"),]
Op1<-Op1[order(Op1$Part),]

Op2<-st[which(st$Operator=="Op 2"),]
Op2<-Op2[order(Op2$Part),]

Op3<-st[which(st$Operator=="Op 3"),]
Op3<-Op3[order(Op3$Part),]

# Extract data
op1.chart<-spc.chart.variables.mean.and.meanrange(data = Op1$Value
                                                  , sample = as.numeric(Op1$Part)
                                                  , combine.charts="separate"
                                                  , chart1.display=F
                                                  , chart2.display=F)


op2.chart<-spc.chart.variables.mean.and.meanrange(data = Op2$Value
                                                  , sample = as.numeric(Op1$Part)
                                                  , combine.charts="separate"
                                                  , chart1.display=F
                                                  , chart2.display=F)

op3.chart<-spc.chart.variables.mean.and.meanrange(data = Op3$Value
                                                  , sample = as.numeric(Op1$Part)
                                                  , combine.charts="separate"
                                                  , chart1.display=F
                                                  , chart2.display=F)

# Combine means and ranges
means<-c(op1.chart$parameter.means
         , op2.chart$parameter.means
         , op3.chart$parameter.means)

ranges<-c(op1.chart$parameter.ranges
          , op2.chart$parameter.ranges
          , op3.chart$parameter.ranges)

# Create combined chart
spc.cc<-spc.chart.variables.mean.and.meanrange.simple(
  means = means,
  ranges = ranges,
  sample.size = 5,
  combine.charts = "separate",
  x = c(1:25, 1:25, 1:25),
  chart1.main = "Mean Chart by Operator",
  chart1.xlab = "Part",
  chart2.main = "R Chart by Operator",
  chart2.xlab = "Part",
  chart1.line.col = "white",
  chart2.line.col = "white",
  chart1.after.plot = function() {
    abline(v = c(25.5, 50.5)
           , lty = "longdash")
    
    mtext("Operator 1", side = 3
          , at = 3)
    mtext("Operator 2", side = 3
          , at = 30)
    mtext("Operator 3", side = 3
          , at = 55)
  }
  ,
  chart2.after.plot = function() {
    abline(v = c(25.5, 50.5)
           , lty = "longdash")
    
    mtext("Operator 1", side = 3
          , at = 3)
    mtext("Operator 2", side = 3
          , at = 30)
    mtext("Operator 3", side = 3
          , at = 55)
  }
  
)

# Part Size Mean vs Variation (within each Operator) ----------------------

# Operator 1 --------------------------------------------------------------
op1.mean <- aggregate(
  x = Op1$Value,
  by = list(Op1$Part),
  FUN = mean);op1.mean

op1.sd <- aggregate(
  x = Op1$Value,
  by = list(Op1$Part),
  FUN = sd);op1.sd

op1.data<-cbind(op1.mean$x, op1.sd$x)
op1.data<-as.data.frame(op1.data)
names(op1.data)<-c("Mean", "Std_Dev")
op1.data

# Pearson Product Moment Correlation Coefficient
(r.op1 <- round(cor(x = op1.data$Mean
                    , y = op1.data$Std_Dev), 3))

# Scatterplot of Mean vs Standard deviation
plot(
  x = op1.data$Mean,
  y = op1.data$Std_Dev,
  pch = 19,
  xlab = "Mean",
  ylab = "Standard Deviation",
  main = "Correlation of Mean and Std. Dev.")
abline(lm(Std_Dev ~ Mean, data = op1.data), col = "blue")
mtext(bquote(paste("r =", .(r.op1), side = 3)))

# Test to see if r is different from zero
cor.pearson.r.onesample(x = op1.data$Mean
                       ,y = op1.data$Std_Dev)


# Operator 2 --------------------------------------------------------------
op2.mean <- aggregate(
  x = Op2$Value,
  by = list(Op2$Part),
  FUN = mean);op2.mean

op2.sd <- aggregate(
  x = Op2$Value,
  by = list(Op2$Part),
  FUN = sd);op2.sd

op2.data<-cbind(op2.mean$x, op2.sd$x)
op2.data<-as.data.frame(op2.data)
names(op2.data)<-c("Mean", "Std_Dev")
op2.data

# Pearson Product Moment Correlation Coefficient
(r.op2<-round(cor(x = op2.data$Mean
                 ,y = op2.data$Std_Dev),3))

# Scatterplot of Mean vs Standard deviation
plot(
  x = op2.data$Mean,
  y = op2.data$Std_Dev,
  pch = 19,
  xlab = "Mean",
  ylab = "Standard Deviation",
  main = "Correlation of Mean and Std. Dev.")
abline(lm(Std_Dev ~ Mean, data = op2.data), col = "blue")
mtext(bquote(paste("r =", .(r.op2), side = 3)))

# See if r is significantly different than zero
cor.pearson.r.onesample(x = op2.data$Mean
                       ,y = op2.data$Std_Dev)

# Operator 3
op3.mean <- aggregate(
  x = Op3$Value,
  by = list(Op3$Part),
  FUN = mean);op3.mean
  
op3.sd <- aggregate(
  x = Op3$Value,
  by = list(Op3$Part),
  FUN = sd);op3.sd

op3.data<-cbind(op3.mean$x, op3.sd$x)
op3.data<-as.data.frame(op3.data)
names(op3.data)<-c("Mean", "Std_Dev")
op3.data

# Pearson Product Moment Correlation Coefficient
(r.op3<-round(cor(x = op3.data$Mean
                 ,y = op3.data$Std_Dev),3))

# Scatterplot of Mean vs Standard deviation
plot(
  x = op3.data$Mean,
  y = op3.data$Std_Dev,
  pch = 19,
  xlab = "Mean",
  ylab = "Standard Deviation",
  main = "Correlation of Mean and Std. Dev.")
abline(lm(Std_Dev ~ Mean, data = op3.data), col = "blue")
mtext(bquote(paste("r =", .(r.op3), side = 3)))

# See if r is significantly different than zero
cor.pearson.r.onesample(x = op3.data$Mean
                       ,y = op3.data$Std_Dev)

# Short Term MSA ANOVA ----------------------------------------------------
st.out <-ro(
    msa.continuous.repeatability.reproducibility(
      measurement = st$Value,
      part        = st$Part,
      appraiser   = st$Operator,
      stat.lsl    = 180,
      stat.usl    = 220),5)

(anova.st.out <- data.frame(st.out$summary.aov.full[[1]]))

# Add rownames to ANOVA Table
anova.st.out$Source<-rownames(anova.st.out)
anova.st.out<-anova.st.out[c(6,1,2,3,4,5)]

# ANOVA Source Table ------------------------------------------------------
anova.st.out %>%
  flextable() %>%
  add_header_lines(values = "ANOVA Source Table") %>%
  colformat_double(j=c('Sum.Sq','Mean.Sq', 'F.value', 'Pr..F.'), digits=4, na_str = '') %>%
  theme_box()

# Components of Variance --------------------------------------------------
comp.st.var<-data.frame(st.out$ev.full)
comp.var.st.out<-comp.st.var[1:2]

# Add rownames to Variance Component Table
comp.var.st.out$Source<-rownames(comp.var.st.out)
comp.var.st.out<-comp.var.st.out[c(3,1,2)]

comp.var.st.out %>%
  flextable() %>%
  add_header_lines(values = "Components of Variance") %>%
  colformat_double(j=c('Component'), digits=4) %>%
  theme_box

# Study Variation ---------------------------------------------------------
study.st.var<-data.frame(st.out$ev.full)
study.var.st.out<-study.st.var[3:6]

# Add rownames to Study Variation Table
study.var.st.out$Source<-rownames(study.var.st.out)
study.var.st.out<-study.var.st.out[c(5,1,2,3,4)]

study.var.st.out %>%
  flextable() %>%
  add_header_lines(values = "Study Variability") %>%
  colformat_double(j=c('StdDev','StudyVar'), digits=4) %>%
  theme_box

# Number of distinct categories (NDC) -------------------------------------
# Should be greater than 5
st.out$ev.reduced.number.distinct.categories

# Discrimination Ratio
st.out$ev.reduced.discrimination.ratio

# Data Visualization ------------------------------------------------------
# Barplot - Components of Variance ----------------------------------------

# Subset data for barplot
bp.compvar<-comp.var.st.out[c(1:3,6),]

barplot(height = bp.compvar$Pct_Cont
        , names.arg = c("GR&R", "Repeat", "Reprod","Part")
        , main = "Components of Variation"
        , ylab = "Percent Contribution"
        , col = "light blue")

abline(h=0)
abline(h=9, lty=2)

# Boxplot - Value by Operator ---------------------------------------------
boxplot(Value ~ Operator,
        data = st,
        col = "red",
        main = "Value by Operator")

# Boxplot - Value by Part -------------------------------------------------
boxplot(Value ~ Part,
        data = st,
        col = "goldenrod",
        main = "Value by Part")

# Line / Point Chart - Value by Part --------------------------------------
lc <-aggregate(st$Value
               ,by = list(as.numeric(st$Part))
               ,FUN = mean)

spc.run.chart(
  x = lc$x,
  type = "p",
  main = "Value by Part",
  xlab = "Part",
  ylab = "Value"
)

points(
  x   = st$Part,
  y   = st$Value,
  pch = 19,
  col = " grey",
  cex = 0.6,
  bty = "n"
)

# Part Operator Interaction -----------------------------------------------
plot(op1.chart$parameter.means,
     type = "o",
     pch = 19,
     col = "red",
     xlab = "Part",
     ylab = "Value"  ,
     main = "Part - Operator Interaction",
     ylim = c(min(op1.chart$parameter.means, op2.chart$parameter.means,op3.chart$parameter.means),
              max(op1.chart$parameter.means, op2.chart$parameter.means,op3.chart$parameter.means)
     )
)
lines(
  op2.chart$parameter.means,
  type = "o",
  pch = 19,
  col = "blue",
  lty = 2
)

lines(
  op3.chart$parameter.means,
  type = "o",
  pch = 19,
  col = "forest green",
  lty = 2
)
legend("bottomright",inset = c(0, 1),
       xpd = TRUE,
       legend = c("Op 1", "Op 2","Op 3"),
       col = c("red", "blue","forest green"),
       horiz = T,
       lty = 1:2,
       cex = 0.8,
       bty = "n"
)
```