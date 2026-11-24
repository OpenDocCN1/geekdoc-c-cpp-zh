

达到字典末尾。对于像你程序中那样小型的字典，这种方法完全可行。但是，如果你开始处理包含数百个甚至数千个条目的大型字典，由于需要按顺序搜索所有条目所花费的时间，这种方法可能不再足够。所需时间可能相当可观——尽管在这种情况下，可观可能仅指几分之一秒。任何信息检索程序都必须考虑的首要因素之一是速度。由于搜索过程在计算机应用中使用非常频繁，计算机科学家们在开发高效搜索算法方面投入了大量精力（大约与开发排序过程所投入的精力相当）。

你可以利用字典按字母顺序排列这一事实，开发一个更高效的 lookup() 函数。首先想到的明显优化是，当你要查找的单词不在字典中时的情况。你可以让 lookup() 函数足够“智能”，以便识别搜索是否已经走得太远。例如，如果你在 Program 9.9 定义的字典中查找单词“active”，一旦到达单词“acumen”，你就可以断定“active”不在那里，因为如果它存在，它应该出现在字典中“acumen”之前。

如前所述，前面的优化策略确实有助于在一定程度上缩短搜索时间，但仅在特定单词不在字典中时才有效。你真正需要的是一种在大多数情况下（而不仅仅是某一特定情况）都能缩短搜索时间的算法。这种算法存在，名为二分查找。

二分查找背后的策略相对容易理解。为了说明该算法的工作原理，考虑一个类似的简单猜数字游戏。假设我从 1 到 99 中选一个数字，然后告诉你尝试用最少的猜测次数来猜出这个数字。对于你做出的每次猜测，我可以告诉你你猜得太低、太高，或者猜对了。玩几次这个游戏后，你可能会意识到，缩小答案范围的一个好方法是使用折半过程。例如，如果你第一次猜 50，无论回答是“太高”还是“太低”，可能性都会从 100 个缩小到 49 个。如果回答是“太高”，那么数字必须在 1 到 49 之间（包含两端）；如果回答是“太低”，那么数字必须在 51 到 99 之间（包含两端）。

现在你可以对剩下的 49 个数字重复折半过程。因此，如果第一个回答是“太低”，下一次猜测应该是 51 和 99 之间的中点，即 75。这个过程可以继续，直到你最终缩小到答案。平均而言，这个过程得出答案所需的时间远少于任何其他搜索方法。

前面的讨论精确地描述了二分查找算法的工作原理。以下是该算法的正式描述。在这个算法中，你要在包含 n 个元素的数组 M 中查找元素 x。该算法假设数组 M 按升序排列。

## 二分查找算法

- 步骤 1：将 low 设为 0，high 设为 n - 1。
- 步骤 2：如果 low > high，则 x 不存在于 M 中，算法终止。
- 步骤 3：将 mid 设为 (low + high) / 2。
- 步骤 4：如果 M[mid] < x，将 low 设为 mid + 1 并转到步骤 2。
- 步骤 5：如果 M[mid] > x，将 high 设为 mid - 1 并转到步骤 2。
- 步骤 6：M[mid] 等于 x，算法终止。

步骤 3 中执行的除法是整数除法，因此如果 low 是 0，high 是 49，则 mid 的值为 24。

现在你有了执行二分查找的算法，可以重写 lookup() 函数以使用这种新的搜索策略。由于二分查找必须能够确定一个值是小于、大于还是等于另一个值，你可能希望用另一个函数替换 equalStrings() 函数，该函数对两个字符串进行此类判断。将函数命名为 compareStrings()，如果第一个字符串在字典序上小于第二个字符串，则返回 -1；如果两个字符串相等，则返回 0；如果第一个字符串在字典序上大于第二个字符串，则返回 1。因此，函数调用

- 单击此处查看代码图像

```
compareStrings ("alpha", "altered")
```

返回值 -1，因为第一个字符串在字典序上小于第二个字符串（可以理解为第一个字符串在字典中出现在第二个字符串之前）。同样，函数调用

- 单击此处查看代码图像

```
compareStrings ("zioty", "yuca");
```

返回值 1，因为 "zioty" 在字典序上大于 "yuca"。

在 Program 9.10 中，介绍了新的 compareStrings() 函数。lookup 函数现在使用二分查找方法扫描字典。main() 例程与前一个程序保持不变。

## 程序 9.10 使用二分查找修改字典查找

- 单击此处查看代码图像

```
// Dictionary lookup program
#include <stdio.h>

struct entry
{
    char word[15];
    char definition[50];
];
```

// 比较两个字符串的函数

```c
int compareStrings (const char s1[], const char s2[])
{
    int i = 0, answer;

    while ( s1[i] == s2[i] && s1[i] != '\0' && s2[i] != '\0'
    )
    ++i;

    if ( s1[i] < s2[i] )
    answer = -1;             /* s1 < s2  */
    else if ( s1[i] == s2[i] )
    answer = 0;              /* s1 == s2  */
    else
    answer = 1;              /* s1 > s2  */

    return answer;
}
```

// 在字典中查找单词的函数

```c
int lookup (
    const struct entry dictionary[], const
    char search[],
    const int entries)
{
    int low = 0;
    int high = entries - 1;
    int mid, result;
    int compareStrings (const char s1[], const
    char s2[]);

    while ( low <= high )
    {
        mid = (low + high) / 2;
        result = compareStrings (dictionary[mid].word,
        search);

        if ( result == -1 )
        low = mid + 1;
        else if ( result == 1 )
        high = mid - 1;
        else
            return mid; /* found it */
    }
    return -1; /* not found */
}
```

```c
int main (void)
{
    const struct entry dictionary[100] =
    {{ "aardvark", "a burrowing African mammal" },
    { "abyss", "a bottomless pit" },
    { "acumen", "mentally sharp; keen" },
    { "addle", "to become confused" },
    { "aerie", "a high nest" },
    { "affix", "to append; attach" },
    { "agar", "a jelly made from seaweed" },
    { "ahoy", "a nautical call of greeting" },
    { "aigrette", "an ornamental cluster of feathers" },
    { "ajar", "partially opened" }
    };

    int entries = 10;
    char word[15];
    int entry;
    int lookup (const struct entry dictionary[], const char search[], const int entries);
    printf ("Enter word: ");
    scanf ("%14s", word);
    entry = lookup (dictionary, word, entries);
    if ( entry != -1 )
        printf ("%s\n", dictionary[entry].definition);
    else
        printf ("Sorry, the word %s is not in my dictionary.\n", word);

    return 0;
}
```

## 程序 9.10 输出

[单击此处查看代码图像]()

```
Enter word: aigrette
an ornamental cluster of feathers
```

## 程序 9.10 输出（重新运行）

[单击此处查看代码图像]()

```
Enter word: acerb
Sorry, that word is not in my dictionary.
```

compareStrings() 函数与 equalStrings() 函数在 while 循环结束之前是相同的。当退出 while 循环时，函数会分析导致 while 循环终止的两个字符。如果 s1[i] 小于 s2[i]，则 s1 必然在字典序上小于 s2。在这种情况下，返回 -1。如果 s1[i] 等于 s2[i]，则两个字符串相等，因此返回 0。如果都不是，则 s1 必然在字典序上大于 s2，在这种情况下返回 1。

lookup() 函数定义 int 变量 low 和 high，并赋予二分查找算法定义的初始值。while 循环在 low 不超过 high 时一直执行。在循环内部，mid 的值通过将 low 和 high 相加并将结果除以 2 来计算。然后，compareStrings() 函数以 dictionary[mid] 包含的单词和你要搜索的单词作为参数进行调用。返回值赋给变量 result。

如果 compareStrings() 返回 -1（表示 dictionary[mid] 小于 search），lookup() 将 low 的值设为 mid + 1。如果 compareStrings() 返回 1（表示 dictionary[mid] 大于 search），lookup() 将 high 的值设为 mid - 1。如果既没有返回 -1 也没有返回 1，则两个字符串必须相等，在这种情况下，lookup() 返回 mid 的值，即单词在字典中的条目编号。

如果 low 最终超过 high，则单词不在字典中。在这种情况下，lookup() 返回 -1 以指示此“未找到”条件。

## 字符操作

