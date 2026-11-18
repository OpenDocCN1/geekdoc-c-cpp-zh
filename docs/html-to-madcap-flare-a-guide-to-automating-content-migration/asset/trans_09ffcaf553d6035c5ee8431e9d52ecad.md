
根 `<html>` 标签。（示例 7.7 中创建的术语表文件使用此方法。）

- 向某些 Flare 专有标签添加 `conditions` 属性。[10]

### 注意

对于图像文件等文件，Flare 会创建一个单独的 XML 属性文件来定义条件。此主题在侧边栏“属性文件”中讨论。

将诸如 `Default.PrintOnly` 之类的条件与主题关联本身不足以完成工作。目标文件也必须了解条件。目标文件中的 `ConditionTagExpression` 和 `conditions` 属性控制条件。

要了解这些标签的工作原理，请打开目标编辑器并转到“条件文本”选项卡。要排除标记为 `Default.PrintOnly` 的主题或主题部分，请选择“条件文本”选项卡并为 `Default.PrintOnly` 选中“排除”复选框。Flare 会将以下属性添加到目标文件：`ConditionTagExpression="exclude [Default.PrintOnly]"`。要探索更复杂的条件表达式，请在 UI 中尝试不同的可能性，然后查询生成的目标文件。

## 10.2.1.1. 条件和 TOC 文件

条件通常用于控制输出哪些文件或文件部分。如预期，如果在 TOC 中为 `<TocEntry>` 标签的 `conditions` 属性赋值，该条件可以确定是否包含或排除该条目及其指向的内容。

但是，如果 `<TocEntry>` 标签指向另一个 TOC，并且该 TOC 上的 `<CatapultToc>` 标签包含条件，则 Flare 在创建输出时会忽略 `<CatapultToc>` 标签上的条件。`<CatapultToc>` 标签上的条件仅在全局项目链接下有效（有关详细信息，请参见第 V 部分“使用全局项目链接的模板项目”）。

对于主题级条件，除了使用条件外，您还有另一种选择。只需为每种输出类型创建单独的 TOC 文件，并在每个 TOC 中仅包含合适的文件。虽然这样做可能导致重复，但有时可以澄清您的意图。

## 10.2.2. 代理

Flare `proxy` 是一个 XML 标签，告诉 Flare 在何处插入某些类型的内容。代理可用于创建目录、术语表、列表以及许多其他对象。如果代理引用的对象发生更改，相关代理会自动更新；这是使用代理的主要优势。

我在第 7 章中讨论了术语表代理。以下是另外两个有用的代理：

- Mini-TOC: 创建部分 TOC。
- List-Of: 创建特定元素的列表。

## 10.2.2.1. Mini-TOC

Mini-TOC 代理允许您在特定位置插入本地 ToC。要从 Flare UI 创建 Mini-TOC，请打开主题文件，将光标放置在希望创建本地 ToC 的位置，然后从“插入”菜单下的“代理”菜单中插入 Mini-TOC。

当您插入 Mini-TOC 代理时，可以指定 ToC 的深度。这决定了哪些标题标签会出现。例如，如果将深度设置为 2 且当前标题标签是 `<h2>`，则 ToC 将仅包含当前位置下方的 `<h3>` 和 `<h4>` 标签；较低级别的标签（例如 `<h5>` 或 `<h6>`）不会出现。

Mini-TOC 代理的 XML 非常简单。以下是深度为 2 的代理示例：

```
<MadCap:miniTocProxy style="mc-toc-depth: 2;" />
```

## 10.2.2.2. List-Of 代理

List-Of 代理创建一组指向具有相同标签和相同 class 属性值的元素的超链接列表。例如，如果您使用 class 属性设置为 fig-title 的 `<div>` 标记图形标题，则可以通过引用标签类型及其 class 来创建图形列表。您可以使用“代理”菜单以与插入 Mini-TOC 代理相同的方式从 Flare UI 插入此列表的代理。以下是生成的代理。

```
<MadCap:listOfProxy style="mc-list-of-tag:div;mc-list-of-class:fig-title" />
```

此示例创建一个列表，显示所有 class 属性值为 fig-title 的 `<div>` 标签的文本超链接。Flare 使用每个 `<div>` 标签的文本作为链接文本。此功能使您能够创建图像文件、示例、表格和类似元素的列表。

## 10.2.3. 主版页

要将代码段或代理应用于多个页面，可以将它们添加到主版页，而不是单个主题。主版页的文件扩展名为 .flmsp，位于 Content\Resources\MasterPages 目录中。您可以将主版页与目标文件或特定主题关联。您可以从头开始创建新主版页，或编辑现有主版页并使用文件扩展名 .flmsp 将其另存为新名称。

主版页允许您添加页眉、页脚和代理等内容，这些内容需要在每个页面的同一位置出现。主版页还使您可以轻松地向每个页面添加动态内容。

主版页在您想要添加可放置在页面任何位置的内容（例如脚本块）时也很有用。如果您有一个代码段（如侧边栏“代码段和 JavaScript”中所示），则可以将其包含在主版页中，而不是每个主题中。

## 10.2.3.1. 主版页和主题

从 Flare UI 中，您可以在“属性”对话框窗口的“主题属性”选项卡中将主题与新主版页关联。但是，如果您想手动执行此操作，可以创建一个将 mc-master-page 属性指向主版文件的 html 样式，然后将 class 属性添加到将使用新主版页的主题的 `<html>` 标签。步骤如下：

- 打开主题，并向 `<html>` 标签添加值为 other 的 class 属性。
- 按如下所示在 CSS 文件中添加对主版页的引用：

```
html.other
{
  mc-master-page: url('..//MasterPages/other.flmsp');
}
```

- 将 url 的值设置为相对于 CSS 文件的新主版页位置。在前面的示例中，CSS 文件位于 Content\StyleSheets 目录中。

## 10.2.3.2. 主版页和目标

如果为项目设置了 MasterStylesheet 属性，则目标主版页将默认为此值。要更改目标的主版页，请打开目标编辑器并更改“高级”选项卡上的“主版页”属性。这会将 `<CatapultTarget>` 标签上的 MasterPage 属性指向新主版页。

## 10.2.4. 切换器和弹出窗口

Flare 具有与 JQuery JavaScript 库中的功能相对应的两个功能：切换器和弹出窗口。Flare 切换器用于切换元素的可见性。例如，假设您有一个大型表格，仅部分受众感兴趣。您可以添加一个切换器控件，以便表格不会分散其他读者的注意力。

要设置切换器，请将表格标题包装在 `<MadCap:toggler>` 标签中：

```
<MadCap:toggler targets="My Table">My Table Title</MadCap:toggler>
```

然后，通过向表格添加 MadCap:targetName 属性来标识目标表：

```
<table MadCap:targetName="My Table">
```

MadCap:targetName 和 targets 属性的值必须匹配。您可以在 targets 属性中命名多个目标，这样可以切换多个元素。

当您打开包含切换的主题文件时，切换器图标会出现在您用 `<MadCap:toggler>` 标签包装的文本左侧。单击此图标会显示隐藏的文本。

Flare 文本弹出窗口创建与 JQuery 弹出窗口类似的效果。要创建 Flare 文本弹出窗口，请在希望弹出窗口出现的位置插入以下 XML 文本：

```
<MadCap:popup>
<MadCap:popupHead>Some text</MadCap:popupHead>
<MadCap:popupBody>Put explanatory text here.</MadCap:popupBody>
</MadCap:popup>
```

[8]此示例假设您的代码段文件位于标准位置：
Content\Resources\Snippets。

[9]确保省略 -s 选项，因为您需要的是片段，而不是完整的 HTML 文件。

[10]conditions 属性适用于大多数 Flare 专有根标签和某些非根标签。例如，`<TocEntry>` 标签支持 conditions 属性。由于 MadCap 不发布其专有架构，您可能需要进行实验以确定可以在何处使用 conditions 属性。
