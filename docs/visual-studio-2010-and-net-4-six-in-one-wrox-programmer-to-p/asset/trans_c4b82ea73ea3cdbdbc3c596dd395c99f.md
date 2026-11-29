

选择一个或多个 .snippet 文件后，单击“导入”按钮开始导入代码片段。将显示“导入代码片段”对话框（如图 3-19 所示），以便为每个文件选择导入文件夹。

![](img/82380937858cf194794c233587bd3c1e_96_0.png)

### 图 3-19: 使用“导入代码片段”对话框

窗口左侧窗格显示代码片段文件，右侧窗格列出用于导入代码片段的用户文件夹。导入代码片段文件后，该文件会被物理复制到所选文件夹中。如图 3-19 所示，您可以为每个单独的文件设置导入文件夹。一个文件可以复制到一个或多个文件夹中。图 3-19 说明了一种情况：所选代码片段均要导入到“我的代码片段”文件夹，而其中只有一个即将放入“我的特殊代码片段”文件夹。

Code Snippet Manager 仅允许将代码片段导入到顶级用户文件夹中。

您可以选择支持不同语言的代码片段文件。“导入代码片段”对话框会根据其宿主语言对它们进行分组。您可以单击“上一页”和“下一页”按钮在语言之间翻页并设置相应的文件夹。对话框左侧代码片段窗格上方的标签会告诉您窗格中列出的文件的宿主语言。

单击“完成”按钮后，代码片段文件将立即导入到所选文件夹中并可供使用。

## 高级代码片段功能

在本章中，迄今为止您已了解代码片段的概念、.snippet 文件格式以及 Code Snippet Manager 的作用。让我们来看看代码片段的一些高级功能。

### 文件中的多个代码片段

.snippet 文件的结构经过精心设计，旨在能够描述一个或多个代码片段。<CodeSnippets> 元素是一个容器，可以包含一个或多个 <CodeSnippet> 元素，如清单 3-4 所示。

### 清单 3-4: 一个文件中的多个代码片段

```xml
<?xml version="1.0" encoding="utf-8"?>
<CodeSnippets xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
<!-- First snippet -->
<CodeSnippet Format="1.0.0">
<Header>
<Title>Write an empty line</Title>
<Shortcut>cw</Shortcut>
<Author>Istvan (DiveDeeper) Novak</Author>
<Description>
This snippet inserts a "Console.WriteLine()" invocation into the code.
</Description>
</Header>
<Snippet>
<Code Language="CSharp">
<![CDATA[Console.WriteLine();]]>
</Code>
</Snippet>
</CodeSnippet>
<!-- Second snippet -->
<CodeSnippet Format="1.0.0">
<Header>
<Title>Write a message</Title>
<Shortcut>mw</Shortcut>
<Author>Istvan (DiveDeeper) Novak</Author>
<Description>
This snippet inserts a "Console.Write()" invocation into the code.
</Description>
</Header>
<Snippet>
<Declarations>
<Literal>
<ID>message</ID>
<ToolTip>The message to write to the console</ToolTip>
<Default>Message</Default>
</Literal>
</Declarations>
<Code Language="CSharp">
<![CDATA[Console.Write("*$message$*");]]>
</Code>
</Snippet>
</CodeSnippet>
<!-- Third snippet -->
<CodeSnippet Format="1.0.0">
<Header>
<Title>Write a message with a new line</Title>
<Shortcut>ml</Shortcut>
<Author>(Visual C#) Novak</Author>
<Description>
This snippet inserts a "Console.WriteLine()" invocation into the code.
</Description>
</Header>
<Snippet>
<Declarations>
<Literal>
<ID>message</ID>
<ToolTip>The message to write to the console</ToolTip>
<Default>Message</Default>
</Literal>
</Declarations>
<Code Language="CSharp">
<![CDATA[Console.WriteLine("*$message$*");]]>
</Code>
</Snippet>
</CodeSnippet>
</CodeSnippets>
```

导入代码片段文件后，您将在 Code Snippet Manager 中看到所有代码片段，如图 3-20 所示。

在一个文件中包含多个代码片段，可以方便您管理和部署代码片段——前提是向文件中放入合理数量的 <CodeSnippet> 元素。一个经验法则是：如果将两到五个共享某些共同行为的代码片段放入一个文件中，这应该很容易处理。但是，如果将更多代码片段放入一个文件中，或者将行为非常不同的代码片段放入一个文件中，可管理性就会变得困难，而且还可能导致各种问题。

![](img/82380937858cf194794c233587bd3c1e_98_0.png)

### 图 3-20: 导入包含多个代码片段的文件

### 其他语言中的代码片段

如前所述，Visual Studio 2010 开箱即用支持 HTML、JScript、Visual Basic、Visual C#、XML 和 SQL 的代码片段。但是，代码片段基础设施可用于任何其他语言。Visual Studio 允许创建语言服务来实现其他语言，这些语言可以使用代码片段基础设施来创建自己的代码片段支持。

语言服务可以自定义，以确定它们如何使用代码片段，以及在代码编辑器中针对特定语言提供何种支持。如您所想象，在处理代码片段类型（例如，类型声明、方法声明、方法体等，以及提供环绕类型代码片段）时，Visual Basic 实现与其他语言之间存在很大差异。

语言提供程序可以决定是否实现代码片段，或者如果实现，可以决定支持哪些功能。例如，您可以安装适用于 Visual Studio 2008 的 IronPython Studio，它为 IronPython 语言提供语言服务，并且确实实现了代码片段。图 3-21 显示了带有 Python 语言筛选器和已安装 Python 代码片段的 Code Snippet Manager。

![](img/82380937858cf194794c233587bd3c1e_99_0.png)

当您查看 Python 代码片段文件时，会发现它们使用标准代码片段基础设施，采用众所周知的代码片段架构。您可以肯定地从 <Code> 元素中识别出这些代码片段属于 Python 语言：

```xml
<Snippet>
<Declarations>
<Literal>
<ID>expression</ID>
<ToolTip>Expression to evaluate</ToolTip>
<Default>true</Default>
</Literal>
</Declarations>
<Code Language="python">
<![CDATA[while $expression$:
    $selected$$end$
]]>
</Code>
</Snippet>
```

### 图 3-21: 带有 Python 语言筛选器的 Code Snippet Manager

> Nemerle 编程语言也已与 Visual Studio 2008 集成并支持代码片段。

### 构建在线代码片段提供程序

借助代码片段，您可以创建一个在线存储库，在其中按兴趣选择代码片段，然后将其下载到计算机上。虽然代码片段可以转换为 .snippet 文件格式，但您可以使用 Code Snippet Manager 导入它们，也可以创建自己的自定义设置工具。

拥有代码片段后，您还可以将其以原生 .snippet 文件格式上传到网站。代码片段文件的结构包含一些元素（例如 <Header> 的 <Keywords> 和 <HelpUrl> 子元素），这些元素旨在供在线代码片段提供程序使用，以帮助对代码片段进行分类和组织。

您甚至可以向代码片段添加新信息，尽管当前的代码片段架构不允许创建自定义元素或属性。尽管存在此架构限制，您仍可以添加自己的元素和属性，如以下摘录所示：

```xml
<Snippet>
  <Code Language="CSharp" myAttr="myValue">
    <![CDATA[Console.WriteLine();]]>
  </Code>
  <MyElement>$$$$</MyElement>
</Snippet>
```

在此处，MyElement 和 MyAttr 按架构定义是无效元素，但实际上，Code Snippet Manager 不会根据架构验证 .snippet 文件。当 Code Snippet Manager 找到它要查找的元素时，它会正常工作，并简单地不处理其他元素和属性。

> 虽然您可以使用此技巧，但不推荐这样做。您无法确定未来版本的 Visual Studio 不会更改这种未记录的行为。如果您想提供某种扩展，可以使用 <code> 元素的 kind 属性或嵌套在 <Object> 中的 <Function> 元素。

### 代码片段编辑器

在 Visual Studio 中编辑 .snippet 文件很容易，前提是为其附加相应的 XSD 架构文件，因为 IntelliSense 通过列出当前上下文中可用的元素、属性和值，提供了很大帮助。但是，通过编辑 XML 文件（即使使用 IntelliSense）获得的用户体验并不总是愉快。通常，XML 文件中不太复杂的部分是封装代码模板主体的 <code> 元素。您创建的代码模板越复杂，<Declaration> 部分就越长。当带有声明的代码在屏幕上超过一两页时，您很容易失去焦点。您必须向上和向下翻页才能了解代码模板的内容。

社区认识到，内置的 Visual Studio 代码片段编辑支持可以通过其他工具来改进，这些工具提供类似于编辑原始代码的代码模板编辑功能。表 3-5 显示了社区创建和支持的几个代码片段编辑器。

