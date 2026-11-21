

8. 在内部 for 循环之后，将 List 对象添加到 cardPack Dictionary 集合中，将 suit 变量的值指定为此项的键：

```
for (Suit suit = Suit.Clubs; suit <= Suit.Spades; suit++)
{
    List<PlayingCard> cardsInSuit = new List<PlayingCard>(CardsPerSuit);
    for (Value value = Value.Two; value <= Value.Ace; value++)
    {
        cardsInSuit.Add(new PlayingCard(suit, value));
    }
    this.cardPack.Add(suit, cardsInSuit);
}
```

9. 查找 DealCardFromPack 方法。

此方法从牌组中随机选取一张牌，将其从牌组中移除，并返回该牌。选择牌的逻辑无需更改，但方法末尾从数组中检索牌的语句必须更新为改用 Dictionary 集合。此外，必须修改从数组中移除牌的代码（该牌现已发出）；您需要在列表中查找该牌，然后将其从列表中移除。要定位该牌，请使用 Find 方法并指定一个谓词，该谓词用于查找具有匹配值的牌。谓词的参数应为 PlayingCard 对象（列表包含 PlayingCard 项）。

更新后的语句出现在第二个 while 循环的右大括号之后，如以下代码中加粗所示：

```
public PlayingCard DealCardFromPack()
{
    Suit suit = (Suit)randomCardSelector.Next(NumSuits);
    while (this.IsSuitEmpty(suit))
    {
        suit = (Suit)randomCardSelector.Next(NumSuits);
    }
    Value value = (Value)randomCardSelector.Next(CardsPerSuit);
    while (this.IsCardAlreadyDealt(suit, value))
    {
        value = (Value)randomCardSelector.Next(CardsPerSuit);
    }
    List<PlayingCard> cardsInSuit = this.cardPack[suit];
    PlayingCard card = cardsInSuit.Find(c => c.CardValue == value);
    cardsInSuit.Remove(card);
    return card;
}
```

10. 定位 IsCardAlreadyDealt 方法。

此方法通过检查数组中的相应元素是否已设置为 null 来确定牌是否已发出。您需要修改此方法，以确定具有指定值的牌是否存在于 cardPack Dictionary 集合中特定花色的列表中。

要确定 List<T> 集合中是否存在某项，请使用 Exists 方法。此方法与 Find 类似，它将谓词作为参数。谓词会依次接收集合中的每一项，如果项匹配某些指定条件，则应返回 true，否则返回 false。在此示例中，List<T> 集合包含 PlayingCard 对象，Exists 谓词的条件应在传入具有与传递给 IsCardAlreadyDealt 方法的参数匹配的花色和值的 PlayingCard 项时返回 true。

按以下示例中加粗所示更新该方法：

```
private bool IsCardAlreadyDealt(Suit suit, Value value)
{
    List<PlayingCard> cardsInSuit = this.cardPack[suit];
    return (cardsInSuit.Exists(c => c.CardSuit == suit && c.CardValue == value));
}
```

- 11. 在“代码和文本编辑器”窗口中显示 Hand.cs 文件。将以下 using 指令添加到文件顶部的列表中：

```
using System.Collections.Generic;
```

- 12. Hand 类当前使用名为 cards 的数组来保存手牌中的扑克牌。将 cards 变量的定义修改为 List<PlayingCard> 集合，并注释掉定义 playingCardCount 变量的语句，如下所示（加粗部分）：

```
class Hand
{
    public const int HandSize = 13;
    private List<PlayingCard> cards = new List<PlayingCard>(HandSize);
    // private int playingCardCount = 0;
    ...
}
```

playingCardCount 变量之前用作手牌数组的索引。此变量现在已不再需要。

- 13. 查找 AddCardToHand 方法。

此方法当前检查手牌是否已满；如果未满，则将参数提供的牌添加到 playingCardCount 变量指定的索引处的 cards 数组中。更新此方法以改用 List<PlayingCard> 集合的 Add 方法。

此更改还消除了显式跟踪集合中包含多少张牌的需求，因为您可以改用 cards 集合的 Count 属性。因此，从类中删除 playingCardCount 变量，并修改检查手牌是否已满的 if 语句，使其引用 cards 集合的 Count 属性。

完成的方法应如下所示，更改部分已加粗突出显示：

```
public void AddCardToHand(PlayingCard cardDealt)
{
    if (this.cards.Count >= HandSize)
    {
        throw new ArgumentException("Too many cards");
    }
    this.cards.Add(cardDealt);
}
```

- 14. 在 **“调试”** 菜单上，选择 **“开始调试”** 以生成并运行应用程序。

- 15. 当“卡牌游戏”窗体出现时，选择 **“发牌”**。

> **注意** “发牌”按钮位于命令栏上。您可能需要展开命令栏才能显示该按钮。

- 16. 验证牌是否已发出，并且已填充的手牌与之前显示的一样。然后再次选择 **“发牌”** 以生成另一组随机手牌。以下图片显示了正在运行的应用程序：

![](img/9e8943a8ec32fe260d556824a524bdf0_493_0.png)

- 17. 返回 Visual Studio 2022 并停止调试。

## 摘要

在本章中，您学习了如何使用一些常用的集合类来存储和访问数据。特别是，您学习了如何使用泛型集合类来创建类型安全的集合。您还学习了如何创建 lambda 表达式以在集合中查找特定项。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 19 章，“枚举集合”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

## 快速参考

| 要执行的操作 | 操作方法 |
| :--- | :--- |
| 创建新集合 | 使用集合类的构造函数。例如：<br>`List<PlayingCard> cards = new List<PlayingCard>();` |
| 向集合添加项 | 对于列表、哈希集和面向字典的集合，根据需要使用 Add 或 Insert 方法。对于 Queue<T> 集合，使用 Enqueue 方法。对于 Stack<T> 集合，使用 Push 方法。例如：<br>`HashSet<string> employees = new HashSet<string>(); employees.Add("John");`<br>`LinkedList<int> data = new LinkedList<int>(); data.AddFirst(101);`<br>`Stack<int> numbers = new Stack<int>(); numbers.Push(99);` |
| 从集合中移除项 | 对于列表、哈希集和面向字典的集合，使用 Remove 方法。对于 Queue<T> 集合，使用 Dequeue 方法。对于 Stack<T> 集合，使用 Pop 方法。例如：<br>`HashSet<string> employees = new HashSet<string>(); employees.Remove("John");`<br>`LinkedList<int> data = new LinkedList<int>(); data.Remove(101);`<br>`Stack<int> numbers = new Stack<int>(); int item = numbers.Pop();` |
| 查找集合中的元素数量 | 使用 Count 属性。例如：<br>`List<PlayingCard> cards = new List<PlayingCard>(); ... int nofCards = cards.Count;` |
| 在集合中定位项 | 对于面向字典的集合，使用数组表示法。对于列表，使用 Find 方法。例如：<br>`Dictionary<string, int> ages = new Dictionary<string, int>(); ages.Add("John", 47); int johnAge = ages["John"];`<br>`List<Person> personnel = new List<Person>(); Person match = personnel.Find(p => p.ID == 3);` |
| 遍历集合中的元素 | 使用 for 语句或 foreach 语句。例如：<br>`LinkedList<int> numbers = new LinkedList<int>(); for (LinkedListNode<int> node = numbers.First; node is not null; node = node.Next) { int number = node.Value; Console.WriteLine(number); }`<br>`foreach (int number in numbers) { Console.WriteLine(number); }` |

## 枚举集合

完成本章后，您将能够：

- 手动定义可用于遍历集合中元素的枚举器。
- 通过创建迭代器自动实现枚举器。
- 提供其他迭代器，以不同顺序遍历集合中的元素。

第 10 章，“使用数组”和第 18 章，“使用集合”展示了如何使用数组和集合类来保存数据序列或集合。第 10 章还详细介绍了 foreach 语句，您可以使用该语句逐个访问（遍历）集合中的元素。在前几章中，您使用 foreach 语句作为访问数组或集合内容的快速便捷方式，但现在是时候深入了解该语句的实际工作原理了。当您定义自己的集合类时，此主题变得很重要，本章将介绍如何使集合可枚举。

### 遍历集合中的元素

第 10 章介绍了使用 foreach 语句列出简单数组中项的示例。

```
int[] pins = { 9, 3, 7, 2 };
foreach (int pin in pins)
{
    Console.WriteLine(pin);
}
```

foreach 构造提供了一种优雅的机制，可大大简化您需要编写的代码，但仅在特定情况下可用：您只能使用 foreach 遍历可枚举集合。什么是可枚举集合？简短的回答是：它是实现 System.Collections.IEnumerable 接口的集合。

> **注意** 请记住，C# 中的所有数组都是 System.Array 类的实例。System.Array 类是实现 IEnumerable 接口的集合类。

