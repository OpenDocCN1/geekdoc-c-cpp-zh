

对于每个这样的强制转换，您可以选择定义的位置——在类 C 的定义内或在类 D 的定义内，但不能在其他位置。C# 要求您将强制转换的定义放在源类（或结构体）或目标类（或结构体）中之一。这的一个副作用是，除非您有权编辑至少其中一个类的源代码，否则无法在两个类之间定义强制转换。这是合理的，因为它防止第三方向您的类中引入强制转换。

在其中一个类中定义强制转换后，您不能在另一个类中也定义相同的强制转换。显然，每个转换应该只有一个强制转换；否则，编译器将不知道使用哪一个。

## 基类和派生类之间的强制转换

要了解这些强制转换的工作原理，首先考虑源和目标都是引用类型的情况，并考虑两个类 MyBase 和 MyDerived，其中 MyDerived 直接或间接派生自 MyBase。

首先，从 MyDerived 到 MyBase，始终可以（假设构造函数可用）编写如下代码：

```
MyDerived derivedObject = new MyDerived();
MyBase baseCopy = derivedObject;
```

在这里，您正在从 MyDerived 隐式强制转换到 MyBase。之所以有效，是因为规则允许对类型 MyBase 的任何引用指向类 MyBase 或任何从 MyBase 派生的对象的实例。在面向对象编程中，派生类的实例在某种意义上是基类的实例，再加上一些额外内容。在基类上定义的所有函数和字段在派生类中也都定义了。

或者，您可以编写如下代码：

```
MyBase derivedObject = new MyDerived();
MyBase baseObject = new MyBase();
MyDerived derivedCopy = (MyDerived) derivedObject; // OK
MyDerived derivedCopy2 = (MyDerived) baseObject; // Throws exception
```

这段代码完全合法的 C#（从语法意义上说），并说明了从基类到派生类的强制转换。然而，最后一条语句在执行时会抛出异常。当您执行强制转换时，会检查被引用的对象。因为基类引用原则上可以指向派生类实例，所以该对象实际上可能是您尝试强制转换到的派生类的实例。如果是这种情况，强制转换将成功，派生引用将设置为指向该对象。然而，如果相关对象不是派生类（或任何从它派生的类）的实例，强制转换将失败。

请注意，编译器提供的用于在基类和派生类之间转换的强制转换，实际上不会对相关对象进行任何数据转换。它们所做的只是，如果该转换是合法的，就将新引用设置为指向该对象。从这个意义上说，这些强制转换与您通常自己定义的强制转换在性质上非常不同。例如，在前面的 castingSample 示例中，您定义了在货币结构体和 float 之间转换的强制转换。在 float 到 Currency 的强制转换中，您实际上实例化了一个新的 Currency 结构体，并用所需值对其进行了初始化。基类和派生类之间的预定义强制转换不会这样做。如果您想将 MyBase 实例转换为基于 MyBase 实例内容的真正 MyDerived 对象，则无法使用强制转换语法来完成此操作。

最合理的选择通常是定义一个派生类构造函数，该构造函数以基类实例作为参数，并让此构造函数执行相关的初始化：

```
class DerivedClass : BaseClass
{
    public DerivedClass(BaseClass base)
    {
        // Initialize object from the Base instance
    }
    // ...
}
```

## 装箱和拆箱强制转换

前面的讨论集中在基类和派生类之间的强制转换，其中两个参与者都是引用类型。在强制转换值类型时，也适用类似的原则，但在这种情况下，无法简单地复制引用——必须发生一些数据复制。

当然，无法从结构体或原始值类型派生。在基结构体和派生结构体之间强制转换，总是意味着在原始类型或结构体与 `System.Object` 之间进行强制转换。（理论上，可以在结构体和 `System.ValueType` 之间强制转换，但很难看出您为什么想这样做。）

从任何结构体（或原始类型）到 `object` 的强制转换始终可用作隐式强制转换——因为这是从派生类型到基类型的强制转换——这只是熟悉的装箱过程。例如，使用 `Currency` 结构体：

```
var balance = new Currency(40,0);
object baseCopy = balance;
```

执行此隐式强制转换时，`balance` 的内容会被复制到堆上的装箱对象中，并且 `baseCopy` 引用被设置为指向该对象。幕后实际发生的情况是：当您最初定义 `Currency` 结构体时，.NET Framework 隐式提供了另一个（隐藏的）类，即装箱的 `Currency` 类，它包含与 `Currency` 结构体相同的所有字段，但是是引用类型，存储在堆上。每当您定义值类型（无论是结构体还是枚举）时都会发生这种情况，并且存在与 `int`、`double` 等所有原始值类型对应的类似装箱引用类型。无法，也没有必要，直接以编程方式访问这些装箱类中的任何一个。当您将 `Currency` 隐式强制转换为 `object` 时，会实例化一个装箱的 `Currency` 实例并将其强制转换为 `object`。当您将 `Currency` 隐式强制转换为 `object` 时，会实例化一个装箱的 `Currency` 实例，并用 `Currency` 结构体的所有数据对其进行初始化。在前面的代码中，`baseCopy` 引用的正是这个装箱的 `Currency` 实例。通过这种方式，从派生类型到基类型的强制转换在语法上可以以与值类型作为引用类型的方式相同的方式工作。

反向强制转换称为拆箱。与在基引用类型和派生引用类型之间强制转换类似，这是一个显式强制转换，因为如果被强制转换的对象不是正确类型，则会抛出异常：

```
object derivedObject = new Currency(40,0);
object baseObject = new object();
Currency derivedCopy1 = (Currency)derivedObject; // OK
Currency derivedCopy2 = (Currency)baseObject; // Exception thrown
```

这段代码的工作方式与前面为引用类型展示的代码类似。将 `derivedObject` 强制转换为 `Currency` 可以正常工作，因为 `derivedObject` 实际上引用的是一个装箱的 `Currency` 实例——强制转换是通过将字段从装箱对象复制到新的 `Currency` 结构体来执行的。第二个强制转换失败，因为 `baseObject` 不引用装箱的 `Currency` 对象。

使用装箱和拆箱时，重要的是要理解这两个过程实际上都会将数据复制到新的装箱或拆箱对象中。因此，例如，对装箱对象的操作不会影响原始值类型的内容。

## 多重强制转换

在定义强制转换时，需要注意的一件事是，如果 C# 编译器遇到没有可用直接强制转换来执行请求转换的情况，它会尝试找到一种组合强制转换的方法来完成转换。例如，使用 `Currency` 结构体，假设编译器遇到如下几行代码：

```
var balance = new Currency(10,50);
long amount = (long)balance;
double amount2 = balance;
```

您首先初始化一个 Currency 实例，然后尝试将其转换为 long。问题是，您没有定义执行此操作的强制转换。然而，这段代码仍然可以成功编译。发生的情况如下：编译器意识到您已定义从 Currency 到 float 的隐式强制转换，并且编译器已经知道如何将 float 显式强制转换为 long。因此，它将该行代码编译为 IL 代码，先将 balance 转换为 float，然后将该结果转换为 long。代码的最后一行也会发生同样的情况，当您将 balance 转换为 double 时。但是，因为从 Currency 到 float 的强制转换和从 float 到 double 的预定义强制转换都是隐式的，您可以在代码中将此转换写为隐式强制转换。如果您愿意，也可以显式指定强制转换路径：

```
var balance = new Currency(10,50);
long amount = (long)(float)balance;
double amount2 = (double)(float)balance;
```

然而，在大多数情况下，这会被视为不必要地使您的代码复杂化。相比之下，以下代码会产生编译错误：

```
var balance = new Currency(10,50);
long amount = balance;
```

原因是编译器能找到的最佳匹配转换仍然是先转换为 float，然后再转换为 long。但是，从 float 到 long 的转换需要显式指定。

仅凭这些本身不应该给您带来太多麻烦。毕竟，规则相当直观，旨在防止在开发者不知情的情况下发生任何数据丢失。然而，问题是，如果您在定义强制转换时不够小心，编译器可能会选择一条导致意外结果的路径。例如，假设编写 Currency 结构体的小组中的其他人认为，将包含金额总美分数的 uint 转换为 Currency 会很有用（是美分，而不是美元，因为想法是不丢失美元的分数部分）。因此，可能会编写此强制转换来尝试实现这一点：

```
// Do not do this!
public static implicit operator Currency(uint value) =>
    new Currency(value/100, (ushort)(value%100));
```

请注意代码中第一个 100 后面的 u，以确保 value/100 被解释为 uint。如果您写了 value/100，编译器会将其解释为 int，而不是 uint。

代码中明确标注了“不要这样做！”的注释，原因如下：以下代码片段仅将包含 350 的 uint 转换为 Currency，然后再转换回来，但您认为执行此操作后 bal2 会包含什么？

```
uint bal = 350;
Currency balance = bal;
uint bal2 = (uint)balance;
```

答案不是 350，而是 31！而且，这一切都符合逻辑。您将 350 隐式转换为 Currency，结果为 balance.Dollars = 3，balance.Cents = 50。然后编译器像往常一样计算返回转换的最佳路径。Balance 最终被隐式转换为 float（值为 3.5），然后这被显式转换为值为 3 的 uint。

当然，还有其他情况，转换为另一种数据类型再转换回来会导致数据丢失。例如，将包含 5.8 的 float 转换为 int，再转换回 float，会丢失小数部分，结果为 5，但在原则上，丢失数字的小数部分与将整数除以 100 多一点之间存在细微差别。Currency 突然变成了一个相当危险的类，会对整数做奇怪的事情！

问题在于，您的强制转换对整数的解释存在冲突。Currency 与 float 之间的强制转换将整数值 1 解释为对应一美元，但最新的 uint 到 Currency 强制转换将此值解释为一美分。这是设计非常糟糕的示例。如果您希望您的类易于使用，则应确保所有强制转换的行为相互兼容，

