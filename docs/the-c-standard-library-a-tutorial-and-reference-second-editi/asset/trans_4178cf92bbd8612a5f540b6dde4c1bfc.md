

- 除了 `string` 和 `wstring` 之外，`basic_string<>` 的特化版本 `u16string` 和 `u32string` 现在已预定义（参见第 13.2.1 节，第 664 页）。
- 字符串现在被间接要求提供字符串结束字符（string 的 '\0'），因为对于字符串 `s`，`s.length()` 始终有效，而 `s.data()` 返回包括尾随字符串结束字符在内的字符（参见第 13.1.2 节，第 662 页）。
- 不再支持字符串类的引用计数实现（参见第 13.2.16 节，第 692 页）。

## 13.1 字符串类的用途

C++ 标准库的字符串类使你能够将字符串作为普通类型使用，不会给用户带来任何问题。因此，你可以像使用基本类型一样复制、赋值和比较字符串，而无需担心内存是否足够或内部内存的有效期有多长。你只需使用运算符，例如使用 `=` 进行赋值，使用 `==` 进行比较，使用 `+` 进行连接。简而言之，C++ 标准库的字符串类型的设计目标是表现得像一种不会引起任何麻烦的基本数据类型（至少在原则上是这样）。现代数据处理大多是字符串处理，因此对于来自 C、Fortran 或类似语言（在这些语言中字符串是麻烦的根源）的程序员来说，这是一个重要的进步。

以下各部分提供两个示例，演示字符串类的功能和用法。

### 13.1.1 第一个示例：提取临时文件名

第一个示例程序使用命令行参数生成临时文件名。例如，如果你以如下方式启动程序：

```
string1 prog.dat mydir hello. oops.tmp end.dat
```

输出为

```
prog.dat => prog.tmp
mydir. => mydir.tmp
hello. => hello.tmp
oops.tmp => oops.xxx
end.dat => end.tmp
```

通常，生成的文件名具有扩展名 `.tmp`，而扩展名为 `.tmp` 的名称的临时文件名为 `.xxx`。

程序的编写方式如下：

```
// string/string1.cpp

#include <iostream>
#include <string>
using namespace std;
```

```
int main (int argc, char* argv[])
{
    string filename, basename, extname, tmpname;
    const string suffix(".tmp");

    // for each command-line argument (which is an ordinary C-string)
    for (int i=1; i<argc; ++i) {
        // process argument as filename
        filename = argv[i];

        // search period in filename
        string::size_type idx = filename.find('.');
        if (idx == string::npos) {
            // filename does not contain any period
            tmpname = filename + '.' + suffix;
        }
        else {
            // split filename into base name and extension
            // - base name contains all characters before the period
            // - extension contains all characters after the period
            basename = filename.substr(0, idx);
            extname = filename.substr(idx+1);
            if (extname.empty()) {
                // contains period but no extension: append tmp
                tmpname = filename;
                tmpname += suffix;
            }
            else if (extname == suffix) {
                // replace extension tmp with xxx
                tmpname = filename;
                tmpname.replace(idx+1, extname.size(), "xxx");
            }
            else { // replace any extension with tmp
                tmpname = filename;
                tmpname.replace(idx+1, string::npos, suffix);
            }
        }

        // print filename and temporary name
        cout << filename << " => " << tmpname << endl;
    }
}
```

首先，包含 C++ 标准字符串类的头文件：

```
#include <string>
```

像往常一样，这些类在命名空间 std 中声明。

以下声明创建四个字符串变量：

```
string filename, basename, extname, tmpname;
```

未传递任何参数，因此会调用 string 的默认构造函数来初始化它们。默认构造函数将它们初始化为空字符串。

以下声明创建一个常量字符串 suffix，该字符串在程序中用作临时文件名的常规后缀：

```
const string suffix(".tmp");
```

该字符串由普通 C 字符串初始化，因此其值为 `.tmp`。请注意，C 字符串可以在几乎任何可以组合两个字符串的情况下与 string 类的对象组合。特别是，在整个程序中，suffix 的每个出现都可以替换为 ".tmp"，以便直接使用 C 字符串。

在 for 循环的每次迭代中，以下语句为字符串变量 filename 赋予新值：

```
filename = argv[i];
```

在这种情况下，新值是普通 C 字符串。但是，它也可以是 string 类的另一个对象或类型为 char 的单个字符。

以下语句在字符串 filename 中查找句点的第一次出现：

```
string::size_type idx = filename.find('.');
```

find() 函数是用于在字符串中查找内容的多个函数之一。你也可以向后搜索、搜索子字符串、仅在字符串的一部分中搜索，或同时搜索多个字符。所有这些 find 函数都返回第一个匹配位置的索引。是的，返回值是整数而不是迭代器。字符串的常规接口不是基于 STL 的概念。但是，字符串提供了一些迭代器支持（参见第 13.2.14 节，第 684 页）。所有 find 函数的返回类型是 string::size_type，这是在 string 类中定义的无符号整数类型。像往常一样，第一个字符的索引是值 0。最后一个字符的索引是值 "numberOfCharacters-1"。

如果搜索失败，需要一个特殊值来返回失败。该值是 npos，也由 string 类定义。因此，以下行检查对句点的搜索是否失败：

```
if (idx == string::npos)
```

npos 的类型和值是使用字符串时的一个重大陷阱。当你想要检查 find 函数的返回值时，请务必小心始终使用 string::size_type 作为返回类型，而不是 int 或 unsigned。否则，与 string::npos 的比较可能不起作用。有关详细信息，请参见第 13.2.12 节，第 680 页。

在此示例中，如果对句点的搜索失败，则文件名没有扩展名。在这种情况下，临时文件名是原始文件名、句点字符和先前定义的临时文件扩展名的连接：
`tmpname = filename + '.' + suffix;`

因此，你可以简单地使用运算符 + 来连接两个字符串。还可以将字符串与普通 C 字符串和单个字符连接。

如果找到了句点，则使用 else 部分。在这里，使用句点的索引将文件名拆分为基本部分和扩展名。这是通过 substr() 成员函数完成的：
`basename = filename.substr(0, idx);
extname = filename.substr(idx+1);`

substr() 函数的第一个参数是起始索引。可选的第二个参数是字符数，而不是结束索引。如果不使用第二个参数，则将字符串的所有剩余字符作为子字符串返回。

在所有将索引和长度用作参数的地方，字符串都遵循以下两个规则：
- 指定索引的参数必须具有有效值。该值必须小于字符串的字符数（像往常一样，第一个字符的索引是 0）。此外，可以使用最后一个字符之后的位置的索引来指定结束。

在大多数情况下，使用大于字符数的索引会抛出 out_of_range。但是，所有搜索字符或位置的函数都允许任何索引。如果索引超过字符数，这些函数只是返回 string::npos（“未找到”）。

- 指定字符数的参数可以有任何值。如果大小大于剩余字符数，则使用所有剩余字符。特别是，string::npos 始终可作为“所有剩余字符”的同义词。

因此，如果未找到句点，以下表达式会抛出异常：
`filename.substr(filename.find('.'))`

但是，以下表达式不会抛出异常：
`filename.substr(0, filename.find('.'))`

如果未找到句点，则结果是整个文件名。

即使找到了句点，substr() 返回的扩展名也可能为空，因为句点后面没有更多字符了。这是通过以下方式检查的：
`if (extname.empty())`

如果此条件为真，则生成的临时文件名变为附加了常规扩展名的普通文件名：
`tmpname = filename;
tmpname += suffix;`

在这里，使用运算符 += 来附加扩展名。

文件名可能已经具有临时文件的扩展名。要检查此项，请使用运算符 == 来比较两个字符串：
`if (extname == suffix)`

