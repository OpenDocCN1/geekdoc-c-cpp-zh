

有两种方式可以创建只读自动属性。你可以从构造函数中初始化属性，如下所示：

```
class Circle
{
    public Circle()
    {
        CircleCreatedDate = DateTime.Now;
    }

    public DateTime CircleCreatedDate { get; }
    ...
}
```

或者，你可以在声明属性时直接初始化它，如下所示：

```
class Circle
{
    public DateTime CircleCreatedDate { get; } = DateTime.Now;
    ...
}
```

请注意，如果以这种方式初始化属性，同时又在构造函数中设置其值，则构造函数提供的值将覆盖属性初始化器指定的值。请二选一，不要同时使用！

> 注意 你无法创建只写自动属性。如果尝试创建没有 get 访问器的自动属性，将会出现编译时错误。

## 使用属性初始化对象

在第 7 章中，你学习了如何定义构造函数来初始化对象。一个对象可以有多个构造函数，你可以定义带有不同参数的构造函数来初始化对象中的不同元素。例如，你可以定义一个模拟三角形的类，如下所示：

```
public class Triangle
{
    private int side1length;
    private int side2length;
    private int side3length;

    // default constructor - default values for all sides
    public Triangle()
    {
        this.side1length = this.side2length = this.side3length = 10;
    }

    // specify length for side1length, default values for the others
    public Triangle(int length1)
    {
        this.side1length = length1;
        this.side2Length = this.side3Length = 0;
    }

    // specify length for side1Length and side2Length,
    // default value for side3Length
    public Triangle(int length1, int length2)
    {
        this.side1Length = length1;
        this.side2Length = length2;
        this.side3Length = 10;
    }

    // specify length for all sides
    public Triangle(int length1, int length2, int length3)
    {
        this.side1Length = length1;
        this.side2Length = length2;
        this.side3Length = length3;
    }
}
```

根据类包含的字段数量以及你希望为初始化字段启用的各种组合，你最终可能需要编写大量构造函数。如果许多字段具有相同类型，也存在潜在问题：你可能无法为所有字段组合编写唯一的构造函数。例如，在前面的 Triangle 类中，你无法轻松添加一个仅初始化 side1Length 和 side3Length 字段的构造函数，因为它不会具有唯一签名；它将采用两个 int 参数，而初始化 side1Length 和 side2Length 的构造函数已经具有此签名。

一种可能的解决方案是定义一个接受可选参数的构造函数，并在创建 Triangle 对象时使用命名参数指定参数值。然而，更好的、更透明的解决方案是将私有字段初始化为一组默认值，并将其作为属性公开，如下所示：

```
public class Triangle
{
    private int side1Length = 10;
    private int side2Length = 10;
    private int side3Length = 10;

    public int Side1Length
    {
        set => this.side1Length = value;
    }

    public int Side2Length
    {
        set => this.side2Length = value;
    }

    public int Side3Length
    {
        set => this.side3Length = value;
    }
}
```

创建类的实例时，可以通过指定任何带有 set 访问器的公共属性的名称和值来对其进行初始化。例如，你可以创建 Triangle 对象并初始化三个边的任意组合，如下所示：

```
Triangle tr1 = new Triangle { Side3Length = 15 };
Triangle tr2 = new Triangle { Side1Length = 15, Side3Length = 20 };
Triangle tr3 = new Triangle { Side2Length = 12, Side1Length = 17 };
Triangle tr4 = new Triangle { Side1Length = 9, Side2Length = 12, Side3Length = 15 };
```

这种语法称为对象初始化器。以这种方式调用对象初始化器时，C# 编译器会生成代码，先调用默认构造函数，然后调用每个命名属性的 set 访问器，使用指定的值对其进行初始化。你也可以将对象初始化器与非默认构造函数结合使用。例如，如果 Triangle 类还提供了一个接受单个字符串参数（描述三角形类型）的构造函数，你可以调用此构造函数并初始化其他属性，如下所示：

```
Triangle tri5 = new Triangle("Equilateral triangle")
{
    Side1Length = 3,
    Side2Length = 3,
    Side3Length = 3
};
```

需要记住的重要一点是，构造函数先运行，随后设置属性。如果构造函数将对象中的字段设置为特定值，而你指定的属性会更改这些值，那么理解这种顺序非常重要。

## 自动属性和不可变性

自动属性的一个缺点是，它们必须是可变的，才能让初始化器正常工作。请回顾，对象初始化过程的工作方式是先使用构造函数实例化对象，然后在对象创建后将值写入指定的属性。如果属性是只读的（它有 get 访问器但没有 set 访问器），那么在对象实例化后尝试更改属性值将会失败，即使使用对象初始化语法也是如此。

幸运的是，C# 9.0 及更高版本提供了自动仅初始化属性来处理这种情况。你可以使用 init 访问器创建仅初始化属性。以下示例显示了一个用于捕获学校学生成绩信息的类：

```
class Grade
{
    public int StudentID { get; init; }
    public string Subject { get; init; }
    public char SubjectGrade { get; init; }
}
```

你可以创建一个新的 Grade 对象并像以前一样初始化其值：

```
var grade1 = new Grade() { StudentID = 1, Subject = "Math", SubjectGrade = 'A' };
```

但是，任何尝试修改对象中字段的操作都会导致编译器错误：

```
grade1.SubjectGrade = 'B'; // Causes the compiler error:
// Init-only property or indexer 'Grade.SubjectGrade'
// can only be assigned in an object initializer
```

在下一个练习中，你将定义一个用于建模正多边形的类，该类包含自动属性，用于提供关于多边形包含的边数和这些边长度的信息。在此练习中，你将实现 get 和 set 访问器。你将在本章最后一部分看到 init 访问器的实际应用。

## 定义自动属性并使用对象初始化器

- 1. 在 Visual Studio 2022 中，打开 AutomaticProperties 解决方案，该解决方案位于你的文档文件夹中的 \Microsoft Press\CSBS\Chapter 15\AutomaticProperties 文件夹中。AutomaticProperties 项目包含 Program.cs 文件，该文件定义了 Program 类及其 Main 和 doWork 方法，你在以前的练习中见过它们。

- 2. 在“解决方案资源管理器”中，右键单击 AutomaticProperties 项目，指向“添加”，然后选择“类”以打开“添加新项 - AutomaticProperties”对话框。

- 3. 在“名称”框中，键入 Polygon.cs，然后选择“添加”。包含 Polygon 类的 Polygon.cs 文件将被创建并添加到项目中，并在“代码和文本编辑器”窗口中显示。

- 4. 将自动属性 NumSides 和 SideLength 添加到 Polygon 类中，如下面的粗体所示：
```
class Polygon
{
    public int NumSides { get; set; }
    public double SideLength { get; set; }
}
```

- 5. 将以下显示为粗体的默认构造函数添加到 Polygon 类中：
```
class Polygon
{
    ...
    public Polygon()
    {
        this.NumSides = 4;
        this.SideLength = 10.0;
    }
}
```

此构造函数使用默认值初始化 NumSides 和 SideLength 字段。在此练习中，默认多边形是边长为 10 个单位的正方形。

