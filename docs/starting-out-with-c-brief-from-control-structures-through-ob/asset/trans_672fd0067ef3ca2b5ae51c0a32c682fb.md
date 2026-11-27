

name1 中的值 "玛丽" 大于 name2 中的值 "马克"。这是因为 "玛丽" 中的 "y" 的 ASCII 值大于 "马克" 中的 "k"。

string 对象也可以与 C 字符串一起使用关系运算符进行比较。假设 str 是一个 string 对象，那么以下所有都是有效的关系表达式：

```
str > "Joseph"
"Kimberly" < str
str == "William"
```

程序 10-14 演示了 string 对象和关系运算符。

### 程序 10-14

```
1 // This program uses the == operator to compare the string entered
2 // by the user with the valid stereo part numbers.
3
4 #include <iostream>
5 #include <iomanip>
6 #include <string>
7 using namespace std;
8
9 int main()
10 {
11    const double APRICE = 249.0; // Price for part A
12    const double BPRICE = 299.0; // Price for part B
13    string partNum; // Part number
14
15    cout << "The stereo part numbers are:\n";
16    cout << "\tBoom Box, part number S147-29A\n";
17    cout << "\tShelf Model, part number S147-29B\n";
18    cout << "Enter the part number of the stereo you\n";
19    cout << "wish to purchase: ";
20    cin >> partNum;
21
22    cout << fixed << showpoint << setprecision(2);
23
24    if (partNum == "S147-29A")
25       cout << "The price is $" << APRICE << endl;
26    else if (partNum == "S147-29B")
27       cout << "The price is $" << BPRICE << endl;
28    else
29       cout << partNum << " is not a valid part number.\n";
30    }
31 }
```

### 程序输出（示例输入以粗体显示）

立体声部件编号如下：
Boom Box，部件编号 S147-29A
Shelf Model，部件编号 S147-29B
输入您要购买的立体声的
部件编号：S147-29A [Enter]
价格为 $249.00

您还可以使用关系运算符对 string 对象进行排序。程序 10-15 演示了此过程。

### 程序 10-15

```
// This program uses relational operators to alphabetically
// sort two strings entered by the user.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string name1, name2;

   // Get a name.
   cout << "Enter a name (last name first): ";
   getline(cin, name1);

   // Get another name.
   cout << "Enter another name: ";
   getline(cin, name2);

   // Display them in alphabetical order.
   cout << "Here are the names sorted alphabetically:\n";
   if (name1 < name2)
      cout << name1 << endl << name2 << endl;
   else if (name1 > name2)
      cout << name2 << endl << name1 << endl;
   else
      cout << "You entered the same name twice!\n";
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

输入姓名（姓在前）：Smith, Richard [Enter]
输入另一个姓名：Jones, John [Enter]
以下是按字母顺序排列的姓名：
Jones, John
Smith, Richard

## 定义 string 对象的其他方式

定义 string 对象时，有多种方法可以对其进行初始化。表 10-5 列出了几个示例定义，并对每个定义进行了说明。程序 10-16 演示了用字符串“William Smith”初始化的 string 对象。

### 程序 10-16

```
// This program initializes a string object.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string greeting;
   string name("William Smith");

   greeting = "Hello ";
   cout << greeting << name << endl;
   return 0;
}
```

### 程序输出

Hello William Smith

| 定义 | 说明 |
| :--- | :--- |
| `string address;` | 定义一个名为 address 的空 string 对象。 |
| `string name("William Smith");` | 定义一个名为 name 的 string 对象，并用 "William Smith" 初始化。 |
| `string person1(person2);` | 定义一个名为 person1 的 string 对象，它是 person2 的副本。person2 可以是 string 对象或字符数组。 |
| `string set1(set2, 5);` | 定义一个名为 set1 的 string 对象，它初始化为字符数组 set2 中的前五个字符。 |
| `string lineFull('z', 10);` | 定义一个名为 lineFull 的 string 对象，并用 10 个 'z' 字符初始化。 |
| `string firstName(fullName, 0, 7);` | 定义一个名为 firstName 的 string 对象，它用字符串 fullName 的一个子串初始化。该子串长度为 7 个字符，从位置 0 开始。 |

请注意，在程序 10-16 中使用了 = 运算符为 string 对象赋值。string 类支持多个运算符，表 10-6 对它们进行了说明。

| 支持的运算符 | 说明 |
| :--- | :--- |
| `>>` | 从流中提取字符并将其插入到 string 中。字符会被复制，直到遇到空白字符或字符串末尾。 |
| `<<` | 将 string 插入到流中。 |
| `=` | 将右侧的 string 赋值给左侧的 string 对象。 |
| `+=` | 将右侧 string 的副本追加到左侧的 string 对象。 |
| `+` | 返回一个 string，它是两个 string 操作数的连接结果。 |
| `[]` | 实现数组下标表示法，如 name[x]。返回 x 位置字符的引用。 |
| 关系运算符 | 实现了每个关系运算符：< > <= >= == != |

程序 10-17 演示了一些 string 运算符。

### 程序 10-17

```
// This program demonstrates the C++ string class.
#include <iostream>
#include <string>
using namespace std;

int main ()
{
   // Define three string objects.
   string str1, str2, str3;

   // Assign values to all three.
   str1 = "ABC";
   str2 = "DEF";
   str3 = str1 + str2;

   // Display all three.
   cout << str1 << endl;
   cout << str2 << endl;
   cout << str3 << endl;

   // Concatenate a string onto str3 and display it.
   str3 += " GHI";
   cout << str3 << endl;
   return 0;
}
```

### 程序输出

ABC
DEF
ABCDEF
ABCDEFGHI

## 使用 string 类成员函数

string 类也具有成员函数。例如，length 成员函数返回对象中存储的字符串的长度。该值作为无符号整数返回。

假设程序中存在以下 string 对象定义：

```
string town = "Charleston";
```

同一程序中的以下语句将把值 10 赋给变量 x。

```
x = town.length();
```

程序 10-18 进一步演示了 length 成员函数。

### 程序 10-18

```
// This program demonstrates a string
// object's length member function.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string town;

   cout << "Where do you live? ";
   cin >> town;
   cout << "Your town's name has " << town.length();
   cout << " characters\n";
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

您住在哪里？Jacksonville [Enter]
您所在城镇的名称有 12 个字符

size 函数返回字符串的长度。程序 10-19 的 for 循环中演示了这一点。

### 程序 10-19

```
// This program demonstrates the C++ string class.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   // Define three string objects.
   string str1, str2, str3;

   // Assign values to all three.
   str1 = "ABC";
   str2 = "DEF";
   str3 = str1 + str2;

   // Use subscripts to display str3 one character
   // at a time.
   for (int x = 0; x < str3.size(); x++)
      cout << str3[x];
   cout << endl;
```

### 程序 10-19（续）

```
22 // Compare str1 with str2.
23 if (str1 < str2)
24 cout << "str1 is less than str2\n";
25 else
26 cout << "str1 is not less than str2\n";
27
28 return 0;
29 }
```

### 程序输出

ABCDEF
str1 is less than str2

表 10-7 列出了 string 类的许多成员函数及其重载形式。在示例中，假设 theString 是 string 对象的名称。

### 表 10-7

| 成员函数示例 | 说明 |
| :--- | :--- |
| `theString.append(n, 'z');` | 将 n 个 'z' 追加到 `theString`。 |
| `theString.append(str);` | 将 `str` 追加到 `theString`。`str` 可以是 string 对象或字符数组。 |
| `theString.append(str, n);` | 将字符数组 `str` 的前 n 个字符追加到 `theString`。 |
| `theString.append(str, x, n);` | 将从位置 x 开始的 `str` 中的若干个字符追加到 `theString`。如果 `theString` 太小，函数会尽可能多地复制字符。 |
| `theString.assign(n, 'z');` | 将 n 个 'z' 赋值给 `theString`。 |
| `theString.assign(str);` | 将 `str` 赋值给 `theString`。`str` 可以是 string 对象或字符数组。 |
| `theString.assign(str, n);` | 将字符数组 `str` 的前 n 个字符赋值给 `theString`。 |
| `theString.assign(str, x, n);` | 将从位置 x 开始的 `str` 中的若干个字符赋值给 `theString`。如果 `theString` 太小，函数会尽可能多地复制字符。 |
| `theString.at(x);` | 返回 `string` 中位置 x 处的字符。 |
| `theString.begin();` | 返回指向 `string` 中第一个字符的迭代器。 |
| `theString.c_str();` | 返回一个字符数组，其中包含以空字符结尾的字符串，如 `theString` 中存储的那样。 |
| `theString.capacity();` | 返回为 `string` 分配的存储空间的大小。 |
| `theString.clear();` | 通过删除 `string` 中存储的所有字符来清除它。 |

