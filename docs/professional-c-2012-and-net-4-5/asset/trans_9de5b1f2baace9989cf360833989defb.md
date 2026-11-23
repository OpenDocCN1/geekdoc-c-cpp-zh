
> 注意 此语法与 C++ 和 Java 语法非常相似。但是，习惯于公有和私有继承概念的 C++ 程序员应注意，C# 不支持私有继承，因此基类名称上没有 public 或 private 限定符。支持私有继承会为语言带来很少的收益，却会使其变得复杂。在实践中，C++ 中的私有继承本身也很少使用。

如果类（或结构体）也从接口派生，则基类和接口列表由逗号分隔：

```
public class MyDerivedClass: MyBaseClass, IInterface1, IInterface2
{
    // etc.
}
```

对于结构体，语法如下：

```
public struct MyDerivedStruct: IInterface1, IInterface2
{
    // etc.
}
```

如果在类定义中未指定基类，C# 编译器将假定 System.Object 是基类。因此，以下两段代码产生相同的结果：

```
class MyClass: Object // derives from System.Object
{
    // etc.
}
```

和：

```
class MyClass // derives from System.Object
{
    // etc.
}
```

为简单起见，第二种形式更常见。

由于 C# 支持 object 关键字（它是 System.Object 类的别名），你也可以这样写：

```
class MyClass: object // derives from System.Object
{
    // etc.
}
```

如果要引用 Object 类，请使用 object 关键字，该关键字被 Visual Studio .NET 等智能编辑器识别，从而便于编辑代码。

## 虚方法

通过将基类函数声明为 virtual，允许在任何派生类中重写该函数：

```
class MyBaseClass
{
    public virtual string VirtualMethod()
    {
        return "This method is virtual and defined in MyBaseClass";
    }
}
```

还允许将属性声明为 virtual。对于虚拟或重写的属性，语法与非虚拟属性相同，只是在定义中添加了 virtual 关键字。语法如下：

```
public virtual string ForeName
{
    get { return foreName; }
    set { foreName = value; }
}
private string foreName;
```

为简单起见，以下讨论主要集中在方法上，但同样适用于属性。

C# 中虚函数背后的概念与标准 OOP 概念相同。你可以在派生类中重写虚函数；调用方法时，会调用适用于对象类型的相应方法。在 C# 中，函数默认不是虚拟的（构造函数除外），可以显式声明为 virtual。这遵循了 C++ 的方法论：出于性能原因，除非指明，否则函数不是虚拟的。相比之下，在 Java 中，所有函数都是虚拟的。不过，C# 与 C++ 语法有所不同，因为它要求你使用 override 关键字声明派生类的函数何时重写另一个函数：

```
class MyDerivedClass: MyBaseClass
{
    public override string VirtualMethod()
    {
        return "This method is an override defined in MyDerivedClass.";
    }
}
```

这种方法重写语法消除了 C++ 中可能轻易发生的潜在运行时错误：当派生类中的方法签名与基类版本略有不同时，会导致方法无法重写基类版本。在 C# 中，这会被编译器捕获为编译时错误，因为编译器会看到标记为 override 的函数，但没有可重写的基类方法。

成员字段和静态函数都不能声明为 virtual。对于除实例函数成员以外的任何类成员，这一概念都无意义。

## 隐藏方法

如果在基类和派生类中都声明了具有相同签名的方法，但方法分别未声明为 virtual 和 override，则派生类版本被认为 *隐藏* 了基类版本。

在大多数情况下，你希望重写方法而不是隐藏它们。隐藏方法可能会导致为给定类实例调用错误的方法。但是，如以下示例所示，C# 语法旨在确保开发者在编译时收到关于此潜在问题的警告，因此如果你确实有意隐藏方法，这样做更安全。这也为类库开发者带来了版本控制方面的好处。

假设你有一个名为 HisBaseClass 的类：

```
class HisBaseClass
{
    // various members
}
```

将来某个时候，你编写了一个为 HisBaseClass 添加一些功能的派生类。特别是，你添加了一个名为 MyGroovyMethod() 的方法，该方法在基类中不存在：

```
class MyDerivedClass: HisBaseClass
{
    public int MyGroovyMethod()
    {
        // some groovy implementation
        return 0;
    }
}
```

一年后，你决定扩展基类的功能。巧合的是，你添加了一个也称为 MyGroovyMethod() 的方法，它与你的方法具有相同的名称和签名，但可能不执行相同的操作。当你使用新版本的基类编译代码时，会出现潜在的冲突，因为你的程序不知道应该调用哪个方法。在 C# 中这完全合法，但由于你的 MyGroovyMethod() 与基类的 MyGroovyMethod() 无意以任何方式相关联，结果是运行此代码不会产生你想要的结果。幸运的是，C# 已设计为能很好地处理这类冲突。

在这种情况下，C# 会生成编译警告，提醒你使用 new 关键字声明你打算隐藏方法，如下所示：

```
class MyDerivedClass : HisBaseClass
{
    public new int MyGroovyMethod()
    {
        // some groovy implementation
        return 0;
    }
}
```

但是，由于你的 MyGroovyMethod() 版本未声明为 new，编译器会发现它在未被指示的情况下隐藏了基类方法，并生成警告（无论你是否将 MyGroovyMethod() 声明为 virtual）。如果愿意，可以重命名你的方法版本。这是推荐的做法，因为它消除了未来的混淆。但是，如果你出于任何原因决定不重命名方法（例如，如果你已将软件作为库发布给其他公司，因此无法更改方法名称），所有现有客户端代码仍将正确运行，并调用你的 MyGroovyMethod() 版本。这是因为任何访问该方法的现有代码都必须通过对 MyDerivedClass（或进一步派生类）的引用来完成。

你的现有代码无法通过对 HisBaseClass 的引用访问此方法；在针对早期版本的 HisBaseClass 编译时，这会生成编译错误。该问题仅可能发生在你尚未编写的客户端代码中。C# 旨在发出警告，指出未来代码中可能出现潜在问题——你需要注意此警告，并在未来添加的任何代码中避免尝试通过对 HisBaseClass 的引用调用你的 MyGroovyMethod() 版本。但是，所有现有代码将继续正常工作，这可能是一个小细节，但它是 C# 能够处理不同类版本的一个出色示例。

## 调用基类版本的函数

C# 有从派生类调用基类方法版本的特殊语法：base.<MethodName>()。例如，如果你希望派生类中的方法返回基类方法返回值的 90%，可以使用以下语法：

```
class CustomerAccount
{
    public virtual decimal CalculatePrice()
    {
        // Implementation
        return 0.0M;
    }
}

class GoldAccount : CustomerAccount
{
    public override decimal CalculatePrice()
    {
        return base.CalculatePrice() * 0.9M;
    }
}
```

请注意，你可以使用 base.<MethodName>() 语法调用基类中的任何方法——你不必从同一方法的重写内部调用它。
