
## 5.6 创建 RTF 输出

富文本格式（RTF）由 Microsoft 开发，用于文档交换。创建 RTF 输出后，可以将其复制到 Word 文档中，并像其他 Word 表格一样进行编辑或调整大小。将输出发送到 RTF 目标与发送到 HTML 目标类似，只是使用 ODS RTF 语句。

### ODS 语句

打开 RTF 文件的 ODS 语句的一般形式为

```text
ODS RTF FILE = 'filename.rtf' options;
```

与 HTML 不同，RTF 只有一种文件，即包含输出的文件。以下是此目标最常用的一些选项：

- **BODYTITLE** — 将标题和脚注放在 RTF 文档的主体部分，而不是放在 Word 页眉或页脚中。
- **COLUMNS = n** — 请求列式输出，其中 n 是列数。
- **SASDATE** — 默认情况下，RTF 输出顶部显示的日期和时间表示该文件上次在 Word 中打开或打印的时间。此选项指示 SAS 使用当前 SAS 会话或作业开始运行时的日期和时间。²
- **STARTPAGE = value** — 控制分页符。默认值 YES 会在过程之间插入分页符。值 NO 会关闭分页符。值 NOW 会在该处插入分页符。
- **STYLE = style-name** — 指定样式模板。默认值为 RTF。

以下语句指示 SAS 将输出发送到 RTF 目标，将结果保存在名为 AnnualReport.rtf 的文件中，并使用 SANSPRINTER 样式：

```text
ODS RTF FILE = 'AnnualReport.rtf' STYLE = SANSPRINTER;
```

ODS 语句是全局的，不属于 DATA 步或 PROC 步。但是，如果将它们放在错误的位置，它们将无法捕获所需的输出。放置第一个 ODS 语句的好位置是在希望捕获其输出的步（或多个步）之前。

以下是关闭 RTF 文件的 ODS 语句。

```text
ODS RTF CLOSE;
```

将此语句放在希望捕获其输出的步（或多个步）之后，并放在 RUN 语句之后。

### 示例

以下是有关选定鲸鱼和鲨鱼平均长度（以英尺为单位）的数据。

```text
beluga whale 15  dwarf shark .5  basking shark 30  humpback whale 50
whale shark 40  blue whale 100  killer whale 30  mako shark 12
```

以下程序生成两个输出：一个来自 PROC MEANS，一个来自 PROC PRINT。程序中有三个 ODS 语句：一个用于打开 RTF 文件，一个用于关闭过程标题，还有一个用于关闭 RTF 文件。

```sas
* Create an RTF file;
ODS RTF FILE = 'c:\MyRTFFiles\Marine.rtf' BODYTITLE STARTPAGE = NO;
ODS NOPROCTITLE;
DATA marine;
   INFILE 'c:\MyRawData\Lengths8.dat';
   INPUT Name $ Family $ Length @@;
RUN;
PROC MEANS DATA = marine MEAN MIN MAX;
   CLASS Family;
   TITLE 'Whales and Sharks';
RUN;
PROC PRINT DATA = marine;
RUN;
* Close the RTF file;
ODS RTF CLOSE;
```

以下是在 Microsoft Word 中查看 Marine.rtf 文件时的样子。由于指定了 BODYTITLE 选项，标题与表格一起显示，而不是显示在 Word 页眉中。STARTPAGE=NO 选项指示 SAS 不要在两个表格之间插入分页符。由于未指定样式，SAS 使用了默认样式 RTF。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_177_0.png)

2 如果启用了系统选项 DTRESET 并且使用了 SASDATE 选项，那么 SAS 将使用程序运行时的日期和时间，而不是 SAS 启动时的日期和时间。

## 5.7 创建 PDF 输出

PDF 目标以可移植文档格式创建输出，该格式由 Adobe Systems 开发，但后来成为文档交换的开放标准。PDF 目标是 ODS 目标的 PRINTER 系列的成员，该系列为高分辨率打印机生成输出。与大多数其他目标一样，生成 PDF 输出需要两个语句——一个用于打开目标，一个用于关闭目标。

### ODS 语句

打开 PDF 目标的 ODS 语句的一般形式为

```text
ODS PDF FILE = 'filename.pdf' options;
```

与 RTF 目标一样，PDF 目标只生成一种文件，即包含输出的文件。

此目标可用的选项包括

- `COLUMNS = n` 请求列式输出，其中 *n* 是列数。
- `STARTPAGE = value` 控制分页符。默认值 YES 会在过程之间插入分页符。值 NO 会关闭分页符。值 NOW 会在该处插入分页符。
- `STYLE = style-name` 指定样式模板。默认值为 PRINTER。

以下语句指示 SAS 创建 PDF 输出，将结果保存在名为 AnnualReport.pdf 的文件中，并使用 SANSPRINTER 样式。

```text
ODS PDF FILE = 'AnnualReport.pdf' STYLE = SANSPRINTER;
```

ODS 语句是全局的，不属于 DATA 步或 PROC 步。但是，如果将它们放在错误的位置，它们将无法捕获所需的输出。放置第一个 ODS 语句的好位置是在希望捕获其输出的步（或多个步）之前。

以下是关闭 PDF 文件的 ODS 语句。

```text
ODS PDF CLOSE;
```

将此语句放在希望捕获其输出的步（或多个步）之后，并放在 RUN 语句之后。

### 示例

以下是有关选定鲸鱼和鲨鱼平均长度（以英尺为单位）的数据。

```text
beluga whale 15  dwarf shark .5  basking shark 30  humpback whale 50
whale shark 40  blue whale 100  killer whale 30  mako shark 12
```

以下程序使用 MEANS 和 PRINT 过程生成输出。程序中有三个 ODS 语句：一个用于打开 PDF 文件，一个用于关闭过程标题，还有一个用于关闭 PDF 文件。

```sas
* Create the PDF file;
ODS PDF FILE = 'c:\MyPDFFiles\Marine.pdf' STARTPAGE = NO;
ODS NOPROCTITLE;
DATA marine;
INFILE 'c:\MyRawData\Lengths8.dat';
INPUT Name $ Family $ Length @@;
RUN;
PROC MEANS DATA = marine MEAN MIN MAX;
CLASS Family;
TITLE 'Whales and Sharks';
RUN;
PROC PRINT DATA = marine;
RUN;
* Close the PDF file;
ODS PDF CLOSE;
```

以下是在 Adobe Reader 中查看 Marine.pdf 文件时的样子。由于指定了 STARTPAGE=NO 选项，两个过程的输出显示在同一页上。由于未指定样式，SAS 使用了默认样式 PRINTER。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_179_0.png)

## 5.8 自定义标题和脚注

在 ODS 输出中，样式模板告诉 SAS 标题和脚注的外观。但是，通过在 TITLE 和 FOOTNOTE 语句中插入几个简单选项，可以轻松更改标题和脚注的外观。

TITLE 或 FOOTNOTE 语句的一般形式为

```text
TITLE options 'text-string-1' options 'text-string-2' ... options 'text-string-n';
FOOTNOTE options 'text-string-1' options 'text-string-2' ... options 'text-string-n';
```

文本可以拆分为多个部分，每个部分使用不同的选项。SAS 将按你键入的方式连接文本字符串，因此请务必包含任何必要的空格。每个选项适用于其后的文本字符串，并持续有效，直到为该选项指定另一个值，或直到语句结束。以下是你可以选择的主要选项：

- COLOR= 指定文本的颜色。
- BCOLOR= 指定文本背景的颜色。
- HEIGHT= 指定文本的高度。
- JUSTIFY= 请求两端对齐。
- FONT= 指定文本的字体。
- BOLD 使文本加粗。
- ITALIC 使文本倾斜。

### 颜色

COLOR= 选项指定文本的颜色。此语句

```text
TITLE COLOR=BLACK 'Black ' COLOR=GRAY 'Gray ' COLOR=LTGRAY 'Light Gray';
```

将生成以下标题：

黑色 灰色 浅灰色

SAS 支持数百种颜色，范围从原色——红色——到更冷门的颜色——LIGRP（浅灰偏紫红）。这些颜色可以按名称指定——BLUE——或按十六进制代码指定——#0000FF。事实上，SAS 识别六种以上的命名方案来指定颜色。² 如果颜色名称长度超过 8 个字符或包含嵌入空格，则需要用引号括起来。以井号开头的 RGB 十六进制代码也需要用引号括起来。如果要按名称指定颜色，以下是可以从一组基本颜色开始：AQUA、BLACK、BLUE、FUCHSIA、GREEN、GRAY、LIME、MAROON、NAVY、OLIVE、PURPLE、RED、SILVER、TEAL、WHITE、YELLOW。

### 背景颜色

BCOLOR= 选项指定背景颜色。此语句使用 RGB 十六进制代码：

```text
TITLE BCOLOR=#C0C0C0 'This Title Has a Gray Background';
```

并生成以下标题：

此标题具有灰色背景
