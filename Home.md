## Crosstable

Crosstable is a package centered on a single function, `crosstable`, which easily computes descriptive statistics on datasets.

Before starting this vignette, here are a few points:

 + Tables look better on a white background. If you are using RStudio in dark mode, borders may look blurry.
 + If you are not familiar with `dplyr` and pipes (`%>%`, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> in RStudio), I warmly recommend you to read Julien Barnier's [tidyverse tutorial](https://juba.github.io/tidyverse/10-dplyr.html#pipe). Nevertheless, this vignette should still be somehow understandable, since `crosstable` is perfectly usable with base `R`.


## Acknowledgement
`crosstable` is a rewrite of the awesome [`biostat2` package](https://github.com/eusebe/biostat2) written by David Hajage. The user interface is quite different but the concept is the same.

Thanks David!