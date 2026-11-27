

## 字符

| 字符 | ASCII值 |
| :--- | :--- |
| 空格 | 32 |
| ! | 33 |
| " | 34 |
| # | 35 |
| $ | 36 |
| % | 37 |
| & | 38 |
| ' | 39 |
| ( | 40 |
| ) | 41 |
| * | 42 |
| + | 43 |
| , | 44 |
| - | 45 |
| . | 46 |
| / | 47 |
| 0-9 | 48-57 |
| : | 58 |
| ; | 59 |
| < | 60 |
| = | 61 |
| > | 62 |
| ? | 63 |
| @ | 64 |
| A-Z | 65-90 |
| [ | 91 |
| \\ | 92 |
| ] | 93 |
| ^ | 94 |
| _ | 95 |
| ` | 96 |
| a-z | 97-122 |
| { | 123 |
| \| | 124 |
| } | 125 |
| ~ | 126 |
| DEL | 127 |

请注意，每个字符，甚至空格，都有与之关联的ASCII码。还要注意，表示数字的字符（如'1'或'7'）的ASCII码与该数字的值不同。附录A包含一个完整表格，列出了所有字符的ASCII值，该表格可在附录A中找到。

当比较两个字符时，实际比较的是它们的ASCII值。'a' < 'b' 因为 'a' 的ASCII值（65）小于 'b' 的ASCII值（66）。同样，'1' < '2' 因为 '1' 的ASCII值（49）小于 '2' 的ASCII值（50）。然而，如表4-11所示，小写字母的ASCII值高于大写字母，因此 'a' > 'Z'。程序4-20展示了如何使用关系运算符比较字符。请注意，菜单选项现在是字母。

## 程序 4-20

```
// This menu-driven program shows how relational operators can be
// used to compare characters. Character inputs are tested to make
// sure they are within the set of legal menu choices.
#include <iostream>
#include <iomanip>
#include <cctype>
using namespace std;

int main()
{
    // Constants for membership rates
    const double ADULT_RATE = 40.0;
    const double CHILD_RATE = 20.0;
    const double SENIOR_RATE = 30.0;

    int choice; // Menu choice
    int months; // Number of months
    double charges; // Monthly charges

    // Display the menu and get the user's choice
    cout << "\n\tHealth Club Membership Menu\n\n"
    cout << "\t1. Standard Adult Membership\n"
    cout << "\t2. Child Membership\n"
    cout << "\t3. Senior Citizen Membership\n"
    cout << "\t4. Quit the Program\n"
    cout << "\tEnter your choice: ";
    cin >> choice;

    // Set the numeric output formatting
    cout << fixed << showpoint << setprecision(2);

    if (choice != 4) // If choice is > 1
    {
    cout << "\nThe valid choices are A through D.\n";
    cout << "Run the program again and select one of those.\n";
    }
    else if (choice == 'A')
    {
    cout << "For how many months? ";
    cin >> months;
    charges = months * ADULT_RATE;
    cout << "The total charges are $" << charges << endl;
    }
else if {choice = 'B'} then
    begin
        writeln ('For how many months? ');
        readln (months);
        charges := months * SENIOR_RATE;
        writeln ('The total charges are $' :5: charges :8:endl);
    end
else if {choice = 'C'} then
    begin
        writeln ('For how many months? ');
        readln (months);
        charges := months * SENIOR_RATE;
        writeln ('The total charges are $' :5: charges :8:endl);
    end
return 0;
}
```

程序输出（示例输入以粗体显示）
健身俱乐部会员菜单
A. 标准成人会员
B. 儿童会员
C. 老年公民会员
D. 退出程序
请输入您的选择：[Enter]
为多少个月？[Enter]
总费用：$110.00

## 比较字符串对象

字符串对象也可以使用关系运算符进行比较。与单个字符一样，当比较两个字符串时，实际比较的是构成字符串的字符的ASCII值。例如，假设程序中存在以下定义：

```
string name1 = "MCC";
string name2 = "MCD";
```

对象 name1 被认为小于对象 name2，因为字符 'ABC' 在字母表中排在字符 'XYZ' 之前（具有较低的ASCII值）。因此，以下 if 语句将导致消息 'name1 is less than name2' 在屏幕上显示。

```
if (str1 < str2)
writeln ('str1 is less than str2.')
```

逐个字符地，第一个操作数中的每个字符都与第二个操作数中对应位置的字符进行比较。如果两个字符串中的所有字符都匹配，则两个字符串相等。如果对应位置的两个字符不匹配，可以确定其他关系。如果第一个操作数中第一个不匹配的字符小于第二个操作数中其对应的字符，则第一个操作数小于第二个操作数。同样，如果第一个操作数中第一个不匹配的字符大于第二个操作数中其对应的字符，则第一个操作数大于第二个操作数。

例如，假设程序有以下定义：

```
string name1 = 'Mary';
string name2 = 'Mark';
```

name1 中的值 'Mary' 大于 name2 中的值 'Mark'。这是因为 name1 中的前三个字符与 name2 中的前三个字符具有相同的ASCII值，但 'Mary' 第四位的 'y' 具有比 'Mark' 中对应位置的 'k' 更大的ASCII值。

任何关系运算符都可以用来比较两个字符串对象。以下是 name1 和 name2 的一些有效比较。

- name1 > name2 // 真
- name1 < name2 // 假
- name1 = name2 // 假

字符串对象当然也可以与字符串常量进行比较。

程序 4-21 进一步演示了如何将关系运算符与字符串对象一起使用。

## 程序 4-21

```
// This program uses relational operators to compare a string
// entered by the user with valid stereo part numbers.
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

int main()
{
    const double PRICE_A = 249.0,
                 PRICE_B = 299.0;

    string partNumber; // Holds a stereo part number

    // Get the available parts and get the user's selection
    cout << "The stereo part numbers are:\n"
         << "Boom Box: part number S-29A, or\n"
         << "Shelf Model: part number S-29B\n"
         << "Enter the part number of the stereo you want:\n";
    cin >> partNumber;

    cout << "Wait to purchase.\n";

    // Set the numeric output formatting
// compute and display average
cout << fixed << showpoint << setprecision(2);
if (partNum == 91489)
   cout << "The price is $" << price << endl;
else if (partNum == 91489)
   cout << "The price is $" << price << endl;
else
   cout << partNum << " is not a valid part number.\n";
return 0;
}
```

程序输出（示例输入以粗体显示）
请输入零件编号：9-174
9-174 不是有效的零件编号。
请输入您要购买的立体声音响的零件编号：
9-294[Enter]
价格是 $949.99

注意：与字符串对象不同，C字符串不能使用关系运算符进行比较。要比较C字符串（即定义为字符数组的字符串），必须使用 strcmp 函数，该函数在第12章中介绍。

第12章。

## 检查点

4.29 指出以下每个关系表达式是真还是假。如有必要，请参阅附录A中的ASCII表。

- A) 'a' < 'z'
- B) 'a' == 'A'
- C) '9' < '7'
- D) 'a' < 'A'
- E) '1' == 1

F' | == 49

## 4.30 指出以下每个关系表达式是真还是假。如有必要，请参阅附录A中的ASCII表。

- A) "BILL" == "BILL"
- B) "BILL" < "BILL"
- C) "Bill" < "Bob"
- D) "189" > "23"
- E) "189" > "Bill"
- F) "Mary" < "MaryEllen"
- G) "MaryEllen" < "Mary Ellen"

## 4.11 条件运算符

概念：您可以使用条件运算符来创建类似于 if/else 语句的短表达式。

条件运算功能强大且独特。它提供了一种表达简单 if/else 语句的简写方法。该运算符由问号 (?) 和冒号 (:) 组成。其格式是

```
expression ? expression : expression;
```

以下是使用条件运算符的语句示例：

```
x < y ? z = 10 : z = 20;
```

此语句称为条件表达式，由 ? 和 : 符号分隔的三个子表达式组成。这些表达式是 x < y、z = 10 和 z = 20。

