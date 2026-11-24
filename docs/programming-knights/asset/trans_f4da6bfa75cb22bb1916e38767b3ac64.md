

以下是 strcmp 的函数原型和说明：

```
// if s1 precedes s2 lexicographically, a negative integer is
// returned. If the two are identical, 0 is returned. Otherwise
// a positive integer is returned.
int strcmp(const char * s1, const char * s2);
```

需要注意的是，函数定义完全未指定当两个字符串不同时，返回的是什么负整数或正整数。不同的 C 实现可能会返回不同的值。因此，程序员不能必然地从返回值中获取关于两个字符串的任何信息，例如，即使知道返回值是 6 或 -5，也只能知道哪个字符串在词典顺序中排在前面。（有些实现总是返回 -1、0 或 1，而其他实现则返回不同对应字符的 ASCII 值之差。）

假设我们要编写一个程序，提示用户输入两个字符串，并简单地打印出哪个字符串在词典顺序中排在前面。程序中需要有两个字符串变量，读取信息后，再适当地使用 strcmp。程序如下：

```
#include <stdio.h>
#include <string.h>

int main() {

    char word1[20], word2[20];

    printf("Enter the first word.\n");
    scanf("%s", word1);
    printf("Enter the second word.\n");
    scanf("%s", word2);

    if (strcmp(word1, word2) < 0)
        printf("%s comes first.\n", word1);
    else
        printf("%s comes first.\n", word2);

    return 0;
}
```

现在假设我们想要读取字符串，并在它们顺序不正确时交换它们，以便按词典顺序打印出来。我们可以通过在上面的 printf 中简单地添加一个字符串来实现这一点，但下面的示例仅用于说明在交换两个字符串变量时使用 strcpy。以下是调整后的示例：

```
#include <stdio.h>
#include <string.h>

int main() {
    char word1[20], word2[20], temp[20];

    printf("Enter the first word.\n");
    scanf("%s", word1);
    printf("Enter the second word.\n");
    scanf("%s", word2);

    if (strcmp(word1, word2) > 0) {
        strcpy(temp, word1);
        strcpy(word1, word2);
        strcpy(word2, temp);
    }

    printf("The strings in order are %s and %s.\n", word1,
           word2);

    return 0;
}
```

## strcat

strcat 函数用于将两个字符串连接在一起（粘合在一起）。例如，将字符串 "hello" 和 "world" 连接会产生字符串 "helloworld"。strcat 函数的规格说明如下：

```
// Concatenates s2 to s1 and stores the result in s1. A pointer
// to s1 is returned.
char *strcat(char *s1, const char *s2);
```

这是另一个返回值很少被使用的函数。原因是对字符串 s1 的更改已经完成，因此这个“新”字符串在调用 strcat 的函数中可用。因此，大多数情况下，该函数单独占一行调用。其次，s2 前面的 const 表示第二个参数不会被函数更改。

一个重要的问题是，连接操作会向 s1 中的原始字符串添加字符。重要的是，字符串 s1 的原始数组必须有足够的额外空间来容纳来自 s2 的所有额外字符。C 不会检查这一点。因此，程序员的任务是确保传递给函数的第一个字符串有足够的额外空间来容纳来自 s2 的所有字符。

下面的示例要求用户输入五个单词，并将它们全部粘合成一个字符串，单词之间用短横线分隔。我们将要求用户输入每个单词不超过 10 个字母。

```
#include <stdio.h>
#include <string.h>

int main() {
    char sentence[55];
    char word[11];

    printf("Enter 5 words (10 letters or fewer)\n");
    scanf("%s", sentence);

    int i;
    for (i=0; i<4; i++) {
        scanf("%s", word);
        strcat(sentence, "-");
        strcat(sentence, word);
    }

    printf("Your sentence is %s.\n", sentence);
    return 0;
}
```

让我们跟踪这个示例，假设用户输入的单词为“Writing”、“C”、“programs”、“is”、“fun”。

在循环开始之前，我们的变量状态如下：

| W | r | i | t | i | n | g | \0 | | | ... |
|---|---|---|---|---|---|---|---|---|---|---|

（注意 word 未初始化，因此未显示。）

循环开始后立即，我们将字符串“C”读入 word，图示如下：

| C | \0 | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|

接下来，我们运行第一个 strcat 函数调用，它获取字符串 "-" 并将其连接到 sentence 的内容中。这会改变 sentence，如下所示：

| W | r | i | t | i | n | g | - | - | \0 | | | ... |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

然后，我们运行第二个 strcat 函数，它获取 word 的内容并将其连接到 sentence，得到：

| W | r | i | t | i | n | g | - | - | C | \0 | | ... |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

此时 i 设置为 1，循环继续。我们读入 "programs"，因此 word 的新状态如下：

| p | r | o | g | r | a | m | s | \0 | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

运行这两个连接行会改变 sentence，如下所示：

| W | r | i | t | i | n | g | - | C | - | p | r | o | g | r | a | m | s | \0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

程序以这种方式继续，直到所有五个单词都连接到变量 sentence 中。数组 sentence 至少需要大小为 55，因为所有五个单词长度可能都是 10（最多提供 50 个字符），并且我们需要空间容纳四个短横线和空字符。相加得到 50 + 4 + 1 = 55。

不过，通常情况下，由于我们拥有大量内存，很容易高估可能需要的空间并将 sentence 设得很大。在本示例中，将其大小设为 100 也是完全可以的。

## 15.3 将字符串作为参数传递给函数

### 简介

字符串是字符数组，因此，将字符串传递给函数的规则与将常规数组传递给函数的规则没有区别。特别是，数组的变量名指的是数组起始处的内存地址。因此，当字符串作为参数传递给函数时，不会复制字符串的内容。

如果字符串库中不存在执行所需操作或计算类型的此类函数，或者函数仅需要知道字符串的内容才能完成其工作，那么编写接受字符串作为参数的函数是有意义的。

### 字符计数示例

本章前面我们看到一段代码，用于统计字符 's' 在字符串中出现的次数。将此任务推广似乎相当容易。与其专门计算字符 's'，我们难道不能计算任何指定的字符吗？也就是说，为什么不创建一个函数，它接受一个字符串和一个字符，并确定该字符在字符串中出现的次数呢？我们的代码将与之前的相应代码段非常相似。唯一的区别在于，我们将把字符存储在形式参数中，而不是使用字面量值。函数如下：

```
int countChar(char word[], char c) {
   int i = 0, count = 0;
   while (word[i] != '\0') {
      if (word[i] == c)
         count++;
      i++;
   }
   return count;
}
```

在此实现中，我们没有使用 strlen 函数，而是选择利用 C 语言中字符串以空字符结尾的事实。我们按顺序查看数组 word 中的每个项目，直到找到空字符。在查看每个字符时，我们不再将其与 's' 比较，而是将其与 c（我们要计数的字符）比较。调用此函数的人可以使用它来计算他们想要计数的任何字符，而不仅仅是 's'。

### 大写函数

库 ctype.h 包含多个处理字符的宏。其中一个宏是 toupper。该宏接受一个字符并返回其大写版本。例如，以下代码行：

```
printf("%c", toupper('h'));
```

将打印出一个大写的 'H'。

有了这个宏，我们可以使用它来编写一个函数，将字符串转换为其大写版本。（也就是说，字符串中的所有小写字母都将被替换为其大写对应字符。其余字符保持不变。）

