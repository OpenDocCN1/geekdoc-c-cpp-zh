

System.out.printf( "%s%10s\n", "Rating", "Frequency" );

// output each array element's value
for ( int rating = 1; rating < frequency.length; rating++ )
   System.out.printf( "%6d%10d\n", rating, frequency[ rating ] );
} // end main
} // end class StudentPoll

java.lang.ArrayIndexOutOfBoundsException: 14
responses[19] = 14

| 评分 | 频次 |
|--------|-----------|
| 1 | 3 |
| 2 | 4 |
| 3 | 8 |
| 4 | 2 |
| 5 | 2 |

图 7.8 | 投票数组程序。（第 2 部分，共 2 部分）。

### 频率数组

我们使用六个元素的数组 frequency（第 11 行）来统计每个响应出现的次数。每个元素都用作一种可能的调查响应类型的计数器——frequency[1] 统计将食物评为 1 的学生人数，frequency[2] 统计将食物评为 2 的学生人数，以此类推。

### 汇总结果

for 语句（第 15–27 行）一次从数组 responses 中读取一个响应，并递增 frequency[1] 到 frequency[5] 中的一个计数器；我们忽略 frequency[0]，因为调查响应仅限于 1–5 的范围。循环中的关键语句出现在第 19 行。该语句根据 responses[answer] 的值递增相应的频率计数器。

让我们逐步执行 for 语句的前几次迭代：

- 当计数器 answer 为 0 时，responses[answer] 是 responses[0] 的值（即 1——参见第 9 行）。在这种情况下，frequency[responses[answer]] 被解释为 frequency[1]，计数器 frequency[1] 递增 1。要计算该表达式，我们从最内层括号中的值（answer，当前为 0）开始。将 answer 的值代入表达式，然后计算下一组括号（responses[answer]）。该值用作 frequency 数组的索引，以确定递增哪个计数器（在此例中为 frequency[1]）。

- 循环下一次时 answer 为 1，responses[answer] 是 responses[1] 的值（即 2——参见第 9 行），因此 frequency[responses[answer]] 被解释为 frequency[2]，导致 frequency[2] 递增。

- 当 answer 为 2 时，responses[answer] 是 responses[2] 的值（即 5——参见第 9 行），因此 frequency[responses[answer]] 被解释为 frequency[5]，导致 frequency[5] 递增，以此类推。

无论调查中处理了多少个响应，汇总结果只需要一个六元素数组（其中我们忽略第 0 个元素），因为所有正确的响应值都在 1 到 5 之间，而六元素数组的索引值为 0–5。在程序输出中，Frequency 列仅汇总 responses 数组中 20 个值中的 19 个——数组 responses 的最后一个元素包含一个未计入的错误响应。

### 异常处理：处理错误响应

异常指示程序执行过程中发生的问题。“异常”一词暗示该问题很少发生——如果“规则”是语句通常正确执行，那么该问题就代表“规则之外的例外”。异常处理使你能够创建容错程序，这些程序可以解决（或处理）异常。在许多情况下，这允许程序继续执行，仿佛未遇到任何问题。例如，即使其中一个响应超出范围，StudentPoll 应用程序仍会显示结果（图 7.8）。更严重的问题可能会阻止程序继续正常执行，而是要求程序通知用户问题，然后终止。当 JVM 或方法检测到问题（例如无效的数组索引或无效的方法参数）时，它会抛出异常——即发生异常。

### try 语句

要处理异常，请将可能抛出异常的任何代码放在 try 语句中（第 17–26 行）。try 块（第 17–20 行）包含可能抛出异常的代码，catch 块（第 21–26 行）包含在发生异常时处理异常的代码。你可以有多个 catch 块来处理相应 try 块中可能抛出的不同类型的异常。当第 19 行正确递增 frequency 数组的一个元素时，第 21–26 行将被忽略。定义 try 和 catch 块主体的大括号是必需的。

### 执行 catch 块

当程序在 responses 数组中遇到值 14 时，它试图向 frequency[14] 加 1，但这超出了数组的边界——frequency 数组只有六个元素。因为数组边界检查是在执行时进行的，JVM 会生成一个异常——具体来说，第 19 行抛出 ArrayIndexOutOfBoundsException 以通知程序此问题。此时 try 块终止，catch 块开始执行——如果你在 try 块中声明了任何变量，它们现在已超出作用域，在 catch 块中不可访问。

catch 块声明一个类型（IndexOutOfRangeException）和一个异常参数（e）。catch 块可以处理指定类型的异常。在 catch 块内部，你可以使用参数的标识符与捕获的异常对象进行交互。

![](img/7bdfb16b216e105fe58410de9f72b932_290_0.png)

### 异常参数的 toString 方法

当第 21–26 行捕获异常时，程序会显示一条指示发生问题的消息。第 23 行隐式调用异常对象的 toString 方法，以获取存储在异常对象中的错误消息并显示它。在本示例中，显示消息后，异常被视为已处理，程序继续执行 catch 块右大括号后的下一条语句。在本示例中，到达了 for 语句的末尾（第 27 行），因此程序继续执行第 15 行中控制变量的递增。我们在第 8 章中再次使用异常处理，第 11 章将深入探讨异常处理。

## 7.5 案例研究：洗牌和发牌模拟

本章迄今使用的示例都使用了包含原始类型元素的数组。回顾第 7.2 节，数组的元素可以是原始类型或引用类型。本节使用随机数生成和引用类型元素的数组（即表示扑克牌的对象）来开发一个模拟洗牌和发牌的类。然后可以使用该类来实现玩特定纸牌游戏的应用程序。本章末尾的练习使用在此开发的类来构建一个简单的扑克应用程序。

我们首先开发 Card 类（图 7.9），它表示一张扑克牌，具有面值（例如，“A”、“2”、“3”，...，“J”、“Q”、“K”）和花色（例如，“红桃”、“方块”、“梅花”、“黑桃”）。接下来，我们开发 DeckOfCards 类（图 7.10），它创建一副 52 张扑克牌，其中每个元素都是一个 Card 对象。然后，我们构建一个测试应用程序（图 7.11），演示 DeckOfCards 类的洗牌和发牌功能。

### Card 类

Card 类（图 7.9）包含两个 String 实例变量——face 和 suit——用于存储特定 Card 的面值名称和花色名称的引用。类的构造函数（第 10–14 行）接收两个 String，用于初始化 face 和 suit。toString 方法（第 17–20 行）创建一个由卡牌面值、字符串 " of " 和卡牌花色组成的字符串。可以显式调用 Card 的 toString 方法来获取 Card 对象的字符串表示形式（例如，“Ace of Spades”）。当对象在需要字符串的位置使用时，会隐式调用对象的 toString 方法（例如，当 printf 使用 %s 格式说明符将对象作为字符串输出，或当对象使用 + 运算符与字符串连接时）。要实现此行为，toString 必须使用图 7.9 中所示的头部声明。

```
// Fig. 7.9: Card.java
// Card class represents a playing card.

public class Card
{
   private String face; // face of card ("Ace", "Deuce", ...)
   private String suit; // suit of card ("Hearts", "Diamonds", ...
```

图 7.9 | Card 类表示一张扑克牌。（第 1 部分，共 2 部分）

