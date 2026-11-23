

## 密封类和方法

C# 允许将类和方法声明为密封。对于类，这意味着你不能从该类继承。对于方法，这意味着你不能重写该方法。

```
sealed class FinalClass
{
    // etc
}
class DerivedClass: FinalClass    // wrong. Will give compilation error
{
}
```

你最可能将类或方法标记为密封的情况是，当该类或方法是你正在编写的库、类或其他类内部运行的一部分时，这样可以确保任何试图重写其部分功能的行为都会导致代码不稳定。你也可能出于商业原因将类或方法标记为密封，以防止第三方以违反许可协议的方式扩展你的类。但是，一般来说，你应该谨慎地将类或方法标记为密封，因为这样做会严重限制其使用方式。即使你认为从某个类继承或重写其特定成员没有用，将来仍有可能有人会遇到你未曾预料到的、在这种情况下这样做很有用的场景。.NET 基类库经常使用密封类，使这些类对可能希望从中派生自己的类的第三方开发者不可访问。例如，string 是一个密封类。

将方法声明为密封的目的与类类似：

```
class MyClass : MyClassBase
{
    public sealed override void FinalMethod()
    {
        // etc.
    }
}
class DerivedClass : MyClass
{
    public override void FinalMethod()    // wrong. Will give compilation error
    {
    }
}
```

若要在方法或属性上使用 `sealed` 关键字，它必须先从基类重写。如果你不希望基类中的方法或属性被重写，那么请不要将其标记为 `virtual`。

## 派生类的构造函数

第 3 章讨论了如何将构造函数应用于单个类。当你开始为层次结构中的类定义自己的构造函数时，会出现一个有趣的问题，这些类继承自可能也有自定义构造函数的其他类。

假设你没有为任何类定义显式构造函数。这意味着编译器为所有类提供默认的无参数构造函数。当这种情况发生时，幕后实际上发生了很多事情，但编译器能够安排使得在整个类层次结构中一切运行良好，并且每个类中的每个字段都初始化为其默认值。但是，当你添加自己的构造函数时，你需要仔细考虑构造函数。这会影响整个派生类层次结构，你必须确保自己不会无意中做任何阻止层次结构中构造顺利进行的事情。

你可能会想，派生类为什么会有特殊问题。原因是，当你创建派生类的实例时，实际上有不止一个构造函数在起作用。你实例化的类的构造函数本身不足以初始化该类——基类的构造函数也必须被调用。这就是为什么我们一直在谈论层次结构中的构造过程。

为了了解为什么必须调用基类构造函数，你将基于一家名为 MortimerPhones 的手机公司开发一个示例。该示例包含一个抽象基类 GenericCustomer，表示任何客户。还有一个（非抽象）类 Nevermore60Customer，表示处于名为 Nevermore60 的特定费率下的任何客户。所有客户都有一个姓名，由一个私有字段表示。在 Nevermore60 费率下，客户通话时间的前几分钟按更高费率收费，因此需要字段 highCostMinutesUsed，用于详细说明每个客户已使用了多少分钟的高成本通话时间。类定义如下：

```
abstract class GenericCustomer
{
    private string name;
    // lots of other methods etc.
}
class Nevermore60Customer: GenericCustomer
{
    private uint highCostMinutesUsed;
    // other methods etc.
}
```

代码片段 MortimerPhones.cs

我们不必担心这些类中可能实现了哪些其他方法，因为我们在这里只关注构造过程。如果你下载本章的示例代码，会发现类定义中仅包含构造函数。

看看当你使用 `new` 运算符实例化 Nevermore60Customer 时会发生什么：

```
GenericCustomer customer = new Nevermore60Customer();
```

显然，在实例化 customer 时，成员字段 name 和 highCostMinutesUsed 都必须初始化。如果你不提供自己的构造函数，而只是依赖默认构造函数，那么你会期望 name 初始化为 null 引用，highCostMinutesUsed 初始化为零。让我们更详细地看看这是如何实际发生的。

highCostMinutesUsed 字段没有问题：编译器提供的默认 Nevermore60Customer 构造函数会将此字段初始化为零。

那 name 呢？查看类定义，很明显 Nevermore60Customer 构造函数无法初始化此值。该字段声明为 private，这意味着派生类无法访问它。因此，默认的 Nevermore60Customer 构造函数根本不知道该字段的存在。唯一知道这一点的代码项是 GenericCustomer 的其他成员。这意味着，如果要初始化 name，必须由 GenericCustomer 中的某个构造函数来完成。无论你的类层次结构有多大，同样的推理都适用于一直到最终基类 System.Object。

现在你已经了解了相关问题，可以看看每次实例化派生类时实际发生的情况。假设始终使用默认构造函数，编译器首先获取它正在尝试实例化的类的构造函数，在此例中为 Nevermore60Customer。默认的 Nevermore60Customer 构造函数首先要做的是尝试运行直接基类 GenericCustomer 的默认构造函数。GenericCustomer 构造函数尝试运行其直接基类 System.Object 的构造函数。System.Object 没有基类，因此其构造函数直接返回。然后 System.Object 的构造函数执行，初始化需要初始化的任何字段，之后将控制权返回给 GenericCustomer 构造函数。该构造函数随后执行，将 highCostMinutesUsed 初始化为零，然后退出。此时，Nevermore60Customer 实例已成功构造和初始化。

这一切的净结果是，构造函数按 `System.Object` 优先的顺序被调用，然后沿着层次结构向下，直到编译器到达正在实例化的类。还要注意，在此过程中，每个构造函数处理其自身类中字段的初始化。这通常是应该工作的方式，当你开始添加自己的构造函数时，应尽量遵循这一原则。

请注意发生此过程的顺序。总是先调用基类构造函数。这意味着，派生类的构造函数调用其可访问的任何基类方法、属性和其他成员都不会出现问题，因为它可以确信基类已经构造完成且其字段已初始化。这也意味着，如果派生类不喜欢基类的初始化方式，只要它有权访问，就可以更改数据的初始值。但是，良好的编程实践几乎总是意味着，如果可能，你会尝试防止这种情况发生，并信任基类构造函数来处理其自身字段。

既然你知道构造过程的工作原理，就可以开始通过添加自己的构造函数来对其进行调整了。

## 在层次结构中添加构造函数

我们先从最简单的情况开始，看看如果你只是用另一个不带参数的构造函数替换层次结构中某个位置的默认构造函数会发生什么。假设你决定将每个人的姓名最初设置为字符串 `"<no name>"`，而不是 null 引用。你将像这样修改 `GenericCustomer` 中的代码：

```csharp
public abstract class GenericCustomer
{
    private string name;
    public GenericCustomer()
    {
        // base() // We could omit this line without affecting the compiled code.
        name = "<no name>";
    }
}
```

添加这段代码将工作正常。`Nevermore60Customer` 仍然拥有其默认构造函数，因此前面描述的事件序列将像以前一样进行，只是编译器将使用 `GenericCustomer` 构造函数而不是生成一个默认构造函数，因此 name 字段将始终按要求初始化为 `"<no name>"`。

请注意，在你的构造函数中，你在 `GenericCustomer` 构造函数执行之前添加了对基类构造函数的调用，使用的语法类似于我们之前讨论如何让不同重载的构造函数相互调用时所用的语法。唯一的区别是，这次你使用 `base` 关键字而不是 `this` 来指示这是对基类构造函数而不是当前类构造函数的调用。`base` 关键字后的括号中没有参数——这一点很重要，因为这意味着你没有向基类构造函数传递任何参数，因此编译器将不得不查找一个无参数构造函数来调用。这一切的结果是，编译器将注入代码来调用 `System.Object` 构造函数，就像默认情况下发生的情况一样。

事实上，你可以省略那行代码，改为编写以下内容（就像本章迄今为止大多数构造函数所做的那样）：

```csharp
public GenericCustomer()
{
    name = "<no name>";
}
```

如果编译器在开花括号之前看不到对另一个构造函数的引用，它会假设你打算调用基类构造函数；这与默认构造函数的工作方式一致。

`base` 和 `this` 关键字是调用另一个构造函数的那一行中允许的唯一关键字。任何其他内容都会导致编译错误。还要注意，只能指定一个其他构造函数。

