

代表世界上大多数“商业可行”语言、数学符号及更多内容。有关 Unicode 的更多信息，请访问 www.unicode.org。

C++ 包含标准流库，使开发者能够构建能够执行 Unicode 字符 I/O 操作的系统。为此，C++ 包含类型 wchar_t，除其他用途外，还可存储 Unicode 字符。C++ 标准还重新设计了经典的 C++ 流类（这些类仅处理 chars），将其改为带有针对 char 和 wchar_t 类型字符分别进行处理的特化的类模板。我们使用 char 特化。类型 wchar_t 的大小未由标准指定。C++11 新增了用于表示 Unicode 字符的 char16_t 和 char32_t 类型，以提供具有明确指定大小的字符类型。

## 13.2.2 iostream 库头文件

C++ iostream 库提供数百种 I/O 功能。多个头文件包含库接口的部分内容。

大多数 C++ 程序包含 <iostream> 头文件，该头文件声明了所有流 I/O 操作所需的基本服务。<iostream> 头文件定义了 cin、cout、cerr 和 clog 对象，它们分别对应标准输入流、标准输出流、无缓冲标准错误流和缓冲错误流。（cerr 和 clog 在第 13.2.3 节中讨论。）提供了非格式化和格式化 I/O 服务。

<iomanip> 头文件声明了用于执行所谓参数化流操纵符（如 setw 和 setprecision）的格式化 I/O 服务。

<fstream> 头文件声明了用于文件处理的服务。我们在第 14 章的文件处理程序中使用此头文件。

## 13.2.3 流输入/输出类和对象

iostream 库提供许多用于处理常见 I/O 操作的模板。例如，类模板 basic_istream 支持流输入操作，类模板 basic_ostream 支持流输出操作，类模板 basic_iostream 支持流输入和流输出操作。每个模板都有一个预定义的模板特化，用于启用 char I/O。此外，iostream 库提供一组 typedef，为这些模板特化提供别名。typedef 说明符为数据类型声明同义词（别名）。你有时会使用 typedef 来创建更短或更易读的别名。例如，语句

```
typedef Card *CardPtr;
```

定义了额外的类型名 CardPtr，作为类型 Card * 的同义词。创建 typedef 不会创建数据类型；它仅创建一个新的类型名。第 22.3 节详细讨论了 typedef。typedef istream 表示 basic_istream<char>，用于启用 char 输入。同样，typedef ostream 表示 basic_ostream<char>，用于启用 char 输出。此外，typedef iostream 表示 basic_iostream<char>，用于启用 char 输入和输出。我们在本章中使用这些 typedef。

### 流 I/O 模板层次结构和运算符重载

模板 basic_istream 和 basic_ostream 均通过单继承从基模板 basic_ios 派生。模板 basic_iostream 通过多继承从模板 basic_istream 和 basic_ostream 派生。图 13.1 的 UML 类图总结了这些继承关系。

![](img/0310f3cd20c160f0738f75124d000f05_601_0.png)

### 图 13.1 | 流 I/O 模板层次结构部分。

运算符重载为执行输入/输出提供了便捷的表示法。左移运算符 (<<) 被重载以指定流输出，称为流插入运算符。右移运算符 (>>) 被重载以指定流输入，称为流提取运算符。这些运算符与标准流对象 cin、cout、cerr 和 clog 一起使用，通常也与你在自己的代码中创建的流对象一起使用。

### 标准流对象 cin、cout、cerr 和 clog

预定义对象 cin 是 istream 实例，据说“连接到”（或附加到）标准输入设备，通常是键盘。以下语句中使用的流提取运算符 (>>) 会导致整数变量 grade（假设 grade 已声明为 int 变量）的值从 cin 输入到内存：

```
cin >> grade; // data “flows” in the direction of the arrows
```

编译器确定 grade 的数据类型并选择适当的重载流提取运算符。假设 grade 已正确声明，流提取运算符不需要额外的类型信息（例如，C 风格 I/O 就是这种情况）。>> 运算符被重载以输入基本类型、字符串和指针值的数据项。

预定义对象 cout 是 ostream 实例，据说“连接到”标准输出设备，通常是显示屏。以下语句中使用的流插入运算符 (<<) 会导致变量 grade 的值从内存输出到标准输出设备：

```
cout << grade; // data “flows” in the direction of the arrows
```

编译器确定 grade 的数据类型（假设 grade 已正确声明）并选择适当的流插入运算符。<< 运算符被重载以输出基本类型、字符串和指针值的数据项。

预定义对象 cerr 是 ostream 实例，据说“连接到”标准错误设备，通常是屏幕。对对象 cerr 的输出是无缓冲的，这意味着每次向 cerr 进行流插入都会使其输出立即显示——这适合及时通知用户错误。

预定义对象 clog 是 ostream 类的实例，据说“连接到”标准错误设备。对 clog 的输出是缓冲的。这意味着每次向 clog 插入都可能导致其输出被保留在缓冲区（即内存中的一个区域）中，直到缓冲区填满或被刷新。缓冲是操作系统课程中讨论的一种 I/O 性能增强技术。

### 文件处理模板

C++ 文件处理使用类模板 basic_ifstream（用于文件输入）、basic_ofstream（用于文件输出）和 basic_fstream（用于文件输入和输出）。与标准流一样，C++ 为这些类模板提供了 typedef。例如，typedef ifstream 表示 basic_ifstream<char>，用于从文件启用 char 输入。同样，typedef ofstream 表示 basic_ofstream<char>，用于向文件启用 char 输出。此外，typedef fstream 表示 basic_fstream<char>，用于从文件启用 char 输入和向文件输出。模板 basic_ifstream 继承自 basic_istream，basic_ofstream 继承自 basic_ostream，basic_fstream 继承自 basic_iostream。图 13.2 的 UML 类图总结了 I/O 相关类的各种继承关系。完整的流 I/O 类层次结构提供了你所需的大部分功能。有关更多文件处理信息，请查阅 C++ 系统的类库参考。

![](img/0310f3cd20c160f0738f75124d000f05_602_0.png)

### 图 13.2 | 显示主要文件处理模板的流 I/O 模板层次结构部分。

## 13.3 流输出

ostream 提供格式化和非格式化输出功能。功能包括：使用流插入运算符 (<<) 输出标准数据类型；通过 put 成员函数输出字符；通过 write 成员函数进行非格式化输出；以十进制、八进制和十六进制格式输出整数；以各种精度、强制小数点、科学计数法和固定计数法输出浮点值；在指定宽度的字段中输出对齐的数据；在用指定字符填充的字段中输出数据；以及在科学计数法和十六进制表示法中输出大写字母。

### 13.3.1 输出 char * 变量

C++ 自动确定数据类型——相对于 C 的改进，但此功能有时会妨碍。例如，假设我们要打印 char * 指针中存储的地址。<< 运算符已被重载，以将 char * 作为以空结尾的 C 风格字符串输出。要输出地址，可以将 char * 强制转换为 void *（这可以对任何指针变量执行）。图 13.3 演示了以字符串和地址格式打印 char * 变量。此处地址以十六进制（基数 16）数字打印——一般来说，地址的打印方式取决于实现。要了解有关十六进制数的更多信息，请参见附录 D。我们将在第 13.6.1 节和第 13.7.4 节中详细介绍控制数字基数的方法。

```
1 // Fig. 13.3: fig13_03.cpp
2 // Printing the address stored in a char * variable.
3
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9    const char *const word = "again";
10
11   // display value of char *, then display value of char *
12   // after a static_cast to void *
13   cout << "Value of word is: " << word << endl
14       << "Value of static_cast< const void * >( word ) is: "
15       << static_cast< const void * >( word ) << endl;
16 } // end main
```

```
Value of word is: again
Value of static_cast< const void * >( word ) is: 0135CC70
```

### 图 13.3 | 打印 char * 变量中存储的地址。

### 13.3.2 使用成员函数 put 输出字符

我们可以使用 put 成员函数输出字符。例如，语句

```
cout.put('A');
```

显示单个字符 A。对 put 的调用可以级联，如语句

```
cout.put('A').put('\n');
```

该语句输出字母 A，后跟一个换行符。与 << 一样，前面的语句以这种方式执行，因为点运算符 (.) 从左到右结合，

