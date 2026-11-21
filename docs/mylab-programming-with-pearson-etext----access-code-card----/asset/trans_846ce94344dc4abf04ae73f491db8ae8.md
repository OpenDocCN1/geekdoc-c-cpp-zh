

bool 运算符 ! 用于确定打开操作是否成功。如果在打开操作期间为流设置了 failbit 或 badbit（参见第 13 章），则该条件返回 true 值。一些可能的错误包括：尝试打开不存在的文件进行读取、尝试从无权访问的目录打开文件进行读取或写入，以及在没有可用磁盘空间时打开文件进行写入。

如果该条件指示打开文件的尝试不成功，则第 17 行输出错误消息“File could not be opened”，第 18 行调用函数 exit 以终止程序。传递给 exit 的参数将返回到调用程序的环境中。将 EXIT_SUCCESS（也在 <cstdlib> 中定义）传递给 exit 表示程序正常终止，传递任何其他值（在此例中为 EXIT_FAILURE）表示程序因错误而终止。

### 重载的 void * 运算符

另一个重载的 ios 成员函数——operator void *——将流转换为指针，以便可以将其测试为 0（即空指针）或非零（即任何其他指针值）。当指针值用作条件时，C++ 将条件中的空指针解释为 bool 值 false，并将非空指针解释为 bool 值 true。如果为流设置了 failbit 或 badbit，则返回 0（false）。第 29–33 行的 while 语句中的条件会隐式调用 cin 上的 operator void * 成员函数。只要 cin 未设置 failbit 或 badbit，条件就保持 true。输入结束符会为 cin 设置 failbit。operator void * 函数可用于测试输入对象是否到达文件末尾，但也可以在输入对象上调用成员函数 eof。

### 处理数据

如果第 12 行成功打开文件，则程序开始处理数据。第 21–22 行提示用户输入每条记录的各个字段，或在数据输入完成时输入结束符。图 14.5 列出了各种计算机系统输入结束符的键盘组合。

| 计算机系统 | 键盘组合 |
| :--- | :--- |
| UNIX/Linux/Mac OS X | <Ctrl-d>（单独占一行） |
| Microsoft Windows | <Ctrl-z>（有时后跟按 Enter 键） |

图 14.5 | 结束符键组合。

第 29 行提取每组数据并确定是否已输入结束符。当遇到结束符或输入错误数据时，operator void * 返回空指针（转换为 bool 值 false），while 语句终止。用户输入结束符以通知程序不再处理其他数据。当用户输入结束符键组合时，会设置结束符。while 语句会循环，直到设置结束符（或输入错误数据）。

第 31 行使用流插入运算符 << 和程序开头与文件关联的 outClientFile 对象，将一组数据写入文件 clients.txt。数据可以由专门用于读取该文件的程序检索（参见第 14.4 节）。图 14.3 中创建的文件只是一个文本文件，因此可以用任何文本编辑器查看。

### 关闭文件

一旦用户输入结束符，main 即终止。这会隐式调用 outClientFile 的析构函数，从而关闭 clients.txt 文件。您也可以使用成员函数 close 显式关闭 ofstream 对象，如下所示：

```
outClientFile.close();
```

> **错误预防提示 14.3**
> 一旦文件在程序中不再需要，请立即关闭它

### 示例执行

在图 14.3 程序的示例执行中，用户输入五个账户的信息，然后通过输入结束符（Microsoft Windows 上显示为 ^Z）来表明数据输入已完成。此对话框窗口不显示数据记录在文件中的样子。为验证程序是否成功创建了文件，下一节展示了如何创建一个读取该文件并打印其内容的程序。

## 14.4 从顺序文件读取数据

文件存储数据，以便在需要时检索进行处理。上一节演示了如何创建用于顺序访问的文件。我们现在讨论如何从文件顺序读取数据。图 14.6 读取并显示我们使用图 14.3 的程序创建的 clients.txt 文件中的记录。创建 ifstream 对象会打开文件以供输入。ifstream 构造函数可以将文件名和文件打开模式作为参数。第 15 行创建一个名为 inClientFile 的 ifstream 对象，并将其与 clients.txt 文件关联。括号中的参数传递给 ifstream 构造函数，该构造函数打开文件并与文件建立“通信线路”。

> **良好编程实践 14.1**
> 如果不应修改文件的内容，请使用 ios::in 仅以输入方式打开它。这可以防止无意中修改文件的内容，这是最小权限原则的另一个示例。

```
1 // Fig. 14.6: Fig14_06.cpp
2 // Reading and printing a sequential file.
3 #include <iostream>
4 #include <fstream> // file stream
5 #include <iomanip>
6 #include <string>
7 #include <cstdlib>
8 using namespace std;
9
10 void outputLine( int, const string &, double ); // prototype
11 int main()
12 {
13 // ifstream constructor opens the file
14 ifstream inClientFile( "clients.txt", ios::in );
15
16 // exit program ifstream could not open file
17 if ( !inClientFile )
18 {
19 cerr << "File could not be opened" << endl;
20 exit( EXIT_FAILURE );
21 } // end if
22
23 int account; // the account number
24 string name; // the account owner's name
25 double balance; // the account balance
26
27 cout << left << setw( 10 ) << "Account" << setw( 13 )
28 << "Name" << left << "Balance" << endl << fixed << showpoint;
29
30 // display each record in file
31 while ( inClientFile >> account >> name >> balance )
32 outputLine( account, name, balance );
33
34 } // end main
35
36 // display single record from file
37 void outputLine( int account, const string &name, double balance )
38 {
39 cout << left << setw( 10 ) << account << setw( 13 ) << name
40 << setw( 7 ) << setprecision( 2 ) << right << balance << endl;
41 } // end function outputLine
```

| 账户 | 姓名 | 余额 |
|---|---|---|
| 100 | Jones | 24.98 |
| 200 | Doe | 345.67 |
| 300 | White | 0.00 |
| 400 | Stone | -42.16 |
| 500 | Rich | 224.62 |

图 14.6 | 读取并打印顺序文件。（第 2 部分，共 2 部分）

### 以输入方式打开文件

ifstream 类的对象默认以输入方式打开，因此语句

```
ifstream inClientFile( "clients.txt" );
```

以输入方式打开 clients.txt。与 ofstream 对象一样，可以创建 ifstream 对象而不打开特定文件，因为以后可以将文件附加到它上。

### 确保文件已打开

在尝试从文件检索数据之前，程序使用条件 !inClientFile 来确定文件是否成功打开。

### 从文件读取

第 32 行从文件读取一组数据（即一条记录）。第 32 行第一次执行后，account 的值为 100，name 的值为 "Jones"，balance 的值为 24.98。每次执行第 32 行时，它都会从文件中读取另一条记录到变量 account、name 和 balance 中。第 33 行使用函数 outputLine（第 37–41 行）显示记录，该函数使用参化流操作符将数据格式化为显示。当到达文件末尾时，while 条件中对 operator void * 的隐式调用返回空指针（转换为 bool 值 false），ifstream 析构函数关闭文件，程序终止。

### 文件位置指针

要顺序从文件检索数据，程序通常从文件开头开始读取，并连续读取所有数据，直到找到所需数据。在程序执行期间，可能需要多次顺序处理文件（从文件开头开始）。istream 和 ostream 都提供用于重新定位文件位置指针（文件中下一个要读取或写入的字节的字节号）的成员函数。这些成员函数是 istream 的 seekg（“seek get”）和 ostream 的 seekp（“seek put”）。每个 istream 对象都有一个 get 指针，它指示下一次输入将从文件中的哪个字节号开始；每个 ostream 对象都有一个 put 指针，它指示下一次输出应放置在文件中的哪个字节号。语句

```
inClientFile.seekg( 0 );
```

将附加到 inClientFile 的文件位置指针重新定位到文件开头（位置 0）。传递给 seekg 的参数是 long 整数。可以指定第二个参数以指示查找方向，可以是 ios::beg（默认值）用于相对于流的开头定位，ios::cur 用于相对于流中的当前位置定位，或 ios::end 用于相对于流的末尾定位。文件位置指针是一个整数值，它指定文件中距文件起始位置的字节数（这也称为从文件开头的偏移量）。定位 get 文件位置指针的一些示例是

```
// position to the nth byte of fileObject (assumes ios::beg)
fileObject.seekg( n );
// position n bytes forward in fileObject
fileObject.seekg( n, ios::cur );
// position n bytes back from end of fileObject
fileObject.seekg( n, ios::end );
// position at end of fileObject
fileObject.seekg( 0, ios::end );
```

可以使用 ostream 成员函数 seekp 执行相同的操作。提供了成员函数 tellg 和 tellp，分别用于返回 get 和 put 指针的当前位置。以下语句将 get 文件位置指针的值赋给 long 类型的变量 location：

```
location = fileObject.tellg();
```

