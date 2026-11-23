

如前所述，日期由类 System.DateTime 表示。以下代码使用带有三个参数的 System.DateTime 构造函数（年、月、日——有关此构造函数和其他 DateTime 构造函数的详细信息，请参阅 MSDN 文档）：

```
public class Document
{
    public readonly DateTime CreationDate;

    public Document()
    {
        // Read in creation date from file. Assume result is 1 Jan 2002
        // But in general this can be different for different instances
        // of the class
        CreationDate = new DateTime(2002, 1, 1);
    }
}
```

前面代码片段中的 CreationDate 和 MaxDocuments 与其他任何字段一样处理，只不过因为它们是只读的，所以不能在构造函数之外进行赋值：

```
void SomeMethod()
{
    MaxDocuments = 10; // compilation error here. MaxDocuments is readonly
}
```

还值得注意的是，你不必在构造函数中为只读字段赋值。如果不这样做，它将保留其特定数据类型的默认值，或在声明时初始化的任何值。这既适用于静态只读字段，也适用于实例只读字段。

## 匿名类型

第 2 章“Core C#”在讨论隐式类型变量时介绍了 var 关键字。当与 new 关键字一起使用时，可以创建匿名类型。匿名类型只是一个从 object 继承的无名类。类的定义从初始化器中推断，这与隐式类型变量的情况相同。

如果你需要一个包含人名（名、中间名和姓）的对象，声明如下所示：

```
var captain = new {FirstName = "James", MiddleName = "T", LastName = "Kirk"};
```

这将生成一个具有 FirstName、MiddleName 和 LastName 属性的对象。如果你创建另一个如下所示的对象：

```
var doctor = new {FirstName = "Leonard", MiddleName = "", LastName = "McCoy"};
```

captain 和 doctor 的类型相同。例如，你可以设置 captain = doctor。

如果设置的值来自另一个对象，则可以缩写初始化器。如果你已经有一个包含 FirstName、MiddleName 和 LastName 属性的类，并且有一个名为 person 的该类实例，那么 captain 对象可以这样初始化：

```
var captain = new { person.FirstName, person.MiddleName, person.LastName };
```

person 对象的属性名将投影到名为 captain 的新对象。因此，名为 captain 的对象将具有 FirstName、MiddleName 和 LastName 属性。

这些新对象的实际类型名称未知。编译器“编造”一个类型名称，但只有编译器能够使用它。因此，你不能也不应该打算对新对象使用任何类型反射，因为你将无法获得一致的结果。

## 结构体

到目前为止，你已经了解了类如何为程序中的对象封装提供一种极佳的方式。你还了解到，类存储在堆上，这种方式在数据生命周期方面提供了更大的灵活性，但性能略有损耗。由于托管堆的优化，这种性能损耗很小。然而，在某些情况下，你真正需要的只是一个小型数据结构。在这种情况下，类提供的功能超出了你的需求，出于性能考虑，你可能更倾向于使用结构体。请看这个示例：

```
class Dimensions
{
    public double Length;
    public double Width;
}
```

这段代码定义了一个名为 Dimensions 的类，它只是存储项目的长度和宽度。也许你正在编写一个家具布置程序，让人们在计算机上尝试重新布置家具，并且你想存储每件家具的尺寸。通过将字段设为公开，看起来似乎违反了良好程序设计的规则，但关键是，你并不真的需要类的所有功能来做这件事。你只有两个数字，将它们视为一对而不是单独处理会更方便。不需要很多方法，也不需要能够从类继承，而且你当然不希望 .NET 运行时为了仅仅存储两个双精度浮点数而费劲地引入堆及其所有性能影响。

如前所述，要在代码中将类型定义为结构体而不是类，唯一需要更改的是将关键字 class 替换为 struct：

```
struct Dimensions
{
    public double Length;
    public double Width;
}
```

为结构体定义函数也与为类定义函数完全相同。以下代码演示了结构体的构造函数和属性：

```
struct Dimensions
{
    public double Length;
    public double Width;

    public Dimensions(double length, double width)
    {
        Length = length;
        Width = width;
    }

    public double Diagonal
    {
        get
        {
            return Math.Sqrt(Length * Length + Width * Width);
        }
    }
}
```

结构体是值类型，而不是引用类型。这意味着它们存储在栈上或内联（如果它们是存储在堆上的另一个对象的一部分），并且具有与简单数据类型相同的生命周期限制。

- 结构体不支持继承。
- 结构体的构造函数工作方式存在一些差异。特别是，编译器始终提供一个默认无参数构造函数，你不得替换它。
- 使用结构体时，可以指定字段在内存中的布局方式（第 14 章“Reflection”将对此进行探讨，该章涵盖特性）。

由于结构体的本意是将数据项组合在一起，你有时会发现其大部分或全部字段都声明为公开。严格来说，这违背了编写 .NET 代码的准则——根据 Microsoft 的说法，字段（const 字段除外）应始终为私有，并由公共属性封装。然而，对于简单的结构体，许多开发者仍然认为公共字段是可接受的编程实践。

以下部分将更详细地探讨结构体和类之间的一些这些差异。

## 结构体是值类型

虽然结构体是值类型，但你通常可以在语法上像对待类一样对待它们。例如，使用前一节中 Dimensions 类的定义，你可以编写：

```
Dimensions point = new Dimensions();
point.Length = 3;
point.Width = 6;
```

请注意，由于结构体是值类型，new 运算器的工作方式与类和其他引用类型不同。它不是在堆上分配内存，而是根据传递给它的参数调用相应的构造函数，初始化所有字段。确实，对于结构体，编写如下代码是完全合法的：

```
Dimensions point;
point.Length = 3;
point.Width = 6;
```

如果 Dimensions 是类，这将产生编译错误，因为 point 将包含一个未初始化的引用——一个指向无处的地址，因此你无法开始为其字段设置值。然而，对于结构体，变量声明实际上会为整个结构体在栈上分配空间，因此它已准备好接收值。不过，请注意，以下代码会导致编译错误，编译器会抱怨你正在使用未初始化的变量：

```
Dimensions point;
double D = point.Length;
```

结构体遵循与任何其他数据类型相同的规则——在使用前必须初始化所有内容。当对结构体调用了 new 运算器，或者为其所有字段分别赋值时，该结构体即被视为完全初始化。当然，作为类成员字段定义的结构体，在包含对象初始化时会自动被清零来初始化。

结构体是值类型这一事实会影响性能，不过这取决于你如何使用结构体，可能是好事也可能是坏事。从积极方面来看，为结构体分配内存非常快，因为这发生在内联或栈上。当结构体超出作用域时，移除结构体也是如此。从消极方面来看，每当你将结构体作为参数传递或将结构体赋值给另一个结构体（例如 a = b，其中 A 和 B 是结构体）时，结构体的全部内容都会被复制，而对于类，只复制引用。这将导致取决于结构体大小的性能损失，强调了保持结构体小巧的重要性。请注意，当你将结构体作为参数传递给方法时，这种复制行为也适用，你可以通过将其作为 ref 参数传递来避免这种性能损失——在这种情况下，只会传入结构体在内存中的地址，这与传递类一样快。不过，如果你这样做，请注意，这意味着被调用的方法原则上可以更改结构体的值。

