# Inline documentation

[Roxygen2](https://cran.r-project.org/web/packages/roxygen2/index.html) is used for doc generation.  TileDB-R uses the Roxygen2's [markdown support](https://cran.r-project.org/web/packages/roxygen2/vignettes/markdown.html) for writing inline documentation.

# Website
TileDB-R uses [pkgdown](http://pkgdown.r-lib.org/) to build static documentation for the package.
The docs are hosted using Github Pages enabled through the TileDB-R repo.

[https://tiledb-inc.github.io/TileDB-R/](https://tiledb-inc.github.io/TileDB-R/)


## Installation
```R
install.packages("pkgdown")
```

## Package Doc Generation
```R
pkgdown::build_site()
```

Customization of output is defined in the toplevel `_pkgdown.yml` file.

It may be useful to define a local helper script to update the docs:
```
#!/usr/bin/Rscript
​
library(pkgdown)
build_site()
```