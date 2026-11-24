# 8. RGtk2: Basic Components

```
```r
assistant$setPageTitle(pages[[4]], "Install a CRAN package")
##
get_desc <- function(pkgname) {
  o <- "http://cran.r-project.org/web/packages/%s/%s"
  x <- readLines(sprintf(o, pkgname, "DESCRIPTION"))
  f <- tempfile(); cat(paste(x, collapse="\n"), file=f)
  read.dcf(f)
}
desc <- get_desc(CRAN_package)
##
label <- gtkLabel()
label$SetLineWrap(TRUE)
label$SetWidthChars(40)
label$SetMarkup(paste(
  sprintf("Install package: <b>%s</b>", desc[1,'Package']),
  "\n",
  sprintf("%s", gsub("\\n", " ", desc[1,'Description'])),
  sep="\n"))
##
pages[[4]]$packStart(label)
##
table <- gtkTable()
pages[[4]]$packStart(table, expand=FALSE)
pages[[4]]$packStart(gtkLabel(), expand=TRUE)
##
combo <- gtkComboBoxNewText()
pkg_types <- c("source", "mac.binary", "mac.binary.leopard",
  "win.binary", "win64.binary")
sapply(pkg_types, combo$appendText)
combo$setActive(which(getOption("pkgType") == pkg_types)-1)
gSignalConnect(combo, "changed", function(combo, ...) {
  cur <- 1L + combo$getActive()
  install_options[['type']] <- pkg_types[cur]
})
table$attachDefaults(gtkLabel("Package type:"), 0, 1, 0, 1)
table$AttachDefaults(combo, 1, 2, 0, 1)
##
checkButton <- gtkCheckButton()
checkButton$setActive(TRUE)
gSignalConnect(checkButton, "toggled", function(ck_btn) {
  install_options$dependencies <- ck_btn$getActive()
})
table$attachDefaults(gtkLabel("Install dependencies"),
  0, 1, 1, 2)
table$attachDefaults(checkButton, 1, 2, 1, 2)
```
```