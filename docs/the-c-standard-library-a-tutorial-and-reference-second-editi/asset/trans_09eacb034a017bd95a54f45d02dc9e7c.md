

例如，语句

```
std::cout << std::scientific << std::showpoint
          << std::setprecision(8)
          << 0.123456789 << std::endl;
```
将生成以下输出：
1.23456789e-01

请注意，`setprecision()` 是带参数的操纵符，因此必须包含头文件 `<iomanip>` 才能使用它。

### 15.7.7 通用格式定义

另外两个格式标志完成了格式标志列表：skipws 和 unitbuf（表 15.29）。

| 标志 | 含义 |
| :--- | :--- |
| skipws | 使用运算符 >> 读取值时自动跳过前导空白 |
| unitbuf | 每次写入操作后刷新输出缓冲区 |

表 15.29. 其他格式标志

默认情况下，ios::skipws 已设置，这意味着运算符 >> 会跳过前导空白。通常，设置此标志很有用。例如，设置后，不需要显式读取数字之间的分隔空格。然而，这意味着使用运算符 >> 读取空格字符是不可能的，因为前导空白始终会被跳过。

使用 ios::unitbuf 时，输出的缓冲受到控制。当设置时，输出是无缓冲的，这意味着每次写入操作后都会刷新输出缓冲区。默认情况下，大多数流未设置此标志。然而，对于流 cerr 和 wcerr，此标志最初已设置。

可以使用表 15.30 中介绍的操纵符来操纵这两个标志。

| 操纵符 | 含义 |
| :--- | :--- |
| skipws | 使用运算符 >> 跳过前导空白（设置标志 ios::skipws） |
| noskipws | 使用运算符 >> 不跳过前导空白（清除标志 ios::skipws） |
| unitbuf | 每次写入操作后刷新输出缓冲区（设置标志 ios::unitbuf） |
| nounitbuf | 每次写入操作后不刷新输出缓冲区（清除标志 ios::unitbuf） |

表 15.30. 其他格式标志的操纵符

## 15.8 国际化

您可以将 I/O 格式调整为国家惯例。为此，类 ios_base 定义了表 15.31 中介绍的成员函数。

| 成员函数 | 含义 |
| --- | --- |
| imbue(loc) | 设置区域设置对象 |
| getloc() | 返回当前区域设置对象 |

表 15.31. 国际化的成员函数

每个流都使用一个关联的区域设置对象。初始默认区域设置对象是流构建时全局区域设置对象的副本。区域设置对象定义了例如数值格式的详细信息，例如用作小数点的字符或用于布尔值文本表示的字符串。

与 C 本地化设施相反，您可以使用特定的区域设置对象单独配置每个流。例如，此功能可用于按照美国格式读取浮点值，并使用德国格式写入它们（在德国，逗号用作“小数点”）。第 16.2.1 节（第 860 页）介绍了一个示例并讨论了详细信息。

流的字符集中通常需要几个字符，主要是特殊字符。出于此原因，流提供了一些转换函数（表 15.32）。

| 成员函数 | 含义 |
| --- | --- |
| widen(c) | 将 char 字符 c 转换为流的字符集中的字符 |
| narrow(c, def) | 将字符 c 从流的字符集转换为 char；如果没有这样的 char，则返回 def |

表 15.32. 用于字符国际化的流函数

例如，要从流 strm 的字符集中获取换行符，可以使用类似以下的语句：

```
strm.widen('\n')
```

有关区域设置和国际化的更多详细信息，请参见第 16 章。

## 15.9 文件访问

流可用于访问文件。本节讨论所提供的相应功能。

### 15.9.1 文件流类

C++ 标准库提供了四个类模板，为其预定义了以下标准特化：

- 类模板 `basic_ifstream<>` 带有特化 `ifstream` 和 `wifstream`，用于对文件进行读取访问（“输入文件流”）。
- 类模板 `basic_ofstream<>` 带有特化 `ofstream` 和 `wofstream`，用于对文件进行写入访问（“输出文件流”）。
- 类模板 `basic_fstream<>` 带有特化 `fstream` 和 `wfstream`，用于既要读取又要写入的文件访问。
- 类模板 `basic_filebuf<>` 带有特化 `filebuf` 和 `wfilebuf`，由其他文件流类用于执行字符的实际读取和写入。

这些类与流基类相关，如图 15.2 所示，并在头文件 `<fstream>` 中按如下方式声明：

```
namespace std {
template <typename charT,
          typename traits = char_traits<charT> >
class basic_ifstream;
typedef basic_ifstream<char> ifstream;
typedef basic_ifstream<wchar_t> wifstream;
template <typename charT,
          typename traits = char_traits<charT> >
class basic_ofstream;
typedef basic_ofstream<char> ofstream;
typedef basic_ofstream<wchar_t> wofstream;
template <typename charT,
          typename traits = char_traits<charT> >
class basic_fstream;
typedef basic_fstream<char> fstream;
typedef basic_fstream<wchar_t> wfstream;
template <typename charT,
          typename traits = char_traits<charT> >
class basic_filebuf;
typedef basic_filebuf<char> filebuf;
typedef basic_filebuf<wchar_t> wfilebuf;
}
```

![](img/12dcf0d57e9ed461434b4913ccb9487f_802_0.png)

图 15.2. 文件流类的类层次结构

与 C 的机制相比，文件流类用于文件访问的一大优势是文件的自动管理。文件在构建时自动打开，在销毁时自动关闭。当然，这是通过对相应构造函数和析构函数的适当定义实现的。

对于既读取又写入的流，需要注意的是，不能任意在读取和写入之间切换。12 一旦开始读取或写入文件，就必须执行定位操作（可能定位到当前位置），才能从读取切换到写入或反之。此规则的唯一例外是读取到文件末尾的情况。在这种情况下，可以立即继续写入字符。违反此规则可能导致各种奇怪的效果。

12 此限制继承自 C。但是，标准 C++ 库的实现可能会利用此限制。

如果使用字符串或 C 字符串作为参数构造文件流对象，则会自动尝试打开文件进行读取和/或写入。此尝试是否成功反映在流的状态中。因此，应在构建后检查状态。

以下程序首先打开文件 charset.out，将当前字符集（值在 32 到 255 之间的所有字符）写入该文件，并输出其内容：

```
// io/fstream.cpp
#include <string>        // for strings
#include <iostream>      // for I/O
#include <fstream>       // for file I/O
#include <iomanip>       // for setw()
#include <cstdlib>       // for exit()
using namespace std;

// forward declarations
void writeCharsetToFile (const string& filename);
void outputFile (const string& filename);

int main ()
{
    writeCharsetToFile("charset.out");
    outputFile("charset.out");
}

void writeCharsetToFile (const string& filename)
{
    // open output file
    ofstream file(filename);

    // file opened?
    if (!file) {
        // NO, abort program
        cerr << "can't open output file \"" << filename << "\""
             << endl;
        exit(EXIT_FAILURE);
    }

    // write character set
    for (int i=32; i<256; ++i) {
        file << "value: " << setw(3) << i << " "
             << "char: " << static_cast<char>(i) << endl;
    }

    // closes file automatically
```

