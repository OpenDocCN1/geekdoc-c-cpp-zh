

| 行号 | Prog 8-30.c | 修改后的代码 |
| :--- | :--- | :--- |
| 1 | //Suppression of warning messages | //Suppression of warning messages |
| 2 | #include <stdio.h> | #include <stdio.h> |
| 3 | #define PI 2 | #pragma warn -dup |
| 4 | #define PI 4 | #pragma warn -pia |
| 5 | main() | #pragma warn -rch |
| 6 | { | #pragma warn -rvl |
| 7 | int a=0; | #pragma warn -aus |
| 8 | if(a=PI) | #define PI 2 |
| 9 | printf("The value of PI is %d",PI); | #define PI 4 |
| 10 | return 1; | main() |
| 11 | printf("This is unreachable statement"); | { |
| 12 | } | int a=0; |
| 13 | | if(a=PI) |
| 14 | | printf("The value of PI is %d",PI); |
| 15 | | return 1; |
| 16 | | printf("This is unreachable statement"); |
| 17 | | } |
| | 输出窗口 | 输出窗口 |
| | PI 的值为 4 | PI 的值为 4 |
| | 警告(5): | 警告(0) |
| | PI 的重新定义不相同 | 备注: |
| | 函数 main() 中可能存在错误的赋值 | • 通过使用 pragma 指令抑制了所有警告 |
| | 函数 main() 中存在不可达代码 | |
| | 函数 main() 应返回一个值 | |
| | 在函数 main() 中，变量 a 被赋值但从未使用 | |

程序 8-30 | 说明使用 pragma 指令抑制各种警告的程序

- 3. #pragma startup 和 #pragma exit：#pragma startup 和 #pragma exit 指令可用于在函数 main 执行之前和之后执行一个函数。这些指令可以写为：

```
#pragma startup function-name
#pragma exit function-name
```

程序 8-31 中的代码片段说明了 #pragma startup 和 #pragma exit 指令的用法。

| 行号 | Prog 8-31.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //pragma startup and pragma exit directives | 这将在 main 之前执行 |
| 2 | #include <stdio.h> | 这是 main 函数 |
| 3 | function_before_main() | 这将在 main 之后执行 |
| 4 | { | 备注: |
| 5 | printf("This will be executed before main\n"); | • 输出表明，函数 function_before_main 在函数 main 执行之前执行，函数 function_after_main 在函数 main 执行之后执行 |
| 6 | } | |
| 7 | function_after_main() | |
| 8 | { | |
| 9 | printf("This will be executed after main\n"); | |
| 10 | } | |
| 11 | #pragma startup function_before_main | • 函数 function_before_main 和 function_after_main 必须在与 pragma 指令一起使用之前定义 |
| 12 | #pragma exit function_after_main | • 函数 function_before_main 可为函数 main 设置一些先决条件，而 function_after_main 可执行一些清理任务 |
| 13 | #include <stdio.h> | |
| 14 | { | |
| 15 | printf("This is main function\n"); | |
| 16 | } | |

程序 8-31 | 说明使用 pragma startup 和 pragma exit 的程序

## 8.3.4.6 条件编译指令

条件编译意味着，只有当某个条件为真时，程序的一部分才会被编译。可用的条件编译指令如下：

```
#if, #ifdef, #ifndef, #else, #elif, #endif
```

使用条件编译指令的语法如表 8.6 所示。

| 序号 | 条件编译指令 | 语法 | 语义 |
| :--- | :--- | :--- | :--- |
| 1. | #if-#endif | #if constant-exp statements-set1 #endif | 仅当常量表达式求值为真时，编译器才编译该语句集 |
| 2. | #if-#else-#endif | #if constant-exp statements-set1 #else statements-set2 #endif | 如果常量表达式求值为真，则编译语句集1，否则编译语句集2 |
| 3. | #if-#elif-#endif | #if constant-exp1 statements-set1 #elif constant-exp2 statements-set2 #endif | 如果常量表达式1求值为真，则编译语句集1。仅当常量表达式1求值为假且常量表达式2求值为真时，才编译语句集2 |
| 4. | #ifdef-#endif | #ifdef identifier statements-set #endif | 仅当标识符是预定义宏名，或之前已用 #define 预处理指令定义为宏（且中间未使用同名 #undef 指令）时，才编译该语句集 |
| 5. | #ifdef-#else-#endif | #ifdef identifier statements-set1 #else statements-set2 #endif | 仅当标识符是预定义宏名，或之前已用 #define 预处理指令定义为宏名（且中间未使用同名 #undef 指令）时，才编译语句集1。否则，编译语句集2 |
| 6. | #ifdef...#endif | #ifdef identifier statements-set1 #elif constant-exp statements-set2 #endif | 仅当标识符是预定义宏，或之前已用 #define 预处理指令定义为宏（且中间未使用同名 #undef 指令）时，才编译语句集1。如果未定义名为标识符指定的宏，且常量表达式求值为真，则编译语句集2。如果宏未被事先定义且常量表达式求值为假，则不编译任何语句集 |
| 7. | #ifndef...#endif | #ifndef identifier statements-set #endif | 如果未事先定义名为标识符指定的宏，则编译该语句集 |
| 8. | #ifdef...#else...#endif | #ifdef identifier statements-set1 #else statements-set2 #endif | 如果未事先定义名为标识符指定的宏，则编译语句集1。否则，编译语句集2 |
| 9. | #ifdef...#elif...#endif | #ifdef identifier statements-set1 #elif constant-exp statements-set2 #endif | 仅当未事先定义名为标识符指定的宏时，才编译语句集1。如果名为标识符指定的宏是预定义宏，或已用 #define 指令定义（且中间未使用同名 #undef 指令），且常量表达式求值为真，则编译语句集2。如果宏已被定义且常量表达式求值为假，则不编译任何语句集 |

关于使用条件编译指令的重要要点如下：

- 1. 条件编译预处理指令可以出现在程序中的任何位置。
- 2. 语句集可以为空，可以包含预处理指令和/或 C 语句。

程序 8-32 中的代码片段说明了条件编译指令的用法。

| 行号 | Prog 8-32.c | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Conditional compilation directives | 嵌入式系统用于实时应用 |
| 2 | #include <stdio.h> | |
| 3 | #define EMBEDDED0 | |
| 4 | #ifdef EMBEDDED | |
| 5 | #error This code is meant for embedded systems only | |
| 6 | #endif | |
| 7 | main() | |
| 8 | { | |
| 9 | #ifdef EMBEDDED | |
| 10 | printf("Embedded systems are used in real time applications\n"); | |
| 11 | #else | |
| 12 | This part of program will not be compiled | |
| 13 | Put code meant for Non-embedded systems | |
| 14 | #endif | |
| 15 | } | |

程序 8-32 | 说明使用条件编译指令的程序

## 8.4 总结

- 1. 翻译器是一个将用源语言编写的程序转换为目标语言中等效程序的程序。
- 2. 翻译器根据其源语言和目标语言的类别进行分类。
- 3. 根据源语言和目标语言的类别，翻译器分为预处理器、编译器、汇编器和解释器。
- 4. 预处理器是在编译器之前调用的翻译器。
- 5. 预处理器由称为预处理指令的命令控制，这些指令不是 C 语言的一部分。
- 6. 将源程序文件转换为可执行文件共有八个翻译阶段。
- 7. 三字符替换是翻译的第一阶段。在此阶段，三字符序列被替换为其等效的单字符。
- 8. 在翻译的第二阶段（称为行拼接）中，预处理器会删除每个紧随换行字符之后的反斜杠字符实例。
- 9. 翻译的第三阶段是标记化，在此期间，源文件被分解为预处理标记和一系列空白字符。
- 10. 在翻译的第四阶段，预处理指令被执行，宏被展开。
- 11. 预处理指令始终以 #（井号）符号开头。
- 12. 宏是 C 预处理器提供的一种功能，通过该功能，一个标记可以被用户定义的字符序列替换。
- 13. 可创建两种类型的宏：对象类宏和函数类宏。
- 14. 对象类宏也称为符号常量。
- 15. 函数类宏是带参数的宏。
- 16. 如果函数类宏的行为类似于函数调用，则称其为安全。
- 17. 如果宏定义和使用不当，可能会引起问题。

