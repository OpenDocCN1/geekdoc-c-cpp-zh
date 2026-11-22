

| 姓名 | 年龄 | 性别 | 身高 | 体重 |
| :--- | :--- | :--- | :--- | :--- |
| Alfred | 14 | 男 | 69 | 112.5 |
| Alice | 13 | 女 | 56.5 | 84 |
| Barbara | 13 | 女 | 65.3 | 98 |
| Carol | 14 | 女 | 62.8 | 102.5 |
| Henry | 14 | 男 | 63.5 | 102.5 |
| James | 12 | 男 | 57.9 | 83 |
| Jane | 12 | 女 | 59.8 | 84.5 |
| Janet | 15 | 女 | 62.5 | 112.5 |
| Jeffrey | 13 | 男 | 62.5 | 84 |
| John | 12 | 男 | 59 | 99.5 |

## 交替表格行颜色

人们喜欢在表格中看到的一种常见效果是交替行颜色。在 SAS 中实现此效果有多种方法，具体取决于过程是否使用表模板（PROC PRINT、PROC REPORT、PROC TABULATE），或者您是否希望使用基于样式模板的方法。

基于表模板的方法适用于所有使用表模板的过程。这包括除 PROC PRINT、PROC REPORT 和 PROC TABULATE 之外的所有过程。它使用 CELLSTYLE AS 语句和 _ROW_ 变量将样式覆盖应用于每一行。您不希望修改所使用的每个表模板，那么如何将其应用于所有表模板呢？

有一个名为 Base.Template.Table 的特殊模板，它是所有表模板的父模板。默认情况下它不存在，但定义后会自动被检测并使用。要创建一个生成交替行颜色的 Base.Template.Table 模板，可以按如下方式定义它。

```
PROC TEMPLATE;
DEFINE TABLE Base.Template.Table;
CELLSTYLE MOD(_ROW_,2) AS
{BACKGROUNDCOLOR=VERY LIGHT GRAY};
END;
RUN;
```

下次运行报告时，所有基于模板的表格都应具有交替行颜色。

## 图 4.6：在表模板中使用 CELLSTYLE AS 实现交替行颜色

| # | 变量 | 类型 | 长度 |
|---|---|---|---|
| 3 | 年龄 | 数值 | 8 |
| 4 | 身高 | 数值 | 8 |
| 1 | 姓名 | 字符 | 8 |
| 2 | 性别 | 字符 | 1 |
| 5 | 体重 | 数值 | 8 |

完成报告后如果不再需要交替颜色，可以按如下方式删除模板。

```
PROC TEMPLATE;
   DELETE Base.Template.Table;
RUN;
```

交替颜色的第二种方法用于 Base 报告过程。只有 PROC REPORT 具有实现此功能的方法，它利用计算块。具体形式如下。

```
PROC REPORT NOWD DATA=sashelp.class;
   COL name age sex height weight;
   COMPUTE name;
      bg + 1;
      IF MOD(bg, 2) then
         CALL DEFINE(_ROW_, 'style',
            'STYLE={BACKGROUNDCOLOR=VERY LIGHT GRAY}');
   ENDCOMP;
RUN;
```

此代码的输出如图 4.7 所示。

## 图 4.7：PROC REPORT 中的交替行颜色

| 姓名 | 年龄 | 性别 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | 14 | 男 | 69 | 112.5 |
| Alice | 13 | 女 | 56.5 | 84 |
| Barbara | 13 | 女 | 65.3 | 98 |
| Carol | 14 | 女 | 62.8 | 102.5 |
| Henry | 14 | 男 | 63.5 | 102.5 |

最后，您可以使用一种基于样式的方法，该方法适用于基于模板和非基于模板的表格。样式方法确实使用 CSS，因此您需要将此代码添加到 CSS 文件中，或使用 IMPORT 语句将其导入到 PROC TEMPLATE 样式中。您需要的关键 CSS 代码如下。

```
.table tbody tr:nth-child(even) td {
background-color: #e5e5e5;
}
```

代码中的 ‘.table tbody’ 指定此效果仅应发生在数据表格的主体部分。接下来是行规范：tr:nth-child(even)。这表示仅应对父元素（tbody）中的偶数行进行处理。最后，td 表示表格数据单元格（这排除了 Obs 列，因为它是 th 标签）。使用 td 部分是因为并非所有 ODS 目标都允许对行进行样式设置；样式需要应用于单元格。将此添加到 CSS 样式中将产生图 4.8 所示的效果。

## 图 4.8：CSS 中的交替颜色

| 观测数 | 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|---|
| 1 | Alfred | 男 | 14 | 69.0 | 112.5 |
| 2 | Alice | 女 | 13 | 56.5 | 84.0 |
| 3 | Barbara | 女 | 13 | 65.3 | 98.0 |
| 4 | Carol | 女 | 14 | 62.8 | 102.5 |
| 5 | Henry | 男 | 14 | 63.5 | 102.5 |

根据您的需求，可以选择任意一种交替颜色方法。基于样式的方法几乎可以通用，但要求使用基于 CSS 的样式。其他两种方法仅适用于所述的特定情况。选择权在您。

## 使用 RGBA 颜色

RGBA（红、绿、蓝、透明度）颜色与 RGB（红、绿、蓝）颜色非常相似，只是增加了一个 alpha 分量。此 alpha 分量允许您设置该颜色的不透明度。那么，能够使用半透明颜色有什么好处呢？当您使用重叠颜色，或将 RGBA 颜色放在背景图像之上时，它可以让您创建一些非常酷的效果。后一种示例是我在报告中最喜欢做的事情之一，可以让报告真正脱颖而出。

RGB 和 RGBA 颜色的指定方式非常相似。它们为每个分量使用 00-ff（0-255 十进制）的十六进制值。您可能见过以 # 字符开头的 RGB 格式颜色。

```
COLOR = #e5e5e5
```

RGBA 颜色的指定方式相同，但需要 ‘RGBA’ 前缀和一个用于 alpha 的额外分量。

```
COLOR = RGBAe5e5e580
```

让我们举一个例子，使用带有背景图像和交替颜色的表格。颜色将是 RGBA 颜色，以便我们仍然可以看到背景图像透过显示。

```
PROC ODSTABLE DATA=sashelp.class(OBS=12);
STYLE={BACKGROUNDIMAGE=’bgimage.jpg’};
CELLSTYLE MOD(_ROW_,2) AS
    {BACKGROUNDCOLOR=RGBAe5e5e5a0},
    1 AS {BACKGROUNDCOLOR=RGBA0d0d0d0a0};
RUN;
```

图 4.9 显示了输出。如您所见，我们仍然可以透过单元格颜色看到背景图像，从而产生非常酷的效果。

## 图 4.9：带有背景图像的 RGBA 背景颜色

| 姓名 | 性别 | 年龄 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | 男 | 14 | 69 | 112.5 |
| Alice | 女 | 13 | 56.5 | 84 |
| Barbara | 女 | 13 | 65.3 | 98 |
| Carol | 女 | 14 | 62.8 | 102.5 |
| Henry | 男 | 14 | 63.5 | 102.5 |
| James | 男 | 12 | 57.3 | 83 |
| Jane | 女 | 12 | 59.8 | 84.5 |
| Janet | 女 | 15 | 62.5 | 112.5 |
| Jeffrey | 男 | 13 | 62.5 | 84 |
| John | 男 | 12 | 59 | 99.5 |
| Joyce | 女 | 11 | 51.3 | 50.5 |
| Judy | 女 | 14 | 64.3 | 90 |

应注意的是，只有 HTML 和打印机支持 RGBA 颜色，且只有 HTML 支持表格上的背景图像。不过，您可以在 HTML 和打印机的主体上使用背景图像以产生有趣的效果。

## 高级交通灯功能

许多人在 Base 报告过程中实现了 _交通灯_ 功能，但表模板还有一些您可能不知道的高级交通灯功能。PROC ODSTABLE（基于表模板）支持其他任何过程都无法实现的某些交通灯功能。首先，我们将介绍可在样式模板中使用且适用于所有过程的一些函数，然后介绍特殊的 PROC ODSTABLE 格式化功能。

样式模板中有一些特殊函数，可用于创建更动态的样式属性值。这些函数是 SYMGET(...) 和 RESOLVE(...)。两者都与宏相关。SYMGET('macro-var') 仅获取指定的宏变量。RESOLVE('&macro-var') 与 SYMGET('macro-var') 执行相同的操作。但是，RESOLVE('%macro') 会调用指定的宏并返回结果。在此最后一个函数中，当前单元格的值设置在 _&VAL_ 中。

SYMGET('macro-var') 和 RESOLVE('&macro-var') 并不十分令人兴奋。它们只能获取静态宏变量并返回值。这可能有用，但不会允许您执行数据依赖的样式设置。不过，如果需要，它将允许您参数化样式。

RESOLVE('%macro') 则更加有趣。您可以编写一个宏，使用 &_VAL_ 来确定要为样式属性返回哪个值。以下是一个简单示例。

```
%MACRO weights;
 %IF _VAL_ > 80 %THEN bold;
 %ELSE medium;
 %MEND;
```

```
ODS HTML;
 PROC ODSTABLE DATA=sashelp.class(OBS=7);
 COLUMN name age sex height weight;
 DEFINE COLUMN weight;
 STYLE = {FONTWEIGHT = RESOLVE('%weights') };
 END;
 RUN;
```

```
ODS HTML CLOSE;
```

## 图 4.10：使用 RESOLVE( ) 计算 FONTWEIGHT

| 姓名 | 年龄 | 性别 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | 14 | 男 | 69 | 112.5 |
| Alice | 13 | 女 | 56.5 | 84 |
| Barbara | 13 | 女 | 65.3 | 98 |
| Carol | 14 | 女 | 62.8 | 102.5 |
| Henry | 14 | 男 | 63.5 | 102.5 |
| James | 12 | 男 | 57.3 | 83 |
| Jane | 12 | 女 | 59.8 | 84.5 |

SYMGET 和 RESOLVE 函数可用于样式覆盖或样式模板，并且适用于所有过程。下一个函数仅适用于表模板。

EXPRESSION(...) 函数具有一些 SYMGET 和 RESOLVE 无法实现的附加功能。它可以引用数据集中的所有变量，而不仅仅是当前数据值。这使您能够根据多个数据值实现条件交通灯。

