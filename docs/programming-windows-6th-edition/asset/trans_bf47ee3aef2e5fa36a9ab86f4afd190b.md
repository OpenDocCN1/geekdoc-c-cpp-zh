

指定属性设置的特性。

- TextBlock.Foreground 标签是一个“属性元素”。它是以 XML 元素形式表达的属性。

XAML 对属性元素标签有一个限制：开始标签中不能包含其他内容。被设置为属性的对象必须是位于开始标签和结束标签之间的内容。

以下示例为 SolidColorBrush 的 Color 属性使用了另一组属性元素标签：

```xml
<TextBlock Text="Hello, Windows 8!"
      FontSize="96">
  <TextBlock.Foreground>
    <SolidColorBrush>
      <SolidColorBrush.Color>
        Blue
      </SolidColorBrush.Color>
    </SolidColorBrush>
  </TextBlock.Foreground>
</TextBlock>
```

如果需要，也可以以类似方式设置 TextBlock 的其他两个属性：

```xml
<TextBlock>
  <TextBlock.Text>
    Hello, Windows 8
  </TextBlock.Text>
  <TextBlock.FontSize>
    96
  </TextBlock.FontSize>
  <TextBlock.Foreground>
    <SolidColorBrush>
      <SolidColorBrush.Color>
        Blue
      </SolidColorBrush.Color>
    </SolidColorBrush>
  </TextBlock.Foreground>
</TextBlock>
```

但这真的没有意义。对于这些简单属性，属性属性语法更短、更清晰。属性元素语法派上用场的地方是表达像 LinearGradientBrush 这样更复杂的对象。让我们重新从属性元素标签开始：

```xml
<TextBlock Text="Hello, Windows 8!"
      FontSize="96">
  <TextBlock.Foreground>
  </TextBlock.Foreground>
</TextBlock>
```

将 LinearGradientBrush 放入其中，分为开始标签和结束标签。在此开始标签中设置 StartPoint 和 EndPoint 属性：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

请注意，类型为 Point 的两个属性是用空格分隔的两个数字指定的。如果愿意，可以用逗号分隔这两个数字。

LinearGradientBrush 具有一个 GradientStops 属性，它是 GradientStop 对象的集合，因此请使用另一个属性元素来包含 GradientStops 属性：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <LinearGradientBrush.GradientStops>
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

GradientStops 属性的类型是 GradientStopCollection，因此我们也添加它：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
        <LinearGradientBrush.GradientStops>
            <GradientStopCollection>
            </GradientStopCollection>
        </LinearGradientBrush.GradientStops>
    </LinearGradientBrush>
</TextBlock>
```

最后，将两个 GradientStop 对象添加到集合中：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <LinearGradientBrush.GradientStops>
                <GradientStopCollection>
                    <GradientStop Offset="0" Color="Blue" />
                    <GradientStop Offset="1" Color="Red" />
                </GradientStopCollection>
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

```xml
</GradientStopCollection>
</LinearGradientBrush.GradientStops>
</LinearGradientBrush>
</TextBlock.Foreground>
</TextBlock>
```

就这样：一个完全由标记表示的相当复杂的对象。

## 内容属性

我刚刚向你展示的实例化和初始化 LinearGradientBrush 的语法，实际上比你实际需要的要繁琐一些。当你考虑到目前为止看到的所有 XAML 文件显然都缺少了一些属性和元素时，你可能会相信这一点。请看这段小小的标记片段：

```xml
<Page ... >
    <Grid ... >
        <TextBlock ... />
        <TextBlock ... />
        <TextBlock ... />
    </Grid>
</Page>
```

通过在代码中使用类，我们知道 TextBlock 元素被添加到 Grid 的 Children 集合中，而 Grid 被设置为 Page 的 Content 属性。但是，这些 Children 和 Content 属性在标记中在哪里呢？

好吧，如果你愿意，可以包含它们。以下是 Page.Content 和 Grid.Children 属性元素，它们可以出现在 XAML 文件中：

```xml
<Page ... >
    <Page.Content>
        <Grid.Children>
            <TextBlock ... />
            <TextBlock ... />
            <TextBlock ... />
        </Grid.Children>
    </Page.Content>
</Page>
```

此标记仍然缺少设置为 Grid Children 属性的 UIElementCollection 对象。无法显式包含它，因为只有具有无参数公共构造函数的元素才能在 XAML 文件中实例化，而 UIElementCollection 类缺少该构造函数。

真正的问题是：为什么 XAML 文件中不需要 Page.Content 和 Grid.Children 属性元素？

简单来说：在 XAML 中引用的所有类都可以有一个（且只有一个）被指定为“内容”属性的属性。对于这个内容属性，且仅此属性，不需要属性元素标签。

特定类的内容属性是作为 .NET 特性指定的。在 Panel 类（Grid 派生自该类）的实际类定义中，有以下 ContentProperty 特性：

```
[ContentProperty(Name="Children")]
public class Panel : FrameworkElement
{
    ...
}
```

这意味着很简单。每当 XAML 解析器遇到如下标记时：

```xml
<Grid >
    <TextBlock ... />
    <TextBlock ... />
    <TextBlock ... />
</Grid>
```

它就会检查 Grid 的 ContentProperty 特性，并发现这些 TextBlock 元素应添加到 Children 属性中。

同样，UserControl 类（Page 派生自该类）的定义将 Content 属性定义为其内容属性（如果你大声说出来，可能会听起来适当地多余）：

```
[ContentProperty(Name="Content")]
public class UserControl : Control
{
    ...
}
```

你可以在自己的类中定义 ContentProperty 特性。为此所需的 ContentPropertyAttribute 类位于 Windows.UI.Xaml.Markup 命名空间中。

不幸的是，Windows 运行时的当前文档仅指示类上何时设置了 ContentProperty 特性——例如，请查看 Panel 类主页的 Attributes 部分——但没有说明该属性实际上是什么！你只能通过示例学习并凭习惯记住。

幸运的是，许多内容属性被定义为类中最方便的属性。对于 LinearGradientBrush，内容属性是 GradientStops。虽然 GradientStops 的类型是 GradientStopCollection，但 XAML 不要求显式包含集合对象。以下是 LinearGradientBrush 语法的冗长形式：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <LinearGradientBrush.GradientStops>
                <GradientStopCollection>
                    <GradientStop Offset="0" Color="Blue" />
                    <GradientStop Offset="1" Color="Red" />
                </GradientStopCollection>
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

LinearGradientBrush.GradientStops 属性元素和 GradientStopCollection 标签都不是必需的，因此它简化为：

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <GradientStop Offset="0" Color="Blue" />
            <GradientStop Offset="1" Color="Red" />
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

现在很难想象它还能更简单，同时仍然是有效的 XML。

现在可以重写 GradientBrushCode 程序，使所有内容都在 XAML 中完成：

项目：GradientBrushMarkup | 文件：BlankPage.xaml（摘录）

```xml
<Grid>
    <Grid.Background>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <GradientStop Offset="0" Color="Red" />
            <GradientStop Offset="1" Color="Blue" />
        </LinearGradientBrush>
    </Grid.Background>
    <TextBlock Name="txtblk"
        Text="Hello, Windows 8!"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center">
        <TextBlock.Foreground>
            <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
                <GradientStop Offset="0" Color="Blue" />
                <GradientStop Offset="1" Color="Red" />
            </LinearGradientBrush>
        </TextBlock.Foreground>
    </TextBlock>
</Grid>
```

即使使用属性元素语法，它也比代码版本更具可读性。代码最清楚地说明了某物是如何构建的。标记显示了已完成的构建。

这里有个需要注意的地方——假设你在一个带有多个的 Grid 上定义了一个属性元素

