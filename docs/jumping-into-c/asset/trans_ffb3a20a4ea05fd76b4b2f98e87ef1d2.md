

```cpp
int main()
{
    int base;
    int exp;

    cout << "Enter a base value: ";
    cin >> base;
    cout << "Enter an exponent: ";
    cin >> exp;
    exponent( exp, base );
}
```
示例代码 47：practice1.cpp

### 问题 2：添加数字时出现问题

```cpp
#include <iostream>

using namespace std;

int sumValues ( int *values, int n )
{
    int sum;
    for ( int i = 0; i <= n; i++ )
    {
        sum += values[ i ];
    }
    return sum;
}

int main()
{
    int size;
    cout << "Enter a size: ";
    cin >> size;
    int *values = new int[ size ];
    int i;
    while ( i < size )
    {
        cout << "Enter value to add: ";
        cin >> values[ ++i ];
    }
    cout << "Total sum is: " << sumValues( values, size );
}
```
示例代码 48：practice2.cpp

### 问题 3：斐波那契中的错误

```cpp
#include <iostream>

using namespace std;

int fibonacci ( int n )
{
    if ( n == 0 )
    {
        return 1;
    }
    return fibonacci( n - 1 ) + fibonacci( n - 2 );
}

int main()
{
    int n;
    cout << "Enter the number to compute fibonacci for: " << endl;
    cin >> n;
    cout << fibonacci( n );
}
```
示例代码 49：practice3.cpp

57 如果您不熟悉斐波那契数列，可能会发现这个网页很有用：http://en.wikipedia.org/wiki/Fibonacci_number

### 问题 4：错误读取和重放列表

```cpp
#include <iostream>

using namespace std;

struct Node
{
    int val;
    Node *p_next;
};

int main()
{
    int val;
    Node *p_head;
    while ( 1 )
    {
        cout << "Enter a value, 0 to replay: " << endl;
        cin >> val;
        if ( val == 0 )
        {
            break;
        }
        Node *p_temp = new Node;
        p_temp -> p_next;
        p_temp -> val = val;
        p_head = p_temp;
    }
    Node *p_itr = p_head;
    while ( p_itr != NULL )
    {
        cout << p_itr -> val << endl;
        p_itr = p_itr -> p_next;
        delete p_itr;
    }
}
```
示例代码 50：practice4.cpp

## 第 3 部分：编写更大的程序

**注意：** 如果您一直在连续阅读本书，但尚未做过任何练习题——停止。如果您没有进行过一些编程，就无法欣赏或使用本书这一部分中的信息。您正在接触本书中一些最重要的信息，但如果没有一些实际经验，这些信息就毫无意义。

迄今为止我们讨论的许多概念使您能够做新事情。但现在是时候谈论的不仅仅是做新事情，而是做更大的事情。到目前为止，您编写的程序都非常小，我猜通常不超过几百行。当程序不太大时，幸运的是，它们在脑海中不难记住，但您可能已经开始注意到，更长的程序更难处理。即使您还没有，您也会遇到一个程序变得太大的时刻。对某些人来说是几百行，对某些人来说是几千行，或者甚至更多，但这其实并不重要；良好的记忆力是一项不错的技能，但没有人仅凭记忆力就能做出任何真正有趣的事情。所有程序都会变得太大，无法完全理解。想要编写计算机游戏？科学软件？操作系统？您需要一些技术，使构建和理解大型程序变得更容易。

幸运的是，许多程序员都遇到过这个问题，并开发出了使构建更大程序变得更容易的技术。接下来几章中概述的原则将使编写更大、更复杂的程序成为可能。它们也将使设计较小的程序变得更容易。

让我们深入探讨几个概念，在讨论如何设计大型程序时，我们会反复提到这些概念。我们将从物理代码开始——如何在磁盘上布局您的程序，使其不仅仅是一个巨大的 cpp 文件。然后我们将讨论程序的逻辑设计——如何使您能够编写程序，而无需同时在脑海中记住其工作原理的每一个细节。

## 第 21 章：将程序拆分为更小的片段

随着您的程序越来越大，您不希望将整个程序放在一个源文件中。修改会变得麻烦，当您需要查找东西时，会开始在文件中迷失。一旦您的程序达到几千行，您肯定会希望开始将程序拆分到多个源文件中。58

58 我曾经不得不处理一个近 20,000 行、大小为半兆字节的文件。没有人愿意碰它！

使用多个源文件使您更容易知道在哪里找到某样东西，因为每个文件都更小，并且可以包含与程序某个特定方面相关的代码。它也使您更容易设计程序，因为每个头文件将包含相关源代码的特定接口，其他文件无法使用头文件中未定义的函数或数据结构。这听起来可能像是一种限制，但实际上，它使您更容易将每个子系统的实现与其为其他子系统提供的功能分离开来。

### 了解 C++ 构建过程

在将代码拆分到多个文件之前，您需要更多地了解 C++ 编译的基本原理。

事实上，编译并不是一个完全准确的词——编译甚至不意味着创建可执行文件。创建可执行文件是一个多阶段过程；最重要的阶段是预处理、编译和链接。从源代码文件到可执行文件的整个过程最好称为构建。编译是构建过程的一部分，而不是整个构建过程。尽管如此，您经常会看到人们使用 compile 一词来指代整个过程。通常，您不需要为每个阶段运行单独的命令——例如，编译器本身会调用预处理器。

### 预处理

构建过程的第一步是编译器运行 C 预处理器。C 预处理器的目的是在编译步骤之前对文件进行文本更改。预处理器理解预处理指令，这些指令直接写入源文件，但旨在供预处理器而非编译器使用。

所有预处理指令都以井号 (#) 开头。编译器本身永远不会实际看到预处理指令！

例如，像这样的语句

```cpp
#include <iostream>
```

告诉预处理器将 iostream 文件的文本直接抓取到当前文件中。每次包含头文件时，它都会在编译器看到之前被字面粘贴到文件中，并且 #include 指令将被删除。

预处理器还会展开宏。宏是一段文本，会被另一段（通常更复杂）的文本替换。宏允许您将常量放在单一的中心位置，以便轻松更改它们。

例如，您可以编写

```cpp
#define MY_NAME "Alex"
```

然后您可以在整个源文件中使用 MY_NAME 而不是 "Alex"。

```cpp
cout << "Hello " << MY_NAME << '\n';
```

编译器将看到：

```cpp
cout << "Hello " << "Alex" << '\n';
```

如果您想更改正在使用的名称，只需更改包含 #define 的行，而无需在代码中进行全局查找/替换。宏集中了信息片段，以便您可以更轻松地更改它们。如果您想为程序提供一个可以在整个代码中引用的版本号，可以使用宏：

```cpp
#define VERSION 4
// ...
cout << "The version is " << VERSION
```

因为预处理器在编译器处理代码之前运行，它也可以用于删除代码——有时您希望仅在调试构建中编译某些代码。您可以通过告诉预处理器仅在定义了宏时才包含源代码来实现这一点。然后，当您需要代码时，可以定义宏；如果不需要代码，可以删除宏。

例如，您可能有打印某些变量值的调试代码，但您不希望这些打印一直发生。您可以使调试代码有条件地包含在构建中。

```cpp
#include <iostream>
#define DEBUG
using namespace std;
int main ()
{
    int x;
    int y;
    cout << "Enter value for x: ";
    cin >> x;
    cout << "Enter value for y: ";
    cin >> y;
    x *= y;
#ifdef DEBUG
    cout << "Variable x: " << x << '\n' << "Variable y: " << y;
#endif
    // further use of x and y
```

