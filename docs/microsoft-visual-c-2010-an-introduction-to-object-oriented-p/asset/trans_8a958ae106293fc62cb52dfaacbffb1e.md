
定义。在抽象类中，有些方法可以是抽象的，而其他方法则不必是。在接口中，所有方法都是抽象的。

创建接口与创建抽象类定义类似，只不过使用关键字 interface 而不是 abstract class。例如，假设你创建一个 IWorkable 接口，如图 10-32 所示。为简单起见，IWorkable 接口包含一个名为 Work() 的单一方法。

```
public interface IWorkable
{
    string Work();
}
```

### 图 10-32 IWorkable 接口

当任何类实现 IWorkable 时，它还必须包含一个返回字符串的 Work() 方法。图 10-33 显示了两个实现 IWorkable 的类：Employee 类和 Animal 类。因为每个类都实现 IWorkable，所以每个类都必须声明一个 Work() 方法。Employee 类实现 Work() 以返回 "I do my job" 字符串。抽象类 Animal 类将 Work() 定义为抽象方法，这意味着 Animal 的子孙类必须实现 Work()。

```
class Employee : IWorkable
{
    public Employee(string name)
    {
        Name = name;
    }
    public string Name {get; set;}
    public string Work()
    {
        return "I do my job";
    }
}
abstract class Animal : IWorkable
{
    public Animal(string name)
    {
        Name = name;
    }
    public string Name {get; set;}
    public abstract string Work();
}
```

### 图 10-33 带有 IWorkable 接口的 Employee、Animal、Cat 和 Dog 类（续）

> 你最初在标题为“使用类和对象”的章节中了解接口，当时你使用了 IComparable 接口。

> 虽然不是必须的，但在 C# 中，习惯上以大写 "I" 开头命名接口。其他语言遵循不同的约定。接口名称经常以 "able" 结尾。

（续）

```
class Dog : Animal
{
    public Dog(string name) : base(name)
    {
    }
    public override string Work()
    {
        return "I watch the house";
    }
}
class Cat : Animal
{
    public Cat(string name) : base(name)
    {
    }
    public override string Work()
    {
        return "I catch mice";
    }
}
```

### 图 10-33 带有 IWorkable 接口的 Employee、Animal、Cat 和 Dog 类

图 10-33 还显示了 Animal 的两个子类：Dog 和 Cat。注意 Work() 对每个类的定义方式不同。

当你创建一个实例化 Employee、Dog 或 Cat 的程序时，如图 10-34 中的 DemoWorking 程序所示，每种对象类型都知道如何适当地“Work()”。图 10-35 显示了输出。

```
using System;
class DemoWorking
{
    public static void Main()
    {
        Employee bob = new Employee("Bob");
        Dog spot = new Dog("Spot");
        Cat puff = new Cat("Puff");
        Console.WriteLine(bob.Name + " says " + bob.Work());
        Console.WriteLine(spot.Name + " says " + spot.Work());
        Console.WriteLine(puff.Name + " says " + puff.Work());
    }
}
```

### 图 10-34 DemoWorking 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_486_0.png)

### 图 10-35 DemoWorking 程序的输出

抽象类和接口的相似之处在于，你无法从其中任何一个实例化具体对象。抽象类与接口的不同之处在于，抽象类可以包含非抽象方法，但接口中的所有方法都必须是抽象的。一个类只能继承自一个基类（无论是抽象类还是非抽象类），但它可以实现任意数量的接口。例如，如果你想创建一个从 Parent 类继承并实现两个接口（IWorkable 和 IPlayable）的 Child，你将定义类名并用逗号分隔列出基类和接口：

```
class Child : Parent, IWorkable, IPlayable
```

你实现现有接口是因为你希望类能够使用其他应用程序中已存在的方法。例如，假设你已创建一个使用接口类中 Work() 方法的 Payroll 应用程序。还假设你创建一个名为 BusDriver 的新类。如果 BusDriver 实现 IWorkable 接口，那么现有的 Payroll 程序可以使用 BusDriver 对象。另一个例子，假设你编写了一个使用 IAttackable 接口的游戏程序，该接口包含确定对象如何以及何时可以攻击的方法。当你创建 MarsAlien、Vampire 和 CivilWarSoldier 等新类，并且每个类都实现该接口时，你可以定义每个类如何攻击以及每种类型的对象如何添加到游戏中。

> 你可以将接口视为一种契约。实现接口的类必须遵守契约的规则。

初学者有时很难决定何时创建抽象基类，何时创建接口。你可以遵循以下准则：

- 通常，当你想要提供可由派生类继承的一些数据或方法，但希望子类重写你声明为抽象的某些特定方法时，你会创建抽象类。
- 当你希望派生类重写每个方法时，你会创建接口。
- 当你想要创建的类“是另一个类的子类型”时，使用基类；当你想要创建的类将“表现得像接口”时，使用接口。

既然你了解如何构建自己的接口，那么重新阅读标题为“使用类和对象”的章节中描述 IComparable 接口的章节将对你有益。

接口为你提供了一种展示多态行为的方式。如果不同的类以独特的方式实现相同的接口，那么你可以使用相同的语言以相同的方式处理每种类类型。当各种类使用相同的接口时，你就知道这些类可用的方法名称，并且 C# 类采用更统一的功能；这种一致性帮助你更轻松地理解遇到的新类。例如，如果你知道 IWorkable 接口中包含的方法名称，并且看到一个类实现 IWorkable，那么你在理解该类如何工作方面就有了先机。

## 创建和使用接口

- 1. 接口是方法（以及可能的其他成员）的集合，任何类都可以使用它，只要该类提供了覆盖接口抽象定义的定义。
- 2. 抽象类和接口的区别在于，抽象类中的所有方法都必须是抽象的，但接口可以包含非抽象方法。
- 3. 一个类只能继承自一个基类，但它可以实现任意数量的接口。

错误的陈述是 #2。抽象类和接口的相似之处在于，你无法从其中任何一个实例化具体对象。但是，抽象类可以包含非抽象方法，但接口中的所有方法都必须是抽象的。

## 使用扩展方法

编写 C# 程序时，你会不断使用类，有些是你自己编写的，更多的是由他人编写的。有时你可能希望某个类有一个对你有用的额外方法。如果你创建了原始类，你有两个选择：

- 你可以修改现有类，包括新的有用方法。
- 你可以从现有类派生一个子类，并为其提供一个新方法。

然而，有时你使用的类是由他人创建的，你可能不允许修改或扩展它们。当然，你可以创建一个包含新方法的全新类，但这将重复创建第一个类时已经完成的大量工作。在这些情况下，最好的选择是编写扩展方法。

### 扩展方法是你可以编写以添加到任何类型的方法。

例如，你在本书中一直使用预先编写的 Int32 类来声明整数。假设你为一家经常使用客户账户号码的公司工作，该公司决定在每个账户号码中添加一个额外的数字。为简单起见，假设所有账户号码都是两位数，而新的第三位数字应该是前两位数字之和的最右边数字。你可以通过创建一个名为 AccountNumber 的类（包括生成额外数字的方法），并将应用程序中每个客户账户号码的实例重新定义为 AccountNumber 对象来处理此问题。但是，如果你已经有许多将账户号码定义为整数的应用程序，你可能更愿意创建一个扩展 Int32 类的扩展方法。

图 10-36 包含一个扩展 Int32 类的方法。扩展方法中的第一个参数指定被扩展的类型，并且必须以关键字 this 开头。例如，AddCheckDigit() 方法中的第一个（也是在此情况下唯一的）参数是 this int num，如图中阴影部分所示。扩展方法必须是静态方法。在图 10-36 的 AddCheckDigit() 方法中，第一个数字通过将两位数账户号码除以 10 并取结果整数来提取，第二个数字通过取余数来提取。将这两个数字相加，并从方法中返回该和的最后一位数字。例如，如果将 49 传递给该方法，则 first 变为 4，second 变为 9，third 变为 13 的最后一位数字，即 3。然后将原始数字（49）乘以 10 并加上第三个数字，结果为 493。

```csharp
public static int AddCheckDigit(this int num)
{
    int first = num / 10;
    int second = num % 10;
    int third = (first + second) % 10;
    int result = num * 10 + third;
    return result;
}
```

### 图 10-36 AddCheckDigit() 扩展方法

扩展方法是静态的，并且必须存储在静态类中。例如，图 10-37 中的 DemoExtensionMethod 程序显示了一个应用程序，它在第一个阴影语句中声明为静态，并在第二个阴影语句中使用扩展方法。

扩展方法是 C# 3.0 中的新功能。

程序员有时会在类标头中将类定义为 sealed，例如 sealed class InventoryItem。密封类不能被扩展。例如，内置的 String 类是一个密封类。

在第 2 章中，你了解到每个 C# 内置类型（例如 int）都是 System 命名空间中某个类（例如 Int32）的别名。

当组织将额外数字附加到账户号码时，这些额外数字称为校验位。校验位有助于确保账户号码和其他数字中的所有数字都正确输入。校验位使用不同的公式计算。如果用于计算校验位的数字不正确，那么生成的校验位也可能不正确。
