
此模板适用于所有二元中缀函数 \(\oplus\)。在上述示例中，默认值已被选择，使得以下规范成立：

```
any \(\oplus\) default = any
```

当默认值具有此属性时，它正式被称为二元函数的 _恒等元_。

## 表 4.1 常用二元函数的恒等元

| 任意值 | \(\oplus\) | 恒等元 | = | 任意值 |
|---|---|---|---|---|
| any_int | + | 0 | = | any_num |
| any_bool | \(\vee\) | 假 | = | any_bool |
| any_string | ++ | "" | = | any_string |
| any_list | ++ | [] | = | any_list |

请注意，不一定总是需要将恒等元作为默认值。例如：

```
product_times_ten [] = 10
product_times_ten (front : rest)
  = front * (product_times_ten rest)
```

此外，许多二元函数没有恒等元，因此在选择合理的默认值时必须格外小心。例如，对于运算符 mod，什么是合理的默认值并不明显。

Miranda 提供了一个名为 `foldr` 的内置高阶函数来推广 `reduce_ff`。不过，也可以编写一个用户定义版本（此处称为 `reduce`），采用与设计 `map` 相似的方法。

## 设计 reduce

上述示例考虑了内置中缀运算符在列表上的分布。然而，`reduce` 将被设计为接受前缀函数，主要原因是用户定义的函数通常以前缀形式定义。设计过程是通过在模板中用前缀版本 `ff` 替换 \(\oplus\) 来进行的：

```
reduce_ff [] = default
reduce_ff (front : rest) = (ff front) (reduce_ff rest)
```

现在所需要做的就是将 `ff` 和 `default` 设为显式参数：

```
reduce :: (* -> ** -> **) -> ** -> [*] -> **
reduce ff default [] = default
reduce ff default (front : rest)
  = ff front (reduce ff default rest)
```

现在展示了使用 reduce 的偏函数应用示例（采用第 4.1.2 节中定义的柯里化函数）：

```
anytrue       = reduce either False
sumlist       = reduce plus 0
divall        = reduce divide 1.0
product_times_ten = reduce times 10
```

```
Miranda reduce plus 0 [1,2,3]
6
```

```
Miranda sumlist [1,3,5]
9
```

对最后一个应用进行手动求值显示：

```
sumlist [1,3,5]
==> reduce (+) 0 [1,3,5]
==> (+) 1 ((+) 0 [3,5])
==> (+) 1 ((+) 3 (reduce (+) 0 [5]))
==> (+) 1 ((+) 3 ((+) 5 (reduce (+) 0 [])))
==> (+) 1 ((+) 3 ((+) 5 0))
==> (+) 1 ((+) 3 5)
==> (+) 1 8
==> 9
```

函数 reduce 是栈递归的，即它会堆叠一个不断增长的未求值表达式，直到遇到空列表。此时，它会从最内层的右侧向最外层的左侧进行出栈，通过应用函数参数 ff 将它们两两合并。在出栈阶段，这可以被视为从右侧“折叠”列表，通常得到一个单一值；因此有了替代名称 foldr，该名称由等效的 Miranda 标准环境函数使用。

函数 reduce 的结果不限于单个值；它也可以返回聚合类型，如以下示例所示：

```
do_nothing :: [*] -> [*]
do_nothing = reduce (:) []
```

```
Miranda do_nothing [1,5,8]
[1,5,8]
```

手动求值展示了其工作原理：

```
do_nothing [1,5,8]
==> reduce (:) [] [1,5,8]
==> (:) 1 (reduce (:) [] [5,8])
==> (:) 1 ((:) 5 (reduce (:) [] [8]))
==> (:) 1 ((:) 5 ((:) 8 (reduce (:) [] [])))
==> (:) 1 ((:) 5 ((:) 8 [] ))
==> (:) 1 ((:) 5 [8])
==> (:) 1 [5,8]
==> [1,5,8]
```

总体结果是聚合类型，因为被分布的二元函数（此处为 (:)）返回聚合类型。请注意，被分布函数的目标类型必须与其第二个参数的源类型相同（即，它必须具有类型 * -> ** -> **）。还请注意，(:) 没有恒等元——然而，[] 被选为合理的默认值，因为它能生成所需的列表。

也可以使用 reduce 在列表上分布偏函数应用和函数组合，如下所示：

```
addup_greaterthan :: num -> num -> num -> num
addup_greaterthan x y z = y + z, if x < y
                        = z, otherwise
```

```
Miranda reduce (addup_greaterthan 3) 0 [1,7,3,9,8,4,1]
28
```

```
Miranda reduce ((:) . inc) [] [1,2,3]
[2,3,4] : int list
```

上述最后一个示例特别有趣，因为它与 map inc [1,2,3] 具有相同的作用。手动求值展示了其工作原理：

```
reduce ((:) . inc) [] [1,2,3]
==> ((:) . inc) 1 (reduce ((:) . inc) [] [2,3])
==> (:) (inc 1) (reduce ((:) . inc) [] [2,3])
==> (:) 2 (reduce ((:) . inc) [] [2,3])
==> ((:) . inc) 2 (reduce ((:) . inc) [] [3])
==> (:) (inc 2) (reduce ((:) . inc) [] [3])
==> (:) 3 (reduce ((:) . inc) [] [3])
==> ((:) . inc) 3 (reduce ((:) . inc) [] [])
==> (:) (inc 3) (reduce ((:) . inc) [] [])
==> (:) 4 (reduce ((:) . inc) [] [])
==> (:) 2 ((:) 3 ((:) 4 []))
==> (:) 2 ((:) 3 [4])
==> (:) 2 [3,4]
==> [2,3,4]
```

## 练习 4.11

用 reduce 重写函数 map。

## 高阶函数 accumulate

可以定义一个与 reduce 非常相似的函数，它采用累积风格的递归。Miranda 提供了内置高阶函数 foldl，它会立即开始求值，通过对列表尾部进行递归，并将默认值用作累加器。下面给出了一个名为 accumulate 的用户定义版本：

```
accumulate :: (*->**->*) -> * -> [**] -> *
accumulate ff default [] = default
accumulate ff default (front : rest)
    = accumulate ff (ff default front) rest
```

## reduce 与 accumulate 的等价性

在许多情况下，reduce 可以被 accumulate 替代，如接下来的三个示例所示，这些示例重新处理了之前的 reduce 示例。然而，这并非总是成立，如后续关于 reverse 的讨论将演示。

| anytrue | = accumulate either False |
| sumlist | = accumulate plus 0 |
| product_times_ten | = accumulate times 10 |

对 sumlist [1,3,5] 的手动求值显示，得到与 reduce 版本相同的答案，但方式非常不同：

```
sumlist [1,3,5]
==> accumulate (+) 0 [1,3,5]
==> accumulate (+) ((+) 0 1) [3,5]
==> accumulate (+) ((+) ((+) 0 1) 3) [5]
==> accumulate (+) ((+) ((+) ((+) 0 1) 3) 5) []
==> ((+) ((+) ((+) 0 1) 3) 5)
==> ((+) ((+) 1 3) 5)
==> ((+) 4 5)
==> 9
```

相比之下，在 divall 示例中不可能用 accumulate 替代 reduce，也不能在以下 myreverse 定义中用 reduce 替代 accumulate：

```
myreverse = accumulate (swap ()) []
```

请注意，上述用户定义版本直接等价于 Miranda 在线手册第 28 节中介绍的内置函数 reverse 的定义：

```
reverse = foldl (converse ()) []
```

## 比较 reduce 与 accumulate

在上述 reverse 定义中，reduce 不能替代 accumulate 的原因，最好通过对两个函数的图示比较来说明。以下示例比较了中缀运算符 + 在列表 [1,2,3] 上的分布，默认值为 0。如果使用 reduce 函数，则可以在图示上视为将默认值放在列表的右端，并从右侧对表达式加括号（因此有替代名称 foldr）：

```
1 : 2 : 3 : []
↓   ↓   ↓
1 + (2 + (3 + 0))
```

相比之下，如果使用 accumulate 函数，则可以在图示上视为将默认值放在列表的左端，并从左侧对表达式加括号（因此有替代名称 foldl）：

```
1 : 2 : 3 : []
↓   ↓   ↓
((0 + 1) + 2) + 3
```

当然，reduce 和 accumulate 被定义为接受柯里化的前缀函数，而不是中缀运算符，因此实际图示会稍微复杂一些。例如，(reduce (+) 0 [1,2,3]) 将产生 ((+) 1 ((+) 2 ((+) 3 0)))，而 (accumulate (+) 0 [1,2,3]) 将产生 ((+) ((+) ((+) 0 1) 2) 3)。然而，上述两个图示提供了更好的视觉记忆点。

一般来说，只有当函数 ff 具有结合律且也具有交换律（至少在其恒等元方面）时，用另一个折叠函数替代其中一个才是安全的。如第 1 章所述，中缀运算符 ⊕ 具有结合律，当且仅当对于 x、y 和 z 的所有可能值都成立以下等式：

```
x ⊕ (y ⊕ z) = (x ⊕ y) ⊕ z
```
