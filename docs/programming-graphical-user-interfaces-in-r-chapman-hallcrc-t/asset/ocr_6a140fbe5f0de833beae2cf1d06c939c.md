active, we must first embed it within a GtkEventBox, which provides the GdkWindow.

# Images

It is often said that a picture can be worth a thousand words. Applying this to a GUI, good images can be worth thousands of screen pixels, as they can compactly represent ideas and actions. GtkImage is the widget that displays images. The constructor gtkImage creates images from various in-memory image representations, files, and other sources. Images can be loaded after construction, as well. For example, the setFromFile method loads an image from a file.

# Example 8.5: Using a pixmap to present graphs

This example shows how to use a GtkImage object to embed a graphic within Rgtk2, using the cairoDevice package. The basic idea is to draw onto an off-screen pixmap using cairoDevice and then to construct a GtkImage from the pixmap.

We begin by creating a window of a certain size.

```
window <- gtkWindow(show = FALSE)
window$setTitle("Graphic window")
window$setSizeRequest(400, 400)
hbox <- gtkHBox(); window$add(hbox)
window$showAll()
```

The size of the image is taken as the size allocated to the box hbox. This allows the window to be resized prior to drawing the graphic. Unlike an interactive device, after drawing, this graphic does not resize itself when the window resizes.

```
theSize <- hbox$getAllocation()$allocation
width <- theSize$width; height <- theSize$height
```

We create a GdkPixmap of the correct dimensions and initialize an R graphics device that targets the pixmap. A simple histogram is then plotted using base R graphics.

```
require(cairoDevice)
pixmap <- GdkPixmap(drawable = NULL,
                    width = width, height = height, depth=24)
asCairoDevice(pixmap)
hist(rnorm(100))
```

The final step is to create the GtkImage widget to display the pixmap:

```
image <- gtkImage(pixmap = pixmap)
hbox$packStart(image, expand = TRUE, fill = TRUE)
```