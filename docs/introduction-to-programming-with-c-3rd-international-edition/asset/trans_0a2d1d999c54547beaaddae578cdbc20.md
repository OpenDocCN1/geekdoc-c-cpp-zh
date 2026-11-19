

例如，请参见以下代码：

```cpp
string s1("Welcome");
cout << s1.length() << endl; // Length is 7
cout << s1.size() << endl; // Size is 7
cout << s1.capacity() << endl; // Capacity is 15

s1.erase(1, 2);
cout << s1.length() << endl; // Length is now 5
cout << s1.size() << endl; // Size is now 5
cout << s1.capacity() << endl; // Capacity is still 15
```

当在第 1 行创建字符串 s1 时，容量设置为 15。在第 6 行擦除两个字符后，容量仍为 15，但长度和大小变为 5。

## 10.2.6 比较字符串

在程序中，您通常需要比较两个字符串的内容。可以使用 compare 函数。如果该字符串大于、等于或小于另一个字符串，此函数将返回大于 0、等于 0 或小于 0 的 int 值，如图 10.5 所示。

| string | 描述 |
| :--- | :--- |
| +compare(s: string): int | 如果该字符串大于、等于或小于 s，则返回大于 0、等于 0 或小于 0 的值。 |
| +compare(index: int, n: int, s: string): int | 将该字符串与子串 s(index, ..., index + n-1) 进行比较。 |

图 10.5 string 类提供用于比较字符串的函数。

例如：

```cpp
string s1("Welcome");
string s2("Welcomg");
cout << s1.compare(s2) << endl; // Returns -1
cout << s2.compare(s1) << endl; // Returns 1
cout << s1.compare("Welcome") << endl; // Returns 0
```

## 10.2.7 获取子串

可以使用 at 函数从字符串中获取单个字符。也可以使用 substr 函数从字符串中获取子串，如图 10.6 所示。

| string | 描述 |
| :--- | :--- |
| +substr(index: int, n: int): string | 从位置 index 开始，返回该字符串中 n 个字符的子串。 |
| +substr(index: int): string | 从位置 index 开始，返回该字符串的子串。 |

图 10.6 string 类提供用于获取子串的函数。

例如：

```cpp
string s1("Welcome");
cout << s1.substr(0, 1) << endl; // Returns W
```

```cpp
cout << s1.substr(3) << endl; // Returns come
cout << s1.substr(3, 3) << endl; // Returns com
```

## 10.2.8 在字符串中搜索

可以使用 find 函数在字符串中搜索子串或字符，如图 10.7 所示。如果未找到匹配项，该函数返回 string::npos（不是一个位置）。npos 是在 string 类中定义的常量。

| 方法 | 描述 |
| :--- | :--- |
| `+find(ch: char): unsigned` | 返回 ch 的第一个匹配字符的位置。 |
| `+find(ch: char, index: int): unsigned` | 返回从位置 index 开始的 ch 的第一个匹配字符的位置。 |
| `+find(s: string): unsigned` | 返回子串 s 的第一个匹配位置。 |
| `+find(s: string, index: int): unsigned` | 返回从位置 index 开始的子串 s 的第一个匹配位置。 |

图 10.7 string 类提供用于查找子串的函数。

例如：

```cpp
string s1("Welcome to HTML");
cout << s1.find("o") << endl; // Returns 3
cout << s1.find("co", 6) << endl; // Returns string::npos
cout << s1.find('o', 6) << endl; // Returns 4
cout << s1.find('o', 6) << endl; // Returns 9
```

## 10.2.9 插入和替换字符串

可以使用 insert 和 replace 函数在字符串中插入子串和替换子串，如图 10.8 所示。

| 方法 | 描述 |
| :--- | :--- |
| `+insert(index: int, s: string): string` | 在位置 index 处将字符串 s 插入到该字符串中。 |
| `+insert(index: int, n: int, ch: char): string` | 在位置 index 处将字符 ch 插入 n 次到该字符串中。 |
| `+replace(index: int, n: int, s: string): string` | 将该字符串中从位置 index 开始的 n 个字符替换为字符串 s。 |

图 10.8 string 类提供用于插入和替换子串的函数。

以下是使用 insert 和 replace 函数的示例：

```cpp
string s1("Welcome to HTML");
s1.insert(11, "C++ and ");
cout << s1 << endl; // s1 becomes Welcome to C++ and HTML

string s2("AA");
s2.insert(1, 4, 'B');
cout << s2 << endl; // s2 becomes ABBBBA

string s3("Welcome to HTML");
s3.replace(11, 4, "C++");
cout << s3 << endl; // s3 becomes Welcome to C++
```

字符串对象调用 append、assign、erase、replace 和 insert 函数来更改字符串对象的内容。这些函数还返回新字符串。例如，在以下代码中，s1 调用 insert 函数将 "C++ and " 插入到 s1 中，新字符串被返回并赋值给 s2。

```cpp
string s1("Welcome to HTML");
string s2 = s1.insert(11, "C++ and ");
cout << s1 << endl; // s1 becomes Welcome to C++ and HTML
cout << s2 << endl; // s2 becomes Welcome to C++ and HTML
```

在大多数编译器中，对于 append、assign、insert 和 replace 函数，容量会自动增加以容纳更多字符。如果容量固定且太小，函数将尽可能多地复制字符。

## 10.2.10 字符串运算符

C++ 支持运算符以简化字符串操作。表 10.1 列出了字符串运算符。

| 运算符 | 描述 |
| :--- | :--- |
| [] | 使用数组下标运算符访问字符。 |
| = | 将一个字符串的内容复制到另一个字符串。 |
| + | 将两个字符串连接成一个新字符串。 |
| += | 将一个字符串的内容追加到另一个字符串。 |
| << | 将字符串插入到流中 |
| >> | 从流中提取字符到字符串，直到遇到空白字符或空终止符字符。 |
| ==, !=, <, <=, >, >= | 用于比较字符串的六个关系运算符。 |

以下是使用这些运算符的示例：

```cpp
string s1 = "ABC"; // The = operator
string s2; // The operator
for (int i = s2.size() - 1; i >= 0; i--)
    cout << s2[i]; // The [] operator

string s3 = s1 + "DEFG"; // The + operator
cout << s3 << endl; // s3 becomes ABCDEFG

s1 += "ABC";
cout << s1 << endl; // s1 becomes ABCABC

s1 = "ABC";
s2 = "ABC";
cout << (s1 == s2) << endl; // Displays 0 (means false)
cout << (s1 != s2) << endl; // Displays 1 (means true)
cout << (s1 > s2) << endl; // Displays 0 (means false)
cout << (s1 >= s2) << endl; // Displays 0 (means false)
cout << (s1 < s2) << endl; // Displays 1 (means true)
cout << (s1 <= s2) << endl; // Displays 1 (means true)
```

## 10.2.11 将数字转换为字符串

第 7.11.6 节“字符串与数字之间的转换”介绍了如何使用 atoi 和 atof 函数将字符串转换为整数和浮点数。您也可以使用 itoa 函数将整数转换为字符串。有时需要将浮点数转换为字符串。可以编写一个函数来执行转换。但是，一种简单的方法是使用 <sstream> 头文件中的 stringstream 类。stringstream 提供一个接口，可以像操作输入/输出流一样操作字符串。stringstream 的一个应用是将数字转换为字符串。以下是一个示例：

```cpp
1 stringstream ss;
2 ss << 3.1415;
3 string s = ss.str();
```

## 10.2.12 分割字符串

通常需要从字符串中提取单词。假设单词由空白字符分隔。可以使用前一节讨论的 stringstream 类来完成此任务。清单 10.1 给出了一个示例，从字符串中提取单词并将单词分别显示在不同行上。

### 清单 10.1 ExtractWords.cpp

```cpp
1 #include <iostream>
2 #include <sstream>
3 #include <string>
4 using namespace std;
5
6 int main()
7 {
8   string text("Programming is fun");
9   stringstream ss(text);
10
11  cout << "The words in the text are " << endl;
12  string word;
13  while (!ss.eof())
14  {
15    ss >> word;
16    cout << word << endl;
17  }
18
19  return 0;
20 }
```

![](img/ee1edca5e149dc7b6a059a942086b278_402_0.png)

该程序为 text 字符串创建一个 stringstream 对象（第 9 行），该对象可像用于从控制台读取数据的输入流一样使用。它将字符串流中的数据发送到字符串对象 word（第 15 行）。stringstream 类中的 eof() 函数在读取完字符串流中的所有项目时返回 true（第 13 行）。

