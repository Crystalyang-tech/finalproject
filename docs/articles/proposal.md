# Final Project Proposal

**Addressed to: BST260 Teaching Team, Fall 2026**

### Project overview

For my final project, I want to explore two datasets related to firearms
in the United States. The first dataset contains firearm law records
from RAND, and the second contains firearm mortality data from the
[CDC’s Stats of the
States](https://www.cdc.gov/nchs/state-stats/deaths/firearms.html).

While exploring these datasets, I noticed two interesting patterns. The
number of restrictive firearm law records was particularly high in the
1990s, and firearm mortality rates increased sharply around 2020. I
became interested in whether historical events and social changes could
help explain these patterns.

I plan to write a separate vignette for each dataset. In both topics, I
will start with exploratory data analysis, look into the historical
background, and use statistical models to better understand the patterns
I observed. The two analyses will be conducted separately, and I will
not try to establish a causal relationship between firearm legislation
and mortality.

## Topic 1: Changes in Firearm Legislation Around the Brady Act

### Background and motivation

When I first explored the RAND firearm law dataset, I noticed that the
number of restrictive law records in the 1990s was much higher than in
other decades. This made me wonder what happened during this period and
why so many firearm law changes were recorded.

After looking into the history of firearm legislation in the United
States, I learned that the Brady Handgun Violence Prevention Act was
passed in 1993, and its initial requirements took effect in 1994. The
law introduced federal background check requirements for handgun
purchases from federally licensed dealers.

According to *The Science of Gun Policy* ([Smart et al., 2024, pp. 163,
227](#ref-Smart2024)), when the Brady Act was implemented, 27 states
were required to introduce both background checks and waiting periods,
while five other states were required to introduce background checks
only. Some states also extended background checks to private sales and
transfers beyond what federal law required.

Previous research has shown that firearm law adoption is related to both
state-level characteristics and changes in the legal environment. States
may also be influenced by legislative changes in other states ([Clark et
al., 2022](#ref-Clark2022), [2024](#ref-Clark2024)).

Based on this historical background, I became interested in whether the
large number of restrictive records in the 1990s could be related to
changes in firearm regulations around the implementation of the Brady
Act. I also want to understand which law classes contributed most to
this increase and whether these changes mainly involved implementing new
laws or modifying existing ones.

### Research question

How did restrictive and permissive firearm law records change from 1980
to 2019, particularly around the implementation of the Brady Act in
1994?

### Data and preliminary results

I will use the `gunleg` dataset, which comes from the [RAND State
Firearm Law Database](https://www.rand.org/pubs/tools/TLA243-2-v4.html).
The original dataset contains 1,902 records across 20 law classes.

Since some law classes have very few records, I decided to focus on the
five classes with the largest number of records in the original dataset.

**Table 1. Distribution of firearm law records across the five selected
law classes**

| Law class                         | Permissive | Restrictive | Total |
|-----------------------------------|-----------:|------------:|------:|
| Minimum age                       |         21 |         357 |   378 |
| Background checks                 |         15 |         250 |   265 |
| Prohibited possessor              |          1 |         242 |   243 |
| Firearm sales restrictions        |          4 |         155 |   159 |
| Carrying a concealed weapon (CCW) |        117 |          25 |   142 |

From this table, I noticed that the first four law classes contain
mostly restrictive records, while CCW contains more permissive records.
This suggests that different types of firearm laws may have followed
different patterns.

I also looked at the distribution of records over time. Since there are
relatively few records in the earlier years, I decided to focus on four
complete decades from 1980 to 2019.

After selecting the five law classes and excluding two permissive
records with the type of change labeled “See note,” I had 865 records
for my regression analysis.

**Table 2. Distribution of firearm law records by decade**

| Decade | Permissive | Restrictive | Total |
|--------|-----------:|------------:|------:|
| 1980s  |         10 |          40 |    50 |
| 1990s  |         32 |         542 |   574 |
| 2000s  |         18 |          69 |    87 |
| 2010s  |         23 |         131 |   154 |
| Total  |         83 |         782 |   865 |

Approximately 66% of the selected records are from the 1990s. This is a
much larger proportion than I initially expected.

However, grouping the data by decade does not tell me exactly when the
increase occurred. Therefore, I want to look more closely at individual
years in the 1990s, especially the years before and after 1994.

I also explored the relationship between the type of legislative change
and whether a record was restrictive or permissive.

**Table 3. Distribution of firearm law records by type of legislative
change**

| Type of change | Permissive | Restrictive |
|----------------|-----------:|------------:|
| Implement      |         10 |         647 |
| Modify         |         59 |         131 |
| Repeal         |         14 |           4 |

Most records involving the implementation of laws were restrictive,
while most records involving the repeal of laws were permissive.

This made me wonder whether the large number of restrictive records in
the 1990s was partly related to the types of legislative changes that
occurred during that period.

### Study variables

- **Unit of analysis:** One firearm law record.
- **Population:** Records from the five selected law classes in the RAND
  dataset between 1980 and 2019.
- **Exposure:** `Law.Class`, `Effective.Date.Year`, and
  `Type.of.Change`. I will group years into four decades for the main
  analysis and examine individual years around 1994 for a more detailed
  analysis. Law class, decade, and type of change will be treated as
  categorical variables.
- **Outcome:** `Effect`, a binary categorical variable. Restrictive
  records will be coded as 1 and permissive records as 0.
- **Missing data:** I will exclude records with missing values in the
  variables used for the analysis. I will also exclude the two records
  labeled “See note” from the regression analysis.
- **Other relevant variables:** State-level political, demographic, and
  socioeconomic characteristics may be related to firearm legislation.
  However, these factors will not be included in my main analysis
  because my goal is to describe patterns rather than estimate causal
  effects.

### Analysis plan

#### 1. Exploratory data analysis

I will first use tables and barplots to compare the number and
proportion of restrictive and permissive records across the five
selected law classes.

I will then compare these patterns across the four decades to identify
periods with particularly large changes.

#### 2. Changes around the Brady Act

Since the preliminary data show a large number of restrictive records in
the 1990s, I will create annual plots to examine when these changes
occurred.

I will compare the years immediately before and after the implementation
of the Brady Act in 1994, showing the implementation year separately
from the years before and after it. I will break down the annual counts
by law class and type of change. I will pay particular attention to
background checks, prohibited possessor laws, and firearm sales
restrictions because these categories are related to firearm purchase
and eligibility requirements.

I will also compare the distribution of Implement, Modify, and Repeal
records during these periods. This will help me understand whether the
increase mainly came from new regulations or changes to existing
regulations.

#### 3. Logistic regression

I will use logistic regression to examine how law class, decade, and
type of legislative change are related to whether a record is
restrictive or permissive.

I have explored four models:

1.  Model 1: Law class only.
2.  Model 2: Law class and decade.
3.  Model 3: Law class, decade, and type of change.
4.  Model 4: Law class and type of change.

From my preliminary regression analysis, decade appeared to be
associated with the outcome when only law class was included in the
model. However, this association became weaker after including the type
of legislative change.

I want to explore this finding further to see whether differences in the
types of legislative changes could help explain some of the differences
observed across decades.

I will compare the models using AIC and likelihood-ratio tests for
nested models. I will compare Models 3 and 4 to see what decade adds
after accounting for law class and type of change. I will also calculate
odds ratios and 95% confidence intervals to interpret the results.

#### 4. Interpretation and discussion

Finally, I will compare my findings with the historical information from
previous research, especially the RAND report on firearm policies.

I want to see whether the timing and types of changes observed in the
data are consistent with changes in firearm regulations around the
implementation of the Brady Act.

### Limitations

The number of records in the RAND database may not represent the
complete number of firearm laws passed during each period. A large
number of records could also be related to how laws were documented or
categorized in the database.

Some groups have very few restrictive or permissive records, which may
affect the stability of the regression estimates. Records from the same
state may also be related to each other, which could make the usual
confidence intervals too narrow.

In addition, the Brady Act was not the only policy change that occurred
during the 1990s. Therefore, even if I find an increase in restrictive
records after 1994, I cannot conclude that the Brady Act directly caused
the increase.

## Topic 2: Changes in Firearm Mortality Around the COVID-19 Pandemic

### Background and motivation

When I first plotted firearm mortality rates from 2014 to 2024, I
noticed that the average mortality rate across states increased sharply
in 2020 and reached its highest point in 2021. After 2021, the mortality
rate started to decrease, although it remained higher in 2024 than
before 2020.

This pattern made me wonder whether the increase could be related to the
COVID-19 pandemic and the social and economic changes that occurred
during this period.

Previous studies have shown that firearm mortality rates vary
considerably across states and population groups. Goldstick et al.
([2019](#ref-Goldstick2019)) examined firearm mortality trends from 1999
to 2017 and found that changes over time differed across states. Rees et
al. ([2022](#ref-Rees2022)) also studied firearm fatalities from 1990 to
2021 and found substantial differences across demographic and geographic
groups.

In a CDC study, Kegler et al. ([2022](#ref-Kegler2022)) found that the
U.S. firearm homicide rate increased by 34.6% between 2019 and 2020. The
authors discussed several possible explanations, including increased
economic and psychological stress, disruptions in health and social
services, and increases in firearm purchases during the COVID-19
pandemic.

More recently, Curtin ([2025](#ref-Curtin2025)) found that the national
firearm homicide rate decreased by 16% between 2021 and 2023, from 6.7
to 5.6 per 100,000, while firearm suicide rates remained relatively
stable during this period. These national, intent-specific findings give
historical context for my analysis of firearm mortality across all
intents.

These findings made me interested not only in the increase in firearm
mortality around 2020 but also in what happened afterward. Since my
dataset includes data through 2024, I want to explore whether firearm
mortality rates returned to their pre-pandemic levels and whether a
simple linear model can adequately describe these changes.

### Research question

How did age-adjusted firearm mortality rates change before, during, and
following the initial COVID-19 pandemic period from 2014 to 2024, after
accounting for differences across states and D.C.?

### Data and preliminary results

I will use the `cdcfiremort` dataset, which contains firearm mortality
data from the [CDC’s Stats of the
States](https://www.cdc.gov/nchs/state-stats/deaths/firearms.html).

The original dataset contains 612 observations from all 50 states and
Washington, D.C. The available years are 2005 and 2014 through 2024.

Since there is a gap between 2005 and 2014, I decided to focus on the
consecutive years from 2014 to 2024. This gives me 561 observations,
with 11 observations for each of the 51 locations. No missing values
were found during the preliminary data exploration.

Because states have different population sizes, I will use age-adjusted
firearm mortality rates per 100,000 people rather than the total number
of deaths.

**Table 4. Average age-adjusted firearm mortality rate across
locations**

| Year | Mean mortality rate per 100,000 |
|------|--------------------------------:|
| 2014 |                           11.45 |
| 2015 |                           12.46 |
| 2016 |                           13.07 |
| 2017 |                           13.54 |
| 2018 |                           13.45 |
| 2019 |                           13.52 |
| 2020 |                           15.27 |
| 2021 |                           16.52 |
| 2022 |                           15.78 |
| 2023 |                           15.51 |
| 2024 |                           14.61 |

From 2017 to 2019, the average mortality rate across locations remained
relatively stable. However, the rate increased from 13.52 in 2019 to
16.52 in 2021, representing an increase of approximately 22.2%.

Although the mortality rate decreased after 2021, it was still higher in
2024 than in 2019.

This suggests that the changes over time may not follow a simple linear
trend. I want to explore whether the increase during the initial
pandemic period was different from the earlier trend and whether the
decrease in the following years was enough to return mortality rates to
their previous levels.

### Study variables

- **Unit of analysis:** One state or district in one year.
- **Population:** All 50 U.S. states and Washington, D.C., from 2014 to
  2024.
- **Exposure:** `YEAR` is the main exposure variable. I will explore
  treating year as both a continuous and a categorical variable. I will
  also compare three periods around the COVID-19 pandemic.
- **Outcome:** `Death.Rate`, a continuous variable representing the
  age-adjusted firearm mortality rate per 100,000 population.
- **Grouping variable:** `Location`, which will be used to account for
  repeated observations within the same state or district.
- **Population size:** I will use mortality rates instead of death
  counts because states have different population sizes. When
  calculating the yearly descriptive averages, I will give each location
  equal weight. These averages represent the mean across locations
  rather than the national population mortality rate.
- **Missing data:** No missing values were identified during the initial
  data exploration. I will also check for duplicate state-year
  observations.
- **Other relevant variables:** Economic conditions, unemployment,
  mental health, firearm ownership, and access to social services may be
  related to firearm mortality. However, these variables are not
  available in the current dataset.

### Analysis plan

#### 1. Exploratory data analysis

I will first plot firearm mortality rates for each state over time. I
will also calculate the average mortality rate across all 51 locations
for each year to understand the overall trend.

To examine changes around the COVID-19 pandemic more closely, I will
focus on three periods:

- 2014–2019: Before the pandemic.
- 2020–2021: The initial pandemic period.
- 2022–2024: The years following the initial pandemic period.

I will compare the mortality rates across these periods and examine
whether the increase around 2020 was observed across most states or
mainly driven by a smaller number of states.

#### 2. Linear and quadratic regression

I will start with a simple linear regression model using time as the
predictor and firearm mortality rate as the outcome.

Since the preliminary plots suggest that mortality rates increased and
then decreased, I will also fit a quadratic regression model to see
whether it better describes the overall trend.

However, these models treat observations as independent and do not fully
account for differences across states.

#### 3. Mixed-effects models

Since the same states are observed repeatedly over time, observations
from the same state may be more similar to one another.

I will therefore use mixed-effects models with random intercepts and
random slopes. Random intercepts allow states to have different baseline
mortality rates, while random slopes allow the changes over time to
differ across states.

I will compare the following seven models:

| Model | Description |
|----|----|
| Model 1 | Linear regression |
| Model 2 | Quadratic regression |
| Model 3 | Mixed-effects model with random intercepts |
| Model 4 | Mixed-effects model with random intercepts and slopes |
| Model 5 | Quadratic mixed-effects model with location-level random intercepts and linear slopes |
| Model 6 | Model 5 with `varPower` to let the residual variance change with the fitted rate |
| Model 7 | Categorical fixed effect for year, location-level random intercepts and linear slopes, and `varPower` residual variance |

I will compare these models using AIC and likelihood ratio tests where
appropriate.

I will also examine residual plots, Q-Q plots, and autocorrelation plots
to check the model assumptions. I will look at residuals versus fitted
rates and check autocorrelation within locations. If the residual
variance changes with the fitted mortality rate, I will use a variance
structure that accounts for this pattern.

#### 4. Comparing mortality rates around the pandemic

Because the mortality rate increased sharply around 2020, I do not want
to assume that the changes followed a straight line or a quadratic curve
throughout the entire study period.

I will therefore explore treating year as a categorical variable. This
will allow each year to have a different estimated mortality rate.

I am particularly interested in comparing:

- 2020 vs. 2019, to examine the initial increase.
- 2021 vs. 2019, to examine the increase by the observed peak.
- 2024 vs. 2021, to examine the decline after the peak.
- 2024 vs. 2019, to see whether mortality rates returned to their
  pre-pandemic levels.

I will calculate estimated differences in mortality rates and their 95%
confidence intervals based on the selected model.

#### 5. Interpretation and discussion

Finally, I will compare my findings with previous studies on firearm
mortality during the COVID-19 pandemic.

I will discuss the timing of the increase in my dataset alongside the
national firearm homicide trend and the possible explanations discussed
by Kegler et al. ([2022](#ref-Kegler2022)). I will also compare the
timing of the decline after 2021 with the firearm homicide findings
reported by Curtin ([2025](#ref-Curtin2025)). These studies give context
for the changes over time in my all-intent outcome.

I hope this analysis will help me better understand not only how firearm
mortality changed during the pandemic but also whether those changes
continued in the following years.

### Limitations

Although the increase in firearm mortality occurred around the beginning
of the COVID-19 pandemic, my dataset does not contain information on
specific pandemic-related factors, such as unemployment, social
isolation, mental health, or firearm purchases.

The dataset also does not separate firearm deaths by intent, such as
homicide and suicide. Therefore, I cannot determine which types of
firearm deaths contributed most to the observed changes.

Since states have different population sizes, their mortality rates may
also differ in precision. Although I will explore unequal residual
variance, this does not fully account for differences in the precision
of the reported rates.

My analysis will focus on describing temporal patterns and discussing
possible explanations based on previous research. I will not conclude
that the COVID-19 pandemic directly caused the increase in firearm
mortality.

## AI Use Statement

I used ChatGPT to help organize and revise my proposal, develop and
debug R code, understand the preliminary statistical results, and
identify relevant references.

## References

Clark, D. A., Macinko, J., & Porfiri, M. (2022). What factors drive
state firearm law adoption? An application of exponential-family random
graph models. *Social Science & Medicine*, *305*, Article 115103.
<https://doi.org/10.1016/j.socscimed.2022.115103>

Clark, D. A., Macinko, J., & Porfiri, M. (2024). Modeling state firearm
law adoption using temporal network models. *The Milbank Quarterly*,
*102*(1), 97–121. <https://doi.org/10.1111/1468-0009.12677>

Curtin, S. C. (2025). *Trends in death rates for leading methods of
injury: United States, 2003–2023* (NCHS Data Brief No. 526). National
Center for Health Statistics. <https://doi.org/10.15620/cdc/164020>

Goldstick, J. E., Zeoli, A., Mair, C., & Cunningham, R. M. (2019). US
firearm-related mortality: National, state, and population trends,
1999–2017. *Health Affairs*, *38*(10), 1646–1652.
<https://doi.org/10.1377/hlthaff.2019.00258>

Kegler, S. R., Simon, T. R., Zwald, M. L., Chen, M. S., Mercy, J. A.,
Jones, C. M., Mercado-Crespo, M. C., Blair, J. M., Stone, D. M., Ottley,
P. G., & Dills, J. (2022). Vital signs: Changes in firearm homicide and
suicide rates — United States, 2019–2020. *MMWR. Morbidity and Mortality
Weekly Report*, *71*(19), 656–663.
<https://doi.org/10.15585/mmwr.mm7119e1>

Rees, C. A., Monuteaux, M. C., Steidley, I., Mannix, R., Lee, L. K.,
Barrett, J. T., & Fleegler, E. W. (2022). Trends and disparities in
firearm fatalities in the United States, 1990–2021. *JAMA Network Open*,
*5*(11), Article e2244221.
<https://doi.org/10.1001/jamanetworkopen.2022.44221>

Smart, R., Morral, A. R., Murphy, J. P., Jose, R., Charbonneau, A., &
Smucker, S. (2024). *The science of gun policy: A critical synthesis of
research evidence on the effects of gun policies in the United States*
(Report RR-A243-9; 4th ed.). RAND Corporation.
<https://doi.org/10.7249/RRA243-9>
