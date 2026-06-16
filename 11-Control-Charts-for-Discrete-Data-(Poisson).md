# 1. Foundations of Control Charts for Count Data

## 1.1 Statistical Distributions in Attribute Charts

### 1.1.1 Defective vs. Defect Tracking (Nonconforming Units vs. Nonconformities)
* [cite_start]In statistical process control, a clear mathematical and operational distinction is made between monitoring nonconforming (defective) units and monitoring nonconformities (defects) per unit[cite: 14].
* [cite_start]**Nonconforming / Defective Units:** This framework evaluates items based on a binary classification where an entire unit is deemed either acceptable (conforming) or unacceptable (nonconforming)[cite: 15]. [cite_start]In this scenario, an analyst can explicitly count both the number of conforming units and the number of nonconforming units within a sample[cite: 15].
* [cite_start]**Nonconformities / Defects:** This framework shifts the focus from the unit itself to tracking individual occurrences of an adverse event within a strictly specified inspection unit[cite: 3]. [cite_start]Under this approach, a single physical part or assembly unit can contain multiple distinct nonconformities[cite: 16]. [cite_start]Consequently, the total number of recorded defects can mathematically exceed the total number of parts or units inspected[cite: 16].

### 1.1.2 Binomial Distribution vs. Poisson Distribution
* [cite_start]Control charts tracking proportions, percentages, or binary defective counts (such as p-charts and np-charts) rely strictly on the framework of the Binomial distribution[cite: 40, 50].
* [cite_start]Conversely, control charts designed for discrete count data (specifically c-charts and u-charts) track the exact frequency of events per unit space and utilize exact control limits modeled via the Poisson distribution[cite: 5, 33, 137, 156].

### 1.1.3 The Infinitesimal Property of Defect Counts
* [cite_start]A defining constraint of count-based quality data is the inherent asymmetry of the observation space: while an investigator can easily count the discrete number of defects or nonconformities that *did* occur per unit, it is physically impossible to count the number of nonconformities that *did not* occur[cite: 17].
* [cite_start]Because the theoretical opportunities for a defect to manifest across a physical medium are uncountably infinite, the number of non-occurrences is considered mathematically infinitesimal[cite: 17]. This prevents the calculation of a traditional denominator for a binary success/failure ratio, mandating a rate-based Poisson framework rather than a trial-based Binomial framework.

> **Deep Dive: The Poisson Convergence (Law of Rare Events)**
> 
> The Poisson distribution functions as the limiting case of the Binomial distribution under the conditions that the number of opportunities (trials) approaches infinity ($n \to \infty$) and the probability of an individual occurrence approaches zero ($p \to 0$), while the expected value remains a stable constant rate parameter ($\lambda = np$). 
> 
> In physical manufacturing contexts—such as a continuous roll of insulated wire or a sheet of glass—the number of uncountably small physical locations ($n$) where a microscopic crack or air bubble could emerge is infinitely large, whereas the probability ($p$) of a defect manifesting at any single exact coordinate is near zero. Because $n$ and $p$ cannot be calculated independently, the underlying process parameters must be captured using the composite mean rate $\lambda$ (average occurrences per unit), formalizing why c and u charts rely on the Poisson distribution.

## 1.2 Determining the Inspection Unit

### 1.2.1 Defining the Physical and Operational Boundaries
* [cite_start]An inspection unit establishes the standardized continuous or discrete boundary utilized to monitor the frequency of occurrences for a designated quality characteristic[cite: 3].
* [cite_start]Depending on the material being analyzed, these boundaries are defined across multiple dimensions[cite: 4]:
  * [cite_start]**Length:** Monitoring continuous items, such as the number of insulation breaks per 500 feet of wire coil, or scratches per plastic molding length[cite: 11, 13].
  * [cite_start]**Area:** Assessing surface media, such as rips and rends per yard of cloth, air bubbles per sheet of glass, or surface nonconformities on a metal disk[cite: 6, 12, 13].
  * [cite_start]**Volume / Mass:** Tracking impurities or particulate distributions per fixed cubic measure or batch weight[cite: 4].
  * [cite_start]**Time / Quantity Intervals:** Assessing transactional or operational frequencies, such as customer complaints per month, safety accidents per worker hour, phone calls per hour, or assembly line stoppages per hour[cite: 13].

### 1.2.2 Impact of Constant vs. Variable Unit Sizes
* The explicit selection of the specific control chart type depends entirely on whether the physical size of the inspection unit remains uniform across sampling intervals:
  * [cite_start]**Constant Unit Size (c-Chart):** When the size, area, length, or time window of the inspection unit is held perfectly constant across all sampling periods, a **c-chart** must be selected[cite: 8, 32, 34].
  * [cite_start]**Variable Unit Size (u-Chart):** When the operational context prevents or discourages drawing samples of equal size from one interval to another (e.g., varying batch sizes, changing lot surface areas, or shifting time horizons), a **u-chart** must be deployed[cite: 9, 136, 149, 155].
  * [cite_start]**Example Comparison:** Counting surface defects on a standardized metal disk of fixed dimensions dictates the use of a c-chart[cite: 6, 8]. [cite_start]However, if the manufacturing line introduces disks of different sizes representing varying surface areas within or across lots, a u-chart must be implemented to normalize the count data relative to the area inspected[cite: 10].