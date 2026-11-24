

函数 `mymember` 和 `mylast` 是“纯”尾递归函数；它们既不展示栈递归风格，也不展示累积递归风格。当累积递归函数不挂起任何求值时，它们也是尾递归的。相比之下，栈递归函数永远不能是尾递归的。

## 3.8.1 互递归

有时候，定义相互引用的函数（即这些函数是互递归的）很诱人。例如，下面的（不推荐的）程序从给定字符串中删除括号内的所有文本：

```
string == [char]

nasty_skipbrackets :: string -> string

nasty_skipbrackets [] = []
nasty_skipbrackets ('(' : rest)
  = nasty_inbrackets rest
nasty_skipbrackets (front : rest)
  = front : nasty_skipbrackets rest

nasty_inbrackets :: string -> string

nasty_inbrackets []
  = error "text ends inside a bracket pair"
nasty_inbrackets (')' : rest)
  = nasty_skipbrackets rest
nasty_inbrackets (front : rest)
  = nasty_inbrackets rest
```

### 互递归可取吗？

互递归解决方案通常被认为不可取，因为通常不清楚哪个函数正在用特定值调用另一个函数。此外，还无法单独测试每个单独的函数。幸运的是，通常可以消除相互依赖。

在下面的程序中，函数 `skipbrackets` 扫描文本直到找到括号的开始。此时，它将输入文本的其余部分传递给 `inbrackets`，后者剥离当前括号表达式的其余部分并返回剩余文本。函数 `skipbrackets` 现在可以使用此结果来查找下一个括号表达式：

```
string == [char]

skipbrackets :: string -> string

skipbrackets []
  = []

skipbrackets ('(' : rest)
  = skipbrackets (inbrackets rest)

skipbrackets (front : rest)
  = front : skipbrackets rest

inbrackets :: string -> string

inbrackets []
  = error "text ends inside a bracket pair"

inbrackets (')' : rest)
  = rest

inbrackets (front : rest)
  = inbrackets rest
```

### 练习 3.11

修改 skipbrackets 程序以支持嵌套括号。

## 3.9 扩展示例—grep

本节介绍 UNIX 程序 *grep* 的开发，该程序将作为本书全书的扩展示例。本章剩余部分展示了如何使用已演示的 Miranda 特性来开发真实的软件工具。随着后续章节中引入新的 Miranda 特性，该程序将逐步开发，以使设计更易于理解并更具通用实用性。

### Grep 规范

*Grep* 是一个 UNIX 程序，它显示输入中包含给定模式实例的每一行。因此，它显然对许多不同的任务非常有用，包括在程序中定位关键字和预定义名称，或选择文档的有趣部分。

### 表 3.1 UNIX grep 实用程序的选项。

| 字符 | 含义 |
|---|---|
| c | 任何非特殊字符 c 匹配其自身 |
| \c | 关闭字符 c 的任何特殊含义 |
| ^ | 行首 |
| $ | 行尾 |
| . | 任何单个字符 |
| [...] | ... 中的任何一个字符；a-z 之类的范围是合法的 |
| [^...] | 不在 ... 中的任何一个字符；范围是合法的 |
| r* | 正则表达式 r 的零次或多次出现 |
| r1r2 | 正则表达式 r1 后跟正则表达式 r2 |
| 没有正则表达式匹配换行符 | |

例如，假设名为“textbook”的文件包含以下行：

```
Programming in Miranda
by
C.Clack, C.Myers and E.Poon
```

然后在 UNIX 提示符下键入以下内容：

```
grep Miranda textbook
```

这将导致显示文件的第一行。

实际上，grep 不仅仅是一个简单的模式匹配工具；它还支持所谓的正则表达式；（Aho et al., 1974; Kernighan and Pike, 1984）。在正则表达式中，某些字符可能是元字符，具有特殊含义。在 grep 的情况下，字符的含义按优先顺序在表 3.1 中给出。因此，可以搜索锚定在行首或行尾的模式，更重要的是，可以搜索包含“通配符”的模式。例如，“M.R 将匹配以 M 开头、后跟任意字符、第三个字符为 R 的任何行。”

同样，M.*R 将匹配：

```
MIR or M.R or MXR or MAAAAAAR or MABCR or MR
```

在被搜索行的任何位置。

此外，

```
[a-zA-Z] [a-zA-Z_1-9]*
```

将匹配任何以字母字符开头、后跟零次或多次出现的字母字符、数字或下划线的行，*以任何组合*，例如：

- fun
- Miranda
- legal_name
- aux1
- aux2_fun

从上面应该清楚为什么 _grep_ 有时被称为“过滤”程序；只输出与模式匹配的输入部分，所有其他部分都被过滤掉。

### Grep 开发注意事项

_grep_ 的开发将分多个阶段介绍：

- 1. 一个简单的程序，用于指示给定模式是否出现在一行中。这是不带任何元字符的 _grep_。这个版本的 _grep_ 将只处理一行输入，并且仅根据给定模式是否匹配返回布尔值 `True` 或 `False`。
- 2. 一个允许 `*` 元字符出现在模式中的程序。将其视为下一个案例的理由是；如果可以匹配零次或多次出现的普通字符，那么零次或多次出现的通配符也很可能可以匹配。
- 3. 一个扩展程序，用于处理许多行输入并返回每个成功匹配行的文本。这在第 4 章中介绍。
- 4. 一个使用枚举类型的更安全版本，在第 6 章中介绍。
- 5. 一个处理文件操作的版本，在第 8 章中介绍。
- 6. 一个处理其他正则表达式元字符（包括通配符）的程序。这在第 9 章中介绍。

## 3.9.1 grep 的简单版本

### 规范

_grep_ 程序将返回其元组对参数的第一个组件是否为第二个组件的子串的真值。因此它具有类型：

```
([char], [char]) -> bool
```

### 设计

成功 grep 搜索的要求是正则表达式（模式）要么从被搜索行的开头匹配，要么从被搜索行其余部分的开头匹配。这是结构归纳的一般情况。终止情况是：

- 1. 空正则表达式，匹配任何行。
- 2. 空的被搜索行，仅匹配空正则表达式。

### 实现

由于意图处理正则表达式，在任何进一步处理之前提供一个简单的前端来执行此操作是有价值的：

```
string == [char]

grep :: (string, string) -> bool
grep (regexp, line) = sublist (regexp, line)
```

设计的其余部分直接翻译为 Miranda 代码：

```
string == [char]

sublist :: (string, string) -> bool
sublist ([], any) = True
sublist (any, []) = False
sublist (regexp, line)
  = startswith (regexp, line)
  \/ sublist (regexp, tl line)
```

重要的是，上述两个基本情况必须按此顺序定义。这些情况并非互斥；如果交换它们，那么匹配空正则表达式和空输入行将错误地求值为 False。

### startswith 的设计

这已在第 3.7.2 节中完成。

### 练习 3.12

乍一看，sublist 不再需要其第一个函数模式，因为这在 startswith 中作为第一个模式进行检查。解释为什么这是不正确的，以及 sublist 的第二个模式是否可以安全地删除。

### 练习 3.13

对 startswith 程序进行优化的错误尝试是将 startswith 和 sublist 合并为一个函数：

```
stringpair == ([char], [char])

sublist :: stringpair -> bool
sublist ([], any) = True
sublist (any, []) = False
sublist ((regfront : regrest), (lfront : lrest))
= ((regfront = lfront) & sublist (regrest, lrest))
\/ sublist (regfront : regrest, lrest)
```

这遵循一般归纳情况：如果列表的前两个项目相等，并且对两个列表其余部分的子列表搜索结果也为真，则结果为真。或者，整个正则表达式匹配搜索行的其余部分。说明为什么这种方法是错误的。

## 3.9.2 合并零次或多次出现

开发的下一个阶段是允许给定字符在被搜索行中出现零次或多次。例如：

| A*BC | 出现在 | AAAABC |
| | | ABC |
| | | BC |
| | | AAABAAABC |
| A*A | 出现在 | AAAAAA |
| | | AA |
| | | A |

此时也值得回顾，* 本身可以通过在其前加上反斜杠来匹配，这会关闭其特殊含义：

| A\*B | 出现在 | A*B |
| A\*B | 不出现在 | AABC |
| | | ABC |
| | | BC |
| | | AAABAAABC |

