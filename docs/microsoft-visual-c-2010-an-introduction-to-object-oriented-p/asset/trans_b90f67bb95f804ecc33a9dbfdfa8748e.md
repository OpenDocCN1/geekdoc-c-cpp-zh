
此格式不会删除属性原始版本中键入的任何字符；它只消除一些空白字符，将每个访问器放在单独一行上。

```
public int IdNumber {get{return idNumber;} set{idNumber = value;}}
```

C# 3.0 引入了更简洁的格式。在此版本及更高版本的 C# 中，可以按以下方式编写属性：

```
public int IdNumber {get; set;}
```

以这种格式编写的属性称为自动实现属性。属性的实现（其工作语句集）会自动为您创建，前提是 set 访问器应简单地将值分配给相应字段，而 get 访问器应简单地返回该字段。如果需要在访问器中包含自定义语句（例如对分配的值施加限制），则不能使用自动实现属性，并且只有在同时使用 get 和 set 时才能声明自动实现属性。

使用自动实现属性时，不应声明与该属性对应的字段。相应的字段由编译器生成，并带有内部名称，如果您自己编写该字段，该名称将与字段名不匹配。如果您也为属性声明一个字段，则您的字段和属性的字段引用不同的内存地址，可能导致混淆和错误。

例如，图 9-11 显示了一个 Employee 类，其中与 ID 号和薪水相关的属性不需要专门代码。在此类中，字段未显式声明；仅声明自动实现属性。该图还包含一个使用该类的简短程序，图 9-12 显示了输出。当您需要同时具备 get 和 set 功能且无需专门语句时，自动实现属性提供了便捷的快捷方式。

自动实现属性有时也称为自动属性。

不编写相应字段的指示仅适用于自动实现属性。当您编写非自动实现属性时，可以继续编写相应字段。

支持属性的字段称为其后备字段。创建属性时会编写该字段，但创建自动实现属性时不会。

```
using System;
public class CreateEmployee3
{
    public static void Main()
    {
        Employee aWorker = new Employee();
        aWorker.IdNumber = 3872;
        aWorker.Salary = 22.11;
        Console.WriteLine("Employee #{0} makes {1}",
            aWorker.IdNumber, aWorker.Salary.ToString("C"));
    }
}
class Employee
{
    public int IdNumber {get; set;}
    public double Salary {get; set;}
}
```

图 9-11 一个未声明字段且具有自动实现属性的 Employee 类，以及使用它们的程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_394_0.png)

图 9-12 CreateEmployee3 应用程序的输出

如果要使用自动实现访问器创建只读属性，可以将 set 访问器设为私有，如下所示：
public int IdNumber {get; private set;}

使用此技术，IdNumber 属性不能由其他类中的任何语句设置。但是，可以由其自身类中的方法为其赋值。较少见的是，您可能希望创建一个外部类可以设置但无法检索的属性，如下所示：
public int IdNumber {private get; set;}

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_394_1.png)

## 创建属性

- 1. 属性是类的成员，用于定义字段的设置和检索方式。
- 2. 属性包含用于检索对象字段的 set 访问器和用于设置存储值的 get 访问器。
- 3. 当您希望字段的 set 访问器将值分配给相应的类字段，而字段的 get 访问器仅返回字段值时，可以创建自动实现属性。

错误的陈述是 #2。属性包含用于设置对象字段的 set 访问器和用于检索存储值的 get 访问器。

## 关于 public 和 private 访问修饰符的更多内容

大多数时候，类数据字段是私有的，而类方法是公共的。这种技术确保数据只能以访问器提供的方式使用和更改。初学者程序员可能会将数据字段设为公共，以避免创建包含 get 和 set 访问器的属性。然而，这样做违反了面向对象编程的基本原则。数据应尽可能隐藏，并且对其访问应由设计良好的访问器控制。

虽然私有字段和公共方法及访问器是常态，但偶尔您需要创建公共字段或私有方法。请考虑图 9-13 中显示的 Carpet 类。虽然它包含多个私有数据字段，但此类还包含一个公共常量字段（阴影显示）。在三个公共属性声明之后，定义了一个私有方法（同样阴影显示）。

```
class Carpet
{
    public const string MOTTO = "Our carpets are quality-made";
    private int length;
    private int width;
    private int area;
    public int Length
    {
        get
        {
            return length;
        }
        set
        {
            length = value;
            CalcArea();
        }
    }
    public int Width
    {
        get
        {
            return width;
        }
        set
        {
            width = value;
            CalcArea();
        }
    }
    public int Area
    {
        get
        {
            return area;
        }
    }
    private void CalcArea()
    {
        area = Length * Width;
    }
}
```

图 9-13 Carpet 类

在 Carpet 类中，Area 属性不包含 set 访问器，因为不允许外部程序设置面积。相反，每当 width 或 length 更改时，都会计算面积。

例如，当您希望类的所有对象包含相同值时，可以创建公共字段。创建 Carpet 对象时

一些内置 C# 类包含有用的命名常量，例如 Math.PI（包含 pi 的值）。您无需创建 Math 对象即可使用 PI；因此，您知道它是静态的。

从图 9-13 的类来看，每个 Carpet 都有自己的 length、width 和 area，但所有 Carpet 对象都将具有相同的 MOTTO。字段 MOTTO 前面有关键字 const，表示 MOTTO 是常量。也就是说，没有程序可以更改其值。将常量设为公共并不以使对象的数据字段公开的方式违反信息隐藏，因为使用此类的程序无法更改常量的值。

在类中定义命名常量时，它始终是静态的，即使您不能将 static 关键字用作修饰符。换句话说，该字段属于整个类，而不属于类的任何特定实例。创建静态字段时，无论实例化多少个对象，整个类只存储一份副本。在客户端类中使用常量字段时，使用类名和点号，而不是对象名，例如 Carpet.MOTTO。

在本书中，您一直使用 static 来描述类的 Main() 方法。您无需创建包含 Main() 方法的任何类的对象即可使用 Main()。

图 9-14 显示了一个实例化并使用 Carpet 对象的程序，图 9-15 显示了程序执行时的结果。请注意，尽管输出语句需要一个对象来使用 Width、Length 和 Area 属性，但 MOTTO 是仅使用类名来引用的。

```
using System;
public class TestCarpet
{
   public static void Main()
   {
      Carpet aRug = new Carpet();
      aRug.Width = 12;
      aRug.Length = 14;
      Console.WriteLine("The {0} X {1} carpet ", aRug.Width, aRug.Length);
      Console.WriteLine("has an area of {0}", aRug.Area);
      Console.WriteLine("Our motto is: {0}", Carpet.MOTTO);
   }
}
```

图 9-14 TestCarpet 类

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_397_0.png)

图 9-15 TestCarpet 程序的输出
