# 1. Concordance: More Than Two Categories

Concordance measures the degree of agreement between multiple appraisers evaluating the exact same set of items. When expanding beyond simple binary outcomes (e.g., Pass/Fail) to multiple specific categories, assessing concordance becomes mathematically and analytically more complex.

## 1.1. Multi-Category Contingency Tables

To evaluate agreement across more than two categories (e.g., defect types such as Chunky, Streak, Light, and Acceptable), we construct a $k \times k$ contingency table, where $k$ is the number of categories.

*   **Diagonal Elements:** Represent instances of perfect agreement between appraisers.
*   **Off-Diagonal Elements:** Represent disagreements. The specific cell position indicates the exact nature of the misclassification.

> **Tutor Insight:** The standard Cohen's Kappa ($\kappa$) statistic is calculated for the entire $k \times k$ table. It evaluates overall agreement across all categories simultaneously, penalizing for agreements that could occur purely by random chance.

> $$
> \kappa = \frac{p_o - p_e}{1 - p_e}
> $$

> Where $p_o$ is the observed proportional agreement and $p_e$ is the probability of random agreement.

## 1.2. Collapsing Categories (Acceptable vs. Unacceptable)

In many industrial data science and clinical settings, the most critical decision is binary. Before analyzing multi-category agreement, it is standard practice to collapse specific defect categories (e.g., Chunky, Streak, Light) into a single "Unacceptable" category.

*   **Primary Objective:** Establish if the measurement system can reliably differentiate between "Good" (Acceptable) and "Bad" (Unacceptable).
*   **Secondary Objective:** Only if this baseline binary concordance is high do we investigate if appraisers can distinguish between specific *types* of defects.

> **Deep Dive:** If appraisers cannot reliably agree on the fundamental Acceptable vs. Unacceptable boundary, the measurement system fails its most critical function. High agreement on specific defect classifications is irrelevant if the foundational binary classification is flawed.

# 2. Post Hoc Analysis

When a multi-category measurement system exhibits a low overall concordance, we must conduct a post hoc analysis to pinpoint the specific categories causing the confusion. Rather than relying on the overall $\kappa$ metric, we isolate categories using a One-vs-All (or One-vs-Rest) methodology.

## 2.1. Isolating Specific Disagreement Sources (One vs. All)

To determine which specific defect classification (e.g., Chunky vs. Streak) is driving the disagreement, we systematically collapse the $k \times k$ contingency table into $k$ separate $2 \times 2$ binary tables. 

For any specific category of interest $C_1$, we restructure the frequencies $n_{ij}$ (where $i$ is Appraiser 1's choice and $j$ is Appraiser 2's choice) into a binary $2 \times 2$ matrix with cells $A$, $B$, $C$, and $D$:

$$
\begin{alignat*}{4}
&& A &= n_{11} && \text{Both appraisers selected } C_1 \\
&& B &= \sum_{j=2}^k n_{j1} && \text{Appraiser 2 selected } C_1\text{, Appraiser 1 selected other} \\
&& C &= \sum_{j=2}^k n_{1j} && \text{Appraiser 1 selected } C_1\text{, Appraiser 2 selected other} \\
&& D &= \sum_{i=2}^k \sum_{j=2}^k n_{ij} && \text{Both appraisers agreed it is not } C_1 \\
\end{alignat*}
$$

Once the $2 \times 2$ table is constructed for $C_1$, we calculate its individual Cohen's Kappa ($\kappa_1$). We repeat this process for all $k$ categories, generating a set of Kappa values $\{\kappa_1, \kappa_2, \dots, \kappa_k\}$.

*   **Interpretation:** The category that yields the lowest individual $\kappa$ value is the primary source of discordance within the measurement system. 
*   **Actionable Insight:** Identifying this category allows analysts to retrain appraisers on that specific defect's operational definition or improve the measurement tooling associated with it.

> **Tutor Insight:** This One-vs-All decomposition is a fundamental concept in data science, extending far beyond inter-rater reliability. You will see this exact same mathematical logic applied in machine learning when adapting binary classifiers (like Logistic Regression or Support Vector Machines) to handle multi-class target variables.

```mermaid
graph TB
    A[k x k Contingency Table] --> B(Extract Category 1 vs All)
    A --> C(Extract Category 2 vs All)
    A --> D(Extract Category k vs All)
    B --> E[2x2 Table: C1]
    C --> F[2x2 Table: C2]
    D --> G[2x2 Table: Ck]
    E --> H(Calculate Kappa 1)
    F --> I(Calculate Kappa 2)
    G --> J(Calculate Kappa k)
    H --> K{Identify Lowest Kappa}
    I --> K
    J --> K
    K --> L[Target for Retraining or Tooling Improvement]
```

# 3. Internal Consistency: More Than Two Categories

In the context of multi-category measurement systems, internal consistency evaluates the repeatability (intra-rater reliability) of a single appraiser. It determines whether an appraiser's misclassifications across multiple blinded trials of the exact same parts are random, or if they exhibit a systematic bias (e.g., fatigue or shifting criteria over time).

## 3.1. Multi-Trial Contingency Tables

To evaluate internal consistency across more than two categories, we construct a $k \times k$ contingency table comparing the same appraiser's decisions across two different trials (e.g., Trial 1 vs. Trial 2).

*   **Diagonal Elements:** Represent instances where the appraiser agreed with themselves across both trials.
*   **Off-Diagonal Elements:** Represent intra-rater disagreements.

## 3.2. Bowker's Test of Symmetry and R Implementation

For binary outcomes, McNemar's test is used to evaluate marginal homogeneity. For a $k \times k$ table where $k > 2$, we utilize **Bowker's Test of Symmetry**. 

This test assesses the null hypothesis that the probability of the appraiser choosing category $i$ in Trial 1 and category $j$ in Trial 2 is equal to the reverse scenario:

$$
H_0: p_{ij} = p_{ji} \quad \text{for all } i \neq j
$$

The test statistic is calculated as:

$$
\begin{alignat*}{4}
&& \chi^2_S &= \sum_{i < j} \frac{(n_{ij} - n_{ji})^2}{n_{ij} + n_{ji}} && \text{Sum over all pairs where } i < j \\
\end{alignat*}
$$

This test statistic follows a Chi-square distribution with $\frac{k(k-1)}{2}$ degrees of freedom.

**Implementation in R:**
Base R's standard `mcnemar.test()` function throws an error when attempting to evaluate symmetry on a table larger than $2 \times 2$. To correctly calculate Bowker's Test, the `msa.nominal.internalconsistency()` of **`lolcat`** R package is utilized. 

*   **Non-significant p-value ($p \ge \alpha$):** Fails to reject $H_0$. The off-diagonal errors are symmetric, indicating random human error. The appraiser has internal consistency.
*   **Significant p-value ($p < \alpha$):** Rejects $H_0$. Indicates asymmetry. The appraiser is systematically changing their classification criteria between trials.

> **Tutor Insight:** A significant result in Bowker's test for a single appraiser is a major red flag in industrial quality control. It often indicates that the appraiser is experiencing fatigue, that the operational definition of the defects is too ambiguous, or that environmental factors (like lighting) changed between trials, causing a directional shift in how they perceive defects.


# 4. Validity: Agreement with a Standard

While concordance evaluates precision (agreement among appraisers) and internal consistency evaluates repeatability (agreement across trials), validity measures absolute accuracy. It evaluates how reliably individual appraisers or the overall measurement system correctly classify items compared to a known reference standard ("Master" or "Ground Truth").

## 4.1. Assessing Accuracy Against a Reference Standard

In a validity assessment, each item evaluated by an appraiser has a pre-determined ground-truth classification. For a $k$-category measurement system, we construct a $k \times k$ contingency table with:
*   **Rows:** Appraiser Classifications
*   **Columns:** Standard / Reference Classifications

Unlike inter-rater concordance where both dimensions represent fallible human judgment, the column dimension represents the ground truth. Disagreements in off-diagonal cells represent true misclassification errors rather than mere inter-rater variance.

## 4.2. Validity Metrics and Light's G Statistic

To measure overall validity across $m$ different appraisers as a system, each evaluating parts against a **single, authoritative reference standard** (established by a subject matter expert or Master Sample Set), we compute individual Cohen's Kappa values between each appraiser and the standard.

Light's $G$ statistic ($\kappa_{Validity}$) is the arithmetic mean of these individual Kappa values:

$$
\begin{alignat*}{4}
&&\kappa_{Validity} &= \frac{1}{m} \sum_{i=1}^{m} \kappa_{i,S} 
&& \text{Average Cohen's Kappa across } m \text{ appraisers against standard} \\
\end{alignat*}
$$

Where for each appraiser $i$:

$$
\begin{alignat*}{4}
&&\kappa_{i,S} &= \frac{p_{o,i} - p_{e,i}}{1 - p_{e,i}} 
&& \text{Individual appraiser-to-standard agreement, adjusted for chance} \\
\end{alignat*}
$$

> **Note on the Reference Standard:** The reference must use the same scale and 
> categories as the appraisers (Same Scale, Step 1). A flawed or ambiguous 
> reference standard will invalidate $\kappa_{Validity}$ entirely.

### Interpreting $\kappa_{Validity}$

| $\kappa_{Validity}$ | Assessment | Action Required |
| :--- | :--- | :--- |
| $\geq 0.90$ | **Excellent Validity** | System accurately reflects the standard. |
| $0.75$ to $0.89$ | **Acceptable Validity** | Monitor; minor retraining may help. |
| $0.60$ to $0.74$ | **Marginal Validity** | Investigate individual appraiser Kappas. |
| $< 0.60$ | **Poor Validity** | Mandatory retraining/recalibration. |

### Diagnosing Individual Appraiser Validity

For each appraiser $i$, compare $\kappa_{i,S}$ and $\kappa_{max,i,S}$:

| Condition | Diagnosis | Root Cause |
| :--- | :--- | :--- |
| $\kappa_{max,i} < 0.90$ | **Systematic Bias** | Appraiser is consistently harsher or more lenient than the standard. |
| $\kappa_{max,i} \geq 0.90$ but $\kappa_{i,S}$ is low | **Random Misclassification** | Appraiser is not biased but is inconsistent on specific items. |

### Testing G-Statistics using ```lolcat```

```lolcat``` provided a hypothesis function to test G-Statitiscs($\kappa_{validity}$) is 0 or not, if we cannot reject G-Statitiscs is zerof, ​which means the overall level of agreement for ​the system is above that due to chance and chance alone. 

```R
cor.light.g.onesample()
```


> **Tutor Insight:** A measurement system can exhibit high concordance and high 
> internal consistency while simultaneously exhibiting low validity. For instance, 
> if two inspectors consistently agree with each other and with themselves that a 
> specific defect is "Streak" when the master specification defines it as "Light", 
> the system is **precise but inaccurate**. Validity testing against a master 
> standard is the **only** method that detects team-wide systematic bias.

## 4.3. R Implementation and Hypothesis Testing

In R, validity analysis against a master standard for multi-category nominal data is executed using the `lolcat` package. The core function used to evaluate this is:

```R
msa.nominal.concordance()
```

This function accepts the appraisers' trial classifications alongside the master standard vector using t ```Standard``` parmeter. It returns individual appraiser validity statistics, overall system validity (Light's $G$ statistic, or $\kappa_{Validity}$), and performs a formal statistical hypothesis test for agreement.

### Hypothesis Testing for Validity

For both individual appraisers and the overall measurement system, the function calculates a $p$-value to test whether the observed agreement is statistically different from random guessing:

$$
\begin{alignat*}{4}
&& H_0 &: \kappa = 0 && \text{Agreement with the standard is entirely due to random chance} \\
&& H_a &: \kappa > 0 && \text{Agreement with the standard is significantly greater than chance} \\
\end{alignat*}
$$

### Interpreting the Results

When analyzing the function's output, you must evaluate both statistical significance and practical validity in a strict, two-step process:

1.  **Check for Statistical Significance ($p$-value):**
    *   If $p < \alpha$ (typically $0.05$), reject $H_0$. The appraiser's agreement with the master standard is statistically non-random.
    *   If $p \ge \alpha$, fail to reject $H_0$. The appraiser is effectively guessing blindly.
2.  **Check for Practical Validity ($\kappa$ statistic):**
    *   Statistical significance alone does not guarantee a good measurement system. The system is only considered practically valid and acceptable for industrial use if $\kappa_{Validity} \ge 0.75$.

> **Tutor Insight:** It is a common statistical pitfall to see a small $p$-value and immediately declare the system "valid." A $p$-value $< 0.05$ simply proves the appraisers are not making completely random guesses (e.g., they might have a statistically significant $\kappa = 0.30$). You must always verify the $p$-value first to ensure non-randomness, and then evaluate the actual point estimate ($\kappa$) against the $0.75$ benchmark to determine if the measurement system is accurate enough for production deployment.


# 5. Concordance: More Than Two Appraisers

When a measurement system involves more than two appraisers ($m > 2$), the complexity of measuring agreement increases. To select the appropriate mathematical model, we must first establish whether the appraisers represent a specific, fixed team or a random sample from a larger pool.

## 5.1. Fixed vs. Random Effects

When extending concordance to $m > 2$ appraisers, two primary statistical extensions exist:

*   **Fleiss's Extension (Random Effect):** Evaluates agreement when the appraisers are andom sample from a much larger, theoretical population of potential appraisers. (Allows for designs where different subsets of raters rate different items (each item rated by a fixed number $m$ of raters drawn from a larger pool)  *(Note: This methodology is outside the scope of this course).*

*   **Light's Extension (Fixed Effect):** Evaluates agreement for a specific, fixed group of appraisers (e.g., the exact team of operators working on a specific shift). This is the focus of our analysis, as it allows us to diagnose the exact team performing the measurements.

## 5.2. Light's Extension for Overall Concordance

Under Light's Extension, the overall system concordance ($\kappa_{Overall}$) is simply the arithmetic mean of all pairwise Cohen's Kappa values ($\kappa_{ij}$) between every possible combination of appraisers on the team.

For $m$ appraisers, there are $\frac{m(m-1)}{2}$ unique pairs. The overall system concordance is calculated as:

$$
\begin{alignat*}{4}
&&\kappa_{Overall} &= \frac{2}{m(m-1)} \sum_{i < j} \kappa_{ij} && \text{Average of all pairwise Cohen's Kappas} \\
\end{alignat*}
$$

*   **High Concordance ($\kappa_{Overall} \ge 0.75$):** The specific team of appraisers applies the operational definitions consistently across all categories.
*   **Low Concordance ($\kappa_{Overall} < 0.75$):** There is significant disagreement within this specific team, requiring targeted intervention.

## 5.3. R Implementation for Multi-Appraiser Concordance

In R, evaluating overall concordance for multi-category, multi-appraiser data using Light's Extension is executed using the `lolcat` package.

```R
msa.nominal.concordance()
```

When provided with a dataset containing more than two appraiser columns, this function automatically calculates the overall system concordance using Light's extension, performs the necessary hypothesis tests, and outputs a complete matrix of all underlying pairwise Kappa statistics.

> **Tutor Insight:** The pairwise matrix generated alongside Light's Extension is your primary diagnostic tool in industrial practice. While $\kappa_{Overall}$ tells you if the *system* is acceptable, the pairwise matrix tells you *why*. If the overall score is low, examine the pairwise combinations to identify if the ambiguity is distributed evenly across the team, or if a single "rogue" appraiser is driving down the average by disagreeing with everyone else. Targeted retraining for one appraiser is highly preferable to rewriting an operational definition for the whole team.

