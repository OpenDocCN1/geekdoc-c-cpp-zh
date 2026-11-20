

流函数 putback 允许你将由 get 函数从输入流中提取的最后一个字符放回输入流。流函数 peek 查看输入流并告诉你下一个字符是什么，而不将其从输入流中移除。通过使用这些函数，在确定下一个输入是数字后，你可以将其读取为数字。你不必将数字的各位数字作为字符读取，然后将这些字符转换为该数字。

使用函数 putback 的语法是：

```
istreamVar.putback(ch);
```

这里，istreamVar 是一个输入流变量，例如 cin，而 ch 是一个 char 变量。

peek 函数从输入流中返回下一个字符，但不将该字符从该流中移除。换句话说，函数 peek 查看输入流并检查下一个输入字符的身份。此外，在检查输入流中的下一个输入字符后，它可以将此字符存储在指定的内存位置中，而不将其从输入流中移除。也就是说，当你使用 peek 函数时，下一个输入字符保持不变，即使你知道它是什么。

使用函数 peek 的语法是：

```
ch = istreamVar.peek();
```

这里，istreamVar 是一个输入流变量，例如 cin，而 ch 是一个 char 变量。

注意函数 peek 的使用方式。首先，函数 peek 用于赋值语句中。它不是像 get、ignore 和 putback 这样的独立语句。其次，函数 peek 具有空括号。在你熟悉使用函数并学习如何编写函数之前，请密切关注如何使用预定义函数。

以下示例说明如何使用 peek 和 putback 函数。

## 示例 3-7

```
//Functions peek and putback
#include <iostream>
using namespace std;
int main()
{
    char ch;
    cout << "Line 1: Enter a string: "; //Line 1
    cin.get(ch); //Line 2
    cout << endl; //Line 3
    cout << "Line 4: After first cin.get(ch); "
         << "ch = " << ch << endl;       //Line 4

    cin.get(ch);                         //Line 5
    cout << "Line 6: After second cin.get(ch); "
         << "ch = " << ch << endl;       //Line 6

    cin.putback(ch);                     //Line 7
    cin.get(ch);                         //Line 8
    cout << "Line 9: After putback and then "
         << "cin.get(ch); ch = " << ch << endl; //Line 9

    ch = cin.peek();                     //Line 10
    cout << "Line 11: After cin.peek(); ch = "
         << ch << endl;                  //Line 11

    cin.get(ch);                         //Line 12
    cout << "Line 13: After cin.get(ch); ch = "
         << ch << endl;                  //Line 13

} return 0;
```

示例运行：在此示例运行中，用户输入被高亮显示。

```
Line 1: Enter a string: abcd
Line 4: After first cin.get(ch); ch = a
Line 6: After second cin.get(ch); ch = b
Line 9: After putback and then cin.get(ch); ch = b
Line 11: After cin.peek(); ch = c
Line 13: After cin.get(ch); ch = c
```

用户输入 abcd，使你能够看到前面程序中函数 get、putback 和 peek 的效果。第 1 行的语句提示用户输入一个字符串。在第 2 行，语句 cin.get(ch); 从输入流中提取第一个字符并将其存储在变量 ch 中。因此，在第 2 行执行后，ch 的值为 'a'。

第 4 行的 cout 语句输出 ch 的值。第 5 行的语句 cin.get(ch); 从输入流中提取下一个字符（即 'b'）并将其存储在 ch 中。此时，ch 的值为 'b'。

第 6 行的 cout 语句输出 ch 的值。第 7 行的语句 cin.putback(ch); 将 get 函数之前提取的字符（即 'b'）放回输入流。因此，接下来从输入流中提取的字符是 'b'。

第 8 行的语句 cin.get(ch); 从输入流中提取下一个字符（仍然是 'b'）并将其存储在 ch 中。现在 ch 的值为 'b'。第 9 行的 cout 语句将 ch 的值输出为 'b'。

在第 10 行，语句 ch = cin.peek(); 检查输入流中的下一个字符（即 'c'）并将其存储在 ch 中。现在 ch 的值为 'c'。第 11 行的 cout 语句输出 ch 的值。第 12 行的语句 cin.get(ch) 从输入流中提取下一个字符并将其存储在 ch 中。第 13 行的 cout 语句输出 ch 的值，它仍然是 'c'。

请注意，第 10 行的语句 ch = cin.peek(); 并未从输入流中移除字符 'c'；它只是查看了输入流。第 11 行和第 13 行的输出演示了这一功能。

## I/O 流变量与 I/O 函数之间的点表示法：一项注意事项

在前面的章节中，你学习了如何操作输入流以将数据读入程序。你还学习了如何使用函数 get、ignore、peek 和 putback。重要的是，你必须严格按照所示方式使用这些函数。例如，要使用 get 函数，你使用了诸如以下的语句：

```
cin.get(ch);
```

省略点号——即变量 cin 和函数名 get 之间的句点——会导致语法错误。例如，在语句中：

```
cin.get (ch);
```

cin 和 get 是由点分隔的两个独立标识符。在语句中：

```
cinget(ch);
```

cinget 变成一个新标识符。如果在程序中使用 cinget(ch);，编译器将尝试解析一个未声明的标识符，从而生成错误。同样，缺少括号（例如 cin.getch）会导致语法错误。另外，请记住，必须将输入函数与输入流变量一起使用。如果尝试单独使用任何输入函数——即没有输入流变量——编译器可能会生成诸如“未声明标识符”之类的错误消息。例如，语句 get(ch); 可能导致语法错误。

如你所见，多个函数与 istream 变量相关联，各自执行特定工作。请回顾，函数 get、ignore 等等是数据类型 istream 的成员。这种点表示法中，点将输入流变量名与成员（或函数）名分开。事实上，在 C++ 中，点是一个称为成员访问运算符的运算符。

> 注意 C++ 为数据类型 istream 和 ostream 有特殊名称。数据类型 istream 和 ostream 称为类。变量 cin 和 cout 也有特殊名称，称为对象。因此，cin 被称为 istream 对象，cout 被称为 ostream 对象。事实上，流变量被称为流对象。你将在本书后面的第 11 章中学习这些概念。

## 输入失败

程序执行期间可能出现许多问题。一个语法正确的程序可能会产生错误结果。例如，假设兼职员工的工资单是使用以下公式计算的：

```
wages = payRate * hoursWorked;
```

如果你不小心将 * 输入为 +，计算出的工资将是错误的，即使包含 + 的语句在语法上是正确的。

尝试读取无效数据又会怎样？例如，如果你试图将一个字母输入到 int 变量中，会发生什么？如果输入数据与相应变量不匹配，程序就会出问题。例如，尝试将字母读入 int 或 double 变量会导致输入失败。请考虑以下语句：

```
int a, b, c;
double x;
```

如果输入是：

W 54

那么语句：

```
cin >> a >> b;
```

会导致输入失败，因为你试图将字符 'W' 输入到 int 变量 a 中。如果输入是：

35 67.93 48

那么语句：

```
cin >> a >> x >> b;
```

会将 35 存储在 a 中，67.93 存储在 x 中，48 存储在 b 中。

现在考虑使用前面的输入（即包含三个值的输入）的以下读取语句：

```
cin >> a >> b >> c;
```

该语句将 35 存储在 a 中，67 存储在 b 中。读取在 .（小数点）处停止。因为下一个变量 c 的数据类型是 int，计算机试图将 . 读入 c，这是一个错误。输入流随后进入称为失败状态的状态。

当输入流进入失败状态时，实际会发生什么？一旦输入流进入失败状态，所有使用该流的后续 I/O 语句都将被忽略。幸运的是，程序会悄悄继续使用变量中存储的任何值执行，并产生错误结果。示例 3-8 中的程序说明了输入失败。该程序在你的系统上可能产生不同的结果。

