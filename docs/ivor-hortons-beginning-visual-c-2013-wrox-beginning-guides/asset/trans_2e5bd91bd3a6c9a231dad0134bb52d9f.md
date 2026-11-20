

请注意，RichTextBlock 元素的 Opacity 属性值为 0，因此文本将不可见。当所有配对都找到时调用的 GameOver() 函数，可以通过将 winMessage 元素的 Opacity 属性值设置为 1.0 来显示其内容：

```cpp
void MainPage::GameOver()
{
    winMessage->Opacity = 1.0;    // Show the win message
}
```

消息区域中可能还有其他消息，因此最好预先准备好隐藏出现在那里的任何其他消息。你可以通过向 MainPage 类添加一个私有辅助函数来实现这一点，其实现方式如下：

```cpp
void MainPage::HideMessages()
{
    auto messageCollection = messageArea->Children;
    for (UIElement^ element : messageCollection)
    {
        element->Opacity = 0;
    }
}
```

该函数获取 Grid 元素 messageArea 的子元素集合。该集合定义在从 UIElement 派生的 FrameworkElement 类中。它遍历集合中的所有子元素，并将每个元素的 Opacity 属性值设置为 0。

你可以在 GameOver() 中调用此辅助函数：

```cpp
void MainPage::GameOver()
{
    HideMessages();    // Hide any other messages
    winMessage->Opacity = 1.0;    // Show the win message
}
```

当你找到所有配对时，获胜消息将神奇地出现。

## 处理游戏控制按钮事件

卡片网格左侧 Grid 元素中的两个 Button 元素是游戏控件。为每个按钮通过“属性”窗格添加名为 Start_Tapped 和 Show_How_Tapped 的 Tapped 事件处理程序。

先实现 Start 按钮处理程序。当发生 Start 按钮事件时，游戏应重置为初始状态，隐藏所有消息，并开始一局新游戏（卡片已洗牌）。这并不困难：

```cpp
void MemoryTest::MainPage::Start_Tapped(Platform::Object^ sender,
    Windows::UI::Xaml::Input::TappedRoutedEventArgs^ e)
{
    HideMessages();    // Clear the message area
    InitializeGame();    // Reset the game
}
```

你已经完成了必要的工作。调用 HideMessages() 会清除消息区域，而 InitializeGame() 会为新游戏设置 cardGrid 中的卡片和元素。

Show_How_Tapped() 处理程序只需在消息区域中显示说明即可。第一步是将另一个 RichTextBlock 元素添加为 messageArea 网格的子元素。你可以在“设计”窗格中执行此操作。请确保将 RichTextBlock 元素添加到网格元素中，而不是作为获胜消息的 RichTextBlock 元素的子元素。你可以使用 Paragraph 元素指定内容，如下所示：

```xml
<RichTextBlock x:Name="playMessage" Opacity="0" Margin="10 0 0 0">
    <Paragraph FontFamily="Verdana" FontSize="30" FontWeight="Bold"
        Foreground="Green">
        <Run Text="How to play:"/>
    </Paragraph>
    <Paragraph FontFamily="Verdana" FontSize="20" FontWeight="Normal"
        Foreground="Black">
        <Run Text="The idea is to find all the pairs of matching cards "/>
        <Run Text="by turning up two at a time."/>
    </Paragraph>
    <Paragraph FontFamily="Verdana" FontSize="20" FontWeight="Normal"
        Foreground="Black">
        <Run Text="If you find a pair, they will fade "/>
        <Run Text="and you can try for another pair."/>
    </Paragraph>
    <Paragraph FontFamily="Verdana" FontSize="20" FontWeight="Normal"
        Foreground="Black">
        <Run Text="If two cards don't match, click either to turn them back over."/>
    </Paragraph>
    <Paragraph FontFamily="Verdana" FontSize="20" FontWeight="Normal"
        Foreground="Black">
        <Run Text="Click the Start button for a new game."/>
    </Paragraph>
</RichTextBlock>
```

这些元素放置在 messageArea Grid 元素结束标签之前。Margin 属性值将从网格左边缘插入 Paragraph 元素中的文本。由此可见，你可以为每个 Paragraph 元素单独设置文本特征。第一个元素的 FontSize 属性值为“30”，而其他元素则使用 20 磅字体显示文本。你可以在每个 Paragraph 元素中单独设置任何文本属性，包括文本颜色。每个 Paragraph 元素都会另起一行。如果 Paragraph 元素的内容无法在父元素宽度内的一行中显示，则内容会自动溢出。RichTextBlock 元素的 Opacity 属性为“0”，因此最初不可见。当所有 Paragraph 子元素的 FontFamily 属性值相同（如本示例所示）时，你可以将其设置为父 RichTextBlock 元素的 FontFamily 属性值。然后可以从子 Paragraph 元素中省略该属性规范。

> **注意** 不得将 Run 元素中 Text 属性值的字符串拆分为两行或多行，但可以将文本放在多个 Run 元素中，如前面的代码所示。

当调用 Show_How_Tapped() 事件处理程序时，需要显示 playMessage 元素：

```cpp
void MemoryTest::MainPage::Show_How_Tapped(Platform::Object^ sender,
Windows::UI::Xaml::Input::TappedRoutedEventArgs^ e)
{
    HideMessages();    // Clear the message area
    playMessage->Opacity = 1;    // Show the instructions
}
```

现在你应该已经拥有一个完全可用的游戏。图 18-9 显示了游戏进行中的情况。

![](img/a15a882028969bf2beb78a417e3d0eec_912_0.png)

图 18-9

元素的 Height 或 Width 属性值不一定是你指定的值。在呈现过程中可能会对其进行调整，你的值被视为可根据上下文修改的建议值。元素的 ActualHeight 和 ActualWidth 属性是其呈现后的高度和宽度。如果你调整模拟器窗口的大小，可以看到这种情况；可以使用鼠标拖动一个角。应用中的所有元素都会相应调整大小。

## 缩放 UI 元素

当完整页面已创建且 UI 元素已呈现时，Page 根元素的 Loaded 事件会发生；如果应用程序大小调整，也会调用该事件。作为卡片 Grid 元素父级的外部 Grid 将根据上下文改变其大小。当调用 Loaded 事件处理程序时，其 ActualHeight 和 ActualWidth 属性值将已确定。

每张卡片都是一个带有背景颜色的 Grid 元素，其中包含一个用于卡片内容的正方形子 Grid 元素。卡片的外部 Grid 元素尺寸会从 cardGrid 自动确定。你可以根据外部 Grid 元素的 ActualHeight 和 ActualWidth 属性值，定义卡片中每个内部 Grid 元素的高度和宽度。因此，你可以在 Page 根元素的 Loaded 事件处理程序中计算包含形状的正方形 Grid 元素的尺寸。

将 Loaded 属性添加到 Page 元素的 XAML 中，值为 "Page_Loaded"，如下所示：

```xml
<Page
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:MemoryTest"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    x:Class="MemoryTest.MainPage"
    mc:Ignorable="d"
    Loaded="Page_Loaded">
    <!-- All the UI elements -->
</Page>
```

将光标放在处理程序名称上，按 F12 转到代码。你可以这样实现处理程序：

```cpp
void MemoryTest::MainPage::Page_Loaded(Platform::Object^ sender,
    Windows::UI::Xaml::RoutedEventArgs^ e)
{
    // Scale all card shapes so they squarely fit their grid cells.
    // Iterate over all children of the cardGrid grid.
    for (size_t i {}; i < cardGrid->Children->Size; ++i)
    {
        // Get the small grid in each cell.
        Grid^ grid = safe_cast<Grid^>(cardGrid->Children->GetAt(i));

        // Get the small grid inside the small grid.
        Grid^ childGrid = safe_cast<Grid^>(grid->Children->GetAt(0));

        // Calculate the scaling factor to keep everything square.
        double scale = 1.0;
        if (grid->ActualWidth > grid->ActualHeight)
        {
            // Landscape mode
            scale = 0.8*grid->ActualHeight / childGrid->ActualHeight;
        }
        else
        {
            // Portrait mode
            scale = 0.8*grid->ActualWidth / childGrid->ActualWidth;
        }

        // Apply scaling factor.
        auto scaleTransform = ref new ScaleTransform();
        scaleTransform->ScaleX = scale;
        scaleTransform->ScaleY = scale;
}
```

