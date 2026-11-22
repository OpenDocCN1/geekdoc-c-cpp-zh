

background-color: #d4d4d4;
}

我们可以像使用 ODS HTML 一样轻松地将其与 ODS PDF 一起使用，方法是使用 CSSSTYLE= 选项。

```
ODS PDF CSSSTYLE='mystyle.css';
PROC PRINT DATA=sashelp.class(OBS=6);
RUN;
ODS PDF CLOSE;
```

图 6.5 显示了输出。

### 图 6.5: 将 CSSSTYLE= 与 ODS PDF 一起使用

![](img/04d1444625f83101f990f6a952c7f087_128_0.png)

您可能已经注意到，日期和页码的样式不够美观。这是因为上面的 CSS 中没有针对日期或页码的部分。我们可以轻松添加它们。

```
.pageno, .bodydate {
    font: italic 8pt arial;
}
```

图 6.6 显示了新的输出。

### 图 6.6: 带有样式日期和页码的 ODS PDF 输出

![](img/04d1444625f83101f990f6a952c7f087_129_0.png)

另一种确保所有内容都有字体的方法在 Style Tips 章节的“为打印机目标设置全局字体”技巧中有所描述。

## 安装自定义字体

如果在安装 SAS 后在系统中安装了新字体，则该字体可能无法立即用于打印机目标。要向 SAS 注册字体，您可以使用 PROC FONTREG。在 Windows 上，此过程非常简单：调用以下内容以重新加载系统中的所有字体。

```
PROC FONTREG MODE=ALL;
    FONTPATH 'c:\windows\fonts';
RUN;
```

此代码假设您的系统字体目录为 c:\windows\fonts。如果您不知道系统字体目录的路径，可以改为提交以下代码。

```
PROC FONTREG MODE=ALL;
    FONTPATH "%SYSGET(SYSTEMROOT)\fonts";
RUN;
```

%SYSGET(SYSTEMROOT) 宏调用将查找系统目录的位置。对于非 Windows 环境，您可以根据字体格式，使用 TRUETYPE 或 TYPE1 语句来替代 FONTPATH 语句。

```
PROC FONTREG MODE=ALL;
TRUETYPE '/path/to/my/fonts';
RUN;
```

运行 PROC FONTREG 后，您应该能够在 ODS 打印机目标中使用新字体。

## 添加背景图像和水印效果

可以将背景图像添加到文档中，以增加报告的趣味性或创建水印效果。当与 RGBA 颜色（在 Style Tips 章节中讨论）结合使用时，背景图像尤其有效。要向文档添加背景图像，请在样式模板中使用 Body 样式元素。由于我们只想更改一个样式属性，因此从默认打印样式继承通常是进行添加的最简单方法。

```
PROC TEMPLATE;
DEFINE STYLE MyStyle;
   PARENT = styles.pearl;
   CLASS Body /
      BACKGROUNDIMAGE = 'bgimage.jpg'
   ;
END;
RUN;
```

现在我们在 STYLE= 语句中引用该样式。以下是示例。

```
ODS PDF STYLE=MyStyle;
PROC PRINT DATA=sashelp.class(OBS=6);
RUN;
ODS PDF CLOSE;
```

图 6.7 显示了输出。

### 图 6.7: 文档上的背景图像

### SAS 系统

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | James | M | 12 | 57.3 | 83.0 |

您会注意到表格本身是不透明的，因此无法看到背景中的完整图像。但是，如果将表格中的颜色更改为 RGBA 颜色，则可以设置颜色的透明度，以便背景图像显示出来。在此示例中，我们的工作非常简单。数据单元格、标题单元格和系统标题都只有白色背景。以下是使用 RGBA 颜色设置透明度的新样式。

```
PROC TEMPLATE;
DEFINE STYLE MyStyle;
PARENT = styles.pearl;
CLASS Body /
BACKGROUNDIMAGE = 'bgimage.jpg'
;
/* make this completely transparent */
CLASS SystemTitle /
BACKGROUNDCOLOR = RGBAfffff00
;
/* make these semi-transparent */
CLASS Data, Header, RowHeader /
BACKGROUNDCOLOR = RGBAfffffd0
;
END;
RUN;
```

图 6.8 显示了运行与之前相同报告的输出。有关 RGBA 颜色的更多信息，请参阅 Style Tips 章节中的“使用 RGBA 颜色”。

### 图 6.8: 带有文档背景图像的单元格上的 RGBA 颜色

![](img/04d1444625f83101f990f6a952c7f087_132_0.png)

## 创建表格的位图

通常，当我们想到表格时，我们假设用于查看表格的应用程序或设备将支持表格渲染。在大多数情况下，这是事实。但是，如果您不希望应用程序以本地方式渲染表格，该怎么办？也许您想在另一个文档中使用由 SAS 渲染的表格，但仍希望它看起来像是由 SAS 渲染的表格。您可以通过使用 ODS PRINTER 目标来完成此任务。

打印机目标不仅可以处理 PDF 和 Postscript。它可以写入 SAS 支持的任何通用打印机设备，其中包括一些位图格式（GIF、PNG）。要使用它们，请在 OPTIONS 语句中使用 PRINTERPATH= 选项，尽管在 SAS 9.4 中，此功能仍处于预生产阶段。以下是基本语法。

```
OPTIONS PRINTERPATH = ( printer-type fileref );
```

PRINTERPATH 的值由两部分组成：要使用的通用打印机类型和输出文件的 fileref。我们将演示创建 PNG 格式图像的示例。以下是我们的代码。

```
FILENAME pngfile 'mytable.png';
OPTIONS PRINTERPATH=(PNG pngfile) NONUMBER NODATE;
/* delete titles and footnotes so we just get a table */
TITLE;
FOOTNOTE;
ODS PRINTER;
PROC PRINT DATA=sashelp.class;
RUN;
ODS PRINTER CLOSE;
```

运行此代码后，我们的表格将保存在名为 mytable.png 的文件中。图 6.9 显示了输出文件。

### 图 6.9: 表格的位图图像

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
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

要使图像仅包含表格，您可以调整页边距并使页面大小与表格匹配。但是，更简单的方法可能是使用第三方图像工具自动裁剪掉周围的空白区域。

PDF 文档中的元数据由作者、标题、主题和关键字等属性组成。这些值不会显示在文档中，但嵌入在文档的属性中。它们可以用于在支持基于元数据字段搜索的文件管理系统中跟踪文档。可以在 Adobe Reader 中通过“文件” => “属性...”菜单选择调用的对话框中查看这些属性。

设置文档元数据非常简单。您使用 AUTHOR=、KEYWORDS=、SUBJECT= 和 TITLE= 选项。每个选项都接受一个带引号的字符串。以下是示例。

```
ODS PDF AUTHOR='John Doe'
    KEYWORDS='statistics students age'
    SUBJECT='Demographic information for students'
    TITLE='Current Student Information';

PROC PRINT DATA=sashelp.class;
RUN;

ODS PDF CLOSE;
```

如前所述，我们不会在文档中直观地看到这些字段。我们必须转到“文件” => “属性...”才能查看它们。图 6.10 显示了 Adobe Reader 中显示上述代码元数据的对话框。

### 图 6.10: Adobe Reader 的文档属性对话框

![](img/04d1444625f83101f990f6a952c7f087_135_0.png)

## 创建受保护的 PDF 文档

某些业务领域要求文档可受保护。但是，大多数文档类型没有内置的安全方法。它们通常依赖于硬盘加密或使用某种支持安全的软件容器。另一方面，PDF 确实有保护文档的选项。

SAS 客户可用于保护 PDF 文档的选项有很多，但主要的是 OPTIONS PDFPASSWORD= 和 OPTIONS PDFSECURITY=。您会注意到，这些是系统选项，而不是 ODS PDF 选项。这意味着它们将应用于每个 ODS PDF 文档，直到被关闭为止。

第一个选项 PDFPASSWORD 可设置最多两个密码。语法如下。

```
OPTIONS PDFPASSWORD = ( OPEN='password' )
```

