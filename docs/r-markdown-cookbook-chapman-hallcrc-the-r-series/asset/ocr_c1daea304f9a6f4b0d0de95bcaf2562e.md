jpeg, tiff, calro_pdf, CalroJPEG, CalroPNG, Calro_pdf, Calro_png, svglite, ragg_png, tikz, and so on. See names (knitr:: :auto_exts) for the full list. Besides these devices, you can also provide a character string that is the name of a function of the form function (filename, width, height). The units for the image size are always inches (even for bitmap devices, in which DPI is used to convert between pixels and inches).

The chunk options dev, fig. ext, fig.width, fig. height, and dpi can be vectors (shorter ones will be recycled), e.g., dev = c('pdf ', 'png') creates a PDF and a PNG file for the same plot.

+   • dev. args: (NULL; list) More arguments to be passed to the device, e.g., dev. args = list (bg ='yellow', poi ntsi ze = 10) for dev ='png'. This option depends on the specific device (see the device documentation). When dev contains multiple devices, dev.args can be a list of lists of arguments, and each list of arguments is passed to each individual device, e.g., dev = c('pdf','tiff'), dev.args = list(pdf = list(colormodel ='cmyk' , useDingbats = TRUE), tiff = list (compression ='lzw')).

+   • fig.ext: (NULL; character) File extension of the figure output. If NULL, it will be derived from the graphical device; see knitr:: :auto_exts for details.

+   • dpi: (72; numeric) The DPI (dots per inch) for bitmap devices (dpi* inches = pixels).

+   • fig.width, fig. height: (both are 7; numeric) Width and height of the plot (in inches), to be used in the graphics device.

+   • fig. asp: (NULL; numeric) The aspect ratio of the plot, i.e., the ratio of height/width. When fig. asp is specified, the height of a plot (the chunk option fig.height) is calculated from fig.width * ig. asp.

+   • fig.dim: (NULL; numeric) A numeric vector of length 2 to provide fig.width and fig.height, e.g., fig.dim = c (5, 7) is a shorthand of fig.width = 5, fig.height = 7. If both fig. asp and fig.dim are provided, fig.asp will be ignored (with a warning).

+   • out.width, out. height: (NULL; character) Width and height of the plot in the output document, which can be different with its physical fig.width and fig. hegrit, i.e., plots can be scaled in the output document. Depending on the output format, these two options can take special values. For example, for LaTeX output, they can be. 8 \\linewl dth, 3in, or 8cm; for HTML, they may be 300px. For .Rnw documents, the default value for out.width will be changed to \\ maxwidth, which is defined on this page. It can also be a percentage, e.g., '40%' will be translated to 0.4\\ linewidth when