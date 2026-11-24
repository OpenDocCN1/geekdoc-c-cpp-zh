

### 练习 3.12

乍一看，sublist 似乎不再需要其第一个函数模式，因为这在 startswith 中作为第一个模式进行检查。请解释为什么这是不正确的，以及 sublist 的第二个模式是否可以安全地删除。

不能删除第一个模式，因为将空正则表达式与要搜索的空行进行匹配时，现在会被第二个模式匹配并错误地求值为 False。不能删除第二个模式，因为它作为沿要搜索行的递归的终止条件。

### 练习 3.13

对 startswith 程序的一次错误优化尝试是将 startswith 和 sublist 合并为一个函数：

```
stringpair = ([char], [char])

sublist :: stringpair -> bool
sublist ([], alist) = True
sublist (alist, []) = False
sublist ((regfront : regrest), (lfront : lrest))
  = ((regfront = lfront) & sublist (regrest, lrest))
  \/ sublist (regfront : regrest, lrest)
```

这遵循了一般归纳情况：如果列表的前两个项目相等，并且对两个列表其余部分的子列表搜索结果也为 True，则结果为 True。或者，整个正则表达式匹配搜索行的其余部分。请说明这种方法为什么是错误的。

以下应用程序会错误地求值为 True：

```
sublist ("abc", "ab_this_will_be_ignored_c")
```

### 练习 3.14

解释 startswith 函数中最后一个模式的存在，尽管它永远不应该被遇到。

regtype 类型可能有任意数量的可能字符串，而不仅仅是字符串 "ONCE" 和 "ZERO_MORE"；最后一个模式旨在抑制系统警告消息。第 6.2.4 节介绍了一种更安全的解决方案。

### 练习 3.15

如果 startswith 中的第二个和第三个模式互换，会发生什么？

该函数仍然会产生相同的结果；这两个模式是互斥的，无论哪个出现在前面都无关紧要。

### 练习 3.16

修改 sublist 函数，使 "A*" 匹配空字符串。

天真的解决方案是引入一个额外模式作为新的第一个模式：

```
sublist [(("ZERO_MORE", alist)], []) = True
...
```

然而，这不适用于形式为 "A*B*" 的正则表达式。一个简单的解决方案是确保 startswith 始终至少应用一次；该解决方案在第 9 节中介绍。

## 第 4 章解答

### 练习 4.1

给出以下组合的类型：

```
tl . (++ [])
abs . fst
code . code
show . tl
```

第一个组合的类型为：[*] -> [*]，这表明组合部分应用的函数是合法的。第二个表达式的类型为：(num,*) -> num，这表明组合带有元组参数的函数是有效的。还要注意，fst 现在仅在其参数的第二个组件上是多态的，因为 abs 期望一个 num 参数。第三个组合是无效的，因为将被第二个应用的代码期望其输入参数为 char，但首先应用的代码生成的值类型为 num。

最后一个组合很有趣，因为该表达式可以在 Miranda 提示符下使用：

```
Miranda (show . tl) "abc"
bc
```

但是，尝试将该表达式单独用作脚本文件定义的右侧是非法的：

```
wrongshowtail = show . tl
```

这将导致错误，因为 Miranda 无法解析重载 show 函数的类型。

### 练习 4.2

理论家声称，所有组合子（以及因此所有函数）都可以用组合子 K（cancel）和以下组合子 S（distribute）来表示：

```
distribute f g x = f x (g x)
```

仅使用函数体中的 distribute 和 cancel 来定义组合子 identity（它原样返回其参数）。为 snd 的柯里化版本提供类似的定义。

```
identity = distribute cancel cancel
|| I = SKK
```

```
curried_snd = distribute cancel
|| curried_snd = SK
```

虽然上述内容相对简单，但提供组合子表达式并不总是那么容易；例如，compose（B）定义为：

```
compose = distribute (cancel distribute) cancel
|| B = S (KS) K
```

而 swap（C）的最简单组合子表达式是：

```
swap = distribute (compose compose distribute) (cancel cancel)
|| C = S (BBS) (KK)
```

### 练习 4.3

解释为什么 make_curried 无法推广到用于具有任意数量元组组件的函数。

这是因为所有函数都必须具有明确定义的源类型，因此必须具有固定数量的柯里化参数或固定大小的元组。因此，对于所有带有两个参数的未柯里化函数，需要一个单独的转换函数；对于所有带有三个参数的未柯里化函数，需要另一个，以此类推。

### 练习 4.4

编写函数 make_uncurried，允许柯里化的二元函数接受元组作为其参数。

这是 make_curried 的镜像：

```
make_uncurried :: (* -> ** -> ***) -> (*,**) -> ***
```

```
make_uncurried ff (x,y) = ff x y
```

### 练习 4.5

内置函数 fst 可以使用 make_uncurried 和 cancel 组合子来编写：

```
myfst = make_uncurried cancel
```

为内置函数 snd 提供类似的定义。

函数 snd 可以看作是参数互换的 fst，即：

```
mysnd = make_uncurried (swap cancel)
```

手动求值显示：

```
mysnd (1,2)
==> make_uncurried (swap cancel) (1,2)
==> (swap cancel) 1 2
==> swap cancel 1 2
==> cancel 2 1
==> 2
```

### 练习 4.6

解释为什么 myiterate 不健壮，并提供一个健壮的版本。

该函数应检查 n 是否为正整数；实现此目的的最佳方法是将验证与处理分开：

```
myiterate :: Num -> (* -> *) -> * -> *
myiterate n ff result
  = error "myiterate", if n < 0 \/ not (integer n)
  = xmyiterate n ff result, otherwise
```

其中辅助函数 xmyiterate 与 myiterate 的原始版本相同。第 5 章展示了如何将辅助函数与新版本的 myiterate 紧密耦合。

### 练习 4.7

命令式编程语言通常有一种名为“while”循环的通用迭代控制结构。该结构会在变量满足某些预定义条件时，反复将函数应用于变量。在 Miranda 中定义一个等效函数。

该函数可以直接根据其非正式规范编写：

```
whiletrue :: (* -> * bool) -> (* -> *) -> * -> *
whiletrue pred ff state
  = whiletrue pred ff (ff state), if pred state
  = state, otherwise
```

这里，预定义条件是守卫 pred state，重复应用是 while 的递归应用，而应用 ff state 表示变量的变化。

请注意，条件（pred state）可能永远不会被满足。这是计算中的一个一般问题，称为停机问题。简而言之，不可能编写一个程序来绝对确定任意函数（给定某些任意输入）是否会终止或永远循环。一个后果是，没有必要对 while true 等此类通用迭代结构进行过度和不必要的验证。

### 练习 4.8

在 map_two 的定义中，长度不等的源列表被视为错误。将较长的列表截断也是一个同样有效的设计决策；修改定义以满足此修订后的规范。

这是一项简单的任务；最后一个错误处理模式可以转换为返回空列表的操作。该模式也适用于两个列表都为空的情况。

```
map_two :: (* -> ** -> ***) -> [*] -> [**] -> [***]
map_two ff (front1 : rest1) (front2 : rest2)
= (ff front1 front2) : map_two ff rest1 rest2
map_two ff alist blist = []
```

请注意，此函数的行为与标准环境函数 zip2 相同。

### 练习 4.9

编写一个函数 applylist，它接受一个函数列表（每个类型为 *->***）和一个项目（类型为 *），并返回将每个函数应用于该项目的结果列表。例如：applylist [(+ 10),(* 3)] 2 将求值为 [12,6]。

此函数与 map 形状相似，只是这里是列表的头部被应用于第一个参数，而不是反过来：

```
applylist :: [* -> **] -> * -> [**]
applylist [] item = []
applylist (ffront : frest) item
= (ffront item) : applylist frest item
```

### 练习 4.10

解释为什么以下定义是等价的：

```
f1 x alist = map (plus x) alist
f2 x = map (plus x)
f3 = (map . plus)
```

