
可能被写成如下形式：

```
a = 5 + (7 % 2);
```

或

```
a = (5 + 7) % 2;
```

这取决于我们想要执行的操作。

所以如果你想要编写复杂的表达式，并且对优先级不完全确定，请始终包含括号。这也会使代码更易于阅读。

## 基本输入/输出

直到现在，前面各节中的示例程序与用户的交互非常少，甚至没有交互。

使用标准输入和输出库，我们将能够通过在屏幕上打印消息并从键盘获取用户输入来与用户交互。

C++ 使用一种称为流的便捷抽象，在顺序媒体（如屏幕或键盘）上执行输入和输出操作。流是一个对象，程序可以向其中插入或从中提取字符。我们不需要关心与流关联的物理媒体的许多规范——我们只需知道它会顺序地接受或提供字符。

标准 C++ 库包括头文件 iostream，其中声明了标准输入和输出流对象。

### 标准输出 (cout)

默认情况下，程序的标准输出是屏幕，用于访问它的 C++ 流对象是 cout。

cout 与插入运算符一起使用，该运算符写为 <<（两个"小于"符号）。

```
cout << "Output sentence"; // prints Output sentence on screen
cout << 120;// prints number 120 on screen
cout << x;// prints the content of x on screen
```

<< 运算符将其后的数据插入到其前面的流中。在上面的示例中，它将常量字符串 Output sentence、数值常量 120 和变量 x 插入到标准输出流 cout 中。

请注意，第一条指令中的句子被双引号 (") 括起来，因为它是一个常量字符串。每当我们想要使用常量字符串时，都必须将其括在双引号 (") 中，以便它们可以清楚地与变量名区分开来。例如，这两个句子有非常不同的结果：

```
cout << "Hello";
cout << Hello;
// prints Hello
// prints the content of Hello variable
```

插入运算符 (<<) 可以在单个语句中多次使用：

```
cout << "Hello, " << "I am " << "a C++ statement";
```

最后一个语句将在屏幕上打印消息 Hello, I am a C++ statement。重复插入运算符 (<<) 的实用性在我们想要打印变量和常量的组合或多个变量时得到体现：

```
cout << "Hello, I am " << age << " years old and my zipcode is " << zipcode;
```

如果我们假设 age 变量包含值 24，zipcode 变量包含 90064，则上述语句的输出将是：

```
Hello, I am 24 years old and my zipcode is 90064
```

重要的是要注意，cout 在其输出后不会添加换行符，除非我们明确指示，因此，以下语句：

```
cout << "This is a sentence.";
cout << "This is another
sentence.";
```

将在屏幕上一个接一个地显示，中间没有任何换行符：

This is a sentence.This is another sentence.

尽管我们已将它们写入 cout 的两个不同插入中。为了在输出中执行换行，我们必须显式地将换行字符插入到 cout 中。在 C++ 中，换行字符可以指定为 \n（反斜杠，n）：

```
cout << "First sentence.\n ";
cout << "Second sentence.\nThird sentence.";
```

这将产生以下输出：

First sentence.
Second sentence.
Third sentence.

此外，要添加换行符，您也可以使用 endl 操纵符。例如：

```
cout << "First sentence." << endl;
cout << "Second sentence." << endl;
```

将打印出：

First sentence.
Second sentence.

endl 操纵符产生一个换行字符，就像插入 '\n' 一样，但当它与缓冲流一起使用时，它还有一个额外的行为：缓冲区会被刷新。无论如何，在大多数情况下，cout 将是一个无缓冲流，因此您通常可以同时使用 \n 转义字符和 endl 操纵符来指定新行，而不会在其行为上有任何差异。

### 标准输入 (cin)

标准输入设备通常是键盘。在 C++ 中处理标准输入是通过对 cin 流应用重载的提取运算符 (>>) 来完成的。该运算符后面必须跟上将存储从流中提取的数据的变量。例如：

```
int age;
cin >> age;
```

第一条语句声明一个名为 age 的 int 类型变量，第二条语句等待来自 cin（键盘）的输入，以将其存储在此整数变量中。

cin 只能在按下回车键后才能处理来自键盘的输入。因此，即使您请求单个字符，从 cin 的提取也不会处理输入，直到用户在字符输入后按下回车键。

您必须始终考虑将与 cin 提取一起用作容器的变量的类型。如果您请求整数，您将得到整数；如果您请求字符，您将得到字符；如果您请求字符串，您将得到字符串。

```
// i/o example
#include <iostream>
using namespace std;
int main ()
{
  int i;
  cout << "Please enter an integer value: ";
  cin >> i;
  cout << "The value you entered is " << i;
  cout << " and its double is " << i*2 << ".\n";
  return 0;
}
```

请输入一个整数值：702
您输入的值是 702 及其
双倍是
1404。

程序的用户可能是导致即使是使用 cin 的最简单程序（如我们刚才看到的）也会出错的因素之一。因为如果您请求整数值，而用户输入了一个名称（通常是一串字符），结果可能导致您的程序运行不正常，因为这不是我们期望用户提供的内容。因此，当您使用 cin 提取提供的数据输入时，您将不得不信任您的程序的用户会合作，并且当请求整数值时，他/她不会输入他/她的姓名或类似内容。稍后，当我们看到 stringstream 类时，我们将看到解决此类用户输入可能引起的错误的一个可能方案。

您也可以使用 cin 请求用户输入多个数据：

```
cin >> a >> b;
```

等效于：

```
cin >> a;
```

```
cin >> b;
```

在这两种情况下，用户都必须提供两个数据，一个用于变量 a，另一个用于变量 b，它们可以由任何有效的空白分隔符分隔：空格、制表符或换行符。

### cin 和字符串

我们可以使用 cin 与提取运算符 (>>) 获取字符串，就像我们对待基本数据类型变量一样：

```
cin >> mystring;
```

但是，如前所述，cin 提取在遇到任何空白字符时立即停止读取，因此在这种情况下，我们每次提取只能得到一个单词。这种行为可能是我们想要的，也可能不是；例如，如果我们想要从用户那里获取一个句子，此提取操作就没有用处。

为了获取整行，我们可以使用 getline 函数，这是使用 cin 获取用户输入的更推荐方式：

```
// cin with strings
#include <iostream>
#include <string>
using namespace std;
int main ()
{
  string mystr;
  cout << "What's your name? ";
  getline (cin, mystr);
  cout << "Hello " << mystr << ".\n";
  cout << "What is your favorite team? ";
  getline (cin, mystr);
  cout << "I like " << mystr << " too!\n";
  return 0;
}
```

请问您的名字？Juan
SouliÃ© Ã‰Â½.
你好 Juan SouliÃ© Ã‰Â½.
您最喜欢的球队是什么？The
Isotopes
我也喜欢 The Isotopes ！

请注意，在对 getline 的两次调用中，我们都使用了相同的字符串标识符 (mystr)。程序在第二次调用中所做的只是用新输入的内容替换之前的内容。

### stringstream

标准头文件 <sstream> 定义了一个名为 stringstream 的类，它允许基于字符串的对象被
