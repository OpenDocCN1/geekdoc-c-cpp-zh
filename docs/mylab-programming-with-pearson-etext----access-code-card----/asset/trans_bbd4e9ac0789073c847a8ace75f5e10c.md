

## 文件处理

![](img/0310f3cd20c160f0738f75124d000f05_634_0.png)

> 良好的记忆力并不能造就哲学家，正如词典不能被称为语法一样。
> —约翰·亨利·纽曼枢机主教

> 我只能假设，一份“不归档”文档被归档在了“不归档”文件中。
> —弗兰克·丘奇参议员
> 参议院情报委员会
> 听证会，1975 年

### 目标

在本章中，你将学习：

- 创建、读取、写入和更新文件。
- 顺序文件处理。
- 随机访问文件处理。
- 使用高性能非格式化 I/O 操作。
- 格式化数据与原始数据文件处理之间的差异。
- 使用随机访问文件处理构建事务处理程序。
- 理解对象序列化的概念。

| 14.1 简介 | 14.8 向随机访问文件随机写入数据 |
| --- | --- |
| 14.2 文件和流 | 14.9 顺序读取随机访问文件 |
| 14.3 创建顺序文件 | 14.10 案例研究：事务处理程序 |
| 14.4 从顺序文件读取数据 | 14.11 对象序列化 |
| 14.5 更新顺序文件 | 14.12 小结 |
| 14.6 随机访问文件 | |
| 14.7 创建随机访问文件 | |
| 小结 | 自测练习 | 自测练习答案 | 练习 | 有所作为 |

## 14.1 简介

内存中的数据存储是临时的。文件用于数据持久性——数据的永久保留。计算机将文件存储在二级存储设备上，例如硬盘、CD、DVD、闪存驱动器和磁带。在本章中，我们将解释如何构建创建、更新和处理数据文件的 C++ 程序。我们将讨论顺序文件和随机访问文件。我们将比较格式化数据文件处理和原始数据文件处理。我们将在第 21 章中检查从字符串流而非文件输入数据以及向字符串流输出数据的技术。

## 14.2 文件和流

C++ 将每个文件简单地视为字节序列（图 14.1）。每个文件要么以文件结束标记结束，要么在操作系统维护的管理数据结构中记录的特定字节数处结束。当打开文件时，会创建一个对象，并将流与该对象关联。在第 13 章中，我们看到在包含 <iostream> 时会创建对象 cin、cout、cerr 和 clog。与这些对象关联的流为程序与特定文件或设备之间提供通信通道。例如，cin 对象（标准输入流对象）使程序能够从键盘或其他设备输入数据，cout 对象（标准输出流对象）使程序能够将数据输出到屏幕或其他设备，而 cerr 和 clog 对象（标准错误流对象）使程序能够将错误消息输出到屏幕或其他设备。

![](img/0310f3cd20c160f0738f75124d000f05_635_0.png)

图 14.1 | C++ 对 n 字节文件的简单视图。

### 文件处理类模板

要在 C++ 中执行文件处理，必须包含头文件 <iostream> 和 <fstream>。头文件 <fstream> 包含流类模板 basic_ifstream（用于文件输入）、`basic_ofstream`（用于文件输出）和 `basic_fstream`（用于文件输入和输出）的定义。每个类模板都有一个预定义的模板特化，用于启用 char I/O。此外，`<fstream>` 库为这些模板特化提供了 typedef 别名。例如，typedef `ifstream` 表示 `basic_ifstream` 的一个特化，用于从文件启用 char 输入。同样，typedef `ofstream` 表示 `basic_ofstream` 的一个特化，用于向文件启用 char 输出。另外，typedef `fstream` 表示 `basic_fstream` 的一个特化，用于从文件启用 char 输入和向文件启用 char 输出。

这些模板分别派生自类模板 `basic_ifstream`、`basic_ofstream` 和 `basic_istream`。因此，属于这些模板（我们在第 13 章中描述过）的所有成员函数、运算符和操纵符也可以应用于文件流。图 14.2 总结了我们迄今讨论的 I/O 类的继承关系。

![](img/0310f3cd20c160f0738f75124d000f05_636_0.png)

图 14.2 | 流 I/O 模板层次结构的一部分。

## 14.3 创建顺序文件

C++ 对文件不强加任何结构。因此，类似于“记录”的概念在 C++ 文件中不存在。你必须构建文件以满足应用程序的要求。以下示例展示了如何在文件上强加简单的记录结构。图 14.3 创建一个顺序文件，该文件可能用于应收账款系统，以帮助管理公司因其信用客户而欠下的款项。对于每个客户，程序获取客户的账户号、姓名和余额（即，客户欠公司的过去收到的商品和服务的金额）。为每个客户获取的数据构成该客户的记录。账户号充当记录键；也就是说，程序按账户号顺序创建和维护文件的记录。该程序假设用户按账户号顺序输入记录。在全面的应收账款系统中，将为用户提供排序功能，以便以任何顺序输入记录——然后将对记录进行排序并写入文件。

```
// Fig. 14.3: Fig14_03.cpp
// Create a sequential file.
#include <iostream>
#include <fstream> // contains file stream processing types
#include <cstdlib> // exit function prototype
using namespace std;

int main()
{
   // ofstream constructor opens file
   ofstream outClientFile( "clients.txt", ios::out );

   // exit program if unable to create file
   if ( !outClientFile ) { // overloaded ! operator
      cerr << "File could not be opened" << endl;
      exit( EXIT_FAILURE );
   } // end if

   cout << "Enter the account, name, and balance." << endl
      << "Enter end-of-file to end input.\n" << endl;

   int account; // the account number
   string name; // the account owner's name
   double balance; // the account balance

   // read account, name and balance from cin, then place in file
   while ( cin >> account >> name >> balance )
   {
      outClientFile << account << ' ' << name << ' ' << balance << endl;
      cout << "? ";
   } // end while

} // end main
```

```
Enter the account, name, and balance.
Enter end-of-file to end input.
? 100 Jones 24.98
? 200 Doe 345.67
? 300 White 0.00
? 400 Stone -42.16
? 500 Rich 224.62
? 7
```

### 图 14.3 | 创建顺序文件。

### 打开文件

图 14.3 将数据写入文件，因此我们通过创建 ofstream 对象以输出方式打开文件。两个参数被传递给对象的构造函数——文件名和文件打开模式（第 12 行）。对于 ofstream 对象，文件打开模式可以是 ios::out（默认值）以将数据输出到文件，或者是 ios::app 以将数据追加到文件末尾（而不修改文件中已有的任何数据）。由于 ios::out 是默认值，第 12 行中的第二个构造函数参数不是必需的。使用模式 ios::out 打开的现有文件会被截断——文件中的所有数据都会被丢弃。如果指定的文件尚不存在，则 ofstream 对象将使用该文件名创建文件。在 C++11 之前，文件名被指定为基于指针的字符串——从 C++11 开始，也可以将其指定为 string 对象。

> **错误预防提示 14.1**
> 以输出模式（ios::out）打开现有文件时要小心，尤其是当你希望保留文件内容时，因为内容将在没有警告的情况下被丢弃。

第 12 行创建一个名为 outClientFile 的 ofstream 对象，与文件 clients.txt 关联，该文件以输出模式打开。参数 "clients.txt" 和 ios::out 被传递给 ofstream 构造函数，该构造函数打开文件——这与文件建立了一条“通信线路”。默认情况下，ofstream 对象以输出模式打开，因此第 12 行本可以使用替代语句

```
ofstream outClientFile( "clients.txt" );
```

以输出模式打开 clients.txt。图 14.4 列出了文件打开模式。这些模式也可以组合使用，我们将在第 14.8 节中讨论。

| 模式 | 描述 |
|---|---|
| ios::app | 将所有输出追加到文件末尾。 |
| ios::ate | 以输出模式打开文件并移动到文件末尾（通常用于向文件追加数据）。数据可以写入文件中的任何位置。 |
| ios::in | 以输入模式打开文件。 |
| ios::out | 以输出模式打开文件。 |
| ios::trunc | 丢弃文件的内容（这也是 ios::out 的默认操作）。 |
| ios::binary | 以二进制（即非文本）模式打开文件进行输入或输出。 |

图 14.4 | 文件打开模式。

### 通过 open 成员函数打开文件

你可以创建一个 ofstream 对象而不打开特定文件——在这种情况下，可以稍后将文件附加到该对象。例如，语句

```
ofstream outClientFile;
```

创建一个尚未与文件关联的 ofstream 对象。ofstream 成员函数 open 打开文件并将其附加到现有的 ofstream 对象，如下所示：

```
outClientFile.open( "clients.txt", ios::out );
```

> **错误预防提示 14.2**
> 某些操作系统允许你同时多次打开同一文件。避免这样做，因为这可能导致微妙的问题。

### 测试文件是否成功打开

创建 ofstream 对象并尝试打开它后，程序测试打开操作是否成功。第 15–19 行中的 if 语句使用重载的 ios mem-

