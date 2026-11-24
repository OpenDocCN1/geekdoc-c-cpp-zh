

| 行 | Prog 8-25.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | // Scope of macro definitions | 宏 MAC 和变量 var 尚未定义 |
| 2 | #include <stdio.h> | 此处无法使用它们 |
| 3 | main() | MAC 的值=10，var=10 |
| 4 | { | 此处可以使用宏 MAC，但不能使用变量 var |
| 5 | printf("Macro MAC and variable var are not yet defined\n"); | 块外的 MAC 值为 10 |
| 6 | printf("They cannot be used here\n"); | 从此之后无法再使用宏 MAC |
| 7 | # | 备注： |
| 8 | #define MAC 10 | • 在块内定义的宏（行号 8）在块外（行号 14）被使用。这表明宏定义的作用域与块结构无关 |
| 9 | int var=10; | • 在宏未定义后使用宏名（使用 #undef）会导致编译错误 |
| 10 | printf("Value of MAC=%d, var=%d\n", MAC, var); | |
| 11 | } | |
| 12 | // Here variable var is inaccessible | |
| 13 | printf("Macro MAC can be used here but variable var cannot\n"); | |
| 14 | printf("Value of MAC outside the block is %d\n", MAC); | |
| 15 | #undef MAC | |
| 16 | printf("Macro MAC cannot be used now onwards"); | |
| 17 | } | |

程序 8-25 | 说明宏定义作用域概念的程序

## 8.3.4.2 源文件包含指令

源文件包含指令 include 告诉预处理器用指令中指定的文件内容替换该指令。include 指令通常用于包含头文件，头文件包含库函数的原型和预定义常量的定义。源文件包含指令 include 有三种不同的写法：

- 1. #include <name-of-file>: #include<name-of-file> 在预先指定的目录列表中搜索源文件（文件名位于尖括号内），并将源文件的全部内容嵌入到自身位置。如果在那里找不到文件，将显示错误 "无法包含 'name-of-file'"。
- 2. #include "name-of-file": #include "name-of-file" 首先在当前工作目录中搜索文件。如果不支持此搜索或搜索失败，则该指令将重新处理，仿佛读取的是 #include<name-of-file>，即将在预先指定的目录列表中进行搜索。如果搜索仍然失败，将显示错误 "无法包含 "name-of-file""。
- 3. #include token-sequence: #include token-sequence 根据预处理标记序列处理后匹配的指令形式，如第 1 点或第 2 点所示搜索文件。

程序 8-26 中的代码片段说明了 include 指令的第三种形式的用法。

| 行 | Prog 8-26.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | // Source file inclusion directive | 源文件包含指令的第三种形式 |
| 2 | #define STR(x) #x | |
| 3 | #include STR(stdio.h) | |
| 4 | main() | |
| 5 | { | |
| 6 | printf("Third form of source file inclusion directive"); | |
| 7 | } | |

程序 8-26 | 说明源文件包含指令用法的程序

## 8.3.4.3 #line 指令

line 指令用于重置由 __LINE__ 和 __FILE__ 宏报告的行号和文件名。line 指令用于错误诊断目的。line 指令有两种形式：

- 1. #line constant: 这种形式的 line 指令导致编译器确定下一行源行的行号等于指令中指定的十进制整数常量。它对 __FILE__ 宏报告的文件名没有影响。
- 2. #line constant "Filename": 这种形式的 line 指令导致编译器确定下一行源行的行号由十进制整数常量给出，当前文件由指令中指定的标识符 filename 命名。

程序 8-27 中的代码片段说明了 line 指令的用法。

| 行 | Prog 8-27.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | // line directive | 行号为 5，文件名为 8-27.c |
| 2 | #include <stdio.h> | 现在，行号为 200，文件名为 8-27.c |
| 3 | main() | 最后，行号为 100，文件名为 Abc.c |
| 4 | { | |
| 5 | printf("Line no. is %d, Filename is %s\n", __LINE__, __FILE__ ); | 备注： |
| 6 | #line 200 | • 在第 6 行，line 指令将 200 分配给下一行作为行号 |
| 7 | printf("Now, Line no. is %d, Filename is %s\n", __LINE__, __FILE__ ); | • 在第 8 行，line 指令将 100 分配给下一行作为行号，并将文件名更改为 "Abc.c" |
| 8 | #line 100 "Abc.c" | |
| 9 | printf("At last, Line no. is %d, Filename is %s\n", __LINE__, __FILE__ ); | |
| 10 | } | |

程序 8-27 | 说明 line 指令用法的程序

## 8.3.4.4 #error 指令

error 指令导致预处理器生成自定义诊断消息，并导致编译失败。error 指令有以下形式：

- 1. #error: 此指令导致预处理器在没有任何消息的情况下发出错误。
- 2. #error token-sequence: 此指令导致预处理器发出包含标记序列指定文本的错误消息。

error 指令通常与条件编译指令一起使用。程序 8-28 中的代码片段说明了 error 指令的用法。

| 行 | Prog 8-28.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | // error directive | 编译错误 |
| 2 | #include <stdio.h> | Fatal 8-28C 3: 错误指令：这是一条自定义错误消息 |
| 3 | #error This is a customized error message | |
| 4 | main() | |
| 5 | { | |
| 6 | printf("Use of error directive cause the compilation to fail"); | |
| 7 | } | |

程序 8-28 | 说明 error 指令用法的程序

> 引用参考：有关 error 指令的用法，请参阅问题 25 及其答案。

## 8.3.4.5 pragma 指令

pragma 指令用于向编译器指定各种选项。选项特定于所使用的编译器和平台。pragma 指令配置一些可从命令行配置的编译器选项。请注意，并非所有编译器选项都可以使用 pragma 指令进行配置。无法识别的 pragma 指令会被忽略，不会出现错误或警告消息。强烈建议在参考编译器文档后再使用 pragma 指令。pragma 指令写作如下：

```
#pragma token-sequence
```

pragma 指令的常用形式如下：

- 1. #pragma option: 它写作 #pragma option [options].. 可与 Turbo C 3.0 和 DOS 环境一起使用的常用选项列于表 8.4 中。

表 8.4 | Turbo C 3.0 中可用的一些 pragma 选项

| 序号 | 选项 | 作用 |
| :--- | :--- | :--- |
| 1. | -c | 允许嵌套注释 |
| 2. | -c- | （默认）不允许注释嵌套 |
| 3. | -O | 导致编译器将优化偏向速度而非大小 |
| 4. | -O- | （默认）导致编译器将优化偏向大小而非速度 |
| 5. | -r | （默认）启用使用寄存器变量 |
| 6. | -r- | 禁止使用寄存器变量 |
| 7. | -a | 强制结构成员按机器字边界对齐 |
| 8. | -a- | （默认）结果为字节对齐 |

> 引用参考：字节对齐和机器字对齐（第 9 章）。

程序 8-29 说明了 pragma option -C 的用法。

| 行 | Prog 8-29.c | 修正后的代码 |
| :--- | :--- | :--- |
| 1 | // Nested multi-line comments | // Nested multi-line comments |
| 2 | #include <stdio.h> | #include <stdio.h> |
| 3 | main() | #pragma option -C |
| 4 | { | main() |
| 5 | /* Start of Outer Comment | { |
| 6 | /* Inner Comment */ | /* Start of Comment |
| 7 | End of Outer Comment */ | /* Inner Comment */ |
| 8 | printf("By default nested comments are not allowed"); | End of Outer Comment */ |
| 9 | } | printf("By default nested comments are not allowed"); |
| 10 | | printf("pragma option -C makes them allowed"); |
| 11 | | } |

| 输出窗口（原始） | 输出窗口（修正后） |
| :--- | :--- |
| 编译错误 | 默认不允许嵌套注释 pragma option -C 使其被允许 |

程序 8-29 | 说明使用 pragma option -C 允许嵌套注释的程序

- 2. #pragma warn: #pragma warn 可用于打开、关闭或切换警告的状态。#pragma warn 可写作：

```
#pragma warn +www (Turns on the warning with character code www)
#pragma warn -www (Turns off the warning with character code www)
#pragma warn .www (Toggles the state of warning with character code www)
```

特定警告的字符代码可以通过参考编译器文档确定。可与 Turbo C 3.0 中的 pragma 指令一起使用的常见警告字符代码列于表 8.5 中。

| 序号 | 警告代码 | 警告 |
| :--- | :--- | :--- |
| 1. | dup | ‘macro’ 的重新定义不相同 |
| 2. | voi | void 函数可能不返回值 |
| 3. | rv1 | 函数应返回值 |
| 4. | par | 参数 ‘parameter’ 从未被使用 |
| 5. | pia | 可能的错误赋值 |
| 6. | rch | 不可达代码 |
| 7. | aus | ‘Identifier’ 被赋予从未使用的值 |

程序 8-30 中的代码片段说明了使用 #pragma warn 来抑制上述常见警告。

