# Consumer Health Product Research: Sleep-Tracking Wearables

**Author:** Johnny A. Kenton, PhD
**Status:** In development | Research design and data collection template

## Overview

Consumer sleep-tracking devices provide estimates of sleep duration, sleep stages, and other physiological measures. However, the scientific evidence supporting these estimates, their pracitcal limitations, and the cost of accessing the data can vary by device and software version.

This independent portfolio project will compare a small, purposively selected sample of consumer sleep-tracking wearables using a standardized product research and evidence evaluation framework. The goal is to produce a transparent, reproducible comparison that separates manufacturer-reported features from findings supported by published validation studies.

## Research questions

1. What evidence supports the sleep-monitoring claims of each selected device?
2. Which sleep metrics and insights are accessible, and under what conditions?
3. How do comparable first-year costs, subscription requirements, device compatability, and producy disclosures differ?
4. How sensitive are comparative scores to the chosen criteria and weights?

## Scope

Phase 1 examines the US consumer market. Eligible devices are commercially marketed, noninvasive wearables intended for general sleep tracking that estimate sleep duration and sleep stages. The sample is purposive, not representative of every product or claim about market share. Canadian availability and CAD pricing are planned as a separate extension.

| ID | Candidate model | Form factor |
|---|---|---|
| D01 | Oura Ring 4 (Standard titanium) | Ring |
| D02 | Apple Watch Series 11 | Smartwatch |
| D03 | Fitbit Charge 6 | Fitness band |
| D04 | Garmin Venu 4 | Smartwatch |
| D05 | WHOOP 5.0 (not MG) | Screenless band |
| D06 | Samsung Galaxy Ring | Ring |

These are provisional candidates supported by manufacturer documentation. Verify current new-device availability, exact configureation, software version, and US terms before finalizing the cohort. A new generation is not automatically substituted; changes must be recorded.

## Methodology

- Record product specifications and commercial terms from dated manufacturer or authorized-retailer sources.
- Search PubMed and reference lists for peer-reviewed validation research against polysomnography (PSG), recording search terms, eligibility decisions, and model/algorithm version.
- Extract study design, population, comparator, outcome definition, sample size, effect estimates or agreement statistics, uncertainty, funding, and limitations.
- Distinguish exact-model evidence from indirect evidence on earlier or related devices. DO not pool incompatible outcomes or infer individual diagnositc accuracy.
- Preserve raw source values, normalize prices to comparable first-year US costs, and document missingness, discrepancies, and verification decisions.
- Develop a prespecified weighted comparison rubric, retain domain-level scores, and perform sensitivity analysis. Report evidence gaps rather than converting unknown values to zeros.

See [methodology.md](methodology.md) for the selection protocol, extraction instructions, proposed comparison rubric, and QC rules.

## Technology and planned workflow

| Stage | Tools | Output |
|---|---|---|
| Research and collection | PubMed, manufacturer sources, Excel | Structured product and evidence records with source IDs |
| Data preparation | Python (pandas), SQL Server | Clean, typed, relational datasets and validation checks |
| Analysis | SQL Server, Excel | Comparable costs, evidence summaries, criterion scores and sensitivity analysis |
| Reporting | Power BI | Interactive comparison dashboard and evidence limitations |

## Repository structure

```text
consumer-health-product-research/
├── README.md
├── methodology.md
├── data/
│   ├── raw/                # Original collection workbook
│   └── processed/          # Planned cleaned exports
├── sql/                    # Planned schema, views and QC queries
├── python/                 # Planned cleaning and validation scripts
├── reports/                # Planned analysis and dashboard exports
└── docs/                   # Planned data dictionary and decision log
```

## Project status

- [X] Define research question and initial scope
- [X] Establish candidate device set and comparison criteria
- [X] Design data collection template and source-tracking workflow
- [ ] Verify product availability, configurations, pricing, and regional terms
- [ ] Conduct literature searches and extract model-specific evidence
- [ ] Clean and validate data; document discrepancies
- [ ] Implement SQL analysis and scoring sensitivity checks
- [ ] Build Power BI report and write findings

## Limitations and independence

This project uses publicly available information; no primary clinical testing or independent device testing is being performed. Manufacturer specifications are not independent evidence of accuracy, and PSG-based study results may not generalize acorss populations, firmware versions, or usage conditions. The comparison is educational, not clinical advice, and does not establish a device's suitability for diagnosis or treatment.

No scores, rankings, product prices or research conclusions are claimed at this stage.
