

## 宣告对象数组的两个真话和一个谎言

假设一个可运行的程序包含以下声明：BankAccount[] acctArray = new BankAccount[500];

- 1. 该语句为 500 个 BankAccount 对象预留了足够的计算机内存。
- 2. 该语句构造 500 个 BankAccount 对象。
- 3. acctArray 的有效下标为 0 到 499。

## 理解析构函数

> **注意** 你在第 6 章中学习过对象的作用域。

析构函数包含在销毁类的实例时所需的操作。通常，当类的实例超出作用域时会被销毁。与构造函数一样，如果你没有为类显式创建析构函数，C# 会自动提供一个。

要显式声明析构函数，请使用由波浪号 (~) 后跟类名组成的标识符。不能为析构函数提供任何参数；它必须具有空参数列表。因此，析构函数不能重载；一个类最多只能有一个析构函数。与构造函数一样，析构函数没有返回类型。

图 7-42 显示了一个 Employee 类，该类仅包含一个属性 (IdNumber)、一个构造函数和一个（阴影）析构函数。当你执行图 7-43 中 DemoEmployeeDestructor 类的 Main() 方法时，会实例化两个 Employee 对象，每个对象都有自己的 IdNumber 值。当 Main() 方法结束时，两个 Employee 对象超出作用域，并为每个对象调用析构函数。图 7-44 显示了输出。

```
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

图 7-42 带有析构函数的 Employee 类

```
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

图 7-43 DemoEmployeeDestructor 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_318_0.png)

图 7-44 DemoEmployeeDestructor 程序的输出

图 7-43 中的程序从未显式调用 Employee 类的析构函数，但你可以从输出中看到析构函数执行了两次。析构函数会自动调用；你不能显式调用它。有趣的是，最后创建的对象是第一个被销毁的对象；无论程序实例化多少个对象，这种关系都成立。

> **注意**
> 当任何程序代码都无法再使用类的实例时——即当它超出作用域时——该实例就有资格被销毁。对象的析构函数的实际执行可能在对象有资格被销毁后的任何时间发生。

目前，你几乎没有理由创建析构函数，除非是为了演示它是如何自动调用的。以后，当你编写更复杂的 C# 程序（用于处理文件、数据库或大量计算机内存）时，你可能希望在对象超出作用域时执行特定的清理或关闭任务。届时，你会将相应的指令放在析构函数中。

## 理解析构函数的两个真话和一个谎言

- 1. 要显式声明析构函数，请使用由波浪号 (~) 后跟类名组成的标识符。
- 2. 不能为析构函数提供任何参数；它必须具有空参数列表。
- 3. 析构函数的返回类型始终为 void。

错误的陈述是 #3。与构造函数一样，析构函数没有返回类型。

## 亲自动手

## 创建类和对象

在本节中，你将创建一个 Student 类并从中实例化对象。该类包含 Student 的 ID 号、姓氏和平均绩点。它还包含用于获取和设置每个字段的属性。你还将把每个 Student 对象传递给一个方法。

要创建 Student 类：

- 1. 在文本编辑器中打开一个新文件。通过声明类名、插入左花括号并声明三个私有字段（用于保存 ID 号、姓氏和平均绩点）来开始 Student 类，如下所示：

```
class Student
{
    private int idNumber;
    private string lastName;
    private double gradePointAverage;
}
```

- 2. 添加两个常量，表示平均绩点可能的最高值和最低值。

```
public const double HIGHEST_GPA = 4.0;
public const double LOWEST_GPA = 0.0;
```

- 3. 添加两个属性来获取和设置 idNumber 和 lastName。按照惯例，属性的标识符与其服务的字段相同，只是以大写字母开头。

```
public int IdNumber
{
    get
    {
        return idNumber;
    }
    set
    {
        idNumber = value;
    }
}
public string LastName
{
    get
    {
        return lastName;
    }
    set
    {
        lastName = value;
    }
}
```

- 4. 在 `gradePointAverage` 字段的属性中添加以下 `set` 访问器。它对所赋值设置限制，如果值超出范围，则赋值为 0。

```
public double GradePointAverage
{
    get
    {
        return gradePointAverage;
    }
    set
    {
        if (value >= LOWEST_GPA && value <= HIGHEST_GPA)
            gradePointAverage = value;
        else
            gradePointAverage = LOWEST_GPA;
    }
}
```

- 5. 为类添加右花括号。将文件另存为 **Student.cs**。

- 6. 在文本编辑器中打开一个新文件，开始编写一个程序，该程序创建两个 `Student` 对象，赋予一些值，并显示这些 `Student`。

```
using System;
public class CreateStudents
{
```

- 7. 添加一个 `Main()` 方法，用于声明两个 `Student`。赋予字段值，包括一个“非法”值——平均绩点过高。

```
public static void Main()
{
    Student first = new Student();
    Student second = new Student();
    first.IdNumber = 123;
    first.LastName = "Anderson";
    first.GradePointAverage = 3.5;
    second.IdNumber = 789;
    second.LastName = "Daniels";
    second.GradePointAverage = 4.1;
```

- 8. 不要为显示两个 `Student` 而创建类似的 `WriteLine()` 语句，而是为每个 `Student` 调用一个方法。你将在下一步中创建接受 `Student` 参数的方法。为 `Main()` 方法添加右花括号。

```
Display(first);
Display(second);
}
```

回顾第 2 章的内容：在字段大小前使用减号时，字段声明会左对齐。还要回顾，ToString() 方法中的“F1”格式会使值显示为一位小数。

- 9. 编写 Display() 方法，以便显示并对齐传入的 Student 的 IdNumber、LastName 和 GradePointAverage。为类添加右花括号。

```
public static void Display(Student stu)
{
    Console.WriteLine("{0,5} {-10} {2,6}",
        stu.IdNumber, stu.LastName,
        stu.GradePointAverage.ToString("F1"));
}
```

- 10. 将文件另存为 CreateStudents.cs。

- 11. 你可以选择创建多文件程序集（如附录 B 中所述）；或者，为方便起见，可以将两个文件合并为一个。无论哪种方式，都要编译文件并运行程序。图 7-45 显示了输出。每个 Student 都有唯一的数据值，并使用相同的 Display() 方法。请注意，第二个 Student 的平均绩点被字段属性中的 set 访问器强制设置为 0.0。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_321_0.png)

图 7-45 CreateStudents 程序的输出

## 使用自动实现的属性

当属性的 get 访问器仅返回相应字段的值，而 set 访问器仅向适当字段赋值时，可以通过使用自动实现的属性来减少类中的代码。在 Student 类中，IdNumber 和 LastName 都是这种快捷方式的候选项，因此你可以用它们的自动实现版本替换这些属性的完整版本。GradePointAverage 属性无法利用自动实现，因为该属性需要额外代码才能实现其预期功能。

要在 Student 类中包含自动实现的属性：

- 1. 如果包含 Student 类的文件尚未在屏幕上打开，请打开它。删除 IdNumber 和 LastName 的属性，并用以下自动实现的版本替换它们：

```
public int IdNumber {get; set;}
public string LastName {get; set;}
```

- 2. 保存文件并重新编译。运行 CreateStudents 程序。输出与程序使用图 7-45 中 Student 类的原始版本时相同。

