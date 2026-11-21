

## 10.4 带标签命名空间的作用域

大多数现代语言除了块之外，还提供某种带标签的命名空间：

> 带标签的命名空间是任何包含定义以及这些定义适用的程序区域的语言构造，并且还有一个可以用于从构造外部访问这些定义的名称。

ML 有一种称为结构的带标签命名空间。下面是一个示例：

```
structure Fred = struct
   val a = 1;
   fun f x = x + a;
end;
```

结构内部是一系列定义。在上面的示例中，变量 a 的定义在函数 f 的函数体中可见。结构内定义的作用域从定义点延伸到结构结束，就像在块中一样。结构甚至可以嵌套，就像块一样。在结构之外，名称 a 和 f 未定义，同样就像在块中一样。但与块中的定义不同，ML 结构中的定义可以通过使用结构的名称从结构外部访问。我们可以从结构外部访问变量 a，方式为 Fred.a，访问函数 f 的方式为 Fred.f。

ML 结构是带标签命名空间的一个很好示例，因为它不服务于其他目的。C++ 也有一个简单的带标签命名空间，使用（恰如其分）关键字 namespace。Modula-3 有 module；Ada 称其为 package。Java 也使用 package 作为一种带标签命名空间，但与 Ada 的非常不同。充当带标签命名空间的构造也可能服务于其他目的。在面向对象语言中，类的定义通常充当带标签命名空间。在 C++ 和 Java 中都是如此。例如，这个 Java 类定义了名为 min 和 max 的整数变量：

```
public class Month {
   public static int min = 1;
   public static int max = 12;
}
```

这些变量在类中的任何其他定义内可见，而从类外部则可以引用为 Month.min 和 Month.max。当然，类在 Java 中还服务于完全不同的另一个目的，这将在第 13 章中展示。

为什么这么多语言都有带标签命名空间？有什么优势？

一个优势是带标签命名空间减少了“命名空间污染”。如果你引入一个具有广泛（也许是全局）作用域的定义，你就会面临本章引言中提到的唯一命名问题。程序员自然希望选择容易记住、有意义的名称，如 min 和 max，但大型程序可能有许多不同的变量都可以合理地使用这些名称。可能有一个 max month、一个 max weight 和一个 max bid。它们不能在同一个命名空间中都称为 max，但可以在不同的命名空间中称为 Month.max、Weight.max 和 Bid.max。当然，使用命名约定也能完成同样的事情。名为 maxMonth、maxWeight 和 maxBid 的变量可以在同一个命名空间中。但是，使用带标签命名空间还有其他优势。

像块一样，命名空间包含一个程序区域，其中它们的定义直接适用。如果命名空间中的定义在逻辑上相关（如果程序设计良好，它们确实相关），这很有用。在 Month 的上下文中，使用短名称 max 和 min 是有意义的。仅使用命名约定无法做到这一点。

但还有更多。一旦将相关定义收集到命名空间中，你有时会发现它们并非都对该命名空间外部有用。例如，假设你正在实现一种支持 create、insert、search 和 delete 操作的字典。你从一个名为 dictionary 的命名空间开始，如下面的大纲所示（这是原型，不打算用于任何特定语言）：

```
namespace dictionary contains
  a function definition for create
  a function definition for insert
  a function definition for search
  a function definition for delete
end namespace
```

你决定使用哈希表实现它，因此添加了 hashTable 类型、hash 函数、initialSize 常量和 reallocate 函数（如果表格增长过大则重新分配表格）。现在你有

```
namespace dictionary contains
  a constant definition for initialSize
  a type definition for hashTable
  a function definition for hash
  a function definition for reallocate
  a function definition for create
  a function definition for insert
  a function definition for search
  a function definition for delete
end namespace
```

然后你意识到，尽管 initialSize、hashTable、hash 和 reallocate 是解决方案的重要组成部分，但你不希望程序的其他部分使用它们。你希望程序的其余部分只使用原始接口，而不依赖于这种特定实现。这也是一个很好的冲动；将 dictionary 变为抽象数据类型（implementation concealed 的数据类型）有助于使该部分程序更具可重用性和可维护性。但这里的重点不在于抽象数据类型，而在于信息隐藏。许多程序员从痛苦的经验中学到，最好保持作用域较小。出于某种原因，你可能会发现命名空间中的某些定义不需要对外部可见。在此示例中，程序的其他部分不应访问 dictionary.initialSize 等实现细节。

为了迎合程序员隐藏信息的愿望，大多数命名空间构造都有某种方法来允许命名空间的一部分保持私有。似乎有两种一般方法。一种是让命名空间定义每个定义的可见性，如下所示：

```
namespace dictionary contains
  private:
    a constant definition for initialSize
    a type definition for hashTable
    a function definition for hash
    a function definition for reallocate
  public:
    a function definition for create
    a function definition for insert
    a function definition for search
    a function definition for delete
end namespace
```

这是 C++ 类采用的方法。另一种方法是为命名空间的预期接口提供单独的定义。正如示例所示，这更啰嗦，但也更灵活。（请注意，接口中的定义给出了名称及其类型，但不提供更多定义内容——例如，不提供函数的函数体。你将在下面关于单独编译的讨论中看到更多内容。）

```
interface dictionary contains
  a function type definition for create
  a function type definition for insert
  a function type definition for search
  a function type definition for delete
end interface
```

```
namespace myDictionary implements dictionary contains
  a constant definition for initialSize
  a type definition for hashTable
  a function definition for hash
  a function definition for reallocate
  a function definition for create
  a function definition for insert
  a function definition for search
  a function definition for delete
end namespace
```

这是 ML 结构采用的方法。（在 ML 中，接口定义称为签名。）这也是 Modula-3 采用的方法。其他一些语言，包括 Ada 和 Java，将两种方法结合起来。²

## 10.5 带原始命名空间的作用域

以下是 ML 中不应做的事情：

```
- val int = 3;
val int = 3 ; int
```

正如本示例所示，拥有一个名为 int 的变量是完全合法的。ML 不会因此混淆，也不会以某种方式丢失其将 int 作为原始类型的定义。我们甚至可以写

```
- fun f int = int * int;
val f = fn : int -> int
- f 3;
val it = 9 : int
```

通常，ML 中的短语 int * int 将是一个类型（int 值对的类型）。但 ML 的语法将类型和表达式牢牢分开。ML 的语法在特殊位置（例如类型注解中的冒号之后）指定类型，因此 ML 语言系统始终知道它是在查找类型还是其他东西。我们甚至可以将前面的示例重写为：

```
fun f(int : int) = (int : int) * (int : int);
```

2. 带标签命名空间通常是现代编程语言中最难理解和正确使用的部分之一。许多语言有几种不同类型的带标签命名空间，它们相互交互。例如，Java 类是一种带标签命名空间。它们可以实现接口（另一种带标签命名空间）；它们包含在 Java 包中（另一种带标签命名空间）；它们可以嵌套；它们可以是子类。所有这些都导致比“公共”和“私有”多得多的可见性级别，并让各级经验的程序员感到困惑。

