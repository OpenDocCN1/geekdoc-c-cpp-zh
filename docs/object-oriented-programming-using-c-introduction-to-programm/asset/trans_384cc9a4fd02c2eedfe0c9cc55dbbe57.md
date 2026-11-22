

```cpp
#include<iostream>
#include<string>
using namespace std;
void formLetter()
{
    cout << " Thank you for your interest in our " <<
    "vacation resort. " << endl <<
    "Enclosed is a color brochure featuring our " <<
    "beautiful time- " << endl <<
    "share units. I will be in contact in a few " <<
    "days to see " << endl <<
    "whether you have any questions." << endl;
}
int main()
{
    string lastName, salesRep;
    cout << "Enter name of family ";
    cin >> lastName;
    cout << "Enter name of sales representative ";
    cin >> salesRep;
    cout << endl << "Dear " << lastName <<
    " Family: " << endl;
    formLetter();
    cout << "Sincerely, " << endl << salesRep << endl;
    return 0;
}
```

![](img/931ae0131a3043a96531f0f62c6ccd8c_250_0.png)

图 6-5 图 6-4 中程序的典型执行

在图 6-4 中，请注意函数 formLetter() 完全位于 main() 之外；其最终右花括号出现在 main() 标题开始之前。当此程序执行时，main() 开始，系统提示用户输入姓氏和销售代表的姓名，然后显示给家庭的称呼语。然后，在阴影语句处，调用 formLetter() 函数。程序控制权转移到该函数，该函数执行构成大部分表格信件的长 cout 语句。在 formLetter() 函数的右花括号之后，控制权返回到 main() 函数，其中显示“Sincerely,”和销售代表的姓名。

请注意在图 6-4 中，formLetter() 函数位于 #include 和 using 语句之后。如果将函数放在这些语句之前，cout 和 endl 将无法被识别，编译器将发出错误消息。

## 将函数作为同一文件的一部分放在 main() 之后

您可以选择将子函数放在与 main() 函数相同的文件中，位于 main() 结束之后。图 6-6 显示了一个包含名为 formLetter() 的函数和使用它的 main() 函数的文件。formLetter() 函数与图 6-4 中的函数相同，main() 函数仅通过添加阴影语句而有所不同。图 6-6 中程序的输出与图 6-4 中程序的输出相同。

```cpp
#include<iostream>
#include<string>
using namespace std;
int main()
{
    void formLetter();
    string lastName, salesRep;
    cout << "Enter name of family: ";
    cin >> lastName;
    cout << "Enter name of sales representative : ";
    cin >> salesRep;
    cout << endl << "Dear " << lastName <<
    " Family: " << endl;
    formLetter();
    cout << "Sincerely," << endl << salesRep << endl;
    return 0;
}
void formLetter()
{
    cout << " Thank you for your interest in our " <<
    "vacation resort. " << endl <<
    "Enclosed is a color brochure featuring our " <<
    "beautiful time" << endl <<
    "share units. I will be in contact in a few " <<
    "days to see " << endl <<
    "whether you have any questions." << endl;
}
```

图 6-6 调用位于 main() 之后的 formLetter() 函数的程序

> 图 6-6 中的阴影语句是函数声明，或函数原型；其目的是通知编译器，命名函数的定义（详细信息）将稍后出现。如果没有函数声明，编译器假设程序中调用的任何函数都定义在程序的其他位置。换句话说，如果没有函数声明，main() 函数将“从未听说过”formLetter()，并且将不知如何继续。在图 6-4 中，formLetter() 函数定义在 main() 之上，因此不需要函数声明（尽管这是允许的）。在图 6-5 中，函数声明是必要的，因为函数调用出现在实际函数实现之前。

> 实现（换句话说，函数本身）是函数定义。原型声明是函数声明。

> 如果在图 6-6 的程序中省略函数声明，您将收到类似于“formLetter: 标识符未找到”的错误消息。当您调用尚未定义的函数时，编译器无法使用它，即使它出现在文件的后面。

> 有些程序员更喜欢在程序文件顶部（位于 main() 函数之上）声明或原型化函数。请使用您的组织或讲师推荐的格式。无论原型出现在 main() 之前还是在 main() 内部，它必须出现在函数被使用之前。

图 6-6 中突出显示的函数声明包含与相应函数标题相同的部分——返回类型（void）和标识符（formLetter()）。此函数声明包含空括号，与相应函数的标题一样。稍后您将学到，如果函数标题中的括号需要数据，则函数声明需要相应的信息。

> formLetter 函数的标题也可以使用 void 在括号之间编写，如下所示：void formLetter(void)

> 此格式与留空括号具有相同的含义。但是，您不能从函数标题中省略返回类型 void；这样做会更改标题的含义。使用某些编译器，如果没有明确命名的返回类型，函数将无法编译；使用其他编译器，返回类型默认为 int。

formLetter() 函数标题与其声明之间的主要区别在于，声明以分号结尾；它是一个完整的 C++ 语句，和所有 C++ 语句一样，以分号结尾。例如，当您声明变量 int x; 时，您使用数据类型、标识符和分号；声明函数时需要相同的部分。

可以通过始终将子函数放在任何使用它们的其他函数之前来避免创建函数声明。但是，作为 C++ 程序员，您将在许多程序中遇到函数声明，因此您应该识别和理解它们。此外，许多 C++ 风格指南（您可以在网上搜索找到许多）建议将 main() 函数放在文件的第一位，因为它显示了程序的主要活动，提供了应用程序将完成什么的概览。任何阅读程序的人都会在稍后使用函数时，被告知函数需要什么以及函数返回什么。

在使用函数的程序中包含函数原型的另一个优势是，当您编译程序时，编译器会检查以确保您正确调用函数。如果您没有正确调用函数，您将收到编译器的错误消息，并可以更正错误。如果您没有对函数进行原型化，编译器不会检测您在调用函数方式中可能犯的任何错误。您可能认为程序是正确的，但当您尝试运行程序（或更糟的是，当其他人尝试运行它时），将在执行时发生致命错误。本书将遵循将 main() 放在程序文件顶部的惯例，并在 main() 内部包含函数声明。子函数将跟在 main() 之后，位于文件底部。

## 将函数放在其自己的文件中

您可以将任何函数放在其自己的文件中。您可以将任何函数放在其自己的文件中，然后将其包含在需要它的应用程序中。例如，如果您编写 formLetter() 函数并将其保存为名为 FormLetter.cpp 的文件，您可以打开另一个文件并编写图 6-7 中所示的程序。与 iostream 文件一起，FormLetter.cpp 文件也被包含。因为它在 main() 之前位于文件顶部被包含，所以您不需要在 main() 内部声明或原型化函数（尽管您可以）。

39 如果您编写带有 main() 函数的程序，#include 另一个带有自己的 main() 函数的文件。在程序最终执行的所有函数中，只能有一个 main();

```cpp
#include<iostream>
#include<string>
using namespace std;
#include"FormLetter.cpp"
int main()
{
    void formLetter();
    // This declaration is optional now.
    string lastName, salesRep;
    cout << "Enter name of family ";
    cin >> lastName;
    cout << "Enter name of sales representative ";
    cin >> salesRep;
    cout << endl << "Dear " << lastName << " Family:" << endl;
    formLetter();
    cout << "Sincerely," << endl << salesRep << endl;
    return 0;
}
```

图 6-7 包含另一个 .cpp 文件的 main() 函数文件

39 在图 6-7 的程序中，如果 FormLetter.cpp 文件不包含其自己的 #include<iostream> 语句，那么在包含 FormLetter.cpp 之前包含 iostream 很重要。同样，如果 FormLetter.cpp 不包含 using namespace std; 语句，这也应在 FormLetter.cpp 包含语句之前。

请注意，图 6-7 程序中使用的 #include 语句具有不同的格式。当您使用随 C++ 编译器提供的标准文件时，应使用尖括号括住头文件名。此格式告诉编译器在存放 #include 文件的标准文件夹中搜索文件，例如 iostream。使用您自己的包含文件时，使用引号。然后编译器首先在活动文件夹中搜索。您也可以提供完整路径名，例如：#include "c:\\CIS201\\MyProjects\\myfile.cpp"。

