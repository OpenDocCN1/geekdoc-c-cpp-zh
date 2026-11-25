

jpeg, tiff, cairo_pdf, CairoJPEG, CairoPNG, cairo_pdf, cairo_png, svglite, ragg_png, tikz，等等。有关完整列表，请参见 names(knitr:::auto_exts)。除这些设备外，您还可以提供一个字符串，作为形式为 function(filename, width, height) 的函数的名称。图像大小的单位始终为英寸（即使是位图设备，其中 DPI 用于在像素和英寸之间转换）。

块选项 dev、fig.ext、fig.width、fig.height 和 dpi 可以是向量（较短的会被循环使用），例如，dev = c('pdf', 'png') 会为同一图表创建一个 PDF 文件和一个 PNG 文件。

- dev.args: (NULL; list) 传递给设备的更多参数，例如，对于 dev = 'png'，dev.args = list(bg = 'yellow', pointsize = 10)。此选项取决于特定设备（请参阅设备文档）。当 dev 包含多个设备时，dev.args 可以是参数列表的列表，每个参数列表都会传递给各个设备，例如，dev = c('pdf','tiff')，dev.args = list(pdf = list(colormodel = 'cmyk', useDingbats = TRUE), tiff = list(compression = 'lzw'))。

- fig.ext: (NULL; character) 图形输出的文件扩展名。如果为 NULL，将从图形设备派生；详情请参见 knitr:::auto_exts。

- dpi: (72; numeric) 位图设备的 DPI（每英寸点数）（dpi * 英寸 = 像素）。

- fig.width, fig.height: (均为 7; numeric) 图表的宽度和高度（英寸），用于图形设备。

- fig.asp: (NULL; numeric) 图表的宽高比，即高度/宽度的比率。当指定 fig.asp 时，图表的高度（块选项 fig.height）将从 fig.width * fig.asp 计算得出。

- fig.dim: (NULL; numeric) 长度为 2 的数值向量，用于提供 fig.width 和 fig.height，例如，fig.dim = c(5, 7) 是 fig.width = 5, fig.height = 7 的简写。如果同时提供了 fig.asp 和 fig.dim，则 fig.asp 将被忽略（并发出警告）。

- out.width, out.height: (NULL; character) 输出文档中图表的宽度和高度，可以与其实际的 fig.width 和 fig.height 不同，即，图表可以在输出文档中缩放。根据输出格式，这两个选项可以采用特殊值。例如，对于 LaTeX 输出，它们可以是 .8 \\linewidth、3in 或 8cm；对于 HTML，它们可以是 300px。对于 .Rnw 文档，out.width 的默认值将更改为 \\maxwidth，该值在此页面上定义。它也可以是百分比，例如，当输出格式为 LaTeX 时，'40%' 将被翻译为 0.4\\linewidth。

- out.extra: (NULL; character) 图形的额外选项。它可以是任意字符串，插入到 LaTeX 输出的 \include graphics[] 中（例如，out.extra = 'angle=90' 将图形旋转 90 度），或插入到 HTML 输出中（例如，out.extra = 'style="border:5px solid orange;"'）。

- fig.retina: (1; numeric) 此选项仅适用于 HTML 输出。对于 Retina 显示屏，将此选项设置为比率（通常为 2）会在内部将块选项 dpi 更改为 dpi * fig.retina，并将 out.width 更改为 fig.width * dpi / fig.retina。例如，当 fig.retina = 2 时，图像的物理尺寸加倍，而显示尺寸减半。

- resize.width, resize.height: (NULL; character) LaTeX 输出中 \resizebox{} 使用的宽度和高度。除非您想调整 TikZ 图形的大小，否则不需要这两个选项，因为没有自然的方法来做到这一点。但是，根据 tikzDevice 作者的说法，TikZ 图形不打算调整大小，以保持与 LaTeX 中其他文本的样式一致。如果其中一个为 NULL，则将使用另一个（如果您不理解这一点，请阅读图形文档）。

7 https://yihui.org/knitr/demo/framed/
8 http://en.wikipedia.org/wiki/Retina_Display

- fig.align: ('default'; character) 输出文档中图形的对齐方式。可能的值为 default、left、right 和 center。默认值是不进行任何对齐调整。

- fig.link: (NULL; character) 要添加到图形上的链接。

- fig.env: ('figure'; character) 图形的 LaTeX 环境，例如，您可以设置 fig.env = 'marginfigure' 以获得 \begin{marginfigure}。此选项要求指定 fig.cap。

- fig.cap: (NULL; character) 图形标题。

- fig.scap: (NULL; character) 简短标题。此选项仅对 LaTeX 输出有意义。简短标题将插入到 \caption[] 中，并通常显示在 PDF 文档的“图形列表”中。

- fig.lp: ('fig: '; character) 要插入到 \label{} 中的图形标签的前缀。实际标签是通过连接此前缀和块标签生成的，例如，```{r, foo-plot} 的图形标签默认情况下将是 fig: foo-plot。

- fig.pos: ("; character) 用于 \begin{figure}] 中的图形位置安排的字符串。

- fig.subcap: (NULL) 子图形的标题。当块中有多个图表，且 fig.subcap 和 fig.cap 均不为 NULL 时，\subfloat{} 将用于各个图表（您需要在前言中添加 \usepackage{subfig}）。有关示例，请参见 067-graphics-options.Rnw⁹。

- fig.ncol: (NULL; integer) 子图形的列数；有关示例，请参见此问题¹⁰（请注意，fig.ncol 和 fig.sep 仅适用于 LaTeX 输出）。

- fig.sep: (NULL; character) 要插入到子图形之间的分隔符字符向量。当指定 fig.ncol 时，fig.sep 默认为一个字符向量，其中每个第 N 个元素为 \newline（其中 N 为列数），例如，fig.ncol = 2 表示 fig.sep = c("", "", '\\newline', "", "", '\\newline', "", ...)。

⁹ https://github.com/yihui/knitr-examples/blob/master/067-graphics-options.Rnw
¹⁰ https://github.com/yihui/knitr/issues/1327#issuecomment-346242532

- fig.process: (NULL; function) 用于后处理图形文件的函数。它应接受图形文件的路径，并返回要插入到输出中的图形的（新）路径。如果函数包含 options 参数，则块选项列表将传递给此参数。

- fig.showtext: (NULL; logical) 如果为 TRUE，则在绘制图表之前调用 showtext::showtext_begin()。详情请参见 showtext¹¹ 包的文档。

- external: (TRUE; logical) 是否外部化 tikz 图形（预编译 tikz 图形为 PDF）。它仅用于 tikzDevice 包中的 tikz() 设备（即，当 dev='tikz' 时），并且可以节省 LaTeX 编译时间。

- sanitize: (FALSE; character) 是否对 tikz 图形进行净化（转义特殊 LaTeX 字符）。请参阅 tikzDevice 包的文档。

有两个隐藏选项并非设计用于用户设置：fig.cur（当有多个图形时的当前图形编号或索引），以及 fig.num（块中图形的总数）。这两个选项的目的是帮助 knitr 处理多个图形以及动画的文件名。在某些情况下，我们可以利用它们使用手动保存的图表文件将动画写入输出中（有关示例，请参见图形手册¹²）。

¹¹ http://cran.rstudio.com/package=showtext
¹² https://github.com/yihui/knitr/releases/download/doc/knitr-graphics.pdf

## A.1.6 动画

- interval: (1; numeric) 动画帧之间的时间间隔（秒数）。

- animation.hook: (knitr::hook_ffmpeg_html; function 或字符) 用于在 HTML 输出中创建动画的钩子函数；默认钩子使用 FFmpeg 将图像转换为 WebM 视频。
  - 另一个钩子函数是基于 gifski¹³ 包的 knitr::hook_gifski，用于创建 GIF 动画。
  - 此选项还可以采用字符串 'ffmpeg' 或 'gifski' 作为相应钩子函数的简写，例如，animation.hook = 'gifski' 表示 animation.hook = knitr::hook_gifski

¹³ https://cran.r-project.org/package=gifski

- aniopts: ('controls, loop'; character) 动画的额外选项；请参阅 LaTeX animate¹⁴ 包的文档。
- ffmpeg.bitrate: (1M; character) 传递给 FFmpeg 的 -b:v 参数，以控制 WebM 视频的质量。
- ffmpeg.format: (webm; character) FFmpeg 的视频格式，即视频的文件名扩展名。

## A.1.7 代码块

- code: (NULL; character) 如果提供，它将覆盖当前块中的代码。这允许我们以编程方式将代码插入当前块。例如，code = readLines('test.R') 将使用文件 test.R 的内容作为当前块的代码。
- ref.label: (NULL; character) 当前块的代码继承自其上的块标签的字符向量（有关块引用的示例，请参见¹⁵）。

## A.1.8 子文档

- child: (NULL; character) 要编译并输入到主文档中的子文档路径的字符向量。

## A.1.9 语言引擎

- engine: ('R'; character) 代码块的语言名称。可能的值可以在 names(knitr::knit_engines$get()) 中找到，例如 python、sql、julia、bash 和 c 等等。对象 knitr::knit_engines 可用于为其他语言设置引擎。

