

## 清单 10.1 计算两个向量之间夹角余弦的方法。

```
import math

def dot_product(u, v):
    s = 0
    for i in range(0, len(u)):
        s = s + u[i] * v[i]
    return s

def norm_Euclidean(v):
    return math.sqrt(dot_product(v, v))

def cosine(u, v):
    return dot_product(u, v) / norm_Euclidean(u) /
    norm_Euclidean(v)

# Example
a = [2, 1, 1]
b = [1, 0, 1]
print(cosine(a, b))
```

## 10.1 子程序之间的控制流

无论程序执行的方法是否为递归方法，了解它们被调用的顺序都很重要。考虑清单 10.1 中的代码，它根据定义 (3.14)、(3.15) 和 (3.16) 计算两个一般 n 维向量之间夹角的余弦。图 10.1 显示了执行代码时相关的子程序调用（深色箭头）和返回（浅色箭头）序列。函数右上角的方框表示它们的具体参数，最终产生值 \(\sqrt{3}/2\)。圆圈内的数字表示操作执行的顺序。显而易见但关键的观察是：子程序在其调用的所有方法完全处理完之前不能终止。

运行递归代码时，过程类似。图 10.2 显示了清单 1.1 中函数 sum_first_naturals 的递归调用序列，初始输入 n = 4。当到达递归情况时，方法会调用自身（将输入参数减小一个单位），并跳转到函数的第一条指令。理解这一点至关重要：当到达基例（n = 1）时，进程并不会终止。方法会自然地多次调用自身直到到达基例，但程序必须继续运行，直到每个调用都返回。未能承认这一最后的操作序列（也称为“被动流程”）是关于递归的主要误解之一。最后，可以通过逐行运行代码并使用调试器进入方法来检查算法所采取的整个步骤序列。这些工具在大多数集成开发环境中都可用。

![](img/b600ed831cda07dfedb629b85747f559_333_0.png)

图 10.1 清单 10.1 中代码的方法调用和返回序列。

```
print( sum_first_naturals(4) )
```

```
def sum_first_naturals(n):
    if n==1:
        return 1
    else:
        return sum_first_naturals(n-1) + n
n=4
```

```
def sum_first_naturals(n):
    if n==1:
        return 1
    else:
        return sum_first_naturals(n-1) + n
n=3
```

```
def sum_first_naturals(n):
    if n==1:
        return 1
    else:
        return sum_first_naturals(n-1) + n
n=2
```

```
def sum_first_naturals(n):
    if n==1:
        return 1
    else:
        return sum_first_naturals(n-1) + n
n=1
```

### 清单 10.2. 相似的递归方法。它们有什么作用？

```
def mystery_method_1(s):
    if s:
        print(s[0], end='')
        mystery_method_1(s[1:])

def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end='')

s = 'Word'
mystery_method_1(s)
print()
mystery_method_2(s)
```

清单 10.2 中的代码包含两个过程，其输入参数为字符串，并简单地在输出控制台上打印字符（它们不返回值）。它们非常相似，因为它们之间唯一的区别在于递归情况中两条指令的顺序，该情况在输入字符串不为空时执行。第一个先打印一个字符，然后进行递归调用，而第二个在打印字符之前先调用自身。这些方法的神秘名称是故意选择的，以避免揭示它们的功能。鼓励读者在继续阅读之前自行弄清楚这一点。

![](img/b600ed831cda07dfedb629b85747f559_336_0.png)

图 10.3 过程 mystery_method_1('Word') 的调用和返回序列。

我们将通过检查过程执行的操作序列来分析这些过程，类似于图 10.1 和 10.2 中的示例。图 10.3 说明了 mystery_method_1 的过程，输入字符串 s = 'Word'，其中箭头旁边的方框表示递归过程被调用时以及终止后输出控制台的状态。第一次调用方法时，控制台为空。随后，由于 s 不是空字符串，它打印其第一个字符（'W'），并使用由剩余字符（'ord'）组成的字符串调用该方法。这两个步骤重复，直到方法的参数为空字符串。当到达此基例时，程序将已逐字将初始输入字符串 'Word' 打印到控制台上。之后，方法终止并将控制权返回给上一个调用，后者也终止。这会重复，直到每个调用都完成。因此，该过程只是在控制台上打印一个字符串。最后，请注意该方法是尾递归的，因为递归调用是递归情况中的最后一个操作。因此，算法在完成基例时即已完成其任务。请注意，随着递归调用的终止，控制台不会被修改。

或者，方法 mystery_method_2 将输入字符串打印到控制台上，但顺序是相反的。图 10.4 显示了该方法的调用序列。在这种情况下，该方法是线性递归的，这意味着它在完成一次完整的递归调用后执行一个操作（打印输入字符串的第一个字符）。当算法到达基例时，它不会打印任何内容，因为没有任何打印命令被执行。基例本身也不执行任何操作。但是，当方法终止时，控制权会跳转到递归调用后的第一条指令，即打印语句。这最终将初始输入字符串的字符逐字以相反顺序打印出来。

## 10.2 递归树

可视化递归调用序列的一种更简单方法是绘制递归树。其节点对应于带有特定参数的方法调用。如果某个特定方法调用其他子程序，则其关联节点将出现为与子程序调用相关节点的父节点。因此，叶子与基例相关联，而内部节点与递归情况相关联。此外，子节点按其被调用的顺序从左到右出现。

```
mystery_method_2('Word')
```

```
def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end="")
```

```
def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end="")
```

```
def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end="")
```

```
def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end="")
```

```
def mystery_method_2(s):
    if s:
        mystery_method_2(s[1:])
        print(s[0], end="")
```

图 10.4 过程 mystery_method_2('Word') 的调用和返回序列。

![](img/b600ed831cda07dfedb629b85747f559_339_0.png)

图 10.5 sum_first_naturals(4) 的递归树。

![](img/b600ed831cda07dfedb629b85747f559_339_1.png)

图 10.6 sum_first_naturals(4) 的激活树。

从技术上讲，对递归树进行前序遍历表示子程序被调用的顺序，而后序遍历指定程序完成处理完整递归调用的顺序（参见第 7.3 节）。

通常，描述调用的参数会显示在相应节点旁边。图 10.5(a) 显示了与调用 sum_first_naturals(4) 相关的递归树，其中每个节点内的数字表示与调用相关的 n 的值。虽然树是无向的，但重要的是要记住，计算 sum_first_naturals(4) 既包括沿树向下（递归调用）走向基例，然后再向上（方法返回）走向根。因此，递归树的另一种表示可以使用箭头来表示调用和返回，如 (b) 所示。最后，图形还显示 sum_first_naturals(4) 将其值返回给调用它的方法（或返回到解释器的控制台）。

