

children:

```
<Grid>
    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>

    <TextBlock Text="one" />
    <TextBlock Text="two" />
    <TextBlock Text="three" />
</Grid>
```

你也可以将属性元素放在底部：

```
<Grid>
    <TextBlock Text="one" />
    <TextBlock Text="two" />
    <TextBlock Text="three" />

    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>
</Grid>
```

但你不能在属性元素之前放一些内容，之后再放一些内容：

```
<!-- This doesn't work! -->
<Grid>
    <TextBlock Text="one" />

    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>

    <TextBlock Text="two" />
    <TextBlock Text="three" />
</Grid>
```

为什么禁止这样做？当你为 Children 属性包含属性元素标记时，问题就非常明显了：

```
<!-- This doesn't work! -->
<Grid>
    <Grid.Children>
        <TextBlock Text="one" />
    </Grid.Children>

    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>

    <Grid.Children>
        <TextBlock Text="two" />
        <TextBlock Text="three" />
    </Grid.Children>
</Grid>
```

现在很明显，Children 属性被定义了两次，拥有两个独立的集合，这是不合法的。

## TextBlock 的内容属性

如你在第 1 章的 WrappedText 程序中所见，TextBlock 允许你将文本作为内容指定。但是，TextBlock 的内容属性不是 Text 属性。相反，它是一个名为 Inlines 的属性，类型为 InlineCollection，即 Inline 对象的集合，或者更准确地说，是 Inline 派生类的实例。Inline 类及其派生类都可以在 Windows.UI.Xaml.Documents 命名空间中找到。层次结构如下：

```
Object
    DependencyObject
        TextElement
            Block
                Paragraph
            Inline
                InlineUIContainer
                LineBreak
                Run (defines Text property)
                Span (defines Inlines property)
                    Bold
                    Italic
                    Underline
```

这些类允许你在单个 TextBlock 中指定各种格式化的文本。TextElement 定义了 Foreground 和所有与字体相关的属性：FontFamily、FontSize、FontStyle、FontWeight（用于设置粗体）、FontStretch（用于支持扩展和压缩的字体）以及 CharacterSpacing，这些属性都被所有子孙类继承。

Block 和 Paragraph 类主要与名为 RichTextBlock 的增强版 TextBlock 一起使用，我将在后面的章节中讨论它。本讨论的其余部分将完全专注于从 Inline 派生的类。

Run 元素是这里唯一定义 Text 属性的类，而 Text 也是 Run 的内容属性。InlineCollection 中的任何文本内容都会被转换为 Run，除非该文本已经是 Run 的内容。你也可以显式使用 Run 对象来指定文本字符串的不同字体属性。

Span 定义了一个与 TextBlock 相同的 Inlines 属性。这允许 Span 及其子孙类嵌套。Span 的三个子孙类是快捷方式。例如，Bold 类相当于将 FontWeight 属性设置为 Bold 的 Span。

例如，这是一个使用带嵌套的快捷方式类的小型 Inlines 集合的 TextBlock：

```
<TextBlock>
    Text in <Bold><Bold/ and <Italic><Italic/> and
    <Bold><Italic>bold italic</Italic></Bold>
</TextBlock>
```

在解析过程中，所有这些零散的文本片段都会被转换为 Run 对象，因此 TextBlock 的 Inlines 集合包含六个实例：Run、Bold、Run、Italic、Run 和 Bold 的实例。第一个 Bold 项的 Inlines 集合包含一个 Run 对象，第一个 Italic 项的 Inlines 集合也是如此。第二个 Bold 项的 Inlines 集合包含一个 Italic 对象，其 Inlines 集合包含一个 Run 对象。

在 TextBlock 中使用 Bold 和 Italic 清楚地表明，XAML 的语法是基于支持这些元素的类和属性的。如果 Bold 没有 Inlines 集合，就不可能在 Bold 标记中嵌套 Italic 标记。

这是一个更详尽的 TextBlock，展示了更多格式功能：

```
Project: TextFormatting | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Width="400"
    FontSize="24"
    TextWrapping="Wrap"
    HorizontalAlignment="Center"
    VerticalAlignment="Center">
Here is text in a
<Run FontFamily="Times New Roman">Times New Roman</Run> font,
as well as text in a
<Run FontSize="36">36-pixel</Run> height.
<LineBreak />
<LineBreak />
Here is some <Bold>Bold</Bold> and here is some
<Italic>Italic</Italic> and here is some
<Underline>Underline</Underline> and here is some
<Bold><Italic><Underline>bold italic underline and
<Span FontSize="36">bigger and</Span> as well</Span>
</Underline></Italic></Bold>.
</TextBlock>
</Grid>
```

TextBlock 被赋予了明确的 400 像素宽度，以防止其过宽。单个 Run 元素始终可以用于格式化文本片段，如本段前几行所示，但如果你想要嵌套格式化——尤其是与快捷方式类配合使用时——你会想要切换到 Span 及其快捷方式派生类：

这里是 Times New Roman 字体的文本，还有 36 像素高度的文本。

这里有一些 **粗体** 和一些 *斜体* 以及一些下划线和一些 **粗体斜体下划线** 以及 ***更大*** 和 *红色* 文本。

如你所见，LineBreak 元素可以任意换行。理论上，InlineUIContainer 类允许你在文本中嵌入任何 UIElement（例如 Image 元素），但它未被实现。尝试使用它，你将收到错误“Value does not fall within the expected range.”。

## 共享画笔（和其他资源）

假设页面上有多个 TextBlock 元素，你希望其中几个使用相同的画笔。如果是 SolidColorBrush，重复的标记还不算太糟糕。但是，如果是 LinearGradientBrush，情况就会变得混乱。LinearGradientBrush 至少需要六个标签，所有这些重复的标记都会变得非常痛苦，特别是当需要更改某些内容时。

Windows 运行时具有一个名为“XAML 资源”的功能，允许你在多个元素之间共享对象。共享画笔是 XAML 资源的一个常见应用，但最常见的是定义和共享样式。

XAML 资源存储在 ResourceDictionary 中，这是一个键和值类型均为 object 的字典。不过，键通常是字符串。FrameworkElement 和 Application 都定义了名为 Resources 的 ResourceDictionary 类型属性。

SharedBrush 项目展示了在页面上多个元素之间共享 LinearGradientBrush（以及其他一些对象）的典型方法。在 XAML 文件顶部附近，我为该页面的资源集合定义了一个 Resources 属性元素：

Project: SharedBrush | File: BlankPage.xaml (excerpt)

```
<Page ... >
<Page.Resources>
<x:String x:Key="appName">Shared Brush App</x:String>
<LinearGradientBrush x:Key="rainbowBrush">
    <GradientStop Offset="0" Color="Red" />
    <GradientStop Offset="0.17" Color="Orange" />
    <GradientStop Offset="0.33" Color="Yellow" />
    <GradientStop Offset="0.5" Color="Green" />
    <GradientStop Offset="0.67" Color="Blue" />
    <GradientStop Offset="0.83" Color="Indigo" />
    <GradientStop Offset="1" Color="Violet" />
</LinearGradientBrush>
<FontFamily x:Key="fontFamily">Times New Roman</FontFamily>
<x:Double x:Key="fontSize">96</x:Double>
</Page.Resources>
</Page>
```

通常，XAML 文件顶部附近的资源定义被称为“资源部分”。这个特定的 Resources 字典初始化了四个不同类型的项：String、LinearGradientBrush、FontFamily 和 Double。请注意 String 和 Double 上的 ‘x’ 前缀。当然，这些是 .NET 原始类型，但它们不是 Windows 运行时类型，因此不在默认 XAML 命名空间中。x:Boolean 和 x:Int32 类型也可用。

还要注意，这些对象中的每一个都有一个 x:Key 属性。x:Key 属性仅在 Resources 字典中有效。顾名思义，x:Key 属性是字典中该项的键。

在 XAML 文件的主体中，元素通过在一种称为 XAML 标记扩展的特殊标记中使用此键来引用资源。

XAML 标记扩展只有几个，你总能通过花括号识别它们。引用资源的标记扩展由关键字 StaticResource 和键名组成。事实上，你已经多次见过 StaticResource 标记扩展：它为标准 Grid 提供背景画笔。此 XAML 文件的其余部分使用 StaticResource 来获取 Resources 字典中定义的项：

Project: SharedBrush | File: BlankPage.xaml (excerpt)

```
<Page >
...
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="{StaticResource appName}"
FontSize="48"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
<TextBlock Text="Top Text"
Foreground="{StaticResource rainbowBrush}"
FontFamily="{StaticResource fontFamily}"
FontSize="{StaticResource fontSize}"
HorizontalAlignment="Center" />
VerticalAlignment="Top" />
```

