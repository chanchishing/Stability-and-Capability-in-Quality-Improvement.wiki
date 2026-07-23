# 1. Motivation for Comparing Multiple Group Means

## 1.1 The Limitation of Repeated Pairwise $t$-Tests

When evaluating whether differences exist across $J$ experimental or observational groups where $J > 2$, a naive approach would be to conduct multiple independent two-sample $t$-tests for every unique pair of groups. However, this approach leads to rapid statistical degradation due to combinatorial explosion and severe Type I error rate inflation.

### 1.1.1 Combinatorial Growth of Pairwise Comparisons ($k = \binom{J}{2}$)

The total number of unique pairwise comparisons $k$ required to compare $J$ distinct group means is governed by the combination formula:

$$k = \binom{J}{2} = \frac{J(J - 1)}{2}$$

As the number of groups $J$ grows linearly, the required number of pairwise tests $k$ grows quadratically $\mathcal{O}(J^2)$.

| Number of Groups ($J$) | Number of Pairwise Comparisons ($k$) |
| :--- | :--- |
| 2 | 1 |
| 3 | 3 |
| 4 | 6 |
| 5 | 10 |
| 10 | 45 |

### 1.1.2 Family-Wise Error Rate (FWER) Inflation ($\alpha_{\text{FW}} = 1 - (1 - \alpha)^k$)

Conducting $k$ separate hypothesis tests inflates the overall Family-Wise Error Rate ($\alpha_{\text{FW}}$)—the probability of committing at least one Type I error (false positive) across the entire suite of tests.

Assuming each pairwise comparison is conducted at a per-comparison significance level of $\alpha_{\text{PC}} = \alpha$, and assuming independence between tests for baseline evaluation, the mathematical derivation of $\alpha_{\text{FW}}$ proceeds as follows:

$$
\begin{alignat*}{4}
&& P(\text{No Type I Error in 1 test}) &= 1 - \alpha && \\
&& P(\text{No Type I Errors in } k \text{ independent tests}) &= (1 - \alpha)^k && \text{Assuming test independence} \\
&& \alpha_{\text{FW}} = P(\text{At least one Type I Error}) &= 1 - P(\text{No Type I Errors}) && \text{By the complement rule} \\
&& &= 1 - (1 - \alpha)^k && \\
\end{alignat*}
$$

For a standard individual significance threshold of $\alpha = 0.05$:

| Groups ($J$) | Pairwise Tests ($k$) | Nominal $\alpha_{\text{PC}}$ | True FWER ($\alpha_{\text{FW}}$) |
| :--- | :--- | :--- | :--- |
| 2 | 1 | 0.0500 | 5.00% |
| 3 | 3 | 0.0500 | 14.26% |
| 5 | 10 | 0.0500 | 40.13% |
| 10 | 45 | 0.0500 | 90.06% |

> **Tutor Insight:** In real-world data science applications—such as multi-arm A/B testing, feature selection across categorical factors with high cardinality, or hyperparameter evaluation—running unadjusted pairwise $t$-tests leads to spurious statistical significance. For $J = 5$, there is a $>40\%$ chance of claiming a statistically significant difference when none exists ($H_0$ is true). ANOVA solves this by controlling FWER through a single omnibus evaluation.

## 1.2 Introduction to Analysis of Variance (ANOVA)

### 1.2.1 Core Paradigm: Omnibus Testing via Variance Partitioning

Analysis of Variance (ANOVA) circumvents FWER inflation by replacing $k$ individual tests with a single **omnibus test**. Instead of comparing individual group means directly, ANOVA evaluates the ratio of variability observed **between** group means relative to the baseline variability **within** each group.

By consolidating the hypothesis test into a unified statistic, ANOVA maintains the global Type I error rate strictly at the pre-specified significance level $\alpha$ (e.g., 0.05) regardless of the number of groups $J$.

### 1.2.2 Formal Hypothesis Formulation

For a single-factor design with $J$ distinct groups, the null and alternative hypotheses are formalised as:

* **Null Hypothesis ($H_0$):** All population group means are equal.
  $$H_0: \mu_1 = \mu_2 = \dots = \mu_J$$

* **Alternative Hypothesis ($H_1$):** At least one group mean differs from the others.
  $$H_1: \exists \, j, k \in \{1, \dots, J\} \quad \text{such that} \quad \mu_j \neq \mu_k$$

> **Deep Dive:** Note the logical structure of $H_1$. $H_1$ does **not** state that all means are mutually distinct from one another ($\mu_1 \neq \mu_2 \neq \dots \neq \mu_J$). Rejecting $H_0$ merely indicates that the observed variability across group means is unlikely under the null assumption of identical population means. Post-hoc multiple comparison procedures (e.g., Tukey's HSD or Bonferroni adjustments) are subsequently required to isolate which specific pairs $(\mu_j, \mu_k)$ drive the significant difference.


# 2. Single-Factor (One-Way) ANOVA Fundamentals

## 2.1 Model Structure & Core Statistical Assumptions

Single-Factor (One-Way) Analysis of Variance evaluates the impact of a single categorical independent variable (factor) containing $J \ge 2$ discrete levels on a continuous dependent variable.

### 2.1.1 Parametric Assumptions: Normality, Homoscedasticity ($\sigma_1^2 = \dots = \sigma_J^2 = \sigma^2$), and Independence

To ensure the validity of $F$-test inferences, One-Way ANOVA relies on three structural assumptions:

* **Normality:** Observations within each factor level $j$ are drawn from a normally distributed population:
  $$X_{ij} \sim \mathcal{N}(\mu_j, \sigma^2)$$
* **Homoscedasticity (Equal Variances):** The population variance within each group is equal across all $J$ groups:
  $$\sigma_1^2 = \sigma_2^2 = \dots = \sigma_J^2 = \sigma^2$$
* **Independence:** Observations $X_{ij}$ are mutually independent both within and across groups, typically guaranteed via random sampling or random assignment.

### 2.1.2 Mathematical Notation: $J$ Groups, $n_j$ Observations, Total $N = \sum n_j$

* $J$: Total number of treatment groups/levels ($j = 1, 2, \dots, J$).
* $n_j$: Sample size of the $j$-th group. For balanced designs, $n_1 = n_2 = \dots = n_J = n$.
* $N$: Total sample size across all combined groups:
  $$N = \sum_{j=1}^{J} n_j \quad (\text{or } N = Jn \text{ for balanced designs})$$
* $X_{ij}$: The value of the $i$-th observation in the $j$-th group ($i = 1, \dots, n_j$).
* Group Mean ($\bar{X_j}$): The sample mean of group $j$:

$$\bar{X}_j = \frac{1}{n_j} \sum_{i=1}^{n_j} X_{ij}$$

* Grand Mean ($\bar{X}$): The overall mean across all $N$ observations:

$$
\begin{alignat*}{4}
&& \bar{X} &= \frac{1}{N} \sum_{j=1}^{J} \sum_{i=1}^{n_j} X_{ij} && \\
&&         &= \frac{\sum_{j=1}^{J} n_j \bar{X}_j}{N}
\end{alignat*}
$$

## 2.2 Partitioning Variance: Within-Group vs. Between-Group

ANOVA operates by partitioning the total variation observed in the dataset into two distinct, orthogonal sources: variation within groups (unexplained experimental error) and variation between groups (explained treatment effects).

### 2.2.1 Within-Group Variance ($MS_W$): Measuring Unexplained Noise

Within-group variance measures the inherent variability among individual observations subjected to the same treatment. Because every observation within group $j$ receives identical experimental conditions, variation around $\bar{X}_j$ represents background noise or random measurement error.

#### 2.2.1.1 Formula & Sum of Squares Within ($SS_W$)

The Sum of Squares Within ($SS_W$), also called Sum of Squares Residual or Error ($SS_E$), sums the squared deviations of individual data points from their respective group means:

$$SS_W = \sum_{j=1}^{J} \sum_{i=1}^{n_j} (X_{ij} - \bar{X}_j)^2$$

For balanced sample sizes ($n_j = n$), the Mean Square Within ($MS_W$) is given by:

$$MS_W = s_W^2 = \frac{SS_W}{df_W} = \frac{\sum_{j=1}^{J} \sum_{i=1}^{n} (X_{ij} - \bar{X}_j)^2}{J(n - 1)}$$

#### 2.2.1.2 Degrees of Freedom ($df_W = N - J$)

Estimating $J$ independent group means ($\bar{X}_1, \dots, \bar{X}_J$) imposes $J$ linear constraints on the dataset. The degrees of freedom associated with $SS_W$ are:

$$df_W = \sum_{j=1}^{J} (n_j - 1) = N - J$$

### 2.2.2 Between-Group Variance ($MS_B$): Measuring Treatment Effects

Between-group variance quantifies the dispersion of individual group sample means around the overall grand mean. This metric combines both background sampling error and potential true population treatment differences.

#### 2.2.2.1 Formula & Sum of Squares Between ($SS_B$)

The Sum of Squares Between ($SS_B$), also designated as Sum of Squares Treatment ($SS_{\text{Treatment}}$), weights each group mean's deviation from the grand mean by its sample size:

$$SS_B = \sum_{j=1}^{J} n_j (\bar{X}_j - \bar{X})^2$$

For balanced designs ($n_j = n$), the Mean Square Between ($MS_B$) is computed as:

$$MS_B = s_B^2 = \frac{SS_B}{df_B} = n \frac{\sum_{j=1}^{J} (\bar{X}_j - \bar{X})^2}{J - 1}$$

#### 2.2.2.2 Degrees of Freedom ($df_B = J - 1$)

Because $J$ group means are constrained by the calculation of the single grand mean $\bar{X}$, the degrees of freedom associated with $SS_B$ are:

$$df_B = J - 1$$

## 2.3 The $F$-Statistic & Expected Mean Squares

### 2.3.1 Expected Values: $E[MS_W] = \sigma_{\text{Within}}^2$ vs. $E[MS_B] = \sigma_{\text{Within}}^2 + n \sigma_{\text{Between}}^2$

To understand why the ratio of variances tests hypothesis differences, evaluate the mathematical expectations of $MS_W$ and $MS_B$ under a fixed-effects framework:

* Expected Mean Square Within:
  $$E[MS_W] = \sigma_{\text{Within}}^2$$
* Expected Mean Square Between (for balanced sample size $n$):
  $$E[MS_B] = \sigma_{\text{Within}}^2 + n \sigma_{\text{Between}}^2$$

Where $\sigma_{\text{Between}}^2 = \frac{\sum_{j=1}^{J} (\mu_j - \mu)^2}{J - 1}$ reflects true differences among population means.

> **Tutor Insight:** Notice that $MS_W$ serves as an unbiased estimator of baseline error variance ($\sigma_{\text{Within}}^2$) regardless of whether the null hypothesis holds true. Conversely, $MS_B$ estimates baseline error variance *plus* a component proportional to true treatment effects ($n \sigma_{\text{Between}}^2$).

### 2.3.2 Sampling Distribution of the $F$-Ratio ($F = \frac{MS_B}{MS_W}$) Under $H_0$ and $H_1$

The ANOVA test statistic $F$ is constructed as:

$$F = \frac{MS_B}{MS_W} = \frac{\sigma_{\text{Within}}^2 + n \sigma_{\text{Between}}^2}{\sigma_{\text{Within}}^2}$$


* **Under $H_0$ ($\mu_1 = \mu_2 = \dots = \mu_J$):** $\sigma_{\text{Between}}^2 = 0$, reducing the expected value of the ratio to:
  $$E[F] \approx \frac{\sigma_{\text{Within}}^2}{\sigma_{\text{Within}}^2} = 1$$
  Under the null hypothesis ($H_0$) of no treatment effect, between-group and within-group sample variances reflect the exact same underlying random sampling noise, causing the expected $F$-statistic to equal 1. The statistic follows a $F$-distribution: $F \sim F(df_B, df_W)$.


* **Under $H_1$ ($\exists \, j, k \text{ s.t. } \mu_j \neq \mu_k$):** $\sigma_{\text{Between}}^2 > 0$, causing $E[MS_B] > E[MS_W]$ and driving $E[F] > 1$. The statistic follows a non-central $F$-distribution. $H_0$ is rejected if $F_{\text{calc}} \ge F_{\alpha, df_B, df_W}$.

## 2.4 The Standard One-Way ANOVA Source Table

### 2.4.1 Components: Source, $SS$, $df$, $MS$, $F$-value, $p$-value

Calculations for single-factor ANOVA are structured into a standardized Source Table:

| Source of Variation | Sum of Squares ($SS$) | Degrees of Freedom ($df$) | Mean Square ($MS = \frac{SS}{df}$) | $F$-Ratio | $p$-Value |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Between Groups (Treatment)** | $SS_B = \sum_{j=1}^J n_j(\bar{X}_j - \bar{X})^2$ | $df_B = J - 1$ | $MS_B = \frac{SS_B}{df_B}$ | $F = \frac{MS_B}{MS_W}$ | $P(F_{df_B, df_W} \ge F_{\text{calc}})$ |
| **Within Groups (Residual)** | $SS_W = \sum_{j=1}^J \sum_{i=1}^{n_j} (X_{ij} - \bar{X}_j)^2$ | $df_W = N - J$ | $MS_W = \frac{SS_W}{df_W}$ | — | — |
| **Total** | $SS_T = \sum_{j=1}^J \sum_{i=1}^{n_j} (X_{ij} - \bar{X})^2$ | $df_T = N - 1$ | — | — | — |

### 2.4.2 Additivity Properties of Sums of Squares ($SS_T = SS_B + SS_W$) and Degrees of Freedom ($df_T = df_B + df_W$)

> **Deep Dive:** Algebraic Proof of Total Sum of Squares Partitioning

$$
\begin{alignat*}{4}
&& SS_T &= \sum_{j=1}^{J} \sum_{i=1}^{n_j} (X_{ij} - \bar{X})^2 && \\
&& &= \sum_{j=1}^{J} \sum_{i=1}^{n_j} \left[ (X_{ij} - \bar{X}_j) + (\bar{X}_j - \bar{X}) \right]^2 && \text{Add and subtract group mean } \bar{X}_j \\
&& &= \sum_{j=1}^{J} \sum_{i=1}^{n_j} \left[ (X_{ij} - \bar{X}_j)^2 + 2(X_{ij} - \bar{X}_j)(\bar{X}_j - \bar{X}) + (\bar{X}_j - \bar{X})^2 \right] && \text{Expand the squared term} \\
&& &= \sum_{j=1}^{J} \sum_{i=1}^{n_j} (X_{ij} - \bar{X}_j)^2 + \sum_{j=1}^{J} \sum_{i=1}^{n_j} (\bar{X}_j - \bar{X})^2 + 2 \sum_{j=1}^{J} (\bar{X}_j - \bar{X}) \sum_{i=1}^{n_j} (X_{ij} - \bar{X}_j) && \text{Distribute summations} \\
&& &= \sum_{j=1}^{J} \sum_{i=1}^{n_j} (X_{ij} - \bar{X}_j)^2 + \sum_{j=1}^{J} n_j (\bar{X}_j - \bar{X})^2 + 2 \sum_{j=1}^{J} (\bar{X}_j - \bar{X}) \cdot 0 && \because \sum_{i=1}^{n_j} (X_{ij} - \bar{X}_j) = 0 \\
&& &= SS_W + SS_B && \\
&& &= SS_B + SS_W && \text{By commutativity} \\
\end{alignat*}
$$

Degrees of freedom exhibit identical additive properties:

$$df_T = df_B + df_W \implies (N - 1) = (J - 1) + (N - J)$$


# 3. Computational Implementation of One-Way ANOVA in R

## 3.1 Data Pipeline & Factor Encoding

### 3.1.1 Environment setup (car, lolcat, dplyr, flextable)
Implementing robust statistical models requires a properly configured environment. We utilize `car` for applied regression components, `lolcat` for specialized statistical summary functions, `dplyr` for streamlined data manipulation, and `flextable` for publication-ready table rendering.

### 3.1.2 Data structure transformation (converting integer variables to factors)
In R, categorical group identifiers often default to integers upon ingestion. It is mathematically critical to cast these independent variables as categorical factors using `as.factor()`. If left as integers, downstream algorithms will misinterpret the groups as continuous variables, computing a simple linear regression (utilizing 1 degree of freedom) instead of constructing the necessary ANOVA framework.

> **Tutor Insight:** A classic pitfall in data engineering pipelines is passing uncast integer IDs into a modeling function. Always verify your schema transformations via `str()` or `class()`; ensuring group IDs are strictly categorical prevents fundamentally flawed model structures.

## 3.2 Step-by-Step Computational Validation in R

### 3.2.1 Computing group means, group variances, and within-group variance ($MS_W$)
To demystify the black-box nature of standard functions, we must validate the mechanics computationally. The Mean Square Within ($MS_W$) is essentially the pooled variance. We compute this by calculating the variance for each individual group and taking the mean of those variances (assuming equal sample sizes).

### 3.2.2 Scaling between-group variance ($MS_B$) by sample size $n$
The variance of the group means must be scaled by the sample size $n$ of each group to estimate the population variance properly. This scaled metric represents the Mean Square Between ($MS_B$).

### 3.2.3 Deriving the $F$-ratio programmatically
The $F$-statistic is the ratio of the scaled between-group variance to the within-group variance:

$$
F = \frac{MS_B}{MS_W}
$$


```R
# Startup Code ------------------------------------------------------------
require(lolcat)          
require(car)             
options(scipen=99,digits = 10)
nqtr <- function(x,d){noquote(t(round.object(x, d)))}
ro <- round.object

# Import Data File --------------------------------------------------------
Solder <- read.delim("G:/My Drive/Coursera/Course 3 -  Methods for Quality Improvement - Measurement Systems Analysis/Module 1 One Way ANOVA/Solder.dat")
View(Solder)
str(Solder)

# Specify Factors with labels -------------------------------------------
group.labels<-c("New1","New2","New3","Current")
Solder$method<-factor(Solder$method, labels = group.labels)
str(Solder)

# Basic Computations ------------------------------------------------------
# Calculate Summary Statistics for the Solder Data
(so <- summary.continuous(push ~ method, Solder))
str(so)
(means <- so$mean)     # Display the structure of the Solder data frame

# Compute the means of each of the 4 groups:
(means <- so$mean)

# Compute the variance for each of the 4 groups:
(vars<-so$var)

# Compute the variance between the 4 group means:
var(means)

# Compute the mean (average) of the 4 group variances:
(msw<-mean(vars))

# Multiply the variance between the means by the sample size, n
(n<-unique(so$n))

(msb<-ro(n*var(means),4))

# Divide the between variance from step 5 by the within variance from step 4:
(F.aov<-msb/msw)

```

## 3.3 Automated Model Fitting & Custom Source Table Construction

### 3.3.1 Model estimation using aov()
R streamlines the calculation using the `aov(target ~ factor, data)` function. This fits an analysis of variance model by wrapping the standard linear model function `lm()`.

### 3.3.2 Programmatic extraction and augmentation of the ANOVA table with totals
The standard source table generated by `summary(aov_model)` omits a "Total" row, which is strictly required for complete academic and statistical reporting. We can extract the underlying dataframe and programmatically append the Sum of Squares ($SS_{Total}$) and Degrees of Freedom ($df_{Total}$).

### 3.3.3 Custom table rendering via flextable
For professional documentation and stakeholder presentations, we pass the augmented dataframe into `flextable()` to generate clean, formatted HTML/Word tables.

## 3.4 Critical Value Analysis and Hypothesis Testing

### 3.4.1 Determination of $F_{\alpha, df_B, df_W}$ using qf()
To evaluate the null hypothesis $H_0: \mu_1 = \mu_2 = \dots = \mu_k$, we define a critical threshold based on our alpha level (typically $\alpha = 0.05$). We compute this programmatically using the quantile function `qf(p = alpha, df1 = df_B, df2 = df_W, lower.tail = FALSE)`.

### 3.4.2 Right-tailed decision rule and statistical conclusions
The $F$-test is strictly right-tailed. The decision rule states: Reject $H_0$ if the computed $F$-ratio is greater than the critical value $F_{crit}$.

> **Deep Dive:** Why is standard ANOVA strictly a right-tailed test? Because variances ($MS_B$ and $MS_W$) are squared quantities and thus strictly non-negative. An $F$-ratio near 1 implies the between-group variance is indistinguishable from background noise. Only a large, positive deviation ($F \gg 1$) provides mathematical evidence of a statistically significant difference between group means.


# 4. Welch’s ANOVA for Heteroscedasticity (Unequal Variances)

## 4.1 Relaxing Homoscedasticity Assumptions

### 4.1.1 Limitations of Fisher’s standard $F$-test under variance inequality
Fisher’s standard One-Way ANOVA strictly assumes homogeneity of variance (homoscedasticity) across all categorical groups. When this assumption is violated (heteroscedasticity), the pooled variance estimate ($MS_W$) becomes a distorted representation of the true within-group variability. 

If sample sizes are unequal (an unbalanced design) and group variances are heterogeneous, the standard $F$-test becomes highly sensitive. Specifically, if the group with the smaller sample size possesses the larger variance, the Type I error rate (false positives) inflates significantly. Conversely, if the larger group has the larger variance, the test becomes overly conservative, inflating the Type II error rate (false negatives).

> **Deep Dive:** In experimental design, always prioritize balanced sample sizes. When $n$ is perfectly equal across all groups, the standard $F$-test demonstrates remarkable robustness against heteroscedasticity. However, in observational data science or post-hoc A/B/n test filtering, unbalanced designs are the norm, making variance inequality a critical threat to statistical validity.

### 4.1.2 Welch’s weighted variance framework and Type I error rate protection
To protect against inflated error rates, Welch’s ANOVA fundamentally alters how the $F$-statistic is constructed. Instead of pooling the variances into a monolithic $MS_W$, Welch’s method calculates a weighted variance. 

Each group's mean is weighted by the inverse of its variance, $w_i = \frac{n_i}{s_i^2}$. This mathematically penalizes groups with high variance, reducing their influence on the grand mean and the resulting sum of squares. Consequently, Welch's method stabilizes the Type I error rate at the designated $\alpha$ level, regardless of sample size imbalances.

## 4.2 Implementation and Model Comparison in R

### 4.2.1 Execution via oneway.test() (unequal vs. equal variance settings)
In base R, standard ANOVA is commonly invoked via `aov()`. However, the `oneway.test()` function provides a more flexible interface for variance assumptions. By default, `oneway.test(..., var.equal = FALSE)` executes Welch's ANOVA. Setting `var.equal = TRUE` forces the function to execute Fisher's standard ANOVA, yielding an identical $F$-ratio and $p$-value to the `aov()` function.

### 4.2.2 Interpretation of Welch’s adjusted degrees of freedom ($df_2$) and approximate $F$-statistic
Because Welch's method abandons a single pooled variance, the standard calculation for the denominator degrees of freedom ($df_W = N - k$) is no longer mathematically valid. Instead, Welch’s ANOVA computes an adjusted, approximate degrees of freedom for the denominator (often denoted as $df_2$).

This adjustment is calculated using the Satterthwaite approximation, which incorporates the individual sample sizes and sample variances of each group. As a result, $df_2$ in Welch's ANOVA is almost always a non-integer (a fractional value). 

> **Tutor Insight:** When presenting Welch's ANOVA results to stakeholders or in academic papers, do not round the adjusted degrees of freedom to a whole number. The fractional $df_2$ is the defining indicator that a robust, unequal-variance test was correctly applied.


# 5. Effect Size, Statistical Importance, and Post-Hoc Preparation

## 5.1 Statistical Significance vs. Statistical/Practical Importance

### 5.1.1 Differentiating $p$-value sensitivity from magnitude of effect
A $p$-value derived from an ANOVA $F$-test evaluates statistical significance—specifically, the probability of observing the data given that the null hypothesis $H_0$ is true. However, the $p$-value is highly sensitive to sample size ($N$). In datasets with massive numbers of observations, even infinitely small, trivial differences between group means will generate a statistically significant $p$-value ($p < 0.05$). The $F$-statistic tells us *if* a reliable difference exists, but it fundamentally fails to quantify *how large* or meaningful that difference is. 

> **Tutor Insight:** The $p$-value establishes the statistical evidence that a reliable difference exists between groups, whereas $\omega^2$ quantifies the practical magnitude of that difference by measuring the proportion of variance driven by the grouping factor rather than random noise.

### 5.1.2 Engineering and domain relevance (Practical Importance)
Practical importance (or domain relevance) evaluates whether the magnitude of the difference justifies a change in process, architecture, or business strategy. 

> **Deep Dive:** As an IT Practitioner transitioning into data science, you will frequently encounter this in A/B testing or systems optimization. Suppose you evaluate a new database indexing strategy across thousands of queries. A traditional ANOVA might return $p < 0.001$ for a mean response time improvement of 2 milliseconds. While statistically significant, this 2ms difference lacks *practical importance* if implementing the new indexing requires massive architectural overhead. Effect sizes bridge this gap by quantifying the proportion of variance in the dependent variable explained by the independent variable.

## 5.2 Omega Squared ($\omega^2$) Effect Size Metrics

To quantify practical importance mathematically, we use Omega Squared ($\omega^2$). Unlike Eta Squared ($\eta^2$), which is biased and overestimates the effect size in the population, $\omega^2$ applies a penalization for degrees of freedom and error variance.

### 5.2.1 Standard ANOVA formula
For standard One-Way ANOVA (equal variances assumed), $\omega^2$ is calculated using the Sums of Squares and Mean Squares from the standard ANOVA source table:

$$
\begin{alignat*}{4}
&& \omega^2 &= \frac{SS_{\text{effect}} - (df_{\text{effect}} \cdot MS_{\text{error}})}{SS_{\text{total}} + MS_{\text{error}}} && \\
\end{alignat*}
$$

### 5.2.2 Automated extraction in R using sjstats::anova_stats()
Calculating this manually is error-prone. The `sjstats` library in R provides a streamlined function, `anova_stats()`, which ingests standard `aov` models and outputs an augmented table containing unbiased effect sizes, including $\omega^2$.

### 5.2.3 Welch’s ANOVA $\omega^2$ formulation
When executing Welch’s ANOVA due to heteroscedasticity, the standard Sums of Squares are invalid because variances are not pooled. Instead, we must derive $\omega^2$ directly from the adjusted $F$-statistic ($F_{\text{Welch}}$), the numerator degrees of freedom ($df_{\text{effect}}$), and the total sample size ($N$):

$$
\begin{alignat*}{4}
&& \omega^2 &= \frac{df_{\text{effect}} \cdot (F_{\text{Welch}} - 1)}{df_{\text{effect}} \cdot (F_{\text{Welch}} - 1) + N} && \\
\end{alignat*}
$$

## 5.3 Interpretation Thresholds & Post-Hoc Framework

### 5.3.1 Benchmark tiers
Once $\omega^2$ is computed, it must be interpreted. These benchmarks dictate the substantive importance of the categorical grouping on the target variable. The thresholds are defined as follows:

*   **Unimportant:** **< 25%** ($\omega^2 < 0.25$)
*   **Low:** **29–49%** ($0.29 \le \omega^2 \le 0.49$)
*   **Moderate:** **50–69%** ($0.50 \le \omega^2 \le 0.69$)
*   **High:** **$\ge$ 70%** ($\omega^2 \ge 0.70$)

> **Tutor Insight:** An $\omega^2$ of **0.55** means that **55%** of the variance in your continuous target variable is directly attributable to the categorical group assignments. In complex predictive modeling, features possessing high $\omega^2$ values are prime candidates for retention during feature selection.

### 5.3.2 Preparation requirements for pair-wise post-hoc contrast analysis
If the omnibus ANOVA yields a significant $p$-value and the $\omega^2$ indicates practical importance, the final analytical step is to determine exactly *which* groups differ. ANOVA only proves that at least one group mean is different; it does not identify it.

This requires post-hoc pair-wise contrasts (e.g., Group A vs Group B, Group B vs Group C). The selection of the post-hoc test strictly depends on the prior assumption checks:
*   If variances are equal: Proceed with Tukey's HSD (Honestly Significant Difference).
*   If variances are unequal: Proceed with the Games-Howell test.

```mermaid
graph TD
    A[Omnibus ANOVA Result] --> B{p < alpha?}
    B -- No --> C[Stop: No Statistical Significance]
    B -- Yes --> D[Calculate Omega Squared]
    D --> E{Standard or Welch's ANOVA?}
    E -- Standard --> F[Compute using SS and MS]
    E -- Welch's --> G[Compute using F_welch, df, and N]
    F --> H[Evaluate Practical Importance against Thresholds]
    G --> H
    H --> I{Is Effect Size Practically Important?}
    I -- No --> J[Report Significance but note Trivial Effect]
    I -- Yes --> K[Proceed to Post-Hoc Contrasts]
    K --> L[Equal Variance: Tukey HSD]
    K --> M[Unequal Variance: Games-Howell]
```

# 6. One-Way ANOVA for Dispersion

## 6.1 Rationale for Testing Dispersion
In statistical modeling and experimental design, comparing central tendencies (means) only provides a partial view of the data. Testing for dispersion (variance) is essential for two primary reasons:
1. **Assumption Validation:** Many parametric tests, including the standard One-Way ANOVA and ordinary least squares (OLS) regression, strictly assume homoscedasticity (homogeneity of variance) across groups. 
2. **Process Understanding:** In practical applications, consistency is often as important as the average outcome. Identifying whether one group produces significantly more variable results than another informs risk and stability assessments.

## 6.2 Hypotheses for Variance and Dispersion
When testing for dispersion across $k$ independent groups, we formalize our hypotheses around the population variances ($\sigma^2$):

$H_0: \sigma_1^2 = \sigma_2^2 = \dots = \sigma_k^2$  
$H_1: \sigma_i^2 \neq \sigma_j^2$ for at least one pair $(i, j)$ where $i \neq j$

## 6.3 Alternate Measures of Dispersion
Standard variance calculations square the deviations from the mean, which exponentially amplifies the influence of outliers. To mitigate this, we transform the raw data into absolute deviations. 

### 6.3.1 Absolute Deviation from the Average (ADA)
The ADA transformation (foundational to Levene's Test) calculates the absolute difference between each observation and its respective group mean. 

### 6.3.2 Absolute Deviation from the Median (ADM and ADMn-1)
The ADM transformation (foundational to the Brown-Forsythe Test) replaces the group mean with the group median. Because medians are highly resistant to extreme values, ADM provides a more robust measure of dispersion for skewed distributions. An adjusted version, $ADMn-1$, applies a correction factor for finite sample sizes.

$$
\begin{alignat*}{4}
&& ADA_{ij} &= | Y_{ij} - \bar{Y}_{i.} | && \text{Calculate absolute deviation from group mean} \\
&& ADM_{ij} &= | Y_{ij} - \tilde{Y}_{i.} | && \text{Calculate absolute deviation from group median} \\
&& ADMn\text{-}1_{ij} &= ADM_{ij} \times \sqrt{\frac{n_i}{n_i - 1}} \quad && \text{Apply degrees of freedom correction for finite samples}
\end{alignat*}
$$

> **Tutor Insight:** 
> When selecting a dispersion metric for real-world modeling, standardizing your approach based on data distribution and sample size is critical for pipeline stability:
> 
> * **ADA (Absolute Deviation from Average):** Optimal for strictly normally distributed data. It forms the foundation of Levene's Test but is highly susceptible to distortion, as outliers artificially pull the group mean and skew the calculated deviations.
> * **ADM (Absolute Deviation from Median):** The robust industry standard (Brown-Forsythe Test) for non-normal or skewed distributions. By utilizing the median, it resists extreme values and provides a highly stable dispersion metric for large datasets ($n \ge 30$).
> * **ADMn-1 (ADM with Correction):** The recommended default for automated pipelines. It applies a degrees-of-freedom correction factor ($\sqrt{\frac{n}{n-1}}$) to eliminate the systematic variance underestimation inherent in small or finite samples ($n < 30$). Because this factor converges to $1$ as $n \to \infty$, $ADMn\text{-}1$ seamlessly and safely scales across datasets of any size.
## 6.4 The ANOVA Machine Concept
The brilliance of testing dispersion via ADA or ADM is that it does not require an entirely new statistical framework. We utilize the "ANOVA Machine." 
1. **Transform:** Convert raw target variable $Y$ into a new dispersion variable (e.g., $ADM$).
2. **Execute:** Run the standard One-Way ANOVA on this new transformed variable.
3. **Interpret:** If the ANOVA determines there is a statistically significant difference in the *means of the absolute deviations*, we conclude there is a statistically significant difference in the *dispersion of the original data*.

## 6.5 R Implementation via the lolcat Package
In R, utilizing the `lolcat` package simplifies the execution of these transformations and subsequent tests. Rather than manually computing the deviations, `lolcat` provides built-in wrapper functions to compute summary statistics for ADA and ADM, and to pipe these transformations directly into standard analysis of variance functions.

*   `ro.test()`: Quickly executes robust tests for dispersion (like Brown-Forsythe).
*   Data extraction methods allow you to append the transformed $ADA$ or $ADM$ values directly to your dataframe, enabling you to use base R `aov()` to output standard ANOVA summary tables for variance testing.

# 7. Post-Hoc Analysis for Means

## 7.1 Purpose and Key Terminology (Comparisons vs. Contrasts)
A standard One-Way ANOVA is an omnibus test; rejecting the null hypothesis ($H_0: \mu_1 = \mu_2 = \dots = \mu_k$) only indicates that *at least one* group mean differs from the rest. It does not specify which specific groups differ. Post-hoc (after the fact) analysis is required to pinpoint these differences.

Understanding the terminology is critical for structuring these subsequent tests:
*   **Comparisons (Pairwise):** Evaluating the difference between exactly two specific group means (e.g., $\mu_A$ vs. $\mu_B$). 
*   **Contrasts:** Evaluating linear combinations of group means, often comparing one group against the pooled average of several others (e.g., $\mu_A$ vs. $\frac{\mu_B + \mu_C}{2}$). 

## 7.2 Overview of Post-Hoc Procedures and Type I Error Control
The naive approach to finding differences would be running multiple independent Student's t-tests for every possible pair. However, doing so severely inflates the **Family-Wise Error Rate (FWER)**, also known as the Experiment-Wise Error Rate.

If you set your significance level for a single test at $\alpha = 0.05$, the probability of committing at least one Type I error (false positive) across $c$ independent comparisons grows exponentially:

$$ FWER = 1 - (1 - \alpha)^c $$

For $k$ groups, the number of pairwise comparisons is $c = \frac{k(k-1)}{2}$. Post-hoc procedures mathematically adjust the critical values or p-values to keep the FWER strictly at the target $\alpha$ level (typically 0.05).

> **Deep Dive:** 
> In predictive modeling pipelines involving categorical features with high cardinality, uncorrected multi-level comparisons lead to severe data leakage and overfitting. By strictly controlling the FWER using the methods below, you ensure that any distinct segment behaviors you capture in your models represent true signal rather than statistical noise.

## 7.3 Tukey HSD Procedure (Homogeneous Variances)
Tukey's Honestly Significant Difference (HSD) is the optimal post-hoc procedure when the assumption of homoscedasticity (equal variances) holds.

*   **Assumption:** Variances across all groups are statistically equal (verified via the dispersion tests in Section 6).
*   **Mechanism:** It relies on the Studentized Range distribution ($q$) rather than the standard $t$-distribution. It calculates a singular critical difference threshold. If the absolute difference between any two sample means exceeds this threshold, the pair is deemed significantly different.
*   **Mathematical Logic:** By pooling the variance across all groups (Mean Square Error from the ANOVA), Tukey HSD maximizes statistical power while preserving the FWER.

## 7.4 Games & Howell Procedure (Heterogeneous Variances)
When the assumption of equal variances is violated, utilizing Tukey HSD results in heavily biased Type I error rates. The Games & Howell procedure must be used instead.

*   **Assumption:** Group variances are unequal (heteroscedasticity). 
*   **Mechanism:** It applies the logic of Welch's t-test to pairwise comparisons. Instead of a pooled variance, it calculates a unique standard error and a unique adjusted degrees of freedom (often resulting in fractional degrees of freedom) for every specific pair being compared.
*   **Trade-off:** Because it does not assume equal variances, it is mathematically more conservative and possesses slightly less statistical power than Tukey's HSD, but it accurately protects the FWER under messy data conditions.

## 7.5 R Implementation and Decision Matrices
Post-hoc tests output a decision matrix rather than a single p-value. Using standard statistical packages (like `lolcat` or base R):

1.  **Extract the Matrix:** The output is typically a $k \times k$ symmetrical matrix containing adjusted p-values for every possible pairwise comparison.
2.  **Evaluate Significance:** You scan the matrix for p-values $< \alpha$. 
3.  **R Functions:** 
    *   Tukey HSD is often executed via `TukeyHSD(aov_model)`.
    *   Games & Howell is executed via specialized robust post-hoc functions, handling the unique variance pairings in the background e.g. `contrasts.games.howell.kgroups.simple` of `lolcat` package.


# 8. Post-Hoc Analysis for Dispersion

## 8.1 Applying Post-Hoc Tests to Dispersion Metrics
When the omnibus One-Way ANOVA executed on our transformed dispersion metrics (ADA or ADM) returns a statistically significant result ($p < \alpha$), we reject the null hypothesis of equal variances across all groups. However, to identify exactly which specific pairs of groups exhibit different levels of dispersion, we must apply post-hoc testing to the transformed variables.

The statistical machinery remains identical to testing means. Instead of comparing raw group means $\mu_i$, we are comparing the means of the absolute deviations (e.g., $\bar{ADM}_i$ vs $\bar{ADM}_j$).

## 8.2 Tukey HSD vs. Games & Howell for Transformed Data
Selecting the appropriate post-hoc procedure for dispersion relies on evaluating the variance *of the transformed variables*. 

1.  **Tukey HSD:** If the absolute deviations (ADM or ADA) exhibit homogeneous variance across groups, Tukey HSD is applied to the dispersion metrics. 
2.  **Games & Howell:** If the absolute deviations exhibit heteroscedasticity, the Games & Howell procedure is mandatory. It protects the Family-Wise Error Rate (FWER) without inflating Type I errors under unequal variances.

> **Deep Dive:** 
> Applying Games & Howell to ADM transformations is an extremely robust and conservative approach in applied statistics. When auditing data pipelines for feature drift or segment stability, combining ADM (which handles outliers in the original data) with Games & Howell (which handles unequal variances in the deviations) ensures that any flagged instability is a genuine structural shift, not an artifact of violated assumptions.

## 8.3 Extracting p-values and Plotting Confidence Intervals
Executing these post-hoc tests generates a pairwise comparison matrix and corresponding confidence intervals for the difference in dispersion between groups.

*   **Adjusted p-values:** Extracted from the symmetric $k \times k$ output matrix. A p-value less than your chosen $\alpha$ confirms a statistically significant difference in variance between that specific pair.
*   **Confidence Intervals (CIs):** The CI represents the estimated range of the difference in dispersion, mathematically represented as $(\bar{ADM}_i - \bar{ADM}_j)$. 
    *   If the CI **includes zero**, there is no statistically significant difference in dispersion between the two groups.
    *   If the CI **strictly excludes zero** (either entirely positive or entirely negative), the dispersion is significantly different.

Visualizing these confidence intervals provides a highly effective diagnostic tool for quickly identifying volatile or inconsistent segments within your dataset prior to model training.

```
# Startup Code ------------------------------------------------------------
require(lolcat)          
require(car)
require(dplyr)
require(sjstats)
require(flextable)
options(scipen=99,digits = 10)
options(show.signif.stars=FALSE)   # Turn off * to indicate significance
nqtr <- function(x,d){noquote(t(round.object(x, d)))}
ro <- round.object

# Import Data File --------------------------------------------------------
Solder <- read.delim("G:/My Drive/Coursera/Course 3 -  Methods for Quality Improvement - Measurement Systems Analysis/Module 1 One Way ANOVA/Solder.dat")
View(Solder)
str(Solder)

# Specify Factors with labels -------------------------------------------
group.labels<-c("New1","New2","New3","Current")
Solder$method<-factor(Solder$method, labels = group.labels)
str(Solder)

# Descriptive Summary -----------------------------------------------------
(so <- ro(summary.continuous(push ~ method, Solder, stat.miss=F),4))
boxplot(push ~ method,data=Solder, 
        xlab="Soldering Method", 
        ylab="Criterion Measure Means", 
        main="Push Force Means By Soldering Method", 
        col="red")
so %>%
  flextable() %>%
  add_header_lines(values = "Descriptive Summary") %>%
  theme_box()

# Critical F for J-1 = 3, J(n-1) = 20 df, with alpha = 0.05
qf(p = 0.05, df1 = 3, df2 = 20, lower.tail = FALSE) # Reject if F > than this value

curve(df(x, df1=3, df2=20), from=0, to=7, xlab = "F", ylab="Density")
abline(v=qf(p = 0.05, df1 = 3, df2 = 20, lower.tail = FALSE),) 
text(x=5.1, y=0.4, "Critical Value of F")

#######################################################
# Code of SECTION 4.2.1 base ANOVA (Homoscedasticity) #
#######################################################
# ANOVA Syntax ------------------------------------------------------------
solder.aov<-aov(formula = push~method, data = Solder)
(sourcetable.aov <- summary(solder.aov))  # Display and Save the ANOVA (Summary) Source Table 
View(sourcetable.aov)

# Add Totals to ANOVA Table
(anova.temp<-sourcetable.aov[[1]])
totaldf<-sum(anova.temp$Df)
totalss<-sum(anova.temp$`Sum Sq`)
total<-data.frame(totaldf, totalss,"","","")
names(total)<-c("Df","Sum Sq","Mean Sq","F value","Pr(>F)")
(anova.out<-rbind(anova.temp,as.numeric(total)))
rownames(anova.out)<-c("Method","Residuals","Total")
anova.out$Source<-rownames(anova.out)
anova.out<-anova.out[c(6,1,2,3,4,5)]

# ANOVA Source Table ------------------------------------------------------
anova.out %>%
  flextable() %>%
  add_header_lines(values = "ANOVA Source Table") %>%
  colformat_double(j=c('Sum Sq','Mean Sq', 'F value', 'Pr(>F)'), digits=4, na_str = '') %>%
  theme_box()

###########################################################
# Code of SECTION 4.2.2 Welch ANOVA (Hetromoscedasticity) #
###########################################################
# Welch's ANOVA  ----------------------------------------------------------
#Use Welch ANOVA when there are unequal variances (From Dispersion analysis) 
# Does Welch by Default, Use "var.equal=TRUE" for equal var
(welch.out <- oneway.test(push ~ method, data = Solder))


#################################################
# Code of SECTION 5.2.2 base ANOVA (Importance) #
#################################################
# Statistical Importance --------------------------------------------------
# Define the Anova model
model<-lm(formula = push~method, data = Solder)
anova.stats<-anova_stats(model, digits = 4) #sjstats package
anova.stats$omegasq[1]

##################################################
# Code of SECTION 5.2.3 Welch ANOVA (Importance) #
##################################################
# Importance calculation using Welch ANOVA   
# View the structure to identify where to get 
# values for importance 
str(welch.out) 
(nTot <- nrow(Solder))  
(wF <- as.numeric(welch.out$statistic))    # The Welch F statistic
(dfEff<-as.numeric(welch.out$parameter[1]))# The degrees of freedom

(Imp.Welch <- (dfEff*(wF-1))/(dfEff*(wF-1)+nTot)) * 100 

# Post Hoc Analysis Prep -------------------------------------------------------

# After Significance is found ALWAYS do the following Preparation for Post Hoc analysis. 
# After Importance,  ALWAYS provide:  
# 1. Means Plot and 2. Table of Means (Both needed following a significant effect)

# Compute and save factor level n, means and variances  
(mean.var <- ro(summary.impl(fx = push ~ method, 
                             data = Solder, 
                             stat.n = TRUE,
                             stat.mean = TRUE, 
                             stat.var = TRUE),4))

# 1. Plot cell means and label the plot   
plot(mean.var$mean, xaxt="n", type = "o", 
     lty = 1, pch = 19, cex = 1.3, lwd= 1.7
     ,col="blue", xlab = "Method", 
     ylab = "Mean Push Force", main = "Push by Method")
axis(1, at=1:4, labels=group.labels)    # Add the axis labels

# 2. Table of cell n, means, and variances
mean.var %>%
  flextable() %>%
  add_header_lines(values = "Mean / Variance by Method") %>%
  theme_box()


#########################################
# Code of SECTION 6.3.1 ADA calculation #
#########################################
# Calculating Dispersion ----------------------------------------------------
# Absolute Deviation from the Average (ADA)
Solder$ADA<-compute.group.dispersion.ADA(fx = push~method
                                         ,data = Solder)


#################################################
# Code of SECTION 6.3.2 ADM, ADMn-1 calculation #
#################################################
# Absolute Deviation from the Median (ADM)
Solder$ADM<-compute.group.dispersion.ADM(fx = push~method
                                         ,data = Solder)

# Absolute Deviation from the Median, n-1 (ADMn-1)
Solder$ADMn1<-compute.group.dispersion.ADMn1(fx = push~method
                                         ,data = Solder)

View(Solder)

# Note that since the results of the dispersion.ADMn1()
# function is a vector with one missing value due to 
# the discarded value, you must use the na.rm=TRUE 
# argument when you operate on the ADMn1 dispersion 
# values.


#########################################################################
# Code of SECTION 6.4 ANOVA machine to test dispersion using ADA, ADMn-1 #
#########################################################################
# ANOVA for Dispersion - ADA ----------------------------------------------
solderADA.aov<-aov(formula = ADA~method, data = Solder)
(sourcetableADA.aov <- summary(solderADA.aov))

# ANOVA for Dispersion - ADmn1 ----------------------------------------------
solderADMn1.aov<-aov(formula = ADMn1~method, data = Solder)
(sourcetableADAMn1.aov <- summary(solderADMn1.aov))

# 1. Table of ADA means by group
(ada.means.var <- summary.impl(fx = ADA ~ method, 
                                 data = Solder, 
                                 stat.n = TRUE,
                                 stat.mean = TRUE, 
                                 stat.var = TRUE))

# Table of Means and Variance of ADA
ADA.means.var %>%
  flextable() %>%
  add_header_lines(values = "ADA Mean / Variance by Method") %>%
  theme_box()
  
# 2. Line plot 
plot(ada.means.var$mean, xaxt="n", type = "o", lty = 1, pch = 19 
     , cex = 1.3, lwd= 1.7, col="blue" 
     , xlab = "Soldering Method" , ylab = "Mean ADA Values"
     , main = "Mean ADA by Method")
axis(1, at=1:4, labels=group.labels)

# Post Hoc Analysis for Means ---------------------------------------------


#########################################################################
# Code of SECTION 7.3 Tukey HSD for Equal Variances (Analysis for mean) #
#########################################################################
# Tukey HSD for Equal Variances -------------------------------------------
solder.aov<-aov(formula = push~method, data = Solder)
(tukey.out<-ro(TukeyHSD(solder.aov),4))
plot(tukey.out, las=2, cex.axis=0.5)

# Tukey HSD in lolcat -----------------------------------------------------
# To conduct the post hoc analysis, pull the
# following from the ANOVA source table
(anova.out<-sourcetable.aov[[1]])
  # Mean Square of the Error Term
  (MSE<-anova.out$`Mean Sq`[2])
  # Degrees of Freedom of the Error Term
  (dfe<-anova.out$Df[2])
  # Group / Factor level labels
  (so <- summary.continuous(fx = push ~ method, data = Solder))
  so$method
  # Sample Size (n)
  so$n
  # Means by Group / Factor level
  so$mean

tuk.out <- contrasts.tukey.kgroups.simple(group.label = so$method
, group.mean = so$mean
, group.sample.size = so$n
, conf.level.familywise = .95
, n.means = 4
, mean.squared.error = MSE
, df.mean.squared.error = dfe)

round.object(tuk.out$matrix.p.value)
tuk.out$matrix.decision


################################################################################
# Code of SECTION 7.4 Games & Howell for Unequal Variances (Analysis for mean) #
################################################################################
# Games & Howell for Unequal Variances -------------------------------------------

# This is the correct analysis of the Solder means because there are unequal 
# variances in the groups. The function call is very similar to that of Tukey 
# from above. Since we saved the summary output we have all of the elements
# that we need to do the tests, as you see next:  

str(so)
so                      

# Games and Howell {lolcat}  
gh.out <- contrasts.games.howell.kgroups.simple(group.label = so$method
                                                , group.mean = so$mean
                                                , group.variance = so$var
                                                , group.sample.size = so$n)

str(gh.out)
gh.pvals<-data.frame(ro(gh.out$matrix.p.value,4))
gh.pvals$Method<-rownames(gh.pvals)
gh.pvals<-gh.pvals[c(5,1,2,3,4)]

gh.decision<-data.frame(gh.out$matrix.decision)
gh.decision$Method<-rownames(gh.decision)
gh.decision<-gh.decision[c(5,1,2,3,4)]

gh.pvals %>%
  flextable() %>%
  add_header_lines(values = "p values for Means") %>%
  theme_box()

gh.decision %>%
  flextable() %>%
  add_header_lines(values = "Decision Matrix") %>%
  theme_box()



##########################################################################
# Code of SECTION 8.2 Tukey HSD using ADA (Analysis for dispersion)      #
#                     No sample code for using Games & Howell/ADM/ADMn-1 #
##########################################################################
# Tukey HSD for Dispersion
so.ada<-summary.continuous(ADA~method, data = Solder)
(sourcetableADA.aov <- summary(solderADA.aov))
(ADA.out<-sourcetable.ADA.aov[[1]])
(MSE.ada<-ADA.out$`Mean Sq`[2])
(dfe.ada<-ADA.out$Df[2])

tuk.ada.out <- contrasts.tukey.kgroups.simple(group.label = so.ada$method
                                                ,group.mean = so.ada$mean
                                                ,group.sample.size = so.ada$n
                                                ,conf.level.familywise = 0.95
                                                ,n.means = 4
                                                ,mean.squared.error = MSE.ada
                                                ,df.mean.squared.error = dfe.ada)

tuk.ada.pvals<-data.frame(ro(tuk.ada.out$matrix.p.value,4))
tuk.ada.pvals$Method<-rownames(tuk.ada.pvals)
tuk.ada.pvals<-tuk.ada.pvals[c(5,1,2,3,4)]

tuk.ada.decision<-data.frame(tuk.ada.out$matrix.decision)
tuk.ada.decision$Method<-rownames(tuk.ada.decision)
tuk.ada.decision<-tuk.ada.decision[c(5,1,2,3,4)]

tuk.ada.pvals %>%
  flextable() %>%
  add_header_lines(values = "p values for ADA Means") %>%
  theme_box()

tuk.ada.decision %>%
  flextable() %>%
  add_header_lines(values = "ADA Decision Matrix") %>%
  theme_box()
```

# 9. Diagnostic and Analytical Visualization Strategies

## 9.1 Grouped Distribution Analysis

Visualizing the distribution of your target variable across categorical groups is the crucial first step in any ANOVA pipeline. Relying solely on omnibus test statistics without understanding the underlying shape of your data can mask severe assumption violations, such as extreme skewness or multi-modality.

### 9.1.1 Comparative multi-histogram plotting with process.group.plot()
To assess the normality and central tendency of each group individually, we utilize comparative multi-histograms. In R, the `process.group.plot()` function from the `lolcat` package streamlines this by automatically generating histograms for the continuous target variable segmented by each level of the categorical factor. 

### 9.1.2 Evaluating location and dispersion on uniform axes
When visually inspecting multiple distributions, it is imperative that the coordinate systems (axes) are identical across all plots. If R automatically scales the $x$-axis or $y$-axis independently for each group based on its local minimum and maximum, visual comparisons of variance (dispersion) and mean shifts (location) become highly misleading. Uniform axes allow for an immediate visual diagnostic of homoscedasticity.

> **Tutor Insight:** Before you even calculate $MS_W$ or run Levene's test, your eyes can often detect severe heteroscedasticity. If one group's histogram looks like a sharp, narrow spike and another looks like a wide, flat pancake on the exact same axis scale, you already know you will likely need Welch's ANOVA. Visual diagnostics prevent you from blindly trusting algorithmic outputs.

## 9.2 Inferential & Trend Plots

### 9.2.1 Exploratory boxplot construction
Boxplots (or box-and-whisker plots) offer a non-parametric summary of group differences. They explicitly graph the median, the interquartile range (IQR), and theoretical outliers. Comparing the heights of the boxes (the IQRs) provides another rapid diagnostic for equal variances. Outliers identified here must be investigated, as standard $F$-tests are highly sensitive to extreme values pulling the group mean.

### 9.2.2 Parametric mean plots with confidence intervals using RCompanion and ggplot2
While boxplots display the median, ANOVA explicitly tests the variance of the *means*. Therefore, plotting the group means alongside their respective Confidence Intervals (typically $95\%$ CIs) provides a direct visual representation of the inferential test. Using `ggplot2` alongside statistical summary functions (or packages like `rcompanion`), we can plot the point estimate for $\bar{X_i}$ and extend error bars representing $\pm t_{\alpha/2} \frac{s_i}{\sqrt{n_i}}$. Overlapping confidence intervals suggest a lack of statistical significance between those specific groups.

### 9.2.3 Custom connected line plots for group mean profiles
Connecting the point estimates of group means with a line creates a profile plot. While technically discrete categories do not imply a continuous progression, connecting the means helps the human eye rapidly process trends, directional shifts, and the overall magnitude of the effect. 

> **Deep Dive:** Connected mean plots become absolutely essential when transitioning from One-Way ANOVA to Two-Way ANOVA. The geometry of the connected lines across groups allows you to instantly diagnose interaction effects. If the lines representing a secondary factor are parallel, there is no interaction; if they cross or diverge, a significant interaction effect is likely present.
      
```R
# Startup Code ------------------------------------------------------------
require(lolcat)          
require(car)
require(rcompanion)
require(ggplot2)
options(scipen=99,digits = 10)
nqtr <- function(x,d){noquote(t(round.object(x, d)))}
ro <- round.object

# Import Data File --------------------------------------------------------
Solder <- read.delim("G:/My Drive/Coursera/Course 3 -  Methods for Quality Improvement - Measurement Systems Analysis/Module 1 One Way ANOVA/Solder.dat")
View(Solder)
str(Solder)

# Specify Factors with labels -------------------------------------------
group.labels<-c("New1","New2","New3","Current")
Solder$method<-factor(Solder$method, labels = group.labels)
str(Solder)

# Histograms --------------------------------------------------------------
process.group.plot(fx = push ~ method, data = Solder)
dev.off()

# Boxplots ----------------------------------------------------------------
boxplot(push ~ method,data=Solder, 
        xlab="Soldering Method", 
        ylab="Criterion Measure Means", 
        main="Push Force Means By Soldering Method", 
        col="red")   


# Means Plots (rcompanion) ------------------------------------------------
(sum.out<-groupwiseMean(formula = push~method, 
                        data = Solder, 
                        conf = 0.95, 
                        digits = 4))


# Create Means Plot (ggplot2) ---------------------------------------------
solder.plot<-qplot(x  = method,y    = Mean, data = sum.out
                   ,xlab = "Push Force Means By Soldering Method") +

    geom_errorbar(aes(ymin  = Trad.lower,
                    ymax  = Trad.upper,
                    width = 0.5)) 

# Create with different background themes
solder.plot + theme_bw()


# Line Plot ---------------------------------------------------------------
plot(so$mean, xaxt="n", type = "o", lty = 1, pch = 19 
     , cex = 1.1, lwd= 1.7, col="blue" 
     , xlab = "Soldering Method" , ylab = "Mean Values"
     , main = "Mean by Method")
axis(1, at=1:4, labels=group.labels)

```

# 10. End-to-End One-Way ANOVA Workflow

The complete One-Way ANOVA pipeline involves a sequential testing process that validates assumptions before executing the appropriate mean-comparison tests. By consolidating the data preparation, normality, dispersion, and means testing phases, we create a robust, programmatic decision matrix.

> **Deep Dive:** Constructing this workflow as a conditional pipeline is essential for automated reporting and industrial data science. Real-world data rarely meets the strict assumptions of classical Fisher ANOVA (homoscedasticity). By programmatically routing data to Welch's ANOVA and Games-Howell post-hoc tests when variances differ, you prevent Type I error inflation and ensure statistical rigor at scale.


```
FUNCTION Execute_ANOVA_Pipeline(data, group_col, value_col, alpha=0.05):

    // Phase 1: Preparation & Normality
    Convert group_col to Factor
    Compute Descriptive Statistics (N, Mean, Variance per group)
    
    Fit linear model (value_col ~ group_col)
    Extract Residuals
    normality_p_val = Shapiro_Wilk_Test(Residuals)
    
    IF normality_p_val < alpha AND min(group_N) < 15:
        PRINT "Assumption of Normality violated. Consider non-parametric test."
        RETURN
        
    // Phase 2: Dispersion (Homogeneity of Variance)
    dispersion_p_val = Levene_Test(data, group_col, value_col) // Or ADA/ADMn-1
    
    IF dispersion_p_val < alpha:
        homoscedastic = FALSE
        EXECUTE Dispersion_Post_Hoc(data) // Identify which variances differ
    ELSE:
        homoscedastic = TRUE
        
    // Phase 3: Means Testing & Post-Hoc
    IF homoscedastic == TRUE:
        means_p_val = Fisher_ANOVA(data, group_col, value_col)
        IF means_p_val < alpha:
            EXECUTE Tukey_HSD_Post_Hoc(data)
    ELSE:
        means_p_val = Welch_ANOVA(data, group_col, value_col)
        IF means_p_val < alpha:
            EXECUTE Games_Howell_Post_Hoc(data)
            
    RETURN final_statistics
```

```mermaid
graph TD
    A[Start: One-Way ANOVA Pipeline] --> B[Data Import & Define Factors]
    B --> C[Phase 1: Normality Testing]
    C --> D{Are Residuals Normal?}
    
    D -- No --> E[Stop: Consider Non-Parametric Alternatives]
    D -- Yes --> F[Phase 2: Dispersion Testing]
    
    F --> G{Is Variance Equal? p > alpha}
    
    G -- Yes --> H[Phase 3a: Fisher ANOVA]
    H --> I{Is Mean Diff Significant?}
    I -- Yes --> J[Post-Hoc: Tukey HSD]
    I -- No --> K[Stop: No Significant Differences]
    
    G -- No --> L[Phase 3b: Welch ANOVA]
    L --> M{Is Mean Diff Significant?}
    M -- Yes --> N[Post-Hoc: Games-Howell]
    M -- No --> O[Stop: No Significant Differences]
    
    J --> P[Report Final Results]
    K --> P
    N --> P
    O --> P
```

# 11. Automating Reports with R Markdown

R Markdown provides an integrated environment to combine narrative text, executable R code, and dynamic output (such as plots and tables) into a single, reproducible document. This is highly effective for documenting statistical pipelines, such as the conditional One-Way ANOVA workflow, allowing for dynamic, automated report generation.

> **Deep Dive:** For industrial data science, reproducibility is non-negotiable. Using R Markdown ensures that your analytical narrative is tightly coupled with your execution code. If the underlying data changes, the entire report—including descriptive statistics, conditionally routed ANOVA results, and post-hoc visualizations—can be regenerated seamlessly without manual copy-pasting. This eliminates a major source of human error and significantly accelerates the deployment of data insights.

## 11.1 Document Structure and Configuration

An R Markdown document (`.Rmd`) fundamentally consists of three components: an optional YAML header, narrative text written in Markdown, and executable code chunks.

The YAML (YAML Ain't Markup Language) header dictates the metadata and the final rendering format of the document. It is positioned at the very top of the file and is enclosed by three dashes. (Note: While standard Markdown dividers are avoided in the body of our notes, they are strictly required syntax for the YAML header).

```yaml
---
title: "One-Way ANOVA Automated Report"
author: "Data Science Team"
date: "`r Sys.Date()`"
output:
  html_document:
    toc: true
    toc_float: true
  github_document: default
---
```

## 11.2 Code Chunk Execution Controls (`include`, `echo`, `eval`)

Code chunks are enclosed by three backticks and an engine specification (e.g., ` ```{r} `). R Markdown utilizes the `knitr` package to execute these chunks. The behavior of each chunk is precisely controlled via specific arguments passed within the curly braces.

*   **`eval`** (`TRUE`/`FALSE`): Determines whether the code within the chunk should be evaluated (executed). If set to `FALSE`, the code is displayed in the document but not run.
*   **`echo`** (`TRUE`/`FALSE`): Determines whether the raw source code is displayed in the final output document. Setting `echo = FALSE` is useful for generating clean, professional reports for non-technical stakeholders where only the resulting plots and tables are desired.
*   **`include`** (`TRUE`/`FALSE`): If set to `FALSE`, the code is executed (assuming `eval = TRUE`), but neither the code nor its output (including plots, warnings, and messages) are included in the final document. This is ideal for background setup tasks, such as loading libraries or importing data.
*   **`warning`** and **`message`** (`TRUE`/`FALSE`): Suppresses warnings and messages generated by R packages during execution, ensuring the final report remains clean of console clutter.

Example of a setup chunk for data ingestion:

```r
```{r setup, include=FALSE, warning=FALSE, message=FALSE}
library(tidyverse)
library(car)
# Data ingestion logic here
```
```

## 11.3 Generating and Rendering the Final Document

The process of converting the `.Rmd` file into its final format (HTML, PDF, or Word) is called "knitting." 

When the compile command is triggered, R Markdown feeds the document to `knitr`, which executes all active code chunks and embeds their outputs (text, tables, plots) back into a temporary Markdown (`.md`) file. This temporary file is then processed by Pandoc, a universal document converter, which translates the Markdown syntax into the final output format defined in the YAML header.

For rendering programmatically via an R script or console, the `rmarkdown` package provides the `render()` function:

```r
# Programmatic rendering command
rmarkdown::render("anova_analysis.Rmd", output_format = "html_document")
```