

```
for (int x = 1; x <= 5; x++)
    Console.WriteLine(x);
```

`for` 循环的括号中包含用分号分隔的三条语句作为循环管理代码。

第一部分，`int x = 1`，执行启动循环所需的任何一次性设置。这几乎总是涉及声明变量并将其初始化为起始值。

第二部分是每次循环时要评估的条件。**for** 循环更像 **while** 循环而不是 **do-while** 循环——如果其条件最初为 **false**，则 **for** 循环的主体根本不会运行。

最后一部分定义如何更改循环条件中使用的变量。

这一变化简化了事情，不再需要块语句；我去掉了花括号以简化代码。但是，**for** 循环（如同 **while** 和 **do-while** 循环）可以使用单语句或块语句。

对于某些类型的循环，**for** 循环比 **while** 或 **do-while** 循环更能突出循环的核心内容，但它们各有用途。

虽然大多数 **for** 循环使用所有三条语句，但如果不需要执行任何操作，可以省略其中任何一条。你甚至偶尔会遇到类似 `for (; ) { . . . }` 的循环，表示没有条件且会无限循环的 **for** 循环，不过我个人更喜欢 **while (true) { . . . }**。

## 跳出循环并继续下一轮

**break** 和 **continue** 语句让你对循环的处理有更多控制权。

**break** 语句会强制循环立即终止，而无需重新评估循环条件。这让我们可以退出不再想继续运行的循环。循环条件不会被重新评估，这意味着我们可以在条件仍然技术上为 **true** 时离开循环。

**continue** 语句会导致循环停止运行当前轮次，但会进入下一轮，重新检查条件，并在条件仍然成立时继续循环。你可以将 **continue** 理解为“跳过此轮循环的其余部分并继续下一轮”。

以下代码在一个简单的程序中说明了这些机制，该程序要求用户输入一个数字，然后对数字发表一些评论，然后回到开头再次执行：

```
while (true)
{
    Console.Write("Think of a number and type it here: ");
    string input = Console.ReadLine();
    if (input == "quit" || input == "exit")
        break;

    int number = Convert.ToInt32(input);

    if (number == 12)
{
    Console.WriteLine("I don't like that number. Pick another one.");
    continue;
}
Console.WriteLine($"I like {number}. It's the one before {number + 1};");
}
```

此循环的条件为 **true**，如果没有 **break** 就永远不会结束。但是，如果用户输入 **"quit"** 或 **"exit"**，则会遇到 **break;** 语句。这会导致执行流程逃出循环并继续执行程序的其余部分。

如果用户输入 12，则会到达 **continue** 语句。它不会显示关于数字良好的文本，而是告诉用户选另一个数字。执行流程跳转到循环开头，重新检查条件，循环再次运行。

大多数循环不需要 **break** 和 **continue**。但这种细微的控制有时很有帮助。

## 嵌套循环

我们看到可以将 **if** 语句嵌套在其他 **if** 语句中。我们也可以将循环嵌套在其他循环中。你还可以将 **if** 语句放在循环中，将循环放在 **if** 语句中。

当你需要对两组事物的每种组合执行某项操作时，嵌套循环很常见。例如，以下代码显示一个基本的乘法表，将 1 到 10 的数字与同一组数字相乘：

```
for (int a = 1; a <= 10; a++)
    for (int b = 1; b <= 10; b++)
        Console.WriteLine($"{a} * {b} = {a * b}");
```

此代码根据 **totalRows** 和 **totalColumns** 指定的行数和列数显示一个由星号组成的网格。

```
int totalRows = 5;
int totalColumns = 10;

for (int currentRow = 1; currentRow <= totalRows; currentRow++)
{
    for (int currentColumn = 1; currentColumn <= totalColumns; currentColumn++)
        Console.Write("*");
    Console.WriteLine();
}
```

![](img/9ce8c0e963fe8294e46e67b61b01d03b_107_0.png)

**挑战**

## 原型

**100 XP**

Mylara，Consola 卫队的队长，向你提出了一个追捕“未编码者”飞艇的计划初步方案。她说：“如果我们要追踪下这个东西，我们需要你为我们做一个程序，帮助我们锁定位置。”她制定了一个帮助追捕的程序计划。一名用户代表飞艇驾驶员，选择 0 到 100 之间的一个数字。另一名用户（猎人）将尝试猜测这个数字。程序会告诉猎人他们猜对了，或者数字太高或太低。程序会重复，直到猎人正确猜中数字。Mylara 声称：“如果我们能构建这个程序，我们就可以利用所学构建一个更好的版本来追捕未编码者的飞艇。”

### 示例程序：

```
User 1, enter a number between 0 and 100: 27
```

输入此数字后，程序应清除屏幕并继续如下：

```
User 2, guess the number.
What is your next guess? 50
50 is too high.
What is your next guess? 25
25 is too low.
What is your next guess? 27
You guessed your next guess!
What is your next guess?
```

### 目标：

- 构建一个允许用户（驾驶员）输入数字的程序。
- 如果数字高于 100 或低于 0，则继续询问。
- 在程序收集到有效数字后清除屏幕。
- 要求第二个用户（猎人）猜测数字。
- 指示用户猜得太高、太低还是猜对了。
- 循环直到猜对，然后结束程序。

## 挑战：魔法炮 100 XP

Skorin 是 Consola 墙卫队的一名成员，他构建了一门魔法炮，从两颗宝石中汲取能量：一颗火焰宝石和一颗电能宝石。每转三次曲柄，火焰宝石就会激活，炮口产生火焰冲击。电能宝石每转五次曲柄就会激活，炮口发出电能冲击。当两者同时发生时，会产生强大的合并冲击。Skorin 希望你帮忙制作一个程序，在船员操作之前警告他们哪几次曲柄转动会产生不同的冲击。

所需程序的部分输出如下：

```
1: Normal
2: Normal
3: Fire
4: Normal
5: Electric
6: Fire
7: Normal
8: ...
```

### 目标：

- 编写一个程序，循环遍历 1 到 100 之间的值，并显示船员应该预期哪种冲击。（% 运算符可能会有用。）
- 根据冲击类型更改输出颜色。（例如，红色表示火焰，黄色表示电能，蓝色表示电能和火焰。）

## 第 12 级 数组

### 速通

- 数组包含多个相同类型的值：`int[] scores = new int[3];`
- 方括号访问数组中的元素，从 0 开始：`scores[2] = scores[0] + scores[1];`
- 从末尾索引：`int last = scores[^1];`
- 获取范围：`int[] someScores = scores[1..3];`
- Length 告诉你数组可以容纳多少个元素：`scores.Length`
- 创建数组的多种方式：`new int[3], new int[] { 1, 2, 3 }, new [] { 1, 2, 3 }`
- 数组可以是任何类型，包括数组的数组（string[][], int[][][]）。
- foreach 循环：`foreach (int score in scores) { ... }`
- 多维数组：`int[,] grid = new int[3, 3];`

想象你正在为游戏制作一个高分表。很容易看出我们如何创建一个变量来表示单个分数。也许我们会使用 `int` 或 `uint` 作为其类型。但我们需要 *许多* 分数，而不仅仅是一个。仅使用我们已知的知识，你可以想象为不同的分数创建几个变量。如果我们想要前 10 名，也许会这样做：

```
int score1 = 100;
int score2 = 95;
int score3 = 92;
// Keep going to 10.
```

从技术上讲，这可行。写出十个变量也不算太糟糕。但希望我们不会改变主意，想要 100 或 1000 个！

C# 可以一次性为整个值集合创建空间。这称为 *数组*。单个变量可以存储一个值数组，数组中的每个项都可以通过其索引（即其在数组中的编号）来访问。因此，我们可以创建一个 `scores` 数组来完成这项工作，而不是创建 `score1`、`score2` 等。

