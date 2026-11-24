

然后给出实际代码。因此，wrong_echo 可以如函数 right_echo 所示进行更正：

```
right_echo :: num -> [char]
right_echo x = (show x) ++ (show x)
```

除了消除任何可能的类型歧义之外，使用 :: 还因以下三个重要原因而被推荐：

- 1. 作为设计辅助，因为程序设计者在实现任何算法之前被迫考虑输入和输出的性质。
- 2. 作为文档辅助；任何程序员都可以立即看到每个函数的源类型和目标类型。
- 3. 作为调试辅助，因为 Miranda 会指出推断类型与声明类型之间的差异。

尽管本书其余部分中的一些示例可能不包含显式类型约束（出于简单和清晰的教学原因），但这种方法被鼓励作为良好的编程纪律，所有扩展示例都将采用这种风格。

## 2.6.2 多态类型约束

多态类型也可以作为类型约束包含在内。以下函数 third_same 和 third_any 是同一函数的两个版本，体现了这一特性。在第一个版本中，使用相同的多态类型将实际参数约束为相同类型。第二个版本使用不同的多态类型，允许实际参数为不同类型。

### 相同类型版本：

```
third_same :: (*,*,*) -> *
third_same (x,y,z) = z
```

```
Miranda third_same (1,2,3)
3
```

```
Miranda third_same (1,2,'3')
type error in expression
cannot unify (num,num,char) with (num,num,num)
```

### 任意类型版本：

```
third_any :: (*,**,***) -> ***
third_any (x,y,z) = z
```

```
Miranda third_any (1,2,3)
3
Miranda third_any (1,2,'3')
'3'
```

无法将参数约束为具有不同多态类型。

## 练习 2.5

定义一个函数 nummax，它接受一个数字对，并返回其两个组件中较大的一个。

## 2.6.3 类型同义词

作为程序文档的进一步辅助，Miranda 允许为类型指定一个名称，该名称可以是第 1 章中描述的任何合法标识符（并且必须以小写字符开头）。例如，元组 (13, "March", 1066) 具有类型 (num, [char], num)。为清晰起见，可以使用 == 设施将此元组命名为 date，如下所示：

```
date == (num, [char], num)
```

不幸的是，如果一个值被约束为类型名 date，Miranda 将返回底层类型而不是新类型名。因此，尽管类型同义词对于缩短脚本文件中的类型表达式非常有用，但它们无法帮助使类型错误消息更清晰：

```
mybirthday :: date
mybirthday = (1, "April", 1900)
```

```
Miranda mybirthday ::
(num, [char], num)
```

除脚本文件的文档外，对于所有其他目的，值 mybirthday 将被视为 (num, [char], num) 聚合类型。使用 == 表示法不会引入新类型。类型 date 和类型 (num, [char], num) 的值可以比较和混合使用，不像例如 nums 和 chars 之间所强加的强类型纪律那样。因此，以下是合法的：

```
abirthday = (1, "April", 1900)
```

```
Miranda mybirthday = abirthday
True
```

## 多态类型同义词

拥有完全或部分由多态类型组成的类型同义词也是合法的。如果多态类型出现在声明的右侧，则它也必须出现在左侧，位于 == 标记和新类型名之间。例如，sametype_triple 可以声明为任何类型（如数字或字符）的三元组，方法是将其定义为多态类型：

```
sametype_triple * == (*,*,*)
```

另一个更通用的类型同义词将是：

```
triple * *** *** == (***,**,*)
```

这比第一个版本更通用，因为它不要求三元组的所有元素都具有相同类型。

多态类型同义词可以用于声明函数的类型，方式与其他类型同义词大致相同。唯一的约束是有必要指示函数的类型是旨在为多态还是具有特定的单态类型：

```
revNumTriple :: (sametype_triple num)
-> (sametype_triple num)
revNumTriple (x,y,z) = (z,y,x)
```

或

```
revAnyTriple :: triple * *** *** -> triple *** *** *
revAnyTriple (x,y,z) = (z,y,x)
```

## 2.7 简单递归函数

Miranda 像其他函数式编程语言一样，将递归作为其主要的迭代控制结构；这种一般机制可以实现与命令式语言功能（如“while”、“repeat”和“for”循环）7 相同的效果。递归函数定义是指所定义的函数名出现在函数体内的定义。当函数应用于参数时，函数体中出现的函数名会导致生成函数的新副本，然后将其应用于新参数。如果函数名作为表达式的一部分出现，则表达式的求值将被挂起，直到递归函数应用返回一个值。

递归是一种非常强大且通用的机制，必须谨慎使用。在最简单的情况下，它可以用于生成同一函数的无限次应用，例如：

7 另见第 4 章。

```
loop_forever () = loop_forever ()
```

如果此函数被求值，它将无限循环，一遍又一遍地调用自身而一事无成。函数 `loop_forever` 也可以定义为接受非空参数，但同样无用：

```
loop_forever x = loop_forever x
```

```
Miranda loop_forever 2
BLACK HOLE
```

手动求值此函数表明，每当 `loop_forever` 应用于消息 "BUY US A DRINK" 时，它会立即调用函数 `loop_forever` 的另一个 `copy` 并将其应用于消息的另一个 `copy`。

```
loop_forever "BUY US A DRINK"
==> loop_forever "BUY US A DRINK"
==> loop_forever "BUY US A DRINK"
==> loop_forever "BUY US A DRINK"
....
```

要创建更有用的递归函数定义，必须确保函数存在某个 *终止条件*，并且递归调用依次应用于 *收敛* 到终止条件的参数。

可以识别出许多实现上述标准的递归风格，本节其余部分展示了最常见的简单递归风格：`stack` 和 `accumulative recursion`。

## 2.7.1 栈递归函数

以下函数 `printdots` 是称为 `stack recursion` 的递归风格的示例。此函数打印其参数指示的点数。首先，存在终止模式 `0`。其次，`printdots` 的每个递归应用都针对一个 `不同 n`。第三，每个连续的 `n` 都减少到终止模式 `0`。

```
printdots :: num -> [char]
printdots 0 = ""
printdots n = "." ++ (printdots (n - 1))
```

手动求值揭示：

```
printdots 3
==> "." ++ (printdots (3 - 1))
==> "." ++ (printdots 2)
==> "." ++ ("." ++ (printdots (2 - 1)))
==> "." ++ ("." ++ (printdots 1))
==> "." ++ ("." ++ ("." ++ (printdots (1 - 1))))
==> "." ++ ("." ++ ("." ++ (printdots 0)))
==> "." ++ ("." ++ ("." ++ ("")))
==> "." ++ ("." ++ ".")
==> "." ++ "."
==> ".."
==> "."...
```

此手动求值说明了 stack recursion 名称的恰当性；所有计算的参数都被堆叠（有点像一叠扑克牌），直到遇到终止模式。

## 练习 2.6

定义一个递归函数，将从 1 到给定上限的所有整数相加。

## 2.7.2 累积递归函数

现在展示了另一种递归函数风格。以下示例 plus 利用了这样一个事实：两个正数可以通过依次递增其中一个并递减另一个直到其达到零来相加。

```
plus :: (num,num) -> num
plus (x,0) = x
plus (x,y) = plus (x + 1, y - 1)
```

手动求值将 plus 应用于元组 (2,3) 给出：

```
plus (2, 3)
==> plus (2 + 1, 3 - 1)
==> plus (2 + 1, 2)
==> plus (2 + 1 + 1, 2 - 1)
==> plus (2 + 1 + 1, 1)
==> plus (2 + 1 + 1 + 1, 1 - 1)
==> plus (2 + 1 + 1 + 1, 0)
==> 2 + 1 + 1 + 1
==> 5

