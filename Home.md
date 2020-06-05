## Crosstable

Crosstable is a package centered on a single function, `crosstable`, which easily computes descriptive statistics on datasets.

Before starting this wiki, if you are not familiar with `dplyr` and pipes (`%>%`, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> in RStudio), I warmly recommend you to read Julien Barnier's [tidyverse tutorial](https://juba.github.io/tidyverse/10-dplyr.html#pipe). Nevertheless, this should still be understandable, since `crosstable` is perfectly usable with base `R`.

## Summary

This wiki will reproduce the vignettes:
* [Basic features](https://github.com/DanChaltiel/crosstable/wiki/Basic-features) (`vignette("crosstable")`)
* [Column selection](https://github.com/DanChaltiel/crosstable/wiki/Column-selection) (`vignette("crosstable-selection")`)
* [Reporting](https://github.com/DanChaltiel/crosstable/wiki/Reporting) (`vignette("crosstable-report")`)


## Troubleshooting

* For any installation problem, try installing dependencies manually (see [this page](https://github.com/DanChaltiel/crosstable/wiki/Installation-problems))
* For any other error, fille a bug report in [Issues](https://github.com/DanChaltiel/crosstable/issues).

## Acknowledgement
`crosstable` is a rewrite of the awesome [`biostat2` package](https://github.com/eusebe/biostat2) written by David Hajage. The user interface is quite different but the concept is the same.

Thanks David!