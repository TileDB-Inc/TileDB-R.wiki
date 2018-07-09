# Docstrings

[Roxygen2](https://cran.r-project.org/web/packages/roxygen2/index.html) is used for docstring building and doc generation.  TileDB-R uses the Roxygen2's [markdown support](https://cran.r-project.org/web/packages/roxygen2/vignettes/markdown.html) for writing R docstrings.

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

