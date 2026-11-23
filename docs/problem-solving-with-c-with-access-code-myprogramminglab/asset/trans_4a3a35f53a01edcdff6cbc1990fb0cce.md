
## 显示 6.6 格式化输出（第 2 部分，共 2 部分）

```
//Uses iostream, fstream, and iomanip:
void make_neat(ifstream& messy_file, ofstream& neat_file,
               int number_after_decimalpoint, int field_width)
{
    neat_file.setf(ios::fixed);
    neat_file.setf(ios::showpoint);
    neat_file.setf(ios::showpos);
    neat_file.precision(number_after_decimalpoint);
    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.setf(ios::showpos);
    cout.precision(number_after_decimalpoint);
    double next;
    while (messy_file >> next)
    {
        cout << setw(field_width) << next << endl;
        neat_file << setw(field_width) << next << endl;
    }
}
```

```
rawdata.dat
(Not changed by program.)
10.37 -9.89897
2.313 -8.950 15.0
7.33333 92.8765
-1.237568432e2
```

```
neat.dat
(After program is run.)
+10.37000
-9.89897
+2.31300
-8.95000
+15.00000
+7.33333
+92.87650
-123.75684
```

```
Screen Output
+10.37000
-9.89897
+2.31300
-8.95000
+15.00000
+7.33333
+92.87650
-123.75684
End of program.
```

```
double next, sum = 0;
int count = 0;
while (in_stream >> next)
{
    sum = sum + next;
    count++;
}
The average is sum / count.
```

请注意，循环体与我们伪代码中的不完全相同。由于 `in_stream >> next` 现在位于布尔表达式中，它不再位于循环体内。

这个循环看起来可能有点奇怪，因为 `in_stream >> next` 既是从流 `in_stream` 输入一个数字的方式，也是 `while` 循环的控制布尔表达式。涉及提取运算符 `>>` 的表达式同时既是一个动作，也是一个布尔条件。² 它是一条从输入流中读取一个输入数字的指令，同时也是一个要么满足要么不满足的布尔表达式。如果还有另一个数字要输入，则会读取该数字且布尔表达式满足，因此循环体会再次执行。如果没有更多数字可读，则不会输入任何内容且布尔表达式不满足，因此循环结束。在本示例中，输入变量 `next` 的类型是 `double`，但这种检查文件结束的方法对其他数据类型（如 `int` 和 `char`）也同样适用。

## 关于命名空间的说明

我们一直试图将 `using` 指令局限于函数定义内部。这是一个值得称赞的目标，但现在我们遇到了一个问题——参数类型位于命名空间中的函数。在我们的直接示例中，我们需要位于命名空间 `std` 中的流类型名称。因此，我们需要在函数定义体之外放置一个 `using` 指令（或类似内容），以便 C++ 能够理解参数类型名称，例如 `ifstream`。最简单的修复方法是在文件开头（`include` 指令之后）放置一个 `using` 指令。我们在显示 6.6 中就是这样做的。

在文件开头放置一个 `using` 指令是解决我们问题的最简单方法，但许多专家不会认为这是最佳解决方案，因为它不允许使用具有相同名称的两个命名空间，而这正是命名空间的全部目的。目前我们

² 从技术上讲，布尔条件的工作方式如下：输入流类的运算符 `>>` 重载是通过与流关联的函数完成的。这个函数名为 `operator >>`。该运算符函数的返回值是一个输入流引用（`istream&` 或 `ifstream&`）。提供了一个函数，可自动将流引用转换为 `bool` 值。如果流能够提取数据，则结果值为 `true`，否则为 `false`。

只使用命名空间 std，因此没有问题。在第 12 章中，我们将教你另一种解决参数和命名空间问题的方法。这种其他方法将允许你使用任何类型的多个命名空间。

许多程序员倾向于将 using 指令放在程序文件的开头。例如，考虑以下 using 指令：

```
using namespace std;
```

本书中的许多程序并不将此 using 指令放在程序文件的开头。相反，此 using 指令被放在每个需要命名空间 std 的函数定义的开头（紧跟在左花括号之后）。显示 6.3 中展示了一个示例。显示 5.11 中展示了一个更好的示例。本书迄今出现的所有程序，以及随后几乎所有程序，如果只有一个针对命名空间 std 的 using 指令，并且该 using 指令紧跟在 include 指令之后（如显示 6.6 所示），其行为将完全相同。对于命名空间 std，可以安全地将 using 指令放在文件开头（在几乎所有情况下）。对于其他一些命名空间，单个 using 指令并不总是足够，但你在一段时间内不会遇到这些情况。

我们主张将 using 指令放在函数定义内部（或放在其他一些小代码单元内），以免干扰任何其他可能的 using 指令。这能训练你正确使用命名空间，为以后在编程生涯中编写更复杂的代码做好准备。与此同时，当遵循这条规则对我们正在讨论的其他问题造成过多负担时，我们自己有时也会违反这条规则。如果你正在上课，请遵循教师的要求。否则，你在放置 using 指令的位置上有一定的灵活性。

## 编程示例 清理文件格式

显示 6.6 中的程序从文件 rawdata.dat 获取输入，并以整洁的格式将其输出同时写入屏幕和文件 neat.dat。该程序将数字从文件 rawdata.dat 复制到文件 neat.dat，但它使用格式化指令以整洁的方式写入它们。数字以每行一个、字段宽度为 12 的方式写入，这意味着每个数字前面都有足够的空格，使得空格加上数字占据 12 个空格。数字以普通记数法写入；也就是说，它们不是以 e-记数法写入。每个数字都带有小数点后五位数字以及加号或减号。屏幕上的输出与写入文件 neat.dat 的输出相同，只是屏幕输出多了一行宣布程序即将结束。该程序使用一个名为 make_neat 的函数，该函数为输入文件流和输出文件流设有形式参数。

1 我们实际上使用了两个命名空间：命名空间 std 和一个称为全局命名空间的命名空间，后者是由不在任何其他命名空间中的所有名称组成的命名空间。但这个技术细节对我们现在来说不是大问题。

## 自我测试练习

- 19. 假设文件 list.dat 包含所示数据（并且假设这些行嵌入在带有适当 include 指令的完整正确程序中），执行以下行时会产生什么输出？

```
ifstream ins;
ins.open("list.dat");
int count = 0, next;
while (ins >> next)
{
    count++;
    cout << next << endl;
}
ins.close();
cout << count;
```

文件 list.dat 包含以下三个数字（仅此而已）

| 1 | 2 |
|---|---|
| 3 | |

- 20. 编写一个名为 to_screen 的 void 函数的定义。函数 to_screen 有一个名为 file_stream 的形式参数，类型为 ifstream。该函数的前置条件和后置条件如下：

```
//Precondition: The stream file_stream has been connected
//to a file with a call to the member function open. The
//file contains a list of integers (and nothing else).
//Postcondition: The numbers in the file connected to
//file_stream have been written to the screen one per line.
//(This function does not close the file.)
```

- 21.（本练习适用于学习过名为“文件名作为输入”的可选部分的读者。）假设你有以下字符串变量声明和输入语句：
