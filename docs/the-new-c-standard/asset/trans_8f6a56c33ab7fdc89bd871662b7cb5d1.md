

### 注释

非常感谢。

**861** 翻译时对浮点常量的转换应与库函数在执行时对字符串的转换相匹配，前提是两种转换的输入匹配、结果格式相同，且使用默认的执行时舍入规则。[64]

### 注释

C 库包含编写翻译器所需的许多支持函数。将这些函数提供在 C 库中，既是为了让实现厂商能够复用其代码，也是为了允许行为被复制。如果翻译器及其库都使用相同的函数来执行数值转换，那么两种环境之间很可能具有行为一致性。函数 `strtod` 就是这种情况的一个示例。然而，只有当两种环境中的各种浮点模式标志也相同时，其行为才会相同。

### C90

此建议在 C99 中是新增的。

### C++

C++ 标准中未明确指定此类要求。

### 其他语言

许多语言翻译器的一个共同特征是它们是用它们所翻译的语言编写的，即使是 Cobol。如果翻译器不是用其自身语言编写的，那么最常见的实现语言是 C。语言必然指定执行字符串与浮点值之间转换的功能。然而，正是它们的 I/O 机制执行此转换，生成的字符串或浮点值否则不会对正在执行的程序可用。

Fortran 的库中包含大量数值函数，Java 也是如此。这两种语言都有使用各自语言编写其库的既定惯例。虽然在 Fortran 的情况下，也有使用 C 编写的函数的历史。Java 在 `java.lang.Float` 和 `java.lang.Double` 中定义了转换函数。

### 常见实现

大多数 C 翻译器是用 C 编写的，并调用与其运行时库提供的相同的函数。

### 编码指南

浮点值在程序执行期间可以通过两种可能的路径出现。它们可以是被翻译以形成程序映像的字符序列的一部分，也可以是从流中读取的字符序列，并使用 7.20.1.3 条款中定义的函数进行转换。在独立环境中，主机处理器的浮点支持可能与翻译时可用的不同（它可能通过调用内部实现库函数来实现）。

浮点数的原始来源可能相同；例如，一个包含逗号分隔值列表的文件，该文件在翻译时被 `#included`，并在程序执行期间读取。

**Rev 861.1** 程序不应依赖于源代码中出现的浮点常量的值与使用相同字符序列作为其第一个参数调用 `strtod` 所返回的值相等。

### 示例

```c
#include <stdio.h>
#include <stdlib.h>

#define fint_constant_eq_flt_string(x) (x == strtod(#x, NULL))

void f(void)
{
    if (fint_constant_eq_flt_string(1.2345))
    printf("This translator may not be implemented using its own library\n");
}
```

64) 库函数的规范建议的转换精度高于浮点常量所要求的精度（参见 7.20.1.3）。

### 注释

7.20.1.3 条款描述了 strtod、strtof 和 strtold 函数。

### C++

C++ 标准中未作此观察。C++ 标准通过引用包含 C 库，因此从逻辑上讲，此声明在 C++ 中也成立。

## 6.4.4.3 枚举常量

```
enumeration-constant:
identifier
```

### 注释

没有翻译阶段会将作为枚举常量的标识符替换为其常量值。

### C++

C++ 语法使用终止符 enumerator。

### 其他语言

包含枚举常量的其他语言也将它们指定为标识符。

### 编码指南

枚举常量标识符的命名约定问题在其他地方讨论。

### 语义

声明为枚举常量的标识符具有 int 类型。

### 注释

> 在枚举说明符的右花括号之后，每个枚举量具有其枚举的类型。在右花括号之前，每个枚举量的类型是其初始化值的类型。如果为枚举量指定了初始化器，则初始化值与表达式具有相同的类型。如果为第一个枚举量未指定初始化器，则类型为未指定的整型。否则，类型与前一个枚举量的初始化值的类型相同，除非该值无法在该类型中表示，在这种情况下，类型为足以包含递增值的未指定整型。

这是一组相当复杂的规则。它们最有趣的后果是，在同一类型定义中，每个枚举量可以具有不同的类型（至少在枚举定义期间）：

```c
#include <limits.h>

enum TAG { E1 = 2L,
        E2 = sizeof(E1), // E1 has type long
        E3 = 9,        // E2 has type size_t, value sizeof(long)
        E4 = '4',      // E3 has type int
        E5 = 47,       // E4 has type char
        E6 = INT_MAX,  // E5 has type int
        E7,            // E6 has type int
        E8 = sizeof(E4), // E7 has type int, or a long?
        }              // E8 has type size_t, value sizeof(char)
        e_val;         // final type is decided when the } is encountered

int probably_a_C_translator(void)
{
    return (E2 == E7);
}
```

使用 C++ 翻译器开发的源代码可能包含枚举，如果由 C 翻译器处理，其值会导致约束违规。

```c
#include <limits.h>
enum TAG { E1 = LONG_MAX }; /* Constraint violation if LONG_MAX != INT_MAX */
```

### 其他语言

在大多数包含枚举常量的其他语言中，枚举常量的类型是枚举类型，该类型通常不同于整型。

### 常见实现

一些实现支持在枚举声明中使用 short 和 long 类型[1058] 来显式指定枚举常量的类型，而其他实现[942] 使用 pragma 或命令行选项。[359]

### 编码指南

枚举常量的潜在用途在其他地方讨论。总的来说，这些用途暗示枚举常量属于唯一类型——即其定义所在的枚举类型。只有在使用枚举常量的值时（例如，作为算术或按位运算的操作数），将其视为具有某个整型才是必要。将具有枚举类型的对象与该类型的相关枚举常量作为表达式中的操作数混合使用所涉及的问题在其他地方讨论。

## 6.4.4.4 字符常量

```
character-constant:
' c-char-sequence '
L' c-char-sequence '
c-char-sequence:
    c-char
    c-char-sequence c-char
c-char:
    any member of the source character set except
    the single-quote ', backslash \, or new-line character
    escape-sequence
escape-sequence:
    simple-escape-sequence
    octal-escape-sequence
    hexadecimal-escape-sequence
    universal-character-name
simple-escape-sequence: one of
    \' \" \? \\
    \a \b \f \n \r \t \v
octal-escape-sequence:
    octal-digit
    octal-digit octal-digit
    octal-digit octal-digit octal-digit
hexadecimal-escape-sequence:
    \x hexadecimal-digit
    hexadecimal-escape-sequence hexadecimal-digit
```

### 注释

以下是可能导致语法违规的未定义行为：

```c
1 char c = '\z';
```

因为语法枚举了反斜杠后面可能跟随的字符。反斜杠后面必须跟随 C 语法中列出的字符之一。这个字符序列被标记为：

{char} {c} == {'}{(}{z}{'}{;}

字符常量（不包含多于一个字符）实际上前面有一个隐式转换到 char 类型。如果该类型是有符号的且常量足够大，则结果值可能是负数（最常见的未定义行为是回绕）。

提议添加 '\e' 表示 ASCII ESC ('\033') 未被采纳，因为其他流行字符集没有明显的等效项。

将通用字符名作为转义序列包含在内，消除了在其他引用转义序列的措辞中显式包含它的必要性（例如，在条件包含中）。

小写字母作为转义序列也为未来标准化保留，尽管允许在扩展中使用其他字母。

### C90

对通用字符名的支持是 C99 中的新增内容。

