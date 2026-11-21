

## 队列集合类

Queue类实现先进先出（FIFO）机制。元素在队尾插入队列（入队操作），并在队头从队列中移除（出队操作）。

下面是队列及其操作的示例：

```
using System;
using System.Collections;

// Queue numbers = new Queue();

// ... fill the queue
foreach (int number in new int[]{9, 3, 7, 2})
{
    numbers.Enqueue(number);
    Console.WriteLine(number + " has joined the queue");
}

// ... iterate through the queue
foreach (int number in numbers)
{
    Console.WriteLine(number);
}

// ... empty the queue
while (numbers.Count > 0)
{
    int number = (int)numbers.Dequeue(); // cast required to unbox the value
    Console.WriteLine(number + " has left the queue");
}
}
```

此代码的输出如下：

9 已加入队列
3 已加入队列
7 已加入队列
2 已加入队列
9
3
7
2
9 已离开队列
3 已离开队列
7 已离开队列
2 已离开队列

## 栈集合类

Stack类实现后进先出（LIFO）机制。元素在栈顶加入栈（压栈操作）并在栈顶离开栈（弹出操作）。为了可视化这一点，想象一堆盘子：新盘子添加到顶部，盘子从顶部移除，因此最后放在栈上的盘子是第一个被移除的。（底部的盘子很少使用，并且在你能把任何食物放在上面之前，不可避免地需要先清洗它，因为它会被覆盖污垢）下面是一个示例：

```
using System;
using System.Collections;
...
Stack numbers = new Stack();
...
// fill the stack
// foreach (int number in new int[4]{9, 3, 7, 2})
{
    numbers.Push(number);
    Console.WriteLine(number + " has been pushed on the stack");
}

// iterate through the stack
foreach (int number in numbers)
{
    Console.WriteLine(number);
}
...
// empty the stack
while (numbers.Count > 0)
{
    int number = (int)numbers.Pop();
    Console.WriteLine(number + " has been popped off the stack");
}
```

此程序的输出如下：

```
9 has been pushed on the stack
3 has been pushed on the stack
7 has been pushed on the stack
2 has been pushed on the stack
2
7
3
9
2 has been popped off the stack
9 has been popped off the stack
7 has been popped off the stack
3 has been popped off the stack
9 has been popped off the stack
```

## 哈希表集合类

数组和ArrayList类型提供了一种将整数索引映射到元素的方法。你在方括号内提供一个整数索引（例如，[4]），然后获取索引4处的元素（这实际上是第五个元素）。但是，有时你可能希望提供一种映射，其中你要从中映射的类型不是int，而是其他类型，例如string、double或Time。在其他语言中，这通常被称为关联数组。Hashtable类通过在内部维护两个对象数组来提供此功能，一个用于你要从中映射的键，另一个用于你要映射到的值。当你将键/值对插入Hashtable时，它会自动跟踪哪个键属于哪个值，并使你能够快速轻松地检索与指定键关联的值。Hashtable类的设计有一些重要后果：

- 哈希表不能包含重复键。如果你调用Add方法来添加已经存在于键数组中的键，你会得到一个异常。但是，你可以使用方括号表示法来添加键/值对（如下一个示例所示），而不会有异常的危险，即使键已经添加过。你可以使用ContainsKey方法来测试哈希表是否已经包含特定键。
- 在内部，哈希表是一种稀疏数据结构，在有足够内存可用时效果最好。随着你插入更多元素，哈希表在内存中的大小可能会相当快地增长。
- 当你使用foreach语句遍历哈希表时，你会得到一个DictionaryEntry。DictionaryEntry类通过Key属性和Value属性提供对两个数组中键和值元素的访问。

下面是一个示例，它将我家庭成员的年龄与他们的姓名关联起来，然后打印信息：

```
using System;
using System.Collections;
...
Hashtable ages = new Hashtable();
...
// fill the Hashtable
ages["John"] = 44;
ages["Diana"] = 45;
ages["James"] = 17;
ages["Francesca"] = 15;
...
// iterate using a foreach statement
// the iterator generates a DictionaryEntry object containing a key/value pair
foreach (DictionaryEntry element in ages)
{
    string name = (string)element.Key;
    int age = (int)element.Value;
    Console.WriteLine("Names: {0}, Age: {1}", name, age);
}
```

此程序的输出如下：

姓名：Diana，年龄：45
姓名：James，年龄：17
姓名：Francesca，年龄：15
姓名：John，年龄：44

## 排序列表集合类

SortedList类与Hashtable类非常相似，因为它使你能够将键与值关联起来。主要区别在于键数组始终是排序的。（毕竟，它被称为SortedList。）

当你将键/值对插入SortedList时，键会被插入到键数组中的正确索引处，以保持键数组排序。然后，值会被插入到值数组中的相同索引处。SortedList类会自动确保键和值保持同步，即使在添加和删除元素时也是如此。这意味着你可以按任何顺序将键/值对插入SortedList；它们始终根据键的值进行排序。

与Hashtable类类似，SortedList不能包含重复键。当你使用foreach语句遍历SortedList时，你会得到一个DictionaryEntry。但是，返回的DictionaryEntry对象将按Key属性排序。

下面是同一个示例，它将我家庭成员的年龄与他们的姓名关联起来，然后打印信息，但此版本已调整为使用SortedList而不是Hashtable：

```
using System;
using System.Collections;

...
SortedList ages = new SortedList();
...
// fill the SortedList
ages["John"] = 44;
ages["Diana"] = 45;
ages["James"] = 17;
ages["Francesca"] = 15;
...
// iterate using a foreach statement
// the iterator generates a DictionaryEntry object containing a key/value pair
foreach (DictionaryEntry element in ages)
{
    string name = (string)element.Key;
    int age = (int)element.Value;
    Console.WriteLine("Name: {0}, Age: {1}", name, age);
}
```

此程序的输出按我家庭成员的姓名字母顺序排序：

```
Name: Diana, Age: 45
Name: Francesca, Age: 15
Name: James, Age: 17
Name: John, Age: 44
```

## 使用集合初始化器

前面小节中的示例向你展示了如何使用最适合该集合的方法（ArrayList的Add、Queue的Enqueue、Stack的Push等）将单个元素添加到集合中。你也可以在声明集合类型时对其进行初始化，使用类似于数组所支持的语法。例如，下面的语句创建并初始化前面所示的numbers ArrayList对象，演示了反复调用Add方法的替代技术：

```
`ArrayList numbers = new ArrayList(){10, 9, 8, 7, 7, 6, 5, 10, 4, 3, 2, 1};`
```

在内部，C#编译器实际上将此初始化转换为一系列对Add方法的调用。因此，你实际上只能对真正支持Add方法的集合使用此语法。（Stack和Queue类不支持。）

对于更复杂的集合（例如采用键/值对的Hashtable），你可以在初始化器列表中将每个键/值对指定为匿名类型，如下所示：

```
`Hashtable ages = new Hashtable(){("John", 44), ("Diana", 45), ("James", 17), ("Francesca", 15)};`
```

每对中的第一个项是键，第二个项是值。

## 比较数组和集合

下面是数组和集合之间重要差异的摘要：

- 数组声明其持有的元素类型，而集合不声明。这是因为集合将其元素存储为对象。
- 数组实例具有固定大小，不能增长或缩小。集合可以根据需要动态调整自身大小。
- 数组可以有多个维度。集合是线性的。但是，集合中的项本身可以是集合，因此你可以将多维数组模拟为集合的集合。

## 使用集合类玩纸牌

在下一个练习中，你将把在上一个练习中开发的纸牌游戏转换为使用集合而不是数组。

> 使用集合实现纸牌游戏

- 1. 返回上一个练习中的Cards项目。

