

Carpet 类包含一个名为 CalcArea() 的私有方法。当你查看图 9-14 中 TestCarpet 类的代码时，请注意 Width 和 Length 是使用赋值运算符设置的，但 Area 不是。TestCarpet 类可以对 Width 和 Length 进行赋值，因为这些属性是公共的。但是，你不希望客户端程序为 Area 赋值，因为赋值的值可能与 Width 和 Length 的值不一致。因此，Area 属性是只读属性——它不包含 set 访问器，且不允许客户端进行赋值。相反，每当设置 Width 或 Length 属性时，私有 CalcArea() 方法会从访问器中被调用。CalcArea() 方法定义为私有，是因为像 TestCarpet 这样的客户端类没有理由调用 CalcArea()。Carpet 类自己的访问器只有在为 Length 或 width 字段分配了有效值后才应调用 CalcArea()。当方法应仅由类内部的其他方法或访问器调用，而不由外部类调用时，你会将该方法创建为私有。

程序员创建私有方法的频率可能高于创建公共数据字段的频率。一些程序员认为，最佳风格是使用公共方法，这些方法只不过是一系列带有描述性名称的方法调用。然后，实际执行工作的方法全部都是私有的。

## 关于 public 和 private 访问修饰符的更多内容

- 1. 良好的面向对象技术要求数据通常应被隐藏，并且对其访问应由设计良好的访问器控制。
- 2. 虽然私有字段、方法和访问器是常态，但偶尔你需要创建它们的公共版本。
- 3. 当你在类中定义命名常量时，它始终是静态的；也就是说，该字段属于整个类，而不属于类的任何特定实例。

## 理解 this 引用

创建类时，计算机内存中只存储一份类代码。但是，你最终可能会从该类创建成千上万个对象。创建每个对象时，你都要为该对象的每个实例变量提供存储空间。例如，图 9-16 显示了 Book 类的一部分，该类仅包含三个字段、一个用于 title 字段的属性以及一个广告消息方法。当你声明多个 Book 对象时，如下面的语句所示，每个 Book 对象都需要为其 title、numPages 和 price 分配独立的内存位置：

```
Book myBook = new Book();
Book yourBook = new Book();
```

```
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

图 9-16 部分开发的 Book 类

功能完整的 Book 类很可能会包含其他数据字段的属性。此版本排除了这些属性，以保持示例简短。

编译 Book 类时，你会收到警告，指出 price 字段和字段从未被使用。此遗漏对于此演示程序是有意为之的。

对象的非静态字段称为“实例变量”，因为每个对象实例都有一个存储版本。

存储单个 Book 对象需要为三个独立字段分配存储空间；图书馆或零售书店使用的 Book 对象的存储需求将大得多，但却是必要的——每个 Book 都必须能够“保存”其自己的数据，包括出版商、出版日期、作者、ISBN 等等。如果每个 Book 对象还需要类中每个属性和方法的副本，存储需求将成倍增加。每个 Book 需要空间来存储其唯一的标题和其他数据是合理的，但由于每个 Book 都使用相同的方法，存储多个副本是浪费且不必要的。

幸运的是，每个 Book 对象不需要存储每个属性和方法的副本。无论你调用 myBook.AdvertisingMessage() 还是 yourBook.AdvertisingMessage()，你都会访问同一个 AdvertisingMessage() 方法。但是，这两个方法调用之间必须存在差异，因为每个调用在其消息中显示不同的标题。差异在于传递给每个实例方法和属性访问器的隐式（或不可见）引用。隐式传递的引用是 **this 引用**。this 引用是方法所适用对象的地址。当你调用 myBook.AdvertisingMessage() 方法时，你会自动将 this 引用传递给该方法，以便该方法知道要使用哪个 Book 实例。

只有非静态方法接收 this 引用。非静态方法是实例方法——它们可以针对每个对象以不同且适当的方式工作——因此它们接收 this 引用是合理的。

你可以在实例方法或属性中显式引用 this 引用，如图 9-17 所示。当你在 Book 类方法或访问器中引用 Title（或 title）时，你指的是“此” Book 的 title 字段——即你在方法调用中使用名称的 Book，可能是 myBook 或 yourBook。使用图 9-17 中的阴影关键字不是必需的；图 9-16 中显示的方法的你的版本（其中 this 被隐含但未显式编写）同样有效。图 9-18 显示了使用 Book 类的应用程序，图 9-19 显示了输出。

```
class Book
{
    private string title;
    private int numPages;
    private double price;
    public string Title
    {
        get
        {
            return this.title;
        }
        set
        {
            this.title = value;
        }
    }
    public void AdvertisingMessage()
    {
        Console.WriteLine("Buy it now: {0}", this.Title);
    }
}
```

图 9-17 方法中显式使用 this 引用的 Book 类

```
using System;
public class CreateTwoBooks
{
    public static void Main()
    {
        Book myBook = new Book();
        Book yourBook = new Book();
        myBook.Title = "Silas Marner";
        yourBook.Title = "The Time Traveler's Wife";
        myBook.AdvertisingMessage();
        yourBook.AdvertisingMessage();
    }
}
```

图 9-18 声明两个 Book 对象的程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_401_0.png)

图 9-19 CreateTwoBooks 程序的输出

图 9-17 中的 Book 类在未添加显式 this 引用的情况下也能正常工作。但是，你应该意识到 this 引用始终存在，在幕后工作，即使你没有编写它。有时，你可能希望在方法中包含 this 引用以提高清晰度，这样读者就不会怀疑你何时在引用类实例变量。

偶尔，你可能需要显式编写 this 引用。例如，考虑图 9-20 中缩写的 Book 类。程序员为字段和使用该字段的方法的参数选择了相同的标识符。为了区分两者，该字段必须作为 this.price 引用。图 9-20 中 SetPriceAndTax() 方法中对 price 的所有引用（未使用 this）都是对局部参数的引用。如果该方法包含语句 price = price，则参数的值将被赋给其自身，而类的字段永远不会被设置。

观看视频“this 引用”。

```
class Book
{
    private double price;
    private double tax;
    public void SetPriceAndTax(double price)
    {
        const double TAX = 0.07;
        this.price = price;
        tax = price * TAX;
    }
}
```

图 9-20 必须显式使用 this 引用的 Book 类

## 理解 this 引用

- 1. 隐式（或不可见）的 this 引用会传递给类中的每个实例方法和属性访问器；实例方法和属性是非静态的。
- 2. 你可以在实例方法或属性中显式引用 this 引用。
- 3. 虽然 this 引用存在于每个实例方法中，但你永远不能在方法中引用它。

错误的陈述是 #3。有时，你可能希望在方法中包含 this 引用以提高清晰度，这样读者就不会怀疑你何时在引用类实例变量。

## 理解构造函数

当你创建 Employee 这样的类，并使用 Employee aWorker = new Employee(); 这样的语句实例化对象时，你实际上是在调用 C# 提供的名为 Employee() 的方法。构造函数是实例化（创建对象实例）的方法。如果你不为类编写构造函数，那么你创建的每个类都会自动提供一个无参数的公共构造函数。无参数的构造函数是类的默认构造函数。自动创建的名为 Employee() 的构造函数会建立一个标识符为 aWorker 的 Employee，并为 Employee 的数据字段提供以下初始值：

