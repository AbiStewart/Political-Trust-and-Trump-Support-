# Political-Trust-and-Trump-Support-
## Project Overview 
This project aims to look at whether political trust is associated with support for Donald Trump among American voters, using data from the 2024 American National Election Study (ANES). Do respondents with different levels of political trust report different levels of support for Trump? and does this remain controlling for age? 

## Research Question
To what extent is political trust associated with support for Donald Trump among American voters?

## Dataset 
I used the 2024 ANES dataset which is a survey on American voter's attitudes to politics, voting behaviour, trust in government and demographic information
I used three different variables:

V241157, Support for Donald Trump, Dependent variable
V241229, Political trust, Independent variable
V241458x, Respondent age, Control variable

## Methodology
I first did a descriptive analysis where political trust was grouped into three categories (low, medium and high). The bivariate analysis is a Welch two-sample t-test to see whether average Trump support varies with political trust. Multiple regression was then used to examine if this relationship remained after accounting for age. 

## Findings 
There is a statistically significant positive association between political trust and support in Trump. The average support for Trump was higher for those with high political trust than for those with medium following the t-test score. This remains statistically significant even when accounting for age after the regression analysis. Findings demonstrate a statistically significant association rather than causation as other confounding variables may influence political trust and support for Trump. 

## How to Reproduce 
The analysis was conducted using R and RStudio. Packages: questionr and knitr. Obtain the ANES 2024 dataset from official source. 
