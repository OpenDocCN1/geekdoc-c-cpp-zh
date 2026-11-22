

传递给 EXPRESSION(...) 函数的值是一个标准 SAS 表达式，同样可以访问所有 DATA step 函数。唯一的要求是为样式属性返回适当类型的值。

下面是一个示例。

```
ODS HTML;
PROC ODSTABLE DATA=sashelp.class;
COLUMN name age sex height weight bmi;
DEFINE COLUMN name;
STYLE = {FONTSTYLE =
EXPRESSION('CHOOSE((((weight / (height * height) *
703) > 18) + 1, "ROMAN", "ITALIC")')
};
END;
RUN;
ODS HTML CLOSE;
```

### 图 4.11：使用 EXPRESSION() 计算 FONTSTYLE

| 姓名 | 年龄 | 性别 | 身高 | 体重 |
|---|---|---|---|---|
| Alfred | 14 | M | 69 | 112.5 |
| Alice | 13 | F | 56.5 | 84 |
| Barbara | 13 | F | 65.3 | 98 |
| Carol | 14 | F | 62.8 | 102.5 |
| Henry | 14 | M | 63.5 | 102.5 |
| James | 12 | M | 57.3 | 83 |
| Jane | 12 | F | 59.8 | 84.5 |

## 使用 CSS

使用 CSS 编写样式对 ODS 来说还比较新。它提供了许多使用 PROC TEMPLATE 样式无法实现的功能，因此值得学习。好消息是 CSS 是 Web 标准，因此你可以使用任何来源的文档来了解 CSS 一般知识。CSS 有一些 SAS 扩展，允许你在样式表中访问内部 SAS 信息。下面的技巧中介绍了其中的一些细节。

### 引用 CSS 样式

我们已经看到过一些使用 CSSSTYLE= 选项（而非 STYLE= 选项）将 CSS 格式化样式与 ODS 一起使用的示例。到目前为止，我们只展示了可以使用文件名。但是，你也可以使用 filerefs 和 URLs。Filerefs 是在 SAS 中访问文件的一种相当标准的方式，它们与 CSSSTYLE= 的工作方式相同。你只需将 fileref 作为 CSSSTYLE= 的参数，而不是包含文件名的字符串。

使用 filerefs 可以提供很大的灵活性，甚至允许你引用 URLs。但是，创建 filerefs 有时只是一个不必要的额外步骤。CSSSTYLE= 选项直接接受 URLs。因此，与其创建 fileref 并将其与 CSSSTYLE= 一起使用，不如直接这样做：

```
ODS HTML CSSSTYLE='http://myserver.com/styles/style.css';
```

这样可以让你将 ODS CSS 文件与其他 CSS 文件一起存储在常规 Web 服务器空间中。

### 从 CSS 导入 CSS

之前的技巧展示了以各种方式导入 CSS 文件。但是，这些方法中的每一种都只能访问单个 CSS 文件。很多时候，CSS 文件以模块化方式编写，每个模块都保存在不同的文件中。由于 CSSSTYLE= 只接受单个文件，这可能会成为一个问题。但是，CSS 本身有一个解决方案：@import 规则。

@import 规则允许你从 CSS 文件导入 CSS 文件，从而使内容看起来就像来自单个文件一样。下面是一个示例。假设我们有三个 CSS 文件。第一个是 CSS 重置文件，它将所有常见样式元素重置为标准值（reset.css）。第二个是公司 CSS 文件，它包含公司的样式（company.css）。第三个是我们的一组个人样式（personal.css）。

为了使所有这些看起来都来自同一个 CSS 文件，我们在新的 CSS 文件（mystyle.css）中按如下方式使用 @import 规则。

```
@import url('reset.css');
@import url('company.css');
@import url('personal.css');
```

现在我们可以使用 CSSSTYLE= 引用这个新的 CSS 文件，以包含所有子 CSS 文件。

```
ODS HTML CSSSTYLE='mystyle.css';
```

请注意，如果并非所有 CSS 文件都在同一目录中，则 @import 规则中 CSS 文件的路径相对于主 CSS 文件。

### 基于 CSS 中媒体类型的样式选择

为各种 ODS 目标编写样式时的一个常见问题是，并非所有样式属性在所有目标中都同样有效。此外，有时你希望在网页上使用字体颜色，但在打印表单中不希望使用这些颜色。这通常会导致编写一种并非真正适合所有目标的样式，或者创建多个样式（每个目标一个优化的样式）。但是，使用 CSS，你可以使用媒体类型来编写一个包含每个目标优化的单一样式。

在 SAS 9.4 之前，媒体类型必须在 ODS 目标的语句中显式指定，如下所示。

```
ODS HTML CSSSTYLE='mystyle.css'(web);
ODS PDF CSSSTYLE='mystyle.css'(print);
```

媒体类型只是 CSS 文件名后括号内的一组空格分隔的名称。CSS 规范中有一些媒体类型的标准名称，但 ODS 允许你使用任何希望的名称。它们只需与 CSS 文件本身中使用的名称匹配即可。上面的 SAS 代码选择了 CSS 文件中的媒体类型，但 CSS 看起来是什么样的呢？下面是一个小示例。CSS 文件的大部分将是全局的，并应用于两个目标，但创建了“web”和“print”媒体类型，仅应用于请求它们的目标。

```
/* global styles */
.body {
background-color: white;
color: black;
font: 11pt arial;
}

.table, .table th, .table td {
border: 1px solid gray;
}

.table th, .table td {
padding: 5px 8px;
font: 11pt arial;
}

/* web styles */
@media web {
.table th {
background-color: #800000;
color: white;
}
.table td {
background-color: #e5e5e5;
}
}

/* print styles */
@media print {
.table th, table td {
font: 11pt times;
}
.table th {
font-weight: bold;
}
}
```

你可以在上面的代码中看到，有用 @media 标记的部分，这些部分被命名并在花括号中分组。只有在指定给定名称的媒体类型时，这些组内的样式才会应用。在此示例中，我们有名为“web”和“print”的部分，它们对应于前面代码块中 ODS 目标语句上指定的媒体类型。

媒体类型的名称完全是任意的。你可以随意创建任意数量的名称，并在 CSSSTYLE= 选项中一次最多选择 10 个。在 SAS 9.4 中，事情变得更简单一些，因为 ODS 打印机目标会自动设置“print”媒体类型，因此你不需要显式指定它。你只需在 CSS 文件中添加一个“@media print”部分，ODS 打印机目标就会自动包含它。

### CSS 颜色模型

如果你认为在 PROC TEMPLATE 样式中指定颜色的方法已经很多了（RGB、RGBA 以及所有 SAS/GRAPH 颜色变体），那你还没见过什么呢。CSS 提供了许多指定颜色的方法，因此总会有一种让你满意的方法。

为了快速总结 ODS CSS 文件中支持的所有颜色模型，以下是一个列表。

- #RGB
- #RRGGBB
- RGB(R, G, B)
- RGBA(R, G, B, A)
- CMYK(C, M, Y, K)
- CMYKA(C, M, Y, K, A)
- HSL(H, S, L)
- HSLA(H, S, L, A)

除此之外，CSS 指定了许多标准颜色名称（包括 aqua、black、blue、fuchsia、gray 等）。并且 ODS 像许多浏览器一样，支持 X11 系统使用的大量颜色名称列表（包括 AliceBlue、AntiqueWhite、Aqua、Azure 等）。CSS 和 X11 颜色的列表和示例可以在网上找到。

指定颜色的方法有很多。虽然你可以在网上的许多地方找到关于这些颜色的文档，但让我们在此简要介绍一下。

#RGB 和 #RRGGBB 可能看起来很熟悉。它们只是带有 # 前缀的红、绿、蓝分量颜色。在三字母形式中，R、G 和 B 是 0-f 的十六进制值。在六字母版本中，RR、GG 和 BB 是 00-ff 的十六进制值。在这两种情况下，表示的值范围都是 0-255 十进制，其中 0 表示该分量没有贡献，而 255 表示该分量的 100% 贡献。

RGB(...) 和 RGBA(...) 形式也允许你指定红、绿、蓝分量，但值与十六进制版本不同。每个颜色分量的值必须用十进制（0-255）或百分比（0%-100%；必须包含百分号）来指定。Alpha 值可以使用 0%-100% 的百分比或 0-1 的小数来指定。以下是一些示例。

```
rgb( 0, 80, 255 )
rgb( 10%, 20%, 5% )
rgba( 255, 255, 0, 50% )
rgba( 50%, 50%, 100%, 0.8 )
```

CMYK(...) 和 CMYKA(...) 颜色与 RGB(...) 形式非常相似，但它们只接受每个颜色分量的百分比。Alpha 值仍然可以是百分比或小数。请注意，ODS 不原生支持 CMYK 颜色。它们在内部转换为相对等效的 RGB 颜色。

