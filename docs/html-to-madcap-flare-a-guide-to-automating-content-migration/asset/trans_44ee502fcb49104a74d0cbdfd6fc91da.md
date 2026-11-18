
styles are detected. This can simplify your CSS.

- add-xml-decl – 向文件添加 XML 声明。如果 HTML 文件有效且包含 XML 声明，Flare 可以直接使用该文件，无需额外处理。换句话说，您无需将文件导入 Flare；只需将其复制到 Content 目录，它的行为将与在 Flare 中创建的文件相同。此选项应始终设置为 yes。

- add-xml-space – 指定是否向 <pre> 等原样标签添加 xml:space="preserve"。如果文档中包含代码块，通常最好将此选项设置为 yes。

- anchor-as-name – 为带有 id 属性的 <a> 标签创建 name 属性。Flare 使用锚标签的 name 属性作为书签。如果要使用 Flare 的专有内部引用（即交叉引用），请将此选项设置为 yes。

创建配置文件后，按如下方式调用 **tidy**：

```
tidy -config path\to\tidy.conf -m file.html
```

-m 选项会用整理后的输出替换原始文件。如果不使用此选项，**tidy** 会将输出发送到屏幕。您可以使用环境变量 HTML_TIDY 指向配置文件，而无需使用 -config 选项。

本节中描述的配置选项远非详尽无遗。有关所有配置选项的列表，请参阅 [tidy 快速参考](https://www.html-tidy.org/)。您可能会发现可以节省大量时间的选项。例如，如果您正在处理从 Google 文档导出的 HTML，gdoc 选项提供了一种清理标记的简单方法。

## 警告

使用 force-output 选项时需谨慎。如果打开该选项并针对包含 Flare 专有标记的文件运行 tidy，可能会删除该标记。

## 3.2. Pandoc

[Pandoc](https://pandoc.org/) 是一种通用工具，用于将文件从一种标记格式转换为另一种。**Pandoc** 支持多种输入格式，包括以下格式：

- Microsoft Word Open XML Format (.docx)
- DocBook
- Textile
- reStructured text
- HTML
- MediaWiki
- Haddock
- Markdown (various types)
- LaTeX

您可以从 [GitHub](https://github.com/jgm/pandoc/releases) 下载 **pandoc** 的最新版本。

### 3.2.1. 转换为 HTML

以下命令将 Markdown 文件 `in.md` 转换为 HTML：

```
pandoc -s -f markdown -t html in.md -o out.html
```

```
-s
```

创建独立文档

```
-f markdown
```

输入格式为 Markdown

```
-t html
```

输出格式为 HTML

```
-o out.html
```

输出文件名为 `out.html`

此命令使用默认模板创建独立 XHTML 文件。如果不指定 `-s` 选项，**pandoc** 会输出一个 _片段_（即不带 `<html>` 根元素的文件）。如果您希望在另一个文件中 _XInclude_ 内容，这会很有用。

`-t` 选项定义目标格式，`-f` 选项定义源格式。输入文件（本例中为 `in.md`）不需要选项。使用 `-o` 选项指定输出文件；如果不使用此选项，输出将显示在终端窗口中（_stdout_）。

### 注意

使用 Apache Ant 等构建工具可以大大简化 pandoc 的使用。有关此操作的示例，请参阅 [附录 A](#)。

命令 `pandoc -h` 显示所有选项的列表，包括输入和输出格式的列表。有关所有可用选项的完整描述，请参阅 [Pandoc 用户指南](#)。

### 3.2.1.1. 默认 HTML 模板

要查看 **pandoc** 使用的默认 HTML 模板，请运行以下命令：

```
pandoc -D html
```

有关模板的更多信息，请参阅 [pandoc 文档中的模板。]

## 3.3. xmllint

**tidy** 实用程序可以处理大多数 HTML 清理工作，但同样有用的工具是 **xmllint**。**xmllint** 解析并验证 XML 文件。[2] 除了验证文件外，**xmllint** 还有许多其他有用选项，包括以下选项：

- --html

对输入使用 HTML 解析器。此选项与 `--xmlout` 选项结合使用时最有用，可从 HTML 生成 XHTML。

- --xmlout

创建 XML 输出。将此选项与 `--html` 选项结合使用，可将 HTML 文件转换为 XHTML 文件。此命令还会向输出文件添加 XML 声明，因此您可以直接将其移动到 Flare 目录，而无需经过 Flare 界面。

- --output *file*

指定输出文件的名称。默认情况下，**xmllint** 的输出发送到 stdout。使用此选项可将输出定向到文件。

- --noout

禁止输出。默认情况下，**xmllint** 将输出发送到 stdout 或文件。此选项禁止该输出。

- --valid

验证 XML 文件。虽然有多种方法可以验证 HTML 文件，但 **xmllint** 有时比其他方法更精确地识别问题。验证时，请使用 `--noout` 选项禁止输出，这样更容易发现错误。

- --shell

打开 **xmllint** shell。此选项允许您在 XML 文件上执行 *XPath* 表达式。您可以使用 shell 查询 XML 文件或测试 XPath 表达式。

- --format

重新格式化并重新缩进输出。缩进的默认值为两个空格。您可以通过设置 `XMLLINT_INDENT` 环境变量来更改此值。

- --nsclean

删除冗余的命名空间声明。合并文件（如示例 7.7 中的脚本所做）有时会导致冗余的命名空间声明。此选项将其删除。

- --xpath *expression*

计算 XPath 表达式。有关将此选项与 `--html` 选项结合使用的示例，请参阅第 6.4 节，“使用 xmllint 验证 TOC 文件”

- --xinclude

在一个文件中 XInclude 另一个文件。使用此选项解析 XInclude 语句。XInclude 语句是包含文档片段或外部内容的便捷方式。它们在第 10.1.3 节，“使用 XInclude”中有详细说明。

在 Apache Ant 附录第 A.7.2 节，“包含文件”中描述了如何使用 xmllint 和此选项来处理一组文件。

使用 `--help` 选项显示完整的选项范围。您可以在 https://www.zlatkovic.com/libxml.en.html 下载 `xmllint` 的二进制文件，或者，如果您使用 Cygwin，可以安装 libxml2 包（位于 Libs 类别下）。

## 3.4. Cygwin

Cygwin 是由 Red Hat 维护的类 UNIX 环境，安装简便且文档齐全。如果您正在将文档从 UNIX、Linux 或 Mac OS X 环境迁移到 Flare，您可能会使用 `grep` 或 `sed` 等命令行工具。Cygwin 允许您在 Windows 下继续使用这些工具。

安装 Cygwin 后，您将可以使用常见的 UNIX 命令。要安装 Cygwin，请参阅 Setting Up Cygwin。`grep` 和 `sed` 等命令包含在基础安装中，但也请考虑添加以下包：

### libxml2 and libxslt

在 Cygwin 的 Libs 类别下，这些库使 xsltproc 和 xmllint 命令可用。

### zip

在 Archive 类别下，如果您正在创建 EPUB 文件，`zip` 命令可能很有用。

### tidy

在 Web 类别下，您会找到 **tidy** 命令。但是，此版本的 tidy 是原始版本。**不要安装此版本！** 请改从 [http://www.html-tidy.org/](http://www.html-tidy.org/) 获取最新版本。

### PHP

安装 PHP 类别以添加 **PHP**，这是本书中使用的脚本语言。

### perl

安装 Perl 类别以添加 **Perl** 脚本语言。只有在您计划使用 **Perl** 时才需要此包。

### dos2unix and unix2dos

在 Util 类别下，**dos2unix** 将 DOS 格式的文本文件转换为 UNIX 格式，**unix2dos** 执行相反操作（有关这些工具的更多信息，请参阅第 3.5 节，“unix2dos”）。

### ghostscript

在 Graphics 类别下，**ghostscript** 命令允许您操作和合并 PDF 文件。

### chere

在 Shells 类别下，**chere** 命令允许您通过在 Windows 资源管理器中右键单击目录来打开 Cygwin 终端窗口。

如果安装后发现缺少包，可以重新运行设置可执行文件并安装缺少的包。要查找特定包，请使用搜索框。

使用默认设置安装 Cygwin 时，会在根目录中创建名为 `cygwin`（或 `cygwin64`）的目录，并将所有 Cygwin 文件放在此目录中。您的 Cygwin 主目录是 `C:\cygwin\home\name`，其中 *name* 是您的用户名。

如果在桌面上创建 Cygwin 的快捷方式，可以轻松打开 Cygwin 驱动器。但是，有时您可能希望导航到 Windows
