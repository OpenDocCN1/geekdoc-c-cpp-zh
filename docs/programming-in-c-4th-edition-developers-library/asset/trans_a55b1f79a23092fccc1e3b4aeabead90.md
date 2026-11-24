

可以用于在终端显示 `word` 数组的全部内容。`printf()` 函数在遇到 `%s` 格式字符时，假设对应的参数是一个以空字符结尾的字符串。

刚才描述的两个特性已被纳入程序 9.3 的 `main()` 例程中，该程序演示了修订后的 `concat()` 函数。由于不再将每个字符串中的字符数作为参数传递给函数，因此函数必须通过测试空字符来确定每个字符串何时结束。另外，当 `str1` 被复制到 `result` 数组时，你要确定 _不_ 也复制空字符，因为这会在 `result` 数组中立即结束字符串。但是，你确实需要在 `str2` 被复制 _后_ 将空字符放入 `result` 数组，以便标记新创建字符串的结束。

### 程序 9.3 连接字符串

点击此处查看代码图像

```
#include <stdio.h>

int main (void)
{
    void concat (char result[], const char str1[], const
char str2[]);

    const char s1[] = { "Test " };
    const char s2[] = { "works." };
    char s3[20];

    concat (s3, s1, s2);

    printf ("%s\n", s3);

    return 0;
}

// Function to concatenate two character strings

void concat (char result[], const char str1[], const
char str2[])
{
    int i, j;

    // copy str1 to result

    for ( i = 0; str1[i] != '\0'; ++i )
        result[i] = str1[i];
// copy str2 to result
for ( j = 0; str2[j] != '\0'; ++j )
    result[i + j] = str2[j];
// Terminate the concatenated string with a null character
result[i + j] = '\0';
}
```

### 程序 9.3 输出

Test works.

在 concat() 函数的第一个 for 循环中，str1 中包含的字符被复制到 result 数组，直到遇到空字符。因为 for 循环在匹配到空字符时立即终止，所以空字符不会被复制到 result 数组中。

在第二个循环中，str2 中的字符被直接复制到 result 数组中 str1 最后一个字符之后。这个循环利用了这样一个事实：当前一个 for 循环执行完毕时，i 的值等于 str1 中的字符数（不包括空字符）。因此，赋值语句

```
result[i + j] = str2[j];
```

用于将 str2 中的字符复制到 result 的适当位置。

第二个循环完成后，concat() 函数在字符串末尾放置一个空字符。研究该函数以确保你理解 i 和 j 的用法。处理字符串时，许多程序错误都涉及使用偏差 1 的索引号（无论是向大还是向小）。

请记住，引用数组的第一个字符时，使用索引号 0。此外，如果字符数组字符串包含 n 个字符（不包括空字节），则 string[n - 1] 引用字符串中的最后一个（非空）字符，而 string[n] 引用空字符。此外，string 必须定义为至少包含 n + 1 个字符，请记住空字符占据数组中的一个位置。

回到程序中，main() 例程定义了两个 char 数组 s1 和 s2，并使用先前描述的新初始化技术设置它们的值。数组 s3 被定义为包含 20 个字符，从而确保为连接后的字符串预留了足够空间，并使你免于精确计算其大小的麻烦。

然后，concat 函数以三个字符串 s1、s2 和 s3 作为参数被调用。concat 函数返回后，s3 中包含的结果使用 %s 格式字符显示。虽然 s3 被定义为包含 20 个字符，但 printf() 函数仅显示数组中直到空字符为止的字符。

## 测试两个字符串是否相等

你不能直接使用诸如

```
if ( string1 == string2 )
...
```

这样的语句来测试两个字符串是否相等，因为相等运算符只能应用于简单变量类型，例如 floats、ints 或 chars，而不能应用于更复杂的类型，例如结构体或数组。

要确定两个字符串是否相等，必须显式地逐个字符比较两个字符串。如果同时到达两个字符串的末尾，并且直到那时为止的所有字符都相同，则两个字符串相等；否则，它们不相等。

开发一个可用于比较两个字符串的函数可能是个好主意，如程序 9.4 所示。你可以调用 equalStrings() 函数，并让它将要比较的两个字符串作为参数。由于你只关心确定两个字符串是否相等，因此可以让函数在两个字符串相同时返回 bool 值 true（或非零值），在不相同时返回 false（或零值）。这样，该函数可以直接用于测试语句中，例如在

点击此处查看代码图像

### 程序 9.4 测试字符串是否相等

点击此处查看代码图像

```
// Function to determine if two strings are equal

#include <stdio.h>
#include <stdbool.h>

bool equalStrings (const char s1[], const char s2[])
{
    int i = 0;
    bool areEqual;
    while ( s1[i] == s2[i] &&
        s1[i] != '\0' && s2[i] != '\0' )
        ++i;

    if ( s1[i] == '\0' && s2[i] == '\0' )
        areEqual = true;
    else
        areEqual = false;

    return areEqual;
}

int main (void)
{
    bool equalStrings (const char s1[], const
    char s2[]);

    const char stra[] = "string compare test";
    const char strb[] = "string";

    printf ("%i\n", equalStrings (stra, strb));
    printf ("%i\n", equalStrings (stra, stra));
    printf ("%i\n", equalStrings (strb, "string"));

    return 0;
}
```

### 程序 9.4 输出

```
0
1
1
```

equalStrings() 函数使用 while 循环遍历字符串 s1 和 s2。只要两个字符串相等（s1[i] == s2[i]）且任一字符串的末尾尚未到达（s1[i] != '\0' && s2[i] != '\0'），循环就会执行。变量 i 用作两个数组的索引号，每次执行 while 循环时都会递增。

while 循环终止后执行的 if 语句用于确定是否同时到达了两个字符串 s1 和 s2 的末尾。你也可以使用语句

```
if ( s1[i] == s2[i] )
    ...
```

来达到相同的结果。如果你 *are* 在两个字符串的末尾，则字符串必须相同，在这种情况下，`areEqual` 被设置为 `true` 并返回给调用例程。否则，字符串不相同，`areEqual` 被设置为 `false` 并返回。

在 `main()` 中，设置了两个字符数组 `stra` 和 `strb` 并赋予指示的初始值。对 `equalStrings()` 函数的第一次调用将这两个字符数组作为参数传递。由于这两个字符串不相等，函数正确地返回 `false` 或 `0` 的值。

对 `equalStrings()` 函数的第二次调用两次传递字符串 `stra`。函数正确地返回 `true` 值以指示两个字符串相等，这由程序的输出验证。

对 `equalStrings()` 函数的第三次调用稍微有趣一些。如本示例所示，你可以将一个常量字符串传递给期望字符数组作为参数的函数。在第 10 章“指针”中，你将看到这是如何工作的。`equalStrings()` 函数将 `strb` 中包含的字符串与字符串“string”进行比较，并返回 `true` 以指示两个字符串相等。

## 输入字符串

到现在，你已经习惯了使用 `%s` 格式字符显示字符串的概念。但是，从你的窗口（或你的“终端窗口”）读取字符串呢？嗯，在你的系统中，有几个库函数可用于输入字符串。`scanf()` 函数可以与 `%s` 格式字符一起使用，读取字符串直到遇到空格、制表符或行尾（以先发生者为准）。因此，语句

```
char string[81];
```

```
scanf ("%s", string);
```

的效果是读取在终端窗口中键入的字符串，并将其存储在字符数组 `string` 中。请注意，与之前的 `scanf()` 调用不同，在读取字符串的情况下，`&` *not* 放在数组名称之前（原因也在第 10 章中解释）。

如果执行前面的 `scanf()` 调用，并输入以下字符：

```
Gravity
```

则 `scanf()` 函数读取字符串 "Gravity" 并将其存储在 `string` 数组中。如果改为键入以下文本行：

```
iTunes playlist
```

