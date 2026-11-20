

紧随其后的是类型参数列表。定义泛型类：

```csharp
public class NamedContainer<T>
{
    public NamedContainer(T item, string
        name)
    {
        Item = item;
        Name = name;
    }

    public T Item { get; }
    public string Name { get; }
}
```

在类体中，我们可以在通常会看到类型名称的任何地方使用类型参数 `T`。在此示例中，我们将其用作构造函数参数的类型，也用作 `Item` 属性的类型。我们也可以定义类型为 `T` 的字段。

上面示例中的类（如同任何泛型类型一样）定义的并不是一个完整类型。泛型类型声明不受约束，这意味着必须填充类型参数才能生成完整类型。当提供类型实参时，结果有时被称为构造类型。

你可以在任何使用普通类型的地方使用构造泛型类型。例如，你可以将其用作方法参数和返回值、字段或属性的类型。你甚至可以将其用作另一个泛型类型的类型实参。

```csharp
// ...where a, and b come from in the Example.
var namedInts = new List<NamedContainer<int>>() { a, b };
var namedNamedItem = new NamedContainer<NamedContainer<int>>(a, "Wrapped");
```

我们为 `NamedContainer<T>` 提供的每种不同类型作为实参都会构造出一个不同的类型。基本上这意味着 `NamedContainer<int>` 与 `NamedContainer<string>` 是不同的类型。这就是为什么使用 `NamedContainer<int>` 作为另一个 `NamedContainer` 的类型实参不会产生冲突，正如示例最后一行所说明的那样。

由于每种不同的类型实参集都对应一个不同的类型，在大多数情况下，同一泛型类型的不同形式之间不存在隐式兼容性。你不可能将 `NamedContainer<int>` 转换为 `NamedContainer<string>` 类型的变量，反之亦然。这两种类型无法调和是合理的，因为 `int` 和 `string` 是截然不同的类型。

然而，如果我们使用 `object` 作为类型实参呢？你可以将几乎任何东西放入 `object` 变量中。如果包含一个参数类型为 `object` 的方法，传递 `string` 是可以接受的，因此你可能会期望接受 `NamedContainer<object>` 的方法与 `NamedContainer<string>` 兼容。但这行不通，不过某些泛型类型（明确地说，是接口和委托）可以声明需要这种兼容性关系。支持这种机制的（称为协变和逆变）与类型系统的继承机制密切相关。

类型参数的数量构成了泛型类型身份的一部分。这使得只要类型参数不同，就可以引入多个同名类型。也就是说，你可以定义一个名为 `Operation<T>` 的泛型类，然后定义另一个类 `Operation<T1, T2>`，以及 `Operation<T1, T2, T3>`，等等，全部位于同一命名空间中，而不会引入任何歧义。使用这些类型时，从实参的数量就能清楚地看出指的是哪种类型——例如，`Operation<int>` 使用第一个，而 `Operation<string, double>` 使用第二个。按照同样的模式，非泛型的 `Operation` 类与同名的泛型类型也截然不同。

我的 `NamedContainer<T>` 示例不会影响其类型实参 `T` 的实例——它从不调用 `T` 的任何方法，也不使用 `T` 的任何属性或其他成员。它所做的只是接受一个 `T` 作为构造函数参数，并将其存储起来以供后续检索。.NET 类库中的许多泛型类型也是如此——我们提到过一些集合类，它们都是围绕“包含数据以供后续检索”这一主题的变体。原因很简单：泛型类可能需要处理任何类型，因此对其类型实参能计算的内容很少。不过，你可以对其进行修改，并为类型实参指定约束。

## 约束

C# 允许你声明类型实参必须满足特定要求。例如，假设你希望能够按需创建类型的新实例。示例展示了一个提供延迟构造的简单类——它通过静态属性公开实例，但直到首次读取该属性时才尝试构造该实例。下面的示例展示了如何创建参数化类型的新实例：

```csharp
public static class Deferred<T>
    where T : new()
{
    private static T _instance;

    public static T Instance
    {
        get
        {
            if (_instance == null)
            {
                _instance = new T();
            }
            return _instance;
        }
    }
}
```

要激活此类，你需要为作为 `T` 实参提供的任何类型构造一个实例。`get` 访问器使用 `new` 关键字。由于它不传递任何参数，因此要求 `T` 提供一个无参数构造函数。但并非所有类型都有，所以如果我们尝试使用没有合适构造函数的类型作为 `Deferred<T>` 的实参，编译器必然会拒绝它。约束位于类的开括号之前，并以 `where` 关键字开头。上面示例中的 `new()` 约束声明 `T` 必须提供一个零参数构造函数。

## 类型约束

你可以将类型参数的实参约束为匹配特定类型。例如，你可以使用此方式要求实参类型实现某个接口。让我们来看看这种语法：

```csharp
using System;
using System.Collections.Generic;

public class GenericComparer<T> : IComparer<T>
    where T : IComparable<T>
{
    public int Compare(T x, T y)
    {
        return x.CompareTo(y);
    }
}
```

在描述此示例如何利用类型约束之前，让我们简要说明其目的。这个类充当了 .NET 中两种值比较风格之间的桥梁。某些数据类型有自己的比较逻辑，但有时将比较作为其类中实现的独立函数更有用。这两种风格由 `IComparable<T>` 和 `IComparer<T>` 接口表示，它们都是类库的一部分。该接口定义了一个 `Compare` 方法，该方法接受两个参数，如果第一个参数小于、等于或大于第二个参数，则返回负数、0 或正数。`IComparable<T>` 非常相似，但其 `CompareTo` 方法只接受一个参数，因为使用此接口时，你是在要求一个实例将其自身与另一个实例进行比较。

.NET 类库中的某些集合类要求你提供一个 `IComparer<T>` 以支持排序等排序操作。它们使用由单独对象进行比较的模型，因为这相对于 `IComparable<T>` 模型提供了两个优势。首先，它允许你使用不实现 `IComparable<T>` 的数据类型。其次，它让你访问不同的排序顺序。因此 `IComparer<T>` 是更灵活的模型。但是，如果你使用实现 `IComparable<T>` 的数据类型，只需使用专为这种场景设计的 .NET 功能：`Comparer<T>.Default`。如果 `T` 实现 `IComparable<T>`，该属性将返回一个 `IComparer<T>`，它正好能完成你想要的操作。因此在实践中，你不必编写上面示例中的代码，因为 Microsoft 已经为你编写好了。

同时，接口约束有些不寻常。如果方法需要特定参数实现特定接口，通常不需要泛型类型约束。你可以直接将该接口用作参数类型，这样它就不会编译通过：

```csharp
public class GenericComparer<T> : IComparer<T>
{
    public int Compare(IComparable<T> x, T y)
    {
        return x.CompareTo(y);
    }
}
```

编译器会抱怨我们没有实现 `IComparer<T>` 接口的 `Compare` 方法。上面的示例有一个 `Compare` 方法，但其签名不正确——第一个参数应该是 `T`。

```csharp
public class GenericComparer<T> :
    IComparer<T>
{
    public int Compare(T x, T y)
    {
        return x.CompareTo(y);
    }
}
```

这也会编译失败，因为编译器找不到我们试图使用的 `CompareTo` 方法。示例中对 `T` 的约束使编译器知道该方法到底是什么。

类型约束不必是接口。你可以使用任何类型。例如，你可以将特定实参约束为始终派生自特定基类。此外，你还可以用另一个类型参数来定义一个类型参数的约束：

```csharp
public class Foo<T1, T2>
    where T1 : T2
{
    ...
}
```

类型约束非常具体——它们要么要求特殊的继承关系，要么要求实现特定接口。不过，你可以定义稍微不那么具体的约束。

