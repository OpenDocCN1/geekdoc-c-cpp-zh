

语法，文件规范中的 URL= 子选项：
(URL= 'Uniform-Resource-Locator');

- Uniform-Resource-Locator 是 HTML 文件的名称或 HTML 文件的完整 URL。ODS 在创建的所有指向该文件的链接和引用中都使用此 URL，而不使用文件规范。

**提示** URL= 子选项对于构建可能从一个位置移动到另一个位置的 HTML 文件很有用。如果目录和页面文件中的链接是使用简单 URL（一个名称）构建的，则只要目录、页面和正文文件都在同一位置，它们就可以正常工作。

## 示例：相对 URL

在此 ODS HTML 语句中，URL= 子选项仅指定 HTML 文件名。这是文件之间最常见的链接样式，因为维护更加容易。只要所有文件都保留在同一目录或存储位置中，就可以移动这些文件。

```
ods html body='C:\Users\Student1\cert\data.html' (url='data.html')
contents='C:\Users\Student1\cert\toc.html' (url='toc.html')
frame='C:\Users\Student1\cert\frame.html';
```

frame.html 的源代码中仅包含正文和目录文件的 URL= 子选项中指定的 HTML 文件名。

## 示例代码 2 HTML 文件 Frame.html 的源代码

```
<FRAME MARGINWIDTH="4" MARGINHEIGHT="0" SRC="toc.html"
NAME="contents" SCROLLING="auto">
<FRAME MARGINWIDTH="9" MARGINHEIGHT="0" SRC="data.html"
NAME="body" SCROLLING="auto">
```

## 示例：绝对 URL

或者，在此 ODS HTML 语句中，URL= 子选项使用 HTTP 指定完整 URL。这些文件可以存储在同一位置或不同位置。

```
ods html body='C:\Users\Student1\cert\data.html',
(url='http://mysite.com/cert/data.html')
contents='C:\Users\Student1\cert\toc.html',
(url='http://mysite.com/cert/toc.html')
frame='C:\Users\Student1\cert\frame.html';
```

如您所料，Frame.html 的源代码包含您在正文和目录文件的 URL= 子选项中指定的完整 HTTP 地址。

## 示例代码 3 HTML 文件 Frame.html 的源代码

```
<FRAME MARGINWIDTH="4" MARGINHEIGHT="0" SRC="http://mysite.com/cert/data.html"
NAME="contents" SCROLLING="auto">
<FRAME MARGINWIDTH="9" MARGINHEIGHT="0" SRC="http://mysite.com/cert/toc.html"
NAME="body" SCROLLING="auto">
```

**提示** 使用 URL= 子选项指定完整 URL 时，您可能需要先将文件移动到该位置，然后才能查看它们。

## PATH= 选项

使用 PATH= 选项指定文件的位置。

语法，带 URL= 子选项的 PATH= 选项：

```
PATH=file-location-specification<(URL=NONE | *Uniform-Resource-Locator*)>
```

- file-location-specification 标识您要保存 HTML 文件的位置。它可以是以下之一：
- 指向聚合存储位置（例如目录或分区数据集）的完整路径名
- 已分配给存储位置的 fileref（文件快捷方式）
- SAS 目录（libname.catalog）
- Uniform-Resource-Locator 为 ODS 生成的 HTML 文件中的链接提供 URL。如果您指定关键字 NONE，则 PATH= 选项中的信息不会出现在链接或引用中。

如果您不使用 URL= 子选项，则 PATH= 选项中的信息将添加到所创建文件的链接和引用中。

注意：在 z/OS 操作环境中，如果将 HTML 文件作为成员存储在分区数据集中，则 PATH= 值必须是 PDSE，而不是 PDS。您可以在 SAS 中按如下示例分配 PDSE：

```
filename pdshtml '...example.htm'
dsntype=library dsorg=po
disp=(new, catlg, delete);
```

您应该为 HTML 文件指定有效的成员名称（不带扩展名）。

## 示例：带 URL=NONE 的 PATH= 选项

在以下程序中，PATH= 选项将文件 data.html、toc.html 和 frame.html 定向到 Windows 操作环境中的 C:\Users\Student1\cert\ 目录。从框架文件到正文和目录文件的链接仅包含 HTML 文件名 data.html 和 toc.html。

```
ods html path='C:\Users\Student1\cert\' (url=none)
body='data.html'
contents='toc.html'
frame='frame.html';
proc print data=cert.admit;
run;
proc print data=cert.stress2;
run;
ods html close;
ods html path="%qsysfunc(pathname(work)) ";
```

此程序生成与前一个示例相同的文件和链接，在前一个示例中您学习了如何将 URL= 子选项与 BODY= 和 CONTENTS= 文件规范一起使用。但是，在 PATH= 选项中一次性指定路径并指定 URL=NONE 更简单。

> 提示 如果您计划移动 HTML 文件，应使用 PATH= 选项指定 URL=NONE，以防止 PATH= 选项中的信息创建无效或不正确的 URL。

## 示例：不带 URL= 子选项的 PATH= 选项

在以下程序中，PATH= 选项将文件 data.html、toc.html 和 frame.html 定向到 Windows 操作环境中的 C:\Users\Student1\cert\ 目录。从框架文件到正文和目录文件的链接包含完整路径名 C:\Users\Student1\cert\data.html 和 C:\Users\Student1\cert\toc.html：

```
ods html path='C:\Users\Student1\cert\'
body='data.html'
contents='toc.html'
frame='frame.html';
proc print data=cert.admit;
run;
proc print data=cert.stress2;
run;
ods html close;
ods html path="%sysfunc(pathname(work)) ";
```

## 示例：带指定 URL 的 PATH= 选项

在以下程序中，PATH= 选项将文件 data.html、toc.html 和 frame.html 定向到 Windows 操作环境中的 C:\Users\Student1\cert\ 目录。从框架文件到正文和目录文件的链接包含指定的 URL http://mysite.com/cert/data.html 和 http://mysite.com/cert/toc.html：

```
ods html path='C:\Users\Student1\cert\' (url='http://mysite.com/cert/')
body='data.html'
contents='toc.html'
frame='frame.html';
proc print data=cert.admit;
run;
proc print data=cert.stress2;
run;
ods html close;
ods html path="%sysfunc(pathname(work)) ";
```

## 更改 HTML 输出的外观

## 样式模板

您可以通过在 ODS HTML 语句的 STYLE= 选项中指定样式来更改 HTML 输出的外观。以下是当前可用的一些样式模板：

- Banker
- BarretsBlue
- Default
- HTMLBlue
- Minimal
- Statistical

**提示** 要查看 SAS 提供的样式列表，请提交以下代码：

```
proc template;
list styles/store=sashelp.tmplmst;
run;
```

语法，STYLE= 选项：
STYLE=style-name;
- style-name 是有效 SAS 或用户定义样式模板的名称。

不要将 style-name 放在引号中。

## 示例：STYLE= 选项（Banker 样式）

在以下程序中，STYLE= 选项将 Banker 样式应用于 PROC PRINT 步骤的输出：

```
ods html body='C:\Users\Student1\cert\data.html';
style=banker;
proc print data=cert.admit label;
var sex age height weight actlevel;
run;
ods html close;
ods html path="%qsysfunc(pathname(work)) ";
```

## 图 16.4 应用 Banker 样式后的 PROC PRINT 输出（部分输出）

| 序号 | 性别 | 年龄 | 身高 | 体重 | 活动水平 |
|---|---|---|---|---|---|
| 1 | M | 27 | 72 | 168 | HIGH |
| 2 | F | 34 | 66 | 152 | HIGH |
| 3 | M | 31 | 61 | 122 | LOW |
| 4 | F | 43 | 63 | 137 | MOD |
| 5 | M | 51 | 71 | 158 | LOW |
| 6 | M | 29 | 76 | 193 | HIGH |

注意：您的站点可能有自己的自定义样式模板。

## 使用 ODS 创建 PDF 输出

## ODS PDF 语句

要打开、管理或关闭生成 PDF 输出的 PDF 目标，请使用 ODS PDF 语句：

语法，ODS PDF 语句：

```
ODS PDF <(<ID>=identifier) <action>;
```

- (<ID>=identifier) 使您可以同时打开同一目标的多个实例。每个实例可以有不同的选项。
  - identifier 可以是数字，也可以是以字母或下划线开头的一系列字符。后续字符可以包括字母、下划线和数字。

- action 可以是以下之一：
  - CLOSE 操作关闭目标及其关联的任何文件。
    > 注意：默认值为 NONE。目标必须处于打开状态，此操作才能生效。
  - EXCLUDE exclusions| ALL | NONE 操作从目标中排除一个或多个输出对象。
    > 注意：默认值为 NONE。目标必须处于打开状态，此操作才能生效。
  - SELECT selections| ALL | NONE 操作为指定目标选择输出对象。
    > 注意：默认值为 ALL。目标必须处于打开状态，此操作才能生效。
  - SHOW 操作将目标的当前选择列表或排除列表写入 SAS 日志。
    > 注意：如果选择或排除列表是默认列表（SELECT ALL），则 SHOW 还会写入完整的选择或排除列表。目标必须处于打开状态，此操作才能生效。

在 SAS Studio 中，PDF 目标默认处于打开状态。在 SAS Studio 中，您必须使用带有至少一个操作或选项的 ODS PDF 语句。执行此操作时，它会打开另一个 PDF 目标实例并创建 PDF 输出。

## ODS 打印机语句系列

ODS PDF 语句是 ODS 打印机语句系列的一部分。打印机系列中的语句会打开 PCL、PDF、PRINTER 或 PS 目标，生成适合高分辨率打印机的输出。ODS PCL、ODS PRINTER 和 ODS PS 语句也是 ODS 打印机语句系列的成员。

## 打开和关闭 PDF 目标

您可以使用许多 ODS PDF 选项修改打开的 PDF 目标。但是，FILE= 和 SAS 选项会对打开的 PDF 目标执行以下操作：

- 关闭 ODS PDF 语句中引用的打开目标
- 关闭与打开的 PDF 目标关联的任何文件
- 打开 PDF 目标的新实例

注意：如果您使用其中一个操作，应该自行显式关闭目标。

## 使用目录

ODS PDF 目标提供以下导航工具：

- 默认目录 (TOC)，它是一个可单击的书签树，不会打印。

