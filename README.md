# Lead Quality Analysis & Optimization

An end-to-end marketing analytics case study using **Microsoft Excel and Power BI** to evaluate lead conversion trends, identify high- and low-performing customer segments, and assess opportunities to improve lead quality and revenue.

## Project at a Glance

| Metric | Result |
| --- | ---: |
| Lead records supplied | 3,021 |
| Original dataset attributes | 24 |
| Analysis period | April–September 2009 |
| Recorded closures in the final dashboard | 244 |
| Current closure rate (using 3,021 leads) | 8.08% |
| Proposed target closure rate | 9.73% |
| Additional closures at constant volume | 50 |
| Potential additional gross lead revenue | $9,063 |

> **Key insight:** A higher lead volume does not necessarily translate into better conversion performance. Improving customer eligibility, targeting, and follow-up could help close the gap between acquisition volume and business value.

## Business Context

A lead-generation publisher acquires prospective customers through online advertisements and a call centre, then sells those leads to a debt settlement service provider. While the publisher earns revenue per lead, the advertiser benefits when prospective customers successfully enrol in its programme.

The challenge is to identify opportunities to improve lead quality by 20% without unnecessarily compromising acquisition volume or revenue.

## Business Questions

1. **Lead quality trends:** How have lead volume, closure rates and unsuccessful outcomes changed over time?
2. **Drivers of lead quality:** Which customer profiles, advertisement configurations and acquisition channels are associated with better outcomes?
3. **Lead quality optimization:** What practical actions could improve closure rates by 20%, and what would the potential commercial impact be?

## Dataset

The supplied historical dataset contains one row per lead, with information covering:

| Data category | Examples |
| --- | --- |
| Lead information | Creation date, lead identifier, call status |
| Customer profile | State, debt bracket, address and phone verification scores |
| Advertisement | Creative, form length, branding, placement |
| Acquisition | Partner, campaign, ad group, targeted keyword, search query |
| Website attribution | Referring domain and landing page |

Lead quality was evaluated using four outcome categories: **Closed**, **Good** (positive intermediate status), **Bad** (disqualified, invalid or uncontactable) and **Unknown**.

## Tools & Methodology

- **Microsoft Excel:** Data profiling, cleaning, categorical standardization and scenario calculations.
- **Power BI:** Data modelling, DAX measures, exploratory analysis and interactive dashboards.
- **Statistical analysis:** Exploratory chi-square and directional trend tests on the original dataset.

### Analytical Workflow

```mermaid
flowchart LR
    A[Raw lead data] --> B[Excel cleaning and validation]
    B --> C[Power BI data model and DAX measures]
    C --> D[Temporal analysis]
    C --> E[Segment analysis]
    D --> F[Optimization scenarios]
    E --> F
    F --> G[Business recommendations]
```

### Data Preparation

The cleaning strategy focused on preserving meaningful data rather than introducing unnecessary transformations:

- Consolidated inconsistent acquisition partner labels and equivalent advertisement widgets.
- Harmonized overlapping debt brackets for consistent customer segmentation.
- Classified blank call statuses as Unknown, rather than assuming failure.
- Retained missing verification scores because their collection began partway through the observation period.
- Excluded non-analytical personal identifiers and redundant tracking fields from the primary analysis.
- Derived monthly reporting periods, closure flags and lead quality categories for KPI calculations.

### Key Performance Indicators

- **Closure rate:** Closed leads / Total leads
- **Good lead rate:** Leads in positive intermediate stages / Total leads
- **Bad lead rate:** Disqualified, invalid or uncontactable leads / Total leads
- **Unknown lead rate:** Leads with unknown outcomes / Total leads

## Analysis & Findings

### 1. Lead Quality Trends Over Time

<!-- Add your dashboard screenshot to images/lead-quality-trends.png, then uncomment the next line. -->
<!-- ![Lead Quality Trends over Time](images/lead-quality-trends.png) -->

The temporal analysis examined monthly acquisition volume, closure rates, outcome composition and reasons for poor-quality leads.

- Lead volume peaked in June before declining over the following three months.
- April recorded the highest observed closure rate, while September recorded the lowest.
- Disqualification increased sharply beginning in June, while non-contactability generally declined.
- September contained **43 good leads that had not yet closed**, suggesting potential differences in lead maturity.

**Interpretation:** The decline in observed closure rates warrants investigation, but newer leads may have had less time to progress through conversion stages. Lower observed closure rates alone do not prove declining intrinsic lead quality.

### 2. Drivers of Lead Quality

<!-- Add your dashboard screenshot to images/lead-quality-drivers.png, then uncomment the next line. -->
<!-- ![Drivers of Lead Quality](images/lead-quality-drivers.png) -->

Customer profiles, geographical markets, advertisement configurations and acquisition partners were evaluated using both lead volume and quality.

- The **$70,000–$90,000** debt segment recorded a **13.74%** closure rate, compared with **3.66%** for customers with debt exceeding $100,000.
- California and Texas represented major acquisition markets, while Oklahoma and Alabama showed promising observed closure rates at lower volumes.
- Online acquisition accounted for most leads.
- Advertisement placement and acquisition channel overlapped in this dataset, limiting independent interpretation of their effects.

**Interpretation:** Debt eligibility and marketing segmentation provide useful opportunities for investigation, but observed high-performing segments should be tested at scale before reallocating substantial acquisition volume.

### 3. Lead Quality Optimization & Revenue Impact

<!-- Optional: add an optimization screenshot to images/lead-quality-optimization.png and uncomment below. -->
<!-- ![Lead Quality Optimization](images/lead-quality-optimization.png) -->

A simple scenario model evaluates the additional conversions required to improve quality while maintaining the existing lead volume.

| Scenario | Closed leads | Closure rate |
| --- | ---: | ---: |
| Current | 244 | 8.08% |
| +25 conversions | 269 | 8.90% |
| +40 conversions | 284 | 9.40% |
| +50 conversions | 294 | 9.73% |

At the supplied CPL of $30, 3,021 leads generate $90,630 in gross lead revenue. If the advertiser raises CPL to $33 after achieving the quality target, revenue could reach **$99,693**, an increase of **$9,063** at constant volume.

This is an illustrative scenario, not a forecast. Additional closures could reflect improved follow-up or ordinary lead maturation rather than improved quality of newly acquired leads.

## Business Recommendations

1. **Strengthen prequalification:** Align customer eligibility checks and marketing messaging with the advertiser's programme requirements.
2. **Optimize targeting:** Test promising debt segments and geographical markets while preserving commercially meaningful lead volume.
3. **Improve conversion management:** Coordinate with the advertiser to follow up on good leads that have progressed through intermediate stages.
4. **Monitor cohort performance:** Compare leads at equivalent maturity windows to avoid prematurely assessing recent leads as poor quality.
5. **Evaluate commercial effectiveness:** Track acquisition costs, closure rates and lead volumes together before scaling any intervention.

## Assumptions & Limitations

- Data is historical and observational; segment-level associations do not establish causality.
- Status transition dates and the outcome snapshot date are unavailable, limiting lead maturity analysis.
- Acquisition costs, customer income and operating expenses are unavailable; revenue estimates are gross revenue, not profit.
- The original dataset contains 245 recorded closures, whereas the final dashboard reports 244. The scenario uses the dashboard count and the supplied lead volume; the final closure denominator should be reconciled.
- The assignment describes a CPL increase from $30 to $33 as 20%; it is actually 10%. The model follows the explicit $33 figure.
- The target of 294 closures is a conservative rounded objective relative to the dashboard baseline.

## AI Assistance

AI supported problem framing, data-cleaning guidance, Excel and DAX formulations, analytical interpretation and scenario development. It was used primarily to draft and refine the project documentation. Excel and Power BI were used to prepare the data and develop the visual analysis.

## Project Deliverables

- Cleaned analytical dataset (where sharing is permitted)
- Power BI dashboards
- Project documentation and business recommendations

**Data privacy:** The supplied dataset contains personal lead identifiers. Do not publish the raw dataset or personally identifiable information unless explicitly authorized; use anonymized data, aggregate outputs and dashboard screenshots instead.

## Skills Demonstrated

`Excel` · `Power BI` · `DAX` · `Data Cleaning` · `Exploratory Data Analysis` · `KPI Development` · `Customer Segmentation` · `Marketing Analytics` · `Statistical Interpretation` · `Scenario Analysis` · `Business Storytelling`
