

表 1872.1: 包含 defined 运算符的控制表达式出现情况（占所有 #if 和 #elif 预处理指令的百分比）。#elif 预处理指令后跟 defined 运算符的情况占该预处理指令出现次数的 66.5%—.c 文件中（.h 文件中为 75.5%）。基于 .c 和 .h 文件的可见形式。

| Preprocessing Directive | % |
|---|---|
| # if defined ( identifier ) | 15.7 |
| # if defined ( identifier ) || defined ( identifier ) | 5.8 |
| # if defined ( identifier ) && defined ( identifier ) | 2.0 |
| # if defined ( identifier ) | 1.9 |
| # if defined ( identifier ) | 1.9 |
| # if defined ( identifier ) && ! defined ( identifier ) | 1.3 |
| # if defined ( identifier ) && & defined ( identifier ) | 0.9 |
| # if defined ( identifier ) || defined ( identifier ) || defined ( identifier ) | 0.8 |
| # if ! defined ( identifier ) | 0.5 |
| # if defined ( identifier ) || defined ( identifier ) | 0.5 |
| # if ! defined ( identifier ) && ! defined ( identifier ) && ! defined ( identifier ) | 0.3 |
| others | 5.3 |

1873 所有宏替换完成后剩余的每个预处理标记都应具有标记的词法形式（6.4）。

## 注释
此要求与其他地方给出的要求重复。
此句是由对 DR #304 的回复添加的。

1874 141) 因为控制常量表达式在翻译阶段 4 中求值，所有标识符要么是宏名称，要么不是宏名称——根本不存在关键字、枚举常量等。

## 注释
预处理标记在翻译阶段 7 中转换为标记。

## 编码准则
开发人员常见的错误是试图在控制常量表达式中使用 sizeof 运算符。一旦 sizeof 被替换为 0，生成的表达式很可能包含语法违规（即，无需考虑准则建议，因为语法违规会导致生成诊断信息）。

## 语义
1875 形式为
# if constant-expression new-line group_opt
# elif constant-expression new-line group_opt
的预处理指令检查控制常量表达式是否求值为非零。

## 注释
与 if 语句的控制表达式不同，无需将表达式括在圆括号中。此外，C 语言中不存在 elif 形式。没有 #switch 来处理一系列 #if/#else 或 #elif 预处理指令（尽管此类结构已被提议为有价值的扩展，但 C 委员会继续拒绝它）。
#elif 的添加是为了最大限度地减少多向条件中 #endif 指令的堆叠。

## 其他语言
某些语言（例如，Algol 68 和 Ada）也支持 elif 关键字。

## 常见实现
Snelting[1286] 对条件包含指令应用了概念分析，以生成可能程序构建配置的结构和属性的可视化。

## 编码准则
适用于 if 语句的编码准则问题也适用于条件包含指令。

经验表明，开发人员并不总是在可以使用 #elif 形式的上下文中使用它。这种行为的可能原因如下：

- 开发人员对条件的心理模型不包含此结构（if 语句中没有等效结构）。
- 开发人员将 #if/#endif 对视为与其可能嵌套的任何预处理指令在概念上独立。
- 从源代码其他部分剪切和粘贴操作的结果。
- 可移植性。源代码包含许多嵌套条件指令的一个常见原因是处理已移植到的许多不同翻译器和环境的行为。鉴于历史上某些翻译器不支持 #elif 指令，出于必要，源代码可能已删除对此指令的任何使用。

在撰写本文时，没有足够的信息来对准则建议进行成本/效益决策，因此此处未给出任何建议。

#if 指令中的常量表达式有时会被源代码读者求值。该表达式可能包含使用多种不同形式表示的整数常量（例如，十进制、十六进制、字符常量等）。

Gonzalez 和 Kolers[515] 的一项研究调查了用于表示值的记数系统如何影响受试者在算术问题上的表现。受试者看到形式为 p + q = n 的等式，并必须尽快响应 true/false（例如，2 + 3 = 6 是否成立？）。数值以阿拉伯数字或罗马数字呈现（例如，V + 3 = IX，4 + II = 6 等）。结果与先将数字翻译成单一表示系统再进行加法和比较的模型不一致。其他人[1437] 认为，性能差异可以用编码不同表示形式所花费的时间来解释。

C 源代码中可能出现混合记法。例如，表达式可以包含使用十进制、十六进制和八进制词法形式表示的整数常量。这些研究的结果表明，在同一表达式中混合不同表示形式会带来认知成本。没有明显的准则建议来权衡此成本与使用不同表示形式（针对不同表达式）的好处。

## 用法
.c 文件的可见形式包含 12,277 个（.h 文件：4,159 个）#else 指令。

表 1875.1: 常见 #if 预处理指令控制表达式（占所有 #if 指令的百分比）。其中 integer-constant 是整数常量表达式，function-call 是类函数宏的调用。基于 .c 文件的可见形式。

| Abstract Form of Control Expression | % |
|---|---|
| identifier | 26.5 |
| integer-constant | 20.3 |
| defined ( identifier ) | 16.4 |
| defined ( identifier ) || defined ( identifier ) | 6.0 |
| identifier == identifier | 2.4 |
| defined ( identifier ) integer-constant | 2.4 |
| defined ( identifier ) && function-call | 2.1 |
| defined ( identifier ) && defined ( identifier ) | 2.0 |
| ! defined ( identifier ) | 2.0 |
| defined ( identifier ) && ! defined ( identifier ) | 1.3 |
| identifier == integer-constant | 1.3 |
| identifier != integer-constant | 1.1 |
| identifier == function-call | 1.1 |
| ! identifier | 1.1 |
| others | 14.0 |

表 1875.2: 常见 #elif 预处理指令控制表达式（占所有 #elif 指令的百分比）。其中 integer-constant 是整数常量表达式，function-call 是类函数宏。基于 .c 文件的可见形式。

| Abstract Form of Control Expression | % |
|---|---|
| defined ( identifier ) | 49.7 |
| identifier == identifier | 19.4 |
| defined ( identifier ) | 6.6 |
| defined ( identifier ) || defined ( identifier ) | 5.7 |
| defined ( identifier ) && defined ( identifier ) | 4.7 |
| defined ( identifier ) && defined ( identifier ) | 2.6 |
| identifier == integer-constant | 1.9 |
| identifier == function-call | 1.2 |
| defined ( identifier ) || defined ( identifier ) || defined ( identifier ) | 1.2 |
| identifier == integer-constant | 1.0 |
| others | 6.1 |

1876 在求值之前，将成为控制常量表达式的预处理标记列表中的宏调用被替换（由 defined 一元运算符修饰的宏名称除外），宏展开方式与普通文本中相同。

## 注释
以下来自 DR #258 的引文已删除一些行和引用（来自 C 标准）。

## 问题
```
Consider the code:
#define repeat(x) x && x // Line 1
#if defined( fred ) // Line 2
and the code:
#define forget(x) 0 // Line 3
#if forget(defined fred) // Line 4
```

第 2 行是否“生成”一个 #defined 运算符？第 4 行是否为严格符合的代码，还是宏展开“遗忘” defined 运算符这一事实会导致问题？

我猜测，原始意图是原始源代码中任何 defined X 对都能正确工作。所提议的更改将解决此问题。

此外，鉴于事件发生的顺序，说 defined X 表达式被“求值”是不合适的。相反，应将其描述为文本替换。

## 委员会提议的回复
标准未明确指定在这种情况下会发生什么，因此可移植程序不应使用此类结构。

如果 token defined 是由于此替换过程生成的，或者 defined 一元运算符的使用在宏替换之前不匹配两种指定形式之一，则行为是未定义的。

## 注释
某些实现支持此形式，并且存在使用它的现有代码。然而，C 委员会不希望要求支持此用法。如果 defined 运算符是 #define 指令的主题，行为也是未定义的。

## 常见实现
实现处理常量表达式中预处理标记序列的顺序各不相同。有些执行处理任何 defined 运算符的遍历，而其他实现则在单个遍历中执行所有表达式处理（例如，包括宏替换）。

## 编码准则
故意使用此行为可能会导致要么成功翻译、要么发出诊断信息的指令。这在很大程度上消除了提出准则建议的一个理由。此类行为的出现情况（可能涉及开发人员需要理解正在发生的事情）被认为是罕见的。这消除了提出准则建议的另一个理由。

## 示例
```
1 #if DEF
2 #define FOO 0 defined
3 #else
4 #define FOO 0 1 +
5 #endif
6
7 #if FOO BAR
8 #endif
9
10 #define PAREN_PLUS ) + 1
11
12 #if defined(X PAREN_PLUS
13 #endif
14
15 #define M(a) defined(a)
16
17 #if M(X)
18 #endif
```

