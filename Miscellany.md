# R
### convert array datatypes in R
`ar_d <- as.integer(ar, c(365,6,4))`

`ar_d <- array(ar_d,c(365,6,4))`

### give devtool arguments in R
`> devtools::install_github("ANTsX/ANTsRCore",args="COPY_SCRIPT_FILES_TO_BIN_DIR")`

### compile faster
`> Sys.setenv(MAKEFLAGS="-j12")`

`> readRenviron(~/.Renviron)`

### Set libpaths
`> R_LIBS_SITE="/home/sriranga/R" R -q -e 'print(.libPaths())'`