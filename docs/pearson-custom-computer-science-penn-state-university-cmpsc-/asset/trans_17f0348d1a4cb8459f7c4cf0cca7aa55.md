

这告诉我们如何解决 n 等于 0 时的问题，但当 n 大于 0 时我们该怎么办？这就是递归情况，也就是我们使用递归来解决的问题部分。我们这样表达：

如果 n > 0 则 factorial(n) = n × factorial(n - 1)

这说明如果 n 大于 0，n 的阶乘等于 n 乘以 n - 1 的阶乘。注意递归调用如何作用于问题的缩减版本 n - 1。因此，我们计算数字阶乘的递归规则可能如下所示：

- 如果 n = 0 则 factorial(n) = 1
- 如果 n > 0 则 factorial(n) = n × factorial(n - 1)

以下伪代码展示了我们如何将阶乘算法实现为递归函数：

```
factorial(n)
if n is 0 then
    return 1.
else
    return n times the factorial of n - 1.
end factorial.
```

以下是此类函数的 C++ 代码：

```
int factorial(int n)
{
    if (n == 0)
        return 1;    // Base case
    else
        return n * factorial(n - 1); // Recursive case
}
```

程序 3 演示了递归阶乘函数。

## Program 3

```
// This program demonstrates a recursive function to
// calculate the factorial of a number.
#include <iostream>
using namespace std;

// Function prototype
int factorial(int);

int main()
{
    int number;

(program continues)
```

## Program 3 (continued)

// Get a number from the user.
cout << "Enter an integer value and I will display\n";
cout << "its factorial: ";
cin >> number;

// Display the factorial of the number.
cout << "The factorial of " << number << " is ";
cout << factorial(number) << endl;
return 0;
}

//////////////////////////////////////////////////////////////
// Definition of factorial. A recursive function to calculate *
// the factorial of the parameter n. *
//////////////////////////////////////////////////////////////
int factorial(int n)
{
   if (n == 0)
      return 1;      // Base case
   else
      return n * factorial(n - 1); // Recursive case
}
```

## 程序输出，示例输入以粗体显示

Enter an integer value and I will display
its factorial: 4 [Enter]
The Factorial of 4 is 24

在程序的示例运行中，阶乘函数被调用，参数 4 传递给 n。因为 n 不等于 0，if 语句的 else 子句执行第 34 行的以下语句：

return n * factorial(n - 1);

虽然这是一条 return 语句，但它不会立即返回。在确定返回值之前，必须先确定 factorial(n - 1) 的值。阶乘函数被递归调用，直到第五次调用，此时 n 参数将被设置为零。图 3 中的图示说明了函数每次调用期间 n 的值和返回值。

这个图示说明了为什么递归算法必须在每次递归调用时缩减问题。最终，递归必须停止才能得到解决方案。如果每次递归调用都作用于问题的较小版本，那么递归调用就会朝着基本情况方向发展。基本情况不需要递归，因此它停止了递归调用链。

通常，通过在每次递归调用时使一个或多个参数的值变小来缩减问题。在我们的阶乘函数中，参数 n 的值在每次递归调用时都会更接近 0。当参数达到 0 时，函数返回一个值而不进行另一次递归调用。

## Figure 3

![](img/ea048bc65e8ee21d98a0fbb890f80641_668_0.png)

函数最初从 main 函数调用。

第二次到第五次调用是递归调用。

## 示例：使用递归计算字符

让我们来看另一个递归的简单示例。以下函数计算特定字符在字符串中出现的次数。行号来自程序 4，我们将稍后对其进行检查。

```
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

- search: 要搜索并计数的字符
- str: 包含要搜索的字符串的 string 对象
- subscript: 搜索的起始下标

当此函数检查字符串中的一个字符时，存在三种可能性：

- 已到达字符串的末尾。这是基本情况，因为没有更多字符可供搜索。
- 找到与搜索字符匹配的字符。这是递归情况，因为我们仍需搜索字符串的其余部分。
- 找到与搜索字符不匹配的字符。这也是递归情况，因为我们仍需搜索字符串的其余部分。

让我们更仔细地查看代码。第 31 行的第一个 if 语句确定是否已到达字符串的末尾：

```
if (subscript >= str.length())
```

到达字符串末尾是问题的基本情况。如果已到达字符串末尾，函数返回 0，表示找到了 0 个匹配字符。否则，将执行第 36 至 42 行的以下 else if 子句：

```
else if (str[subscript] == search)
{
   // Recursive case: A matching character was found.
   // Return 1 plus the number of times the search
   // character appears in the rest of the string.
   return 1 + numChars(search, str, subscript+1);
}
```

如果 str[subscript] 包含搜索字符，那么我们已找到一个匹配字符。但由于尚未到达字符串末尾，我们必须继续搜索字符串的其余部分以查找更多匹配字符。因此，此时函数执行递归调用。return 语句返回 1 加上搜索字符在字符串中从 subscript+1 开始出现的次数。本质上，此语句返回 1 加上搜索字符在字符串其余部分出现的次数。

最后，如果 str[subscript] 不包含搜索字符，将执行第 43 至 49 行的以下 else 子句：

```
else
{
    // Recursive case: A character that does not match the
    // search character was found. Return the number of times
    // the search character appears in the rest of the string.
    return numChars(search, str, subscript+1);
}
```

第 48 行的 return 语句进行递归调用以搜索字符串的其余部分。本质上，此代码返回搜索字符在字符串其余部分出现的次数。程序 4 演示了该函数。

## Program 4

```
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
    // 'd' appears in the string. "
    cout << "The letter d appears "
         << numChars('d', str, 0) << " times.\n";

    return 0;
}

//////////////////////////////////////////////////////////////
// Function numChars. This recursive function *
// counts the number of times the character *
// search appears in the string str. The search *
// begins at the subscript stored in subscript. *
//////////////////////////////////////////////////////////////
int numChars(char search, string str, int subscript)
{
    if (subscript >= str.length())
    {
        // Base case: The end of the string is reached.
        return 0;
    }
    else if (str[subscript] == search)
```

