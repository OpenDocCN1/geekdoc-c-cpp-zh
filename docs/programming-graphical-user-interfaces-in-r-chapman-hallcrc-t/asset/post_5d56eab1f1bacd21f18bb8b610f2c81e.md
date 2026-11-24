
![](img/b954c997605e3b9e63bd4fa3699aae4a_162_0.png)

Figure 8.6: An installation wizard programmed using GtkAssistant. This is page four, which allows options for a call to install.packages to be configured.

```r
assistant <- gtkAssistant(show=FALSE)
assistant$setSizeRequest(500, 500)
gSignalConnect(assistant, "cancel",
    function(assistant) assistant$destroy())
```

Our pages will be computed dynamically. Here we populate the pages using box containers and specify their respective types:

```r
pages <- lapply(1:5, gtkVBox, spacing=5, homogeneous = FALSE)
page.types <- c("intro", rep("confirm", 3), "summary")
lapply(pages, gtkAssistantAppendPage, object = assistant)
lapply(pages, gtkAssistantSetPageType, object = assistant,
    type = page.types)
```

We customize each page with a side logo.

```r
image <- gdkPixbuf(filename = imagefile("rgtk-logo.gif"))[[1]]
lapply(pages, gtkAssistantSetPageSideImage, object=assistant,
    pixbuf = image)
```

When a page is about to be called, the prepare signal is emitted. In our handler, we check and see if it has any children. If not, we call a function to create the page lazily. These functions are stored in a list, so that we can refer to them by index.

```r
populate_page <- list()
gSignalConnect(assistant, "prepare",
function(assistant, page, data) {
page.no <- which(sapply(pages, identical, page))
if(!length(page$getChildren()))
populate_page[[page.no]]()
})
```

Although we do not show how to create the CRAN selection page (cf. Example 9.5 for a similar construction), we call SetForwardPageFunc to set a function that will skip this page if it is not needed, i.e., if the mirror has already been selected. The callback simply returns an integer with the next page number based on the previous one.

```r
assistant$setForwardPageFunc(function(page_index, data) {
if(page_index == 0 && have_CRAN())
2L
else
as.integer(page_index + 1)
}, data=NULL)
```

We have a few script globals that allow us to pass data between pages:

```r
CRAN_package <- NA
install_options <- list() #type, dependencies, lib
```

We now show how some of the pages are populated. The initial screen is simply a label with a welcome message.

```r
populate_page[[1]] <- function() {
assistant$setPageTitle(pages[[1]], "Install a CRAN package")
pages[[1]]$packStart(label <- gtkLabel())
pages[[1]]$packStart(gtkLabel(), expand=TRUE) # a spring
label$setMarkup(paste(
"<span font="x-large">Install a CRAN package</span>",
"This wizard will help you install a package from",
"<b>CRAN</b>. If you have not already specified a",
"CRAN repository, you will be prompted to do so.",
sep="\n"))
assistant$setPageComplete(pages[[1]], TRUE)
}
```

We skip showing the pages to select a CRAN site and a package, as are being shown on the forthcoming GtkTreeView class. On the fourth page (cf. Figure 8.6 for a realization) is a summary of the package taken from CRAN and a chance for the user to configure a few options for the install.packages function.

## 8. RGtk2: Basic Components

```r
populate_page[[4]] <- function() {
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
label$setLineWrap(TRUE)
label$setWidthChars(40)
label$setMarkup(paste(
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
table$attachDefaults(combo, 1, 2, 0, 1)
##
checkButton <- gtkCheckButton()
checkButton$setActive(TRUE)
gSignalConnect(checkButton, "toggled", function(ck_btn) {
  install_options$dependencies <- ck_btn$getActive()
})
table$attachDefaults(gtkLabel("Install dependencies"),
  0, 1, 1, 2)
table$attachDefaults(checkButton, 1, 2, 1, 2)
##
file_chooser <- gtkFileChooserButton("Select directory ...",
    "select-folder")
file_chooser$setFilename(.libPaths()[[1]])
gSignalConnect(file_chooser, "selection-changed",
    function(file_chooser) {
        dir <- file_chooser$getFilename()
        install_options[['lib']] <- dir
    })
table$attachDefaults(gtkLabel("Where"), 0, 1, 2, 3)
table$attachDefaults(file_chooser, 1, 2, 2, 3)
## align labels to right and set spacing
lapply(table$getChildren(), function(child) {
    widget <- child$getWidget()
    if(is(widget, "GtkLabel")) widget["xalign"] <- 1
})
table$setColSpacing(0L, 5L)
##
assistant$setPageComplete(pages[[4]], TRUE)
}
```

Our last page, where the selected package is installed, would naturally be of type progress, but there is no means to interrupt the flow of install packages to update the page. A better application would need to reimplement the install.packages functionality. Instead we just set a message once the package install attempt is finished.

```r
populate_page[[5]] <- function() {
    assistant$setPageTitle(pages[[5]], "Done")
    install_options$pkgs <- CRAN_package
    out <- try(do.call("install.packages", install_options),
        silent=TRUE)
    label <- gtkLabel(); pages[[5]]$packStart(label)
    if(!inherits(out, "try-error")) {
        label$setMarkup(sprintf("Package %s was installed.",
            CRAN_package))
    } else {
        label$setMarkup(paste(sprintf("Package %s, failed install.",
            CRAN_package),
            paste(out, collapse="\n"),
            sep="\n"))
    }
    assistant$setPageComplete(pages[[5]], FALSE)
}
```

To conclude, we populate the first page and call the assistant's show method:

```r
populate_page[[1]]()
assistant$show()
```

### 8.6 Embedding R graphics

The package cairoDevice is an R graphics device based on the Cairo graphics library. It supports alpha-blending and antialiasing and reports user events through the getGraphicsEvent function. RGtk2 and cairoDevice are integrated through the asCairoDevice function. If a Gtk-DrawingArea, GdkDrawable, Cairo context, or GtkPrintContext is passed to asCairoDevice, an R graphics device will be initialized that targets its drawing to the object. For simply displaying graphics in a GUI, the GtkDrawingArea is the best choice.

This is the simplest usage:

```r
library(cairoDevice)
device <- gtkDrawingArea()
asCairoDevice(device)
##
window <- gtkWindow(show=FALSE)
window$add(device)
window$showAll()
plot(mpg ~ hp, data = mtcars)
```

In the above, we create the GtkDrawingArea, coerce it to a Cairo-based graphics device, and then place it in a window. Example 7.4 goes further by embedding the drawing area into a scrolled window to support zooming and panning.

For more complex use cases, such as compositing a layer above or below the R graphic, one should pass an off-screen GdkDrawable, like a GdkPixmap, or a Cairo context. The off-screen drawing could then be composited with other images when displayed. Example 8.5 generates an icon by pointing the device to a pixmap. Finally, passing a GtkPrintContext to asCairoDevice allows printing R graphics through the GTK+ printing dialogs.

### Example 8.11: Printing R graphics

This example will show how to use the printing support in GTK+ for printing an R plot.

A print operation is encapsulated by GtkPrintOperation:

```r
print_op <- gtkPrintOperation()
```

A print operation may perform several different actions: print directly, print through a dialog, show a print preview and export to a file. Before performing any such action, we need to implement the rendering of our document into printed form. This is accomplished by connecting to the draw-page signal. The handler is passed a GtkPrintContext, which contains the target Cairo context. In general, one would call Cairo functions to render the document, which is beyond our scope. In this case, though, we can pass the context directly to cairoDevice for rendering the R plot:

```r
gSignalConnect(print_op, "draw-page",
               function(print_op, context, page_nr) {
                   asCairoDevice(context)
                   plot(mpg ~ wt, data = mtcars)
               })
```

The final step is to run the operation to perform one of the available actions. In this example, we launch a print dialog:

```r
print_op$run(action = "print-dialog", parent = NULL)
```

When the user confirms the dialog, the draw-page handler is invoked, and the rendered page is sent to the printer.

### Example 8.12: The manipulate package in RGtk2

RStudio™ is an excellent IDE for R that provides a similar interface whether run on any of its supported operating systems or through a web browser. Accompanying the IDE is an R package manipulate that provides a convenient means to create simple graphical interfaces for plotting. As RStudio leverages web technologies to render its widgets and there is no public interface, the package is not available for non-RStudio users. Too bad. This example shows how we can use RGtk2 to provide a similar interface. In the example, we borrow liberally from the manipulate code, which is released under an AGPL license. Although we don’t show the entire code here, the ProgGUIinR package contains it all.

The manipulate package uses environments to store state etc. Here we use reference classes, as they allow for a more structured programming interface.

A typical use of manipulate (Figure 8.7) is along the lines of the following example from the manipulate help pages:

```r
manipulate(## expression
           plot(cars, xlim = c(x.min, x.max), type = type,
                axes = axes, ann = label),
           ## controls
           x.min = slider(0, 15),
           x.max = slider(15, 30, initial = 25),
           type = picker("p", "l", "b", "c", "o", "h", "s"),
           axes = checkbox(TRUE, label = "Draw Axes"),
```
