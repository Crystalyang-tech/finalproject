# Topic1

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

if (file.exists("data/gunleg.rda")) {
  load("data/gunleg.rda")
} else {
  load("../data/gunleg.rda")
}
table(gunleg$Effect, useNA = "ifany")
```


     Permissive Restrictive
            440        1462 

``` r

gunleg |>
  count(Law.Class, sort = TRUE)
```

                                           Law.Class   n
    1                                    minimum age 378
    2                              background checks 265
    3                           prohibited possessor 243
    4                     firearm sales restrictions 159
    5              carrying a concealed weapon (ccw) 142
    6                                castle doctrine 123
    7                                 waiting period 111
    8                 firearms in college/university  81
    9                  local laws preempted by state  64
    10                            permit to purchase  46
    11                                    open carry  42
    12                                dealer license  41
    13                             child access laws  39
    14 firearm removal at scene of domestic violence  36
    15 required reporting of lost or stolen firearms  34
    16                          untraceable firearms  26
    17                                  registration  23
    18                               gun trafficking  22
    19                      safety training required  16
    20         firearms in K-12 educational settings  11

``` r

table(gunleg$Law.Class, gunleg$Effect)
```


                                                    Permissive Restrictive
      background checks                                     15         250
      carrying a concealed weapon (ccw)                    117          25
      castle doctrine                                      123           0
      child access laws                                      0          39
      dealer license                                         8          33
      firearm removal at scene of domestic violence          0          36
      firearm sales restrictions                             4         155
      firearms in college/university                        11          70
      firearms in K-12 educational settings                 11           0
      gun trafficking                                        0          22
      local laws preempted by state                         62           2
      minimum age                                           21         357
      open carry                                            24          18
      permit to purchase                                     7          39
      prohibited possessor                                   1         242
      registration                                           2          21
      required reporting of lost or stolen firearms          0          34
      safety training required                               0          16
      untraceable firearms                                   0          26
      waiting period                                        34          77

``` r

ggplot(gunleg, aes(Law.Class, fill = Effect)) +
  geom_bar() +
  coord_flip()
```

![](Topic1_code_files/figure-html/unnamed-chunk-3-1.png)

``` r

ggplot(gunleg, aes(Law.Class, fill = Effect)) +
  geom_bar(position = "fill") +
  coord_flip() +
  labs(x = "Law Class", y = "Proportion")
```

![](Topic1_code_files/figure-html/unnamed-chunk-4-1.png)

``` r

position = "fill"
```

``` r

range(gunleg$Effective.Date.Year, na.rm = TRUE)
```

    [1] 1813 2025

``` r

gunleg |>
  count(Effective.Date.Year)
```

        Effective.Date.Year   n
    1                  1813   1
    2                  1831   1
    3                  1833   1
    4                  1837   3
    5                  1855   1
    6                  1873   1
    7                  1874   1
    8                  1876   1
    9                  1881   1
    10                 1888   1
    11                 1890   1
    12                 1893   2
    13                 1900  50
    14                 1903   1
    15                 1906   2
    16                 1907   1
    17                 1909   1
    18                 1910   1
    19                 1911   2
    20                 1915   1
    21                 1917   2
    22                 1919   4
    23                 1921   4
    24                 1923   5
    25                 1924   1
    26                 1926   4
    27                 1927  30
    28                 1930   1
    29                 1931   1
    30                 1932   7
    31                 1934   2
    32                 1935   7
    33                 1936   2
    34                 1939   4
    35                 1942   2
    36                 1943   3
    37                 1944   3
    38                 1945   1
    39                 1948   1
    40                 1949   5
    41                 1951   4
    42                 1953   9
    43                 1955   2
    44                 1956   2
    45                 1957   5
    46                 1959  18
    47                 1960   1
    48                 1961   4
    49                 1962   5
    50                 1963   3
    51                 1965  16
    52                 1966  10
    53                 1967   7
    54                 1968  16
    55                 1969  30
    56                 1970  14
    57                 1971   8
    58                 1972  17
    59                 1973  22
    60                 1974  14
    61                 1975  17
    62                 1976  34
    63                 1977  11
    64                 1978  11
    65                 1979  11
    66                 1980   6
    67                 1981   9
    68                 1982   4
    69                 1983   8
    70                 1984   5
    71                 1985  19
    72                 1986  12
    73                 1987  14
    74                 1988   9
    75                 1989  32
    76                 1990  36
    77                 1991  37
    78                 1992  25
    79                 1993  35
    80                 1994 418
    81                 1995  42
    82                 1996  33
    83                 1997  16
    84                 1998 100
    85                 1999  11
    86                 2000  27
    87                 2001  13
    88                 2002   8
    89                 2003  23
    90                 2004  13
    91                 2005   8
    92                 2006  19
    93                 2007  20
    94                 2008  17
    95                 2009  20
    96                 2010  13
    97                 2011  15
    98                 2012  14
    99                 2013  55
    100                2014  28
    101                2015  27
    102                2016  19
    103                2017  17
    104                2018  45
    105                2019  35
    106                2020  23
    107                2021  22
    108                2022  33
    109                2023  29
    110                2024  26
    111                2025   8

``` r

gunleg |>
  mutate(Decade = floor(Effective.Date.Year / 10) * 10) |>
  ggplot(aes(Decade, fill = Effect)) +
  geom_bar() +
  labs(x = "Decade", y = "Number of Records")
```

![](Topic1_code_files/figure-html/unnamed-chunk-6-1.png)

``` r

top5 <- gunleg |>
  count(Law.Class, sort = TRUE) |>
  slice_head(n = 5)

gunleg_sub <- gunleg |>
  filter(Law.Class %in% top5$Law.Class,
         Effective.Date.Year >= 1980,
         Effective.Date.Year <= 2019) |>
  mutate(Decade = floor(Effective.Date.Year / 10) * 10)
table(gunleg_sub$Law.Class, gunleg_sub$Decade)
```


                                        1980 1990 2000 2010
      background checks                    6  154    7   37
      carrying a concealed weapon (ccw)   10   18   11   20
      firearm sales restrictions           1  120   10    9
      minimum age                         20  225    8   10
      prohibited possessor                13   59   51   78

``` r

ggplot(gunleg_sub, aes(factor(Decade), fill = Effect)) +
  geom_bar(position = "fill") +
  facet_wrap(~Law.Class) +
  labs(x = "Decade", y = "Proportion")
```

![](Topic1_code_files/figure-html/unnamed-chunk-8-1.png)

``` r

table(gunleg$Type.of.Change, gunleg$Effect)
```


                Permissive Restrictive
      Implement        187        1241
      Modify           192         215
      Repeal            59           6
      See note           2           0

``` r

gunleg_sub <- gunleg_sub |>
  filter(Effect %in% c("Restrictive", "Permissive")) |>
  mutate(
    Restrictive = as.integer(Effect == "Restrictive"),
    Period = factor(Decade)
  )
```

``` r

m1 <- glm(Restrictive ~ Law.Class,
          family = binomial,
          data = gunleg_sub)

summary(m1)
```


    Call:
    glm(formula = Restrictive ~ Law.Class, family = binomial, data = gunleg_sub)

    Coefficients:
                                               Estimate Std. Error z value Pr(>|z|)
    (Intercept)                                  2.7726     0.2976   9.318  < 2e-16
    Law.Classcarrying a concealed weapon (ccw)  -6.1225     0.7785  -7.864 3.71e-15
    Law.Classfirearm sales restrictions          0.7538     0.5881   1.282   0.2000
    Law.Classminimum age                         0.3589     0.4283   0.838   0.4020
    Law.Classprohibited possessor                2.5257     1.0457   2.415   0.0157

    (Intercept)                                ***
    Law.Classcarrying a concealed weapon (ccw) ***
    Law.Classfirearm sales restrictions
    Law.Classminimum age
    Law.Classprohibited possessor              *
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 556.19  on 866  degrees of freedom
    Residual deviance: 249.04  on 862  degrees of freedom
    AIC: 259.04

    Number of Fisher Scoring iterations: 8

``` r

exp(coef(m1))
```

                                   (Intercept)
                                  16.000000000
    Law.Classcarrying a concealed weapon (ccw)
                                   0.002192982
           Law.Classfirearm sales restrictions
                                   2.125000000
                          Law.Classminimum age
                                   1.431818182
                 Law.Classprohibited possessor
                                  12.500000000 

``` r

exp(confint.default(m1))
```

                                                      2.5 %      97.5 %
    (Intercept)                                8.9296998597 28.66837677
    Law.Classcarrying a concealed weapon (ccw) 0.0004768283  0.01008575
    Law.Classfirearm sales restrictions        0.6710323030  6.72937052
    Law.Classminimum age                       0.6185004120  3.31463531
    Law.Classprohibited possessor              1.6098574765 97.05828142

``` r

table(gunleg_sub$Type.of.Change, gunleg_sub$Effect)
```


                Permissive Restrictive
      Implement         10         647
      Modify            59         131
      Repeal            14           4
      See note           2           0

``` r

gunleg_model <- gunleg_sub |>
  filter(Type.of.Change %in% c("Implement", "Modify", "Repeal"))
```

``` r

m1 <- glm(Restrictive ~ Law.Class,
          family = binomial,
          data = gunleg_model)

m2 <- glm(Restrictive ~ Law.Class + Period,
          family = binomial,
          data = gunleg_model)

m3 <- glm(Restrictive ~ Law.Class + Period + Type.of.Change,
          family = binomial,
          data = gunleg_model)
anova(m1, m2, m3, test = "Chisq")
```

    Analysis of Deviance Table

    Model 1: Restrictive ~ Law.Class
    Model 2: Restrictive ~ Law.Class + Period
    Model 3: Restrictive ~ Law.Class + Period + Type.of.Change
      Resid. Df Resid. Dev Df Deviance  Pr(>Chi)
    1       860     237.38
    2       857     218.54  3   18.839 0.0002951 ***
    3       855     128.03  2   90.510 < 2.2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

``` r

AIC(m1, m2, m3)
```

       df      AIC
    m1  5 247.3753
    m2  8 234.5361
    m3 10 148.0259

``` r

summary(m3)
```


    Call:
    glm(formula = Restrictive ~ Law.Class + Period + Type.of.Change,
        family = binomial, data = gunleg_model)

    Coefficients:
                                               Estimate Std. Error z value Pr(>|z|)
    (Intercept)                                  6.8648     1.3714   5.006 5.57e-07
    Law.Classcarrying a concealed weapon (ccw)  -7.6856     1.1631  -6.608 3.90e-11
    Law.Classfirearm sales restrictions          0.3908     1.1638   0.336   0.7370
    Law.Classminimum age                        -1.8984     0.7278  -2.608   0.0091
    Law.Classprohibited possessor                2.4392     1.4553   1.676   0.0937
    Period1990                                  -0.8504     1.1196  -0.760   0.4475
    Period2000                                  -1.9224     1.2599  -1.526   0.1271
    Period2010                                  -0.8099     1.1651  -0.695   0.4870
    Type.of.ChangeModify                        -2.6017     0.5939  -4.381 1.18e-05
    Type.of.ChangeRepeal                        -7.4411     1.0345  -7.193 6.36e-13

    (Intercept)                                ***
    Law.Classcarrying a concealed weapon (ccw) ***
    Law.Classfirearm sales restrictions
    Law.Classminimum age                       **
    Law.Classprohibited possessor              .
    Period1990
    Period2000
    Period2010
    Type.of.ChangeModify                       ***
    Type.of.ChangeRepeal                       ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 546.85  on 864  degrees of freedom
    Residual deviance: 128.03  on 855  degrees of freedom
    AIC: 148.03

    Number of Fisher Scoring iterations: 8

``` r

drop1(m3, test = "Chisq")
```

    Single term deletions

    Model:
    Restrictive ~ Law.Class + Period + Type.of.Change
                   Df Deviance    AIC     LRT Pr(>Chi)
    <none>              128.03 148.03
    Law.Class       4   342.20 354.20 214.174   <2e-16 ***
    Period          3   130.89 144.89   2.862   0.4133
    Type.of.Change  2   218.54 234.54  90.510   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

``` r

table(gunleg_model$Period, gunleg_model$Type.of.Change)
```


           Implement Modify Repeal
      1980        37     12      1
      1990       460    108      6
      2000        53     27      7
      2010       107     43      4

``` r

ggplot(gunleg_model, aes(Period, fill = Type.of.Change)) +
  geom_bar(position = "fill") +
  labs(y = "Proportion")
```

![](Topic1_code_files/figure-html/unnamed-chunk-17-1.png)

``` r

m4 <- glm(Restrictive ~ Law.Class + Type.of.Change,
          family = binomial,
          data = gunleg_model)

summary(m4)
```


    Call:
    glm(formula = Restrictive ~ Law.Class + Type.of.Change, family = binomial,
        data = gunleg_model)

    Coefficients:
                                               Estimate Std. Error z value Pr(>|z|)
    (Intercept)                                  6.0478     0.7794   7.759 8.54e-15
    Law.Classcarrying a concealed weapon (ccw)  -7.5662     0.9992  -7.572 3.66e-14
    Law.Classfirearm sales restrictions          0.5733     1.1148   0.514  0.60707
    Law.Classminimum age                        -1.9434     0.7112  -2.732  0.00629
    Law.Classprohibited possessor                2.0637     1.3531   1.525  0.12723
    Type.of.ChangeModify                        -2.6972     0.5806  -4.645 3.40e-06
    Type.of.ChangeRepeal                        -7.6796     1.0137  -7.576 3.56e-14

    (Intercept)                                ***
    Law.Classcarrying a concealed weapon (ccw) ***
    Law.Classfirearm sales restrictions
    Law.Classminimum age                       **
    Law.Classprohibited possessor
    Type.of.ChangeModify                       ***
    Type.of.ChangeRepeal                       ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 546.85  on 864  degrees of freedom
    Residual deviance: 130.89  on 858  degrees of freedom
    AIC: 144.89

    Number of Fisher Scoring iterations: 8

``` r

AIC(m1, m2, m3, m4)
```

       df      AIC
    m1  5 247.3753
    m2  8 234.5361
    m3 10 148.0259
    m4  7 144.8882

``` r

anova(m4, m3, test = "Chisq")
```

    Analysis of Deviance Table

    Model 1: Restrictive ~ Law.Class + Type.of.Change
    Model 2: Restrictive ~ Law.Class + Period + Type.of.Change
      Resid. Df Resid. Dev Df Deviance Pr(>Chi)
    1       858     130.89
    2       855     128.03  3   2.8623   0.4133
