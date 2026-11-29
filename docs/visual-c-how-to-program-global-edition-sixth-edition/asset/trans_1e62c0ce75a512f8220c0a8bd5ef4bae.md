

| Namespace | Description |
| :--- | :--- |
| System.Windows.Forms | 包含创建和操作 GUI 所需的类。（此命名空间中的各种类在第 14 章“使用 Windows 窗体的图形用户界面：第 1 部分”和第 15 章“使用 Windows 窗体的图形用户界面：第 2 部分”中讨论。） |
| System.Windows.Controls<br>System.Windows.Input<br>System.Windows.Media<br>System.Windows.Shapes | 包含 Windows Presentation Foundation 的类，用于 GUI、2-D 和 3-D 图形、多媒体和动画。（请参阅在线 WPF 章节。） |
| System.Linq | 包含支持语言集成查询 (LINQ) 的类。（请参阅第 9 章“LINQ 和 List 集合简介”以及本书中的其他几个章节。） |
| System.Data.Entity | 包含用于操作数据库中数据（即有组织的数据集合）的类，包括对 LINQ to Entities 的支持。（请参阅第 22 章“数据库和 LINQ”。） |
| System.IO | 包含使程序能够输入和输出数据的类。（请参阅第 17 章“文件和流”。） |
| System.Web | 包含用于创建和维护 Web 应用的类，这些应用可通过 Internet 访问。（请参阅在线 ASP.NET Web 应用开发章节。） |
| System.Xml | 包含用于创建和操作 XML 数据的类。数据可以从 XML 文件读取或写入 XML 文件。（请参阅在线 XML 和 LINQ to XML 章节。） |
| System.Xml.Linq | 包含支持 XML 文档语言集成查询 (LINQ) 的类。（请参阅在线 XML 和 LINQ to XML 章节以及本书中的其他几个章节。） |
| System.Collections<br>System.Collections.Generic | 包含定义用于维护数据集合的数据结构的类。（请参阅第 21 章“泛型集合；使用 LINQ/PLINQ 进行函数式编程”。） |
| System.Text | 包含使程序能够操作字符和字符串的类。（请参阅第 16 章“字符串和字符：深入探讨”。） |

**图 7.5 |** .NET Framework 类库命名空间（子集）。

## 查找 .NET 类方法的其他信息

你可以在 .NET Framework 类库参考中查找有关 .NET 类方法的其他信息

```
https://msdn.microsoft.com/library/mt472912
```

访问该站点时，你将看到 Framework 类库中所有命名空间的字母顺序列表。找到命名空间并单击其链接，即可查看其所有类的字母顺序列表，每个类都有简要描述。单击类的链接，即可查看该类的更完整描述。单击左侧列中的“方法”链接，即可查看该类的方法列表。

良好编程实践 7.1 在线 .NET Framework 文档易于搜索，并提供了每个类的许多详细信息。在学习本书中的每个类时，你应该在在线文档中查看该类，以获取其他信息。

## 7.8 案例研究：随机数生成

在本节和下一节中，我们将开发一个结构良好的多方法游戏应用。该应用使用了本书迄今介绍的大多数控制语句，并引入了几种新的编程概念。

赌场的空气中有一种令人振奋的东西——从高档红木和毡面骰子桌上的大玩家，到单臂老虎机前的投币玩家。这是机遇的元素，是运气可能将口袋里的钱变成财富之山的可能性。可以通过 System 命名空间中 Random 类的对象在应用中引入机遇元素。Random 类的对象可以生成随机 byte、int 和 double 值。在接下来的几个示例中，我们使用 Random 类生成随机数。

### 安全随机数。

根据 Microsoft 对 Random 类的文档，它生成的随机值“并非完全随机，因为使用数学算法来选择它们，但对于实际用途而言已足够随机”。例如，不应使用此类值来创建随机选定的密码。如果你的应用需要所谓的加密安全随机数，请使用 System.Security.Cryptography 命名空间中的 RNGCryptoServiceProvider 类来生成随机值：

```
https://msdn.microsoft.com/library/system.security.cryptography.rngcryptoserviceprovider
```

### 7.8.1 创建 Random 类型的对象

可以使用 System 命名空间中的 Random 类按以下方式创建新的随机数生成器对象：

```
Random randomNumbers = new Random();
```

然后可以使用 Random 对象生成随机 byte、int 和 double 值——此处仅讨论随机 int 值。

### 7.8.2 生成随机整数

请考虑以下语句：

```
int randomValue = randomNumbers.Next();
```

当不带参数调用时，Random 类的 Next 方法会生成 0 到 +2,147,483,646（包含）范围内的随机 int 值。如果 Next 方法真正随机生成值，那么每次调用 Next 方法时，该范围内的每个值都应有相等的机会（或概率）被选中。Next 返回的值实际上是伪随机数——由复杂数学计算生成的一系列值。该计算使用当前时间（当然在不断变化）作为种子来初始化随机数生成器，使得每次运行应用都会生成不同的随机值序列。

### 7.8.3 缩放随机数范围

方法 Next 直接生成的值范围通常与特定应用所需的值范围不同。例如，模拟抛硬币的应用可能只需要“正面”对应 0，“反面”对应 1。模拟掷六面骰子的应用可能需要 1–6 范围内的随机整数。一款随机预测将飞越地平线的下一种飞船类型（四种可能性之一）的视频游戏可能需要 1–4 范围内的随机整数。对于此类情况，Random 类提供了接受参数的 Next 方法版本。其中一个接收一个 int 参数，并返回从 0 到（不包括）参数值的值。例如，你可以使用以下语句

```
int randomValue = randomNumbers.Next(6); // 0, 1, 2, 3, 4 or 5
```

该语句返回 0、1、2、3、4 或 5。参数 6——称为缩放因子——表示 Next 应生成的唯一值的数量（在此例中为六个——0、1、2、3、4 和 5）。这种操作称为缩放 Random 方法 Next 生成的值的范围。

### 7.8.4 移位随机数范围

假设我们想要模拟一个面上标有 1–6 而非 0–5 的六面骰子。仅缩放值范围是不够的。因此，我们需要移位生成的数字范围。我们可以通过将一个移位值（在此例中为 1）添加到 Next 方法的结果来实现，如下所示

```
int face = 1 + randomNumbers.Next(6); // 1, 2, 3, 4, 5 or 6
```

移位值（1）指定所需随机整数集合中的第一个值。上述语句将 1–6 范围内的随机整数赋值给 face。

### 7.8.5 结合移位和缩放

Next 方法的第三个重载提供了一种更直观的方式来同时表达移位和缩放。该方法接收两个 int 参数，并返回从第一个参数的值到（不包括）第二个参数的值的值。我们可以使用此方法编写与前面语句等效的语句，如下所示

```
int face = randomNumbers.Next(1, 7); // 1, 2, 3, 4, 5 or 6
```

### 7.8.6 掷六面骰子

为了演示随机数，让我们开发一个模拟掷 20 次六面骰子并显示每次掷出值的应用。图 7.6 显示了两个示例输出，证实了前面计算的结果是 1–6 范围内的整数，并且每次运行应用都可能生成不同的随机数序列。第 9 行创建 Random 对象 randomNumbers 以生成随机值。第 15 行在循环中执行 20 次以掷骰子，第 16 行显示每次掷出的值。

```
1 // Fig. 7.6: RandomIntegers.cs
2 // Shifted and scaled random integers.
3 using System;
4
5 class RandomIntegers
6 {
7    static void Main()
8    {
9       Random randomNumbers = new Random(); // random-number generator
10
11      // loop 20 times
12      for (int counter = 1; counter <= 20; ++counter)
13      {
14         // pick random integer from 1 to 6
15         int face = randomNumbers.Next(1, 7);
16         Console.Write("{0} ", face); // display generated value
17
18      }
19      Console.WriteLine();
20   }
21 }
```

3 3 3 1 1 2 1 2 2 4 2 2 3 6 2 5 3 4 6 6 1

6 2 5 1 3 5 2 1 6 5 4 1 6 1 3 3 1 4 3 4

图 7.6 | 移位和缩放的随机整数。

### 掷六面骰子 60,000,000 次

为了证明 Next 生成的数字出现的可能性大致相等，让我们模拟掷骰子 60,000,000 次（图 7.7）。1 到 6 的每个整数都应该出现大约 10,000,000 次。

```
1 // Fig. 7.7: RollDie.cs
2 // Roll a six-sided die 60,000,000 times.
3 using System;
4
5 class RollDie
6 {
7    static void Main()
8    {
```

