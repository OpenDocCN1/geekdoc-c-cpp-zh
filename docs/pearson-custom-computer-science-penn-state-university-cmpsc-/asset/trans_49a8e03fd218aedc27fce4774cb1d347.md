

正如你所见，操作字符串对象与操作其他类型的变量类似。例如，程序 16 演示了如何使用 cin 从键盘读取一个值到字符串对象中。

## Program 16

```
// This program demonstrates how cin can read a string into
// a string class object.
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string name;

    cout << "What is your name? ";
    cin >> name;
    cout << "Good morning " << name << endl;
    return 0;
}
```

### 程序输出（示例输入以粗体显示）

你的名字是什么？Peggy [Enter]
早上好 Peggy

## 将一行输入读入字符串对象

如果要将一行输入（包含空格）读入字符串对象，请使用 getline() 函数。示例如下：

```
string name;
cout << "What is your name? ";
getline(cin, name);
```

getline() 函数的第一个参数是你希望从中读取输入的流对象的名称。上面的函数调用将 cin 对象传递给 getline()，因此该函数从键盘读取一行输入。第二个参数是字符串对象的名称。getline() 将读取的输入存储在此处。

## 比较和排序字符串对象

无需使用 strcmp 之类的函数来比较字符串对象。你可以使用 <、>、<=、>=、== 和 != 关系运算符。例如，假设程序中存在以下定义：

```
string set1 = "ABC";
string set2 = "XYZ";
```

对象 set1 被认为小于对象 set2，因为字符 "ABC" 在字母表中排在字符 "XYZ" 之前。因此，以下 if 语句将导致消息 "set1 is less than set2" 在屏幕上显示。

```
if (set1 < set2)
    cout << "set1 is less than set2\n";
```

关系运算符以类似于 strcmp 函数比较 C 字符串的方式对字符串对象进行比较。逐个字符地，第一个操作数中的每个字符与第二个操作数中相应位置的字符进行比较。如果两个字符串中的所有字符都匹配，则两个字符串相等。如果相应位置的两个字符不匹配，则可以确定其他关系。如果第一个操作数中不匹配的字符小于第二个操作数中对应的字符，则第一个操作数小于第二个操作数。同样，如果第一个操作数中不匹配的字符大于第二个操作数中对应的字符，则第一个操作数大于第二个操作数。

例如，假设程序有以下定义：

```
string name1 = "Mary";
string name2 = "Mark";
```

name1 中的值 "Mary" 大于 name2 中的值 "Mark"。这是因为 "Mary" 中的 "y" 的 ASCII 值大于 "Mark" 中的 "k"。

字符串对象也可以与 C 字符串使用关系运算符进行比较。假设 str 是一个字符串对象，以下所有都是有效的关系表达式：

- str > "Joseph"
- "Kimberly" < str
- str == "William"

## Program 17

```
// This program uses the == operator to compare the string entered
// by the user with the valid stereo part numbers.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main()
{
   const double APRICE = 249.0; // Price for part A
   const double BPRICE = 299.0; // Price for part B
   string partNum; // Part number

   cout << "The stereo part numbers are:\n";
   cout << "\tBoom Box, part number S147-29A\n";
   cout << "\tShelf Model, part number S147-29B\n";
   cout << "\tEnter the part number of the stereo you\n";
   cout << "\twish to purchase: ";
   cin >> partNum;
   cout << fixed << showpoint << setprecision(2);

   if (partNum == "S147-29A")
      cout << "The price is $" << APRICE << endl;
   else if (partNum == "S147-29B")
      cout << "The price is $" << BPRICE << endl;
   else
      cout << partNum << " is not a valid part number.\n";
   return 0;
}
```

## 程序 17（续）

### 程序输出（示例输入以粗体显示）

立体声部件编号如下：
Boom Box，部件编号 S147-29A
Shelf Model，部件编号 S147-29B
输入您希望购买的立体声的部件编号
：S147-29A [Enter]
价格为 $249.00

你也可以使用关系运算符对字符串对象进行排序。程序 18 演示了这一点。

## Program 18

```
// This program uses relational operators to alphabetically
// sort two strings entered by the user.
#include <iostream>
#include <string>
using namespace std;

int main ()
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
   {
      cout << name1 << endl << name2 << endl;
   }
   else if (name1 > name2)
   {
      cout << name2 << endl << name1 << endl;
   }
   else
   {
      cout << "You entered the same name twice\n";
   }
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

输入一个姓名（姓在前）：Smith, Richard [Enter]
输入另一个姓名：Jones, John [Enter]
以下是按字母顺序排列的姓名：
Jones, John
Smith, Richard

## 定义字符串对象的其他方式

定义字符串对象时，有多种方式可以对其进行初始化。表 6 显示了几个示例定义并对每个定义进行了说明。程序 19 演示了用字符串 "William Smith" 初始化的字符串对象。

## Program 19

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

你好 William Smith

## Table 6

| 定义 | 说明 |
|---|---|
| `string address;` | 定义一个名为 address 的空字符串对象。 |
| `string name("William Smith");` | 定义一个名为 name 的字符串对象，并用 “William Smith” 初始化。 |
| `string person1(person2);` | 定义一个名为 person1 的字符串对象，它是 person2 的副本。person2 可以是字符串对象或字符数组。 |
| `string set1(set2, 5);` | 定义一个名为 set1 的字符串对象，它被初始化为字符数组 set2 中的前五个字符。 |
| `string lineFull('z', 10);` | 定义一个名为 lineFull 的字符串对象，并用 10 个 ‘z’ 字符初始化。 |
| `string firstName(fullName, 0, 7);` | 定义一个名为 firstName 的字符串对象，并用字符串 fullName 的子串初始化。该子串长度为 7 个字符，从位置 0 开始。 |

请注意程序 19 中使用 = 运算符向字符串对象赋值（第 11 行）。字符串类支持多个运算符，如表 7 所述。

## Table 7

| 支持的运算符 | 说明 |
| :--- | :--- |
| >> | 从流中提取字符并将其插入字符串。字符会被复制，直到遇到空格或字符串末尾。 |
| << | 将字符串插入流中。 |
| = | 将右侧的字符串赋值给左侧的字符串对象。 |
| += | 将右侧字符串的副本追加到左侧的字符串对象。 |
| + | 返回一个由两个字符串操作数连接而成的字符串。 |
| [] | 实现数组下标表示法，如 name[x]。返回 x 位置字符的引用。 |
| 关系运算符 | 实现了每个关系运算符：< > <= >= == != |

程序 20 演示了一些字符串运算符。

## Program 20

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
   str3 += "GHI";
   cout << str3 << endl;
   return 0;
}
```

### 程序输出

ABC
DEF
ABCDEF
ABCDEFGHI

