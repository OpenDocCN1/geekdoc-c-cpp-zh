

如果此比较结果为真，临时文件的正常扩展名将被扩展名 xxx 替换：

```
tmpname = filename;
tmpname.replace(idx+1, extname.size(), "xxx");
```

这里，字符串 extname 的字符数由 extname.size() 返回

除了 size()，你也可以使用 length()，它的作用完全相同。因此，size() 和 length() 都返回字符数。特别是，size() 与字符串使用的内存无关。2

接下来，在考虑所有特殊情况后，进行正常处理。程序将整个扩展名替换为临时文件名的普通扩展名：

```
tmpname = filename;
tmpname.replace(idx+1, string::npos, suffix);
```

这里，string::npos 被用作“所有剩余字符”的同义词。因此，句点后的所有剩余字符都将被替换为 suffix。即使文件名包含句点但没有扩展名，此替换也同样有效。它只是用 suffix 替换“无”。

输出原始文件名和生成的临时文件名的语句表明，你可以使用流的常规输出运算符来打印字符串（出乎意料，出乎意料）：

```
cout << filename << " >> " << tmpname << endl;
```

## 13.1.2 第二个示例：提取单词并反向打印

第二个示例从标准输入中提取单个单词，并以反向顺序打印每个单词的字符。单词由常规空白字符（换行符、空格和制表符）以及逗号、句点或分号分隔：

```
// string/string2.cpp
#include <iostream>
#include <string>
using namespace std;

int main (int argc, char** argv)
{
    const string delims(" \t,.;");
    string line;

//for every line read successfully
while (getline(cin,line)) {
    string::size_type begIdx, endIdx;

    // search beginning of the first word
    begIdx = line.find_first_not_of(delims);

    // while beginning of a word found
    while (begIdx != string::npos) {
        // search end of the actual word
        endIdx = line.find_first_of(delims, begIdx);
        if (endIdx == string::npos) {
            // end of word is end of line
            endIdx = line.length();
        }

        // print characters in reverse order
        for (int i=endIdx-1; i>=static_cast<int>(begIdx); --i) {
            cout << line[i];
        }
        cout << ' ';

        // search beginning of the next word
        begIdx = line.find_first_not_of(delims, endIdx);
    }
    cout << endl;
}
```

在此程序中，所有用作单词分隔符的字符都定义在一个特殊的字符串常量中：

```
const string delims(" \t.,;");
```

换行符也用作分隔符。但是，不需要对它进行特殊处理，因为程序是逐行读取的。

外层循环会一直运行，直到无法再将一行读入字符串 line：

```
while (getline(cin,line)) {
    ...
}
```

getline() 函数是一个用于从流中读取输入到字符串的特殊函数。它读取每个字符直到下一个行尾，默认情况下行尾是换行符。行分隔符本身会被提取但不会被追加。通过将你的特殊行分隔符作为可选的第三个字符参数传递，你可以使用 getline() 逐个标记地读取，其中标记由该特殊分隔符分隔。

在外层循环内，搜索并打印各个单词。第一条语句搜索第一个单词的开头：

```
begIdx = line.find_first_not_of(delims);
```

find_first_not_of() 函数返回不属于传入字符串参数的字符的第一个索引。因此，此函数返回第一个不属于 delims 中分隔符的字符的位置。与查找函数的惯例一样，如果未找到匹配的索引，则返回 string::npos。

内层循环会一直迭代，直到无法再找到单词的开头：

```
while (begIdx != string::npos) {
    ...
}
```

内层循环的第一条语句搜索当前单词的结尾：

```
endIdx = line.find_first_of(delims, begIdx);
```

find_first_of() 函数搜索作为第一个参数传递的字符中的第一个出现位置。在此情况下，使用了一个可选的第二个参数来指定在字符串中开始搜索的位置。因此，搜索单词开头后的第一个分隔符。如果未找到这样的字符，则使用行尾：

```
if (endIdx == string::npos) {
    endIdx = line.length();
}
```

这里使用了 length()，它与 size() 的作用相同。它返回字符数。

在下一条语句中，单词的所有字符都以反向顺序打印：

```
for (int i=endIdx-1; i>=static_cast<int>(begIdx); --i) {
    cout << line[i];
}
```

访问字符串的单个字符是通过运算符 [] 完成的。请注意，此运算符不会检查字符串的索引是否有效。因此，程序员必须确保索引有效，如本例所示。访问字符的更安全方法是使用 at() 成员函数。但是，此类检查会耗费运行时间，因此通常访问字符串字符时不提供此类检查。

请注意，对于运算符 []，字符数是一个有效索引，返回表示字符串结束的字符。此结束字符由字符类型的默认构造函数初始化（对于类 string 则为 '\0'）。3

```
string s;
s[s.length()] // yields '\0'
```

3 从 C++11 开始，对于运算符 [] 的非常量版本，当前字符数是一个无效索引。使用它会导致未定义行为。

使用字符串索引还会导致另一个棘手的问题。也就是说，如果你省略将 begIdx 强制转换为 int，此程序可能会进入无限循环或崩溃。与第一个示例程序类似，问题在于 string::size_type 是无符号整数类型。如果不进行强制转换，有符号值 i 会自动转换为无符号值，因为它与无符号类型进行比较。在此情况下，如果当前单词从行首开始，则以下表达式始终为真：

```
i>=begIdx
```

原因是此时 begIdx 为 0，任何无符号值都大于或等于 0。因此，会导致无限循环，可能会因非法内存访问导致崩溃而停止。出于这个原因，我不喜欢 string::size_type 和 string::npos 的概念。有关更安全但不完美的解决方法，请参见第 13.2.12 节，第 681 页。

内层循环的最后一条语句将 begIdx 重新初始化为下一个单词的开头（如果有的话）：

```
begIdx = line.find_first_not_of(delims, endIdx);
```

在此处，与示例中第一次调用 find_first_not_of() 不同，前一个单词的结尾被传递为搜索的起始索引。如果前一个单词是行的其余部分，则 endIdx 是行尾的索引。这仅仅意味着搜索从字符串末尾开始，这将返回 string::npos。

让我们试试这个“有用且重要”的程序。以下是一些可能的输入：4

```
pots & pans
I saw a reed
deliver no pets
nametag on diaper
```

此输入的输出如下：

```
stop & snap
I was a deer
reviled on step
gateman no repaid
```

## 13.2 字符串类描述

### 13.2.1 字符串类型

#### 头文件

所有字符串的类型和函数都在头文件 <string> 中定义：

```
#include <string>
```

与往常一样，它在命名空间 std 中定义所有标识符。

#### 类模板 basic_string<>

在 <string> 内，类 basic_string<> 被定义为所有字符串类型的基本类型：

```
namespace std {
    template <typename charT,
              typename traits = char_traits<charT>,
              typename Allocator = allocator<charT> >
    class basic_string;
}
```

此类由字符类型、字符类型的特性和内存模型参数化：

- 第一个参数是单个字符的数据类型。
- 可选的第二个参数是特性类，它为字符串类的字符提供所有核心操作。此类特性类指定如何复制或比较字符（详情请参见第 16.1.4 节，第 853 页）。如果未指定，则使用根据当前字符类型的默认特性类。有关用户定义的特性类（可使字符串以不区分大小写的方式行为），请参见第 13.2.15 节，第 689 页。
- 第三个可选参数定义字符串类使用的内存模型。与往常一样，默认值是默认内存模型分配器（详情请参见第 4.6 节，第 57 页，以及第 19 章）。

C++ 标准库提供了类 basic_string<> 的几个特化：

- 类 string 是该模板针对 char 类型字符的预定义特化：
  ```
  namespace std {
      typedef basic_string<char> string;
  }
  ```
- 对于使用更宽字符集（如 Unicode 或某些亚洲字符集）的字符串，还有三个预定义类型（u16string 和 u32string 从 C++11 开始提供）：
  ```
  namespace std {
      typedef basic_string<wchar_t> wstring;
      typedef basic_string<char16_t> u16string;
      typedef basic_string<char32_t> u32string;
  }
  ```

有关国际化的详细信息，请参见第 16 章。

在以下各节中，不对这些字符串类型进行区分。用法和问题相同，因为所有字符串类都具有相同的接口。因此，“string”指任何字符串类型：string、wstring、u16string 和 u32string。本书中的示例通常使用类型 string，因为欧洲和英美环境是软件开发的常见环境。

