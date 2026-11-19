
### 4.3.4 在char和数值类型之间转换

字符可以转换为任何数值类型，反之亦然。当整数转换为字符时，只使用其低8位数据；其余部分被忽略。例如，

```
char c = 0xFF41; // The lower 8 bits hex code 41 is assigned to c
cout << c; // variable c is character A
```

当浮点值转换为字符时，浮点值首先转换为int，然后再转换为char。

```
char c = 65.25; // 65 is assigned to variable c
cout << c; // variable c is character A
```

当字符转换为数值类型时，字符的ASCII码被转换为指定的数值类型。例如：

```
int i = 'A'; // The ASCII code of character A is assigned to i
cout << i; // variable i is 65
```

### 对字符的数值运算

char类型被视为字节大小的整数。所有数值运算符都可以应用于char操作数。如果另一个操作数是数字或字符，char操作数会自动转换为数字。例如，以下语句

```
// The ASCII code for '2' is 50 and for '3' is 51
int i = '2' + '3';
cout << i << " is " << i << endl; // i is now 101
int j = 2 + 'a'; // The ASCII code for 'a' is 97
cout << "j is " << j << endl;
cout << "j is " << (char)j << " is the ASCII code for character " << static_cast<char>(j) << endl;
```

### 显示

```
i is 101
j is 99
99 is the ASCII code for character c
```

请注意，static_cast<char>(value)运算符显式地将数值转换为字符。

如表4.4所示，小写字母的ASCII码是从'a'的ASCII码开始的连续整数，然后是'b'、'c'、...和'z'。大写字母和数字字符也是如此。此外，'a'的ASCII码大于'A'的代码。你可以利用这些属性将大写字母转换为小写字母，或反之。清单4.2给出了一个程序，提示用户输入一个小写字母并找到其对应的大写字母。

### 清单4.2 ToUppercase.cpp

```
#include <iostream>
using namespace std;

int main()
{
    cout << "Enter a lowercase letter: ";
    char lowercaseLetter;
    cin >> lowercaseLetter;
    char uppercaseLetter =
    static_cast<char>('A' + (lowercaseLetter - 'a'));    convert to uppercase
    cout << "The corresponding uppercase letter is "
    << uppercaseLetter << endl;

    return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_149_0.png)

请注意，对于小写字母ch1及其对应的大写字母ch2，ch1 - 'a'与ch2 - 'A'相同。因此，ch2 = 'A' + ch1 - 'a'。因此，lowercaseLetter的对应大写字母是static_cast<char>('A' + (lowercaseLetter - 'a'))（第11行）。请注意，第10-11行可以替换为

```
char uppercaseLetter = 'A' + (lowercaseLetter - 'a');
```

由于uppercaseLetter被声明为char类型值，C++会自动将int值'A' + (lowercaseLetter - 'a')转换为char值。

### 4.3.5 比较和测试字符

两个字符可以使用关系运算符进行比较，就像比较两个数字一样。这是通过比较两个字符的ASCII码来完成的。例如，

- 'a' < 'b'为真，因为'a'的ASCII码（97）小于'b'的ASCII码（98）。
- 'a' < 'A'为假，因为'a'的ASCII码（97）大于'A'的ASCII码（65）。
- '1' < '8'为真，因为'1'的ASCII码（49）小于'8'的ASCII码（56）。

在程序中，你通常需要测试一个字符是否是数字、字母、大写字母或小写字母。例如，以下代码测试字符ch是否是大写字母。

```
if (ch >= 'A' && ch <= 'Z')
    cout << ch << " is an uppercase letter" << endl;
else if (ch >= 'a' && ch <= 'z')
    cout << ch << " is a lowercase letter" << endl;
else if (ch >= '0' && ch <= '9')
    cout << ch << " is a numeric character" << endl;
```

### 4.5 使用控制台打印语句确定'1'、'A'、'B'、'a'和'b'的ASCII码。使用打印语句确定十进制代码40、59、79、85和90对应的字符。使用打印语句确定十六进制代码40、5A、71、72和7A对应的字符。

### 4.6 以下是否是字符的正确字面量？

- 'I', '\t', '&', '\b', '\n'

### 4.7 如何显示字符\\和\"？

### 4.8 显示以下代码的输出：

```
int i = '1';
int j = '1' + '2';
int k = 'a';
char c = 90;
cout << i << " " << j << " " << k << " " << c << endl;
```

### 4.9 显示以下代码的输出：

```
char c = 'A';
int i = c;
float f = 1000.34f;
int j = f;
double d = 1000.34;
int k = d;
int l = 97;
char ch = l;
cout << c << endl;
cout << i << endl;
cout << f << endl;
cout << j << endl;
cout << d << endl;
cout << k << endl;
cout << l << endl;
cout << ch << endl;
```

### 4.10 显示以下程序的输出：

```
#include <iostream>
using namespace std;
int main()
{
   char x = 'a';
   char y = 'c';
   cout << ++x << endl;
   cout << y++ << endl;
   cout << (x - y) << endl;
   return 0;
}
```

### 4.4 案例研究：生成随机字符

![](img/ee1edca5e149dc7b6a059a942086b278_150_0.png)

字符使用整数编码。生成随机字符就是生成一个整数。

计算机程序处理数值数据和字符。你已经看到了许多涉及数值数据的示例。理解字符及其处理方法也很重要。本节给出生成随机字符的示例。

每个字符都有一个介于0和127之间的唯一ASCII码。生成随机字符就是生成一个介于0和127之间的随机整数。在第3.9节中，你学习了如何生成随机数。请回顾，你可以使用srand(seed)函数设置种子，并使用rand()返回一个随机整数。你可以用它来编写一个简单的表达式，以生成任何范围内的随机数。例如，

```
rand() % 10  Returns a random integer between 0 and 9.
```

```
50 + rand() % 50  Returns a random integer between 50 and 99.
```

一般来说，

```
a + rand() % b  Returns a random number between a and a + b, excluding a + b.
```

因此，你可以使用以下表达式生成介于0和127之间的随机整数：

```
rand() % 128
```

现在让我们考虑如何生成一个随机小写字母。小写字符的ASCII码是从'a'的代码开始的连续整数，然后是'b'、'c'、...和'z'。'a'的代码是

```
static_cast<int>('a')
```

因此，介于static_cast<int>('a')和static_cast<int>('z')之间的随机整数是

```
static_cast<int>('a') +
rand() % (static_cast<int>('z') - static_cast<int>('a') + 1)
```

请回顾，所有数值运算符都可以应用于char操作数。如果另一个操作数是数字或字符，char操作数会被转换为数字。因此，前面的表达式可以简化如下：

```
('a' + rand() % ('z' - 'a' + 1))
```

一个随机小写字母是

```
static_cast<char>('a' + rand() % ('z' - 'a' + 1))
```

为了概括上述讨论，任何两个字符ch1和ch2（ch1 < ch2）之间的随机字符可以按以下方式生成：

```
static_cast<char>(ch1 + rand() % (ch2 - ch1 + 1))
```

这是一个简单但有用的发现。清单4.3给出了一个程序，提示用户输入两个字符x和y（x < y），并显示x和y之间的随机字符。

### 清单4.3 DisplayRandomCharacter.cpp

```
#include <iostream>
#include <cstdlib>
using namespace std;

int main()
{
  cout << "Enter a starting character: ";
  char startChar;
  cin >> startChar;

  cout << "Enter an ending character: ";
  char endChar;
  cin >> endChar;

  // Get a random character
  char randomChar = static_cast<char>(startChar + rand() %
      (endChar - startChar + 1));

  cout << "The random character between " << startChar << " and "
      << endChar << " is " << randomChar << endl;

  return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_152_0.png)

该程序提示用户输入一个起始字符（第9行）和一个结束字符（第13行）。它在第16-17行获取这两个字符之间的随机字符（可能包含这两个字符）。

### 4.11 如果起始字符和结束字符的输入相同，程序会显示什么随机字符？

### 4.5 案例研究：猜测生日

猜测生日是一个有趣的问题，有一个简单的编程解决方案。你可以通过问五个问题来确定朋友出生的日期。每个问题都询问日期是否在以下五个数字集合中的一个。

| 集合1 | 集合2 | 集合3 | 集合4 | 集合5 |
|---|---|---|---|---|
| 1 3 5 7 ... 31 | 2 3 6 7 ... 31 | 4 5 6 7 ... 31 | 8 9 10 11 ... 31 | 16 17 18 19 ... 31 |
| 9 11 13 15 ... | 10 11 14 15 ... | 12 13 14 15 ... | 12 13 14 15 ... | 20 21 22 23 ... |
| 17 19 21 23 ... | 18 19 22 23 ... | 20 21 22 23 ... | 24 25 26 27 ... | 24 25 26 27 ... |
| 25 27 29 31 ... | 26 27 30 31 ... | 28 29 30 31 ... | 28 29 30 31 ... | 28 29 30 31 ... |

生日是日期出现的集合中第一个数字之和。例如，如果生日是19，它出现在集合1、集合2和集合5中。这三个集合中的第一个数字是1、2和16。它们的和是19。

清单4.4给出了一个程序，提示用户回答日期是否在集合1（第10-16行）、集合2（第22-28行）、集合3（第34-40行）、集合4（第46-52行）和集合5（第58-64行）中。如果数字在集合中，程序将集合中的第一个数字添加到day（第19、31、43、55、67行）。

### 清单4.4 GuessBirthday.cpp

```
#include <iostream>

using namespace std;
int main()
```
