

上面显示的错误消息意味着 Miranda 在函数 not_bound 的环境中找不到 y 的含义，尽管 Miranda 可能在另一个函数的局部环境中有 y 的含义。在上述情况下，有一个与名称 y 关联的值，但该值是在函数 both_bound 中绑定的。

## 可以绑定什么？

保留字不能重新绑定，而建议不要重新绑定函数名和类型名。因此，下面重新绑定预定义名称的示例是合法的但不可取的，因为该函数的作用不一目了然：

```
nasty [] char = False
nasty (hd : tl) char
  = True, if hd = char
  = nasty tl char, otherwise
```

尽管 char 是基本类型，hd 和 tl 是 Miranda 通常提供的函数，但它们的原始含义在函数 nasty 的作用域内被悬置。该函数恰好能工作，是因为名称 char、hd 和 tl 在函数 nasty 的局部环境中被绑定为形式参数。然而，必须再次强调，这种风格是危险的，绝对不推荐。

## 5.1.1 封装的必要性

本章下一部分展示了限制标识符和函数作用域的必要性：

- 1. 避免名称冲突。
- 2. 将紧密相关的函数联系在一起。

限制标识符或函数的作用域意味着它只能在程序的一小部分中使用。这提供了将程序结构化为几个较小子程序的能力。构建包含其余程序无法使用的标识符和函数的子程序的过程通常称为封装。

参见附录 A。

## 名称冲突

对于小型程序，任何潜在的名称冲突都可以轻松避免。小型程序的开发通常只由一个人承担，此人可以跟踪有限数量的名称。对于大型程序，由于名称数量增加，并且通常会有多个程序员参与软件开发过程，因此要保证名称的唯一性要困难得多。在此背景下，期望程序员为系统中的每个新对象发明新名称当然是不合理的。同样，也不应期望程序员知道他们不直接关心的对象的名称。

本章下一部分表明，唯一名称并非真正的问题，因为名称可以限制在特定的作用域内；也就是说，程序员可以控制自己的程序环境。

## 链接相关函数

函数的形式参数仅在函数体内有效；这对环境增加了一点内容，但控制力不大。真正需要的是一种定义具有有限作用域的函数或值的方法；也就是说，拥有在脚本文件中通常不是自由的、但仅在特定函数体内有效的表达式。

```
rev any = xrev any []
xrev :: [a]->[a]->[a]
xrev [] rlist = rlist
xrev (front:rest) list = xrev rest (front : rlist)

scope of rev and xrev
```

图 5.2 具有全局作用域的辅助函数。

图 5.2 中所示的 rev 的简单示例使用了一个辅助累积函数 xrev。后者不健壮（因为它不验证其参数），也不合理地期望有人知道它要求其第二个参数实例化为 []。下一节将讨论如何限制 xrev 的作用域（或封装 xrev），以便它只能由 rev 使用。

## 5.2 块结构：where 表达式

可以通过将 xrev 绑定在 rev 函数体的局部环境中来满足封装要求，从而对任何其他函数隐藏 xrev 的存在。在 Miranda 中，可以通过使用关键字 where 来实现这一点，如图 5.3 所示。

![](img/d831436b9f95930c835de712844f45fb_147_0.png)

xrev 在函数 rev 中被绑定这一事实通过以下事实得到强调：任何尝试独立使用它都会导致错误：

```
Miranda xrev [1,2,3] []
UNDEFINED NAME - xrev
```

使用 where 关键字遵循第 2 章中引入的“离边规则”。它可以出现在任何特定模式的函数体之后，并且在该整个函数体（包括守卫）内有效，但对同一函数定义中其他模式的函数体无效。本节其余部分将说明这些规则。

## 缩短表达式

下面的示例展示了 **where** 最简单的用途之一，即通过用较短的表达式替换长表达式来使代码更易读。在图 5.4 中，单个名称 **low** 和 **high** 替换了笨拙的表达式 (**fst** (**split pred rest**)) 和 (**snd** (**split pred rest**))。同样，新绑定在受限作用域之外不可用。

```
split :: [] -> [(), ()]
split pred [] = ([], [])
split pred (front:rest) = (front:low, high), if pred front
= (low, front:high), otherwise
where
(low,high) = split pred rest
scope of low and high
```

图 5.4 **where** 块中名称的作用域。

请注意，局部 (**low**, **high**) 定义对模式 (**front : rest**) 的两个守卫都可用，但对第一个模式 [] 的函数体 *不可* 用。

## where 子句中的多个定义

在 **where** 表达式中可以出现的定义数量没有限制，而且，如预期，如果出现多个定义，则 **where** 子环境的构建方式与顶层环境完全相同。下面的程序（文本对齐器的一部分）演示了这一点，它会丢弃字符串中所有前导“空白”字符，并将所有其他多个空白字符的出现压缩为一个空格：

```
string == [char]
compress :: string -> string
compress astring
= (squeeze . drop) astring
where
space = ' ',
tab = '\t',
newline = '\n'

isspace c
= (c = space) \/ (c = tab) \/ (c = newline)

|| this is not the Standard Environment drop
drop [] = []
drop (front : rest)
= drop rest, if isspace front
= (front : rest), otherwise

squeeze [] = []
squeeze (front : rest)
= space : squeeze (drop rest), if isspace front
= front : squeeze rest, otherwise
```

## 嵌套 where 子句

局部 **where** 子句可以嵌套；也许主要用途是反映程序的自顶向下设计，同时限制所有辅助函数的作用域。离边规则以与第一个 **where** 块相同的方式应用于嵌套 **where** 块。下面重新编写了第 2 章的 `int_to_string` 转换程序：

```
string == [char]
int_to_string :: num -> string
int_to_string n
= "-" ++ pos_to_string (abs n), if n < 0
= pos_to_string n, otherwise
where
pos_to_string n
= int_to_char n, if n < 10
= pos_to_string (n div 10)
++ (int_to_char (n mod 10)), otherwise
where
int_to_char n = decode (n + code '0')
```

嵌套 where 子句的另一个示例在快速排序的实现中给出，如图 5.5 所示。快速排序是一种递归排序算法，其工作原理是选择列表中的一个值作为枢轴；然后将列表分为所有小于枢轴的值的子列表、枢轴本身以及所有大于枢轴的值的子列表；然后将快速排序算法应用于刚刚生成的每个子列表（为每个子列表选择一个新的枢轴）。空子列表被忽略，最终每个值都将被视为枢轴——所有枢轴现在都按顺序排列，可以收集在一起形成所需的排序列表。²

![](img/d831436b9f95930c835de712844f45fb_150_0.png)

图 5.5 嵌套 where 块中名称的作用域。

²有关更多详细信息，请参见 (Standish, 1980)。

该实现使用 split 函数来分解未排序的列表，以生成满足排序函数和不满足排序函数的值的元组对。3 该示例演示了如何嵌套 where 表达式，其效果是名称 low 和 high 可以在两个不同的上下文中使用。一般来说，由于名称可能混淆，这被视为不良风格。然而，该示例旨在说明这是可能的，而且不幸的是，这种糟糕的命名策略在程序员中并不少见。

## 练习 5.1

编写一个函数，使用 where 定义，返回字符串中给定子列表之前出现的字符串。例如，beforestring "and" "Miranda" 将返回字符串 "Mir"。

## 练习 5.2

标准环境函数 lines 将包含换行符的字符列表转换为字符列表的列表，方法是在换行符处拆分原始列表，这些换行符从结果中删除。例如，将 lines 应用于：

```
"Programming with Miranda\nby\nClack\nMyers\nand Poon"
```

求值为：

```
["Programming with Miranda","by","Clack","Myers","and Poon"]
```

使用 where 定义编写此函数。

## 共享公共子表达式

当子表达式在另一个表达式中出现多次时，使用 where 也可以生成更灵活的代码。例如，函数 oklength 检查给定字符串的大小是否至少为指定的 lowerbound 且不大于 upperbound：

```
oklength :: [*] -> num -> num -> bool
oklength s lowerbound upperbound
  = (# s) >= lowerbound & (# s) <= upperbound
```

但是，(# s) 出现了两次，如果函数规范更改，可能需要修改两次。如果使用 where 定义，则只需在一个地方进行修改，从而使程序员的工作更轻松，代码更安全。

