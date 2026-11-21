

图 8-3 中的 CommissionEmployee 类包含三个字段：empNum 和 empSal（从 Employee 继承），以及 commissionRate（在 CommissionEmployee 类中定义）。同样，CommissionEmployee 类包含三个属性和一个方法——两个属性和该方法从 Employee 继承，一个属性在 CommissionEmployee 本身中定义。当你使用以下语句编写实例化对象的程序时，则可以使用下面的任何语句为销售人员设置字段值：

```
CommissionEmployee salesperson = new CommissionEmployee();
salesperson.EmpNum = 234;
salesperson.EmpSal = Convert.ToDouble(Console.ReadLine());
salesperson.CommissionRate = 0.07;
```

salesperson 对象可以访问所有三个 set 访问器（两个来自其父类，一个来自其自身类），因为它既是 CommissionEmployee 也是 Employee。同样，该对象可以访问三个 get 访问器和 GetGreeting() 方法。图 8-4 显示了一个 Main() 方法，该方法声明 Employee 和 CommissionEmployee 对象，并显示可与每个对象一起使用的所有属性和方法。图 8-5 显示了程序输出。

```
using System;
public class DemoEmployees
{
    public static void Main()
    {
        Employee clerk = new Employee();
        CommissionEmployee salesperson = new CommissionEmployee();
        clerk.EmpNum = 123;
        clerk.EmpSal = 30000.00;
        salesperson.EmpNum = 234;
        salesperson.EmpSal = 20000;
        salesperson.CommissionRate = 0.07;
        Console.WriteLine("\n" + clerk.GetGreeting());
        Console.WriteLine("Clerk #{0} makes {1} per year",
            clerk.EmpNum,
            clerk.EmpSal.ToString("C"));
        Console.WriteLine("\n" + salesperson.GetGreeting());
        Console.WriteLine("Salesperson #{0} makes {1} per year",
            salesperson.EmpNum,
            salesperson.EmpSal.ToString("C"));
        Console.WriteLine("... plus {0} commission on all sales",
            salesperson.CommissionRate.ToString("P"));
    }
}
```

图 8-4 声明 Employee 和 CommissionEmployee 对象的 DemoEmployees 类

![](img/eb7f478c8faf5839c481ed4df6f56c8b_345_0.png)

图 8-5 DemoEmployees 程序的输出

继承只能单向进行：子类继承自父类——而非相反。如果程序按以下语句实例化 Employee 对象，则 Employee 对象无法访问 CommissionEmployee 的属性或方法。

```
Employee clerk = new Employee();
clerk.CommissionRate = 0.1;
```

> > **不要这样做**
> > 该语句无效——Employee 对象没有 CommissionRate。

> > **注意**
> > 与医生一样，通常将派生类视为专家。也就是说，它们的字段和方法比基类更专业。

Employee 是父类，clerk 是父类的对象。父类对象无法访问其子类的数据和方法，这是合理的。当你创建父类对象时，你不知道未来可能会创建多少个子类，或者它们的数据和方法可能是什么样子。此外，子类更具体。HeartSurgeon 类和 Obstetrician 类是 Doctor 类的子类。你不会期望一般父类 Doctor 的所有成员都拥有 HeartSurgeon 的 RepairValve() 方法或 Obstetrician 的 DeliverBaby() 方法。但是，HeartSurgeon 和 Obstetrician 对象可以访问更通用的 Doctor 方法 TakeBloodPressure() 和 BillPatients()。

## 两真一假：扩展类

- 1. 以下类标头表示 Dog 是 Pet 的子类：
  public class Pet : Dog
- 2. 如果类 x 有四个字段，而类 y 从它派生，那么类 y 也至少包含四个字段。
- 3. 继承只能单向进行：子类继承自父类——而非相反。

## 使用 protected 访问说明符

图 8-1 中的 Employee 类是一个典型的 C# 类，其数据字段为 private，属性和方法为 public。在第 7 章中，你了解到这种方案提供了信息隐藏——保护你的私有数据不被其自身类外部的方法修改。当程序是 Employee 类的客户端（即，它实例化一个 Employee 对象）时，客户端无法直接修改任何私有字段中的数据。例如，当你编写一个创建名为 clerk 的 Employee 的 Main() 方法时，你不能直接使用 clerk.empNum = 2222; 这样的语句更改 Employee 的 empNum 或 empSal。相反，你必须使用 EmpNum 属性来设置 clerk 对象的 empNum 字段。

当你使用信息隐藏时，可以确保你的数据只会被你选择的属性和方法修改，并且只能以你能控制的方式修改。如果外部类可以修改 Employee 的私有字段，那么这些字段可能会被赋予 Employee 类无法控制的值。在这种情况下，信息隐藏原则将被破坏，导致对象的行为不可预测。

你创建的任何派生类（例如 CommissionEmployee）都会继承其基类的所有数据和方法。但是，尽管 Employee 的子类拥有 empNum 和 empSal 字段，CommissionEmployee 方法也不能直接修改或使用这些私有字段。如果你可以在其类之外使用私有数据，那么信息隐藏原则将被破坏。如果你打算将 Employee 类的数据字段 empNum 设为 private，那么你不希望任何外部类使用该字段。如果一个新类可以简单地扩展你的 Employee 类并“访问”其数据字段，而无需“走正规渠道”，那么信息隐藏将不起作用。

在某些情况下，你确实希望从子类内部访问父类数据。例如，假设 Employee 类的 EmpSal 属性 set 访问器已编写为不允许任何 Employee 的薪水设置为低于 15000，如下所示：

```
set
{
   if(value < 15000)
      empSal = 15000;
   else
      empSal = value;
}
```

> **错误预防提示 8.1**
> 在此示例中，你可能更希望为值 15000 使用命名常量。

还假设 CommissionEmployee 仅获得佣金，没有固定薪水；也就是说，当你设置 CommissionEmployee 的 commissionRate 字段时，empSal 应变为 0。你将按以下方式编写 CommissionEmployee 类 CommissionRate 属性的 set 访问器：

```
set
{
   commissionRate = value;
   EmpSal = 0;
}
```

使用此实现时，当你创建 CommissionEmployee 对象并设置其 CommissionRate 时，0 会被发送到 Employee 类 EmpSal 属性的 set 访问器。在那里，由于薪水值小于 15000，薪水被强制设为 15000，尽管你希望它是 0。

另一种方法是按以下方式重写 CommissionEmployee 类中 CommissionRate 属性的 set 访问器：

```
set
{
    commissionRate = value;
    empSal = 0;
}
```

在此 set 访问器中，你绕过了父类的 EmpSal set 访问器，直接使用 empSal 字段。但是，当你将此访问器包含在程序中并编译时，你会收到一条错误消息："Employee.empSal is inaccessible due to its protection level"。换句话说，Employee.empSal 是 private，其他任何类都无法访问它。因此，总结如下：

- 使用父类中的 public set 访问器行不通，因为最低薪资要求。
- 使用父类中的私有字段行不通，因为它不可访问。
- 将父类字段设为 public 可行，但这样做会违反信息隐藏原则。

幸运的是，还有一个第四个选项。如果你希望派生类的属性或方法能够访问 empSal，那么它不能是 private。但是，如果你不希望其他非子类访问该字段，那么它不能是 public。解决方案是使用修饰符 protected 创建 empSal 字段，它在 public 和 private 访问之间提供了一个中间级别的安全性。protected 数据字段或方法可以在其自身类或任何从该类扩展的类中使用，但不能被“外部”类使用。换句话说，protected 成员可以“在家族内部”使用——由一个类及其后代使用。

图 8-6 显示了如何在 Employee 类中将 empSal 声明为 protected，以便在 CommissionEmployee 派生类的 CommissionRate set 访问器中直接访问它是合法的。图 8-7 显示了一个实例化 CommissionEmployee 对象的程序，图 8-8 显示了输出。请注意，CommissionEmployee 的薪水最初在程序中设置为 20000，但在稍后设置 CommissionRate 时，薪水变为 0。

> **注意**
> 如果你在 DemoSalesperson 程序中先设置销售人员的 CommissionRate，然后将 EmpSal 设置为非零值，则 empSal 不会减少到 0。如果你的意图是始终创建薪水为 0 的 CommissionEmployee，则 EmpSal 属性也应在派生类中重写。

