
## Q33. 扩展方法何时有用？

扩展方法是静态方法的一个特殊类别，它们的行为就像所扩展类型的实例方法一样。与其他静态方法不同，它们必须始终放在非泛型静态类中。

```csharp
public static class StringExtensions
{
    public static bool ContainsIgnoreCase(this string instance,
        string substring)
    {
        return instance.IndexOf(substring, StringComparison.OrdinalIgnoreCase) >= 0;
    }
}
```

它们的第一个参数至关重要，这使它们成为扩展方法而不仅仅是普通静态方法。它必须始终使用 `this` 修饰符声明。它的类型指定了它们所扩展的类型。

扩展方法使用与普通实例方法相同的语法调用：

```
var input = "Hello, World!";
var contains = input.ContainsIgnoreCase("world"); // true
```

扩展方法的第一个参数将被设置为它们看起来被调用所在的实例的值。

在编译时，编译器将确定需要调用的扩展方法。生成的代码与将扩展方法作为标准静态方法调用时生成的代码没有任何不同：

```
var input = "Hello, World!";
var contains = StringExtensions.ContainsIgnoreCase(input, "world");
// true
```

要使扩展方法可访问，需要首先使用 using 指令导入包含扩展方法的静态类的命名空间：

```
using ExtensionMethods;
```

为提高可发现性，Visual Studio 会在其 IntelliSense 弹出窗口中，将扩展方法显示在实例方法旁边。它们会使用不同的图标标记，以便与普通实例方法轻松区分。

![](img/b98a38c540857907ae1e7d5272514e49_185_0.png)

图 1：Visual Studio 的 IntelliSense 窗口中的扩展方法

与实例方法相比，扩展方法能做的事情有一些限制。

由于它们被定义为不同类中的静态方法，因此它们只能访问所扩展类的公共成员，就像任何其他方法一样。无法访问被扩展类的私有和受保护方法（至少在不借助反射绕过可访问性限制的情况下不行）。它们只是语法糖，别无其他。

扩展方法也不能覆盖现有的实例方法，即使它们具有匹配的签名。创建这样的方法是允许的：

```
public static bool Contains(this string instance, string substring)
{
    // use case insensitive comparison instead of case sensitive
    return instance.IndexOf(substring, StringComparison.OrdinalIgnoreCase) >= 0;
}
```

然而，编译器将始终尝试先将调用的方法绑定到实例方法。只有在不存在这样的方法时，它才会开始搜索匹配的扩展方法。如果在定义上述扩展方法后尝试在字符串变量上调用 `Contains` 方法，仍然会调用实例方法，即使用区分大小写的比较：

```
var input = "Hello, World!";
var contains = input.Contains("world"); // false
```

我们只能使用常规静态方法调用语法来调用扩展方法。当然，即使它只是一个常规静态方法而不是扩展方法，我们也可以这样做：

```
var input = "Hello, World!";
var contains = StringExtensions.Contains(input, "world"); // true
```

扩展方法可用于看似为那些我们无法修改的类型添加新的实例方法，因为我们无法访问它们的代码。

它们对于不能拥有自身方法的接口也非常有用。扩展方法允许我们实现可与所有实现特定接口的类型一起使用的公共代码。这在 LINQ（Language Integrated Query，语言集成查询）中被广泛使用，它为 `IEnumerable<T>` 接口定义了大量扩展方法。它们可用于任何实现此接口的类型：

```
var list = new List<int> { 1, 2, 3, 4, 5 };
var countEven = list.Count(n => n % 2 == 0); // 2
```

尽管扩展方法提供了各种可能性，但应谨慎使用，仅在无法通过其他方式实现等效功能时使用，即通过更改类本身或从中派生。过多的扩展方法会使代码难以理解，尤其对于不熟悉所有这些扩展方法的人。

如果要使用它们，更常见的是在类库中而不是应用程序代码中定义扩展方法，以便它们可以被更广泛地复用。

## Q34. 什么是自动实现的属性，为什么它们比公共字段更好？

类可以通过不同方式允许调用代码从中读取值和向其中写入值，而无需调用其方法。

最基础的方式是公开一个公共字段：

```
public class SampleClass
{
    public int publicField = 42;
}
```

这完全没有提供任何封装，因此应始终避免。

调用代码可以自由操作字段值：

```
var instance = new SampleClass();
var value = instance.publicField;
instance.publicField = -1;
```

包含类无法对其施加任何控制，除非将字段设为受保护或私有并阻止从外部进行任何访问。它也可以将字段设为只读，但这样即使是包含类也无法再修改它。

在这个谱系的另一端是属性，它让包含类完全控制调用代码被允许做什么。它可以为 getter 和 setter 设置不同的访问修饰符。还可以在其中执行自定义代码，例如在 setter 中使用卫语句验证新值：

```
private int regularPropertyValue = 42;
public int RegularProperty
{
    get
    {
        return regularPropertyValue;
    }

    protected set
    {
        if (value < 0)
        {
            throw new ArgumentOutOfRangeException(nameof(value));
        }
        regularPropertyValue = value;
    }
}
```

在此示例中，外部代码只能读取属性的值，但不能修改它：

```
var instance = new SampleClass();
var value = instance.RegularProperty;
instance.RegularProperty = -1; // won't compile
```

派生类也可以为属性设置新值，但基类仍可在实际将其赋给私有后备字段之前验证该值：

```
public class DerivedClass : SampleClass
{
    public DerivedClass()
    {
        RegularProperty = -1; // will throw exception
    }
}
```

自动实现的属性是两种极端之间的折中方案。

它们允许一定程度的封装，但优点是代码更短、样板更少。编译器会为它们生成后备字段，因此无需在代码中显式声明它。

getter 和 setter 仍然可以具有不同的访问修饰符：

```
public int AutoImplementedProperty { get; protected set; }
```

与普通属性一样，外部代码只能读取值，但不能修改它，而派生类也可以修改该值。

由于后备字段无法从代码访问，因此不能直接初始化它。在 C# 6 之前，只能在构造函数中初始化自动实现属性的值：

```
public SampleClass()
{
    AutoImplementedProperty = 42;
}
```

C# 6 为自动实现的属性引入了初始化器，因此无需仅为了初始化属性而创建构造函数：

```
public int AutoImplementedProperty { get; protected set; } = 42;
```

尽管后备字段未公开，因此不能直接标记为只读，但仍然有办法使用自动实现的属性创建不可变对象。如果只为自动实现的属性声明了 setter，那么该属性的值只能使用初始化器语法或在构造函数中设置：

```
public int ReadOnlyAutoImplementedProperty { get; } = 42;
```
