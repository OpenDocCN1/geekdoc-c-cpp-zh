
## DISPLAY 8.5 使用类 string 的程序

```
//Demonstrates getline and cin.get.
#include <iostream>
#include <string>

void new_line( );

int main( )
{
    using namespace std;
   string first_name, last_name, record_name;
   string motto = "Your records are our records.";
   cout << "Enter your first and last name:\n";
   cin >> first_name >> last_name;
   new_line( );
   record_name = last_name + ", " + first_name;
   cout << "Your name in our records is: ";
   cout << record_name << endl;
   cout << "Our motto is\n";
   cout << motto << endl;
   cout << "Please suggest a better (one-line) motto:\n";
   getline(cin, motto);
   cout << "Our new motto will be:\n";
   cout << motto << endl;
   return 0;
}//Uses iostream:
void new_line( )
{
    using namespace std;
    char next_char;
    do
    {
        cin.get(next_char);
    } while (next_char != '\n');
}
```

## 示例对话

> 请输入您的名和姓：
> B'Elanna Torres
> 我们记录中的您的姓名是：Torres, B'Elanna
> 您的座右铭是
> 您的记录就是我们的记录。
> 请建议一个更好的（单行）座右铭：
> 我们的记录将去往任何记录此前未敢去的地方。
> 我们的新座右铭将是：
> 我们的记录将去往任何记录此前未敢去的地方。

## 与 string 对象的输入/输出

您可以使用插入运算符 `<<` 与 `cout` 一起输出 string 对象。您可以使用提取运算符 `>>` 和 `cin` 输入字符串。使用 `>>` 进行输入时，代码会读取由空白符分隔的字符串。您可以使用函数 `getline` 将整行文本输入到 string 对象中。

## 示例

```
string greeting("Hello"), response, next_word;
cout << greeting << endl;
getline(cin, response);
cin >> next_word;
```

## 自测练习

- 15. 考虑以下代码（并假设它被嵌入到一个完整正确的程序中并运行）：

```
string s1, s2;

cout << "Enter a line of input:\n";
cin >> s1 >> s2;
cout << s1 << " <" << s2 << "<END OF OUTPUT";
```

如果对话如下开始，下一行输出将是什么？

```
Enter a line of input:
A string is a joy forever!
```

- 16. 考虑以下代码（并假设它被嵌入到一个完整正确的程序中并运行）：

```
string s;
cout << "Enter a line of input:\n";
getline(cin, s);
cout << s << "<END OF OUTPUT";
```

如果对话如下开始，下一行输出将是什么？

```
Enter a line of input:
A string is a joy forever!
```

## 编程提示 getline 的更多版本

迄今，我们已介绍了使用 getline 的以下方式：

```
string line;
cout << "Enter a line of input:\n";
getline(cin, line);
```

此版本在遇到行结束标记 `'\n'` 时停止读取。还有一个版本允许您指定不同的字符作为停止信号。例如，以下代码将在遇到第一个问号时停止：

```
string line;
cout << "Enter some input:\n";
getline(cin, line, '?');
```

将 getline 当作 void 函数使用是合理的，但实际上它返回其第一个参数的引用，在上述代码中即 cin。因此，以下代码将一行文本读入 s1，并将一串非空白字符读入 s2：

```
string s1, s2;
getline(cin, s1) >> s2;
```

调用 getline(cin, s1) 返回 cin 的引用，因此在 getline 调用之后，接下来发生的事情等同于

```
cin >> s2;
```

这种 getline 的用法似乎是为 C++ 问答节目设计的，而非为了满足任何实际编程需求，但有时确实很有用。

## 陷阱 混合使用 cin >> variable; 和 getline

![](img/c90b04008604404dac5baf37159858ca_510_0.png)

混合使用 `cin >> variable;` 的输入和 `getline` 的输入时要小心。例如，考虑以下代码：

```
int n;
string line;
cin >> n;
getline(cin, line);
```

## 类 string 对象的 getline

string 对象的 getline 函数有两个版本：
`istream& getline(istream& ins, string& str_var, char delimiter);`
和
`istream& getline(istream& ins, string& str_var);`

此函数的第一个版本从作为第一个参数给出的 istream 对象（本章中始终为 cin）读取字符，并将字符插入到字符串变量 str_var 中，直到遇到分隔符字符的一个实例。分隔符字符会从输入中移除并丢弃。第二个版本使用 `'\n'` 作为分隔符的默认值；否则，其工作方式相同。
这些 getline 函数返回它们的第一个参数（本章中始终为 cin），但通常被当作 void 函数使用。

当此代码读取以下输入时，您可能期望 n 的值被设置为 42，line 的值被设置为表示 "Hello hitchhiker." 的字符串值：

```
42
Hello hitchhiker.
```

然而，虽然 n 确实被设置为 42，但 line 被设置为空字符串。发生了什么？

使用 `cin >> n` 会跳过输入中的前导空白，但会留下该行的其余部分（在此例中仅为 `'\n'`）以供下一次输入。像这样的语句

```
cin >> n;
```

总会为后续的 getline 在行上留下一些内容（即使只是 `'\n'`）。在此例中，getline 看到 `'\n'` 并停止读取，因此 getline 读取了一个空字符串。如果您发现程序似乎神秘地忽略了输入数据，请检查是否混合使用了这两种输入。您可能需要使用显示 8.5 中的 newLine 函数，或 iostream 库中的 ignore 函数。例如，

```
cin.ignore(1000, '\n');
```

使用这些参数，对 ignore 成员函数的调用将读取并丢弃行的其余部分，直到包括 `'\n'`（或者，如果在 1000 个字符后未找到行尾，则丢弃 1000 个字符）。

使用 cin 同时配合 `>>` 和 getline 的程序可能会出现其他令人困惑的问题。此外，当您从一个 C++ 编译器切换到另一个时，这些问题可能会出现又消失。当其他方法都无效，或者您希望确保可移植性时，可以使用 `cin.get` 进行逐字符输入。

本章讨论的任何版本的 getline 都可能出现这些问题。

## 使用类 string 进行字符串处理

类 string 允许您执行与我们在第 8.1 节中讨论的 C 字符串相同的操作，甚至更多。您可以以访问数组元素的相同方式访问 string 对象中的字符，因此 string 对象具有字符数组的所有优势，以及数组所没有的若干优势，例如自动增加容量。如果 last_name 是 string 对象的名称，那么 last_name[i] 可访问 last_name 所表示字符串中的第 i 个字符。这种使用数组方括号的方式在显示 8.6 中有所说明。

显示 8.6 还说明了成员函数 length。每个 string 对象都有一个名为 length 的成员函数，它不接受参数，并返回 string 对象所表示字符串的长度。因此，string 对象不仅可以像数组一样使用，而且 length 成员函数使其表现得像一个部分填充的数组，并自动跟踪有多少个位置被占用。

当与类 string 的对象一起使用时，数组方括号不会检查非法索引。如果您使用非法索引（即大于或等于对象中字符串长度的索引），则结果不可预测，但必然会很糟糕。您可能只会得到奇怪的行为，而没有任何错误消息告诉您问题在于非法索引值。

有一个名为 at 的成员函数会检查非法索引值。此成员函数基本上与方括号的行为相同，除了两点：使用 at 时采用函数表示法，因此
