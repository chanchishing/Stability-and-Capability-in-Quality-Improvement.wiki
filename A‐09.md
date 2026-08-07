# 1. Discrete Measurement Systems Analysis (MSA) Procedure

## 1.1. Core Principles and Objectives
Discrete MSA evaluates the adequacy of a measurement system that produces categorical data (e.g., Pass/Fail, Good/Bad). The primary goal is to assess if the measurement system has the potential to be capable (Potential Study) and maintains long-term control and capability (Long-term Study).

*   **Sample Size Requirements:** Sample sizes must be large, typically $n \ge 100$.
    *   If $n < 30$, agreement indices may be highly inaccurate.
    *   Confidence intervals should not be calculated if $n < 100$.
    *   As process improvements occur, detecting differences becomes harder, requiring even larger sample sizes.
*   **Subjectivity and SOPs:** Because discrete assessments are often subjective, achieving agreement requires a clear, concise Standard Operating Procedure (SOP) and optimized training. Vague criteria must be replaced with exact, standardized operational definitions (e.g., defining exact lighting conditions, viewing distance, and reference standards).
*   **Assumptions:**
    *   Sample units analyzed are strictly independent.
    *   Categories on the nominal scale are independent, mutually exclusive, and exhaustive.
    *   Appraisers operate independently (blind to other appraisers' ratings and their own previous ratings).
    *   Nominal categories are unordered and equally weighted (unless a weighted index is specifically calculated).

> **Tutor Insight:** The independence assumption is frequently violated in industrial settings if an appraiser remembers a specific defective part (carry-over bias). This is why blind, randomized reassessments are a strict requirement in discrete MSA execution.

## 1.2. Experimental Design and Setup
Designing a discrete MSA involves structuring the physical inspection to prevent confounding variables from masking true measurement system performance.

*   **Confounding Risk:** Concordance (between-appraiser agreement) and Validity (accuracy against a standard) are heavily confounded by Internal Consistency (within-appraiser agreement). If an appraiser cannot consistently agree with themselves, their agreement with others is artificially deflated.
*   **Mitigation through Repeated Assessments:** To separate these effects, the MSA must use repeated assessments.
    *   Use the "modal" (most frequently occurring) response for final concordance/validity checks.
    *   Requires at least 3 repeated assessments to mathematically establish a valid mode.

*   **Standard MSA Guidelines:**
    *   **Appraisers:** Select 2 or more appraisers who normally perform the process.
    *   **Items:** Select $n \ge 100$ items. Choose proportions close to the actual process output to avoid external validity problems. 
    *   **Trials:** Conduct 3 completely repeated assessments by each appraiser.
    *   **Execution:** Items must be evaluated in a random order for each trial. The time between readings should be small for concordance, but long enough to avoid memory carry-over bias for internal consistency.
    *   **Conditions:** Must reflect normal operating conditions without raters seeing previous results.

```mermaid
graph TD
    A[Select n >= 100 Items] --> B[Mark Items in Non-Obvious Way]
    B --> C[Select 2+ Normal Appraisers]
    C --> D[Trial 1: Random Order Assessment]
    D --> E[Trial 2: Different Random Order]
    E --> F[Trial 3: Different Random Order]
    F --> G[Extract Modal Responses for Analysis]
```

# 2. Concordance: Two Appraisers, Two Categories

## 2.1. Contingency Tables and Observed Proportions
When evaluating the agreement (concordance) between two appraisers across two categories (e.g., Pass/Fail), the first step is to construct a $2 \times 2$ contingency table. This table cross-tabulates the assessments, capturing exactly where the appraisers agree (the diagonal cells, such as Pass/Pass or Fail/Fail) and where they disagree (the off-diagonal cells).

## 2.2. The Kappa Statistic for Between-Appraiser Agreement
Cohen's Kappa ($\kappa$) is the standard metric used to quantify the level of agreement between two raters, mathematically correcting for the probability that they might agree simply by random chance.

$$
\begin{alignat*}{4}
&& \kappa &= \frac{p_o - p_{chance}}{1 - p_{chance}} && \\
&& \text{Where:} && && \\
&& p_o &= \text{Proportion of observed agreement} && \\
&& p_{chance} &= \text{Proportion of expected chance agreement} && 
\end{alignat*}
$$

*   **$p_o$ (Observed Agreement):** Calculated by summing the counts in the diagonal elements and dividing by the total sample size ($n$).
*   **$p_{chance}$ (Chance Agreement):** The expected agreement based on the marginal probabilities of each appraiser's overall ratings.
*   **Statistical Significance:** The null hypothesis ($H_0$) states that $\kappa = 0$ (meaning any observed agreement is entirely due to chance). A resulting p-value near 0 indicates statistical significance, allowing us to reject $H_0$ and confirm that the raters agree at a rate higher than chance.
*   **Implementation in R (`lolcat`):** The `msa.nominal.concordance()` function computes the contingency table, Cohen's Kappa, and all proportion metrics required for evaluating between-appraiser agreement.

> **Tutor Insight:** In highly capable industrial processes where defect rates are incredibly low (e.g., 98% of parts are inherently "Good"), two appraisers who just blindly guess "Pass" on every single item without looking will still agree 96% of the time purely by chance! Kappa is critical because it penalizes this probabilistic inflation, revealing their *true* capability to identify defects.

## 2.3. Visualizing Agreement (Proportions)
Visualizing the Kappa components helps diagnose the specific failure modes of a measurement system. The total domain of possible outcomes (summing to 1) can be partitioned into four distinct segments and mapped via a stacked bar chart:

1.  **Chance:** The foundational baseline of agreement expected randomly.
2.  **Agreement:** The true, verified concordance between the appraisers (above chance).
3.  **Item Loss (Item Disagreement):** Disagreement that occurs because appraisers categorize specific individual items differently, despite having similar overall Pass/Fail ratios.
4.  **Scale Loss (Scale Disagreement):** Disagreement driven by fundamental differences in how strict or lenient the appraisers are with the rating scale (e.g., Inspector A fails 30% of all items, while Inspector B only fails 5%).


```R
# ==============================================================================
# 2. Concordance: Two Appraisers, Two Categories
# ==============================================================================
require(lolcat)

# Assuming data is loaded into memory as 'radios'
# radios <- read.delim("Inspector A vs B Radios.dat")

# 2.1 Create a contingency table of observed values
ct.radios.obs <- table(radios$Inspector_A, radios$Inspector_B)
ct.radios.obs <- matrix(
  data = ct.radios.obs,
  nrow = 2, byrow = FALSE,
  dimnames = list(
    "Inspector A" = c("Pass", "Fail"),
    "Inspector B" = c("Pass", "Fail")
  )
)

print(ct.radios.obs)

# 2.2 Calculate Concordance using lolcat's msa.nominal.concordance()
radios.msa <- msa.nominal.concordance(radios$Inspector_A, radios$Inspector_B)
sum.radios <- summary(radios.msa)

# Print Kappa estimate and Confidence Intervals
print(sum.radios$BetweenOperators$kappa)

# 2.3 Calculate Proportions for Stacked Bar Chart
pc <- sum.radios$BetweenOperators$p.chance
po <- sum.radios$BetweenOperators$p.agree
po.pc <- po - pc
denom <- 1 - pc
pom.po <- (sum.radios$BetweenOperators$kappa.max * denom) - po.pc
top.pom <- 1 - (pom.po + po.pc + pc)

# Bind proportions into a table structure
counts <- as.table(rbind(pc, po.pc, pom.po, top.pom))
colnames(counts) <- "Proportions"

# Generate the Stacked Bar Plot with Legend
barplot(counts, 
        main = "Proportion Agreement",
        col = c("lightskyblue4", "lightgoldenrod3", "snow3", "lavenderblush"), 
        ylim = c(0, 1),
        legend.text = c("Chance", "Agreement", "Item Loss", "Scale Loss"),
        args.legend = list(x = "bottomright")
)
```

# 3. Internal Consistency

## 3.1. Within-Appraiser Agreement Concepts
Internal consistency evaluates whether a single appraiser classifies the exact same items in the exact same way after a period of time has passed. 

*   **The Confounding Risk:** If an appraiser cannot agree with themselves (poor internal consistency), their concordance with other appraisers and their overall validity against a gold standard will be fundamentally degraded. It is impossible to have high concordance if the baseline internal consistency is low.
*   **McNemar's Test of Change / Bowker's Test of Symmetry:** These statistical tests evaluate the off-diagonal elements of a contingency table (representing the specific instances where the appraiser changed their mind between trials).
*   **Hypothesis Testing for Symmetry:** 

$$
\begin{alignat*}{4}
&& H_0 &: \text{Pass}_1 \text{Fail}_2 = \text{Fail}_1 \text{Pass}_2 && \text{Proportion of changes are symmetric} \\
&& H_1 &: \text{Pass}_1 \text{Fail}_2 \neq \text{Fail}_1 \text{Pass}_2 && \text{Proportion of changes are asymmetric}
\end{alignat*}
$$
    
A significant p-value (e.g., $p < 0.05$) allows us to reject $H_0$, indicating that the evaluation criteria systematically shifted from the first assessment to the second.

> **Deep Dive:** Bowker's Test of Symmetry is the general extension of McNemar's test that can accommodate tables larger than $2 \times 2$. In internal consistency studies, we isolate only the cells representing change (the off-diagonals). If an inspector is merely guessing randomly on difficult items, they will change from Pass to Fail just as often as Fail to Pass, meaning $H_0$ holds true. However, a significant Bowker's test implies a *systematic drift*—meaning the inspector became fatigued, lost focus, or became more stringent over time.

## 3.2. Statistical Evaluation of Individual Appraisers
We measure internal consistency using both Cohen's Kappa (to gauge the magnitude of agreement above chance) and Bowker's Test of Symmetry (to detect systematic rating shifts). 

*   **Implementation in R (`lolcat`):** The `msa.nominal.internalconsistency()` function specifically handles within-appraiser variance, outputting both Cohen's Kappa and Bowker's Test of Symmetry simultaneously.
*   **Inspector A (Poor Consistency):** Bowker's test yields a significant p-value ($p = 0.01631$), meaning Inspector A systematically changed their ratings between trial 1 and trial 2. Their Kappa is accordingly low ($\approx 0.43$).
*   **Inspector B (Excellent Consistency):** Bowker's test is not significant ($p = 0.3173$), indicating no systematic drift in how they apply the criteria. Their Kappa is extraordinarily high ($\approx 0.985$).

> **Tutor Insight:** When presented with this data in an industrial environment, the immediate corrective action is *not* to scrap the measurement system. Because Inspector B demonstrates high internal consistency, the physical gauge (e.g., lighting, standards) and the SOP are likely adequate. The core issue is localized to Inspector A, who requires immediate retraining to realign their execution with the standard procedure.

```R
# ==============================================================================
# 3. Internal Consistency
# ==============================================================================
require(dplyr)
require(flextable)

# Helper functions initialized in previous sections
ro <- round.object
options(scipen = 999)

# ------------------------------------------------------------------------------
# 3.2.1 Inspector A Internal Consistency
# ------------------------------------------------------------------------------
# Load data (assuming file is in working directory)
# ICA <- read.delim("Inspector A Internal Consistency.txt")

# Create a contingency table of observed values for Inspector A
ct.A <- table(ICA$Measure_1, ICA$Measure_2)
ct.A <- matrix(
  data = ct.A,
  nrow = 2, byrow = FALSE,
  dimnames = list(
    "Measure 1" = c("Pass", "Fail"),
    "Measure 2" = c("Pass", "Fail")
  )
)
print(ct.A)

# Evaluate within-appraiser variance using lolcat's msa.nominal.internalconsistency()
msa.ic.A <- msa.nominal.internalconsistency(ICA$Measure_1, ICA$Measure_2)

# Output Summary Statistics (Kappa & Symmetry)
sum.msa.ic.A <- as.data.frame(ro(summary(msa.ic.A), 4))
sum.msa.ic.A$Description <- "Statistic"
print(sum.msa.ic.A)

# ------------------------------------------------------------------------------
# 3.2.2 Inspector B Internal Consistency
# ------------------------------------------------------------------------------
# Load data (assuming file is in working directory)
# ICB <- read.delim("Inspector B Internal Consistency.txt")

# Create a contingency table of observed values for Inspector B
ct.B <- table(ICB$Measure_1, ICB$Measure_2)
ct.B <- matrix(
  data = ct.B,
  nrow = 2, byrow = FALSE,
  dimnames = list(
    "Measure 1" = c("Pass", "Fail"),
    "Measure 2" = c("Pass", "Fail")
  )
)
print(ct.B)

# Evaluate within-appraiser variance using lolcat's msa.nominal.internalconsistency()
msa.ic.B <- msa.nominal.internalconsistency(ICB$Measure_1, ICB$Measure_2)

# Output Summary Statistics (Kappa & Symmetry)
sum.msa.ic.B <- as.data.frame(ro(summary(msa.ic.B), 4))
sum.msa.ic.B$Description <- "Statistic"
print(sum.msa.ic.B)
```

> **Tutor Insight:** **The Strict Hierarchy of Discrete MSA**
> In practical industrial deployment, a discrete Measurement Systems Analysis must be executed in a strict sequential hierarchy: **Internal Consistency $\rightarrow$ Concordance**. 
>
> It is statistically and conceptually impossible for an appraiser to demonstrate genuine agreement with another appraiser (Concordance) or a gold standard (Validity) if they cannot consistently agree with themselves on the exact same parts (Internal Consistency). Therefore, always evaluate within-appraiser variance first. If an appraiser fails the Bowker's test or shows a low Kappa for internal consistency, halt the analysis. You must fix the gauge, clarify the standard operating procedure (SOP), or retrain the specific appraiser before wasting time evaluating between-appraiser agreement.

```mermaid
graph TD
    A[Step 1: Evaluate Internal Consistency] --> B{Is Consistency Capable?}
    B -- No --> C[Stop: Retrain Appraiser / Clarify SOP / Fix Gauge]
    B -- Yes --> D[Step 2: Evaluate Concordance]
    D --> E{Is Concordance Capable?}
    E -- No --> F[Stop: Calibrate Appraisers to Each Other]
    E -- Yes --> G[Measurement System Approved]
```