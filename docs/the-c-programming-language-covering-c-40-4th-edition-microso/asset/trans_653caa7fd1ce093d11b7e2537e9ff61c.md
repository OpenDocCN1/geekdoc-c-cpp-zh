

析构函数执行期间发生的异常值得特别提及。如果在析构函数执行期间发生异常且该异常未被捕获，则该析构函数的执行被终止，并调用基类（如果有）的析构函数。如果没有基类（如 object 类型的情况）或没有基类析构函数，则该异常被丢弃。

> > **CHRISTIAN NAGEL** C# 编译器从析构函数创建终结器。在终结器中，添加了一个 try-finally 块，其中在 finally 块中调用基类的终结器。

### 16.4 常见异常类

以下异常由某些 C# 操作抛出。

| 异常 | 描述 |
| :--- | :--- |
| System.ArithmeticException | 算术运算期间发生的异常的基类，例如 System.DivideByZeroException 和 System.OverflowException。 |
| System.ArrayTypeMismatchException | 当向数组存储失败，因为存储元素的实际类型与数组的实际类型不兼容时抛出。 |
| System.DivideByZeroException | 当尝试将整数值除以零时抛出。 |
| System.IndexOutOfRangeException | 当尝试通过小于零或超出数组边界的索引对数组进行索引时抛出。 |
| System.InvalidCastException | 当从基类型或接口到派生类型的显式转换在运行时失败时抛出。 |
| System.NullReferenceException | 当以导致需要引用对象的方式使用 null 引用时抛出。 |
| System.OutOfMemoryException | 当尝试分配内存（通过 new）失败时抛出。 |
| System.OverflowException | 当在 checked 上下文中算术运算溢出时抛出。 |
| System.StackOverflowException | 当执行堆栈因太多待处理的方法调用而耗尽时抛出；通常指示非常深或无界的递归。 |
| System.TypeInitializationException | 当静态构造函数抛出异常且不存在 catch 子句来捕获它时抛出。 |

> **JON SKEET** 此表并未列出最常遇到的异常，而是列出了作为 C# 操作结果，在执行环境中可能自然发生的异常。您应当非常罕见（如果有的话）自行显式抛出这些异常。相比之下，更常遇到的异常（如 System.ArgumentException 及其子类）未在此处列出——它们由更高级别的代码抛出，无论是系统库还是应用程序代码。

> **ERIC LIPPERT** 我将异常分类为致命异常、愚蠢异常、烦人异常和外源异常。
> 
> 致命异常你既不抛出也不捕获；它们包括内存不足、线程中止等等。你并未导致问题，也无法修复它；异常只是通知你世界即将终结的机制。
> 
> 愚蠢异常是可避免的，因此仅由有缺陷的程序抛出；它们包括空引用、无效参数等等。永远不要捕获它们；捕获愚蠢异常就是掩盖某人的缺陷。相反，修复缺陷。
> 
> 烦人异常是你必须处理的异常，因为 API 设计为通过异常来传达事实。例如，框架的早期版本缺少“此字符串是否为合法 GUID？”方法；要回答这个问题，你可能尝试调用 GUID 构造函数并捕获烦人异常以查看其是否成功或失败。尽量不要编写抛出烦人异常的代码。
> 
> 外源异常是你必须捕获的异常，因为它们指示现实世界中出乎意料的事实：CD 已从驱动器中移除，网络路由器已被拔掉，等等。

## 17. 特性

C# 语言的大部分内容使程序员能够指定关于程序中定义的实体的声明性信息。例如，类中方法的可访问性是通过使用 `method-modifiers public`、`protected`、`internal` 和 `private` 来修饰它来指定的。

C# 使程序员能够发明新的声明性信息类型，称为 *特性*。程序员随后可以将特性附加到各种程序实体上，并在运行时环境中检索特性信息。例如，框架可能会定义一个 `HelpAttribute` 特性，该特性可以放置在某些程序元素（如类和方法）上，以提供从这些程序元素到其文档的映射。

> **JESSE LIBERTY** 特性的一种常见且强大的用法贯穿于 Silverlight 和 WPF，其中特性用于指示与类关联的可用视图状态。
> 
> 同样，测试库使用特性来区分测试方法和支持方法。Web 服务使用特性来指定哪些方法向客户端公开。

特性通过声明特性类（§17.1）来定义，这些类可能具有位置参数和命名参数（§17.1.2）。特性使用特性规范（§17.2）附加到 C# 程序的实体上，并可以在运行时作为特性实例检索（§17.3）。

> **ERIC LIPPERT** 尝试仅使用特性来谈论 *类型本身*，而不是表示该类型的 *语义* 的细节。例如，假设你有一个带有 `Author` 属性的 `Book` 类。这是类的语义的一部分：该类表示书籍，而书籍有作者。如果你在类 `Book` 上放置一个 `AuthorAttribute`，那并不表示书的作者，而是表示 *类* 的作者。类 `Television` 可能具有一个 `Obsolete` 属性，用于指示特定型号是否已停产。如果你在类上放置一个 `ObsoleteAttribute`，这意味着 *类本身* 已过时，而不是表示它代表一个过时的产品。

### 17.1 特性类

直接或间接派生自抽象类 System.Attribute 的类是特性类。特性类的声明定义了一种可以放置在声明上的新类型特性。按照惯例，特性类的名称带有 Attribute 后缀。特性的使用可以包含或省略此后缀。

### 17.1.1 特性用法

特性 AttributeUsage（§17.4.1）用于描述特性类可以如何使用。

AttributeUsage 具有一个位置参数（§17.1.2），使特性类能够指定其可以用于的声明类型。示例

```
using System;

[AttributeUsage(AttributeTargets.Class | AttributeTargets.Interface)]
public class SimpleAttribute: Attribute
{
    ...
}
```

定义了一个名为 SimpleAttribute 的特性类，该类只能放置在类声明和接口声明上。示例

```
[Simple] class Class1 (...)
[Simple] interface Interface1 (...)
```

展示了 Simple 特性的几种用法。虽然此特性定义时名为 SimpleAttribute，但在使用此特性时，可以省略 Attribute 后缀，从而得到短名称 Simple。因此，上面的示例在语义上等同于以下内容：

```
[SimpleAttribute] class Class1 (...)
[SimpleAttribute] interface Interface1 (...)
```

AttributeUsage 具有一个名为 AllowMultiple 的命名参数（§17.1.2），该参数指示特性是否可以针对给定实体指定多次。如果特性类的 AllowMultiple 为 true，则该特性类是多用途特性类，可以在实体上指定多次。如果特性类的 AllowMultiple 为 false 或未指定，则该特性类是单用途特性类，在实体上最多只能指定一次。

```
using System;

[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public class AuthorAttribute: Attribute
{
    private string name;
    public AuthorAttribute(string name) {
        this.name = name;
    }
    public string Name {
        get { return name; }
    }
}
```

定义了一个名为 AuthorAttribute 的多用途特性类。示例

```
[Author("Brian Kernighan"), Author("Dennis Ritchie")]
class Class1
{
    ...
}
```

展示了带有两个 Author 特性用法的类声明。

> > **CHRIS SELLS** 对于那些阅读此示例却不知道 Brian Kernighan 或 Dennis Ritchie 是谁的人：真丢脸！他们是真正的软件传奇。

> > **JON SKEET** 虽然我同意 Chris 的观点，但我当然希望上述两位可敬的先生永远不会编写一个名为 Class1 的类。

AttributeUsage 具有另一个名为 Inherited 的命名参数，该参数指示当特性指定在基类上时，是否也被从该基类派生的类继承。如果特性类的 Inherited 为 true，则该特性被继承。如果特性类的 Inherited 为 false，则该特性不被继承。如果未指定，其默认值为 true。

未附加 AttributeUsage 特性的特性类 X，如下所示：

```
using System;

class X: Attribute {...}
```

