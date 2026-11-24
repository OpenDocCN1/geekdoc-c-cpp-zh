

## 7.2 Do-While 语句

Do-While 语句是一种循环控制结构，循环条件在循环的末尾（底部）进行测试。这种格式保证循环体至少执行一次。以下是 Do-While 的语法模板：

```
DoWhileStatement

do
Statement
while ( Expression );
```

和往常一样，在 C++ 中，Statement 可以是单条语句或一个代码块。另外，请注意 Do-While 以分号结尾。

语句

```
do
{
Statement1;
Statement2;
:
StatementN;
} while (Expression);
```

的意思是“只要 Expression 在循环结束时仍为 true，就执行 do 和 while 之间的语句。”

让我们比较一下执行相同任务的 While 循环和 Do-While 循环：它们查找数据文件中的第一个句号。假设文件中至少有一个句号。

### While 解法

```
datafile >> inputChar;
while (inputChar != '.')
datafile >> inputChar;
```

### Do-While 解法

```
do
dataFile >> inputChar;
while (inputChar != '.');
```

While 解法需要预读，以便在进入循环前 inputChar 有一个值。Do-While 解法不需要这个，因为循环内的输入语句在循环条件被求值之前执行。

让我们看另一个例子。假设程序需要交互式读取一个人的年龄。程序要求年龄必须为正数。以下循环确保在程序继续之前输入值为正数。

### While 解法

```
cout << "Enter your age: ";
cin >> age;
while (age <= 0)
{
cout << "Your age must be positive." << endl;
cout << "Enter your age: ";
cin >> age;
}
```

### Do-While 解法

```
do
{
cout << "Enter your age: ";
cin >> age;
if (age < 0)
cout << "Your age must be positive." << endl;
} while (age == 0);
```

请注意，Do-While 解法不需要提示和输入步骤出现两次——一次在循环前，一次在循环内——但它确实会测试两次输入值。如果我们事先知道循环体应始终至少执行一次，也可以使用 Do-While 实现计数器控制的循环。以下是两个从 1 求和到 n 的整数循环版本。

### While 解法

```
sum = 0;
counter = 1;
while (counter <= n)
{
sum = sum + counter;
counter++;
}
```

### Do-While 解法

```
sum = 0;
counter = 1;
do
{
sum = sum + counter;
counter++;
} while (counter <= n);
```

如果 n 是正数，这两个版本是等价的。但如果 n 是 0 或负数，两个循环会给出不同的结果。在 While 版本中，sum 的最终值为 0，因为循环体从未进入。在 Do-While 版本中，sum 的最终值为 1，因为循环体执行了一次，之后才进行循环测试。

因为 While 语句在执行循环体之前测试条件，所以称为前测试循环。Do-While 语句正好相反，因此称为后测试循环。图 7.1 比较了 While 和 Do-While 循环中的控制流。在我们查看一些其他循环结构后，将提供一些关于何时使用每种循环类型的指导。

![](img/2f70687b46b1c97cd2f65c31b526af4b_343_0.png)

图 7.1 While 和 Do-While 循环

以下是一个将活动消息代码包含在 Do-While 语句中的程序：

```
// Activity program
// This program outputs an appropriate activity
// for a given temperature.
////////////////////////////////////////////////
#include <iostream>
#include <string>
using namespace std;

int main()
{
   int temperature;      // The outside temperature
   int raining;
   char signal;          // Repeat while signal is 'c'
   do
   {
      // Read and echo temperature
      cout << "Enter the outside temperature: " << endl;
      cin >> temperature;
      cout << "Enter 1 if it is raining and 0 if it is not. " << endl;
      cin >> raining;
      cout << "The current temperature is " << temperature;

      switch (raining)
      {
         case 0 : cout << " and it is not raining." << endl;
                  if (temperature > 60)
                     cout << "Go for a walk." << endl;
                  else
                     cout << "Read a good book." << endl;
                  break;
         case 1 : cout << " and it is raining." << endl;
                  if (temperature > 60)
                      cout << "Go to a movie." << endl;
                  else
                      cout << "Read a good book." << endl;
                  break;
      }
      cout << "Enter a 'c' to continue or a 'q' to quit." << endl;
      cin >> signal;
   } while (signal == 'c');
   return 0;
}
```

以下是该程序的示例运行：

![](img/2f70687b46b1c97cd2f65c31b526af4b_344_0.png)

你可能会想，我们为什么要重复这个特定的过程。毕竟，天气不会那么频繁地变化，尽管在某些日子可能看起来如此！前面的循环是所谓的测试 harness（或 driver）的示例——一个非常简单的程序，它围绕一个模块，以便我们可以直接输入一系列测试数据值。在许多情况下，模块的实现可能注定要放置在复杂程序深处，在那里很难彻底测试。通过将其单独封装在测试驱动程序中，我们可以完全控制其环境，并可以直接提供模块的输入并检查其输出，以确保其正确。一旦经过测试，代码可以移植到实际程序中的最终位置，在那里我们可以有信心它将正确工作。

7.21 哪个循环语句总是至少执行一次其循环体？（第 316–318 页）

7.22 将以下 While 循环转换为 Do-While 循环：（第 317 页）

```
int x = 1;
int y = 0;
while (x <= 10)
{
    y = x + y;
}
```

7.23 Do-While 循环的另一个名称是什么？（第 317 页）

## 7.3 For 语句

For 语句旨在简化计数器控制循环的编写。以下语句打印从 1 到 n 的整数：

```
for (count = 1; count <= n; count++)
cout << count << endl;
```

这个 For 语句的意思是“将循环控制变量 count 初始化为 1。当 count 小于或等于 n 时，执行输出语句并将 count 增加 1。在 count 增加到 n + 1 后停止循环。”

在 C++ 中，For 语句仅仅是 While 循环的紧凑表示法。事实上，编译器基本上将 For 语句翻译为等效的 While 循环，如下所示：

![](img/2f70687b46b1c97cd2f65c31b526af4b_345_0.png)

For 语句的语法模板如下所示：

ForStatement

```
for (InitStatement Expression1 ; Expression2 Statement)
```

Expression1 是 While 条件。InitStatement 可以是以下之一：空语句（仅一个分号）、声明语句（始终以分号结尾）或表达式语句（以分号结尾的表达式）。因此，Expression1 前面始终出现一个分号。（这个分号在语法模板中未显示，因为 InitStatement 始终以其自身的分号结尾。）

通常，For 语句的编写方式是 InitStatement 初始化循环控制变量，Expression2 递增或递减循环控制变量。以下是两个执行相同次数（50 次）的循环：

```
for (loopCount = 1; loopCount <= 50; loopCount++)
```

```
for (loopCount = 50; loopCount >= 1; loopCount--)
```

和 While 循环一样，Do-While 和 For 循环可以嵌套。例如，这个嵌套结构

```
for (lastNum = 1; lastNum <= 7; lastNum++)
{
    for (numToPrint = 1; numToPrint <= lastNum; numToPrint++)
        cout << numToPrint;
    cout << endl;
}
```

打印以下数字三角形：

![](img/2f70687b46b1c97cd2f65c31b526af4b_346_0.png)

虽然 For 语句主要用于实现计数器控制循环，但 C++ 允许你使用 For 语句编写任何 While 循环。要明智地使用 For 循环，你应该了解以下事实：

- 1. 在语法模板中，InitStatement 可以是空语句，Expression2 是可选的。如果省略 Expression2，则没有语句可供编译器在循环底部插入。因此，你可以将 While 循环

```
while (inputVal != 999)
cin >> inputVal;
```

写为等效的 For 循环

```
for ( ; inputVal != 999; )
cin >> inputVal;
```

