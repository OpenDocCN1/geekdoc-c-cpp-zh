

|--- normalPage.flprj
|--- Snippets ⑧
|   |--- third_party.flsnp
|--- StyleSheets ⑨
|   |--- flare.css
--- Project ⑩
|--- Advanced
|--- ConditionTagSets ⑪
|   |--- General.flcts
--- Destinations
|--- Glossaries ⑫
|   |--- myglossary.flglo
--- Imports ⑬
|   |--- source_project.flimpfl
|   |--- external_html.flimphtml
--- Skins ⑭
|   |--- blueprint.flskn
|   |--- HTML5 - Tripane.flskn
|   |--- LightGrey.flskn
--- Targets ⑮
|   |--- HTML5_Tripane.fltar
|   |--- PDF.fltar
|   |--- word.fltar
--- TOCs ⑯
|   |--- mytoc.fltoc
--- Users
|   |--- Username
--- Variables ⑰
|   |--- General.flvar

- ① 该目录是您项目的顶级目录。默认情况下，Flare 在“我的项目”目录中创建项目，该目录位于“文档”或“我的文档”目录中。但是，您可以将项目放在文件系统的任何位置。当标记或属性引用项目资源时，路径会相对于此目录进行映射。

- ② 项目文件与目录同名，并使用文件扩展名 .flprj。

- ③ Content 目录包含内容文件及相关子目录。Flare 主题文件可以出现在此目录或其子目录中。当您导入 HTML 文件时，Flare 会在此目录中创建一个新子目录并保留现有文件扩展名。

- ④ Resources 目录包含项目资源，例如 CSS、图像和 JavaScript 文件。当您导入 HTML 文件时，可以指示 Flare 将资源复制到此目录下的子目录中（例如，用于图像文件的 Images）。Flare 会自动调整内容文件中的路径，以便可以找到资源。

- 5 Images 目录是图像文件的默认目录。

- 6 MasterPages 目录包含 Flare 母版页，可为设置每页都应出现的内容（如标题或页脚）提供便捷方式。

- 7 PageLayouts 目录包含用于格式化打印输出的模板。

- 8 Snippets 目录包含称为代码段的内容片段。您无需剪切和粘贴来重用内容，可以创建一个代码段并在多个位置引用它。

- 9 StyleSheets 目录包含 CSS 文件。Flare 会在此目录中创建一个默认样式表，您可以将自己的样式表复制到此目录。

- 10 Project 目录包含确定项目各种属性的文件，例如内容如何向用户呈现以及主题如何排序。

- 11 ConditionTagSets 目录包含用于控制条件内容的文件。有关条件内容的更多信息，请参见第 10.2.1 节，“条件文本”。

- 12 Glossaries 目录包含术语表文件。术语表定义可以包含在术语表文件中，也可以包含在存储在 Contents 目录下的单独主题文件中。有关术语表的更多信息，请参见第 7 章，术语表。

- 13 Imports 目录包含跟踪导入文件的文件。.flimpfl 文件标识链接的项目，.flimphtml 文件跟踪导入的 HTML 文件集。

- 14 Skins 目录包含皮肤文件，这些文件决定 HTML 输出的行为和外观。

- The `Targets` 目录包含 `target` 文件。每个项目必须至少有一个 target 文件。

- 16 `TOCs` 目录包含 Flare TOC 文件，这些文件确定主题文件的顺序和关系。每个项目中必须至少有一个 TOC 文件。

- 17 `Variables` 目录包含变量定义。

[11] Flare 使用的每种文件类型都有其自己的扩展名。您可以在附录 B 的表 B.1，“Flare XML 文件”中查找这些扩展名。

## 第 3 章 工具包

现有的 HTML 文件或已转换为 HTML 的文件，在成功导入 Flare 之前可能需要进行大量清理。如果遇到太多需要手动修复的问题，您可能会认为从头开始或剪切粘贴纯文本是更好的选择。

幸运的是，有多种工具可供您使用，以避免大多数手动修复。本节介绍其中最重要的工具及其功能。既然气动钉枪触手可及，为什么还要用锤子呢？

这些工具可以帮助完成以下一些任务：

- 创建 XHTML 文件
- 修复和验证 HTML 文件
- 格式化 HTML 文件
- 删除专有样式
- 添加 XML 声明
- 正确格式化逐字块

如果您使用 XML 或 HTML 文件，可能对这里介绍的一些工具已经熟悉。即便如此，除非您已经知道如何处理诸如删除冗余命名空间声明或向锚标记添加 name 属性等任务，否则也不要跳过本章。

此处讨论的所有工具均可在 Windows、Mac OS X 和 Linux 上使用，因此如果您从非 Windows 操作系统导入 HTML 文件，可以在移动文件之前先在该操作系统上准备文件。其中大多数是命令行工具，因此您需要习惯从命令提示符工作，但这也意味着您可以编写使用这些工具来自动执行任务的脚本。

### 3.1. tidy

某些 HTML 文件（尤其是从其他工具转换的文件）包含专有标记和内联 CSS 代码，这可能令人望而生畏。tidy 命令可帮助您清理多余内容，使 HTML 更易读。tidy 已存在多年，但最近由 HTML Tidy Advocacy Community Group (http://www.htacg.org) 进行了更新和重新焕发活力。要利用 tidy 的最新改进，请务必从 http://binaries.html-tidy.org 下载适用于您平台的最新可执行文件。

Tidy 还可以验证和修复 HTML 标记并删除专有属性，例如 Microsoft Word 导出 HTML 时创建的属性。当您使用 **tidy** 验证 HTML 并删除不必要的标记时，将内容导入 Flare 会容易得多。

### 注意

导入期间，Flare 会尝试修复 HTML 并可以将 HTML 转换为 XHTML。但是，导入过程并非万无一失，因此最好在开始导入之前发现并处理问题。此外，如果您希望通过将文件复制到 `Content` 目录（而不是使用 Flare 界面）来将文件导入 Flare，则这些文件必须是有效的 XHTML。

**tidy** 命令行有许多选项，每次使用命令时都要指定这些选项可能会很麻烌。

由于大多数用户反复使用相同的选项，**tidy** 允许您在配置文件中定义选项。示例 3.1 显示了一个示例配置文件。它包含一些标准选项和一些选项（以粗体文本突出显示），这些选项直接影响您将 HTML 文件导入 Flare 的能力。您可以通过在命令行上为该选项指定所需值来覆盖配置文件中指定的选项。

### 注意

有关可用选项的完整列表，请参见 HTML Tidy 5.2.0 Options Quick Reference。从命令行，您可以通过发出命令 **tidy -help-config** 显示所有可用的配置文件选项。命令行选项有时与配置文件选项不同，因此请使用 **tidy -help** 来识别命令行选项。

### 示例 3.1 – tidy 配置文件

```
// Use in the following way:
// tidy -config \path\to\tidy.conf -m <file>.html.
// If HTML_TIDY is set, no need to specify config file
// -m updates the file in place
clean: yes
merge-divs: yes
bare: yes
drop-empty-paras: yes
show-warnings: no
drop-proprietary-attributes: yes
output-xhtml: yes
// character encoding options
ascii-chars: no
char-encoding: utf8
//newline: CRLF
// pretty print options
indent: auto
indent-spaces: 2
word-2000: yes
wrap: 72
tab-size: 2
preserve-entities: no
join-styles: yes
//drop-empty-paras: yes
add-xml-decl: yes
add-xml-space: yes
anchor-as-name: yes
```

示例 3.1 中设置的选项如下：

- • clean – 将表现性标记替换为 CSS。表现应由 CSS 控制，而不是由嵌入的 HTML 标记控制。此选项将删除 <center> 等标记，并在 HTML 页面的 <head> 中创建 CSS 样式块。
- • merge-divs – 合并嵌套的 <div> 标记。转换为 HTML 时有时会引入不必要的 <div> 标记。此选项不会影响具有 id 或 class 属性的标记。
- • bare – 删除 Microsoft 特定的 HTML。
- • drop-empty-paras – 删除或保留空的 <p> 标记。转换为 HTML 时有时会引入不必要的 <p> 标记。
- • show-warnings – 显示或隐藏输出警告。警告可能会分散注意力，但在某些情况下，您可能希望显示它们。
- • drop-proprietary-attributes – 删除专有属性。专有属性可能导致 Flare 导入失败。
- • output-xhtml – 告诉 tidy 是否生成 XHTML。Flare 期望符合 XML 的 HTML，因此如果您导入的 HTML 不是 XHTML，则此选项将创建 XHTML。

从命令行，您可以使用 -asxhtml 指定此选项。

- • char-encoding – 指定输入和输出的字符编码。如果输出中出现未定义的字符，请更改此选项。使用 ascii 而不是 utf8 可能会解决您遇到的任何问题。
- • newline – 指定行终止符。如果您从非 Windows 操作系统移动文件，应指定 CRLF。
- • ascii-characters – 指定是否将命名实体（如 &ndash;）转换为最接近的 ASCII 等效项。此选项会修改 clean 选项的行为。
- • indent – 定义 tidy 应如何缩进块级标记。
- • indent-spaces – 指定缩进的空格数。
- • word-2000 – 删除多余的 Word 插入内容。如果 HTML 文件最初是 Word 文件，请将此选项设置为 yes。
- • wrap – 指定文本换行的列宽。
- • tab-size – 指定制表符停靠位的空格数。
- • preserve-entities – 指定是否保留实体。
- • join-styles – 指定是否合并多个

