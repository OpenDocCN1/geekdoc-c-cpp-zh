

使用 `for` 语句遍历数组的元素。以下示例代码将 `pins` 数组的元素值写入控制台：

```
int[] pins = { 9, 3, 7, 2 };
for (int index = 0; index < pins.Length; index++)
{
    int pin = pins[index];
    Console.WriteLine(pin);
}
```

> 注意 Length 是属性而非方法，因此调用它时不需要括号。你将在第 15 章“实现属性以访问字段”中了解属性。

新程序员常常会忘记数组从元素 0 开始，且最后一个元素的编号是 Length - 1。C# 提供了 foreach 语句，使你可以遍历数组的元素而无需担心这些问题。例如，以下是将前面的 for 语句改写为等效 foreach 语句的示例：

```
int[] pins = { 9, 3, 7, 2 };
foreach (int pin in pins)
{
    Console.WriteLine(pin);
}
```

foreach 语句声明一个迭代变量（本示例中为 int pin），该变量会自动获取数组中每个元素的值。该变量的类型必须与数组中元素的类型匹配。foreach 语句是遍历数组的首选方式；它能直接表达代码意图，并且所有 for 循环的样板代码都不再需要。不过，在少数情况下，你会发现必须改用 for 语句：

- foreach 语句始终遍历整个数组。如果只想遍历数组的已知部分（例如，前半部分）或跳过某些元素（例如，每第三个元素），使用 for 语句更简单。
- foreach 语句始终从索引 0 遍历到索引 Length - 1。如果想逆序遍历或按其他序列遍历，使用 for 语句更简单。
- 如果循环体需要知道元素的索引而不仅仅是元素的值，则必须使用 for 语句。
- 如果需要修改数组的元素，则必须使用 for 语句。这是因为 foreach 语句的迭代变量是数组中每个元素的只读副本。

你可以将迭代变量声明为 var，并让 C# 编译器根据数组中元素的类型推断变量的类型。如果你实际上不知道数组中元素的类型（例如，数组包含匿名对象时），这尤其有用。以下示例演示了如何遍历前面显示的家庭成员数组：

```
var names = new[] { new { Name = "John", Age = 44 },
    new { Name = "Diana", Age = 45 },
    new { Name = "James", Age = 17 },
    new { Name = "Francesca", Age = 15 } };
foreach (var familyMember in names)
{
    Console.WriteLine("Name: {0}, Age: {1}", familyMember.Name, familyMember.Age);
}
```

## 复制数组

数组是引用类型（请记住，数组是 System.Array 类的一个实例）。数组变量包含对数组实例的引用。这意味着当你复制数组变量时，实际上会得到两个指向同一数组实例的引用——例如：

```
int[] pins = { 9, 3, 7, 2 };
int[] alias = pins; // alias and pins refer to the same array instance
```

在此示例中，如果修改 pins[1] 的值，则通过读取 alias[1] 也能看到该更改。

如果要复制数组变量所引用的数组实例（堆上的数据），需要执行两步操作。首先，需要创建一个与要复制的数组具有相同类型和相同长度的新数组实例，然后将原始数组的数据逐个元素复制到新数组中，如以下示例所示：

```
int[] pins = { 9, 3, 7, 2 };
int[] copy = new int[pins.Length];
for (int i = 0; i < copy.Length; i++)
{
    copy[i] = pins[i];
}
```

请注意，此代码使用原始数组的 Length 属性来指定新数组的大小。

复制数组实际上是许多应用程序的常见需求，以至于 System.Array 类提供了一些有用的方法，你可以使用这些方法来复制数组，而无需编写自己的代码。例如，CopyTo 方法在给定起始索引的情况下，将一个数组的内容复制到另一个数组中：

```
int[] pins = { 9, 3, 7, 2 };
int[] copy = new int[pins.Length];
pins.CopyTo(copy, 0);
```

复制值的另一种方法是使用名为 Copy 的 System.Array 静态方法。与 CopyTo 类似，在调用 Copy 之前必须初始化目标数组：

```csharp
int[] pins = { 9, 3, 7, 2 };
int[] copy = new int[pins.Length];
Array.Copy(pins, copy, copy.Length);
```

另一种选择是使用名为 Clone 的 System.Array 实例方法。你可以调用此方法一次性创建整个数组并将其复制：

```csharp
int[] pins = { 9, 3, 7, 2 };
int[] copy = (int[])pins.Clone();
```

> 注意 Clone 方法实际上返回一个对象，这就是为什么在使用它时必须将其强制转换为适当类型的数组。此外，前面展示的所有四种复制方式都会创建数组的浅表副本——如果被复制数组中的元素包含引用，则编写的 for 循环和前三种方法都只是复制引用，而不是复制被引用的对象。复制后，两个数组都引用同一组对象。如果需要为这样的数组创建深表副本，则必须在 for 循环中使用适当的代码。

## 使用多维数组

迄今所示的数组都只包含一个维度，你可以将它们视为简单的值列表。你可以创建具有多个维度的数组。例如，要创建二维数组，需要指定一个需要两个整数索引的数组。以下代码创建一个名为 items 的包含 24 个整数的二维数组。如果有助于理解，你可以将二维数组可视化为一个表格，其中第一个维度指定行数，第二个维度指定列数。

```csharp
int[,] items = new int[4, 6];
```

要访问数组中的元素，需要提供两个索引值来指定持有该元素的“单元格”。（单元格是行和列的交点。）以下代码展示了使用 items 数组的一些示例：

```csharp
items[2, 3] = 99; // set the element at cell(2,3) to 99
items[2, 4] = items[2, 3]; // copy the element in cell(2, 3) to cell(2, 4)
items[2, 4]++; // increment the integer value at cell(2, 4)
```

你可以为数组指定的维度数量没有限制。下一个代码示例创建并使用一个名为 cube 的三维数组。请注意，访问数组中的每个元素都必须指定三个索引。

```csharp
int[,,] cube = new int[5, 5, 5];
cube[1, 2, 1] = 101;
cube[1, 2, 2] = cube[1, 2, 1] * 3;
```

此时，有必要就创建超过三个维度的数组发出一句警告。具体来说，数组可能非常耗内存。cube 数组包含 125 个元素（5 * 5 * 5）。一个每个维度大小为 5 的四维数组包含 625 个元素。通常，在使用多维数组时，你应始终准备好捕获和处理 OutOfMemoryException 异常。

## 使用数组玩纸牌

在以下练习中，你将使用数组实现一个应用程序，作为纸牌游戏的一部分来发放纸牌。该应用程序显示一个 Windows Presentation Foundation (WPF) 窗体，其中包含从一副标准（52 张）纸牌中随机发出的四手牌。你将完成为每手牌发牌的代码。

- 使用数组实现纸牌游戏

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开 Cards 项目，位于你的文档文件夹中的 \Microsoft Press\Visual CSharp Step By Step\Chapter 10\Cards Using Arrays 文件夹中。

- 3. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。

将出现一个 WPF 窗体，标题为“Card Game”，包含四个文本框（分别标记为 North、South、East 和 West）以及一个标题为“Deal”的按钮。

- 4. 单击 Deal。

将出现一个消息框，文本为 "DealCardFromPack - TBD"。你尚未实现发牌的代码。

- 5. 单击 OK，然后关闭 Card Game 窗口以返回到 Visual Studio 2010。

- 6. 在“代码和文本编辑器”窗口中，显示 Value.cs 文件。

此文件包含一个名为 Value 的枚举，表示卡片可以具有的不同值，按升序排列：

```
enum Value { Two, Three, Four, Five, Six, Seven, Eight, Nine, Ten, Jack, Queen, King, Ace }
```

- 7. 在“代码和文本编辑器”窗口中显示 Suit.cs 文件。

此文件包含一个名为 Suit 的枚举，表示一副标准纸牌中的花色：

```
enum Suit { Clubs, Diamonds, Hearts, Spades }
```

- 8. 在“代码和文本编辑器”窗口中显示 PlayingCard.cs 文件。

此文件包含 PlayingCard 类。该类模拟一张单独的纸牌。

