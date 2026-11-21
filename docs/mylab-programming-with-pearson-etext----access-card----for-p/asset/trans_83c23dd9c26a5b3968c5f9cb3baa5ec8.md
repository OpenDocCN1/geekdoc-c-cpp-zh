

这种替代形式仅适用于函数声明。函数头必须始终列出形式参数名。

### 陷阱 参数顺序错误

当调用函数时，计算机用第一个实参替换第一个形式参数，用第二个实参替换第二个形式参数，依此类推。它不会检查合理性。如果你在函数调用中搞混了实参的顺序，程序将不会按你想要的方式运行。为了了解可能出什么问题，请参考显示4.5中的程序。编写该程序的程序员在调用函数grade时粗心地颠倒了实参的顺序。函数调用本应是

```
letter_grade = grade(score, need_to_pass);
```

这是程序中唯一的错误。然而，一些可怜的学生正是因为这个粗心的错误而被错误地判定不及格。函数grade非常简单，你可能会期望程序员在测试程序时发现这个错误。然而，如果grade是一个更复杂的函数，这个错误很容易被忽略。

如果实参的类型与形式参数不匹配，编译器可能会给你一个警告消息。不幸的是，并非所有编译器都会给出此类警告消息。此外，在像

### 显示4.5 实参顺序错误（第1部分，共2部分）

```
//Determines user's grade. Grades are Pass or Fail.
#include <iostream>
using namespace std;

char grade(int received_par, int min_score_par);
//Returns 'P' for passing, if received_par is
//min_score or higher. Otherwise returns 'F' for failing.

int main( )
{
    int score, need_to_pass;
    char letter_grade;

    cout << "Enter your score"
    << " and the minimum needed to pass:\n";
    cin >> score >> need_to_pass;

    letter_grade = grade(need_to_pass, score);
}
```

### 显示4.5 实参顺序错误（第2部分，共2部分）

```
20    cout << "You received a score of " << score << endl
21    << "Minimum to pass is " << need_to_pass << endl;
22
23    if (letter_grade == 'P') {
24        cout << "You Passed. Congratulations!\n";
25    } else
26        cout << "Sorry. You failed.\n";
27
28    cout << letter_grade
29    << " will be entered in your record.\n";
30
31    return 0;
32 }
33
34 char grade(int received_par, int min_score_par)
35 {
36    if (received_par >= min_score_par)
37        return 'P';
38    else
39        return 'F';
40 }
```

### 示例对话

```
Enter your score and the minimum needed to pass:
98 60
You received a score of 98
Minimum to pass is 60
Sorry. You failed.
F will be entered in your record.
```

在显示4.5中，没有编译器会抱怨实参的顺序，因为无论实参的顺序如何，函数实参类型都会与形式参数类型匹配。

### 函数定义-语法摘要

函数声明通常放在程序主体之前，函数定义通常放在程序主体之后（或者，如我们将在本书后面看到的，在单独的文件中）。显示4.6总结了函数声明和定义的语法。实际上，比该显示所指示的要自由一些。函数定义中的声明和可执行语句可以交错，如

![](img/5a11fc34633840a56950175c34ea4b9c_231_0.png)

只要每个变量在使用前声明即可。关于在函数定义中交错声明和可执行语句的规则，与程序主体中的规则相同。但是，除非你有理由这样做，否则最好先放置声明，如显示4.6所示。

由于函数在执行return语句之前不会返回值，因此函数必须在函数体中包含一个或多个return语句。函数定义可以包含多个return语句。例如，代码体可能包含一个if-else语句，if-else语句的每个分支可能包含不同的return语句，如显示4.5所示。

函数定义中任何合理的空格和换行模式都会被编译器接受。但是，你应该对函数定义使用与程序主体相同的缩进和布局规则。特别是，请注意我们在函数定义和显示4.6中花括号{}的位置。标记函数体结束的左花括号和右花括号各自单独占一行。这将函数体分隔开来。

### 关于函数定义位置的更多内容

我们已经讨论了函数定义和函数声明通常放置的位置。在正常情况下，这些是函数声明和函数定义的最佳位置。但是，编译器会接受函数定义和函数声明位于某些其他位置的程序。规则的更精确表述如下：

### 显示4.6 返回值的函数语法

```
Function Declaration
Type_Returned Function_Name(Parameter_List);
Function_Declaration_Comment

Function Definition
Type_Returned Function_Name(Parameter_List)
{
 Declaration_1
 Declaration_2
 ...
 Declaration_Last
 Executable_Statement_1
 Executable_Statement_2
 ...
 Executable_Statement_Last
}
```

每个函数调用之前必须有该函数的函数声明或函数定义。例如，如果你将所有函数定义都放在程序主体之前，那么你就不会包含任何函数声明。了解这一更一般性的规则将帮助你理解在其他一些书中看到的C++程序，但你应该遵循本书中程序的示例。我们使用的样式为学习如何构建自己的函数库奠定了基础，这是大多数C++程序员使用的样式。

### 编程提示 在分支语句中使用函数调用

switch语句和多路if-else语句允许你在每个分支中放置几个不同的语句。但是，这样做会使switch语句或if-else语句难以阅读。请查看显示3.7中的switch语句。选择1、2和3的每个分支都可以是一个单独的函数调用。这使得switch语句的布局和程序的整体结构清晰明了。如果我们将每个分支的所有代码都放在switch语句中，而不是放在函数定义中，那么switch语句将变成一片难以理解的C++语句海洋。事实上，switch语句甚至无法在一屏上显示。

### 自测练习

- 5. 以下程序产生的输出是什么？

```
#include <iostream>
using namespace std;
char mystery(int first_par, int second_par);
int main()
{
    cout << mystery(10, 9) << "ow\n";
    return 0;
}

char mystery(int first_par, int second_par)
{
    if (first_par >= second_par)
        return 'W';
    else
        return 'H';
}
```

- 6. 编写一个函数声明和一个函数定义，该函数接受三个参数，均为int类型，并返回其三个参数的和。

- 7. 编写一个函数声明和一个函数定义，该函数接受一个int类型的参数和一个double类型的参数，并返回一个double类型的值，该值为两个参数的平均值。

- 8. 编写一个函数声明和一个函数定义，该函数接受一个double类型的参数。如果其参数为正，则函数返回字符值'P'；如果其参数为零或负，则返回'N'。

- 9. 仔细描述按值调用参数机制。

- 10. 列出使用预定义（即库）函数和用户定义函数的相似之处和不同之处。

- 11. 编写一个名为in_order的函数定义，该函数接受三个int类型的参数。如果三个参数按升序排列，则函数返回true；否则返回false。例如，in_order(1, 2, 3)和in_order(1, 2, 2)都返回true，而in_order(1, 3, 2)返回false。

- 12. 编写一个名为even的函数定义，该函数接受一个int类型的参数并返回一个bool值。如果其唯一参数是偶数，则函数返回true；否则返回false。

- 13. 编写一个名为is_digit的函数定义，该函数接受一个char类型的参数并返回一个bool值。如果参数是十进制数字，则函数返回true；否则返回false。

- 14. 编写一个名为is_root_of的函数定义，该函数接受两个int类型的参数并返回一个bool值。如果第一个参数是第二个参数的平方根，则函数返回true；否则返回false。

## 4.4 过程抽象

> 原因隐藏，但结果广为人知。
> 奥维德，《变形记》第四卷

### 黑盒类比

使用程序的人不需要知道程序是如何编码的细节。想象一下，如果你不得不

