

## DISPLAY 3.12 for 语句

```
//Illustrates a for loop.
#include <iostream>
using namespace std;
int main( )
{
    int sum = 0;
    for (int n = 1; n <= 10; n++) //Note that the variable n is a local
        sum = sum + n; //variable of the body of the for loop!
    cout << "The sum of the numbers 1 to 10 is "
         << sum << endl;
    return 0;
}
```

### 输出

1 到 10 的数字之和是 55

## DISPLAY 3.13 多语句主体的 for 循环

### 语法

```
for (Initialization_Action; Boolean_Expression; Update_Action)
{
    Statement_1
    Statement_2
    .
    .
    .
    Statement_Last
}
```

### 示例

```
for (int number = 100; number >= 0; number--)
{
    cout << number
         << " bottles of beer on the shelf.\n";
    if (number > 0)
        cout << "Take one down and pass it around.\n";
}
```

循环体可以是任何语句。特别是，循环体可以是复合语句。这使我们可以在 `for` 循环的循环体中放置多条语句，如显示 3.13 所示。

至此，你已经看到在每次循环迭代后将循环控制变量增加 1 的 `for` 循环，也看到在每次循环迭代后将循环控制变量减少 1 的 `for` 循环。变量更新还有更多可能的方式。变量可以增加或减少 2、3 或任何数字。如果变量是 `double` 类型，它可以按小数量增加或减少。下面所有都是合法的 `for` 循环：

更多可能的更新操作

```
int n;
for (n = 1; n <= 10; n = n + 2)
    cout << "n is now equal to " << n << endl;

for (n = 0; n > -100; n = n - 7)
    cout << "n is now equal to " << n << endl;

for (double size = 0.75; size <= 5; size = size + 0.05)
    cout << "size is now equal to " << size << endl;
```

更新甚至不必是加法或减法。此外，初始化不必只是将变量设置为常量。你可以随心所欲地以几乎任何方式初始化和更改循环控制变量。例如，下面演示了启动 `for` 循环的另一种方式：

```
for (double x = pow(y, 3.0); x > 2.0; x = sqrt(x))
    cout << "x is now equal to " << x << endl;
```

## 陷阱 for 语句中的多余分号

不要在 `for` 循环开始处的右括号后放置分号。为了了解可能发生的情况，请考虑以下 `for` 循环：

```
for (int count = 1; count <= 10; count++);
    cout << "Hello!\n";
```

如果你没有注意到多余的分号，你可能会期望这个 `for` 循环在屏幕上输出十次 Hello!。如果你注意到了分号，你可能会期望编译器发出错误消息。这两种情况都不会发生。如果你将这个 `for` 循环嵌入到完整程序中，编译器不会报错。如果你运行程序，只会输出一次 Hello!，而不是十次 Hello!。发生了什么？要回答这个问题，我们需要一些背景知识。

在 C++ 中创建语句的一种方法是在某物后面放置分号。如果你在 x++ 后面放置分号，你将表达式

```
x++
```

转换为语句

```
x++;
```

如果你在什么都没有的东西后面放置分号，你仍然创建了一个语句。因此，分号本身是一个语句，称为**空语句**或**空语句**。空语句不执行任何操作，但它仍然是一个语句。因此，下面是一个完整且合法的 `for` 循环，其循环体是空语句：

```
for (int count = 1; count < 10; count++);
```

这个 for 循环确实会迭代十次，但由于循环体是空语句，迭代循环体时什么都不会发生。这个循环什么都不做，而且它什么都不做十次！

现在让我们回过头来考虑标记为 `Problem semicolon` 的 `for` 循环代码。由于多余的分号，该代码以一个具有空循环体的 `for` 循环开始，正如我们刚才讨论的，这个 `for` 循环什么都不做。`for` 循环完成后，将执行以下 `cout` 语句，并在屏幕上输出一次 `Hello!`：

```
cout << "Hello!\n";
```

你最终会看到空循环体 `for` 循环的一些用途，但在这个阶段，这样的 `for` 循环很可能只是一个粗心的错误。

## 使用哪种循环

在设计循环时，最好将使用哪种 C++ 循环语句的选择推迟到设计过程的最后。首先使用伪代码设计循环，然后将伪代码翻译成 C++ 代码。到那时，决定使用哪种类型的 C++ 循环语句将很容易。

如果循环涉及使用每次循环都以相同量变化的变量进行数值计算，请使用 `for` 循环。事实上，每当你有一个用于数值计算的循环时，都应该考虑使用 `for` 循环。它并不总是合适，但对于数值计算，它通常是最清晰、最容易使用的循环。

在大多数其他情况下，你应该使用 `while` 循环或 `do-while` 循环；决定使用这两者之一相当容易。如果你想坚持循环体至少执行一次，可以使用 `do-while` 循环。如果存在不应执行循环体的情况，则必须使用 `while` 循环。需要 `while` 循环的常见情况是在可能根本没有数据时读取输入。例如，如果程序读取一份考试成绩列表，可能存在学生没有参加任何考试的情况，因此输入循环可能面临空列表。这需要使用 `while` 循环。

## 自测练习

25. 以下代码（嵌入完整程序时）的输出是什么？

```
for (int count = 1; count < 5; count++)
    cout << (2 * count) << " ";
```

26. 以下代码（嵌入完整程序时）的输出是什么？

```
for (int n = 10; n > 0; n = n - 2)
{
    cout << "Hello ";
    cout << n << endl;
}
```

27. 以下代码（嵌入完整程序时）的输出是什么？

```
for (double sample = 2; sample > 0; sample = sample - 0.5)
    cout << sample << " ";
```

28. 对于以下每种情况，说明哪种循环类型（while、do-while 或 for）效果最好：

- a. 对一个级数求和，例如 1/2 + 1/3 + 1/4 + 1/5 + ... + 1/10。
- b. 读取一名学生的考试成绩列表。
- c. 读取部门员工请病假的天数。
- d. 测试一个函数，查看它对不同参数值的表现。

29. 将以下循环重写为 for 循环。

- a. 
```
int i = 1;
while (i <= 10)
{
    if (i < 5 && i != 2)
        cout << "X";
    i++;
}
```

- b. 
```
int i = 1;
while (i <= 10)
{
    cout << 'X';
    i = i + 3;
}
```

- c. 
```
long m = 100;
do
{
    cout << 'X';
    m = m + 100;
} while (m < 1000);
```

30. 这个循环的输出是什么？找出 n 的值与变量 log 的值之间的联系。

```
int n = 1024;
int log = 0;
for (int i = 1; i < n; i = i * 2)
    log++;
cout << n << " " << log << endl;
```

31. 这个循环的输出是什么？对代码进行评论。

```
int n = 1024;
int log = 0;
for (int i = 1; i < n; i = i * 2);
    log++;
cout << n << " " << log << endl;
```

32. 这个循环的输出是什么？对代码进行评论。

```
int n = 1024;
int log = 0;
for (int i = 0; i < n; i = i * 2)
    log++;
cout << n << " " << log << endl;
```

## 陷阱 未初始化的变量和无限循环

当我们在第 2 章中首次介绍简单的 while 和 do-while 循环时，我们警告过你与循环相关的两个陷阱。我们说，你应该确保所有在循环中需要有值的变量在循环执行前都已初始化（即赋予一个值）。抽象地说这似乎显而易见，但在实践中，很容易因为过于关注设计循环而忘记在循环前初始化变量。我们还说，你应该小心避免无限循环。这两项警告同样适用于 for 循环。

