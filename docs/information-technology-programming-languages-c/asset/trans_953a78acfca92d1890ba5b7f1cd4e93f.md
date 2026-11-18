

h-pp-tokens:
  h-preprocessing-token
  h-pp-tokens h-preprocessing-token
has-include-expression:
  __has_include ( < h-char-sequence > )
  __has_include ( " q-char-sequence " )
  __has_include ( string-literal )
  __has_include ( < pp-tokens > )

1 控制条件包含的表达式应为整型常量表达式，但标识符（包括与关键字词法相同的标识符）按下文所述解释（见145），并且可以包含零个或多个作为一元运算子表达式的 defined-macro-expression 和/或 has-include-expression。

2 如果标识符当前定义为宏名称（即，它是预定义的，或者它曾是 #define 预处理指令的主体，且中间没有带有相同主体标识符的 #undef 指令），则 defined-macro-expression 求值为 1；否则求值为 0。

3 只有在第一种和第二种形式均不匹配时，才会考虑 has-include-expression 的第三种和第四种形式；在这种情况下，预处理标记的处理方式与普通文本相同。

4 每个包含的 has-include-expression 中由圆括号括起来的预处理标记序列所标识的头文件或源文件，将被搜索，就好像该预处理标记序列是 #include 指令中的 pp-tokens 一样，只不过不再进行进一步的宏展开。如果这样的指令不满足 #include 指令的语法要求，则程序形式不正确。如果源文件搜索成功，has-include-expression 求值为 1；如果搜索失败，求值为 0。

5 #ifdef 和 #ifndef 指令以及 defined 条件包含运算符，应将 __has_include 视为一个已定义宏的名称。标识符 __has_include 不得出现在本节未提及的任何上下文中。

6 在所有宏替换发生后，剩余的每个预处理标记（在将成为控制表达式的预处理标记列表中）都应具有词法形式的标记（5.6）。

7 形式为
# if constant-expression new-line group_opt
# elif constant-expression new-line group_opt
的预处理指令，用于检查控制常量表达式是否求值为非零。

8 在求值之前，将成为控制常量表达式的预处理标记列表中的宏调用将被替换（除了由 defined 一元运算符修饰的宏名称除外），处理方式与普通文本相同。如果 token defined 是由此替换过程生成的，或者使用 defined 一元运算符在宏替换之前不符合两种指定形式之一，则行为未定义。

9 在执行所有由于宏展开以及 defined-macro-expression 和 has-include-expression 求值而进行的替换后，所有剩余的标识符和关键字（true 和 false 除外）都将被替换为 pp-number 0，然后将每个预处理标记转换为标记。[注：替代标记（5.5）不是标识符，即使其拼写完全由字母和下划线组成。因此它不受此替换的约束。——注结束]

10 生成的标记构成控制常量表达式，该表达式根据 8.20 的规则进行求值，使用的算术至少具有 21.3 中指定的范围。为了进行此标记转换和求值，所有有符号和无符号整数类型的行为就好像它们分别具有 intmax_t 或 uintmax_t（21.4）的相同表示一样。[注：因此，在 std::numeric_limits<int>::max() 为 0x7FFF 且 std::numeric_limits<unsigned int>::max() 为 0xFFFF 的实现中，整数字面量 0x8000 在 #if 表达式内是有符号且为正的，尽管它在翻译阶段 7（5.2）中是无符号的。——注结束] 这包括解释字符字面量，这可能涉及将转义序列转换为执行字符集成员。这些字符字面量的数值是否与相同字符字面量出现在表达式中（#if 或 #elif 指令除外）时获得的值相匹配，由实现定义。[注：因此，以下 #if 指令和 if 语句中的常量表达式不保证在这两个上下文中求值为相同的值：

```
#if 'z' - 'a' == 25
 if ('z' - 'a' == 25)
 if ('z' - 'a' == 25)
```

——注结束] 此外，单字符字符字面量是否可能具有负值由实现定义。在继续处理之前，每个类型为 bool 的子表达式都要进行整型提升。

145 因为控制常量表达式在翻译阶段 4 中求值，所以所有标识符要么是宏名称，要么不是宏名称——根本不存在关键字、枚举常量等。

11 形式为
# ifdef identifier new-line group_opt
# ifndef identifier new-line group_opt
的预处理指令，用于检查标识符是否当前定义为宏名称。它们的条件分别等价于 #if defined identifier 和 #if !defined identifier。

12 按顺序检查每个指令的条件。如果其求值为假（零），则其控制的组将被跳过：指令仅被处理到确定指令的名称为止，以便跟踪嵌套条件的层级；其余指令的预处理标记被忽略，组中的其他预处理标记也被忽略。只有第一个控制条件求值为真（非零）的组会被处理；任何后续组都将被跳过，它们的控制指令将被处理，就好像它们位于一个被跳过的组中一样。如果没有任何条件求值为真，并且存在 #else 指令，则由 #else 控制的组会被处理；如果没有 #else 指令，则直到 #endif 之前的所有组都将被跳过。[146]

[示例：这演示了一种仅在可用时包含库可选设施的方法：

```
#if __has_include(<optional>)
 # include <optional>
 # define have_optional 1
 #elif __has_include(<experimental/optional>)
 # include <experimental/optional>
 # define have_optional 1
 # define experimental_optional 1
 #else
 # define have_optional 0
 #endif
 —示例结束]
```

146) 如语法所示，在终止换行符之前，预处理标记不得紧跟在 #else 或 #endif 指令之后。但是，注释可以出现在源文件的任何位置，包括在预处理指令内。

## 19.2 源文件包含 [cpp.include]

1 #include 指令应标识可由实现处理的头文件或源文件。

2 形式为
# include < h-char-sequence > new-line
的预处理指令，将搜索一系列实现定义的位置，以查找由 < 和 > 分隔符之间指定的序列唯一标识的头文件，并导致该指令被头文件的全部内容替换。位置的指定方式或头文件的识别方式由实现定义。

3 形式为
# include "q-char-sequence" new-line
的预处理指令，导致该指令被由 " 分隔符之间指定的序列所标识的源文件的全部内容替换。命名的源文件以实现定义的方式搜索。如果不支持此搜索，或搜索失败，则该指令将被重新处理，就好像它读作
# include < h-char-sequence > new-line
并包含原始指令中相同的包含序列（包括任何 > 字符）。

4 形式为
# include pp-tokens new-line
（不匹配前两种形式之一）的预处理指令是允许的。指令中 include 之后的预处理标记将像普通文本一样处理（即，每个当前定义为宏名称的标识符都将被其替换列表的预处理标记替换）。如果所有替换后生成的指令不匹配前两种形式之一，则行为未定义。147 将 < 和 > 预处理标记对或一对 " 字符之间的一系列预处理标记组合成单个头文件名称预处理标记的方法由实现定义。

5 实现应为由一个或多个非数字或数字（5.10）后跟一个句点（. ）和一个单个非数字组成的序列提供唯一映射。第一个字符不得是数字。实现可以忽略字母大小写的区别。

6 #include 预处理指令可以出现在由于另一个文件中的 #include 指令而被读取的源文件中，直到实现定义的嵌套限制为止。

7 [注：尽管实现可以提供一种机制来使任意源文件可供 < > 搜索使用，但通常程序员应为实现提供的头文件使用 < > 形式，为实现控制之外的源文件使用 " " 形式。例如：

```
# include "stdio.h"
#include <unistd.h>
#include "useulib.h"
#include "myprog.h"
— 注结束]
```

8 [示例：这说明了宏替换的 #include 指令：

```
#if VERSION == 1
# define INCFILE "vers1.h"
#elif VERSION == 2
# define INCFILE "vers2.h" // and so on
#else
# define INCFILE "versN.h"
#endif
#include INCFILE
— 示例结束]
```

## 19.3 宏替换 [cpp.replace]

1 当且仅当两个替换列表中的预处理标记具有相同的数量、顺序、拼写和空白分隔时，它们才相同，其中所有空白分隔都被视为相同。

2 当前定义为对象式宏（见下文）的标识符可以由另一个 #define 预处理指令重新定义，前提是第二个定义是对象式宏定义且两个替换列表相同，否则程序形式不正确。同样，当前定义为

147) 请注意，相邻的字符串字面量不会连接成单个字符串字面量（参见 5.2 中的翻译阶段）；因此，导致两个字符串字面量的展开是一条无效的指令。

