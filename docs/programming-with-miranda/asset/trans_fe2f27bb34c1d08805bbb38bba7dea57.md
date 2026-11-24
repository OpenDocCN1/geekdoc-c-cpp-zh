

## 文件 grep.m

```
|>| grep.m

Contains: definition for xgrep

> %free { regexplist :: type
>       sublist :: regexplist -> [char] -> bool
>       lex :: [char] -> regexplist
>     }

> %export xgrep

The grep function returns those lines from text
which contain a match for the given regular expression:

> xgrep :: [char] -> [[char]] -> [[char]]
> xgrep x text = filter (sublist (lex x)) text
```

## 文件 stdlex.m

扩展词法分析器的代码是一件简单直接的事情，即列出哪些模式对 grep 具有特殊含义，并将它们转换为匹配算法可操作的适当格式。在这类问题中，案例分析技术（在第三章中讨论）尤为重要：

```
|>| stdlex.m (Page 1 of 3)

Contains: definitions for stdlex, xlex, lexrange & expand

> %include "types.m"
> %export stdlex

This is the "standard" lexical analyser for grep.
The top-level function stdlex first checks
for the start-of-line pattern and then applies xlex:

> stdlex :: [char] -> regexplist
> stdlex (':' : rest) = (SOL, equal, []) : xlex rest
> stdlex p = xlex p
```

### stdlex.m 续（第 2 页，共 3 页）

xlex 根据 (mtype, eqfun, range) 三元组，完成了从元模式到其底层表示的大部分转换：

```
> xlex :: [char] -> regexplist
> xlex []
> = []
> xlex ('\\' : ch : '*': rest)
> = (ZERO_MORE, equal, [ch]) : xlex rest
> xlex ('\\' : ch : rest)
> = (ONCE, equal, [ch]) : xlex rest
> xlex ('\\' : [])
> = [(ONCE, equal, ['\\'])]
> xlex ('.*' : rest)
> = (ZERO_MORE, notequal, []) : xlex rest
>
> xlex ('[' : '^' : rest)
> = rangepart : (xlex exprest)
> where
> (rangepart, exprest)
> = lexrange (notequal, []) rest
>
> xlex ('[' : rest)
> = rangepart : (xlex exprest)
> where
> (rangepart, exprest)
> = lexrange (equal, []) rest
>
> xlex ('.' : rest)
> = (ONCE, notequal, []) : xlex rest
> xlex (ch : '*' : rest)
> = (ZERO_MORE, equal, [ch]) : xlex rest
> xlex ('$' : [])
> = [(EOL, equal, [])]
> xlex (ch : rest)
> = (ONCE, equal, [ch]) : xlex rest
```

### stdlex.m 续（第 3 页）

当需要解码方括号中的范围模式时，xlex 会调用 lexrange。它会求解出解码后范围的底层表示，以及剩余的输入，这些剩余输入随后会在 xlex 的递归调用中被扫描：

```
> lexrange :: (eqfun,range) -> [char] -> (regexp,[char])
>
> lexrange (x,y) []
> = error "lexrange error"
> lexrange (mfunc,chrange) ('\\' : ch : rest)
> = lexrange (mfunc, ch : chrange) rest
> lexrange (x, []) (']' : rest)
> = error "empty range"
> lexrange (mfunc, chrange) (']' : '*' : rest)
> = ((ZERO_MORE, mfunc, chrange), rest)
> lexrange (mfunc, chrange) (']' : rest)
> = ((ONCE, mfunc, chrange), rest)
>
> lexrange (mfunc, chrange) (start : '-' : stop : rest)
> = error "bad range" if start > stop
> = lexrange (mfunc,(expand chrange start stop)) rest,
> otherwise
>
> lexrange (mfunc, chrange) (ch : rest)
> = lexrange (mfunc, ch : chrange) rest
```

lexrange 使用 expand 来创建范围中的所有字符：

```
>expand :: range -> char -> char -> [char]
>
>expand chrange start stop
> = chrange ++ (map decode [(code start)..(code stop)])
```

## 文件 main.m

现在可以通过将 sublist.m 文件和 stdlex.m 文件包含到名为 main.m 的应用程序文件中，来创建一个可用的 grep 程序实例：

```
>|| main.m

Contains: definition for grep
> %include "types"
> %include "sublist"
> %include "stdlib"
> %include "grep" {regexplist == regexplist;
>                 lex = stdlex; sublist = sublist;}
> %export grep

> grep :: [char] -> [[char]] -> [[char]]
> grep = xgrep
```

请注意，上述绑定 regexplist == regexplist 是强制性的。它既不是冗余的，也不是循环的；== 左侧的 regexplist 指的是当前文件，右侧指的是已包含文件中的定义。

下面的会话展示了 grep 函数可能的用法（为了清晰起见，输出行已换行）：

```
Miranda grep "[a-d]c*h" (lines (read "/etc/passwd"))
["bsmith:1033:30:/usr/users/bsmith:/bin/csh"]
```

## 9.4.6 使用不同的词法分析器

UNIX Bourne Shell 有一些用于文件名扩展的元字符，它们与 grep 的元字符相似但不完全相同。下表可与表 3.9 进行比较，以了解它们的差异。例如，可以看出单个字符的通配符不同，并且查找行首锚定的文件名没有意义。除此之外，ZERO_MORE、ONCE 和 RANGE 的要求在语义上是相同的，因此 sublist 和 startswith 函数既可以用于满足 Bourne Shell 解析要求的程序，也可以用于满足 grep 要求的程序。

这是一种作业控制语言，为用户与 UNIX 操作系统之间提供了接口。

## 表 9.1 UNIX Bourne shell 的选项

| 字符 | 含义 |
|---|---|
| c | 任何非特殊字符 c 匹配其自身 |
| \c | 关闭字符 c 的任何特殊含义 |
| ? | 任何单个字符 |
| [...] | ... 中的任何一个字符（例如，1-9 覆盖 1 到 9 之间的所有 ASCII 值） |
| [^...] | 不在 ... 中的任何一个字符 |
| * | 匹配任何字符串（包括空字符串） |
| 新行 | 不被任何内容匹配 |

上述元字符可以通过编写另一个词法分析器（称为 bournelex.m）并更改 main.m 中的 %include 指令和绑定来简单模拟。

## 新文件 bournelex.m

```
>|| bournelex.m: (Page 1 of 2)

Contains: bournelex, xlex, lexrange and expand

> %include "types.m"
> %export bournelex

This is the "Bourne" lexical analyser for grep.
It uses a meta-level syntax that is similar to
the filename generation syntax of the UNIX Bourne shell.
The top-level function bournelex just applies xlex

> bournelex :: [char] -> regexplist
> bournelex p = xlex p

The functions xlex and lexrange behave similarly
to their grep equivalents, expand is identical
```

```
bournelex.m (Page 2)

> xlex :: [char] -> regexplist
> xlex [] = []
> xlex ('\\': ch : rest)
>   = (ONCE, equal, [ch]) : xlex rest
> xlex ('\\': [])
>   = [(ONCE, equal, ['\\'])]
> xlex ('*' : rest)
>   = (ZERO_MORE, notequal, []) : xlex rest
> xlex ('[' : ']' : rest)
>   = rangepart : (xlex exprest)
>   where
>     (rangepart, exprest) = lexrange (notequal, []) rest
> xlex ('[' : rest)
>   = rangepart : (xlex exprest)
>   where
>     (rangepart, exprest) = lexrange (equal, []) rest
> xlex ('?' : rest)
>   = (ONCE, notequal, []) : xlex rest
> xlex (ch : rest)
>   = (ONCE, equal, [ch]) : xlex rest

> lexrange :: (eqfun,range) -> [char] -> (regexp,[char])
> lexrange (x,y) [] = error "lexrange error"
> lexrange (mfunc, chrange) ('\\': ch : rest)
>   = lexrange (mfunc, ch : chrange) rest
> lexrange (x, []) (']' : rest)
>   = error "empty range"
> lexrange (mfunc, chrange) (']' : rest)
>   = ((ONCE, mfunc, chrange), rest)
> lexrange (mfunc, chrange) (start : '-' : stop : rest)
>   = error "bad range" if (start > stop)
>   = lexrange (mfunc, expand chrange start stop) rest, otherwise
> lexrange (mfunc, chrange) (ch : rest)
>   = lexrange (mfunc, ch : chrange) rest

> expand :: range -> char -> char -> [char]
> expand chrange start stop
>   = chrange ++ (map decode [(code start)..(code stop)])
```

## 新文件 main.m

```
>|| main.m: Contains definition for grep
> %include "types"
> %include "sublist"
> %include "bournelex"
> %include "grep" {regexplist == regexplist;
>     lex = bournelex; sublist = sublist;}
>
> %export grep
>
> grep :: [char] -> [[char]] -> [[char]]
> grep = xgrep
```

新的 grep 程序现在以不同的方式解释元级模式：

Miranda grep "[a-d]c*h" (lines (read "/etc/passwd"))
["adm::*:5:3:SGI Accounting Files Owner:/usr/admin:/bin/sh",
"don/lh/87cnhJbxjH:16:10::/usr/users/don:/bin/csh",
"SGIguest::998:998:SGI Guest account:/usr/people/guest:/bin/csh",
"clack:3H/BFyMrLgGxM:1021:500::/usr/users/clack:/bin/csh",
"macstuff:21%Gh9xHhvBMh:1025:500::/usr/users/macstuff:/bin/csh"]

## 9.5 总结

在“大型编程”中，通常希望将问题分解为可管理的子问题，而这些子问题本身可以进一步拆分。这种分解应体现在将每个子解决方案封装到其自己的脚本文件中。文件之间的通信可以使用本章介绍的功能进行协调：

- 1. %include—用于控制文件之间的接口。
- 2. %export—用于控制标识符的可见性。
- 3. %free—用于提供程序模板。

通过采用这种方法，大型程序将更易于编码、测试和修改，正如 justify 和 grep 程序的开发所示。此外，通用软件组件库可以单独开发，然后放心地作为许多其他程序的一部分重复使用。这在从 grep 程序重用组件来开发 Bourne Shell 文件名扩展程序中得到了体现。

