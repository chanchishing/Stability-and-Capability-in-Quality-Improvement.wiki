# 1. Foundations of Non-Normal Capability Analysis

## 1.1 The Breakdown of the Central Limit Theorem

### 1.1.1 Why Control Charts Tolerate Non-Normality
When monitoring a process using traditional Shewhart control charts (such as $\bar{X}$ and $R$ or $\bar{X}$ and $s$ charts), the mathematical validity of the control limits relies on the sampling distribution of the subgroup averages rather than the individual measurements. The Central Limit Theorem (CLT) guarantees that as long as the subgroup size is sufficiently large, the distribution of the subgroup means approaches a normal distribution, even if the underlying process data is highly skewed or non-normal. Even when dealing with individuals and moving range ($X$/MR) charts, control charts primarily evaluate process stability over time rather than exact population fractions, giving them a level of empirical robustness. The CLT effectively buffers control charts from the immediate consequences of non-normality.

### 1.1.2 Why Process Capability Metrics Fail Under Non-Normal Individual Observations
Unlike control charts, process capability analysis evaluated through metrics like **C_p** and **C_pk** focuses entirely on the conformance of individual product units against explicit specification limits. Because capability analysis evaluates individual data points rather than subgroup means, the stabilizing effect of the Central Limit Theorem is completely absent. 

Standard capability calculations assume that the underlying data follows a Gaussian distribution where a total spread of **6-sigma** ($\pm 3\sigma$) captures exactly **99.73%** of the process output. When individual observations stem from a non-normal distribution, the true tail percentiles diverge drastically from these standard normal thresholds. Consequently, utilizing standard normal capability formulas on non-normal data yields highly inaccurate reflections of the process's true operating state.

> **Tutor Insight:** > A common pitfall in professional certification exams and industrial setups is assuming that if a process is "In Control" on a control chart, standard capability formulas apply. Remember: Control charts assess **stability** (using the CLT via averages or empirical limits), whereas capability assesses **conformance to specifications** (using individual measurements). When individuals are non-normal, you must bypass standard normal capability calculations to avoid severe operational errors.

## 1.2 Risk Inflation and Decision Errors

### 1.2.1 Underestimation vs. Overestimation of Defect Rates (PPM)
Process capability indices serve as primary metrics for risk assessment and operational decision-making. Applying normal-distribution formulas to a non-normal process distorts these indices, causing an organization to either underestimate or overestimate its true risk profile. 

For instance, if a process exhibits a positive skew (where data is bunched on the lower end with a long tail extending toward the higher values), the actual probability of exceeding the Upper Specification Limit (USL) is significantly higher than what a normal distribution curve predicts. Erroneously relying on the normal assumption will underestimate the Parts Per Million (PPM) defect rate in the upper tail. This miscalculation leads to unexpected product rejections, high scrap costs, and major distributor or customer claims due to out-of-specification deliverables.

### 1.2.2 The Impact of Skewness and Kurtosis on Tail Risk Evaluation
* **Skewness:** Measures the asymmetry of the peak and tails relative to the center line. In a positively skewed process, the median sits lower than the mean, forcing a larger proportion of actual observations into the upper tail than standard normal theory dictates.
* **Kurtosis:** Measures the "fatness" or thickness of the tails. High kurtosis indicates a leptokurtic distribution with heavy tails, meaning extreme values occur far more frequently than predicted by a normal distribution.

Standard capability indices treat tail risks symmetrically and light-tailed. When evaluating non-normal processes, calculating realistic tail risk requires precise distribution mapping or mathematical transformation to model the exact probabilities at the process boundaries.

| Metric Context | Normal Distribution Assumption | Non-Normal Distribution Reality |
| :--- | :--- | :--- |
| **Statistical Support** | Leverages the Central Limit Theorem for subgroup averages. | Completely dependent on the exact shape of individual observations. |
| **Tail Symmetry** | Assumes perfectly symmetric tails ($\pm 3\sigma$ or $99.73\%$ coverage). | Typically asymmetric (skewed) or heavy-tailed (kurtotic). |
| **Risk Calculation** | Accurately maps the index value straight to a standard Z-score. | Distorts index values, leading to under- or over-reported PPM defect rates. |


# 2. Method 1: Data Transformation Framework (The Log-Normal Approach)

## 2.1 Case Study: Food Distributor Delivery Temperature Problem

### 2.1.1 Process Parameters and Operational Context
In food logistics, maintaining tight control over refrigeration temperatures is critical to preventing microbial growth and ensuring food safety. In this case study, a food distributor monitors the temperature of refrigeration units inside delivery trucks immediately upon arrival at the distribution center. The operational parameters are governed by strict bilateral engineering specification limits:
* **Lower Specification Limit ($LSL$):** $37^\circ\text{F}$ 
* **Upper Specification Limit ($USL$):** $49^\circ\text{F}$ 
* **Nominal Target ($T$):** $43^\circ\text{F}$ 

Any truck arriving with an internal temperature outside the $[37^\circ\text{F}, 49^\circ\text{F}]$ window is rejected immediately. The cargo is declared a total loss due to spoilage, and a financial insurance claim is filed against the distributor. Managing the risk of out-of-specification arrivals is therefore a high-stakes operational priority.

### 2.1.2 Diagnostics and Normality Violation
Initial statistical screening via an Individuals and Moving Range ($X$/MR) control chart established that the process was operating in a state of statistical control over time. However, analyzing individual temperature observations revealed a prominent violation of standard assumptions:
* The data displayed a clear right-skewed (positive skewness) architecture.
* Formal hypothesis testing for skewness confirmed a significant departure from normal distribution criteria.

Because capability indices assess the conformity of individual items rather than subgroup means, relying on traditional Gaussian capability calculations would distort tail-risk assessments and lead to flawed operational decisions.

## 2.2 Non-Normal Parameter and Specification Mapping

### 2.2.1 Logarithmic Transformation Methodology
To rectify the positive skewness and restore mathematical validity to the capability analysis, a parametric data transformation framework is deployed. Since the raw temperature values $X$ follow a log-normal distribution, taking the natural logarithm maps the non-normal dataset into a normal space $Y$:

$$Y = \ln(X)$$

Once transformed, the vector $Y$ meets Gaussian distribution criteria, permitting standard normal quantile evaluations while preserving the underlying probability bounds of the physical process.

### 2.2.2 Specification Boundary Transformation
When shifting analysis to the transformed normal domain, the engineering specification limits must be transformed using identical logarithmic operators. This maps the boundaries directly to the scaled data:

$$LSL_{trans} = \ln(37) \approx 3.6109$$
$$Target_{trans} = \ln(43) \approx 3.7612$$
$$USL_{trans} = \ln(49) \approx 3.8918$$

This transformation preserves the precise probability coverage of the original limits while establishing a symmetric normal workspace for downstream parameter estimations.

## 2.3 Mathematical Derivation of Transformed Capability Indices

### 2.3.1 Quantile-Based Natural Tolerance ($NT$)
Under standard normal assumptions, the natural tolerance ($NT$) equals $6\sigma$. For non-normal architectures, the natural tolerance must be re-anchored to the specific quantiles that contain exactly $99.73\%$ of the individual process output. The tail risks are split evenly with $\alpha/2 = 0.00135$ allocated to each tail.

Using the inverse cumulative distribution function for the log-normal distribution (`qlnorm`), the parameters are extracted from the mean of the logged data ($\mu_{log}$) and the standard deviation of the logged data ($\sigma_{log}$):

$$NT = qlnorm(0.99865, \mu_{log}, \sigma_{log}) - qlnorm(0.00135, \mu_{log}, \sigma_{log})$$

For this specific food delivery dataset, the calculated non-normal natural tolerance evaluates to $NT = 15.8$.

### 2.3.2 Potential Capability ($C_{ccp}$)
The potential capability index for non-normal distributions ($C_{ccp}$ or non-normal $C_p$) measures the maximum performance capability of the process based strictly on its total spread relative to specification widths, independent of centering:

$$
\begin{alignat*}{4}
&& C_{ccp} &= \frac{USL - LSL}{NT} && \text{Define non-normal potential capability}  \\
&& &= \frac{49 - 37}{15.8} && \text{Substitute project constraints and derived NT}  \\
&& &= \frac{12}{15.8} && \text{Simplify numerator values} \\
&& &\approx 0.7595 && \text{Compute final index value}  \\
\end{alignat*}
$$

### 2.3.3 Equivalent $C_{pk}$ Synthesis via Standard Normal $Z$-Scores
Standard asymmetric indices ($C_{pk}$) cannot be reliably computed on transformed data using basic delta-to-sigma ratios. Instead, an *equivalent $C_{pk}$* is synthesized using a probability-to-Z mapping strategy:

1. Compute the expected non-conformance proportions in the lower and upper tails using the exact parametric distribution ($plnorm$):
   $$p_{lower} = P(X < LSL) = plnorm(37, \mu_{log}, \sigma_{log}, \text{lower.tail} = \text{TRUE})$$
   $$p_{upper} = P(X > USL) = plnorm(49, \mu_{log}, \sigma_{log}, \text{lower.tail} = \text{FALSE})$$
2. For this positive-skew process, the upper tail carries significantly higher risk ($p_{upper} > p_{lower}$), making it the binding constraint.
3. Map this binding out-of-specification tail area back into a standard normal $Z$-score using the standard inverse normal function (`qnorm`):
   $$Z_{upper} = qnorm(1 - p_{upper})$$
4. Normalize the $Z$-score against the standard 3-sigma scaling factor:

$$
\begin{alignat*}{4}
&& C_{pk} &= \frac{Z_{upper}}{3} && \text{Apply standard 3-sigma normalization denominator}  \\
&& &= \frac{qnorm(1 - p_{upper})}{3} && \text{Substitute inverse standard Gaussian mapping}  \\
&& &\approx 0.6829 && \text{Derived value via R capability execution}  \\
\end{alignat*}
$$

### 2.3.4 Modified Taguchi Capability ($C_{pm}$) for Skewed Distributions
The Taguchi capability index ($C_{pm}$) incorporates a penalty for deviation from the nominal target ($T$). For non-normal and heavily skewed distributions, the process median ($\tilde{x}$) replaces the process mean ($\mu$) as a more robust estimator of central tendency. The formula scales the spread by substituting a modified variance stand-in anchored around the natural tolerance:

$$C_{pm} = \frac{USL - LSL}{6 \sqrt{\left(\frac{NT}{6}\right)^2 + (\tilde{x} - T)^2}}$$

For this process, the median temperature matches the nominal target exactly ($\tilde{x} = T = 43^\circ\text{F}$), reducing the centration penalty term to zero:

$$
\begin{alignat*}{4}
&& C_{pm} &= \frac{49 - 37}{6 \sqrt{\left(\frac{15.8}{6}\right)^2 + (43 - 43)^2}} && \text{Substitute parameters into non-normal Taguchi equation}  \\
&& &= \frac{12}{6 \cdot \left(\frac{15.8}{6}\right)} && \text{Eliminate null target deviation term}  \\
&& &= \frac{12}{15.8} && \text{Cancel coefficients across numerator and denominator} \\
&& &\approx 0.7595 && \text{Yields identity where } C_{pm} = C_{ccp} \text{ under perfect alignment}  \\
\end{alignat*}
$$

> **Tutor Insight:** > In industrial data science deployment, always look for structural identity between metrics. When $C_{pm} = C_{ccp}$ in non-normal systems, it indicates that your distribution's median aligns closely with the engineering target. However, if the process exhibits significant skewness, the median can mask tail behavior. This is precisely why $C_{pk}$ ($0.6829$) drops lower than $C_{ccp}$ ($0.7595$) here—the positive tail stretches past the USL, which is captured by the quantile-based $C_{pk}$ calculation but missed by the centered median metric.

## 2.4 Deconvolution of Process Performance Measures ($P_p$, $P_{pk}$, $P_{pm}$)

### 2.4.1 Impact of Out-of-Control States on Standard Deviation Tracking
Process performance measures ($P_p$, $P_{pk}$, $P_{pm}$) quantify the historical compliance of a system over a given timeframe, rather than projecting future probabilities. If a process suffers from instability or shifts due to special cause variation, its distribution changes over time. 

To calculate capability ($C_p$), you must use a parametric distribution derived from an in-control state. For performance ($P_p$), however, you track the total actual variation using the sample standard deviation ($s$) computed across the entire raw un-grouped data pool, completely ignoring the underlying distribution model.

### 2.4.2 Calculations Leveraging Raw Total Sample Variance
By using the raw sample standard deviation ($s \approx 2.6615$), the performance metrics default back to traditional standard normal equations. The resulting performance parameters summarize historical output as follows:
* **Total Performance ($P_p$):** Calculated directly from the overall sample standard deviation, yielding a total natural tolerance of $6s = 15.969$.
  $$P_p = \frac{USL - LSL}{6s} = \frac{49 - 37}{15.969} \approx 0.7515$$
* **Asymmetric Performance ($P_{pk}$):** Evaluated by tracking the distance from the empirical sample mean ($\mu$) to the nearest specification limit.
  $$P_{pk} = \min\left(\frac{USL - \mu}{3s}, \frac{\mu - LSL}{3s}\right) \approx 0.7055$$
* **Taguchi Performance ($P_{pm}$):** Formulated using traditional mean-to-target penalty architectures:
  $$P_{pm} = \frac{USL - LSL}{6\sqrt{s^2 + (\mu - T)^2}} \approx 0.7444$$

| Metric Category | Potential Capability (Parametric Log-Normal) | Process Performance (Empirical Standard Normal) |
| :--- | :--- | :--- |
| **Statistical Orientation** | Predictive capacity of an in-control system. | Historical summary of overall data collection. |
| **Variance Basis** | Transformed parameters ($\mu_{log}, \sigma_{log}$). | Raw overall sample standard deviation ($s$). |
| **Spread Value ($NT$)** | Derived via `qlnorm` $= 15.8000$. | Derived via $6s$ equation $= 15.9690$. |
| **Potential Index ($C_p$ / $P_p$)**| $0.7595$  | $0.7515$  |
| **Directional Index ($C_{pk}$ / $P_{pk}$)**| $0.6829$  | $0.7055$  |
| **Taguchi Index ($C_{pm}$ / $P_{pm}$)**| $0.7595$  | $0.7444$  |


```mermaid
graph TD
    A[Raw Temperature Observations X] --> B{Diagnostics Screen}
    B -->|Check Skewness & Normality| C[Failed Normality / Positive Skew]
    C --> D[Apply Parametric Log-Transformation Y = ln X]
    D --> E[Transform Specifications: ln 37, ln 43, ln 49]
    E --> F[Calculate Quantile-Based NT via qlnorm]
    F --> G[Extract Potential Capability Ccp = 0.7595]
    F --> H[Determine Tail-Risk Mappings via plnorm]
    H --> I[Map Max Binding Tail Risk via qnorm]
    I --> J[Synthesize Equivalent Cpk = 0.6829]
    F --> K[Apply Median-Centered Taguchi Formula]
    K --> L[Compute Robust Cpm = 0.7595]
```

```R
# Startup Code
require(lolcat)
require(formattable)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# *** The Food Distributor Delivery Problem *** ---------------------------
Delivery <- read.csv("G:/My Drive/Coursera/Course 2 - Methods for Quality Improvement - Stability and Capability/Module 3 - X and MR charts Non Normal/Delivery.dat", sep="")
View(Delivery)

# Descriptive Statistics and Histogram ------------------------------------
nqtr(summary.continuous(Delivery$Temp), 5)
summary(Delivery$Temp)
hist.grouped(Delivery$Temp
             ,xlim=c(min(Delivery$Temp)-1,max(Delivery$Temp))
             ,anchor.value = min(Delivery$Temp)
             ,stat.lsl = 37
             ,stat.target = 43
             ,stat.usl = 49
             ,main = "Original Temperature Data")

# When data are slightly positively skewed, and kurtosis
# is ok, the lognormal transformation may be used

# Lognormal Transformation ------------------------------------------------
Delivery$lntemp<-log(Delivery$Temp)


# Check transformed data for normality ------------------------------------
nqtr(summary.continuous(Delivery$lntemp),5)
hist.grouped(Delivery$lntemp
             ,interval.size = .03
             ,stat.lsl= log(37)
             ,stat.target = log(43)
             ,stat.usl = log(49)
             ,main = "Transformed Temperature Data"
             ,freq = F)
hist.add.distribution.curve.normal(x = Delivery$lntemp
                                   ,lwd = 2    
                                   ,freq = F)

# Find the UNPL and LNPL on the transformed data --------------------------
natural.tolerance.normal(x = Delivery$lntemp)
Delivery.ln<-natural.tolerance.normal(x = Delivery$lntemp)
(LNPL.ln<-Delivery.ln$lower.limit)
(UNPL.ln<-Delivery.ln$upper.limit)


# Transform UNPL and LNPL back to original data ---------------------------
(LNPL<-exp(LNPL.ln))
(UNPL<-exp(UNPL.ln))


# Overall natural tolerance -----------------------------------------------
UNPL-LNPL


# Create control chart with UNPL and LNPL limits for the original  --------
spc.chart.variables.individual.and.movingrange.generic.simple(individuals = Delivery$Temp
                                                              ,chart1.center.line = median(Delivery$Temp)
                                                              ,chart1.control.limits.lcl = LNPL
                                                              ,chart1.control.limits.ucl = UNPL
                                                              ,chart1.main = "Truck Temperature")


# Capability Assessment -------------------------------------
# Now we can evaluate capability
data<-Delivery$Temp


# Define function for natural tolerance -----------------------------------
# Get natural tolerance for Lognormal Distribution for the individual values
f<-function(p,lower.tail) 
  
{
  qlnorm(p = p, meanlog = mean(log(data)), sdlog = sd(log(data)), lower.tail = lower.tail)
  }

natural.tolerance(f)


# Define inputs -----------------------------------------------------------
LSL       <- 37
Target    <- 43
USL       <- 49
l.out     <- plnorm(q = LSL, meanlog = mean(log(data)),sdlog = sd(log(data)),lower.tail = T)
u.out     <- plnorm(q = USL, meanlog = mean(log(data)),sdlog = sd(log(data)),lower.tail = F)
total.out <- l.out + u.out
median    <- median(data)
mean      <- mean(data)
nt_est    <- natural.tolerance(f)$natural.tolerance
s         <- sd(data)
obs.above.spec <- sum(data > USL)
obs.below.spec <- sum(data < LSL)
totaln         <- length(data)


# Capability and Performance Indices --------------------------------------
cap.ln<-spc.capability.summary.ungrouped.nonnormal.simple.R(stat.lsl = LSL
                                                    ,stat.target = Target
                                                    ,stat.usl = USL
                                                    ,process.center.capability = median
                                                    ,process.center.performance = mean
                                                    ,process.variability = s^2
                                                    ,process.n.upper = obs.above.spec
                                                    ,process.n.lower = obs.below.spec
                                                    ,process.n       = totaln
                                                    ,natural.tolerance = nt_est
                                                    ,p.lower           = l.out
                                                    ,p.upper           = u.out)
ro(formattable(cap.ln),4)


# Cp Only ----------------------------------------------
cap.ln[1,1:4]

# Cpk Calculation ---------------------------------------------
# Calculate Cpk using est % OOS
# Determine % OOS using LogNormal curve
(l.out<-plnorm(q = LSL, meanlog = mean(log(data)), sdlog = sd(log(data)), lower.tail = T))
(u.out<-plnorm(q = USL, meanlog = mean(log(data)), sdlog = sd(log(data)), lower.tail = F))
(total.out<-l.out + u.out)

# Make a visualization
# Check to see if these calculations make sense
hist.grouped(Delivery$Temp
             ,stat.lsl = LSL
             ,stat.usl = USL
             ,stat.target = Target
             ,main = "Delivery Temp (LogNormal)"
             ,freq = F)
plot(function(x)dlnorm(x = x, meanlog = mean(log(data)), sdlog = sd(log(data))),35,55, add=TRUE)

# Equivalent Cpk
(Zl<-qnorm(0.004736549, lower.tail=T))
(Zu<-qnorm(0.02024086, lower.tail=F))

(Cpk.lower<-abs(Zl/3))
(Cpk.upper<-Zu/3)

# Cpk Only ----------------------------------------------------------------
cap.ln[2,1:4]

# Cpm Only ----------------------------------------------------------------
cap.ln[3,1:4]

# Capability Indices ------------------------------------------------------
cap.ln[c(1:3,10:12),1:4]

# Pp only -----------------------------------------------------------------
cap.ln[4,1:4]

# Ppk Only ----------------------------------------------------------------
cap.ln[5,1:4]

# Ppm only ----------------------------------------------------------------
cap.ln[6,1:4]

# Performance Indices -----------------------------------------------------
cap.ln[4:9,1:4]
```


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

```R
# Startup Code
require(lolcat)
require(formattable)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# *** Branding Agency RFP Problem ***
RFP_Response_Time <- read.csv("G:/My Drive/Coursera/Course 2 - Methods for Quality Improvement - Stability and Capability/Module 3 - X and MR charts Non Normal/RFP_Response_Time.dat", sep="")
View(RFP_Response_Time)
RFP<-RFP_Response_Time

# Descriptive Statistics and Histogram ------------------------------------
nqtr(summary.continuous(RFP$Time, stat.min=T), 5)
summary(Delivery$Temp)
hist.grouped(RFP$Time
             ,xlim=c(min(RFP$Time)-1,max(RFP$Time))
             ,ylim=c(0,0.12)
             ,anchor.value = min(RFP$Time)
             ,stat.target = 36
             ,stat.usl = 48
             ,main = "RFP Response Time"
             ,freq=F)
hist.add.distribution.curve.exp.low(x = RFP$Time
                                    ,low = min(RFP$Time)
                                    ,lwd=2
                                    ,freq = F)

# Exponential Test ------------------------------------------------
shapiro.wilk.exponentiality.test(x = RFP$Time)


# Generate 3 sigma chart limits for the X chart ------------------------------------
(nt.exp.low<-ro(natural.tolerance.exp.low(x = RFP$Time
                                          ,low = min(RFP$Time)),5))

# Find the UNPL and LNPL --------------------------
(LNPL.exp.low<-nt.exp.low$lower.limit)
(UNPL.exp.low<-nt.exp.low$upper.limit)

# Exponential Moving Range Chart --------------------------
# Monte Carlo Simulation
# Simulation of values anticipated from a standard exponential function with an 
# Omicron of 6.76 and a mean of 15.84:
mc<-rexp.low(n = 100000, low = 6.76, mean = mean(RFP$Time))

# Calculate Moving Range from simulated distribution
mr.exp.low<- c(abs(diff(mc)))


# Calculate natural tolerance for moving ranges ---------------------------
(nt.mr.exp   <-ro(natural.tolerance.exp(x = mr.exp.low),5))
(LNPL.mr.exp <-nt.mr.exp$lower.limit)
(UNPL.mr.exp <-nt.mr.exp$upper.limit)


# Create chart using the generic control chart ---------------------------
exp.low<-spc.chart.variables.individual.and.movingrange.generic.simple(individuals = RFP$Time
                                                                       ,chart1.control.limits.lcl = LNPL.exp.low
                                                                       ,chart1.center.line = mean(RFP$Time)
                                                                       ,chart1.control.limits.ucl = UNPL.exp.low
                                                                       ,chart1.main = "RFP Response Time"
                                                                       ,chart2.control.limits.lcl = LNPL.mr.exp
                                                                       ,chart2.center.line = mean(mr.exp.low)
                                                                       ,chart2.control.limits.ucl = UNPL.mr.exp)


# Changing rules -----------------------------------------------
rules <- spc.rulesets.nelson.1984.test.1.2.3.4()

# Turn off the lower control limit rule
rules$outside.limits <- spc.controlviolation.nelson.1984.test1.outside.zone.a.upper

# If using the mean for the X chart, adjust the run rules
rules$runs       <- NULL
rules$runs.above <- spc.controlviolation.nelson.1984.test2.runs.above.create(point.count = 6)
rules$runs.below <- spc.controlviolation.nelson.1984.test2.runs.below.create(point.count = 13)


# Recreate Control Chart after rule adjustments ---------------------------
exp.low<-spc.chart.variables.individual.and.movingrange.generic.simple(individuals = RFP$Time
                                                                       ,chart1.control.limits.lcl = LNPL.exp.low
                                                                       ,chart1.center.line = mean(RFP$Time)
                                                                       ,chart1.control.limits.ucl = UNPL.exp.low
                                                                       ,chart1.main = "RFP Response Time"
                                                                       ,chart1.control.rules = rules
                                                                       ,chart2.control.limits.lcl = LNPL.mr.exp
                                                                       ,chart2.center.line = mean(mr.exp.low)
                                                                       ,chart2.control.limits.ucl = UNPL.mr.exp)






# Capability Assessment -------------------------------------
# Now we can evaluate capability
data<-RFP$Time


# Define function for natural tolerance -----------------------------------
# Get natural tolerance for Exponential Low Distribution for the individual values
nt.exp.low<-natural.tolerance.exp.low(x = RFP$Time,low = min(RFP$Time))

# Define inputs -----------------------------------------------------------
LSL       <- NA
Target    <- 36
USL       <- 48
l.out     <- pexp.low(q = LSL, low = min(data), mean = mean(data), lower.tail = T)
u.out     <- pexp.low(q = USL, low = min(data), mean = mean(data), lower.tail = F)
total.out <- l.out + u.out
median    <- median(data)
mean      <- mean(data)
nt_est    <- nt.exp.low$natural.tolerance
s         <- sd(data)
obs.above.spec <- sum(data > USL)
obs.below.spec <- sum(data < LSL)
totaln         <- length(data)


# Capability and Performance Indices --------------------------------------
cap.exp<-spc.capability.summary.ungrouped.nonnormal.simple.R(stat.lsl = LSL
                                                    ,stat.target = Target
                                                    ,stat.usl = USL
                                                    ,process.center.capability = median
                                                    ,process.center.performance = mean
                                                    ,process.variability = s^2
                                                    ,process.n.upper = obs.above.spec
                                                    ,process.n.lower = obs.below.spec
                                                    ,process.n       = totaln
                                                    ,natural.tolerance = nt_est
                                                    ,p.lower           = l.out
                                                    ,p.upper           = u.out)
ro(formattable(cap.exp),4)


# Cp Only ----------------------------------------------
cap.exp[1,1:4]

# Cpk Calculation ---------------------------------------------
# Calculate Cpk using est % OOS
# Determine % OOS using Exponential Low curve
(l.out     <- pexp.low(q = LSL, low = min(data), mean = mean, lower.tail = T))
(u.out     <- pexp.low(q = USL, low = min(data), mean = mean, lower.tail = F))

# Make a visualization
# Check to see if these calculations make sense
hist.grouped(RFP$Time
             ,xlim=c(min(RFP$Time)-1,max(RFP$Time))
             ,ylim=c(0,0.12)
             ,anchor.value = min(RFP$Time)
             ,stat.target = 36
             ,stat.usl = 48
             ,main = "RFP Response Time"
             ,freq=F)
hist.add.distribution.curve.exp.low(x = RFP$Time
                                    ,low = min(RFP$Time)
                                    ,lwd=2
                                    ,freq = F)

# Equivalent Cpk
(Zu<-qnorm(0.01066834, lower.tail=F))

(Cpk.upper<-Zu/3)

# Cpk Only ----------------------------------------------------------------
cap.exp[2,1:4]

# Cpm Only ----------------------------------------------------------------
cap.exp[3,1:4] 


# Capability Indices ------------------------------------------------------
cap.exp[c(1:3,10:12),1:4]

# Pp only -----------------------------------------------------------------
cap.exp[4,1:4]

# Ppk Only ----------------------------------------------------------------
cap.exp[5,1:4]

# Ppm only ----------------------------------------------------------------
cap.exp[6,1:4]

# Performance Indices -----------------------------------------------------
cap.exp[4:9,1:4]
```

# 4. Method 3: Distribution Fitting Framework (The Gamma Distribution Approach)

## 4.1 Case Study: Automotive MAP Sensor Alignment Problem

### 4.1.1 Process Parameters and Operational Context
In automotive electronics manufacturing, component placement precision is vital to ensure long-term reliability under severe environmental stress. This case study focuses on an automobile manufacturer that produces a Manifold Absolute Pressure (MAP) Sensor . The MAP sensor serves as a critical electronic link between the vehicle's Powertrain Control Module (PCM) and the internal combustion engine . 

Structurally, the sensor consists of a ceramic substrate populated with surface-mounted components . The physical placement of these components is highly sensitive; their spatial coordinates are tightly regulated and measured along the X, Y, and Z axes relative to an established datum reference point . To evaluate process behavior, an engineer collects Z-axis height deviation values across 50 consecutive production lots . The engineering tolerances for this process parameter are symmetric :
* **Bilateral Specifications:** $0.95 \pm 0.4$ 
* **Lower Specification Limit ($LSL$):** $0.95 - 0.4 = 0.55$ 
* **Upper Specification Limit ($USL$):** $0.95 + 0.4 = 1.35$ 
* **Nominal Target ($T$):** $0.95$ 

### 4.1.2 Diagnostics and Optimal Distribution Selection
When individual measurements fail standard normality screening, the data cannot be easily repaired using a simple power transformation. Instead, an explicit distribution fitting technique must be deployed . To determine the mathematically optimal probability model from an array of non-normal candidates, two primary evaluation criteria are applied :
1. **Akaike Information Criterion (AIC):** The candidate distribution yielding the lowest absolute AIC score is favored, balancing goodness-of-fit against model complexity .
2. **Tail Region Alignment:** The candidate distribution must exhibit a high-fidelity fit within the tail regions where out-of-specification risks are quantified .

Applying this distribution-fitting workflow to the MAP sensor dataset reveals that the **Gamma distribution** provides the most accurate mathematical fit . Before moving to capability modeling, the stability of the system is verified by building an individuals control chart. This chart uses control limits explicitly mapped to the fitted Gamma distribution for the individual values ($X$) and an exponential distribution framework for the moving range ($MR$) values, confirming the process is in a state of statistical control .

## 4.2 Non-Normal Parameter and Quantile Identification

### 4.2.1 Parameter Extraction via Goodness-of-Fit Testing
Unlike simpler distributions, the Gamma profile is governed by two unique parameters that dictate its shape and scaling :
* **Shape Parameter ($\alpha$)**
* **Rate Parameter ($\beta$)**

These parameters are extracted directly from the raw Z-axis dataset using maximum likelihood estimation (MLE) during the goodness-of-fit evaluation phase . Once $\alpha$ and $\beta$ are defined, the exact probability density curve of the physical process can be mapped out .

### 4.2.2 Quantile-Based Natural Tolerance ($NT$)
Because the Gamma curve is inherently asymmetric, the process spread cannot be evaluated using traditional standard deviations . Instead, the natural tolerance ($NT$) is calculated by isolating the exact interval that contains $99.73\%$ of the individual process output . 

This is achieved computationally by subtracting the $0.135\%$ lower quantile from the $99.865\%$ upper quantile using the inverse Gamma cumulative distribution function (`qgamma`) populated with the derived shape and rate parameters :

$$NT = qgamma(0.99865, \text{shape}, \text{rate}) - qgamma(0.00135, \text{shape}, \text{rate})$$

## 4.3 Mathematical Extraction of Fitted Capability Indices

### 4.3.1 Potential Capability ($C_p$)
The potential capability index ($C_p$) assesses the total capability of the process based strictly on its physical width relative to the engineering specifications, assuming perfect centering . It scales the total bilateral specification window against the quantile-derived Gamma natural tolerance ($NT$) :

$$
\begin{alignat*}{4}
&& C_p &= \frac{USL - LSL}{NT} && \text{Define potential non-normal capability} \\
&& &= \frac{1.35 - 0.55}{NT} && \text{Substitute explicit MAP sensor specification boundaries} \\
&& &= \frac{0.80}{NT} && \text{Simplify numerator parameter} \\
&& &\approx 0.1112 && \text{Derived value via Gamma distribution fitting} \\
\end{alignat*}
$$

An index of $0.1112$ indicates a severe lack of potential capability . The physical spread of the process is much larger than the total specification window allowed by the engineering design.

### 4.3.2 Equivalent Asymmetric $C_{pk}$ via Standard Normal Mapping
To evaluate directional risk under non-normal conditions, the expected non-conformance proportions in the lower and upper tails are computed by integrating the fitted Gamma cumulative distribution function (`pgamma`) across the raw boundaries :

$$p_{lower} = P(X < LSL) = pgamma(0.55, \text{shape}, \text{rate}, \text{lower.tail} = \text{TRUE}) $$
$$p_{upper} = P(X > USL) = pgamma(1.35, \text{shape}, \text{rate}, \text{lower.tail} = \text{FALSE}) $$

Evaluating these expressions reveals an extreme imbalance in the tail behavior : the upper out-of-specification proportion ($p_{upper}$) reaches approximately **$43\%$** . This massive upper-tail accumulation acts as the primary risk constraint . 

To translate this risk into an equivalent $C_{pk}$ value, the binding $43\%$ tail defect area is mapped into a standard normal $Z$-score using the inverse normal function (`qnorm`) and scaled against the standard 3-sigma normalization factor :

$$
\begin{alignat*}{4}
&& C_{pk} &= \frac{Z_{upper}}{3} && \text{Apply standard 3-sigma normalization denominator} \\
&& &= \frac{qnorm(1 - p_{upper})}{3} && \text{Substitute inverse standard Gaussian mapping} \\
&& &\approx 0.0550 && \text{Synthesized index value reflecting upper tail risk} \\
\end{alignat*}
$$

### 4.3.3 Target-Adjusted Taguchi Capability ($C_{pm}$) for Fitted Curves
The Taguchi index ($C_{pm}$) measures the system's ability to operate close to the nominal target ($T = 0.95$). When calculated across a fitted non-normal curve, the formula substitutes the process median ($\tilde{x}$) as the center point and uses a modified variance stand-in anchored directly to the Gamma-derived natural tolerance ($NT$) :

$$C_{pm} = \frac{USL - LSL}{6 \sqrt{\left(\frac{NT}{6}\right)^2 + (\tilde{x} - T)^2}}$$

For the MAP sensor process, executing this formula yields a value of **$0.1098$** . Because the index remains extremely low, the process suffers from both a broad distribution spread and structural misalignment relative to the target.

## 4.4 Empirical Process Performance Assessment ($P_p$, $P_{pk}$, $P_{pm}$)

### 4.4.1 Distribution-Agnostic Performance Assumptions
Process performance measures ($P_p$, $P_{pk}$, $P_{pm}$) assess historical compliance during the collection window rather than forecasting future output . If special causes induce instability over time, the underlying distribution can change dynamically . 

When calculating these performance metrics, the fitted Gamma distribution is set aside . Instead, the calculations default to traditional standard normal equations, utilizing the sample mean ($\mu$) and the overall sample standard deviation ($s$) computed across the ungrouped data pool :

* **Total Performance ($P_p$):** Evaluated using the standard sample standard deviation ($s$), where the historical natural tolerance spread is defined as $6s$ .
  $$P_p = \frac{USL - LSL}{6s} \approx 0.1055 $$
* **Asymmetric Performance ($P_{pk}$):** Reports the minimum performance value between the lower and upper specification boundaries .
  $$P_{pk} = \min\left(\frac{USL - \mu}{3s}, \frac{\mu - LSL}{3s}\right)$$
* **Taguchi Performance ($P_{pm}$):** Incorporates the historical mean-to-target penalty into the denominator :
  $$P_{pm} = \frac{USL - LSL}{6\sqrt{s^2 + (\mu - T)^2}} \approx 0.0979 $$

| Metric Category | Potential Capability (Parametric Fitted Gamma) | Process Performance (Empirical Standard Normal) |
| :--- | :--- | :--- |
| **Statistical Orientation** | Predictive capacity of an stable system . | Historical summary of overall data collection . |
| **Variance Basis** | Fitted Parameters ($\alpha_{\text{shape}}, \beta_{\text{rate}}$) . | Raw overall sample standard deviation ($s$) . |
| **Spread Determination** | Derived via `qgamma` integration . | Derived via classical $6s$ equation . |
| **Potential Index ($C_p$ / $P_p$)**| $0.1112$ | $0.1055$ |
| **Directional Index ($C_{pk}$ / $P_{pk}$)**| $0.0550$ | Evaluated via standard upper profile |
| **Taguchi Index ($C_{pm}$ / $P_{pm}$)**| $0.1098$ | $0.0979$ |


```mermaid
graph TD
    A[Raw Z-Axis Lots Deviation X] --> B[Execute Multi-Distribution Screening]
    B -->|Compare AIC & Tail Fits| C[Identify Gamma Distribution as Best Fit]
    C --> D[Verify Control State via Gamma-Bounded X/MR Limits]
    D --> E[Extract Parameters: Shape alpha & Rate beta via MLE]
    E --> F[Calculate Quantile-Based NT via qgamma]
    F --> G[Compute Potential Capability Cp = 0.1112]
    E --> H[Integrate Upper Tail Risk via pgamma]
    H --> I[Identify Binding Upper Defect Rate ~43%]
    I --> J[Map Risk via Standard qnorm Inverse Function]
    J --> K[Synthesize Equivalent Cpk = 0.055]
    F --> L[Apply Median-Centered Taguchi Formula]
    L --> M[Compute Fitted Cpm = 0.1098]
```


```R
# Startup Code
require(lolcat)
require(formattable)
require(fitdistrplus) # For distribution fitting
require(SuppDists) # For Johnson distribution
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# **** Distribution Fitting ****
mapsensor <- read.csv("G:/My Drive/Coursera/Course 2 - Methods for Quality Improvement - Stability and Capability/Module 3 - X and MR charts Non Normal/mapsensor.dat", sep="")
View(mapsensor)

# Descriptive Statistics and Histogram ------------------------------------
nqtr(summary.continuous(mapsensor$z_axis, stat.min=T),5)
hist.grouped(mapsensor$z_axis
             ,stat.lsl = 0.55
             ,stat.target = 0.95
             ,stat.usl = 1.35
             , freq=F)

# Capability Assessment -------------------------------------
# Now we can evaluate capability
data<-mapsensor$z_axis


# Define function for natural tolerance -----------------------------------
# Goodness of fit for the Gamma
(fit.g<-fitdist(data = mapsensor$z_axis, distr = "gamma"))
(shape<-fit.g$estimate[1])
(rate<-fit.g$estimate[2])

p<-.00135 
lower.tail<-FALSE 
f<-function(p,lower.tail) 
{qgamma(p, shape = shape, rate = rate, lower.tail = lower.tail)
} 
(nt.gamma<-natural.tolerance(f))


# Define inputs -----------------------------------------------------------
LSL       <- 0.55
Target    <- 0.95
USL       <- 1.35
l.out     <- pgamma(q = LSL, shape = shape, rate = rate, lower.tail = T)
u.out     <- pgamma(q = USL, shape = shape, rate = rate, lower.tail = F)
total.out <- l.out + u.out
median    <- median(data)
mean      <- mean(data)
nt_est    <- nt.gamma$natural.tolerance
s         <- sd(data)
obs.above.spec <- sum(data > USL)
obs.below.spec <- sum(data < LSL)
totaln         <- length(data)


# Capability and Performance Indices --------------------------------------
cap.gamma<-spc.capability.summary.ungrouped.nonnormal.simple.R(stat.lsl = LSL
                                                    ,stat.target = Target
                                                    ,stat.usl = USL
                                                    ,process.center.capability = median
                                                    ,process.center.performance = mean
                                                    ,process.variability = s^2
                                                    ,process.n.upper = obs.above.spec
                                                    ,process.n.lower = obs.below.spec
                                                    ,process.n       = totaln
                                                    ,natural.tolerance = nt_est
                                                    ,p.lower           = l.out
                                                    ,p.upper           = u.out)
ro(formattable(cap.gamma),4)


# Cp Only ----------------------------------------------
cap.gamma[1,1:4]

# Cpk Calculation ---------------------------------------------
# Calculate Cpk using est % OOS
# Determine % OOS using Gamma curve
l.out     <- pgamma(q = LSL, shape = shape, rate = rate, lower.tail = T)
u.out     <- pgamma(q = USL, shape = shape, rate = rate, lower.tail = F)

# Make a visualization
# Check to see if these calculations make sense
hist.grouped(mapsensor$z_axis
             ,stat.lsl = 0.55
             ,stat.target = 0.95
             ,stat.usl = 1.35
             ,main = "Map Sensor - Gamma Distribution"
             ,freq = F)
plot(function(x)dgamma(x = x, shape = shape, rate = rate),-0.5,8, add=TRUE)

# Equivalent Cpk
(Zu<-qnorm(0.4344965, lower.tail=F))

(Cpk.upper<-Zu/3)

# Cpk Only ----------------------------------------------------------------
cap.gamma[2,1:4]

# Cpm Only ----------------------------------------------------------------
cap.gamma[3,1:4] 


# Capability Indices ------------------------------------------------------
cap.gamma[c(1:3,10:12),1:4]

# Pp only -----------------------------------------------------------------
cap.gamma[4,1:4]

# Ppk Only ----------------------------------------------------------------
cap.gamma[5,1:4]

# Ppm only ----------------------------------------------------------------
cap.gamma[6,1:4]

# Performance Indices -----------------------------------------------------
cap.gamma[4:9,1:4]
```
