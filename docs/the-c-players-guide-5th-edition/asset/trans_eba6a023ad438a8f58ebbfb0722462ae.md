

```
// 'TimeSpan.Zero' is no time at all.
if (timeLeft > TimeSpan.Zero)
{
    Console.WriteLine($"TimeLeft.Days}d {timeLeft.Hours}h {timeLeft.Minutes}m");
}
else
    Console.WriteLine("This event has passed.");
```

第二行表明，用一个 DateTime 减去另一个 DateTime 会得到一个 TimeSpan，表示两者之间的时间量。if 语句显示了与特殊 TimeSpan.Zero 值的比较。

| 挑战 | 洞穴中的时间 | 50 XP |
|---|---|---|

使用 DateTime 和 TimeSpan，你可以跟踪玩家在物体洞穴中花费的时间以通关游戏。使用这些工具，修改你的物体之泉游戏，以显示玩家探索洞穴花费了多少时间。

## 目标：

- 当新游戏开始时，使用 DateTime 捕获当前时间。
- 当游戏结束（胜利或失败）时，捕获当前时间。
- 使用 TimeSpan 计算经过的时间并将其显示给玩家。

## GUID 结构体

Guid 结构体（System 命名空间）表示全局唯一标识符或 GUID。（单词 GUID 通常发音类似于与 “squid” 押韵。）在某些程序中，为对象或项目赋予唯一标识符以便独立于其他类似对象进行跟踪，可能会很有价值。如果你需要通过网络发送信息，这一点尤其正确，因为你不能只使用简单的引用。虽然你可以使用 int 或 long 作为这些对象的唯一数字，但要确保每个项目都有一个真正唯一的数字可能很困难。如果不同的计算机必须创建唯一数字，这一点尤其正确。这就是 Guid 结构体派上用场的地方。

其理念是，如果你有足够多的可能选择，两个随机选择的人不会选中同一件事物。如果全人类举办海滩派对，我们每个人都去海滩捡一粒沙子，那么我们中有人捡到同一粒沙子的可能性微乎其微。使用 Guid 结构体生成新标识符的原理类似。

要生成一个新的任意标识符，请使用静态 Guid.NewGuid() 方法：

```
Guid id = Guid.NewGuid();
```

每个 Guid 值为 16 字节（是 int 的 4 倍），确保有大量可用选择。但 NewGuid() 比单纯挑选一个随机数更聪明。它内置了智能机制，确保其他计算机不会选中相同的值，并且多次调用 NewGuid() 永远不会给你相同的数字，从而最大限度地提高唯一性的可能性。

Guid 只是 16 字节的集合，但通常以十六进制形式书写，并用短划线将其分成较小的块，如下所示：10A24EC2-3008-4678-AD86-FCCCDA8CE868。一旦你了解了 GUID，你就会发现它们随处可见。

如果你已经有一个 GUID 并且不想生成一个新的，可以使用其他构造函数来构建表示它的新 Guid 值。例如：

```
Guid id = new Guid("10A42EC2-3008-4678-AD86-FCCCDA8EC868");
```

只需小心不要在可能导致冲突的情况下意外重复使用 GUID。复制粘贴 GUID 可能导致意外重复使用。Visual Studio 在 **工具 > 创建 GUID** 下有一个生成随机 GUID 的工具，你也可以在网上找到类似的东西。

## List<T> 类

`List<T>` 类（`System.Collections.Generic` 命名空间）可能是 .NET 中最通用的泛型类。`List<T>` 是一个集合类，其中顺序很重要，你可以通过索引访问项目，并且可以轻松添加和删除项目。它们类似于数组，但其能够增长和缩小的能力使其在几乎所有情况下都更优。事实上，在本节之后，你应该很少使用数组。

`List<T>` 类是一个功能众多的复杂类。我们不会全部介绍，但让我们看看最重要的几个。

## 创建 List 实例

创建新列表有很多种方法，但最常见的是创建一个空列表：

```
List<int> numbers = new List<int>();
```

这会创建一个空的新 `List<int>` 实例。你大多数时候都会这样做。

如果列表有一组已知的初始项目，你也可以像使用数组时一样使用集合初始化器语法：

```
List<int> numbers = new List<int>() { 1, 2, 3 };
```

这会先调用相同的空构造函数，然后逐个添加集合中的项目，但是用特定项目初始化新列表的一种优雅方式。就像我们看到的对象初始化器语法一样，我们在新对象上设置属性，如果构造函数不需要参数，你也可以省略括号：

```
List<int> numbers = new List<int> { 1, 2, 3 };
```

有些人喜欢那个版本的简洁性；另一些人觉得它很奇怪。两者都有效。

## 索引

列表支持索引，就像数组一样：

```
List<string> words = new List<string>() { "apple", "banana", "corn", "durian" };
Console.WriteLine(words[2]);
```

列表也使用基于 0 的索引。访问索引 2 会给你字符串 "corn"。

你可以通过给该索引赋新值来替换列表中的项目，就像数组一样：

```
words[0] = "avocado";
```

当我们在第 30 级自己制作 `List<T>` 类时，我们没有这种简单的索引语法，但那是因为我们当时还不知道正确的工具（第 41 级）。

## 向 List 添加和删除项目

列表相对于数组的一项关键优势是可以轻松添加和删除项目。例如：

```
List<string> words = new List<string>();
words.Add("apple");
```

Add 将项目放在列表末尾。要在中间插入某物，你使用 Insert，它需要一个索引和项目：

```
List<string> words = new List<string>() { "apple", "banana", "durian" };
words.Insert(2, "corn");
```

如果你需要添加或插入许多项目，可以使用 AddRange 和 InsertRange：

```
List<string> words = new List<string>();
words.AddRange(new string[] { "apple", "durian" });
words.InsertRange(1, new string[] { "banana", "corn" });
```

这些方法允许你提供一组项目来添加到列表末尾（AddRange）或插入到中间（InsertRange）。上面我使用数组来保存这些集合，但涉及的具体类型是 IEnumerable<T> 接口，我们将在下一节讨论。几乎任何集合类型都实现该接口，因此你有很大的灵活性。

要从列表中删除项目，可以使用 Remove 方法指定要删除的项目：

```
List<string> words = new List<string>() { "apple", "banana", "corn", "durian" };
words.Remove("banana");
```

如果某个项目在集合中出现多次，则只删除第一个出现项。Remove 返回一个 bool，告诉你是否删除了任何内容。如果你需要删除所有出现项，可以循环直到它开始返回 false。

如果你想删除特定索引处的项目，请使用 RemoveAt：

```
words.RemoveAt(0);
```

Clear 方法删除列表中的所有内容：

```
words.Clear();
```

既然我们正在讨论向列表添加和删除项目，你可能想知道如何确定列表中有多少项。与具有 Length 属性的数组不同，列表具有 Count 属性：

```
Console.WriteLine(words.Count);
```

## foreach 循环

你可以像使用数组一样对 List<T> 使用 foreach 循环。

```
foreach (Ship ship in ships)
ship.Update();
```

但有一个关键的限制：在 foreach 进行期间，你不能在 List<T> 中添加或删除项目。这并不经常引起问题，但偶尔会很麻烦。例如，你有一个用于游戏的 List<Ship>，并使用 foreach 遍历每个船并让它们更新。在更新过程中，有些船可能会被销毁和删除。从列表中删除某物后，与 **foreach** 一起使用的迭代机制无法跟踪它已看到的内容，并且会崩溃。（具体来说，它会抛出 **InvalidOperationException**；异常在第 35 级中介绍。）

对此有两种解决方法。一种是使用普通 **for** 循环。使用 **for** 循环并检索当前索引处的项目，可以绕过 **foreach** 循环使用的迭代机制。

```csharp
for (int index = 0; index < ships.Count; index++)
{
    Ship ship = ships[index];
    ship.Update();
}
```

如果你在列表中更靠后的位置（当前索引之后的索引）添加或删除项目，边添加边删除通常不会有什么问题。但如果你在当前位置之前添加或删除项目，就需要考虑这一点。如果你正在查看索引 3 处的项目并在索引 0（开头）插入，那么原来的索引 3 现在变成了索引 4。如果你删除索引 0 处的项目，那么原来的索引 3 现在变成了索引 2。你可以使用 **++** 和 **--** 来处理这种情况，但如果可能，最好避免这种棘手的情况。

```csharp
for (int index = 0; index < ships.Count; index++)
{
    Ship ship = ships[index];
    ship.Update();
    if (ship.IsDead)
    {
        ships.Remove(ship);
        index--;
    }
}
```

另一种解决方法是在 **foreach** 循环期间推迟实际的添加或删除操作。相反，通过将项目放入 **toBeAdded** 和 **toBeRemoved** 等辅助列表中来记住哪些项目应该被添加或删除。在 **foreach** 循环之后，遍历这两个辅助列表中的项目，并使用 **List<T>** 的 **Add** 和 **Remove** 方法来执行实际的添加和删除。

## 其他有用的功能

**Contains** 方法告诉你列表是否包含特定项目，如果存在则返回 **true**，否则返回 **false**。

```csharp
bool hasApples = words.Contains("apple");
if (hasApples)
{
    Console.WriteLine("Apples are already on the shopping list!");
}
```

**IndexOf** 方法告诉你列表中项目所在的位置，如果不存在则返回 –1：

```csharp
int index = words.IndexOf("apple");
```

**List<T>** 类远比我们在这里讨论的要多，尽管我们已经介绍了重点。到了某个时候，你会想要使用 Visual Studio 的自动完成功能，或在 **docs.microsoft.com** 上查询，看看它还能做什么。

