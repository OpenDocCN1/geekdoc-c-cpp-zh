
三层缩进。两条 cout 语句缩进量相同，因为它们处于相同的嵌套层级。本章后面你会看到一些特定情况，使用其他缩进模式是有意义的，但除非有相反的规则，否则你应该像显示 3.3 所示那样缩进每个嵌套层级。

## 编程提示 在嵌套语句中使用花括号

假设我们想要编写一个 if-else 语句，用于赛车车载计算机监控系统。程序的这一部分在燃油不足时警告驾驶员，但在油箱接近满时告诉驾驶员绕过进站。在所有其他情况下，程序不输出任何内容，以免分散驾驶员注意力。我们设计了以下伪代码：

```
If the fuel gauge is below 3/4 full, then:
   Check whether the fuel gauge is below 1/4 full and issue a low fuel warning if it is.
Otherwise (that is, if fuel gauge is over 3/4 full):
   Output a statement telling the driver not to stop.
```

如果我们不够小心，可能会按如下方式实现伪代码：

```
if (fuel_gauge_reading < 0.75)
   if (fuel_gauge_reading < 0.25)
      cout << "Fuel very low. Caution!\n";
else
   cout << "Fuel over 3/4. Don't stop now!\n";
```

这种实现看起来没问题，确实是编译器会接受且运行时不会出现错误消息的正确形成的 C++ 语句。然而，它并未实现伪代码。请注意，该语句中有两个 if 和只有一个 else。编译器必须决定哪个 if 与这个 else 配对。我们对这个嵌套语句进行了漂亮的缩进，以表明 else 应该与第一个 if 配对，但编译器不关心缩进。对编译器而言，前面的嵌套语句与以下版本相同，两者仅在缩进方式上有所不同：

```
if (fuel_gauge_reading < 0.75)
   if (fuel_gauge_reading < 0.25)
      cout << "Fuel very low. Caution!\n";
else
   cout << "Fuel over 3/4. Don't stop now!\n";
```

不幸的是，编译器会采用第二种解释，将唯一的 else 与第二个 if 而不是第一个 if 配对。这有时被称为悬空 else 问题；显示 3.4 中的程序对此进行了说明。

编译器总是将 else 与最近的前一个尚未与某个 else 配对的 if 配对。但是，不要试图在这个规则内工作。忽略

## 显示 3.4 花括号的重要性

```
//Illustrates the importance of using braces in if-else statements.
#include <iostream>
using namespace std;
int main( )
{
   double fuel_gauge_reading;
   cout << "Enter fuel gauge reading: ";
   cin >> fuel_gauge_reading;
   cout << "First with braces:\n";
   if (fuel_gauge_reading < 0.75)
      if (fuel_gauge_reading < 0.25)
         cout << "Fuel very low. Caution!\n";
      else
         cout << "Fuel over 3/4. Don't stop now!\n";
   else
   {
      cout << "Fuel over 3/4. Don't stop now!\n";
   }
   cout << "Now without braces:\n";
   if (fuel_gauge_reading < 0.75)
      if (fuel_gauge_reading < 0.25)
         cout << "Fuel very low. Caution!\n";
   else
      cout << "Fuel over 3/4. Don't stop now!\n";
   return 0;
}
```

这种缩进很好看，
但不是计算机所遵循的。

### 示例对话 1

```
Enter fuel gauge reading: 0.1
First with braces:
Fuel very low. Caution!
Now without braces:
Fuel very low. Caution!
```

在这种情况下，花括号没有区别，但请参见对话 2。

### 示例对话 2

```
Enter fuel gauge reading: 0.5
First with braces:
Now without braces:
Fuel over 3/4. Don't stop now!
```

这里不应该有任何输出，
多亏了花括号，确实没有输出。

没有花括号的版本产生错误输出。

该规则！改变规则！你是老板！始终告诉编译器你希望它做什么，编译器就会按你的意愿执行。你如何告诉编译器你的意图？你使用花括号。嵌套语句中的花括号就像算术表达式中的括号。花括号告诉编译器如何分组事物，而不是让它们根据默认约定进行分组，而默认约定可能符合你的意图，也可能不符合。为了避免问题并使程序更易于阅读，请在 if-else 语句中将语句放在花括号 { 和 } 内，就像我们在显示 3.4 中的第一个 if-else 语句中所做的那样。

else 与 if 配对的规则

对于非常简单的语句，例如单个赋值语句或单个 cout 语句，可以安全地省略花括号。在显示 3.4 中，以下语句（位于第一个 if-else 语句内）周围的花括号不是必需的：

```
cout << "Fuel over 3/4. Don't stop now!\n";
```

然而，即使在这些简单的情况下，花括号有时也有助于可读性。一些程序员主张在 if-else 语句中即使对最简单的语句也使用花括号，这正是我们在显示 3.4 中的第一个 if-else 语句中所做的。

## 多向 if-else 语句

if-else 语句是一个双向分支。它允许程序在两个可能的动作中选择一个。通常你会希望有三向或四向分支，以便程序可以在两个以上的备选动作中进行选择。你可以通过嵌套 if-else 语句来实现这种多向分支。例如，假设你正在设计一个猜数游戏程序，用户必须猜测某个变量的值。该数字可以存储在名为 number 的变量中，猜测值可以存储在名为 guess 的变量中。如果你希望在每次猜测后给出提示，你可以设计以下伪代码：

```
Output "Too high." when guess > number.
Output "Too low." when guess < number.
Output "Correct!" when guess == number.
```

每当分支动作被描述为一组互斥条件及其对应动作时，如本例所示，都可以使用嵌套 if-else 语句来实现。例如，此伪代码转换为以下代码：

```
if (guess > number)
    cout << "Too high.";
else if (guess < number)
    cout << "Too low.";
else if (guess == number)
    cout << "Correct!";
```

此处使用的缩进模式与我们之前倡导的略有不同。如果我们遵循缩进规则，会得到类似以下的内容：

```
if (guess > number)
    cout << "Too high.";
else
    if (guess < number)
        cout << "Too low.";
    else
        if (guess == number)
            cout << "Correct!";
```

这是那些罕见的情况之一，你不应遵循我们关于缩进嵌套语句的一般准则。原因是，通过对齐所有 `else`，你也对齐了所有条件/动作对，从而使程序布局反映你的推理。另一个原因是，即使对于嵌套层级不太深的 `if-else` 语句，你也会很快用完页面空间！

由于条件是互斥的，上述嵌套 `if-else` 语句中的最后一个 `if` 是多余的，可以省略，但有时最好将其包含在注释中，如下所示：

```
if (guess > number)
    cout << "Too high.";
else if (guess < number)
    cout << "Too low.";
else //(guess == number)
    cout << "Correct!";
```

即使条件不是互斥的，你也可以使用这种多向 `if-else` 语句形式。无论条件是否互斥，计算机都会按出现顺序求值条件，直到找到第一个为 `true` 的条件，然后执行与该条件对应的动作。如果没有条件为 `true`，则不执行任何动作。如果语句以不带任何 `if` 的普通 `else` 结尾，则当所有条件都为 `false` 时执行最后一条语句。

### 多向 if-else 语句

### 语法

```cpp
if (Boolean_Expression_1)
    Statement_1
else if (Boolean_Expression_2)
    Statement_2
    .
    .
    .
else if (Boolean_Expression_n)
    Statement_n
else
    Statement_For_All_Other_Possibilities
```
（续）
