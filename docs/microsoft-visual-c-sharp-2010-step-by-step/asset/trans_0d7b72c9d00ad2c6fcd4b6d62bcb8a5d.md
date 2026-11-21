

```csharp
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
        string result = string.Format("{0} of {1}", this.value, this.suit);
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

此类包含两个只读字段，分别表示卡片的值和花色。构造函数用于初始化这些字段。

> **注意** 只读字段用于建模初始化后不应更改的数据。你可以在声明时使用初始化器，或在构造函数中为只读字段赋值，但之后便无法再更改它。

该类包含一对名为 CardValue 和 CardSuit 的方法，用于返回此信息，并且它重写了 ToString 方法以返回卡片的字符串表示。

> **注意** CardValue 和 CardSuit 方法实际上最好实现为属性。你将在第 15 章“实现属性以访问字段”中学习如何执行此操作。

- 9. 在“代码和文本编辑器”窗口中打开 Pack.cs 文件。

此文件包含 Pack 类，用于建模一副扑克牌。在 Pack 类的顶部有两个名为 NumSuits 和 CardsPerSuit 的 public const int 字段。这两个字段分别指定一副牌中的花色数量和每种花色中的卡片数量。私有 cardPack 变量是 PlayingCard 对象的二维数组。（你将使用第一个维度来指定花色，使用第二个维度来指定该花色中卡片的值。）randomCardSelector 变量是一个 Random 对象。Random 类是一个随机数生成器，你将使用 randomCardSelector 在将卡片发给每手牌之前对其进行洗牌。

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

- 10. 找到 Pack 类的默认构造函数。目前，此构造函数除一个待办注释外为空。删除该注释，并添加以粗体显示的语句，以正确数量的元素实例化 cardPack 数组：

```
public Pack()
{
    this.cardPack = new PlayingCard[NumSuits, CardsPerSuit];
}
```

- 11. 将以下以粗体显示的代码添加到 Pack 构造函数中。外部 for 循环遍历 Suit 枚举中的值列表，内部循环遍历每种花色中每张卡片可以具有的值。内部循环创建一个具有指定花色和值的新 PlayingCard 对象，并将其添加到 cardPack 数组的相应元素中。

```
for (Suit suit = Suit.Clubs; suit <= Suit.Spades; suit++)
{
    for (Value value = Value.Two; value <= Value.Ace; value++)
    {
        this.cardPack[(int)suit, (int)value] = new PlayingCard(suit, value);
    }
}
```

> 注意 必须使用整数类型之一作为数组的索引。suit 和 value 变量是枚举变量。但是，枚举基于整数类型，因此如代码所示，将它们强制转换为 int 是安全的。

- 12. 在 Pack 类中查找 DealCardFromPack 方法。此方法的目的是从牌组中随机选取一张卡片，返回它，然后从牌组中删除该卡片以防止其被再次选中。

此方法中的第一个任务是随机选取一种花色。从此方法中删除注释和抛出 NotImplementedException 异常的语句，并用以下以粗体显示的语句替换它：

```
public PlayingCard DealCardFromPack()
{
    Suit suit = (Suit)randomCardSelector.Next(NumSuits);
}
```

此语句使用 randomCardSelector 随机数生成器对象的 Next 方法来返回与花色对应的随机数。Next 方法的参数指定要使用的范围的独占上限；所选值介于 0 和该值减一之间。请注意，返回的值是 int，因此在将其赋给 Suit 变量之前必须先进行强制转换。

所选花色的牌组中可能不再有卡片。你需要处理这种情况，并在必要时选取另一种花色。

- 13. 查找 IsSuitEmpty 方法。此方法的目的是接受一个 Suit 参数，并返回一个布尔值，指示牌组中是否还有此花色的卡片。从此方法中删除注释和抛出 NotImplementedException 异常的语句，并添加以下以粗体显示的代码：

```
private bool IsSuitEmpty(Suit suit)
{
    bool result = true;

    for (Value value = Value.Two; value <= Value.Ace; value++)
    {
        if (IsCardAlreadyDealt(suit, value))
        {
            result = false;
            break;
        }
    }

    return result;
}
```

此代码遍历可能的卡片值，并通过使用 IsCardAlreadyDealt 方法（你将在下一步中完成该方法）来确定 cardPack 数组中是否还有具有指定花色和值的卡片。如果循环找到一张卡片，则 result 变量的值设置为 false，break 语句导致循环终止。如果循环在未找到卡片的情况下完成，则 result 变量保持其初始值 true。result 变量的值作为方法的返回值传回。

- 14. 查找 IsCardAlreadyDealt 方法。此方法的目的是确定具有指定花色和值的卡片是否已经被发出并从牌组中移除。你将在后面看到，当 DealFromPack 方法发出一张卡片时，它会将其从 cardPack 数组中移除并将相应元素设置为 null。用以下以粗体显示的代码替换此方法中的注释和抛出 NotImplementedException 异常的语句：

```
private bool IsCardAlreadyDealt(Suit suit, Value value)
{
    return (this.cardPack[(int)suit, (int)value] == null);
}
```

如果 cardPack 数组中与花色和值对应的元素为 null，则此语句返回 true；否则返回 false。

- 15. 返回到 DealCardFromPack 方法。在随机选取花色的代码之后，添加以下 while 循环。此循环调用 IsSuitEmpty 方法来确定牌组中是否还有指定花色的卡片。如果没有，它会随机选取另一种花色（可能实际上会再次选取相同的花色）并再次检查。循环重复此过程，直到找到至少还剩一张卡片的花色。

```
public PlayingCard DealCardFromPack()
{
    Suit suit = (Suit)randomCardSelector.Next(NumSuits);
    while (this.IsSuitEmpty(suit))
    {
        suit = (Suit)randomCardSelector.Next(NumSuits);
    }
}
```

- 16. 你现在已经随机选取了至少还剩一张卡片的花色。下一个任务是在此花色中随机选取一张卡片。你可以使用随机数生成器来选取卡片值，但与之前一样，无法保证所选值的卡片尚未被发出。不过，你可以使用与之前相同的惯用法；调用 IsCardAlreadyDealt 方法来确定卡片是否已被发出，如果是，则随机选取另一张卡片并重试，重复此过程直到找到一张卡片。将以下语句添加到 DealCardFromPack 方法中以执行此操作：

```
public PlayingCard DealCardFromPack()
{
    ...
    Value value = (Value)randomCardSelector.Next(CardsPerSuit);
    while (this.IsCardAlreadyDealt(suit, value))
    {
        value = (Value)randomCardSelector.Next(CardsPerSuit);
    }
}
```

- 17. 你现在已经选取了一张之前未被发出的随机扑克牌。添加以下代码以返回此卡片，并将 cardPack 数组中的相应元素设置为 null：

```
public PlayingCard DealCardFromPack()
{
    ...
    PlayingCard card = this.cardPack[(int)suit, (int)value];
    this.cardPack[(int)suit, (int)value] = null;
    return card;
}
```

- 18. 下一步是将选定的扑克牌添加到一手牌中。打开 Hand.cs 文件，并在“代码和文本编辑器”窗口中显示它。此文件包含 Hand 类，用于实现一手牌（即发给一名玩家的所有卡片）。

此文件包含一个名为 HandSize 的 public const int 字段，其值设置为一手牌的大小（13）。它还包含一个 PlayingCard 对象数组，该数组使用 HandSize 常量进行初始化。playingCardCount 字段由你的代码用于跟踪在填充过程中当前手牌中包含多少张卡片。

```
class Hand
{
    public const int HandSize = 13;
    private PlayingCard[] cards = new PlayingCard[HandSize];
    private int playingCardCount = 0;
    ...
}
```

ToString 方法生成手牌中卡片的字符串表示。它使用 foreach 循环遍历 cards 数组中的项，并对找到的每个 PlayingCard 对象调用 ToString 方法。这些字符串之间用换行符（"\n" 字符）连接在一起，以供格式化使用。

```
public override string ToString()
{
    string result = "";
    foreach (PlayingCard card in this.cards)
        result += card.ToString() + "\n";

    return result;
}
```

