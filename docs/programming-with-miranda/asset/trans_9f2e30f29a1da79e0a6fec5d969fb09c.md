

- 2. 常量——包括空列表 []。
- 3. 使用 : 表示法构造的列表（聚合形式也是合法的，但不推荐用于一般用途）。

列表中使用的简单函数示例：

```
isempty :: [*] -> bool
isempty [] = True
isempty anylist = False

isnotempty :: [*] -> bool
isnotempty anylist = ~(isempty anylist)

bothempty :: ([*],[*]) -> bool
bothempty ([],[]) = True
bothempty anything = False

startswithMira :: [char] -> bool
startswithMira ('M' : 'i' : 'r' : 'a' : rest) = True
startswithMira anylist = False
```

在最后一个示例中，有必要将列表构造 (`'M' : 'i' : 'r' : 'a' : rest`) 加括号，以便将其视为单个值，从而进行模式匹配。使用列表构造进行模式匹配的进一步示例包括内置函数 `hd` 和 `tl` 的可能实现：

```
myhd :: [*] -> *
myhd [] = error "myhd"
myhd (front : rest) = front

mytl :: [*] -> [*]
mytl [] = error "mytl"
mytl (front : rest) = rest
```

这些示例中使用模式匹配强调，不可能对 [] 进行解构以给出组件值。

## 3.5 使用列表的递归函数

许多列表函数都是递归的，因为列表本身是一种递归数据结构。虽然涉及数字的递归通常需要识别零以提供终止条件，但列表处理通常需要识别空列表。本节展示了第 2 章中所示的两种递归风格也可用于操作列表。

### 列表上的栈递归

许多列表函数的模板与第 2.7.1 节所示的栈递归函数非常相似：

```
template []     = some final value
template (front: rest) = do something with front and
                          combine the result with a
                          recursion on template applied
                          to rest
```

例如，以下函数将数字列表中的所有项相加。它规定空列表的和为 0，而任何其他列表的和为首项的值加上列表其余部分的和：

```
nlist == [num]

sumlist :: nlist -> num
sumlist [] = 0
sumlist (front : rest) = front + sumlist rest
```

### 练习 3.5

编写一个栈递归函数，将数字列表中所有小于 3 的数字相加。

### 列表上的累积递归

以下示例重新编写了 sumlist，以展示其等效的累积递归实现：

```
nlist == [num]

sumlist :: nlist -> num
sumlist any = xsum (any, 0)

xsum :: (nlist, num) -> num
xsum ([], total) = total
xsum (front : rest, total) = xsum (rest, front + total)
```

但是，如果希望将空列表的和视为无意义或错误，那么在 sumlist 中验证输入列表并在辅助函数 xsum 中处理它是明智的。在以下版本中，如果 sumlist 识别出空列表，则将其视为错误且不进行进一步处理。相比之下，当 xsum 识别出空列表时，它将其视为递归的终止条件并返回所需的总和：

```
nlist == [num]

sumlist :: nlist -> num
sumlist [] = error "sumlist - empty list"
sumlist any = xsum (any, 0)

xsum :: (nlist, num) -> num
xsum ([], total) = total
xsum (front : rest, total) = xsum (rest, front + total)
```

值得注意的是，本示例中验证仅执行一次，并已与计算分离。相比之下，以下版本不理想，因为需要额外的模式来检测终止条件，并且验证与计算混淆在一起。如第 2.10 节所述，从软件设计角度来看，让一个函数做多件事通常是不良实践。

```
nlist == [num]

muddlesum :: nlist -> num
muddlesum any = xmuddlesum (any, 0)

xmuddlesum :: (nlist, num) -> num
xmuddlesum ([], total)
  = error "muddlesum"
xmuddlesum ((item : []), total)
  = (item + total)
xmuddlesum (front : rest, total)
  = xmuddlesum (rest, front + total)
```

累积递归函数的模板是：

```
main [] = some terminating condition
              or error condition
main any = aux (any, (initial value of accumulator))

aux ([], accumulator) = accumulator
aux ((front : rest), accumulator)
  = aux(rest, do something with front
          and accumulator))
```

### 练习 3.6

以下函数 listmax 是累积递归的。它不使用显式累加器，而是使用列表的前部来保存当前最大值。

```
numlist == [num]

listmax :: numlist -> num
listmax [] = error "listmax - empty list"
listmax (front : []) = front
listmax (front : next : rest)
  = listmax (front : rest), if front > next
  = listmax (next : rest), otherwise
```

重写 listmax，使其使用辅助函数和显式累加器来存储列表中的当前最大项。

## 3.6 列表上的多态递归函数

许多列表处理函数旨在探索或操作列表结构本身，而不是列表元素。这些函数被称为“多态”函数，因为源列表的元素可以是任何类型；否则它们与非多态函数相同，如第 3.4 节中简单函数 isempty 和 bothempty 所示。列表上的多态递归函数尤其有趣，因为它们是列表处理中各种通用工具的基础。本节介绍了列表上的两个此类函数：length 和 mydrop。对 mydrop 的处理还将证明，并非所有软件设计原则都是一成不变的。

### length

以下 length 定义遵循用于描述栈递归函数的模板。它提供与内置 # 运算符相同的功能。非正式地说，列表的长度可以看作两种可能之一：空列表的长度（为 0）或非空列表的长度。后者可以看作是 1 加上包含少一项的列表的长度。

```
length :: [*] -> num
length [] = 0
length (front : rest) = 1 + length rest
```

### mydrop

多态函数 mydrop 通过删除前 n 项来返回其第二个参数（任何类型项的列表）的一部分，其中 n 是第一个参数。它提供与 Miranda 标准环境中提供的 drop 函数类似的功能：

```
mydrop :: (num, [*]) -> [*]
mydrop (0, anylist)       = anylist
mydrop (any, [])          = error "mydrop"
mydrop (n, (front : rest)) = mydrop (n - 1, rest)
```

此函数的呈现方式大多数函数程序员可能会这样编写。但是，它违背了为函数 sumlist 给出的建议。更好的设计可能是：

```
mydrop :: (num, [*]) -> [*]
mydrop (n, anylist)
  = error "mydrop: negative input", if n < 0
  = error "mydrop: input too big", if n > (# anylist)
  = xdrop (n, anylist), otherwise

xdrop :: (num, [*]) -> [*]
xdrop (0, anylist)        = anylist
xdrop (n, front : rest)   = xdrop (n - 1, rest)
```

此定义满足函数只做一种活动的原则，因为它将验证与其余处理分开。但是，从算法角度来看不尽如人意，因为必须计算 anylist 的整个长度，尽管 xdrop 对至少有 n 个元素的任何列表都能按预期工作。例如，可能必须计算百万项列表的长度，尽管程序员只想丢弃其第一个元素！

一种替代方案是将 if 保护中的 # 替换为一个更精细的函数，该函数仅检查 anylist 是否具有最小必要长度：

```
mydrop :: (num, [*]) -> [*]
mydrop (n, anylist)
  = error "drop: negative input", if n < 0
  = error "drop: input too big",
    if shorterthan (n, anylist)
  = xdrop (n, anylist), otherwise
```

