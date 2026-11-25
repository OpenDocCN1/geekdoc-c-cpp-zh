the output format is LaTeX.

+   out. extra: (NULL; character) Extra options for figures. It can be an arbitrary string, to be inserted in \include graphics[] in LaTeX output (e.g., out. extra = 'angle=90' to rotate the figure by 90 degrees), or  in HTML output (e.g., out. extra = 'style="border:5px solid orange;"' ).

+   fig. retina: (1; numeric) This option only applies to HTML output. For Retina displays, 8 setting this option to a ratio (usually 2) will change the chunk option dpi to dpi * fig. retina, and out.width to fig.width * dpi / fig. retina internally. For example, the physical size of an image is doubled, and its display size is halved when fig. retina = 2.

+   resize.width, resize.height: (NULL; character) The width and height to be used in \ resizebox{} in LaTeX output. These two options are not needed unless you want to resize TikZ graphics, because there is no natural way to do it. However, according to the tikzDevice authors, TikZ graphics are not meant to be resized, to maintain consistency in style with other text in LaTeX. If only one of them is NULL, ! will be used (read the documentation of graphics if you do not understand this).

7https://yihui.org/knitr/demo/framed/
8http://en.wikipedia.org/wiki/Retina_Display

+   fig. align: ('default'; character) Alignment of figures in the output document. Possible values are default, left, right, and center. The default is not to make any alignment adjustments.

+   fig. link: (NULL; character) A link to be added onto the figure.

+   fig. env: ('figure'; character) The LaTeX environment for figures, e.g., you may set fig. env = 'marginfigure' to get \ begin {marginfigure}. This option requires fig. cap be specified.

+   fig. cap: (NULL; character) A figure caption.

+   fig. scap: (NULL; character) A short caption. This option is only meaningful to LaTeX output. A short caption is inserted in \ caption[], and usually displayed in the “List of Figures” of a PDF document.

+   fig. lp: ('fig: '; character) A label prefix for the figure label to be inserted in \ label{}. The actual label is made by concatenating this prefix and the chunk label, e.g., the figure label for ``` {r, foo-plot} will be fig: foo-plot by default.

+   fig. pos: (" ; character) A character string for the figure position arrangement to be