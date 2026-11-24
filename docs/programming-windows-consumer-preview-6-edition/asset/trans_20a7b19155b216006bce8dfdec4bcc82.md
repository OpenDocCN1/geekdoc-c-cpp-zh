
有了该信息，通常假设视频显示器的分辨率为 96 DPI，因此 96 像素字体即为 72 磅字体（高一英寸），而默认的 11 像素字体为 8.25 磅字体。

Windows 用户可以设置所需的屏幕分辨率。Metro 风格应用程序可以从 DisplayProperties 类获取用户设置，该类几乎主导了 Windows.Graphics.Display 命名空间。不过，对于大多数用途，假设分辨率为 96 DPI 即可，并且你会对打印机使用相同的假设。根据这一假设，我倾向于使用表示英寸简单分数的像素尺寸：48（1/2"）、24（1/4"）、12（1/8"）和 6（1/16"）。

你已经看到，如果移除 Foreground 属性，你会在深色背景上得到白色文本。背景并非纯黑，但 Grid 引用的预定义 ApplicationPageBackgroundBrush 标识符与其接近。

Hello 项目还包括一对另外两个文件：App.xaml 和 App.xaml.cs 共同定义一个名为 App 的类，该类派生自 Application。虽然一个应用程序可以有多个 Page 派生类，但它只有一个 Application 派生类。这个 App 类负责影响整个应用程序的设置或活动。

试试这个：在 App.xaml 文件的根元素中，将 RequestedTheme 属性设置为 Light。

```xml
<Application
    x:Class="Hello.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:Hello"
    RequestedTheme="Light">
    ...
</Application>
```

唯一的选项是 Light 和 Dark。现在你得到一个浅色背景，这意味着 ApplicationPageBackgroundBrush 标识符引用的颜色不同。如果 Page 或 TextBlock 上的 Foreground 属性没有显式设置，你也会得到黑色文本，这意味着在该主题下 Foreground 属性具有不同的默认值。

在本书余下部分的许多示例程序中，我将使用浅色主题而不加说明。我认为屏幕截图在页面上看起来更好，如果你决定打印书中的页面，它们也不会消耗那么多墨水。但是，请记住，许多小型设备和越来越多的大型设备都采用有机发光二极管（OLED）技术构建显示屏，如果屏幕不像广告牌那样明亮，这些显示屏的功耗更低。功耗降低是深色配色方案越来越流行的原因之一。

当然，你可以通过显式设置 Grid 的 Background 和 TextBlock 的 Foreground 来完全指定自己的颜色：

```xml
<Grid Background="Blue">
    <TextBlock Text="Hello, Windows 8!"
        Foreground="Yellow" 
        />
</Grid>
```

对于这些属性，Visual Studio 的 IntelliSense 提供 140 个标准颜色名称，再加上 `Transparent`。这些实际上是 `Colors` 类的静态属性。或者，你可以直接以十六进制指定红绿蓝（RGB）值，值范围从 00 到 FF，前面加上井号：

```xml
Foreground="#FF8000"
```

这是最大红色、一半绿色和无蓝色。开头的可选第四个字节是 alpha 通道，00 表示透明，FF 表示不透明。这是一个半透明红色：

```xml
Foreground="#80F00000"
```

`UIElement` 类还定义了一个 `Opacity` 属性，可以设置为 0（透明）到 1（不透明）之间的值。在 HelloImage 中，尝试将 `Grid` 的 `Background` 属性设置为非黑色（例如 Blue），并将 `Image` 元素的 `Opacity` 属性设置为 0.5。

当使用字节指定颜色时，这些值符合熟悉的 sRGB（“标准 RGB”）颜色空间。这个颜色空间可以追溯到阴极射线管显示器时代，当时这些字节直接控制照亮像素的电压。非常幸运的是，像素亮度的非线性与人眼对亮度感知的非线性大致相互抵消，因此这些字节值通常在感知上似乎是线性的，或近乎线性。

另一种选择是 scRGB 颜色空间，它使用 0 到 1 之间的值，与光强度成正比。这是一个中等灰色的值：

```xml
Foreground="#sc# 0.5 0.5 0.5"
```

由于人眼对光强度的对数响应，这个灰色看起来会太亮，不足以被归类为中等。

如果你需要显示键盘上没有的文本字符，可以使用标准 XML 字符转义以 Unicode 指定它们。例如，如果你想显示文本 "This costs €55"，但只能使用美国键盘，你可以像这样以十进制指定 Unicode 欧元符号：

```xml
<TextBlock Text="This costs &#8364;55" ...
```

或者你可能更喜欢十六进制：

```xml
<TextBlock Text="This costs &#x20AC;55" ...
```

或者你可以直接将文本粘贴到 Visual Studio 中，就像我本章后面的程序中显然做的那样。

与标准 XML 一样，字符串可以包含以与符号开头的特殊字符：

- &amp; 是与符号
- &apos; 是单引号（"apostrophe"）
- &quot; 是双引号
- &lt; 是左尖括号（"less than"）
- &gt; 是右尖括号（"greater than"）

设置 `TextBlock` 的 `Text` 属性的替代方法是将元素分为开始标记和结束标记，并将文本指定为内容：

```xml
<TextBlock>
    Hello, Windows 8!
</TextBlock>
```

正如我将在第 2 章中讨论的，将文本设置为 `TextBlock` 的内容并不完全等同于设置 `Text` 属性。它实际上更强大。但是，即使不利用其他功能，将文本指定为内容对于显示大量文本也很有用，因为与处理带引号的文本相比，你不必太担心多余的空白。`WrappedText` 项目通过将此文本指定为 `TextBlock` 的内容来显示整个段落：

### 项目：WrappedText | 文件：BlankPage.xaml（摘录）

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock FontSize="48"
               TextWrapping="Wrap">
For a long time I used to go to bed early. Sometimes, when I had put out my candle, my eyes would close so quickly that I had not even time to say "I'm going to sleep." And half an hour later the thought that it was time to go to sleep would awaken me; I would try to put away the book which, I imagined, was still in my hands, and to blow out the light; I had been thinking all the time, while I was asleep, of what I had just been reading, but my thoughts had run into a channel of their own, until I myself seemed actually to have become the subject of my own book: a church, a quartet, the rivalry between François I and Charles V. This book, persisting in my memory after I had awakened, it did not disturb my mind, but it lay like scales upon my eyes and prevented them from registering the fact that the candle was no longer burning. Then it would begin to seem unintelligible, as the thoughts of a former existence must be to a reincarnate spirit; the subject of my book would separate itself from me, leaving me free to choose whether I would form part of it or no; and at the same time my sight would return and I would be astonished to find myself in a state of darkness, pleasant and restful enough for the eyes, and even more, perhaps, for my mind, to which it appeared incomprehensible, without a cause, a matter dark indeed.
</TextBlock>
</Grid>
```

注意 `TextWrapping` 属性。默认值是 `TextWrapping.NoWrap` 枚举成员；`Wrap` 是唯一的替代项。你还可以将 `TextAlignment` 属性设置为 `TextAlignment` 枚举的成员：`Left`、`Right` 或 `Center`。虽然 `TextAlignment` 枚举还包含 `Justify` 成员，但当前版本的 Windows 运行时不支持它。

你可以以竖屏模式或横屏模式运行此程序：
