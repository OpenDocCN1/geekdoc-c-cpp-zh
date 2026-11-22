

```cpp
#include<iostream>
using namespace std;
int main()
{
    const int SIZE = 10;
    char userName[SIZE];
    cout << "Enter your name ";
    cin.get(userName, SIZE);
    cout << "Hello, " << userName << endl;
    return 0;
}
```

### 图 13-2 使用 get() 函数的程序

![](img/931ae0131a3043a96531f0f62c6ccd8c_643_0.png)

### 图 13-3 图 13-2 程序的典型执行

![](img/931ae0131a3043a96531f0f62c6ccd8c_643_1.png)

### 图 13-4 图 13-2 程序的另一次执行

在图 13-4 中，显示的名字是——一个是 Barbara，一个空格，然后是 Jean。被接受字符串中的第一个字符是终止所有字符串的那个字符。

图 13-4 的输出说明了使用 get() 函数而非提取运算符 (>>) 进行键盘数据输入的一个好处。将 cin 与运算符 >> 一起使用会跳过所有空白字符（空格、制表符和换行符），并在遇到的第一个空白字符处停止读取。这会将空白字符接受到变量参数中。如果程序使用了提取运算符，图 13-4 的输出将只使用名字 "Barbara"。

程序员将 null 后面的字符称为 null 终止符。C++ 的惯例是将此值称为 NULL。在 C++ 中，字符串以 NULL 结尾。

get() 函数的一个不幸副作用是它会在输入流中留下未使用的字符。随后对 get() 的调用会检索下一个（未使用的）字符，无论是否有意进行此类检索。例如，当你使用图 13-5 中显示的阴影添加内容修改图 13-2 的程序时，你将收到图 13-6 所示的输出。当你执行程序时，无法输入班级成绩；程序似乎跳过了获取字母成绩的语句。第一个 cin.get() 语句从键盘接受名字，具体为 "Barbara"，并向名字字符串追加一个 NULL 字符。在键盘上输入的其余字符 ("ean") 保留在输入流中。第二个 cin.get() 语句旨在接收用户的字母成绩，但却接受了 'e'。

等待输入的下一个字符。如图 13-6 所示，程序不会停止获取成绩，因为第二次 get() 调用已经被等待的 'e' 字符满足了。

```cpp
#include<iostream>
using namespace std;
int main()
{
    const int SIZE = 10;
    char userName[SIZE];
    char grade;
    cout << "Enter your name ";
    cin.get(userName, SIZE);
    cout << "Hello, " << userName << endl;
    cout << "Enter your grade in this class ";
    cin.get(grade);
    cout << "Your grade is " << grade << endl;
    return 0;
}
```

### 图 13-5 在使用 get() 函数后尝试接受数据的程序

![](img/931ae0131a3043a96531f0f62c6ccd8c_644_0.png)

### 图 13-6 图 13-5 应用程序的典型执行

图 13-6 所示的程序输出包括名字和一个等待字符（而不是输入的成绩）作为字母成绩。如果你向程序中插入另一个 cin.get() 语句，你可以获取名字中的下一个字母，依此类推。为了允许用户输入成绩，你可以向程序中添加 cin.get() 语句，直到在尝试获取字母成绩之前消耗掉名字，但由于用户可能输入任何长度的名字，包括不需要任何额外 get() 语句的短名字，因此你无法预测需要添加多少额外语句（如果有的话）。

## 使用 ignore() 函数

如果你使用图 13-5 的程序，不可能猜出需要多少个 cin.get() 语句来消耗名字的所有潜在额外字母。更好的替代方案是使用 ignore() 函数来忽略或跳过输入流中剩余的任何其他字符。

ignore() 函数的原型是：

```
istream& ignore(int length = 1, char c = '\n');
```

其中 length 表示要忽略的最大字符数，c 表示停止 ignore() 函数的已消耗字符。原型表明，如果省略分隔字符参数，则默认使用换行符。此外，如果省略 length，则默认使用 1。通常，程序员如图 13-7 中所示的阴影语句使用 ignore() 函数。length 使用较大的数字（例如 100）以确保即使是最长的名字也能被容纳。图 13-8 和 13-9 的输出表明，无论输入的名字是短是长，所有不需要作为名字一部分的字符都会被消耗，成绩输入可以按预期进行。与使用 get() 函数不同，使用 ignore() 时，分隔字符（图 13-7 程序中的 '\n'）会被吸收。

```cpp
#include<iostream>
using namespace std;
int main()
{
    const int SIZE = 10;
    char userName[SIZE];
    char grade;
    cout << "Enter your name: ";
    cin.get(userName, SIZE);
    cout << "Hello, " << userName << endl;
    cin.ignore(100, '\n');
    cout << "Enter your grade in this class ";
    cin.get(grade);
    cout << "Your grade is " << grade << endl;
    return 0;
}
```

### 图 13-7 使用 ignore() 函数的程序

![](img/931ae0131a3043a96531f0f62c6ccd8c_645_0.png)

### 图 13-8 使用短名字执行图 13-7 的程序

![](img/931ae0131a3043a96531f0f62c6ccd8c_645_1.png)

### 图 13-9 使用长名字执行图 13-7 的程序

![](img/931ae0131a3043a96531f0f62c6ccd8c_645_2.png)

## 使用 getline() 函数

作为使用额外的 get() 调用来吸收字符数据输入后的 Enter 键，或使用 ignore() 函数来吸收任意数量字符的替代方案，你可以包含另一个 istream 成员 getline()。其原型是：istream& getline(char *str, int len, char c = '\n');

getline() 函数在 str 表示的地址处读取一行文本。它读取文本直到达到用作第二个参数的长度或用作第三个参数的字符。（如果不提供第三个参数，行结束字符默认为 '\n'。）与 ignore() 函数一样，getline() 会丢弃换行符，因此任何额外的数据输入都从头开始。图 13-10 的程序和图 13-11 的输出展示了 getline() 函数如何正确接受直到包含默认换行分隔符的字符。getline() 函数会吸收换行符，因此随后对 listedStatus 字符变量的提示和回显按预期运行。

```cpp
#include<iostream>
using namespace std;
int main()
{
   const int PHONE_SZ = 16;
   char phoneNumber[PHONE_SZ];
   char listedStatus;
   cout << "Enter your phone number ";
   cin.getline(phoneNumber, PHONE_SZ);
   cout << "Your number is " << phoneNumber << endl;
   cout << "Enter an L if you are listed "
        << "in the phone book," << endl;
   cout << " O if listed with the operator only, ";
   cout << " or N if not listed ";
   cin.getline(listedStatus);
   cout << "Listed status is " << listedStatus << endl;
   return 0;
}
```

### 图 13-10 使用 getline() 函数获取电话号码的程序

![](img/931ae0131a3043a96531f0f62c6ccd8c_646_0.png)

### 图 13-11 图 13-10 程序的典型执行

![](img/931ae0131a3043a96531f0f62c6ccd8c_646_1.png)

### 提示 某些编译器包含一个错误，要求你在使用 getline() 函数后按 Enter 键。

### 提示 当你将 getline() 与除 '\n' 以外的分隔符一起使用时，getline() 函数会消耗分隔符，但会将随后的 Enter 键留在输入流中，因此你仍需考虑它，例如通过使用额外的 get() 语句。get() 和 getline() 之间的区别在于各自处理分隔符字符的方式。getline() 函数会消耗分隔符字符；get() 函数不会。

## 其他 istream 成员函数

大多数编译器支持其他 istream 成员函数，名称如 eof()、bad() 和 good()。目前，重点是 istream 类并不神秘。它只是一个类，与你创建的许多类不相上下，而 cin 只是一个已经为你实例化的对象。作为对象，cin 与大多数其他类的类似对象一样——包含成员函数。你使用点运算符和函数名来使用这些成员函数。你所学到的 istream 成员函数在表 13-1 中总结。

| istream 函数 | 原型 | 用途 |
|---|---|---|
| get() | istream& get(char&); int get(); istream& get(char *str, int len, char c = '\n'); | 从流中提取未格式化的数据 |
| getline() | istream& getline(char *str, int len, char c = '\n'); | 从输入流中获取一行数据 |
| ignore() | istream& ignore(int length = 1, char c = '\n'); | 提取并丢弃字符 |
| operator>>() | istream& operator>>(int&); istream& operator>>(double&); istream& operator>>(float&); ...等等 | 从输入流中提取不同类型的格式化数据 |

表 13-1 一些有用的 istream 函数

## 二真一假：使用 istream 成员函数

- 1. 当你使用提取运算符进行输入时，C++ 会根据你使用的数据类型选择正确的重载提取函数版本
- 2. get() 函数读取一行输入，直到达到用作第二个参数的长度或用作第一个参数的字符。
- 3. ignore() 函数跳过先前输入操作后留在输入流中的字符。

#2 和 #3 中的陈述是正确的。get() 函数读取单个字符的输入并将其放入其参数中。ignore() 函数跳过字符，直到它读取 n 个字符或读取与其参数匹配的字符。#3 中点运算符之前引用的对象是 cin。

