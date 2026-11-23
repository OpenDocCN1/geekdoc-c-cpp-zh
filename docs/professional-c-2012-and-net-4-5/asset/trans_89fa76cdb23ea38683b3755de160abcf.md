

首先，从 MyDerived 到 MyBase，总是可以（假设构造函数可用）这样写：

```
MyDerived derivedObject = new MyDerived();
MyBase baseCopy = derivedObject;
```

在这里，你正在从 MyDerived 隐式转换为 MyBase。之所以可行，是因为有一条规则：任何类型为 MyBase 的引用都允许指向 MyBase 类的对象或任何从 MyBase 派生的对象。在面向对象编程中，派生类的实例在某种意义上就是基类的实例，外加一些额外内容。基类中定义的所有函数和字段在派生类中也都有定义。

或者，你也可以这样写：

```
MyBase derivedObject = new MyDerived();
MyBase baseObject = new MyBase();
MyDerived derivedCopy = (MyDerived) derivedObject; // OK
MyDerived derivedCopy2 = (MyDerived) baseObject; // Throws exception
```

这段代码完全是合法的 C#（从语法角度来说），并演示了从基类到派生类的转换。然而，最后一条语句在执行时会抛出异常。当你执行转换时，会检查被引用的对象。由于基类引用原则上可以指向派生类实例，因此该对象可能实际上是你试图转换到的那个派生类的实例。如果是这种情况，转换将成功，派生引用会被设置为指向该对象。然而，如果相关对象不是该派生类（或其任何派生类）的实例，转换将失败并抛出异常。

请注意，编译器提供的用于在基类和派生类之间转换的转换，实际上并不会对相关对象执行任何数据转换。它们所做的只是：如果该转换是合法的，就将新引用设置为指向该对象。从这个意义上说，这些转换在本质上与你通常自己定义的转换大不相同。例如，在前面的 SimpleCurrency 示例中，你定义了在 Currency 结构体和 float 之间转换的转换。在 float 到 Currency 的转换中，你实际上实例化了一个新的 Currency 结构体，并用所需值对其进行了初始化。基类和派生类之间的预定义转换并不这样做。如果你想将 MyBase 实例转换为基于 MyBase 实例内容的真正的 MyDerived 对象，则无法使用转换语法来完成此操作。最合理的选择通常是定义一个以基类实例作为参数的派生类构造函数，并让该构造函数执行相关的初始化：

```
class DerivedClass: BaseClass
{
    public DerivedClass(BaseClass rhs)
    {
        // Initialize object from the Base instance
    }
    // etc.
}
```

## 装箱和拆箱转换

前面的讨论集中在基类和派生类之间的转换上，其中双方都是引用类型。类似的原则也适用于值类型的转换，但在这种情况下，无法简单地复制引用——必须发生一些数据复制。

当然，无法从结构体或原始值类型派生。基结构体和派生结构体之间的转换，总是意味着在原始类型或结构体与 System.Object 之间进行转换。（理论上，可以在结构体和 System.ValueType 之间转换，尽管很难看出你为什么要这样做。）

从任何结构体（或原始类型）到 object 的转换始终可作为隐式转换使用——因为这是从派生类型到基类型的转换——它就是熟悉的装箱过程。例如，使用 Currency 结构体：

```
Currency balance = new Currency(40, 0);
object baseCopy = balance;
```

执行此隐式转换时，`balance` 的内容会被复制到堆上的装箱对象中，并且 `baseObj` 对象引用会被设置为指向该对象。幕后实际发生的情况是：当你最初定义 `Currency` 结构体时，.NET Framework 隐式提供了另一个（隐藏的）类，即装箱的 `Currency` 类，它包含与 `Currency` 结构体完全相同的字段，但是是引用类型，存储在堆上。每当你定义值类型（无论是结构体还是枚举）时都会发生这种情况，并且存在与所有原始值类型（如 `int`、`double`、`uint` 等）对应的类似装箱引用类型。在源代码中无法（也没有必要）直接以编程方式访问这些装箱类中的任何一个，但每当值类型被转换为 `object` 时，它们就是在幕后工作的对象。当你从 `Currency` 结构体转换为 `Currency` 对象引用时，会使用 `Currency` 结构体中的所有数据初始化一个装箱实例。在前面的代码中，`baseCopy` 引用的就是这个 `baseObj` Currency 实例。通过这种方式，从这个基类型进行的转换在语法上可以像值类型一样，也像引用类型一样工作。

反向转换称为拆箱。与在基引用类型和派生引用类型之间转换类似，这是一个显式转换，因为如果被转换的对象不是正确类型，将抛出异常：

```
object derivedObj = new Currency(40.0);
object baseObj = new object();
Currency derivedCopy1 = (Currency)derivedObj; // OK
Currency derivedCopy2 = (Currency)baseObj;    // Exception throw
```

这段代码的工作方式与前面为引用类型展示的代码类似。将 `derivedObj` 转换为 `Currency` 可以正常工作，因为 `derivedObj` 实际上引用的是一个装箱的 `Currency` 实例——转换是通过将装箱 `Currency` 对象中的字段复制到新的 `Currency` 结构体中来执行的。第二个转换失败是因为 `baseObj` 不引用装箱的 `Currency` 对象。

使用装箱和拆箱时，重要的是要理解这两个过程实际上都会将数据复制到新的装箱或拆箱对象中。因此，例如，对装箱对象的操作不会影响原始值类型的内容。

## 多重转换

在定义转换时，需要注意的一点是：如果 C# 编译器遇到没有可用直接转换来执行请求转换的情况，它会尝试寻找组合转换的方式来完成转换。例如，使用 `Currency` 结构体，假设编译器遇到如下几行代码：

```
Currency balance = new Currency(10, 50);
long amount = (long)balance;
double amount = balance;
```

你首先初始化一个 `Currency` 实例，然后尝试将其转换为 `long`。问题是你没有初始化转换来执行此操作。然而，这段代码仍然可以成功编译。会发生的是，编译器会意识到你已经定义了从 `Currency` 到 `float` 的隐式转换，并且编译器已经知道如何将 `float` 显式转换为 `long`。因此，它会将该行代码编译为 IL，先将 `balance` 转换为 `float`，然后将该结果转换为 `long`。当你将 `balance` 转换为 `double` 时，也会发生同样的情况。然而，当你将 `balance` 转换为 `double` 时，由于从 `float` 到 `double` 的转换以及从 `Currency` 到 `float` 的预定义转换都是隐式的，你可以在代码中将此转换写为隐式转换。如果你愿意，也可以显式指定转换路径：

```
Currency balance = new Currency(10, 50);
long amount = (long)(float)balance;
double amount = (double)(float)balance;
```

然而，在大多数情况下，这会被视为不必要地使你的代码复杂化。相比之下，下面的代码会产生编译错误：

```
Currency balance = new Currency(10, 50);
long amount = balance;
```

原因是编译器能找到的最佳匹配转换仍然是先转换为 float，再转换为 long。不过，从 float 到 long 的转换需要显式指定。

这本身不应该给你带来太多麻烦。毕竟，这些规则相当直观，旨在防止在开发者不知情的情况下发生任何数据丢失。然而，问题在于，如果你在定义转换时不够小心，编译器可能会选择一条导致意外结果的路径。例如，假设编写 Currency 结构体的小组中的其他人认为，将包含金额总分数的 uint 转换为 Currency 会很有用（是分而不是美元，因为想法是不丢失美元的小数部分）。因此，可能会编写这个转换来尝试实现这一点：

```csharp
public static implicit operator Currency (uint value)
{
    return new Currency(value/100u, (ushort)(value%100u));
} // Do not do this!
```

请注意代码中第一个 100 后面的 u，以确保 value/100u 被解释为 uint。如果你写成 value/100，编译器会将其解释为 int，而不是 uint。

代码中明确标注了“不要这样做！”的注释，原因如下：下面的代码片段只是将包含 350 的 uint 转换为 Currency，然后再转换回来；但你认为执行此操作后 bal2 会包含什么？

```csharp
uint bal = 350;
Currency balance = bal;
uint bal2 = (uint)balance;
```

答案不是 350，而是 3。而且，这一切都符合逻辑。你将 350 隐式转换为 Currency，得到 balance.Dollars = 3，balance.Cents = 50。然后编译器按常规方式计算转换回去的最佳路径。Balance 最终被隐式转换为 float（值为 3.5），然后显式转换为值为 3 的 uint。

当然，还有其他情况，转换为另一种数据类型再转换回来会导致数据丢失。例如，将包含 5.8 的 float 转换为 int，再转换回 float，会丢失小数部分，结果为 5，但在原则上，丢失数字的小数部分与将整数除以大于 100 的数之间存在细微差别。Currency 突然变成了一个相当危险的类，会对整数做奇怪的事情！

问题在于，你的转换对整数的解释存在冲突。Currency 与 float 之间的转换将整数值 1 解释为对应一美元，但最新的 uint 到 Currency 转换将此值解释为一分。这是设计非常糟糕的示例。如果你希望自己的类易于使用，应该确保所有转换的行为相互兼容，即它们直觉上给出相同的结果。在这种情况下，解决方案显然是重写 uint 到 Currency 转换，使其将整数值 1 解释为一美元：

```csharp
public static implicit operator Currency (uint value)
{
    return new Currency(value, 0);
}
```

顺便说一句，你可能会想知道这个新转换是否真的有必要。答案是它可能很有用。没有这个转换，编译器执行 uint 到 Currency 转换的唯一方式是通过 float。在这种情况下，直接转换效率高得多，因此拥有这个额外的转换可以带来性能优势，不过你需要确保它与通过 float 的结果相同，而你现在已经做到了。在其他情况下，你可能还会发现，为不同的预定义数据类型单独定义转换可以使更多转换成为隐式而非显式，尽管在这里不是这种情况。

检查你的转换是否兼容的一个好方法是问：无论转换采取哪条路径，转换结果是否相同（除了 float 到 int 转换等可能的精度损失之外）。Currency 类提供了一个很好的示例。考虑这段代码：

```csharp
Currency balance = new Currency(50, 35);
ulong bal = (ulong) balance;
```

