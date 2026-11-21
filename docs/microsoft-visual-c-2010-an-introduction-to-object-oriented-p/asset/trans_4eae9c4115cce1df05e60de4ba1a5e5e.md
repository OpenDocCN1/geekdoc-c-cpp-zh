

实例方法中控制的 "this" 对象是调用对象。

并存储在 `temp` 变量中。`this` Employee 和传入的 `Employee` 的 `idNumber` 值进行比较，并返回三个整数值之一。

例如，如果你声明两个名为 `worker1` 和 `worker2` 的 `Employee` 对象，可以使用以下语句：

```
int answer = worker1.CompareTo(worker2);
```

在 `Employee` 类的 `CompareTo()` 方法中，`worker1` 将是“this” `Employee`——即方法中的控制 `Employee`。`temp` Employee 将是 `worker2`。例如，如果 `worker1` 的 ID 号高于 `worker2`，则 answer 的值将为 1。

图 9-37 显示了一个使用 `Employee` 类的程序。该程序声明了一个包含五个 `Employee` 对象的数组，它们具有不同的 ID 号和薪水；ID 号故意无序，以演示 `Sort()` 方法工作正确。该程序还声明了一个 ID 号为 222 的 `seekEmp` 对象。程序对数组进行排序，显示排序后的元素，然后查找与 `seekEmp` 对象匹配的数组元素。图 9-38 显示了程序执行情况。

```
using System;
public class ComparableEmployeeArray
{
   public static void Main()
   {
      Employee[] empArray = new Employee[5];
      int x;
      for(x = 0; x < empArray.Length; ++x)
         empArray[x] = new Employee();
      empArray[0].IdNumber = 333;
      empArray[1].IdNumber = 444;
      empArray[2].IdNumber = 555;
      empArray[3].IdNumber = 111;
      empArray[4].IdNumber = 222;
      Employee seekEmp = new Employee();
      seekEmp.IdNumber = 222;
      Array.Sort(empArray);
      Console.WriteLine("Sorted employees:");
      for(x = 0; x < empArray.Length; ++x)
         Console.WriteLine("Employee #{0}: {1} {2}",
            x, empArray[x].IdNumber,
            empArray[x].Salary.ToString("C"));
      x = Array.BinarySearch(empArray, seekEmp);
      Console.WriteLine("Employee #{0} was found at position {1}",
         seekEmp.IdNumber, x);
   }
}
```

图 9-37 ComparableEmployeeArray 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_422_0.png)

图 9-38 ComparableEmployeeArray 程序的输出

请注意，seekEmp 对象仅根据 idNumber（而非薪水）与数组第二个位置中的 Employee 匹配，因为 Employee 类中的 CompareTo() 方法在进行比较时仅使用 idNumber 值，而不使用薪水。你本可以编写代码，要求 idNumber 和薪水值都匹配后才返回正数。

## 声明对象数组

假设一个正在运行的程序包含以下数组声明：

```
BankAccount[] acctArray = new BankAccount[500];
```

- 1. 该语句为 500 个 BankAccount 对象预留了足够的计算机内存。
- 2. 该语句构造 500 个 BankAccount 对象。
- 3. acctArray 的有效下标为 0 到 499。

错误的语句是 #2。该语句声明了 500 个 BankAccount 对象，但并未实际构造这些对象，因此你必须调用 500 个单独的构造函数。

## 了解析构函数

析构函数包含在销毁类实例时所需的操作。通常，当类实例超出作用域时会被销毁。与构造函数一样，如果你没有为类显式创建析构函数，C# 会自动提供一个。

要显式声明析构函数，请使用由波浪号 (~) 后跟类名组成的标识符。不能为析构函数提供任何参数；它必须具有空参数列表。因此，析构函数不能重载；一个类最多只能有一个析构函数。与构造函数一样，析构函数没有返回类型。

图 9-39 显示了一个 Employee 类，该类仅包含一个字段 (idNumber)、一个属性、一个构造函数和一个（带阴影的）析构函数。当你执行图 9-40 中 DemoEmployeeDestructor 类的 Main() 方法时，会实例化两个 Employee 对象，每个对象都有自己的 idNumber 值。当 Main() 方法结束时，这两个 Employee 对象超出作用域，并为每个对象调用析构函数。图 9-41 显示了输出。

```csharp
class Employee
{
    public int IdNumber {get; set;}
    public Employee(int empID)
    {
        IdNumber = empID;
        Console.WriteLine("Employee object {0} created", IdNumber);
    }
    ~Employee()
    {
        Console.WriteLine("Employee object {0} destroyed!", IdNumber);
    }
}
```

图 9-39 带有析构函数的 Employee 类

```csharp
using System;
public class DemoEmployeeDestructor
{
    public static void Main()
    {
        Employee aWorker = new Employee(101);
        Employee anotherWorker = new Employee(202);
    }
}
```

图 9-40 DemoEmployeeDestructor 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_424_0.png)

图 9-41 DemoEmployeeDestructor 程序的输出

图 9-40 中的程序从未显式调用 Employee 类的析构函数，但你可以从输出中看到析构函数执行了两次。析构函数会自动调用；你不能显式调用它。有趣的是，最后创建的对象是第一个被销毁的对象；无论程序实例化了多少个对象，这种关系都成立。

> 当类实例不再可能被任何代码使用时（即当它超出作用域时），就有资格被销毁。对象的析构函数的实际执行可能在对象有资格被销毁后的任何时间发生。

目前，你几乎没有理由创建析构函数，除非是为了演示它如何自动调用。以后，当你编写更复杂的 C# 程序（处理文件、数据库或大量计算机内存）时，你可能希望在对象超出作用域时执行特定的清理或关闭任务。届时，你会在析构函数中放置适当的指令。

## 了解析构函数

- 1. 要显式声明析构函数，请使用由波浪号 (~) 后跟类名组成的标识符。
- 2. 不能为析构函数提供任何参数；它必须具有空参数列表。
- 3. 析构函数的返回类型始终为 void。

错误的语句是 #3。与构造函数一样，析构函数没有返回类型。

## 了解 GUI 应用程序对象

你在 GUI 应用程序中使用的对象，例如窗体、按钮和标签，与你在本章中学习的其他对象一样，都是对象。也就是说，它们封装了属性和方法。当你在 IDE 中启动 Windows Forms 应用程序并将按钮拖放到窗体上时，会自动创建一条语句来实例化按钮对象。

图 9-42 显示了一个新的 GUI 应用程序，程序员只需将一个按钮拖放到窗体上即可启动它。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_425_0.png)

图 9-42 窗体上的按钮

如果在解决方案资源管理器中单击 Form1.Designer.cs，可以显示声明按钮的代码。请参见图 9-43。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_426_0.png)

图 9-43 自动生成的声明 button1 的语句

如果在代码中右键单击 button1，并在出现的菜单中选择“查找所有引用”，则项目中对 button1 的每个引用列表将显示在 IDE 底部的“查找符号结果”区域中。你可以依次双击列表中的每个条目，以定位为 button1 生成代码的所有位置。例如，第一个实例位于名为 InitializeComponent() 的方法中，如图 9-44 所示。对 button1 的第一个引用调用其构造函数。你还可以看到如何设置按钮的 Name、Location、Size 和其他属性。你本可以自己编写这些语句，尤其是现在你对对象及其构造方式了解更多，但通过将按钮拖放到窗体并允许 IDE 为你创建这些语句，可以更轻松地以可视化方式开发应用程序。

> 现在你了解如何在自己的类中创建属性，因此可以理解 GUI 对象的属性及其创建方式，以供你使用。

