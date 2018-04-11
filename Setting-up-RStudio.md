TileDB-R uses the [Rcpp package](http://www.rcpp.org/) to interface with TileDB's C++ API.  [RStudio](https://www.rstudio.com/products/RStudio/) is an freely available R IDE that greatly simplifies building and testing R packages.  RStudio includes built in support for Rcpp.

The purpose of this guide is to show how to set up RStudio for TileDB-R:

**Note** R-Studio assumes you have a valid R install, use the package manager for the respective platform to install the latest R package available.


1. [Download R-Studio](https://www.rstudio.com/products/rstudio/download/#download)

2. Create a New Project:
- File -> New Project... -> Version Control -> Git -> Add TileDB-R Github URL -> Create Project

3. Install Dependencies:
- MenuBar -> Tools -> Install packages.. (Rcpp + testthat + rdoxygen)

4. Build the extension:
- MenuBar -> Build -> Install and Restart 

If TileDB is installed in a non-standard location you need to pass `configure` the explicit path: 
-MenuBar -> Build -> Configure Build Tools -> R CMD install additional options:
    
`--configure-args='--with-tiledb=/path/to/tiledb'`

5. Test the built extension:
- R Console -> `tiledb_version()` 

5. Check that the docs were built correctly
- R Console -> `help(tiledb_version)` -> Check the "Help" Pane

6. Run the tests:
- MenuBar -> Build -> TestPackage

7. Turn off saving / loading the "R workspace" automatically:
- Tools -> Global options -> Restore .RData (No) / Save .RData (No)

If this works, great! you are ready to contribute to the TileDB-R project.

The general workflows:

C++ package code:
  * Edit the TileDB-R C++ bindings in `tiledb/src`
  * MenuBar -> Build -> Clean and Rebuild
  * Test changes in the R console REPL
  * Run tests:
      - MenuBar -> Build -> Test Package

R code:
   * Edit the TileDB-R R source code in `tiledb/R`
   * if **no** @exports were added: 
       - MenuBar -> LoadAll
   * if @exports were added: 
       - MenuBar-> Build -> Document (Generates new NAMESPACE)
       - MenuBar -> Build -> LoadAll 
   * Run tests:
       - MenuBar -> Build -> Test Package

### Additional Info:

- https://support.rstudio.com/hc/en-us/articles/200486088-Using-Rcpp-with-RStudio
- http://adv-r.had.co.nz/Rcpp.html


