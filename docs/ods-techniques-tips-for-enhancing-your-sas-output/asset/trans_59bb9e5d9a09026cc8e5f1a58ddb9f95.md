

OWNER='password');

打开密码允许读取文件。所有者密码允许对其进行完全读写访问。每个密码可以单独指定，或者两者都可以设置。唯一的要求是，如果两者都使用，它们不能设置为相同的值。

除了PDFPASSWORD选项外，还必须指定PDFSECURITY=系统选项。该选项的值为HIGH、LOW和NONE。LOW安全性使用40位加密。HIGH安全性使用128位加密。您的选择取决于查看应用程序的支持和/或文件大小的增加（128位加密会导致比40位加密更大的文件）。

请注意，必须同时设置PDFPASSWORD=和PDFSECURITY=，才能启用文档的密码保护。以下是设置受密码保护的PDF文件的典型OPTIONS语句。

```
OPTIONS PDFSECURITY = HIGH
    PDFPASSWORD = ( OPEN = 'jury13spoon'
                    OWNER = 'candy#run' );
```

调用后，上述语句将导致ODS生成的所有PDF文档均为128位加密。读取访问密码是jury13spoon，读写访问密码是candy#run。

还有其他影响PDF文档访问的系统选项。PDFCOPY=选项允许您指定是否允许复制PDF文档中的内容。有关其他PDF选项的更多信息，请参阅SAS Base文档，例如SAS系统选项：参考。

## 指定初始PDF页面视图

除了上一条提示中讨论的PDF安全性之外，还有一个系统选项允许您设置PDF文档的初始页面视图。该选项称为PDFPAGEVIEW=，其值为DEFAULT、ACTUAL、FITPAGE、FITWIDTH和FULLSCREEN。ACTUAL将视图设置设置为100%。FITPAGE确保可见一整页。FITWIDTH设置视图，使页面宽度跨越整个窗口。FULLSCREEN导致文档以全屏模式打开。

以下是示例。

```
OPTIONS PDFPAGEVIEW=ACTUAL;
ODS PDF;
```

```
PROC PRINT DATA=sashelp.class;
RUN;

ODS PDF CLOSE;
```

在Adobe Reader中打开时，输出如图6.11所示。

### 图6.11：PDFPAGEVIEW设置为ACTUAL的ODS PDF

![](img/04d1444625f83101f990f6a952c7f087_137_0.png)

如果将PDFPAGEVIEW=的值更改为FITPAGE，则得到图6.12所示的输出。

### 图6.12：PDFPAGEVIEW设置为FITPAGE的ODS PDF

## SAS系统

| 观察 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | James | M | 12 | 57.3 | 83.0 |
| 7 | Jane | F | 12 | 59.8 | 84.5 |
| 8 | Janet | F | 15 | 62.5 | 112.5 |
| 9 | Jeffrey | M | 13 | 62.5 | 84.0 |
| 10 | John | M | 12 | 59.0 | 99.5 |
| 11 | Joyce | F | 11 | 51.3 | 50.5 |
| 12 | Judy | F | 14 | 64.3 | 90.0 |
| 13 | Louise | F | 12 | 56.3 | 77.0 |
| 14 | Mary | F | 15 | 66.5 | 112.0 |
| 15 | Philip | M | 16 | 72.0 | 150.0 |
| 16 | Robert | M | 12 | 64.8 | 128.0 |
| 17 | Ronald | M | 15 | 67.0 | 133.0 |
| 18 | Thomas | M | 11 | 57.5 | 85.0 |
| 19 | William | M | 15 | 66.5 | 112.0 |

## 第7章：Excel技巧

- 比较ODS Excel格式
- TAGSETS.EXCELXP
- TAGSETS.MSOFFICE2K
- HTML
- TAGSETS.CSV
- 显示帮助
- 使用Excel格式
- 保留前导零
- 替代解决方案
- TAGSETS.EXCELXP技巧
- 在TAGSETS.EXCELXP中使用Excel公式
- 手动控制工作表名称
- 在工作表名称中使用BY组信息
- 在Excel中使用图形输出
- 在PROC TABULATE中防止单元格合并
- 更多Excel Tagsets在线

实际上，有几种方法可以将ODS输出导入Excel。主要方法是TAGSETS.EXCELXP目标、TAGSETS.MSOFFICE2K目标，以及将ODS HTML导入Excel。每种方法都有优缺点，因此您可能需要根据当前的报告需求选择一种。TAGSETS.EXCELXP是唯一生成实际Excel文档的目标。其他两种只是被导入的HTML变体。

### 比较ODS Excel格式

您还记得简介中介绍的几种创建用于Excel的ODS输出的方法。那么，您如何知道该使用哪一种呢？本节描述了每种方法的功能。根据您的需求，此列表应该为您提供一个良好的起点。

### TAGSETS.EXCELXP

作为Excel输入格式，TAGSETS.EXCELXP是受支持最好的ODS输出。它具有许多通过OPTIONS(...)选项公开的功能（有关如何显示这些选项，请参见下一条提示）。它支持多工作表工作簿、嵌入Excel格式和公式的方法、大量打印设置选项以及许多用于控制标题/脚注行为的选项。缺点是，它不支持任何类型的图像（由于所使用的XML文件格式的限制）。

### TAGSETS.MSOFFICE2K

TAGSETS.MSOFFICE2K输出实际上是HTML，其中添加了一些额外信息，以帮助Excel正确导入文档，并为格式和公式等本机Excel功能添加支持。它与样式和图像配合使用效果良好。它还允许您嵌入本机Excel格式，但不会创建多个工作表。

### HTML

使用ODS HTML将数据输入Excel更多是一种不得已的办法。Excel会导入文件，但不会涉及任何本机Excel功能。

### TAGSETS.CSV

您可以用来将数据导入Excel的另一种格式是来自TAGSETS.CSV的逗号分隔值（CSV）。这是一种非常简化的方法，因为您将无法获得任何样式信息、图表或本机Excel功能。

### 显示帮助

用于创建Excel输出的所有三个目标（TAGSETS.EXCELXP、TAGSETS.MSOFFICE2K和HTML）都具有用于显示选项的内置帮助系统。HTML和TAGSETS.MSOFFICE2K没有太多内容可显示，但TAGSETS.EXCELXP有几十个选项。显示帮助信息的语法如下。

```
ODS TAGSETS.EXCELXP OPTIONS(DOC='help') FILE='help.xml';
```

```
ODS TAGSETS.MSOFFICE2K OPTIONS(DOC='help')
FILE='help.xls';
```

```
ODS HTML OPTIONS(DOC='help');
```

前两个中的FILE=选项是必需的，尽管此时我们并未生成任何输出。请注意，此帮助信息仅适用于在OPTIONS(...)选项中指定的选项，而不适用于FILE=、STYLE=等语句选项。

### 使用Excel格式

使用本机Excel格式通常是人们在将ODS输出导出到Excel时想要做的第一件事。幸运的是，TAGSETS.EXCELXP和TAGSETS.MSOFFICE2K都有方法可让您将真正的Excel格式传递给文档以供Excel使用。然而，这两种方法有些不同。

对于TAGSETS.EXCELXP，将格式传递给文档的方法是使用TAGATTR=样式属性。这是一个带引号的字符串，除了格式之外还接受各种本机Excel构造。将格式传递给文档的语法如下。

```
TAGATTR = "format:excel-format"
```

此样式属性如何应用于报告中的相应列取决于您使用的过程。每个Base报告过程都有自己的语法来应用样式覆盖。本示例将使用PROC PRINT。

```
ODS TAGSETS.EXCELXP FILE='test.xml';
```

```
PROC PRINT DATA=sashelp.class;
    VAR name / STYLE(COLUMN)={TAGATTR='format:@'};
    VAR age / STYLE(COLUMN)={TAGATTR='format:###'};
    VAR height / STYLE(COLUMN)={TAGATTR='format:###.00'};
    VAR weight / STYLE(COLUMN)={TAGATTR='format:###.00'};
RUN;
```

```
ODS TAGSETS.EXCELXP CLOSE;
```

### 图7.1：在TAGSETS.EXCELXP中使用本机Excel格式

![](img/04d1444625f83101f990f6a952c7f087_141_0.png)

对于TAGSETS.MSOFFICE2K，必须改用HTMLSTYLE=样式属性并配合mso-number-format参数。我们将制作一个类似上面的表格，但这次将使用PROC REPORT。

```
ODS TAGSETS.MSOFFICE2K FILE='test.xls';

PROC REPORT DATA=sashelp.class;
    DEFINE name /
        STYLE(COLUMN)={HTMLSTYLE='mso-number-format:\@'};
    DEFINE age /
        STYLE(COLUMN)={HTMLSTYLE='mso-number-format:###'};
    DEFINE height /
        STYLE(COLUMN)={HTMLSTYLE='mso-number-format:###.00'};
    DEFINE weight /
        STYLE(COLUMN)={HTMLSTYLE='mso-number-format:###.00'};
RUN;

ODS TAGSETS.MSOFFICE2K CLOSE;
```

### 图7.2：在TAGSETS.MSOFFICE2K中使用本机Excel格式

