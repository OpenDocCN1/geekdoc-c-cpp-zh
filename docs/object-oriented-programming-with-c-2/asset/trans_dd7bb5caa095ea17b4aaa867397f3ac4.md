

18.7 在程序18.9中，假设数据文件emp.dat包含一些记录。修改程序，如果文件为空则向其中添加记录，然后对记录进行排序。

18.8 修改程序18.4，以便在接受记录时保持empno值的唯一性。

18.9 编写一个程序，将记录插入到已排序的员工文件中（按薪水排序）。

18.10 编写一个程序来合并两个文件。
(注意：两个文件应已按同一字段排序，合并后新获得的文件应反映同一字段上的排序。)

18.11 假设emp1.dat和emp2.dat是包含员工详细信息的两个文件。编写一个程序来创建一个新文件newemp.dat，其中包含的记录要么在emp1.dat中，要么在emp2.dat中，要么同时在两个文件中。

## 第19章

字符串处理

### 19.1 简介

此前，我们详细讨论了C字符串。C风格字符串是以特殊字符（即空字符'\0'）结尾的字符数组。尽管C风格字符串对其操作提供了完全控制，但如果不能确保每个字符串末尾都存在空字符，有时会导致运行时错误。标准C++提供了一个名为string的内置类，其对象可用于处理字符串。标准C++字符串被视为C字符串的安全替代方案，因为不直接依赖字符串终止字符'\0'。要使用标准C++字符串，应将头文件string.h作为程序的一部分包含进来。

string类提供了构造函数、多个成员函数和重载运算符，有助于对字符串执行各种操作。

操作包括以下各种：

- 创建字符串对象
- 从标准输入设备（键盘）接受字符串
- 在标准输出设备（屏幕）上显示字符串
- 比较两个字符串
- 字符串连接
- 在另一个字符串中查找一个字符串
- 访问字符串中的单个字符
- 检索字符串的长度，等等。

### 19.2 字符串类及其构造函数

为了创建字符串对象，string类提供了三个构造函数。构造函数的原型及其工作原理如下：

- 1. string()

不带任何参数的构造函数。它创建一个空字符串。

```
string s1;
```

在这里，对象s1将拥有一个空字符串。

- 2. string(const char*)

以空终止字符串作为参数的构造函数，它使用该字符串创建一个字符串对象。

```
string s2("Ramanujam");
```

在这里，对象s2将拥有字符串"Ramanujam"。

- 3. string(const string&)

拷贝构造函数。它需要对现有字符串对象的引用。

```
string s3(s2);
```

在这里，对象s3被构造为s2的副本。

### 19.3 赋值运算符=

赋值运算符=在string类中被重载，以便可以用于将一个字符串对象赋值给另一个。我们甚至可以将字符串常量赋值给字符串对象。因此，赋值运算符用于创建字符串对象。

```
string s1;
string s2("Kiran");
s1 = s2;
```

在这里，s2被赋值给s1，结果对象s1也将拥有字符串"Kiran"。

```
s1 = "Kiran"
```

在这里，字符串常量"Kiran"被赋值给对象s1。

### 19.4 提取运算符>>和插入运算符<<

>>和<<运算符在string类中都被重载，以便可以用于接受和显示字符串对象。

```
cin >> s;
```

将一个字符串（单个单词）接受到字符串对象s中。

```
cout << s;
```

显示对象s中的字符串（单个单词）。

### 程序19.1 说明字符串类中的构造函数

```
#include <string.h>
#include <iostream.h>

int main(void)
{
    string s1;       //empty string
    string s2("Ramanujam");  // string constant as the argument
    string s3(s2);   // copy constructor
    cout << "s1 = " << s1 << "\n";
    cout << "s2 = " << s2 << "\n";
    cout << "s3 = " << s3 << "\n";
    string s4;
    s4 = s3;         // Assignment of string objects
    cout << "s4 = " << s4 << "\n";
    string s5;
    s5 = "String Handling";  // Assignment of a string constant
    cout << "s5 = " << s5 << "\n";

    return 0;
}
```

输入-输出：
s1 =
s2 = Ramanujam
s3 = Ramanujam
s4 = Ramanujam
s5 = String Handling

### 说明

在程序19.1中，默认构造函数被调用以用空字符串初始化对象s1。由于对象s2是用字符串常量作为其初始值声明的，因此带有一个参数的string类构造函数被调用以用括号内指定的字符串常量初始化对象s2。对于对象s3，string类中的拷贝构造函数被调用以在s3中制作s2的副本。所有三个对象中的字符串都被显示。字符串对象s4被赋值为s3，字符串常量"string Handling"通过重载的赋值运算符被赋值给字符串对象s5。s4和s5都被显示。

### 19.5 关系运算符(<, <=, >, >=, ==, !=)

所有关系运算符都被重载以执行两个字符串对象的比较。如果s1和s2是字符串对象，则表达式s1 < s2是一个有效的条件表达式，如果s1中的字符串在字典序上小于s2中的字符串，则其求值为1（真），否则求值为0（假）。同样，其他运算符可以用于比较两个字符串对象。

### 程序19.2 关系运算符在工作

```
#include <iostream.h>
#include <string.h>

int main(void)
{
	string s1("Ramya"), s2("Rajini");

	cout << "s1 = " << s1 << "\n";
	cout << "s2 = " << s2 << "\n";

	cout << "s1 < s2 =" << (s1 < s2) << "\n";
	cout << "s1 <= s2 =" << (s1 <= s2) << "\n";
	cout << "s1 > s2 =" << (s1 > s2) << "\n";
	cout << "s1 >= s2 =" << (s1 >= s2) << "\n";
	cout << "s1 == s2 =" << (s1 == s2) << "\n";
	cout << "s1 != s2 =" << (s1 != s2) << "\n";

	return 0;
}
```

输入-输出：

s1 = Ramya
s2 = Rajini

s1 < s2 = 0
s1 <= s2 = 0
s1 > s2 = 1
s1 >= s2 = 1
s1 == s2 = 0
s1 != s2 = 1

### 19.6 连接（+，+=）

两个字符串的连接无非是将一个字符串追加到另一个字符串的末尾。+和+=都被重载以执行连接。让我们通过以下示例来了解如何使用它们：

```
string s1("Greater");
string s2("Bangalore");
```

+运算符的操作数可以是字符串对象或字符串常量。

s3 = s1 + s2;
s3将拥有"Greater Bangalore"。
s3 = "Greater" + s2;
同样，s3将拥有"Greater Bangalore"。
s3 = s1 + "Bangalore"

同样，s3将拥有"Greater Bangalore"。
s3 = "Greater" + "Bangalore";
同样，s3将拥有"Greater Bangalore"。
s1 == s2;
s1 += "Bangalore"
s1将拥有"Greater Bangalore"。

### 程序19.3 运算符+和+=在工作

```
#include <iostream.h>
#include <string.h>

int main(void)
{
	string s1("Greater");
	string s2(" Bangalore");
	string s3;

	s3 = s1 + s2;
	cout << "s3 = " << s3 << "\n";

	s3 = "Greater" + s2;
	cout << "s3 = " << s3 << "\n";

	s3 = s1 + " Bangalore";
	cout << "s3 = " << s3 << "\n";

	s3 = "Greater" + " Bangalore";
	cout << "s3 = " << s3 << "\n";

	s1 += s2;
	cout << "s1 = " << s1 << "\n";

	s1 += " Bangalore";
	cout << "s1 = " << s1 << "\n";

	return 0;
}
```

输入-输出：

s3 = Greater Bangalore
s3 = Greater Bangalore
s3 = Greater Bangalore
s3 = Greater Bangalore
s1 = Greater Bangalore
s1 = Greater Bangalore

### 19.7 字符串类的成员函数

string类包含许多成员函数，它们对处理字符串非常有用。它们在表19.1中列出。

### 表19.1 字符串类中的成员函数

| 函数 | 用途 |
|---|---|
| at() | 返回给定位置的字符 |
| begin() | 返回指向字符串开头的引用 |
| capacity() | 返回可以存储的字符总数 |
| compare() | 将字符串对象与另一个字符串（参数）进行比较 |
| empty() | 如果字符串为空则返回true，否则返回false |
| end() | 返回指向字符串结尾的引用 |
| erase() | 删除指定的字符 |
| find() | 查找字符串在字符串对象中出现的位置 |
| insert() | 将一个字符串插入到另一个字符串中 |
| length() | 返回字符串对象中的字符数 |
| max_size() | 返回给定系统中字符串对象的最大可能大小 |
| replace() | 用给定字符串替换字符串对象的指定部分 |
| resize() | 将字符串的大小更改为指定的大小 |
| size() | 返回字符串对象中的字符数 |
| swap() | 交换字符串对象和作为参数传递的字符串对象 |

检索字符串属性：string类提供成员函数来检索字符串的属性，如大小、长度、容量和最大尺寸。这些成员函数不需要任何参数。属性size和length都表示字符串中存储的字符数。字符串的属性capacity表示可以在其中存储的字符总数。属性maximum size给出给定系统可以为字符串对象支持的最高可能字符数。用于检索上述属性的成员函数分别是size()、length()、capacity()和max_size()。

### 程序19.4 检索字符串属性

```
#include <iostream.h>
#include <string.h>

int main(void)
{
    string str("Standard C++ Strings");

    cout << "str = " << str << "\n";
    cout << "Size = " << str.size() << "\n";
    cout << "Length = " << str.length() << "\n";
    cout << "Capacity = " << str.capacity() << "\n";
    cout << "Maximum Size = " << str.max_size() << "\n";

    return 0;
}
```

