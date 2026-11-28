

## 126 第 19 章 属性

这将创建一个 `Score` 属性。我们可以看到它是 **public**，所以任何人都可以使用它（尽管如果我们愿意，也可以使用 **private**）。我们还指定了属性的类型，在这里是 **int**。然后我们为其命名。

然后我们使用 **get** 和 **set** 关键字来显示当有人尝试读取属性值或设置属性值时应该发生什么。花括号内的代码几乎与 `GetScore()` 和 `SetScore(int)` 方法中的代码相同。

使用普通 setter 方法（如 `SetScore()`）时，我们通常会有一个单一参数，即要设置的新值。在属性中，我们不能列出参数。相反，我们会得到一个参数，可以使用关键字 **value** 访问它。它采用调用者尝试设置的值。**value** 的类型与属性的类型相同。我们可以像这样调用我们的属性：

```csharp
Player player = new Player();
int currentScore = player.Score;
player.Score = 50;
```

当我们尝试从 `Score` 属性读取时，属性 **get** 块内的代码会被执行并返回。当我们向 `Score` 属性赋值时，**set** 块内的代码会被执行。在这种情况下，值 **50** 会被放入 **set** 块内的 **value** 关键字中。

属性兼得两者之长。外部人员可以使用简洁的语法来获取或设置数据，但数据不会被公开暴露，而是通过我们的逻辑处理，这允许我们对请求进行合理性检查，而不是盲目地允许外部代码直接操纵数据。

有趣的是，属性只是语法糖。在幕后，C# 编译器只是将它们转换回普通方法。

每当我们有一个获取或设置特定实例变量值的属性时，该实例变量被称为属性的 *支撑字段*。在上面的示例中，`Score` 属性使用 `score` 实例变量作为其支撑字段。

属性不需要有支撑字段。让我们看看另一个示例，其中属性没有支撑字段：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Properties
{
    class Time
    {
        private int seconds;

        public int Seconds
        {
            get
            {
                return seconds;        // Seconds is the backing field here...
            }
            set
            {
                seconds = value;
            }
        }

        public int Minutes
        {
            get
            {
                return seconds / 60; // But there's no 'minutes' backing field here.
            }
        }
    }
}
```

你可以看到，这里有一个 **seconds** 实例变量，以及一个使用它作为支撑字段的 **Seconds** 属性。（顺便说一句，为实例变量使用小写名称，为匹配的属性使用大写名称是非常常见的。）

此外，我们还有一个完全没有支撑字段的 **Minutes** 属性。相反，我们只是做一些其他工作——在这里，返回秒数除以 60。

这个示例向我们展示的另一点是，属性不一定需要同时拥有 **set** 和 **get** 块。你可以只拥有其中一个，或者两者都有。如果你只有 **get** 块，那么该属性是 **只读** 的，因为你无法对其赋值。这正是我们刚才看到的 **Minutes** 属性的情况。如果你只有 **set** 块，该属性将是 **只写** 的。（尽管 **只写** 属性实际上很少有用。）

### 不同的可访问性级别

到目前为止，我们的属性都是 **public** 的。这意味着 getter 和 setter 对所有人都可访问。但是，可以使两者具有不同的可访问性级别。例如，我们可能希望 getter 是 **public** 的，以便每个人都可以读取它，同时将 setter 设为 **private**，以便它只能从类内部更改。

要实现这一点，你可以在 **get** 或 **set** 关键字之前指定访问修饰符，如下所示：

```csharp
public int Score
{
    get // This is public by default, because the property is marked 'public'.
    {
        return score;
    }
    private set // This, however, is now private.
    {
        score = value;
    }
}
```

### 自动实现属性

你可能会发现自己在编写很多像这样的东西：

```csharp
private int score;

public int Score
{
    get
    {
        return score;
    }
    set
    {
        score = value;
    }
}
```

如果你不需要在 getter 或 setter 中执行任何额外逻辑，C# 有一个称为自动实现属性的功能，它可以用更少的努力完成同样的事情：

```csharp
public int Score { get; set; }
```

这在幕后创建了一个支撑字段，以及简单的 **get** 和 **set** 代码。在这种情况下，你无法直接访问支撑字段。这是创建非常简单属性的一种便捷简写方式。

### 只读自动实现属性

你也可以创建只读自动实现属性。这些属性只能在构造函数中（或使用默认值，我们将在下一节介绍）写入。之后，它们的值就不能更改了：

```csharp
public class Vector2
{
    public double X { get; }
    public double Y { get; }

    public Vector2(double x, double y)
    {
        X = x;
        Y = y;
    }
}
```

限制属性不可写入可能看起来有点奇怪。但是，在创建后使类型的所有数据都只读（使类型"不可变"）具有某些优势。例如，你知道如果你有一个对象的共享副本，没有人会在你不知情的情况下更改其值，因为它们根本无法更改。不可变性比只读属性更广泛的话题，我们将在本书后面再次讨论它。

这里要记住的关键点是，你可以通过只拥有一个没有 setter 的 getter 来使自动实现属性只读。这会导致它在对象创建期间可写，但之后不可写。

### 默认值

对于自动实现属性，你也可以为属性分配一个默认值：

```csharp
public class Vector2
{
    public double X { get; set; } = 0;
    public double Y { get; set; } = 0;
}
```

当然，任何数字的默认值始终是 0，所以在这种情况下我们实际上没有改变任何东西，但它正确地传达了想法和语法。

你也可以为我们在上一节中描述的只读属性提供默认值。默认值在构造函数实际运行之前被分配。这意味着在构造函数开始时，默认值已经被设置，而在构造函数中设置新值将覆盖默认值。

### 对象初始化器语法

当使用带有属性的对象时，你可以一次设置一个属性的值。你通常在创建新对象后立即这样做。例如：

```csharp
Book book = new Book();
book.Title = "Frankenstein";
book.Author = "Mary Shelley";
```

但是 C# 提供了一种更简洁的方式来设置属性，使用一种称为 *对象初始化器语法* 的东西。这种语法如下所示：

```csharp
Book book = new Book { Title = "Frankenstein", Author = "Mary Shelley" };
```

属性在创建对象的同一行上全部被设置。这通常比之前的选项更易读，但并非在所有情况下都是如此。选择能让你的代码在任何给定情况下最易读的那个。

再进一步，如果你使用对象初始化器语法并且使用无参数构造函数，括号是（奇怪地）可选的。

```csharp
Book book = new Book { Title = "Frankenstein", Author = "Mary Shelley" };
```

> **试一试！**
>
> **玩转属性。** 在上一章末尾，我们创建了一些类作为练习。回到那些类，为它们拥有的各种实例变量添加属性。在这样做时，请确保至少尝试一个自动实现属性。

### 匿名类型

现在我们了解了属性，可以引入一个更高级（但仅偶尔使用）的概念，称为 *匿名类型*：一个没有实际正式名称的类。要创建匿名类型的实例，你使用 **new** 关键字，然后使用我们刚才看到的对象初始化器语法：

```csharp
var anonymous = new { Name = "Steve", Age = 34 };
Console.WriteLine($"{anonymous.Name} is {anonymous.Age} years old.");
```

这段代码创建了一个无名类的新实例，带有两个属性：**Name 和 Age**。

由于匿名类型是匿名的且没有名称，存储此类类型的变量必须使用 **var** 类型，如上所示。

还值得指出的是，你只能在创建时为匿名类型指定属性。创建后无法添加更多。它是一个固定的、不可更改的类型，就像我们制作的任何其他类一样，只是没有名称。

你不能在任何需要类型名称的地方使用匿名类型。这包括返回值和参数类型。这意味着匿名类型只能在单个方法内部使用，不能传递给另一个方法，也不能从一个方法返回。

通常更倾向于为类型命名。但偶尔，你会有一些足够简单且短暂的东西（限于单个方法或更小范围），匿名类型可能是一个不错的解决方案。随着我们继续阅读本书，我们会看到几个这种情况。特别是，查询表达式（第 38 章）是使用匿名类型的常见场所。

