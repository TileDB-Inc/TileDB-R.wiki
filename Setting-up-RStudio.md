TileDB-R uses the [Rcpp package](http://www.rcpp.org/) to interface with TileDB's C++ API.  [RStudio](https://www.rstudio.com/products/RStudio/) is an freely available R IDE that greatly simplifies R development, building and testing R packages.  RStudio includes built in support for Rcpp.

The purpose of this guide is to show how to set up RStudio for TileDB-R:

1. Download R-Studio:
- https://www.rstudio.com/products/rstudio/download/#download

2. Create a New Project:
- File -> New Project... -> Version Control -> Git -> https://github.com/TileDB-Inc/TileDB-R (Create Project)

3. Build the extension:
- MenuBar -> Build -> Install and Restart 

3.) Test the built extension:
- R Console -> `tiledb_version()` 

4.) Check that the docs were built correctly
- R Console -> `help(tiledb_version)` -> Check the "Help" Pane

If this works, great! you are ready to contribute to the TileDB-R project.
The general workflow, edit the TileDB-R C++ bindings in `tiledb/src`, Build -> Clean and Rebuild, test the changes in the R console.




