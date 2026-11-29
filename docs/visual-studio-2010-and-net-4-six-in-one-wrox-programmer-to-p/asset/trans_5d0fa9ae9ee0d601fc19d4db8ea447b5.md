

```
<Declarations>
  <Literal>
    <ID>message</ID>
    <ToolTip>The message to write to the console</ToolTip>
    <Default>Message</Default>
  </Literal>
  </Declarations>
  <Code Language="CSharp">
    <![CDATA[Console.WriteLine("$message$");]]>
  </Code>
  </Snippet>
  </CodeSnippets>
  </CodeSnippet>
```

请注意，向 `<Snippet>` 节添加了一个定义名为 message 的文本参数的 `<Declarations>` 节。还要注意，`Code` 元素已通过删除不必要的换行符并添加对用美元符号括起来的 message 文本的引用而进行了修改。

再次保存并导入修改后的代码片段声明。代码片段管理器会识别出您正在导入一个已添加到文件夹中的代码片段文件。它会弹出一个对话框，让您决定是重命名、覆盖还是跳过。选择覆盖，修改后的代码片段将替换原始代码片段。

让我们试一下。键入 "vmc" 并按两次 Tab 键后，代码片段的代码将被插入，"Message" 文本会自动被选中，以便您用键入的文本替换它，如图 3-14 所示。

![](img/82380937858cf194794c233587bd3c1e_82_0.png)

您可以看到声明新代码片段是多么容易。现在让我们来看看代码片段定义文件背后的结构。

## 代码片段文件结构

代码片段文件的结构很简单。它没有太多 XML 节点，其结构可以用以下骨架来体现：

```
<?xml version="1.0" encoding="utf-8"?>
<CodeSnippets xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
<CodeSnippet Format="1.0.0">
<Header>
<!-- General information goes here -->
</Header>
<Snippet>
<!-- Here goes the code template -->
</Snippet>
</CodeSnippet>
</CodeSnippets>
```

文件中的所有元素都应位于 http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet 命名空间中，如 <CodeSnippets> 节所示。单个 .snippet 文件可以包含一个或多个代码片段，每个代码片段由一个 <CodeSnippet> 元素表示。只有当其强制性 Format 属性设置为所使用格式的版本号时，该元素才有效。对于 Visual Studio 格式号，主版本号为 1。虽然您可以使用几乎任何次要版本号，但不能将次要版本标记留空。

每个 <CodeSnippet> 必须包含两个强制性节：

- <Header> — 此节定义代码片段的一般信息。代码片段管理器利用此节中的信息来显示代码片段属性。
- <Snippet> — 此节定义代码片段的主体或代码模板。

架构定义要求 <Header> 必须在 <Snippet> 之前指定。但是，即使不满足此条件，您也可以导入代码片段。

## <Header> 元素

<Header> 元素的子节点包含有关代码片段的一般信息，例如其标题、详细描述、用于激活它的快捷方式等。表 3-1 总结了 <Header> 的可用子元素。

## 表 3-1：<Header> 的子元素

| 元素 | 描述 |
|---|---|
| `<Author>` | 此元素是用于指定代码片段作者及任何其他相关信息（如商标、版权符号等）的占位符。 |
| `<Title>` | 这是代码片段的简短标题或名称。此名称显示在代码片段管理器的文件夹列表中。您应保持简短但富有表现力。 |
| `<Description>` | 名称通常无法充分说明代码片段。此元素允许您为代码片段添加更详细的描述，当代码片段在文件夹列表中被选中时，此描述会在代码片段管理器中显示。 |
| `<Shortcut>` | 此元素定义与代码片段一起使用的快捷文本。键入此快捷方式并按 Tab 键将激活代码片段，并处理相关代码模板。当启用代码补全时，此快捷方式也会出现在补全列表中，并带有一个图标，指示该快捷方式将调用代码片段。 |
| `<Keywords>` | 此元素充当 <Keyword> 子元素的容器。每个 <Keyword> 子元素包含代码片段的自定义关键字。虽然 Visual Studio 当前不使用此功能，但它代表了为在线内容提供者对代码片段进行关键字标记的标准方式。 |
| `<SnippetTypes>` | 此元素是零个、一个或多个 `<SnippetType>` 元素的容器，可以具有以下值之一：<br>Expansion — 此代码片段插入到光标处。<br>SurroundsWith — 代码片段可以放置在编辑器中选定的文本周围。<br>Refactoring — 此代码片段用于 Visual C# 重构操作，无法通过快捷方式调用。当您将此值放入自定义代码片段时，它们可以导入到代码片段目录中，但将无法工作。此外，它们不会显示在代码补全列表中。<br>如果您不指定任何 `<SnippetType>` 值，您的代码片段可以放置在代码中的任何位置。 |
| `<HelpUrl>` | 此元素包含您为代码片段编写的任何其他在线支持和帮助信息的链接。目前，此标签仅由 Visual Basic 支持。 |

表 3-1 中显示的所有元素都是可选的，因此，理论上，您可以创建标题信息为空的代码片段。您可以这样做，您的代码片段会被导入，但如果没有标题信息，它将无法工作。例如，如果您不指定 `<shortcut>`，则无法直接从编辑器调用代码片段，只能通过菜单命令调用。您应至少定义 `<shortcut>`、`<Title>` 和 `<Description>` 元素。

## <Snippet> 元素

此元素包含确定代码片段行为的信息。`<Snippet>` 元素下的子节点定义代码模板和代码片段的上下文。这只是子元素的容器。以下讨论将详细描述这些子元素。

### 定义代码

`<code>` 元素是代码模板的占位符。如前面的 ConsoleSnippet 示例源代码所示，此模板包含一些参数，在插入代码片段的默认文本后可以替换这些参数。通常，此模板包含多行，因此 `<code>` 的内容被包含在 XML `CDATA` 节中，以在 XML 解析过程中保留所有空格，如下所示：

```
<Code Language="csharp"><![CDATA[enum $name$
{
    $selected$ $end$
}]]>
</Code>
```

您可以在代码中使用特殊占位符，例如前面示例中的 `$end$` 和 `$selected$`。`$end$` 标记插入代码片段后放置光标的位置。`$selected$` 表示文档中选定的文本，在调用环绕型代码片段时，该文本将插入到其中。

例如，假设您在编辑器中选中了以下文本：

```
Value1,
Value2,
Value3,
```

在此处使用“环绕”功能应用 enum 代码片段将生成以下代码：

```
enum MyEnum
{
    Value1,
    Value2,
    Value3
}
```

插入符将放置在 Value3 之后。

代码元素具有以下几个语义的属性：

- Language — 这是一个必需属性，指定代码片段相关的语言。编辑器使用此值来枚举可以在特定语言上下文中应用的代码片段。支持的值为 CSharp、HTML、JavaScript、SQL、VB 和 XML。

- Delimiter — 这定义了在文本和占位符中使用的字符。默认情况下，它是美元符号 ("$")。您可以更改它，并且当然，您必须相应地修改代码模板，如以下示例所示：

```
<Code Language="CSharp" Delimiter="*">
    <![CDATA[Console.WriteLine("*message*");]]>
</Code>
```

- Kind — 这指定代码片段包含的代码类型，因此也指定必须插入代码片段的位置。可以具有的值为 method body、method decl、type decl、file 和 any。此属性由 Visual Basic 编辑器使用，但被 C# 编辑器忽略。Visual Basic 编辑器仅允许在正确位置调用代码片段。例如，当您在方法体内时，无法激活类型声明代码片段。C# 编辑器不执行任何检查，并允许在编辑器源代码的任何位置激活代码片段。

## 声明文本和对象

在代码模板中，您可以为文本参数和对象使用占位符，以便用户更改默认值。例如，在类声明代码片段中，类型的名称可以是文本参数。

这些占位符嵌套在直接位于 <Snippet> 元素中的 <Declarations> 元素内。文本参数由 <Literal> 对象描述，而对象引用由 <Object> 元素定义。

