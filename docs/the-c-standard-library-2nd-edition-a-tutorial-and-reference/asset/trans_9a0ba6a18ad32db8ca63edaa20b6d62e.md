

| Locale | Meaning |
| :--- | :--- |
| C | 默认：ANSI-C 惯例（英语，7 位） |
| de_DE | 德国的德语 |
| de_DE.ISO-8859-1 | 使用 ISO-Latin-1 编码的德国德语 |
| de_DE.utf8 | 使用 UTF-8 编码的德国德语 |
| de_AT | 奥地利的德语 |
| de_CH | 瑞士的德语 |
| en_US | 美国的英语 |
| en_GB | 英国的英语 |
| en_AU | 澳大利亚的英语 |
| en_CA | 加拿大的英语 |
| fr_FR | 法国的法语 |
| fr_CH | 瑞士的法语 |
| fr_CA | 加拿大的法语 |
| ja_JP.jis | 使用日本工业标准（JIS）编码的日本日语 |
| ja_JP.sjis | 使用 Shift JIS 编码的日本日语 |
| ja_JP.eucjis | 使用 UNIX化的 JIS 编码的日本日语 |
| ja_JP.EUC | 使用 Extended UNIX Code 编码的日本日语 |
| ko_KR | 韩国的韩语 |
| zh_CN | 中国的中文 |
| zh_TW | 台湾的中文 |
| lt_LM.bit7 | ISO-Latin，7 位 |
| lt_LM.bit8 | ISO-Latin，8 位 |
| POSIX | POSIX 惯例（英语，7 位） |

## 表 16.2. 语言环境名称选择

此外，操作字母的函数应依赖于字符编码，以确保正确处理给定语言中所有作为字母的字符。

根据 POSIX 和 X/Open 标准，C 程序中已经可以通过使用函数 setlocale() 来设置语言环境。更改语言环境会影响字符分类和操作函数（例如 isupper() 和 toupper()）以及 I/O 函数（例如 printf()）的结果。

然而，C 的方法存在几个局限性。由于语言环境是全局属性，同时使用多个语言环境（例如，以英语读取浮点数并以德语写入）要么不可能，要么只能付出相对较大的努力才能实现。此外，语言环境不可扩展。它们仅提供实现选择提供的功能。如果 C 语言环境未提供的某些内容也必须适应国家惯例，则必须使用不同的机制来实现这一点。最后，无法定义新语言环境来支持特殊的文化惯例。

C++ 标准库采用面向对象的方法解决了所有这些问题。首先，语言环境的详细信息被封装在类型为 locale 的对象中。这样做立即提供了同时使用多个语言环境的可能性。依赖于语言环境的操作被配置为使用相应的语言环境对象。例如，可以为每个 I/O 流安装一个语言环境对象，随后由不同的成员函数使用它来适应相应的惯例。以下示例演示了这一点：

```
// $Id:...
#include <iostream>
#include <locale>
#include <exception>
#include <cstdlib>
#include <cstdlib>
using namespace std;

int main()
{
 try {
   // use classic C locale to read data from standard input
   cin.imbue(locale::classic());

   // use a German locale to write data to standard output
   // use different locale names for Windows and POSIX
 #ifdef _MSC_VER
   cout.imbue(locale("deu_deu.1252"));
 #else
   cout.imbue(locale("de_DE"));
 #endif

   // read and output floating-point values in a loop
   cout << "input floating-point values (classic notation): " << endl;
   double value;
   while (cin >> value) {
     cout << value << endl;
   }
 }
 catch (const std::exception& e) {
   cerr << "Exception: " << e.what() << endl;
   return EXIT_FAILURE;
 }
}
```

第一条 imbue() 语句将“经典”C 语言环境分配给标准输入通道：cin.imbue(locale::classic()); // 使用经典 C 语言环境

对于经典 C 语言环境，数字和日期的格式化、字符分类等均按原始 C（不带任何语言环境）的方式处理。以下表达式获取相应的 locale 类对象：

```
std::locale::classic()
```

使用以下表达式也会产生相同的结果：

```
std::locale("")
```

最后一个表达式根据给定名称构造一个语言环境对象。名称 "C" 是一个特殊名称，也是 C++ 实现必须支持的唯一名称。没有要求支持任何其他语言环境，尽管假设 C++ 实现也支持其他语言环境。

或者，可以使用 locale 类的默认构造函数，它根据程序的当前全局语言环境初始化一个语言环境，默认情况下这也是“经典”C 语言环境：

```
cin.imbue(locale()); // use global locale (classic C locale by default)
```

或者，可以使用空字符串作为语言环境名称，这意味着将使用根据程序环境确定的“本地”语言环境：

```
cin.imbue(locale("")); // use native locale according to the environment
```

接下来的 imbue() 语句在 POSIX 环境中使用 de_DE、在 Windows 环境中使用 deu_deu.1252，将德语语言环境分配给标准输出通道：4

```
#ifdef _MSC_VER
cout.imbue(locale("deu_deu.1252"));
#else
cout.imbue(locale("de_DE"));
#endif
```

当然，这只有在系统支持该语言环境时才会成功。如果用于构造语言环境对象的名称对实现来说未知，则会抛出类型为 runtime_error 的异常。出于此原因，此调用被 try-catch 子句包围。

如果一切成功，输入将按照经典 C 惯例读取，输出将按照德语惯例写入。因此，循环以经典英语格式读取浮点数值：

英语格式：

47.11

并使用德语格式打印它们：

47,11

（是的，德国人确实使用逗号作为“小数点”。）

通常，程序不会预定义特定的语言环境，除非在以固定格式写入和读取数据时。相反，语言环境是通过环境变量 LANG 确定的。另一种可能性是读取要使用的语言环境的名称。以下程序演示了这一点：

```
// $18n/loc2.cpp
```

```
#include <iostream>
#include <locale>
#include <string>
```

4 “de” 和 “deu” 代表“Deutschland”，即德国的德语名称。

```
#include <cstdlib>
#include <exception>
using namespace std;

int main()
{
    try
    {
        // create the default locale from the user's environment
        locale langLocale("");

        // and assign it to the standard output channel
        cout.imbue(langLocale);

        // process the name of the locale to find out whether German is used
        cout << langLocale.name() << endl;
        bool isGerman = (langLocale.name().substr(0,2) == "de" ||
                         langLocale.name().substr(0,3) == "ger" ||
                         langLocale.name().substr(0,3) == "Ger");

        // read locale for the input
        cout << (isGerman ? "Sprachumgebung fuer Eingaben: "
                          : "Locale for input: ") << endl;

        string s;
        cin >> s;
        if (!cin) {
            if (isGerman) {
                cerr << "FEHLER beim Einlesen der Sprachumgebung"
                     << endl;
            }
            else {
                cerr << "ERROR while reading the locale" << endl;
            }
            return EXIT_FAILURE;
        }

        locale cinLocale(s); // create locale by string (since C++11)

        // and assign it to the standard input channel
        cin.imbue(cinLocale);

        // read and output floating-point values in a loop
        cout << (isGerman ? "Gleitkommawerte: "
                          : "Floating-point values: ") << endl;
        double value;
while (cin >> value) {
    cout << value << endl;
}
catch (const std::exception& e) {
    cerr << "Exception: " << e.what() << endl;
    return EXIT_FAILURE;
}
}
```

在此示例中，以下语句创建一个 locale 类的对象：

```
locale langLocale("");
```

将空字符串作为语言环境名称传递具有特殊含义：将使用用户环境中的“本地”语言环境，这通常由环境变量 LANG 确定。通过以下语句将此语言环境分配给标准输入流：

```
cout.imbue(langLocale);
```

以下表达式用于检索默认语言环境的名称，该名称作为类型为 string 的对象返回（参见第 13 章）：

```
langLocale.name()
```

以下语句从标准输入读取的名称构造一个语言环境：

```
string s;
cin >> s;
...
locale cinlocale(s); // create locale by string (since C++11)
```

为此，从标准输入读取一个单词并将其用作构造函数的参数。请注意，在 C++11 之前，locale 构造函数仅接受类型 const char*，因此在 C++11 之前，你必须编写：

```
locale cinlocale(s.c_str()); // create locale by string before C++11
```

如果读取失败，输入流中将设置 ios_base::failbit，该程序会对其进行检查和处理：

```
if (!cin) {
    if (isGerman) {
        cerr << "FEHLER beim Einlesen der Sprachumgebung"
             << endl;
    }
    else {
        cerr << "ERROR while reading the locale" << endl;
    }
    return EXIT_FAILURE;
}
```

