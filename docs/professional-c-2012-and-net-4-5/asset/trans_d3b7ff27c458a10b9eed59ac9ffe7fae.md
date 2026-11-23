

所以编译器必须查找一个无参数构造函数来调用。所有这些的结果是，编译器会注入代码来调用 System.Object 构造函数，而这本身就是默认发生的情况。

事实上，你可以省略那行代码，改为编写以下内容（本章迄今大多数构造函数都是这样做的）：

```
public GenericCustomer()
{
    name = "no name";
}
```

如果编译器在左花括号之前没有看到对另一个构造函数的引用，它会假设你想调用基类构造函数；这与默认构造函数的工作方式一致。

base 和 this 关键字是调用另一个构造函数的那一行中允许的唯一关键字。其他任何内容都会导致编译错误。另请注意，只能指定一个其他构造函数。

迄今为止，这段代码运行良好。不过，折叠构造函数层次结构中逐步推进的一种方法是，将构造函数声明为私有：

```
private GenericCustomer()
{
    name = "no name";
}
```

如果你尝试这样做，会得到一个有趣的编译错误，如果你不理解层次结构中构造函数的工作方式，这确实会让你困惑：

> 'Wrox.ProCSharp.GenericCustomer.GenericCustomer()' 由于其保护级别而不可访问

这里有趣的是，该错误并不发生在 GenericCustomer 类中，而是发生在派生类 Nevermore60Customer 中。这是因为编译器尝试为 Nevermore60Customer 生成默认构造函数，但未能做到，因为默认构造函数应该调用无参数的 GenericCustomer 构造函数。通过将该构造函数声明为私有，你使其对派生类不可访问。如果你为 GenericCustomer 提供一个带参数的构造函数，但同时又未提供无参数构造函数，也会发生类似错误。在这种情况下，编译器不会为 GenericCustomer 生成默认构造函数，因此当它尝试为任何派生类生成默认构造函数时，又会发现无法做到，因为无参数的基类构造函数不可用。一种解决方法是向派生类添加你自己的构造函数——即使你实际上不需要在这些构造函数中执行任何操作——这样编译器就不会尝试生成任何默认构造函数。

现在你已经具备了所需的所有理论背景，可以继续学习一个示例，演示如何整齐地向类层次结构添加构造函数。在下一节中，你将开始向 MortimerPhones 示例添加带参数的构造函数。

## 向层次结构添加带参数的构造函数

你将从为 GenericCustomer 添加一个单参数构造函数开始，该构造函数规定只有在客户提供姓名时才能实例化客户：

```
abstract class GenericCustomer
{
    private string name;
    public GenericCustomer(string name)
    {
        this.name = name;
    }
}
```

到目前为止，一切都好。但是，如前面所述，当编译器尝试为任何派生类创建默认构造函数时，这会导致编译错误，因为 Nevermore60Customer 的默认编译器生成的构造函数将尝试调用无参数的 GenericCustomer 构造函数，而 GenericCustomer 不拥有这样的构造函数。因此，你需要为派生类提供自己的构造函数以避免编译错误：

```
class Nevermore60Customer: GenericCustomer
{
	private uint highCostMinutesUsed;
	public Nevermore60Customer(string name)
		: base(name)
	{
	}
}
```

现在，只有在提供包含客户姓名的字符串时，才能实例化 Nevermore60Customer 对象，这正是你想要的。这里有趣的是，Nevermore60Customer 构造函数会对这个字符串做些什么。请记住，它无法自行初始化 name 字段，因为它无法访问基类中的私有字段。相反，它将名称传递给基类，由 GenericCustomer 构造函数来处理。它通过指定首先执行的基类是接受名称作为参数的那个基类来实现这一点。除此之外，它不会采取任何自己的操作。

现在来看看，如果你要处理不同的构造函数重载以及类层次结构，会发生什么。为此，假设 Nevermore60 客户可能是作为“推荐朋友获折扣”之类的优惠活动的一部分，被朋友推荐给 MortimerPhones 的。这意味着，在构造 Nevermore60Customer 时，你可能还需要传入推荐人的姓名。在现实生活中，构造函数需要对姓名做一些复杂的处理，例如处理折扣，但在这里，你只需将推荐人的姓名存储在另一个字段中。

Nevermore60Customer 的定义现在将如下所示：

```
class Nevermore60Customer: GenericCustomer
{
	public Nevermore60Customer(string name, string referrerName)
		: base(name)
	{
		this.referrerName = referrerName;
	}

	private string referrerName;
	private uint highCostMinutesUsed;
}
```

构造函数获取名称并将其传递给 GenericCustomer 构造函数进行处理；referrerName 是你在此处负责的变量，因此构造函数在其主体中处理该参数。

但是，并非所有 Nevermore60Customer 都会有推荐人，因此你仍然需要一个不需要此参数（或为其提供默认值）的构造函数。事实上，你将规定，如果没有推荐人，则 referrerName 字段应设置为 "<None>"，使用以下单参数构造函数：

```
public Nevermore60Customer(string name)
	: this(name, "<None>")
	{
	}
```

现在你已经正确设置了所有构造函数。检查执行类似下面这一行时发生的事件链，很有启发性：

```
GenericCustomer customer=new Nevermore60Customer("Arabel Jones");
```

当你实例化 `customer` 时，会调用此构造函数。它会立即将控制权转移给相应的 `Nevermore60Customer` 两参数构造函数，并将值 `"ArabelJones"` 和 `"<None>"` 传递给它。查看此构造函数的代码，你会发现它又立即将控制权传递给单参数 `GenericCustomer` 构造函数，并将字符串 `"ArabelJones"` 传递给它，而该构造函数又将控制权传递给 `System.Object` 默认构造函数。只有现在，构造函数才会执行。首先，`System.Object` 构造函数执行。接下来是 `GenericCustomer` 构造函数，它初始化 name 字段。然后，`Nevermore60Customer` 两参数构造函数重新获得控制权，并处理将 `referrerName` 初始化为 `"<None>"`。最后，`Nevermore60Customer` 单参数构造函数执行，此构造函数不再执行其他操作。

如你所见，这是一个非常整洁且设计良好的过程。每个构造函数处理显然属于其职责范围内的变量初始化，在此过程中，你的类被正确实例化并准备好使用。如果你在为自己的类编写构造函数时遵循相同的原则，即使是最复杂的类也应该能够平稳且毫无问题地进行初始化。

## 修饰符

你已经遇到过不少所谓的修饰符——这些是可以应用于类型或成员的关键字。修饰符可以指示方法的可见性，例如 `public` 或 `private`，也可以指示项目的性质，例如方法是 `virtual` 还是 `abstract`。C# 有许多修饰符，此时花一分钟提供完整列表是有价值的。

### 可见性修饰符

可见性修饰符指示哪些其他代码项可以查看某个项目。

| 修饰符 | 适用对象 | 说明 |
| :--- | :--- | :--- |
| public | 任何类型或成员 | 该项目对任何其他代码可见。 |
| protected | 类型的任何成员，以及任何嵌套类型 | 该项目仅对任何派生类型可见。 |
| internal | 任何类型或成员 | 该项目仅在其包含的程序集内可见。 |
| private | 类型的任何成员，以及任何嵌套类型 | 该项目仅在其所属类型内部可见。 |
| protected internal | 类型的任何成员，以及任何嵌套类型 | 该项目对其包含的程序集内的任何代码以及派生类型内部的任何代码可见。 |

请注意，类型定义可以是 internal 或 public，具体取决于你是否希望该类型在其包含的程序集外可见：

```
public class MyClass
{
    // etc.
}
```

你不能将类型定义为 protected、private 或 protected internal，因为这些可见性级别对于包含在命名空间中的类型来说是没有意义的。因此，这些可见性只能应用于成员。但是，你可以使用这些可见性定义嵌套类型（即包含在其他类型中的类型），因为在这种情况下，该类型也具有成员的身份。因此，以下代码是正确的：

```
public class OuterClass
{
    protected class InnerClass
    {
        // etc.
    }
    // etc.
}
```

