# Aboriginal Health in Canada

This project investigates health disparities between Aboriginal and non-Aboriginal populations in Canada, using nationally representative data from the 2012 Canadian Community Health Survey (CCHS) and the Aboriginal Peoples Survey (APS).

## Objectives

- Examine whether Aboriginal identity is associated with lower health outcomes after controlling for income and education
- Evaluate disparities in both physical and mental health conditions
- Identify vulnerable subgroups through gender- and age-based analysis

## Data

- Canadian Community Health Survey (CCHS) 2012  
- Aboriginal Peoples Survey (APS) 2012  
- Total combined sample: over 53,000 individuals

Both datasets are cross-sectional and collected by Statistics Canada. Variables include self-perceived health, mental health, income, education, gender, and age.

## Methods

- Linear regression to quantify the impact of Aboriginal identity on health outcomes
- Control variables: income (continuous), education (categorical)
- Subgroup regressions by gender and age
- Visualization using ggplot2, data wrangling with dplyr
- Code written in RMarkdown for reproducibility

## Key Findings

- Aboriginal identity is associated with a –0.05 lower health score and –0.13 lower mental health score  
  (both statistically significant at p < 0.01)
- The health gap widens with age and is most severe among elderly Indigenous women
- Results support equity-focused health policy and targeted interventions

## Tools & Packages

- R, tidyverse, ggplot2, readr, dplyr, knitr, RMarkdown

## Repository Contents

- `suri_Aboriginal health inequity.Rmd`: Reproducible RMarkdown file containing data cleaning, modeling, and visualizations
- `Inequility in Aboriginal Health_Suri.pdf`: Final research paper with full write-up of findings and policy implications
- `README.md`: Project overview and documentation

## Contact

For questions or collaboration, please reach out to: songruch@gmail.com
