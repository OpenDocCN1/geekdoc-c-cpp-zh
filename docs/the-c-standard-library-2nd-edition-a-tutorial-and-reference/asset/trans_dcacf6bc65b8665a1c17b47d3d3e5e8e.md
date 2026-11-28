

可以可靠地解析，但用户输入不能。通过参数 fs，确定解析期间使用的其他 Facet。fs 中的其他标志是否对解析有任何影响未指定。

| Expression | Meaning |
| --- | --- |
| `tg.get(beg, end, fs, err, t, fmtChar)` | 根据转换说明符 fmtChar 解析字符序列 [beg,end)（自 C++11 起） |
| `tg.get(beg, end, fs, err, t, fmtChar, mod)` | 根据转换说明符 fmtChar 和修饰符 mod 解析字符序列 [beg,end)（自 C++11 起） |
| `tg.get(beg, end, fs, err, t, fmtBeg, fmtEnd)` | 根据字符序列 [fmtBeg,fmtEnd) 解析字符序列 [beg,end)（自 C++11 起） |
| `tg.get_time(beg, end, fs, err, t)` | 将字符序列 [beg,end) 解析为 strftime() 的 X 说明符生成的时间 |
| `tg.get_date(beg, end, fs, err, t)` | 将字符序列 [beg,end) 解析为 strftime() 的 x 说明符生成的日期 |
| `tg.get_weekday(beg, end, fs, err, t)` | 将字符序列 [beg,end) 解析为星期几的名称 |
| `tg.get_monthname(beg, end, fs, err, t)` | 将字符序列 [beg,end) 解析为月份的名称 |
| `tg.get_year(beg, end, fs, err, t)` | 将字符序列 [beg,end) 解析为年份 |
| `tg.date_order()` | 返回 Facet 使用的日期顺序 |

表 16.19. time_get<> Facet 的成员

所有函数都返回一个迭代器，其位置紧跟在最后一个读取的字符之后。如果解析完成或发生错误（例如，因为字符串无法解析为日期），则解析停止。

自 C++11 起可用，get() 根据传递的格式读取值，该格式要么是不带前导 % 的转换字符加上可选的修饰符，要么是作为字符序列的开头和结尾传递的格式字符串。

请注意：

- 读取星期几或月份名称的函数既读取缩写名称也读取全称。如果缩写后跟一个对于全称合法的字母，则函数尝试读取全称。如果失败，则解析失败，即使缩写名称已成功解析。
- 解析年份的函数是否允许两位数的年份未指定。如果允许，则对两位数年份假设的年份也未指定。
- date_order() 返回日期字符串中日、月、年出现的顺序。对于某些日期，这是必要的，因为无法从表示日期的字符串中确定顺序。例如，2003 年 2 月的第一天可以打印为 3/2/1 或 1/2/3。类 time_base（是 Facet time_get 的基类）定义了一个名为 dateorder 的枚举，用于可能的日期顺序值。表 16.20 列出了这些值。

| Value | Meaning |
| :--- | :--- |
| no_order | 没有特定顺序（例如，日期可能是儒略格式） |
| dmy | 顺序为日、月、年 |
| mdy | 顺序为月、日、年 |
| ymd | 顺序为年、月、日 |
| ydm | 顺序为年、日、月 |

表 16.20. 枚举 dateorder 的成员

以下示例演示如何使用 time_get<> Facet：

```
// i8n/timeget.cpp

#include <locale>
#include <ctime>
#include <iterator>
#include <iostream>
#include <string>
#include <exception>
#include <cstdlib>
using namespace std;

int main()
{
    try
    {
        // Use German locale:
        #ifdef _MSC_VER
            locale locG("deu_deu.1252");
        #else
            locale locG("de_DE.ISO-8859-1");
        #endif
        const time_get<char>& tg = use_facet<time_get<char> >(locG);

        // print date order of German locale:
        typedef time_base TB;
        time_get<char>::dateorder d = tg.date_order();
        cout << "<dateorder> "
             << "(d=TB::no_order|d=TB::mdy ? \"mdy\" :
             d==TB::dmy ? "dmy" :
             d==TB::ymd ? "ymd" :
             d==TB::ydm ? "ydm" : "unknown") << endl;

        // read weekday (in German) and time (hh:mm))
        cout << "wochenstag> <hh>:<mm>: ";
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

程序可能输出：

```
dateorder: dmy
<wochenstag> <hh>:<mm>:
```

如果我接着输入 Dienstag 17:30，一切正常。如果我输入 Tuesday 17:30 或 Dienstag 17:66，程序将输出无效格式。

标准要求 time_get<char> 和 time_get<wchar_t> 的两个实例化存储在每个 locale 中。此外，C++ 标准库支持所有以 char 或 wchar_t 作为第一个模板参数、以及相应的输入迭代器作为第二个参数的实例化。

## 使用时间操纵符

自 C++11 起，你可以使用定义在 <iomanip> 中的操纵符，直接从流中读取或向流中写入时间和日期值。操纵符使用相应 Facet 的 get() 或 put() 成员。操纵符在表 16.21 中介绍。有关如何使用这些操纵符的示例，请参见第 15.3.3 节，第 757 页。

| Manipulator | Effect |
|---|---|
| `put_time(valPr, fmt)` | 根据格式 fmt 写入类型为 struct tm* 的日期/时间值 valPr；为 Facet 调用：
`put(strmbeg, strmEnd, strm, strm.fill(), val, fmtBeg, fmtEnd)` |
| `get_time(valPr, fmt)` | 根据格式 fmt 将时间/日期值读入 struct tm* valPr；为 Facet 调用：
`get(strmbeg, strmEnd, strm, err, val, fmtBeg, fmtEnd)` |

表 16.21. 时间/日期格式化的操纵符

### 16.4.4 字符分类和转换

C++ 标准库定义了两个用于处理字符的 Facet：`ctype<>` 和 `codecvt<>`。两者都属于类别 `locale::ctype`。`ctype<>` Facet 主要用于字符分类，例如测试字符是否为字母。该 Facet 还提供大小写字母之间转换的方法，以及 `char` 与 Facet 实例化的字符类型之间转换的方法。`codecvt<>` Facet 用于在不同编码之间转换字符，主要由 `basic_filebuf` 用于在外部和内部表示之间转换。

### 字符分类

`ctype<>` Facet 是一个按字符类型参数化的类模板。类 `ctype<charT>` 提供三种函数：

- 1. 在 char 和 charT 之间转换的函数
- 2. 字符分类函数
- 3. 大小写字母之间转换的函数

表 16.22 列出了 Facet `ctype` 定义的成员。

函数 `is(beg, end, vec)` 用于将一组掩码存储在数组中。对于 `beg` 和 `end` 之间的每个字符，带有与该字符对应的属性的掩码都存储在 `vec` 指向的数组中。如果要对许多字符进行分类，这很有用，可以避免对字符分类进行虚函数调用。

`toupper()` 和 `tolower()` 可用于将字符串设置为大写或小写。例如：

```
std::locale loc;
std::string s;

for (char& c : s) {
    c = std::use_facet<std::ctype<char>>(loc).toupper(c);
}
```

函数 `widen()` 可用于将类型为 `char` 的字符从本地字符集转换为 locale 使用的字符集中的相应字符。因此，即使结果也是 `char` 类型，扩展字符也是有意义的。对于相反方向，函数 `narrow()` 可用于将 locale 使用的字符集中的字符转换为相应的 `char`

| Expression | Effect |
| :--- | :--- |
| `ct.is(m, c)` | 测试字符 c 是否匹配掩码 m |
| `ct.is(beg, end, vec)` | 对 beg 和 end 之间的每个字符，将字符匹配的掩码放在 vec 的相应位置 |
| `ct.scan_is(m, beg, end)` | 返回指向 beg 和 end 之间第一个匹配掩码 m 的字符的指针，如果没有这样的字符，则返回 end |
| `ct.scan_not(m, beg, end)` | 返回指向 beg 和 end 之间第一个不匹配掩码 m 的字符的指针，如果所有字符都匹配掩码，则返回 end |
| `ct.toupper(c)` | 如果存在对应的大写字母，则返回与 c 对应的大写字母；否则返回 c |
| `ct.toupper(beg, end)` | 通过将每个字母替换为 toupper() 的结果，转换 beg 和 end 之间的每个字母 |
| `ct.tolower(c)` | 如果存在对应的小写字母，则返回与 c 对应的小写字母；否则返回 c |
| `ct.tolower(beg, end)` | 通过将每个字母替换为 tolower() 的结果，转换 beg 和 end 之间的每个字母 |
| `ct.widen(c)` | 返回将 char 转换为 charT 的结果 |
| `ct.widen(beg, end, dest)` | 对 beg 和 end 之间的每个字符，将 widen() 的结果放在 dest 的相应位置 |
| `ct.narrow(c, default)` | 将 charT c 转换为 char，如果没有合适的字符，则返回 char default |
| `ct.narrow(beg, end, default, dest)` | 对 beg 和 end 之间的每个字符，将 narrow() 的结果放在 dest 的相应位置 |

表 16.22. ctype<> Facet 的成员

在本地字符集中，前提是存在这样的 char。例如，以下代码将十进制数字从 char 转换为 wchar_t：

```
std::locale loc;
char narrow[] = "0123456789";
wchar_t wide[10];

std::use_facet<std::ctype<wchar_t>>(loc).widen(narrow, narrow+10,
                                             wide);
```

因此，以下便捷函数在字符串和 wstring 之间进行转换：

```
// i18n/wstring2string.hpp
#include <locale>
```

