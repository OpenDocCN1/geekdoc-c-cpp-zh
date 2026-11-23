

将返回一个负数。如果 c_string1 中的字符大于 c_string2 中的字符，则返回一个正数。（strcmp 的某些实现会返回字符编码的差值，但你不应依赖此行为。）如果 C 字符串相同，则返回 0。用于比较字符的排序关系称为字典序。需要注意的是，如果两个字符串均全大写或全小写，则字典序即为字母顺序。

可以看出，strcmp 返回负值、正值或零，具体取决于 C 字符串按字典序比较时是小于、大于还是相等。如果在 if 或循环语句中将 strcmp 用作布尔表达式来测试 C 字符串是否相等，那么当字符串不同时，非零值将转换为 true；当字符串相同时，零将转换为 false。请务必记住，在测试 C 字符串相等性时，这种逻辑是颠倒的。符合标准的 C++ 编译器提供了 strcmp 的更安全版本，该版本有一个第三个参数，用于指定要比较的最大字符数。

函数 strcpy 和 strncmp 位于头文件 <cstring> 的库中，因此要使用它们，请在文件顶部附近插入以下内容：

```
#include <cstring>
```

函数 strcpy 和 strncpy 不需要以下内容或任何类似内容（尽管你的程序的其他部分可能需要它）：1

![](img/c90b04008604404dac5baf37159858ca_489_0.png)

## <cstring> 中的其他函数

显示 8.1 包含头文件 <cstring> 库中一些最常用的函数。要使用它们，请在文件顶部附近插入以下内容：

```
#include <cstring>
```

1 如你在第 12 章中将看到的，strcpy 和 strncmp 的定义以及 <cstring> 中所有其他字符串函数的定义都放在全局命名空间中，而不是 std 命名空间中，因此不需要 using 指令。

## 显示 8.1 <cstring> 中的一些预定义 C 字符串函数

| 函数 | 描述 | 注意事项 |
| :--- | :--- | :--- |
| `strcpy(Target_String_Var, Src_String)` | 将 C 字符串值 `Src_String` 复制到 C 字符串变量 `Target_String_Var` 中。 | 不会检查 `Target_String_Var` 是否足够大以容纳值 `Src_String`。 |
| `strncpy(Target_String_Var, Src_String, Limit)` | 与两参数版本的 `strcpy` 相同，但最多复制 `Limit` 个字符。 | 如果仔细选择 `Limit`，则这比 `strcpy` 的两参数版本更安全。并非所有 C++ 版本都实现了此功能。 |
| `strcat(Target_String_Var, Src_String)` | 将 C 字符串值 `Src_String` 连接到 C 字符串变量 `Target_String_Var` 中的 C 字符串末尾。 | 不会检查 `Target_String_Var` 是否足够大以容纳连接的结果。 |
| `strncat(Target_String_Var, Src_String, Limit)` | 与两参数版本的 `strcat` 相同，但最多追加 `Limit` 个字符。 | 如果仔细选择 `Limit`，则这比 `strcat` 的两参数版本更安全。并非所有 C++ 版本都实现了此功能。 |
| `strlen(Src_String)` | 返回等于 `Src_String` 长度的整数。（空字符 `'\0'` 不计入长度。） | |
| `strcmp(String_1, String_2)` | 如果 `String_1` 和 `String_2` 相同，则返回 0。如果 `String_1` 小于 `String_2`，则返回小于 0 的值。如果 `String_1` 大于 `String_2`，则返回大于 0 的值（即，如果 `String_1` 和 `String_2` 不同，则返回非零值）。顺序为字典序。 | 如果 `String_1` 等于 `String_2`，则此函数返回 0，该值转换为 `false`。请注意，这与你可能期望的在字符串相等时的返回值相反。 |
| `strncmp(String_1, String_2, Limit)` | 与两参数版本的 `strcmp` 相同，但最多比较 `Limit` 个字符。 | 如果仔细选择 `Limit`，则这比 `strcmp` 的两参数版本更安全。并非所有 C++ 版本都实现了此功能。 |

与 strcpy 和 strcmp 函数一样，<cstring> 中的所有其他函数也不需要以下内容或任何类似内容（尽管你的程序的其他部分可能需要它）。

```
using namespace std;
```

我们已经讨论过 strcpy 和 strcmp。函数 strlen 易于理解和使用。例如，strlen("dobedo") 返回 6，因为 "dobedo" 中有六个字符。

函数 strcat 用于连接两个 C 字符串，即通过将两个较短的 C 字符串首尾相连来形成一个更长的字符串。第一个参数必须是 C 字符串变量。第二个参数可以是任何求值为 C 字符串值的内容，例如带引号的字符串。结果放在作为第一个参数的 C 字符串变量中。例如，请考虑以下内容：

```
char string_var[20] = "The rain";
strcat(string_var, "in Spain");
```

此代码将把 string_var 的值更改为 "The rainin Spain"。正如本例所示，连接 C 字符串时需要注意空格。

如果查看显示 8.1 中的表格，你会发现 strcpy、strcat 和 strcmp 函数的更安全的三参数版本在许多（但不是所有）C++ 版本中可用。另外，请注意，这些三参数版本的拼写中多了一个字母 n：strncpy、strncat 和 strncmp。

## C 字符串参数和形参

C 字符串变量是一个数组，因此传递给函数的 C 字符串参数只是一个数组参数。

与任何数组参数一样，每当函数更改 C 字符串参数的值时，最安全的做法是包含一个额外的 int 参数，用于给出 C 字符串变量的声明大小。

另一方面，如果函数仅使用 C 字符串实参中的值但不更改该值，则无需包含另一个参数来给出 C 字符串变量的声明大小或 C 字符串变量数组中已填充的部分。空字符 '\0' 可用于检测存储在 C 字符串变量中的 C 字符串值的结束位置。

## 陷阱：使用 strcpy 复制超过 C 字符串末尾的内容

在 C 和 C++ 中，一个常见的错误是使用 strcpy 将较大的 CString 复制到较小的 CString。这很危险，因为 strcpy 函数不对要复制的数据量设置任何限制。它会简单地从源字符串复制所有内容到目标字符串，直到遇到空字符。如果源大于目标，则数据会被复制到为目标字符串分配的内存之外。以下是一个可能出现问题的简单示例：

```
void copyString(char source[])
{
    char target[5];
    strcpy(target, source);
    // If this was more than an example we would presumably
    // use the target string in some way here
}
```

简单来说，如果源 CString 大于五个字符，则此代码会将数据复制到目标数组之后碰巧存储的任何位置，可能导致程序崩溃或出现不可预测的行为。它甚至可能为恶意用户攻击你的系统打开大门。这是一个如此严重的问题，以至于一些编译器不会编译使用 strcpy 的代码，除非你覆盖警告。假设你的编译器允许使用 strcpy，解决问题的一种方法是仅在 CString 长度小于五个字符时才复制它。请考虑以下避免超过 CString 大小的尝试：

```
void copyString(char source[])
{
    char target[5];
    signed char length; // Can hold -128 to +127
    length = strlen(source);
    if (length < 5)
        strcpy(target, source);
}
```

在此版本中，我们可能使用 signed char 来存储 CString 的长度。这看起来似乎合理，因为我们只创建一个大小为 5 的数组，而 signed char 可以存储高达 +127 的值。此版本对于较小的源字符串工作正常。但是，如果我们输入一个长度为 145 个字符的源字符串会怎样？strlen 将返回 145，但这个数字太大，无法存储在 signed char 中。这会导致溢出，并将一个负值复制到 length 中。结果，程序进入 if 语句并错误地将源数据复制到目标数组。为避免此问题，我们应将 length 设为 int（与 strlen 返回的大小相同），使用 strcpy 限制最大复制长度，或使用下一节中描述的 string 类。

