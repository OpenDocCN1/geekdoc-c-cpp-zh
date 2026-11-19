

### 列表 1.3 计算第 $n$ 个斐波那契数的 Python 代码。

```
1 def fibonacci(n):
2     if n == 1 or n == 2:
3         return 1
4     else:
5         return fibonacci(n - 1) + fibonacci(n - 2)
```

列表 1.3 显示了相应的代码，其中 if 语句的布尔表达式中同时考虑了两种基本情况。

### 列表 1.4 计算第 $n$ 个斐波那契数的替代 Python 代码。

```
1 def fibonacci_alt(n):
2     if n == 1 or n == 2:
3         return 1
4     else:
5         aux = 1
6         for i in range(1, n - 1):
7             aux += fibonacci_alt(i)
8         return aux
```

实现 (1.7) 中定义的斐波那契函数需要更多工作。虽然基本情况相同，但递归情况中的求和需要使用循环或另一个函数来计算并加上值 $F(1), F(2), \dots, F(n-2)$。列表 1.4 展示了一个使用 `for` 循环的可能解决方案。求和的结果可以存储在辅助累加器变量 `aux` 中，该变量可以初始化为 1（第 5 行），同时考虑递归情况中的额外单位项。`for` 循环仅将项 $F(i)$（其中 $i = 1, \dots, n-2$）添加到辅助变量中（第 6–7 行）。最后，函数返回存储在 `aux` 中的计算出的斐波那契数。

当数据类型更复杂时，由于底层细节，不同编程语言的代码可能会有更多变化。例如，在处理类似列表的数据结构时，通常需要访问其长度，因为递归算法会使用该值来定义子列表。图 1.8 说明了列表（或类似数据结构）的三种组合，以及在递归程序中使用子列表所需的参数。在 (a) 中，数据结构（表示为 `a`）允许我们在不使用任何额外变量或参数的情况下恢复其长度。例如，它可能是列表的一个属性，或者可以通过某个方法恢复。在 Python 中，可以通过函数 len 获取列表的长度。然而，在 C 或 Pascal 等其他编程语言中，无法访问标准数组的长度。如果无法直接从数据结构中恢复列表的长度，则需要一个额外参数，表示为 size（包含列表的长度），以便存储和访问它，如 (b) 所示。这种方法可用于处理固定大小或部分填充的数组。在这些情况下，更高效的替代方案是使用起始和结束索引来确定子列表的范围，如 (c) 所示。请注意，在此场景中，数据结构的固定大小可能是一个足够大的常数（满足应用程序的要求），但列表和子列表的实际长度可能要小得多。(c) 中的图形显示了一个列表，其中只有前 10 个元素是相关的（因此其余元素应被忽略）。此外，通过较低和较高索引变量定义了一个包含六个元素的子列表，这些变量划定了其边界。请注意，这些索引处的元素包含在子列表中。

![](img/b600ed831cda07dfedb629b85747f559_58_0.png)

图 1.8 类似列表的数据结构，以及定义子列表所需的参数。

### 列表 1.5 递归函数，用于添加列表 a 中的元素，其中递归函数的唯一输入是列表。

```
# Decomposition: s(a) => s(a[0:n-1]), a[n-1]
def sum_list_length_1(a):
    if len(a) == 0:
        return 0
    else:
        return (sum_list_length_1(a[0:len(a) - 1])
            + a[len(a) - 1])

# Decomposition: s(a) => a[0], s(a[1:n])

def sum_list_length_2(a):
    if len(a) == 0:
        return 0
    else:
        return a[0] + sum_list_length_2(a[1:len(a)])

# Decomposition: s(a) => s(a[0:n/2]), s(a[n/2:n])

def sum_list_length_3(a):
    if len(a) == 0:
        return 0
    elif len(a) == 1:
        return a[0]
    else:
        middle = len(a) // 2
        return (sum_list_length_3(a[0:middle])
            + sum_list_length_3(a[middle:len(a)]))

# Some list:

a = [5, -1, 3, 2, 4, -3]

# Function calls:

print(sum_list_length_1(a))
print(sum_list_length_2(a))
print(sum_list_length_3(a))
```

Python 的结构和语法使我们能够专注于高层次的算法，避免了解参数传递等底层机制。尽管如此，其灵活性允许各种编码可能性。列表 1.5 显示了添加列表中元素问题的三种解决方案，对应于图 1.6 中的三种分解策略，其中唯一的输入参数是列表，即图 1.8(a) 中的场景。函数 sum_list_length_1、sum_list_length_2 和 sum_list_length_3 分别实现了 (1.9)、(1.10) 和 (1.11) 中的递归定义。示例的最后几行声明了一个列表 v 并使用三个函数打印其元素之和。请注意，列表中的元素数量 n 是通过 len 恢复的。最后，请回顾 a[lower:upper] 是从索引 lower 到 upper−1 的 a 的子列表，而 a[lower:] 等效于 a[lower:len(a)]。如果无法直接从列表中获取列表的大小，可以通过额外参数将其传递给函数，如图 1.8(b) 所示。相应的代码类似于列表 1.5，并作为本章末尾的练习提出。

或者，列表 1.6 显示了在使用大列表和两个参数（lower 和 upper）来确定其中的子列表时的相应函数，如图 1.8(c) 所示。观察这些函数与列表 1.5 中函数之间的类比。在此情况下，当 lower 大于 upper 时会出现空列表。此外，当两个索引相等时，子列表包含单个元素（请回顾，两个参数都指示属于子列表的元素的位置）。

## 1.4 归纳法

归纳法是在设计递归代码时起着根本作用的另一个概念。该术语根据其使用的领域和主题具有不同的含义。在递归编程的上下文中，它与数学归纳证明相关。关键思想是，程序员必须假设他们正在尝试实现的递归代码已经对更简单、更小的问题起作用，即使他们还没有写下一行代码！这一概念也被称为递归“信仰飞跃”。本节回顾这些关键概念。

### 1.4.1 数学归纳证明

在数学中，归纳证明是证明某个陈述为真的重要工具。最简单的证明涉及依赖于某个正整数（或非负整数）n 的公式。在这些情况下，证明验证公式确实对 n 的每个可能值都正确。该方法涉及两个步骤：

- a) 基本情况（基础）。验证公式对 n 的最小值（例如 n0）有效。

### 列表 1.6 添加列表 a 中子列表元素的替代递归函数。子列表的边界由两个输入参数指定，这些参数标记列表中的较低和较高索引。

```
# Decomposition: s(a) => s(a[0:n-1]), a[n-1]
def sum_list_limits_1(a, lower, upper):
    if lower > upper:
        return 0
    else:
        return a[upper] + sum_list_limits_1(a, lower, upper - 1)

# Decomposition: s(a) => a[0], s(a[1:n])
def sum_list_limits_2(a, lower, upper):
    if lower > upper:
        return 0
    else:
        return a[lower] + sum_list_limits_2(a, lower + 1, upper)

# Decomposition: s(a) => s(a[0:n//2]), s(a[n//2:n])
def sum_list_limits_3(a, lower, upper):
    if lower > upper:
        return 0
    elif lower == upper:
        return a[lower] # or a[upper]
    else:
        middle = (upper + lower) // 2
        return (sum_list_limits_3(a, lower, middle)
            + sum_list_limits_3(a, middle + 1, upper))

# Some list:
a = [5, -1, 3, 2, 4, -3]

# Function calls:
print(sum_list_limits_1(a, 0, len(a) - 1))
print(sum_list_limits_2(a, 0, len(a) - 1))
print(sum_list_limits_3(a, 0, len(a) - 1))
```

- b) 归纳步骤。首先，假设公式对某个一般值 n 成立。这一假设称为归纳假设。随后，依赖于该假设，证明如果公式对某个值 n 成立，那么它对 n + 1 也成立。

