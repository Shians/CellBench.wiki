# Introduction

This page documents some quirky behaviours and make guesses at what happened.

## Multithreading slow-down

```r
library(CellBench)

do_nothing <- list(
    nothing = identity
)

data <- load_sc_data()

# the following runs slowly
set_cellbench_threads(4)
res <- data %>%
    apply_methods(do_nothing)

# the following runs instantly
set_cellbench_threads(1)
res <- data %>%
    apply_methods(do_nothing)
```

There appears to be significant multi-threading overheard when almost work is being done. This may be due to memory copying.
