

访问键的值就像访问列表的索引一样。区别在于你指定的是键值而不是索引。

```
In [36]: pairs['key4']
Out[36]: 1000
```

除了显式访问键之外，你还可以分别使用 keys 和 values 方法获取字典中所有键或值的集合。

```
In [37]: pairs.keys()
Out[37]: dict_keys(['key1', 'key3', 'key2', 'key5', 'key4'])
```

```
In [38]: pairs.values()
Out[38]: dict_values([100, 400, 200, 2000, 1000])
```

根据你使用的 Python 版本，可能会看到略有不同的结果。Python 3 返回元素的可迭代视图，而 Python 2 返回元素的列表。每个 Python 版本都有与其他版本不同的行为，但大多数情况下，keys 和 values 方法的结果用于遍历字典中的元素，并且在该上下文中表现一致，我们将在下一节中看到。

## 集合

如前所述，集合的行为类似于一组没有值的字典键，包括每个元素必须是唯一的这一事实。事实上，集合的字面语法甚至看起来像是一个没有值的字典字面量。

```
In [39]: items = {100, 200, 400, 2000, 1000}
```

```
In [39]: items
Out[39]: {100, 200, 400, 1000, 2000}
```

你还可以使用 set 构造函数来构建集合，就像使用 dict 构造函数构建字典一样。set 构造函数接受一个可迭代对象（通常是列表）作为参数，而不是多个参数。或者，你可以使用 add 方法逐个添加项目。

```
In [40]: items = set(['key1', 'key2', 'key3'])
```

```
In [41]: items
```

```
Out[41]: {'key1', 'key2', 'key3'}
In [42]: items.add('key4')
In [42]: items.add('key5')
In [43]: items
Out[43]: {'key1', 'key2', 'key3', 'key4', 'key5'}
```

集合有许多有趣的操作，可用于查找它们与其他集合之间的共同元素或差异，但它们在迭代中也被相当频繁地使用。我们在这里不会深入探讨集合，但将在流程控制部分展示它们在循环上下文中的用法。

## 其他类型

Python 的类型系统非常丰富，因此我们不可能涵盖 Python 提供的所有内置类型，更不用说程序员自己创建的类型了。有关 Python 内置类型的更多信息，可以阅读 Python 类型包文档。

## 流程控制

流程控制包括条件语句和循环。Python 使用 if、elif 和 else 语句用于条件块。循环使用 for 或 while 语句。

### 条件代码

Python 的条件语句与其他编程语言中的条件语句工作方式非常相似。if 语句启动一个代码块，只有当 if 语句中指定的条件计算结果为 True 时才会执行。

```
In [44]: value = 50
```

```
In [45]: if value >= 30:
    ...:     print('value is sufficient')
    ...:
    ...:
value is sufficient
```

```
In [46]: value = 20
```

```
In [47]: if value >= 30:
    ....:     print('value is sufficient')
    ....:
```

请注意，在第二个 if 块中，没有打印任何内容，因为 if 块内的代码没有执行。你也可以添加一个 else 块，以便在条件不为真时执行代码。

```
In [48]: if value >= 30:
    ....:     print('value is sufficient')
    ....: else:
    ....:     print('value is not sufficient')
    ....:
value is not sufficient
```

对于有多个代码块且每个块都依赖于不同条件的情况，你在初始 if 之后使用 elif 语句。

```
In [49]: value = 26
```

```
In [50]: if value >= 30:
    ....:     print('value is sufficient')
    ....: elif value > 25:
    ....:     print('getting closer')
    ....: elif value > 22:
    ....:     print('not there yet')
    ....: else:
    ....:     print('value is insufficient')
    ....:
getting closer
```

无论如何，只有第一个条件为真的代码块会被执行。即使后续 elif 中的条件为真，它们也会被忽略。

除了前面示例中显示的简单条件之外，还可以通过使用 and 运算符和 or 运算符组合简单条件来构建复合条件。例如，要指定一个检查值是否在 20 到 30 范围内（包括端点）的条件，你使用 value >= 20 and value <= 30。此类条件也可以用于循环结构，我们将在下一部分展示。

### 循环

Python 有两个循环语句：while 和 for。while 循环很像 if 块，区别在于块中的代码会反复执行，直到 while 语句中的条件为假。for 循环用于遍历支持 Python 迭代器接口的集合或对象。让我们先看看 while 循环，因为它们与 if 块非常相似。

#### While 循环

关于 while 循环最重要的是要记住，你需要更新 while 循环条件中使用的变量，或者必须有另一种退出循环的方式。否则，你会陷入无限循环。下面是一个基本示例，它递增 value 直到达到指定值。

```
In [51]: value = 1
```

```
In [52]: while value < 5:
    ....:     print(value)
    ....:     value = value + 1
```

```
1
2
3
4
```

由于空列表（或字典或集合）被视为假值，你也可以使用 while 循环遍历列表中的元素。

```
In [53]: items = [100, 200, 300]
```

```
In [54]: while items:
    ....:     print(items.pop())
```

```
300
200
100
```

在这种情况下，我们在循环过程中通过在每次迭代中删除列表的最后一项来修改列表。要保留列表，可以在使用 while 循环之前复制它，或者可以使用 for 循环。我们将在下一节中查看这一点。

#### For 循环

与大多数其他语言中的 for 循环不同，Python 的 for 循环不使用指定条件来停止循环。它用于遍历支持 Python 迭代器接口的集合或其他对象。Python for 循环最基本的用法是遍历由 range 函数提供的一系列数字。

根据你的 Python 版本，range 函数返回整数列表（Python 2）或迭代一系列整数的可迭代对象（Python 3）。不过，它们在 for 循环的上下文中工作方式相同。下面是这种 for 循环的示例。

```
In [55]: for i in range(5):
    ....:     print(i)
    ....:
0
1
2
3
4
```

使用单个参数时，range 函数生成从零开始直到（但不包括）指定值的值。就像对集合进行切片一样，你可以在 range 函数中指定起始值、结束值和步长。

```
# Count from 2 up to 6
In [56]: list(range(2,6))
Out[56]: [2, 3, 4, 5]
```

```
# Count from 2 up to 6 with a step size of 2
In [57]: list(range(2,6,2))
Out[57]: [2, 4]
```

虽然遍历数字范围可能很有用，但遍历任意集合和迭代器是更常见的操作。要遍历列表中的所有项目，只需将该列表指定为循环变量即可。

```
In [58]: items = [100, 200, 300]
```

```
In [58]: for i in items:
    ....:     print(i)
    ....:
```

```
100
200
300
```

遍历字典和集合的工作方式相同。但是，对于字典，每次迭代中设置的值是键名。

```
In [59]: pairs = {'key1': 100, 'key2': 200, 'key3': 300}
```

```
In [59]: for key in pairs:
    .....:     print(key)
    .....:
key1
key3
key2
```

要遍历值，请将 pairs.values() 指定为循环变量。遍历字典的另一种常见方式是按键/值对进行遍历。这是通过 items 方法完成的。

```
In [60]: for key, value in pairs.items():
    .....:     print('%s : %s' % (key, value))
    .....:
key1 : 100
key3 : 300
key2 : 200
```

#### 循环控制

大多数情况下，循环时你会继续遍历集合中的所有对象。但是，有时你想跳出循环，或者只是想跳到循环中的下一项。这些分别由 break 和 continue 语句处理。

要完全跳出循环，你使用 break 语句。

```
In [61]: for value in items:
    .....:     if value > 150:
    .....:         break
    .....:     print(value)
100
```

如果在循环中遇到你只想跳到下一个的条件，

