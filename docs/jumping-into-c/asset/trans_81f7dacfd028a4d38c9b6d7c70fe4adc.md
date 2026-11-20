

## 第 28 章：文件 I/O

文件是计算机的生命线——没有文件，计算机所做的一切最终都将是短暂的，仅持续到用户重启——或应用程序终止。C++ 自然具备读写文件的能力。使用文件被称为文件 I/O（I/O 代表输入和输出）。

### 文件 I/O 基础

读写文件与使用 cout 和 cin 非常相似。与 cin 和 cout 不同，它们是全局变量，而你需要声明自己的对象来读写文件。74 这意味着你需要知道实际类型。

这两种数据类型是 ifstream 和 ofstream。名称分别代表输入文件流和输出文件流。流只是你可以读取或写入的一组数据。这些类所做的是获取一个文件，并将其转换为一长串你可以访问的数据，就像你正在与用户交互一样。这两种类型都需要 fstream 头文件（fstream 代表文件流）。

### 从文件读取

首先来谈谈从文件读取。要从文件读取，我们将使用 ifstream 类型。我们可以使用要读取的文件名来初始化一个 ifstream 实例：

```
#include <fstream>

using namespace std;

int main()
{
    ifstream file_reader ( "myfile.txt" );
}
```
示例代码 62：ifstream.cpp

这个小程序将尝试打开文件 myfile.txt；要找到 myfile.txt，它会在程序执行所在的目录中查找（这被称为程序的工作目录）。如果你愿意，也可以提供完整路径，例如 c:\myfile.txt。

请注意，我说这个程序尝试打开文件。文件可能不存在。你可以检查创建 ifstream 的结果，通过调用方法 is_open 来查看它是否确实打开了文件，该方法指示 ifstream 对象是否成功打开了文件：75

```
#include <fstream>
#include <iostream>

using namespace std;

int main()
{
    ifstream file_reader ( "myfile.txt" );
    if ( ! file_reader.is_open() )
    {
        cout << "Could not open file!" << '\n';
    }
}
```

74 为方便起见，我有时称它们为函数，但它们实际上只是调用方法的对象。

75 你可以通过使用 http://en.cppreference.com/w/cpp 或 http://cplusplus.com/reference/ 等网站来了解这些标准函数。

使用文件时，你别无选择，只能编写处理可能失败的代码。文件可能不存在，可能已损坏，或者可能正被系统上的另一个进程使用。在这些情况下，某些文件操作可能会失败。每当使用文件时，你都需要做好应对失败的准备——磁盘故障、文件损坏、断电、坏扇区——所有这些都可能导致文件操作失败。

文件打开后，你可以像使用 cin 一样使用 ifstream。这段代码从文本文件中读取一个数字：

```
#include <fstream>
#include <iostream>

using namespace std;

int main ()
{
    ifstream file_reader ( "myfile.txt" );
    if ( ! file_reader.is_open() )
    {
        cout << "Could not open file!" << '\n';
    }
    int number;
    file_reader >> number;
}
```

这行代码就像读取用户输入一样，会从文件中读取数字，直到遇到空格或其他分隔符。例如，如果文件包含文本

12 a b c

那么程序运行后，number 将存储 12。

由于我们正在处理文件，需要知道是否发生了错误。在 C++ 中，检查是否成功读取值的方法是检查执行读取操作的函数的结果。我们可以这样做：

```
#include <fstream>
#include <iostream>

using namespace std;

int main ()
{
    ifstream file_reader ( "myfile.txt" );
    if ( ! file_reader.is_open() )
    {
        cout << "Could not open file!" << '\n';
    }
    int number;
    // here, we're checking if reading in an integer succeeded or not
    if ( file_reader >> number )
    {
        cout << "The value is: " << number;
    }
}
```

示例代码 65：read_error_checking.cpp

通过检查 file_reader >> number 调用的结果，我们将了解从磁盘介质读取时的问题以及所读取数据格式的问题。还记得本书开头我们讨论过，当我们需要数字时，用户可能会输入字母的情况吗？这就是防范此类问题的方法。你检查输入例程的返回值；如果为 true，则一切正常，你可以信任数据；如果为 false，则出了问题，你需要将其视为错误。

### 文件格式

当你向用户请求输入时，可以告诉用户你想要什么，如果用户提供了错误的输入，你可以提供如何更正的指导。但从文件读取时，你没有这种便利。文件已经写好，甚至可能在你的程序创建之前就已存在。要读取数据，你需要知道文件格式。文件格式是文件的布局，尽管不需要复杂。例如，假设你有一个想要在程序运行之间保存的高分列表。一个简单的文件格式可能包含十行，每行一个数字。

示例高分列表可能如下所示

- 1000
- 987
- 864
- 766
- 744
- 500
- 453
- 321
- 201
- 98
- 5

示例文件 1：highscores.txt

你可以编写一个程序来读取这个高分列表：

```
#include <fstream>
#include <iostream>
#include <vector>

using namespace std;

int main()
{
    ifstream file_reader( "highscores.txt" );
    if ( ! file_reader.is_open() )
    {
        cout << "Could not open file!" << '\n';
    }
    vector<int> scores;
    for ( int i = 0; i < 10; i++ )
    {
        int score;
        file_reader >> score;
        scores.push_back( score );
    }
}
```

示例代码 66：highscore.cpp

这段代码非常简单——它只是打开文件并一次读取一个分数——事实上，它甚至并不真正依赖分数被换行符分隔——它也能处理空格。但这是实现的偶然结果，而非文件格式的特性。其他处理该文件格式的程序在读取预期内容时可能不那么宽容。处理文件格式时的一个好原则，称为波斯特尔定律，是：“对接收的内容要宽容，对发送的内容要保守。”换句话说，生成文件的代码应非常小心地遵循规范，但读取文件格式的代码应对编写不佳的程序可能出现的小错误具有鲁棒性。在上面的示例程序中，除了换行符分隔符外，我们还宽容地接受空格分隔符。

### 文件末尾

这段代码是为了符合非常特定的文件格式而编写的，你会注意到它根本不尝试处理错误。例如，如果条目少于十个，这段代码即使到达文件末尾也不会停止读取。如果还没有十个分数，我们可能会有少于十个条目——例如，如果游戏只玩过两次。表达式 EOF 通常用于指代处于文件末尾的状态。

我们可以通过处理文件中项目少于十个的情况来使代码健壮（对接收的内容宽容）。我们可以通过再次检查用于读取输入的方法的结果来处理这种情况。

```
#include <fstream>
#include <iostream>
#include <vector>
using namespace std;
int main ()
{
    ifstream file_reader ( "myfile.txt" );
    if ( ! file_reader.is_open() )
    {
        cout << "Could not open file!" << '\n';
    }
    vector<int> scores;
    for ( int i = 0; i < 10; i++ )
    {
        int score;
        if ( ! file_reader >> score )
        {
            break;
        }
        scores.push_back ( score );
    }
}
```

示例代码 67：highscore_eof.cpp

当代码在包含少于十个条目的文件上运行时，它将在到达文件末尾时立即停止读取。通过使用 vector 而不是固定大小的数组，我们可以轻松处理短文件。vector 将仅保存读取的输入，而不会包含其他内容。如果我们使用数组做同样的事情，我们需要跟踪数组中实际存储了多少个条目——我们不能假设整个数组都已填满。

有时在处理文件时，你会想要读取文件中的所有数据，直到到达文件末尾。在这种情况下，你需要能够区分因到达文件末尾而导致的读取失败，以及因文件错误导致的读取失败。方法 `eof` 将指示你是否处于文件末尾。你可以编写一个循环，尽可能多地读取数据，每次检查读取结果，直到发生失败。然后你可以检查 `eof` 是否返回 true；如果是，则你处于文件末尾；如果不是，则发生了错误。你可以通过调用 `fail` 方法来检查其他失败，如果提供了错误输入或从设备读取时出现问题，该方法将返回 true。一旦到达文件末尾，你必须调用 `clear` 方法才能进行进一步的文件操作。我们将在下面的部分中很快看到一个使用所有这些方法的示例，该部分将向高分列表写入一个新分数。

从文件读取与与用户交互之间还有一个重要区别。如果我们将高分列表更改为除了分数之外还包含玩家姓名，会发生什么？我们需要读取玩家姓名和分数——我们必须修改代码来处理它。我们程序的旧版本将无法读取新的文件格式。如果你有很多用户并且想要更新文件格式，这可能会是一个大麻烦！你可以使用一些技术来 **使文件格式具备未来兼容性**，通过添加可选字段，或赋予旧程序忽略格式中新元素的能力。然而，这些技术超出了本书的范围。目前，只需知道定义文件格式（在某些方面）比定义基本接口是更大的承诺。

### 写入文件

我们需要用于写入文件的类型称为 `ofstream`，代表输出文件流。这种类型几乎与 `ifstream` 完全相同，区别在于你不是像使用 `cin` 那样使用它，而是像使用 `cout` 那样使用它。

让我们看一个简单的程序，它将 0 到 9 的值写入名为 `highscores.txt` 的文件（我们很快就会让这段代码生成更像高分列表的内容）。

```
#include <fstream>
#include <iostream>
#include <cstdlib>

using namespace std;

int main ()
{
    ofstream file_writer ( "highscores.txt" );
    if ( ! file_writer.is_open() )
```

