## 1. Foundations of Bivariate Relationship Measures

### 1.1 Data Measurement Scales
Before selecting a statistical metric to evaluate the relationship between two variables, the variables must be properly classified according to their measurement scale:
* **Nominal Scale**: Categorical data without intrinsic numerical ordering (e.g., machine operator ID, defect type).
* **Ordinal Scale**: Categorical data with a strict, meaningful sequential ranking but non-constant intervals between ranks (e.g., surface finish severity rating, process maturity stage).
* **Continuous (Interval/Ratio) Scale**: Numerical data with constant interval measurements and quantifiable scale distances (e.g., rivet height, paint thickness, viscosity, temperature).

### 1.2 Conceptual Differentiation: Correlation vs. Association
* **Correlation**: Quantifies the strength and direction of a linear or monotonic relationship between two continuous or ordinal variables.
* **Association**: Quantifies the dependence or pattern of co-occurrence between two nominal variables or between a nominal and a continuous variable.

> **Tutor Insight:**
> In Measurement Systems Analysis (MSA) and quality engineering, confusing correlation with association leads to incorrect statistical test selection. Continuous automated gauge data requires Pearson correlation, whereas visual inspector pass/fail classifications require nominal association metrics like Cramér's $V$.

### 1.3 The Bivariate Test Selection Matrix
When pairing variables of different measurement scales, the analysis defaults to the scale with the lower information content (a principle known as *Measurement Scale Downcasting*):

| Variable 1 Scale | Variable 2 Scale | Primary Test Statistic | Inferential Test |
| :--- | :--- | :--- | :--- |
| **Interval / Ratio** | **Interval / Ratio** | Pearson Correlation ($r$) | $t$-Test for $r$ / Fisher's $Z$-Test |
| **Interval / Ratio** | **Ordinal** | Spearman Rank Correlation ($r_s$) | $t$-Test for $r_s$ |
| **Ordinal** | **Ordinal** | Spearman Rank Correlation ($r_s$) | $t$-Test for $r_s$ |
| **Nominal (Binary)** | **Interval / Ratio** | Point-Biserial Correlation ($r_{pbi}$) | $t$-Test for $r_{pbi}$ |
| **Nominal** | **Nominal** | Pearson $\phi$, $C$, Cramér's $V$ | Chi-Square ($\chi^2$) Test |


## 2. Pearson Product-Moment Correlation Coefficient

### 2.1 Mathematical Formulation and Population Parameters
The Pearson Product-Moment Correlation Coefficient measures the strength and direction of a linear relationship between two continuous variables $X$ and $Y$.

* **Population Parameter**: $\rho_{xy}$
* **Sample Statistic**: $r_{xy}$

The sample statistic $r_{xy}$ is calculated as the covariance of $X$ and $Y$ normalized by the product of their individual standard deviations:

$$r_{xy} = \frac{\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^n (x_i - \bar{x})^2} \sqrt{\sum_{i=1}^n (y_i - \bar{y})^2}} = \frac{S_{xy}}{\sqrt{S_{xx} S_{yy}}}$$

Properties of $r_{xy}$:
* Bounded Domain: $-1 \le r_{xy} \le +1$.
* Direction: The sign indicates positive co-variation ($r > 0$) or inverse co-variation ($r < 0$).
* Independence: If $X$ and $Y$ are statistically independent, $\rho_{xy} = 0$ (the converse is not necessarily true for non-linear relationships).

### 2.2 Geometric Interpretation and Scatter Plot Analysis
* $r \approx +1$: Observations tightly cluster along a positively sloped line.
* $r \approx 0$: Scatter plot forms a circular or uniform cloud, or reveals a symmetrical non-linear relationship (e.g., quadratic).
* $r \approx -1$: Observations tightly cluster along a negatively sloped line.

### 2.3 Case Study 1: Rivet Height vs. Paint Thickness
A Six Sigma Black Belt investigated a riveting process assembling sprockets on chainsaw bars. An upward trend on the range chart suggested increased process variability in rivet protruding height ($Y$). The team hypothesized that variability in paint thickness ($X$) applied prior to riveting was driving rivet height variation.

* **Dataset**: `rivet.dat` ($n = 20$ paired observations).
* **Sample Correlation**: $r_{xy} = 0.6684$.
* **Interpretation**: A moderate-to-strong positive linear relationship exists between paint thickness and rivet protrusion height.




## 3. Hypothesis Testing and Inferential Statistics for Pearson $r$

### 3.1 The One-Sample $t$-Test for Independence ($H_0: \rho = 0$)
To test whether an observed sample correlation coefficient $r_{xy}$ represents a non-zero correlation in the population:

* **Null Hypothesis**: $H_0: \rho_{xy} = 0$ (No linear relationship)
* **Alternative Hypothesis**: $H_1: \rho_{xy} \neq 0$ (Two-sided alternative)

#### Underlying Assumptions
1. Pairs $(x_i, y_i)$ are randomly sampled and independent.
2. The joint distribution of $(X, Y)$ follows a bivariate normal distribution.
3. The relationship between $X$ and $Y$ is linear.

### 3.2 Mathematical Derivation of the $t$-Statistic for Pearson Correlation
Under $H_0: \rho_{xy} = 0$, the sampling distribution of $r$ follows a Student's $t$-distribution with $df = n - 2$ degrees of freedom.

$$
\begin{alignat*}{4}
&& t &= \frac{r_{xy} - \rho_{xy}}{SE(r_{xy})} && \text{General Studentized form} \\
&& &= \frac{r_{xy} - 0}{\sqrt{\frac{1 - r_{xy}^2}{n - 2}}} && \because \rho_{xy} = 0 \text{ under } H_0 \text{ and } SE(r) = \sqrt{\frac{1 - r^2}{n - 2}} \\
&& &= \frac{r_{xy} \sqrt{n - 2}}{\sqrt{1 - r_{xy}^2}} && \text{Algebraic simplification} \\
\end{alignat*}
$$

### 3.3 Coefficient of Determination ($R^2$) and Variance Decomposition
The coefficient of determination $R^2 = (r_{xy})^2$ measures the proportion of total variation in the response variable $Y$ that is explained by the linear relationship with $X$.

#### Practical Importance Guidelines for $R^2$
* **70% to 100%**: High statistical importance.
* **50% to 69%**: Moderate statistical importance.
* **25% to 49%**: Low statistical importance.
* **< 25%**: Statistically unimportant for practical process control.

> **Tutor Insight:**
> Large sample sizes ($n > 100$) frequently yield highly significant $p$-values ($p < 0.001$) even when $r$ is tiny (e.g., $r = 0.15$). However, $R^2 = 0.15^2 = 2.25\%$, meaning $97.75\%$ of the variation remains unexplained. Never rely solely on $p$-values; always evaluate $R^2$.

### 3.4 Fisher's $Z$-Transformation for Non-Zero Null Hypotheses ($H_0: \rho = \rho_0$)
When testing whether $\rho$ equals a non-zero target value $\rho_0$, the sampling distribution of $r$ becomes skewed. Fisher's $Z$-transformation converts $r$ into a normally distributed variable:

$$Z_r = \frac{1}{2} \ln\left(\frac{1 + r_{xy}}{1 - r_{xy}}\right) = \text{arctanh}(r_{xy})$$

Standard Error of $Z_r$:

$$SE(Z_r) = \frac{1}{\sqrt{n - 3}}$$

Test Statistic:

$$Z = \frac{Z_r - \mu_Z}{SE(Z_r)} = \frac{\frac{1}{2}\ln\left(\frac{1+r}{1-r}\right) - \frac{1}{2}\ln\left(\frac{1+\rho_0}{1-\rho_0}\right)}{\frac{1}{\sqrt{n - 3}}} \sim \mathcal{N}(0, 1)$$

```R
# Startup Code
require(lolcat)
require(car)
require(PerformanceAnalytics)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# Rivet Example -----------------------------------------------------------
Rivet <- read.delim("G:/My Drive/Coursera/Course 3 -  Methods for Quality Improvement - Measurement Systems Analysis/Module 1 Correlation and Association/Rivet.dat")
View(Rivet)

# Scatterplot example
plot(x = Rivet$paint, y = Rivet$rivet, pch = 19)
abline(lm(rivet~paint, data = Rivet), col = "blue") # lm = linear model

# Using companion to applied regression (car)
scatterplot(rivet~paint, Rivet)
scatterplotMatrix(Rivet)

# Pearson Product Moment Correlation Coefficient --------------------------
cor(Rivet)
cor(x = Rivet$paint, y = Rivet$rivet)

# t test for Correlation when rho = 0 -------------------------------------
# t test for Correlation (Correlation)
(cor.pearson<-cor.pearson.r.onesample.simple(sample.r = 0.30
                               ,sample.size = 70
                               ,null.hypothesis.rho = 0
                               ,alternative = "two.sided"
                               ,conf.level = 0.95))

# For use with a data file 
cor.pearson.r.onesample()

# Importance - r^2 --------------------------------------------------------
str(cor.pearson)
View(cor.pearson)
cor.pearson$estimate
cor.pearson$estimate[4]
(imp.pearson<-cor.pearson$estimate[4]*100)

# Fisher's Z F (Approximate Normal) Test for Correlation rho = rho0 -------
# Same as above, but rho > 0
n<-40
rho<-0.62
r<-0.75

cor.pearson.r.onesample.simple(sample.r = r
                               ,sample.size = n
                               ,null.hypothesis.rho = rho
                               ,alternative = "two.sided"
                               ,conf.level=0.95)

# Using Performance Analytics
chart.Correlation(Rivet)
```


### 3.5 Case Study 2: Cutting Tool Coolant Viscosity vs. Tool Wear
A plant manager investigated the correlation between coolant viscosity ($X$) and cutting tool wear ($Y$) across $n = 70$ randomly selected production periods.
* **Sample Results**: $r_{xy} = 0.30$.
* **Hypothesis Test**: $H_0: \rho = 0$ vs. $H_1: \rho \neq 0$.
* **Calculated $t$-statistic**: $t = \frac{0.30 \sqrt{70 - 2}}{\sqrt{1 - 0.30^2}} = \frac{0.30 \times 8.2462}{0.9539} = 2.593$.
* **Decision**: At $\alpha = 0.05$, $p$-value = 0.0116 < 0.05. Reject $H_0$.
* **Practical Evaluation**: $R^2 = 0.30^2 = 0.09$ (9%). Although statistically significant due to $n = 70$, viscosity explains only 9% of tool wear variance, representing low practical importance.


## 4. Spearman's Rank-Order Correlation Coefficient ($r_s$)

### 4.1 Non-Parametric Framework for Ordinal Variables
Spearman's rank correlation coefficient ($r_s$ or $\rho_s$) measures the monotonic relationship between two variables. It is the non-parametric equivalent of Pearson's $r$, applied when:
* Variables are measured on an ordinal scale.
* Continuous data violates bivariate normality or contains extreme outliers.
* The relationship is monotonic but non-linear.

### 4.2 Rank Transformation Algorithm and Tie Adjustments
1. Convert raw observations $(x_i, y_i)$ into integer ranks $R(x_i)$ and $R(y_i)$ from 1 to $n$.
2. **Handling Tied Observations**: When duplicate values exist, assign each tied value the average of the rank positions they occupy:

$$\text{Rank}_{\text{tie}} = \frac{\sum_{k=1}^m \text{Position}_k}{m}$$

### 4.3 Mathematical Derivation of Spearman's $r_s$
When there are no tied ranks (or very few), Pearson's formula applied to integer ranks simplifies directly through algebraic substitution.

$$
\begin{alignat*}{4}
&& r_s &= \frac{\sum_{i=1}^n (R_i - \bar{R})(S_i - \bar{S})}{\sqrt{\sum_{i=1}^n (R_i - \bar{R})^2 \sum_{i=1}^n (S_i - \bar{S})^2}} && \text{Pearson } r \text{ formula applied to ranks } R_i = R(x_i), S_i = R(y_i) \\
&& &= \frac{\sum_{i=1}^n (R_i - \bar{R})(S_i - \bar{S})}{\frac{n(n^2 - 1)}{12}} && \because \sum_{i=1}^n (R_i - \bar{R})^2 = \frac{n(n^2 - 1)}{12} \text{ for integer ranks} \\
&& &= \frac{\frac{n(n^2 - 1)}{6} - \sum_{i=1}^n d_i^2}{\frac{n(n^2 - 1)}{12}} && \text{Substitute rank difference } d_i = R_i - S_i \text{ into numerator} \\
&& &= 1 - \frac{6 \sum_{i=1}^n d_i^2}{n(n^2 - 1)} && \text{Algebraic reduction} \\
\end{alignat*}
$$


### 4.4 Hypothesis Testing for Monotonic Independence
To test $H_0: \rho_s = 0$ against $H_1: \rho_s \neq 0$:

$$t = \frac{r_s \sqrt{n - 2}}{\sqrt{1 - r_s^2}} \sim t_{n - 2}$$

### 4.5 Case Study 3: Surface Grinding Passes vs. Surface Cracks
An engineering manager evaluated whether the number of grinding finishing passes ($X$) relates to the number of post-grinding surface cracks ($Y$) detected by dye penetrant testing.
* **Dataset**: `spearmon.dat` ($n = 9$).
* **Observed Data**:
  * Passes ($X$): Contains duplicate values (e.g., multiple 3s receiving average rank 1.5).
  * Cracks ($Y$): Ranked from 1 to 9.
* **Spearman Correlation**: $r_s = 0.895$.
* **Test Results**: $p$-value = 0.001128 < 0.05.
* **Conclusion**: Reject $H_0$. A statistically significant, strong positive monotonic relationship exists between finishing passes and surface crack formation.

```R
# Startup Code
require(lolcat)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# Spearman's Rank Order Correlation rs ------------------------------------
Spearman <- read.delim("G:/My Drive/Coursera/Course 3 -  Methods for Quality Improvement - Measurement Systems Analysis/Module 1 Correlation and Association/Spearman.dat")
View(Spearman)

Spearman$Rank.Cracks<-rank(Spearman$Cracks
                           , ties.method = "average")

Spearman$Rank.Passes<-rank(Spearman$Passes
                           , ties.method = "average")

cor(Spearman$Cracks, Spearman$Passes, method = "spearman")
cor(Spearman$Rank.Cracks, Spearman$Rank.Passes)

#this lolcat call also test H_0:rho=0 vs H_1:rho<>0 
cor.spearman.rank(x1 = Spearman$Cracks
                  ,x2 = Spearman$Passes)

plot(Spearman$Passes, Spearman$Cracks, pch=19) 
abline(lm(Spearman$Cracks ~ Spearman$Passes), col = "blue" , lwd = 1.5, lty = 1)
```

## 5. Point-Biserial Correlation ($r_{pbi}$) for One Continuous and One Binary Nominal Variable

### 5.1 Theoretical Framework and Underlying Assumptions
When evaluating the relationship between a continuous response variable $Y$ and a naturally dichotomous (binary) nominal predictor variable $X \in \{0, 1\}$, the Pearson product-moment framework reduces to the **Point-Biserial Correlation Coefficient ($r_{pbi}$)**.

#### Underlying Statistical Assumptions
* **Dichotomy Structure**: Variable $X$ represents a true, non-arbitrary dichotomy (e.g., Line 1 vs. Line 2, Pass vs. Fail).
* **Normality within Groups**: The continuous variable $Y$ is normally distributed within each of the two sub-populations defined by the levels of $X$.
* **Homoscedasticity**: The variances of $Y$ within each level of $X$ are equal ($\sigma_0^2 = \sigma_1^2 = \sigma^2$).
* **Independence**: Observations within and across levels are mutually independent.

### 5.2 Mathematical Formulation and Equivalence to Independent $t$-Test
Let $n_0$ and $n_1$ denote the sample sizes for group 0 and group 1 respectively, with total sample size $n = n_0 + n_1$. Let $\bar{Y}_0$ and $\bar{Y}_1$ be the respective sample means of the continuous variable, $s_y$ be the sample standard deviation across all $n$ observations, and $p = \frac{n_1}{n}$ and $q = 1 - p = \frac{n_0}{n}$ represent group proportions.

The point-biserial correlation coefficient is expressed as:

$$r_{pbi} = \frac{\bar{Y}_1 - \bar{Y}_0}{s_y} \sqrt{\frac{n_1 n_0}{n(n - 1)}}$$

#### Mathematical Derivation: $t$-Statistic Transformation
Testing $H_0: \rho_{pbi} = 0$ using the Student's $t$-test yields identical statistical inference to a two-sample pooled independent $t$-test comparing $\mu_1$ and $\mu_0$.

$$
\begin{alignat*}{4}
&& t &= \frac{r_{pbi} \sqrt{n - 2}}{\sqrt{1 - r_{pbi}^2}} && \text{Studentized form with } df = n - 2 \\
&& t^2 (1 - r_{pbi}^2) &= r_{pbi}^2 (n - 2) && \text{Square both sides and clear denominator} \\
&& t^2 - t^2 r_{pbi}^2 &= n r_{pbi}^2 - 2 r_{pbi}^2 && \text{Expand terms} \\
&& t^2 &= r_{pbi}^2 (n - 2 + t^2) && \text{Isolate } r_{pbi}^2 \text{ terms on RHS} \\
&& r_{pbi}^2 &= \frac{t^2}{t^2 + df} && \text{Algebraic isolation of } r_{pbi}^2 \text{ where } df = n - 2 \\
\end{alignat*}
$$

> **Tutor Insight:**
> The point-biserial correlation $r_{pbi}$ and the two-sample independent $t$-test are mathematically isomorphic. While the $t$-test measures the absolute difference in group means ($\bar{Y_1} - \bar{Y_0}$), $r_{pbi}$ standardizes this mean difference onto a bounded $[-1, +1]$ scale, providing an explicit measure of effect size and strength of relationship.


### 5.3 Case Study: Polymer Sheet Thickness vs. Production Line
A quality engineer manufacturing polymer sheets evaluated whether end-of-line sheet thickness ($Y$, continuous) depended on the manufacturing line ($X$, binary: Line 1 vs. Line 2).

* **Dataset**: `PolyThk.dat` ($\alpha = 0.10$).
* **Normality Verification**: Shapiro-Wilk and Anderson-Darling tests performed within each line condition confirmed $p > 0.10$, satisfying continuous normality assumptions.
* **Point Estimate**: $r_{pbi} = -0.517$.
* **Hypothesis Test Decision**: $p$-value $< 0.10$. Reject $H_0$. End-of-line sheet thickness on Line 1 is significantly higher than on Line 2.

```R
# Startup Code
require(lolcat)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# Point Biserial Correlation between Continuous and Nominal ---------------
PolyThk <- read.delim("G:/My Drive/Coursera/Course 3 -  Methods for Quality Improvement - Measurement Systems Analysis/Module 1 Correlation and Association/PolyThk.dat")
View(PolyThk)

# Test for normality within each dichotomous variable
ro(summary.continuous(EOLThick~Line, PolyThk),4)

# Correlation Coefficient, rpbi
cor.point.biserial(discrete_var = PolyThk$Line
                   ,continuous_var = PolyThk$EOLThick
                   ,conf.level = 0.90, ordered = TRUE)

# "ordered = TRUE" is needed to get a signed correlation 
# coefficient for the point-biserial correlation by 
# forcing the routine to order the values of the 
# dichotomous variable.

plot(PolyThk$Line, PolyThk$EOLThick)
abline(lm(PolyThk$EOLThick ~ PolyThk$Line), col = "purple", lwd = 2, lty = 1)

t.test.twosample.independent.fx(fx = EOLThick~Line
                                ,data = PolyThk)
```

## 6. Measures of Association for Two Nominal Variables

### 6.1 Contingency Tables and Structural Data Representations
When both variables $X$ and $Y$ are categorical and nominal, relationships are evaluated using a cross-tabulation table (contingency table) of dimensions $r \times c$, where $r$ is the number of rows and $c$ is the number of columns.

#### Data Formatting Architectures in R
* **Matrix / Cross-Tabulation Format**: Direct $r \times c$ matrix of observed cell counts.
* **Frequency Format**: Tidy data frame with $r \times c$ rows containing categorical factor columns $X$, $Y$, and a numeric column representing cell counts ($w$).
* **Individual / Unaggregated Format**: Raw observation-level data frame with $n$ rows, where each row represents a single observed unit.

### 6.2 The Pearson Chi-Square ($\chi^2$) Test of Independence
To test $H_0$: Variable $X$ and Variable $Y$ are independent, against $H_1$: $X$ and $Y$ are associated:

The expected cell frequency $E_{ij}$ under $H_0$ is calculated from the marginal row totals $R_i$, column totals $C_j$, and grand total $N$:

$$E_{ij} = \frac{R_i \cdot C_j}{N} = \frac{\left( \sum_{j=1}^c O_{ij} \right) \left( \sum_{i=1}^r O_{ij} \right)}{N}$$

The Chi-Square test statistic with $df = (r - 1)(c - 1)$ is formulated as:

$$\chi^2 = \sum_{i=1}^r \sum_{j=1}^c \frac{(O_{ij} - E_{ij})^2}{E_{ij}}$$

### 6.3 Association Metrics across Matrix Geometries

#### 6.3.1 Pearson's $\phi$ (Phi) Coefficient ($2 \times 2$ Matrices)
For a $2 \times 2$ contingency table, the strength of association is quantified by Pearson's $\phi$:

$$\phi = \sqrt{\frac{\chi^2}{N}}$$

Properties:
* Bounded domain: $0 \le \phi \le 1$.
* Equivalent to the absolute value of Pearson's $r$ applied to binary encoded $0/1$ variables.

#### 6.3.2 Pearson's Contingency Coefficient $C$ ($k \times k$ Square Matrices, $k > 2$)
For square tables where $r = c = k > 2$:

$$C = \sqrt{\frac{\chi^2}{\chi^2 + N}}$$

Properties:
* $C$ cannot achieve a maximum value of $1.0$. The theoretical upper bound for $C$ in a $k \times k$ table is $\sqrt{\frac{k - 1}{k}}$.

#### 6.3.3 Cramér's $V$ Statistic ($r \times c$ Rectangular Matrices)
For non-square or general $r \times c$ tables:

$$V = \sqrt{\frac{\chi^2}{N \cdot \min(r - 1, c - 1)}}$$

Properties:
* Bounded domain: $0 \le V \le 1$ regardless of table dimensions.
* Provides a standardized metric for comparing association across tables of varying dimensions.

### 6.4 Case Studies in Nominal Association

#### 6.4.1 Case Study 1 ($2 \times 2$ Table): Ingot Casting Defects vs. Filter Usage
A quality improvement team investigated whether ingot cracking ($Y$: $1 = \text{Cracked}, 2 = \text{Not Cracked}$) is associated with the presence of a casting process filter ($X$: $1 = \text{Filter In}, 2 = \text{Filter Out}$).

* **Dataset**: `casting.dat` ($n = 100$, $\alpha = 0.05$).
* **Calculated Test Statistics**:
  * $\chi^2 = 1.0092$ ($df = 1$).
  * Pearson's $\phi = 0.09$.
  * $p$-value $= 0.4014$.
* **Decision**: $p$-value $> 0.05$. Fail to reject $H_0$. There is no statistically significant association between filter presence and ingot cracking.

#### 6.4.2 Case Study 2 ($3 \times 4$ Rectangular Table): Customer Segment vs. Defect Categories
A defect monitoring study evaluated customer complaint records categorized by customer type ($r = 3$: Automotive, Appliance, Internal) and defect category ($c = 4$: Blister, Crack, Pit, Scratch).

* **Matrix Dimensions**: $3 \times 4$ ($df = (3-1)(4-1) = 6$).
* **Metric Applied**: Cramér's $V$ (since $r \neq c$).
* **Decision**: $p$-value $< 0.05$. Reject $H_0$. A statistically significant association exists between customer segment type and reported defect category.

> **Tutor Insight:**
> Chi-Square tests are sensitive to sample size $N$. When $N$ is large, small non-functional differences yield significant $p$-values. Reporting effect-size statistics ($\phi$, $C$, or $V$) is essential to evaluate whether the detected association has practical quality engineering significance.

```R
# Startup Code
require(lolcat)
ro<-round.object
nqtr<-function(x,d){noquote(t(round.object(x, d)))}
options(scipen=999)

# Association for Nominal Data --------------------------------------------
# Contingency Table Format
(tbl.fmt <- matrix(c(2,1,2,1,2,3),nrow=2, ncol=3, byrow=TRUE,
                   dimnames=list(c("J1","J2"), c("K1", "K2", "K3"))))

# output(tbl.fmt)
#   K1 K2 K3
#J1  2  1  2
#J2  1  2  3

# Frequency Format
(J <- c(1,1,1,2,2,2))
(K <- c(1,2,3,1,2,3))
(freq <- c(2,1,2,1,2,3))
(freq.fmt <-data.frame(J,K,freq))

# output(freq.fmt)
#  J K freq
#1 1 1    2
#2 1 2    1
#3 1 3    2
#4 2 1    1
#5 2 2    2
#6 2 3    3



# Freq format to cross tabulation
(tbl.from.freq <- transform.individual.format.to.xt(x_row = freq.fmt$J
                                                    ,x_col = freq.fmt$K
                                                    ,weight = freq.fmt$freq
                                                    ,x_row_name ="J"
                                                    ,x_col_name ="K"))
# output(tbl.from.freq)
#   K
#J   1 2 3
#  1 2 1 2
#  2 1 2 3

(xtabs.from.freq<-xtabs(freq~J+K, freq.fmt))

# output(xtabs.from.freq), same as lolcat transform.individual.format.to.xt
#   K
#J   1 2 3
#  1 2 1 2
#  2 1 2 3



# Individual Format
(J <- c(1,1,1,1,1,2,2,2,2,2,2)) 
(K <- c(1,1,2,3,3,1,2,2,3,3,3)) 
(ind.fmt <- data.frame(J, K))

# output (ind.fmt)
#  J K
#1 1 1
#2 1 2
#3 1 3
#4 2 1
#5 2 2
#6 2 3

# Individual format to cross tabulation
(tbl.from.indv <- transform.individual.format.to.xt(x_row = ind.fmt$J
                                  ,x_col = ind.fmt$K
                                  ,x_row_name ="J"
                                  ,x_col_name ="K"))
#output(tbl.from.indv)
#   K
#J   1 2 3
#  1 1 1 1
#  2 1 1 1

(xtabs.from.indv<-xtabs(~J+K, ind.fmt))


#output(xtabs.from.indv) same as that of tbl.from.indv
#   K
#J   1 2 3
#  1 1 1 1
#  2 1 1 1

# Other available transformations
transform.xt.to.independent.format()
transform.xt.to.individual.format()

# Casting.dat Example
Casting <- read.delim("G:/My Drive/Coursera/Course 3 -  Methods for Quality Improvement - Measurement Systems Analysis/Module 1 Correlation and Association/Casting.dat")
View(Casting)


# Converts from Freq format to Table
castxt<-transform.independent.format.to.xt(x_row = Casting$Filter
                                           ,x_col = Casting$Cracked
                                           ,weight = Casting$Count
                                           ,x_row_name = "Filter"
                                           ,x_col_name = "Cracked")
castxt

(cast.out<-chisq.test(castxt, correct = F))
cast.out$observed
cast.out$expected

# Conduct test (Pearson Phi, Cramer's V)
cor.pearson.phi(castxt)
cor.cramer.v(castxt)

# Contingency Table Example
# 3 by 4 table 
(vec.cus.def <- c(25, 20, 4, 6, 10, 7, 12, 10, 41, 33, 25, 13))
(cust.def <- matrix(vec.cus.def, ncol = 4
                    ,dimnames = list(c("Automotive", "Appliance", "Internal"),c("Blister", "Crack", "Pit", "Scratch"))))

cor.cramer.v(cust.def)
```


```mermaid
graph TD
    A[Bivariate Pair Input: X, Y] --> B{What are the measurement scales of X and Y?}
    
    %% Branch 1: Both Continuous
    B -- Both Continuous --> C{Check Normality & Linearity}
    C -- Assumptions Met --> D[Pearson Correlation Coefficient r]
    C -- Assumptions Violated --> E[Spearman Rank Correlation r_s]
    
    D --> K{Test Hypothesis}
    K -- H_0: rho = 0 --> L[One-Sample t-Test for r]
    K -- H_0: rho = non-zero rho_0 --> M[Fisher Z-Transformation Test]
    
    %% Branch 2: Ordinal Pathways (Both Ordinal OR Continuous + Ordinal)
    B -- Both Ordinal OR<br>One Continuous & One Ordinal --> E
    E --> N[One-Sample t-Test for Spearman r_s]
    
    %% Branch 3: Continuous + Binary Nominal
    B -- One Continuous &<br>One Binary Nominal --> H[Point-Biserial Correlation r_pbi]
    H --> O[Validate Normality per Dichotomy Group]
    O --> P[Compute t-test for r_pbi Significance]
    
    %% Branch 4: Nominal Pairs or Ordinal + Nominal
    B -- Both Nominal OR<br>One Ordinal & One Nominal --> I[Downcast to Nominal Scale]
    I --> Q[Construct Cross-Tabulation Matrix r x c]
    Q --> R[Compute Expected Frequencies E_ij & Chi-Square Statistic]
    R --> S{Determine Matrix Dimensions}
    S -- 2 x 2 Table --> T[Pearson Phi Coefficient]
    S -- k x k Square Table k > 2 --> U[Pearson Contingency Coefficient C]
    S -- r x c Rectangular Table --> V[Cramer's V Statistic]
```
