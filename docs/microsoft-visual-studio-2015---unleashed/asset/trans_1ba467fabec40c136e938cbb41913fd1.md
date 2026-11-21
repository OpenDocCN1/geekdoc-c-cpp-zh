

<Snippet>
  <Declarations>
    <Literal Editable="false">
      <ID>classname</ID>
      <ToolTip>Class Name</ToolTip>
      <Function>ClassName()</Function>
      <Default>ClassNamePlaceholder</Default>
    </Literal>
  </Declarations>
  <Code Language="csharp"><![CDATA[public
  $classname$ ()
  {
      $end$
  }]]>
  </Code>
</Snippet>
</CodeSnippets>

此代码片段声明的基本结构在表 7.2 中有所描述。更完整的架构参考可作为 Visual Studio Microsoft 开发者网络 (MSDN) 库的一部分获得；它位于 Visual Studio 2015、参考、XML 架构参考、代码片段架构参考下。

| XML 节点 | 描述 |
| :--- | :--- |
| `<CodeSnippets>` | 所有代码片段信息的父元素。它引用在 Visual Studio 中用于定义代码片段的特定 XML 命名空间。 |
| `<CodeSnippet>` | 单个代码片段的根元素。此标记设置代码片段的格式版本信息。虽然在父元素 `<CodeSnippets>` 内可以包含多个 `CodeSnippet` 元素，但惯例是每个文件放置一个代码片段。 |
| `<Header>` | 用于描述代码片段的数据的元数据容器元素。 |
| `<Title>` | 代码片段的标题。 |
| `<Shortcut>` | 通常与标题相同，这是代码片段插入下拉列表中出现的文本。 |
| `<Description>` | 代码片段的描述。 |
| `<Author>` | 代码片段的作者。 |
| `<SnippetTypes>` | 用于保存描述代码片段类型的元素的父元素。 |
| `<SnippetType>` | 代码片段的类型：展开、重构或环绕代码。你无法创建自定义重构代码片段。此属性实际上用于告诉 Visual Studio 代码片段可以在编辑器窗口中的哪个位置插入：展开代码片段在当前光标位置插入，而环绕代码片段在当前光标位置或选定内容所标识的代码主体之前和之后插入。 |
| `<Snippet>` | 代码片段代码的根元素。 |
| `<Declarations>` | 代码片段使用的文本替换项和对象的根元素。 |
| `<Literal>` | 其值可以作为代码片段展开过程的一部分进行交互式设置的字符串。此标记上的 Editable 属性指示文本替换项是静态的还是可编辑的。`ctor` 代码片段是没有可编辑文本替换项的示例；与你之前看到的窗体透明度代码片段形成对比（后者是带有可编辑文本替换项的代码片段示例，允许你在代码片段插入过程中设置窗体名称）。 |
| `<ID>` | 文本替换项的唯一 ID。 |
| `<ToolTip>` | 当光标置于文本替换项上时显示的工具提示。 |
| `<Function>` | 当文本替换项获得焦点时要调用的函数名称（参见表 8.3）。函数仅适用于 C# 代码片段。 |
| `<Default>` | 要插入到编辑器中的默认字符串文本替换项。 |
| `<Code>` | 包含要插入的实际代码的元素。 |

表 7.2 XML 代码片段文件节点描述

编写代码片段的诀窍是理解文本替换和变量替换的工作原理。例如，假设你想创建一个 C# 代码片段，用于写出一段简单的代码注释，指示某个类已作为代码审查流程的一部分得到审查和批准。换句话说，你想要类似这样的内容。

单击此处查看代码图片

```
// Code review of ContextToken.
// Reviewer: Lars Powers
// Date: 12/1/2015
// Approval: Approved
```

在此代码片段中，你需要将四个文本替换项视为变量；它们每次使用代码片段时都可能更改：类名、审查者姓名、日期和审批状态。你可以在声明部分按如下方式设置它们：

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_339_0.png)

```
<Declarations>
<Literal Editable="False">
<ID>Classname</ID>
<ToolTip>Class name/type being
reviewed</ToolTip>
<Function>ClassName()</Function>
<Default>ClassNameGoesHere</Default>
</Literal>
<Literal Editable="True">
<ID>reviewer</ID>
<ToolTip>Replace with the reviewer's
name</ToolTip>
<Default>ReviewerName</Default>
</Literal>
<Literal Editable="True">
<ID>currdate</ID>
<ToolTip>Replace with the review
date</ToolTip>
<Default>ReviewDate</Default>
</Literal>
<Literal Editable="True">
<ID>approval</ID>
<ToolTip>Replace with Approved or
Rejected</ToolTip>
<Default>Approved</Default>
</Literal>
</Declarations>
```

请注意，你实际上是在调用一个函数，以在代码片段中预填充类名。函数仅适用于 C#；它们在表 7.3 中有所记录。其余的文本替换项依赖开发者将占位符值替换为正确的值。

| 函数 | 描述 |
| :--- | :--- |
| GenerateSwitchCases (enumliteral) | 为包含由 enumliteral 表示的枚举所定义的每个值的 case 语句的 switch 语句创建语法（C#/J#）。 |
| ClassName() | 插入包含代码片段的类的名称（C#/J#）。 |
| SimpleTypeName (typename) | 针对当前代码块生效的 using 语句，获取尽可能短的名称。例如，如果存在 using System 语句，SimpleTypeName(System.Exception) 将返回 Exception（C#）。 |
| CallBase(parameter) | 在为实现或返回基类型的成员创建存根时很有用。当你将 get、set 或 method 指定为参数时，将针对该特定属性访问器或方法创建对基类的调用（C#）。 |

表 7.3 代码片段函数

你还应为代码片段提供一些基本的标头信息。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_339_1.png)

```
<Header>
<Title>review</Title>
<Shortcut>review</Shortcut>
<Description>Code review comment</Description>
<Author>L. Powers</Author>
<SnippetTypes>
    <SnippetType>Expansion</SnippetType>
</SnippetTypes>
</Header>
```

最后剩下的任务是实现 `<Code>` 元素，它包含代码片段的实际文本，并引用我们之前定义的文本替换项。

单击此处查看代码图片

```
<Code Language="csharp">
    <![CDATA[// Review of $classname$
    // Reviewer: $reviewer$
    // Date: $currdate$
    // Approval: $approval$]]>
</Code>
```

将所有这些内容组合在一起后，你将得到清单 7.2 中所示的自定义代码片段。

## 清单 7.2 自定义 C# 代码片段

单击此处查看代码图片

```
<?xml version="1.0" encoding="utf-8" ?>
<CodeSnippet Format="1.0.0">
    <Header>
        <Title>review</Title>
        <Shortcut>review</Shortcut>
        <Description>Code review comment</Description>
        <Author>L. Powers</Author>
        <SnippetTypes>
            <SnippetType>Expansion</SnippetType>
        </SnippetTypes>
    </Header>
    <Snippet>
        <Declarations>
            <Literal Editable="False">
                <ID>classname</ID>
                <ToolTip>Class name</ToolTip>
                <Default>ClassNameGoesHere</Default>
            </Literal>
            <Literal Editable="True">
                <ID>reviewer</ID>
                <ToolTip>Replace with the reviewer's
                name</ToolTip>
                <Default>ReviewerName</Default>
            </Literal>
            <Literal Editable="True">
                <ID>currdate</ID>
                <ToolTip>Replace with the review
                date</ToolTip>
                <Default>ReviewDate</Default>
            </Literal>
            <Literal Editable="True">
                <ID>approval</ID>
                <ToolTip>Replace with Approved or Rejected</ToolTip>
                <Default>Approved</Default>
            </Literal>
        </Declarations>
        <Code Language="csharp">
<![CDATA[// Review of $classname$
// Reviewer: $reviewer$
// Date: $currdate$
// Approval: $approval$]]>
</Code>
    </Snippet>
</CodeSnippet>
```

执行代码片段时，我们的文本替换项（由前面代码中的 $ 符号括起来）将被替换为指定的默认值，并被高亮显示，以便代码片段用户在将其放入编辑器后可以轻松替换它们。我们的 $classname$ 文本替换项略有不同，因为它会调用 ClassName() 函数以获取当前封闭类的名称。

此时，代码片段在语法上已完整。尽管此代码片段向编辑器写入注释，但将代码发送到编辑器的相同过程和结构也适用。如果你想编写一个环绕代码片段，请将 <SnippetType> 更改为 SurroundsWith。

现在你需要让 Visual Studio 感知到该代码片段。

## 将代码片段添加到 Visual Studio

你可以使用 Visual Studio 自身的 XML 编辑器创建 XML 文档并将其保存到某个目录。（这样做的一大好处是，你可以利用由 XML 代码片段架构触发的 IntelliSense，以帮助你处理元素名称和关系。）Visual Studio 安装程序会在你的文档文件夹中创建一个默认目录，用于存放自定义代码片段：user\Documents\Visual Studio 2015\Code Snippets\Visual C#\My Code Snippets。如果将 XML 模板放在此处，Visual Studio 会自动将你的代码片段纳入可用列表。

> **提示**
> 如果你已将代码片段文件放在正确的文件夹中，但它仍未在代码片段管理器对话框中显示，那么文件中很可能存在语法错误。检查此问题的一个好方法是尝试使用“导入”按钮导入代码片段文件。Visual Studio 会立即告诉你该代码片段文件是否有效。

代码片段管理器是从“工具”菜单启动的，是用于浏览可用代码片段、添加新

