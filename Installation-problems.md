## Installation

Normal installation should goes like this:
```r
install.packages("devtools")
devtools::install_github("DanChaltiel/crosstable")
```

This code will probably ask for updates. While it is a good idea to update all packages frequently, this update routine might fail. If it does fail, try to choose "3" (None) so it will install `crosstable` without updating dependencies.

If the package still does not work, try installing dependencies manually:

```r
install.packages("rlang")
install.packages("dplyr")
install.packages("purrr")
install.packages("checkmate")
install.packages("tidyselect")
install.packages("survival")
install.packages("tidyr")
install.packages("glue")
install.packages("forcats")
install.packages("ellipsis")
install.packages("officer")
install.packages("expss")
install.packages("stringr")
install.packages("tibble")
install.packages("flextable")
install.packages("nortest")
install.packages("lifecycle")
```

If none of this works, please create an [Issue](https://github.com/DanChaltiel/crosstable/issues) with the error message and the maximum of information.