
date_order() 返回日期字符串中日、月、年出现的顺序。对于某些日期，这是必要的，因为无法从表示日期的字符串中确定顺序。例如，2003 年 2 月的第一个日期可以打印为 3/2/1 或 1/2/3。类 time_base（它是 time_get 方面的基类）定义了一个名为 dateorder 的枚举，用于可能的日期顺序值。表 16.20 列出了这些值。

| 值 | 含义 |
|---|---|
| no_order | 没有特定顺序（例如，日期可能是儒略格式） |
| dmy | 顺序为日、月、年 |
| mdy | 顺序为月、日、年 |
| ymd | 顺序为年、月、日 |
| ydm | 顺序为年、日、月 |

表 16.20. 枚举 dateorder 的成员

以下示例演示如何使用 time_get<> 方面：

```cpp
// i18n/timeget.cpp
#include <locale>
#include <ctime>
#include <iterator>
#include <iostream>
#include <string>
#include <exception>
#include <cstdlib>
using namespace std;
int main ()
{
  try {
  // use German locale:
  #ifdef _MSC_VER
    locale loc("deu_deu.1252");
  #else
    locale loc("de_DE.ISO-8859-1");
  #endif
  const time_get<char>& tg = use_facet<time_get<char> >(loc);
  // print date order of German locale:
  typedef time_base TB;
  time_get<>::dateorder d = tg.date_order();
  cout << "date order: ";
  cout << (d==TB::no_order || d==TB::mdy ? "mdy" :
           d==TB::dmy ? "dmy" :
           d==TB::ydm ? "ydm" :
           d==TB::ymd ? "ymd" : "unknown") << endl;

  // read weekday (in German) and time (hh:mm)
  cout << "<wochentag> <hh>:<mm>: ";
  string format = "%A %H:%M";
  struct tm val;
  ios_base::iostate err = ios_base::goodbit;
  tg.get(istreambuf_iterator<char>(cin),
         istreambuf_iterator<char>(),
         cin, err, &val,
         format.c_str(), format.c_str()+format.size());
  if (err != ios_base::goodbit) {
      cerr << "invalid format" << endl;
  }
  }
  catch (const std::exception& e) {
      cerr << "Exception: " << e.what() << endl;
      return EXIT_FAILURE;
  }
}
```

程序可能打印：
date order: dmy
<wochentag> <hh>:<mm>:

如果我随后输入 Dienstag 17:30，一切正常。如果我输入 Tuesday 17:30 或 Dienstag 17:66，程序将输出“无效格式”。

标准要求 time_get<char> 和 time_get<wchar_t> 的这两个实例化在每个 locale 中都存储。此外，C++ 标准库支持所有以 char 或 wchar_t 作为第一个模板参数、以及相应的输入迭代器作为第二个参数的实例化。

## 使用时间操纵器

自 C++11 起，你可以使用定义在 <iomanip> 中的操纵器，直接从流中读取或向流中写入时间和日期值。操纵器使用相应方面的 get() 或 put() 成员。操纵器在表 16.21 中介绍。有关如何使用这些操纵器的示例，请参见第 15.3.3 节，第 757 页。

| 操纵器 | 效果 |
| :--- | :--- |
| `put_time(valPtr, fmt)` | 按照格式 `fmt` 写入类型为 `struct tm *` 的日期/时间值 `valPtr`；为方面调用：`put(strmbeg, strmEnd, strm, fill(), val, fmtBeg, fmtEnd)` |
| `get_time(valPtr, fmt)` | 按照格式 `fmt` 将日期/时间值读入 `struct tm * valPtr`；为方面调用：`get(strmbeg, strmEnd, strm, err, val, fmtBeg, fmtEnd)` |

表 16.21. 用于时间/日期格式化的操纵器

## 16.4.4 字符分类与转换

C++ 标准库定义了两个用于处理字符的方面：`ctype<>` 和 `codecvt<>`。两者都属于类别 `locale::ctype`。`ctype<>` 方面主要用于字符分类，例如测试字符是否为字母。该方面还提供大小写字母之间转换的方法，以及 `char` 与该方面实例化的字符类型之间转换的方法。`codecvt<>` 方面用于在不同编码之间转换字符，主要由 `basic_filebuf` 用于在外部和内部表示之间进行转换。

### 字符分类

`ctype<>` 方面是一个按字符类型参数化的类模板。类 `ctype<charT>` 提供三种函数：

- 用于在 `char` 和 `charT` 之间转换的函数
- 用于字符分类的函数
- 用于大小写字母之间转换的函数

表 16.22 列出了为方面 `ctype` 定义的成员。

函数 `is(beg, end, vec)` 用于将一组掩码存储在数组中。对于 `beg` 和 `end` 之间范围内的每个字符，带有与该字符对应的属性的掩码都会存储在 `vec` 指向的数组中。如果要对许多字符进行分类，这很有用，可以避免对字符分类进行虚函数调用。

toupper() 和 tolower() 可用于将字符串设置为大写或小写。例如：

```cpp
std::locale loc;
std::string s;
for (char& c : s) {
    c = std::use_facet<std::ctype<char>>(loc).toupper(c);
}
```

函数 widen() 可用于将类型为 char 的字符从本地字符集转换为 locale 使用的字符集中的相应字符。因此，即使结果也是 char 类型，扩展字符也是有意义的。对于相反方向，函数 narrow() 可用于将 locale 使用的字符集中的字符转换为相应的 char

| 表达式 | 效果 |
| :--- | :--- |
| ct.is(m, c) | 测试字符 c 是否匹配掩码 m |
| ct.is(beg, end, vec) | 对 beg 和 end 之间范围内的每个字符，将字符匹配的掩码放置在 vec 的相应位置 |
| ct.scan_is(m, beg, end) | 返回指向 beg 和 end 之间范围内第一个匹配掩码 m 的字符的指针，如果没有这样的字符，则返回 end |
| ct.scan_not(m, beg, end) | 返回指向 beg 和 end 之间范围内第一个不匹配掩码 m 的字符的指针，如果所有字符都匹配掩码，则返回 end |
| ct.toupper(c) | 如果存在对应的大写字母，则返回与 c 对应的大写字母；否则，返回 c |
| ct.toupper(beg, end) | 通过将每个字母替换为 toupper() 的结果，转换 beg 和 end 之间范围内的每个字母 |
| ct.tolower(c) | 如果存在对应的小写字母，则返回与 c 对应的小写字母；否则，返回 c |
| ct.tolower(beg, end) | 通过将每个字母替换为 tolower() 的结果，转换 beg 和 end 之间范围内的每个字母 |
| ct.widen(c) | 返回转换为 charT 的 char |
| ct.widen(beg, end, dest) | 对 beg 和 end 之间范围内的每个字符，将 widen() 的结果放置在 dest 的相应位置 |
| ct.narrow(c, default) | 将 charT c 转换为 char 并返回，如果没有合适的字符，则返回 char default |
| ct.narrow(beg, end, default, dest) | 对 beg 和 end 之间范围内的每个字符，将 narrow() 的结果放置在 dest 的相应位置 |

表 16.22. ctype<> 方面的成员

在本地字符集中，前提是存在这样的 char。例如，以下代码将十进制数字从 char 转换为 wchar_t：

```cpp
std::locale loc;
char narrow[] = "0123456789";
wchar_t wide[10];
std::use_facet<std::ctype<wchar_t>>(loc).widen(narrow, narrow+10,
                                             wide);
```

因此，以下便捷函数将字符串转换为 wstring 反之亦然：

```cpp
// i18n/wstring2string.hpp
#include <locale>
#include <string>
#include <vector>

// convert string to wstring
std::wstring to_wstring (const std::string& str,
                         const std::locale& loc = std::locale())
{
    std::vector<wchar_t> buf(str.size());
    std::use_facet<std::ctype<wchar_t>>(loc).widen(str.data(),
                                                   str.data()+str.size(),
                                                   buf.data());
    return std::wstring(buf.data(), buf.size());
}
```

```cpp
// convert wstring to string with '?' as default character
std::string to_string (const std::wstring& str,
                       const std::locale& loc = std::locale())
{
    std::vector<char> buf (str.size());
    std::use_facet<std::ctype<char>>(loc).narrow(str.data(),
                                                 str.data()+str.size(),
                                                 '?', buf.data());
    return std::string(buf.data(), buf.size());
}
```

你可以按以下方式调用这些函数：

```cpp
// i18n/wstring2string.cpp
#include <string>
#include <iostream>
#include "wstring2string.hpp"

int main()
{
    std::string s = "hello, world\n";
    std::wstring ws = to_wstring(s);
    std::wcout << ws;
    std::cout << to_string(ws);
}
```

类 ctype 派生自类 ctype_base。该类仅用于定义名为 mask 的枚举。该枚举定义了可以组合成用于测试字符属性的位掩码的值。ctype_base 中定义的值在表 16.23 中显示。函数
