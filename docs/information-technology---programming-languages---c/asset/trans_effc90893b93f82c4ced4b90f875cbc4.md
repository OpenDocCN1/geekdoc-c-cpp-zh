

## 15.5.2 函数 std::unexpected()

- 1 如果具有动态异常规范的函数抛出了未在动态异常规范中列出的异常，则在为前一个函数完成栈展开后，立即调用函数 std::unexpected()（D.11）。

- 2 [注：默认情况下，std::unexpected() 调用 std::terminate()，但程序可以安装自己的处理程序函数（D.11.2）。在任一情况下，以下段落中的约束均适用。—— 结束注]

- 3 函数 std::unexpected() 不得返回，但可以抛出（或重新抛出）一个异常。如果它抛出一个新异常，且该异常被先前被违反的异常规范所允许，则在违反了异常规范的函数的调用处将继续查找另一个处理程序。如果它抛出或重新抛出一个动态异常规范不允许的异常，则会发生以下情况：如果动态异常规范不包括类 std::bad_exception（18.8.2），则调用函数 std::terminate()，否则抛出的异常将被替换为类型为 std::bad_exception 的实现定义对象，并在违反了动态异常规范的函数的调用处继续查找另一个处理程序。

- 4 因此，动态异常规范保证只会抛出列出的异常。如果动态异常规范包括类型 std::bad_exception，则列表中未列出的任何异常都可能在函数 std::unexpected() 中被替换为 std::bad_exception。

## 15.5.3 函数 std::uncaught_exception()

- 1 函数 std::uncaught_exception() 在完成异常对象（15.1）的初始化后，直到完成为异常激活处理程序（15.3, 18.8.4）之前返回 true。这包括栈展开。如果异常被重新抛出（15.1），std::uncaught_exception() 从重新抛出点开始直到重新抛出的异常再次被捕获之前返回 true。

## 16 预处理指令 [cpp]

- 1 预处理指令由满足以下约束的预处理标记序列组成：序列中的第一个标记是 # 预处理标记，它（在翻译阶段 4 开始时）要么是源文件中的第一个字符（可选地在不包含换行符字符的空白之后），要么紧跟在包含至少一个换行符字符的空白之后。序列中的最后一个标记是紧跟在第一个标记之后的第一个换行符字符。146) 即使换行符字符出现在否则会被视为类函数宏调用的内容中，换行符字符也会结束预处理指令。

```
preprocessing-file:
    group_opt
group:
    group-part
    group group-part
group-part:
    if-section
    control-line
    text-line
    # non-directive
if-section:
    if-group elif-groups_opt else-group_opt endif-line
if-group:
    # if constant-expression new-line group_opt
    # ifdef identifier new-line group_opt
    # ifndef identifier new-line group_opt
elif-groups:
    elif-group
    elif-groups elif-group
elif-group:
    # elif constant-expression new-line group_opt
else-group:
    # else new-line group_opt
endif-line:
    # endif new-line
```

146) 因此，预处理指令通常被称为“行”。这些“行”没有其他语法意义，因为在预处理过程中的某些情况下除外，所有空白均等效（例如，参见 16.3.2 中的 # 字符串字面量创建运算符）。

```
control-line:
  # include      pp-tokens new-line
  # define       identifier replacement-list new-line
  # define       identifier lparen identifier-list_opt ) replacement-list new-line
  # define       identifier lparen ... ) replacement-list new-line
  # define       identifier lparen identifier-list , ... ) replacement-list new-line
  # undef        identifier new-line
  # line
  # line         pp-tokens new-line
  # error        pp-tokens_opt new-line
  # pragma       pp-tokens_opt new-line
  # new-line
text-line:
  pp-tokens_opt new-line
non-directive:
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

- 2 文本行不得以 # 预处理标记开头。非指令不得以语法中出现的任何指令名称开头。

- 3 当处于被跳过的组（16.1）中时，指令语法被放宽，以允许在指令名称和随后的换行符字符之间出现任意预处理标记序列。

- 4 在预处理指令内部（从引入的 # 预处理标记之后直到终止换行符字符之前）预处理标记之间出现的唯一空白字符是空格和水平制表符（包括在翻译阶段 3 中替换了注释或可能的其他空白字符的空格）。

- 5 实现可以有条件地处理和跳过源文件的部分、包含其他源文件以及替换宏。这些功能称为预处理，因为从概念上讲，它们发生在生成的翻译单元的翻译之前。

- 6 预处理指令内的预处理标记不受宏展开影响，除非另有说明。

[示例: 在:
#define EMPTY
EMPTY # include <file.h>
第二行上的预处理标记序列 *不是* 预处理指令，因为它在翻译阶段 4 开始时不以 # 开头，即使在宏 `EMPTY` 被替换后也会如此。——*结束示例*]

### 16.1 条件包含 [cpp.cond]

- 1 控制条件包含的表达式应为整型常量表达式，但标识符（包括与关键字词法相同的标识符）按下文所述147 进行解释，并且它可以包含形式为

```
defined identifier
```

或

```
defined ( identifier )
```

的一元运算符表达式，如果标识符当前定义为宏名称（即，它是预定义的，或者它曾是 #define 预处理指令的对象且中间没有带有相同标识符的 #undef 指令），则其求值为 1，否则求值为 0。

- 2 在所有宏替换发生后，剩余（将成为控制表达式的预处理标记列表中）的每个预处理标记都应为标记的词法形式（2.7）。

- 3 形式为

```
# if constant-expression new-line group_opt
```

或

```
# elif constant-expression new-line group_opt
```

的预处理指令检查控制常量表达式是否求值为非零。

- 4 在求值之前，将成为控制常量表达式的预处理标记列表中的宏调用被替换（除了由 defined 一元运算符修饰的宏名称外），就像在普通文本中一样。如果标记 *defined* 是由于此替换过程生成的，或者 defined 一元运算符的使用在宏替换之前不匹配两个指定形式之一，则行为未定义。在执行宏展开和 defined 一元运算符的所有替换后，除 *true* 和 *false* 之外的所有剩余标识符和关键字148 都被替换为 pp-number 0，然后将每个预处理标记转换为标记。生成的标记构成控制常量表达式，并根据 5.19 的规则使用至少具有 18.3 中指定范围的算术进行求值。为了进行此标记转换和求值，所有有符号和无符号整数类型的行为就好像它们分别具有 *intmax_t* 或 *uintmax_t*（18.4.1）149 的相同表示一样。这包括解释字符字面量，这可能涉及将转义序列转换为执行字符集成员。这些字符字面量的数值是否与相同字符字面量出现在表达式中（#if 或 #elif 指令除外）时获得的值相匹配是实现定义的。150 此外，单字符字符字面量是否可能具有负值是实现定义的。每个类型为 *bool* 的子表达式在继续处理之前都要进行整型提升。

147) 因为控制常量表达式在翻译阶段 4 期间求值，所有标识符要么是宏名称，要么不是宏名称——根本不存在关键字、枚举常量等。

148) 替代标记（2.6）不是标识符，即使其拼写完全由字母和下划线组成。因此，它不受此替换的影响。

149) 因此，在 `std::numeric_limits<int>::max()` 为 0x7FFF 且 `std::numeric_limits<signed int>::max()` 为 0x7FFF 的实现中，整数字面量 `0x8000` 在 #if 表达式中是有符号且为正的，尽管在其他上下文中它是无符号的（6.7.2）。

150) 因此，以下 #if 指令和 if 语句中的常量表达式不保证在这两个上下文中求值相同。

```
#if 'z' - 'a' == 25
if ('z' - 'a' == 25)
```

