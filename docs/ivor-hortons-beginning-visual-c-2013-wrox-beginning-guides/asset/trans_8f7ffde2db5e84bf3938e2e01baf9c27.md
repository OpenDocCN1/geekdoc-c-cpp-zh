

```
cardBacks[index] = safe_cast<TextBlock^>(element);
                    element->Visibility = Windows::UI::Xaml::Visibility::Visible;
                }
            }
        }
    }
```

要访问父元素的子元素，需从其 Children 属性的值中获取子元素集合的句柄。然后遍历此集合中的元素，并将 UIElement^ 句柄强制转换为实际存储的类型。对于 cardGrid 的子元素，这很简单，因为句柄全是 Grid^ 类型，且每个都有一个 Grid 子元素。对于这些 Grid 对象的子元素，你需要做一点工作来确定类型。

外层基于范围的 for 循环遍历 cardGrid 中的 Grid 子元素集合。Grid 对象的 GetRow() 和 GetColumn() 函数分别返回作为参数传递的句柄所引用子元素的行索引和列索引。对于每个内部 Grid 元素，你遍历其子元素集合。通过将每个子元素的类型名称与形状类型名称进行比较，你可以确定句柄所引用元素的类型，从而将句柄存储在相应的数组中。子句柄的转换使用 safe_cast 完成，如果转换无效，它会抛出异常，因此你会知道什么时候出错了。

## 初始化游戏

游戏玩法涉及翻开两张卡片以查看它们是否匹配。你需要记录翻开的两张卡片、找到的对数，以及已找到的卡片对中 Card 对象的句柄。将以下私有成员添加到 MainPage 类：

```
// Game records
Card^ card1Up;                        // 1st card turned up
Card^ card2Up;                        // 2nd card turned up
size_t pairCount;                     // Number of pairs found
Platform::Collections::Vector<Card^>^ pairsFound;  // Cards in pairs found
```

card1Up 和 card2Up 存储翻开卡片的句柄，pairCount 记录找到的对数，当其达到 12 时，游戏结束。pairsFound 是一个集合，记录卡片对中 Card 对象的句柄。你将使用它来管理哪些卡片可以触发事件。

你可以在构造函数中初始化这些成员：

```
MainPage::MainPage() : card1Up {}, card2Up {}, pairCount {}
{
    InitializeComponent();
    // cardCount is number of rows x number of columns in cardGrid
    cardCount = cardGrid->ColumnDefinitions->Size * cardGrid->RowDefinitions->Size;
    pairsFound = ref new Platform::Collections::Vector<Card^>(cardCount);
    // Code as before...
}
```

初始化游戏涉及洗牌。向 MainPage 类定义添加一个私有成员函数 ShuffleCards() 来完成此操作：

```
void ShuffleCards(); // Shuffle the cards
```

你可以向 MainPage.xaml.cpp 添加一个空定义，在下一节中完成它：

```
void MainPage::ShuffleCards()
{
    // Code to be added later...
}
```

InitializeGame() 函数必须先洗牌 cardPack 中的卡片，然后设置 cardGrid 中的元素以反映 cardPack 中卡片的顺序。它还必须确保 UI 元素仅显示卡片背面。执行此操作的代码如下：

```
void MainPage::InitializeGame()
{
    card1Up = card2Up = nullptr; // No cards up
    pairCount = 0; // No pairs found
    pairsFound->Clear(); // Clear pairs record
    // Null the handles to UI elements
    // (auto card : cardPack)
    {
    card->Shape = nullptr;
    card->Back = nullptr;
    }
    ShuffleCards(); // Shuffle cardPack
    // Set the shapes in the Grid elements to represent the cards dealt
    for (size_t i = 0; i < cardCount; ++i)
    {
        cardPack[i]->Back = cardBacks[i];
        if (cardPack[i]->Type == typeCircle)
        {
            circles[i]->Fill = cardPack[i]->Color;
            cardPack[i]->Shape = circles[i];
        }
        else if (cardPack[i]->Type == typeSquare)
        {
            squares[i]->Fill = cardPack[i]->Color;
            cardPack[i]->Shape = squares[i];
        }
        else if (cardPack[i]->Type == typeTriangle)
        {
            triangles[i]->Fill = cardPack[i]->Color;
            cardPack[i]->Shape = triangles[i];
        }
        cardPack[i]->Shape->IsTapEnabled = true;
        // Set up UI to show card backs & enable events
        cardBacks[i]->Visibility = Windows::UI::Xaml::Visibility::Visible;
        cardBacks[i]->IsTapEnabled = true;
        // Ensure background grids are hit test visible & opaque
        grids[i]->IsHitTestVisible = true;
        grids[i]->Opacity = 1;
        // Ensure all shapes are invisible & opaque
        circles[i]->Visibility = Windows::UI::Xaml::Visibility::Collapsed;
        squares[i]->Visibility = Windows::UI::Xaml::Visibility::Collapsed;
        triangles[i]->Visibility = Windows::UI::Xaml::Visibility::Collapsed;
        circles[i]->Opacity = 1;
        squares[i]->Opacity = 1;
        triangles[i]->Opacity = 1;
    }
}
```

重置游戏记录后，第一个循环将 Card 对象中形状和卡片背面的句柄设为 null。第二个循环将每个 Card 对象的 Shape 属性值设置为存储形状的某个数组中相应形状的句柄。它还将 Back 属性值设置为相应卡片背面元素的句柄。该循环还将网格、卡片背面和形状重置为初始状态。Opacity 属性值为 1 表示完全不透明。将元素的 IsHitTestVisible 属性值设置为 true 允许在元素区域内进行命中测试。这意味着可以检测到对元素的单击或轻触。将值设置为 false 将阻止因单击或轻触元素或其子元素而产生的事件。

## 洗牌

你可以使用 STL 算法头文件中定义的 random_shuffle() 函数，对存储在 Platform::Array 对象中的元素进行操作。该函数有两个版本。简单版本接受两个参数，即指定要洗牌序列中第一个元素和最后一个元素之后位置的迭代器。要获取卡片数组的 begin 和 end 迭代器，必须使用 Windows::Foundation::Collections 命名空间中 begin() 和 end() 的特殊版本。

默认情况下，random_shuffle() 使用用固定值种子的内部随机数生成器，因此你始终会得到相同的洗牌卡牌序列。这对于测试可能很有用，但这不是你想要的。不过，你可以提供一个表示随机数生成器的函数对象作为 random_shuffle() 的第三个参数。你提供的函数对象必须接受一个参数 n，并返回 0 到 n-1（包含）之间的随机值。

我在第 10 章中提到过，random 头文件提供了多种随机数生成器，我们可以使用其中一个来创建随机数生成器对象，以便与 random_shuffle() 一起使用。你可以定义一个 std::uniform_int_distribution 类对象，它表示在指定包含范围内随机整数的均匀分布。在均匀分布中，每个值出现的概率相等。你可以这样定义一个表示 1 到 n（包含）整数的对象：

```
size_t n { 52 };
std::uniform_int_distribution<int> distribution(1, n);
```

distribution 是一个仿函数，因此要从它所表示的分布中获取随机值，你需要以随机数生成器为参数调用其 operator()() 成员函数。示例如下：

```
std::random_device gen; // Random number source
size_t value {distribution(gen)}; // Random value from 1 to n
```

你在第 10 章中已经接触过 random_device 类型。此类型的对象是一个仿函数，用于生成 1 到 2^32 范围内的随机值。传递给分布函数的 gen 对象确保每次调用时都会从整数的均匀分布中返回随机选择。

我们可以在 lambda 表达式中使用 uniform_int_distribution 对象，并将其作为随机数生成器传递给 random_shuffle() 函数，用于对卡片进行排序。

你可以这样实现 ShuffleCards() 函数来生成一副洗好的牌：

```
void MainPage::ShuffleCards()
{
    std::random_device gen;    // Random number source
    std::random_shuffle(begin(cardPack), end(cardPack),
        [&gen](size_t n)
        {
            std::uniform_int_distribution<int> distribution(1, n);
            return distribution(gen) - 1;
        });
}
```

这会洗牌 cardPack 数组中的 Card 对象引用。它使用 begin() 和 end() 函数为 cardPack 数组创建迭代器，然后将其传递给 random_shuffle()。第三个参数是一个带有单个参数 n 的 lambda 表达式，返回 0 到 n-1（包含）范围内的值，这正是 random_shuffle() 函数用于替换默认随机数生成器所要求的。分布仿函数返回的随机值在 1 到 n 范围内。减去 1 会产生我们想要的范围内的值，即从 0 到 n-1。

将以下指令添加到 MainPage.xaml.cpp：

```
#include <algorithm>
#include <random>
```

algorithm 头文件用于 random_shuffle()，random 头文件提供 random_device 和 uniform_int_distribution 类型。

## 高亮显示 UI 卡片

你可以通过实现 Card_Entered() 和 Card_Exited() 处理程序，在鼠标光标悬停在卡片上时将其高亮显示。你可以通过更改卡片颜色来简单地将其高亮显示，这意味着在 Card_Entered() 处理程序中更改引发事件的 Grid 对象的 Background 属性值：

```
void MemoryTest::MainPage::Card_Entered(Platform::Object^ sender,
    Windows::UI::Xaml::Input::PointerRoutedEventArgs^ e)
{
    safe_cast<Grid^>(sender)->Background = steelBrush;
}
```

你知道 sender 必须是 Grid 对象的句柄，因此将其强制转换为 Grid^ 类型。你将 Background 属性的值设置为 steelBrush 引用的 SolidColorBrush 对象提供的颜色。你可以将此句柄和原始颜色的 SolidColorBrush 句柄作为类成员添加，以避免在每次调用处理程序时创建对象。

