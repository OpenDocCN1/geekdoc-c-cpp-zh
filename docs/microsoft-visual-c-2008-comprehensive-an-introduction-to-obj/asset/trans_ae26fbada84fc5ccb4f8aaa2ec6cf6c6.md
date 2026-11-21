

## 非常用情况：公共字段和私有方法

大多数时候，类的数据字段是私有的，类的方法是公共的。这种技术确保数据只能通过你的访问器提供的方式来使用和更改。请注意，程序员可能会将数据字段设为公共，以避免创建包含 get 和 set 访问器的属性。例如，图 7-11 显示了一个包含两个公共字段的 Desk 类。由于字段是公共的，不需要 get 或 set 访问器。实例化 Desk 的程序可以设置和检索字段中的值，而无需“费心”处理如果字段是私有的才需要的访问器。虽然它易于使用，但图 7-11 中的 Desk 类违反了面向对象编程的一个基本原则。即，数据应尽可能隐藏，并且对其的访问应由设计良好的访问器控制。

```csharp
using System;
class Desk
{
    public string wood;
    public int drawers;
}
public class TestDesk
{
    public static void Main()
    {
        Desk myDesk = new Desk();
        myDesk.wood = "mahogany"; // notice wood and drawers
        myDesk.drawers = 4; // are accessed directly
        Console.WriteLine("My {0} desk has {1} drawers",
            myDesk.wood, myDesk.drawers);
    }
}
```

图 7-11 设计不良的 Desk 类及其实例化 Desk 的程序

虽然私有字段、公共方法和访问器是常态，但你偶尔需要创建公共字段或私有方法。请考虑图 7-12 中显示的 Carpet 类。虽然它包含多个私有数据字段，但该类还包含一个公共数据字段（阴影显示）。在三个公共属性声明之后，定义了一个私有方法（同样阴影显示）。

```csharp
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

图 7-12 Carpet 类

> 注意 在 Carpet 类中，Area 属性不包含 set 访问器，因为不允许外部程序设置面积。相反，每当 width 或 Length 更改时，都会计算面积。

例如，当你希望类的所有对象都包含相同值时，可以创建公共数据字段。当你从图 7-12 中的类创建 Carpet 对象时，每个 Carpet 都有自己的 length、width 和 area，但所有 Carpet 对象都有相同的 MOTTO。字段 MOTTO 前面有关键字 const，表示 MOTTO 是常量。即，没有程序可以更改其值。当你在类中定义命名常量时，它始终是 static。即，该字段属于整个类，而不属于类的任何特定实例。当你创建静态字段时，无论实例化多少个对象，整个类只存储一份副本。另一方面，非静态字段存在多个副本——每个实例化的对象一个。当你使用常量字段时，使用类名而不是对象名。类名后跟一个点和常量名，例如 Carpet.MOTTO。

> 在本书中，你一直在学习如何描述类的 static Main() 方法。你不需要创建包含 Main() 方法的任何类的对象即可使用 Main()。

> 你在第 2 章中学习了如何创建命名常量，并了解命名常量（如 MOTTO）的标识符通常大写。某些内置 C# 类包含有用的命名常量，例如 Math.PI，其中包含 pi 的值。你不需要创建 Math 对象来使用 PI；因此，你知道它是 static。

图 7-13 显示了一个实例化并使用 Carpet 对象的程序，图 7-14 显示了程序执行时的结果。请注意，虽然 write 语句需要一个对象来使用 Width、Length 和 Area，但 MOTTO 仅使用类名来引用。

```csharp
using System;
public class TestCarpet
{
   public static void Main()
   {
      Carpet aRug = new Carpet();
      aRug.Width = 12;
      aRug.Length = 14;
      Console.Write("The {0} X {1} carpet ", aRug.Width, aRug.Length);
      Console.WriteLine("has an area of {0}", aRug.Area);
      Console.WriteLine("Our motto is: {0}", Carpet.MOTTO);
   }
}
```

图 7-13 TestCarpet 类

![](img/eb7f478c8faf5839c481ed4df6f56c8b_292_0.png)

图 7-14 TestCarpet 程序的输出

Carpet 类包含一个名为 CalcArea() 的私有方法。当你检查图 7-13 中 TestCarpet 类的代码时，请注意，Width 和 Length 是使用赋值运算符设置的，但 Area 不是。TestCarpet 类可以对 Width 和 Length 进行赋值，因为这些属性是公共的。但是，你不希望客户端程序给 Area 赋值，因为赋值可能与 Width 和 Length 的值不一致。因此，Area 属性是只读属性——它不包含 set 访问器，且不允许客户端进行赋值。相反，每当设置 Width 或 Length 属性时，都会从访问器中调用私有 CalcArea() 方法。CalcArea() 方法定义为私有，因为像 TestCarpet 这样的客户端类没有理由调用 CalcArea()。Carpet 类自己的访问器只有在向 length 或 width 字段分配了有效值后才应调用 CalcArea()。当方法应仅由类内的其他方法或访问器调用，而不由外部类调用时，你会将方法创建为私有。

程序员创建私有方法的频率可能高于创建公共数据字段。有些程序员认为，最佳风格是使用公共方法，这些方法只不过是一系列带有描述性名称的方法调用。然后，实际执行工作的方法全部是私有的。

## 二真一假：非常用情况：公共字段和私有方法

- 1. 良好的面向对象技术要求数据通常应隐藏，并且对其的访问应由设计良好的访问器控制。
- 2. 虽然私有字段、方法和访问器是常态，但你偶尔需要创建它们的公共版本。
- 3. 当你在类中定义命名常量时，它始终是 static；即，该字段属于整个类，而不属于类的任何特定实例。

谎言陈述是 #2。虽然私有字段和公共方法及访问器是常态，但你只需偶尔创建公共字段或私有方法。

## 理解 this 引用

创建类后，你最终可能会从该类创建成千上万个对象。创建每个对象时，你都会为对象的每个实例变量提供存储空间。例如，图 7-15 显示了 Book 类的一部分，该类仅包含三个字段、一个用于 title 字段的属性和一个广告消息方法。当你声明多个 Book 对象时，如以下语句所示，每个 Book 对象都需要为其 title、numPages 和 price 分配单独的内存位置：

```csharp
Book myBook = new Book();
Book yourBook = new Book();
```

```csharp
class Book
{
   private string title;
   private int numPages;
   private double price;
   public string Title
   {
      get
      {
         return title;
      }
      set
      {
         title = value;
      }
   }
   public void AdvertisingMessage()
   {
      Console.WriteLine("Buy it now: {0}", Title);
   }
}
```

> 一个完整开发的 Book 类将包含这些数据字段的属性。此版本排除了这些属性，以保持示例简短。

图 7-15 部分开发的 Book 类

> 当你编译 Book 类时，会收到 numPages 和 price 字段从未使用过的警告。此遗漏是出于此演示程序的目的而故意的。

存储单个 Book 对象需要为三个独立字段分配存储空间；图书馆或零售书店使用的 Book 对象的存储需求将大得多，但却是必需的——每个 Book 必须能够“保存”自己的数据，包括出版商、出版日期、作者、ISBN 等等。如果每个 Book 对象还需要类中每个属性和方法的副本，存储需求将成倍增加。每个 Book 需要空间来存储其唯一的 title 和其他数据是合理的，但由于每个 Book 都使用相同的方法，存储多个副本是浪费且不必要的。

> 对象的非 static 字段称为“实例变量”，因为每个对象实例都有存储空间。

幸运的是，每个 Book 对象不需要存储每个属性和方法的副本。无论你调用 myBook.AdvertisingMessage() 还是 yourBook.AdvertisingMessage()，你都访问同一个 AdvertisingMessage() 方法。但是，两个方法调用之间必须存在差异，因为每个方法在其消息中显示不同的 title。差异在于传递给每个实例方法和属性访问器的隐式（或不可见）引用。隐式传递的引用是 this 引用。当你调用 myBook.AdvertisingMessage() 方法时，你会自动将 this 引用传递给该方法，以便该方法知道要使用 Book 的哪个实例。

> 只有非 static 方法接收 this 引用。非 static 方法是实例方法——它们可以针对每个对象以不同且适当的方式工作——因此它们接收 this 引用是合理的。

