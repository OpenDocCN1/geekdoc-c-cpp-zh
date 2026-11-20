

将以下内容添加到 MainPage 类作为私有成员：

```cpp
Windows::UI::Xaml::Media::SolidColorBrush^ steelBrush; // Card highlighted
Windows::UI::Xaml::Media::SolidColorBrush^ azureBrush; // Card normal
```

你可以在 MainPage 构造函数中初始化这些内容：

```cpp
MainPage::MainPage() : cardUp {}, card2Up {}, pairCount {}
{
    InitializeComponent();
    // Brushes for card colors
    steelBrush = ref new SolidColorBrush(Windows::UI::Colors::SteelBlue);
    azureBrush = ref new SolidColorBrush(Windows::UI::Colors::Azure);
    // Rest of the code as before...
}
```

卡片将由 Card_Exited() 处理程序恢复到其原始颜色：

```cpp
void MemoryTest::MainPage::Card_Exited(Platform::Object^ sender,
    Windows::UI::Xaml::Input::PointerRoutedEventArgs^ e)
{
    safe_cast<Grid^>(sender)->Background = azureBrush;
}
```

如果你重新编译并运行应用程序，应该能看到卡片高亮效果。

## 处理卡片背面事件

点击卡片背面会翻转卡片。这由 MainPage 的 CardBack_Tapped() 成员函数处理。如果是第一张翻转的卡片，则该卡片会被记录在 cardUp 中，成员函数随即结束。如果另一张卡片已经翻转（由 card2Up 非空指示），则触发当前事件的卡片即为第二张卡片。在这种情况下，函数必须检查两张卡片是否相同。如果相同，则表示找到了一对，因此函数将更新 pairCount 并禁用这些卡片的事件。它还会将卡片句柄存储在 pairsFound 向量中。它还会稍微淡化卡片，以显示它们不再参与游戏。

如果不相同，玩家必须点击任意一张已翻面的卡片，将两张卡片都翻回背面，然后再尝试寻找另一对。为确保此过程发生，函数将禁用所有其他卡片（即显示背面的卡片）的事件。当点击两张卡片中任意一张的正面时，将调用 Shape_Tapped() 处理程序，它应将两张卡片都翻回显示背面，并恢复所有其他卡片的事件。

CardBack_Tapped() 的代码如下所示：

```cpp
void MemoryTest::MainPage::CardBack_Tapped(Platform::Object^ sender,
    Windows::UI::Xaml::Input::TappedRoutedEventArgs^ e)
{
    // There may be 0 or 1 cards already turned over
    // If there is 1, the card handle will be in cardUp
    TextBlock^ cardBack = safe_cast<TextBlock^>(sender); // Always a card back handle
    cardBack->Visibility = Windows::UI::Xaml::Visibility::Collapsed; // Hide the back
    // Find the card for the back so the shape can be made visible
    Card^ theCard;
    for(auto card : cardPack)
    {
        if(cardBack == card->Back)
        {
            // We have found the card so show the front
            card->Shape->Visibility = Windows::UI::Xaml::Visibility::Visible;
            theCard = card;
            break;
        }
    }
    if(cardUp)
    {
        cardUp = theCard;
    }
    else
    {
        card2Up = theCard;
        if(cardUp->type == card2Up->type && cardUp->Color == card2Up->Color)
        {
            // We have a pair!
            pairsFound->Append(cardUp);
            pairsFound->Append(card2Up);
            DisableCard(cardUp);
            DisableCard(card2Up);
            cardUp = card2Up = nullptr;
            if(++pairCount == cardCount/2)
                GameOver();
        }
        else
        {
            // Two cards up but no pair so we now want a Tapped event on either
            // Disable Tapped event for card backs and PointerEntered
            // and PointerExited events for other cards
            for(size_t i {}; i < cardBacks->Length; ++i)
            {
                if(cardBacks[i] == cardUp->Back || cardBacks[i] == card2Up->Back)
                    continue;
                cardBacks[i]->IsTapEnabled = false;
                grids[i]->IsHitTestVisible = false;
            }
        }
    }
}
```

翻转卡片涉及隐藏背面并显示正面。触发事件的卡片背面通过将其 Visibility 属性设置为 Collapsed 来隐藏。然后函数在 cardPack 中搜索具有该背面的卡片对象。它通过将形状的 Visibility 属性设置为 Visible 来显示该卡片的正面。然后它检查是一张还是两张卡片已翻面，并按本节开头所述继续进行。如果 pairCount 达到卡片总数的一半，则表示所有配对都已找到，因此会调用 GameOver() 函数来结束游戏。将此函数添加为 MainPage 类的私有成员：

```cpp
void GameOver();
```

向 .cpp 文件添加骨架实现：

```cpp
void MainPage::GameOver()
{
    // Code to be added later...
}
```

CardBack_Tapped() 函数调用一个名为 DisableCard 的辅助函数，因此请将以下内容添加为 MainPage 类的私有成员：

```cpp
void DisableCard(Card^ card);
```

MainPage.xaml.cpp 中的实现如下：

```cpp
void MainPage::DisableCard(Card^ card)
{
    card->Shape->IsTapEnabled = false;    // Disable Tapped event...
    card->Shape->Opacity = 0.5;

    // Get the parent Grid for shape
    auto grid = safe_cast<Grid^>(card->Shape->Parent);
    grid = safe_cast<Grid^>(grid->Parent);
    grid = safe_cast<Grid^>(grid->Parent);
    grid->IsHitTestVisible = false;    // Disable hit test
    grid->Background = azureBrush;    // Make sure of color
}
```

这会禁用参数引用的 Card 对象的 Tapped 事件，并将其 Opacity 属性值设置为 0.5，使其半透明。背景颜色可能是高亮颜色，因此将其设置为正常颜色以确保如此。

## 处理形状事件

当 Shape 对象发生 Tapped 事件时，必须至少有一张卡片正面朝上，否则该事件无法发生，且可能有两张卡片正面朝上。如果只有一张，Tapped 事件处理程序应将该卡片翻回背面，这样玩家就可以更改对第一次选择的想法。如果有两张卡片正面朝上，则表示一次失败的配对选择，因此其他卡片背面的 Tapped 事件将被禁用。因此，当有两张卡片正面朝上时，处理程序必须将卡片翻回，然后为所有非配对的背面启用 Tapped 事件。

Shape_Tapped() 的代码如下：

```cpp
void MemoryTest::MainPage::Shape_Tapped(Platform::Object^ sender,
    Windows::UI::Xaml::Input::TappedRoutedEventArgs^ e)
{
    // With this event there is always at least one card up but could be two.
    // If only one card is up, the handle is in cardUp
    Shape^ shape = safe_cast<Shape^>(sender);
    if(cardUp && card2Up)
    {
        // Two cards up so turn over both cards
        cardUp->Shape->Visibility = Windows::UI::Xaml::Visibility::Collapsed;
        cardUp->Back->Visibility = Windows::UI::Xaml::Visibility::Visible;
        card2Up->Shape->Visibility = Windows::UI::Xaml::Visibility::Collapsed;
        card2Up->Back->Visibility = Windows::UI::Xaml::Visibility::Visible;
        // Enable events for all card backs and background grids
        for(size_t i {}; i < cardBacks->Length; ++i)
        {
            if(IsFound(cardBacks[i]))
                continue;
            cardBacks[i]->IsTapEnabled = true;
            grids[i]->IsHitTestVisible = true;
        }
        cardUp = card2Up = nullptr; // Reset both handles to cards up
    }
    else
    {
        // only one card up and it was clicked so turn over the card
        cardUp->Shape->Visibility = Windows::UI::Xaml::Visibility::Collapsed;
        cardUp->Back->Visibility = Windows::UI::Xaml::Visibility::Visible;
        cardUp = nullptr;
    }
}
```

这会调用一个名为 IsFound() 的辅助函数，用于检查卡片背面是否属于之前找到的一对中的卡片。请将以下内容添加到 MainPage 类中，始终放在私有部分：

```cpp
bool IsFound(Windows::UI::Xaml::Controls::TextBlock^ back);
```

该函数的实现如下：

```cpp
bool MainPage::IsFound(TextBlock^ back)
{
    for(auto cardFound : pairsFound)
    {
        if(cardFound && cardFound->Back == back) return true;
    }
    return false;
}
```

这会遍历 pairsFound 向量中的卡片。当某张卡片的 back 属性值与参数匹配时，函数返回 true。如果未找到任何卡片，则返回 false。此时你应该可以尝试游戏了。找到所有配对时不会发生任何事情，且目前还无法开始新游戏。

## 识别胜利

当所有配对都找到时，会调用 GameOver()。应以某种方式确认成功。你可以在消息区域显示一条识别胜利的消息。返回 MainPage.xaml。在游戏网格底部的 messageArea Grid 元素中添加一个 RichTextBlock 控件。你可以使用 Paragraph 元素指定文本，就像处理游戏标题时一样。messageArea 元素的 XAML 应如下所示：

```xml
<Grid x:Name="messageArea" Grid.Column="1" Grid.Row="2" Margin="10,0,0,0"
      Background="Bisque">
    <RichTextBlock x:Name="winMessage" Opacity="0" FontFamily="Freestyle Script"
                   FontWeight="Bold" FontSize="90" TextAlignment="Center" Foreground="Red">
        <Paragraph>
            <Run Text="YOU WIN!!!"/>
        </Paragraph>
    </RichTextBlock>
</Grid>

