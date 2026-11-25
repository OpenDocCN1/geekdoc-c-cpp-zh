

## 代码 5.2 三角函数示例

```python
import math

# Convert 30 degrees to radians
x = math.radians(30)

# Compute the trigonometric functions
s = math.sin(x)
c = math.cos(x)
t = math.tan(x)

# Print the results
print("sin(30) =", s)
print("cos(30) =", c)
print("tan(30) =", t)
```

你也可以在 numpy 中使用三角函数。代码 5.3 是 numpy 的示例：

## 代码 5.3 numpy 中三角函数示例

```python
import numpy as np

# Convert 30 degrees to radians
x = np.deg2rad(30)

# Compute the trigonometric functions
s = np.sin(x)
c = np.cos(x)
t = np.tan(x)

# Print the results
print("sin(30) =", s)
print("cos(30) =", c)
print("tan(30) =", t)
```

numpy 模块还提供了许多其他有用的数学函数，包括线性代数、傅里叶变换和概率分布的函数。

## 5.1.4 Python 随机数函数

Python 中的 random 模块提供了多个用于生成随机数和从列表或其他数据结构中选择随机元素的函数。以下是一些最常用函数的表格：

## 表 5.3：随机数函数

| 函数 | 描述 |
| :--- | :--- |
| random.random() | 返回 0 到 1 之间的随机浮点数。 |
| random.randint(a, b) | 返回 a 和 b 之间的随机整数（包含 a 和 b）。 |
| random.randrange(start, stop, step) | 从 range(start, stop, step) 中随机选择一个元素 |
| random.uniform(a, b) | 返回 a 和 b 之间的随机浮点数。 |
| random.triangular(low, high, mode) | 返回范围 [low, high] 内的随机浮点数，其中 mode 参数默认为边界之间的中点，从而产生对称分布。 |
| random.choice(sequence) | 从非空序列中选择一个随机元素。 |
| random.choices(population, k=1) | 从给定总体中有放回地选择 k 个随机元素。 |
| random.sample(population, k) | 从给定总体中无放回地选择 k 个唯一的随机元素。 |
| random.shuffle(sequence) | 原地打乱序列中的元素。 |

以下是如何使用其中一些函数生成随机数的示例：

## 代码 5.4：随机数示例

```python
import random
# Generate a random float between 0 and 1
print(random.random())
# Generate a random integer between 1 and 10
print(random.randint(1, 10))
# Generate a random float between 2 and 4
print(random.uniform(2, 4))
# Select a random element from a list
my_list = [1, 2, 3, 4, 5]
print(random.choice(my_list))
# shuffle a list
print(random.shuffle(my_list))
print(my_list)
```

## 5.1.5 Python 数学常量

Python 中的 math 模块提供了可用于计算的多个数学常量。以下是一些最常用常量的表格：

## 表 5.4：数学函数

| 常量 | 值 |
|---|---|
| math.pi | 数学常量 pi（3.14159...） |
| math.e | 数学常量 e（2.71828...） |
| math.inf | 正无穷大值 |
| math.nan | 非数值 |
| math.tau | tau（2*pi）常量 |

以下是如何在 Python 脚本中使用这些常量的示例：

## 代码 5.5：Python 脚本示例

```python
import math
# Compute the area of a circle with radius 2
radius = 2
area = math.pi * (radius ** 2)
print("Area of circle with radius 2:", area)
# Compute the value of e^2
e_squared = math.e ** 2
print("e^2:", e_squared)
# Compute the value of tau
tau_val = math.tau
print("tau:", tau_val)
```

## 5.2 Python 列表

列表是 Python 中最基本的数据结构。因为列表中第一个元素的索引为零，第二个元素的索引为一，以此类推，列表类似于 C、C++ 或 Java 中的数组。另一方面，列表是不同数据元素的集合。也就是说，列表可以同时包含数值和字符数据。

列表可用于执行各种操作。索引、切片、添加、乘法和成员检查是一些示例。在以下部分中，我们将说明所有这些操作。除此之外，Python 语言有许多内置函数，我们将逐一介绍：

## 5.2.1 创建列表

在 Python 中，通过将元素放在用逗号分隔的方括号 [ ] 中来创建列表。例如，要创建一个整数列表：

```python
my_list = [1, 2, 3, 4, 5]
```

你也可以创建一个字符串列表：

```python
my_list = ['a', 'b', 'c', 'd', 'e']
```

或一个混合数据类型的列表：

```python
my_list = [1, 'a', 3.14, True, [1, 2, 3]]
```

你也可以使用 list() 构造函数或空方括号 [] 创建一个空列表

```python
empty_list = []
empty_list = list()
```

## 5.2.2 遍历列表

在 Python 中，你可以使用 for 循环遍历列表。以下是如何使用 for 循环打印列表中每个元素的示例：

## 代码 5.6：使用 for 循环打印列表中每个元素的程序。

```python
my_list = [1, 2, 3, 4, 5]
for element in my_list:
    print(element)
```

上述代码将输出：

```text
1
2
3
4
5
```

你也可以使用 while 循环：

## 代码 5.7：使用 while 循环打印列表元素的程序。

```python
my_list = [1, 2, 3, 4, 5]
i = 0
while i < len(my_list):
    print(my_list[i])
    i += 1
```

你也可以使用列表推导式遍历列表：

## 代码 5.8：遍历列表元素的程序。

```python
my_list = [1, 2, 3, 4, 5]
[print(i) for i in my_list]
```

这也将输出相同的结果。

## 5.2.2.1 索引

在 Python 中，索引用于通过指定数值位置或索引来访问数据结构（如列表或字符串）中的元素。数据结构中的第一个元素索引为 0，第二个元素索引为 1，以此类推。例如，要访问名为“mylist”的列表中的第一个元素，你将使用代码 5.9：

```python
mylist[0]
```

你也可以使用切片来访问数据结构中的一系列元素。切片的语法如下：

```python
mylist[start:end]
```

这将返回一个新列表，包含从起始索引（包含）到结束索引（不包含）的所有元素。

## 5.2.2.2 遍历嵌套列表

在 Python 中，可以使用嵌套循环遍历嵌套列表。嵌套循环是指一个循环位于另一个循环内部。外层循环遍历外层列表的元素，内层循环遍历内层列表的元素。

## 代码 5.9：使用嵌套 for 循环遍历嵌套列表的程序：

```python
nested_list = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
for sublist in nested_list:
    for element in sublist:
        print(element)
```

此代码将按顺序打印嵌套列表的元素：1、2、3、4、5、6、7、8、9。

遍历嵌套列表的另一种方法是使用递归。递归是一种函数调用自身的技术。这可以通过递归处理列表中的每个元素，直到达到基本情况来用于遍历嵌套列表。以下是使用递归遍历嵌套列表的示例：

## 代码 5.10：使用递归遍历列表的程序。

```python
def traverse(lst):
    for element in lst:
        if type(element) == list:
            traverse(element)
        else:
            print(element)

nested_list = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
traverse(nested_list)
```

这也将按顺序打印嵌套列表的元素：1、2、3、4、5、6、7、8、9。

你也可以使用列表推导式将嵌套列表展平，然后遍历展平后的列表，如代码 5.13 所示：

```python
nested_list = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flattened_list = [item for sublist in nested_list for item in sublist]
for element in flattened_list:
    print(element)
```

这也将按顺序打印嵌套列表的元素：1、2、3、4、5、6、7、8、9。

## 5.2.2.3 负索引

在 Python 中，负索引是通过指定负数值位置或索引来访问数据结构（如列表或字符串）中元素的一种方式。数据结构中的最后一个元素索引为 -1，倒数第二个元素索引为 -2，以此类推。

## 正索引

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| H | E | L | L | O | W | O | R | L | D |
| -11 | -10 | -9 | -8 | -7 | -6 | -5 | -4 | -3 | -2 |

## 负索引

例如，要访问“mylist”中的最后一个元素，你将使用代码：

```python
mylist[-1]
```

以下是使用负索引访问列表最后一个元素的示例：

## 代码 5.11：使用负索引从列表中访问元素。

```python
mylist = [1, 2, 3, 4, 5]
print(mylist[-1]) # Output: 5
```

## 代码 5.12：访问字符串倒数第二个元素：

```python
mystring = "hello"
print(mystring[-2]) # Output: "l"
```

你也可以将负索引与切片结合使用，以访问数据结构中的一系列元素。例如，要获取“mylist”中倒数 3 个元素的子列表，你将使用代码 5.13：

```python
mylist[-3:-1] # Output: [3, 4]
```

当你想要从数据结构末尾访问元素而又不知道数据结构的确切大小时，负索引非常有用。它还可以通过消除从索引中减去数据结构大小以查找相应元素的需求，使你的代码更具可读性。

