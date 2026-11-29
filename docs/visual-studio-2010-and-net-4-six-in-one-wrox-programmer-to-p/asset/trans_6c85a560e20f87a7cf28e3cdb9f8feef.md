

从用户的角度来看，字面量参数和对象引用非常相似。Visual Studio 团队在设计代码片段功能时，在其语义上做了如下区分：

- `<Literal>` — 此元素用于标识代码片段内部完全包含的一段代码的替换项，但插入到代码后可能会被自定义。例如，应将字符串字面量、数值和某些变量名声明为字面量。

- `<Object>` — 此元素用于标识代码片段所需但可能在片段本身之外定义的项。例如，应将 Windows Forms 控件、ASP.NET 控件、对象实例和类型实例声明为对象。

两个元素都有一个名为 `Editable` 的可选布尔属性，默认值为 `true`。你可以将其值设置为 `false`（或 0），以在插入代码片段后禁用用户编辑。你可能会问，既然 `Editable` 属性可用，为什么要将字面量设为只读呢。在本章后面，你将学习代码片段函数，届时你就会明白为什么要使用只读字面量。

表 3-2 定义了可以嵌套在 `<Literal>` 或 `<Object>` 中的元素。

## 表 3-2: `<Literal>` 和 `<Object>` 的子元素

| 元素 | 说明 |
| :--- | :--- |
| `<ID>` | 此必需元素指定字面量参数或对象的标识符。该标识符将放置在代码模板中，由分隔符（默认为美元符号）括起来。必须且只能使用一个 `<ID>` 元素。标识符不能是 end 或 selected，因为这些是保留字。 |
| `<Default>` | 此必需元素指定插入代码片段时对象或字面量参数的默认值。但是，你可以省略此元素，在这种情况下，字面量将被替换为空格字符。 |
| `<Type>` | 指定字面量或对象的类型。此参数仅针对 `<Object>` 进行处理。但是，你也可以为 `<Literal>` 设置它。`<Object>` 定义中必须且只能有一个 `<Type>` 元素。 |
| `<Tooltip>` | 此可选元素指定为字面量参数或对象显示的提示。你应该描述字面量或对象的预期值和预期用途。 |
| `<Function>` | 此可选元素指定当字面量在 Visual Studio 中获得焦点时要执行的函数。目前，此元素仅用于 C# 编写的代码片段。对于其他语言上下文，将忽略此元素。 |

## 语言相关功能

如前所述，一些代码片段功能的实现方式取决于语言上下文。例如，Visual Basic 不支持环绕型代码片段，而其他语言支持。相比之下，Visual Basic 允许在插入代码模板并终止占位符编辑后，显示和隐藏代码模板占位符。

以下各节将探讨与代码片段文件结构相关的一些语言特定功能。

## <Imports> 和 <References>

<Snippet> 部分有两个仅在 Visual Basic 中支持的子元素。当你将一段代码插入现有代码文本时，即使该代码在语法上是正确的，也可能出于多种原因导致整个源文件无法编译。最重要的原因之一是，插入的代码中使用的类型和成员引用无法在其使用的上下文中解析。

你可以使用 <Imports> 元素来定义在插入代码片段时应添加到代码中的命名空间。例如，如果你的代码片段涉及创建和使用流或文件，它可能使用 System.IO 命名空间中的类型。你不必在代码模板中使用带有 System.IO 命名空间前缀的完整类型名，而是可以将以下元素添加到 <Snippet> 部分：

```
<Imports>
  <Import>
    <Namespace>System.IO</Namespace>
  </Import>
</Imports>
```

<Imports> 是一个容器，包含一个或多个 <Import> 元素，每个元素都有且只有一个 <Namespace> 元素。

有时，插入的代码会使用片段所在项目未引用的程序集中的类型。<References> 元素是一个容器，包含一个或多个 <Reference> 元素，以便在将代码片段插入代码时添加对程序集的引用。以下摘录展示了如何使用 <References>：

```
<References>
  <Reference>
    <Assembly>System.Data.dll</Assembly>
    <Url>http://msdn.microsoft.com/en-us/library/system.data(VS.100).aspx</Url>
  </Reference>
  <Reference>
    <Assembly>
      MyCompany.Widgets.dll, Version=1.0, Culture=neutral,
      PublicKeyToken=0123456789abcdef
    </Assembly>
    <Url>http://mycompany.com/Widgets/overview.html</Url>
  </Reference>
</References>
```

`<Reference>` 元素有两个嵌套元素：

- `<Assembly>`— 这是必需的，包含要引用的程序集的名称。名称可以是程序集的短名称（如前示例所示的 System.Data.dll）或其强名称（如 MyCompany.Widgets.dll）。

- `<Url>`— 这是一个可选元素，可以设置为提供有关程序集及其封装类型的更多信息的链接。

## 代码片段函数

`<Literal>` 和 `<Object>` 元素可能包含一个名为 `<Function>` 的子元素，该元素仅由 C# 代码编辑器处理。`<Function>` 包含带参数的名称，当字面量或对象占位符在编辑器中获得焦点时将执行该函数。

表 3-3 汇总了 C# 代码编辑器可以处理的函数名称：

| 函数 | 说明 |
|---|---|
| ClassName() | 检索包含正在插入的代码片段的类的名称。在创建构造函数或析构函数声明代码或实例化语句时，此函数非常有用。 |
| GenerateSwitchCases(EnumLiteral) | 根据 EnumLiteral 定义的类型生成带有相关 case 语句的 switch 语句。EnumLiteral 参数可以是枚举类型，也可以是带有枚举类型的 `<Literal>` 的引用。 |
| SimpleTypeName(TypeName) | 将 TypeName 参数中的名称减少为在插入代码片段的上下文中的最简单形式。此函数通过在类型引用中删除不必要的命名空间标记，帮助你使代码更易读。 |

让我们创建一个示例，展示如何使用这些代码片段函数。清单 3-3 中的示例有些牵强，可能没有太多实际用途，但它确实有助于说明这些函数。它将创建一个枚举成员字段和一个公共构造函数，用于输出调试信息并提供一个 switch 语句。

## 清单 3-3: 代码片段函数示例

```xml
<?xml version="1.0" encoding="utf-8"?>
<CodeSnippets xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
<CodeSnippet Format="1.0.0">
<Header>
<Title>Enumeration logger</Title>
<Shortcut>logger</Shortcut>
<Author>Istvan (DiveDeeper) Novak</Author>
<Description>Creates a logger method for an enumeration.</Description>
<Snippet>
<Declarations>
<Literal>
<ID>type</ID>
<ToolTip>Enum member type</ToolTip>
<Default>EnumType</Default>
</Literal>
<Literal Editable="false">
<ID>Debug</ID>
<Function>SimpleTypeName(System.Diagnostics.Debug)</Function>
</Literal>
<Literal Editable="false">
<ID>ClassName</ID>
<Function>ClassName()</Function>
<Default>ClassNameDefault</Default>
</Literal>
<Literal>
<ID>Expr</ID>
<ToolTip>Expression to switch on</ToolTip>
<Default>switchExpr</Default>
</Literal>
<Literal Editable="false">
<ID>cases</ID>
<Function>GenerateSwitchCases($enumExpr$)</Function>
<Default>default:</Default>
</Literal>
</Declarations>
<Code Language="CSharp">
<![CDATA[
private Type$ _enumValue;
public className$(Type$ enumValue)
{
_enumValue = enumValue;
$Debug$.WriteLine("Value : {0}", _enumValue);
switch ($enumExpr$)
{
$cases$
}
]]>
</Code>
</Snippet>
</CodeSnippets>
```

