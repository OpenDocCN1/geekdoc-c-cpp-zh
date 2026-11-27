

## 示例：使用递归计算字符数

让我们来看另一个递归的简单示例。以下函数用于统计特定字符在字符串中出现的次数。行号来自程序 19-4，我们稍后将对其进行检查。

```cpp
int numChars(char search, string str, int subscript)
{
   if (subscript >= str.length())
   {
      // Base case: The end of the string is reached.
      return 0;
   }
   else if (str[subscript] == search)
   {
      // Recursive case: A matching character was found.
      // Return 1 plus the number of times the search
      // character appears in the rest of the string.
      return 1 + numChars(search, str, subscript+1);
   }
   else
   {
      // Recursive case: A character that does not match the
      // search character was found. Return the number of times
      // the search character appears in the rest of the string.
      return numChars(search, str, subscript+1);
   }
}
```

该函数的参数为

- search：要搜索并计数的字符
- str：包含要搜索的字符串的字符串对象
- subscript：搜索的起始下标

当此函数检查字符串中的字符时，存在三种可能性：

- 已到达字符串的末尾。这是基本情况，因为没有更多字符可供搜索。
- 找到与搜索字符匹配的字符。这是递归情况，因为我们仍需搜索字符串的其余部分。
- 找到与搜索字符不匹配的字符。这也是递归情况，因为我们仍需搜索字符串的其余部分。

让我们更仔细地查看代码。第 31 行的第一个 if 语句确定是否已到达字符串的末尾：

```cpp
if (subscript >= str.length())
```

到达字符串末尾是问题的基本情况。如果已到达字符串末尾，函数返回 0，表示未找到匹配的字符。

否则，将执行第 36 至 42 行的以下 else if 子句：

```cpp
else if (str[subscript] == search)
{
 // Recursive case: A matching character was found.
 // Return 1 plus the number of times the search
 // character appears in the rest of the string.
 return 1 + numChars(search, str, subscript+1);
 }
```

如果 str[subscript] 包含搜索字符，则我们已找到一个匹配字符。但由于尚未到达字符串末尾，必须继续搜索字符串的其余部分以查找更多匹配字符。因此，此时函数执行递归调用。return 语句返回 1 加上搜索字符在字符串中从 subscript+1 开始出现的次数。本质上，此语句返回 1 加上搜索字符在字符串其余部分中出现的次数。

最后，如果 str[subscript] 不包含搜索字符，将执行第 33 至 49 行的以下 else 子句：

```cpp
else
{
 // Recursive case: A character that does not match the
 // search character was found. Return the number of times
 // the search character appears in the rest of the string.
 return numChars(search, str, subscript+1);
 }
```

第 48 行的 return 语句进行递归调用以搜索字符串的其余部分。本质上，此代码返回搜索字符在字符串其余部分中出现的次数。程序 19-4 演示了该函数。

## 程序 19-4

```cpp
// This program demonstrates a recursive function for counting
// the number of times a character appears in a string.
#include <iostream>
#include <string>
using namespace std;
// Function prototype
int numChars(char, string, int);
int main()
{
 string str = "abcdddef";
 // Display the number of times the letter
 // 'd' appears in the string.
 cout << "The letter d appears "
 << numChars('d', str, 0) << " times.\n";
 return 0;
}
```

### 程序 19-4（续）

```cpp
22 //***************************************************************
23 // Function numChars. This recursive function *
24 // counts the number of times the character *
25 // search appears in the string str. The search *
26 // begins at the subscript stored in subscript. *
27 //***************************************************************
28
29 int numChars(char search, string str, int subscript)
30 {
31 if (subscript >= str.length())
32 {
33 // Base case: The end of the string is reached.
34 return 0;
35 }
36 else if (str[subscript] == search)
37 {
38 // Recursive case: A matching character was found.
39 // Return 1 plus the number of times the search
40 // character appears in the rest of the string.
41 return 1 + numChars(search, str, subscript+1);
42 }
43 else
44 {
45 // Recursive case: A character that does not match the
46 // search character was found. Return the number of times
47 // the search character appears in the rest of the string.
48 return numChars(search, str, subscript+1);
49 }
50 }
```

### 程序输出

字母 d 出现 4 次。

## 直接递归和间接递归

迄今讨论的示例显示直接调用自身的递归函数。这称为 *直接递归*。程序中也有可能创建 *间接递归*。当函数 A 调用函数 B，而函数 B 又调用函数 A 时，就会发生这种情况。递归中甚至可能涉及多个函数。例如，函数 A 可能调用函数 B，函数 B 可能调用函数 C，而函数 C 调用函数 A。

## 检查点

- 19.1 如果递归函数从不返回，会发生什么情况？
- 19.2 递归函数的基本情况是什么？
- 19.3 以下程序将显示什么？

```cpp
#include <iostream>
using namespace std;

// Function prototype
void showMe(int arg);

int main()
{
    int num = 0;

    showMe(num);
    return 0;
}

void showMe(int arg)
{
    if (arg < 10)
        showMe(++arg);
    else
        cout << arg << endl;
}
```

- 19.4 直接递归和间接递归有什么区别？

## 19.3 侧重于问题求解和程序设计：递归 gcd 函数

**概念：** gcd 函数使用递归来查找两个数的最大公约数（GCD）。

我们下一个递归示例是计算两个数的最大公约数，即 GCD。使用欧几里得算法，两个正整数 x 和 y 的 GCD 为：

- gcd(x, y) = y；如果 y 能整除 x
- gcd(y, x) = x/y 的余数；否则

上述定义指出，如果 x/y 没有余数，则 x 和 y 的 GCD 为 y。否则，答案是 y 和 x/y 余数的 GCD。程序 19-5 显示了递归 C++ 实现：

## 程序 19-5

```cpp
// This program demonstrates a recursive function to calculate
// the greatest common divisor (gcd) of two numbers.
#include <iostream>
using namespace std;

// Function prototype
int gcd(int, int);
```

### 程序 19-5（续）

```cpp
int main()
{
   int num1, num2;
   // Get two numbers.
   cout << "Enter two integers: ";
   cin >> num1 >> num2;
   // Display the GCD of the numbers.
   cout << "The greatest common divisor of " << num1;
   cout << " and " << num2 << " is ";
   cout << gcd(num1, num2) << endl;
   return 0;
}
//***************************************************************
// Definition of gcd. This function uses recursion to *
// calculate the greatest common divisor of two integers. *
// passed into the parameters x and y. *
//***************************************************************
int gcd(int x, int y)
{
   if (x % y == 0)     // Base case
      return y;
   else
      return gcd(y, x % y); // Recursive case
}
```

程序输出（示例输入以粗体显示）
Enter two integers: **49 28** [回车]
The greatest common divisor of 49 and 28 is 7

## 19.4 侧重于问题求解和程序设计：递归定义问题的求解

概念：某些数学问题专为递归求解而设计。

某些数学问题专为递归求解而设计。一个著名的示例是 *斐波那契数* 的计算。斐波那契数以意大利数学家莱昂纳多·斐波那契（生于约 1170 年）命名，是以下序列：

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, ...

请注意，在第二个数字之后，系列中的每个数字都是前两个数字之和。斐波那契系列可以定义为

