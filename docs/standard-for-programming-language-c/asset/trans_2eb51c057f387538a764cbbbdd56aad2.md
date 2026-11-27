

```
endif-line:
    # endif    new-line
text-line:
    pp-tokens_opt new-line
conditionally-supported-directive:
    pp-tokens new-line
lparen:
    a ( character not immediately preceded by white-space
identifier-list:
    identifier
    identifier-list , identifier
replacement-list:
    pp-tokens_opt
pp-tokens:
    preprocessing-token
    pp-tokens preprocessing-token
new-line:
    the new-line character
```

2 文本行不以 # 预处理标记开头。条件支持指令不得以语法中出现的任何指令名称开头。条件支持指令是条件支持的，具有实现定义的语义。

3 当处于被跳过的组中（16.1）时，指令语法被放宽，以允许在指令名称和随后的换行字符之间出现任意预处理标记序列。

4 在预处理指令内部预处理标记之间（从引入的 # 预处理标记之后直到终止换行字符之前）唯一允许出现的空白字符是空格和水平制表符（包括在翻译阶段 3 中替换了注释或可能其他空白字符的空格）。

5 实现可以有条件地处理和跳过源文件的部分、包含其他源文件以及替换宏。这些功能称为预处理，因为从概念上讲，它们发生在生成的翻译单元的翻译之前。

6 除非另有说明，否则预处理指令中的预处理标记不受宏展开的影响。

> [示例：在：
> #define EMPTY
> EMPTY # include <file.h>
> 第二行上的预处理标记序列不是预处理指令，因为它在翻译阶段 4 开始时不以 # 开头，即使在宏 EMPTY 被替换后也会如此。—— 示例结束]

## 16.1 条件包含 [cpp.cond]

```
defined-macro-expression:
    defined identifier
    defined ( identifier )
h-preprocessing-token:
    any preprocessing-token other than >
```

```
h-pp-tokens:
    h-preprocessing-token
    h-pp-tokens h-preprocessing-token

has-include-expression:
    __has_include ( < h-char-sequence > )
    __has_include ( " q-char-sequence " )
    __has_include ( string-literal )
    __has_include ( < h-pp-tokens > )
```

- 1 控制条件包含的表达式应为整型常量表达式，但标识符（包括与关键字词法相同的标识符）按下文所述的 145) 进行解释，并且它可以包含零个或多个定义为一元运算符表达式的 defined-macro-expression 和/或 has-include-expression。

- 2 如果标识符当前定义为宏名称（即，它是预定义的，或者它曾是 #define 预处理指令的主题且没有相同主题标识符的中间 #undef 指令），则 defined-macro-expression 求值为 1，否则求值为 0。

- 3 只有在第一种或第二种形式都不匹配时，才会考虑 has-include-expression 的第三种和第四种形式，在这种情况下，预处理标记的处理方式与普通文本相同。

- 4 每个包含的 has-include-expression 中由括号内的预处理标记序列标识的头文件或源文件，将被搜索，就好像该预处理标记序列是 #include 指令中的 pp-tokens 一样，只是不再执行进一步的宏展开。如果这样的指令不满足 #include 指令的语法要求，则程序格式错误。如果源文件搜索成功，has-include-expression 求值为 1，如果搜索失败，则求值为 0。

- 5 #ifdef 和 #ifndef 指令以及定义的条件包含运算符，应将 __has_include 视为已定义宏的名称。标识符 __has_include 不得出现在本节未提及的任何上下文中。

- 6 在所有宏替换发生后，剩余的每个预处理标记（在将成为控制表达式的预处理标记列表中）都应为标记的词法形式（2.6）。

- 7 形式为下列内容的预处理指令：

  # if constant-expression new-line group_opt
  # elif constant-expression new-line group_opt

- 8 在求值之前，将成为控制常量表达式的预处理标记列表中的宏调用将被替换（由 defined 一元运算符修改的宏名称除外），就像在普通文本中一样。如果 token defined 是此替换过程的结果，或者使用 defined 一元运算符在宏替换之前不匹配两个指定形式之一，则行为未定义。

- 9 在执行所有由于宏展开以及对 defined-macro-expression 和 has-include-expression 的求值后，所有剩余的标识符和关键字（true 和 false 除外）都将被替换为 pp-number 0，然后将每个预处理标记转换为标记。[注：替代标记（2.5）不是标识符，即使其拼写完全由字母和下划线组成。因此它不受此替换的影响。—— 注结束]

- 10 生成的标记构成控制常量表达式，并根据 5.20 的规则使用至少具有 18.3 中指定范围的算术进行求值。为了进行此标记转换和求值，所有有符号和无符号整数类型的行为就好像它们分别具有与 intmax_t 或 uintmax_t（18.4）相同的表示。[注：因此，在 std::numeric_limits<int>::max() 为 0x7FFF 且 std::numeric_limits<unsigned int>::max() 为 0xFFFF 的实现中，整数字面量 0x8000 在 #if 表达式中是有符号且为正的，即使它在翻译阶段 7（2.2）中是无符号的。—— 注结束] 这包括解释字符字面量，这可能涉及将转义序列转换为执行字符集成员。这些字符字面量的数值是否与相同字符字面量出现在表达式中（#if 或 #elif 指令除外）时获得的值匹配，由实现定义。[ 注：因此，以下 #if 指令和 if 语句中的常量表达式不保证在这两个上下文中求值为相同的值：

```
#if 'z' - 'a' == 25
if ('z' - 'a' == 25)
```

— 注结束 ] 另外，单字符字符字面量是否可能具有负值由实现定义。在处理继续之前，类型为 bool 的每个子表达式都要进行整型提升。

- 11 形式为下列内容的预处理指令：

  # ifdef identifier new-line group_opt
  # ifndef identifier new-line group_opt

  检查标识符是否当前定义为宏名称。它们的条件分别等价于 #if defined identifier 和 #if !defined identifier。

- 12 按顺序检查每个指令的条件。如果它求值为 false（零），则它控制的组被跳过：指令仅处理到确定指令的名称，以便跟踪嵌套条件的层级；其余指令的预处理标记被忽略，组中的其他预处理标记也被忽略。只有第一个控制条件求值为 true（非零）的组会被处理；任何后续组都被跳过，它们的控制指令被处理得好像它们位于被跳过的组中一样。如果没有任何条件求值为 true，并且存在 #else 指令，则由 #else 控制的组被处理；如果没有 #else 指令，则直到 #endif 的所有组都被跳过。146)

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
```

— 示例结束 ]

## 16.2 源文件包含 [cpp.include]

- 1 #include 指令应标识可由实现处理的头文件或源文件。

- 2 形式为下列内容的预处理指令：

  # include < h-char-sequence > new-line

  搜索一系列实现定义的位置，查找由 < 和 > 分隔符之间指定的序列唯一标识的头文件，并导致该指令被头文件的全部内容替换。位置的指定方式和头文件的标识方式由实现定义。

- 3 A preprocessing directive of the form

145) 因为控制常量表达式在翻译阶段 4 期间求值，所以所有标识符要么是宏名称，要么不是宏名称——根本不存在关键字、枚举常量等。

146) 如语法所示，预处理标记不得在终止换行字符之前跟在 #else 或 #endif 指令之后。但是，注释可以出现在源文件的任何位置，包括在预处理指令中。

