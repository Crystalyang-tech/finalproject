# Topic2

``` r

if (file.exists("data/cdcfiremort.rda")) {
  load("data/cdcfiremort.rda")
} else {
  load("../data/cdcfiremort.rda")
}
head(cdcfiremort)
```

      YEAR   Location Death.Rate Deaths.                              URL
    1 2024    Alabama       23.7    1212 /nchs/state-stats/states/al.html
    2 2024     Alaska       24.4     182 /nchs/state-stats/states/ak.html
    3 2024    Arizona       16.9    1331 /nchs/state-stats/states/az.html
    4 2024   Arkansas       20.6     638 /nchs/state-stats/states/ar.html
    5 2024 California        7.0    2853 /nchs/state-stats/states/ca.html
    6 2024   Colorado       15.3     961 /nchs/state-stats/states/co.html

``` r

names(cdcfiremort)
```

    [1] "YEAR"       "Location"   "Death.Rate" "Deaths."    "URL"       

``` r

summary(cdcfiremort)
```

          YEAR           Location     Death.Rate       Deaths.
     Min.   :2005   Length   :612   Min.   : 2.10   Min.   :  28.0
     1st Qu.:2016   N.unique : 51   1st Qu.:10.40   1st Qu.: 205.0
     Median :2018   N.blank  :  0   Median :13.50   Median : 582.0
     Mean   :2018   Min.nchar:  4   Mean   :13.85   Mean   : 803.7
     3rd Qu.:2021   Max.nchar: 20   3rd Qu.:17.32   3rd Qu.:1097.5
     Max.   :2024                   Max.   :33.90   Max.   :4630.0
            URL
     Length   :612
     N.unique : 51
     N.blank  :  0
     Min.nchar: 32
     Max.nchar: 32
                    

``` r

table(cdcfiremort$YEAR)
```


    2005 2014 2015 2016 2017 2018 2019 2020 2021 2022 2023 2024
      51   51   51   51   51   51   51   51   51   51   51   51 

``` r

table(cdcfiremort$Location)
```


                 Alabama               Alaska              Arizona
                      12                   12                   12
                Arkansas           California             Colorado
                      12                   12                   12
             Connecticut             Delaware District of Columbia
                      12                   12                   12
                 Florida              Georgia               Hawaii
                      12                   12                   12
                   Idaho             Illinois              Indiana
                      12                   12                   12
                    Iowa               Kansas             Kentucky
                      12                   12                   12
               Louisiana                Maine             Maryland
                      12                   12                   12
           Massachusetts             Michigan            Minnesota
                      12                   12                   12
             Mississippi             Missouri              Montana
                      12                   12                   12
                Nebraska               Nevada        New Hampshire
                      12                   12                   12
              New Jersey           New Mexico             New York
                      12                   12                   12
          North Carolina         North Dakota                 Ohio
                      12                   12                   12
                Oklahoma               Oregon         Pennsylvania
                      12                   12                   12
            Rhode Island       South Carolina         South Dakota
                      12                   12                   12
               Tennessee                Texas                 Utah
                      12                   12                   12
                 Vermont             Virginia           Washington
                      12                   12                   12
           West Virginia            Wisconsin              Wyoming
                      12                   12                   12 

``` r

colSums(is.na(cdcfiremort))
```

          YEAR   Location Death.Rate    Deaths.        URL
             0          0          0          0          0 

``` r

library(dplyr)
```


    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r

library(ggplot2)

firemort <- cdcfiremort |>
  filter(YEAR >= 2014, YEAR <= 2024,
         !is.na(Death.Rate),
         !is.na(Location),
         Location != "") |>
  mutate(Location = factor(Location))
ggplot(firemort,
       aes(YEAR, Death.Rate, group = Location)) +
  geom_line(alpha = 0.4) +
  labs(x = "Year",
       y = "Firearm deaths per 100,000 population")
```

![](Topic2_code_files/figure-html/unnamed-chunk-3-1.png)

``` r

firemort |>
  group_by(YEAR) |>
  summarise(Mean.Rate = mean(Death.Rate)) |>
  ggplot(aes(YEAR, Mean.Rate)) +
  geom_line() +
  geom_point() +
  scale_x_continuous(breaks = 2014:2024) +
  labs(x = "Year",
       y = "Mean state-level mortality rate") +
  theme_bw()
```

![](Topic2_code_files/figure-html/unnamed-chunk-4-1.png)

``` r

firemort <- firemort |>
  mutate(Time = YEAR - 2014)

fit1 <- lm(Death.Rate ~ Time, data = firemort)

summary(fit1)
```


    Call:
    lm(formula = Death.Rate ~ Time, data = firemort)

    Residuals:
         Min       1Q   Median       3Q      Max
    -12.4036  -3.4071  -0.4107   3.5936  18.9943

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)
    (Intercept) 12.11070    0.44493  27.219  < 2e-16 ***
    Time         0.39929    0.07521   5.309 1.59e-07 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 5.633 on 559 degrees of freedom
    Multiple R-squared:  0.048, Adjusted R-squared:  0.0463
    F-statistic: 28.19 on 1 and 559 DF,  p-value: 1.591e-07

``` r

fit2 <- lm(Death.Rate ~ Time + I(Time^2),
           data = firemort)

summary(fit2)
```


    Call:
    lm(formula = Death.Rate ~ Time + I(Time^2), data = firemort)

    Residuals:
         Min       1Q   Median       3Q      Max
    -12.2566  -3.3566  -0.4152   3.7701  18.6848

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)
    (Intercept) 11.33708    0.59949  18.911   <2e-16 ***
    Time         0.91503    0.27892   3.281   0.0011 **
    I(Time^2)   -0.05157    0.02686  -1.920   0.0554 .
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 5.619 on 558 degrees of freedom
    Multiple R-squared:  0.05425,   Adjusted R-squared:  0.05086
    F-statistic:    16 on 2 and 558 DF,  p-value: 1.743e-07

``` r

anova(fit1, fit2)
```

    Analysis of Variance Table

    Model 1: Death.Rate ~ Time
    Model 2: Death.Rate ~ Time + I(Time^2)
      Res.Df   RSS Df Sum of Sq      F  Pr(>F)
    1    559 17737
    2    558 17621  1    116.39 3.6858 0.05539 .
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

``` r

AIC(fit1, fit2)
```

         df      AIC
    fit1  3 3535.575
    fit2  4 3533.881

``` r

library(nlme)
```


    Attaching package: 'nlme'

    The following object is masked from 'package:dplyr':

        collapse

``` r

fit3 <- lme(Death.Rate ~ Time,
            random = ~ 1 | Location,
            data = firemort,
            method = "ML")

summary(fit3)
```

    Linear mixed-effects model fit by maximum likelihood
      Data: firemort
          AIC      BIC   logLik
      2403.06 2420.379 -1197.53

    Random effects:
     Formula: ~1 | Location
            (Intercept) Residual
    StdDev:    5.376402 1.646653

    Fixed effects:  Death.Rate ~ Time
                    Value Std.Error  DF  t-value p-value
    (Intercept) 12.110695 0.7653647 509 15.82343       0
    Time         0.399287 0.0220240 509 18.12963       0
     Correlation:
         (Intr)
    Time -0.144

    Standardized Within-Group Residuals:
            Min          Q1         Med          Q3         Max
    -3.07525858 -0.56088778 -0.02220917  0.54431714  6.22021241

    Number of Observations: 561
    Number of Groups: 51 

``` r

fit4 <- lme(Death.Rate ~ Time,
            random = ~ Time | Location,
            data = firemort,
            method = "ML")

summary(fit4)
```

    Linear mixed-effects model fit by maximum likelihood
      Data: firemort
           AIC      BIC    logLik
      2281.688 2307.666 -1134.844

    Random effects:
     Formula: ~Time | Location
     Structure: General positive-definite, Log-Cholesky parametrization
                StdDev    Corr
    (Intercept) 4.3856613 (Intr)
    Time        0.2641921 0.69
    Residual    1.3941616

    Fixed effects:  Death.Rate ~ Time
                    Value Std.Error  DF   t-value p-value
    (Intercept) 12.110695 0.6250255 509 19.376323       0
    Time         0.399287 0.0414871 509  9.624356       0
     Correlation:
         (Intr)
    Time 0.54

    Standardized Within-Group Residuals:
            Min          Q1         Med          Q3         Max
    -3.43988606 -0.50196659 -0.04898521  0.45192999  5.38012128

    Number of Observations: 561
    Number of Groups: 51 

``` r

anova(fit3, fit4)
```

         Model df      AIC      BIC    logLik   Test L.Ratio p-value
    fit3     1  4 2403.061 2420.379 -1197.530
    fit4     2  6 2281.688 2307.666 -1134.844 1 vs 2 125.373  <.0001

``` r

AIC(fit1, fit2, fit3, fit4)
```

         df      AIC
    fit1  3 3535.575
    fit2  4 3533.881
    fit3  4 2403.060
    fit4  6 2281.688

``` r

fit5 <- lme(Death.Rate ~ Time + I(Time^2),
            random = ~ Time | Location,
            data = firemort,
            method = "ML")

summary(fit5)
```

    Linear mixed-effects model fit by maximum likelihood
      Data: firemort
           AIC      BIC   logLik
      2219.521 2249.829 -1102.76

    Random effects:
     Formula: ~Time | Location
     Structure: General positive-definite, Log-Cholesky parametrization
                StdDev    Corr
    (Intercept) 4.3948519 (Intr)
    Time        0.2685222 0.668
    Residual    1.3000347

    Fixed effects:  Death.Rate ~ Time + I(Time^2)
                    Value Std.Error  DF   t-value p-value
    (Intercept) 11.337077 0.6325299 508 17.923383       0
    Time         0.915033 0.0748827 508 12.219551       0
    I(Time^2)   -0.051575 0.0062315 508 -8.276468       0
     Correlation:
              (Intr) Time
    Time       0.173
    I(Time^2)  0.148 -0.832

    Standardized Within-Group Residuals:
              Min            Q1           Med            Q3           Max
    -3.1102589001 -0.5476610522  0.0004014782  0.4904297377  5.8836536450

    Number of Observations: 561
    Number of Groups: 51 

``` r

anova(fit4, fit5)
```

         Model df      AIC      BIC    logLik   Test  L.Ratio p-value
    fit4     1  6 2281.688 2307.666 -1134.844
    fit5     2  7 2219.521 2249.829 -1102.760 1 vs 2 64.16675  <.0001

``` r

AIC(fit1, fit2, fit3, fit4, fit5)
```

         df      AIC
    fit1  3 3535.575
    fit2  4 3533.881
    fit3  4 2403.060
    fit4  6 2281.688
    fit5  7 2219.521

``` r

VarCorr(fit4)
```

    Location = pdLogChol(Time)
                Variance    StdDev    Corr
    (Intercept) 19.23402465 4.3856613 (Intr)
    Time         0.06979749 0.2641921 0.69
    Residual     1.94368661 1.3941616       

``` r

plot(fit5)
```

![](Topic2_code_files/figure-html/unnamed-chunk-14-1.png)

``` r

qqnorm(resid(fit5, type = "normalized"))
qqline(resid(fit5, type = "normalized"))
```

![](Topic2_code_files/figure-html/unnamed-chunk-15-1.png)

``` r

plot(ACF(fit5, resType = "normalized"))
```

![](Topic2_code_files/figure-html/unnamed-chunk-16-1.png)

``` r

fit6 <- update(fit5,
               weights = varPower(form = ~ fitted(.)))

summary(fit6)
```

    Linear mixed-effects model fit by maximum likelihood
      Data: firemort
           AIC      BIC   logLik
      2091.159 2125.797 -1037.58

    Random effects:
     Formula: ~Time | Location
     Structure: General positive-definite, Log-Cholesky parametrization
                StdDev    Corr
    (Intercept) 4.3729181 (Intr)
    Time        0.2419706 0.779
    Residual    0.1459780

    Variance function:
     Structure: Power of variance covariate
     Formula: ~fitted(.)
     Parameter estimates:
        power
    0.8107938
    Fixed effects:  Death.Rate ~ Time + I(Time^2)
                    Value Std.Error  DF  t-value p-value
    (Intercept) 11.648079 0.6230098 508 18.69646       0
    Time         0.679222 0.0572209 508 11.87017       0
    I(Time^2)   -0.027566 0.0044786 508 -6.15510       0
     Correlation:
              (Intr) Time
    Time       0.354
    I(Time^2)  0.094 -0.757

    Standardized Within-Group Residuals:
             Min           Q1          Med           Q3          Max
    -3.075606040 -0.606730546 -0.007662229  0.573487500  4.757158691

    Number of Observations: 561
    Number of Groups: 51 

``` r

anova(fit5, fit6)
```

         Model df      AIC      BIC   logLik   Test  L.Ratio p-value
    fit5     1  7 2219.521 2249.829 -1102.76
    fit6     2  8 2091.159 2125.797 -1037.58 1 vs 2 130.3615  <.0001

``` r

AIC(fit1, fit2, fit3, fit4, fit5, fit6)
```

         df      AIC
    fit1  3 3535.575
    fit2  4 3533.881
    fit3  4 2403.060
    fit4  6 2281.688
    fit5  7 2219.521
    fit6  8 2091.159

``` r

plot(fit6)
```

![](Topic2_code_files/figure-html/unnamed-chunk-19-1.png)

``` r

qqnorm(resid(fit6, type = "normalized"))
qqline(resid(fit6, type = "normalized"))
```

![](Topic2_code_files/figure-html/unnamed-chunk-20-1.png)

``` r

plot(ACF(fit6, resType = "normalized"))
```

![](Topic2_code_files/figure-html/unnamed-chunk-21-1.png)

``` r

fit7 <- update(fit6,
               fixed = Death.Rate ~ factor(YEAR))

anova(fit6, fit7)
```

         Model df      AIC      BIC     logLik   Test  L.Ratio p-value
    fit6     1  8 2091.159 2125.797 -1037.5796
    fit7     2 16 1998.161 2067.437  -983.0806 1 vs 2 108.9981  <.0001

``` r

AIC(fit6, fit7)
```

         df      AIC
    fit6  8 2091.159
    fit7 16 1998.161

``` r

plot(fit7)
```

![](Topic2_code_files/figure-html/unnamed-chunk-23-1.png)

``` r

qqnorm(resid(fit7, type = "normalized"))
qqline(resid(fit7, type = "normalized"))
```

![](Topic2_code_files/figure-html/unnamed-chunk-23-2.png)

``` r

plot(ACF(fit7, resType = "normalized"))
```

![](Topic2_code_files/figure-html/unnamed-chunk-23-3.png)
