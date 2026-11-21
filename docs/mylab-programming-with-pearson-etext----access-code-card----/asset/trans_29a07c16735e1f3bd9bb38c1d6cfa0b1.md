

```
int grade; // grade entered by user

cout << "Enter the letter grades." << endl
<< "Enter the EOF character to end input." << endl;

// loop until user types end-of-file key sequence
while ( ( grade = cin.get() ) != EOF )
{
// determine which grade was entered
switch ( grade ) // switch statement nested in while
{
case 'A': // grade was uppercase A
case 'a': // or lowercase a
++aCount; // increment aCount
break; // necessary to exit switch

case 'B': // grade was uppercase B
case 'b': // or lowercase b
++bCount; // increment bCount
break; // exit switch

case 'C': // grade was uppercase C
case 'c': // or lowercase c
++cCount; // increment cCount
break; // exit switch

case 'D': // grade was uppercase D
case 'd': // or lowercase d
++dCount; // increment dCount
break; // exit switch

case 'F': // grade was uppercase F
case 'f': // or lowercase f
++fCount; // increment fCount
break; // exit switch

case ' ': // ignore newlines,
case '\t': // tabs,
case '\n': // and spaces in input
break; // exit switch

default: // catch all other characters
cout << "Incorrect letter grade entered."
<< " Enter a new grade." << endl;
break; // optional; will exit switch anyway
} // end switch
} // end while
} // end function inputGrades

// display a report based on the grades entered by user
void GradeBook::displayGradeReport() const
{
```

图 5.10 | GradeBook 类使用 switch 语句统计字母成绩。（第 2 部分，共 3 部分。）

```
103 // output summary of results
104 cout << "\n\nNumber of students who received each letter grade:"
105 << "\nA: " << aCount // display number of A grades
106 << "\nB: " << bCount // display number of B grades
107 << "\nC: " << cCount // display number of C grades
108 << "\nD: " << dCount // display number of D grades
109 << "\nF: " << fCount // display number of F grades
110 << endl;
111 } // end function displayGradeReport
```

图 5.10 | GradeBook 类使用 switch 语句统计字母成绩。（第 3 部分，共 3 部分。）

## 读取字符输入

用户在成员函数 inputGrades（第 49–98 行）中输入课程的字母成绩。在 while 标题中，第 57 行，带括号的赋值 (grade = cin.get()) 首先执行。cin.get() 函数从键盘读取一个字符，并将该字符存储在整数变量 grade（在第 51 行声明）中。通常，字符存储在类型为 char 的变量中；但是，字符可以存储在任何整数数据类型中，因为类型 short、int、long 和 long long 保证至少和类型 char 一样大。因此，我们可以根据用途将字符视为整数或字符。例如，语句

```
cout << "The character '" << 'a' << "' has the value "
<< static_cast<int>('a') << endl;
```

打印字符 a 及其整数值，如下所示：

```
The character 'a' has the value 97
```

整数 97 是字符在计算机中的数值表示。附录 B 显示了 ASCII（美国信息交换标准代码）字符集中的字符及其十进制等效值。通常，赋值语句的值是赋给 = 左侧变量的值。因此，赋值表达式 grade = cin.get() 的值与 cin.get() 返回的值相同，并赋给变量 grade。赋值表达式具有值这一事实可用于将同一值赋给多个变量。例如，

```
a = b = c = 0;
```

首先求值 c = 0（因为 = 运算符从右到左结合）。然后，变量 b 被赋予 c = 0 的值，即 0。然后，a 被赋予 b = (c = 0) 的值（也是 0）。在程序中，grade = cin.get() 的值与 EOF 的值进行比较（EOF 是一个缩写，代表“文件结束”）。我们使用 EOF（通常值为 –1）作为哨兵值。但是，你不会输入值 -1，也不会输入字母 EOF 作为哨兵值。相反，你输入一个系统相关的按键组合，表示“文件结束”，以指示没有更多数据要输入。EOF 是一个通过 <iostream> 头文件包含到程序中的符号整数常量。如果赋给 grade 的值等于 EOF，while 循环（第 57–97 行）终止。我们选择将输入到此程序中的字符表示为 int，因为 EOF 的类型是 int。

## 输入 EOF 指示符

在 OS X/Linux/UNIX 系统及其他许多系统上，通过输入来输入文件结束：

```
<Ctrl> d
```

单独占一行。此表示法意味着按住 Ctrl 键，然后按 d 键。在其他系统（如 Microsoft Windows）上，可以通过输入来输入文件结束：

```
<Ctrl> z
```

> [注意：在某些情况下，必须在上述按键序列后按 Enter 键。此外，字符 ^Z 有时会出现在屏幕上以表示文件结束，如图 5.11 所示。]

![](img/0310f3cd20c160f0738f75124d000f05_209_0.png)

![](img/0310f3cd20c160f0738f75124d000f05_209_1.png)

在本程序中，用户在键盘上输入成绩。当用户按 Enter（或 Return）键时，字符由 cin.get() 函数一次读取一个。如果输入的字符不是文件结束，控制流将进入 switch 语句（图 5.10，第 60–96 行），该语句递增相应的字母成绩计数器。

## switch 语句详情

switch 语句由一系列 case 标签和一个可选的 default 情况组成。在本示例中，这些用于根据成绩确定递增哪个计数器。当控制流到达 switch 时，程序求取关键字 switch 后面括号中的表达式（即 grade）（第 60 行）。这称为控制表达式。switch 语句将控制表达式的值与每个 case 标签进行比较。假设用户将字母 C 作为成绩输入。程序将 C 与 switch 中的每个 case 进行比较。如果发生匹配（第 72 行的 case 'C':），程序执行该 case 的语句。对于字母 C，第 74 行将 countC 递增 1。break 语句（第 75 行）导致程序控制继续执行 switch 后的第一条语句——在本程序中，控制转移到第 97 行。这一行标志着输入成绩的 while 循环体（第 57–97 行）的结束，因此控制流转到 while 的条件（第 57 行）以确定循环是否应继续执行。

我们的 switch 中的 case 显式测试字母 A、B、C、D 和 F 的小写和大写版本。请注意第 62–63 行测试值 'A' 和 'a' 的 case（两者都表示成绩 A）。连续列出没有语句之间的 case 使得这些 case 可以执行同一组语句——当控制表达式求值为 'A' 或 'a' 时，将执行第 64–65 行的语句。每个 case 可以有多条语句。switch 选择语句不要求在每个 case 中对多条语句加上花括号。

没有 break 语句时，每次在 switch 中发生匹配时，该 case *和* 后续 case 的语句将执行，直到遇到 break 语句或 switch 结束。此功能非常适合编写简洁的程序来显示递归歌曲《圣诞十二日》（"The Twelve Days of Christmas"）（练习 5.28）。

> **常见编程错误 5.6**  
> 在 switch 语句中需要 break 语句时忘记编写是一个逻辑错误。

> **常见编程错误 5.7**  
> 在 switch 语句中省略单词 case 与所测试整数值之间的空格（例如，编写 case3: 而不是 case 3:）是一个逻辑错误。当控制表达式的值为 3 时，switch 语句不会执行相应的操作。

### 提供 default 情况

如果控制表达式的值与某个 case 标签不匹配，则执行 default 情况（第 92–95 行）。在本示例中，我们使用 default 情况来处理所有既不是有效成绩也不是换行符、制表符或空格字符的控制表达式值。如果没有匹配，则执行 default 情况，第 93–94 行打印一条错误消息，指示输入了错误的字母成绩。如果在不包含 default 情况的 switch 语句中没有发生匹配，程序控制将继续执行 switch 后的第一条语句。

> **错误预防提示 5.3**  
> 在 switch 语句中提供一个 default 情况。在没有 default 情况的 switch 语句中未显式测试的 case 将被忽略。包含 default 情况可让你关注处理异常情况的必要性。有些情况不需要默认处理。尽管 switch 语句中的 case 子句和 default 情况子句可以按任何顺序出现，但通常的做法是将 default 子句放在最后。

> **良好编程实践 5.4**  
> switch 语句中的最后一个 case 不需要 break 语句。尽管如此，为清晰起见并与其他 case 保持对称，请包含此 break。

### 忽略输入中的换行符、制表符和空格字符

图 5.10 的 switch 语句中第 87–90 行导致程序跳过换行符、制表符和空格字符。一次读取一个字符可能会引起问题。为了让程序读取字符，我们必须通过按 Enter 键将它们发送到计算机。这会在我们希望处理的字符之后在输入中放置一个换行符。通常，必须对这个换行符进行特殊处理。通过在我们的 switch 语句中包含这些 case，我们防止每次在输入中遇到换行符、制表符或空格时都打印 default 情况中的错误消息。

### 测试 GradeBook 类

图 5.11 创建一个 GradeBook 对象（第 8 行）。第 10 行调用其 displayMessage 成员函数以向用户输出欢迎消息。第 11 行调用成员函数 inputGrades 以从用户读取一组成绩并跟踪有多少学生获得了每个成绩。图 5.11 的输出窗口显示一条显示在中的错误消息

