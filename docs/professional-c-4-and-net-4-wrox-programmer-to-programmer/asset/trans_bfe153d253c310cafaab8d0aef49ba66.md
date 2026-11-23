

请注意，编译器提供的用于在基类和派生类之间转换的强制转换，实际上并不会对相关对象执行任何数据转换。它们所做的只是，如果该转换是合法的，就将新引用指向该对象。从这个意义上说，这些强制转换在本质上与你通常自己定义的强制转换非常不同。例如，在前面的 SimpleCurrency 示例中，你定义了在 Currency 结构体和 float 之间转换的强制转换。在 float 到 Currency 的强制转换中，你实际上实例化了一个新的 Currency 结构体，并用所需值对其进行了初始化。基类和派生类之间的预定义强制转换并不这样做。如果你确实想要将 myBase 实例转换为一个基于 myBase 实例内容的真实 myDerived 对象，你将无法使用强制转换语法来完成此操作。最合理的选择通常是定义一个以基类实例作为参数的派生类构造函数，并让该构造函数执行相关的初始化：

```csharp
class DerivedClass: BaseClass
{
    public DerivedClass(BaseClass rhs)
    {
        // initialize object from the base instance
    }
    // etc.
}
```

## 装箱和拆箱转换

前面的讨论集中在基类和派生类之间的转换上，其中两个参与者都是引用类型。在转换值类型时，类似的原则也适用，但在这种情况下，无法简单地复制引用——必须进行一些数据复制。

当然，无法从结构体或原始值类型派生。基结构体和派生结构体之间的转换，总是意味着在原始类型或结构体与 System.Object 之间进行转换。（理论上，可以在结构体和 System.ValueType 之间进行转换，不过很难看出你为什么想要这样做。）

从任何结构体（或原始类型）到 object 的转换，始终可作为隐式转换使用——因为这是从派生类型到基类型的转换——它只是熟悉的装箱过程。例如，对于 Currency 结构体：

```csharp
Currency balance = new Currency(40, 0);
object baseCopy = balance;
```

执行此隐式转换时，balance 的内容会被复制到堆上的装箱对象中，而这个隐式副本就是被赋给该对象的内容。幕后实际发生的情况是这样的：当 baseCopy 对象引用被设置为该对象时，.NET Framework 隐式提供了另一个（隐藏的）类，该类最初派生自 Currency 结构体，具有与 Currency 结构体相同的字段，但它是一个引用类型——一个装箱的 Currency 类。每当你定义一个值类型时（无论是结构体还是枚举），都会发生这种情况，并且存在与所有原始值类型（如 int、double、uint 等）对应的类似装箱引用类型。在源代码中无法（也没有必要）直接以编程方式访问这些装箱类中的任何一个，但每当值类型被转换为 object 时，它们就是在幕后工作的对象。当你将 Currency 隐式转换为 object 时，会实例化并初始化一个装箱的 Currency 实例，使用 Currency 结构体中的所有数据。在前面的代码中，这就是 baseCopy 将引用的装箱 Currency 实例。通过这种方式，从派生类型到基类型的转换在语法上可以对值类型和引用类型以相同的方式工作。

反向转换称为拆箱。就像在基引用类型和派生引用类型之间转换一样，这是一个显式转换，因为如果被转换的对象不是正确的类型，将会抛出异常：

```csharp
object derivedObject = new Currency(40, 0);
object baseObject = new object();
Currency derivedCopy1 = (Currency)derivedObject; // OK
Currency derivedCopy2 = (Currency)baseObject; // Exception thrown
```

这段代码的工作方式与前面为引用类型展示的代码类似。将 derivedObject 转换为 Currency 可以正常工作，因为 derivedObject 实际上引用的是一个装箱的 Currency 实例——转换将通过将装箱对象中的字段复制到新的 Currency 结构体中来执行。第二个转换失败是因为 baseObject 不引用装箱的 Currency 对象。

使用装箱和拆箱时，重要的是要理解这两个过程实际上都会将数据复制到新的装箱或拆箱对象中。因此，例如，对装箱对象的操作不会影响原始值类型的内容。

## 多重转换

需要注意的一点是，如果 C# 编译器遇到没有可用直接转换来执行请求转换的情况，它会尝试寻找组合转换的方式来完成转换。例如，对于 Currency 结构体，假设编译器遇到如下几行代码：

```csharp
Currency balance = new Currency(10, 50);
long amount = (long)balance;
double amountD = balance;
```

你首先初始化一个 Currency 实例，然后尝试将其转换为 long。问题是你没有定义执行此操作的转换。然而，这段代码仍然可以成功编译。会发生的是，编译器会意识到你已经定义了从 Currency 到 float 的隐式转换，并且编译器已经知道如何将 float 显式转换为 long。因此，它会将该行代码编译为 IL 代码，先将 balance 转换为 float，然后将该结果转换为 long。在代码的最后一行也会发生同样的情况，即当你将 balance 转换为 double 时。但是，因为从 Currency 到 float 的转换以及从 float 到 double 的预定义转换都是隐式的，你可以在代码中将此转换写为隐式转换。如果你愿意，也可以显式指定转换路径：

```csharp
Currency balance = new Currency(10, 50);
long amount = (long)(float)balance;
double amountD = (double)(float)balance;
```

但是，在大多数情况下，这会被视为不必要地使你的代码复杂化。相比之下，以下代码会产生编译错误：

```csharp
Currency balance = new Currency(10, 50);
long amount = balance;
```

原因是编译器能找到的最佳匹配转换仍然是先转换为 float，再转换为 long。不过，从 float 到 long 的转换需要显式指定。

这些本身不应该给你带来太多麻烦。毕竟，这些规则相当直观，旨在防止在开发者不知情的情况下发生任何数据丢失。然而，问题是，如果你在定义转换时不够小心，编译器可能会找出一条导致意外结果的路径。例如，假设编写 Currency 结构体的小组中的其他人认为，能够将包含金额总分数的 uint 转换为 Currency 会很有用（是分，而不是美元，因为想法是不丢失美元的小数部分）。因此，这个转换可能会被编写为试图实现这一点：

```csharp
public static implicit operator Currency(uint value)
{
    return new Currency(value/100u, (ushort)(value%100));
    // Do not do this!
}
```

注意代码中第一个 100 后面的 u，以确保 value/100u 被解释为 uint。如果你写了 value/100，编译器会将其解释为 int，而不是 uint。

代码中的注释“do not do this”已被明确注释，原因如下。请看下面的代码片段：它所做的只是将包含 350 的 uint 转换为 Currency，然后再转换回来。你认为执行此操作后 bal2 会包含什么？

```csharp
uint bal = 350;
Currency balance = bal;
uint bal2 = (uint)balance;
```

答案不是 350，而是 301！而且，这一切都符合逻辑。你将 350 隐式转换为 Currency，得到 balance.Dollars = 3，balance.Cents = 50。然后编译器按常规找出转换回去的最佳路径。balance 最终会被隐式转换为 float（值为 3.5），然后显式转换为值为 3 的 uint。

当然，还有其他情况，转换为另一种数据类型再转换回来会导致数据丢失。例如，将包含 5.8 的 float 转换为 int，再转换回 float，会丢失小数部分，结果为 5，但在原则上，丢失数字的小数部分与将整数除以 100 多之间存在细微差别。Currency 突然变成了一个相当危险的类，会对整数做奇怪的事情！

问题在于你的转换对整数的解释存在冲突。Currency 与 float 之间的转换将整数值 1 解释为对应一美元，但最新的 uint 到 Currency 转换将此值解释为一分。这是设计非常糟糕的一个例子。如果你希望你的类易于使用，你应该确保所有转换的行为相互兼容，即它们直观地给出相同的结果。在这种情况下，解决方案显然是重写 uint 到 Currency 的转换，使其将整数值 1 解释为一美元：

```csharp
public static implicit operator Currency(uint value)
{
    return new Currency(value, 0);
}
```

顺便说一句，你可能会想知道这个新转换是否真的有必要。答案是它可能有用。没有这个转换，编译器执行 uint 到 Currency 转换的唯一方式将是通过 float。在这种情况下，直接转换要高效得多，因此拥有这个额外的转换提供了性能优势，不过你需要确保它与通过 float 的结果相同，而你现在已经做到了。在其他情况下，你可能还会发现，为不同的预定义数据类型单独定义转换可以使更多转换成为隐式而非显式，尽管在这里不是这种情况。

检查你的转换是否兼容的一个好方法是，询问无论转换采取哪条路径，转换是否会给出相同的结果（除了可能的精度损失，如 float 到 int 转换）。Currency 类提供了一个很好的示例。请看这段代码：

```csharp
Currency balance = new Currency(50, 35);
uint bal = (uint)balance;
```

目前，编译器实现此转换只有一种方式：先将 Currency 隐式转换为 float，然后显式转换为 ulong。float 到 ulong 的转换需要显式转换，但这没关系，因为你在这里已经指定了一个。

然而，假设你随后添加了另一个转换，用于从 Currency 隐式转换为 uint。你实际上会通过修改 Currency 结构体来实现这一点，添加到 uint 和从 uint 的转换。此代码作为 SimpleCurrency2 示例提供：

```csharp
public static implicit operator Currency(uint value)
{
    return new Currency(value, 0);
}

public static implicit operator uint(Currency value)
{
    return value.Dollars;
}
```

现在编译器有了从 Currency 转换为 ulong 的另一条可能路径：先将 Currency 隐式转换为 uint，然后隐式转换为 ulong。它会选择这两条路径中的哪一条？C# 对编译器在存在多种可能性时的最佳路径有一些精确的规则。（这些规则在此处未详细说明

