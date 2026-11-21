

```csharp
public class Employee
{
    private int empNum;
    protected double empSal;
    public Employee()
    {
        Console.WriteLine("Employee constructed");
    }
}
public class CommissionEmployee : Employee
{
    private double commissionRate;
    public CommissionEmployee()
    {
        Console.WriteLine("CommissionEmployee constructed");
    }
}
```

图 8-24 带有无参数构造函数的 Employee 和 CommissionEmployee 类

```csharp
using System;
public class DemoSalesperson4
{
    public static void Main()
    {
        CommissionEmployee salesperson = new CommissionEmployee();
    }
}
```

图 8-25 DemoSalesperson4 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_363_0.png)

图 8-26 DemoSalesperson4 程序的输出

## 使用需要参数的基类构造函数

当你创建一个类且不提供构造函数时，C# 会自动提供一个从不需要参数的构造函数。当你为类编写自己的构造函数时，你将替换掉自动提供的版本。根据你的需求，你为类创建的构造函数可能需要参数。当你使用一个类作为基类，且该类有一个需要参数的构造函数时，则必须确保任何派生类都为基类构造函数提供所需内容。

当基类构造函数需要参数时，必须为创建的每个派生类包含一个构造函数。派生类构造函数可以包含任意数量的语句；然而，在构造函数头部中，必须为基类构造函数要求的任何参数提供值。即使你没有其他理由创建派生类构造函数，也必须编写派生类构造函数，以便它可以调用其父类的构造函数。

调用基类构造函数的构造函数头部格式为 base(参数列表)。关键字 base 始终指向使用它的类的超类。例如，如果你创建一个 Employee 类，其构造函数需要两个参数——一个整数和一个字符串，并且你创建一个 CommissionEmployee 类作为 Employee 的子类，则以下代码显示了 CommissionEmployee 的有效构造函数：

```csharp
public CommissionEmployee() : base(1234, "XXX")
{
    // Other statements can go here
}
```

在此示例中，CommissionEmployee 构造函数不需要参数，但它向其基类构造函数传递两个参数。每个 CommissionEmployee 都将 1234 和 "XXX" 传递给 Employee 构造函数。另一个 CommissionEmployee 构造函数可能需要参数；那么它可以将适当的参数传递给基类构造函数，如以下示例所示：

```csharp
public CommissionEmployee(int id, string name) : base(id, name)
{
    // Other statements can go here
}
```

另一个 CommissionEmployee 构造函数可能需要三个或更多参数。有些参数可能传递给基类构造函数，而有些可能在 CommissionEmployee 内部使用。请考虑以下示例：

```csharp
public CommissionEmployee(int id, string name, double rate) :
    base(id, name) // two parameters passed to base constructor
{
    CommissionRate = rate;
    // rate is used within child constructor
    // Other statements can go here
}
```

> **注意** 不要忘记，一个类可以有许多重载构造函数。一旦为类创建至少一个构造函数，就无法再使用自动提供的版本。

> **注意** 尽管看起来似乎应该能使用基类构造函数名称来调用基类构造函数，但 C# 不允许这样做。必须使用关键字 base。

## 二真一假：使用基类构造函数

- 1. 创建任何派生类对象时，基类构造函数首先执行，随后执行派生类构造函数。
- 2. 当基类构造函数需要参数时，必须为创建的每个派生类包含一个构造函数。
- 3. 当派生类的构造函数需要参数时，所有参数都必须传递给基类构造函数。

错误的陈述是 #3。当派生类构造函数需要参数时，所有参数都必须传递给基类构造函数。实际上，有些参数可能传递给基类构造函数，而其他参数则在派生类构造函数中使用。

## 创建和使用抽象类

在理解继承概念后，创建类会更容易。当你创建子类时，它继承了你需要的所有通用属性；你只需创建子类所需的新的、更具体的属性。例如，Painter 和 Sculptor 比 Artist 更具体。它们继承了 Artist 的所有通用属性，但你必须添加特定于 Painter 和 Sculptor 的属性和方法。

**执行** 可实例化的非抽象类称为具体类。

另一种思考超类的方法是注意它包含其子类共享的特性。派生类是基类类型的更具体示例；它们在共享的通用特性基础上添加了特性。相反，当你检查派生类时，会注意到其父类更通用。有时你创建一个父类，使其如此通用，以至于你从不打算创建该类的任何特定实例。例如，你可能永远不会创建“仅仅是”一个 Artist；每个 Artist 更具体地是 Painter、Sculptor、Illustrator 等等。一个你仅为了从中扩展而创建，但不打算从中实例化的类，是抽象类。抽象类是你无法从中创建具体对象，但可以从中继承的类。在声明抽象类时，你使用关键字 abstract。

**不要执行** 如果你尝试实例化抽象类的对象，将收到编译器错误消息。

抽象类与常规类类似，因为它们可以包含数据字段和方法。区别在于，你不能使用 new 运算符创建抽象类的实例。相反，你创建抽象类只是为了提供一个基类，其他对象可以从中派生。抽象类通常包含抽象方法；虽然方法不是必需的。抽象方法没有方法语句；任何从包含抽象方法的类派生的类都必须通过为其提供主体（实现）来重写抽象方法。（或者，派生类可以将方法声明为抽象；在这种情况下，派生类的子类必须实现该方法。）

**提示** 抽象方法是虚方法。虚方法是由子类中的实现决定行为的方法。

当你创建抽象方法时，你提供关键字 abstract 和预期的方法类型、名称及参数，但不在方法中提供语句；你甚至不提供花括号。当你创建一个从父类继承抽象方法的派生类时，必须在方法头部中使用关键字 override，并在派生类中为继承的方法提供操作或实现。换句话说，你需要编写派生类方法来重写继承的空基类方法。

例如，假设你想创建表示不同动物的类。你可以创建一个名为 Animal 的通用抽象类，以便只提供一次通用数据字段，例如动物的名称。Animal 是通用的，但每个特定的 Animal，例如 Dog 或 Cat，都会发出与 Animal 之间不同的独特声音。如果你在抽象 Animal 类中编写抽象 Speak() 方法，则要求所有未来的 Animal 派生类重写 Speak() 方法，并提供特定于派生类的实现。图 8-27 显示了一个抽象 Animal 类，它包含用于名称的数据字段、用于分配名称的构造函数、Name 属性和抽象 Speak() 方法。

```csharp
abstract class Animal
{
    protected string name;
    public Animal(string name)
    {
        this.name = name;
    }
    public string Name
    {
        get
        {
            return name;
        }
    }
    public abstract string Speak();
}
```

图 8-27 Animal 类

图 8-27 中的 Animal 类被声明为抽象类。（关键字已着色。）你不能在程序中放置诸如 Animal myPet = new Animal("Murphy"); 这样的语句，因为程序将无法编译。因为 Animal 是抽象类，所以不存在 Animal 对象。

你创建像 Animal 这样的抽象类，以便可以扩展它。例如，你可以创建如图 8-28 所示的 Dog 和 Cat 类。因为 Animal 类包含一个需要字符串参数的构造函数，所以 Dog 和 Cat 必须包含为其基类提供字符串参数的构造函数。

Dog 和 Cat 构造函数除了将名称传递给 Animal 构造函数外不执行任何任务。Dog 和 Cat 中的重写 Speak() 方法是必需的，因为抽象父类 Animal 包含抽象 Speak() 方法。狗

DOG
你可以创建没有抽象方法的抽象类，但不能在抽象类之外创建抽象方法。

