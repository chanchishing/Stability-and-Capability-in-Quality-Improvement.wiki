# 1. Foundations of Control Charts for Count Data

## 1.1 Statistical Distributions in Attribute Charts

### 1.1.1 Defective vs. Defect Tracking (Nonconforming Units vs. Nonconformities)
* In statistical process control, a clear mathematical and operational distinctiteon is made between monitoring nonconforming (defective) units and monitoring nonconformities (defects) per unit.
* **Nonconforming / Defective Units:** This framework evaluates items based on a binary classification where an entire unit is deemed either acceptable (conforming) or unacceptable (nonconforming). In this scenario, an analyst can explicitly count both the number of conforming units and the number of nonconforming units within a sample.
* **Nonconformities / Defects:** This framework shifts the focus from the unit itself to tracking individual occurrences of an adverse event within a strictly specified inspection unit. Under this approach, a single physical part or assembly unit can contain multiple distinct nonconformities. Consequently, the total number of recorded defects can mathematically exceed the total number of parts or units inspected.

### 1.1.2 Binomial Distribution vs. Poisson Distribution
* Control charts tracking proportions, percentages, or binary defective counts (such as p-charts and np-charts) rely strictly on the framework of the Binomial distribution.
* Conversely, control charts designed for discrete count data (specifically c-charts and u-charts) track the exact frequency of events per unit space and utilize exact control limits modeled via the Poisson distribution.

### 1.1.3 The Infinitesimal Property of Defect Counts
* A defining constraint of count-based quality data is the inherent asymmetry of the observation space: while an investigator can easily count the discrete number of defects or nonconformities that *did* occur per unit, it is physically impossible to count the number of nonconformities that *did not* occur.
* Because the theoretical opportunities for a defect to manifest across a physical medium are uncountably infinite, the number of non-occurrences is considered mathematically infinitesimal. This prevents the calculation of a traditional denominator for a binary success/failure ratio, mandating a rate-based Poisson framework rather than a trial-based Binomial framework.

> **Deep Dive: The Poisson Convergence (Law of Rare Events)**
> 
> The Poisson distribution functions as the limiting case of the Binomial distribution under the conditions that the number of opportunities (trials) approaches infinity ($n \to \infty$) and the probability of an individual occurrence approaches zero ($p \to 0$), while the expected value remains a stable constant rate parameter ($\lambda = np$). 
> 
> In physical manufacturing contexts—such as a continuous roll of insulated wire or a sheet of glass—the number of uncountably small physical locations ($n$) where a microscopic crack or air bubble could emerge is infinitely large, whereas the probability ($p$) of a defect manifesting at any single exact coordinate is near zero. Because $n$ and $p$ cannot be calculated independently, the underlying process parameters must be captured using the composite mean rate $\lambda$ (average occurrences per unit), formalizing why c and u charts rely on the Poisson distribution.

## 1.2 Determining the Inspection Unit

### 1.2.1 Defining the Physical and Operational Boundaries
* An inspection unit establishes the standardized continuous or discrete boundary utilized to monitor the frequency of occurrences for a designated quality characteristic.
* Depending on the material being analyzed, these boundaries are defined across multiple dimensions:
  * **Length:** Monitoring continuous items, such as the number of insulation breaks per 500 feet of wire coil, or scratches per plastic molding length.
  * **Area:** Assessing surface media, such as rips and rends per yard of cloth, air bubbles per sheet of glass, or surface nonconformities on a metal disk.
  * **Volume / Mass:** Tracking impurities or particulate distributions per fixed cubic measure or batch weight.
  * **Time / Quantity Intervals:** Assessing transactional or operational frequencies, such as customer complaints per month, safety accidents per worker hour, phone calls per hour, or assembly line stoppages per hour.

### 1.2.2 Impact of Constant vs. Variable Unit Sizes
* The explicit selection of the specific control chart type depends entirely on whether the physical size of the inspection unit remains uniform across sampling intervals:
  * **Constant Unit Size (c-Chart):** When the size, area, length, or time window of the inspection unit is held perfectly constant across all sampling periods, a **c-chart** must be selected.
  * **Variable Unit Size (u-Chart):** When the operational context prevents or discourages drawing samples of equal size from one interval to another (e.g., varying batch sizes, changing lot surface areas, or shifting time horizons), a **u-chart** must be deployed.
  * **Example Comparison:** Counting surface defects on a standardized metal disk of fixed dimensions dictates the use of a c-chart. However, if the manufacturing line introduces disks of different sizes representing varying surface areas within or across lots, a u-chart must be implemented to normalize the count data relative to the area inspected.

```mermaid
graph TD
    A[Attribute Data Control Charts] --> B(Defective Units Tracking)
    A --> C(Defect Counts Tracking)
    
    B --> B1[Binomial Distribution]
    B1 --> B2[p-Chart: Variable Sample Size]
    B1 --> B3[np-Chart: Constant Sample Size]
    
    C --> C1[Poisson Distribution]
    C1 --> C2{Inspection Unit Size}
    C2 -->|Strictly Constant| C3[c-Chart]
    C2 -->|Variable / Changing| C4[u-Chart]

    style C3 fill:#f9f,stroke:#333,stroke-width:2px
    style C4 fill:#ccf,stroke:#333,stroke-width:2px
```


# 2. The c-Chart: Constant Inspection Unit Size

## 2.1 Mathematical Formulation & Parameters

### 2.1.1 Centerline ($CL_c$) Derivation
* The centerline ($CL_c$) for a c-chart establishes the baseline expected value of the process, specifically tracking the average number of nonconformities or count events per constant inspection unit.
* It is mathematically computed as the total number of observed nonconformities divided by the total number of constant inspection units evaluated across the monitoring period.
* For a historical baseline dataset consisting of $k$ constant inspection units where $c_i$ represents the individual defect count observed in the $i$-th unit, the parameter is derived as:

$$
\begin{alignat*}{4}
&& CL_c &= \overline{c} && \\
&& &= \frac{\sum_{i=1}^{k} c_i}{k} && \text{Arithmetic mean of count data} \\
\end{alignat*}
$$

### 2.1.2 Normal Approximation Limits vs. The $\lambda \ge 9$ Rule
* Historically, when computational constraints prevented direct distribution calculations, control limits were generated using a symmetric normal distribution approximation centered on the process mean $\overline{c}$.
* Under this standard three-sigma normal approximation framework, the upper and lower boundaries are structured as follows:

$$
\begin{alignat*}{4}
&& UCL_{approx} &= \overline{c} + 3\sqrt{\overline{c}} && \text{Three-sigma distance above the mean} \\
&& LCL_{approx} &= \overline{c} - 3\sqrt{\overline{c}} && \text{Three-sigma distance below the mean} \\
\end{alignat*}
$$

* The operational validity of this approximation depends entirely on the $\lambda \ge 9$ threshold rule. When the true underlying process mean rate parameter ($\lambda$, estimated via $\overline{c}$) is equal to or greater than 9, the lower control limit yields a valid positive real number, and the Poisson distribution expands sufficiently to be approximated by a symmetric normal curve.

### 2.1.3 Asymmetry and Positive Skewness in Low-Yield Processes ($\lambda < 9$)
* In modern high-precision or low-yield manufacturing environments, the baseline occurrence rate of defects is intentionally suppressed, often resulting in an average count parameter where $\overline{c} < 9$.
* When the process mean drops below 9 ($\lambda < 9$), a bar plot of the exact Poisson probability mass function demonstrates heavy positive (right-tailed) skewness.
* As the parameter value falls even lower (e.g., $\lambda = 2$), the distribution becomes severely skewed and compressed against the structural physical boundary of zero defects. Under these conditions, the symmetric normal approximation breaks down entirely, frequently calculating a negative lower control limit that is physically impossible for count-based data and misrepresenting the true risk of type I errors.

> **Tutor Insight: The Death of the Normal Approximation**
> 
> Students often wonder why industry legacy manuals still print the $3\sqrt{\overline{c}}$ formula if it fails for clean, low-defect processes ($\overline{c} < 9$). The normal approximation was a manual compromise designed for 20th-century factory floors where workers calculated limits by hand using paper logs. In modern automated data pipelines, using the symmetric normal approximation for asymmetric Poisson count data is considered an obsolete engineering practice. You must always compute exact Poisson boundaries when evaluating low-yield industrial lines to prevent false-alarm out-of-control signals.

## 2.2 Exact Poisson Control Limits

### 2.2.1 Probability Tail Calculations ($\alpha = 0.00135$ per tail)
* To achieve rigorous statistical error control, modern platforms evaluate the exact discrete Poisson distribution to identify critical boundary values.
* The cumulative alpha risk ($\alpha$) is targeted at a total of 0.0027 to perfectly mirror the classical normal three-sigma tail areas, allocating exactly $\alpha/2 = 0.00135$ probability to each independent tail.
* For the upper boundary, the system identifies the exact critical discrete count variable $X_{UCL}$ where the cumulative upper tail probability of obtaining that count or higher is less than or equal to the target threshold:

$$
\begin{alignat*}{4}
&& P(X \ge X_{UCL} \mid \lambda = \overline{c}) &\le 0.00135 && \text{Isolate upper tail critical integer count} \\
\end{alignat*}
$$

* For the lower boundary, the system identifies the exact critical discrete count variable $X_{LCL}$ where the cumulative lower tail probability of obtaining that count or lower is less than or equal to the target threshold:

$$
\begin{alignat*}{4}
&& P(X \le X_{LCL} \mid \lambda = \overline{c}) &\le 0.00135 && \text{Isolate lower tail critical integer count} \\
\end{alignat*}
$$

### 2.2.2 The 0.5 Continuity Adjustment Rule for Exact c-Chart Limits
* Because the underlying Poisson distribution operates strictly on discrete integer step changes, plotting integer limits directly onto a continuous control chart space creates operational ambiguity. A continuity correction factor of $\pm 0.5$ is introduced to form the continuous control limits.
* For the exact Upper Control Limit ($UCL_{exact}$), the continuity correction factor is subtracted from the isolated upper integer critical count to set the continuous decision threshold:

$$
\begin{alignat*}{4}
&& UCL_{exact} &= X_{UCL} - 0.5 && \text{Subtract adjustment to smooth continuous limit line} \\
\end{alignat*}
$$

* For the exact Lower Control Limit ($LCL_{exact}$), the continuity correction factor is added to the isolated lower integer critical count to set the continuous decision threshold:

$$
\begin{alignat*}{4}
&& LCL_{exact} &= X_{LCL} + 0.5 && \text{Add adjustment to smooth continuous limit line} \\
\end{alignat*}
$$

## 2.3 Case Study: Insulated Wire Quality Assessment

### 2.3.1 Step-by-Step Data Implementation in R (`LOLcat`)
* An industrial procurement evaluation is executed on a candidate supplier providing Number 12 insulated wire. The standard industry benchmark for acceptable quality specifies a baseline average of 27.5 insulation defects per 200 linear yards.
* The sampling plan draws a 200 linear yard section from 25 separate production coils, making the inspection unit size perfectly constant ($n = 200$ yards) across all evaluation points. This uniform inspection metric mandates the application of a c-chart.
* Upon analyzing the 25 sample points, the composite baseline process centerline is calculated as $\overline{c} = 21.36$ nonconformities per unit.
* If an analyst erroneously applied the legacy normal approximation equations, the parameters would calculate out symmetrically to:

$$
\begin{alignat*}{4}
&& UCL_{approx} &= 21.36 + 3\sqrt{21.36} \approx 35.23 && \\
&& LCL_{approx} &= 21.36 - 3\sqrt{21.36} \approx 7.49 && \\
\end{alignat*}
$$

* Utilizing the exact Poisson probability criteria within `LOLcat` via `spc.chart.attributes.counts.c.poissondistribution.simple`, the exact parameters diverge significantly:
  * **Upper Limit Isolation:** Scanning the discrete Poisson cumulative distribution table at $\lambda = 21.36$ shows that at an integer count of 37, the cumulative upper tail probability ($P(X \ge 37) $) drops below the alpha threshold of 0.00135. Applying the continuity adjustment yields:

$$
\begin{alignat*}{4}
&& UCL_{exact} &= 37 - 0.5 = 36.5 && \\
\end{alignat*}
$$

  * **Lower Limit Isolation:** Scanning the cumulative lower tail column shows that at an integer count of 8, the cumulative lower tail probability ($P(X \le 8)$) falls below the 0.00135 alpha threshold. Applying the continuity adjustment yields:

$$
\begin{alignat*}{4}
&& LCL_{exact} &= 8 + 0.5 = 8.5 && \\
\end{alignat*}
$$

### 2.3.2 Process Instability Analysis (Identifying Shifts, Trends, and Runs)
* Evaluation of the plotted exact c-chart exhibits severe, undeniable indicators of process instability and special-cause variation:
  * **Boundary Breaches:** Two data points escape completely above the exact upper control limit ($UCL = 36.5$), and one data point breaches below the exact lower control limit ($LCL = 8.5$).
  * **Run Violations:** A prolonged, non-random run of consecutive data points sits entirely locked above the global centerline mean.
  * **Trend Violations:** A persistent downward trend consisting of six sequentially dropping points manifests within the timeline.
* The simultaneous presence of these violations formally confirms that the underlying process is fundamentally unstable and lacks statistical control.

### 2.3.3 Data Subsetting Strategies for Multi-State Processes
* To isolate the root causes of the severe special-cause variation, the master sequence is partitioned into separate operational subsets based on production chronology.
* The data architecture reveals the process was shifting back and forth between two entirely separate performance states across the 25 sample intervals:
  * **Operational Set 1:** Comprises initial points 1 through 8, and returns for points 19 through 25.
  * **Operational Set 2:** Comprises the middle production block from points 9 through 18.
* Plotting these states side-by-side using common, standardized control limits reveals that while Set 1 and Set 2 are internally stable on their own, a massive step change occurs between them : Set 1 exhibits a stable baseline mean of $\overline{c}_1 = 14.73$, whereas Set 2 shifts upward by more than double to a mean of $\overline{c}_2 = 31.3$. This confirms a profound structural shift in the supplier's process during that middle production window.

## 2.4 Process Capability ($C_{pk}$ Equivalent) for Count Data

### 2.4.1 Prerequisites for Capability Assessments
* It is a strict prerequisite of statistical quality control that process capability indices cannot be formally calculated or verified unless the process is first proven to be in a state of statistical control.
* Because the candidate wire supplier's process exhibits massive, multi-state run and boundary violations, calculating a final process capability score for standard production qualification is invalid.

### 2.4.2 Computing Z-scores via Poisson Tail Probabilities against Industry Standards
* For exploratory or baselining purposes, an equivalent capability index ($C_{pk\text{ equivalent}}$) can be modeled by analyzing the exact Poisson tail risk against the formal engineering upper specification limit ($USL$).
* Given the industry standard benchmark of an average of 27.5 defects per unit, any inspection unit exhibiting a discrete count of 28 or more defects constitutes a non-compliant event exceeding standard expectations.
* Utilizing the total process baseline mean ($\lambda = \overline{c} = 21.36$), the exact probability ($p$) of producing a unit that hits or breaches this non-compliant threshold ($X \ge 28$) is derived via the upper tail cumulative Poisson function:

$$
\begin{alignat*}{4}
&& p &= P(X \ge 28 \mid \lambda = 21.36) && \\
&& &= 0.0958 && \text{Exact Poisson cumulative upper tail area} \\
\end{alignat*}
$$

* This derived non-compliance probability ($p = 0.0958$) is mapped back into the standard normal inverse cumulative distribution function ($\Phi^{-1}$) to isolate an equivalent Z-score, tracking the number of standard deviations separating the process mean from the specification threshold:

$$
\begin{alignat*}{4}
&& Z_{equivalent} &= \Phi^{-1}(1 - p) && \text{Inverse normal transformation of survival probability} \\
&& &= \Phi^{-1}(1 - 0.0958) && \\
&& &\approx 1.306 && \text{Distance in standard normal coordinate space} \\
\end{alignat*}
$$

* The final step scales this equivalent Z-score into a standard three-sigma capability metric ($C_{pk\text{ equivalent}}$) via division:

$$
\begin{alignat*}{4}
&& C_{pk\text{ equivalent}} &= \frac{Z_{equivalent}}{3} && \text{Scale Z-score to three-sigma capability metric} \\
&& &= \frac{1.306}{3} && \\
&& &\approx 0.435 && \text{Process capability equivalent index} \\
\end{alignat*}
$$

* Because an acceptable industrial production capability threshold requires a $C_{pk} \ge 1.33$, this equivalent score ($\approx 0.435$) proves mathematically that the supplier lacks potential capability and cannot meet quality guarantees until special causes are identified and removed.

```mermaid
graph TD
    A[Start: Input Count Data c_i] --> B[Calculate Process Centerline: c_bar = 21.36]
    B --> C{Evaluate Lambda Rule: Is c_bar >= 9?}
    
    C -->|No: c_bar < 9| D[Normal Approximation Invalid due to Positive Skewness]
    C -->|Yes: c_bar >= 9| E[Normal Approximation Permissible but Sub-optimal]
    
    D --> F[Initiate Exact Poisson Protocol]
    E --> F
    
    F --> G[Find Integer X_UCL where P X >= X_UCL <= 0.00135]
    F --> H[Find Integer X_LCL where P X <= X_LCL <= 0.00135]
    
    G --> I[Apply Upper Correction: UCL = X_UCL - 0.5]
    H --> J[Apply Lower Correction: LCL = X_LCL + 0.5]
    
    I --> K[Final Plotted Limits: UCL = 36.5, LCL = 8.5]
    J --> K
    
    K --> L[Run Process Instability Analysis]
    L --> M{Are Rules Violated: Breaks, Runs, Trends?}
    
    M -->|Yes| N[Process Unstable: Halt Capability Assessment]
    M -->|No| O[Process Stable: Proceed with Standard Capability Calculation]
    
    N --> P[Exploratory Analysis: Calculate Z-Score Equivalent via Poisson Tail Area]
    P --> Q[Scale to C_pk Equivalent = Z_equivalent / 3]

    style N fill:#ffcccc,stroke:#333,stroke-width:2px
    style K fill:#ccffcc,stroke:#333,stroke-width:2px
```

```R
# Startup Code
require(lolcat)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# C Chart -----------------------------------------------------------------
c.Chart <- read.delim("G:/My Drive/Coursera/Course 2 - Methods for Quality Improvement - Stability and Capability/Module 5 - Control Charts for Discrete Data/c Chart.dat")
View(c.Chart)

# Barplot of Poisson Probability Distribution -----------------------------
lambda<-9
x<-0

data<-dpois(x = 1:18, lambda = lambda)
names(data)<-1:18
barplot(data, xlab = "Units Per Interval", ylab = "P(X)", ylim = c(0, 1.2 * max(data)))


spc.c.chart<-spc.chart.attributes.counts.c.poissondistribution.simple(counts = c.Chart$count
                                                                      ,chart1.point.cex = 1.3
                                                                      ,chart1.line.lwd=2
                                                                      ,chart1.main = "c chart - # Breaks per 200 Linear Yard")
# Control Limits and Centerline
unique(spc.c.chart$chart1.center.line)


# Poisson Table -----------------------------------------------------------
ro(table.dist.poisson(lambda = 21.36)[1:43,],4)


# Control Limits and Centerline -------------------------------------------
(c.UCL<-unique(spc.c.chart$chart1.control.limits.ucl))
(c.center<-unique(spc.c.chart$chart1.center.line))
(c.LCL<-unique(spc.c.chart$chart1.control.limits.lcl))


# Evaluate Chart for Control ----------------------------------------------
any(spc.c.chart$chart1.is.control.violation$overall.results)



# Determine which rules were violated -------------------------------------
lapply(spc.c.chart$chart1.is.control.violation$rule.results
       ,FUN = function(v) { any(v) } )



# Determine which points  -------------------------------------------------
lapply(spc.c.chart$chart1.is.control.violation$rule.results
       ,FUN = function(v) { which(v) } )



# Control Charts by Set ---------------------------------------------------
# Split data by Set
c.set1<-subset(x = c.Chart, subset = c.Chart$set==1)
c.set2<-subset(x = c.Chart, subset = c.Chart$set==2)

# Chart both side by side
par(mfrow=c(1,2))
spc.c.set1<-spc.chart.attributes.counts.c.poissondistribution.simple(counts = c.set1$count, combine.charts="leave.par.alone", chart1.ylim=c(0,50), chart1.main = "C Chart - Set 1")
spc.c.set2<-spc.chart.attributes.counts.c.poissondistribution.simple(counts = c.set2$count, combine.charts="leave.par.alone", chart1.ylim=c(0,50), chart1.main = "C Chart - Set 2")
par(mfrow=c(1,1))


# Pull out information
(set1.c.ucl<-unique(spc.c.set1$chart1.control.limits.ucl))
(set1.c.center<-unique(spc.c.set1$chart1.center.line))
(set1.c.lcl<-unique(spc.c.set1$chart1.control.limits.lcl))

(set2.c.ucl<-unique(spc.c.set2$chart1.control.limits.ucl))
(set2.c.center<-unique(spc.c.set2$chart1.center.line))
(set2.c.lcl<-unique(spc.c.set2$chart1.control.limits.lcl))



# Capability (if the process was in control) ------------------------------
# Use the centerline as the estimate for lambda
unique(spc.c.chart$chart1.center.line)

# Calculate the proportion above the industry standard
ro(table.dist.poisson(lambda = 21.36)[7:43,],4)

# Probability of getting 28 or more
0.0958

ppois(q = 27.5, lambda = 21.36, lower.tail = F)

# Convert to Z Score
(Z<-qnorm(p = 0.09575363, lower.tail = F))

# Convert Z to Cpk_eq
(Cpk.eq<-Z/3)
```

# 3. The u-Chart: Varying Inspection Unit Sizes

## 3.1 Foundations of the u-Chart

### 3.1.1 Normalizing Counts per Unit Size ($u = c / n$)
* The u-chart is an attribute control chart deployed to monitor a process for the number of occurrences or nonconformities per inspection unit.
* Unlike the c-chart, which strictly requires uniform sample dimensions , the u-chart is mathematically designed for environments where it is impossible or operationally undesirable to maintain a constant inspection unit size from one sampling interval to another.
* To achieve a standardized metric across varying sample sizes, the raw discrete defect count ($c$) obtained during a given period must be normalized by dividing it by the exact physical size or quantity of the inspection units ($n$) evaluated during that specific interval:
$$u = \frac{c}{n}$$
* The calculated statistic $u$ represents the exact average rate of occurrences per unit space or interval, enabling a statistically valid direct comparison between intervals with different exposure metrics. Like the c-chart, the underlying probability distribution for these normalized rates remains anchored to the Poisson distribution.

### 3.1.2 Centerline ($CL_u$) Derivation across Varying Sample Sizes
* Because the sample size fluctuates across intervals, a simple arithmetic average of individual $u$ values would induce mathematical bias by over-weighting smaller samples and under-weighting larger ones.
* To establish an unbiased process baseline, the global centerline ($CL_u$) must be derived as a weighted average ($\overline{u}$), calculated as the total sum of all nonconformities observed across all historical intervals divided by the cumulative sum of all inspection unit sizes examined:

$$
\begin{alignat*}{4}
&& CL_u &= \overline{u} && \\
&& &= \frac{\sum_{i=1}^{k} c_i}{\sum_{i=1}^{k} n_i} && \text{Total observed counts divided by total units inspected} \\
\end{alignat*}
$$

## 3.2 Control Limit Framework for u-Charts

### 3.2.1 Normal Approximation for u-Charts
* Historically, the three-sigma control limits for a u-chart under the normal approximation framework were modeled symmetrically around the process mean $\overline{u}$.
* Because the sample size $n_i$ varies dynamically for each unique interval , the standard error of the estimate ($SE = \sqrt{\overline{u}/n_i}$) changes proportionally, resulting in distinct, step-varying control limits tailored to each individual data point:

$$
\begin{alignat*}{4}
&& UCL_{\text{approx}, i} &= \overline{u} + 3\sqrt{\frac{\overline{u}}{n_i}} && \text{Three-sigma upper boundary for interval } i \\
&& LCL_{\text{approx}, i} &= \overline{u} - 3\sqrt{\frac{\overline{u}}{n_i}} && \text{Three-sigma lower boundary for interval } i \\
\end{alignat*}
$$

* Larger individual sample sizes ($n_i$) compress the standard error, leading to narrower control limits, while smaller sample sizes widen the boundaries. If an individual calculation yields an $LCL \le 0$, the lower control limit is operationally defined as non-existent or "none".

### 3.2.2 Exact Poisson Variable Control Limits per Data Point
* Modern precision quality engineering platforms circumvent normal approximation errors by calculating exact variable control limits using the discrete Poisson distribution for each unique point.
* For each specific interval $t$, a dynamic expected mean parameter ($\lambda_t$) is calculated by multiplying the global process mean rate ($\overline{u}$) by the exact sample size ($n_t$) active during that precise window:
$$\lambda_t = \overline{u} \times n_t$$
* The system evaluates this exact $\lambda_t$ to locate the discrete upper and lower critical integer boundaries ($X_{UCL, t}$ and $X_{LCL, t}$) where the cumulative tail area risk is bounded by $\alpha/2 = 0.00135$.
* To translate these discrete integer counts back into continuous rate limits on the u-chart, the system applies the $\pm 0.5$ continuity correction factor and scales the values by the interval sample size ($n_t$):

$$
\begin{alignat*}{4}
&& UCL_{\text{exact}, t} &= \frac{X_{UCL, t} - 0.5}{n_t} && \text{Apply continuity correction and normalize to rate} \\
&& LCL_{\text{exact}, t} &= \frac{X_{LCL, t} + 0.5}{n_t} && \text{Apply continuity correction and normalize to rate} \\
\end{alignat*}
$$

## 3.3 Case Study: Incoming Ceramic Substrates

### 3.3.1 Step-by-Step R Analysis
* **Context:** An automotive electronics division investigates an increase in engine control module malfunctions. A Failure Mode and Effects Analysis (FMEA) identifies potential quality degradation in incoming ceramic substrates, which form the base for integrated electronic circuits. Historical data from 25 separate incoming lots are analyzed, where each sample consists of a varying batch size ranging from 5 to 9 boxes. Because the lot sizes and corresponding numbers of substrates fluctuate across sampling periods, a **u-chart** is selected.
* **Data Summary:** The historical audit covers a total of 25 intervals, yielding an aggregate count of 237 nonconformities distributed across a cumulative sample size of 169 boxes.
* **Centerline Computation:**

$$
\begin{alignat*}{4}
&& CL_u &= \overline{u} = \frac{237}{169} \approx 1.40 && \text{Global process mean rate per box} \\
\end{alignat*}
$$

* **Exact Point 1 Limit Isolation:**
  * For the first production point, the sample size is exactly $n_1 = 6$ boxes, and the recorded defect rate is $u_1 = 0.5$.
  * The local Poisson mean parameter is derived as:
  $$\lambda_1 = \overline{u} \times n_1 = 1.4 \times 6 = 8.4$$
  * **Upper Limit Isolation:** Scanning the discrete Poisson cumulative distribution table for $\lambda = 8.4$ shows that at an integer count of 19, the cumulative upper tail probability ($P(X \ge 19)$) falls below the alpha threshold of 0.00135. Applying the continuity correction and normalizing yields:

  $$UCL_{\text{exact}, 1} = \frac{19 - 0.5}{6} = \frac{18.5}{6} \approx 3.083$$

  * **Lower Limit Isolation:** Scanning the cumulative lower tail column for $\lambda = 8.4$ shows that at an integer count of 0, the cumulative lower tail probability ($P(X \le 0)$) drops below the 0.00135 threshold. Applying the continuity correction and normalizing yields:

  $$LCL_{\text{exact}, 1} = \frac{0 + 0.5}{6} = \frac{0.5}{6} \approx 0.083$$

### 3.3.2 Evaluating Variable Control Limit Charts Visually
* Unlike c-charts, which present flat, uniform control limit boundaries , the exact u-chart features a stepped vector of limits that dynamically expand and contract at each data point in response to variations in the sample size $n_t$.
* While the interpretation rules for out-of-control conditions remain identical to standard charts, identifying visual breaches requires careful evaluation since the threshold line itself shifts from point to point.

### 3.3.3 Automated Out-of-Control Diagnostic Commands in R
* To ensure robust quality auditing, the `LOLcat` package provides automated diagnostic routines to evaluate process stability:
  * `any(spc.chart.attributes.counts.u.poissondistribution.simple(...))` returns a logical scalar (`TRUE` or `FALSE`) indicating whether *any* out-of-control rules have been violated. For this dataset, the function returns `TRUE`.
  * An `lapply` diagnostic wrapper is executed to pinpoint the exact rules and points responsible for the process instability.
* **Diagnostic Results:**
  * **Boundary Violations:** Multiple individual points escape the control limits, specifically highlighting points 3, 22, 23, and 25 as out of control.
  * **Non-Random Runs:** Two distinct long-run violations are detected. The first run manifests below the mean between points 1 and 12. The second run shifts heavily above the mean between points 17 and 25.
* **Root Cause & Action Items:** The statistical diagnostic confirms severe process instability, proving the rate of substrate nonconformities increased dramatically over the latter months. Because the process is fundamentally unstable, computing a valid process capability index is mathematically impossible.
* An operational audit reveals the supplier's contract was set to expire, and five months prior, the supplier learned it would not be renewed. Consequently, they lost operational incentive to maintain strict quality standards. The definitive technical recommendation is to halt automated assembly line integration and execute a mandatory 100% sorting inspection on the latest delivery to protect the assembly process from downstream module failures.

> **Tutor Insight: Variable Limits and the FMEA Feedback Loop**
> 
> On graduate-level examinations, a favorite practical question revolves around interpreting "step-like" control limits on a u-chart. Remember: a widening of the limits does *not* mean the process became more volatile; it simply indicates that the sample size for that specific lot was smaller ($n_i \downarrow$), which increases the sampling error variance. 
> 
> From an industrial operations perspective, notice how the data from the dock audits served as an unutilized goldmine until the failure in the engine control modules triggered an FMEA review. When a supplier checks out due to a non-renewed contract, the control chart acts as an early-warning system. Identifying these runs and shifts allows the quality engineer to enforce immediate 100% containment inspections, saving the factory floor from producing catastrophic levels of scraping assemblies.

```mermaid
graph TD
    A[Start: Input Lot Data with Varying Boxes n_t] --> B[Sum Counts: 237 / Sum Boxes: 169]
    B --> C[Establish Global Centerline CL_u = 1.40]
    
    C --> D[Identify Point Specific Parameter: Example Point 1 where n_1 = 6]
    D --> E[Compute Local Lambda: lambda_1 = 1.40 * 6 = 8.4]
    
    E --> F[Isolate Discrete Poisson Critical Integers for lambda = 8.4]
    F --> G[Upper Tail: Find X_UCL = 19 where P X >= 19 <= 0.00135]
    F --> H[Lower Tail: Find X_LCL = 0 where P X <= 0 <= 0.00135]
    
    G --> I[Apply Continuity Adjustment and Normalize: UCL_1 = 19 - 0.5 / 6 = 3.083]
    H --> J[Apply Continuity Adjustment and Normalize: LCL_1 = 0 + 0.5 / 6 = 0.083]
    
    I --> K[Construct Vector of Stepped Control Limits across All 25 Points]
    J --> K
    
    K --> L[Execute LOLcat Automated Diagnostics: any and lapply]
    L --> M{Are Stability Criteria Met?}
    
    M -->|No: Points 3, 22, 23, 25 Breach Limits & Two Long Runs Present| N[Process Declared Unstable]
    M -->|Yes| O[Process Stable: Proceed to Capability Comparison]
    
    N --> P[Block Capability Assessment: C_pk Computation Blocked by Instability]
    P --> Q[Perform Root Cause Analysis: Discover Expired Supplier Contract Motivation Drop]
    Q --> R[Enforce Operational Containment: Deploy 100% Inspection on Latest Shipments]

    style N fill:#ffcccc,stroke:#333,stroke-width:2px
    style R fill:#ffb3b3,stroke:#333,stroke-width:2px
    style K fill:#ccffcc,stroke:#333,stroke-width:2px
```

```R
# Startup Code
require(lolcat)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# u Chart -----------------------------------------------------------------
u.Chart <- read.delim("G:/My Drive/Coursera/Course 2 - Methods for Quality Improvement - Stability and Capability/Module 5 - Control Charts for Discrete Data/u Chart.dat")
View(u.Chart)


# Centerline Calculation ------------------------------------------------
sum(u.Chart$Count)/sum(u.Chart$Boxes)



# Create Control Chart ----------------------------------------------------
spc.u.chart<-spc.chart.attributes.counts.u.poissondistribution.simple(rates = u.Chart$Count/u.Chart$Boxes
                                                                      ,sample.size = u.Chart$Boxes
                                                                      ,chart1.point.cex = 1.3
                                                                      ,chart1.line.lwd=2
                                                                      ,chart1.main = "u chart - # Defects per Box")

# Centerline
(u.center<-unique(spc.u.chart$chart1.center.line))


# Control Limits ----------------------------------------------------------
# Control limits for point 1 - Example
ro(table.dist.poisson(lambda = u.center * 6)[1:24,],4)

# Control Limits for Chart
(ucl.u<-spc.u.chart$chart1.control.limits.ucl)
(lcl.u<-spc.u.chart$chart1.control.limits.lcl)



# Evaluate Chart for Control ----------------------------------------------
any(spc.u.chart$chart1.is.control.violation$overall.results)



# Determine which rules were violated -------------------------------------
lapply(spc.u.chart$chart1.is.control.violation$rule.results
       ,FUN = function(v) { any(v) } )



# Determine which points --------------------------------------------------
lapply(spc.u.chart$chart1.is.control.violation$rule.results
       ,FUN = function(v) { which(v) } )

```

# 4. The p-Chart: Control Charts for Proportions and Percentages

## 4.1 Foundations of Proportion-Based Attribute Charts

### 4.1.1 Binary Classification vs. Count Rates
* In statistical process control, p-charts are specifically engineered to track proportions or percentages of quality events.
* This framework diverges from count-based charts (such as c and u charts) by focusing exclusively on nonconforming or defective units rather than tracking individual nonconformities per unit.
* Under a defective units tracking system, multiple items are monitored within a sample, allowing an analyst to explicitly count both the number of units that are nonconforming and those that are conforming.
* Because this process maps entire units into a simple binary classification (conforming versus nonconforming), the total number of nonconforming items cannot mathematically exceed the total sample size, necessitating a probability framework governed by the Binomial distribution rather than the Poisson distribution.

### 4.1.2 Dynamic Sampling and Standard Errors
* The p-chart evaluates the proportion of defective items across sampling intervals, where the control limits can be calculated for equal sample sizes or dynamically generated as individual point limits.
* If the sample size changes from one period to another, the control limits fluctuate accordingly because the magnitude of the underlying sampling error shifts in inverse proportion to the sample size.
* For legacy manual applications or calculations performed by hand, practitioners frequently utilize the average sample size ($\overline{n}$) to compute a single set of average control limits across the process timeline.

## 4.2 Control Limit Formulations for p-Charts

### 4.2.1 The Legacy Normal Approximation Framework
* Historically, quality control software and manual procedures utilized a symmetric normal approximation curve to establish the upper and lower control boundaries for proportion data.
* Under an exemplary baseline analysis with a sample size ($n$) of 200 and a designated historical average proportion defective, the standard normal approximation yields a fixed upper control limit of 0.0678.
* When calculating the lower control boundary under this approximation, if the computed coordinate drops below zero, the lower control limit is structurally defined as non-existent or "none".
* In modern quality engineering, the normal approximation is no longer considered highly useful because contemporary computing power allows for seamless direct distribution calculations.
* Although it remains the default and sometimes the exclusive choice in legacy software packages, modern professional practice dictates a strict operational rule: never use an approximation when an exact calculation is available.

### 4.2.2 The $n\overline{p} < 5$ Threshold Rule
* The mathematical validity of the normal approximation breaks down entirely under low-exposure or high-precision conditions.
* Specifically, when the product of the sample size ($n$) and the average proportion defective ($\overline{p}$) is less than five ($n\overline{p} < 5$), an analyst is required to deploy exact control limits based strictly on the Binomial distribution.
* Within robust modern statistical environments like `LOLcat`, the system restricts calculations to these exact binomial protocols to eliminate approximation errors.

### 4.2.3 Exact Binomial Control Limits & Continuity Correction
* Generating exact binomial control limits requires evaluating cumulative probability tails to find precise discrete boundaries.
* The upper control limit is isolated by identifying the critical number of defective items ($r$) where the cumulative upper tail probability—representing the probability of obtaining $r$ successes or above ($P(X \ge r)$)—is less than or equal to the standard three-sigma target threshold of 0.00135.
* Conversely, the lower control limit is isolated by identifying the critical number of defective items ($r$) where the cumulative lower tail probability—representing the probability of obtaining $r$ successes or below ($P(X \le r)$)—is less than or equal to 0.00135.
* Because the Binomial distribution is discrete and the chart monitors continuous proportions, a continuity correction factor of $\pm 0.5$ must be integrated when using a continuous function framework to map these integer thresholds.
* The mathematical formulas for the exact continuous upper and lower boundaries are structured by adjusting the isolated integer counts ($r$) and normalizing by the sample size ($n$):
  * **Exact Upper Control Limit ($UCL_{\text{exact}}$):** Constructed by subtracting the correction factor from the upper tail critical integer success count:
    $$UCL_{\text{exact}} = \frac{r_{\text{UCL}} - 0.5}{n}$$
  * **Exact Lower Control Limit ($LCL_{\text{exact}}$):** Constructed by adding the correction factor to the lower tail critical integer success count:
    $$LCL_{\text{exact}} = \frac{r_{\text{LCL}} + 0.5}{n}$$

## 4.3 Case Study and Computational R Implementation

### 4.3.1 Binomial Probability Table Generation
* To demonstrate the exact calculation, a binomial probability matrix is generated in R using the command `table.dist.binomial`.
* The evaluation model configures a constant sample size of $n = 200$ and inputs a process baseline average proportion defective of 0.31 (noting a decimal transcript variant).
* The analyst requests the first 20 rows of the resulting distribution array to inspect the precise cumulative probability columns.

### 4.3.2 Step-by-Step Boundary Extraction
* **Upper Control Limit Extraction:**
  * The analyst inspects the "equal to and above" cumulative probability column to locate the first row where the probability drops below the critical $\alpha = 0.00135$ threshold.
  * Scanning down the table reveals a probability value of 0.0016, and moving to the next row satisfies the condition, isolating the exact critical integer count at $r = 16$.
  * Applying the exact upper control limit formula, the continuity correction factor of 0.5 is subtracted from 16 to yield an adjusted value of 15.5.
  * This adjusted term is divided by the sample size ($n = 200$), which calculates to an exact upper control limit of 0.0775.
  * Comparing the two methods highlights a substantial mathematical divergence: the legacy normal approximation underestimates the boundary at 0.0678, whereas the exact binomial calculation establishes the statistically rigorous limit at 0.0775.
* **Lower Control Limit Extraction:**
  * To determine the lower boundary, the analyst switches to the "equal and below" cumulative probability column.
  * The search seeks a row where the cumulative lower tail probability is less than or equal to 0.00135.
  * Because the table does not contain any valid discrete probability value below the initial baseline row entry (noted at 0.018), the mathematical criteria cannot be satisfied.
  * Consequently, the lower control limit is formally declared as non-existent or "none".


```mermaid
graph TD
    A[Start: Proportional Attribute Data] --> B{Check Distribution Type}
    B -->|Defects per Unit Space| C[Poisson Distribution: c or u Chart]
    B -->|Defective Units / Binary| D[Binomial Distribution: p Chart]
    
    D --> E{Evaluate Sample Size Multiplier: n * p_bar < 5?}
    E -->|Yes| F[Symmetric Normal Approximation Broken: Force Exact Binomial]
    E -->|No| G[Normal Approximation Permitted but Discouraged]
    
    F --> H[Execute Exact Binomial Protocol via table.dist.binomial]
    G --> H
    
    H --> I[Scan Tail Probabilities with Target Alpha = 0.00135]
    I --> J[Upper Tail: Find Success Count r where P X >= r <= 0.00135]
    I --> K[Lower Tail: Find Success Count r where P X <= r <= 0.00135]
    
    J --> L[Apply Continuity Correction: Subtract 0.5]
    K --> M[Apply Continuity Correction: Add 0.5]
    
    L --> N[Normalize by Sample Size: UCL = r - 0.5 / n]
    M --> O[Normalize by Sample Size: LCL = r + 0.5 / n]
    
    N --> P[Case Study Result: UCL = 0.0775 vs Normal Approx 0.0678]
    O --> Q[Case Study Result: No Lower Tail Breach -> LCL = None]
    
    style F fill:#ffcccc,stroke:#333,stroke-width:2px
    style P fill:#ccffcc,stroke:#333,stroke-width:2px
    style Q fill:#ccffcc,stroke:#333,stroke-width:2px
```