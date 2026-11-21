

你将在本章的下一节中学习如何创建带参数的构造函数。

- 数值字段设置为 0（零）。
- 字符字段设置为 '\0'。
- 布尔字段设置为 false。
- 引用，例如字符串字段或任何其他对象字段，设置为 null（或空）。

使用构造函数初始化的对象的值称为对象的默认值。

如果你不希望 Employee 的字段保存这些默认值，或者在创建 Employee 时想要执行其他任务，可以编写自己的构造函数来替换自动提供的版本。你编写的任何构造函数都必须与其类同名，且构造函数不能有返回类型。例如，如果你创建一个包含 Salary 属性的 Employee 类，并且希望每个新 Employee 对象的薪水均为 300.00，可以为 Employee 类编写如下构造函数：

```
Employee()
{
   Salary = 300.00;
}
```

假设薪水字段已定义 Salary 属性，则任何实例化的 Employee 都将具有 300.00 的默认薪水值。

可以在构造函数中编写任何语句。例如，可以执行算术运算或显示消息。但是，构造函数最常见的任务是初始化字段。

如果创建的类中有一个或多个字段从未被赋值，编译器将发出警告，指出相关字段将保存默认值。

## 向构造函数传递参数

可以创建构造函数，以确保类的所有对象在其数据字段中都使用相同的值进行初始化。或者，可以通过编写接收一个或多个参数的构造函数来创建具有唯一字段值的对象。然后，可以使用参数值为单个对象实例化设置属性或字段。

例如，考虑一个包含两个数据字段、一个构造函数和一个自动实现属性的 Employee 类，如图 9-21 所示。其构造函数将 9.99 分配给每个可能实例化的 Employee 的 PayRate。每次使用类似 Employee partTimeWorker = new Employee() 的语句创建 Employee 对象时，即使从未使用其他数据赋值方法，也能确保 Employee 的 PayRate 保存默认值。

```
class Employee
{
   private int idNumber;
   private string name;
   public Employee()
   {
      PayRate = 9.99;
   }
   public double PayRate {get; set;}
   // Other class members can go here
}
```

图 9-21 带无参数构造函数的 Employee 类

图 9-21 中的构造函数是一个**无参数构造函数**——即不接受任何参数的构造函数。换句话说，它是默认构造函数。作为替代方案，你可以选择为每个 Employee 创建具有不同初始 PayRate 值的 Employees。要完成此任务，可以向构造函数传递一个薪资率。图 9-22 显示了一个接收参数的 Employee 构造函数。使用类似以下的语句将一个整数传递给 Employee 构造函数：

```
Employee partTimeWorker = new Employee(12.50);
```

当构造函数执行时，方法调用中用作实际参数的 double 会被传递给 Employee() 并分配给 Employee 的 PayRate。

```
public Employee(double rate)
{
   PayRate = rate;
}
```

图 9-22 带参数的 Employee 构造函数

一个类只能包含一个无参数构造函数：默认构造函数。如果编写了多个无参数构造函数，它们将是歧义的。

## 重载构造函数

C# 会自动为你的类提供默认构造函数。一旦你创建了自己的构造函数（无论是否带参数），就无法再访问自动创建的版本。但是，如果你希望类同时拥有带参数和无参数的构造函数版本，可以创建它们。与其他 C# 方法一样，构造函数可以重载。只要参数列表不会造成歧义，就可以为类编写任意数量的构造函数。例如，图 9-23 中的 Employee 类包含四个构造函数。图 9-24 中 CreateSomeEmployees 类的 Main() 方法展示了如何实例化不同类型的 Employee。请注意，Employee 构造函数的一个版本——即支持字符参数的那个版本——甚至没有使用该参数；有时你可能仅为了强制执行特定构造函数版本而创建带特定参数类型的构造函数。CreateSomeEmployees 程序的输出如图 9-25 所示。

> 如果创建类构造函数但不创建无参数版本，则该类没有默认构造函数。

```
class Employee
{
    public int IdNumber {get; set;}
    public double Salary {get; set;}

    public Employee()
    {
        IdNumber = 999;
        Salary = 0;
    }

    public Employee(int empId)
    {
        IdNumber = empId;
        Salary = 0;
    }

    public Employee(int empId, double sal)
    {
        IdNumber = empId;
        Salary = sal;
    }

    public Employee(char code)
    {
        IdNumber = 111;
        Salary = 100000;
    }
}
```

图 9-23 包含四个构造函数的 Employee 类

```
using System;
public class CreateSomeEmployees
{
    public static void Main()
    {
        Employee aWorker = new Employee();
        Employee anotherWorker = new Employee(234);
        Employee theBoss = new Employee('A');
        Console.WriteLine("{0,4}{1,14}", aWorker.IdNumber,
            aWorker.Salary.ToString("C"));
        Console.WriteLine("{0,4} {1,14}", anotherWorker.IdNumber,
            anotherWorker.Salary.ToString("C"));
        Console.WriteLine("{0,4}{1,14}", theBoss.IdNumber,
            theBoss.Salary.ToString("C"));
    }
}
```

图 9-24 CreateSomeEmployees 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_406_0.png)

图 9-25 CreateSomeEmployees 程序的输出

很可能，单个应用程序不会使用 Employee 类的所有四个构造函数。更可能的是，每个使用该类的应用程序只会使用一两个构造函数。你创建带有多个构造函数的类是为了为客户端提供灵活性。例如，有些客户端可能选择仅使用 ID 号构造 Employee 对象，而其他客户端可能更喜欢使用 ID 号和薪水来构造它们。

## 使用构造函数初始化器

图 9-23 中的 Employee 类包含四个构造函数，每个构造函数都初始化相同的两个字段。在公司使用的完整开发类中，将初始化更多字段，从而产生大量重复代码。除了在这些构造函数中编写重复语句的额外工作之外，未来修改类时还需要更多额外工作。

例如，如果你的组织实施新的员工 ID 号格式，要求特定位数，则每个构造函数都必须修改，这需要额外工作。此外，必须修改的一个或多个构造函数版本可能会被忽略，从而向该类的客户端程序中引入错误。

作为在构造函数中重复代码的替代方案，可以使用构造函数初始化器。**构造函数初始化器**是一个子句，指示在当前构造函数体中的任何语句之前，应先执行类构造函数的另一个实例。图 9-26 显示了 Employee 类的新版本，在四个重载构造函数版本中的三个版本中使用了构造函数初始化器。

```
class Employee
{
    public int IdNumber {get; set;}
    public double Salary {get; set;}
    public Employee() : this(999, 0)
    {
    }
    public Employee(int empId) : this(empId, 0)
    {
    }
    public Employee(int empId, double sal)
    {
        IdNumber = empId;
        Salary = sal;
    }
    public Employee(char code) : this(111, 100000)
    {
    }
}
```

图 9-26 带构造函数初始化器的 Employee 类

在图 9-26 的三个带阴影子句中，this 引用用于表示“正在构建的对象的构造函数”。例如，当客户端调用无参数 Employee 构造函数时，999 和 0 会被传递给两个参数的构造函数。在那里，它们成为 empId 和 sal 参数，并被分配给 IdNumber 和 Salary 属性。如果在无参数构造函数中编写了语句，它们随后将执行；但是，在这个类中，不需要其他语句。同样，如果客户端使用仅接受 ID 号的构造函数版本，则该参数和 0 作为薪水会被传递给两个参数的

