

- 2. 添加代码以提示用户输入 ID 号，然后将其转换为整数。
  Console.Write("Enter an ID number: ");
  input = Console.ReadLine();
  idNum = Convert.ToInt32(input);

- 3. 创建一个循环，在输入的 ID 号超出范围时继续执行。当号码无效时，说明有效的 ID 参数并重新提示用户，将输入转换为整数。
  while(idNum < LOW || idNum > HIGH)
  {
      Console.WriteLine("{0} is an invalid ID number", idNum);
      Console.WriteLine("ID numbers must be ");
      Console.WriteLine("between {0} and {1} inclusive",
          LOW, HIGH);
      Console.Write("Enter an ID number: ");
      input = Console.ReadLine();
      idNum = Convert.ToInt32(input);
  }

- 4. 当用户最终输入有效的 ID 号时，循环结束。显示一条消息，并为 Main() 方法和类添加右花括号。
  Console.WriteLine("ID number {0} is valid", idNum);
  }

- 5. 将文件另存为 ValidIDs.cs。编译并运行程序。用户多次输入无效条目的典型执行过程如图 4-18 所示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_177_0.png)

图 4-18 ValidID 程序的典型执行

## 使用 for 循环

在接下来的步骤中，你将编写一个创建小费表的程序。餐厅顾客可以使用此表来估算 10 美元至 100 美元餐费的适当小费，小费百分比从 10% 到 25%。该程序使用多个循环。

### 创建小费表：

- 1. 在文本编辑器中打开一个新文件并输入程序的开头部分。程序首先声明用于晚餐价格、小费百分比和小费金额的变量。

```
using System;
public class TippingTable
{
    public static void Main()
    {
        double dinnerPrice = 10.00;
        double tipRate;
        double tip;
    }
```

- 2. 接下来，创建一些常量。从 10% 到 25% 的每个小费都将以 5% 的间隔计算，因此将这些值声明为 LOWRATE、MAXRATE 和 TIPSTEP。小费将基于最高 100.00 美元、以 10.00 美元为间隔的晚餐价格计算，因此也要声明这些常量。

```
const double LOWRATE = 0.10;
const double MAXRATE = 0.25;
const double TIPSTEP = 0.05;
const double MAXDINNER = 100.00;
const double DINNERSTEP = 10.00;
```

- 3. 要为表格创建标题，请显示“Price”。（为了对齐，在引号和 Price 中的 P 之间插入三个空格。）在同一行上，使用一个循环，以 TIPSTEP 为增量显示从 LOWRATE 到 MAXRATE 的每个小费率。换句话说，小费率为 0.10、0.15、0.20 和 0.25。使用将光标移至下一输出行的 WriteLine() 语句和显示虚线的 WriteLine() 语句完成表格的标题。

```
Console.Write("   Price");
for(tipRate = LOWRATE; tipRate <= MAXRATE; tipRate += TIPSTEP)
    Console.Write("{0, 8}", tipRate.ToString("F"));
Console.WriteLine();
Console.WriteLine("-------------------------------");
const int NUM_DASHES = 40;
for(int x = 0; x < NUM_DASHES; ++x)
    Console.Write("-");
Console.WriteLine();
```

回顾一下，在 for 循环中，第一个分号之前的表达式执行一次，中间表达式被测试，循环体执行，然后第二个分号右侧的表达式执行。换句话说，TIPSTEP 直到在每次循环中显示 tipRate 之后才会添加到 tipRate 中。

作为在 WriteLine() 语句中输入 40 个破折号的替代方法，你可以使用以下循环显示 40 次单个破折号。完成 40 个破折号后，使用 WriteLine() 将光标移至新行。

- 4. 将 tipRate 重置为 0.10。你必须重置该比率，因为在上一个循环之后，比率将增加到大于 0.25。

```
tipRate = LOWRATE;
```

- 5. 创建一个嵌套循环，在 dinnerPrice 保持在 100.00（MAXDINNER）或以下时继续执行。该循环的每次迭代都显示小费表的一行。在此循环中，显示 dinnerPrice，然后循环显示四个小费，而 tipRate 从 0.10 变化到 0.25。在循环结束时，将 dinnerPrice 增加 10.00，将 tipRate 重置为 0.10 以便为下一行做好准备，并写入新行以移动光标。

```
while(dinnerPrice <= MAXDINNER)
{
    Console.Write("{0, 8}", dinnerPrice.ToString("C"));
    while(tipRate <= MAXRATE)
    {
        tip = dinnerPrice * tipRate;
        Console.Write("{0, 8}", tip.ToString("F"));
        tipRate += 0.05;
    }
    dinnerPrice += DINNERSTEP;
    tipRate = LOWRATE;
    Console.WriteLine();
}
```

> 注意 回顾一下，Write() 语句中的 {0, 8} 格式字符串在宽度为八个字符的字段中显示第一个参数。你在第 2 章中学习了格式字符串。

- 6. 添加两个右花括号——一个用于 Main() 方法，一个用于类。

- 7. 将文件另存为 TippingTable.cs。编译并运行程序。输出如图 4-19 所示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_179_0.png)

图 4-19 TippingTable 程序的输出

## 章节摘要

- 循环是一种允许重复执行语句块的结构。在循环结构中，会对布尔表达式进行求值。只要它为真，名为循环体的语句块就会执行，并且布尔表达式会再次求值。

- 你可以使用 while 循环在某个条件保持为真时连续执行一段语句。while 循环由关键字 while、后跟括号内的布尔表达式、然后是循环体（可以是单个语句或用花括号括起来的语句块）组成。

- 使用 for 语句时，你可以在一个方便的位置指示循环控制变量的起始值、控制循环入口的测试条件以及更改循环控制变量的表达式。你以关键字 for 开始 for 语句，后跟一组括号。括号内有三个部分，由恰好两个分号分隔。这三个部分通常用于初始化、测试和更新循环控制变量。

- do 循环在一次重复发生后检查循环底部。

- 你可以嵌套任何组合的循环以实现所需结果。

- 在计算机程序中，总计经常被累积——也就是说，通过在循环中一次处理一条记录来汇总并加入最终总和。

- 你可以通过确保循环不包含不必要的操作或语句来提高循环性能。

## 关键术语

**循环** 是一种允许重复执行语句块的结构。

**循环体** 是在循环中执行的语句块。

**迭代** 是任何循环的一次执行。

**while 循环** 在某个条件保持为真时连续执行一段语句；它使用关键字 while。

**无限循环** 是（理论上）永不结束的循环。

**循环控制变量** 决定循环执行是否将继续。

**空体** 中没有语句。

**递增** 变量意味着向其添加一个值。（具体来说，该术语通常意味着向变量添加 1。）

**递减** 变量意味着从中减去一个值。（具体来说，该术语通常意味着从变量减去 1。）

在确定循环中，迭代次数是预先确定的。

计数循环是一种确定循环。

在不确定循环中，迭代次数不是预先确定的。

哨兵值是用户必须提供以停止循环的值。

for 循环在一个语句中包含循环控制变量的起始值、控制循环入口的测试条件以及更改循环控制变量的表达式。

步长值是循环控制变量被更改的量，尤其是在 for 循环中。

当变量超出作用域时，它不可用，因为它已不再存在。

do 循环在一次重复发生后检查循环底部。

在预测试循环中，循环控制变量在循环体执行之前进行测试。

在后测试循环中，循环控制变量在循环体执行之后进行测试。

内层循环是嵌套循环对中完全包含在另一个循环内的循环。

外层循环是嵌套循环对中包含另一个循环的循环。

累积总计是通过在循环中一次处理一条记录来加入最终总和的。

未知的内存值称为垃圾。

## 复习问题

- 1. 允许重复执行语句块的结构是一个(n) ______。
  - a. 选择
  - b. 循环
  - c. 序列
  - d. 数组

- 2. while 循环的主体可以由 ______ 组成。
  - a. 单个语句
  - b. 花括号内的语句块
  - c. a 或 b
  - d. 既不是 a 也不是 b

- 3. 永不结束的循环称为 ______ 循环。
  - a. while
  - b. for
  - c. 计数
  - d. 无限

