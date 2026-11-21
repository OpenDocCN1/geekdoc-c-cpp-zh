

- 3. 在 **调试** 菜单上，选择 **开始调试** 以生成并运行应用程序。

将出现一个标题为 Card Game 的窗体，其中包含四个分别标记为 North、South、East 和 West 的文本框。底部是一个带有省略号 (...) 的命令栏。

- 4. 选择省略号以展开命令栏。将出现一个标题为 Deal 的按钮。

![](img/9e8943a8ec32fe260d556824a524bdf0_291_0.png)

> **注意** 此处使用的技术是在通用 Windows 平台 (UWP) 应用中定位命令按钮的首选机制。从现在起，本书中介绍的所有 UWP 应用都将遵循此样式。

- 5. 选择 **Deal**。

没有任何反应。你尚未实现发牌的代码，这正是你将在本练习中完成的工作。

- 6. 返回到 Visual Studio 2022。在 **调试** 菜单上，选择 **停止调试**。

- 7. 在解决方案资源管理器中，找到 **Value.cs** 文件，并在代码和文本编辑器窗口中打开它。

此文件包含名为 **Value** 的枚举，表示卡片可以具有的不同值，按升序排列：

```
enum Value { Two, Three, Four, Five, Six, Seven, Eight, Nine, Ten, Jack, Queen, King, Ace }
```

- 8. 在代码和文本编辑器窗口中打开 Suit.cs 文件。

此文件包含名为 Suit 的枚举，表示一副标准牌中的花色：

```
enum Suit { Clubs, Diamonds, Hearts, Spades }
```

- 9. 在代码和文本编辑器窗口中打开 PlayingCard.cs 文件。

此文件包含 PlayingCard 类。该类模拟一张单独的扑克牌。

```
class PlayingCard
{
    private readonly Suit suit;
    private readonly Value value;

    public PlayingCard(Suit s, Value v)
    {
        this.suit = s;
        this.value = v;
    }

    public override string ToString()
    {
        string result = $"{this.value} of {this.suit}";
        return result;
    }

    public Suit CardSuit()
    {
        return this.suit;
    }

    public Value CardValue()
    {
        return this.value;
    }
}
```

此类包含两个只读字段，分别表示卡片的值和花色。构造函数初始化这些字段。

> **注意** 只读字段适用于建模初始化后不应更改的数据。你可以在声明只读字段时使用初始值设定项，或在构造函数中为其赋值，但此后无法对其进行修改。

该类包含一对方法 CardValue 和 CardSuit，用于返回此信息，并重写 ToString 方法以返回卡片的字符串表示形式。

> **注意** CardValue 和 CardSuit 方法实际上最好实现为属性，你将在第 15 章中了解相关内容。

- 10. 在代码和文本编辑器窗口中打开 Pack.cs 文件。

此文件包含 Pack 类，该类模拟一副扑克牌。在 Pack 类的顶部有两个名为 NumSuits 和 CardsPerSuit 的 public const int 字段。这两个字段分别指定一副牌中的花色数量和每种花色中的卡片数量。

私有 cardPack 变量是一个 PlayingCard 对象的二维数组。你将使用第一个维度来指定花色，使用第二个维度来指定该花色中卡片的值。

randomCardSelector 变量是基于 Random 类生成的随机数。你将使用 randomCardSelector 变量在将卡片发给每手牌之前帮助洗牌。

```
class Pack
{
    public const int NumSuits = 4;
    public const int CardsPerSuit = 13;
    private PlayingCard[,] cardPack;
    private Random randomCardSelector = new Random();
    ...
}
```

- 11. 找到 Pack 类的默认构造函数。目前，此构造函数为空，仅包含一个 // TODO: 注释。删除该注释，并添加以下以粗体显示的语句，以使用每个维度的适当值实例化 cardPack 数组：

```
public Pack()
{
    this.cardPack = new PlayingCard[NumSuits, CardsPerSuit];
}
```

- 12. 将以下以粗体显示的代码添加到 Pack 构造函数中。这些语句将用一副完整且已排序的卡片填充 cardPack 数组。

```
public Pack()
{
    this.cardPack = new PlayingCard[NumSuits, CardsPerSuit];
    for (var suit = Suit.Clubs; suit <= Suit.Spades; suit++)
    {
        for (var value = Value.Two; value <= Value.Ace; value++)
        {
            this.cardPack[(int)suit, (int)value] = new PlayingCard(suit, value);
        }
    }
}
```

外层 for 循环遍历 Suit 枚举中的值列表，内层 for 循环遍历每种花色中每张卡片可以具有的值。内层 for 循环还会创建一个具有指定花色和值的新 PlayingCard 对象，并将其添加到 cardPack 数组的相应元素中。

> **注意** 必须使用整数类型之一作为数组的索引。suit 和 value 变量是枚举变量。但是，枚举基于整数类型，因此如代码所示，将它们强制转换为 int 是安全的。

- 13. 在 Pack 类中查找 DealCardFromPack 方法。此方法的目的是从牌组中随机选取一张卡片，从牌组中移除该卡片以防止其被再次选取，然后将其作为方法的返回值传回。

此方法的第一个任务是随机选取一个花色。删除此方法中的注释和抛出 NotImplementedException 异常的语句，并用以下以粗体显示的语句替换它们：

```
public PlayingCard DealCardFromPack()
{
    var suit = (Suit)randomCardSelector.Next(NumSuits);
}
```

此语句使用 randomCardSelector 对象的 Next 方法返回与花色对应的随机数。Next 方法的参数指定要使用的范围的独占上界；选定的值介于 0 和该值减 1 之间。请注意，返回的值是 int，因此在将其赋给 Suit 变量之前必须先进行强制转换。

总有可能所选花色中没有剩余卡片。你需要处理这种情况，并在必要时选取另一个花色。

- 14. 在随机选取花色的代码之后，添加以下 while 循环（以粗体显示）：

```
public PlayingCard DealCardFromPack()
{
    var suit = (Suit)randomCardSelector.Next(NumSuits);
    while (this.IsSuitEmpty(suit))
        suit = (Suit)randomCardSelector.Next(NumSuits);
}
```

此循环调用 IsSuitEmpty 方法来确定牌组中是否还剩下指定花色的卡片。（你将很快实现此方法的逻辑。）如果没有，它会随机选取另一个花色——或者可能会再次选取同一个花色——然后再次检查。循环会重复此过程，直到找到至少剩余一张卡片的花色。

你现在已随机选取了至少剩余一张卡片的花色。下一个任务是在此花色中随机选取一张卡片。你可以使用随机数生成器来选取卡片值，但与之前一样，无法保证所选值的卡片尚未被发出。不过，你可以使用与之前相同的惯用法：调用 IsCardAlreadyDealt 方法（你将稍后检查并完成该方法）。你使用此方法来确定卡片是否已被发出，如果是，则随机选取另一张卡片并再次尝试——重复此过程，直到找到一张卡片。

- 15. 将以下以粗体显示的语句添加到 DealCardFromPack 方法中，位于现有代码之后，以调用 IsCardAlreadyDealt 方法：

```
public PlayingCard DealCardFromPack()
{
    ...
    var value = (Value)randomCardSelector.Next(CardsPerSuit);
    while (this.IsCardAlreadyDealt(suit, value))
    {
        value = (Value)randomCardSelector.Next(CardsPerSuit);
    }
}
```

- 16. 你现在已选取了一张之前未被发出的随机扑克牌。将以下代码添加到 DealCardFromPack 方法的末尾，以返回此卡片并将 cardPack 数组中的相应元素设置为 null：

```
public PlayingCard DealCardFromPack()
{
    ...
    var card = this.cardPack[(int)suit, (int)value];
    this.cardPack[(int)suit, (int)value] = null;
    return card;
}
```

- 17. 找到 IsSuitEmpty 方法。请记住，此方法的目的是接受一个 Suit 参数，并返回一个布尔值，以指示牌组中是否还剩下此花色的卡片。从此方法中删除注释和抛出 NotImplementedException 异常的语句，然后添加以下以粗体显示的代码：

```
private bool IsSuitEmpty(Suit suit)
{
    bool result = true;
    for (var value = Value.Two; value <= Value.Ace; value++)
    {
        if (!IsCardAlreadyDealt(suit, value))
        {
            result = false;
            break;
        }
    }
    return result;
}
```

此代码遍历可能的卡片值，并使用 IsCardAlreadyDealt 方法（你将在下一步中完成该方法）来确定 cardPack 数组中是否还剩下具有指定花色和值的卡片。如果循环找到一张卡片，则将 result 变量中的值设置为 false，break 语句会导致循环终止。如果循环在未找到卡片的情况下完成，则 result 变量保持其初始值 true。result 变量的值将作为方法的返回值传回。

