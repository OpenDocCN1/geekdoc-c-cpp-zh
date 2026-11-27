

逐个比较第一个操作数中的每个字符与第二个操作数中对应位置的字符。如果两个字符串对象中的所有字符都匹配，则两个字符串相等。如果对应位置的两个字符不匹配，可以确定其他关系。如果第一个操作数中第一个不匹配的字符小于第二个操作数中其对应字符，则第一个操作数小于第二个操作数。同样，如果第一个操作数中第一个不匹配的字符大于其对应字符，则第一个操作数大于第二个操作数。

例如，假设程序有以下定义：

```
string name1 = "Mary";
string name2 = "Mark";
```

name1 中的值 "Mary" 大于 name2 中的值 "Mark"。这是因为 name1 中的前三个字符与 name2 中的前三个字符具有相同的 ASCII 值，但 "Mary" 第四位的 'y' 具有比 "Mark" 中对应位置的 'k' 更大的 ASCII 值。

可以使用任何关系运算符来比较两个字符串对象。以下是 name1 和 name2 的一些有效比较。

```
name1 > name2     // true
name1 <= name2    // false
name1 != name2    // true
```

当然，字符串对象也可以与字符串字面量进行比较：

```
name1 < "Mary Jane" // true
```

程序 4-21 进一步演示了如何将关系运算符与字符串对象一起使用。

### 程序 4-21

```
1 // This program uses relational operators to compare a string
2 // entered by the user with valid stereo part numbers.
3
4 #include <iostream>
5 #include <iomanip>
6 #include <string>
7 using namespace std;
8
9 int main()
10 {
11    const double PRICE_A = 249.0,
12                 PRICE_B = 299.0;
13
14    string partNum; // Holds a stereo part number
15
16    // Display available parts and get the user's selection
17    cout << "The stereo part numbers are:\n"
18         << "   Boom Box: part number S-29A \n"
19         << "   Shelf Model: part number S-29B \n"
20         << "   Enter the part number of the stereo you\n"
21         << "   wish to purchase: ";
22 cin >> partNum;
// Set the numeric output formatting
cout << fixed << showpoint << setprecision(2);

// Determine and display the correct price
if (partNum == "S-29A")
    cout << "The price is $" << PRICE_A << endl;
else if (partNum == "S-29B")
    cout << "The price is $" << PRICE_B << endl;
else
    cout << partNum << " is not a valid part number.\n";
return 0;
}
```

### 程序输出（示例输入以粗体显示）

立体声部件编号如下：
Boom Box：部件编号 S-29A
Shelf Model：部件编号 S-29B
输入您希望购买的立体声的部件编号：
S-29A [Enter]
价格为 $249.00

### 检查点

- 4.22 指出以下每个关系表达式是真还是假。如有必要，请参阅附录 B 中的 ASCII 表。
  - A) 'a' == 'z'
  - B) 'a' <= 'z'
  - C) '5' < '7'
  - D) 'a' < 'A'
  - E) '1' == 1
  - F) '1' == 49

- 4.23 指出以下每个关系表达式是真还是假。如有必要，请参阅附录 B 中的 ASCII 表。
  - A) "BILL" == "BILL"
  - B) "Bill" < "BILL"
  - C) "Bill" < "Bob"
  - D) "189" > "23"
  - E) "189" > "Bill"
  - F) "Mary" < "MaryEllen"
  - G) "MaryEllen" < "Mary Ellen"

## 4.13 条件运算符

概念：您可以使用条件运算符创建类似于 if/else 语句的短表达式。

条件运算功能强大且独特。它提供了一种表示简单 if/else 语句的简写方法。该运算符由问号 (?) 和冒号 (:) 组成。其格式是：

```
expression ? expression : expression;
```

以下是使用条件运算符的语句示例：

```
x < 0 ? y = 10 : z = 20;
```

上述语句称为条件表达式，由 ? 和 : 符号分隔的三个子表达式组成。这些表达式是 x < 0、y = 10 和 z = 20，如下图所示：

![](img/cb50af9c16179642c9b2f83307a76847_226_0.png)

> 注意：由于它有三个操作数，条件运算符被视为三元运算符。

上述条件表达式执行的操作与以下 if/else 语句相同：

```
if (x < 0)
    y = 10;
else
    z = 20;
```

条件表达式中问号之前的部分是要测试的表达式。它类似于 if 语句括号中的表达式。如果表达式为真，则执行 ? 和 : 之间的语句部分。否则，执行 : 之后的部分。图 4-10 说明了三个子表达式所起的作用。

### 图 4-10

![](img/cb50af9c16179642c9b2f83307a76847_226_1.png)

如果有帮助，您可以在子表达式周围加上括号，如下所示：

```
( x < 0 ) ? ( y = 10 ) : ( z = 20 );
```

### 使用条件表达式的值

请记住，在 C++ 中，所有表达式都有值，这包括条件表达式。如果第一个子表达式为真，则条件表达式的值是第二个子表达式的值。否则，它是第三个子表达式的值。以下是使用条件表达式的值的赋值语句示例：

```
a = x > 100 ? 0 : 1;
```

赋给 a 的值将是 0 或 1，具体取决于 x 是否大于 100。该语句可以表示为以下 if/else 语句：

```
if (x > 100)
    a = 0;
else
    a = 1;
```

程序 4-22 可用于帮助顾问计算她的费用。她的费率是每小时 50.00 美元，但最低收费为五个小时。条件运算符用于一条语句中，以确保小时数不会低于五个小时。

### 程序 4-22

```
// This program calculates a consultant's charges at $50
// per hour, for a minimum of 5 hours. The ?: operator.
// adjusts hours to 5 if less than 5 hours were worked.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const double PAY_RATE = 50.0; // Hourly pay rate
   const int MIN_HOURS = 5; // Minimum billable hours
   double hours, // Hours worked
          charges; // Total charges

   // Get the hours worked.
   cout << "How many hours were worked? ";
   cin >> hours;

   // Determine the hours to charge for.
   hours = hours < MIN_HOURS ? MIN_HOURS : hours;

   // Calculate and display the charges.
   charges = PAY_RATE * hours;
   cout << fixed << showpoint << setprecision(2)
        << "The charges are $" << charges << endl;
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

工作了多少小时？10 [Enter]
费用为 $500.00

### 程序输出（示例输入以粗体显示）

工作了多少小时？2 [Enter]
费用为 $250.00

请注意，在第 11 行中定义了一个名为 MIN_HOURS 的常量，用于表示最小小时数，即 5 小时。以下是第 20 行中的语句，包含条件表达式：

```
hours = hours < MIN_HOURS ? MIN_HOURS : hours;
```

如果 hours 中的值小于 5，则 5 将存储在 hours 中。否则，hours 被赋予其已有的值。hours 变量在用于下一条语句（用于计算顾问费用）时，其值不会小于 5。

如您所见，条件运算符使您能够将决策能力封装在一行简洁的代码中。稍加想象，它可以应用于许多其他编程问题。例如，请考虑以下语句：

```
cout << "Your grade is: " << (score < 60 ? "Fail." : "Pass.");
```

如果使用 if/else 语句，上述语句将写成如下形式：

```
if (score < 60)
    cout << "Your grade is Fail.";
else
    cout << "Your grade is Pass.";
```

> 注意：条件表达式周围加上括号是因为 << 运算符的优先级高于 ?: 运算符。如果没有括号，仅表达式 score < 60 的值会被发送到 cout。

### 检查点

4.24 将以下 if/else 语句重写为条件表达式：

- A) if (x > y)
     z = 1;
   else
     z = 20;

- B) if (temp > 45)
     population = base * 10;
   else
     population = base * 2;

- C) if (hours > 40)
     wages *= 1.5;
   else
     wages *= 1;

- D) if (result >= 0)
     cout << "The result is positive\n";
   else
     cout << "The result is negative.\n";

