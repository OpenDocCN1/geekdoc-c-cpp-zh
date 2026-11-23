

| 成员 | 描述 |
| :--- | :--- |
| 析构函数 | 析构函数或终结器的语法与构造函数的语法相似，但当 CLR 检测到对象不再需要时会调用它们。它们与类同名，前面加波浪号 (~)。无法精确预测终结器何时会被调用。终结器在第 17 章“托管和非托管内存”中讨论。 |
| 类型 | 类可以包含内部类。如果内部类型仅与外部类型一起使用，这很有趣。 |

让我们深入了解类成员。

## 字段

字段是与类关联的任何变量。您在上一个示例中已经在 PhoneCustomer 类中见过字段的使用。

实例化 PhoneCustomer 对象后，可以使用 object.FieldName 语法访问这些字段，如本示例所示：

```csharp
var customer1 = new PhoneCustomer();
customer1.FirstName = "Simon";
```

常量可以以与变量相同的方式与类关联。使用 const 关键字声明常量。如果将其声明为 public，则可以从类外部访问它：

```csharp
class PhoneCustomer
{
    public const string DayOfSendingBill = "Monday";
    public int CustomerID;
    public string FirstName;
    public string LastName;
}
```

### 只读字段

为确保对象的字段不可更改，可以使用 readonly 修饰符声明字段。带有 readonly 修饰符的字段只能从构造函数赋值，这与 const 修饰符不同。使用 const 修饰符时，编译器会在变量使用的每个位置将其替换为其值。编译器已经知道常量的值。只读字段在运行时从构造函数赋值。与 const 字段不同，只读字段可以是实例成员。若要将只读字段用作类成员，需要向该字段分配 static 修饰符。

假设您有一个编辑文档的程序，出于许可原因，您希望限制可以同时打开的文档数量。还假设您正在销售不同版本的软件，客户有可能升级其许可证以同时打开更多文档。显然，这意味着您不能在源代码中硬编码最大数量。您可能需要一个字段来表示最大数量。每次启动程序时，都必须读取该字段——也许是从某个文件存储中读取。因此，您的代码可能如下所示：

```csharp
public class DocumentEditor
{
    private static readonly uint a_maxDocuments;
    static DocumentEditor()
    {
        a_maxDocuments = DoSomethingToFindOutMaxNumber();
    }
}
```

在这种情况下，该字段是 static 的，因为程序的每个运行实例只需存储一次最大文档数量。这就是为什么该字段在静态构造函数中初始化。如果您有一个实例只读字段，则会在实例构造函数中初始化它。例如，您编辑的每个文档可能都有一个创建日期，您不希望用户更改它（因为那将是重写过去）。

如前所述，数据由 System.DateTime 类表示。以下代码使用 DateTime 结构在构造函数中初始化 _creationTime 字段。Document 类初始化后，创建时间将无法再更改：

```csharp
public class Document
{
    private readonly DateTime _creationTime;
    public Document()
    {
        _creationTime = DateTime.Now;
    }
}
```

先前代码片段中的 _creationDate 和 s_MaxDocuments 与其他任何字段一样处理，只是它们是只读的，这意味着它们不能在构造函数之外赋值：

```csharp
void SomeMethod()
{
    s_MaxDocuments = 10; // compilation error here. MaxDocuments is readonly
}
```

值得注意的是，您不必在构造函数中为只读字段赋值。如果不赋值，该字段将保留其特定数据类型的默认值，或在声明时初始化的任何值。这适用于静态和实例只读字段。

最好不要将字段声明为 public。如果更改类的公共成员，则每个使用该公共成员的调用者都需要更改。例如，如果您想在新版本中引入对最大字符串长度的检查，则需要将公共字段更改为属性。使用公共字段的现有代码必须重新编译才能使用此属性（尽管从调用者角度看，属性的语法看起来相同）。如果您改为在现有属性中更改检查，则调用者不需要重新编译即可使用新版本。

最佳实践是将字段声明为 private，并使用属性来访问字段，如下一节所述。

## 属性

属性的理念是，它是一个方法或一对方法，伪装成字段。让我们将上一个示例中的名字字段更改为变量名为 _firstName 的私有字段。名为 FirstName 的属性包含 get 和 set 访问器，用于获取和设置后备字段的值。

```csharp
class PhoneCustomer
{
    private string _firstName;
    public string FirstName
    {
        get
        {
            return _firstName;
        }
        set
        {
            _firstName = value;
        }
    }
    //...
}
```

get 访问器不接受参数，并且必须返回与声明的属性相同的类型。set 访问器也不应指定任何显式参数，但编译器假设它接受一个参数，该参数再次为相同类型，并称为 value。

让我们看另一个使用不同命名约定的示例。以下代码包含名为 Age 的属性，它设置名为 age 的字段。在此示例中，age 被称为属性 Age 的后备变量：

```csharp
private int age;
public int Age
{
    get
    {
        return age;
    }
    set
    {
        age = value;
    }
}
```

请注意此处使用的命名约定。您利用 C# 的区分大小写特性，使用相同的名称——公共属性使用 Pascal 大小写，等效的私有字段（如果有）使用 camel 大小写。在早期的 .NET 版本中，微软 C# 团队偏好这种命名约定。最近，他们将命名约定切换为用下划线作为字段名的前缀。这提供了一种非常方便的方式来区分字段和局部变量。

> 注意 微软团队使用其中一种命名约定。对于使用类型的私有成员，.NET 没有严格的命名约定。但是，在团队内部应使用相同的约定。.NET Core 团队已切换为使用下划线作为字段前缀，这是本书在大多数地方使用的约定（请参阅 https://github.com/dotnet/corefx/blob/master/Documentation/coding-guidelines/coding-style.md）。

### 表达式主体属性访问器

随着 C# 7，您还可以将属性访问器编写为表达式主体成员。例如，先前显示的属性 FirstName 可以使用 => 编写。此新功能减少了编写花括号的需要，并且 get 访问器中省略了 return 关键字。

```csharp
private string _firstName;
public string FirstName
{
    get => _firstName;
    set => _firstName = value;
}
```

使用表达式主体成员时，属性访问器的实现只能由单个语句组成。

### 自动实现的属性

如果属性的 set 和 get 中没有任何逻辑，则可以使用自动实现的属性。自动实现的属性会自动实现后备成员变量。先前 Age 示例的代码将如下所示：

```csharp
public int Age { get; set; }
```

