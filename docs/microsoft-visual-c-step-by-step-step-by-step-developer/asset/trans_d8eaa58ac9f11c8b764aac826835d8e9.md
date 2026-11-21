

因为编译器可以从调用 lambda 表达式的上下文中推断出这些信息。之前所示的 Find 语句的简化形式如下（这更易于阅读和理解）：

```
Person match = personnes.Find(p => p.ID == 3);
```

> 注意 Stack<T>、Queue<T> 和 HashSet<T> 集合类不支持搜索，尽管你可以通过使用 Contains 方法来测试哈希集中是否包含某个项目。

## Lambda 表达式的形式

Lambda 表达式是非常强大的构造，随着你深入 C# 编程，你会越来越频繁地遇到它们。这些表达式本身可以采用一些微妙不同的形式。Lambda 表达式最初是一种称为 lambda 演算的数学记法的一部分，它提供了一种描述函数的记法。（你可以将函数视为返回值的方法。）尽管 C# 在其实现 lambda 表达式时扩展了 lambda 演算的语法和语义，但许多原始原则仍然适用。以下是一些示例，展示了 C# 中可用的不同形式的 Lambda 表达式：

```
x => x * x // A simple expression that returns the square of its parameter
// The type of parameter x is inferred from the context.

x => { return x * x ; } // Semantically the same as the preceding
// expression, but using a C# statement block as
// a body rather than a simple expression.

(int x) => x / 2 // A simple expression that returns the value of the
// parameter divided by 2.
// The type of parameter x is stated explicitly.

() => folder.StopFolding(0) // Calling a method
// The expression takes no parameters.
// The expression might or might not
// return a value.

(x, y) => { x++; return x / y; } // Multiple parameters; the compiler
// infers the parameter types.
// The parameter x is passed by value, so
// the effect of the ++ operation is
// local to the expression.

(ref int x, int y) => { x++; return x / y; } // Multiple parameters
// with explicit types.
// Parameter x is passed by
// reference, so the effect of
// the ++ operation is permanent.
```

总结一下，以下是你应该了解的 Lambda 表达式的一些特性：

- 如果 Lambda 表达式带有参数，则在 `=>` 运算符左侧的括号中指定它们。如果省略参数类型，C# 编译器将从 Lambda 表达式的上下文中推断其类型。如果希望 Lambda 表达式能够在本地以外更改参数值，可以按引用传递参数（使用 `ref` 关键字），但不建议这样做。

- Lambda 表达式可以返回值，但返回类型必须与相应的委托匹配。

- Lambda 表达式的主体可以是简单表达式，也可以是由多个语句、方法调用、变量定义和其他代码项组成的 C# 代码块。

- 在 Lambda 表达式方法中定义的变量在方法结束时会超出作用域。

- Lambda 表达式可以访问和修改在定义 Lambda 表达式时处于作用域内的 Lambda 表达式外部的所有变量。使用此功能时要非常小心！

## Lambda 表达式和匿名方法

Lambda 表达式在 C# 3.0 版中添加到 C# 语言。C# 2.0 版引入了匿名方法，它们可以执行类似的任务，但不够灵活。添加匿名方法主要是为了让你可以定义委托而无需创建命名方法；你只需在方法名称的位置提供方法主体的定义，如下所示：

```
this.stopMachinery += delegate { folder.StopFolding(0); };
```

你也可以将匿名方法作为参数传递，代替委托，如下所示：

```
control.Add(delegate { folder.StopFolding(0); });
```

每当引入匿名方法时，必须使用 `delegate` 关键字作为前缀。此外，所需的任何参数都在 `delegate` 关键字后面的括号中指定，如以下示例所示：

```
control.Add(delegate(int param1, string param2)
{
    /* code that uses param1 and param2 */ ...
});
```

与匿名方法相比，Lambda 表达式提供了更简洁、更自然的语法，并且它们贯穿于 C# 的许多更高级的方面，如本书后续章节中所示。一般来说，你应该在代码中使用 Lambda 表达式而不是匿名方法。

## 比较数组和集合

以下是数组和集合之间重要差异的摘要：

- 数组实例具有固定大小，不能增长或缩小。集合可以根据需要动态调整自身大小。
- 数组可以有多个维度。集合是线性的。但是，集合中的项本身可以是集合，因此你可以将集合的集合模拟为多维数组。
- 你使用索引在数组中存储和检索项。并非所有集合都支持此表示法。例如，要在 List<T> 集合中存储项，请使用 Add 或 Insert 方法，并使用 Find 方法检索项。
- 许多集合类提供 ToArray 方法，该方法创建并填充包含集合中项的数组。项被复制到数组中，但不会从集合中删除。此外，这些集合提供可以直接从数组填充集合的构造函数。

在下一个练习中，你将把第 10 章开发的卡牌游戏转换为使用集合而不是数组。

## 使用集合实现卡牌游戏

- 1. 启动 Microsoft Visual Studio 2022（如果尚未运行）。
- 2. 打开 Cards 解决方案，它位于你的文档文件夹中的 \Microsoft Press\VCSBS\Chapter 18\Cards 文件夹中。

  此项目包含第 10 章项目的更新版本，该版本使用数组发放一手手牌。PlayingCard 类已修改为将卡片的值和花色作为只读属性公开。
- 3. 在代码和文本编辑器窗口中显示 Pack.cs 文件。将以下 using 指令添加到文件顶部。

  using System.Collections.Generic;
- 4. 在 Pack 类中，将 cardPack 二维数组的定义更改为 Dictionary<Suit, List<PlayingCard>> 对象，如下所示（粗体部分）：

  class Pack
  {
      ...
      private Dictionary<Suit, List<PlayingCard>> cardPack;
      ...
  }

原始应用程序使用二维数组表示一副牌。此代码使用 Dictionary 集合替换数组，其中键指定花色，值是该花色中的卡片列表。

- 5. 找到 Pack 构造函数。修改此构造函数中的第一条语句，以将 cardPack 变量实例化为新的 Dictionary 集合而不是数组，如下所示（粗体部分）：

```
public Pack()
{
    this.cardPack = new Dictionary<Suit, List<PlayingCard>>(NumSuits);
    ...
}
```

虽然 Dictionary 集合在添加项时会自动调整大小，但如果集合不太可能改变大小，则可以在实例化时指定初始大小。这有助于优化内存分配（尽管如果超过此大小，Dictionary 集合仍然可以增长）。在此示例中，Dictionary 集合将包含四个列表的集合（每个花色一个列表），因此分配了四个项的空间（NumSuits 是值为 4 的常量）。

- 6. 在外层 for 循环中，声明一个名为 cardsInSuit 的 List<PlayingCard> 集合对象，其大小足以容纳每个花色中的卡片数量（使用 CardsPerSuit 常量），如下所示（粗体部分）：

```
public Pack()
{
    this.cardPack = new Dictionary<Suit, List<PlayingCard>>(NumSuits);
    for (Suit suit = Suit.Clubs; suit <= Suit.Spades; suit++)
    {
        List<PlayingCard> cardsInSuit = new List<PlayingCard>(CardsPerSuit);
        for (Value value = Value.Two; value <= Value.Ace; value++)
        {
            ...
        }
    }
}
```

- 7. 更改内层 for 循环中的代码，以将新的 PlayingCard 对象添加到此集合而不是数组中，如以下代码中所示（粗体部分）：

```
for (Suit suit = Suit.Clubs; suit <= Suit.Spades; suit++)
{
    List<PlayingCard> cardsInSuit = new List<PlayingCard>(CardsPerSuit);
    for (Value value = Value.Two; value <= Value.Ace; value++)
    {
        cardsInSuit.Add(new PlayingCard(suit, value));
    }
}
```

