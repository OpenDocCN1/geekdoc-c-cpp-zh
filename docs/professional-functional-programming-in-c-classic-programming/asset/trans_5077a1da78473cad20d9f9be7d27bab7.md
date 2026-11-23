

一个函数对 Woman 做点什么（做什么无关紧要），另一个更通用，可以处理任何类型的 Person。在 Woman 方面，你现在还有这些：

```
delegate void AcceptWomanDelegate(Woman person);
```

```
static void DoWork(Woman woman, AcceptWomanDelegate acceptWoman) {
    acceptWoman(woman);
}
```

DoWork 是一个函数，它可以接受一个 Woman 和一个引用（该引用指向同样接受 Woman 的函数），然后将 Woman 实例传递给委托。考虑一下你这里的元素大小。Person 比 Woman 大，WorkWithPerson 比 WorkWithWoman 大。就协变而言，WorkWithPerson 也被认为比 AcceptWomanDelegate 大。

最后，你有这三行代码：

```
Woman woman = new Woman();
DoWork(woman, WorkWithWoman);
DoWork(woman, WorkWithPerson);
```

创建了一个 woman 实例。然后调用 DoWork，传入 Woman 实例以及对 WorkWithWoman 方法的引用。后者显然与委托类型 AcceptWomanDelegate 兼容——一个 Woman 类型参数，无返回值。

不过，第三行有点奇怪。方法 WorkWithPerson 接受 Person 作为参数，而不是 AcceptWomanDelegate 所要求的 Woman。尽管如此，WorkWithPerson 与委托类型兼容。逆变使这成为可能，因此在委托的情况下，较大的类型（WorkWithPerson）可以存储在较小的类型（AcceptWomanDelegate）的变量中。再次说明，这是直觉上的事情：如果 WorkWithPerson 可以处理任何 Person，那么传入一个 Woman 不会出错，对吧？

到现在为止，你可能在想这一切与泛型有何关系。答案是，协变也可以应用于泛型。前面的示例使用了 object 和 string 数组。这里代码使用泛型列表而不是数组：

```
List<object> objectlist = new List<object>();
List<string> stringlist = new List<string>();
objectlist = stringlist;
```

如果你尝试一下，会发现这在 C# 中不是受支持的场景。在 C# 4.0 版本以及 .NET 4.0 中，泛型的协变支持已被整理，现在可以将新关键字 in 和 out 与泛型类型参数一起使用。它们可以定义并限制特定类型参数的数据流方向，从而允许协变工作。但在 List<T> 的情况下，类型 T 的数据是双向流动的——List<T> 类型上有返回 T 值的方法，也有接收此类值的方法。

这些方向限制的目的是在合理的地方允许协变，但防止出现前面数组示例中提到的那种运行时错误。当类型参数正确地用 in 或 out 修饰时，编译器可以在编译时检查，并允许或禁止协变。Microsoft 将这些关键字添加到了许多标准 .NET 接口中，例如 IEnumerable<T>：

```
public interface IEnumerable<out T> : IEnumerable {
 ...
}
```

对于这个接口，类型 T 对象的数据流很清晰：它们只能从此接口支持的方法中检索，而不能传入其中。因此，可以构建一个类似于前面描述的 List<T> 尝试的示例，但使用 IEnumerable<T>：

```
IEnumerable<object> objectSequence = new List<object>();
IEnumerable<string> stringSequence = new List<string>();
objectSequence = stringSequence;
```

自 C# 4.0 版本起，该代码可被 C# 编译器接受，因为 IEnumerable<T> 是协变的，这是由于类型参数 T 上的 out 说明符。

使用泛型类型时，了解协变以及编译器应用各种技巧以使代码按预期工作的方式很重要。关于协变还有更多内容未在本章中介绍，但这足以使后续所有代码都易于理解。

## 摘要

泛型今天是 C# 语言中一个重要的工具，并在 .NET Framework 中广泛用于构建灵活的通用 API。任何 C# 程序员都需要很好地理解泛型 API 的调用方，尽管大多数程序员可能永远不需要创建自己的泛型 API。熟悉泛型语法对于理解即将到来的章节中的代码示例很重要。其中许多示例使用大量泛型参数列表——希望本章能帮助使此类代码不那么令人生畏。

## 使用迭代器的惰性列表

### 本章内容？

- 懒惰的含义
- .NET 枚举接口
- 迭代器函数
- 链式迭代器

高效处理数据是当今编程语言和框架的重要任务。.NET 具有一个结构良好的集合类系统，这些类基于用于数据序列的简单迭代功能。

### 懒惰的含义

我始终认为，程序员懒惰是一件好事。此言论无意冒犯。假设是，无论程序员是否懒惰，她都会完成自己的工作。只有当她懒惰时，她才会花时间思考自己所做的工作。她认识到有些元素仅仅需要时间才能做好，这是无法避免的。有些元素很有趣，有些则不然，但所有元素都需要完成。

还有些元素因为重复而枯燥，通过找出这些元素究竟是什么以及如何更高效地完成它们，可以加以改进。做一件事超过一次令人沮丧，而懒惰会让程序员想方设法避免此类情况。还有些事情做完后，情况发生了变化，你发现其实不需要花那么多时间去做那些事情，因为结果不再需要了。对许多程序员来说，这种浪费时间的感觉是他们不惜一切代价想要避免的。他们当然并不总能成功，但这种态度对程序员来说是健康的。

懒惰（好吧，在本文所述的范围内）会让程序员写出更好的程序。也许令人惊讶的是，计算机语言本身也会使用懒惰，以防止在特定时间点执行不真正需要的操作。

第 9 章包含大量关于执行策略的信息，以及如何在各种情况下在 C# 中应用懒惰。但一种特定的懒惰不仅嵌入在 C# 中，而且从一开始就嵌入在整个 .NET Framework 中：即惰性枚举的概念，它是 .NET 集合和序列类的核心。自 .NET 3.5 和 C# 3.0 以来，随着语言集成查询（LINQ）的出现，惰性枚举变得更加重要，因为 LINQ to Objects（LINQ 的内存子系统）在很大程度上基于该方法。

惰性枚举是一种迭代方法，其核心思想是数据应仅在实际需要时才获取。这使得任何算法都能尽可能高效，同时保留在不产生任何额外开销的情况下检索所需数据量的灵活性。

### 使用 .NET 枚举事物

.NET 集合类型的基础是一个名为 IEnumerable 的接口。较新的类（所有自 .NET 2.0 以来引入的类）改为基于泛型 IEnumerable<T>，但就本描述的目的而言，无类型的基本 IEnumerable 就足够了。所有集合类都实现 IEnumerable，但有时只实现此接口的类被称为序列而不是集合。如你所见，IEnumerable 只需要极其基本的功能。以下是接口声明本身：

```
public interface IEnumerable {
    IEnumerator GetEnumerator();
}
```

IEnumerable 接口实际允许你做的唯一事情是从类中查询另一个接口（IEnumerator）。以下是 IEnumerator 的声明：

```
public interface IEnumerator {
    object Current { get; }
    bool MoveNext();
    void Reset();
}
```

想象一个实现 IEnumerable 的列表对象。当调用 GetEnumerator 时，该对象返回一个 IEnumerator 的实现。该实现允许遍历列表的元素。调用 Reset 到达起点，使用 Current 属性获取当前位置的对象，然后调用 MoveNext 并评估其返回值以查看是否有更多元素。真的非常简单，但非常强大。

就本描述而言，系统听起来相当清晰。不幸的是，C# 编译器通过实现一些技巧，使事情变得有点混乱，以至于像下面这样的类

