# ggsegGlasser

This package contains the Glasser HCP multimodal parcellation atlas for
ggseg.

Glasser MF, Coalson TS, Robinson EC, Hacker CD, Harwell J, Yacoub E,
Ugurbil K, Andersson J, Beckmann CF, Jenkinson M, Smith SM, & Van Essen
DC (2016). A multi-modal parcellation of human cerebral cortex.
*Nature*, 536, 171-178.

## Installation

We recommend installing the ggseg-atlases through the ggseg
[r-universe](https://ggsegverse.r-universe.dev/#builds):

``` r

options(repos = c(
  ggsegverse = "https://ggsegverse.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))

install.packages("ggsegGlasser")
```

You can install this package from [GitHub](https://github.com/) with:

``` r

# install.packages("pak")
pak::pak("ggsegverse/ggsegGlasser")
```

## Glasser atlas

``` r

library(ggseg)
library(ggseg.formats)
library(ggsegGlasser)

plot(glasser())
```

![](reference/figures/README-glasser-1.png)

## Data source

Glasser MF, Coalson TS, Robinson EC, Hacker CD, Harwell J, Yacoub E,
Ugurbil K, Andersson J, Beckmann CF, Jenkinson M, Smith SM, & Van Essen
DC (2016). A multi-modal parcellation of human cerebral cortex.
*Nature*, 536, 171-178.
