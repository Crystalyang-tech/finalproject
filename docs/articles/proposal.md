# Final Project Proposal

Addressed to: BST260 Teaching Team, Fall 2026

## Project overview

For my final project, I want to explore two datasets about firearms in
the United States. One contains firearm law records from RAND, and the
other contains firearm mortality rates from the CDC. I plan to write a
separate vignette for each dataset. Both analyses are descriptive.

## Topic 1: Changes in firearm legislation

### Background

Previous studies have looked at how states adopt firearm laws and how
adoption patterns change over time ([Clark et al. 2022](#ref-Clark2022),
[2024](#ref-Clark2024)). When I first looked at the RAND data, I noticed
that some law classes had mostly restrictive records and others had
mostly permissive records. I want to see how those patterns vary by
decade and by how the law was changed.

### Research question

How did restrictive and permissive firearm law records vary by law
class, decade, and type of legislative change from 1980 to 2019?

### Data and preliminary results

I am using `gunleg` from the course package, which comes from the [RAND
State Firearm Law
Database](https://www.rand.org/pubs/tools/TLA243-2-v4.html). Each row is
one firearm law record. The full dataset contains 1,902 records across
20 law classes. I picked the five classes with the most records in the
full dataset before filtering by year.

| Law class                         | Permissive | Restrictive | Total |
|-----------------------------------|-----------:|------------:|------:|
| Minimum age                       |         21 |         357 |   378 |
| Background checks                 |         15 |         250 |   265 |
| Prohibited possessor              |          1 |         242 |   243 |
| Firearm sales restrictions        |          4 |         155 |   159 |
| Carrying a concealed weapon (CCW) |        117 |          25 |   142 |

The first four classes had more restrictive records, while CCW had more
permissive records. I limited the analysis to 1980–2019 to compare four
complete decades. In those five classes and four decades, I found 867
restrictive or permissive records. Two permissive records had “See note”
as their change type. After dropping those two records, I had 865
records for all four models.

| Type of legislative change | Permissive | Restrictive |
|----------------------------|-----------:|------------:|
| Implement                  |         10 |         647 |
| Modify                     |         59 |         131 |
| Repeal                     |         14 |           4 |
| **Total**                  |     **83** |     **782** |

| Decade | Permissive | Restrictive |
|--------|-----------:|------------:|
| 1980s  |         10 |          40 |
| 1990s  |         32 |         542 |
| 2000s  |         18 |          69 |
| 2010s  |         23 |         131 |

### Analysis plan and limitations

I will use logistic regression with `Effect` as the outcome, coded 1 for
restrictive and 0 for permissive. My predictors are `Law.Class`, decade
grouped from `Effective.Date.Year`, and `Type.of.Change`. I have tried
four models in my exploratory work:

1.  Law class only
2.  Law class and decade
3.  Law class, decade, and change type
4.  Law class and change type

For the final vignette, I will compare all four models using AIC and use
likelihood-ratio tests for nested models. In particular, I will compare
models 3 and 4 to see what decade adds after accounting for law class
and change type. I will report odds ratios and 95% confidence intervals.
Some groups have very few records, so their estimates may be unstable.
Records from the same state may also be related, which could make the
usual confidence intervals too narrow. I will describe patterns among
the recorded changes and limit my conclusions to the classes and years I
studied.

## Topic 2: Firearm mortality by state and year

### Background

Goldstick and colleagues studied how firearm mortality trends differed
across states, and Rees and colleagues looked at trends and disparities
through 2021 ([Goldstick et al. 2019](#ref-Goldstick2019); [Rees et al.
2022](#ref-Rees2022)). I want to use the more recent CDC data to see how
rates changed after 2021 and how much the trends differed across
locations.

### Research question

How did age-adjusted firearm mortality rates change from 2014 to 2024
after accounting for differences across states and D.C.?

### Data and preliminary results

I am using `cdcfiremort` from the course package, which comes from the
[CDC’s Stats of the States firearm mortality
data](https://www.cdc.gov/nchs/state-stats/deaths/firearms.html). The
original dataset has 612 observations from 2005 and 2014–2024. I left
out 2005 so that the analysis uses consecutive years. That leaves 561
observations, one for each of the 50 states and D.C. in each of 11
years, with no missing values. The outcome is `Death.Rate`, the
age-adjusted firearm mortality rate per 100,000 people. I use `YEAR` for
time and `Location` to group repeated measurements.

| Year | Mean age-adjusted rate per 100,000 |
|------|-----------------------------------:|
| 2014 |                              11.45 |
| 2015 |                              12.46 |
| 2016 |                              13.07 |
| 2017 |                              13.54 |
| 2018 |                              13.45 |
| 2019 |                              13.52 |
| 2020 |                              15.27 |
| 2021 |                              16.52 |
| 2022 |                              15.78 |
| 2023 |                              15.51 |
| 2024 |                              14.61 |

I gave each location equal weight when calculating the yearly means.
These values describe the average across locations. The mean peaked in
2021 and fell through 2024, when it was still above its 2014 level.

### Analysis plan and limitations

I have tried mixed-effects models to account for repeated observations
within each location. A random intercept lets each location have its own
baseline rate in 2014. A random slope lets its trend differ from the
overall trend. I will compare a linear time trend, a quadratic trend
that can bend, and a model that treats year as a category. I will also
compare a constant residual variance with a `varPower` model that lets
residual variability change with the fitted rate.

For the final vignette, I will compare model fit and look at
residual-versus-fitted plots, normal Q–Q plots, and the autocorrelation
function (ACF) of the within-location residuals. I will use fitted
trends and plots of selected states to describe the changes. The models
do not adjust for factors such as socioeconomic conditions or firearm
ownership, so I will interpret the results as descriptive.

## AI use

I used ChatGPT to revise the wording, organize the proposal, check the
preliminary counts and rates against the course data.

## References

Clark, Duncan A., James Macinko, and Maurizio Porfiri. 2022. “What
Factors Drive State Firearm Law Adoption? An Application of
Exponential-Family Random Graph Models.” *Social Science & Medicine*
305: 115103. <https://doi.org/10.1016/j.socscimed.2022.115103>.

Clark, Duncan A., James Macinko, and Maurizio Porfiri. 2024. “Modeling
State Firearm Law Adoption Using Temporal Network Models.” *The Milbank
Quarterly* 102 (1): 97–121. <https://doi.org/10.1111/1468-0009.12677>.

Goldstick, Jason E., April Zeoli, Christina Mair, and Rebecca M.
Cunningham. 2019. “US Firearm-Related Mortality: National, State, and
Population Trends, 1999–2017.” *Health Affairs* 38 (10): 1646–52.
<https://doi.org/10.1377/hlthaff.2019.00258>.

Rees, Chris A., Michael C. Monuteaux, Isabella Steidley, et al. 2022.
“Trends and Disparities in Firearm Fatalities in the United States,
1990–2021.” *JAMA Network Open* 5 (11): e2244221.
<https://doi.org/10.1001/jamanetworkopen.2022.44221>.
