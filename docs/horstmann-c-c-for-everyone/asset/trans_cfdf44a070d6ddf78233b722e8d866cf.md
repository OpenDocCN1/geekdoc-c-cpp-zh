
计算并将最后两个数相加得到下一个数，直到达到所需的条目；序列中的任何值都不会被计算两次。

如果你模仿铅笔和纸的过程，那么你会得到以下程序：

## ch11/fibloop.cpp

```
#include <iostream>

using namespace std;
/**
 * Computes a Fibonacci number.
 * @param n an integer
 * @return the nth Fibonacci number
 */
int fib(int n)
{
   if (n < 2) { return 1; }
   int fold = 1;
   int fold2 = 1;
   int fnew;
   for (int i = 3; i <= n; i++)
   {
      fnew = fold + fold2;
      fold2 = fold;
      fold = fnew;
   }
   return fnew;
}

int main()
{
   cout << "Enter n: ";
   int n;
   cin >> n;
   int f = fib(n);
   cout << "fib(" << n << ") = " << f << endl;
   return 0;
}
```

此程序中的 fib 函数运行速度比递归版本快得多。

在这个 fib 函数的示例中，递归解决方案易于编程，因为它严格遵循数学定义，但运行速度远慢于迭代解决方案，因为它多次计算了许多中间结果。

你总能通过将递归解决方案改为循环来加速吗？通常，迭代解决方案和递归解决方案的性能基本相同。例如，以下是回文测试的迭代解决方案：

```
bool is_palindrome(string s)
{
   int start = 0;
   int end = s.length() - 1;
   while (start < end)
   {
      if (s[start] != s[end]) { return false; }
      start++;
      end--;
   }
   return true;
}
```

此解决方案保留两个索引变量：start 和 end。start 索引从字符串开头开始，end 索引从字符串末尾开始。每当 start 和 end 处的字符匹配时，start 索引递增，end 索引递减。当两个索引变量相遇时，迭代停止。

迭代和递归做的工作基本相同。由于回文有 n 个字符，迭代执行 n / 2 次循环，每次比较一对字符。同样，递归解决方案调用自身 n / 2 次，因为每一步都会比较并移除两个字符。

在这种情况下，迭代解决方案通常会快一些，因为每个递归函数调用都需要一定的处理器时间。原则上，如果递归函数调用遵循简单模式，聪明的编译器可以避免它们，但大多数编译器并不这样做。从这个角度来看，迭代解决方案更可取。

> 在许多情况下，递归解决方案比迭代解决方案更容易理解和正确实现。

通常，递归解决方案比其迭代对应物更容易理解和正确实现。递归解决方案具有一种优雅和思想的简洁性，使其更具吸引力。正如计算机科学家（也是 PostScript 图形描述语言 GhostScript 解释器的创建者）L. Peter Deutsch 所说：“迭代是人类的，递归是神圣的。”

![](img/a735f9b626e35f219906b2e4385b73b7_523_0.png)

- 13. 递归计算三角数（如第 11.1 节所示）更快，还是使用计算 1 + 2 + 3 + ... + side_length 的循环更快？
- 14. 你可以使用循环计算阶乘函数，使用定义 n! = 1 x 2 x ... x n，也可以使用递归，使用定义 0! = 1 和 n! = (n - 1) x n。在这种情况下，递归方法效率低下吗？
- 15. 要计算数组中值的总和，你可以将数组从中间分开，递归计算两半的和，然后将结果相加。将此算法的性能与添加值的循环进行比较。

**练习** 现在你可以尝试本章末尾的这些练习：R11.9, R11.10, P11.5。

## 11.5 排列

在本节中，我们将考虑一个更复杂的递归示例，用简单的循环很难对其进行编程。我们的任务是生成字符串的所有排列。排列只是字母的重新排列。例如，字符串 "eat" 有六个排列（包括原字符串本身）：

```
"eat"
"eta"
"aet"
"ate"
"tea"
"tae"
```

我们将开发一个函数

```
vector<string> generate_permutations(string word)
```

该函数生成单词的所有排列。

以下是使用该函数的方法。以下代码显示字符串 "eat" 的所有排列：

```
vector<string> v = generate_permutations("eat");
for (int i = 0; i < v.size(); i++)
{
   cout << v[i] << endl;
}
```

现在你需要一种递归生成排列的方法。考虑字符串 "eat" 并简化问题。首先，生成所有以字母 'e' 开头的排列，然后是以 'a' 开头的排列，最后是以 't' 开头的排列。如何生成以 'e' 开头的排列？你需要知道子串 "at" 的排列。但这与生成所有排列的问题相同，只是输入更简单，即较短的字符串 "at"。使用递归生成子串 "at" 的排列。你将得到以下字符串：

- "at"
- "ta"

对于较简单问题的每个结果，在前面加上字母 'e'。现在你有了所有以 'e' 开头的 "eat" 排列，即

- "eat"
- "eta"

接下来，将注意力转移到以 'a' 开头的 "eat" 排列。你必须创建剩余字母 "et" 的排列，即

- "et"
- "te"

在字符串前面加上字母 'a'，得到

- "aet"
- "ate"

以同样的方式生成以 't' 开头的排列。

这就是主意。要实现它，你必须实现一个遍历单词字符位置的循环。每次循环迭代都会创建一个省略当前位置的较短单词：

```
vector<string> generate_permutations(string word)
{
   vector<string> result;
   ...
   for (int i = 0; i < word.length(); i++)
   {
      string shorter_word = word.substr(0, i) + word.substr(i + 1);
      ...
   }
   return result;
}
```

下一步是计算较短单词的排列。

```
vector<string> shorter_permutations = generate_permutations(shorter_word);
```

对于较短排列的每一个，添加被省略的字母：

```
for (int j = 0; j < shorter_permutations.size(); j++)
{
    string longer_word = word[i] + shorter_permutations[j];
    result.push_back(longer_word);
}
```

排列生成算法是递归的——它利用了我们可以生成较短单词排列这一事实。递归何时停止？最简单的字符串是空字符串，它只有一个排列——它自身。

```
vector<string> generate_permutations(string word)
{
    vector<string> result;
    if (word.length() == 0)
    {
        result.push_back(word);
        return result;
    }
    ...
}
```

对于生成排列，使用递归比使用迭代容易得多。

你能在不使用递归的情况下生成排列吗？没有明显的方法来编写遍历所有排列的循环。练习 P11.13 表明存在迭代解决方案，但它比递归算法难以理解得多。

以下是完整的排列程序：

## ch11/permute.cpp

```
#include <iostream>
#include <string>
#include <vector>

using namespace std;

/*
Generates all permutations of the characters in a string.
@param word a string
@return a vector that is filled with all permutations
of the word
*/
vector<string> generate_permutations(string word)
{
    vector<string> result;
    if (word.length() == 0)
    {
        result.push_back(word);
        return result;
    }

    for (int i = 0; i < word.length(); i++)
    {
        string shorter_word = word.substr(0, i)
            + word.substr(i + 1);
        vector<string> shorter_permutations
            = generate_permutations(shorter_word);
        for (int j = 0; j < shorter_permutations.size(); j++)
{

