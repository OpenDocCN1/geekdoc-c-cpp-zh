

## 输出

原始示例字符串为：

```
Hello String! We will reverse you!
```

应用 std::reverse 算法后：

```
!uoy esrever lliw eW !gnirtS olleH
```

## 分析

第 12 行中使用的 std::reverse() 算法作用于通过两个输入参数提供给它的容器边界。在此示例中，这些边界是字符串对象的起始边界和结束边界，该算法会反转整个字符串的内容。同样也可以通过提供适当的边界作为输入来反转字符串的部分内容。请注意，边界绝不应超过 end()。

## 字符串大小写转换

可以通过使用算法 std::transform() 来实现字符串大小写转换，该算法将用户指定的函数应用于集合中的每个元素。在此示例中，集合即为字符串对象本身。清单 16.7 展示了如何切换字符串中字符的大小写。

## 输入

## 清单 16.7 使用 std::transform() 将 STL 字符串转换为大写

```
#include <string>
#include <iostream>
#include <algorithm>

int main()
{
    using namespace std;

    cout << "Please enter a string for case-conversion:" << endl;
    cout << ">";

    string inStr;
    getline(cin, inStr);
    cout << endl;

    transform(inStr.begin(), inStr.end(), inStr.begin(), ::toupper);
    cout << "The string converted to upper case is: " << endl;
    cout << inStr << endl << endl;

    transform(inStr.begin(), inStr.end(), inStr.begin(), ::tolower);
    cout << "The string converted to lower case is: " << endl;
    cout << inStr << endl << endl;

    return 0;
}
```

## 输出

请输入要进行大小写转换的字符串：
> 转换 tHIS StRIng！

转换为大写后的字符串为：
CONVERT THIS STRING!

转换为小写后的字符串为：
convert this string!

## 分析

第 15 行和第 19 行演示了如何高效地使用 std::transform() 来更改 STL 字符串内容的大小写。

## 基于模板的 STL 字符串实现

正如您所学，std::string 类实际上是 STL 模板类 std::basic_string<T> 的一个特化。容器类 basic string 的模板声明如下：

```
template<class Elem,
class Traits,
class Ax>
class basic_string
```

在此模板定义中，最重要的参数是第一个：Elem。这是 basic string 对象所收集的类型。因此，std::string 是针对 Elem=char 的 basic string 模板特化，而 wstring 是针对 Elem=wchar_t 的 basic string 模板特化。

换句话说，STL 字符串类定义为

```
typedef basic_string<char, char_traits<char>, allocator<char> > string;
```

而 STL wstring 类定义为

```
typedef basic_string<wchar_t, char_traits<wchar_t>, allocator<wchar_t> > string;
```

因此，迄今所学的所有字符串特性和函数实际上都是由 `basic_string` 提供的，因此它们也适用于 STL `wstring` 类。

### 提示

当编写需要更好地支持非拉丁字符（例如日语或汉语中的字符）的应用程序时，您将使用 `std::wstring`。

## std::string 中的 operator ""s

自 C++14 起，STL 已支持 operator ""s，它将引号内包含的字符串完整转换为 `std::basic_string<>`。这使得某些字符串操作变得直观且简单，如清单 16.8 所示。

## 输入

## 清单 16.8 使用 operator ""s

```
#include<string>
#include<iostream>
using namespace std;

int main()
{
  string str1("Conventional string \0 initialization");
  cout << "Str1: " << str1 << " Length: " << str1.length() << endl;

  string str2("Initialization \0 using literals"s);
  cout << "Str2: " << str2 << " Length: " << str2.length() << endl;

  return 0;
}
```

## 输出

Str1: Conventional string Length: 20
Str2: Initialization using literals Length: 31

## 分析

第 6 行从常规字符串字面量初始化 `std::string` 的实例。请注意字符串中间的空字符，这导致 `str1` 完全遗漏了单词“initialization”。第 9 行使用 operator ""s 演示了实例 str2 现在可以用于包含（因此也可以操作）包含空字符的字符缓冲区，例如。

### 注意

不要将与 std::string 一起使用的字面运算符 "s" 与 std::chrono 中的运算符混淆，如下所示：

```
std::chrono::seconds timeInSec(100s); // 100 seconds
std::string timeInText = "100"s; // string "100"
```

前者表示以秒为单位的时间，是整数字面量，而后者给出一个字符串。

## 使用 std::string_view（C++20 中修订）

std::string 类可以用于创建副本，如下所示：

```
string strOriginal("Hello string");
string strCopy(strOriginal);
string strCopy2(strCopy);
string strCopy3;
strCopy3 = strCopy2;
```

但是，如果您打算使用 strOriginal 的副本仅执行读取操作，那么复制步骤本身就是一项可以避免的昂贵操作。string_view 实用工具类允许您查看原始字符串而无需创建其副本：

```
string strOriginal("Hello string view");
string_view strCopy(strOriginal);
string_view strCopy2(strCopy);
string_view strCopy3(strCopy2);
cout << strCopy3; // Hello string view
```

string_view 提供了大量有用的方法，如清单 16.9 所示。

## 清单 16.9 使用 std::string_view 进行基本字符串操作

```
#include<string_view>
#include<iostream>
using namespace std;
int main()
{
  string strOriginal("Use views instead of copies of strings");
  string_view fullView(strOriginal); // a full view

  cout << "The full view shows: " << fullView << endl;

  cout << "The first instance of 'v' is at position: "
       << fullView.find_first_of('v') << endl;

  cout << "Is view starting with \"Use\": " <<
       (fullView.starts_with("Use") ? "true" : "false") << endl; // C++20

  cout << "Is view ending with \"strings\": " <<
       (fullView.ends_with("strings") ? "true" : "false") << endl; // C++20

  string_view partialView(strOriginal.c_str(), 9); // partial view
  cout << "Partial view shows: " << partialView << endl;

  return 0;
}
```

## 输出

完整视图显示：Use views instead of copies of strings
'v' 的第一个实例位于位置：4
视图是否以 "Use" 开头：true
视图是否以 "strings" 结尾：true
部分视图显示：Use views

## 分析

使用 `string_view` 类而不是 `string` 是可选的，只有在希望优化性能时才应这样做。清单 16.9 展示了如何查看字符串数据而无需实际复制它。第 12 行和第 15 行分别演示了方法 `starts_with()` 和 `ends_with()` 的用法，这些方法是在 C++20 中添加到 `string_view` 的。第 20 行和第 21 行演示了如何构建原始字符串的部分视图。

### 提示

在任何需要查看（即读取）字符串但不需要修改它的情况下，都应使用 `string_view` 类而不是 `std::string` 中的副本。

| DO | DON'T |
| :--- | :--- |
| **执行** 在需要字符串操作时优先使用 `std::string` 类。 | **不要** 除非万不得已，否则不要使用 C 风格字符串（`char*`）。 |
| **执行** 使用 `std::string::length()` 计算字符串的长度。 | **不要** 使用 `strlen()` 等不安全函数来计算字符串的长度。 |
| **执行** 熟悉使用 `std::string` 类中的方法和运算符复制和连接字符串的不同方式。 | **不要** 使用 `strcpy()` 或 `strcat()` 等不安全函数分别复制或连接字符串。 |

## 总结

在本课中，您了解到 STL `string` 类是由标准模板库提供的容器，有助于满足许多字符串操作要求。使用此类的优势显而易见：STL 框架提供的此容器类实现了内存管理、字符串比较和字符串操作函数，因此程序员无需自行实现。

## 问答

问：我可以在 `std::string` 对象上使用基于范围的 for 循环吗？
答：可以，您可以使用它逐个字符读取，这将使您的代码更加简洁。

