

![](img/eb7f478c8faf5839c481ed4df6f56c8b_943_0.png)

图 20-32 BuildAndSearchListWithInt 程序的典型执行

## 在 LIST<T> 中使用的对象创建

接下来，你将创建一个 Car 类，以演示创建 Car 的 List<T>。

### 创建用于在 List<T> 中使用的对象的类：

- 1. 在文本编辑器中打开一个新文件，并创建一个包含 Make、Model 和 Price 属性的 Car 类。

```csharp
public class Car
{
    public string Make {get; set;}
    public string Model {get; set;}
    public double Price {get; set;}
}
```

- 2. 为 Car 类创建两个构造函数。一个是默认构造函数，另一个需要所有三个 Car 数据字段的值：

```csharp
public Car() : this("", "", 0)
{
}
```

```csharp
public Car(string make, string model, double price)
{
    Make = make;
    Model = model;
    Price = price;
}
```

**注意**
你在第 7 章中学习了使用 this 引用从一个构造函数创建另一个构造函数的代码节省技术。

- 3. 为 Car 类创建一个 ToString() 方法，以便它重写 object 类版本并返回有用的 Car 信息。

```csharp
public override string ToString()
{
    return(Make + " " + Model + " $" + Price);
}
```

- 4. 为 Car 类创建一个 DataEntry() 方法。它提示用户并接受每个 Car 字段的数据。然后为 Car 类添加一个右花括号。

```csharp
public void DataEntry()
{
    Console.Write("Enter the make >> ");
    Make = Console.ReadLine();
    Console.Write("Enter the model >> ");
    Model = Console.ReadLine();
    Console.Write("Enter the price >> ");
    Price = Convert.ToDouble(Console.ReadLine());
}
```

- 5. 将文件另存为 Car.cs。

## 修改生成和搜索程序以使用对象的 LIST<T>

接下来，你将对 BuildAndSearchListWithInt 程序进行小幅修改，以便它可以使用你自己的 Car 对象而不是整数。这将帮助你理解 List<T> 类可以处理所有数据类型。

要修改 BuildAndSearchListWithInt 程序，以便它可以使用 Car 对象：

- 1. 在文本编辑器中打开 BuildAndSearchListWithInt.cs 文件。进行图 20-33 中显示的阴影更改。更改非常小。对 int 的引用更改为 Car，DataEntry() 方法的调用方式不同，因为它是 Car 类的成员，谓词方法中的比较使用 Car 的价格来进行小于 2000 的比较。

```csharp
using System;
using System.Collections.Generic;
public class BuildAndSearchListWithCar
{
    public static void Main()
    {
        List<Car> items = new List<Car>();
        List<Car> sublist = new List<Car>();
        string continueString = "y";
        Console.Write("Do you want to add an item? y or n >> ");
        continueString = Console.ReadLine();
        while(!continueString.Equals("n"))
        {
            Car item = new Car();
            item.DataEntry();
            items.Add(item);
            Console.Write("Do you want to add an item? y or n >> ");
            continueString = Console.ReadLine();
        }
        Console.WriteLine("*****************************");
        foreach(Car item in items)
        {
            Console.WriteLine(" " + item);
        }
        Console.WriteLine("Count: {0}", items.Count);
        Console.WriteLine("*****************************");
        sublist = items.FindAll(LowerThan2000);
        Console.WriteLine("Items under 2000");
        foreach(Car item in sublist)
        {
            Console.WriteLine(" " + item);
        }
        Console.WriteLine("Count: {0}", sublist.Count);
    }
    public static bool LowerThan2000(Car car)
    {
        bool result = false;
        if(car.Price < 2000)
            result = true;
        return result;
    }
}
```

图 20-33 BuildAndSearchListWithCar 程序

- 2. 将文件另存为 BuildAndSearchListWithCar.cs。然后编译并执行它。输入你想要的任意数量汽车的数据，然后检查输出。图 20-34 显示了一个典型执行。该程序的操作与你之前创建的整数版本非常相似。因为你已经编写了可用于在整数列表中显示、计数和查找项目的代码，因此将这些功能转移到 Car 列表很简单。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_946_0.png)

图 20-34 BuildAndSearchListWithCar 程序的典型执行

## 创建更有用的谓词

编写一个确定值是否小于 2000 的方法并不十分灵活。当然，到你的编程经验的这个阶段，你可以看到创建一个方法来比较 List<T> 元素与用户请求的任何值（而不仅仅是 2000）的优势。问题是，谓词方法不能接受除保存 List<T> 中使用的 T 数据类型的对象之外的参数，因此你无法将截止值传递给谓词方法。这个问题至少有两种可能的解决方案：

> 你可以在谓词方法中提示用户输入最大值。这样，就不需要将值传递给该方法。但是，调用方法无法知道或显示该值，因为谓词方法必须返回 bool 且无法返回用户输入的值。

> 你可以在包含类中声明一个最大值变量作为类变量。然后类的所有方法都可以访问它，你可以在 Main() 方法中提示用户输入值，但在谓词方法中将其用作子列表包含的截止点。你将在以下步骤中采用这种方法。

要修改生成和搜索程序，使子列表包含的截止值为变量：

- 1. 在文本编辑器中打开 BuildAndSearchListWithCars.cs 文件。立即将其另存为 BuildAndSearchListWithCar2.cs。

- 2. 将类名更改为 BuildAndSearchListWithCar2。

- 3. 在类标题之后、Main() 方法标题之前，添加 max 的声明：static double max;

- 4. 在程序中显示第二组星号的行之后，添加这些行以提示并接收搜索的最大值：Console.Write("Enter a maximum value for the search >> "); max = Convert.ToDouble(Console.ReadLine());

- 5. 修改 FindAll() 的调用，以调用名为 LowerThan() 而不是 LowerThan2000() 的方法：sublist = items.FindAll(LowerThan);

- 6. 将显示“Items under 2000”的语句修改为以下更灵活的版本：Console.WriteLine("Items under {0}", max);

- 7. 将 LowerThan2000() 方法的标题更改为方法名仅为 LowerThan()：public static bool LowerThan(Car car)

- 8. 在方法中，将 if 语句更改为使用变量而不是常量 2000：if (car.Price < max)

- 9. 要么将 Car.cs 文件的文本添加到 BuildAndSearchListWithCar2.cs 程序文件的末尾，要么添加一个导入语句以将其包含在程序中。保存并编译 BuildAndSearchListWithCar2.cs 文件并执行程序。图 20-35 显示了一个典型执行，在其中你可以为 FindAll() 搜索输入任何截止值。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_947_0.png)

图 20-35 BuildAndSearchListWithCar2 程序的典型执行

## 章节摘要

- 使用持有对象的结构很方便，但性能较差，因为需要进行强制转换、向下转换、装箱和取消装箱。此外，不提供编译时安全性。泛型在创建可以处理任何对象类型的结构的灵活性和检查正确数据类型的安全性之间提供了一种折中方案。

- 当方法内的编程逻辑相同时，编写多个重载版本效率低下。相反，你可以编写一个可用于任何数据类型的泛型方法。要创建泛型方法，你需要包含一个类型参数列表，即位于泛型方法名称后面的尖括号之间的泛型数据类型列表。唯一的要求是传递给方法的数据类型与方法内编码的所有语句配合使用。

- 当编译器遇到对泛型方法的调用时，它使用类型推断从参数类型确定方法中的泛型类型。当你编译泛型 C# 代码时，编译器将其转换为 IL，其中包含在调用方法时将使用的实际数据类型的占位符。这消除了如果你的方法唯一版本接受对象引用时，简单数据类型所需的装箱。当你调用泛型方法时，可以使用显式类型参数来指示应使用的确切类型；在方法名和包含参数列表的括号之间插入尖括号内的类型名。

- 泛型类型参数可用于声明方法中的参数类型、返回类型和局部变量类型。你只能在类型参数列表中声明一次类型参数，但该类型参数可以在方法的参数列表中出现任意次数。你还可以声明多个类型参数以表示同一方法中的不同类型。

- 像其他方法一样，泛型方法可以重载。当你在程序中创建多个泛型方法时，可以重复使用类型参数名称。当你重载泛型方法时，存在创建模糊方法调用的风险，就像重载非泛型方法时一样。你可以用非泛型方法重载泛型方法，即使它们具有相同数量的参数。

- 除非泛型方法中的每个操作都可以在任何数据类型上执行，否则该方法将无法编译。当类实现接口时，保证包含特定方法。类型约束是限制可以提供给泛型参数的参数类型的子句。你可以使用逗号分隔的列表对类型参数应用多个约束。

- 泛型类描述不特定于数据类型的类。泛型类的声明在类名后面的尖括号中包含类型参数列表。你也可以对其类型参数包含约束。

- C# 库在 System.Collections.Generic 命名空间中包含 List<T> 类；该命名空间包含多个类，允许你创建强类型数据集合。List<T> 类允许你使用索引访问单个元素，因此它像数组一样操作。该类包含近 40 个有用方法，包括用于搜索和排序包含列表的方法。

