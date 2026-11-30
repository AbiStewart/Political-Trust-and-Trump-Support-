# Political-Trust-and-Trump-Support-
# Political-Trust-and-Trump-Support-

## Project Overview

This project aims to look at whether political trust is associated with support for Donald Trump among American voters, using data from the 2024 American National Election Study (ANES). Do respondents with different levels of political trust report different levels of support for Trump, and does this relationship remain after controlling for age?

## Research Question

To what extent is political trust associated with support for Donald Trump among American voters?

## Dataset

I used the 2024 ANES dataset, which is a survey on American voters' attitudes to politics, voting behaviour, trust in government and demographic information. I used three different variables:

- V241157: Support for Donald Trump, dependent variable
- V241229: Political trust, independent variable
- V241458x: Respondent age, control variable

## Methodology

I first conducted a descriptive analysis where political trust was grouped into three categories (low, medium and high). The bivariate analysis used a Welch two-sample t-test to see whether average Trump support varies with political trust. Multiple regression was then used to examine whether this relationship remained after accounting for age. The regression compared respondents with medium and high political trust, using medium trust as the reference category.

## Findings

There is a statistically significant negative association between political trust and support for Trump. The average support for Trump was lower among those with high political trust than among those with medium political trust, following the t-test analysis. This relationship remained statistically significant even when accounting for age after the regression analysis (β = −18.676, p < 0.001). Age also had a positive and statistically significant association with Trump support (β = 0.074, p = 0.025). The regression model explained approximately 3.4% of the variation in Trump support. Findings demonstrate a statistically significant association rather than causation, as other confounding variables may influence political trust and support for Trump.

## How to Reproduce

The analysis was conducted using R and RStudio. Packages: questionr and knitr. Obtain the ANES 2024 dataset from the official source.
