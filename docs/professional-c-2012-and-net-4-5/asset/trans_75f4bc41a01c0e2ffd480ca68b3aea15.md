
```csharp
public partial class ShowFontsWindow : Window
{
    public ShowFontsWindow()
    {
        InitializeComponent();
        this.DataContext = Fonts.SystemFontFamilies;
    }
}
```

运行应用程序，你将获得一个包含系统字体系列的大列表，具有斜体、粗体、超细和超细特性，如图 37-1 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_1216_0.png)

图 37-1

## TextEffect

现在让我们来看看 TextEffect，因为它在所有文档元素中也很常见。

TextEffect 定义在命名空间 System.Windows.Media 中，并派生自基类 Animatable，该基类使文本动画成为可能。

TextEffect 使你能够对剪辑区域、前景画笔和变换进行动画处理。通过属性 PositionStart 和 PositionCount，你可以指定动画应用的文本位置。

要应用文本效果，需设置 Run 元素的 TextEffects 属性。在该属性中指定的 TextEffect 元素定义了前景和变换。对于前景，使用名为 brush1 的 SolidColorBrush，并通过 colorAnimation 元素对其进行动画处理。变换使用名为 scale1 的 ScaleTransform，并由两个 DoubleAnimation 元素进行动画处理（XAML 文件 TextEffectsDemo/MainWindow.xaml）：

```xml
<TextBlock ...>
    <TextBlock.Triggers>
        <EventTrigger RoutedEvent="TextBlock.Loaded">
            <BeginStoryboard>
                <Storyboard>
                    <ColorAnimation AutoReverse="True" RepeatBehavior="Forever"
                        From="Blue" To="Red" Duration="0:0:16"
                        Storyboard.TargetName="brush1"
                        Storyboard.TargetProperty="Color" />
                    <DoubleAnimation AutoReverse="True"
                        RepeatBehavior="Forever"
                        From="1.0" To="2.0" Duration="0:0:16"
                        Storyboard.TargetName="scale1"
                        Storyboard.TargetProperty="ScaleX" />
                    <DoubleAnimation AutoReverse="True"
                        RepeatBehavior="Forever"
                        From="1.0" To="2.0" Duration="0:0:16"
                        Storyboard.TargetName="scale1"
                        Storyboard.TargetProperty="ScaleY" />
                </Storyboard>
            </BeginStoryboard>
        </EventTrigger>
    </TextBlock.Triggers>
    <Run FontFamily="Segoe UI">
cn
<Run.TextEffects>
    <TextEffect PositionStart="0" PositionCount="30">
        <TextEffect.Transform>
            <ScaleTransform x:Name="scale1" ScaleX="3" ScaleY="3" />
        </TextEffect.Transform>
        <TextEffect.Foreground>
            <SolidColorBrush x:Name="brush1" Color="Blue" />
        </TextEffect.Foreground>
    </TextEffect>
</Run.TextEffects>
</Run>
</TextBlock>
```

运行应用程序，你可以看到大小和颜色的变化，如图 37-2 和 图 37-3 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_1217_0.png)

图 37-2

![](img/9fdff676649c44eb6299d9627f96c2c3_1217_1.png)

图 37-3

## Inline

所有内联流内容元素的基类是 Inline。你可以在流文档的段落中使用 Inline 元素。因为在段落中，一个 Inline 元素可以跟随另一个，Inline 类提供了 PreviousInline 和 NextInline 属性，用于在元素之间导航。你还可以使用 SiblingInlines 获取同级内联元素的集合。

之前用于写入一些文本的 Run 元素是一个用于格式化或非格式化文本的 Inline 元素，但还有更多。在 Run 元素后换行可以使用 LineBreak 元素。

Span 元素派生自 Inline 类，用于对 Inline 元素进行分组。Span 的内容中只允许使用 Inline 元素。Bold、Hyperlink、Italic 和 Underline 等不言自明的类都派生自 Span，因此具有相同的功能，可以将 Inline 元素作为其内容，但对这些元素的作用方式不同。以下 XAML 代码演示了使用

Bold、Italic、Underline 和 LineBreak，如图 37-4 所示（XAML 文件 FlowDocumentsDemo/FlowDocument1.xaml）：

```xml
<Paragraph FontWeight="Normal">
    <Span>
        <Span>/</Span>
        <Bold>Bold</Bold>
        <Italic>Italic</Italic>
        <LineBreak />
        <Underline>Underline</Underline>
    </Span>
</Paragraph>
```

AnchoredBlock 是一个派生自 Inline 的抽象类，用于将块元素锚定到流内容中。Figure 和 Floater 是派生自 AnchoredBlock 的具体类。因为这两个内联元素与块相关时变得有趣，因此这些元素将在本章后面讨论。

![](img/9fdff676649c44eb6299d9627f96c2c3_1218_0.png)

另一个内联元素是 InlineUIContainer，它映射了之前章节中使用过的 UI 元素。InlineUIContainer 使你能够将所有 UIElement 对象（例如 Button）添加到文档中。以下代码段将带有 ComboBox、RadioButton 和 TextBox 元素的 InlineUIContainer 添加到文档中（结果如图 37-5 所示）（XAML 文件 FlowDocumentsDemo/FlowDocument2.xaml）：

> 注意 当然，你也可以如第 35 章“核心 WPF”中所示对 UI 元素进行样式设置。

```xml
<Paragraph TextAlignment="Center">
    <Span FontSize="36">
        <Italic>cn</Italic>
    </Span>
    <LineBreak />
    <LineBreak />
    <InlineUIContainer>
        <Grid.RowDefinitions>
            <RowDefinition />
            <RowDefinition />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition />
            <ColumnDefinition />
        </Grid.ColumnDefinitions>
        <ComboBox Width="140" Margin="3" Grid.Row="0" Grid.Column="0">
            <ComboBoxItem IsSelected="True">Mignon</ComboBoxItem>
            <ComboBoxItem>Rib Eye</ComboBoxItem>
            <ComboBoxItem>Beef Ribs</ComboBoxItem>
        </ComboBox>
        <ComboBox Grid.Row="0" Grid.Column="1">
            <RadioButton Grid.Row="0" Grid.ColumnSpan="2" Grid.RowSpan="2" Grid.Column="1">
                <RadioButton>Raw</RadioButton>
                <RadioButton>Medium</RadioButton>
                <RadioButton>Well done</RadioButton>
            </RadioButton>
        </ComboBox>
        <StackPanel>
            <Grid Grid.Row="1" Grid.Column="0" Width="140">
                <TextBox />
            </Grid>
        </StackPanel>
    </InlineUIContainer>
</Paragraph>
```

## Block

Block 是块级元素的抽象基类。块用于将包含在特定视图中的元素分组。所有块共有的属性是 PreviousBlock、NextBlock 和 SiblingBlocks，这些属性使你能够在块之间导航。通过设置 BreakPageBefore 和 BreakPageAfter 来在块之前执行页和列分块。Block 还通过 BorderBrush 和 BorderThickness 属性定义边框。

派生自 Block 的类有 Paragraph、Section、List、Table 和 BlockUIContainer。BlockUIContainer 与 InlineUIContainer 类似，可以添加派生自 UIElement 的元素。

Paragraph 和 Section 是简单的块；Paragraph 包含内联元素，Section 用于对其他块元素进行分组。使用 Paragraph 块，你可以确定是否允许在段落内部或段落之间发生页或列分块。KeepTogether 可用于禁止在段落内部分块。KeepWithNext 尝试将一个段落与下一个段落保持在一起。如果段落被页或列分块中断，MinLinesBefore 定义分块后放置的最小行数；MinLinesAfter 定义分块前的最小行数。

Paragraph 块还允许使用 TextDecoration 元素装饰段落内的文本。预定义的文本装饰由 TextDecorations 定义：Baseline、Overline、Strikethrough 和 Underline。

以下 XAML 代码显示多个 Paragraph 元素。一个带有标题的 Paragraph 元素后跟另一个包含属于该标题的内容的 Paragraph 元素。这两个段落通过 KeepWithNext 属性连接。还通过将 KeepTogether 设置为 True 来确保带有内容的段落不会中断（XAML 文件 FlowDocuments/Demo/ParagraphDemo.xaml）：

![](img/9fdff676649c44eb6299d9627f96c2c3_1219_0.png)

图 37-5

```xml
<FlowDocument xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    ColumnWidth="300" FontSize="16" FontFamily="Georgia">
  <Paragraph FontSize="36">
    <Run Lyrics="Run"/>
  </Paragraph>
  <Paragraph>
    <Paragraph TextIndent="10" FontSize="24" KeepWithNext="True">
      <Bold>
        <Run>Mary had a little lamb</Run>
      </Bold>
    </Paragraph>
    <Paragraph KeepTogether="True">
      <Run>Mary had a little lamb</Run>
      <LineBreak />
      <LineBreak />
      <Run>little lamb, little lamb</Run>
      <LineBreak />
      <Run>Mary had a little lamb</Run>
      <LineBreak />
      <Run>whose fleece was white as snow</Run>
      <LineBreak />
      <Run>and everywhere that Mary went</Run>
      <LineBreak />
      <Run>Mary went, Mary went</Run>
      <LineBreak />
      <Run>everywhere that Mary went</Run>
      <LineBreak />
      <Run>the lamb was sure to go</Run>
    </Paragraph>
  </Paragraph>
  <Paragraph TextIndent="10" FontSize="24" KeepWithNext="True">
    <Bold>
      <Run>Humpty Dumpty</Run>
    </Bold>
  </Paragraph>
</FlowDocument>
```
