

## 递归并非罪魁祸首

发现图 7-1 中给出的 **fib(n)** 实现效率极低时，许多人倾向于将手指指向递归，认为它是罪魁祸首。然而，斐波那契示例中的问题与递归 _本身_ 无关，而与使用递归的方式有关。通过采用不同的策略，可以编写 **fib** 函数的递归实现，其中图 7-2 揭示的大规模低效问题将完全消失。

在使用递归时，情况常常是如此：找到更高效解决方案的关键在于采用更通用的方法。斐波那契数列并非唯一由递推关系定义其项的数列

$t_n = t_{n-1} + t_{n-2}$

根据你选择前两项的方式，可以生成许多不同的数列。传统的斐波那契数列

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, ...

源自定义 $t_0 = 0$ 和 $t_1 = 1$。例如，如果你定义 $t_0 = 3$ 和 $t_1 = 7$，则会得到以下数列：

3, 7, 10, 17, 27, 44, 71, 115, 186, 301, 487, 788, 1275, ...

同样，定义 $t_0 = -1$ 和 $t_1 = 2$ 会产生以下数列：

-1, 2, 1, 3, 4, 7, 11, 18, 29, 47, 76, 123, 199, ...

这些数列都使用相同的递推关系，该关系规定每一项都是前两项之和。这些数列之间唯一的区别在于前两项的选择。作为一个一般类别，遵循此模式的数列称为 _加法数列_。

加法数列的这一概念使得可以将寻找斐波那契数列中第 $n^{th}$ 项的问题转化为更一般的问题：寻找初始项为 $t_0$ 和 $t_1$ 的加法数列中第 $n^{th}$ 项。这样的函数需要三个参数，可以在 C++ 中表示为具有以下原型的函数：

```
int additiveSequence(int n, int t0, int t1);
```

如果你有这样的函数，使用它来实现 **fib** 将非常容易。你只需提供前两项的正确值，如下所示：

```
int fib(int n) {
    return additiveSequence(n, 0, 1);
}
```

函数体只有一行代码，除了调用另一个函数并传递几个额外参数外，什么也不做。这类函数（它们只是返回另一个函数的结果，通常在某种方式上转换参数）称为包装函数。包装函数在递归编程中极其常见。在大多数情况下，包装函数的作用——如本例所示——是向解决更一般问题的辅助函数提供额外参数。

到这里，剩下的唯一任务就是实现 additiveSequence。如果你思考这个更一般的问题几分钟，你会发现加法数列本身具有有趣的递归特征。递归的简单情况由 t0 和 t1 项组成，它们的值是数列定义的一部分。在 C++ 实现中，这些项的值作为参数传递。例如，如果你需要计算 t0，你只需返回参数 t0。

但是，如果你被要求找到数列中更靠后的某一项，该怎么办？例如，假设你想找到初始项为 3 和 7 的加法数列中的 t6。通过查看数列中各项的列表

| t0 | t1 | t2 | t3 | t4 | t5 | t6 | t7 | t8 | t9 |
|---|---|---|---|---|---|---|---|---|---|
| 3 | 7 | 10 | 17 | 27 | 44 | 71 | 115 | 186 | 301 ... |

你可以看到正确值是 71。然而，有趣的问题是如何使用递归来确定这个结果。

你在这里需要发现的关键洞察是：任何加法数列中的第 n 项，只不过是从下一项开始的加法数列中的第 n-1 项。例如，最近示例中显示的数列中的 t6，只不过是以 7 和 10 开头的加法数列中的 t5

| t0 | t1 | t2 | t3 | t4 | t5 | t6 | t7 | t8 |
|---|---|---|---|---|---|---|---|---|
| 7 | 10 | 17 | 27 | 44 | 71 | 115 | 186 | 301 ... |

这一洞察使得可以按如下方式实现 additiveSequence 函数：

```
int additiveSequence(int n, int t0, int t1) {
   if (n == 0) return t0;
   if (n == 1) return t1;
   return additiveSequence(n - 1, t1, t0 + t1);
}
```

如果你使用此技术跟踪 fib(5) 计算的步骤，你会发现该计算不涉及困扰早期递归表达式的冗余计算。步骤直接导向解决方案，如下图所示：

```
fib(5)
= additiveSequence(5, 0, 1)
= additiveSequence(4, 1, 1)
= additiveSequence(3, 1, 2)
= additiveSequence(2, 2, 3)
= additiveSequence(1, 3, 5)
= 5
```

尽管新实现完全是递归的，但其效率与斐波那契函数的传统迭代版本相当。事实上，可以使用更复杂的数学来编写 fib(n) 的完全递归实现，其效率远高于迭代策略。你将在第 10 章的练习中有机会亲自编写此实现。

## 7.4 检查回文

尽管阶乘和斐波那契函数提供了递归函数工作原理的绝佳示例，但它们本质上是数学性质的，因此可能会传递递归仅适用于数学函数的错误印象。事实上，你可以将递归应用于任何可以分解为相同形式的更简单问题的问题。因此，考虑更多递归示例是有用的，重点关注那些不那么数学化的示例。例如，本节说明了递归在简单字符串应用中的使用。

回文是一种前后读起来相同的字符串，例如 "level" 或 "noon"。虽然通过遍历字符来检查字符串是否为回文很容易，但回文也可以递归定义。你需要的洞察是：任何长度大于一个字符的回文都必须在其内部包含一个更短的回文。例如，字符串 "level" 由回文 "eve" 和两端各一个 "l" 组成。因此，要检查字符串是否为回文——假设字符串足够长，不构成简单情况——你只需做到：

- 检查第一个字符和最后一个字符是否相同。
- 检查去掉第一个字符和最后一个字符后生成的子字符串本身是否为回文。

如果两个条件都满足，则该字符串是回文。

在编写回文问题的递归解决方案之前，你必须考虑的另一个问题是简单情况是什么。显然，任何单字符字符串都是回文，因为反转单字符字符串没有影响。因此，单字符字符串代表一种简单情况，但它不是唯一的情况。空字符串——不包含任何字符——也是回文，任何递归解决方案在该情况下也必须正确运行。

图 7-3 包含 isPalindrome 函数的递归实现，当且仅当其参数是回文时返回 true。该函数首先检查字符串长度是否小于 2。如果是，则该字符串肯定是回文。否则，该函数检查字符串是否满足两个必要条件。

图 7-3 中所示的实现效率低下，尽管递归分解易于遵循。你可以通过以下更改来提高 isPalindrome 的性能：

![](img/0b1a45d6f24e03accf8c3b950de16661_346_0.png)

- 仅计算一次参数的长度。isPalindrome 的原始实现会在递归分解的每一层计算字符串长度。更高效的做法是只调用一次 length 方法，然后将该信息通过递归调用链传递下去。

- 每次调用时不要创建子字符串。isPalindrome 第一个版本中低效的另一个来源是反复调用子字符串来移除第一个和最后一个字符。你可以通过传递索引来完全避免调用 substr，以跟踪所需子字符串的起始和结束位置。

这些更改中的每一项都要求递归函数接受额外参数。图 7-4 显示了 isPalindrome 的修订版本，它作为包装函数实现，调用辅助函数 isSubstringPalindrome 来完成实际工作。isSubstringPalindrome 函数接受额外参数 p1 和 p2，指定检查发生的索引范围。

### 图 7-4 isPalindrome 的更高效实现

```
/*
 * Function: isPalindrome
 * Usage: if (isPalindrome(str)) . . .
 * ------------------------------
 * Returns true if str is a palindrome, which is a string that reads the
 * same backwards and forwards. This level of the implementation is
 * simply a wrapper for isSubstringPalindrome, which does the real work.
 */

bool isPalindrome(string str) {
   return isSubstringPalindrome(str, 0, str.length() - 1);
}

/*
 * Function: isSubstringPalindrome
 * Usage: if (isSubstringPalindrome(str, p1, p2)) . . .
 * ------------------------------
 * Returns true if the characters in str from p1 to p2 inclusive form
 * a palindrome. This implementation uses the recursive insight that
 * all strings of length 0 or 1 are palindromes (the simple cases) and
 * that longer strings are palindromes only if their first and last
 * characters match and the remaining substring is a palindrome.
 */
bool isSubstringPalindrome(string str, int p1, int p2) {
   if (p1 >= p2) {
      return true;
   } else {
      return str[p1] == str[p2] && isSubstringPalindrome(str, p1 + 1, p2 - 1);
   }
}

