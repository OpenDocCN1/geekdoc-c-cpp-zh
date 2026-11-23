

## 3.2 多分支

> "请告诉我，我现在应该往哪边走？"
> "那很大程度上取决于你想去哪里，"猫说。
> LEWIS CARROLL, 《爱丽丝梦游仙境》

任何从若干备选操作中选择一个的编程结构都称为**分支机制**。`if-else` 语句在两个备选项之间进行选择。在本节中，我们将讨论在两个以上备选项中进行选择的方法。

### 嵌套语句

如你所见，`if-else` 语句和 `if` 语句内部包含更小的语句。迄今为止，我们已将复合语句和赋值语句等简单语句用作这些较小的子语句，但还有其他可能性。事实上，任何语句都可以作为 `if-else` 语句、`if` 语句、`while` 语句或 `do-while` 语句的一部分。图 3.3 对此进行了说明。该图中的语句有三层嵌套，如方框所示。两个嵌套语句嵌套在一个 `if-else` 语句中，而该 `if-else` 语句又嵌套在一个 `if` 语句中。

嵌套语句时，通常要对每一层嵌套子语句进行缩进。在图 3.3 中有三层嵌套，因此有三层缩进。两个嵌套语句缩进量相同，因为它们处于同一嵌套层级。本章后面你将看到一些特定情况，在这些情况下使用其他缩进模式是合理的，但除非有相反的规则，否则你应当如图 3.3 所示，对每一层嵌套进行缩进。

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_149_0.png)

### 编程提示 在嵌套语句中使用花括号

假设我们想要为赛车的车载计算机监控系统编写一个 `if-else` 语句。程序的这部分在燃油不足时警告驾驶员，但在油箱接近满时告诉驾驶员绕过进站。在所有其他情况下，程序不输出任何内容，以免分散驾驶员的注意力。我们设计了以下伪代码：

```
If the fuel gauge is below 3/4 full, then:
    Check whether the fuel gauge is below 1/4 full and issue a low fuel
    warning if it is.
    Otherwise (that is, if fuel gauge is over 3/4 full):
    Output a statement telling the driver not to stop.
```

如果我们不够小心，可能会按如下方式实现该伪代码：

```
if (fuel_gauge_reading < 0.75)
    if (fuel_gauge_reading < 0.25)
        cout << "Fuel very low. Caution!\n";
else
    cout << "Fuel over 3/4. Don't stop now!\n";
```

阅读文本以了解此处的问题所在。

此实现看起来没问题，确实是一个编译器会接受且运行时不会报错的正确 C++ 语句。然而，它并未实现该伪代码。请注意，该语句中有两个 `if` 但只有一个 `else`。编译器必须决定哪个 `if` 与这个 `else` 配对。我们已对这个嵌套语句进行了良好的缩进，以表明 `else` 应与第一个 `if` 配对，但编译器不关心缩进。对编译器而言，前面的嵌套语句与以下版本相同，两者仅在缩进方式上有所不同：

```
if (fuel_gauge_reading < 0.75)
    if (fuel_gauge_reading < 0.25)
        cout << "Fuel very low. Caution!\n";
else
    cout << "Fuel over 3/4. Don't stop now!\n";
```

不幸的是，编译器会采用第二种解释，将唯一的 `else` 与第二个 `if` 而非第一个 `if` 配对。这有时被称为悬垂 `else` 问题；图 3.4 中的程序对此进行了说明。

编译器总是将 `else` 与最近的前一个尚未与某个 `else` 配对的 `if` 配对。但是，不要试图在这个规则下工作。忽略这个规则！改变规则！你是老板！始终告诉编译器你希望它做什么，编译器就会按你的意愿执行。你如何告诉编译器你的意图？你使用花括号。嵌套语句中的花括号就像算术表达式中的括号。花括号告诉编译器

else 与 if 配对的规则

### 图 3.4 花括号的重要性

```
1 //Illustrates the importance of using braces in if-else statements.
2 #include <iostream>
3 using namespace std;
4 int main( )
5 {
6    double fuel_gauge_reading;
7 
8    cout << "Enter fuel gauge reading: ";
9    cin >> fuel_gauge_reading;
10    cout << "First with braces:\n";
11    if (fuel_gauge_reading < 0.75)
12    {
13       if (fuel_gauge_reading < 0.25)
14          cout << "Fuel very low. Caution!\n";
15    }
16    else
17    {
18       cout << "Fuel over 3/4. Don't stop now!\n";
19    }
20 
21    cout << "Now without braces:\n";
22    if (fuel_gauge_reading < 0.75)
23       if (fuel_gauge_reading < 0.25)
24          cout << "Fuel very low. Caution!\n";
25    else
26       cout << "Fuel over 3/4. Don't stop now!\n";
27    return 0;
28 }
```

这种缩进看起来不错，但并非计算机所遵循的。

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

此处不应有任何输出，多亏了花括号，确实没有输出。

不带花括号的版本输出不正确。

如何对内容进行分组，而不是将其留给默认约定来分组，而默认约定未必符合你的意图。为避免问题并使程序更易读，请在 if-else 语句的子语句周围放置花括号 { 和 }，就像我们在图 3.4 中的第一个 if-else 语句中所做的那样。

对于非常简单的子语句，例如单个赋值语句或单个 cout 语句，你可以安全地省略花括号。在图 3.4 中，以下子语句（在第一个 if-else 语句内）周围的花括号不是必需的：

```
cout << "Fuel over 3/4. Don't stop now!\n";
```

然而，即使在这些简单情况下，花括号有时也有助于可读性。一些程序员主张在 if-else 语句中即使对最简单的子语句也使用花括号，这正是我们在图 3.4 中的第一个 if-else 语句中所做的。

### 多分支 if-else 语句

if-else 语句是一个双向分支。它允许程序在两个可能的操作中选择一个。通常你会希望程序有三向或四向分支，以便在两个以上的备选操作中进行选择。你可以通过嵌套 if-else 语句来实现这种多分支。例如，假设你正在设计一个猜数字游戏程序，用户必须猜出某个数字的值。该数字可以存储在名为 number 的变量中，猜测值可以存储在名为 guess 的变量中。如果你希望在每次猜测后给出提示，可以设计以下伪代码：

```
Output "Too high." when guess > number.
Output "Too low." when guess < number.
Output "Correct!" when guess == number.
```

每当分支操作被描述为一组互斥条件及其对应操作时（如本例所示），都可以使用嵌套 if-else 语句来实现。例如，此伪代码转换为以下代码：

```
if (guess > number)
    cout << "Too high.";
else if (guess < number)
    cout << "Too low.";
else if (guess == number)
    cout << "Correct!";
```

此处使用的缩进模式与我们之前主张的略有不同。如果我们遵循缩进规则，会得到类似以下的内容：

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

> 使用之前的缩进模式，而非此模式。

这是那些罕见的情况之一，在这种情况下你不应遵循我们关于缩进嵌套语句的一般准则。原因在于，通过让所有 else 对齐，你也让所有条件/操作配对对齐，从而使程序的布局反映你的推理。另一个原因是，即使对于嵌套层级不太深的 if-else 语句，你也可能很快就会用完页面空间！

由于条件是互斥的，上述嵌套 if-else 语句中的最后一个 if 是多余的，可以省略，但有时最好将其作为注释包含，如下所示：

```
if (guess > number)
    cout << "Too high.";
else if (guess < number)
    cout << "Too low.";
else //(guess == number)
    cout << "Correct!";
```

即使条件不是互斥的，你也可以使用这种多重分支 if-else 语句。无论条件是否互斥，计算机都会按出现顺序求值条件，直到找到第一个为真的条件，然后执行与该条件对应的操作。如果没有条件为真，则不执行任何操作。如果语句以不带任何 if 的普通 else 结尾，则当所有条件都为假时执行最后一条语句。

### 多分支 if-else 语句

### 语法

```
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

