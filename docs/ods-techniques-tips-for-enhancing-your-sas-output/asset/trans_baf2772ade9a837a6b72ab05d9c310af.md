
如下所示。

```
ODS HTML CSSSTYLE='myfile.css';
```

以下是使用 CSS 样式的输出。

### 图 4.3: 使用简单 CSS 样式的 ODS HTML 输出

![](img/04d1444625f83101f990f6a952c7f087_70_0.png)

## 确定要使用的正确样式元素

前几条技巧都依赖于能够确定正在使用哪个样式元素，以便可以定义它们来创建最小样式模板。如果您经常使用样式，并且已经知道哪个样式元素名称对应报表中的区域，这很容易；但如果您是初学者呢？有一个名为 TAGSETS.STYLE_POPUP 的 ODS 目标可以帮助您做到这一点。

虽然它有点过时且仅适用于 Microsoft Internet Explorer，但 TAGSETS.STYLE_POPUP 的输出仍然非常有用。它会创建一个带有额外 JavaScript 的 HTML 文件，用于显示样式信息。您只需像往常一样运行报表，并添加 TAGSETS.STYLE_POPUP 输出（调用方式如下）。

```
ODS TAGSETS.STYLE_POPUP FILE='popup.html';
...
ODS TAGSETS.STYLE_POPUP CLOSE;
```

输出将看起来就像标准 HTML 输出一样，但当您将光标悬停在报表上时，将显示一个工具提示，告知您高亮区域所使用的样式元素名称。如果在工具提示开头看到 r、l 或 c，可以忽略它。这仅表示对齐方式。

除了工具提示外，您还可以单击报表的高亮区域，查看该样式元素的 PROC TEMPLATE 代码会是什么样子。这并不是输入的完美表示，因为转换过程中会丢失一些样式信息，但它确实能让您非常接近地了解原始样式代码的样子。

图 4.4 显示了一个 TAGSETS.STYLE_POPUP 示例报表，其中弹出窗口显示了单击的样式元素。

### 图 4.4: TAGSETS.STYLE_POPUP 示例输出

```
STYLE rowheader /
   FONT_FACE = "Arial, 'Albany AMT', Helvetica,",
   FONT_SIZE = 2;
   FONT_WEIGHT = bold;
   FONT_STYLE = roman;
   FOREGROUND = cx112277;
   BACKGROUND = cxedd2f9
;
```

## SAS 系统

| Obs | Name | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | Alfred | M | 14 | 69.0 | 112.5 |
| 2 | Alice | F | 13 | 56.5 | 84.0 |
| 3 | Barbara | F | 13 | 65.3 | 98.0 |
| 4 | Carol | F | 14 | 62.8 | 102.5 |
| 5 | Henry | M | 14 | 63.5 | 102.5 |
| 6 | rowheader | M | 12 | 57.3 | 83.0 |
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

## 处理边框和填充

边框和填充是密切相关的主题，因此我们将它们归入同一节。边框当然是围绕框（例如表格单元格、段落等）外边缘的线条。填充是单元格内容与边框之间的空间。边框和填充存在一些会引起混淆的问题，因此我们在此进行介绍。

## 使用 CELLPADDING 与 PADDING

关于 CELLPADDING 和 PADDING 样式属性之间的区别，有时会存在一些混淆。这个问题出现得足够频繁，我们认为提供一个相关技巧会很有帮助。从技术上讲，CELLPADDING 并不真正是一个样式属性。它是一个 HTML 表格属性，过去曾用于 HTML 表格以指示表格内单元格周围的填充，但这种应用填充的方法已经相当过时了。填充样式属性借鉴自 CSS，指的是任何框（单元格、段落等）内部内容与该框边框之间的空间。

您可以通过在表格的单元格上使用 PADDING 来模拟表格上的 CELLPADDING。事实上，在 SAS 9.2 中，这两个属性被别名在一起，因为这似乎无害（表格不能有填充，且除了表格之外没有其他东西具有单元格填充）。然而，在 SAS 9.3 中这一做法被撤销了，因为某些网络浏览器仍会尝试将填充应用于表格，导致奇怪的结果。

区分两者的主要原因是 HTML5 不支持 CELLPADDING，CSS 也不支持。要在表格中实现填充，需要在表格单元格上使用 PADDING 样式属性。

以下是使用 PROC TEMPLATE 样式向单元格应用填充的传统方法。

```
CLASS table /
    CELLPADDING = 5px
;
```

在 CSS 中，您应改为执行以下操作。

```
.data, .header, .rowheader {
    padding: 5px;
}
```

另一种方法是引用数据表格内部的 TD 和 TH 元素。

```
.table th, .table td {
    padding: 5px;
}
```

如果您使用 HTML5，最好使用 CSS 方法来应用填充。PADDING 属性在 PROC TEMPLATE 样式中也可用。您可以按照以下方式将此处的第一个 CSS 示例重写为 PROC TEMPLATE 语法。

```
CLASS data, header, rowheader /
    PADDING = 5px;
```

PADDING 属性相对于 CELLPADDING 的一个好处是，可以使用 PADDINGTOP、PADDINGBOTTOM、PADDINGLEFT 和 PADDINGRIGHT 为单元格的每一侧设置不同的填充值。有时，当左侧和右侧填充略大于顶部和底部填充时，表格看起来会更美观。这些填充属性允许您创建这种效果。

## 什么是 BORDERSPACING 和 BORDERCOLLAPSE？

除了前一条技巧中的填充问题外，BORDERSPACING 和 BORDERCOLLAPSE 也是混淆的另一个来源。BORDERSPACING 与 CELLSPACING 完全相同。这两个属性仍然有效，但新术语借鉴自 CSS 术语。BORDERSPACING 指的是表格中单元格之间的空间量。将其设置为零会导致相邻单元格的边框紧密相邻。

使用边框和 BORDERSPACING=0 时的一个问题是，您永远无法获得单像素宽度的边框。相邻单元格的边框会相互抵触，您将得到双倍宽度的边框。虽然繁琐，但可以只在单元格的顶部和左侧添加边框，然后在表格的底部和右侧添加边框，这样在移除边框间距后，它们可以拼合在一起，营造出单像素边框的外观。这显然不是最佳解决方案。

BORDERCOLLAPSE 属性是为了缓解上述问题而创建的。当 BORDERCOLLAPSE 设置为 COLLAPSE 时，相邻边框应合并为单个边框。根据 CSS 规则确定哪个边框更复杂，只会显示其中一个边框。在撰写本文时，只有 ODS HTML 支持此样式属性。

## 单独控制边框

大多数时候，当我们指定边框时，希望在整个表格周围统一应用。但也有情况是，我们只希望在单元格的特定侧面添加边框，或者希望某些边框的样式或颜色不同。为此，ODS 为每个边框侧面、颜色和样式提供了属性。整体边框样式为：

- BORDERWIDTH
- BORDERCOLOR
- BORDERSTYLE

单独的边框样式为：

- BORDERTOPWIDTH
- BORDERTOPCOLOR
- BORDERTOPSTYLE
- BORDERRIGHTWIDTH
- BORDERRIGHTCOLOR
- BORDERRIGHTSTYLE
- BORDERBOTTOMWIDTH
- BORDERBOTTOMCOLOR
- BORDERBOTTOMSTYLE
- BORDERLEFTWIDTH
- BORDERLEFTCOLOR
- BORDERLEFTSTYLE

这些边框属性中的每一个都对应 CSS 样式属性（CSS 属性名在每个单词之间使用连字符；例如 border-top-width、border-top-color 等）。这些单独的边框样式属性在突出显示特定数据单元格或在表格内创建分区时非常有用。

以下是根据数据值突出显示单元格的简单示例。

```
PROC ODSSTABLE DATA=sashelp.class(OBS=10);
   COLUMN name age sex height weight;
   DEFINE COLUMN age;
   CELLSTYLE _VAL_ > 12 AS {BORDERLEFTWIDTH=2pt
      BORDERLEFTSTYLE=SOLID
      BORDERLEFTCOLOR=RED
      BORDERRIGHTWIDTH=2pt
      BORDERRIGHTSTYLE=SOLID
      BORDERRIGHTCOLOR=RED};
   END;
   RUN;
```

图 4.5 显示了上述代码的输出。

### 图 4.5: 单独的边框控制
