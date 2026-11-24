

#ifdef 或 #ifndef 指令的行为就好像标识符从未被定义过一样。

## 9.2.10 # 指令

这是一个空指令，预处理器会忽略它。

## 9.3 预定义标识符

表 A.8 中列出的标识符由预处理器定义。

| 标识符 | 含义 |
| :--- | :--- |
| `__LINE__` | 正在编译的当前行号 |
| `__FILE__` | 正在编译的当前源文件名 |
| `__DATE__` | 编译文件的日期，格式为 `"mm dd yyyy"` |
| `__TIME__` | 编译文件的时间，格式为 `"hh:mm:ss"` |
| `__STDC__` | 如果编译器符合 ANSI 标准，则定义为 1，否则为 0 |
| `__STDC_HOSTED__` | 如果实现是托管的，则定义为 1，否则为 0 |
| `__STDC_VERSION__` | 定义为 199901L |

表 A.8 预定义预处理器标识符

## B. 标准 C 库

标准 C 库包含大量可从 C 程序调用的函数。本节并未列出所有这些函数，而是列出了其中最常用的部分。如需查看所有可用函数的完整列表，请查阅随编译器提供的文档，或参阅附录 E“资源”中列出的资源之一。

本附录未描述的例程包括用于操作日期和时间（如 time、ctime 和 localtime）、执行非局部跳转（setjmp 和 longjmp）、生成诊断信息（assert）、处理可变数量的参数（va_list、va_start、va_arg 和 va_end）、处理信号（signal 和 raise）、处理本地化（如 <locale.h> 中定义）以及处理宽字符字符串的例程。

### 标准头文件

本节描述了一些标准头文件的内容：<stddef.h>、<stdbool.h>、<limits.h>、<float.h> 和 <stdint.h>。

```
<stddef.h>
```

此头文件包含一些标准定义，例如以下内容：

| 定义 | 含义 |
| :--- | :--- |
| NULL | 空指针常量 |
| offsetof (structure, member) | 成员 member 相对于结构 structure 开始处的字节偏移量；结果的类型为 size_t |
| ptrdiff_t | 两个指针相减生成的整数类型 |
| size_t | sizeof 运算符生成的整数类型 |
| wchar_t | 存放宽字符所需的整数类型（参见附录 A“C 语言摘要”） |

```
<limits.h>
```

此头文件包含字符和整数数据类型的各种实现定义的限制。ANSI 标准保证了某些最小值。这些值在每个描述末尾的括号中注明。

| 定义 | 含义 |
| :--- | :--- |
| CHAR_BIT | char 类型的位数（8） |
| CHAR_MAX | char 类型对象的最大值（如果对 char 进行符号扩展，则为 127，否则为 255） |
| CHAR_MIN | char 类型对象的最小值（如果对 char 进行符号扩展，则为 -127，否则为 0） |
| SCHAR_MAX | signed char 类型对象的最大值（127） |
| SCHAR_MIN | signed char 类型对象的最小值（-127） |
| UCHAR_MAX | unsigned char 类型对象的最大值（255） |
| SHRT_MAX | short int 类型对象的最大值（32767） |
| SHRT_MIN | short int 类型对象的最小值（-32767） |
| USHRT_MAX | unsigned short int 类型对象的最大值（65535） |
| INT_MAX | int 类型对象的最大值（32767） |
| INT_MIN | int 类型对象的最小值（-32767） |
| UINT_MAX | unsigned int 类型对象的最大值（65535） |
| LONG_MAX | long int 类型对象的最大值（2147483647） |
| LONG_MIN | long int 类型对象的最小值（-2147483647） |
| ULONG_MAX | unsigned long int 类型对象的最大值（4294967295） |
| LLONG_MAX | long long int 类型对象的最大值（9223372036854775807） |
| LLONG_MIN | long long int 类型对象的最小值（-9223372036854775807） |
| ULLONG_MAX | unsigned long long int 类型对象的最大值（18446744073709551615） |

```
<stdbool.h>
```

此头文件包含用于处理布尔变量（类型 _Bool）的定义。

| 定义 | 含义 |
| :--- | :--- |
| bool | 基本 _Bool 数据类型的替代名称 |
| true | 定义为 1 |
| false | 定义为 0 |

```
<float.h>
```

此头文件定义了与浮点运算相关的各种限制。每个描述末尾的括号中注明了最小数量级。请注意，此处未列出所有定义。

| 定义 | 含义 |
| :--- | :--- |
| FLT_DIG | float 类型的精度位数（6） |
| FLT_EPSILON | 加到 1.0 后仍不等于 1.0 的最小值（1e-5） |
| FLT_MAX | float 类型的最大值（1e+37） |
| FLT_MAX_EXP | float 类型的最大大小（1e+37） |
| FLT_MIN | 归一化 float 类型的最小值（1e-37） |

对于 `double` 和 `long double` 类型也存在类似的定义。只需将开头的 `FLT` 替换为 `double` 的 `DBL`，以及 `long double` 的 `LDBL`。例如，`DBL_DIG` 给出 `double` 的精度位数，`LDBL_DIG` 给出 `long double` 的精度位数。

还应注意，头文件 `<fenv.h>` 用于获取信息并对浮点环境进行更多控制。例如，有一个名为 `fesetround` 的函数，允许你指定舍入方向，其值定义在 `<fenv.h>` 中：`FE_TONEAREST`、`FE_UPWARD`、`FE_DOWNWARD` 或 `FE_TOWARDZERO`。你还可以使用 `feclearexcept`、`feraiseexcept` 和 `fetestexcept` 函数分别清除、引发或测试浮点异常。

### <stdint.h>

此头文件定义了各种类型定义和常量，可用于以更与机器无关的方式处理整数。例如，`typedef int32_t` 可用于声明一个精确为 32 位的有符号整数变量，而无需了解程序编译所在系统上的精确 32 位整数数据类型。同样，`int_least32_t` 可用于声明宽度至少为 32 位的整数。其他 `typedef` 类型允许你选择最快的整数表示形式，例如。如需更多信息，可以查看系统上的文件或查阅文档。

此头文件中的其他一些有用定义如下：

| 定义 | 含义 |
| :--- | :--- |
| intptr_t | 保证能容纳任何指针值的整数 |
| uintptr_t | 保证能容纳任何指针值的无符号整数 |
| intmax_t | 最大的有符号整数类型 |
| uintmax_t | 最大的无符号整数类型 |

### 字符串函数

以下函数对字符数组执行操作。在描述这些例程时，`s`、`s1` 和 `s2` 表示指向以空字符结尾的字符数组的指针，`c` 是一个 `int`，`n` 表示 `size_t` 类型的整数（在 `stddef.h` 中定义）。对于 `strnxxx` 例程，`s1` 和 `s2` 可以指向不是以空字符结尾的字符数组。

如要使用这些函数中的任何一个，应在程序中包含头文件 <string.h>：

```
#include <string.h>
```

```
char *strcat (s1, s2)
```

将字符串 s2 连接到 s1 的末尾，并在最终字符串的末尾放置一个空字符。该函数返回 s1。

```
char *strchr (s, c)
```

在字符串 s 中查找字符 c 的第一次出现。如果找到，则返回指向该字符的指针；否则，返回空指针。

```
int strcmp (s1, s2)
```

比较字符串 s1 和 s2，如果 s1 小于 s2 则返回小于零的值，如果 s1 等于 s2 则返回零，如果 s1 大于 s2 则返回大于零的值。

```
char *strcoll (s1, s2)
```

与 strcmp 类似，但 s1 和 s2 是指向当前语言环境中表示的字符串的指针。

```
char *strcpy (s1, s2)
```

将字符串 s2 复制到 s1，并返回 s1。

```
char *strerror (n)
```

返回与错误编号 n 关联的错误消息。

```
size_t strcspn (s1, s2)
```

计算 s1 中初始字符的最大数量，这些字符由 s2 中不包含的任何字符组成，并返回结果。

```
size_t strlen (s)
```

返回 s 中的字符数，不包括空字符。

```
char *strncat (s1, s2, n)
```

将 s2 复制到 s1 的末尾，直到遇到空字符或已复制 n 个字符，以先发生者为准。返回 s1。

```
int strncmp (s1, s2, n)
```

执行与 strcmp 相同的功能，但最多处理 n 个字符

