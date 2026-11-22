

The SAS System

| 观察数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |

## 第 6 章：打印技巧

- 无布局的多列输出
- 分页和页面方向
  - 更改页面方向
  - 控制分页
- ODS PDF 中的样式
  - 使用基于 CSS 的样式
  - 安装自定义字体
  - 添加背景图像和水印效果
- 创建表格位图
- 向 PDF 文档添加元数据
- 创建安全的 PDF 文档
- 指定初始 PDF 页面视图

打印目标实际上是一组可以输出 PDF、Postscript 或 PCL 的目标。大多数人可能最常使用 PDF 目标，但此处讨论的技巧适用于大多数输出类型，除非另有说明。

### 无布局的多列输出

如果您只希望打印输出中包含多个列，则无需使用 ODS 的布局功能；简单的 COLUMNS= 选项可能就是您所需的全部。使用 COLUMNS= 的基本语法如下。

```
ODS PDF COLUMNS = integer;
```

如您所见，这非常简单。以下是一个小型测试用例。

```
ODS PDF COLUMNS=3;
PROC PRINT DATA=sashelp.cars NOOBS;
    VAR make model;
RUN;
ODS PDF CLOSE;
```

图 6.1 显示了上述代码的输出。

### 图 6.1：使用 COLUMNS= 的多列输出

The SAS System

| 制造商 | 型号 | 制造商 | 型号 | 制造商 | 型号 |
|---|---|---|---|---|---|
| Acura | MDX | BMW | 530i 4dr | Chevrolet | Malibu LS 4dr |
| Acura | RSX Type S 2dr | BMW | 545i 4dr | Chevrolet | Monte Carlo LS 2dr |
| Acura | TSX 4dr | BMW | 745i 4dr | Chevrolet | Impala LS 4dr |
| Acura | TL 4dr | BMW | 745Li 4dr | Chevrolet | Impala SS 4dr |
| Acura | 3.5 RL 4dr | BMW | M3 coupe 2dr | Chevrolet | Malibu LT 4dr |
| Acura | 3.5 RL w/Navigation 4dr | BMW | M3 convertible 2dr | Chevrolet | Monte Carlo SS 2dr |
| Acura | NSX coupe 2dr manual S | BMW | 24 convertible 2.5i 2dr | Chevrolet | Astro |
| Audi | A4 1.8T 4dr | BMW | 24 convertible 3.0i 2dr | Chevrolet | Venture LS |
| Audi | A4 1.8T convertible 2dr | BMW | 325i Sport | Chevrolet | Corvette 2dr |

您可以拥有的列数没有技术限制，但必须将其保持在足够低的数量，以便表格适合可用空间，页面上的列将被等分。

### 分页和页面方向

ODS PDF 对分页和页面方向提供了大量控制。分页通常由过程控制，但 ODS PDF 允许您覆盖过程行为。此外，ODS PDF 允许您按页面控制页面方向。以下各节将介绍这些技术。

### 更改页面方向

控制页面方向已有段时间了。但是，在 SAS 9.3 中，您可以在每个过程后更改方向。更改方向的选项可在系统 OPTIONS 语句上使用，而不是 ODS PDF 语句。语法为：

```
OPTIONS ORIENTATION = PORTRAIT | LANDSCAPE ;
```

在过程之间更改方向只是将过程代码与 OPTIONS ORIENTATION= 选项交错使用的问题。以下是一个简单示例。

```
OPTIONS ORIENTATION=PORTRAIT;
```

```
ODS PDF;
```

```
PROC PRINT DATA=sashelp.class;
```

```
RUN;
OPTIONS ORIENTATION=LANDSCAPE;
ODS SELECT variables;
PROC CONTENTS DATA=sashelp.class;
RUN;
OPTIONS ORIENTATION=PORTRAIT;
PROC MEANS DATA=sashelp.class;
VAR AGE HEIGHT WEIGHT;
RUN;
ODS PDF CLOSE;
```

图 6.2 显示了上述代码的输出。已向下滚动，以便您可以在窗口中看到所有三页的部分内容。

### 图 6.2：在文件中更改页面方向

| 观察数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 14 | Mary | F | 15 | 66.3 | 112.0 |
| 15 | Philip | M | 16 | 72.0 | 150.0 |
| 16 | Robert | M | 12 | 64.8 | 128.0 |
| 17 | Ronald | M | 15 | 67.0 | 133.0 |
| 18 | Thomas | M | 11 | 57.5 | 85.0 |
| 19 | William | M | 15 | 66.5 | 112.0 |

SAS 系统 CONTENTS 过程

| # | 变量 | 类型 | 长度 |
|---|---|---|---|
| 3 | Age | Num | 8 |
| 4 | Height | Num | 8 |
| 1 | Name | Char | 8 |
| 2 | Sex | Char | 1 |
| 5 | Weight | Num | 8 |

SAS 系统 MEANS 过程

| 变量 | 观察数 | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|
| Age | 19 | 13.3157895 | 1.4506722 | 11.0000000 | 16.0000000 |
| Height | 19 | 62.3368421 | 5.1270752 | 51.5000000 | 72.0000000 |
| Weight | 19 | 100.0263158 | 22.7730335 | 50.5000000 | 150.0000000 |

### 控制分页

默认情况下，过程控制分页。通常每个过程前都有一个分页，但过程也可能在各种情况下插入分页。根据您获得的分页数量，由于过程后的额外空白区域，您的输出可能会包含许多不需要的页面。您也可能希望插入自己的分页，而不是由过程选择的分页。如果要消除一些额外的空白区域或手动插入分页，可以使用 STARTPAGE= 选项。

STARTPAGE= 选项接受三个值：YES、NO 和 NOW。YES 是默认值，允许分页在其自然位置发生。NO 表示您不希望任何由过程指示的分页。NOW 是您用于调用手动分页的值。

由于您已经知道 STARTPAGE=YES 的样子（它是默认值），我们将查看使用 STARTPAGE=NO 的一些输出。

```
ODS PDF STARTPAGE=NO;
```

```
PROC PRINT DATA=sashelp.class(OBS=2);
RUN;
```

```
PROC PRINT DATA=sashelp.cars(OBS=2);
VAR make model type msrp invoice;
RUN;
```

```
PROC PRINT DATA=sashelp.shoes(OBS=2);
RUN;
```

```
ODS PDF CLOSE;
```

图 6.3 显示了输出。

### 图 6.3：使用 STARTPAGE=NO 抑制分页

![](img/04d1444625f83101f990f6a952c7f087_125_0.png)

让我们生成相同的报告，但使用 STARTPAGE=NOW 添加手动分页。

```
ODS PDF STARTPAGE=NO;
```

```
PROC PRINT DATA=sashelp.class(OBS=2);
RUN;
```

```
PROC PRINT DATA=sashelp.cars(OBS=2);
VAR make model type msrp invoice;
RUN;
```

```
ODS PDF STARTPAGE=NOW;
```

```
PROC PRINT DATA=sashelp.shoes(OBS=2);
RUN;
```

```
ODS PDF CLOSE;
```

图 6.4 显示了此代码的输出。

### 图 6.4：使用 STARTPAGE=NOW 的手动分页

The SAS System

| 观察数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |

| 观察数 | 型号 | 类型 | 建议零售价 | 发票价 |
|---|---|---|---|---|
| 1 | Acura MDX | SUV | $36,645 | $33,337 |
| 2 | Acura RDX Type S 2-dr | Sedan | $23,020 | $21,761 |

The SAS System

| 观察数 | 区域 | 产品 | 子公司 | 商店数 | 销售额 | 库存 | 退货 |
|---|---|---|---|---|---|---|---|
| 1 | Africa | Boot | Addis Ababa | 12 | $20,761 | $101,821 | $790 |
| 2 | Africa | Men's Casual | Addis Ababa | 4 | $67,242 | $118,626 | $2,284 |

请注意，在表格之间抑制分页时，您也会抑制可能出现在那里的标题和页脚，因为正是分页本身导致了这些内容的出现。

### ODS PDF 中的样式

每个 ODS 目标都有其自身可用于样式的技术。本节介绍一些 ODS PDF 特定的技术。

### 使用基于 CSS 的样式

包含此技巧是因为大多数人假设 CSSSTYLE= 选项仅适用于 HTML，因为 CSS 通常被视为“Web 技术”。但是，在 ODS 中，CSS 只是样式属性的另一种语法。CSS 选择器语法可能是为 HTML 和 XML 编写的，但在 ODS 中可以找到对应内容（请参阅“样式技巧”中的“显示 ODS 的文档对象模型”）。

使用 ODS DOM，我们可以创建应用于 PDF 区域的 CSS 选择器，就像在 HTML 中一样。ODS PDF DOM 中的大多数元素和结构与 ODS HTML DOM 相同，因此这更加容易。以下是“创建简单 CSS 样式”技巧中使用的相同 CSS 代码。

```
.body {
font: 11pt arial;
background-color: white;
color: black;
}
```

```
.systemtitle, .systemfooter {
font: bold 13pt arial;
color: #0000bd;
}
```

```
.table, .data, .header, .rowheader, .footer, .rowfooter {
border-spacing: 0;
border-collapse: collapse;
border: 1px solid #5e5e5e;
font: 11pt arial;
color: black;
padding: 7px;
}
```

```
.header, .rowheader, .footer, .rowfooter {
font-size: 12pt;
font-weight: bold;
color: #0000bd;
}
```

