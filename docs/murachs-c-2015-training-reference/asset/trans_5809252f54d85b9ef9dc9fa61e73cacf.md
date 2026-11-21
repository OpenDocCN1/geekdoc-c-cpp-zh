

## 声明委托的语法

```
public delegate returnType DelegateName([parameterList]);
```

## 在 ProductList 类中声明委托的代码

```
public delegate void ChangeHandler(ProductList products);
```

## 在窗体中使用委托的代码

```
public partial class frmProducts : Form
{
    // create the delegate and identify the method it uses
    ProductList.ChangeHandler myDelegate =
        new ProductList.ChangeHandler(PrintToConsole);

    // a method with the same signature as the delegate
    private static void PrintToConsole(ProductList products)
    {
        Console.WriteLine("The products list has changed!");
        for (int i = 0; i < products.Count; i++)
        {
            Product p = products[i];
            Console.WriteLine(p.GetDisplayText("\t"));
        }
    }

    private void frmProducts_Load(object sender, EventArgs e)
    {
        // create the argument that's required by the delegate
        ProductList products = new ProductList();

        // add products to the product list
        products.Add("BJWN", "Murach's Beginning Java with NetBeans",
            57.50m);
        products.Add("CS15", "Murach's C# 2015", 56.50m);

        // call the delegate and pass the required argument
        myDelegate(products);
    }
}
```

## 描述

- 委托是一种可以引用具有特定返回类型和参数列表（委托签名）的方法的类型。在声明委托时，你定义返回类型和参数。
- 要使用委托，首先创建委托对象并标识它将使用的方法。此语句通常在类级别编写，以便类的所有成员都可以使用它。然后，调用委托并传递方法所需的任何参数。
- 委托的常见用途是将事件处理程序连接到事件，以便在引发事件时调用事件处理程序。有关详细信息，请参见图 13-6。

## 如何定义和使用事件

事件是类创建的对象上发生特定操作的信号。然后，任何使用该对象的类都可以通过将事件处理程序连接到它来响应事件。图 13-6 说明了使用类似于上一图中委托的工作原理。

要定义事件，首先声明一个委托，该委托将用于引用事件的事件处理程序。这是由 ProductList 类中的第一条语句完成的。然后，如第二条语句所示，编写事件声明。此声明命名委托，后跟事件名称。在此示例中，事件声明指定 ChangeHandler 委托和 Changed 事件。

声明事件后，可以通过按名称引用它来引发该事件，如 ProductList 类的 Add 方法所示。该方法在将产品添加到列表后引发 Changed 事件。此处，this 关键字用作参数，这会导致引发事件的 ProductList 对象被传递给事件处理程序。

要响应类引发的事件，请使用类似于第二个示例中所示的代码。此代码包含一个名为 PrintToConsole 的方法，该方法将处理该事件。请注意，此事件处理程序接受由 Changed 事件传递的 ProductList 参数。

要使用此事件处理程序，首先创建引发事件的类的实例。在此示例中，创建名为 products 的 ProductList 类的实例。然后，将事件处理程序连接到事件。此处，使用 ChangeHandler 委托将 PrintToConsole 事件处理程序连接到产品列表的 Changed 事件。因此，每当对此对象引发 Changed 事件时，都将调用 PrintToConsole 方法。

在大多数情况下，你将在使用它的窗体的 Load 事件中编写连接事件处理程序的语句，如这里所示。但是，你也可以在类的构造函数中连接事件处理程序。唯一限制是，此语句必须在引发事件之前执行。如果在将事件处理程序连接到事件之前引发了事件，则事件处理程序不会执行。

## 声明事件的语法

```
public event Delegate EventName;
```

## 在 ProductList 类中声明和引发事件的代码

```
public class ProductList
{
    public delegate void ChangeHandler(ProductList products);
    public event ChangeHandler Changed; // declare the event

    public void Add(Product product)
    {
        products.Add(product);
        Changed(this); // raise the event
    }
    ...
}
```

## 在窗体中连接事件处理程序并处理事件的代码

```
ProductList products = new ProductList();

private void frmProducts_Load(object sender, System.EventArgs e)
{
    // wire the event to the method that handles the event
    products.Changed += new ProductList.ChangeHandler(PrintToConsole);
    ...
}

// the method that handles the event
private void PrintToConsole(ProductList products)
{
    Console.WriteLine("The products list has changed!");
    for (int i = 0; i < products.Count; i++)
    {
        Product p = products[i];
        Console.WriteLine(p.GetDisplayText("\t"));
    }
}
```

## 描述

- _事件_ 是类创建的对象上发生操作的信号。要创建其他类可以使用的事件，必须在类级别使用 public 访问修饰符声明该事件。然后，可以从任何需要引发事件的属性或方法中调用该事件。
- 事件声明指定将处理事件的委托及事件名称。
- 要引发事件，请按名称引用它，并编写委托所需的参数。
- 要处理来自另一个类的事件，请创建引发事件的类的实例并将其分配给类变量。然后，声明一个与委托签名匹配的事件处理程序。最后，在类构造函数中（如果类是窗体，则在 Load 事件处理程序中）将事件处理程序连接到事件。

## 如何将匿名方法和 lambda 表达式与委托和事件一起使用

使用委托时，有时可以通过使用*匿名方法*来缩短和简化代码，匿名方法只是没有名称的方法。如果方法简短且仅从一个位置调用，则尤其如此。图 13-7 显示了匿名方法的工作原理。

此图中第一个示例中的匿名方法创建了在图 13-5 中看到的 ChangeHandler 委托的实例。为此，它使用 delegate 关键字，后跟委托的参数列表和匿名方法。此匿名方法执行与 PrintToConsole 方法相同的任务。但是，由于它不需要方法签名，因此所需的代码行数较少。

如果匿名方法不需要参数，也可以省略参数声明。例如，如果 ChangeHandler 委托未定义任何参数，则可以这样创建委托：

```
ProductList.ChangeHandler myDelegate =
delegate
{
    MessageBox.Show("The products list has changed!");
};
```

C# 还包含一种与匿名方法类似的功能，称为*lambda 表达式*。编写 lambda 表达式时，省略 delegate 关键字并包含*lambda 运算符*。第一个示例中的 lambda 表达式说明了这一点。此代码执行与匿名方法相同的功能。

编写 lambda 表达式的参数列表的规则也与编写匿名方法的参数列表的规则不同。例如，如果方法只需要一个参数，则可以如这里所示省略括号。但是，如果不需要参数，或者需要两个或更多参数，则必须包含括号。

请注意，在此示例中，未为参数编码数据类型。这是因为在大多数情况下，可以从其用途推断类型。如果编码数据类型，请注意，即使列表仅包含一个参数，也必须将参数列表括在括号中。

你也可以在连接事件的语句中使用匿名方法和 lambda 表达式。此图中的第二个示例演示了此工作原理。如你所见，使用 delegate 关键字将匿名函数连接到事件，并使用 lambda 运算符将 lambda 表达式连接到事件。完成此操作后，可以使用类似于上一图中所见的语句来引发事件。

