

## 示例 9.2

我们需要开发一个函数，统计特定字符在字符串中出现的次数。例如，

```
count('s', "Mississippi sassafras")
```

应该返回值 8。当然，我们可以设置一个循环来统计 s 的个数，但我们将寻找一个递归解决方案。由于递归要求将问题分解为更简单问题的组合，我们对问题的初步反应应该是：“这个整个问题太难了。也许我可以做这部分问题的一小部分，但我肯定需要帮助才能完成整个问题。” 然后我们需要安排事物，使得所需的“帮助”实际上在于解决同一问题的更简单版本。在处理像本问题中这样的元素列表时，递归解决方案通常只显式处理第一个列表元素。递归问题求解者的思维过程如图 9.3 所示。

![](img/e2e5ec857f54673e4aa2136a3f11f564_545_0.png)

回顾我们的“通用”递归算法中的 if 语句，

```
if this is a simple case
    solve it
else
    redefine the problem using recursion
```

我们可以看到，图 9.3 中所示的思维过程符合我们的通用 else 子句。我们已将问题“在 Mississippi sassafras 中统计 s 的个数”重新定义为“在 ississippi sassafras 中统计 s 的个数，如果第一个字母是 s，则再加 1”。我们对一般问题“在字符串中统计字母”的重新定义是递归的，因为解决方案的一部分仍然是统计字符串中的字母。变化的是新字符串更短。我们仍然需要识别问题的最简单情况，这必须涉及一个非常短的字符串。虽然在只有一个字符元素的字符串中统计某个字符相当容易，但我们仍然需要进行比较。如果字符串根本没有字符，我们立即知道被统计字符的出现次数为零。既然我们有了最简单的情况，以及使用递归重新定义更复杂情况的方法，我们就可以编写递归函数 count。因为递归调用要处理的“字符串的其余部分”将由 count 检查，但不会由它修改，所以我们甚至不需要复制包含 str 中除第一个字母以外所有字符的子字符串。

图 9.4 底部的函数 count 的实现只是用 ch 和 &str[1] 作为参数调用 count。因此，下一次调用函数 count 时处理的字符串将是前一次调用中字符串从位置 1 开始的子字符串。图 9.4 显示了一个 main 函数，它在读取要处理的字符串和要统计的目标字符后调用 count。还显示了一个示例运行。

在我们的第一个示例中，我们看到递归乘法函数如何将大小为 n 的乘法问题分解为 n 个大小为 1 的加法问题。同样，我们的递归 count 函数的效果是将分析长度为 n 的字符串的问题分解为 n 个比较单个字符的问题。

## 图 9.4 在字符串中统计字符出现次数

```
/*
* Counting occurrences of a letter in a string.
*/
#include <stdio.h>

int count(char ch, const char *str);

int
main(void)
{
char str[80]; /* string to be processed */
char target; /* character counted */
int my_count;

printf("Enter up to 79 characters.\n");
gets(str); /* read in the string */

printf("Enter the character you want to count: ");
scanf("%c", &target);

my_count = count(target, str);
printf("The number of occurrences of %c in\n%s\nis %d\n",
target, str, my_count);
return (0);
}
```

## 图 9.4（续）

```
/*
 * Counts the number of times ch occurs in string str.
 * Pre: Letter ch and string str are defined.
 */
int
count(char ch, const char *str)
{
   int ans;

   if (str[0] == '\0')          /* simple case */
      ans = 0;
   else                         /* redefine problem using recursion */
      if (ch == str[0]) /* first character must be counted */
         ans = 1 + count(ch, &str[1]);
      else                     /* first character is not counted */
         ans = count(ch, &str[1]);

   return (ans);
}
```

请输入最多 79 个字符。
this is the string I am testing
请输入要统计的字符：t
t 在
“this is the string I am testing” 中出现的次数是 5

## 第 9.1 节练习

### 自查

- 1. 使用类似于图 9.1 中的图表，显示以下调用生成的具体问题。

- a. multiply(5, 4)

- b. count('d', "dad")

### 编程

- 1. 编写一个递归函数 count_digits，统计字符串中所有数字的个数。
- 2. 编写一个递归函数 add，计算其两个整数参数的和。假设 add 不知道一般加法表，但知道如何加 1 或减 1。

## 9.2 追踪递归函数

手动追踪算法的执行能让我们深入了解该算法的工作原理。我们可以追踪递归函数的执行，现在我们将先通过研究返回值的递归函数的执行，然后研究 void 递归函数的执行，来说明如何进行此操作。

### 追踪返回值的递归函数

在第 9.1 节中，我们编写了递归函数 multiply（参见图 9.2）。我们可以追踪函数调用 multiply(6, 3) 的执行

函数一次调用的激活帧表示

通过为函数的每次调用绘制相应的激活帧来实现。激活帧显示每次调用的参数值，并总结调用的执行情况。

图 9.5 显示了用于求解 6 乘以 3 问题的三个生成的激活帧。每个激活帧中在下一次递归调用之前执行的部分以彩色显示；在下一次调用返回后执行的部分以灰色显示。激活帧的颜色越深，递归深度越大。每次调用返回的值显示在每个黑色箭头旁边。每次调用的返回箭头指向运算符 +，因为加法在返回后立即执行。

图 9.5 显示了对函数 multiply 的三次调用。参数 m 在所有三次调用中都有值 6；参数 n 的值分别为 3、2，最后为 1。由于第三次调用中 n 为 1，m 的值（6）被赋给 ans，并作为第三次也是最后一次调用的结果返回。返回到第二个激活帧后，m 的值被加到此结果上，和（12）作为第二次调用的结果返回。返回到第一个激活帧后，m 的值被加到此结果上，和（18）作为对函数 multiply 的原始调用的结果返回。

### 追踪递归 void 函数

手动追踪 void 函数比追踪返回值的函数要简单一些。对于这两类函数，我们都使用激活帧来跟踪每个函数调用。

## 图 9.5 函数 Multiply 的追踪

![](img/e2e5ec857f54673e4aa2136a3f11f564_549_0.png)

## 示例 9.3

图 9.6 中的函数 `reverse_input_words` 是一个递归模块，它读取 n 个单词并按逆序打印。如果执行函数调用语句 `reverse_input_words(5)`，则键盘输入的五个单词将按逆序打印。如果输入的单词是

- the
- course
- of
- human
- events

程序输出将是

- events
- human
- of
- course
- the

## 图 9.6 函数 reverse_input_words

```
/*
* Take n words as input and print them in reverse order on separate lines.
* Pre: n > 0
*/
void
reverse_input_words(int n)
{
    char word[WORDSIZ]; /* local variable for storing one word */
    if (n <= 1) { /* simple case: just one word to get and print */
        scanf("%s", word);
        printf("%s\n", word);
    } else { /* get this word; get and print the rest of the words in
               reverse order; then print this word */
        scanf("%s", word);
        reverse_input_words(n - 1);
        printf("%s\n", word);
    }
}
```

**终止条件** 当递归算法处理简单情况时为真的条件

像大多数递归模块一样，函数 `reverse_input_words` 的主体由一个 `if` 语句组成，该语句求值一个 **终止条件** `n <= 1`。当终止条件为真时，函数正在处理问题的简单情况之一——按逆序打印只包含一个单词的列表。由于反转单词顺序对单个单词列表没有影响，对于 `n` 小于或等于 1 的简单情况，我们只需使用 `scanf` 获取单词并打印它。

如果终止条件为假（`n > 1`），则执行递归步骤（`else` 之后）。这组语句将当前输入单词转移到内存中，让“某人”（即 `reverse_input_words`）获取并逆序打印剩余的 `n - 1` 个感兴趣的单词，然后打印当前单词。

图 9.7 显示了函数调用 `reverse_input_words(3)` 的追踪

假设输入的数据为单词 “bits”、“and”、“bytes”。该追踪显示了函数 `reverse_input_words` 的三个独立激活帧。每个激活

