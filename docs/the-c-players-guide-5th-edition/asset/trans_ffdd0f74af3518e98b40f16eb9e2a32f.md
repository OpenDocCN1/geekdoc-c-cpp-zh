

## LEVEL 32

### 一些有用的类型

- Random 生成伪随机数。
- DateTime 获取当前时间并存储时间和日期值。
- TimeSpan 表示一段时间。
- Guid 用于存储全局唯一标识符。
- List<T> 是一种流行且通用的泛型集合——大多数情况下请使用它而非数组。
- IEnumerable<T> 是几乎任何集合类型的接口。foreach 循环的基础。
- Dictionary<TKey, TValue> 可以从另一条信息中查找一条信息。
- Nullable<T> 是一个结构体，可以表达值类型中缺失值的概念。
- ValueTuple 是 C# 中元组背后的秘诀。
- StringBuilder 是一种逐步构建字符串且占用内存较少的方法。

### 叙事

物件的收获

自“物件之泉”恢复以来已过去几天，但这片土地已经变得更加生机勃勃、茂盛。新的对象和类，在数千个时钟周期内未曾出现，如今再次被发现。本级中描述的类代表了你所见过的最通用、最有趣的一些类的集合，你将为接下来的旅程收集其中一些。

既然我们已经了解了类、结构体、接口和泛型类型，我们就充分准备好去了解 .NET 自带的一些有用类型了。C# 标准库中有数千种类型，称为基类库（Base Class Library，BCL）。我们无法合理地全部讲解。我们在过去已经讲解过几种，未来还会讲解更多，但在本级中，我们将探讨九种将永远改变你在 C# 中编程方式的类型。

### RANDOM 类

RANDOM 类（位于 System 命名空间中）生成随机数。某些程序（如游戏）比其他程序更可能使用随机数，但随机性无处不在。

随机性是一个有趣的概念。计算机严格遵循指令，这不留给真正的随机性任何空间，除非购买测量某些自然随机现象（如热噪声或光电效应）的硬件。然而，某些算法会基于过去的数字生成一系列感觉随机的数字。这被称为伪随机数生成，因为它并非真正的随机。对于大多数实际用途（包括大多数游戏），伪随机数生成已足够。

伪随机生成器必须从一个称为种子的初始值开始。如果你重复使用相同的种子，你将精确地再次得到相同的看似随机的序列。这既可能是坏事，也可能是好事。例如，Minecraft 根据种子生成世界。有时，你想要一个特定的随机世界，通过告诉 Minecraft 使用某个特定种子，你可以再次看到同一个世界。但大多数时候，你想要一个随机种子来获得一个独特的世界。

System.Random 类是任何涉及随机性的事物的起点。这是一个简单的类，易于学习使用：

```csharp
Random random = new Random();
Console.WriteLine(random.Next());
```

Random() 构造函数使用任意种子值初始化，这意味着你不会再次看到与另一个 Random 对象或重新运行程序相同的序列。（旧版 .NET 使用当前时间作为种子，这意味着在短时间内创建两个 Random 实例会有相同的种子并生成相同的序列。这已不再成立。）

Random 最基本的方法是 Next() 方法。Next 以等概率选取一个随机非负（0 或正）int。你得到 7 的可能性和得到 1,844,349,103 一样大。如此大的范围很少有用，因此 Next 的几个重载让你有更多控制权。Next(int) 让你选择上限：

```csharp
Console.WriteLine(random.Next(6));
```

random.Next(6) 会给你 0、1、2、3、4 或 5 作为可能的选择（但不包括 6），每个选项的概率相等。通常会在此结果上加 1，使范围变为 1 到 6，而不是 0 到 5。例如：

```csharp
Console.WriteLine($"Rolling a six-sided die: {random.Next(6) + 1}");
```

Next 的第三个重载还允许你指定最小值：

```csharp
Console.WriteLine(random.Next(18, 22));
```

这将从 18、19、20 和 21 的值中随机选择（但不包括 22）。

如果你想要浮点值而不是整数，可以使用 NextDouble()：

```csharp
Console.WriteLine(random.NextDouble());
```

这将给你一个 0.0 到 1.0 范围内的 double。（严格来说，1.0 永远不会出现，但 0.999999 可以。）你可以通过一些简单的算术将其扩展到更大的范围。以下将生成 0 到 10 范围内的随机数：

```csharp
Console.WriteLine(random.NextDouble() * 10);
```

而这将生成 -10 到 +10 范围内的随机数：

```csharp
Console.WriteLine(random.NextDouble() * 20 - 10);
```

Random 类还有一个构造函数，允许你传入特定种子：

```csharp
Random random = new Random(34445);
Console.WriteLine(random.Next());
```

这段代码将始终显示相同的输出，因为种子始终是 3445，这让你可以重新创建一组随机数序列。

### 挑战：机器人飞行员 50 XP

当我们最初在第 14 级制作“猎杀曼提科尔”游戏时，我们需要两名人类玩家：一名设置曼提科尔与城市的距离，另一名将其摧毁。有了 Random，我们可以通过为曼提科尔随机选择距离，将其变成单人游戏。

### 目标：

- 修改你的“猎杀曼提科尔”游戏，使其成为单人游戏，让计算机在 0 到 100 之间随机选择一个距离。
- 回答这个问题：你如何使用继承、多态或接口，使游戏可以是单人模式（计算机随机选择起始位置和方向）或双人模式（第二名人类确定起始位置和方向）？

### DATETIME 结构

DATETIME 结构体（位于 System 命名空间中）存储时间点，并允许你获取当前时间。创建 DateTime 值的一种方法是使用其构造函数：

```csharp
DateTime time1 = new DateTime(2022, 12, 31);
DateTime time2 = new DateTime(2022, 12, 31, 23, 59, 55);
```

这分别创建了 2022 年 12 月 31 日开始时刻和 2022 年 12 月 31 日晚上 11:59:55 的时间。DateTime 总共有 12 个构造函数，每个需要不同的信息。

也许更有用的是静态属性 DateTime.Now 和 DateTime.UtcNow：

```csharp
DateTime nowLocal = DateTime.Now;
DateTime nowUtc = DateTime.UtcNow;
```

DateTime.Now 位于由你的计算机确定的本地时区。DateTime.UtcNow 给你当前的协调世界时（UTC），这本质上是一个世界时间，不特定于时区、夏令时等。

DateTime 值具有各种属性，用于查看年、月、日、时、分、秒和毫秒等。以下说明了一些简单用法：

```csharp
DateTime time = DateTime.Now;
if (time.Month == 10) Console.WriteLine("Happy Halloween!");
else if (time.Month == 4 && time.Day == 1) Console.WriteLine("April Fools!");
```

还有用于相对于另一个值获取新 `DateTime` 值的方法。例如：

```csharp
DateTime tomorrow = DateTime.Now.AddDays(1);
```

`DateTime` 结构体非常智能，能处理许多容易忘记的边界情况，例如闰年和星期几计算。在处理日期和时间时，这是你表示它们并获取当前日期和时间的首选结构体。

### TIMESPAN 结构

`TimeSpan` 结构体（`System` 命名空间）表示一个时间段。你可以用两种方式之一创建 `TimeSpan` 结构体的值。几个构造函数允许你指定时间长度：

```csharp
TimeSpan timeSpan1 = new TimeSpan(1, 30, 0); // 1 hour, 30 minutes, 0 seconds.
TimeSpan timeSpan2 = new TimeSpan(2, 12, 0, 0); // 2 days, 12 hours.
TimeSpan timeSpan3 = new TimeSpan(0, 0, 0, 500); // 500 milliseconds.
TimeSpan timeSpan4 = new TimeSpan(10); // 10 "ticks" == 1 microsecond
```

阅读注释后，其中大部分都很简单，但最后一个值得注意。内部，`TimeSpan` 使用称为 `tick` 的单位来跟踪时间，即 0.1 微秒或 100 纳秒。这是 `TimeSpan` 能达到的最细粒度，但你很少需要更多。

创建 `TimeSpan` 的另一种方法是使用各种 `FromX` 方法之一：

```csharp
TimeSpan aLittleWhile = TimeSpan.FromSeconds(3.5);
TimeSpan quiteAWhile = TimeSpan.FromHours(1.21);
```

整个集合包括 `FromTicks`、`FromMilliseconds`、`FromSeconds`、`FromHours` 和 `FromDays`。

`TimeSpan` 有两组值得一提的属性。第一组是：`Days`、`Hours`、`Minutes`、`Seconds`、`Milliseconds`。这些表示 `TimeSpan` 的各个组成部分。例如：

```csharp
TimeSpan timeRemaining = new TimeSpan(1, 30, 0);
Console.WriteLine($"{timeLeft.Days}d {timeLeft.Hours}h {timeLeft.Minutes}m");
```

`timeLeft.Minutes` 不会返回 90，因为其中 60 来自一个完整的小时，由 `Hours` 属性表示。

另一组属性以请求的单位捕获整个时间段：`TotalDays`、`TotalHours`、`TotalMinutes`、`TotalSeconds` 和 `TotalMilliseconds`。

```csharp
TimeSpan timeRemaining = new TimeSpan(1, 30, 0);
Console.WriteLine(timeRemaining.TotalHours);
Console.WriteLine(timeRemaining.TotalMinutes);
```

这将显示：

1.5
90

`DateTime` 和 `TimeSpan` 都定义了几个运算符（第 41 级），用于比较（`>`、`<`、`<=`、`>=`）、加法和减法等。此外，这两个结构体配合良好：

```csharp
DateTime eventTime = new DateTime(2022, 12, 4, 5, 29, 0); // 4 Dec 2022 at 5:29am
TimeSpan timeLeft = eventTime - DateTime.Now;
```

