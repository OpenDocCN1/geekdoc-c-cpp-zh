

## 创建子类的语法

### 声明子类

```
public class SubclassName : BaseClassName
```

### 创建调用基类构造函数的构造函数

```
public ClassName(parameterlist) : base(parameterlist)
```

### 调用基类方法或属性

```
base.MethodName(parameterlist)
base.PropertyName
```

### 隐藏非虚方法或属性

```
public new type name
```

### 重写虚方法或属性

```
public override type name
```

### Book 类的代码

```
public class Book : Product
{
    public string Author { get; set; } // A new property

    public Book(string code, string description, string author,
        decimal price) : base(code, description, price)
    {
        this.Author = author; // Initializes the Author field after
        // the base class constructor is called.
    }

    public override string GetDisplayText(string sep)
    {
        return this.Code + sep + this.Description
            + "(" + this.Author + ")" + sep + this.Price.ToString("C");
    }
}
```

### 重写方法的另一种方式

```
public override string GetDisplayText(string sep)
{
    return base.GetDisplayText(sep) + "(" + this.Author + ")";
}
```

### 描述

- 派生类的构造函数在派生类构造函数执行之前会自动调用基类的默认构造函数。如果要调用非默认的基类构造函数，可以在声明派生类构造函数时指定要调用的构造函数。然后，可以向基类构造函数传递参数。
- 使用 base 关键字引用基类的成员。
- 使用 override 关键字重写基类的虚成员。
- 可以使用 new 关键字为基类的非虚方法或属性提供新实现。这称为隐藏。但在大多数情况下，最好使用虚方法和重写的方法及属性，以便能够受益于多态性。

## 多态性的工作原理

多态性是面向对象编程和继承中最重要的特性之一。如图 14-7 所示，多态性允许你通过引用两个对象共有的基类，将不同类型的对象视为同一类型。例如，考虑图 14-4 中介绍的 Book 和 Software 类。由于这两个类都继承自 Product 类，因此从这些类创建的对象可以视为 Product 对象。

多态性的一个好处是，你可以编写专为基类设计的通用代码。然后，可以将该代码用于从基类派生的任何类的实例。例如，图 14-4 中描述的 List<Product> 类的 Add 方法接受 Product 对象作为参数。由于 ProductList 类继承自 List<Product> 类，因此此方法也可用于 ProductList 类。而且由于 Book 和 Software 类派生自 Product 类，此 Add 方法可用于 Book 或 Software 对象。

本图中的代码示例说明了多态性一个令人困惑但很有用的方面。第一个示例显示了在 Product 基类中定义的名为 GetDisplayText 的虚方法。该方法返回包含 Code、Description 和 Price 属性的字符串。接下来的两个示例显示了 Book 和 Software 类的 GetDisplayText 方法的重写版本。Book 版本的此方法调用基类的 GetDisplayText 方法，然后将作者姓名添加到该方法返回的字符串末尾。同样，Software 版本调用基类的 GetDisplayText 方法，然后将软件版本添加到返回的字符串末尾。

本图中最后一个代码示例展示了如何使用这些类实现多态性。此代码首先创建 Book 类的实例并将其分配给名为 b 的变量。然后，它创建 Software 类的实例并将其分配给名为 s 的变量。

接下来，声明一个名为 p 的 Product 类型变量，并将 Book 对象分配给它。然后，调用 Product 类的 GetDisplayText 方法。但是，当 .NET Framework 发现 Product 类的 GetDisplayText 方法是虚方法时，它会检查 p 变量引用的是什么类型的对象。在此示例中，p 变量引用的是 Book 对象，因此它调用由 Book 类定义的 GetDisplayText 方法的重写版本。

示例随后对 Software 对象执行相同操作。首先，将此对象分配给 p 变量。然后，调用由 Product 类定义的 GetDisplayText 方法。这一次，.NET 确定该产品是 Software 对象，因此它调用由 Software 类定义的 GetDisplayText 方法的重写版本。

请注意，要使用这种类型的多态性，必须在基类成员上编写 virtual 关键字。否则，无法在派生类中重写该成员。然后，对基类成员的任何调用都会执行该成员，无论对象类型如何。

### GetDisplayText 方法的三个版本

### Product 基类中的虚 GetDisplayText 方法

```
public virtual string GetDisplayText(string sep)
{
    return code + sep + price.ToString("c") + sep + description;
}
```

### Book 类中的重写 GetDisplayText 方法

```
public override string GetDisplayText(string sep)
{
    return base.GetDisplayText(sep) + sep + author;
}
```

### Software 类中的重写 GetDisplayText 方法

```
public override string GetDisplayText(string sep)
{
    return base.GetDisplayText(sep) + sep + version;
}
```

### 使用重写方法的代码

```
Book b = new Book("C512", "Murach's C# 2012", "Joel Murach", 54.50m);
Software s = new Software("NPTK", ".NET Programmer's Toolkit",
    "4.5", 179.99m);
Product p;
p = b;
MessageBox.Show(p.GetDisplayText("\n")); // Calls Book.GetDisplayText
p = s;
MessageBox.Show(p.GetDisplayText("\n")); // Calls Software.GetDisplayText
```

### 描述

- 多态性是继承的一个特性，它允许你将从同一基类派生的不同子类的对象视为具有基类类型。例如，如果 Book 是 Product 的子类，则可以将 Book 对象视为 Product 对象。
- 如果访问基类对象的虚成员，并且该成员在该类的子类中被重写，则多态性根据对象的类型确定执行哪个成员。例如，如果调用 Product 对象的 GetDisplayText 方法，则当对象是 Book 对象时，将执行 Book 类的 GetDisplayText 方法。
- 当有两个或多个使用同一基类的派生类时，多态性最有用。它允许你编写针对基类的通用代码，而不是为每个对象类型编写特定代码。

## 产品维护应用程序的继承版本

现在你已经学习了如何创建基类和子类，以下主题将介绍使用继承的产品维护应用程序的一个版本。此版本的应用程序使用图 14-4 中描述的类。它使用一个可容纳两种不同类型产品（图书和软件）的 Products 文件。

请注意，此版本的产品维护应用程序无法与第 21 章和第 22 章中介绍的 ProductDB 类一起使用，因为那些类仅设计用于处理 Product 对象。相反，此版本的应用程序需要一个可以为 Book 和 Software 对象保存和检索数据的 ProductDB 类。虽然此处未介绍此类，但阅读第 21 章或第 22 章后，你应该不难弄清楚如何实现它。

### 产品维护应用程序的操作

图 14-8 显示了此版本产品维护应用程序的操作。如你所见，产品维护表单与你在第 12 章中看到的表单完全相同。从此表单，你可以单击“添加产品”按钮以显示“新建产品”表单，也可以在列表中选择一个产品，然后单击“删除产品”按钮来删除产品。

此应用程序与第 12 章中介绍的应用程序的主要区别在于，“新建产品”表单包含两个单选按钮。这些按钮允许用户选择是将图书还是软件产品添加到文件中。请注意，第三个文本框显示的标签会根据选中的按钮而更改。如果选中“图书”按钮，则此标签设置为“作者”。如果选中“软件”按钮，则设置为“版本”。

