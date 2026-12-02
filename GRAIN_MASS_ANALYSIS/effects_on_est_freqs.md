Effect of grain mass on genotype-frequency estimates
================

- [Input data](#input-data)
- [Mixed models](#mixed-models)
- [Parametric bootstrap likelihood-ratio tests to evaluate random
  effects](#parametric-bootstrap-likelihood-ratio-tests-to-evaluate-random-effects)
- [Comparison of grain-number- and grain-mass-based
  models](#comparison-of-grain-number--and-grain-mass-based-models)
- [Model coefficients and 95% confidence
  intervals](#model-coefficients-and-95-confidence-intervals)
- [Expected and estimated genotype
  frequencies](#expected-and-estimated-genotype-frequencies)
- [Session information](#session-information)

## Input data

``` r
summary(df)
```

    ##     Component          Origin      ExpFreq        ExpMassFreq     
    ##  EL4X_199:36   2023_plot26:14   Min.   :0.0625   Min.   :0.04440  
    ##  EL4X_35 :36   2023_plot29:14   1st Qu.:0.0625   1st Qu.:0.07525  
    ##  EL4X_482:36   2023_plot49:14   Median :0.2500   Median :0.24485  
    ##  GQ4X_83 :36   2023_plot55:14   Mean   :0.2500   Mean   :0.25000  
    ##                2023_plot69:14   3rd Qu.:0.3125   3rd Qu.:0.30640  
    ##                2023_plot82:14   Max.   :0.8125   Max.   :0.85430  
    ##                (Other)    :60                                     
    ##     EstFreq       
    ##  Min.   :0.03360  
    ##  1st Qu.:0.08505  
    ##  Median :0.23930  
    ##  Mean   :0.25579  
    ##  3rd Qu.:0.30805  
    ##  Max.   :0.89540  
    ## 

## Mixed models

``` r
# Grain-number-based model
m_freq <- lmer(
  EstFreq ~ ExpFreq +
    (1 | Component) +
    (1 | Origin),
  data = df,
  REML = TRUE
)

# Grain-mass-based model
m_mass <- lmer(
  EstFreq ~ ExpMassFreq +
    (1 | Component) +
    (1 | Origin),
  data = df,
  REML = TRUE
)
```

## Parametric bootstrap likelihood-ratio tests to evaluate random effects

### Grain-number-based model

- #### Genotype random effect

``` r
m_freq_no_genotype <- lmer(
  EstFreq ~ ExpFreq +
    (1 | Origin),
  data = df,
  REML = TRUE
)

set.seed(101)

PBmodcomp(
  m_freq,
  m_freq_no_genotype,
  nsim = 5000
)
```

    ## Bootstrap test; time: 174.94 sec; samples: 5000; extremes: 0;
    ## Requested samples: 5000 Used samples: 1909 Extremes: 0
    ## large : EstFreq ~ ExpFreq + (1 | Component) + (1 | Origin)
    ##          stat df   p.value    
    ## LRT    13.784  1 0.0002051 ***
    ## PBtest 13.784    0.0005236 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

- #### Origin random effect

``` r
m_freq_no_origin <- lmer(
  EstFreq ~ ExpFreq +
    (1 | Component),
  data = df,
  REML = TRUE
)

set.seed(102)

PBmodcomp(
  m_freq,
  m_freq_no_origin,
  nsim = 5000
)
```

    ## Bootstrap test; time: 180.23 sec; samples: 5000; extremes: 0;
    ## Requested samples: 5000 Used samples: 2623 Extremes: 0
    ## large : EstFreq ~ ExpFreq + (1 | Component) + (1 | Origin)
    ##          stat df   p.value    
    ## LRT    17.913  1 2.313e-05 ***
    ## PBtest 17.913    0.0003811 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

### Grain-mass-based model

- #### Genotype random effect

``` r
m_mass_no_genotype <- lmer(
  EstFreq ~ ExpMassFreq +
    (1 | Origin),
  data = df,
  REML = TRUE
)

set.seed(201)

PBmodcomp(
  m_mass,
  m_mass_no_genotype,
  nsim = 5000
)
```

    ## Bootstrap test; time: 207.26 sec; samples: 5000; extremes: 0;
    ## Requested samples: 5000 Used samples: 2003 Extremes: 0
    ## large : EstFreq ~ ExpMassFreq + (1 | Component) + (1 | Origin)
    ##          stat df   p.value    
    ## LRT    15.057  1 0.0001043 ***
    ## PBtest 15.057    0.0004990 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

- #### Origin random effect

``` r
m_mass_no_origin <- lmer(
  EstFreq ~ ExpMassFreq +
    (1 | Component),
  data = df,
  REML = TRUE
)

set.seed(202)

PBmodcomp(
  m_mass,
  m_mass_no_origin,
  nsim = 5000
)
```

    ## Bootstrap test; time: 178.41 sec; samples: 5000; extremes: 0;
    ## Requested samples: 5000 Used samples: 2639 Extremes: 0
    ## large : EstFreq ~ ExpMassFreq + (1 | Component) + (1 | Origin)
    ##          stat df   p.value    
    ## LRT    42.969  1 5.561e-11 ***
    ## PBtest 42.969    0.0003788 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

## Comparison of grain-number- and grain-mass-based models

- ### AIC

``` r
m_freq_ml <- update(
  m_freq,
  REML = FALSE
)

m_mass_ml <- update(
  m_mass,
  REML = FALSE
)

aic_values <- AIC(
  m_freq_ml,
  m_mass_ml
)

aic_values
```

    ##           df       AIC
    ## m_freq_ml  5 -712.1726
    ## m_mass_ml  5 -805.9712

``` r
delta_aic <- AIC(m_freq_ml) - AIC(m_mass_ml)

delta_aic
```

    ## [1] 93.7986

- ### Residual variance

``` r
residual_variance <- data.frame(
  Model = c(
    "Grain-number-based",
    "Grain-mass-based"
  ),
  Residual_variance = c(
    sigma(m_freq)^2,
    sigma(m_mass)^2
  )
)

residual_variance
```

    ##                Model Residual_variance
    ## 1 Grain-number-based      0.0002980301
    ## 2   Grain-mass-based      0.0001481366

``` r
residual_variance_reduction <- 100 * (
  1 -
    residual_variance$Residual_variance[2] /
      residual_variance$Residual_variance[1]
)

residual_variance_reduction
```

    ## [1] 50.29474

## Model coefficients and 95% confidence intervals

### Grain-number-based model

``` r
freq_coefficients <- fixef(
  m_freq
)

freq_confint <- confint(
  m_freq,
  parm = c(
    "(Intercept)",
    "ExpFreq"
  ),
  method = "profile"
)

freq_coefficient_table <- data.frame(
  Term = c(
    "Intercept",
    "Grain-number-based expected contribution"
  ),
  Estimate = unname(
    freq_coefficients[
      c(
        "(Intercept)",
        "ExpFreq"
      )
    ]
  ),
  CI_2.5 = freq_confint[, 1],
  CI_97.5 = freq_confint[, 2],
  row.names = NULL
)

freq_coefficient_table
```

    ##                                       Term    Estimate      CI_2.5    CI_97.5
    ## 1                                Intercept 0.003720344 -0.02480849 0.03222648
    ## 2 Grain-number-based expected contribution 1.002345556  0.98802206 1.01666905

### Grain-mass-based model

``` r
mass_coefficients <- fixef(
  m_mass
)

mass_confint <- confint(
  m_mass,
  parm = c(
    "(Intercept)",
    "ExpMassFreq"
  ),
  method = "profile"
)

mass_coefficient_table <- data.frame(
  Term = c(
    "Intercept",
    "Grain-mass-based expected contribution"
  ),
  Estimate = unname(
    mass_coefficients[
      c(
        "(Intercept)",
        "ExpMassFreq"
      )
    ]
  ),
  CI_2.5 = mass_confint[, 1],
  CI_97.5 = mass_confint[, 2],
  row.names = NULL
)

mass_coefficient_table
```

    ##                                     Term    Estimate     CI_2.5    CI_97.5
    ## 1                              Intercept 0.002028251 -0.0224091 0.02646101
    ## 2 Grain-mass-based expected contribution 1.007843058  0.9976771 1.01795138

## Expected and estimated genotype frequencies

``` r
lims <- c(0, 0.95)

model_equation <- function(model) {
  coefficients <- fixef(model)

  sprintf(
    "y = %.3f %s %.3fx",
    coefficients[1],
    ifelse(coefficients[2] < 0, "-", "+"),
    abs(coefficients[2])
  )
}

# Expected contribution based on grain number
p_exp <- ggplot(
  df,
  aes(
    x = ExpFreq,
    y = EstFreq,
    colour = Component
  )
) +
  geom_abline(
    intercept = 0,
    slope = 1,
    linetype = "dashed"
  ) +
  geom_point(
    size = 1.8,
    alpha = 0.8
  ) +
  scale_x_continuous(
    limits = lims
  ) +
  scale_y_continuous(
    limits = lims
  ) +
  coord_equal() +
  labs(
    x = "Grain-number-based expected contribution",
    y = "Estimated genotype frequency",
    colour = "Genotype"
  ) +
  theme_classic(
    base_size = 9
  ) +
  annotate(
    "text",
    x = 0.05,
    y = 0.90,
    label = model_equation(m_freq),
    hjust = 0,
    size = 3
  )

# Expected contribution based on grain mass
p_mass <- ggplot(
  df,
  aes(
    x = ExpMassFreq,
    y = EstFreq,
    colour = Component
  )
) +
  geom_abline(
    intercept = 0,
    slope = 1,
    linetype = "dashed"
  ) +
  geom_point(
    size = 1.8,
    alpha = 0.8
  ) +
  scale_x_continuous(
    limits = lims
  ) +
  scale_y_continuous(
    limits = lims
  ) +
  coord_equal() +
  labs(
    x = "Grain-mass-based expected contribution",
    y = "Estimated genotype frequency",
    colour = "Genotype"
  ) +
  theme_classic(
    base_size = 9
  ) +
  annotate(
    "text",
    x = 0.05,
    y = 0.90,
    label = model_equation(m_mass),
    hjust = 0,
    size = 3
  )

p_final <- (
  p_exp +
    p_mass +
    plot_layout(
      guides = "collect"
    ) +
    plot_annotation(
      tag_levels = "A"
    )
) &
  theme(
    legend.position = "bottom",
    plot.tag = element_text(
      face = "bold",
      size = 11
    ),
    plot.tag.position = c(
      0.07,
      1
    )
  )

p_final
```

<img src="effects_on_est_freqs_files/figure-gfm/figure-1.svg" alt="" width="100%" />

## Session information

<details>
<summary>
Show session information
</summary>

    ## R version 4.4.1 (2024-06-14 ucrt)
    ## Platform: x86_64-w64-mingw32/x64
    ## Running under: Windows 11 x64 (build 26200)
    ## 
    ## Matrix products: default
    ## 
    ## 
    ## locale:
    ## [1] LC_COLLATE=French_France.utf8  LC_CTYPE=French_France.utf8   
    ## [3] LC_MONETARY=French_France.utf8 LC_NUMERIC=C                  
    ## [5] LC_TIME=French_France.utf8    
    ## 
    ## time zone: Europe/Paris
    ## tzcode source: internal
    ## 
    ## attached base packages:
    ## [1] stats     graphics  grDevices utils     datasets  methods   base     
    ## 
    ## other attached packages:
    ## [1] pbkrtest_0.5.5  lme4_2.0-1      Matrix_1.7-0    patchwork_1.3.2
    ## [5] ggplot2_4.0.3  
    ## 
    ## loaded via a namespace (and not attached):
    ##  [1] gtable_0.3.6       dplyr_1.2.1        compiler_4.4.1     Rcpp_1.1.1        
    ##  [5] tidyselect_1.2.1   parallel_4.4.1     tidyr_1.3.2        splines_4.4.1     
    ##  [9] scales_1.4.0       boot_1.3-30        yaml_2.3.12        fastmap_1.2.0     
    ## [13] lattice_0.22-6     R6_2.6.1           labeling_0.4.3     generics_0.1.4    
    ## [17] knitr_1.51         backports_1.5.1    rbibutils_2.4.1    MASS_7.3-60.2     
    ## [21] tibble_3.3.1       nloptr_2.2.1       minqa_1.2.8        pillar_1.11.1     
    ## [25] RColorBrewer_1.1-3 rlang_1.2.0        broom_1.0.13       xfun_0.57         
    ## [29] S7_0.2.2           otel_0.2.0         cli_3.6.6          withr_3.0.3       
    ## [33] magrittr_2.0.5     Rdpack_2.6.6       digest_0.6.39      grid_4.4.1        
    ## [37] rstudioapi_0.19.0  nlme_3.1-164       lifecycle_1.0.5    reformulas_0.4.4  
    ## [41] vctrs_0.7.3        evaluate_1.0.5     glue_1.8.1         farver_2.1.2      
    ## [45] purrr_1.2.2        rmarkdown_2.31     tools_4.4.1        pkgconfig_2.0.3   
    ## [49] htmltools_0.5.9

</details>
