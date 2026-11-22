

它们是同一个对象。因此，如果你修改其中一个，也就修改了另一个：

```
In [113]: my_patroni[0] = 'stag'
```

```
In [114]: my_patroni
Out[114]: ['stag', 'hare', 'doe']

In [115]: your_patroni
Out[115]: ['stag', 'hare', 'doe']
```

修改 my_patroni 中的第一个项也修改了 your_patroni 中的同一项。这种行为可能会让你整夜为调试 Bug 而苦恼。

要正确复制可变对象（如列表），请使用 copy() 方法：

```
In [116]: my_patroni = ['cat', 'hare', 'doe']
```

```
In [117]: your_patroni = my_patroni.copy()
```

```
In [118]: your_patroni
Out[118]: ['cat', 'hare', 'doe']
```

或者，你可以使用切片表示法从头到尾复制整个列表：

```
In [119]: your_patroni = my_patroni[:]
```

无论使用哪种方法，每个列表对象都有独立的标识：

```
In [120]: id(my_patroni), id(your_patroni)
Out[120]: (281240443968, 281240620288)
```

很好，但我们还没结束。切片和 copy() 方法会创建 _浅拷贝_。这意味着，如果列表包含嵌套列表，copy() 只会复制对内部嵌套列表的引用。让我们看一个示例：

```
In [121]: my_patroni = [['cat', 'hare'], ['doe', 'stag']]
```

```
In [122]: your_patroni = my_patroni.copy()
```

```
In [123]: id(my_patroni), id(your_patroni)
Out[123]: (281240513024, 281240710976)
```

如预期，这两个列表具有不同的标识，意味着它们是不同的对象。现在让我们检查索引 0 处第一个嵌套列表的标识：

```
In [124]: id(my_patroni[0]), id(your_patroni[0])
Out[124]: (281240520640, 281240520640)
```

这个内部列表在两个列表中是同一个对象。为了证明这一点，请将此列表中的第一个项更改为 wolf。请记住，第一个索引引用第一个嵌套列表，第二个索引引用此列表中的第一个项。

```
In [125]: my_patroni[0][0] = 'wolf'
```

```
In [126]: my_patroni
Out[126]: [['wolf', 'hare'], ['doe', 'stag']]
```

```
In [127]: your_patroni
Out[127]: [['wolf', 'hare'], ['doe', 'stag']]
```

同样，更改一个列表中的项也更改了另一个列表中的同一项。请注意，此行为仅扩展到嵌套列表。如果你向 my_patroni 列表追加新项，则不会影响 your_patroni：

```
In [128]: my_patroni.append('Manx cat')
```

```
In [129]: my_patroni
Out[129]: [['wolf', 'hare'], ['doe', 'stag'], 'Manx cat']
```

```
In [130]: your_patroni
Out[130]: [['wolf', 'hare'], ['doe', 'stag']]
```

为避免这种行为，你应该导入内置的 copy 模块并使用其 deepcopy() 方法：

```
In [131]: import copy
```

```
In [132]: their_patroni = copy.deepcopy(your_patroni)
```

```
In [133]: their_patroni
Out[133]: [['wolf', 'hare'], ['doe', 'stag']]
```

```
In [134]: id(your_patroni[0]), id(their_patroni[0])
Out[134]: (281240520640, 2818240188368)
```

现在，嵌套列表是独立的对象，你已创建原始对象的真实副本。不再有“量子纠缠”和“鬼魅般的远距作用”了。

代码会略微变慢，但 deepcopy() 将确保你复制任何内部对象引用。这包括列表中每个可能层级的所有可变对象，从而避免查找和修复起来耗时更长的 Bug。

## 检查成员关系

你可以使用 `in` 和 `not in` 关键字检查某个项是否出现在列表中。这些关键字也适用于其他容器数据类型，如下所示：

```
In [135]: my_patroni = ['cat', 'hare', 'doe']
```

```
In [136]: 'hare' in my_patroni
Out[137]: True

In [138]: 'wolf' in my_patroni
Out[138]: False
```

不过，不建议对大型列表这样做。在列表中检查成员关系在计算上开销大，因此速度慢。Python 必须检查列表中的每个值来执行此操作，而在集合和字典等其他集合数据类型中，它可以使用非常快速的哈希表来显著提高性能。为此目的，将列表转换为集合很容易，我们将在本章后面这样做。

## 测试你的知识

- 6. 创建一个名为 patroni 的空列表，然后一次性向其中添加老虎、鲨鱼和鼬鼠。
- 7. 删除之前 patroni 列表中的所有项。
- 8. 向 patroni 列表添加 "shrew" 的错误方式是哪个？
  - a. patroni.append("shrew")
  - b. patroni += ["shrew"]
  - c. patroni = patroni + "shrew"
  - d. patroni = patroni + ["shrew"]
- 9. 为什么不应该使用 patroni += 'shrew'？
  - a. You'll raise TypeError: can only concatenate list (not "str") to list
  - b. 增量运算符仅适用于字符串和数学表达式
  - c. "shrew" 中的每个字母都将成为列表中的单独项
  - d. 没有人会把鼬鼠当作守护神
- 10. J.K. 罗琳的个人守护神是：
  - a. 马恩岛猫
  - b. 杰克罗素梗
  - c. 苍鹭
  - d. 蜂鸟

集合是 *唯一* 元素（不允许重复）的可变、无序、可迭代集合。集合的设计旨在像其数学对照体一样工作，因此支持并集、交集和差集等操作。集合看起来像元组和列表，只是它们用花括号括起来。

```
{'K. L. Putney', 'M. B. Clark', 'S. B. Vaughan'}
```

集合基于一种称为 *哈希表* 的数据结构，这使得在其中添加和搜索元素非常快速（我们在“调试器窗格”一节中介绍过这种数据结构，第 90 页）。深入讨论哈希表超出了本书的范围，但基本上，哈希是一种将键或字符串转换为更短、固定长度值（更易于查找）的过程，这些值存储在哈希表中以便轻松查找。

除了在成员关系测试中比元组和列表快得多之外，集合还允许你通过将这些数据类型转换为集合来高效地删除重复值。另一方面，集合在迭代时稍慢，并且占用更多内存。而且，由于集合是无序的，你无法使用索引访问元素，就像你对元组和列表所做的那样。

## 创建集合

集合由用花括号 ({) 括起来的逗号分隔值序列组成：

```
In [139]: a_set = {1, 2, 3}
```

```
In [140]: a_set
Out[140]: {1, 2, 3}
```

你也可以使用内置的 set() 函数复制集合：

```
In [141]: new_set = set(a_set)
```

```
In [142]: new_set
Out[142]: {1, 2, 3}
```

set() 函数还将其他数据类型转换为集合：

```
In [143]: a_string = 'Hello, World!'
```

```
In [144]: a_set = set(a_string)
```

```
In [145]: a_set
Out[145]: {' ', '!', ',', 'H', 'W', 'd', 'e', 'l', 'o', 'r'}
```

此代码片段将字符串 a_string 转换为集合。请注意，字符串中的每个字符现在都是集合中的单独元素，重复项已被删除，且元素无序。

顺便说一句，要创建空集合，必须使用 set()，而不是 {}，因为后者会创建空字典，这是一种我们将在下一节中介绍的数据结构。

因为“set”是函数名，你绝不应该将其用作变量名。

集合中的元素必须是可哈希的，这意味着它们必须是不可变的。因为 Python 会对集合中的每个元素进行哈希并存储哈希值，如果你就地更改元素，它会再次被哈希，新哈希值将存储在哈希表中的不同位置。这可能导致冲突和元素丢失，从而阻止集合正常工作。

整数、浮点数和字符串是不可变的，由不可变项组成的元组也是如此。你可以使用 hash() 函数检查 Python 中的对象是否可哈希：

```
In [146]: hash('astroLab')
Out[146]: -4570350835965251752
```

因为字符串 'astroLab' 是不可变的，所以它被分配了哈希值。但是，如果你尝试对可变列表这样做，会引发 TypeError。

要在集合中使用可变序列，你首先必须将其转换为元组。在此示例中，我们在将列表分配给集合的同时将其转换为元组：

```
In [147]: my_set = {tuple(['a', 'list'])}
In [148]: my_set
Out[148]: ({'a', 'list'})
```

只有当元组不包含可变项（例如列表）时，这才有效：

```
In [149]: a_tuple = (1, 2, 3, ["Hello, World!"])
In [150]: my_set = set(a_tuple)
Traceback (most recent call last):

File "C:\\Users\\hanna\\AppData\\Local\\Temp\\ipykernel_3856/1713377465.py", line 1, in <module>
my_set = set(a_tuple)

TypeError: unhashable type: 'list'
```

如果元组中有列表，你还需要将它们转换为元组。

由于集合使用哈希表，它们比元组和列表占用更多内存。在控制台中输入以下代码以查看差异：

