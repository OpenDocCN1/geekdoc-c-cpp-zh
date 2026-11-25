

一些 R Markdown 输出格式（例如 html_document）的选项。可以使用 cat 引擎从 Rmd 写入此 CSS 文件。

下面的示例展示了如何从文档中的代码块生成文件 custom.css，并将文件路径传递给 html_document 格式的 css 选项：

```
---
title: "Create a CSS file from a code chunk"
output:
  html_document:
    css: custom.css
---
```

下面的代码块将被写入 ‘custom.css’，并在 Pandoc 转换过程中使用。

```
```{r cat, engine.opts = list(file = "my_custom.css")}
h2 {
  color: blue;
}
```
```

## 此标题将显示为蓝色

css 代码块方法与这种方法之间的唯一区别在于，前者将 CSS 代码原位写入（即代码块所在的位置），该位置位于输出文档的 <body> 标签内，而后者将 CSS 写入输出文档的 <head> 区域。输出文档中不会有任何实际的视觉差异。

## 15.6.2 在前言中包含 LaTeX 代码

在第 6.1 节中，我们介绍了如何将 LaTeX 代码添加到前言中，这需要一个外部 .tex 文件。该文件也可以从 Rmd 生成，下面是一个示例：

```
---
title: "Create a .tex file from a chunk"
author: "Jane Doe"
classoption: twoside
output:
  pdf_document:
    includes:
      in_header: preamble.tex
---
```

```
# How it works

Write a code chunk to a file ‘preamble.tex’ to define the header and
footer of the PDF output document:

```{cat, engine.opts=list(file = 'preamble.tex')}
\usepackage{fancyhdr}
\usepackage{lipsum}
\pagestyle{fancy}
\fancyhead[CO,CE]{This is fancy header}
\fancyfoot[CO,CE]{And this is a fancy footer}
\fancyfoot[LE,RO]{The page}
\fancypagestyle{plain}\pagestyle{fancy}
```

\lipsum[1-15]

# More random content

\lipsum[16-30]
```

在上面的 cat 代码块中的 LaTeX 代码中，我们已定义了 PDF 文档的页眉和页脚。如果还想在页脚中显示作者姓名，可以在另一个 cat 代码块中将作者信息追加到 preamble.tex，选项为 engine.opts = list(file = 'preamble.tex', append = TRUE) 和 code = sprintf('\\fancyfoot[LO,RE]{%s}', rmarkdown::metadata$author)。要理解其工作原理，请回顾本节前面提到的 engine.opts 会传递给 base::cat()（因此 append = TRUE 会较早传递给 cat()），你可以通过阅读第 16.2 节来理解代码块选项 code。

## 15.6.3 将 YAML 数据写入文件并同时显示

默认情况下，cat 代码块的内容不会在输出文档中显示。如果你还想在写出后显示它，请将代码块选项 class.source 设置为语言名称。语言名称用于语法高亮。在下面的示例中，我们指定语言为 yaml：

```
```{cat, engine.opts=list(file='demo.yml'), class.source='yaml'}
a:
  aa: "something"
  bb: 1
b:
  aa: "something else"
  bb: 2
```
```

其输出显示如下，同时也生成了文件 demo.yml。

```
a:
  aa: "something"
  bb: 1
b:
  aa: "something else"
  bb: 2
```

为了证明文件 demo.yml 确实已生成，我们可以尝试使用 **yaml** 包（Stephens et al., 2020）将其读入 R：

```
xfun::tree(yaml::read_yaml("demo.yml"))
```

```
## List of 2
##  $ a:List of 2
##   ..- attr* aa= chr "something"
##   ..- attr* bb= int 1
##  $ b:List of 2
##   ..- attr* aa= chr "something else"
##   ..- attr* bb= int 2
```

## 15.7 运行 SAS 代码

你可以使用 sas 引擎运行 SAS（https://www.sas.com）代码。你需要确保 SAS 可执行文件位于环境变量 PATH 中，或者（如果你不知道 PATH 是什么）通过代码块选项 engine.path 提供 SAS 可执行文件的完整路径，例如 engine.path = "C:\\Program Files\\SASHome\\x86\\SASFoundation\\9.3\\sas.exe"。下面是一个打印 "Hello World" 的示例：

```
```{sas}
data _null_;
put 'Hello, world! ';
run;
```
```

## 15.8 运行 Stata 代码

如果已安装 Stata，可以使用 stata 引擎运行 Stata（https://www.stata.com）代码。除非可以通过环境变量 PATH 找到 stata 可执行文件，否则你需要通过代码块选项 engine.path 指定可执行文件的完整路径，例如 engine.path = "C:/Program Files(x86)/Stata15/StataSE-64.exe"。下面是一个快速示例：

```
```{stata}
sysuse auto
summarize
```
```

**knitr** 中的 stata 引擎功能相当有限。Doug Hemken 在 **Statamarkdown** 包中对其进行了大幅扩展，该包可在 GitHub 上找到：https://github.com/Hemken/Statamarkdown。你可以通过在线搜索“Stata R Markdown”来找到关于该包的教程。

## 15.9 使用 Asymptote 创建图形

Asymptote（https://asymptote.sourceforge.io）是一种用于矢量图形的强大语言。如果已安装 Asymptote（有关安装说明请参阅其网站），可以使用 asy 引擎在 R Markdown 中编写和运行 Asymptote 代码。下面的示例复制自仓库 https://github.com/vectorgraphics/asymptote，其输出如图 15.1 所示：

```
import graph3;
import grid3;
import palette;
settings.prc = false;
currentprojection=orthographic(0.8,1,2);
size(500, 400,IgnoreAspect);
real f(pair z) {return cos(2*pi*z.x)*sin(2*pi*z.y);}
surface s=surface(f,(-1/2, -1/2),(1/2,1/2),50,Spline);
surface S=planeproject(unitsquare3)*s;
S.colors(palette(s.map(zpart),Rainbow()));
draw(S,nolight);
draw(s,lightgray+opacity(0.7));
grid3(XYZgrid);
```

请注意，对于 PDF 输出，你可能需要一些额外的 LaTeX 包，否则可能会出现如下错误：

! LaTeX Error: File 'ocgbase.sty' not found.

![](img/50df2e4cd922aed887181e4d3351916e_272_0.png)

图 15.1：使用 Asymptote 制作的 3D 图形。

如果发生此类错误，请参见第 1.3 节了解如何安装缺失的 LaTeX 包。

在上面的 asy 代码块中，我们使用了设置 settings.prc = false。如果没有此设置，当输出格式为 PDF 时，Asymptote 会生成交互式 3D 图形。但是，交互式图形只能在 Acrobat Reader 中查看。如果你使用 Acrobat Reader，可以与图形进行交互。例如，可以用鼠标旋转图 15.1 中的 3D 表面。

### 15.9.1 在 R 中生成数据并在 Asymptote 中读取

下面我们展示一个示例，首先将 R 中生成的数据保存到 CSV 文件中（下面是一个 R 代码块）：

```
```r
x <- seq(0, 5, length.out = 100)
y <- sin(x)
writeLines(paste(x, y, sep = ","), "sine.csv")
```
```

然后在 Asymptote 中读取它，并根据数据绘制图形，如图 15.2 所示（下面是一个 asy 代码块）：

```
```asy
import graph;
size(400, 300, IgnoreAspect);
settings.prc = false;
// import data from csv file
file in=input("sine.csv").line().csv();
real[][] a=in.dimension(0,0);
a=transpose(a);
// generate a path
path rpath = graph(a[0], a[1]);
path lpath = (1,0)--(5,1);
// find intersection
pair pA=intersectionpoint(rpath,lpath);
// draw all
draw(rpath,red);
draw(lpath,dashed + blue);
dot("$\delta$",pA,NE);
xaxis("$x$", BottomTop, LeftTicks);
yaxis("$y$", LeftRight, RightTicks);
```
```

## 15.10 使用 Sass/SCSS 设置 HTML 页面样式

Sass（https://sass-lang.com）是一种 CSS 扩展语言，允许你以比纯 CSS 灵活得多的方式创建 CSS 规则。如果有兴趣学习，请参阅其官方文档。

![](img/50df2e4cd922aed887181e4d3351916e_274_0.png)

图 15.2：将数据从 R 传递到 Asymptote 以绘制图形。

R 包 sass（Cheng et al., 2020）可用于将 Sass 编译为 CSS。基于 sass 包，knitr 包含两种语言引擎：sass 和 scss（分别对应 Sass 和 SCSS 语法），用于将代码块编译为 CSS。下面是一个 scss 代码块，其代码块标题为 ```` {scss}：

```
$font-stack: "Comic Sans MS", cursive, sans-serif;
$Primary-color: #00FF00;
.book.font-family-1 {
  font: 100% $font-stack;
  color: $Primary-color;
}
```

