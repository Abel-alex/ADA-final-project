---
title: "README.md"
author: "Abel Regassa"
date: "2025-11-29"
output: html_document
---

# ADA Final Project – Pediatric Mental Health ED Visits

This project examines how ZIP-code-level broadband access and poverty are associated with pediatric mental health emergency department visit burden in St. Louis.

---

## Project Description
Using ThinkHealthSTL community indicator data, this analysis explores whether lower internet access is associated with higher pediatric mental health ED visits. The project includes unadjusted, poverty-adjusted, and interaction ordinal logistic regression models.

---

## Code Description
The included R Markdown file (`Final Project – Pediatric MH ED Visits 2.Rmd`) performs:
- Data wrangling and variable transformations
- Outcome recoding into four ordered categories
- Proportional odds modeling (`polr`)
  - **Model 1:** unadjusted (internet → ED burden)
  - **Model 2:** adjusted for poverty
  - **Model 3:** interaction (internet × poverty)
- Odds ratio + 95% CI calculation
- Presentation-ready table creation using `gt`

All steps are fully reproducible with comments provided throughout the code.

---

## Dataset Description
- Source: ThinkHealthSTL community indicator database  
- Unit of analysis: 59 ZIP codes in St. Louis City & County
- Key variables:
  - `ped_mh_ed_q`: ED visit burden (Low → High)
  - `internet10`: % households with internet (scaled by 10%)
  - `poverty_pct`: % residents below poverty line

⚠Dataset is publicly available online and **not redistributed in this repository** per course guidelines.

---

## Files Included


`Final Project – Pediatric MH ED Visits 2.Rmd` | Full analysis code |
`Dataset and
`README.md` | Documentation for reproducibility |

---

## Author
Abel Regassa  
MPH – Epidemiology/Biostatistics  
Washington University in St. Louis
