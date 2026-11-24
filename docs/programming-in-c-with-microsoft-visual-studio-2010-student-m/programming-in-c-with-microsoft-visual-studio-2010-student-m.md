# Microsoft® Visual Studio® 2010 C# 编程 学生手册 第2卷






请务必访问随书附在封底的课程伴随光盘中的扩展学习内容。


## 模块 10：封装数据和定义重载运算符

- 内容：
  - 课程 1：创建和使用属性 10-4
  - 实验 A：创建和使用属性 10-26
  - 课程 2：创建和使用索引器 10-38
  - 实验 B：创建和使用索引器 10-50
  - 课程 3：重载运算符 10-60
  - 实验 C：重载运算符 10-79





### 模块概述

- 创建和使用属性
- 创建和使用索引器
- 运算符重载

几乎您开发的每个应用程序都需要开发至少一个类型来表示某个实体。类型通常公开方法和数据。公开数据的一种简单方法是将类中使用的字段设为公共字段；然而，这通常是不良实践——或者至少不是最安全、高效或自然的技术。

例如，在访问存储数据集合的类中的数据时，提供类似数组的语法可能是更好的方法。同样，如果类公开的成员应仅具有只读访问权限，则公开字段会同时提供读取和写入访问权限。本模块将向您介绍属性和索引器。这些是 Microsoft® Visual C#® 的元素，可让您适当且高效地封装数据和公开数据。

您通常会使用的另一种语法是与运算符相关的语法。例如，编写 2 + 3 并期望结果为 5 是直观的。同样，您可能期望 “Hello” + “World” 返回连接后的字符串 “HelloWorld”。许多运算符对内置 Visual C# 类型具有定义明确的行为，但您也可以为自己的类型定义运算符。本模块描述了如何通过重载为您的类型实现运算符。

### 目标

完成本模块后，您将能够：

- 解释属性的工作原理并使用它们来封装数据。
- 描述如何使用索引器通过类似数组的语法访问数据。
- 描述如何使用运算符重载为您自己的类型定义运算符。

### 第 1 课

### 创建和使用属性

- 属性是什么？
- 定义属性
- 自动属性
- 使用属性实例化对象
- 在接口中定义属性
- 定义和使用属性的最佳实践
- 演示：使用属性

您可以使用属性来对类型中的数据提供受控访问。本课将向您介绍属性，并向您展示如何在类型中定义属性。它还解释了为什么应该使用这种方法来封装数据。

### 目标

完成本课后，您将能够：

- 描述属性的用途。
- 实现属性。
- 解释自动属性。
- 使用属性实例化对象。
- 在接口中定义属性。
- 描述与属性相关的最佳实践。

### 属性是什么？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_10_0.png)

### 关键点

属性是字段和方法的混合体。您使用类似字段的语法来访问属性。但是，属性的行为更像方法。

属性可以包含两个元素：

- get 访问器，应用程序可使用它来读取属性值。
- set 访问器，应用程序可使用它来更改属性值。

属性是封装类公开数据的常见方法。通常，属性映射到类型中的私有字段。字段存储数据，属性的 get 和 set 访问器提供访问该字段的机制。您不必同时提供 get 和 set 访问器，因此属性的优势在于您可以控制是将属性设为只读、只写，还是可读可写，而这是通过公开字段无法实现的。

使用属性的另一个优势是能够验证数据。如果在类型中公开字段，任何其他类型都可以读取或写入该字段。只要数据类型正确，任何值都可以分配给该字段。这并不总是合理的，有时您可能需要限制类型中字段可接受值的范围。使用属性，您可以在 set 访问器中添加逻辑，以在更新私有字段之前检查值是否在预期范围内。

虽然属性通常映射到私有字段，但并非必须如此。属性的 get 访问器可以返回计算值、常量值，或执行适用于您的应用程序的任何其他操作。属性通常包含其他逻辑；例如，如果您使用属性更新文件名，该属性可能会检查文件当前是否正在使用，并在必要时根据应用程序的要求重命名文件或打开新文件。

问题：方法的行为与属性有何不同？

### 补充阅读

有关属性的更多信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192948 的 Properties (C# 编程指南) 页面。

### 定义属性

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_12_0.png)

### 关键点

属性具有类型和名称，这与字段非常相似。但是，属性的逻辑由 get 和 set 访问器定义。

get 访问器（如同方法）可以包含任何代码；但是，它必须返回属性指定类型的对象或引发异常。set 访问器不必执行任何功能——虽然通常，您会更新私有字段以根据传递给属性的值执行某些操作。您不需要为 set 访问器指定参数；set 访问器始终采用属性公开的类型的一个参数。您可以使用 value 关键字访问作为参数传递给 set 访问器的对象。

以下代码示例演示了如何定义一个简单属性，以提供对私有字段的访问。get 关键字引入一个代码块，用于定义应用程序读取属性时运行的代码。set 关键字定义应用程序向属性赋值时运行的逻辑的代码块。

```
private string myString;
public string MyString
{
    get
    {
        return this.myString;
    }
    set
    {
        this.myString = value;
    }
}
```

要定义只读属性，只需省略 set 访问器。同样，要定义只写属性，请勿实现 get 访问器。

### 定义属性可访问性

定义属性时，您需要为该属性指定访问修饰符。您为属性指定的访问修饰符会被 get 和 set 访问器继承。您可以重写 get 或 set 访问器的访问修饰符；但是，您不能使访问器的可访问性高于包含属性的可访问性。例如，如果属性是私有的，则不能将 get 访问器设为公共。

以下代码示例演示了如何在访问器级别修改可访问性级别。

```
public string MyString
{
    get
    {
        return this.myString;
    }
    private set
    {
        myString = value;
    }
}
```

### 在使用类中使用属性

在使用类中使用属性时，您使用点表示法，就像访问公共字段一样。以下代码示例演示了如何访问前面代码示例中的 MyString 属性。在内部，Visual C# 编译器将所有读取属性的尝试转换为对 **get** 访问器的调用，并将所有写入属性的尝试转换为对 **set** 访问器的调用。

```
MyObject theClass = new MyObject();
// Setting the string - calls the set accessor
theClass.MyString = "Property set.";
// Getting the string - calls the get accessor
Console.WriteLine(theClass.MyString);
```

**注意：** 您可以定义静态属性，但它们只能访问静态数据。

**问题：** 您如何能够允许同一程序集中的其他类型对属性具有写入访问权限，但允许任何程序集中的类对属性具有读取访问权限？

### 补充阅读

有关使用属性的更多信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192949 的 Using Properties (C# 编程指南) 页面。





## 自动属性

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_15_0.png)

## 关键点

当您开发新类型时，可能会包含一个希望向应用程序公开的数据字段。如果该字段不需要额外的处理或验证，您可能会倾向于直接公开该字段，而不是添加属性来提供对该字段的访问。

在这种情况下，公开字段可能看起来不是问题。但是，请记住，您无法在字段中添加代码来防止无效值，但在属性中可以。无论您在最初开发类型时是否需要向属性添加验证或其他逻辑，都不意味着这永远不会发生。您的类型的要求可能会在应用程序的生命周期内发生变化。

从开发人员的角度来看，使用属性与使用字段完全相同；但是，编译器并非如此。编译器将访问属性的代码转换为对 get 访问器的方法调用，并同样将写入属性转换为对 set 访问器的方法调用。如果您稍后必须将字段转换为属性，这对现有应用程序有影响；任何使用该类型并将值作为字段公开的应用程序都必须重新编译，以通过属性公开数据。如果此类型位于多个应用程序使用的程序集中，您可能需要重新生成和重新部署大量安装。

您可以通过在最初开发类型时仅通过属性公开数据来避免这项额外工作。然后，对类型的任何未来更改都可以在不需要重新编译使用您的类型的应用程序的情况下进行。

在必须公开字段，并且您倾向于直接将字段设为公共字段，而不是编写属性来获取和设置字段时，您可以使用自动属性。

自动属性提供一种简单的内联语法，用于将字段转换为属性。要使用自动属性，您只需添加包含 set 和 get 访问器的花括号，每个后跟分号，如以下代码示例所示。

```
public string Name { get; set; }
```

当您使用自动属性时，编译器会创建一个私有字段，并自动生成代码来读取和写入此字段，如以下代码示例所示。

```
private string _name;
public string Name
{
    get
    {
        return this._name;
    }
    set
    {
        this._name = value;
    }
}
```

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_16_0.png)

**注意：** 自动属性始终同时定义 **get** 和 **set** 访问器。自动属性旨在用于您原本只需公开公共字段的情况。如果您需要对数据进行更具体的控制，则必须手动编写属性。如果您在代码的后续构建中从自动属性更改为手动属性，对使用的类没有任何区别；它们完全可互换，而属性和字段则不同。

问题：与公开公共字段相比，使用自动属性有什么好处？

## 使用属性实例化对象

```
Employee john = new Employee { Name = "John" };
Employee louisa = new Employee() { Department = "Technical" };
Employee mike = new Employee
{
    Name = "Mike",
    Department = "Technical"
};
```

- 对象初始化器避免了定义多个构造函数的问题
- 默认构造函数应将属性实例化为默认值
- 构造函数由对象初始化器调用
- 构造函数始终先运行，然后设置属性，因此属性优先级更高
- 对象初始化器可以不使用括号来调用默认构造函数，使用不带参数的括号来显式调用默认构造函数，或使用带参数的括号来调用非默认构造函数

## 关键点

您之前已了解如何使用构造函数来实例化对象并初始化其字段。您可以声明多个构造函数，具有不同的签名，以使其他开发人员能够将您的类型中的各种字段组合设置为适当值；但是，如果您有大量字段或多个相同类型的属性，这种方法会有问题。

以下代码示例显示了一个带有多个构造函数的简单类。

```
class Employee
{
    private string name;
    private string department;

    // Initialize both fields
    public Employee(string empName, string empDepartment)
    {
        this.name = Name;
        this.department = Department;
    }
}

// Initialize name only
public Employee(string empName)
{
    this.name = empName;
}

// Initialize department only
public Employee(string empDepartment)
{
    this.department = empDepartment
}
...
}
```

构造函数的意图是使应用程序在创建新 Employee 对象时能够指定员工姓名、部门名称或两者的值。但是，此代码无法编译，因为编译器无法区分两个接受单个字符串参数的构造函数。如果您尝试使用以下代码示例中的代码实例化 Employee 对象，编译器不知道使用哪个构造函数。

```
// Is "Fred" the name of an employee or a department?
Employee myEmployee = new Employee("Fred");
```

您可以通过在实例化对象时使用属性来初始化对象来解决此问题。此语法称为对象初始化器。使用对象初始化器时，您使用构造函数创建新对象，但在构造函数完成后，使用逗号分隔并包含在花括号中的属性名/值对来指定要分配给属性的值。

以下代码示例显示如何定义支持对象初始化器的类以及如何使用它们创建对象。

```
class Employee
{
    // Default constructor.
    public Employee()
    {
        ...
    }

    // Constructor that sets the grade of an employee.
    public Employee(int grade)
    {
        ...
    }
}

// Expose Name and Department as automatic properties.
public string Name { get; set; }
public string Department { get; set; }
}
```

```
// Instantiating an object and setting a single property.
Employee louisa = new Employee() { Department = "Technical" };

// Instantiating an object and setting a single property.
// You do not have to add the brackets to use the default constructor.
Employee john = new Employee { Name = "john" };

// Instantiating an object and setting a multiple properties.
// Separate properties with a comma.
Employee mike = new Employee
{
    Name = "Mike",
    Department = "Technical"
};
```

在第一个示例（louisa）中，使用默认构造函数创建 Employee 对象。创建对象并完成构造函数后，值 "Technical" 会分配给 Department 属性。请注意，如果使用默认构造函数，可以省略括号 ()，如第二个示例（john）和第三个示例（mike）所示。

如果 Employee 类具有非默认构造函数，您可以将其与对象初始化器一起调用，如以下代码示例所示。此代码示例使用设置员工级别的构造函数。

```
Employee antony = new Employee(2) { Name = "Antony", Department = "Management" };
```

使用对象初始化器时，构造函数逻辑先运行，然后将属性设置为对象初始化器中指定的值。这意味着，如果您在构造函数中设置了属性，然后又在对象初始化器中设置了同一属性，则对象初始化器中的值将覆盖构造函数设置的值。

> 提示：您只应定义将任何必需属性设置为默认值的构造函数。使用您的类型的类随后可以在对象初始化器中重写这些属性。





Question: Why is it important to instantiate required properties to default values in the constructor?

## Defining Properties in an Interface

An interface is a contract between a type and a consuming application. It does not contain implementation details.

Fields are considered implementation details; they cannot be defined in an interface.

Properties are not implementation details; they are data exposed for consumption, so they can be defined in an interface.

> Do not specify an access modifier

```
interface IPerson
{
    string Name { get; set; }
    int Age { get; }
    DateTime DateOfBirth { set; }
}
```

Syntax is the same as for an automatic property except that you do not have to specify both accessors.

### Key Points

An interface defines a contract that specifies the methods that a class should implement. An interface can also define properties. However, the implementation details of these properties (such as the fields they reference, if any) are the responsibility of the class.

To add a property to an interface, you use the same syntax as an automatic property, except you cannot specify an access modifier. The following code example shows properties added to an interface.

```
interface IPerson
{
    string Name { get; set; }
    int Age { get; }
    DateTime DateOfBirth { set; }
}
```

Classes that implement an interface that includes properties can implement the properties implicitly or explicitly.

The following code example shows the IPerson interface implemented implicitly.

```
class Person : IPerson
{
    public string Name
    {
        get
        {
            throw new NotImplementedException();
        }
        set
        {
            throw new NotImplementedException();
        }
    }

    public int Age
    {
        get { throw new NotImplementedException(); }
    }
    public DateTime DateOfBirth
    {
        set { throw new NotImplementedException(); }
    }
}
```

The following code example shows the IPerson interface implemented explicitly.

```
class Person : IPerson
{
    string IPerson.Name
    {
        get
        {
            throw new NotImplementedException();
        }
        set
        {
            throw new NotImplementedException();
        }
    }

    int IPerson.Age
    {
        get { throw new NotImplementedException(); }
    }
    DateTime IPerson.DateOfBirth
    {
        set { throw new NotImplementedException(); }
    }
}
```

### Question: When should you add a property to an interface?

### Additional Reading

For more information about defining properties in an interface, see the Interface Properties (C# Programming Guide) page at http://go.microsoft.com/fwlink/?LinkId=192950.

## Best Practices When Defining and Using Properties

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_25_0.png)

### Key Points

Properties provide an excellent framework for exposing data from types you develop; however, if you do not use properties appropriately, you risk introducing bugs or simply exposing properties that enable consuming classes to perform undesirable behavior. You can mitigate the risks by following some best practices.

### Using Properties Appropriately

It would be easy to say you should always expose a property for every field in types that you develop; however, this is not necessarily good practice. You should carefully consider whether exposing a property is appropriate to the types of operations an application can perform on a data item.

For example, if you are developing a type to represent a bank account, a field in the class can represent the balance of the account. It may be tempting to provide a property that enables an application to read and write the account balance, but this does not reflect the real-world operations that a bank typically implements; a bank enables you to deposit some money to increase your balance and to take money out (subject to any necessary overdraft constraints) rather than letting you directly set the balance of your account. Consequently, it is more appropriate to provide Deposit and Withdraw methods.

When you design types in your application, you should remember to design those types to expose the functionality required for the specific application. You should not expose every field as a property unless there is a good reason for exposing the field.

### Do Not Implement Get Accessors With Side Effects

A get accessor should simply retrieve a value and return that value to the consuming application. When you implement a get accessor, retrieving the value should not impact the value or any other data stored by the type. The only exception to this rule is when you writing applications that must adhere to security restrictions. In this case, you can add logic to the get accessor to log access or to further restrict access according to business requirements.

### Use Naming Conventions

The convention when wrapping a field is to use a name that varies from the field only in the case of the initial letter. For example, a field called myData is typically encapsulated in a property called MyData. However, it is very easy to write code that calls itself recursively, such as in the following code example.

```
int myData;
public int MyData
{
    get
    {
        return MyData;
    }
    ...
}
```

The code will compile; however, there is a bug in this code. It will cause an infinite loop because the MyData property calls itself recursively. Bugs such as this can be difficult to spot. If you allow an application with a bug such as this to run for long enough, you will eventually get an OutOfMemoryException exception.

Question: When would you add logic to a get accessor that performs functionality other than to return the data?

### Additional Reading

For more information about choosing between properties and methods, see the Choosing Between Properties and Methods page at http://go.microsoft.com/fwlink/?LinkId=192951.

## Demonstration: Using Properties

In this demonstration, you will see how to:

- Encapsulate data in a class by using properties
- Add logic to the properties to prevent invalid data

### Key Points

- Convert a field to an automatic property.
- Create a new property to provide controlled access to data in a field.
- Test the properties by using a test harness.

### Demonstration Steps

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.
- 2. Start Microsoft Visual Studio® 2010.
- 3. Open the UsingPropertiesDemo solution in the E:\Demofiles\Mod10\Demo1\Starter\UsingPropertiesDemo folder.
- 4. Open the Employee.cs file, and then review the Employee class. Notice the publicly exposed fields and the constructor that sets the Name field based on the parameter, and the Salary and Department fields to default values.
- 5. Convert the Name field to a property by using automatic properties:

  Modify the following line of code.

  ```
  public string Name;
  ```

  Change it to the following line of code.

  ```
  public string Name { get; set; }
  ```
- 6. Convert the Department field to a property by using automatic properties:

  Modify the following line of code.

  ```
  public string Department;
  ```

  Change it to the following line of code.

  ```
  public string Department { get; set; }
  ```
- 7. Convert the public Salary field to a private field and rename it salary:

  Modify the following line of code.

  ```
  public int Salary;
  ```

  Change it to the following line of code.

  ```
  private int salary;
  ```
- 8. Uncomment the commented Salary property, and then explain how it ensures that an employee can never have a negative salary.
- 9. Open the Program.cs file, and then review the Employee class.
- 10. Uncomment all of the code up to and including the first occurrence of the following code.

  ```
  Console.ReadLine();
  ```

  Notice how the julie object is created by using the constructor, and explain that the properties are subsequently set by using the dot notation.

  Notice how the james object is created by using named properties. Emphasize that these named properties are set after the constructor is run, so they take precedence over the default values set by the constructor.





- 11. 取消注释文件中其余的代码。

注意，代码尝试将 James 的工资设置为负值。提醒学生，该属性阻止了负值。

- 12. 以非调试模式运行应用程序。

- 13. 当应用程序暂停时，强调应用程序已按预期工作，并且两名员工的详细信息显示正确，然后按 ENTER。

- 14. 当应用程序暂停时，强调应用程序已按预期工作，并且 James 的工资已被设置为 0 而不是负值，然后按 ENTER。

- 15. 关闭 Visual Studio。

**问题：** 如果在构造函数中设置了属性，并在实例化对象时使用命名属性设置同一属性，哪个优先级更高：构造函数中的值还是命名属性？

### 实验 A：创建和使用属性

- 练习 1：在接口中定义属性
- 练习 2：在类中实现属性
- 练习 3：使用类公开的属性

登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：25 分钟

## 目标

完成本实验后，您将能够：

- 在接口中定义属性。
- 在类中实现属性。
- 使用类公开的属性。

## 简介

在本实验中，您将在接口中定义属性，然后在类中实现这些属性。您还将使用测试应用程序验证属性是否按预期工作。

## 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

## 实验场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_33_0.png)

您被要求增强由 Fabrikam, Inc. 生产的多种科学设备驱动软件的功能。

之前实验中开发的测量设备软件必须通过使用属性来改进和简化，以便对 MeasureDataDevice 抽象类的私有数据成员提供受控访问。这样一来，其他开发人员可以编写软件以多种方式操作这些设备公开的数据。因此，这些开发人员将不再受该类当前提供的有限访问方法的限制。

在本实验中，您将修改 IMeasuringDevice 接口并添加以下属性：

- UnitsToUse：基于 Units 枚举的只读属性，公开 unitsToUse 字段。
- DataCaptured：公开 dataCaptured 字段的只读整数数组属性。
- MostRecentMeasure：公开 mostRecentMeasure 字段的只读整数属性。

- LoggingFileName：公开 loggingFileName 字段的读/写字符串属性。

您将保留 IMeasuringDevice 接口中的现有方法不变，因为更新后的软件必须支持仍然使用这些方法的旧应用程序。

您将修改之前实验中的 MeasureDataDevice 抽象类并实现这些属性。LoggingFileName 属性的 set 访问器将关闭现有的日志文件（如果已打开），然后使用指定名称打开一个新文件。其余属性将简单地返回基础字段的值。您将使用 MeasureMassDevice 类测试新功能。

## 练习 1：在接口中定义属性

### 场景

在本练习中，您将定义一个名为 IMeasuringDeviceWithProperties 的接口，包含以下公共属性：

- UnitsToUse。此只读属性将返回模拟设备使用的单位。
- DataCaptured。此只读属性将返回测量设备捕获的所有最近数据的副本。
- MostRecentMeasure。此只读属性将返回设备进行的最近一次测量。
- LoggingFileName。此读/写属性将返回并更新设备使用的日志文件的名称。

IMeasuringDeviceWithProperties 接口将继承自 IMeasuringDevice 接口；实现新接口的类始终需要实现 IMeasuringDevice 接口。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 向 IMeasuringDeviceWithProperties 接口添加属性。

## 任务 1：打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 10\Snippets 文件夹导入代码片段。
- 4. 打开 E:\Labfiles\Lab 10\Lab A\Ex1\Starter 文件夹中的 Module 10 解决方案。

## 任务 2：向 IMeasuringDeviceWithProperties 接口添加属性

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 IMeasuringDeviceWithProperties.cs 文件。
- 3. 删除注释 TODO：向接口添加属性。
- 4. 向接口添加一个名为 UnitsToUse 且类型为 Units 的只读属性。
- 5. 向接口添加一个名为 DataCaptured 且类型为 int[] 的只读属性。
- 6. 向接口添加一个名为 MostRecentMeasure 且类型为 int 的只读属性。
- 7. 向接口添加一个名为 LoggingFileName 且类型为 string 的读/写属性。
- 8. 生成解决方案并更正任何错误。

## 练习 2：在类中实现属性

### 场景

在本练习中，您将修改现有的 MeasureDataDevice 类（当前实现 IMeasuringDevice 接口）以实现 IMeasuringDeviceWithProperties 接口。在实现 LoggingFileName 属性时，您将在 set 访问器中实现逻辑，以检查日志文件是否打开，如果已打开，则关闭文件并使用更新后的名称打开一个新日志文件。

本练习的主要任务如下：

- 1. 打开入门项目。

- 2. 更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口。

## 任务 1：打开入门项目

注意：仅在您无法完成练习 1 时才执行此任务。如果您已成功定义 IMeasuringDeviceWithProperties 接口，请直接继续执行任务 2：更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口。

打开 E:\Labfiles\Lab 10\Lab A\Ex2\Starter 文件夹中的 Module 10 解决方案。此解决方案包含 IMeasuringDeviceWithProperties 接口的已完成版本。

## 任务 2：更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 打开 MeasureDataDevice.cs 文件。

- 3. 删除注释 TODO：实现 IMeasuringDeviceWithProperties 接口。

- 4. 修改类声明以实现 IMeasuringDeviceWithProperties 接口，而不是 ILoggingMeasuringDevice 接口。

IMeasuringDeviceWithProperties 接口继承自 ILoggingMeasuringDevice 接口，因此修改声明不会破坏与现有应用程序的兼容性；该类仍可以转换为 ILoggingMeasuringDevice 接口的实例。

- 5. 删除注释 TODO：添加 IMeasuringDeviceWithProperties 接口指定的属性。

您将在下一步中使用“实现接口”向导添加属性。

- 6. 使用“实现接口”向导为 IMeasuringDeviceWithProperties 接口中的每个方法生成方法存根。

- 7. 找到 **UnitsToUse** 属性的 **get** 访问器，然后删除引发 **NotImplementedException** 异常的默认主体。向 **UnitsToUse** 属性的 **get** 访问器添加代码以返回 **unitsToUse** 字段。

- 8. 找到 **DataCaptured** 属性的 **get** 访问器，然后删除引发 **NotImplementedException** 异常的默认主体。向 **DataCaptured** 属性的 **get** 访问器添加代码以返回 **dataCaptured** 字段。

- 9. 找到 **MostRecentMeasure** 属性的 **get** 访问器，然后删除引发 **NotImplementedException** 异常的默认主体。向 **MostRecentMeasure** 属性的 **get** 访问器添加代码以返回 **mostRecentMeasure** 字段。

- 10. 找到 **LoggingFileName** 属性的 **get** 访问器，然后删除引发 **NotImplementedException** 异常的默认主体。向 **LoggingFileName** 属性的 **get** 访问器添加代码以返回 **loggingFileName** 字段。

- 11. 按以下代码示例所示修改 **LoggingFileName** 属性的 set 访问器。

**注意：** 有一个名为 Mod10LoggingFileNamePropertySetAccessor 的代码片段可用，您可以使用它来添加此代码。

```
if (loggingFileWriter == null)
{
    // If the file has not been opened, simply update the file name.
    loggingFileName = value;
}
else
{
    // If the file has been opened, close the current file first,
    // and then update the file name and open the new file.
    loggingFileWriter.WriteLine("Log File Changed:");
    loggingFileWriter.WriteLine("New Log File: {0}", value);
    loggingFileWriter.Close();

    // Now update the logging file and open the new file.
    loggingFileName = value;

    // Check whether the logging file exists-if not, create it.
    if (!File.Exists(loggingFileName))
    {
        loggingFileWriter = File.CreateText(loggingFileName);
}
```





```
loggingFileWriter.WriteLine
    ("Log file status checked - Created");
    loggingFileWriter.WriteLine("Collecting Started");
}
else
{
    loggingFileWriter = new StreamWriter(loggingFileName);
    loggingFileWriter.WriteLine
    ("Log file status checked - Opened");
    loggingFileWriter.WriteLine("Collecting Started");
}
loggingFileWriter.WriteLine("Log File Changed Successfully");
}
```

LoggingFileName 属性的 set 访问器检查日志文件当前是否打开。如果日志文件尚未打开，set 访问器仅更新本地字段。但是，如果日志文件已打开，访问器将关闭当前日志文件，并使用新文件名打开一个新日志文件，同时更新本地字段。

- 12. 生成解决方案并更正任何错误。

## 练习 3：使用类公开的属性

### 场景

在本练习中，你将使用测试 harness 应用程序来测试你在上一个练习中开发的 MeasureDataDevice 类的功能。

本练习的主要任务如下：

- 1. 将测试 harness 添加到解决方案。
- 2. 更新测试 harness。
- 3. 使用测试 harness 测试属性。

### 任务 1：将测试 harness 添加到解决方案

本实验的测试 harness 应用程序是一个简单的 Windows® Presentation Foundation (WPF) 应用程序，旨在测试你刚刚修改的 MeasureDataDevice 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类抛出的任何异常。

- 1. 将测试 harness 添加到解决方案。测试 harness 是一个名为 Exercise3TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab A\Ex3\Starter\Exercise3TestHarness 文件夹中。
- 2. 将 Exercise3TestHarness 项目设置为解决方案的启动项目。

### 任务 2：更新测试 harness

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 查看测试应用程序的用户界面。

测试 harness 应用程序包含功能，使你能够测试在上一个练习中开发的属性。“开始收集”按钮创建 MeasureDataDevice 对象的新实例，并开始从模拟设备收集测量值。该应用程序包括显示应用程序输出的文本框。它还包括一个“更新”按钮，用于更新日志文件的文件名。最后，测试 harness 包含一个按钮，用于停止从模拟设备收集测量值并释放对象。

- 3. 打开 MainWindow.xaml.cs 文件。

> 注意：在以下步骤中，你将把值存储在 WPF 窗口中 TextBox 控件的 Text 属性中。这是一个字符串属性。在某些步骤中，你可能需要调用 ToString 方法将属性转换为字符串。

- 4. 删除注释 TODO: 添加代码以将 unitsBox 设置为当前单位。
- 5. 找到以下代码行。

```
unitsBox.Text = "";
```

- 6. 更新你在上一步中找到的代码，以将 unitsBox 对象的 Text 属性设置为 device 对象的 UnitsToUse 属性。
- 7. 删除注释 TODO: 添加代码以将 mostRecentMeasureBox 设置为来自设备的值。
- 8. 找到以下代码行。

```
mostRecentMeasureBox.Text = "";
```

- 9. 更新你在上一步中找到的代码，以将 mostRecentMeasureBox 对象的 Text 属性设置为 device 对象的 MostRecentMeasure 属性。
- 10. 删除注释 TODO: 更新以使用 LoggingFileName 属性。
- 11. 找到以下代码行。

```
loggingFileNameBox.Text = device.GetLoggingFile().Replace(labFolder, "");
```

- 12. 更新你在上一步中找到的代码，以将 loggingFileNameBox 对象的 Text 属性设置为 device 对象的 LoggingFileName 属性。你的代码应以与正在更新的代码相同的方式调用 string 类的 Replace 方法。
- 13. 删除注释 TODO: 更新以使用 DataCaptured 属性。
- 14. 找到以下代码行。

```
rawDataValues.ItemsSource = device.GetRawData();
```

- 15. 更新你在上一步中找到的代码，以将 rawDataValues 对象的 ItemsSource 属性设置为 device 对象的 DataCaptured 属性。
- 16. 在 updateButton_Click 方法中，删除注释 TODO: 添加代码以更新设备的日志文件名属性，并添加代码，将 device 对象的 LoggingFileName 属性设置为 labFolder 字段和 loggingFileNameBox 框的 Text 属性的串联。
- 17. 生成解决方案并更正任何错误。

### 任务 3：使用测试 harness 测试属性

- 1. 启动 Exercise3TestHarness 应用程序。
- 2. 单击“开始收集”。此操作会导致应用程序暂停 10 秒，期间生成一些测量数据，然后显示这些数据。此暂停是必要的，因为应用程序正在等待来自模拟设备的测量数据。
- 3. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 10\Lab A 文件夹，然后验证默认日志文件 LogFile.txt 是否已创建。

- 4. 返回到 Exercise3TestHarness 窗口。至少再等待 10 秒，以确保模拟设备已生成一些其他值，然后再执行以下步骤。
- 5. 将日志文件更改为 **LogFile2.txt**，然后单击 **更新**。
- **更新** 按钮调用你添加的代码以设置设备的 **LoggingFileName** 属性；因为设备正在运行，因此正在向日志文件记录值，该代码将关闭当前日志文件并打开一个新日志文件，其名称为你指定的名称。
- 6. 至少等待 10 秒，以确保模拟设备已生成一些其他值，然后再执行以下步骤。
- 7. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 10\Lab A 文件夹，然后验证新日志文件 LogFile2.txt 是否已创建。
- 8. 返回到 Exercise3TestHarness 窗口，然后单击“停止收集 / 释放对象”。
- 9. 关闭 Exercise3TestHarness 窗口。
- 10. 关闭 Visual Studio。
- 11. 使用记事本，打开 E:\Labfiles\Lab 10\Lab A 文件夹中的 LogFile.txt 文件。
- 12. 查看 LogFile.txt 文件的内容。
- 该文件包括测试 harness 中最初显示的值以及一些未显示的值。然后该文件指示日志文件已更改，并给出新日志文件的名称。
- 13. 打开 E:\Labfiles\Lab 10\Lab A 文件夹中的 LogFile2.txt 文件。
- 14. 查看 LogFile2.txt 文件的内容。
- 该文件指示日志文件已成功更改。然后该文件包括日志文件更改后采集的任何测量值，最后指示收集已停止且对象已被释放。
- 15. 关闭记事本。

## 实验室复习

- 在接口中声明属性的语法是什么？
- 自动属性和非自动属性之间的显著区别是什么？
- 如果你尝试向仅公开 **get** 访问器的属性写入，会发生什么？

## 复习问题

- 1. 在接口中声明属性的语法是什么？
- 2. 自动属性和非自动属性之间的显著区别是什么？
- 3. 如果你尝试向仅公开 get 访问器的属性写入，会发生什么？

### 第 2 课：创建和使用索引器

- 索引器是什么？
- 创建索引器
- 比较索引器和数组
- 在接口中定义索引器
- 演示：创建和使用索引器

属性通常提供对类型中单个项的访问。但是，某些类型本质上是多值的，例如数组或集合。同样，一个项可能包含你希望轻松访问的子元素。例如，你可以将字符串视为一组字符，并且可能需要通过属性提供对字符串字段中单个字符的访问。

访问集合中元素的最自然语法是使用类似数组的表示法，你可以通过定义索引器属性来提供此访问。

本课将向你介绍索引器，并描述如何在应用程序中使用索引器来封装数据。

### 目标

完成本课后，你将能够：

- 描述索引器的目的。
- 实现索引器。




- 通过使用公开索引器的类型来访问应用程序中的数据。
- 描述索引器与数组之间的差异。
- 在接口中定义索引器。

## 什么是索引器？

- 为访问集合中的成员提供类似数组的语法
- 可以使用与数组不同的下标，例如字符串而不是 int
- 可以重载

```
CustomerAddressBook addressBook = ...;
Address customerAddress = addressBook["a232"];
...
customerAddress = addressBook[99];
```

### 关键点

索引器提供了一种封装一组值的机制，就像属性封装单个值一样。你使用索引器来访问一组值中的单个值，但你使用 get 和 set 访问器来控制值的检索或设置方式，该方式基于作为参数传递给索引器的下标。

get 和 set 访问器使用类似属性的语法。

访问索引器使用与访问数组相同的语法。但是，使用索引器时，你拥有更大的灵活性。例如，使用索引器时，你可以使用非整数类型作为下标，而不是通常用于访问数组的整数。

以下代码示例演示了名为 CustomerAddressBook 的类型的简单索引器的用法。该类型提供一个索引器，使应用程序能够通过指定客户 ID 来检索客户的地址。客户 ID 作为字符串保存。

```csharp
CustomerAddressBook addressBook = ...;
// Use an indexer to find the address of a customer.
Address customerAddress = addressBook["a232"];
```

类型可以定义采用不同参数类型的重载索引器。例如，CustomerAddressBook 类型还可以提供一个基于整数引用编号检索客户地址的索引器，如以下代码示例所示。

```csharp
// Find the address of the customer with the specified reference.
Address customerAddress = addressBook[99];
```

除了定义采用不同参数的索引器外，索引器还可以返回不同的类型；它们不必返回定义索引器的类型的实例。

问题：在什么情况下可能希望向类型添加索引器？

### 其他阅读材料

有关属性与索引器比较的更多信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192952 的“属性与索引器的比较 (C# 编程指南)”页面。

## 创建索引器

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_47_0.png)

### 关键点

编写索引器是编写属性和使用数组的结合体。

你使用类似属性的语法来指定类型和 get 和 set 访问器，但索引器的名称始终是 this。你通过在方括号中使用类似数组的表示法来指定参数的类型和名称。

与属性一样，索引器也可以是只读的（它只有 get 访问器）或只写的（它只有 set 访问器）。

你可以在访问器中按名称访问索引器参数，在 set 访问器中，你可以使用 value 关键字来访问传递给索引器的值。

传递给索引器的参数仅用于定位要设置或获取的数据项。在 get 访问器中，你返回此位置找到的项，在 set 访问器中，你将 value 参数指定的数据存储在此位置。

以下代码示例演示了一个简单的索引器，它使应用程序能够根据客户 ID 查找客户地址或更新地址。地址存储在数据库中，通过 database 变量访问。

```
class AddressBook
{
 public Address this[string CustomerID]
 {
 get
 {
 return database.FindCustomer(CustomerID);
 }
 set
 {
 database.UpdateCustomer(CustomerID, value);
 }
 }
 ...
}
```

**重要**: 确保你采用某种错误处理策略，以处理客户端代码传入无效索引值的可能性。

**注意**: 不能定义静态索引器。

**问题**: *你应该使用什么信息作为索引器的参数？*

### 其他阅读材料

有关使用索引器的更多信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192953 的“使用索引器 (C# 编程指南)”页面。

## 比较索引器和数组

| | 数组 | 索引器 |
|---|---|---|
| 下标 | 必须使用数字下标来访问单个成员 | 可以使用非数字下标，例如字符串来访问单个成员 |
| 重载 | 不能在子类中重载 | 可以在子类中重载 |
| 方法参数 | 可以用作普通参数和 ref 或 out 参数 | 只能用作普通参数；不能用作 ref 或 out 参数 |

### 关键点

使用索引器时，你使用类似于数组的语法；但是，索引器与数组之间存在几个重要差异。

### 索引器下标

使用数组时，你通过使用数字下标来访问该数组的成员。例如，你可以访问数组中的第五个元素，并使用类似于 myArray[4] 的语法（假设基于零的索引）。使用数组时，你只能使用数字下标。索引器为你提供了更大的灵活性，因为你可以使用非数字下标。

### 重载索引器

你不能重载数组；其实现由运行时定义，所有继承自你的类的类都不能更改该数组的行为。但是，你对索引器的行为拥有完全控制权，继承自你的类的类可以重写索引器并提供自己的实现。

## 将索引器用作参数

前两个差异是使用索引器而不是数组的优势。两者都成立，因为当你使用索引器时，你实际上是在调用类中的一个方法（尽管这是由编译器处理的）。

当你调用采用 ref 或 out 参数的方法时，必须向该方法传递指向内存位置的指针。数组中的项可以直接映射到内存位置，因此可以用作采用 ref 或 out 参数的方法的参数。索引器不直接映射到内存位置，因此你不能将索引器用作 ref 或 out 参数，尽管你可以将它们作为值参数传递。

问题：如果必须按引用向方法传递值，你应该使用索引器还是数组？

## 在接口中定义索引器

索引器将数据暴露给使用的类。索引器不被视为实现细节，因此可以添加到接口中

```
interface IEmployeeDatabase
{
    Employee this[string Name] { get; set; }
}
```

不要指定访问修饰符

与属性一样，你不必同时指定两个访问器

与接口的所有成员一样，你可以选择隐式或显式实现索引器

### 关键点

你可以在接口中指定索引器。实现该接口的任何类随后都需要实现该索引器。要在接口中指定索引器，你添加索引器，不带访问修饰符，指定 get、set 或两个访问器。你用分号替换访问器的主体。

以下代码示例演示了接口中的索引器。

```
interface IEmployeeDatabase
{
    Employee this[string Name] { get; set; }
}
```

你可以在实现接口的类中隐式或显式实现索引器。

以下代码示例演示了一个隐式实现带有索引器的接口的类。

```
class EmployeeDatabase : IEmployeeDatabase
{
    public Employee this[string Name]
    get
    {
        ...
        return employee;
    }
    set
    {
        ...
    }
}
```

问题：如何使用接口向类添加多个采用相同参数的索引器？

## 演示：创建和使用索引器

在此演示中，你将看到如何：

- 向类添加索引器
- 使用索引器通过指定名称而不是索引来访问数组中的单个项

### 关键点

- 向类添加索引器，以便访问模拟数据库的类中的单个记录。
- 通过测试框架使用索引器。

### 演示步骤

- 1. 启动 Visual Studio。
- 2. 打开 E:\Demofiles\Mod10\Demo2\Starter\CreatingAndUsingAnIndexerDemo 文件夹中的 CreatingAndUsingAnIndexerDemo 解决方案。
- 3. 打开 EmployeeDatabase.cs 文件，然后查看 EmployeeDatabase 类。

请注意，该类存储一个 Employee 对象数组。




注意 AddToDatabase 方法，然后解释它如何将 Employee 对象添加到数组并递增指向数组顶部的指针。

- 4. 取消注释返回 Employee 对象的索引器。注意索引器如何采用名为 Name 的字符串参数，并遍历数组中的每个员工，直到找到具有匹配 Name 属性的员工。然后它返回该值。如果在遍历整个数组后未找到匹配项，则返回 null。

- 5. 打开 Program.cs 文件，取消注释已注释的代码，然后解释此代码如何使用索引器通过指定员工名称来检索 Employee 实例。

- 6. 不调试运行应用程序。

注意应用程序按预期运行，从数据库检索的两个员工的详细信息显示正确，然后按 ENTER。

- 7. 关闭 Visual Studio。

问题：可以开发多个具有相同参数集的索引器吗？

### 实验 B：创建和使用索引器

- 练习 1：实现用于访问控制寄存器中位的索引器
- 练习 2：使用类公开的索引器

登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：25 分钟**

### 目标

完成本实验后，您将能够：

- 实现索引器以提供对类中项的访问。
- 使用索引器查询和修改数据。

### 简介

在本实验中，您将向类添加索引器。然后，您将使用测试应用程序验证索引器是否正确运行。

### 实验设置

在本实验中，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

### 实验场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_57_0.png)

驱动某些设备的软件提供对这些设备内部使用的控制寄存器的访问。您之前已了解如何通过将寄存器中保存的整数数据转换为二进制字符串来显示这些寄存器中的数据。现在，您被要求提供对寄存器中各个位的读/写访问。

在本实验中，您将定义名为 ControlRegister 的新结构，该结构包含以下成员：

- registerData：表示控制寄存器值的私有整数字段。
- RegisterData：公开 registerData 字段的读/写属性。
- 索引器：使用类似数组的表示法提供对 registerData 字段中各个位的读/写访问。例如，如果 DeviceRegister 是 ControlRegister 结构的实例，则语句 DeviceRegister[2] = 1 将 registerData 字段的第 2 位设置为值 1，而语句 x = DeviceRegister[3] 将返回 registerData 字段中第 3 位的值。索引器必须确保所有分配的值均为 0 或 1。

在本实验中，您将使用位运算符来访问控制寄存器中的位。您将使用左移运算符 (<<)、右移运算符 (>>)、非运算符 (~)、AND 运算符 (&) 和 OR 运算符 (|)。

以下代码示例演示了如何使用 AND 运算符和左移运算符来检查控制寄存器中的第五位是 0 还是 1。

```
registerData & (1 << index)
If registerData = 3 and index = 5:
1       : 0 0 0 0 0 0 0 1
1 << 5  : 0 0 1 0 0 0 0 0
registerData       : 0 0 0 0 0 0 1 1
registerData & (1 << 5) : 0 0 0 0 0 0 0 0
The result is 0 so the bit was 0. If the fifth bit in the register was 1 the result would have been a value other than 0.
```

## 练习 1：实现用于访问控制寄存器中位的索引器

### 场景

在本练习中，您将向表示控制寄存器的 ControlRegister 类添加索引器。该类将在整数字段中存储控制寄存器的值，您将使用位运算符来检索和更新寄存器中的位。

本练习的主要任务如下：

- 1. 打开启动项目。
- 2. 向 ControlRegister 类添加索引器。

### 任务 1：打开启动项目

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。

- 2. 打开 Visual Studio 2010。

- 3. 打开 E:\\Labfiles\\Lab 10\\Lab B\\Ex1\\Starter 文件夹中的 Module10 解决方案。

### 任务 2：向 ControlRegister 类添加索引器

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 ControlRegister.cs 文件。
- 3. 删除注释 TODO: Add an indexer to enable access to individual bits in the control register，并向类添加公共索引器。索引器应以名为 index 的 int 作为参数，并返回 int。
- 4. 向索引器添加 get 访问器。在 get 访问器中，添加代码以确定 registerData 对象中由 index 参数指定的位是设置为 0 还是 1，并返回该位的值。

提示：使用逻辑 AND 运算符 (&) 和左移运算符 (<<) 来确定将 registerData 对象中的值左移 index 对象的值后的结果是零还是非零。如果结果为零，则返回 0；否则，返回 1。您可以使用以下代码示例来协助完成此步骤。

```
// Incomplete-Use this as part of your solution.
(registerData & (1 << index)) != 0
```

- 5. 向索引器添加 set 访问器。在 set 访问器中，添加代码以验证指定的参数是 1 还是 0。如果不是这些值之一，则抛出带有消息 "Argument must be 1 or 0" 的 ArgumentException 异常。
- 6. 在 set 访问器中，如果 value 为 1，则添加代码以将 registerData 字段中由 index 对象指定的位设置为 1；否则，将此位设置为 0。

提示：使用复合赋值运算符 |= 和 &= 将整数值中的指定位设置为 1 或 0。使用表达式 (1 << index) 来确定要在整数值中设置哪个位。

- 7. 生成解决方案并更正任何错误。

## 练习 2：使用类公开的索引器

### 场景

在本练习中，您将使用测试框架来访问在上一个练习中实现的 ControlRegister 类中的位。

本练习的主要任务如下：

- 1. 将测试框架添加到解决方案。
- 2. 更新测试框架。
- 3. 使用测试框架测试 ControlRegister 类。

### 任务 1：将测试框架添加到解决方案

本实验的测试框架应用程序是一个简单的控制台应用程序，旨在测试您已向其中添加索引器的 ControlRegister 类的功能。它不包含任何异常处理，以确保不会隐藏您开发的类抛出的任何异常。

- 1. 将测试框架添加到解决方案。测试框架是名为 Exercise2TestHarness 的项目，位于 E:\\Labfiles\\Lab 10\\Lab B\\Ex2\\Starter\\Exercise2TestHarness 文件夹中。
- 2. 将 Exercise2TestHarness 项目设置为解决方案的启动项目。

### 任务 2：更新测试框架

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 Program.cs 文件。
- 3. 删除 TODO 注释。
- 4. 添加代码以创建名为 register 的 ControlRegister 类的新实例。
- 5. 添加代码以将 register 对象的 RegisterData 属性设置为 8。
- 6. 添加以下代码，该代码写入 RegisterData 属性的当前值，并使用索引器将 ControlRegister 对象的前八位写入控制台。

> 注意：可用名为 Mod10WriteRegisterData 的代码片段，您可以使用它来添加此代码。

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 7. 添加语句，将消息 “Set Bit 1 to 1” 写入控制台。
- 8. 添加语句，将 register 对象中索引 1 处的位设置为 1。
- 9. 添加代码，向控制台写入空行。
- 10. 添加以下代码，该代码写入 RegisterData 属性的当前值，并使用索引器将 ControlRegister 对象的前八位写入控制台。

> 注意：您可以使用 Mod10WriteRegisterData 代码片段来添加此代码。

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 11. 添加语句，将消息 “Set Bit 0 to 1” 写入控制台。
- 12. 添加代码，将 register 对象中索引 0 处的位设置为 1。
- 13. 添加代码，向控制台写入空行。
- 14. 添加以下代码，该代码写入 RegisterData 属性的当前值，并使用索引器将 ControlRegister 对象的前八位写入控制台。

> 注意：您可以使用 Mod10WriteRegisterData 代码片段来添加此代码。





```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 15. 生成解决方案并更正任何错误。

## 任务 3：使用测试 harness 测试 ControlRegister 类

- 1. 启动 Exercise2TestHarness 应用程序。

- 2. 验证控制台输出是否正确。输出应类似于以下代码示例。

```
RegisterData : 8
Bit 0: 0
Bit 1: 0
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 1 to 1

RegisterData : 10
Bit 0: 0
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 0 to 1

RegisterData : 11
Bit 0: 1
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0
```

- 3. 关闭 Exercise2TestHarness 窗口。

- 4. 关闭 Visual Studio。

## 实验室复习

- 可以在子类中重载索引器吗？

- 在你的类中使用索引器有哪些优势？

- 在什么情况下在你的类中使用索引器不合适？

## 复习问题

- 1. 可以在子类中重载索引器吗？

- 2. 在你的类中使用索引器有哪些优势？

- 3. 在什么情况下在你的类中使用索引器不合适？

### 第 3 课

### 重载运算符

- 什么是运算符重载？
- 重载运算符
- 重载运算符时的限制
- 重载运算符时的最佳实践
- 实现和使用转换运算符
- 演示：重载运算符

Visual C# 定义的许多内置类型都提供运算符，以便你对其执行一些常见操作。例如，Visual C# 定义了 +、-、* 和 / 等运算符，它们在数值数据上具有明确定义的行为。但是，你也已看到 + 运算符可以用于字符串类型，此时其行为截然不同；字符串类型的 + 运算符会将字符串连接在一起。这是重载运算符的一个示例。

你可以为自己的类型实现重载运算符。本课展示如何定义和实现运算符重载。它还描述了在为你的类型定义运算符时应遵循的一些最佳实践。

## 目标

完成本课后，你将能够：

- 描述运算符重载的工作原理。
- 定义重载运算符。
- 解释重载运算符时的限制。
- 解释运算符重载的最佳实践。
- 描述如何实现和使用转换运算符。

## 什么是运算符重载？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_67_0.png)

## 关键点

Visual C# 包含多个运算符，可用于对对象执行常见操作。你可以使用这些运算符来构造表达式。每个运算符的确切行为取决于你对其执行操作的对象的类型。

运算符是一种特殊方法，它接受一组参数并返回一个值。当你调用运算符时，操作数会作为参数传递给此方法，方法返回的值用作运算符的结果。当你重载运算符时，你会为此方法提供自己的实现。

Visual C# 定义了三类可重载的运算符：

- 一元运算符。这些运算符包括 !、++、--、+ 和 –。重载这些运算符时，需指定一个参数，该参数必须与定义运算符的类属于同一类型。

- 二元运算符。这些运算符包括 *、/、+、- 和 %。重载这些运算符时，需指定两个参数，其中至少一个参数必须与定义运算符的类属于同一类型。

- 转换运算符。你可以使用这些运算符将数据从一种类型更改为另一种类型。重载这些运算符时，需指定一个参数，该参数包含要从中转换的数据。此数据可以是任何有效类型。

你无法重载 Visual C# 定义的所有运算符。下表总结了哪些运算符可以重载，哪些不可以。

| 运算符 | 是否可重载 |
| :--- | :--- |
| +, -, !, ~, ++, --, true, false | 这些一元运算符可以重载。 |
| +, -, *, /, %, &, \|, ^, <<, >> | 这些二元运算符可以重载。 |
| ==, !=, <, >, <=, >= | 这些比较运算符可以重载。 |
| &&, \|\| | 条件逻辑运算符不能重载，但它们使用 & 和 \| 进行求值，而 & 和 \| 可以重载。 |
| [] | 数组索引运算符不能重载，但你可以定义索引器。 |
| () | 强制转换运算符不能重载，但你可以定义新的转换运算符，如本模块后面所述。 |
| +=, -=, *=, /=, %=, &=, |=, ^=, <<=, >>= | 赋值运算符不能重载，但例如 += 会使用可重载的 + 进行求值。 |
| =, ., ?:, ->, new, is, sizeof, typeof | 这些运算符不能重载。 |

问题：如果在类型中重载 + 运算符，编译器是否会自动生成等效的 - 运算符？

## 重载运算符

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_69_0.png)

## 关键点

要定义自己的运算符行为，必须重载所选运算符。你使用带有返回类型和参数的类方法语法，但方法名称是关键字 operator 与要重载的运算符的符号组合在一起。例如，要重载 + 运算符，你需定义名为 operator + 的方法。

例如，以下代码示例显示了一个名为 Hour 的用户定义结构，它定义了一个二元 + 运算符来相加两个 Hour 实例。

```
struct Hour
{
    public Hour(int initialValue)
    {
        this.value = initialValue;
    }

    public static Hour operator +(Hour lhs, Hour rhs)
    {
        return new Hour(lhs.value + rhs.value);
    }

    ...
    private int value;
}
```

请注意 operator + 方法的以下几点：

- 所有运算符必须是 public。
- 所有运算符必须是 static。运算符从不具有多态性，不能使用 virtual、abstract、override 或 sealed 修饰符。

提示：在声明高度样式化的功能（例如运算符）时，为参数采用命名约定很有用。例如，开发人员通常对二元运算符使用 lhs 和 rhs（分别是 left-hand side 和 right-hand side 的缩写）。

当你对两个 Hour 类型的表达式使用 + 运算符时，Visual C# 编译器会自动将你的代码转换为对 operator + 方法的调用。请参考以下代码示例。

```
Hour Example(Hour a, Hour b)
{
    return a + b;
}
```

Visual C# 编译器将上述代码转换为类似于以下代码示例的代码（这是伪代码，不是合法的 Visual C# 语法）。

```
Hour Example(Hour a, Hour b)
{
    return Hour.operator +(a,b); // pseudocode
}
```

声明运算符时必须遵循的最后一条规则是：至少有一个参数始终必须是包含类型。在前面的 Hour 类 operator + 方法示例中，参数 a 或 b 中至少一个必须是 Hour 对象。在此示例中，两个参数都是 Hour 对象。

运算符遵循通常的重载规则，你可以在类中重载运算符任意多次，只要 Visual C# 编译器能够区分每个重载（类中的签名必须唯一）即可。例如，你可以定义 operator + 方法的另一个实现，以将整数（小时数）添加到 Hour 对象——第一个



parameter 可以是 Hour 对象，第二个 parameter 可以是整数对象。

Question: 重载运算符的第一个操作数必须是包含类型吗？

## 重载运算符时的限制

- 1. 不能更改运算符的优先级或结合性
- 2. 不能更改运算符的多重性
- 3. 不能发明新运算符（改用方法）
- 4. 不能更改内置类型的运算符含义
- 5. 不能重载所有运算符，例如点 (.) 运算符
- 6. 必须成对定义某些运算符（==, != 等）

## 关键点

重载运算符时，您可以完全控制操作的执行方式；但是，有一些适用于运算符的规则是您无法更改的：

- 不能更改运算符的优先级或结合性。优先级和结合性基于运算符符号（例如 +），而不是基于使用运算符符号的类型（例如 int）。因此，表达式 a + b * c 始终与 a + (b * c) 相同，无论 a、b 和 c 的类型如何。
- 不能更改运算符的多重性（操作数的数量）。例如，*（乘法符号）是二元运算符（有两个操作数）。如果为自己的类型声明 * 运算符，它必须是二元运算符。同样，++ 是一元运算符（接受一个操作数）；如果在自己的类型中声明 ++，它必须是一元操作。
- 不能发明新的运算符符号。例如，您不能创建新的运算符符号，例如 **，用于将一个数字提升到另一个数字的幂。如果必须执行没有运算符的操作，则必须改为创建方法。
- 不能更改运算符应用于内置类型时的含义。例如，表达式 1 + 2 具有预定义的含义，您不能覆盖此含义。事实上，在自己的类型中定义运算符时，该操作的至少一个操作数必须是包含类型，因此您无法定义所有操作数都是内置类型的操作。

此外，必须成对实现比较运算符。例如，如果重载 > 运算符，则还必须重载 < 运算符。如果重载 == 运算符，则还必须重载 != 运算符。

> 注意：如果在类中定义 == 运算符和 != 运算符，还应重写从 System.Object（如果创建的是结构，则为 System.ValueType）继承的 Equals 和 GetHashCode 方法。Equals 方法应表现出与 == 运算符完全相同的行为。（应以另一个为基础定义其中一个。）GetHashCode 方法由 Microsoft .NET Framework 中的其他类使用（例如，在将对象用作哈希表中的键时）。

Question: 如何更改运算符的多重性？

## 延伸阅读

有关使用 Equals 方法的详细信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=192954 上的 Object.Equals Method (Object) 页面。

## 重载运算符的最佳实践

### 定义对称运算符

### 不要修改操作数

```csharp
public static Salary operator +(Salary salary, double number)
{
    return new Salary(salary.amount + number);
}
```

```csharp
public static Salary operator +(double number, Salary salary)
{
    return salary + number;
}
```

### 仅定义有意义的运算符

```csharp
public static BankAccount operator <<(BankAccount account, decimal amount)
{
    ...
}
```

```csharp
public static BankAccount operator -(BankAccount account, decimal amount)
{
    ...
}
```

## 关键点

为自己的类型定义重载运算符时，应尽可能遵循以下最佳实践：

- 不要修改操作数。
- 定义对称运算符。
- 仅定义有意义的运算符。

## 不修改操作数

运算符绝不应更改其任何操作数的值。如果这些操作数中的任何一个是引用类型，则使用运算符除了返回结果之外，还会更改操作数的值（运算符会导致副作用）。例如，在以下代码示例中，Salary 类提供 + 运算符，用于将十进制值添加到类中的 amount 字段，并将更新后的 Salary 对象作为结果返回。

```csharp
class Salary
{
    private decimal amount;
    public decimal Amount
    {
        get { return this.amount; }
    }

    public Salary(decimal amt)
    {
        this.amount = amt;
    }
    ...

    public static Salary operator +(Salary salary, decimal number)
    {
        salary.amount += number;
        return salary;
    }
}
```

这是一种糟糕的实现，因为 + 运算符更改了第一个操作数的值。当 + 运算符完成时，第一个操作数中的 amount 字段与结果具有相同的值。在以下代码示例中，newSalary.Amount 中的值为 109，但 salary.Amount 中的值也是 109，而大多数用户预期它应保持为 99。

> 注意：如果 Salary 是结构而不是类，则不会发生此副作用，因为 Salary 参数将按值而非按引用传递给 + 运算符。

```csharp
Salary salary = new Salary(99);
Salary newSalary = salary + 10;
Console.WriteLine("{0} {1}", salary.Amount, newSalary.Amount);
Output:
---
109 109
```

相反，您应该返回一个包含新值的新对象，如以下代码示例所示。

```csharp
class Salary
{
    private decimal amount;
    public decimal Amount
    {
        get { return this.amount; }
    }
    public Salary(decimal amt)
    {
        this.amount = amt;
        ...
        public static Salary operator +(Salary salary, decimal number)
        {
            return new Salary(salary.Amount + number);
        }
    }
}
```

## 定义对称运算符

定义二元运算符时，应避免对操作数施加顺序。如果运算符满足交换律，则指定操作数的顺序不应产生任何逻辑差异。在 Salary 类示例中，表达式 salary + 99 和 99 + salary 应具有相同的结果。

请记住，重载运算符时，第一个操作数用作第一个参数，第二个操作数用作第二个参数。因此，为了支持这两种加法形式，Salary 类必须提供以下代码示例中所示的 + 运算符的两个实现。编译器不会自动为您添加对称运算符。

```csharp
public static Salary operator +(Salary salary, decimal number)
{
    return new Salary(salary.Amount + number);
}
public static Salary operator +(decimal number, Salary salary)
{
    // Call the first operator - avoid code duplication.
    return salary + number;
}
```

请注意，+ 运算符的第二个实现只是通过交换两个操作数来调用第一个实现。这是一种良好做法，因为它确保定义操作的逻辑保持在单个运算符中，因此更易于维护。

## 仅定义有意义的运算符

与属性一样，只有在自然而有意义的情况下才应定义运算符。例如，您可能不应该在模拟银行账户的类上定义 + 或 - 运算符来添加或删除资金。这是因为银行在添加或删除资金时通常会执行许多额外检查，而这并非简单的加法或减法操作。相反，您应该提供 Deposit 和 Withdraw 方法，以更有意义的方式封装这些检查。

Question: 为什么应该始终返回新对象，而不是更新其中一个操作数？

## 实现和使用转换运算符

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_78_0.png)

## 关键点

转换运算符将表达式从一种类型转换为另一种类型。

转换可以是隐式转换，也可以是显式转换。当将表达式从一种类型更改为更具体的类型且没有精度损失时，会发生隐式转换。这称为扩大转换。实现扩大转换的运算符可以由编译器自动调用，无需程序员进行任何额外干预。例如，在以下代码示例中，将整数表达式赋值给 double 变量的语句应始终成功且不丢失数据，因为 int 的范围和精度小于 double 类型。

```csharp
int i = 99;
double d = i; // Safe, widening conversion from int to double
```

显式转换发生在从一种类型更改为不太具体的类型且存在数据丢失风险时。这称为缩小转换。由于可能丢失数据，缩小转换不会自动执行，而是要求程序员指定强制转换。将 double



将值转换为整数是需要强制转换的缩小转换示例，如下面的代码示例所示。

```
double d = 99.9;
int i = (int)d; // Data loss, narrowing conversion from double to int
```

在此示例中，d 中存储的值在转换过程中被截断，因此存储在 i 中的结果是 99。

## 定义转换运算符

声明用户定义转换运算符的语法与声明重载运算符的语法类似。转换运算符必须是 public，并且也必须是 static。转换运算符的名称要么是隐式（implicit，如果它实现扩大转换），要么是显式（explicit，如果它实现缩小转换）。

下面的代码示例显示了一个转换运算符，该运算符允许 Hour 对象隐式转换为 int。这是一种安全的转换，因为所有小时都有等效的整数值。

```
struct Hour
{
    ...
    public static implicit operator int (Hour from)
    {
        return from.value;
    }
    private int value;
}
```

你将要转换的源类型（Hour）声明为单个参数，并在 operator 关键字之后声明目标类型（int）。

当你声明转换运算符时，必须使用 implicit 和 explicit 关键字指定它是隐式转换运算符还是显式转换运算符。

你可以调用隐式转换运算符而无需强制转换，如下面的代码示例所示。

```
class Example
{
    public static void MyOtherMethod(int parameter) { ... }
    public static void Main()
    {
        Hour Lunch = new Hour(12);
    }
} Example.MyOtherMethod(Lunch); // implicit conversion
}
```

下面的代码示例显示了一个显式转换运算符，该运算符将 int 对象转换为 Hour 对象。请注意，返回类型现在是 Hour，参数是 int。这是一个缩小操作，因为并非所有整数值都表示有效的小时。转换运算符通过使用整数参数除以 24 后的余数来构建 Hour 对象，如下面的代码示例所示。

```
struct Hour
{
    ...
    public Hour(int hr)
    {
        this.value = hr % 24;
    }

    public static explicit operator Hour (int from)
    {
        return new Hour(from);
    }

    private int value;
}
```

你应该在什么情况下将转换运算符声明为显式或隐式？如果转换始终安全，不会有信息丢失的风险，并且不会抛出异常，则可以将其定义为隐式转换。否则，应将其声明为显式转换。

## 对称运算符和转换

转换运算符为你提供了解决提供对称运算符问题的替代方法。例如，假设你定义了 + 运算符，以便将 Hour 对象添加到 Hour 对象，以及将 Hour 对象添加到 int 值。你不需要为 Hour 结构提供三个版本的 + 运算符（Hour + Hour、Hour + int 和 int + Hour），而是可以提供一个单一版本的 operator+，该版本接受两个 Hour 参数和一个隐式 int 到 Hour 转换运算符，如下面的代码示例所示。

```
struct Hour
{
    public Hour(int hr)
    {
        this.value = hr % 24;
    }
    public static Hour operator +(Hour lhs, Hour rhs)
    {
        return new Hour(lhs.value + rhs.value);
    }
    public static implicit operator Hour (int from)
    {
        return new Hour (from);
    }
    ...
    private int value;
}
```

如果你将 Hour 对象添加到 int 对象（无论顺序如何），Visual C# 编译器会自动将 int 对象转换为 Hour 对象，然后使用两个 Hour 参数调用 + 运算符。

**问题：** 你应该在什么情况下使用显式转换？

## 演示：重载运算符

在此演示中，你将看到如何：

- 在类中重载 `+` 运算符
- 使用 `+` 运算符实现将对象添加到数组的逻辑

### 关键点

- 向类添加 `+` 运算符。
- 在使用类中使用 `+` 运算符。
- 在使用类中使用 `+=` 语法。

### 演示步骤

1. 启动 Visual Studio。
2. 打开 E:\Demofiles\Mod10\Demo3\Starter\OverloadingAnOperator 文件夹中的 OverloadingAnOperator 解决方案。
3. 打开 EmployeeDatabase.cs 文件，然后查看 EmployeeDatabase 类。

请注意，该类存储 `Employee` 对象数组，与上一演示中的相同。

4. 取消注释返回 **EmployeeDatabase** 对象的 `+` 运算符。请注意，`+` 运算符将 **EmployeeDatabase** 对象和 **Employee** 对象作为参数，将 **Employee** 对象添加到数据库，然后返回对数据库的引用。

5. 打开 Program.cs 文件。

6. 在 Program.cs 文件中，取消注释被注释的代码。

   请注意，此代码如何同时使用 `+` 语法和 `+=` 语法将多个 **Employee** 对象添加到数据库。

7. 以非调试方式运行应用程序。

8. 关闭 Visual Studio。

问题：你可以在什么情况下使用 `+=` 语法来缩写加法操作？

### 实验 C：重载运算符

- 练习 1：定义 Matrix 和 MatrixNotCompatibleException 类型
- 练习 2：为 Matrix 类型实现运算符
- 练习 3：测试 Matrix 类型的运算符

### 登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：40 分钟**

### 目标

完成本实验后，你将能够：

- 定义模拟矩阵的新类型。
- 为矩阵类型实现运算符。
- 使用矩阵类型定义的运算符。

### 简介

在本实验中，你将创建模拟方阵的新类型。你将为该类型实现加法、减法和乘法运算符，并测试这些运算符是否正确运行。

## 实验设置

对于本实验，你将使用可用的虚拟机环境。在开始本实验之前，你必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

## 实验场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_86_0.png)

Fabrikam, Inc. 生产的某些工程设备必须执行涉及矩阵的计算。你被要求实现一种新的可重用类型，该类型可以执行简单的矩阵操作。

在本实验中，你将创建名为 Matrix 的新类型。该类型将实现简单的 n × n 方阵。n 的值将在构造函数中指定，矩阵的数据将存储在二维数组中。Matrix 类型将通过数组属性提供对数组中数据的读/写访问。

你将为 Matrix 类型实现以下运算符：

- * 运算符将执行矩阵乘法。它将返回一个新矩阵，该矩阵是与作为参数提供的另一个矩阵相乘的乘积。
- + 运算符将执行矩阵加法。它将返回一个新矩阵，该矩阵是与作为参数提供的另一个矩阵相加的结果。
- - 运算符将执行矩阵减法。它将返回一个新矩阵，该矩阵是与作为参数提供的另一个矩阵相减的结果。

所有运算符都将执行错误检查，以确保矩阵兼容。

要添加矩阵，请将一个矩阵中的每个元素添加到另一个矩阵中的相应元素。要添加两个矩阵 y 和 z，请通过将元素 y[a, b] 添加到 z[a, b] 来计算结果矩阵中每个元素 x[a, b]。减去矩阵类似；对于结果矩阵中的每个元素 x[a, b]，计算 y[a, b] - z[a, b]。

要乘以矩阵，请计算一个矩阵中每行的值与另一个矩阵中每列的值的乘积之和。要计算结果矩阵中每个元素 x[a, b]，必须计算第一个矩阵中行 a 的每个值与第二个矩阵中列 b 的每个值的乘积之和。例如，要计算放置在结果矩阵 x[3,2] 中的值，请计算第一个矩阵中第 3 行的每个值与第二个矩阵中第 2 列的每个值的乘积之和。

## 练习 1：定义 Matrix 和 MatrixNotCompatibleException 类型

### 场景

在此练习中，你将定义一个 Matrix 类来表示矩阵。你将向类添加索引器，以便访问矩阵中的单个数据项，并将重写 ToString 方法以返回表示矩阵的格式化字符串。你还将定义 MatrixNotCompatibleException 异常类。当运算符应用于两个不兼容的矩阵时，将使用 MatrixNotCompatibleException 类；例如，因为它们大小不同。MatrixNotCompatibleException 类将包括作为只读属性公开的字段，用于引用执行操作的矩阵。这些字段将通过构造函数设置。

此练习的主要任务如下：

1. 打开启动项目。
2. 创建 Matrix 类。
3. 创建 MatrixNotCompatibleException 异常类。

### 任务 1：打开启动项目

1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
2. 打开 Visual Studio 2010。





- 3. 在 E:\Labfiles\Lab 10\Lab C\Ex1\Starter 文件夹中打开 Module10 解决方案。

## 任务 2：创建 Matrix 类

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 打开 Matrix.cs 文件。

- 3. 删除注释 TODO: Add the Matrix class，并向 MatrixOperators 命名空间添加一个公共 Matrix 类。

- 4. 向 Matrix 类添加一个名为 data 的二维整数数组。

- 5. 向 Matrix 类添加一个公共构造函数。构造函数应接受一个名为 size 的单个整数参数，并使用构造函数传递的值作为数组每个维度的大小，将 data 数组初始化为方形数组。

- 6. 在构造函数之后，添加以下代码以向类添加索引器。您可以手动键入此代码，也可以使用 Mod10MatrixClassIndexer 代码片段。

```csharp
public int this[int RowIndex, int ColumnIndex]
{
    get
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
        else
        {
            return data[RowIndex, ColumnIndex];
        }
    }

    set
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
        else
        {
            data[RowIndex, ColumnIndex] = value;
        }
    }
}
```

索引器接受两个参数，一个指示行，另一个指示列。索引器检查值是否在当前矩阵的范围内（即它们不大于矩阵），然后从 data 数组返回索引项的值。

- 7. 在索引器之后，添加以下代码以重写 Matrix 类的 ToString 方法。您可以手动键入此代码，也可以使用 Mod10MatrixClassToStringMethod 代码片段。

```csharp
public override string ToString()
{
    StringBuilder builder = new StringBuilder();

    // Iterate over every row in the matrix.
    for (int x = 0; x < data.GetLength(0); x++)
    {
        // Iterate over every column in the matrix.
        for (int y = 0; y < data.GetLength(1); y++)
        {
            builder.AppendFormat("{0}\t", data[x, y]);
        }
        builder.Append(Environment.NewLine);
    }

    return builder.ToString();
}
```

- 8. 生成解决方案并更正任何错误。

## 任务 3：创建 MatrixNotCompatibleException 异常类

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 如果 Matrix.cs 文件尚未打开，请打开它。

- 3. 删除注释 TODO: Add the MatrixNotCompatibleException exception class comment，并向 MatrixOperators 命名空间添加一个公共 MatrixNotCompatibleException 类。

- 4. 修改 MatrixNotCompatibleException 类以继承自 Exception 类。

- 5. 向 MatrixNotCompatibleException 类添加一个名为 firstMatrix 的 Matrix 类型字段，并将其实例化为 null。

- 6. 向 MatrixNotCompatibleException 类添加一个名为 secondMatrix 的 Matrix 类型字段，并将其实例化为 null。

- 7. 向 MatrixNotCompatibleException 类添加一个名为 FirstMatrix 的 Matrix 类型属性，然后添加一个返回 FirstMatrix 字段的 get 访问器。

- 8. 向 MatrixNotCompatibleException 类添加一个名为 SecondMatrix 的 Matrix 类型属性，然后添加一个返回 SecondMatrix 字段的 get 访问器。

- 9. 向 MatrixNotCompatibleException 类添加以下构造函数。您可以手动键入此代码，也可以使用 Mod10MatrixNotCompatibleExceptionClassConstructors 代码片段。

```csharp
public MatrixNotCompatibleException()
    : base()
{
}

public MatrixNotCompatibleException(string message)
    : base(message)
{
}

public MatrixNotCompatibleException(string message,
    Exception innerException)
    : base(message, innerException)
{
}

public MatrixNotCompatibleException(SerializationInfo info,
    StreamingContext context)
    : base(info, context)
{
}
```

- 10. 向 MatrixNotCompatibleException 类添加一个构造函数。构造函数应接受两个 Matrix 对象和一个 string 对象作为参数。构造函数应使用 string 对象调用基构造函数，并使用 Matrix 参数实例化 matrix1 和 matrix2 字段。

- 11. 生成解决方案并更正任何错误。

练习结束时，您的代码应类似于以下代码示例。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Runtime.Serialization;

namespace MatrixOperators
{
    public class Matrix
    {
        int[,] data;

        public Matrix(int Size)
        {
            data = new int[Size, Size];
        }

        public int this[int RowIndex, int ColumnIndex]
        {
            get
            {
                if (RowIndex > data.GetUpperBound(0) ||
                    ColumnIndex > data.GetUpperBound(0))
                {
                    throw new IndexOutOfRangeException();
                }
                else
                {
                    return data[RowIndex, ColumnIndex];
                }
            }
            set
            {
                if (RowIndex > data.GetUpperBound(0) ||
                    ColumnIndex > data.GetUpperBound(0))
                {
                    throw new IndexOutOfRangeException();
                }
                else
                {
                    data[RowIndex, ColumnIndex] = value;
                }
            }
        }
    }
}
```

```csharp
public override string ToString()
{
    StringBuilder builder = new StringBuilder();
    // Iterate over every row in the matrix.
    for (int x = 0; x < data.GetLength(0); x++)
    {
        // Iterate over every column in the matrix.
        for (int y = 0; y < data.GetLength(1); y++)
        {
            builder.AppendFormat("{0}\t", data[x, y]);
        }
        builder.Append(Environment.NewLine);
    }
    return builder.ToString();
}
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
    public Matrix FirstMatrix
    {
        get
        {
            return firstMatrix;
        }
    }
    public Matrix SecondMatrix
    {
        get
        {
            return secondMatrix;
        }
    }
    public MatrixNotCompatibleException()
    : base()
    {
    }
    public MatrixNotCompatibleException(string message)
    : base(message)
    {
    }
}
```

```csharp
public MatrixNotCompatibleException(string message,
    Exception innerException)
    : base(message, innerException)
{
}

public MatrixNotCompatibleException(SerializationInfo info,
    StreamingContext context)
    : base(info, context)
{
}

public MatrixNotCompatibleException(Matrix matrix1,
    Matrix matrix2, string message)
    : base(message)
{
    firstMatrix = matrix1;
    secondMatrix = matrix2;
}
}
```

## 练习 2：为 Matrix 类型实现运算符

## 场景

在本练习中，您将向 Matrix 类添加加法、减法和乘法运算符。本练习中添加的运算符仅在两个操作数为相同大小的矩阵时才会运行。您将确保操作数大小相同——如果不是，则会引发 MatrixNotCompatibleException 异常。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 向 Matrix 类添加一个加法运算符。
- 3. 向 Matrix 类添加一个减法运算符。
- 4. 向 Matrix 类添加一个乘法运算符。

## 任务 1：打开入门项目

注意：仅在您无法完成练习 1 时才执行此任务。如果您已成功定义 Matrix 和 MatrixNotCompatibleException 类型，请直接转到任务 2：向 Matrix 类添加一个加法运算符。

- 在 E:\Labfiles\Lab 10\Lab C\Ex2\Starter 文件夹中打开 Module10 解决方案。

## 任务 2：向 Matrix 类添加一个加法运算符

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 打开 Matrix.cs 文件。

- 3. 将注释 TODO Add an addition operator to the Matrix class 替换为接受两个 Matrix 对象作为参数并返回 Matrix 类实例的 + 运算符重载。

- 4. 向 + 运算符添加代码以检查每个矩阵是否大小相同（Matrix 类仅支持方形矩阵，因此您只需检查矩阵的一个维度）。如果它们大小不同，请引发一个新的 MatrixNotCompatibleException 异常，并使用矩阵和消息 "Matrices not the same size" 作为参数。

- 5. 如果两个矩阵大小相同，请添加代码以创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与任一源矩阵大小相同的矩阵。

- 6. 添加代码以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中相应项的和，并将结果存储在 newMatrix 矩阵的相应位置。

提示：使用 for 循环遍历第一个矩阵中的行，并使用嵌套 for 循环遍历每行中的列。

- 7. 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 + 运算符的结果返回。

- 8. 生成解决方案并更正任何错误。





## 任务 3：向 Matrix 类添加减法运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 如果尚未打开，请打开 Matrix.cs 文件。
- 3. 将注释 TODO Add a subtraction operator to the Matrix class 替换为对 - 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。
- 4. 向 - 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此只需检查矩阵的一个维度）。如果大小不同，请使用矩阵和消息“Matrices not the same size”作为参数，抛出新的 MatrixNotCompatibleException 异常。
- 5. 如果两个矩阵大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与任一源矩阵大小相同的矩阵。
- 6. 添加代码以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项之间的差值，并将结果存储在 newMatrix 矩阵的相应位置。
- 7. 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 - 运算符的结果返回。
- 8. 生成解决方案并纠正任何错误。

## 任务 4：向 Matrix 类添加乘法运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 如果尚未打开，请打开 Matrix.cs 文件。
- 3. 将注释 TODO Add a multiplication operator to the Matrix class 替换为对 * 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。
- 4. 向 * 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此只需检查矩阵的一个维度）。如果大小不同，请使用矩阵和消息“Matrices not the same size”作为参数，抛出新的 MatrixNotCompatibleException 异常。
- 5. 向创建名为 newMatrix 的 Matrix 类新实例并将其初始化为与源矩阵大小相同的矩阵的条件块添加代码。
- 6. 添加代码以遍历第一个矩阵中的每个项并计算两个矩阵的乘积，将结果存储在 newMatrix 矩阵中。请记住，要计算 newMatrix 中的每个元素 x_i,j，必须计算第一个矩阵中行 a 的每个值与第二个矩阵中列 b 的每个值的乘积之和。
- 7. 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 * 运算符的结果返回。
- 8. 生成解决方案并纠正任何错误。

## 练习 3：测试 Matrix 类型的运算符

### 场景

在本练习中，你将使用测试 harness 来测试在上一个练习中开发的 Matrix 类中的运算符。

本练习的主要任务如下：

- 1. 将测试 harness 添加到解决方案中。
- 2. 添加代码以测试 Matrix 类中的运算符。
- 3. 使用测试 harness 测试矩阵运算符。

### 任务 1：将测试 harness 添加到解决方案中

本实验的测试 harness 应用程序是一个简单的控制台应用程序，旨在测试 Matrix 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类抛出的任何异常。

- 1. 将测试 harness 添加到解决方案中。测试 harness 是一个名为 Exercise3TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab C\Ex3 \Starter\Exercise3TestHarness 文件夹中。
- 2. 将 Exercise3TestHarness 项目设置为解决方案的启动项目。

### 任务 2：添加代码以测试 Matrix 类中的运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 Program.cs 文件。
- 3. 查看 Main 方法。

该方法创建两个名为 matrix1 和 matrix2 的 3x3 方阵，并使用示例数据填充它们。然后，该方法使用 ToString 方法将它们的内容显示到控制台。

- 4. 删除 TODO 注释。
- 5. 添加一条语句，将消息 "Matrix 1 + Matrix 2." 写入控制台。
- 6. 添加一条语句，创建名为 matrix3 的新 Matrix 对象，并使用 matrix1 和 matrix2 对象的和填充它。
- 7. 添加代码，将 matrix3 矩阵的内容写入控制台，后跟一个空行。
- 8. 添加一条语句，将消息 "Matrix 1 - Matrix 2." 写入控制台。
- 9. 添加代码，创建名为 matrix4 的新 Matrix 对象，并使用 matrix1 和 matrix2 对象之间的差值（用 matrix1 减去 matrix2）填充它。
- 10. 添加代码，将 matrix4 矩阵的内容写入控制台，后跟一个空行。
- 11. 添加一条语句，将消息 "Matrix 1 × Matrix 2." 写入控制台。
- 12. 添加代码，创建名为 matrix5 的新 Matrix 对象，并使用 matrix1 和 matrix2 对象的积填充它。
- 13. 添加代码，将 matrix5 矩阵的内容写入控制台，后跟一个空行。
- 14. 生成解决方案并纠正任何错误。

### 任务 3：使用测试 harness 测试矩阵运算符

- 1. 启动 Exercise3TestHarness 应用程序。
- 2. 验证控制台输出是否正确。输出应类似于以下内容。

```
Matrix 1:
1   2   3
4   5   6
7   8   9

Matrix 2:
9   8   7
6   5   4
3   2   1

Matrix 1 + 2:
10  10  10
10  10  10
10  10  10

Matrix 1 - 2:
-8  -6  -4
-2  0   2
4   6   8

Matrix 1 x 2:
30  24  18
84  69  54
138 114 90
```

- 3. 关闭控制台窗口。
- 4. 关闭 Visual Studio。

## 实验回顾

- 能否声明非静态运算符？
- 能否更改运算符的多重性？
- 二元运算符必须做什么才能支持复合赋值语句？

### 回顾问题

- 1. 能否声明非静态运算符？
- 2. 能否更改运算符的多重性？
- 3. 二元运算符必须做什么才能支持复合赋值语句？

### 模块回顾与要点

- 回顾问题
- 最佳实践

### 回顾问题

- 1. 如果你正在开发新类型并必须公开数据，如何以最小的额外努力将数据公开为属性？
- 2. 你必须开发一个应用程序来表示一组数据。你必须将数据的单个成员公开给使用类。如何将数据集中的单个成员公开给使用类，该方法有什么缺点吗？
- 3. 你在正在开发的类型中重载了 == 运算符。根据编译器要求，并为遵循最佳实践，你还将实现 != 运算符。是应该从头实现 != 运算符，还是应该使用已定义的 == 运算符并对结果取反？

### 属性相关的最佳实践

根据自身工作情况，补充或修改以下最佳实践：

- 仅在属性适用时才使用属性，但不要不必要地公开数据。
- 除非有非常充分的理由不这样做，否则请使用自动属性，而不是将字段设为公共。

### 索引器相关的最佳实践

根据自身工作情况，补充或修改以下最佳实践：

- 使用索引器访问属于集合的数据成员。索引器不是方法：如果在索引器中编写了太多代码，请考虑是否最好将其实现为方法。

### 运算符相关的最佳实践

根据自身工作情况，补充或修改以下最佳实践：

- 对于交换运算，实现对称运算符。
- 不要修改运算符中操作数的值。
- 仅定义有意义的运算符。





## Module 11

## 解耦方法和处理事件

### 目录：

- 第 1 课：声明和使用委托 11-4
- 第 2 课：使用 Lambda 表达式 11-14
- 第 3 课：处理事件 11-22
- 实验室：解耦方法和处理事件 11-38

### 模块概述

- 声明和使用委托
- 使用 Lambda 表达式
- 处理事件

在本课程中，你已了解如何通过方法名称调用方法来执行操作。有时你需要在运行时动态确定要调用的方法，或者你可能希望调用在开发类型时不可用的代码。例如，你可能需要调用其他开发者为使用你的类型的应用程序编写的代码。你可以将操作与实现该操作的方法解耦，并编写代码以在运行时确定哪个方法应实现该操作。

本模块说明如何将操作与实现该操作的方法解耦，以及如何使用匿名方法实现解耦的操作。本模块还说明如何使用事件通知使用应用程序类型中的更改或值得注意的情况。

### 目标

完成本模块后，你将能够：

- 描述委托的用途，并说明如何使用委托将操作与实现方法解耦。
- 说明 Lambda 表达式的用途，并描述如何使用 Lambda 表达式定义匿名方法。
- 说明事件的用途，并描述如何使用事件报告类型中发生了其他应用程序部分需要知晓的重大情况。

### 第 1 课

### 声明和使用委托

- 为什么要将操作与方法解耦？
- 定义委托
- 调用委托
- 定义匿名方法

你可以使用委托将操作与实现该操作的方法解耦。本课说明如何使用委托作为间接机制来调用一个或多个方法，以及如何使用匿名方法实现解耦的操作。

## 目标

完成本课后，你将能够：

- 描述为何可能希望将操作与实现该操作的方法解耦，并说明如何在 Microsoft® Visual C#® 中将操作解耦。
- 说明如何定义委托。
- 通过委托同步和异步调用方法。
- 描述和定义匿名方法。

## 为什么要将操作与方法解耦？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_106_0.png)

## 关键点

使用 Visual C# 开发应用程序时，在大多数情况下，你会通过名称显式调用方法。该操作的逻辑操作和以方法形式的物理实现是紧密耦合的。但是，有时这种方法不合适。例如，你可能开发一个框架，该框架可以根据应用程序运行时动态确定的条件调用不同的方法来执行操作。实现此功能的一种方法是使用一系列 if 或 switch 语句，但这是一种静态方法，并且取决于编写代码时各种方法是否可用。更具可扩展性的方法是使用委托。

另一种场景涉及回调方法。提供带有可异步调用的方法的程序集的第三方供应商通常允许你指定代码中在其方法完成时运行的方法。这些第三方供应商不太可能预先知道你所有方法的名称，因此他们可以提供一个委托，你可以将该委托与一个或多个方法关联。

简单来说，委托是对方法的引用。委托定义方法的签名；例如，委托可能指定方法采用两个字符串参数并返回一个整数。在运行时，你可以将委托与匹配此签名的任何方法关联。要调用该方法，请调用委托。

## 多播操作

将操作与方法解耦的另一种常见用途是多播操作。如果操作是多播的，则多个方法可以实现相同的操作。你可以将所有实现方法的引用添加到委托中，并在调用委托时，运行时会依次调用每个方法。使用多播操作时，实现方法会按添加到委托的顺序依次调用。但是，请注意，如果其中一个方法引发未经处理的异常，则无法保证应用程序会调用后续方法。

问题：如果你开发一个类库，并希望编写使用应用程序的开发者在异步方法调用完成后运行代码，如何提供此功能？

## 定义委托

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_108_0.png)

## 关键点

委托是对一个或多个方法的引用，因此在定义委托时，必须指定委托的签名。委托引用的方法必须具有匹配的签名。你使用 **委托** 关键字定义委托。定义委托时，会创建一个新类型；这与使用 **类** 或 **结构体** 关键字相同。你可以像为任何类型指定访问修饰符一样为委托指定访问修饰符。

> **注意。** 使用 **委托** 关键字定义新委托类型时，Visual C# 编译器会将新委托类型转换为继承自 **多播委托** 类。你不能显式继承自 **多播委托** 类——必须使用 **委托** 关键字。

以下代码示例显示一个简单的委托。

```
public delegate bool isValidDelegate();
```

前面的代码示例声明了一个名为 **isValidDelegate** 的委托。该委托通过使用 **公共** 访问修饰符对其他类可见，并且它返回 **布尔** 值且不采用任何参数。要使用 **IsValidDelegate** 委托，必须对其进行初始化。以下代码示例说明了此过程。

```
public isValidDelegate isValid = null;
```

初始化委托后，可以将其与一个或多个方法关联。可以使用复合赋值运算符 `+=` 和 `-=` 从委托添加或删除方法引用。以下代码示例显示如何将方法引用添加到 **isValidDelegate** 委托类的 **isValid** 实例。

```
// 同一类中恰好出现的实例方法。
bool CheckStateValid()
{
    ...
}

// 同一类中恰好出现的实例方法。
public bool CheckControl()
{
    ...
}

...

// 使用 += 运算符添加方法引用。
// 隐式调用委托构造函数。
isValid += CheckStateValid;

// 使用 += 运算符添加方法引用。
// 显式调用委托构造函数。
isValid += new IsValidDelegate(CheckControl);
```

以下代码示例显示如何从 **isValid** 委托实例中删除方法引用。

```
// 使用 -= 运算符删除方法引用。
isValid -= CheckStateValid;
```

问题：定义委托的有效作用域有哪些：命名空间作用域、类作用域还是方法作用域？

## 补充阅读

有关委托的详细信息，请参阅 [Delegates (C# 编程指南)](http://go.microsoft.com/fwlink/?LinkId=192955) 页面。

## 调用委托

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_111_0.png)

## 关键点

定义委托并创建该委托的实例后，可以在代码中调用它。

可以像调用方法一样调用委托，即使用委托实例名称后跟括号内的任何参数。调用委托与调用方法之间有一个重要区别：委托可能不引用任何方法，因此可能为 null。在调用委托之前，应始终检查委托是否不为 null。当委托不引用任何方法时，它将解析为 null；当委托引用一个或多个方法时，它不会解析为 null。

以下代码示例显示如何调用 isValid 委托。

```
if(isValid != null)
{
    isValid();
}
```





**警告：** 当你同步调用委托时，如果它是多播委托，则按顺序调用每个实现方法。如果你的委托有返回类型，则最后一个实现方法的值将返回到调用应用程序。任何其他实现方法的返回值都将被忽略。

## 异步调用委托

除了同步调用委托之外，你还可以异步调用委托。如果你想异步调用委托，它只能引用单个方法；你不能异步调用多播委托。

委托类型通过 **BeginInvoke** 和 **EndInvoke** 方法支持异步编程设计模式。应用程序可以调用 **BeginInvoke** 方法来异步运行委托引用的方法，并使用 **EndInvoke** 方法来捕获委托方法返回的任何数据。

**问题：** 为什么你在调用委托之前应始终检查委托不为 null？

## 补充阅读

有关异步编程的更多信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192956 的异步编程概述页面。

## 定义匿名方法

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_113_0.png)

### 关键点

使用委托时，它必须引用一个方法。但是，你可能经常发现你只想将委托引用到一段代码，而创建一个方法来包含这段代码会给你的编程工作增加开销（你必须为该方法想出一个有意义的名称）。为了处理此类情况，Visual C# 使你能够定义匿名方法。匿名方法是没有名称、只有类型、参数列表和方法体的方法。你只能在委托中使用匿名方法；你只能通过委托调用该方法。

### 定义匿名方法

要定义匿名方法，请使用 delegate 关键字。在 delegate 关键字之后，你可以选择在括号中提供参数列表。如果提供参数列表，则必须为这些参数提供类型。最后，你提供方法体。必须像命名方法一样用大括号括起来方法体。

以下代码示例演示了如何定义匿名方法。

```
// Define a delegate type.
delegate int myDelegate(int number);

// Create an instance of the delegate type.
myDelegate myDelegateInstance = null;

public void addAnonymousMethodsToDelegate()
{
    // Add an anonymous method to the delegate.
    // Do not specify any parameters.
    myDelegateInstance += new myDelegate( delegate
    {
        // Perform operation.
        return 5;
    });

    // Add an anonymous method to the delegate.
    // Specify parameters; the parameters must match
    // the signature of the delegate.
    myDelegateInstance += new myDelegate(delegate (int parameter)
    {
        // Perform operation.
        return 10;
    });

    // Invoke the delegate.
    int returnedValue = myDelegateInstance(2);

    // returnedValue = 10 (as second method is called last).
}
```

问题：如果你为匿名方法指定参数，是否需要指定这些参数的类型？

## 补充阅读

有关匿名方法的更多信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192961 的匿名方法（C# 编程指南）页面。

## 第 2 课 使用 Lambda 表达式

- 什么是 Lambda 表达式？
- 定义 Lambda 表达式
- Lambda 表达式中的变量作用域

Lambda 表达式提供了一种实现匿名方法的技术，比使用委托能够实现的更加简洁。本课介绍了如何使用 Lambda 表达式。它还描述了 Lambda 表达式与匿名方法相比的一些优势。

### 目标

完成本课后，你将能够：

- 描述 Lambda 表达式的目的，并定义 Lambda 表达式。
- 定义带参数的 Lambda 表达式。
- 描述 Lambda 表达式中变量的作用域。

### 什么是 Lambda 表达式？

Lambda 表达式是返回方法的表达式。

Lambda 表达式通过使用 => 运算符定义。

Lambda 表达式使用自然且简洁的语法。

```
x => x * x
```

此代码示例可读作：给定 x，计算 x * x。参数和返回类型会被推断。

### 关键点

Lambda 表达式是返回方法的表达式。这些表达式源自函数式编程领域，但对于定义匿名但强类型的方法特别有用。它们具有严谨的数学基础，并在 Visual C# 中广泛使用，尤其是在定义语言集成查询 (LINQ) 表达式时。

> 注意：LINQ 在后续模块中会详细介绍。

Lambda 表达式由一组参数和一个主体组成。主体定义了一个可能返回值的函数；如果返回值，Visual C# 编译器会从方法体的定义中推断返回类型。

### 定义 Lambda 表达式

你通过使用 => 运算符定义 Lambda 表达式。以下代码示例显示了一个非常简单的 Lambda 表达式。

```
x => x * x
```

你可以将此 Lambda 表达式读作“给定 x，计算 x * x”。不必指定 x 的类型，因为在使用 Lambda 表达式时会推断其类型。此外，返回类型也会被推断。

你可以从委托引用 Lambda 表达式，如以下代码示例所示。

```
delegate int MyDelegate(int a);
...
MyDelegate myDelegateInstance = null;
myDelegateInstance += new MyDelegate(x => x * x);
```

在此示例中，Lambda 表达式中 x 的类型和返回类型由委托确定，该委托采用整数参数并返回整数。你可以缩短将 Lambda 表达式分配给 myDelegateInstance 的语句，如以下代码示例所示。

```
delegate int MyDelegate(int a);
...
MyDelegate myDelegateInstance = null;
myDelegateInstance += x => x * x;
```

此语法自然且简洁。

当你调用委托时，你为 Lambda 表达式采用的任何参数指定值，并且 Lambda 表达式的主体将运行。你可以像调用常规方法一样捕获任何返回值。以下代码示例演示了如何基于先前显示的简单 Lambda 表达式和委托调用委托。

```
Console.WriteLine(myDelegateInstance(10)); // Displays the value 100
```

问题：你能在不使用委托引用表达式的情况下定义 Lambda 表达式吗？

### 定义 Lambda 表达式

| 描述 | 表达式 |
|---|---|
| 从上下文中推断 x 参数类型的简单表达式 | `x => x * x` |
| 使用 Visual C# 语句块而不是简单表达式的表达式 | `x => { return x * x; }` |
| 调用方法且不采用参数的表达式 | `() => myObject.MyMethod(0)` |
| 显式说明参数类型的表达式 | `(int x) => x / 2` |
| 具有多个参数且按引用传递参数的表达式 | `(ref int x, int y) => { x += 4; return x / y; }` |

### 关键点

Lambda 表达式可以采用几种微妙不同的形式。Lambda 表达式最初是称为 Lambda 演算的数学记法的一部分，该记法用于描述函数。尽管 Visual C# 语言在其实现 Lambda 表达式时扩展了 Lambda 演算的语法和语义，但许多原始数学原理仍然适用。

Lambda 表达式的主体可以是简单表达式，如前面的主题所示，也可以是用大括号括起来的定义方法体的 Visual C# 代码块。如果你定义方法体，可以使用任何 Visual C# 编程结构。

> 注意：尽管你可以在 Lambda 表达式中使用任何喜欢的 Visual C# 代码，但定义修改应用程序其他位置使用的数据的代码不被视为良好做法。纯粹主义者将此称为带有副作用的编程，这些副作用往往是难以追踪的微妙错误的原因。





Lambda 表达式可以接受多个参数。在这种情况下，你需要指定一个用括号括起来的参数列表，如下面的代码示例所示。

```csharp
delegate int AddDelegate(int a, int b)
...
AddDelegate myAddDelegate = null;
myAddDelegate += (x, y) => x + y;
```

Lambda 表达式也可以不接受任何参数。在这种情况下，请指定一个空参数列表。下面的代码示例展示了 Visual C# 中可用的多种不同形式的 Lambda 表达式。

```csharp
// A simple expression that returns the square of its parameter.
// The type of parameter x is inferred from the context.
x => x * x

// Semantically the same as the preceding
// expression, but using a Visual C# statement block as
// a body rather than a simple expression.
x => { return x * x; }

// A simple expression that returns the value of the
// parameter divided by 2.
// The type of parameter x is stated explicitly.
(int x) => x / 2

// Calling a method.
// The expression takes no parameters.
// The expression may or may not
// return a value.
() => myObject.MyMethod(0)

// Multiple parameters; the compiler
// infers the parameter types.
// The parameter x is passed by value, so
// the effect of the ++ operation is
// local to the expression.
(x, y) => { x++; return x / y; }

// Multiple parameters
// with explicit types.
// Parameter x is passed by
// reference, so the effect of
// the ++ operation is permanent.
(ref int x, int y) => { x++; return x / y; }
```

**问题：** 在什么情况下可以省略 Lambda 表达式中参数周围的括号？

### 补充阅读

有关 Lambda 表达式的更多信息，请参阅 Lambda 表达式 (C# 编程指南) 页面 http://go.microsoft.com/fwlink/?LinkId=192957。

## Lambda 表达式中的变量作用域

- Lambda 表达式可以使用在声明时处于作用域内的任何变量
- Lambda 表达式可以定义变量

```csharp
string name; // Class level field.
...
void myMethod() {
    int count = 0;
    del += new MyDelegate(() =>
    {
        int temp = 10;
        CheckName(name);
        count++; // Do something more interesting.
    });
}
```

在 Lambda 表达式中使用外部变量可以延长其生命周期。请谨慎使用此功能！

### 关键点

定义 Lambda 表达式时，可以在该表达式的主体中定义变量。这些变量的作用域是该 Lambda 表达式。当 Lambda 表达式完成时，变量将超出作用域。未出现在 Lambda 表达式中的代码无法访问在该表达式中定义的变量。

定义 Lambda 表达式时，还可以访问该表达式外部定义的变量。但是，这些变量的生命周期会延长，直到 Lambda 表达式本身超出作用域，这可能会影响垃圾回收。

下面的代码示例展示了如何将分配给方法中委托的 Lambda 表达式使用在该方法中定义的变量。

```csharp
MyDelegate del = null;
...
void myMethod()
{
    int count = 0;
    del += new MyDelegate(() =>
    {
        count++;
        // Perform operation using count variable.
        ...
    });
}
```

在前面的代码示例中，如果 **myMethod** 方法未实例化 **del** 委托，则在方法正常完成时，count 变量将有资格进行垃圾回收。但是，如果在方法完成时存在对 **del** 委托的任何引用，则 count 变量将保留。当删除对 **del** 委托的所有引用时，垃圾回收器将标记 count 变量以进行回收。在此示例中，数据是一个占用资源很少的整数字段；但是，Lambda 表达式可以使用在定义表达式时处于作用域内的任何类型的对象。如果对象很大且占用大量资源，这可能不是理想或预期的情况。在引用 Lambda 表达式作用域之外定义的变量之前，应仔细考虑是否绝对必要。

**问题：** 如果在 Lambda 表达式中引用一个打开的数据库连接（该连接通常会在定义表达式的方法结束时超出作用域），那么当方法完成时，数据库连接会发生什么情况？

## 第 3 课 处理事件

- 什么是事件？
- 定义事件
- 使用事件
- 使用事件的最佳实践
- 在图形应用程序中使用事件
- 演示：使用事件

事件使你能够指示应用程序中发生了重要情况，并且应用程序中的其他元素可能需要获悉此情况。例如，当用户在图形应用程序中单击按钮时，你通常希望运行一段执行与按钮单击相关操作的代码（例如将数据保存到文件）。本课介绍如何使用事件，并描述在应用程序中实现事件时应遵循的一些最佳实践。

### 目标

完成本课后，你将能够：

- 描述事件的目的。
- 定义事件。
- 引发和订阅事件。
- 解释与使用事件相关的一些最佳实践。
- 描述在图形应用程序中使用事件。

### 什么是事件？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_125_0.png)

### 关键点

在 Visual C# 中，事件与委托非常相似。事实上，事件基于委托，尽管在语义上，事件的目的略有不同。

类型使用事件来指示重要情况并安排调用委托。虽然任何有权访问委托的对象都可以调用该委托，但只有定义事件的类型才能触发该事件。

当类型定义事件时，其他类型可以定义与事件关联的委托签名匹配的方法。然后，这些其他类型可以订阅该事件，并指定在引发事件时应运行此方法。

Microsoft .NET Framework 中的类广泛使用事件，包括几乎所有 Windows® Presentation Foundation (WPF) 控件。在必须开发需要通知使用类状态更改的类型的任何位置，都应使用事件。

**问题：** 公开暴露的委托实例与公开暴露的事件之间有什么区别？

### 定义事件

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_127_0.png)

### 关键点

事件基于委托，因此在定义事件之前，必须先定义委托。有一些约定指定了事件委托的标准签名；你应尽可能遵循这些约定。定义事件委托的标准约定是：委托不应返回值，并且应接受两个参数。第一个参数应为 object 类型，名为 sender。第二个参数应为 System 命名空间中 EventArgs 类的派生类，名为 e。如果事件在引发时不需要传递任何事件参数，可以直接使用 EventArgs 类。

下面的代码示例展示了用于事件的典型委托。

```csharp
public delegate void MyEventDelegate(object sender, EventArgs e);
```

定义事件时，使用 event 关键字并指定委托。通常将事件初始化为 null 值，因为这使类型能够在引发事件之前确定事件是否有订阅者（当方法订阅事件时，事件将不再为 null）。下面的代码示例展示了如何基于 MyEventDelegate 委托定义名为 MyEvent 的事件。

```csharp
public event MyEventDelegate MyEvent = null;
```

注意：委托是一种类型，可以位于命名空间或类级别；但是，事件是类成员，只能位于类级别。类级别的事件可以使用任何级别的委托，包括存在于其他程序集中的委托。如果要使用 .NET Framework 中定义的一些委托，这是常见做法。

定义事件时，通常应将事件设为 public，以便使用类可以看到该事件。定义事件时，请记住，委托的可见性必须至少与事件一样高——否则，使用类将无法创建委托的实例，因此也无法订阅你的事件。

注意：与委托不同，可以在接口中定义事件。

**问题：** 基于私有委托定义公共事件会产生什么结果？

### 补充阅读

有关事件的更多信息，请参阅事件 (C# 编程指南) 页面 http://go.microsoft.com/fwlink/?LinkId=192958。





## 使用事件

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_129_0.png)

### 关键点

定义事件后，可以在应用程序中使用该事件。可以在使用该事件的类型和应用程序中订阅该事件，并在自己的类型中引发该事件。

### 订阅事件

订阅事件时，使用 += 复合赋值运算符，方式与向委托添加方法引用相同。

以下代码示例演示如何将订阅者添加到 MyEvent 事件。

```
MyEvent += new MyEventDelegate(myHandlingMethod);
```

除了订阅事件外，还可以取消订阅事件。取消订阅事件时，使用 -= 复合赋值运算符。

以下代码示例演示如何从 MyEvent 事件中移除订阅者。

```
MyEvent -= myHandlingMethod;
```

### 引发事件

引发事件时，使用事件名称并在括号中指定参数，类似于调用方法。引发事件时，应首先检查事件是否不为 null。如果没有订阅者，则不应尝试引发事件。如果尝试引发没有订阅者的事件，代码将引发 NullReferenceException 异常。

以下代码示例演示如何引发事件。

```
if (MyEvent != null)
{
    EventArgs args = new EventArgs();
    MyEvent(this, args);
}
```

注意：最佳实践指出，引发事件时应使用 On 方法。有关 On 方法的详细信息，请参阅本模块稍后的“使用事件的最佳实践”。

问题：使用该事件的类可以引发事件吗？

### 补充阅读

有关如何发布事件的详细信息，请参阅“如何：发布符合 .NET Framework 准则的事件 (C# 编程指南)”页面，网址为 http://go.microsoft.com/fwlink/?LinkId=192959。

有关如何连接事件的详细信息，请参阅“如何：使用 IntelliSense 连接事件 (C#)”页面，网址为 http://go.microsoft.com/fwlink/?LinkId=192962。

## 使用事件的最佳实践

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_131_0.png)

### 关键点

开发使用事件的类型时，应尽可能遵循最佳实践。遵循最佳实践有助于确保其他开发人员创建使用您的类型的类型时只需极少的额外知识。最佳实践还有助于确保您将来所做的任何更改都不会导致已使用您的类型的应用程序出现重大更改。

### 最佳实践：使用标准事件签名

定义事件的委托时，应使用标准事件签名。事件应将 void 指定为返回类型，并指定两个参数：第一个参数应为名为 sender 的对象，第二个参数应为从 EventArgs 类派生的名为 e 的类型。除非您确定将来永远不需要在事件参数中传递任何信息（在这种情况下，可以使用 EventArgs 类），否则应定义从 EventArgs 类继承的自定义类，而不是使用 EventArgs 类。开发用于保存类型事件参数的类时，通常将类命名为 MyNameEventArgs，其中将 MyName 替换为事件名称或与传递的参数类型相关的名称。根据类型所表示的数据而不是正在为其开发的事件来命名类型，可以产生可重用的类型，因此通常更好。

### 最佳实践：使用受保护的虚方法引发事件

在类型中定义事件时，定义一个用于引发事件的受保护虚方法。该方法应根据事件名称命名，但前缀为 On；例如，用于引发 MyEvent 事件的方法将命名为 OnMyEvent。On 方法应采用与事件相同的参数并包含逻辑；例如，它应在引发事件前检查事件是否不为 null。在类型中需要引发事件时，可以使用 On 方法，而不是直接引发方法。这减少了代码重复，因为不再需要在每次引发事件时检查事件是否不为 null。

On 方法应为受保护且虚方法。这样，任何从您的类型派生的类都可以在引发事件时修改过程；例如，通过在事件参数的属性中添加验证，并在值无效时引发异常。通过使用受保护的虚方法在参数未通过验证检查时引发异常，如果验证规则更改，可以在任何子类中修改该方法。如果使用 On 方法，新验证将适用于在类型中引发事件的情况以及在子类中引发事件的任何情况。

### 最佳实践：不要向事件传递 null 值

引发事件时，可能会想将 null 用作参数。应避免传递 null，始终将实例化对象作为参数传递。对于 sender 参数，通常应使用 this 关键字。不应省略 sender 参数，因为使用该事件的应用程序通常依赖于此参数。

问题：封装与引发事件相关的逻辑的方法的命名约定是什么？

## 在图形应用程序中使用事件

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_133_0.png)

### 关键点

图形应用程序使用大量事件。图形应用程序通常涉及大量用户交互；当用户单击按钮时，他们期望应用程序立即响应。开发图形应用程序时，可以使用事件在用户与界面交互时立即响应用户。例如，按钮公开 Click 事件，可以通过订阅 Click 事件来添加事件处理程序；在事件处理程序中，添加代码来处理单击事件并执行相应的逻辑。

### .NET Framework 应用程序中的线程

编写简单应用程序时，使用单个线程。所有代码都在该线程上按顺序运行。如果进程需要很长时间才能完成，应用程序将在等待该进程完成时暂停。通常需要开发在长时间运行的进程完成时不会挂起的应用程序。在 .NET Framework 中，可以通过使用线程来解决此问题。可以在应用程序中使用多个线程。每个线程可以与其他线程并发运行，这意味着应用程序不再需要在长时间运行的进程完成时等待。长时间运行的进程可以在不同的线程上执行，而应用程序可以继续执行其他任务。

### 用户界面与线程

.NET Framework 中的图形应用程序与其他应用程序一样使用线程。在 .NET Framework 中，所有与用户界面 (UI) 的交互都必须在单个线程上执行，该线程通常称为 UI 线程。UI 线程是唯一可以更新 UI 或响应 UI 引发的事件的线程。可以将其他线程与 UI 线程一起使用，以确保图形应用程序保持响应；但是，必须在线程之间封送数据以确保线程安全。可以手动实现此逻辑，也可以使用 BackgroundWorker 线程。

### 使用 BackgroundWorker 类实现多线程

BackgroundWorker 类使您可以在另一个线程上运行代码。BackgroundWorker 类包含指示线程进度的事件。UI 可以订阅这些事件并使用 UI 线程更新屏幕。这样，您可以构建保持响应且最新的 UI。

注意：尽管 BackgroundWorker 类与 UI 配合使用效果良好，但您并不局限于在此环境中使用它。只要需要在单独的线程上运行代码并报告该代码的进度，就可以使用 BackgroundWorker 对象。

使用 BackgroundWorker 类，请执行以下步骤：

- 1. 创建 BackgroundWorker 类的实例。
- 2. 为 DoWork 事件添加处理程序。DoWork 事件的处理程序应包含需要在单独线程上执行的代码。可选，可以使用 BackgroundWorker 对象的 ReportProgress 方法来报告操作的状态。
- 3. 可选，为 ProgressChanged 事件添加处理程序。ProgressChanged 事件处理程序在 UI 线程上运行，因此可以添加代码来更新 UI。每次调用 ReportProgress 方法时，都会引发 ProgressChanged 事件。
- 4. 可选，为 RunWorkerCompleted 事件添加处理程序。与 DoWork 事件关联的方法完成时，将引发此事件。RunWorkerCompleted 事件的处理程序在 UI 线程上运行，因此可以更新 UI。





- 5. 如果使用 **ProgressChanged** 方法，请将 **WorkerReportsProgress** 属性设置为 **true**。
- 6. 调用 **BackgroundWorker** 对象的 **RunWorkerAsync** 方法。此方法引发 **DoWork** 事件，并使用你指定的用于订阅该事件的方法启动后台线程运行。

**BackgroundWorker** 类还提供名为 **CancelAsync** 的方法。该方法将名为 **CancellationPending** 的布尔属性设置为 **true**，并请求终止因 **DoWork** 事件而运行的方法。由 **DoWork** 事件运行的方法应定期检查 **CancellationPending** 属性，如果为 **true**，则该方法应结束。

以下代码示例演示了如何在按钮的 **Click** 事件处理程序中使用 **BackgroundWorker** 类来运行长时间运行的进程，而不会冻结 UI。该示例还演示了如何响应 **ProgressChanged** 事件以保持应用程序 UI 的更新。

```
using System.ComponentModel;
...
private void button1_Click(object sender, RoutedEventArgs e)
{
    BackgroundWorker bw = new BackgroundWorker();
    // Alternatively you can omit the parameter types.
    bw.DoWork += (object doWorkSender, DoWorkEventArgs doWorkArgs) =>
    {
        bw.ReportProgress(10);
        // Perform long running process.
        // Use the doWorkArgs.Argument property.
        bw.ReportProgress(50);
        // Continue long running process.
        bw.ReportProgress(100);
    });

    bw.ProgressChanged += (object progressChangedSender,
    ProgressChangedEventArgs progressChangedArgs) =>
    {
        // Update label in UI with progress.
        statusBox.Content = progressChangedArgs.ProgressPercentage.ToString();
    });

    bw.RunWorkerCompleted += (object runWorkerCompletedSender,
    RunWorkerCompletedEventArgs runWorkerCompletedArgs) =>
{ // Alternatively update the user interface.
    MessageBox.Show("Complete");
});
bw.WorkerReportsProgress = true;
bw.RunWorkerAsync();
}
```

问题：可以向 DoWork 事件处理程序添加代码以直接更新用户界面吗？

### 补充阅读

有关如何在后台运行操作的详细信息，请参阅 [如何：在后台运行操作](http://go.microsoft.com/fwlink/?LinkId=192960) 页面。

## 演示：使用事件

在此演示中，你将看到如何：

- 创建委托
- 基于委托创建事件
- 创建用于引发事件的 On 方法
- 创建用于响应所引发事件的简单应用程序

### 关键点

在此演示中，你将看到如何：

- 创建委托。
- 基于委托创建事件。
- 创建用于引发事件的 On 方法。
- 创建用于响应所引发事件的简单应用程序。

### 演示步骤

- 1. 使用 Student 账户和密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 启动 Microsoft Visual Studio® 2010。
- 3. 打开 Module 11，Demo1 入门解决方案。
- 4. 打开 Heartbeat.cs 文件，然后查看 Heartbeat 类。

- 5. 取消注释 **HeartbeatEventArgs** 类。该类继承自 **EventArgs** 类，并定义用于心跳计数的只读属性。
- 6. 取消注释创建名为 **BeatDelegate** 的新委托的代码。你将使用此委托用于事件，以便在应用程序每次递增心跳计数器时通知使用类。
- 7. 取消注释定义基于 **BeatDelegate** 委托的名为 **Beat** 的事件的代码。你的类将在每次递增心跳计数时引发此事件。
- 8. 取消注释 **OnBeat** 方法。此方法包含在引发事件之前检查 **Beat** 事件是否不为 null（这将指示事件没有订阅者）的逻辑。这是最佳实践，并且此方法可以在子类中重写。
- 9. 取消注释 **Start** 方法中使用 **OnBeat** 方法引发 **Beat** 事件的代码。你将使用 **this** 关键字作为第一个参数，并使用当前计数作为第二个参数创建 **HeartbeatEventArgs** 类的新实例。
- 10. 打开 MainWindow.xaml.cs 文件，然后查看 **Click** 事件的事件处理程序。
- 11. 取消注释 **button1_Click** 方法中为 **beat** 对象的 **Beat** 事件添加事件处理程序的代码。
- 12. 取消注释 **beat_Beat** 方法。此方法通过每次引发事件时显示消息框来处理 **Beat** 事件。请注意使用自定义事件参数类中的属性。
- 13. 运行应用程序。
- 14. 单击 Start。
- 15. 验证应用程序是否正常工作。当消息框出现时将其突出显示（它们应每三秒出现一次）。
- 16. 关闭应用程序。
- 17. 关闭 Visual Studio。

**问题：** 为什么应为 **On** 方法使用 **protected** 修饰符而不是 **public** 修饰符作为访问修饰符？

### 实验：解耦方法和处理事件

- 练习 1：引发和处理事件
- 练习 2：使用 Lambda 表达式指定代码

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：60 分钟**

### 目标

完成本实验后，你将能够：

- 使用委托引发事件并对其进行处理。
- 使用 Lambda 表达式抽象方法和操作。

### 简介

在本实验中，你将定义和引发事件，并使用委托对其进行处理。你将使用 Lambda 表达式指定要执行的操作，并通过调用 Lambda 表达式来运行这些操作。

### 实验设置

对于本实验，你将使用可用的虚拟机环境。在开始本实验之前，你必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

### 实验场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_141_0.png)

你被要求为记录测量数据的测量设备添加更多功能。当测量设备检测到被测对象发生变化时，它们会进行新的测量。这些变化可能随时发生。你被要求修改驱动这些设备的软件，以便在每次进行新测量时触发一个事件。必须能够从客户端应用程序暂停数据收集过程，停止接收测量值，然后稍后重新启动收集过程。

接收新测量值的速率是可变的；因此，不容易判断设备是否仍在正常工作。你被要求为设备添加心跳功能，该功能按固定间隔触发事件，以通知客户端应用程序设备仍在工作。心跳事件还应向客户端应用程序返回日期时间戳。心跳间隔应在创建 MeasureDataDevice 对象时设置。

### 练习 1：引发和处理事件

在此练习中，你将修改 IMeasuringDevice 接口并添加名为 NewMeasurementTaken 的事件。每当设备检测到变化并进行新测量时，都会触发此事件。

你将修改上一个实验中的 MeasureDataDevice 抽象类并实现此事件。NewMeasurementTaken 事件将在设备用新测量值填充内部缓冲区并记录该测量值后发生。

你将使用 BackgroundWorker 组件轮询新测量值。新测量值的轮询将在 DoWork 事件中进行，ProgressReported 事件将引发 NewMeasurementTaken 事件，以通知客户端应用程序已进行新测量。

你将使用 RunWorkerAsync 方法启动后台线程，并且设备将支持使用 CancelWorkerAsync 方法取消后台线程。

你将使用现有的 WPF 应用程序来测试新功能，该应用程序创建 MeasureMassDevice 类的实例，并使用委托捕获其引发的事件。WPF 应用程序应能够暂停然后重新启动 MeasureMassDevice 类。

此练习的主要任务如下：

- 1. 打开 Events 解决方案。
- 2. 创建扩展 IMeasuringDevice 接口的新接口。
- 3. 将 NewMeasurementTaken 事件添加到 MeasureDataDevice 类。
- 4. 将 BackgroundWorker 成员添加到 MeasureDataDevice 类。
- 5. 将 GetMeasurements 方法添加到 MeasureDataDevice 类。
- 6. 实现 dataCollector_DoWork 方法。
- 7. 实现 dataCollector_ProgressChanged 方法。
- 8. 调用 GetMeasurements 方法以开始收集测量值。
- 9. 调用 CancelAsync 方法以停止收集测量值。
- 10. 在 MeasureDataDevice 对象销毁时释放 BackgroundWorker 对象。
- 11. 更新 UI 以处理测量事件。
- 12. 实现 device_NewMeasurementTaken 事件处理方法。





- 13. 断开事件处理程序。
- 14. 测试解决方案。

## 任务 1：打开 Events 解决方案

- 1. 使用密码 Pa$$w0rd 以 Student 身份登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 在 E:\\Labfiles\\Lab 11\\Ex1\\Starter 文件夹中打开 Events 解决方案。

## 任务 2：创建扩展 IMeasuringDevice 接口的新接口

- 1. 在 MeasuringDevice 项目中，在名为 IEventEnabledMeasuringDevice.cs 的文件中添加一个名为 IEventEnabledMeasuringDevice 的新接口。

> 注意：创建扩展现有接口的新接口是良好的编程实践，因为它保留了原始接口的结构，以便与现有代码保持向后兼容。所有现有代码都可以引用原始接口，而新代码可以引用新接口并利用任何新功能。

- 2. 修改接口定义，使 IEventEnabledMeasuringDevice 接口扩展 IMeasuringDevice 接口。
- 3. 在 IEventEnabledMeasuringDevice 接口中，使用基础 EventHandler 委托添加名为 NewMeasurementTaken 的事件。
- 4. 生成应用程序以使 Microsoft IntelliSense® 反映您的更改。

## 任务 3：将 NewMeasurementTaken 事件添加到 MeasureDataDevice 类

- 1. 审查任务列表。
- 2. 在任务列表中找到“TODO - 修改类定义以实现扩展接口”任务，然后双击此任务。该任务位于 MeasureDataDevice 类文件中。
- 3. 删除“TODO - 修改类定义以实现扩展接口”注释，然后修改类定义以实现 IEventEnabledMeasuringDevice 接口，而不是 IMeasuringDevice 接口。
- 4. 在任务列表中找到“TODO - 添加 NewMeasurementTaken 事件”任务，然后双击此任务。该任务位于 MeasureDataDevice 类的末尾。
- 5. 删除“TODO - 添加 NewMeasurementTaken 事件”注释，然后使用与接口相同的签名声明名为 NewMeasurementTaken 的事件。
- 6. 在事件下方，删除“TODO - 添加 OnMeasurementTaken 方法”注释，然后添加一个名为 OnNewMeasurementTaken 的受保护虚方法。该方法不应接受任何参数，并且返回类型应为 void。MeasureDataDevice 类将使用此方法引发 NewMeasurementTaken 事件。
- 7. 在 OnNewMeasurementTaken 方法中，添加代码以检查是否有 NewMeasurementTaken 事件的订阅者，如果有，则引发该事件。EventHandler 委托的签名定义了两个参数：一个 object 参数，指示引发事件的对象；以及一个 EventArgs 参数，提供传递给事件处理程序的任何其他数据。将 object 参数设置为 this，将 EventArgs 参数设置为 null。

> 注意：在引发事件之前检查是否有事件订阅者是良好的编程实践。如果事件没有订阅者，则相关委托为 null，并且如果引发事件，.NET Framework 运行时将引发异常。

## 任务 4：将 BackgroundWorker 成员添加到 MeasureDataDevice 类

- 1. 在任务列表中找到“TODO - 声明用于生成数据的 BackgroundWorker”任务，然后双击此任务。该任务位于 MeasureDataDevice 类顶部附近。
- 2. 删除“TODO - 声明用于生成数据的 BackgroundWorker”注释，然后向类中添加一个名为 dataCollector 的私有 BackgroundWorker 成员。

## 任务 5：将 GetMeasurements 方法添加到 MeasureDataDevice 类

GetMeasurements 方法将初始化 dataCollector BackgroundWorker 成员以轮询新测量值，并在每次检测到新测量值时引发 NewMeasurementTaken 事件。

- 1. 在任务列表中找到“TODO - 实现 GetMeasurements 方法”任务，然后双击此任务。
- 2. 删除“TODO - 实现 GetMeasurements 方法”注释，然后向类中添加一个名为 GetMeasurements 的新公共方法。该方法不应接受任何参数且不返回值。
- 3. 在 GetMeasurements 方法中，添加代码以执行以下操作：
  - a. 实例化 dataCollector BackgroundWorker 成员。
  - b. 指定 dataCollector BackgroundWorker 成员支持取消。
  - c. 指定 dataCollector BackgroundWorker 成员在运行时报告进度。

提示：设置 WorkerSupportsCancellation 和 WorkerReportsProgress 属性。

- 4. 添加以下代码以实例化引用名为 dataCollector_DoWork 的方法的 DoWorkEventHandler 委托。将委托附加到 dataCollector 成员的 DoWork 事件属性。当引发 DoWork 事件时，dataCollector 对象将调用 dataCollector_DoWork 方法。

提示：使用 IntelliSense 为 dataCollector_DoWork 方法生成代码存根。为此，请键入代码行的第一部分，直到 += 运算符，然后按两次 TAB 键。Visual Studio 使用内置代码片段完成代码行并添加方法存根。每次使用 += 复合赋值运算符将事件处理程序挂钩到事件时，都可以执行此操作。

```
...
dataCollector.WorkerReportsProgress = true;
dataCollector.DoWork +=
    new DoWorkEventHandler(dataCollector_DoWork);
} ...
```

- 5. 使用与上一步相同的技术，实例化引用名为 **dataCollector_ProgressChanged** 的方法的 **ProgressChangedEventHandler** 委托。将此委托附加到 **dataCollector** 成员的 **ProgressChanged** 事件属性。当引发 **ProgressChanged** 事件时，**dataCollector** 对象将调用 **dataCollector_ProgressChanged** 方法。
- 6. 添加代码以异步启动 **dataCollector BackgroundWorker** 对象运行。

## 任务 6：实现 dataCollector_DoWork 方法

- 1. 在 **GetMeasurements** 方法下方，找到 **dataCollector_DoWork** 方法。

此方法在上一任务期间生成。它在后台线程上运行，其目的是收集和存储测量数据。

- 2. 在 **dataCollector_DoWork** 方法中，删除引发 **NotImplementedException** 异常的语句，并添加代码以执行以下操作：
  - a. 使用包含 10 个项的新整数数组实例化 **dataCaptured** 数组。
  - b. 定义初始值为零的整数 **i**。您将使用此变量跟踪 **dataCaptured** 数组中的当前位置。
  - c. 添加一个 **while** 循环，该循环运行直到 **dataCollector.CancellationPending** 属性为 **false**。
- 3. 在 **while** 循环中，添加代码以执行以下操作：
  - a. 调用 **controller.TakeMeasurement** 方法，并将结果存储在 **dataCaptured** 数组中整数 **i** 指示的位置。**controller** 对象的 **TakeMeasurement** 方法会阻塞，直到有新测量值可用。
  - b. 更新 **mostRecentCapture** 属性，使其包含 **dataCaptured** 数组中整数 **i** 指示位置的值。
  - c. 如果 **disposed** 变量的值为 **true**，则终止 **while** 循环。此步骤确保在销毁 **MeasureDataDevice** 对象时停止测量收集。
- 4. 将代码添加到 **while** 循环中，位于上一步添加的语句之后，以执行以下操作：
  - a. 检查 loggingFileWriter 属性是否为 null。
  - b. 如果 loggingFileWriter 属性不为 null，则调用 loggingFileWriter.WriteLine 方法，传递格式为 "Measurement - mostRecentMeasure" 的字符串参数，其中 mostRecentMeasure 是 mostRecentMeasure 变量的值。

注意：loggingFileWriter 属性是一个写入文本文件的简单 StreamWriter 对象。此属性在 StartCollecting 方法中初始化。您可以使用 WriteLine 方法向 StreamWriter 对象写入。

- 5. 在 while 循环末尾添加一行代码以调用 dataCollector.ReportProgress 方法，并将零作为参数传递。

ReportProgress 方法引发 ReportProgress 事件，通常用于返回分配给 BackgroundWorker 对象的任务的百分比完成情况。您可以使用 ReportProgress 事件在 UI 中更新进度条或时间估计。在此示例中，因为任务将无限期运行直到被取消，您将使用 ReportProgress 事件作为机制，提示 UI 使用新测量值刷新显示。

- 6. 将代码添加到 while 循环末尾以执行以下操作：
  - a. 递增整数 i。
  - b. 如果整数的值大于九，则将 i 重置为零。

您正在使用整数 i 作为指向 dataCaptured 数组中下一个要写入位置的指针。此数组有空间存储 10 个测量值。当元素 9 填满后，设备将开始从元素 0 处覆盖数据。

## 任务 7：实现 dataCollector_ProgressChanged 方法

- 1. 找到 dataCollector_ProgressChanged 方法。

此方法在早期任务期间生成。当引发 ProgressChanged 事件时，它将运行。在此练习中，当 dataCollector_DoWork 方法获取并存储新测量值时，会发生此事件。

- 2. 在事件处理程序中，删除异常代码，然后调用 OnNewMeasurementTaken 方法，不传递任何参数。





OnNewMeasurementTaken 方法会引发你之前定义的 NewMeasurementTaken 事件。你将修改 UI 以订阅此事件，以便在引发该事件时，UI 可以更新显示的信息。

## 任务 8：调用 GetMeasurements 方法以开始收集测量值

- 1. 在任务列表中，找到 TODO - 调用 GetMeasurements 方法任务，然后双击该任务。该任务位于 StartCollecting 方法中。
- 2. 删除 TODO - 调用 GetMeasurements 方法注释，并添加一行代码来调用 GetMeasurements 方法。

## 任务 9：调用 CancelAsync 方法以停止收集测量值

- 1. 在任务列表中，找到 TODO - 取消数据收集器任务，然后双击该任务。该任务位于 StopCollecting 方法中。
- 2. 删除 TODO - 取消数据收集器注释，并添加代码以执行以下操作：
    - a. 检查 dataCollector 成员是否不为 null。
    - b. 如果 dataCollector 成员不为 null，则调用 CancelAsync 方法以停止 dataCollector BackgroundWorker 对象执行的工作。

## 任务 10：在销毁 MeasureDataDevice 对象时释放 BackgroundWorker 对象

- 1. 在任务列表中，找到 TODO - 释放数据收集器任务，然后双击该任务。该任务位于 MeasureDataDevice 类的 Dispose 方法中。
- 2. 删除 TODO - 释放数据收集器注释，并添加代码以执行以下操作：
    - a. 检查 dataCollector 成员是否不为 null。
    - b. 如果 dataCollector 成员不为 null，则调用 Dispose 方法以释放 dataCollector 实例。

## 任务 11：更新 UI 以处理测量事件

- 1. 在任务列表中，找到 TODO - 声明引用 NewMeasurementEvent 的委托任务，然后双击该任务。该任务位于 MainWindow.xaml 窗口的代码隐藏文件中。
- 2. 删除注释，并添加代码以定义名为 newMeasurementTaken 的 EventHandler 类型委托。
- 3. 在 startCollecting_Click 方法中，删除注释 TODO - 使用委托引用事件处理程序，并添加代码，使用基于名为 device_NewMeasurementTaken 的方法的新 EventHandler 委托初始化 newMeasurementTaken 委托。你将在下一个任务中创建 device_NewMeasurementTaken 方法。

注意：你无法使用 IntelliSense 自动生成 device_NewMeasurementTaken 方法的存根，就像在早期任务中所做的那样。

- 4. 在 startCollecting_Click 方法中，删除 TODO - 将事件处理程序挂钩到事件注释，并添加代码，将 newMeasurementTaken 委托连接到 device 对象的 NewMeasurementTaken 事件。device 对象是 MeasureMassDevice 类的实例，该类继承自 MeasureDataDevice 抽象类。

提示：若要将委托连接到事件，请在事件上使用 += 复合赋值运算符。

## 任务 12：实现 device_NewMeasurementTaken 事件处理方法

- 1. 在任务列表中，找到 TODO - 添加 device_NewMeasurementTaken 事件处理程序方法以使用新测量值更新 UI 任务，然后双击该任务。
- 2. 删除 TODO - 添加 device_NewMeasurementTaken 事件处理程序方法以使用新测量值更新 UI 注释，并添加一个名为 device_NewMeasurementTaken 的私有事件处理程序方法。该方法不应返回值，但应采用以下参数：
    - a. 名为 sender 的对象。
    - b. 名为 e 的 EventArgs 对象。
- 3. 在 device_NewMeasurementTaken 方法中，添加代码以检查 device 成员是否不为 null。如果 device 成员不为 null，则执行以下任务：
    - a. 使用 device.MostRecentMeasure 属性的值更新 mostRecentMeasureBox 文本框的 Text 属性。

    **提示：** 使用 ToString 方法将 device.MostRecentMeasure 属性返回的值从整数转换为字符串。

    - b. 使用 device.MetricValue 方法返回的值更新 metricValueBox 文本框的 Text 属性。
    - c. 使用 device.ImperialValue 方法返回的值更新 imperialValueBox 文本框的 Text 属性。
    - d. 将 rawDataValues.ItemsSource 属性重置为 null。
    - e. 将 rawDataValues.ItemsSource 属性设置为 device.GetRawData 方法返回的值。

    **注意：** 最后两个步骤都是必需的，以确保 WPF 窗口上原始数据框使用的数据绑定机制能正确更新显示。

## 任务 13：断开事件处理程序连接

- 1. 在任务列表中，找到 TODO - 断开事件处理程序连接任务，然后双击该任务。该任务位于 stopCollecting_Click 方法中，该方法在用户单击“停止收集”按钮时运行。
- 2. 删除 TODO - 断开事件处理程序连接注释，并添加代码，将 newMeasurementTaken 委托从 device.NewMeasurementTaken 事件断开连接。

**提示：** 若要从事件断开委托连接，请在事件上使用 -= 复合赋值运算符。

## 任务 14：测试解决方案

- 1. 生成项目并更正任何错误。
- 2. 启动应用程序。
- 3. 单击“开始收集”，并验证测量值开始出现在原始数据框中。

应用程序使用的 MeasureMassDevice 对象会采集公制测量值并将其存储，然后再引发 NewMeasurementTaken 事件。该事件会调用用最新信息更新 UI 的代码。继续观察原始数据列表框，以查看缓冲区如何填充数据，然后开始覆盖较早的值。

- 4. 单击“停止收集”，并验证 UI 不再更新。
- 5. 再次单击“开始收集”。验证原始数据列表框已清除，并且新的测量数据已被捕获并显示。
- 6. 单击“停止收集”
- 7. 关闭应用程序，然后返回到 Visual Studio。

## 练习 2：使用 Lambda 表达式指定代码

在本练习中，你将声明一个新的委托类型和一个新的 EventArgs 类型以支持 HeartBeat 事件。你将修改 IMeasuringDevice 接口和 MeasureDataDevice 类，以使用 BackgroundWorker 对象生成心跳。你将使用 Lambda 表达式指定在新线程上运行的代码。

在 ReportProgress 事件处理程序中，你将使用另一个 Lambda 表达式指定用于通知客户端应用程序的代码。

你将在 WPF 应用程序中使用 Lambda 表达式处理 HeartBeat 事件。

本练习的主要任务如下：

- 1. 打开 Events 解决方案。
- 2. 定义一个新的 EventArgs 类以支持心跳事件。
- 3. 声明一个新的委托类型。
- 4. 更新 IEventEnabledMeasuringDevice 接口。
- 5. 将 HeartBeat 事件和 HeartBeatInterval 属性添加到 MeasureDataDevice 类。
- 6. 使用 BackgroundWorker 对象生成心跳。
- 7. 当 MeasureDataDevice 对象开始运行时，调用 StartHeartBeat 方法。
- 8. 在销毁 MeasureDataDevice 对象时，释放 heartBeatTimer BackgroundWorker 对象。
- 9. 更新 MeasureMassDevice 类的构造函数。
- 10. 在 UI 中处理 HeartBeat 事件。
- 11. 测试解决方案。

### 任务 1：打开 Events 解决方案

- 在 E:\Labfiles\Lab 11\Ex2\Starter 文件夹中打开 Events 解决方案。

> 注意：Ex2 文件夹中的 Events 解决方案在功能上与你在练习 1 中完成的代码相同；但是，它包含一个更新的任务列表，以使你能够完成本练习。

### 任务 2：定义一个新的 EventArgs 类以支持心跳事件

- 1. 在 MeasuringDevice 项目中，添加一个名为 HeartBeatEvent.cs 的新代码文件。
- 2. 在代码文件中，添加 using 指令以将 System 命名空间引入作用域。
- 3. 在 MeasuringDevice 命名空间中定义一个名为 HeartBeatEventArgs 的新类。该类应扩展 EventArgs 类。

> 注意：自定义事件参数类可以包含任意数量的属性；这些属性在引发事件时存储信息，从而使事件处理程序在处理事件时能够接收特定于事件的信息。

- 4. 在 HeartBeatEventArgs 类中，添加一个名为 TimeStamp 的只读自动 DateTime 属性。





5. 向 **HeartBeatEventArgs** 类添加一个构造函数。构造函数不应接受任何参数，并将 **TimeStamp** 属性初始化为构造类时的日期和时间。构造函数还应调用基类构造函数。

## 任务 3：声明新的委托类型

在 **HeartBeatEventArgs** 类下方，声明一个名为 **HeartBeatEventHandler** 的 `public delegate` 类型。该委托应引用一个不返回值但具有以下参数的方法：

- a. 一个名为 `sender` 的 **object** 参数。
- b. 一个名为 `args` 的 **HeartBeatEventArgs** 参数。

## 任务 4：更新 IEventEnabledMeasuringDevice 接口

- 1. 在任务列表中找到 **TODO - 在接口中定义新事件** 任务，然后双击此任务。此任务位于 **IEventEnabledMeasuringDevice** 接口中。

- 2. 删除此注释，并向接口添加名为 **HeartBeat** 的事件。该事件应指定订阅者使用 **HeartBeatEventHandler** 委托类型来指定引发事件时要运行的方法。

- 3. 删除 **TODO - 在接口中定义 HeartBeatInterval 成员** 注释，然后向接口添加一个名为 **HeartBeatInterval** 的只读整数属性。

## 任务 5：将 HeartBeat 事件和 HeartBeatInterval 属性添加到 MeasureDataDevice 类

- 1. 在任务列表中找到 **TODO - 添加 HeartBeatInterval 属性** 任务，然后双击此任务。此任务位于 **MeasureDataDevice** 类中。

- 2. 删除 **TODO - 添加 HeartBeatInterval 属性** 注释，并添加一个名为 **heartBeatIntervalTime** 的受保护整数成员。

- 3. 添加代码以实现 **IEventEnabledMeasuringDevice** 接口定义的公共整数属性 **HeartBeatInterval**。当调用 **get** 访问器方法时，该属性应返回 **heartBeatInterval** 成员的值。该属性应具有 **private set** 访问器方法，以便构造函数可以设置该属性。

- 4. 删除 **TODO** - 添加 **HeartBeat** 事件 注释，并添加 **IEventEnabledMeasuringDevice** 接口定义的 **HeartBeat** 事件。

- 5. 删除 **TODO** - 添加 **OnHeartBeat** 方法以引发事件 注释，并添加一个名为 **OnHeartBeat** 的受保护虚拟 void 方法，该方法不接受任何参数。

- 6. 在 **OnHeartBeat** 方法中，添加代码以执行以下操作：

  - a. 检查 **HeartBeat** 事件是否有任何订阅者。
  - b. 如果事件有订阅者，则引发该事件，将当前对象和 **HeartBeatEventArgs** 对象的新实例作为参数传递。

## 任务 6：使用 BackgroundWorker 对象生成心跳

- 1. 删除 **TODO** - 声明用于生成心跳的 **BackgroundWorker** 注释，然后定义一个名为 **heartBeatTimer** 的私有 **BackgroundWorker** 对象。

- 2. 删除 **TODO** - 使用 **Lambda 表达式** 配置 **BackgroundWorker** 的方法 注释，并声明一个名为 **StartHeartBeat** 的私有方法，该方法不接受任何参数且不返回值。

- 3. 在 **StartHeartBeat** 方法中，添加代码以执行以下操作：

  - a. 实例化 **heartBeatTimer** **BackgroundWorker** 对象。
  - b. 配置 **heartBeatTimer** 对象以支持取消。
  - c. 配置 **heartBeatTimer** 对象以支持进度通知。

- 4. 使用 lambda 表达式为 **heartBeatTimer DoWork** 事件添加处理程序，以定义要执行的操作。lambda 表达式应接受两个参数（使用名称 o 和 args）。在 lambda 表达式主体中，添加一个 **while** 循环，该循环不断迭代并包含代码以执行以下操作：

  - a. 使用静态 **Thread.Sleep** 方法将当前线程休眠 **HeartBeatInterval** 属性指示的时间长度。
  - b. 检查 **disposed** 属性的值。如果值为 **true**，则终止循环。
  - c. 调用 heartBeatTimer.ReportProgress 方法，将零作为参数传递。

注意：使用 += 复合赋值运算符指定该方法将处理 DoWork 事件，定义 lambda 表达式的签名，然后使用 => 运算符表示 lambda 表达式主体的开始。

- 5. 使用另一个 lambda 表达式为 heartBeatTimer.ReportProgress 事件添加处理程序，以创建方法主体。在 lambda 表达式主体中，添加代码以调用 OnHeartBeat 方法，该方法引发 HeartBeat 事件。

- 6. 在 StartHeartBeat 方法末尾，添加一行代码以异步启动 heartBeatTimer BackgroundWorker 对象运行。

## 任务 7：当 MeasureDataDevice 对象开始运行时调用 StartHeartBeat 方法

- 1. 在任务列表中找到 TODO - 从 StartCollecting 方法调用 StartHeartBeat() 任务，然后双击此任务。此任务位于 StartCollecting 方法中。

- 2. 删除此注释，并添加一行代码以调用 StartHeartBeat 方法。

## 任务 8：销毁 MeasureDataDevice 对象时处置 heartBeatTimer BackgroundWorker 对象

- 1. 在任务列表中找到 TODO - 处置 heartBeatTimer BackgroundWorker 任务，然后双击此任务。此任务位于 Dispose 方法中。

- 2. 删除注释并添加代码以检查 heartBeatTimer BackgroundWorker 对象是否不为 null。如果 heartBeatTimer 对象不为 null，则调用 BackgroundWorker 对象的 Dispose 方法。

您现在已使用 lambda 表达式更新了 MeasureDataDevice 抽象类以实现事件处理程序。为了使应用程序能够从这些更改中受益，您必须修改扩展 MeasureDataDevice 类的 MeasureMassDevice 类。

## 任务 9：更新 MeasureMassDevice 类的构造函数

- 1. 打开 MeasureMassDevice 类文件。

- 2. 在类开头处，修改构造函数签名以接受名为 heartBeatInterval 的额外整数值。

- 3. 修改构造函数主体以将 HeartBeatInterval 成员的值存储在 heartBeatInterval 成员中。

- 4. 在现有构造函数下方，删除 TODO – 添加调用前一个构造函数的链式构造函数 注释，并添加一个接受以下参数的第二个构造函数：

  - a. 一个名为 deviceUnits 的 Units 实例。
  - b. 一个名为 logFileName 的 string 实例。

- 5. 修改新构造函数以隐式调用现有构造函数。将 1000 作为 heartBeatInterval 参数值传递。

## 任务 10：在 UI 中处理 HeartBeat 事件

- 1. 在任务列表中找到 TODO – 在 UI 中使用 lambda 表达式处理 HeartBeat 事件 任务，然后双击此任务。此任务位于 Monitor 项目中 MainWindow 窗口代码隐藏文件的 startCollecting_Click 方法中。

- 2. 删除注释，并添加一个 lambda 表达式来处理 device.HeartBeat 事件。lambda 表达式应接受两个参数（将它们命名为 o 和 args）。在 lambda 表达式主体中，添加代码以使用文本 "HeartBeat Timestamp: timestamp" 更新 heartBeatTimeStamp 标签，其中 timestamp 是 args.TimeStamp 属性的值。

> 提示：设置标签的 Content 属性以修改标签显示的文本。

- 4. 单击“停止采集”，并验证 RawData 列表框不再更新。请注意，时间戳将继续更新，因为您的代码在停止采集时不会终止时间戳心跳。

- 5. 单击“处置对象”，并验证时间戳不再更新。

- 6. 关闭应用程序，然后返回到 Visual Studio。

- 7. 关闭 Visual Studio。





## Lab Review

- 如果你为事件定义了委托，什么时候应该使用 EventArgs 类？
- 定义 On 方法来引发事件有什么优势？
- 公开委托实例与公开事件的主要区别是什么？
- 当你定义 Lambda 表达式时，对输入参数使用类型推断有哪些规则？

## Review Questions

- 1. 如果你为事件定义了委托，什么时候应该使用 EventArgs 类？
- 2. 定义 On 方法来引发事件有什么优势？
- 3. 公开委托实例与公开事件的主要区别是什么？
- 4. 当你定义 Lambda 表达式时，对输入参数使用类型推断有哪些规则？

### Module Review and Takeaways

- Review Questions
- Best Practices

## Review Questions

- 1. 什么情况下使用 Lambda 表达式可能不合适？
- 2. 如果方法仅原生支持同步调用，如何异步调用该方法？
- 3. Lambda 表达式可以使用 Lambda 表达式外部声明的变量吗？

### Best Practices Related to Using Delegates

为你自己的工作场景补充或修改以下最佳实践：

- 尽可能使用 .NET Framework 中定义的委托类型，而不是开发自定义委托类型。
- 在适当的情况下使用委托异步调用同步方法；但是，如果你能比使用委托语法更高效地实现方法的异步版本，则不应从类型中省略异步方法。

### Best Practices Related to Using Lambda Expressions

为你自己的工作场景补充或修改以下最佳实践：

- 仅在只使用一次方法时才使用 Lambda 表达式。如果你正在编写重复的 Lambda 表达式，通常应改用命名方法。
- 不要在 Lambda 表达式中更改对象的状态。尽可能编写没有副作用的 Lambda 表达式。
- 避免引用 Lambda 表达式作用域之外定义的变量。

### Best Practices Related to Using Events

为你自己的工作场景补充或修改以下最佳实践：

- 使用标准事件签名。
- 使用受保护的虚方法来引发事件。
- 引发事件时不要将 null 作为参数传递。

## Module 12

## Using Collections and Building Generic Types

Contents:

- Lesson 1: Using Collections 12-4
- Lab A: Using Collections 12-22
- Lesson 2: Creating and Using Generic Types 12-28
- Lesson 3: Defining Generic Interfaces and Understanding Variance 12-42
- Lesson 4: Using Generic Methods and Delegates 12-56
- Lab B: Building Generic Types 12-69

### Module Overview

- Using Collections
- Creating and Using Generic Types
- Defining Generic Interfaces and Understanding Variance
- Using Generic Methods and Delegates

在本课程中，你已经了解如何为应用程序开发类型，并通过使用命名实例或将多个实例存储在数组中来创建类型的实例。开发应用程序时，你通常需要创建多个类型的实例。但是，你可能不想为每个实例指定特定名称，并且可能需要比使用数组所能实现的更大灵活性。在本模块中，你将了解集合类以及如何使用它们来比简单数组具有更大的灵活性。

基本集合类引入了一个新问题。作用于其他类型的类通常不是类型安全的。例如，许多集合类经常使用 Object 类型来存储项，然后必须将其转换回原始类型才能使用。程序员有责任确保执行正确的转换，并且通过将项转换为错误类型很容易引入错误。本模块介绍泛型以及如何使用泛型类来保持类型完整性并避免与缺乏类型安全相关的问题。

### Objectives

完成本模块后，你将能够：

- 使用集合类。
- 定义和使用泛型类型。
- 定义泛型接口并解释协变和逆变的概念。
- 定义和使用泛型方法和委托。

### Lesson 1

### Using Collections

- What Is a Collection?
- Using Collection Classes
- Iterating Through a Collection
- Common Collection Classes
- Using Collection Initializers
- Demonstration: Using Collections

你已经了解如何使用数组来聚合数据并存储多个相关对象实例。数组很有用，但它们有局限性。例如，创建后很难调整大小，并且访问数组中项的方式可能无法反映现实世界的工作方式。集合更加灵活。在添加或删除数据时，它们可以动态调整自身大小，并提供一系列可用于访问其所持项的策略。

本课将向你介绍集合，并描述如何在应用程序中使用它们。

### Objectives

完成本课后，你将能够：

- 描述集合的用途。
- 描述集合类的工作原理。
- 描述 Microsoft® .NET Framework 中的常见集合类。
- 解释集合初始化器。

## What Is a Collection?

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_167_0.png)

- 集合中的项通过使用 System.Object 类型来引用
- 集合自动管理空间

### Key Points

集合是一种聚合对象的类型；它充当一组对象的容器。你可以创建集合类的实例并将对象添加到集合中。然后，可以使用集合类提供的方法访问这些项。集合类看起来可能与数组相似，但实际上，集合类的用途与数组不同，并且在大多数情况下要灵活得多。

定义数组时，你需要指定数组存储的数据类型和数组的大小。数组是类型安全的，但有一个重大局限性；定义数组时，必须指定数组可以容纳多少项。提前确定此数量可能不容易。如果指定的数组过大，将使用过多内存；如果指定的数组过小，将耗尽空间。当确切知道需要存储多少值时，数组效果很好。

集合要灵活得多。创建集合类的实例时，不需要指定集合的大小。集合会根据其存储的数据量动态增长和缩小。这种动态空间管理使集合非常强大；如果使用数组而不是集合并且需要调整数组大小，则需要编写大量代码来管理数组大小。数组的缺点是与执行动态内存管理相关的开销。但是，在初始化数组时，可以在一定程度上减轻这种开销，你可以指定一个与应用程序最常见要求相匹配的初始大小。

## Object Types in Collections

使用数组存储多个对象时，你会明确指定要在数组中存储的数据类型。例如，你可能有一个整数数组或一个字符串数组。在数组中存储值或从数组中检索值时，它是严格类型安全的。如果尝试存储或检索错误类型的数据，编译器会检测到此问题并报错失败。

使用集合时，不需要指定要存储的数据类型。集合类使用 System.Object 类型存储对其他对象的引用。此功能使你能够构建存储混合类型的集合；例如，你可以在同一集合中存储字符串对象和 int 值。从集合中检索项时，必须将项转换为适当的类型。

## Dimensions in Collections and Arrays

定义数组时，可以指定它具有多个维度。集合没有维度。但是，可以通过在集合中存储集合来模拟多维集合。

Question: 你正在开发一个应用程序，该应用程序维护设备采集的 10 个读数的滚动缓冲区。你会使用数组还是集合来存储这些值？





## 使用集合类

### ICollection 接口
- CopyTo
- GetEnumerator
- Count
所有集合类均实现

### IList 接口
- Add
- Remove
部分集合类实现

集合中的项作为对象存储。你必须将从集合中检索的项进行强制转换。

某些集合类使用诸如 Push 和 Pop 之类的替代方法，而不是 Add 和 Remove

```
ArrayList list = new ArrayList();
list.Add(6);
list.Remove(6);
list.RemoveAt(1);
int temp = (int)list[0];
```

## 关键点

.NET Framework 在 System.Collections 命名空间中定义了一组集合类。大多数集合有一些相似之处；它们都实现 ICollection 接口。此接口定义了少量方法和属性，包括：

- CopyTo。此方法使你能够将集合的内容复制到数组中。
- GetEnumerator。此方法返回一个名为枚举器的对象，你可以使用它来遍历集合中的项。
- Count。这是一个属性，指示集合中当前的项数。

某些集合还实现 IList 接口。此接口定义成员，使你能够使用类似数组的表示法访问集合中的元素，此外还可以使用名为 Add 和 Remove 的方法添加和删除成员。

除了 ICollection 和 IList 接口要求的成员之外，大多数集合类还公开特定的方法和成员，这些方法和成员支撑其功能。这些方法的名称不受限制，通常与集合的用途密切相关。例如，Queue 类公开 Enqueue 和 Dequeue 方法，以先进先出 (FIFO) 方式向队列添加和删除项。Stack 类提供 Push 和 Pop 方法，使你能够以先进后出 (FILO) 方式添加项。

System.Collections 命名空间中的集合类存储 System.Object 对象，而不是更具体类型的对象。你可以将任何对象添加到集合类中，但当你从集合中检索对象时，必须先将对象强制转换为其正确类型，然后才能使用该对象公开的所有成员。如果你尝试将集合中的对象强制转换为错误类型，你的应用程序将引发 InvalidCastException 异常。

警告：当你从集合中检索对象时，应当谨慎行事，以确保正确强制转换对象。尽可能避免将不同类型的对象添加到同一集合中。

以下代码示例演示如何使用 ArrayList 类（一种实现可动态调整大小的数组的简单集合类）。ArrayList 类实现 IList 接口。它提供 Add 方法，你可以使用该方法将对象添加到集合的末尾，并提供 RemoveAt 方法，你可以使用该方法从集合中删除指定位置的项。你还可以使用 Remove 方法搜索集合并删除集合中指定项的第一个出现项。当你添加项时，集合可以自动增长。

```
// Create a new ArrayList object.
ArrayList list = new ArrayList();

// Add items to the ArrayList collection.
list.Add(3);
list.Add(4);
list.Add(6);

// Add a string to the ArrayList collection.
// The ArrayList stores objects, not specific
// types so you can add any type to the collection.
list.Add("String Object");

// Remove an object from the ArrayList collection
// by specifying the object to remove.
list.Remove(6);
```

```csharp
// Remove an object from the ArrayList collection
// by specifying the index from which to remove the item.
list.RemoveAt(1);

// Use an indexer to access a specific item in the
// collection. Cast the object to its correct type.
int temp = ((int)list[0]) * 5;
```

问题：集合是否类型安全？

## 遍历集合

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_172_0.png)

## 关键点

所有集合都实现 ICollection 接口，该接口定义名为 GetEnumerator 的方法。此方法返回一个名为枚举器的对象，你可以使用它快速遍历集合中的所有元素。C# 提供了你可以为此目的使用的 foreach 语句。foreach 语句会自动获取集合的枚举器，并使用此枚举器依次获取集合的每个项，如以下代码示例所示。

```
ArrayList list = new ArrayList();
list.Add(99);
list.Add(10001);
list.Add(25);
...
foreach (int i in list)
{
    Console.WriteLine(i);
}
```

此示例创建并填充一个包含整数值集合的 ArrayList 对象。foreach 语句按这些值在 ArrayList 对象中出现的顺序依次显示这些值。foreach 语句的语法如以下代码示例所示。

```
foreach(<type> <control_variable> in <collection>)
{
    <foreach_statement_body>
}
```

你定义一个控制变量并指定集合中数据的类型。控制变量会依次设置为集合中的每个项，并且 foreach 循环体中的语句会针对每个项执行。控制变量的作用域是 foreach 语句。请注意，指定与集合中数据的类型相同的类型非常重要；编译器会自动生成代码，将从集合中检索的数据强制转换为此类型。如果你指定了错误的类型，你的代码将在运行时引发 InvalidCastException 异常。

问题：当你对基于 SortedList 类型的集合使用 foreach 语句时，foreach 语句将按什么顺序从集合中返回项？

## 常见集合类

| 类 | 说明 |
|---|---|
| ArrayList | 无序集合，类似于数组。按索引访问项 |
| Queue | 先进先出集合。使用 **Enqueue** 方法而不是 **Add** |
| Stack | 先进后出集合。使用 **Push** 方法而不是 **Add** |
| Hashtable | 键值对集合。适用于大型集合 |
| SortedList | 键值对集合。项基于键排序 |

## 关键点

System.Collections 命名空间包含多种通用集合类。这些集合类中的每一种都针对实现特定的聚合和访问数据机制进行了优化。

## ArrayList 集合类

ArrayList 集合类类似于数组。你可以向数组添加项，并使用基于零的索引检索项。

当你向集合添加值时，ArrayList 类会动态增加大小。你可以使用 Capacity 属性获取或设置集合的当前大小。当你从集合中删除项时，ArrayList 类不会自动缩小。如果你从集合中删除了大量项，可以使用 TrimToSize 方法减小集合的大小，或者，你可以将 Capacity 属性设置为较低的值。

以下代码示例演示了 ArrayList 类的简单用法。

```
// Create a new ArrayList object.
ArrayList al = new ArrayList();
// Add values to the ArrayList collection.
al.Add("Value 1");
al.Add("Value 2");
al.Add("Value 3");
al.Add("Value 4");

// Remove a specific object from the ArrayList collection.
al.Remove("Value 2"); // Removes "Value 2"

// Remove an object from a specified index.
al.RemoveAt(2); // Removes "Value 4"

// Retrieve an object from a specified index.
string valueFromCollection = (string)al[1]; // Returns "Value 3"
```

## Queue 集合类

Queue 类是 FIFO 数据结构。Queue 类不公开 Add 和 Remove 方法，而是公开 Enqueue 和 Dequeue 方法。当你对对象使用 Enqueue 方法时，它会自动添加到集合的末尾；当你对对象使用 Dequeue 方法时，它会自动从集合的开头删除。你还可以使用 Peek 方法检索队列中的第一个项，而不将其删除。

当对象添加到集合时，Queue 类会自动增长。如果你需要通过减小集合的大小从 Queue 对象中回收内存，可以使用 TrimToSize 方法。

以下代码示例演示了 Queue 类的简单用法。

```
// Create a new Queue object.
Queue queue = new Queue();

// Add values to the Queue collection.
queue.Enqueue("Value 1");
queue.Enqueue("Value 2");
queue.Enqueue("Value 3");
queue.Enqueue("Value 4");

// Retrieve an object from the Queue collection.
string valueFromCollection = (string)queue.Dequeue();
// Returns "Value"
```





## 堆栈集合类

堆栈类是一种 FILO 数据结构。堆栈类公开了 Push 和 Pop 方法，用于添加和删除项。当你使用 Push 方法将对象添加到堆栈集合时，该对象会被添加到集合的开头；当你对对象使用 Pop 方法时，它会自动从集合的开头被移除并返回。与队列类类似，堆栈类提供了 Peek 方法，用于在不移除项的情况下返回堆栈集合开头的项。

随着对象被添加到集合中，堆栈类会自动增长。如果你需要通过减小集合大小从堆栈对象中回收内存，可以使用 TrimToSize 方法。

以下代码示例演示了堆栈类的简单用法。

```
// Create a new Stack object.
Stack stack = new Stack();

// Add values to the Stack collection.
stack.Push("Value 1");
stack.Push("Value 2");
stack.Push("Value 3");
stack.Push("Value 4");

// Retrieve a value from the Stack collection without
// removing it from the Stack collection.
string peekValueFromCollection = (string)stack.Peek();
// Returns "Value 4"

// Retrieve an object from the Stack collection.
string valueFromCollection = (string)stack.Pop();
// Returns "Value 4"

// Retrieve another object from the Stack collection.
string valueFromCollection2 = (string)stack.Pop();
// Returns "Value 3"
```

## 哈希表集合类

哈希表类使你能够在快速访问集合中存储键值对。当你使用 Add 方法向哈希表类添加项时，必须同时提供键和值。键在集合中必须是唯一的，但值可以重复。哈希表类根据键的哈希值存储对象。

你通过使用索引器并指定要检索的值的键，从哈希表类中检索值。哈希表类对键进行哈希处理以识别所需值的位置。**哈希表**类从大型集合中检索项的速度比其他集合快得多，因为它搜索的项更少以定位正确的值。但是，对于较小的集合，每次向集合添加值时生成哈希的开销实际上可能会降低应用程序的性能。因此，对于较小的集合，你应该考虑使用另一个集合类。

**哈希表**类依赖于创建添加到集合中的值的哈希；出于此原因，你只能将键添加到集合中，前提是键的类型实现了 **GetHashCode** 方法。每个对象都包含 **GetHashCode** 方法的默认实现，该实现继承自 **System.Object** 类。但是，你可能经常需要为开发的任何类型添加更复杂的哈希算法。当你为 **哈希表** 集合类开发哈希算法时，应该使用不区分大小写的算法。

以下代码示例演示了 **哈希表** 类的简单用法。

```csharp
// Create a new Hashtable object.
Hashtable hashtable = new Hashtable();

// Add values to the Hashtable collection.
hashtable.Add("Key A", "Value");
hashtable.Add("Key B", "Value 2");
hashtable.Add("Key C", "Value 3");
hashtable.Add("Key D", "Value 4");

// Remove an item from the Hashtable collection by specifying the key.
hashtable.Remove("Key C");

// Retrieve an item from the Hashtable collection
// by specifying the key.
string valueFromCollection = (string)hashtable["Key B"];
// Returns "Value 2"
```

## 排序列表集合类

与 **哈希表** 类类似，**排序列表** 集合类存储键/值对象对的集合。但是，集合中的值是按键排序的。如果你遍历 **排序列表** 集合中的数据，数据将按键顺序呈现。

以下代码示例演示了 **排序列表** 类的简单用法。

```
// Create a new SortedList object.
SortedList sortedlist = new SortedList();

// Add values to the SortedList collection.
sortedlist.Add("Key A", "Value");
sortedlist.Add("Key B", "Value 2");
sortedlist.Add("Key C", "Value 3");
sortedlist.Add("Key D", "Value 4");

// Remove an item from the SortedList by specifying the key.
sortedlist.Remove("Key C");

// Retrieve an item from the SortedList collection
// by specifying the key.
string valueFromCollection = (string)sortedlist["Key B"];
// Returns "Value 2".

// Retrieve an item from the SortedList collection
// by specifying the index.
string valueFromCollection2 = (string)sortedlist.GetByIndex(0);
// Returns "Value".
```

问题：什么时候会使用哈希表集合？

## 其他阅读材料

有关常见集合类型的更多信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192963 的常用集合类型页面。

## 使用集合初始化器

你可以使用 **Add** 方法将项添加到集合中

```
ArrayList al1 = new ArrayList();
al1.Add("Value");
al1.Add("Another Value");
```

你也可以在定义集合时使用集合初始化器将项添加到集合中

```
// Assume person1 and person2 are instantiated
// Person objects.
ArrayList al2 = new ArrayList()
{
    person1,
    person2
};
```

你可以将集合初始化器与对象初始化器结合使用

```
ArrayList al3 = new ArrayList()
{
    new Person() {Name="James", Age=45},
    new Person() {Name="Tom", Age=31}
};
```

## 关键点

当你创建集合类的实例时，通常使用 **Add** 方法将项添加到集合中。如果你需要在创建集合后立即向其中添加项，你可能最终会得到类似于以下代码示例的代码。

```
ArrayList al = new ArrayList();
al.Add("Value");
al.Add("Another Value");
```

编写多条语句的替代方法是使用集合初始化器。集合初始化器的语法与对象初始化器类似；你定义集合类型，然后在分号之前用大括号将值添加到集合中，值之间用逗号分隔。以下代码示例演示了如何使用集合初始化器而不是使用 **Add** 方法。

```
ArrayList al = new ArrayList() {"Value", "Another Value"};
```

你可以将集合初始化器与对象初始化器结合使用，以将新对象添加到集合中。以下代码示例演示了如何将对象初始化器与集合初始化器结合使用。

```
ArrayList al2 = new ArrayList()
{
    new Person() {Name="James", Age=45},
    new Person() {Name="Tom", Age=31}
};
```

注意：你也可以将集合初始化器与公开 Add 方法的集合类一起使用。编译器使用 Add 方法将集合初始化器中指定的对象添加到集合中。诸如队列类之类的集合类（不公开 Add 方法）不支持集合初始化器。

问题：可以将集合初始化器与堆栈集合类一起使用吗？

## 其他阅读材料

有关集合初始化器的更多信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192964 的对象和集合初始化器（C# 编程指南）页面。

## 演示：使用集合

在本演示中，你将看到如何：

- 使用 **排序列表** 类，以名称属性作为键来存储 **人员** 对象的集合
- 使用 **人员** 类的名称访问 **人员** 对象，以便从集合中检索该对象。
- 使用集合初始化器将 **人员** 对象添加到 **队列** 集合类中
- 从 **队列** 集合中检索对象

## 关键点

在本演示中，你将看到如何：

- 使用 **排序列表** 类，以名称属性作为键来存储 **人员** 对象的集合。
- 使用 **人员** 类的名称访问 **人员** 对象，以便从集合中检索该对象。
- 使用集合初始化器将 **人员** 对象添加到 **队列** 集合类中。
- 从 **队列** 集合中检索对象。

## 演示步骤

- 1. 以 **学生** 身份登录到 10266A-GEN-DEV 虚拟机，密码为 **Pa$$word**。
- 2. 启动 Microsoft Visual Studio® 2010。





- 3. 打开 Module 12，Demo1 入门解决方案。
- 4. 打开 Program.cs 文件，然后查看 Program 类。
- 5. 取消注释创建名为 people 的新 SortedList 集合的代码。
- 6. 取消注释将名为 Richard 的 Person 对象添加到 people 集合的代码。此代码使用对象初始化器。
- 7. 取消注释创建名为 louisa 的 Person 对象的代码。
- 8. 取消注释将 louisa 对象添加到 people 集合的代码。这使用 Add 方法将现有项添加到现有集合。
- 9. 取消注释使用名称作为索引器从 people 集合中检索 Person 对象的代码。注意从 object 类型到 Person 类型的强制转换。
- 10. 取消注释检查 personFromCollection 字段是否为 null 且如果不为 null 则将信息写入屏幕的代码。
- 11. 取消注释遍历 people 集合中每个项的代码。运行应用程序。
- 12. 当应用程序暂停时，注意从集合返回并在屏幕上显示的数据，然后按 ENTER。
- 13. 当应用程序再次暂停时，注意屏幕上显示了两个人的详细信息，然后按 ENTER。
- 14. 关闭应用程序。
- 15. 关闭 Visual Studio。

**Question:** 使用 SortedList 类相比使用多维数组有什么优势？

### Lab A: 使用集合

- Exercise 1: 通过缓存数据优化方法

### 登录信息

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：20 分钟

### 目标

完成本实验后，您将能够在开发的应用程序中使用集合类。

### 简介

在本实验中，您将使用集合来缓存数据并优化方法实现的算法。

### 实验设置

对于本实验，您将使用可用的虚拟机环境。在开始本实验之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
- 用户名：Student
- 密码：Pa$$w0rd

### 实验场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_184_0.png)

在早先的项目中，您曾开发过一款工程设备的软件，该设备使用高斯消元法求解联立方程。功能正常，但性能需要改进。分析表明，该设备经常提供相同的输入变量集，因此您决定添加缓存功能。

### Exercise 1: 通过缓存数据优化方法

在此练习中，您将使用 Hashtable 集合在高斯消元方法中实现记忆化模式。计算完成后，结果连同参数详细信息一起存储在 Hashtable 集合中（键将是参数的哈希值，数据将是一个保存参数值和计算结果的结构），然后方法将结果返回给调用者。如果随后再次调用该方法，该方法首先检查 Hashtable 集合以确定以前是否使用过相同的参数值。如果是，该方法将从 Hashtable 集合返回结果，而不是执行耗时且可能耗时的冗长计算。

此练习的主要任务如下：

- 1. 打开 Collections 解决方案。
- 2. 修改 Gauss 类以实现记忆化模式。
- 3. 测试解决方案。

### 任务 1: 打开 Collections 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 在 E:\Labfiles\Lab 12\Lab A\Ex1\Starter 文件夹中打开 Collections 解决方案。

### 任务 2: 修改 Gauss 类以实现记忆化模式

- 1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口。

MainWindow 窗口实现了一个简单的测试工具，以便您测试将用于执行高斯消元的方法。这是一个 Windows® Presentation Foundation (WPF) 应用程序，使用户能够输入由四个变量（w、x、y 和 z）组成的四个联立方程的系数。然后它使用高斯消元法求解这些方程的解。结果显示在屏幕的下半部分。

- 2. 查看任务列表。

- 3. 在任务列表中，找到 TODO - Add a static Hashtable 任务，然后双击此任务。

此任务位于 GaussianElimination 项目的 Gauss 类中。

- 4. 在 Gauss.cs 文件顶部，using 语句列表的末尾，添加一条语句以将 System.Collections 命名空间带入范围。

- 5. 删除注释，然后添加代码以定义名为 results 的静态 Hashtable 对象。

- 6. 在 SolveGaussian 方法开头，在创建参数深拷贝的语句之前，添加代码以确保 results Hashtable 对象已初始化。如果当前为 null，则创建此对象的新实例。

- 7. 添加代码以基于方法参数生成哈希键，执行以下任务：
  - a. 定义名为 hashString 的新 StringBuilder 对象。
  - b. 遍历 coefficients 数组，并将数组中的每个值追加到 hashString StringBuilder 对象。
  - c. 遍历 rhs 数组，并将数组中的每个值追加到 hashString StringBuilder 对象。
  - d. 定义名为 hashValue 的新 string 对象，并将其初始化为 hashString.ToString 方法返回的值。

> 提示：此过程通过简单连接传递到此方法的值来生成哈希键。您可以使用更高级的哈希算法生成更好的哈希值。System.Security.Cryptography 命名空间包含许多可用于实现哈希的类。

- 8. 添加代码以检查 results 对象是否已包含值为 hashValue 字符串的键。如果是，则返回 Hashtable 集合类中与 hashValue 键对应的存储值。如果 results 对象不包含 hashKey 键，则该方法应使用方法中现有逻辑执行计算。

> 提示：Hashtable 对象将值作为对象存储和返回。在使用之前，必须将从 Hashtable 对象返回的值强制转换为适当的类型。在此示例中，将返回的值强制转换为 double 值数组。

- 9. 在任务列表中，找到 TODO - Store the result of the calculation in the Hashtable 任务，然后双击此任务。此任务位于 SolveGaussian 方法末尾附近。

- 10. 删除注释，然后向方法添加代码以将 rhsCopy 数组存储在 Hashtable 对象中，并将 hashValue 对象指定为键。

### 任务 3: 测试解决方案

- 1. 生成解决方案并更正任何错误。
- 2. 运行应用程序。

- 3. 在 MainWindow 窗口中，输入以下方程，然后单击 Solve：

注意：如果下面的方程中未指定 w、x、y 或 z 的值，请在相应文本中输入零。

- 2w + x - y + z = 8
- -3w - x + 2y + z = -11
- -2w + x - 2y = -3
- 3w - x + 2y - 2z = -5

观察该操作大约需要五秒钟才能完成。

- 4. 验证是否显示以下结果：

- w = 4
- x = -17
- y = -11
- z = 6

- 5. 将第三个方程修改为与以下方程匹配，然后再次单击 Solve：

- -2w + x - 2y + 3z = -3

观察此操作也大约需要五秒钟才能完成。

- 6. 验证是否显示以下结果：

- w = -2
- x = 25
- y = 7
- z = -6

- 7. 撤销对第三个方程的更改，使所有方程与步骤 3 中的方程匹配，然后单击 Solve。观察此次操作完成所需时间要短得多，因为它使用了先前生成的解决方案。

- 8. 关闭应用程序，然后关闭 Visual Studio。





## 实验室复习

### 复习问题

- 在使用 **哈希表** 类之前，你需要将哪个命名空间引入作用域？
- 在实验中，你使用了一个非常简单的哈希来向 **哈希表** 对象添加项。你如何创建一个更复杂的哈希？

### 复习问题

- 在使用 **哈希表** 类之前，你需要将哪个命名空间引入作用域？
- 在实验中，你使用了一个非常简单的哈希来向 **哈希表** 对象添加项。你如何创建一个更复杂的哈希？

## 第 2 课
创建和使用泛型类型

- 什么是泛型类型？
- 编译泛型类型和类型安全
- 定义自定义泛型类型
- 向泛型类型添加约束
- 演示：定义泛型类型

System.Collections 命名空间中的集合类有一个主要问题：它们不是类型安全的。集合类存储对 System.Object 对象的引用，而不是特定类型的实例。这可能会在你的应用程序中引入错误，因为你可能尝试使用编译器无法检测的无效强制转换，并且会导致应用程序中出现运行时异常。C# 包含泛型类型，使你能够指定要与类一起使用的类型。使用泛型类，你可以在开发灵活解决方案的同时确保类型安全。本课介绍泛型类型以及如何在应用程序中使用它们。

## 目标

完成本课后，你将能够：

- 描述泛型类型的目的。
- 解释编译器如何使用泛型类型来实现类型安全。
- 定义泛型类型。
- 为类型参数指定约束。

## 什么是泛型类型？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_191_0.png)

## 关键点

基本集合类不允许你指定集合可以持有的数据类型，这可能会导致许多问题。以下代码示例中的代码可以编译，但运行时会引发 InvalidCastException 异常。

```
ArrayList names = new ArrayList();
names.Add("Alice");
...
int data = (int)names[0];
```

还存在性能问题。内置集合都将项作为 System.Object 类型持有。你可以使用 Object 类型引用任何引用类型，开销很小，但如果在集合中存储值类型，编译器会生成代码来对数据进行装箱。当你从集合中检索值类型时，编译器会生成代码来对数据进行拆箱。装箱和拆箱可能会带来显著的开销。

为了绕过这些限制，你需要能够定义指定其存储项类型的集合类。你可以通过使用泛型来实现这一点。

## 泛型

泛型类型是指定一个或多个类型参数的类型。类型参数类似于方法参数，只不过它指定的是类型而不是值。你在使用尖括号定义类时指定类型参数。当你基于泛型类型实例化对象时，你指定一个类型来替代类型参数。.NET Framework 为 System.Collections.Generic 命名空间中的一些集合类定义了泛型版本，包括以下代码示例所示的 List 类型。

```
public class List<T>
```

下一个代码示例展示了如何使用泛型 List 集合。List 类型表示一个强类型的对象列表，你可以通过索引访问它。ages 集合的类型参数是 int，你只能在此集合中存储 int 值。如果你尝试存储不同的类型，编译器会发现问题并无法生成应用程序。此外，你可以从集合中检索数据而无需使用强制转换。

```
List<int> ages = new List<int>();
ages.Add(10);
ages.Add(25);
...
int data = ages[0]; // No cast necessary
...
ages.Add("Data"); // Compiler error
```

Question: What are the benefits of using a generic class compared to a nongeneric class?

## 补充阅读

有关泛型的更多信息，请参阅 [Generics（C# 编程指南）](http://go.microsoft.com/fwlink/?LinkId=192965) 页面。

## 编译泛型类型和类型安全

List<T> 类多次与不同的类型参数一起使用

```
List<string> names = new List<string>();
names.Add("John");
...
string name = names[0];

List<List<string>> listOfLists = new List<List<string>>();
listOfLists.Add(names);
...
List<string> data = listOfLists[0];
```

编译器生成泛型类的强类型等效项，实际上生成了以下方法

```
public void Add(string item)
...
public void Add(List<string> item)
```

编译器生成的类和方法在编译应用程序时生成。你不能直接调用强类型版本

## 关键点

将类型参数替换为指定类型并非简单的文本替换机制。相反，编译器执行完整的语义替换。对于 List<T> 类型，你可以为类型参数 T 指定任何有效类型，如以下代码示例所示。

```
List<string> names = new List<string>();
names.Add("John");
...
string name = names[0];

List<List<string>> listOfLists = new List<List<string>>();
listOfLists.Add(names);
...
List<string> data = listOfLists[0];
```

第一个示例创建一个 string 对象的 List 集合，而第二个示例创建一个包含 string 对象的 List 集合的 List 集合。对于 names 变量，编译器还生成以下代码示例中的 Add 方法版本。

```
public void Add(string item);
```

对于 listOfLists 变量，编译器生成不同版本的 Add 方法，如以下代码示例所示。

```
public void Add(List<string> item);
```

这意味着你不能调用任一 List 对象的 Add 方法并传递错误类型的参数，否则编译器会生成错误。同样的原理也适用于泛型 List 类实现的所有其他方法和属性。实际上，当你使用泛型类型定义变量时，你会创建一个全新的类型，编译器会为该类型生成强类型的方法和属性。

当你使用值类型作为类型参数时，这也会影响性能。在以下代码示例中，编译器生成另一个采用 int 参数的 Add 方法版本。

```
List<int> ages = new List<int>();
ages.Add(10);
// The compiler generates the following method:
// public void Add(int item);
```

当你调用 Add 方法并提供整数值时，编译器不需要生成代码来对该值进行装箱或拆箱。

**问题：** 当编译器编译使用泛型类型的应用程序时，它会生成泛型类的具体版本。你如何在应用程序中调用具体版本？

## 定义自定义泛型类型

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_195_0.png)

## 关键点

要定义自定义泛型类型，你需要向类型定义添加一个或多个类型参数。要定义类型参数，请在类名后立即添加尖括号。在尖括号中，为每个类型参数指定名称。你可以在逗号分隔的列表中使用所需数量的类型参数。然后，你可以在类中使用为类型参数指定的名称，而不是具体类型。以下代码示例展示了一个名为 PrintableCollection 的自定义泛型类型，它使用名为 TItem 的类型参数。其意图是 PrintableCollection 类型定义一个可轻松格式化并用于显示目的的项集合。PrintableCollection 类定义一个名为 Insert 的方法，该方法采用 TItem 类型的参数。在内部，该类像使用任何其他类型一样使用 TItem。在此示例中，它创建一个 TItem 对象数组，Insert 方法将其参数指定的值插入此数组中。






## default 关键字

初始化类型的成员始终是良好的做法，在定义泛型类型时也是如此。你通常通过提供一个或多个构造函数来实现这一点。但是，如果你想根据类型参数将成员初始化为默认值，则不总是容易指定该默认值应该是什么。C# 提供了 **default** 关键字，你可以使用它来解决此问题，如以下代码示例所示。

```
class PrintableCollection<TItem>
{
    TItem[] data;
    int index;
    TItem tempData;
    ...

    public PrintableCollection()
    {
        this.tempData = default(TItem);
        ...
    }
    ...
}
```

**注意：** 不要在托管类型的构造函数名称中包含类型参数。

default 关键字为指定为类型参数的类型生成有意义的默认值。当编译器为泛型类型生成代码时，它会将默认构造替换为取决于成员具体类型的默认值。对于引用类型，默认值将为 null；对于数值类型，默认值将为零。对于结构，default 关键字将根据成员是值类型还是引用类型，将结构的每个成员初始化为零或 null。

**问题：** 当你不知道类型且无法确定该类型是否公开构造函数时，如何实例化变量？

## 向泛型类型添加约束

| 约束 | 说明 |
|---|---|
| where T : struct | 类型参数必须是值类型 |
| where T : class | 类型参数必须是引用类型 |
| where T : new() | 类型参数必须具有公共无参构造函数 |
| where T : <基类名称> | 类型参数必须是指定的基类，或从中派生 |
| where T : <接口名称> | 类型参数必须是指定的接口，或实现该接口 |
| where T : U | 为 T 提供的类型参数必须是为 U 提供的参数，或从中派生 |

### 关键点

定义泛型类型时，你可能需要限制可用于类型参数的类型，以确保它们满足某些标准或符合特定要求。例如，如果你定义前一个主题中所示的 PrintableCollection 类，则可以指定该类只能用于实现名为 IPrintable 的接口的类型（该接口定义名为 Print 的方法），从而知道如何格式化和打印自身。

在 C# 中，你可以使用约束来限制可与泛型类及其他类型一起使用的类型。要添加约束，请在类定义后使用 where 关键字。以下代码示例演示了如何指定 PrintableCollection 类型的类型参数必须实现 IPrintable 接口。

```
class PrintableCollection<TItem> where TItem : IPrintable
{
    TItem[] data;
    ...
    public void PrintItems()
    {
    foreach (TItem item in data)
    {
        item.Print(); // item implements IPrintable, so it is safe
        // to call the Print method.
    }
    }
}
```

你可以为定义的每个类型参数添加一个 `where` 子句，并且可以对每个类型使用多个约束。通过用逗号分隔每个约束来定义多个约束，就像类实现多个接口一样。

下表总结了可用于约束泛型类型的子句。

| 约束 | 说明 |
| :--- | :--- |
| where T : struct | 类型参数必须是值类型。可以指定除 Nullable 以外的任何值类型。 |
| where T : class | 类型参数必须是引用类型；这也适用于任何类、接口、委托或数组类型。 |
| where T : new() | 类型参数必须具有公共无参数构造函数。与其他约束一起使用时，new() 约束必须指定在最后。 |
| where T : <基类名称> | 类型参数必须是指定的基类，或从中派生。 |
| where T : <接口名称> | 类型参数必须是指定的接口，或实现该接口。可以指定多个接口约束。约束接口也可以是泛型的。 |
| where T : U | 为 T 提供的类型参数必须是为 U 提供的参数，或从中派生。这称为裸类型约束。 |

以下代码示例演示了如何约束两个类型参数。`T` 类型参数必须实现 `IComparable` 和 `IDisposable` 接口。`Y` 类型参数必须直接或间接从 `T` 派生（或与 `T` 相同），并提供默认构造函数。

```
class MyClass<T>
    where T : IComparable, IDisposable
    where Y : T, new()
{
}
```

**问题：** 如何确保在创建泛型类的实例时，为类型参数使用引用类型？

### 其他阅读材料

有关约束的详细信息，请参阅 [类型参数上的约束（C# 编程指南）](http://go.microsoft.com/fwlink/?LinkId=192966) 页面。

## 演示：定义泛型类型

在此演示中，你将了解如何：

- 定义泛型类型
- 在简单应用程序中使用泛型类型

### 关键点

在此演示中，你将了解如何：

- 定义泛型类型。
- 在简单应用程序中使用泛型类型。

### 演示步骤

- 1. 启动 Visual Studio。
- 2. 打开 Module 12、Demo2 入门解决方案。
- 3. 打开 Printer.cs 文件，然后查看 Printer 类。

Printer 类是一个泛型类，接受名为 DocumentType 的单个类型参数。该类的目的是表示能够打印特定类型文档的打印机。

- 4. 取消注释创建名为 `printQueue` 的新 `Queue<>` 对象的代码，使用 `DocumentType` 类型指定 `Queue` 对象的类型。此集合类以先进先出 (FIFO) 方式存储项目。

- 5. 取消注释 `AddDocumentToQueue` 方法。此方法使用泛型类型参数定义可用作参数的类型。

- 6. 取消注释 `PrintDocuments` 方法。此方法从队列中移除项目，并对每个项目调用 `Print` 方法。

- 7. 打开 Program.cs 文件，然后查看 Program 类。

**Program** 类当前创建三个 **Report** 对象和三个 **ReferenceGuide** 对象。**Report** 和 **ReferenceGuide** 类都实现 **IPrintable** 接口，但除此之外没有任何关联。

- 8. 取消注释指定 **Report** 类型创建 **Printer** 类新实例并将三个报表添加到打印队列的代码。

- 9. 取消注释在 **reportPrinter** 对象上调用 **PrintDocuments** 方法的代码。这将调用 **Printer** 类中的方法并从打印队列中移除每个项目。

- 10. 取消注释指定 **ReferenceGuide** 类型创建 **Printer** 类新实例并将三个参考指南添加到打印队列的代码。

- 11. 取消注释在 **referenceGuidePrinter** 对象上调用 **PrintDocuments** 方法的代码。这将调用 **Printer** 类中的方法并从打印队列中移除每个项目。

- 12. 运行应用程序。
- 13. 关闭应用程序。
- 14. 关闭 Visual Studio。

**问题：** 当你尝试在调用使用泛型类型的方法时使用错误的类型，会发生什么情况？




### 第 3 课
### 定义泛型接口并理解协变和逆变

- 定义泛型接口
- 什么是不变性？
- 定义和实现协变接口
- 定义和实现逆变接口

除了类和结构体，你还可以使用泛型定义接口。但是，必须记住 .NET Framework 使用强类型。开发泛型接口时，强类型可能会限制看似兼容的类型之间的强制转换，这些类型实现了这些接口。这种限制称为不变性。本课介绍不变泛型接口可能引起的问题，以及如何通过使用协变和逆变来定义能够克服某些限制的泛型接口。

## 目标

完成本课后，你将能够：

- 定义泛型接口。
- 解释不变性及其如何影响对对象引用的赋值方式。
- 描述如何实现协变。
- 描述如何实现逆变。

## 定义泛型接口

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_205_0.png)

## 关键点

除了定义泛型类和结构体，你还可以定义泛型接口。泛型接口与其他接口非常相似，区别在于你可以指定类型参数，并在接口中定义的成员中使用这些类型。与泛型类和结构体一样，泛型接口可以对类型参数定义约束。你可以在泛型类中实现泛型接口，并使用泛型接口引用类，就像使用普通类和接口一样。

以下代码示例展示了在泛型类中实现的泛型接口。

```
interface IPrinter<DocumentType>
    where DocumentType : IPrintable
{
    void PrintDocument(DocumentType Document);
    PrintPreview PreviewDocument(DocumentType Document);
}
class Printer<DocumentType> : IPrinter<DocumentType>
    where DocumentType : IPrintable
{
    public void PrintDocument(DocumentType Document)
    {
        // Send document to printer.
        IPrintable doc = (IPrintable)Document;
        PrintService.Print(doc);
    }
    public PrintPreview PreviewDocument(DocumentType Document)
    {
        // Return a new PrintPreview object.
        IPrintable doc = (IPrintable)Document;
        return new PrintPreview(doc);
    }
}
```

问题：如何确保与泛型接口一起使用的类型可以进行比较？

## 补充阅读

有关泛型接口的更多信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192967 的“泛型接口 (C# 编程指南)”页面。

有关变体泛型接口的更多信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192968 的“创建变体泛型接口 (C# 和 Visual Basic)”页面。

## 什么是不变性？

不变性阻止你将类型参数与继承层次结构中的其他类型进行强制转换

**IGenericInterface<string>** 不能强制转换为 **IGenericInterface<Object>**，尽管它们在同一继承层次结构中

如果没有不变性，你可以将字符串强制转换为对象。如果字符串用作方法参数，代码可能会引发异常

泛型接口默认是不变的；泛型类始终是不变的

不变接口可能不够灵活；协变和逆变可用于适当的类型参数

## 关键点

你之前已经看到，可以使用 object 类型来保存任何其他类型的值或引用。例如，以下代码示例中的代码完全合法。

```
string myString = "Hello";
object myObject = myString;
```

请记住，从继承角度来看，String 类派生自 Object 类，因此所有字符串都是对象。

现在考虑以下代码示例中的泛型接口和类。

```
interface IWrapper<T>
{
    void SetData(T data);
    T GetData();
}

class Wrapper<T> : IWrapper<T>
{
    private T storedData;
    void IWrapper<T>.SetData(T data)
    {
        this.storedData = data;
    }
    T IWrapper<T>.GetData()
    {
        return this.storedData;
    }
}
```

Wrapper<T> 类围绕指定类型提供一个简单的包装器。IWrapper 接口定义了 Wrapper<T> 类用于存储数据的 SetData 方法，以及 Wrapper<T> 类用于检索数据的 GetData 方法。你可以创建此类的实例，并使用它来包装字符串，如以下代码示例所示。

```
Wrapper<string> stringWrapper = new Wrapper<string>();
IWrapper<string> storedStringWrapper = stringWrapper;
storedStringWrapper.SetData("Hello");
Console.WriteLine("Stored value is {0}",
    storedStringWrapper.GetData());
```

该代码创建 Wrapper<string> 类型的实例。它通过 IWrapper<string> 接口引用对象以调用 SetData 方法。（Wrapper<T> 类型显式实现其接口，因此必须通过适当的接口引用调用方法。）该代码还通过 IWrapper<string> 接口调用 GetData 方法。如果运行此代码，它将生成消息“Stored value is Hello”。

现在查看以下代码示例中的代码行。

```
IWrapper<object> storedObjectWrapper = stringWrapper;
```

此语句与前面代码示例中创建 IWrapper<string> 引用的语句类似，区别在于类型参数是 object 而不是 string。此代码合法吗？请记住，所有字符串都是对象（如前所示，可以将字符串值赋给对象引用）。但是，如果尝试，该语句将无法编译，并显示消息“无法将类型‘Wrapper<string>’隐式转换为‘IWrapper<object>’。”。

你可以尝试显式强制转换，如以下代码示例所示。

```
IWrapper<object> storedObjectWrapper =
    (IWrapper<object>)stringWrapper;
```

此代码可以编译，但在运行时会引发 **InvalidCastException** 异常而失败。问题在于，虽然所有字符串都是对象，但反之不成立；并非所有对象都是字符串。如果允许此语句，你可以编写类似于以下代码示例的代码，该代码最终尝试将 **Window** 对象存储在字符串字段中（**Window** 类型是用于在 WPF 应用程序中生成窗口的类）。

```
IWrapper<object> storedObjectWrapper =
    (IWrapper<object>)stringWrapper;
Window myWindow = new Window();
storedObjectWrapper.SetData(myWindow);
```

**IWrapper<T>** 接口被称为不变接口。你不能将 **IWrapper<A>** 对象分配给类型为 **IWrapper<B>** 的引用，即使类型 A 派生自类型 B。默认情况下，C# 实现此限制以确保代码的类型安全。

**问题：** 定义泛型接口时，默认情况下它是不变的、逆变的还是协变的？

## 定义和实现协变接口

如果类型参数仅用作返回类型，则可以在泛型接口的类型参数中指定 **out** 关键字

```
interface IRetrieveWrapper<out T>
{
	T GetData();
}
```

使用协变，可以执行以下强制转换

```
// Wrapper implements IRetrieveWrapper
IRetrieveWrapper<string> stringWrapper = new Wrapper<string>();
// Without covariance this code would not be legal.
// All strings are objects so a method which returns a string also returns an object.
IRetrieveWrapper<object> objectWrapper = stringWrapper;
```

## 关键点

假设你定义了 IStoreWrapper<T> 和 IRetrieveWrapper<T> 接口来替代 IWrapper<T>，并在 Wrapper<T> 类中实现了这些接口，如以下代码示例所示。

```
interface IStoreWrapper<T>
{
	void SetData(T data);
}

interface IRetrieveWrapper<T>
{
	T GetData();
}

class Wrapper<T> : IStoreWrapper<T>, IRetrieveWrapper<T>
{
	private T storedData;
	void IStoreWrapper<T>.SetData(T data)
	{



```
}
this.storedData = data;
T IRetrieveWrapper<T>.GetData()
{
    return this.storedData;
}
}
```

从功能上讲，Wrapper<T> 类与之前相同，只不过你通过不同的接口访问 SetData 和 GetData 方法，如下面的代码示例所示。

```
Wrapper<string> stringWrapper = new Wrapper<string>();
IStoreWrapper<string> storedStringWrapper = stringWrapper;
storedStringWrapper.SetData("Hello");
IRetrieveWrapper<string> retrievedStringWrapper = stringWrapper;
Console.WriteLine("Stored value is {0}",
retrievedStringWrapper.GetData());
```

那么，下面代码示例中的代码合法吗？

```
IRetrieveWrapper<object> retrievedObjectWrapper = stringWrapper;
```

快速回答是“否”，它会像之前一样编译失败。但是，尽管 C# 编译器已认定该语句不类型安全，但做出此假设的理由已不再有效。IRetrieveWrapper<T> 接口仅允许你通过 GetData 方法读取 IRetrieveWrapper<T> 对象中保存的数据，且不提供任何更改数据的方式。在类似这种情况下，当类型参数仅作为泛型接口中方法的返回值出现时，你可以告知编译器某些隐式转换是合法的，且无需强制执行严格的类型安全。你可以在声明类型参数时指定 out 关键字来实现此目的，如下面的代码示例所示。

```
interface IRetrieveWrapper<out T>
{
    T GetData();
}
```

此功能称为协变。只要类型 A 到类型 B 存在有效转换，或类型 A 派生自类型 B，你就可以将 IRetrieveWrapper<A> 对象分配给 IRetrieveWrapper<B> 引用。下面代码示例中的代码现在可以正确编译和运行。

```
// string derives from object, so this is now legal
IRetrieveWrapper<object> retrievedObjectWrapper = stringWrapper;
```

只有当类型参数作为方法的返回类型出现时，才能为类型参数指定 **out** 限定符。如果使用类型参数来指定任何方法参数的类型，则 **out** 限定符是非法的，代码将无法编译。此外，协变仅适用于引用类型。这是因为值类型无法形成继承层次结构。下面代码示例中的代码无法编译，因为 **int** 是值类型。

```
Wrapper<int> intWrapper = new Wrapper<int>();
IStoreWrapper<int> storedIntWrapper = intWrapper; // this is legal
...
// the following statement is not legal - ints are not objects
IRetrieveWrapper<object> retrievedObjectWrapper = intWrapper;
```

问题：能否在用作方法调用中参数的类型参数上使用 **out** 限定符？

## 定义和实现逆变接口

如果类型参数仅用作方法参数类型，则可以在泛型接口的类型参数上指定 **in** 关键字

```
interface ISetWrapper<in T>
{
    void SetData(T item);
}
```

使用逆变，你可以执行以下转换

```
// Wrapper implements ISetWrapper
ISetWrapper<object> objectWrapper = new Wrapper<object>();
// Without contravariance this code would not be legal.
// All strings are objects so a method which accepts an object can also accept a string.
ISetWrapper<string> stringWrapper = objectWrapper;
```

## 关键点

逆变是协变的推论。它使你能够使用泛型接口，只要类型 B 派生自类型 A，就可以通过对类型 A 的引用来引用类型 B 的对象。例如，.NET Framework 的 System.Collections.Generic 命名空间提供了一个名为 IComparer 的接口，如下面的代码示例所示。

```
public interface IComparer<in T>
{
    int Compare(T x, T y);
}
```

实现此接口的类必须定义 Compare 方法，该方法用于比较 T 类型参数指定的类型的两个对象。Compare 方法预期返回一个整数值：如果参数 x 和 y 具有相同的值，则返回零；如果 x 小于 y，则返回负数；如果 x 大于 y，则返回正数。下面的代码示例展示了一个根据哈希代码对对象进行排序的示例。（Object 类实现了 GetHashCode 方法。它返回一个标识对象的整数值。所有引用类型都继承此方法，并可以使用自己的实现对其进行重写。）

```
class ObjectComparer : IComparer<object>
{
    int Comparer<object>.Compare(Object x, Object y)
    {
        int xHash = x.GetHashCode();
        int yHash = y.GetHashCode();

        if (xHash == yHash)
            return 0;

        if (xHash < yHash)
            return -1;

        return 1;
    }
}
```

你可以创建一个 ObjectComparer 对象，并通过 IComparer<Object> 接口调用 Compare 方法来比较两个对象，如下面的代码示例所示。

```
Object x = ...;
Object y = ...;
ObjectComparer objectComparer = new ObjectComparer();
IComparer<object> objectComparator = objectComparer;
int result = objectComparer.Compare(x, y);
```

但是，你也可以通过比较字符串的 IComparer 接口版本来引用同一个对象，如下面的代码示例所示。

```
IComparer<String> stringComparator = objectComparer;
```

起初，此语句似乎违反了 C# 类型安全规则。但是，Compare 方法的目的是根据传入参数之间的比较返回一个值。如果你可以比较对象，那么你当然也应该能够比较字符串，字符串只是对象的专用类型；继承的定义规定字符串应该能够执行对象能执行的任何操作。

这听起来仍有点武断；C# 编译器如何知道你不会在 Compare 方法的代码中执行任何可能在通过基于不同类型的接口调用该方法时失败的类型特定操作？如果你重新查看 IComparer 接口的定义，可以看到类型参数前面有 in 限定符，如下面的代码示例所示。

```
public interface IComparer<in T>
{
    int Compare(T x, T y);
}
```

in 关键字告诉 C# 编译器，你可以将类型 T 作为方法的参数类型传递，也可以传递任何从 T 派生的类型。你不能将 T 用作任何方法的返回类型。此功能使你能够通过基于对象类型的泛型接口或基于从对象类型派生的类型的泛型接口来引用对象。基本上，如果类型 A 公开某些操作、属性或字段，那么，如果类型 B 派生自类型 A，它也必须公开相同的操作（如果已被重写，其行为可能不同）、属性和字段。因此，用类型 B 的对象替换类型 A 的对象应该是安全的。

> **注意：** 协变和逆变在泛型世界中可能看起来像是边缘话题，但它们很有用。例如，`List<T>` 泛型集合类使用 `IComparer<T>` 对象来实现 `Sort` 和 `BinarySearch` 方法。`List<Object>` 可以包含任何类型对象的集合，因此 `Sort` 和 `BinarySearch` 方法需要能够对任何类型的对象进行排序。如果不使用协变和逆变，`Sort` 和 `BinarySearch` 方法将需要包含确定正在排序或搜索的项的实际类型的逻辑，然后实现类型特定的排序或搜索机制。

## 总结协变和逆变

你可以根据本课中的示例，按如下方式总结协变和逆变的概念：

- 协变。如果泛型接口中的方法可以返回字符串，则它们也可以返回对象。（所有字符串都是对象。）
- 逆变。如果泛型接口中的方法可以接受对象参数，则它们也可以接受字符串参数。（如果你可以使用对象执行操作，则你可以使用字符串执行相同的操作，因为所有字符串都是对象。）





**问题:** 如果某个类型同时用于输入和输出，是否可以使用 in 限定符来标记该类型？

## 补充阅读

有关泛型中协变和逆变的更多信息，请参阅 [泛型中的协变和逆变](http://go.microsoft.com/fwlink/?LinkId=192969) 页面。

### 第 4 课
使用泛型方法和委托

- 泛型方法和委托是什么？
- 使用 .NET Framework 包含的泛型委托类型
- 定义泛型方法
- 使用泛型方法
- 演示：定义泛型委托

以类型安全方式使用其他类的泛型类是 .NET Framework 的一项强大功能。但是，您可能还需要开发泛型方法或委托。泛型方法和委托与泛型类类似，编写使用应用程序的开发人员在使用方法或委托时必须指定类型参数。本课介绍 .NET Framework 提供的泛型委托，以及如何在应用程序中使用泛型方法和委托。

### 目标

完成本课后，您将能够：

- 描述泛型方法和委托的用途。
- 使用 .NET Framework 提供的常见泛型委托类型。
- 定义泛型方法。
- 使用泛型方法。

### 泛型方法和委托是什么？

```
void AddToQueue(Report report)
{
    printQueue.Add(report);
}
```

```
void AddToQueue(ReferenceGuide referenceGuide)
{
    printQueue.Add(referenceGuide);
}
```

与其重复编写具有不同参数的方法，不如使用带有类型参数的泛型方法

```
void AddToQueue<DocumentType>(DocumentType document)
{
    printQueue.Add(report);
}
```

```
delegate void PrintDocumentDelegate<DocumentType>(DocumentType document);
```

### 关键点

与泛型类型一样，泛型方法和委托接受类型参数，您可以在方法或委托的参数列表和返回类型中使用该参数。

泛型方法使您能够定义在对对象执行操作的同时保持类型安全的方法。以下代码示例显示一个简单方法，该方法将报告添加到打印队列中。

```
void AddToQueue(Report report){
    printQueue.Add(report);
}
```

您还需要一个方法来将参考指南（另一种文档类型）添加到打印队列。您可以定义以下代码示例中定义的方法。

```
void AddToQueue(ReferenceGuide referenceGuide)
{
    printQueue.Add(referenceGuide);
}
```

虽然这种方法是类型安全的，但会给开发人员增加大量额外工作，并存在引入新错误或潜在重复现有错误的风险。为参数使用带有类型参数的泛型方法可以消除这种重复，同时保持类型安全；您在开发应用程序时为方法定义类型，如果尝试与方法一起使用不兼容的类型，应用程序将无法编译。

以下代码示例显示一个泛型方法，该方法在提供类型安全功能的同时，减少了开发人员的开发工作量，并减少了重复代码及其引入错误的相关风险。

```
void AddToQueue<DocumentType>(DocumentType document)
{
    printQueue.Add(document);
}
```

虽然您可以在希望提供方法实现的地方使用泛型方法，但有时您可能希望基于未知类型定义委托。您可以使用类型参数定义泛型委托，这与在方法声明中使用类型参数类似。

### 问题：何时应使用泛型方法？

### 使用 .NET Framework 包含的泛型委托类型

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_220_0.png)

### 关键点

.NET Framework 包含多个内置泛型委托。在代码中适用的地方，应使用内置委托，而不是定义自定义委托。两个主要的泛型委托是 Action 委托和 Func 委托。

### Action 委托

Action 委托是可用于不返回值的方法调用（实际上，返回类型为 void）的委托。对于没有返回类型的方法，可以使用 Action 委托，而无需声明自定义委托。.NET Framework 包含 Action 委托的多个泛型重载。这些重载使您能够指定传递给委托的参数类型；每个重载都增加了可指定的参数数量。Action 委托具有支持零到 16 个参数的重载（在 .NET Framework 的早期版本中，Action 委托仅支持最多四个参数）。

以下代码示例演示如何使用带有简单 Lambda 表达式的 Action 委托。

```
// Define a delegate by using the generic Action delegate.
Action<string, int> myDelegate = null;

// Add a handler for the delegate by using a lambda expression.
myDelegate += ((param1, param2) =>
{
    Console.WriteLine("{0} : {1}", param1, param2.ToString());
});

// Invoke the delegate.
if (myDelegate != null)
{
    myDelegate("Value", 5);
}
```

### Func 委托

Func 委托与 Action 委托非常相似，但有一个主要区别：Func 委托返回一个值。使用 Func 委托时，必须始终指定返回值的类型，以及任何参数的类型。与 Action 委托一样，Func 委托支持零到 16 个参数。使用 Func 委托时，最后一个类型参数始终是返回值的类型。

以下代码示例演示如何使用带有简单 Lambda 表达式的 Func 委托。

```
// Define a delegate by using the generic Func generic delegate.
Func<string, int, string> myDelegate = null;

// Add a handler for the delegate by using a lambda expression.
myDelegate += ((param1, param2) =>
{
    return String.Format("{0} : {1}", param1, param2.ToString());
});

// Invoke the delegate.
if (myDelegate != null)
{
    string returnedValue;
    returnedValue = myDelegate("Value", 5);
    Console.WriteLine(returnedValue);
}
```

注意：Action 和 Func 委托对输入类型参数使用逆变。对于结果输出类型参数，Func 委托使用协变。Action 和 Func 委托中的变体是 .NET Framework 4 中的新功能。

### 问题：何时可能选择不使用 .NET Framework 提供的泛型委托？

### 定义泛型方法

定义方法并在方法名称后的尖括号中指定类型参数（或多个）

```
ResultType MyMethod<Parameter1Type, ResultType>(Parameter1Type param1)
where ResultType : new()
{
    ResultType result = new ResultType();
    return result;
}
```

指定类型参数的任何约束

在方法参数、返回类型和方法体中使用类型参数

### 关键点

要定义泛型方法，请在指定参数列表之前使用括在尖括号中的类型参数。使用类型参数时，请为方法所需的每个类型参数指定一个标识符。可以在这些标识符代替具体类型，用于方法的参数列表、返回类型以及方法体中需要的任何位置。

可以使用与为泛型类约束可用类型时相同的语法，为类型参数添加约束。

以下代码示例显示一个具有两个类型参数的泛型方法，并对 ResultType 类型参数包含一个约束。

```
ResultType MyMethod<Parameter1Type, ResultType>(Parameter1Type param1)
where ResultType : new()
{
    ResultType result = new ResultType();
    return result;
}
```

### 问题：定义泛型方法时可以使用变体吗？





## 使用泛型方法

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_225_0.png)

## 关键点

使用泛型方法与使用其他方法类似，只不过除了其他参数外，还必须提供类型参数。使用泛型方法时，编译器会检查与该方法一起使用的类型，以确保其类型安全。例如，如果指定使用字符串类型，但向该方法传递一个整数，编译器将返回错误，仿佛你尝试向普通方法传递了错误的参数。

以下代码示例演示如何通过指定类型参数来调用泛型方法。

```
// Generic method.
T PerformUpdate<T>(T input)
{
    T output = // Update parameter.
    return output;
}
...
```

```
// Generic method usage.
string result = PerformUpdate<string>("Test");
int result2 = PerformUpdate<int>(1);
```

当编译使用泛型方法的应用程序时，编译器会为应用程序使用的每种类型参数组合生成泛型方法的版本。

以下代码示例演示编译器如何将前面代码示例中的泛型方法转换为非泛型方法。

```
// Compile time generated methods.
string PerformUpdate(string input)
{
    string output = // Update parameter.
    return output;
}

int PerformUpdate(int input)
{
    int output = // Update parameter.
    return output;
}
```

当编译器编译应用程序时，它会将这些方法的等效项生成为 Microsoft 中间语言 (MSIL)；编译器将泛型方法调用转换为对具体方法的调用。你不能直接调用这些方法。

问题：定义泛型方法时，可以指定多少个类型参数？

## 演示：定义泛型委托

在此演示中，你将看到如何：

- 定义自定义泛型委托
- 创建泛型委托的实例
- 使用 Action 泛型委托类型创建泛型委托的实例
- 调用自定义泛型委托实例和 Action 泛型委托实例

## 关键点

在此演示中，你将看到如何：

- 定义自定义泛型委托。
- 创建泛型委托的实例。
- 使用 Action 泛型委托类型创建泛型委托的实例。
- 调用自定义泛型委托实例和 Action 泛型委托实例。

## 演示步骤

- 1. 启动 Visual Studio。
- 2. 打开 Module 12，Demo3 入门解决方案。
- 3. 打开 Printer.cs 文件，然后查看 Printer 类。

Printer 类是一个泛型类，接受名为 DocumentType 的单个类型参数。该类的目的是表示能够打印特定类型文档的打印机。

- 4. 取消注释定义 DocumentAddingToQueueDelegate 类型的代码。请注意，该委托包含一个类型参数。
- 5. 取消注释定义 DocumentAddingToQueue 事件的代码。请注意，该事件使用你在上一步中定义的泛型委托。
- 6. 取消注释 OnDocumentAddingToQueue 方法。此方法用于引发事件。
- 7. 在 AddDocumentToQueue 方法中，取消注释引发 OnDocumentAddingToQueue 事件并使用响应来确定是否将项添加到打印队列的代码。
- 8. 打开 Program.cs 文件，然后查看 Program 类。
- 9. 取消注释为 OnDocumentAddingToQueue 事件添加处理程序的代码，并取消注释处理程序方法。处理程序方法显示一个消息框，并根据响应返回一个值。
- 10. 运行应用程序。
- 11. 在“参考指南打印”对话框中，单击 OK。
- 12. 在“参考指南打印”对话框中，单击 Cancel。
- 13. 在“参考指南打印”对话框中，单击 OK。
- 14. 当应用程序暂停时，验证只有两个文档已打印，因为你取消了第二个文档。
- 15. 关闭应用程序。
- 16. 打开 Printer.cs 文件。
- 17. 取消注释 DocumentPrintedEventArgs 泛型类，并解释该类如何从 EventArgs 类继承并公开 Document 属性。这将用于一个事件，该事件将通知订阅者文档已打印，并提供打印的文档作为参数。
- 18. 取消注释使用 Action 泛型委托定义 DocumentPrinted 事件的代码。此事件使用 Printer 泛型类的实例和 DocumentPrintedEventArgs 泛型类的实例作为参数。
- 19. 取消注释 **OnDocumentPrinted** 方法。此方法引发 **DocumentPrinted** 事件。
- 20. 在 **PrintDocuments** 方法中，取消注释调用 **OnDocumentPrinted** 方法的代码。每当打印文档时，这将引发 **DocumentPrinted** 事件。
- 21. 打开 Program.cs 文件，然后查看 **Program** 类。
- 22. 取消注释为 **DocumentPrinted** 事件添加处理程序的代码，并取消注释处理程序方法。处理程序方法显示一个消息框。
- 23. 运行应用程序。
- 24. 在 **“参考指南打印”** 对话框中，单击 **OK**。
- 25. 在 **“参考指南打印”** 对话框中，单击 **Cancel**。
- 26. 在 **“参考指南打印”** 对话框中，单击 **OK**。
- 27. 当应用程序暂停时，验证只有两个文档已打印，因为你取消了第二个文档，然后按 ENTER。
- 28. 在 **“报告已打印”** 对话框中，单击 **OK** 三次。
- 29. 当应用程序暂停时，验证只有三个文档已打印。
- 30. 关闭应用程序。
- 31. 关闭 Visual Studio。

**问题：** 定义泛型委托与定义非泛型委托有何不同？

### 实验 B：构建泛型类型

- 练习 1：定义泛型接口
- 练习 2：实现泛型接口
- 练习 3：为 BinaryTree 项目实现测试框架
- 练习 4：实现泛型方法

登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：40 分钟**

## 目标

完成本实验后，你将能够：

- 定义泛型接口。
- 实现泛型接口。
- 开发一个简单应用程序来测试泛型接口。
- 实现泛型方法。

## 简介

在此实验中，你将构建一个泛型集合类型，并编写一个可用于填充此类型实例的泛型方法。

## 实验设置

对于此实验，你将使用可用的虚拟机环境。在开始实验之前，你必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
- 用户名：Student
- 密码：Pa$$w0rd

## 实验场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_232_0.png)

Fabrikam, Inc. 生产的一种设备捕获大量数据，并需要对这些数据进行排序。你被要求设计和构建软件，以存储设备捕获的数据，并尽可能快速地以有序方式呈现数据。该软件必须能够存储支持有效比较的任何类型的数据。

该软件实现了一个有序二叉树，带有将数据插入适当位置的方法，以便在遍历树时，数据以排序顺序呈现。

二叉树是一种递归（自引用）数据结构，可以为空，也可以包含三个元素：一个通常称为节点的数据项，以及两个本身也是二叉树的子树。这两个子树通常称为左子树和右子树，因为它们通常分别位于节点的左侧和右侧。每个左子树或右子树要么为空，要么包含一个节点和其他子树。从理论上讲，整个结构可以无限延续。以下图像显示了一个小型二叉树的结构。





![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_233_0.png)

二叉树非常适合对数据进行排序。如果你从同一类型的无序对象序列开始，可以构建一棵有序二叉树，然后遍历树以按有序序列访问每个节点。以下代码示例显示将项 I 插入有序二叉树 T 的算法。

```
If the tree, T, is empty
Then
Construct a new tree T with the new item I as the node, and empty
left and
right subtrees
Else
Examine the value of the current node, N, of the tree, T
If the value of N is greater than that of the new item, I
Then
If the left subtree of T is empty
Then
Construct a new left subtree of T with the item I as the node,
and
empty left and right subtrees
Else
Insert I into the left subtree of T
End If
Else
If the right subtree of T is empty
Then
Construct a new right subtree of T with the item I as the node,
and
empty left and right subtrees
Else
Insert I into the right subtree of T
End If
End If
End If
```

请注意，此算法是递归的，它会根据项的值与树中当前节点的值的比较结果，调用自身将项插入左子树或右子树。

> 注意：大于表达式的定义取决于项和节点中的数据类型。对于数值数据，大于可以是简单的算术比较；对于文本数据，它可以是字符串比较。但是，其他形式的数据必须提供其自身的值比较方式。在此练习中，你将使用 IComparable 接口的 CompareTo 方法来比较元素。

如果你从空二叉树和无序对象序列开始，可以遍历无序序列，使用此算法将每个对象插入二叉树，从而得到一棵有序树。以下图像显示从一组五个整数构建树的过程步骤。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_235_0.png)

构建有序二叉树后，可以通过依次访问每个节点并打印找到的值，按顺序显示其内容。实现此任务的算法也是递归的，如以下代码示例所示。

```
If the left subtree is not empty
Then
    Display the contents of the left subtree
End If
Display the value of the node
If the right subtree is not empty
Then
    Display the contents of the right subtree
End If
```

以下图像显示显示树的过程步骤。请注意，整数现在按升序显示。

输出：-2

输出：-2, 1

输出：-2, 1, 1

输出：-2, 1, 1, 5

输出：-2, 1, 1, 5, 6

## 练习 1：定义泛型接口

在此练习中，你将为名为 IBinaryTree 的泛型二叉树定义一个接口。该接口将指定以下方法：

- Add。此方法将向树中添加一项。
- Remove。此方法将从树中移除第一个具有指定值的项。
- WalkTree。此方法将按排序顺序显示树的内容。

此练习的主要任务如下：

- 1. 打开 GenericTypes 解决方案。
- 2. 定义泛型 IBinaryTree 接口。

## 任务 1：打开 GenericTypes 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 12\Lab B\Snippets 文件夹导入代码片段。
- 4. 打开 E:\Labfiles\Lab 12\Lab B\Ex1\Starter 文件夹中的 GenericTypes 解决方案。

## 任务 2：定义泛型 IBinaryTree 接口

- 1. 查看任务列表。
- 2. 在任务列表中，找到“TODO - 定义 IBinaryTree 接口”任务，然后双击该任务。该任务位于 IBinaryTree.cs 文件中。
- 3. 在 **BinaryTree** 命名空间中，定义一个名为 **IBinaryTree** 的新泛型公共接口。此接口应采用名为 **TItem** 的单个类型参数。指定类型参数必须实现泛型 **IComparable** 接口。
- 4. 在 **IBinaryTree** 接口中，定义以下公共方法：
  - a. Add 方法，它接受名为 newItem 的 TItem 对象作为参数，且不返回值。
  - b. Remove 方法，它接受名为 itemToRemove 的 TItem 对象作为参数，且不返回值。
  - c. WalkTree 方法，它不接受参数，且不返回值。
- 5. 生成解决方案并更正任何错误。

## 练习 2：实现泛型接口

在此练习中，你将创建一个名为 BinaryTree 的泛型二叉树类型，该类型实现 IBinaryTree 接口。

此练习的主要任务如下：

- 1. 打开 GenericTypes 解决方案。
- 2. 创建 Tree 类。

## 任务 1：打开 GenericTypes 解决方案

**注意：** 仅在无法完成练习 1 时才执行此任务。如果已成功定义 IBinaryTree 接口，请直接继续执行任务 2：创建 Tree 类。

- 打开 E:\Labfiles\Lab 12\Lab B\Ex2\Starter 文件夹中的 GenericTypes 解决方案。

## 任务 2：创建 Tree 类

- 1. 在 BinaryTree 项目中，添加一个名为 Tree 的新类。
- 2. 修改 Tree 类定义。此类应为公共泛型类，采用名为 TItem 的单个类型参数并实现 IBinaryTree 接口。TItem 类型参数必须实现泛型 IComparable 接口。
- 3. 向 Tree 类添加以下自动属性：
  - a. 名为 NodeData 的 TItem 属性。
  - b. 名为 LeftTree 的泛型 Tree<TItem> 属性。
  - c. 名为 RightTree 的泛型 Tree<TItem> 属性。
- 4. 向 Tree 类添加公共构造函数。构造函数应接受名为 nodeValue 的单个 TItem 参数。构造函数应使用 nodeValue 参数初始化 NodeData 成员，然后将 LeftTree 和 RightTree 成员设置为 null。
- 5. 在构造函数之后，定义名为 Add 的方法。此方法应接受 TItem 对象作为参数，但不返回值。
- 6. 在 Add 方法中，添加代码以将 newItem 对象插入树中适当位置，执行以下任务：
  - a. 将 newItem 对象的值与 NodeData 属性的值进行比较。两项均实现 IComparable 接口，因此使用 NodeData 属性的 CompareTo 方法。如果两项值相同，CompareTo 方法返回零；如果 NodeData 属性的值大于 newItem 对象的值，则返回正值；如果 NodeData 属性的值小于 newItem 对象的值，则返回负值。
  - b. 如果 newItem 对象的值小于 NodeData 属性的值，执行以下操作将 newItem 对象插入左子树：
    - i. 如果 LeftTree 属性为 null，则对其进行初始化并将 newItem 对象传递给构造函数。
    - ii. 如果 LeftTree 属性不为 null，则递归调用 LeftTree 属性的 Add 方法，并将 newItem 对象作为参数传递。
  - c. 如果 newItem 对象的值大于或等于 NodeData 属性的值，执行以下操作将 newItem 对象插入右子树：
    - i. 如果 RightTree 属性为 null，则对其进行初始化并将 newItem 对象的值传递给构造函数。
    - ii. 如果 RightTree 属性不为 null，则递归调用 RightTree 属性的 Add 方法，并将 newItem 对象作为参数传递。
- 7. 在 Add 方法之后，添加另一个名为 WalkTree 的公共方法，该方法不接受任何参数且不返回值。
- 8. 在 WalkTree 方法中，添加代码，按顺序访问树中的每个节点并显示每个节点持有的值，执行以下任务：
  - a. 如果 LeftTree 属性的值不为 null，则在 LeftTree 属性上递归调用 WalkTree 方法。
  - b. 使用 Console.WriteLine 语句将 NodeData 属性的值显示到控制台。
  - c. 如果 RightTree 属性的值不为 null，则在 RightTree 属性上递归调用 WalkTree 方法。
- 9. 在 WalkTree 方法之后，添加 Remove 方法以从树中删除值，如以下代码示例所示。无需完全了解此方法的工作原理，因此可以手动键入此代码或使用 Mod12Remove 代码片段。

```
public void Remove(TItem itemToRemove)
{
    // Cannot remove null.
    if (itemToRemove == null)
    {
        return;
    }
```



```
// Check if the item could be in the left tree.
if (this.NodeData.CompareTo(itemToRemove) > 0
    && this.LeftTree != null)
{
    // Check the left tree.
    // Check 2 levels down the tree - cannot remove
    // 'this', only the LeftTree or RightTree properties.
    if (this.LeftTree.NodeData.CompareTo(itemToRemove) == 0)
    {
        // The LeftTree property has no children - set the
        // LeftTree property to null.
        if ((this.LeftTree.LeftTree == null
            && this.LeftTree.RightTree == null))
        {
            this.LeftTree = null;
        }
        else // Remove LeftTree.
        {
            RemoveNodeWithChildren(this.LeftTree);
        }
    }
    else
    {
        // Keep looking - call the Remove method recursively.
        this.LeftTree.Remove(itemToRemove);
    }
}

// Check if the item could be in the right tree.
if (this.NodeData.CompareTo(itemToRemove) < 0
    && this.RightTree != null)
{
    // Check the right tree.
    // Check 2 levels down the tree - cannot remove
    // 'this', only the LeftTree or RightTree properties.
    if (this.RightTree.NodeData.CompareTo(itemToRemove) == 0)
    {
        // The RightTree property has no children - set the
        // RightTree property to null.
        if ((this.RightTree.LeftTree == null
            && this.RightTree.RightTree == null))
        {
            this.RightTree = null;
        }
        else // Remove the RightTree.
        {
            RemoveNodeWithChildren(this.RightTree);
        }
    }
    else
    {
        // Keep looking - call the Remove method recursively.
        this.RightTree.Remove(itemToRemove);
    }
}
// This will only apply at the root node.
if ((this.NodeData.CompareTo(itemToRemove) == 0))
{
    // No children - do nothing, a tree must have at least
    // one node.
    if ((this.LeftTree == null && this.RightTree == null))
    {
        return;
    }
    else // The root node has children.
    {
        RemoveNodeWithChildren(this);
    }
}
```

10. 在 **移除** 方法之后，添加 **移除带子节点的节点** 方法，以从树中移除包含子节点的节点，如以下代码示例所示。此方法由 **移除** 方法调用。同样，您无需了解此代码的工作原理，因此可以手动键入此代码或使用 Mod12RemoveNodeWithChildren 代码片段。

```
private void RemoveNodeWithChildren(Tree<TItem> node)
{
    // Check whether the node has children.
    if ((node.LeftTree == null && node.RightTree == null))
    {
        throw new ArgumentException("Node has no children");
    }
    // The tree node has only one child - replace the
    // tree node with its child node.
    if ((node.LeftTree == null ^ node.RightTree == null))
    {
        if (node.LeftTree == null)
        {
            node.CopyNodeToThis(node.RightTree);
        }
        else
        {
            node.CopyNodeToThis(node.LeftTree);
        }
    }
    else
    // The tree node has two children - replace the tree node's value
    // with its "in order successor" node value and then remove the
    // in order successor node.
    {
        // Find the in order successor - the leftmost descendant of
        // its RightTree node.
        Tree<TItem> successor = GetLeftMostDescendant(node.RightTree);

        // Copy the node value from the in order successor.
        node.NodeData = successor.NodeData;

        // Remove the in order successor node.
        if (node.RightTree.RightTree == null &&
            node.RightTree.LeftTree == null)
        {
            node.RightTree = null; // The successor node had no
                                   // children.
        }
        else
        {
            node.RightTree.Remove(successor.NodeData);
        }
    }
}
```

11. 在 RemoveNodeWithChildren 方法之后，添加 CopyNodeToThis 方法，如以下代码示例所示。RemoveNodeWithChildren 方法调用此方法以将另一个节点的属性值复制到当前节点。您可以手动键入此代码或使用 Mod12CopyNodeToThis 代码片段。

```
private void CopyNodeToThis(Tree<TItem> node)
{
    this.NodeData = node.NodeData;
    this.LeftTree = node.LeftTree;
    this.RightTree = node.RightTree;
}
```

12. 在 CopyNodeToThis 方法之后，添加 GetLeftMostDescendant 方法，如以下代码示例所示。RemoveNodeWithChildren 方法也调用此方法以检索树节点的最左侧后代节点。您可以手动键入此代码或使用 Mod12GetLeftMostDescendant 代码片段。

```
private Tree<TItem> GetLeftMostDescendant(Tree<TItem> node)
{
    while (node.LeftTree != null)
    {
        node = node.LeftTree;
    }
    return node;
}
```

13. 生成解决方案并更正任何错误。

## 练习 3：为 BinaryTree 项目实现测试框架

在本练习中，您将修改测试框架以使用 BinaryTree 项目。

本练习的主要任务如下：

- 1. 打开 GenericTypes 解决方案。
- 2. 导入 TestHarness 项目。
- 3. 完成测试框架。
- 4. 测试 BinaryTree 项目。

### 任务 1：打开 GenericTypes 解决方案

注意：仅在您无法完成练习 2 时才执行此任务。如果您已成功定义 IBinaryTree 接口并生成 Tree 类，请直接转到任务 3：完成测试框架。

- 在 E:\Labfiles\Lab 12\Lab B\Ex3\Starter 文件夹中打开 GenericTypes 解决方案。

### 任务 2：导入 TestHarness 项目

注意：仅在您成功完成练习 2 时才执行此任务。

- 1. 将 E:\Labfiles\Lab 12\Lab B\Ex3\Starter\TestHarness 文件夹中的 TestHarness 项目导入到 GenericTypes 解决方案中。
- 2. 在 TestHarness 项目中，更新对 BinaryTree 项目的引用。
- 3. 将 TestHarness 项目设置为启动项目。

### 任务 3：完成测试框架

- 1. 打开 Program.cs 文件。

- 2. 在 Main 方法中，添加代码以使用 int 作为类型参数实例化名为 tree 的新 IBinaryTree 对象。向构造函数传递值 5。此代码创建一个新的整数二叉树，并添加一个包含值 5 的初始节点。

- 3. 向 Main 方法添加代码，以按以下顺序将以下值添加到树中：
    - a. 1
    - b. 4
    - c. 7
    - d. 3
    - e. 4

- 4. 向 Main 方法添加代码以执行以下操作：
    - a. 向控制台打印消息 "Current Tree: "，然后在 tree 对象上调用 WalkTree 方法。
    - b. 向控制台打印消息 "Add 15"，然后将值 15 添加到树中。
    - c. 向控制台打印消息 "Current Tree: "，然后在 tree 对象上调用 WalkTree 方法。
    - d. 向控制台打印消息 "Remove 5"，然后从树中移除值 5。
    - e. 向控制台打印消息 "Current Tree: "，然后在 tree 对象上调用 WalkTree 方法。
    - f. 在方法末尾暂停，直到按下 ENTER 键。

- 5. 生成解决方案并更正任何错误。

### 任务 4：测试 BinaryTree 项目

- 1. 运行应用程序。

- 2. 验证控制台窗口中的输出类似于以下代码示例。请注意，二叉树中的数据已排序，并以升序显示。

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 3. 按 ENTER 键关闭控制台窗口，然后返回到 Visual Studio。

## 练习 4：实现泛型方法

在本练习中，您将定义一个名为 BuildTree 的泛型方法，用于创建泛型二叉树的实例。该方法将接受一个由类型参数指定的类型的 params 数组，并使用此数组中的数据构建二叉树。二叉树将从该方法返回。

本练习的主要任务如下：

- 1. 打开 GenericTypes 解决方案。
- 2. 创建 BuildTree 方法。
- 3. 修改测试框架以使用 **构建树** 方法。

### 任务 1：打开 GenericTypes 解决方案

- 在 E:\Labfiles\Lab 12\Lab B\Ex4\Starter 文件夹中打开 GenericTypes 解决方案。

> **注意：** Ex4 文件夹中的 GenericTypes 解决方案在功能上与您在练习 3 中完成的代码相同。但是，它包含一个更新的任务列表和一个新的测试项目，以使您能够完成本练习。

### 任务 2：创建 BuildTree 方法

- 1. 审查任务列表。

- 2. 在任务列表中，找到“TODO - 添加 BuildTree 泛型方法”任务，然后双击此任务。此任务位于 Tree 类的末尾。

- 3. 删除“TODO - 添加 BuildTree 泛型方法”注释，然后向 Tree 类添加一个名为 BuildTree 的公共静态泛型方法。该方法的类型参数应称为 TItem，且方法应返回一个泛型 Tree<TItem> 对象。TItem 类型参数必须表示实现泛型 IComparable 接口的类型。该方法应接受两个参数：一个名为 nodeValue 的 TItem 对象和一个名为 values 的 TItem 对象的 params 数组。

- 4. 在 BuildTree 方法中，添加代码以构建一个使用作为参数传入的数据的新 Tree 对象，执行以下操作：
    - a. 定义一个使用 TItem 类型参数的名为 tree 的新 Tree 对象，并使用 nodeValue 参数初始化新 Tree 对象。
    - b. 遍历 values 数组，并将数组中的每个值添加到 tree 对象中。
    - c. 在方法末尾返回 tree 对象。





## 任务 3：修改测试 harness 以使用 BuildTree 方法

- 1. 在任务列表中，找到 TODO - 修改测试 harness 以使用 BuildTree 方法 任务，然后双击此任务。

此任务位于 TestHarness 项目的 Program.cs 类文件的 Main 方法中。

- 2. 在 Main 方法中，删除实例化树对象并将前五个值添加到树中的现有代码。用调用 BuildTree 方法的语句替换此代码，以基于整数类型创建名为 tree 的新 Tree 对象，并包含以下整数值：

- a. 1
- b. 4
- c. 7
- d. 3
- e. 4
- f. 5

- 3. 生成解决方案并更正任何错误。
- 4. 运行应用程序。
- 5. 验证控制台窗口中的输出类似于以下代码示例。

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 6. 按 ENTER 关闭控制台窗口。
- 7. 关闭 Visual Studio。

## 实验回顾

### 回顾问题

- 在实验中，你定义了带有类型参数的泛型接口。你如何约束可以与实现此接口的类一起使用的类型？

- 在实验中，你为 **Tree** 类的类型参数使用了名称 **TItem**，为类中的静态泛型方法使用了名称 **TreeItem**。为什么在两种情况下不使用相同的名称？

### 回顾问题

- 1. 在实验中，你定义了带有类型参数的泛型接口。你如何约束可以与实现此接口的类一起使用的类型？

- 2. 在实验中，你为 **Tree** 类的类型参数使用了名称 **TItem**，为类中的静态泛型方法使用了名称 **TreeItem**。为什么在两种情况下不使用相同的名称？

### 模块回顾和要点

- 回顾问题
- 最佳实践

### 回顾问题

- 1. 使用集合类而不是数组的主要优点是什么？
- 2. 泛型集合类与非泛型集合类有何不同？
- 3. 在什么情况下会使用泛型类型而不是非泛型类型？

### 与集合相关的最佳实践

根据您自己的工作情况，补充或修改以下最佳实践：

- 在事先不知道集合大小的情况下，使用集合而不是数组。
- 对于大型键值对集合，使用 Hashtable 对象，但避免在较小的集合中使用它们。

### 与泛型类型相关的最佳实践

根据您自己的工作情况，补充或修改以下最佳实践：

- 在可能的情况下使用泛型类型以提高类型安全。
- 对泛型类型使用约束，以控制与泛型类一起使用的类型。

### 与泛型方法和委托相关的最佳实践

根据您自己的工作情况，补充或修改以下最佳实践：

- 在可能的情况下使用 **Action** 和 **Func** 泛型委托，而不是自定义委托。

### 与变体接口相关的最佳实践

根据您自己的工作情况，补充或修改以下最佳实践：

- 在可能的情况下使用 *in* 和 *out* 关键字来指定协变和逆变类型参数。这样，可以使泛型接口尽可能灵活。

## 模块 13

## 生成和枚举自定义集合类

- 内容：
- 课程 1：实现自定义集合类 13-3
- 课程 2：向自定义集合类添加枚举数 13-21
- 实验：生成和枚举自定义集合类 13-37

### 模块概述

- 实现自定义集合类
- 向自定义集合类添加枚举数

开发应用程序时，您通常需要存储对象集合。在许多情况下，可以使用 Microsoft® .NET Framework 包含的集合类；但是，有时这些集合类不提供所需的功能。例如，您可能需要基于自定义排序算法以排序顺序存储对象。

本模块介绍自定义集合类。它还说明如何开发支持 C# 提供的语言构造（例如枚举和集合初始化）的集合类。

### 目标

完成本模块后，您将能够：

- 实现自定义集合类。
- 在自定义集合类中定义枚举数。

### 课程 1
实现自定义集合类

- 什么是自定义集合类？
- .NET Framework 中的泛型集合接口
- 实现简单的自定义集合类
- 实现字典集合类

.NET Framework 提供了一系列集合类，可让您使用各种语义来存储和检索数据。例如，Queue 类可让您以先进先出 (FIFO) 方式存储和检索数据，而 Stack 类实现后进先出 (LIFO) 机制。其他集合类（例如 Hashtable 类）可让您以字典形式使用键来存储数据并访问它。如果 .NET Framework 类库提供的集合类均不满足应用程序的特定要求，则可以实现自己的自定义集合类。

C# 语言提供了几个旨在与集合一起使用的功能。开发自定义集合类时，必须确保实现支持这些功能所需的功能。例如，可能需要确保可以将集合初始化器与集合一起使用，并且可以遍历集合中的项。本课介绍自定义集合类。它还介绍 .NET Framework 包含的接口，可以实现这些接口以提供此支持。

### 目标

完成本课后，您将能够：

- 描述自定义集合类的用途。
- 描述 .NET Framework 提供的泛型接口，自定义集合类应实现这些接口。
- 实现简单的集合类。
- 实现字典集合类。

### 什么是自定义集合类？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_256_0.png)

### 关键点

自定义集合类是一个类，可让您存储和检索对象集合，并实现 .NET Framework 定义的各种接口。通过实现 .NET Framework 定义的接口，自定义集合类可以为语言构造提供支持。例如，若要将集合类与 foreach 构造一起使用，集合类必须提供枚举数。IEnumerable 接口定义 GetEnumerator 方法，应实现此接口。此外，枚举数必须提供 IEnumerator 接口定义的方法，应用程序可以使用这些方法以有序方式遍历集合中的项。

如果必须支持语言集成查询 (LINQ) 查询，则应实现 ICollection 接口。此接口通过方法扩展 IEnumerable 接口，可将集合转换为可查询对象。

注意：LINQ 在后续模块中将更详细地介绍。

根据要在自定义集合类中提供的功能，还可以实现其他接口。例如，如果必须通过索引访问集合中的元素，则应实现 IList 接口。

.NET Framework 包含集合接口的泛型版本和非泛型版本。根据要求，可以选择开发泛型或非泛型自定义集合类。非泛型自定义集合类通常设计为用于特定类型，这可能限制其在其他应用程序中的使用；或者可以将其设计为存储和检索 System.Object 项，这可能会影响性能和类型安全。除非有特定原因实现非泛型集合类，否则通常应使用泛型集合类。

问题：在什么情况下会开发自定义集合类？





## .NET Framework 中的泛型集合接口

ICollection<T> : IEnumerable<T>
方法:
- Add
- Clear
- Contains
- CopyTo
- Remove
属性:
- Count
- IsReadOnly

IList<T> : ICollection<T>
方法:
- IndexOf
- Insert
- RemoveAt
属性:
- Item

IDictionary<TKey, TValue> : ICollection<KeyValuePair<TKey, TValue>>
方法:
- Add
- ContainsKey
- GetEnumerator
- Remove
- TryGetValue
属性:
- Item
- Keys
- Values

## 关键点

.NET Framework 包含多个接口，在开发自定义集合类时应实现这些接口。.NET Framework 为这些接口提供了泛型和非泛型两种版本。.NET Framework 提供的主要接口如下：

- ICollection<T> 接口。
- IEnumerable<T> 接口。
- IList<T> 接口。
- IDictionary<TKey, TValue> 接口。

## ICollection<T> 和 IEnumerable<T> 接口

ICollection<T> 接口是所有泛型集合类的基接口。在开发的每个集合类中都应实现 ICollection<T> 接口。ICollection<T> 接口继承自 IEnumerable<T> 接口（将在下一课中介绍）；实现 ICollection<T> 接口时，还必须实现 IEnumerable<T> 接口。ICollection<T> 接口定义了以下方法：

- Add。此方法应向集合添加新项。如果需要对类型使用集合初始化器，则必须公开公共 Add 方法。

注意：要支持集合初始化器，你的类型还必须实现 IEnumerable 接口。IEnumerable 接口将在下一课中介绍。

- Clear。此方法应从集合中移除所有项。

- Contains。此方法应返回一个值，以指示特定项是否存在于集合中。

- CopyTo。此方法将集合复制到指定数组。

- Remove。此方法从集合中移除单个项。

此外，ICollection<T> 接口还定义了以下属性：

- Count。此属性指示集合中有多少项。

- IsReadOnly。此属性指示集合是否为只读。

## IList<T> 接口

IList<T> 接口是通过使用索引访问元素的线性集合的基接口。IList<T> 接口继承自 ICollection<T> 接口。IList<T> 接口定义了以下方法：

- IndexOf。此方法返回特定值在集合中首次出现的索引。

- Insert。此方法在集合的指定索引处插入新项。

- RemoveAt。此方法从集合的指定索引处移除单个项。

此外，IList<T> 接口还定义了 Item 属性。此属性是一个索引器，使你能够获取或设置集合中指定索引处的值。

## IDictionary<TKey, TValue> 接口

IDictionary<TKey, TValue> 接口是基于字典的集合的基接口。基于字典的集合存储键值对组合；向字典集合添加项时，必须指定键和值。键在集合中必须唯一。要从字典集合检索项，需指定要使用的键。IDictionary<TKey, TValue> 接口继承自 ICollection<T> 接口。但是，请记住，ICollection<T> 接口采用单个类型参数，而 IDictionary<TKey, TValue> 接口采用两个类型参数。.NET Framework 提供 KeyValuePair<TKey, TValue> 泛型类型来帮助解决此不匹配问题。开发泛型集合类时，集合中的每个项都可以表示为 KeyValuePair<TKey, TValue> 对象。在字典类中实现 ICollection<T> 接口时，使用此类型作为类型参数。

IDictionary<TKey, TValue> 接口定义了以下方法：

- Add。此重载方法使用指定的键和值向集合添加新项。
- ContainsKey。此方法返回布尔值，以指示集合是否包含具有特定键的项。
- GetEnumerator。此重载方法返回 KeyValuePair<TKey, TValue> 对象的枚举器。下一课将详细讨论如何实现枚举器。
- Remove。此重载方法从集合中移除具有指定键的项。
- TryGetValue。此方法返回布尔值，以指示方法是否成功。如果方法成功，它会将输出参数的值设置为与指定键关联的值。

此外，IDictionary<TKey, TValue> 接口还定义了以下属性：

- Item。此属性是一个索引器，使你能够根据指定的键获取或设置集合中的值。
- Keys。此属性返回集合中的键集合，该集合通过 ICollection<T> 接口引用。
- Values。此属性返回集合中的值集合，该集合通过 ICollection<T> 接口引用。

**问题：** 开发自定义集合类时，必须始终实现哪个接口？

## 补充阅读

有关 ICollection<T> 接口的详细信息，请参阅 ICollection(OfT) 接口页面：http://go.microsoft.com/fwlink/?LinkId=192970。

有关 IList<T> 接口的详细信息，请参阅 IList(OfT) 接口页面：http://go.microsoft.com/fwlink/?LinkId=192971。

有关 IDictionary<TKey, TValue> 接口的详细信息，请参阅 IDictionary(OfTKey, TValue) 接口页面：http://go.microsoft.com/fwlink/?LinkId=192972。

## 实现简单的自定义集合类

```
class DoubleEndedQueue<T> :
ICollection<T>, IList<T>
{
  private List<T> items;
  // Type specific methods.
  public void DoubleEndedQueue() (...)
  public EnqueueItemAtStart() (...)
  public DequeueItemFromStart() (...)
  public EnqueueItemAtEnd() (...)
  public DequeueItemFromEnd() (...)
  // Interface methods.
  public void Add(T item) (...)
  public void Clear() (...)
  public bool Contains(T item) (...)
  public void CopyTo(T[] array,
    int arrayIndex) (...)
  public int Count
  { get {...} }
  public bool IsReadOnly
  { get {...} }
  public bool Remove(T item) (...)
  public IEnumerator<T>
    GetEnumerator() (...)
  IEnumerator
    IEnumerable.GetEnumerator() (...)
  public int IndexOf(T item) (...)
  public void Insert
    (int index, T item) (...)
  public void RemoveAt(int index)
  {...}
  public T this[int index]
  {
    get {...}
    set {...}
  }
}
```

## 关键点

简单的集合类存储单个值，而不是键值对。要实现简单的自定义集合类，需定义一个泛型类，该类应实现适当的结构来存储项。在某些场景中，可以在类型内使用 .NET Framework 包含的集合类型；在其他场景中，可以定义自定义类型来存储添加到集合中的项。必须在类型中实现 ICollection<T> 接口。如果构建线性集合，还应实现 IList<T> 接口。

以下代码示例展示了一个实现双端队列的简单集合类。它提供方法，使你能够从任一端入队和出队项。它在内部使用 List<T> 对象来存储集合中的项。

```c#
class DoubleEndedQueue<T> : ICollection<T>, IList<T>
{
  // Define a List<T> object to store items that are added
  // to the collection.
  private List<T> items;
  // Add a constructor to the class.
public DoubleEndedQueue()
{
    items = new List<T>();
}

// Methods for enqueuing and dequeuing items.
public void EnqueueItemAtStart(T item)
{
    // The implementation details are not shown.
    ...
}

public T DequeueItemFromStart()
{
    // The implementation details are not shown.
    ...
}

public void EnqueueItemAtEnd(T item)
{
    // The implementation details are not shown.
    ...
}

public T DequeueItemFromEnd()
{
    // The implementation details are not shown.
    ...
}

#region ICollection<T> Members

// Define an Add method that adds an item to the collection.
public void Add(T item)
{
    items.Add(item);
}

// Define a Clear method that removes all items from
// the collection.
public void Clear()
{
    items.Clear();
}

// Define a Contains method that returns a bool object
// according to whether the collection contains a particular item.
public bool Contains(T item)
{
```




```csharp
return items.Contains(item);
}
// Define a CopyTo method that copies the entire contents of the
// collection to an array. The array is provided as a parameter,
// and the first item from the collection should be stored in the
// index that is passed as a parameter to the method.
public void CopyTo(T[] array, int arrayIndex)
{
    items.CopyTo(array, arrayIndex);
}
// Define a read-only Count property that returns the number of
// items in the collection.
public int Count
{
    get { return items.Count; }
}
// Define a read-only IsReadOnly property that returns whether
// the collection is read-only.
public bool IsReadOnly
{
    get { return false; }
}
// Define a Remove method that removes the specified item from
// the collection and returns a bool object to indicate whether
// the item was removed successfully.
public bool Remove(T item)
{
    return items.Remove(item);
}
#endregion
#region IEnumerable<T> Members
// Define a GetEnumerator method, which returns an IEnumerator<T>
// object.
public IEnumerator<T> GetEnumerator()
{
    // This is not implemented. Enumerators are covered in the
    // next lesson.
    throw new NotImplementedException();
}
#endregion

#region IEnumerable Members

// Add an IEnumerable.GetEnumerator method. This is a nongeneric
// version of the GetEnumerator method.
IEnumerator IEnumerable.GetEnumerator()
{
    // Always return the result of calling the GetEnumerator
    // method.
    return GetEnumerator();
}
#endregion

#region IList<T> Members

// Add an IndexOf method that returns the index of the first
// occurrence of an item in the collection.
public int IndexOf(T item)
{
    return items.IndexOf(item);
}

// Add an Insert method that adds an item to the collection at a
// specified index.
public void Insert(int index, T item)
{
    items.Insert(index, item);
}

// Add a RemoveAt method that removes an item from the collection
// at the specified index.
public void RemoveAt(int index)
{
    items.RemoveAt(index);
}

// Add an indexer that enables read/write access to items in the
// collection, based on the specified index.
public T this[int index]
{
    get
    {
        return items[index];
    }
    set
    {
        items[index] = value;
    }
}
#endregion
}
```

问题：你开发一个应用程序，该程序以自定义格式将数据存储在文件中。文件结构是预定义的，并使用一种类似于但不完全相同于 XML 的结构。存储在文件中的数据按指定顺序存储，应用程序需要同时读取和写入文件。你如何使用自定义集合类来更轻松地在应用程序中使用数据文件？

## 实现字典集合类

```csharp
class IntelligentDictionary<TKey, TValue>
: IDictionary<TKey, TValue>
{
public IntelligentDictionary() (...)
public TKey AddItem(TKey key, TValue value) (...)
public void Add(TKey key, TValue value) (...)
public bool ContainsKey(TKey key) (...)
public ICollection<TKey> Keys
{
get {...}
}
public bool Remove(TKey key) (...)
public bool TryGetValue(TKey key, out TValue value) (...)
public ICollection<TValue> Values
{
get {...}
}
public TValue this[TKey key]
{
get {...}
set {...}
}

public void Add(KeyValuePair<TKey, TValue> item) (...)
public void Clear() (...)
public bool Contains(KeyValuePair<TKey, TValue> item) (...)
public void CopyTo(KeyValuePair<TKey, TValue>[] array, int arrayIndex) (...)
public int Count { get {...} }
public bool IsReadOnly { get {...} }
public bool Remove(KeyValuePair<TKey, TValue> item) (...)
public IEnumerator<KeyValuePair<TKey, TValue>> GetEnumerator() (...)
IEnumerator IEnumerable.GetEnumerator() (...)
}
```

### 关键点

实现字典集合类的方式与实现简单集合类几乎相同——区别在于，你应实现 IDictionary<TKey, TValue> 接口，而不是 IList<T> 接口。IDictionary<TKey, TValue> 接口继承自 ICollection<T> 接口，因此你还必须实现该接口。

以下代码示例展示了一个字典集合类，该类使用 Dictionary 对象作为内部数据存储。普通的 Dictionary 集合要求添加到集合中的项具有唯一的键值，如果检测到重复键，IDictionary 接口的 Add 方法会引发 ArgumentException 异常。以下代码示例中的 IntelligentDictionary 集合类实现了一个名为 AddItem 的附加方法。该方法采用与 IDictionary 接口的 Add 方法相同的参数，但如果检测到重复键，它会生成一个新的随机键并重试。所使用的键将作为返回值传回。

```csharp
class IntelligentDictionary<TKey, TValue> : IDictionary<TKey, TValue>
{
    // Define a Dictionary<TKey, TValue> object, or some other
    // data store to store items that are added to the collection.
    Dictionary<TKey, TValue> items;

    // Define a constructor for the class.
    public IntelligentDictionary()
    {
        items = new Dictionary<TKey, TValue>();
    }

    // Add a key/value pair to the dictionary.
    // Detect a key clash, and generate a new random key if necessary.
    // Return the key that is used.
    public TKey AddItem(TKey key, TValue value)
    {
        // The implementation details are not shown.
        ...
    }

    #region IDictionary<TKey,TValue> Members
    // Define an Add method that adds a new item with the specified
    // key and value to the collection.
    public void Add(TKey key, TValue value)
    {
        items.Add(key, value);
    }

    // Define a ContainsKey method that returns a bool object
    // if the collection contains a particular key.
    public bool ContainsKey(TKey key)
    {
        return items.ContainsKey(key);
    }

    // Define a Keys property that returns a collection of keys
    // that are stored in the collection.
    public ICollection<TKey> Keys
    {
        get { return items.Keys; }
    }

    // Define a Remove method that removes an item with the specified
    // key from the collection and returns a bool value that indicates
    // whether the method succeeded.
    public bool Remove(TKey key)
    {
        return items.Remove(key);
    }

    // Define a TryGetValue method that returns a bool value to
    // indicate whether the method was successful, and if it was, sets
    // the value of the output parameter to the value that corresponds
    // to the specified key.
    public bool TryGetValue(TKey key, out TValue value)
    {
        return items.TryGetValue(key, out value);
    }

    // Define a Values property that returns an ICollection object
    // of the values that are stored in the collection.
    public ICollection<TValue> Values
    {
        get { return items.Values; }
    }

    // Define an indexer that reads/writes the value for an item in
    // the collection, based on the key specified.
    public TValue this[TKey key]
    {
        get
        {
            return items[key];
        }
        set
        {
            items[key] = value;
        }
    }

    #endregion

    #region ICollection<KeyValuePair<TKey,TValue>> Members

    // Define an overload of the Add method to implement the
    // ICollection<T> interface. Use the KeyValuePair<TKey, TValue>
    // generic type as the type parameter.
    public void Add(KeyValuePair<TKey, TValue> item)
    {
        // Call the Add method that was already defined by using the
        // properties of the item parameter as the parameters for the
        // Add method.
        Add(item.Key, item.Value);
    }

    // Define a Clear method that removes all of the items from the
    // collection.
    public void Clear()
    {
        items.Clear();
    }

    // Define an overload of the Contains method to implement the
    // ICollection<T> interface. Use the KeyValuePair<TKey, TValue>
    // generic type as the type parameter.
    public bool Contains(KeyValuePair<TKey, TValue> item)
    {
        return ((ICollection<KeyValuePair<TKey, TValue>>)items).Contains(item);
    }

    // Define a CopyTo method that copies the items in the
    // collection to an array that is passed as a parameter. The array
    // has one dimension and stores instances of the
    // KeyValuePair<TKey, TValue> type, not instances of the TKey or
    // TValue types.
    public void CopyTo(KeyValuePair<TKey, TValue>[] array,
        int arrayIndex)
    {
        ((ICollection<KeyValuePair<TKey, TValue>>)items).CopyTo
            (array, arrayIndex);
    }

    // Define a Count property that returns the number of items
    // in the collection.
    public int Count
    {
        get { return items.Count; }
    }

    // Define an IsReadOnly property that returns a bool value
    // to indicate whether the collection is read-only.
    public bool IsReadOnly
    {
        get { return false; }
    }

    // Add a Remove method that removes an item from the collection,
    // based on the KeyValuePair<TKey, TValue> object that is
    // passed as a parameter.
    public bool Remove(KeyValuePair<TKey, TValue> item)
    {
        return items.Remove(item.Key);
    }

    #endregion
}
```



#region IEnumerable<KeyValuePair<TKey, TValue>> Members

// Define a GetEnumerator method that returns an
// IEnumerator<KeyValuePair<TKey, TValue>> object.
public IEnumerator<KeyValuePair<TKey, TValue>> GetEnumerator()
{
    // Enumerators are discussed in the next lesson.
    throw new NotImplementedException();
}

#endregion

#region IEnumerable Members

// Add a IEnumerable.GetEnumerator method to implement the
// nongeneric IEnumerable interface.
IEnumerator IEnumerable.GetEnumerator()
{
    // This should always return the result of calling the generic
    // GetEnumerator method.
    return GetEnumerator();
}

#endregion
}
```

Question: 你开发一个字典集合类并实现 *IDictionary<TKey, TValue>* 接口。必须使用底层 *Dictionary<TKey, TValue>* 类作为内部数据存储。当你实现接口要求的 *CopyTo* 方法时，你会发现泛型字典类不公开公共 *CopyTo* 方法。泛型字典类显式实现了接口定义的 *CopyTo* 方法。显式实现接口可避免在使用 *Dictionary<TKey, TValue>* 类型引用集合时公开 *CopyTo* 方法。在你开发的集合中，什么时候可能会使用这种方法？

### 第 2 课

- 枚举器是什么？
- IEnumerable<T> 接口是什么？
- IEnumerator<T> 接口是什么？
- 手动实现枚举器
- 使用迭代器实现枚举器

C# 提供 foreach 语句，使你能够遍历集合的内容。foreach 语句为集合生成一个枚举器对象，该对象提供从集合中依次获取每个项的方法。当你定义自定义集合类时，必须提供一个 foreach 语句可用于生成此枚举器的机制。

本课将向你介绍枚举器，并说明如何在自定义集合类中实现枚举器。

### 目标

- 说明枚举器的用途。
- 描述 IEnumerable<T> 接口。
- 描述 IEnumerator<T> 接口。
- 手动实现枚举器。
- 使用迭代器实现枚举器。

### 枚举器是什么？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_274_0.png)

### 关键点

枚举器是一种类型，它提供一个方法，以集合适合的顺序返回集合中的每个项。对于某些集合，顺序并不重要。例如，对于列表类，列表中添加项的顺序决定了顺序。在其他集合类中，顺序更为重要。例如，在 SortedList 类中，项是根据添加到集合时指定的键以升序返回的。

你可以将枚举器视为集合中项的指针。实例化枚举器时，可以将其初始化为引用集合中的第一个项。你可以通过此引用检索集合中找到的值，然后可以将指针移动到按顺序引用下一个项。

在应用程序中使用 foreach 语句时，foreach 语句使用你的类生成的枚举器从集合中检索每个项。你可以实现枚举器，以最适合你的集合类的顺序从集合类中返回项。

枚举器以单向方式提供对集合的只读访问。你可能希望使应用程序能够以多种顺序遍历集合类中的项。例如，你可能希望支持正向和反向迭代。你可以在集合类中实现多个枚举器。当应用程序使用 foreach 语句使用集合类时，它会自动使用你的类的默认枚举器，默认枚举器按惯例执行正向迭代。但是，你也可以手动调用命名枚举器，以使你的应用程序能够以不同的顺序遍历集合。

问题：枚举器对集合中的项提供只读访问。为什么允许通过枚举器访问的项进行写入访问是不合适的？

### IEnumerable<T> 接口是什么？

IEnumerable<T> 接口用于支持枚举的集合类。

IEnumerable<T> 接口定义 GetEnumerator 方法。

IEnumerable<T> 接口继承自同样定义 GetEnumerator 方法的 IEnumerable 接口。

```
class CustomCollectionClass<T> : IEnumerable<T>
{
    public IEnumerator<T>
    GetEnumerator()
    { // Implementation not shown.
    }
    IEnumerator IEnumerable.GetEnumerator()
    { throw new NotImplementedException(); }
    // Additional NotImplementedException return
    // instances of the IEnumerable<T>
    // interface.
    public IEnumerable<T> Backwards()
    { // Implementation not shown.
    }
    ...
}
```

### 关键点

支持枚举的集合类必须实现 IEnumerable<T> 接口。IEnumerable<T> 接口定义一个名为 GetEnumerator 的单一方法。GetEnumerator 方法返回一个 IEnumerator<T> 对象，该对象提供 foreach 语句所需的逻辑。

实现 IEnumerable<T> 接口时，GetEnumerator 方法应公开集合的默认枚举器。你可以在类型中定义其他枚举器；但是，必须在集合类中提供其他方法或属性，以使使用应用程序能够访问这些其他枚举器。

IEnumerable<T> 接口继承自 IEnumerable 接口。IEnumerable 接口是 IEnumerable<T> 接口的非泛型版本，具有其自身的非泛型 GetEnumerator 方法。此接口和此方法提供用于与不使用泛型的旧应用程序的向后兼容性。但是，如果不需要提供这种程度的支持，常见做法是在 **IEnumerable** 接口的 GetEnumerator 方法中引发 NotImplementedException 异常，以确保应用程序使用 **GetEnumerator** 方法的泛型、类型安全版本。

除了从类型公开枚举器之外，如果类型必须支持集合初始化器，还必须实现 **IEnumerable** 接口。要支持集合初始化器，必须实现 **IEnumerable** 接口并在类型中定义 Add 方法。

以下代码示例显示了在集合类中实现 **IEnumerable<T>** 接口。集合类还实现了名为 **Backwards** 的方法，该方法生成可用于以反向顺序遍历集合的枚举器。请注意，要实现其他枚举器，需返回 **IEnumerable<T>** 对象。该对象可以引用与集合相同的数据，但必须实现 **GetEnumerator** 方法以生成按适当顺序返回数据的枚举器。

```csharp
class CustomCollectionClass<T> : IEnumerable<T>
{
    public IEnumerable<T> Backwards()
    {
        // The implementation details are not shown.
        ...
    }

    #region IEnumerable<T> Members
    public IEnumerator<T> GetEnumerator()
    {
        // The implementation details are not shown.
        ...
    }

    #endregion

    #region IEnumerable Members
    IEnumerator IEnumerable.GetEnumerator()
    {
        throw new NotImplementedException();
    }
    #endregion

    ...
}
```

以下代码示例演示了如何使用默认枚举器和 Backwards 枚举器。

```
// The CustomCollectionClass class implements the IEnumerable<T>
// interface.
// The CustomCollectionClass class also exposes a Backwards method.
// The Backwards method returns an IEnumerable<T> instance.
CustomCollectionClass<int> intCollection = new
CustomCollectionClass<int>();
intCollection.Add(3);
intCollection.Add(5);
intCollection.Add(8);
intCollection.Add(2);
intCollection.Add(9);
intCollection.Add(1);
intCollection.Add(0);

// This foreach statement uses the default enumerator.
foreach (int temp in intCollection)
{
    ...
}

foreach (int temp in intCollection.Backwards())
{
    ...
}
```

问题：foreach 语句如何使用 IEnumerable<T> 接口？

### 其他阅读

有关 IEnumerable<T> 接口的详细信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=192973 上的 IEnumerable(Of T) 接口页面。





## IEnumerable<T> 接口是什么？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_279_0.png)

### 关键点

IEnumerable<T> 接口的 GetEnumerator 方法返回的枚举器对象必须实现 IEnumerable<T> 接口。此接口定义以下成员：

- bool MoveNext();
- T Current { get; }
- void Reset();

实例化枚举器时，它最初不引用集合中的任何项。使用 MoveNext 方法移动到集合中的第一项。该方法返回一个布尔值：如果成功找到可引用的项，则返回 true；否则返回 false。然后可以使用 Current 属性检索该项。此属性为只读；不能使用它来更新数据。然后可以通过调用 MoveNext 方法移动到下一项，并使用 Current 属性访问该项。可以在不调用 MoveNext 方法的情况下反复访问 Current 属性；但是，将获得对同一项的多个引用。**重置** 方法重置枚举器的内部状态，以便后续调用 **移动到下一项** 方法会再次将枚举器置于集合的第一项上。

**当前** 属性为只读这一事实会影响 foreach 循环中的控制变量。在以下代码示例中，datum 变量通过使用 **当前** 属性来填充。该变量也是只读的，如果尝试显式修改它，代码将无法编译。

```
foreach (int datum in integerCollectionObject)
{
    ...
    datum = datum / 2; // Compilation error
    ...
}
```

请注意，在创建枚举器或调用 **重置** 方法后，至少调用一次 **移动到下一项** 方法之前访问 **当前** 属性也是错误的。在这种情况下，枚举器应引发 **无效操作异常** 异常。如果上一次调用 **移动到下一项** 方法返回 **false**，使用 **当前** 属性也应引发异常，因为这表明您已移动到集合末尾之后。**foreach** 语句可防止您意外执行此操作，但也可以直接访问枚举器的方法，在这种情况下，您应做好捕获和处理这些异常的准备。

只要集合保持不变，枚举器就保持有效。如果集合发生更改（例如，添加、修改或删除元素），则枚举器将不可恢复地失效，下一次调用 **移动到下一项** 或 **重置** 方法应引发 **无效操作异常** 异常。如果在调用 **移动到下一项** 方法和访问 **当前** 属性之间修改了集合，则 **当前** 属性将返回其设置的元素，即使枚举器已失效。

问题：**移动到下一项** 方法如何向调用方指示，再往前推进会导致无效状态，因为枚举器已到达集合末尾？

### 补充阅读

有关 **IEnumerator<T>** 接口的详细信息，请参阅 **IEnumerator<T>** 接口页面 http://go.microsoft.com/fwlink/?LinkId=192974。

## 手动实现枚举器

- 1. 实现 `IEnumerator<T>` 接口
- 2. 定义类型为 `T` 的 `Current` 属性
- 3. 定义 `MoveNext` 方法，用于移动到集合中的下一项
- 4. 定义 `Reset` 方法，用于移动到第一项之前

```
partial class CustomCollectionClass<T> : IEnumerator<T>
{
    int pointer = -1;
    public T Current
    get
    {
        if (pointer == -1) {return pointer;}
        else {throw new InvalidOperationException();}
    }
    public bool MoveNext()
    {
        if (pointer < (vals.Length - 1))
        {
            pointer++;
            return true;
        }
        else {return false;}
    }
    public void Reset() { pointer = -1; }
}
```

### 关键点

手动实现 `IEnumerator<T>` 接口时，必须为 `Current` 属性、`MoveNext` 方法和 `Reset` 方法提供实现。

以下代码示例演示了如何在自定义集合类中手动实现 `IEnumerator<T>` 接口。集合类在内部使用数组存储数据。`MoveNext` 方法维护数组中的索引，而 `Current` 属性返回位于该索引处的项。

```csharp
class CustomCollectionClass<T> : IEnumerator<T>
{
    // An array that stores data internally.
    T[] vals = new T[20];

    ...

    // An int object to hold the current position of the enumerator.
    int pointer = -1;
    #region IEnumerator<T> Members
    // Define a Current property to return the current item.
    // You should include validation to ensure that the pointer is
    // currently valid.
    public T Current
    {
        get
        {
            // Check that the state is valid.
            if (pointer != -1)
                return vals[pointer];
            // Throw an exception if the current state is not valid.
            else
            {
                throw new InvalidOperationException();
            }
        }
    }
    #endregion

    #region IDisposable Members

    // Implement the IDisposable interface and associated methods.
    public void Dispose()
    {
        GC.SuppressFinalize(this);
        finalized = true;
    }
    #endregion

    #region IEnumerable Members

    // Define a Current property for the IEnumerable interface.
    // Return the Current property from the type-safe generic
    // IEnumerator<T> interface.
    object IEnumerator.Current
    {
        get { return (object)Current; }
    }

    // Define a MoveNext method that advances the enumerator to the
    // next item in the collection.
    public bool MoveNext()
    {
        // You should check that the enumerator will not pass the end
        // of the collection if you advance it.
        if (pointer < (vals.Length - 1))
        {
            pointer++;
            // Return true if the enumerator successfully advances.
            return true;
        }
        else
        {
            // Return false if the enumerator will pass the end of the
            // collection if you advance it.
            return false;
        }
    }

    // Define a Reset method that restores the enumerator to the
    // initial state, before the first item.
    public void Reset()
    {
        pointer = -1;
    }
    #endregion
}
```

问题：与此主题关联的幻灯片中的代码示例中，get 访问器在返回值之前检查 pointer 变量的值是否不为 -1。-1 是 pointer 的初始值。为什么 -1 会是初始值，Reset 方法又为什么将 pointer 重新设置为 -1？

## 使用迭代器实现枚举器

迭代器返回（或生成）编译器可用于构建枚举器的一组有序数据

**使用 yield return 语句按顺序返回集合中的每个项**

```csharp
// Assume data is a valid object.
public IEnumerable<T> Backwards
{
    get
    {
        for (int i = data.Count - 1; i >= 0; i--)
            yield return data[i];
    }
}
```

- 编译器使用迭代器返回的项来定义同时实现 `IEnumerator<T>` 和 `IEnumerable<T>` 接口的类型，这些接口包括 `Current` 属性以及 `MoveNext`、`Reset` 和 `GetEnumerator` 方法
- 如果在属性中使用迭代器，应返回 `IEnumerable<T>` 接口的实例，以便与 `foreach` 语句一起使用

### 关键点

作为手动实现枚举器的替代方案，可以使用迭代器来实现枚举器。迭代器是生成有序值序列的代码块。此外，迭代器不是可枚举类的成员；相反，它指定枚举器应使用的值返回序列。换句话说，迭代器只是 C# 编译器可用于创建其自身枚举器的枚举序列描述。

以下代码示例中的 `BasicCollection<T>` 类说明了如何实现迭代器。该类使用 `List<T>` 对象保存数据，并提供 `FillList` 方法来填充此列表。还请注意，`BasicCollection<T>` 类实现了 `IEnumerable<T>` 接口。`GetEnumerator` 方法是通过使用迭代器实现的。

```csharp
using System;
using System.Collections.Generic;
using System.Collections;

class BasicCollection<T> : IEnumerable<T>
{
```





```csharp
private List<T> data = new List<T>();
public void FillList(params T[] items)
{
    foreach (var datum in items)
        data.Add(datum);
}
IEnumerator<T> IEnumerable<T>.GetEnumerator()
{
    foreach (var datum in data)
        yield return datum;
}
IEnumerator IEnumerable.GetEnumerator()
{
    throw new NotImplementedException();
}
}
```

如果你检查 GetEnumerator 方法，应该会注意到它看起来并不返回 IEnumerator<T> 类型。相反，它会遍历 data 数组中的项，并逐个返回每个项。关键点在于使用 yield 关键字。yield 关键字指示每次迭代应返回的值。你可以将 yield 语句视为暂时停止方法，并将值传回给调用方。当调用方需要下一个值时，GetEnumerator 方法将从上次停止的点继续，循环一遍，然后生成下一个值。最终，数据耗尽，循环结束，GetEnumerator 方法终止。此时，迭代完成。

这并非通常意义上的普通方法。GetEnumerator 方法中的代码定义了一个迭代器。编译器使用此代码生成 IEnumerable<T> 接口的实现，该实现包含 Current 属性和 MoveNext 方法。此实现与 GetEnumerator 方法指定的功能完全匹配。你看不到此生成的代码，但可以使用 yield 语句来减少必须编写的代码量，并降低出错的可能性。可以以通常方式调用迭代器生成的枚举器，如下面的代码示例所示。

```csharp
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Twas", "brillig", "and", "the", "slithy", "toves");
foreach (string word in bc)
{
    Console.WriteLine(word);
}
```

此代码仅按下面的代码示例所示顺序显示 `bc` 对象的内容。

```
Twas, brillig, and, the, slithy, toves
```

如果你想提供替代的迭代机制以不同顺序呈现数据，可以实现其他实现 `IEnumerable` 接口的属性，并使用迭代器返回数据。例如，下面的代码示例展示了 `BasicCollection<T>` 类的 `Backwards` 属性，该属性按逆序发出列表中的数据。

```csharp
class BasicCollection<T> : IEnumerable<T>
{
    ...
    public IEnumerable<T> Backwards
    {
        get
        {
            for (int i = data.Count - 1; i >= 0; i--)
            {
                yield return data[i];
            }
        }
    }
}
```

下面的代码示例展示了如何调用此属性。

```csharp
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Twas", "brillig", "and", "the", "slithy", "toves");

foreach (string word in bc.Backwards)
{
    Console.WriteLine(word);
}
```

此代码按逆序显示 `bc` 对象的内容，如下面的代码示例所示。

```
toves, slithy, the, and, brillig, Twas
```

问题：如何将迭代器与属性结合使用来公开枚举器？

## 其他阅读材料

有关迭代器的详细信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=192975 上的 Iterators（C# 编程指南）页面。

有关 **yield** 关键字的详细信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=192976 上的 yield（C# 参考）页面。

### 实验：构建和枚举自定义集合类

- 练习 1：实现 IList<TItem> 接口
- 练习 2：通过编写代码实现枚举器
- 练习 3：使用迭代器实现枚举器

### 登录信息

| 虚拟机 | 10266A-GEN-DEV |
|---|---|
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：90 分钟

### 目标

完成本实验后，你将能够：

- 在泛型集合类中实现 IList<T> 接口。
- 创建实现 IEnumerator<T> 接口的枚举器。
- 使用迭代器实现枚举器。

### 简介

在本实验中，你将在自定义集合类中实现 IList<T> 接口。然后，你将向此集合类添加枚举器。

### 实验设置

对于本实验，你将使用可用的虚拟机环境。在开始本实验之前，你必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
- 用户名：Student
- 密码：Pa$$w0rd

### 实验场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_290_0.png)

用于存储和呈现排序数据的 Tree 类工作良好，但当前不支持 .NET Framework 中集合类所期望的完整功能。Fabrikam, Inc. 构建的许多工程应用程序都需要此功能。你被要求扩展 BinaryTree 类并添加必要的功能。

### 练习 1：实现 IList<TItem> 接口

支持通过索引访问对象的集合类应实现 IList<T> 接口。Tree 集合类已提供部分此类功能，但你必须实现此接口指定的其他方法。

在本练习中，你将在 BinaryTree 类中实现泛型 IList<T> 接口。你将向该类添加以下方法和属性：

- Add。此方法将向树中添加一项。该项将根据其值插入到适当位置。
- Clear。此方法将返回一个空的 BinaryTree 对象。
- Contains。此方法将返回一个布尔值，以指示二叉树是否包含指定项。
- CopyTo。此方法将引发 NotSupportedException 异常。
- GetEnumerator。在本练习中，此方法将引发 NotImplementedException 异常，但将在练习 2 中实现。
- IndexOf。此方法将在二叉树中搜索指定项并返回其索引，如果未找到该项，则返回 -1。
- Insert。此方法将引发 NotSupportedException 异常，因为它不适用于排序数据。
- Remove。此方法将从二叉树中删除指定项。
- RemoveAt。此方法将从二叉树中删除指定索引处的项。
- Count。此方法将返回二叉树中的项数。
- IsReadOnly。此属性将始终返回 false。
- Item。此属性将返回指定索引处的项。此属性的 set 访问器将引发 NotSupportedException 异常。

本练习的主要任务如下：

- 1. 打开 CustomCollections 解决方案。
- 2. 修改 Tree 类以实现 IList<TItem> 接口。
- 3. 为 Tree 类添加对项索引的支持。
- 4. 实现 IList<T> 接口的方法和属性。
- 5. 使用 BinaryTreeTestHarness 应用程序测试解决方案。

#### 任务 1：打开 CustomCollections 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio® 2010。
- 3. 在 E:\Labfiles\Lab 13\Ex1\Starter 文件夹中打开 CustomCollections 解决方案。

#### 任务 2：修改 Tree 类以实现 IList<TItem> 接口

- 1. 查看任务列表。
- 2. 在任务列表中，找到“TODO - 实现泛型 IList<TItem> 接口”任务，然后双击此任务。此任务位于 Tree 类中。
- 3. 删除“TODO - 实现泛型 IList<TItem> 接口”注释，然后修改类定义以实现泛型 IList 接口。将 TItem 指定为类型参数（这是 Tree 类引用的类型参数）。
- 4. 添加实现 IList 接口的方法和属性存根。Visual Studio 为接口中定义的每个方法生成方法存根，并将其添加到类文件末尾。你将在本练习后面为其中一些方法添加代码以完成它们。

#### 任务 3：为 Tree 类添加对项索引的支持

- 1. 在任务列表中，找到“TODO - 添加成员以定义节点位置”任务，然后双击此任务。
- 2. 删除“TODO - 添加成员以定义节点位置”注释，然后添加代码以定义名为 position 的私有整数成员。
- 3. 在类构造函数中，添加代码以将 position 成员初始化为 -1。

> 注意：position 成员是树中项的索引。当你向树中添加或删除项时，将使树中任何后续元素的 position 成员失效。通过将 position 成员设置为 -1，你指示树索引已变为无效。当应用程序尝试使用索引执行操作并遇到负值时，应用程序可以通过调用你稍后将添加的 IndexTree 方法来重新生成索引。

- 4. 在 Add 方法开头，添加代码以将 position 成员设置为 -1。
- 5. 在任务列表中，找到“TODO - 将 position 成员设置为 -1”任务，然后双击此任务。此任务位于 Remove 方法中。





- 6. 删除 TODO - 将 position 成员设置为 -1 的注释，然后添加代码将 position 成员设置为 -1。

- 7. 在任务列表中，找到 TODO - 添加启用树索引方法的任务，然后双击此任务。

  此任务位于 Tree 类的末尾，在实用方法代码区域中。

- 8. 删除 TODO - 添加启用树索引方法的注释，然后添加一个名为 IndexTree 的方法。此方法应接受一个名为 index 的整数参数，并返回一个整数值。向该方法添加代码以执行以下操作：
  - a. 如果 LeftTree 属性不为 null，则调用 LeftTree 属性的 IndexTree 方法，并将结果赋给 index 参数。将 index 变量的当前值传递给 IndexTree 方法。
  - b. 使用 index 参数的值更新本地 position 成员。
  - c. 递增 index 参数。
  - d. 如果 RightTree 属性不为 null，则调用 RightTree 属性的 IndexTree 方法，并将结果赋给 index 参数。将 index 变量的当前值传递给 IndexTree 方法。
  - e. 在方法末尾，返回 index 参数的值。

- 9. 在 IndexTree 方法之后，添加一个名为 GetItemAtIndex 的私有方法。此方法应接受一个名为 index 的整数参数，并返回一个 Tree<TItem> 对象。在该方法中，添加代码以执行以下操作：
  - a. 如果 position 成员的值为 -1，则调用本地 IndexTree 方法。将 0 作为参数传递给 IndexTree 方法。
  - b. 如果 position 成员的值大于 index 变量的值，则调用 LeftTree 属性的 GetItemAtIndex 方法并返回生成的值。将 index 参数的值传递给 GetItemAtIndex 方法。
  - c. 如果 position 成员的值小于 index 变量的值，则调用 RightTree 属性的 GetItemAtIndex 方法并返回生成的值。将 index 参数的值传递给 GetItemAtIndex 方法。
  - d. 在方法末尾，返回对当前对象的引用。

- 10. 在 GetItemAtIndex 方法之后，添加一个名为 GetCount 的私有方法。此方法应接受一个名为 accumulator 的整数参数，并返回一个整数值。向该方法添加代码以执行以下操作：
  - a. 如果 LeftTree 属性不为 null，则调用 LeftTree 属性的 GetCount 方法，并将结果存储在 accumulator 变量中。将 accumulator 变量的当前值传递给 GetCount 方法。
  - b. 递增 accumulator 变量中的值。
  - c. 如果 RightTree 属性不为 null，则调用 RightTree 属性的 GetCount 方法，并将结果存储在 accumulator 变量中。将 accumulator 变量的当前值传递给 GetCount 方法。
  - d. 在方法末尾，返回 accumulator 变量的值。

## Task 4: 实现 IList<T> 接口的方法和属性

- 1. 找到 IndexOf 方法。此方法接受一个名为 item 的 TItem 对象，并返回一个整数值。

  此方法应遍历树并返回一个值，该值指示 TItem 对象在树中的索引。该方法当前引发 NotImplementedException 异常。

- 2. 使用执行以下操作的代码替换 IndexOf 方法中的代码：
  - a. 如果 item 参数为 null，则返回值 -1。
  - b. 如果 position 成员的值为 -1，则调用 IndexTree 方法，并将值 0 作为参数传递给 IndexTree 方法。
  - c. 将 item 参数的值与本地 NodeData 属性值进行比较：
    - i. 如果 item 参数的值小于 NodeData 属性中的值，且 LeftTree 属性为 null，则返回 -1。否则，返回对 LeftTree.IndexOf 方法的递归调用结果，将 item 值传递给 IndexOf 方法。
    - ii. 如果 item 参数的值大于 NodeData 属性中的值，且 RightTree 属性为 null，则返回 -1。否则，返回对 RightTree.IndexOf 方法的递归调用结果，将 item 值传递给 IndexOf 方法。

  **提示：** 使用 **CompareTo** 方法比较 **item** 参数中的值和 **NodeData** 属性中的值。

  - d. 在方法末尾，返回本地 **position** 成员的值。

- 3. 找到 **this** 索引器。**this** 索引器应返回 **index** 参数指定的索引处的 **TItem** 对象。目前，**get** 和 **set** 访问器均引发 **NotImplementedException** 异常。

- 4. 使用执行以下操作的代码替换 **get** 访问器中的代码：
  - a. 如果 **index** 参数的值小于零，或大于 **Count** 属性的值，则引发带有以下参数的 **ArgumentOutOfRangeException** 异常：
    - i. 字符串值 "index"。
    - ii. **index** 参数值。
    - iii. 字符串值 "Indexer out of range"。
  - b. 在 **get** 访问器末尾，调用 **GetItemAtIndex** 方法。将 **index** 变量的值传递给 **GetItemAtIndex** 方法。返回通过调用 **GetItemAtIndex** 方法检索到的项的 **NodeData** 属性值。

- 5. 找到 **Clear** 方法。此方法不接受参数，也不返回值。此方法应清除树的内容并将其返回到默认状态。目前，该方法引发 **NotImplementedException** 异常。

- 6. 使用执行以下操作的代码替换 **Clear** 方法中的代码：
  - a. 将 **LeftTree** 属性设置为 **null**。
  - b. 将 **RightTree** 属性设置为 **null**。
  - c. 将 **NodeData** 属性设置为 **TItem** 对象的默认值。

- 7. 找到 `Contains` 方法。此方法接受一个 `TItem` 参数 `item`，并返回一个布尔值。此方法应遍历树并返回一个布尔值，该值指示树中是否存在与 `item` 参数值匹配的节点。目前，该方法引发 `NotImplementedException` 异常。

- 8. 使用执行以下操作的代码替换 `Contains` 方法中的代码：
  - a. 如果 `NodeData` 属性的值与 `item` 参数的值相同，则返回 `true`。
  - b. 如果 `NodeData` 属性的值大于 `item` 参数的值，且 `LeftTree` 属性不为 `null`，则返回对 `LeftTree.Contains` 方法的递归调用结果，将 `item` 参数传递给 `Contains` 方法。
  - c. 如果 `NodeData` 属性的值小于 `item` 参数的值，且 `RightTree` 属性不为 `null`，则返回对 `RightTree.Contains` 方法的递归调用结果，将 `item` 参数传递给 `Contains` 方法。
  - d. 在方法末尾，返回 `false`。

- 9. 找到 `Count` 属性。此属性为只读，应返回一个表示树中项总数的整数。目前，`get` 访问器引发 `NotImplementedException` 异常。

- 10. 使用代码替换 `get` 访问器中的代码，以调用 `GetCount` 方法，向方法调用传递 `0`。返回 `GetCount` 方法计算的值。

- 11. 找到 `IsReadOnly` 属性。此属性应返回一个布尔值，以指示树是否为只读。

- 12. 使用返回布尔值 `false` 的语句替换 `get` 访问器中的代码。

- 13. 找到 `ICollection<TItem>.Remove` 方法。此方法接受一个名为 `item` 的 `TItem` 参数，并返回一个布尔值。此方法应检查树中是否存在与 `item` 参数值匹配的节点，如果存在，则从树中删除该项。如果一项



被移除，则该方法应返回 true；否则，该方法应返回 false。

> 注意：此版本的 Remove 方法使用接口名称进行完全限定。这是为了将其与 Tree 类中其他位置定义的本地 Remove 方法区分开来。

- 14. 在 ICollection<TItem>.Remove 方法中，使用执行以下操作的语句替换现有代码：
  - a. 如果树中包含与 item 参数中的值匹配的节点，则调用本地 Remove 方法，然后返回 true。
  - b. 在方法末尾，返回 false。

- 15. 生成解决方案并更正任何错误。

## 任务 5：使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件并检查 Main 方法。

  BinaryTreeTestHarness 项目包含用于测试已完成 BinaryTree 类的代码。您将在后续练习中继续扩展 BinaryTree 类，因此 BinaryTree 类当前尚未完成。出于此原因，此练习不使用测试 harness 中的某些方法。

  Main 方法包含对您即将检查的每个测试方法的方法调用。

- 2. 检查 TestIntegerTree 方法。

  TestIntegerTree 方法测试 BinaryTree 类的 Remove 和 Contains 方法以及索引器功能。首先，该方法调用 CreateATreeOfIntegers 方法来构建包含 10 个值的示例树。然后，该方法调用 WalkTree 方法，该方法按数值顺序将每个节点值打印到控制台。

  > 注意：CreateATreeOfIntegers 方法创建一个 Tree 对象，该对象包含方法按添加顺序添加的值 10、5、11、5、-12、15、0、14、-8 和 10。

  然后，该方法调用 Count 方法并将结果打印到控制台。该方法将树转换为 ICollection 对象，然后调用 Remove 方法从树中移除值 11。该方法再次将 Count 方法的结果打印到控制台，以证明已移除一项。

  注意：BinaryTree 类包含两个 Remove 方法，在此情况下，测试方法应调用接口定义的 ICollection.Remove 方法。为了使测试方法能够执行此操作，它必须将 Tree 对象转换为 ICollection 对象。

  然后，该方法通过使用值 11（刚刚移除）和 -12（已知存在于列表中）调用 Contains 方法来测试 Contains 方法。

  最后，该方法通过先检索树中值 5 的索引并将索引打印到控制台，然后使用相同的索引从树中该位置检索值 5 来测试树索引器。

- 3. 检查 TestDeleteRootNodeInteger 方法。

  TestDeleteRootNodeInteger 方法测试 Remove 方法在尝试移除树根节点时的功能。当从树中移除根节点时，下一个可用节点应被复制到其位置，以使树能够继续正常工作。

  在此测试中，根节点的值为 10。存在第二个值为 10 的节点，因此必须调用 Remove 方法两次来移除这两个值。

  该方法首先调用 CreateATreeOfIntegers 方法来构建示例树，然后通过调用 WalkTree 方法将树打印到控制台。然后，该方法将 Tree 对象转换为 ICollection 对象，并调用 Remove 方法两次来移除两个值为 10 的节点。最后，该方法再次调用 WalkTree 方法以验证树仍能正确工作。

- 4. 检查 TestStringTree 方法。

  此方法使用与 TestIntegerTree 方法类似的逻辑来测试 Count、Remove、Contains 和索引器方法功能。此方法使用包含字符串值 "k203"、"h624"、"p936"、"h624"、"a279"、"z837"、"e762"、"r483"、"d776" 和 "k203" 的 BinaryTree 对象。在此测试中，Remove 方法使用字符串值 "p936" 进行测试，索引器使用字符串值 "h624" 进行测试。

- 5. 检查 TestDeleteRootNodeString 方法。

  此方法使用与 TestDeleteRootNodeInteger 方法类似的逻辑来测试 Remove 方法功能，使用与 TestStringTree 方法相同的基于字符串的树。在此测试中，字符串值 "k203" 被移除两次以测试根节点移除。

- 6. 检查 TestDeleteRootNodeTree 方法。

  此方法使用与 TestIntegerTree 和 TestStringTree 方法类似的逻辑来测试 Count、Remove、Contains 和索引器方法功能，但它使用基于 TestResult 类型的 BinaryTree 对象。

  注意：TestResult 类实现 IComparable 接口，并使用 Deflection 属性来比较 TestResult 对象的实例。因此，此树中的项按其 Deflection 属性值进行索引。

  在此情况下，Remove 方法使用 Deflection 值为 266 的 TestResult 对象进行测试。索引器使用 Deflection 值为 114 的 TestResult 对象进行测试。

- 7. 检查 TestDeleteRootNodeTestResult 方法。

  此方法使用与 TestDeleteRootNodeInteger 和 TestDeleteRootNodeString 方法类似的逻辑来测试 Remove 方法功能，使用与 TestTestResultTree 方法相同的基于 TestResult 的树。在此测试中，Deflection 值为 190 的 TestResult 对象被移除两次以测试根节点移除。

- 8. 运行 BinaryTreeTestHarness 应用程序。

- 9. 验证控制台窗口中的输出是否类似于以下代码示例。

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
11
11
14
15
Count: 10
```

```
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

请注意：

- a. 控制台显示 TestIntegerTree 方法的输出。
- b. 树由 WalkTree 方法按数值顺序显示。
- c. 最初，列表包含 10 项，然后在调用 Remove 方法后，树包含 9 项。
- d. Remove 方法移除值 11，因此 Contains 方法的结果为 false。另请注意，Contains 方法验证值 -12 的存在。
- e. IndexOf 方法报告值 5 在列表中位于位置 3。通过检索位置 3 的值来验证这一点，该值显示为 5。

- 10. 按 Enter，然后验证控制台窗口中的输出是否类似于以下代码示例。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15
Remove 10 twice
After
-12
-8
0
5
5
11
14
15
```

请注意，树在第一个列表中显示两个值为 10 的实例。然后，在移除这些值后，列表不再包含它们。另请注意，在移除根节点值后，树保留剩余值并继续按预期工作。

- 11. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

这是与您在第 9 步中执行的相同测试，但它是使用字符串数据执行的。列表中的项按字母顺序显示。

- 12. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeString()

Before
a279
d776
e762
h624
h624
k624
k203
k203
p936
r483
z837

Remove k203 twice

After
a279
d776
e762
h624
h624
k624
p936
r483
z837
```

- 13. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestTestResultTree()

WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 152, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Count: 10
Remove(def266)

Count: 9
```





Contains(def266): False
Contains(def0): True

IndexOf(def114): 3

tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date:
3/18/2010

此测试与您在步骤 9 和 11 中执行的测试相同，但此测试基于 TestResult 对象。项目按 Deflection 属性的值以数值顺序显示。

- 14. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()

Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Remove def190 twice

After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

- 15. 按两次 Enter 键以返回到 Visual Studio。

## 练习 2：通过编写代码实现枚举器

BinaryTree 类必须支持 C# foreach 语句，以便遍历 BinaryTree 对象的内容。您将在 BinaryTree 类中实现 IEnumerable<T> 接口的 GetEnumerator 方法，以返回 foreach 语句可使用的枚举器。

您将实现 Dispose、MoveNext 和 Reset 方法以及 Current 属性。随后，您将修改 BinaryTree 类中 GetEnumerator 方法的泛型版本，以返回此枚举器的实例，并使用 foreach 循环测试该枚举器。

本练习的主要任务如下：

- 1. 打开 CustomCollections 解决方案。
- 2. 创建 TreeEnumerator 类。
- 3. 添加类级别变量和构造函数。
- 4. 添加用于填充队列的方法。
- 5. 实现 IEnumerable<T> 和 IEnumerator 方法。
- 6. 实现 IDisposable 接口。
- 7. 修改 Tree 类以返回 TreeEnumerator 对象。
- 8. 使用 BinaryTreeTestHarness 应用程序测试解决方案。

### 任务 1：打开 CustomCollections 解决方案

- 在 E:\Labfiles\Lab 13\Ex2\Starter 文件夹中打开 CustomCollections 解决方案。

> 注意：Ex2 文件夹中的 CustomCollections 解决方案在功能上与您在练习 1 中完成的代码相同。但是，它包含更新的任务列表和更新的测试框架，以使您能够完成本练习。

### 任务 2：创建 TreeEnumerator 类

- 在 BinaryTree 项目中，添加一个名为 TreeEnumerator 的新类。此类应实现 IEnumerator 接口，并应接受类型参数 TItem，其中 TItem 类型实现 IComparable 接口。

### 任务 3：添加类级别变量和构造函数

- 1. 在 TreeEnumerator 类中，添加以下成员：

- a. 一个名为 currentData 的 Tree<TItem> 对象，初始化为 null 值。

此成员将存储在构造类时传递给该类的初始 Tree 对象数据，并将用于使用数据填充内部队列。还将存储该数据以便使内部队列能够重置。

- b. 一个名为 currentItem 的 TItem 对象，初始化为默认 TItem 对象。

此成员将存储从队列中移除的最后一项。

- c. 一个名为 enumData 的私有 Queue<TItem> 对象，初始化为 null 值。

此成员保存枚举器将遍历的项的内部队列。您将使用 Tree 对象中的项填充此队列。

- 2. 添加构造函数。构造函数应接受名为 data 的 Tree<TItem> 参数，并应使用此参数的值初始化 currentData 成员。

### 任务 4：添加用于填充队列的方法

- 在构造函数下方，添加一个名为 Populate 的新私有方法。该方法应接受名为 enumQueue 的 Queue<TItem> 参数和名为 tree 的 Tree<TItem> 参数。它不应返回值。向该方法添加代码以执行以下操作：

- a. 如果 tree 参数的 LeftTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.LeftTree 属性作为参数传递给该方法。

- b. 将 tree 参数的 tree.NodeData 属性值添加到 enumQueue 队列中。

- c. 如果 tree 参数的 RightTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.RightTree 属性作为参数传递给该方法。

此代码遍历树，并按顺序将找到的每个项填充到队列中。

### 任务 5：实现 IEnumerator<T> 和 IEnumerator 方法

- 1. 在类定义中，右键单击 **IEnumerator**，指向 **实现接口**，然后单击 **显式实现接口**。

Visual Studio 将为 **IEnumerator<T>**、**IEnumerator** 和 **IDisposable** 接口公开的方法和属性生成存根。

- 2. 找到 **Current** 属性。

此属性应返回从队列中移除的最后一个 **TItem** 对象。

- 3. 在 **Current** 属性的 **get** 访问器中，使用执行以下操作的代码替换现有代码：

- a. 如果 **enumData** 成员为 **null**，则引发新的 **InvalidOperationException** 异常，消息为 "在调用 Current 之前使用 MoveNext"。

- b. 返回 **currentItem** 成员的值。

- 4. 找到 **MoveNext** 方法。该方法不接受参数并返回布尔值。

**MoveNext** 方法应确保内部队列已初始化，从内部队列中检索下一项，然后将其存储在 **currentItem** 属性中。如果操作成功，该方法返回 **true**，否则返回 **false**。

- 5. 在 **MoveNext** 方法中，使用执行以下操作的代码替换现有代码：

- a. 如果 **enumData** 对象为 **null**，则创建一个新的队列对象，然后调用 **Populate** 方法，将新的 **queue** 对象和 **currentData** 成员作为参数传递给该方法调用。

- b. 如果 **enumData** 对象包含任何值，则检索队列中的第一项，将其存储在 **currentItem** 成员中，然后返回布尔值 **true**。

- c. 在方法末尾，返回布尔值 **false**。

- 6. 找到 **Reset** 方法。该方法不接受参数，也不返回值。

此方法应将枚举器重置为其初始状态。您可以通过使用 **Tree** 对象中的数据重新填充内部队列来实现此目的。

- 7. 在 Reset 方法中，使用调用 Populate 方法的代码替换现有代码，将 enumData 和 currentData 成员作为参数传递给该方法。

- 8. 生成解决方案并更正任何错误。

### 任务 6：实现 IDisposable 接口

- 1. 在 TreeEnumerator 类中，找到 Dispose 方法。该方法不接受参数，也不返回值。

该方法应释放该类，放弃任何如果不显式释放可能无法被回收的资源，例如文件流和数据库连接。

> 注意：Queue 对象不实现 IDisposable 接口，因此您将使用 TreeEnumerator 类的 Dispose 方法来清除队列中的任何数据。

- 2. 在 Dispose 方法中，使用清除 enumQueue 队列对象的代码替换现有代码。

> 提示：使用 Queue 类的 Clear 方法来清空 Queue 对象。

- 3. 生成解决方案并更正任何错误。

### 任务 7：修改 Tree 类以返回 TreeEnumerator 对象

- 1. 在任务列表中，找到“TODO - 更新 Tree 类以返回 TreeEnumerator 类”任务，然后双击此任务。

此任务位于 Tree 类中。

- 2. 删除注释。在 GetEnumerator 方法中，使用创建并初始化新 TreeEnumerator 对象的代码替换现有代码。将 Item 类型指定为类型参数，并将当前对象作为参数传递给 TreeEnumerator 构造函数。返回创建的 TreeEnumerator 对象。

- 3. 生成解决方案并更正任何错误。





## 任务 8：使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件。

此版本的 BinaryTreeTestHarness 项目包含与练习 1 中相同的代码，并执行相同的测试。但是，它已更新以测试您刚刚添加的枚举器功能。

- 2. 检查 TestIteratorsIntegers 方法。

此方法使用与练习 1 中相同的整数树来测试您刚刚实现的迭代器功能。该方法通过调用 CreateATreeOfIntegers 方法构建树，然后使用 foreach 语句遍历列表并将每个值打印到控制台。然后，该方法尝试按逆序遍历树，并将每个项打印到控制台。

> 注意：您将在下一个练习中添加启用树逆序遍历的功能。预计尝试逆转树时会引发 NotImplementedException 异常。TestIteratorsIntegers 方法将在发生此异常时捕获它，并向控制台打印一条消息。

- 3. 检查 TestIteratorsStrings 方法。

此方法使用与 TestIteratorsIntegers 方法类似的逻辑来测试 BinaryTree 对象的迭代器功能，但它使用与您在练习 1 中使用的相同的基于字符串的树。该方法使用 CreateATreeOfStrings 方法构建树，遍历树，然后将所有项打印到控制台。此方法还尝试按逆序显示树中的数据，并将遇到 NotImplementedException 异常（您将在下一个练习中实现此功能）。

- 4. 检查 TestIteratorsTestResults 方法。

此方法使用与 TestIteratorsIntegers 和 TestIteratorsStrings 方法类似的逻辑来测试 BinaryTree 对象的迭代器功能。它通过调用 CreateATreeOfTestResults 方法（如练习 1 中所示）使用基于 TestResult 的树。

- 5. 运行 BinaryTreeTestHarness 应用程序。

- 6. 验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
11
14
15
Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

此输出与练习 1 中 TestIntegerTree 方法的输出匹配，并确认您通过添加迭代器功能而未损害现有功能。

- 7. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15
Remove 10 twice
After
-12
-8
0
5
5
11
14
15
```

此输出与练习 1 中 **TestDeleteRootNodeInteger** 方法的输出匹配，并再次确认现有功能按预期工作。

- 8. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
10
10
11
14
15
In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，列表中的项按数字顺序显示，并且请注意 **Reverse** 方法显示一条消息，指示 **Reverse** 功能尚未实现。

- 9. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
he24
ho24
k203
k203
p936
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("he24"): 3
tree[3]: he24
```

此输出与练习 1 中 TestStringTree 方法的输出匹配。

- 10. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
h624
k203
k203
p936
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
h624
p936
p936
r483
z837
```

此输出与练习 1 中 TestDeleteRootNodeString 方法的输出匹配。

- 11. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsStrings()

In ascending order
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837

In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，这与您在第 8 步中执行的测试相同。它使用字符串数据来验证迭代器功能，并且所有项都按字母顺序显示。

- 12. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestTestResultTree()

WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Count: 10
Remove(def266)

Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 中 TestTestResultTree 方法的输出匹配。

- 13. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()

Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Remove def190 twice

After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 中 TestDeleteRootNodeTestResults 方法的输出匹配。

- 14. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsTestResults()

In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 152, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，这与您在第 8 步和第 11 步中执行的测试相同。它使用 TestResult 对象数据来验证迭代器功能，并且所有项都根据 Deflection 属性的值按数字顺序显示。

- 15. 按两次 Enter 键以返回到 Visual Studio。

## 练习 3：使用迭代器实现枚举器

现有的枚举器使应用程序能够按升序遍历 BinaryTree 对象的内容。但是，某些应用程序需要能够按降序遍历 BinaryTree 对象。您已被要求向 BinaryTree 类添加第二个枚举器，以帮助执行此任务。

您将添加一个枚举器，使程序能够按逆序遍历 BinaryTree 对象。您将使用迭代器实现此枚举器。

此练习的主要任务如下：

- 1. 打开 CustomCollections 解决方案。
- 2. 添加一个枚举器，以返回按逆序遍历数据的枚举器。
- 3. 使用 BinaryTreeTestHarness 应用程序测试解决方案。

### 任务 1：打开 CustomCollections 解决方案

- 在 E:\Labfiles\Lab 13\Ex3\Starter 文件夹中打开 CustomCollections 解决方案。




注意：Ex3 文件夹中的 CustomCollections 解决方案在功能上与你在练习 2 中完成的代码相同。但是，它包含一个更新的任务列表和一个更新的测试程序，以便你完成此练习。

## 任务 2：添加一个枚举器，以返回按逆序遍历数据的枚举器

- 1. 查看任务列表。
- 2. 在任务列表中，找到 TODO - 添加一个返回逆序列表的方法 任务，然后双击此任务。
  此任务位于 Tree 类的末尾。
- 3. 删除任务注释，然后添加一个名为 Reverse 的新公共方法。该方法不应接受任何参数，并应返回基于 TItem 类型参数的 IEnumerable 集合。
- 4. 向该方法添加代码以执行以下操作：
  - a. 如果 RightTree 属性不为 null，则遍历通过调用 RightTree 属性的 Reverse 方法返回的项目，并 yield 找到的每个项目。
    > 提示：yield 语句用于在迭代器块中向枚举器对象返回值，或指示迭代结束。
  - b. yield 当前项的 NodeData 属性中的值。
  - c. 如果 LeftTree 属性不为 null，则遍历通过调用 LeftTree 属性的 Reverse 方法返回的项目，并 yield 找到的每个项目。
- 5. 生成解决方案并更正任何错误。

## 任务 3：使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件。
  此版本的 BinaryTreeTestHarness 项目包含相同的代码，并执行与练习 2 中相同的测试。既然你已在 BinaryTree 对象中实现了 Reverse 方法，则测试应用程序不应在 TestIteratorsIntegers、TestIteratorsStrings 和 TestIteratorsTestResults 方法中遇到 NotImplementedException 异常。
- 2. 运行 BinaryTreeTestHarness 应用程序。
- 3. 验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIntegerTree()
WalkTree()
-12
8
0
5
5
10
10
11
14
15

Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

此输出与练习 1 和 2 中 TestIntegerTree 方法的输出匹配，并确认通过添加反向迭代器功能，你并未影响现有功能。

- 4. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15
Remove 10 twice
After
-12
-8
0
5
5
11
14
15
```

此输出与练习 1 和 2 中 TestDeleteRootNodeInteger 方法的输出匹配，并再次确认现有功能按预期工作。

- 5. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
10
10
11
14
15
In descending order
15
14
11
10
10
5
5
0
-8
-12
```

此输出与练习 2 中的 TestIteratorsIntegers 方法类似，但现在已实现 Reverse 方法，因此树也按降序数值显示。

- 6. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
h624
k203
k203
p936
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此输出与练习 1 和 2 中 TestStringTree 方法的输出匹配。

- 7. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
h624
k203
k203
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
p936
r483
z837
```

此输出与练习 1 和 2 中 TestDeleteRootNodeString 方法的输出匹配。

- 8. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsStrings()
In ascending order
a279
d776
e762
h624
h624
k624
k203
k203
p936
p936
r483
z837
In descending order
z837
r483
p936
k203
k203
k624
h624
h624
e762
d776
a279
```

此测试使用字符串数据来验证迭代器功能，所有项目均按字母顺序，然后按逆字母顺序显示。

- 9. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestTestResultTree()
WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Count: 10
Remove(def266)
Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 和 2 中 TestTestResultTree 方法的输出匹配。

- 10. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()
Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Remove def190 twice
After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 和 2 中 TestDeleteRootNodeTestResults 方法的输出匹配。

- 11. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsTestResults()
In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 228, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
In descending order
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
```

此测试使用 TestResult 对象数据来验证迭代器功能。因此，所有项目均按 Deflection 值的数值顺序显示。




属性，然后列表被反转以根据 **Deflection** 属性的值以数字降序显示数据。

12. 按 Enter 键两次以返回 Visual Studio。

## 实验室回顾

### 复习问题

1. 在实验中，你实现了 **IList<T>** 接口。在自定义类中，什么情况下会使用 **IList<T>** 接口？
2. 在实验中，你公开了第二个枚举器以按逆序遍历集合。迭代器如何使你能够用最少的代码实现枚举器？

### 模块回顾与要点

- 复习问题
- 最佳实践

### 复习问题

1. 开发自定义集合类有哪些优势？
2. 你希望确保自定义集合类可以使用 foreach 语句进行枚举，并且需要为你的类型支持集合初始化器。你将采取哪些步骤来实现这一点？
3. 你开发一个自定义集合类。使用你的类的应用程序需要以多种不同的方式遍历存储在集合类中的数据，并以不同的顺序获取数据。你将如何在自定义集合类中实现此功能，以及你将如何为遍历集合类中的数据提供默认顺序？

### 与开发自定义集合类相关的最佳实践

根据你自己的工作情况，补充或修改以下最佳实践：

- 实现适当的接口，以确保你的类与 C# 中的标准集合处理构造兼容。
- 开发自定义集合类时，始终优先使用泛型接口而非非泛型接口。

### 与实现枚举器相关的最佳实践

根据你自己的工作情况，补充或修改以下最佳实践：

- 实现 IEnumerable<T> 接口，为你的类型定义默认枚举器。
- 通过在自定义集合类中使用属性或方法来公开其他枚举器。
- 使用迭代器实现枚举器，以最大限度地减少代码中出错的可能性。

## 模块 14

## 使用 LINQ 查询数据

内容：

- 课程 1：使用 LINQ 扩展方法和查询运算符 14-3
- 课程 2：构建动态 LINQ 查询和表达式 14-28
- 实验：使用 LINQ 查询数据 14-47

### 模块概述

- 使用 LINQ 扩展方法和查询运算符
- 构建动态 LINQ 查询和表达式

本模块向你介绍语言集成查询 (LINQ) 查询，并说明如何在 Microsoft® .NET Framework 应用程序中使用它们来处理数据。本模块还说明静态 LINQ 查询与动态 LINQ 查询之间的区别，并描述如何使用动态 LINQ 创建在运行时构建的高度灵活的查询。

### 目标

完成本模块后，你将能够：

- 描述如何使用 LINQ 扩展方法和查询运算符。
- 描述如何构建动态 LINQ 查询和表达式。

### 课程 1：使用 LINQ 扩展方法和查询运算符

- LINQ 的用途是什么？
- 查询数据并构建结果集
- 筛选数据
- 排序数据
- 分组数据并执行聚合计算
- 连接来自不同数据集的数据
- 使用 C# LINQ 查询运算符
- 查询的延迟求值和提前求值

本课程向你介绍 .NET Framework 的 LINQ 功能。通过使用 LINQ，你可以将应用程序用于查询数据的机制从应用程序代码中抽象出来。本课程将向你介绍一些基本概念和功能，这些概念和功能将使你能够在应用程序中使用 LINQ。

### 目标

完成本课程后，你将能够：

- 描述 LINQ 的用途。
- 描述如何使用 Select 扩展方法查询数据并构建可枚举结果。
- 描述如何使用 Where 扩展方法筛选数据。
- 描述如何对数据进行排序。
- 描述如何对数据进行分组并执行聚合计算。
- 描述如何连接来自不同数据集的数据。
- 描述 LINQ 运算符如何映射到 LINQ 扩展方法。
- 描述 LINQ 如何使用延迟求值，并描述如何强制对 LINQ 查询进行提前求值。

### LINQ 的用途是什么？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_330_0.png)

### 关键点

大多数应用程序都会执行某种数据处理。这种处理可能很简单；例如，应用程序可能会从文件中检索应用程序配置设置列表。但是，它也可能很复杂；例如，应用程序可能会对关系数据库中的 500 万条记录执行批量更新。历史上，执行此类操作的逻辑与应用程序的架构和数据结构紧密耦合。这意味着，如果数据结构发生变化，你可能还需要对处理此数据的数据处理逻辑进行相当大的更改。

但是，在生成 .NET Framework 应用程序时，你可以利用 LINQ。LINQ 通过提供从应用程序代码中抽象查询数据所需机制的功能，简化了数据处理逻辑的开发。

LINQ 使用与用于查询关系数据库的结构化查询语言 (SQL) 语句类似的语法。通过使用 LINQ，你提供应用程序应检索的数据的高级描述，但不需要指示如何检索数据。LINQ 提供程序会获取此描述并为你生成相应的代码。

LINQ 提供程序是实现必要接口以向你的代码公开查询功能的组件。每个 LINQ 提供程序都针对特定类型的数据源进行了定制。以下列表突出显示了一些可用的 LINQ 提供程序：

- LINQ to XML
- LINQ to Objects
- LINQ to Entities
- LINQ to SQL
- LINQ to DataSets
- LINQ to SystemSearch

注意：你还可以通过创建自己的提供程序来扩展 LINQ。创建自定义提供程序超出了本课程的范围。

问题：简要总结 LINQ 的用途。

### 补充阅读

有关 LINQ 的更多信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=192977 处的语言集成查询 (LINQ) 页面。

### 查询数据并构建结果集

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_332_0.png)

### 关键点

LINQ 提供各种功能，使你能够查询数据并构建内存中数据集。LINQ 通过 System.Linq 命名空间中存在的一系列扩展方法公开这些功能。

注意：本主题侧重于如何通过 System.Linq 命名空间中类型定义的扩展方法使用 LINQ 功能。替代方法是使用 LINQ 运算符，本课程稍后将介绍。

LINQ 中最基本的功能之一是能够从集合中投影数据。例如，你可能有一个 Customer 对象列表，并且可能希望派生一个仅包含每个客户姓氏的第二个列表。你可以使用 foreach 语句遍历整个集合并提取所需数据，如以下代码示例所示。

```
IEnumerable<Customer> customers = new[]
{
    new Customer{ FirstName = "Luka", LastName="Abrus", Age = 41},
    new Customer{ FirstName = "Syed", LastName="Abbas", Age = 23},
    new Customer{ FirstName = "Keith", LastName="Harris", Age = 59},
    new Customer{ FirstName = "David", LastName="Pelton", Age = 25},
    new Customer{ FirstName = "John", LastName="Peoples", Age = 37},
    new Customer{ FirstName = "Toni", LastName="Poe", Age = 29},
    new Customer{ FirstName = "Jeff", LastName="Price", Age = 74}
};
```

```
List<string> customerLastNames = new List<string>();
foreach (Customer customer in customers)
{
    customerLastNames.Add(customer.LastName);
}
```

一个更简单、更直观的解决方案是使用 LINQ 提供的 Select 扩展方法。

### 使用 Select 扩展方法

Select 扩展方法可用于任何实现泛型 IQueryable<T> 或 IEnumerable<T> 接口的可枚举集合类。Select 方法的最简单形式采用一个泛型委托，用于标识要投影的数据。实现此委托的最简单方法是使用 Lambda 表达式。以下代码示例演示了如何使用 Select 扩展方法从 Customer 对象数组中派生姓氏列表。

```
IEnumerable<string> customerLastNames =
    customers.Select(cust => cust.LastName);
```

Select 方法返回的值是对可枚举集合的引用。你可以遍历此集合以获取和处理数据。以下代码示例遍历前一次 Select 方法调用返回的集合，然后显示结果。

```
foreach (string name in customerLastNames)
{
    Console.WriteLine(name);
}
```





## 将 Select 扩展方法与匿名类型一起使用

如果必须返回多个属性的数据，可以生成匿名类型。匿名类型是编译器自动生成的没有名称的类型。编译器会隐式创建该类型，该类型不需要像标准类型（例如类）那样进行显式声明。与其他任何类型一样，你仍然使用 **new** 关键字来实例化一个对象，但随后你需要提供一对花括号，用于定义你希望该类型包含的字段名称和值。编译器会根据你提供的值推断这些字段的类型。

以下代码示例演示了如何使用 Select 扩展方法将 FirstName 和 LastName 属性提取到匿名类型中，并返回该类型的可枚举集合。代码随后遍历该集合并显示结果。

> **注意：** 在此示例中，匿名类型中每个字段的名称与从 **Customer** 类型检索的字段名称匹配。但是，你可以为匿名类型中的字段指定任何有效标识符；它们不必与基础类型中的字段名称相同。

```csharp
var customerNames = customers.Select(cust => new { FirstName = cust.FirstName, LastName = cust.LastName });
foreach (var customer in customerNames)
{
    Console.WriteLine("{0} {1}", customer.FirstName, customer.LastName);
}
```

请注意，在此示例中，你不知道 Select 方法返回的类型名称，因此 customerNames 和 customer 变量定义为 var。

## 问题：在以下代码示例中，employeeDetails 数组包含什么？

```csharp
var employeeDetails = employees.Select(empl => empl.ID);
```

## 补充阅读

有关 LINQ 表达式的详细信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192978 的 LINQ 查询表达式（C# 编程指南）页面。

有关匿名类型的详细信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192979 的匿名类型（C# 编程指南）页面。

## 筛选数据

### 使用 Where 扩展方法限制返回的项

```csharp
var customerLastNames =
    customers.Where(cust => cust.Age > 25).
    Select(cust => cust.LastName);
```

> 获取年龄超过 25 岁的客户的所有姓氏

> **重要：** 请按正确顺序使用方法，否则可能会得到意外的查询结果或编译错误

### 关键点

Select 扩展方法使你能够指定要从可枚举集合中返回的字段。但是，你可能希望限制返回的项。LINQ 使你能够使用 Where 扩展方法筛选数据。

### 使用 Where 扩展方法

在语法上，Where 扩展方法与 Select 扩展方法类似，因为该方法期望一个返回 IEnumerable 对象的委托。该委托应接受要评估的数据实例，并返回一个布尔值，以指示是否应将此数据包含在可枚举结果集中。与 Select 方法一样，提供此委托的最简单方法是使用 lambda 表达式。

Where 扩展方法返回一个可枚举结果；因此，你可以将 Select 扩展方法应用于此结果并应用投影。以下代码示例演示了如何使用 Where 扩展方法返回年龄超过 25 岁的客户的姓氏集合。

```csharp
var customerLastNames =
    customers.Where(cust => cust.Age > 25).
    Select(cust => cust.LastName);
```

在前面的示例中，扩展方法按以下方式应用：

- 1. Where 扩展方法应用于 **customers** 数组以执行筛选；它返回一个 **IEnumerable** 对象，其中仅包含匹配条件的记录。返回的记录包括 **Customer** 对象中的每个字段。
- 2. 随后应用 **Select** 扩展方法，该方法指定仅应返回 **LastName** 属性。

正确排序扩展方法调用非常重要；否则，你可能会生成无法编译或返回意外结果的查询。在前面的示例中，如果在 **Select** 表达式方法之后调用 **Where** 扩展方法，查询将无法编译。这是因为 **Where** 扩展方法中的 lambda 表达式引用了 **Customer** 对象中的 **Age** 字段，但 **Select** 扩展方法仅投影 **LastName** 字段。如果 **Select** 扩展方法投影整个 **Customer** 对象，查询将正常编译和运行。

### 问题：在以下代码示例中，result 对象表示什么？

```csharp
IEnumerable<Customer> customers = new[]
{
    new Customer{ FirstName = "Luka", LastName="Abrams", Age = 41},
    new Customer{ FirstName = "Syed", LastName="Abbas", Age = 23},
    new Customer{ FirstName = "Keith", LastName="Harris", Age = 59},
    new Customer{ FirstName = "David", LastName="Pelton", Age = 25},
    new Customer{ FirstName = "John", LastName="Peoples", Age = 37},
    new Customer{ FirstName = "Toni", LastName="Poe", Age = 29},
    new Customer{ FirstName = "Jeff", LastName="Price", Age = 74}
};
var result = customers.Where(cust => cust.LastName == "Poe");
```

## 排序数据

使用 **OrderBy**、**OrderByDescending**、**ThenBy** 和 **ThenByDescending** 扩展方法对数据进行排序

使用 **OrderBy** 和 **OrderByDescending** 扩展方法应用简单排序

```csharp
var sortedCustomers =
    customers.OrderBy(cust => cust.FirstName);
```

使用 **ThenBy** 和 **ThenByDescending** 扩展方法按多个键进行排序

```csharp
var sortedCustomers =
    customers.OrderBy(cust => cust.FirstName).
    ThenBy(cust => cust.Age);
```

### 关键点

如你所见，你可以筛选数据行并从类型中选择特定字段；你还可以按特定顺序返回数据。如果你熟悉 SQL，可能已使用过 Order By 子句。LINQ 通过 OrderBy、OrderByDescending、ThenBy 和 ThenByDescending 扩展方法提供类似功能。

> **注意：** 大多数扩展方法，例如 **Select**、**Where** 和 **OrderBy**，都是泛型方法。这意味着编译器会根据上下文确定要使用的类型，但如果存在潜在歧义，你偶尔可能需要指定适当的类型参数。

### 使用 OrderBy 和 OrderByDescending 扩展方法

OrderBy 和 OrderByDescending 扩展方法使你能够按特定字段以升序或降序对数据进行排序。与其他扩展方法类似，这两个方法都期望一个标识用于排序数据的字段或表达式的委托。

以下代码示例演示了如何使用 OrderBy 扩展方法按 FirstName 字段以升序对 Customer 对象数组进行排序。

```csharp
var sortedCustomers = 
    customers.OrderBy(cust => cust.FirstName);
```

以下代码示例演示了如何使用 OrderByDescending 扩展方法按 FirstName 字段以降序对 Customer 对象数组进行排序。

```csharp
var sortedCustomers =
    customers.OrderByDescending(cust => cust.FirstName);
```

### 使用 ThenBy 和 ThenByDescending 扩展方法

虽然 OrderBy 和 OrderByDescending 扩展方法使你能够执行基本排序，但有时你可能希望在同一语句中执行其他排序。OrderBy 和 OrderByDescending 扩展方法返回一个 IOrderedEnumerable 对象，该对象公开两个其他扩展方法：ThenBy 和 ThenByDescending 扩展方法。ThenBy 和 ThenByDescending 扩展方法使你能够为初始排序键值相同的数据指定其他排序键。

以下代码示例演示了如何使用 OrderBy 和 ThenBy 扩展方法。该示例使用 OrderBy 方法按 FirstName 字段对结果进行排序，然后使用 ThenBy 方法按 Age 字段对记录进行排序。

```csharp
var sortedCustomers =
    customers.OrderBy(cust => cust.FirstName).
    ThenBy(cust => cust.Age);
```

ThenByDescending 扩展方法使你能够应用其他降序排序序列，如以下代码示例所示。

```csharp
var sortedCustomers =
    customers.OrderByDescending(cust => cust.FirstName).
    ThenByDescending(cust => cust.Age);
```

### 问题：你会使用哪个扩展方法将字符串数组降序排列？





## 对数据进行分组和执行聚合计算

```
Console.WriteLine(
    "Count:{0}\tAverage age:{1}\tLowest:{2}\tHighest:{3}",
    customers.Count(),
    customers.Average(cust => cust.Age),
    customers.Min(cust => cust.Age),
    customers.Max(cust.Age));
```

```
var customersGroupedByAgeRange = customers.GroupBy( ... );
```

```
Console.WriteLine("{0}",
    customers.Select(cust => cust.Age).Distinct().Count());
```

## 关键点

LINQ 提供了多种方法，可用于对可枚举集合计算聚合结果。这些方法包括 Aggregate、Count、Max 和 Min。Average、Max 和 Min 方法可以接受一个委托，用于指定要计算聚合值的字段。Count 方法可以接受一个委托，用于指定要评估的谓词，并且仅当谓词返回 true 时才包含某个项。但是，通常会直接使用 Count 方法来确定集合中的总行数，并且经常省略此委托（所有聚合方法都有重载）。

以下代码示例演示了如何在 Customer 对象数组上使用每种方法。该示例显示客户总数以及平均年龄、最小年龄和最大年龄。

```
IEnumerable<Customer> customers = new[]
{
    new Customer{ FirstName = "Luka", LastName="Abrus", Age = 41},
    new Customer{ FirstName = "Syed", LastName="Abbas", Age = 23},
    new Customer{ FirstName = "Keith", LastName="Harris", Age = 59},
    new Customer{ FirstName = "David", LastName="Pelton", Age = 29},
    new Customer{ FirstName = "John", LastName="Peoples", Age = 37},
    new Customer{ FirstName = "Toni", LastName="Poe", Age = 29},
    new Customer{ FirstName = "Jeff", LastName="Price", Age = 74}
};
Console.WriteLine(
"Count:{0}\tAverage age:{1}\tLowest:{2}\tHighest:{3}",
customers.Count(), customers.Average(cust => cust.Age),
customers.Min(cust => cust.Age), customers.Max(cust.Age));
```

## 对数据进行分组

您可以直接针对可枚举集合执行聚合计算，但通常您可能希望为不同的数据组计算聚合值；例如，您可能希望确定特定年龄范围内有多少客户。您可以使用 **GroupBy** 扩展方法将可枚举集合划分为组。**GroupBy** 方法需要一个委托，用于指示如何对数据进行分组；委托方法返回一个选择器，所有对该选择器具有相同值的项都将放在同一组中。然后，您可以对每个组执行聚合方法。

**GroupBy** 方法返回的值是实现 **IGrouping** 接口的对象的可枚举集合。**IGrouping** 接口表示具有共同键值的项的集合，您可以使用 **Key** 属性访问此键。

以下代码示例使用 **GroupBy** 方法将客户按年龄分组。然后，该示例显示每个组中的客户总数以及标识该组的选择器。请注意，选择器的值可通过组的 **Key** 属性获取。该代码示例使用此键对组进行排序，并且还将键作为输出的一部分显示。

```
var customersGroupedByAgeRange = customers.GroupBy(cust =>
{
if (cust.Age < 20)
return "age < 20";

if (cust.Age >= 20 && cust.Age < 40)
return "age >= 20 and < 40";

if (cust.Age >= 40 && cust.Age < 60)
return "age >= 40 and < 60";
if (cust.Age >= 60)
return "age >= 60";

return "Error";
}};
foreach (var cust in
    customersGroupedByAgeRange.OrderBy(cust => cust.Key))
{
    Console.WriteLine("{0}\t{1}", cust.Key, cust.Count());
}
```

此代码生成的结果类似于以下代码示例。

| age >= 20 and < 40 | 4 |
| age >= 40 and < 60 | 2 |
| age >= 60 | 1 |

## 在聚合计算中消除重复项

Count 或 Average 等聚合方法在其计算中包含每个匹配项。但是，有时您可能希望从这些计算中丢弃任何重复值。以下代码示例中的查询计算 customers 数组中找到的年龄数量。

```
Console.WriteLine("{0}", customers.Select(cust => cust.Age).Count());
```

如果两个或多个客户具有相同的年龄，则该年龄将被计算两次。您可以在执行聚合之前使用 Distinct 扩展方法来消除重复值，如以下代码示例所示。

```
Console.WriteLine("{0}",
    customers.Select(cust => cust.Age).Distinct().Count());
```

## 问题：在以下代码示例中，结果对象包含什么？

```
IEnumerable<Customer> customers = new[]
{
    new Customer{ FirstName = "Luka", LastName="Abrus", Age = 41},
    new Customer{ FirstName = "Syed", LastName="Abbas", Age = 23},
    new Customer{ FirstName = "Keith", LastName="Harris", Age = 59},
    new Customer{ FirstName = "David", LastName="Pelton", Age = 41},
    new Customer{ FirstName = "John", LastName="Peoples", Age = 23},
    new Customer{ FirstName = "Toni", LastName="Poe", Age = 29},
    new Customer{ FirstName = "Jeff", LastName="Price", Age = 33}
};
var result = customers.Count(cust => cust.LastName.StartsWith("P"));
```

## 从不同数据集中连接数据

LINQ 提供了 **Join** 扩展方法，用于将不同数据源中保存的数据连接起来以执行复合查询

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_343_0.png)

```
var customersAndCompanies = customers.Join(
    companies,
    custs => custs.CompanyName,
    comps => comps.CompanyName,
    (custs, comps) =>
    new { custs.FirstName, custs.LastName, comps.Country});
```

## 关键点

只要两个集合都有共同的逻辑键字段，您就可以将不同集合中保存的数据连接起来以执行复合查询。LINQ 提供了 Join 扩展方法以实现此目的。

例如，以下代码示例声明两个数组。第一个数组包含多个客户，包括他们的名、姓、年龄以及雇用他们的公司名称。第二个数组包含多个公司，包括公司名称和公司所在的国家。

```
IEnumerable<Customer> customers = new[]
{
    new Customer{ FirstName = "Luka", LastName="Abrus", Age = 41,
    CompanyName = "Contoso"},
    new Customer{ FirstName = "Syed", LastName="Abbas", Age = 23,
    CompanyName = "Fabrikam"},
    new Customer{ FirstName = "Keith", LastName="Harris", Age = 59,
    CompanyName = "Contoso"},
    new Customer{ FirstName = "David", LastName="Pelton", Age = 41,
    CompanyName = "Contoso"},
    new Customer{ FirstName = "John", LastName="Peoples", Age = 23,
    CompanyName = "Contoso"},
    new Customer{ FirstName = "Toni", LastName="Poe", Age = 29,
    CompanyName = "Fabrikam"},
    new Customer{ FirstName = "Jeff", LastName="Price", Age = 23,
    CompanyName = "Fabrikam"}
};
IEnumerable<Company> companies = new[]
{
    new Company{CompanyName = "Contoso", Country = "United Kingdom"},
    new Company{CompanyName = "Fabrikam", Country = "United States"}
};
```

使用 **Join** 扩展方法，您可以派生一个可枚举集合，该集合包含 **customers** 和 **companies** 数组中的数据，并按 **CompanyName** 字段进行连接。

## 使用 Join 扩展方法连接多个数据集

要使用 **Join** 扩展方法，请提供以下参数：

- 要与之连接的可枚举集合。
- 用于标识 **Select** 扩展方法所识别的公共字段的方法。
- 用于标识用于连接不同数据集的公共键字段的方法。
- 用于标识从 **Join** 扩展方法返回的可枚举结果集中所需字段的方法。

以下代码示例演示了如何使用 **Join** 扩展方法按 **CompanyName** 字段连接 **customers** 和 **companies** 数组，并显示客户的名、姓以及客户所在的国家。

```
var customersAndCompanies = customers.Join(
companies, custs => custs.CompanyName, comps => comps.CompanyName,
(custs, comps) =>
new { custs.FirstName, custs.LastName, comps.Country});
foreach (var item in customersAndCompanies)
{
Console.WriteLine(item);
}
```





Join 方法返回一个 IQueryable 集合，你可以将其与其他 LINQ 扩展方法（例如 Select、Where 和 OrderBy）配合使用。

问题：在以下代码示例中，result 对象包含什么？

```
IEnumerable<CellPhone> phones = new[] {
    new CellPhone { ID = 1, Make="...", Model="...", NetworkID=1},
    new CellPhone { ID = 2, Make="...", Model="...", NetworkID=1},
    new CellPhone { ID = 3, Make="...", Model="...", NetworkID=2},
};

IEnumerable<CellPhoneNetwork> networks = new[] {
    new CellPhoneNetwork { ID =1, Name="..."},
    new CellPhoneNetwork { ID =2, Name="..."}
};

var result = phones.
    Select(p => p).
    Join(networks,
    p => p.NetworkID,
    n => n.ID,
    (p, n) => new { p.Make, p.Model, n.Name });
```

## 使用 C# LINQ 查询运算符

LINQ 查询运算符提供类似于 SQL 子句的简写语法

```
IEnumerable<string> customerLastNames =
    customers.Select(cust => cust.LastName);
```

```
IEnumerable<string> customerLastNames =
    from cust in customers
    select cust.LastName;
```

每个 LINQ 扩展方法都有对应的查询运算符

```
var customersOver25 = from cust in customers
    where cust.Age > 25 select cust;
...
var sortedCustomers = from cust in customers
    orderby cust.FirstName select cust;
...
var customersGroupedByAge = from cust in customers
    group cust by cust.Age;
```

### 关键点

在 System.Linq 命名空间中定义的 LINQ 扩展方法和类型非常强大，但语法可能相当繁琐，并且容易引入难以发现和纠正的微妙错误。

C# 的设计者认识到这一事实，并通过一系列作为 C# 语言一部分的 LINQ 查询运算符，提供了使用 LINQ 的替代方法。LINQ 查询运算符提供类似于 SQL 子句的简写语法；这些运算符公开与等效扩展方法相同的功能。在编译时，简写语法会被编译为使用 LINQ 扩展方法的等效代码。

例如，你已经了解了如何使用 Select 扩展方法从 Customer 对象数组中投影姓氏列表，如以下代码示例所示。

```
IEnumerable<string> customerLastNames =
    customers.Select(cust => cust.LastName);
```

但是，你可以使用 from、in 和 select 查询运算符来实现相同的结果，如以下代码示例所示。

```
IEnumerable<string> customerLastNames =
from cust in customers
select cust.LastName;
```

查询运算符方法更加直观，更易于遵循。你可以将此语句读作“从客户集合中的客户记录，选择 LastName 字段。”

> **注意：** 如果你熟悉 SQL，请注意 LINQ 查询中子句的顺序不同；from 子句始终位于 select 子句之前。

与扩展方法一样，你可以利用匿名类型并派生新实体来存储原始数据集中的字段子集。以下代码示例展示了如何使用查询运算符和匿名类型。

```
var custs =
from cust in customers
select new { cust.FirstName, cust.LastName };
```

## LINQ 扩展方法与 C# LINQ 查询运算符

每个 LINQ 扩展方法都有对应的查询运算符。以下列表比较了 Where、OrderBy、GroupBy 和 Join 扩展方法的语法，并显示了等效的查询运算符：

- 以下代码示例说明了 Where 扩展方法和 where 查询运算符。

```
[Where extension method example]
var customersOver25 =
customers.Where(cust => cust.Age > 25);
```

```
[where query operator example]
var customersOver25 =
from cust in customers
where cust.Age > 25
select cust;
```

**注意：** 当你使用查询运算符时，**select** 子句是必需的。前面的示例使用 **select** 子句来检索每个匹配 **Customer** 对象中的完整字段集。

- 以下代码示例说明了 OrderBy 扩展方法和 orderby 查询运算符。

```
[OrderBy extension method example]
var sortedCustomers =
    customers.OrderBy(cust => cust.FirstName);
```

```
[orderby query operator example]
var sortedCustomers =
    from cust in customers
    orderby cust.FirstName
    select cust;
```

- 以下代码示例说明了 GroupBy 扩展方法和 groupby 查询运算符。

```
[GroupBy extension method example]
var customersGroupedByAge = customers.GroupBy(cust => cust.Age);
```

```
[groupby query operator example]
var customersGroupedByAge =
    from cust in customers
    group cust by cust.Age;
```

- 以下代码示例说明了 Join 扩展方法和 join 查询运算符。

```
[Join extension method example]
var customersAndCountries =
    customers.Join(
    companies,
    cust => cust.CompanyName,
    comp => comp.CompanyName,
(cust, comp) => new
{
    cust.FirstName,
    cust.LastName,
    comp.Country
});
```

```
[join query operator example]
var customersAndCountries1 =
    from cust in customers
    join comp in companies
    on cust.CompanyName equals comp.CompanyName
    select new {cust.FirstName, cust.LastName, comp.Country};
```

你还可以对使用查询运算符的 LINQ 查询返回的结果执行聚合计算。使用 LINQ 查询运算符的查询返回可枚举结果集。要使用 Count、Max、Min 和 Distinct 等聚合方法，必须将 LINQ 查询括在括号中，然后应用相应的方法。以下代码示例展示了如何在使用查询运算符的简单查询中使用 Count 扩展方法。

```
var customerCount =
    (from cust in customers
    select cust).Count();
```

你可以采用相同的方法来处理其他汇总扩展方法。以下列表提供了如何将 Max、Min 和 Distinct 扩展方法与查询运算符一起使用的示例：

- 以下代码示例说明了如何使用 Max 扩展方法获取最年长客户的年龄。

```
var maxAge =
    (from cust in customers
    select cust.Age).Max();
```

- 以下代码示例说明了如何使用 Min 扩展方法获取最年轻客户的年龄。

```
var minAge =
    (from cust in customers
     select cust.Age).Min();
```

- 以下代码示例说明了如何使用 Distinct 扩展方法获取所有可能年龄的列表，并删除重复值。

```
var possibleAges =
    (from cust in customers
     select cust.Age).Distinct();
```

问题：在以下代码示例中，两个查询是否等效？

```
IEnumerable<double> payments =
    new[] { 232.12, 8378.53, 66.01, 4312.11, 156.00 };

var queryOperatorResult =
    (from payment in payments
     where payment > 100 && payment < 500
     select payment).Max();

var extensionMethodResult =
    payments.Where(payment => payment > 100 && payment < 500).Max();
```

## 补充阅读

有关 LINQ 查询运算符的更多信息，请参阅 [LINQ 查询语法与方法语法 (C#) 页面](http://go.microsoft.com/fwlink/?LinkId=192980)。

## 查询的延迟和提前求值

你的应用程序不会在执行 LINQ 查询时构建集合

此策略称为延迟求值。

```
var usCompanies = from a in companies
where String.Equals(a.Country, "United States")
select a.CompanyName;
.......................................... Data not retrieved yet
foreach (string name in usCompanies)
{
.......................................... Data retrieved now
Console.WriteLine(name);
}
```

你可以通过使用 ToList 和 ToArray 等扩展方法来强制提前求值查询

提前求值会创建数据的静态副本

### 关键点

当你使用 LINQ 定义可枚举集合时，无论是使用 LINQ 扩展方法还是使用查询运算符，应用程序都不会在执行 LINQ 扩展方法或查询运算符时构建集合；数据仅在你遍历集合时才会被检索。这意味着，在执行 LINQ 查询后但在检索查询标识的数据之前，原始集合中的数据可能会发生变化；你始终会获取最新的数据。例如，以下代码示例中的查询定义了一个美国公司的可枚举集合。

```
var usCompanies = from a in companies
where String.Equals(a.Country, "United States")
select a.CompanyName;
```

companies 数组中的数据不会被检索，where 子句中指定的任何条件也不会被求值，直到你遍历 usCompanies 集合，如以下代码示例所示。





```
foreach (string name in usCompanies)
{
    Console.WriteLine(name);
}
```

如果你在定义 **usCompanies** 集合之后、遍历集合之前修改了 **companies** 数组中的数据（例如，如果你添加了一家位于美国的新公司），你将看到这些新数据。这种策略称为延迟求值。

你也可以强制提前对 LINQ 查询求值并生成一个静态、缓存的集合。此集合是原始数据的副本，如果集合中的数据发生更改，该集合不会随之更改。LINQ 提供 **ToList** 方法来构建包含数据缓存副本的静态 **List** 对象，如下面的代码示例所示。

```
var usCompanies = from a in companies.ToList()
    where String.Equals(a.Country, "United States")
    select a.CompanyName;
```

这一次，当你定义查询时，公司列表是固定的。如果你向 **companies** 数组添加更多美国公司，在遍历 **usCompanies** 集合时将看不到它们。LINQ 还提供 **ToArray** 方法，将缓存的集合存储为数组。

**问题：** 在你的应用程序中，你构建一个 LINQ 查询以从数据库中检索所有员工记录。在代码中，在 LINQ 查询之后，你添加一个 **foreach** 语句来遍历每条记录。你开始调试并逐过程执行 LINQ 查询，然后在进入 **foreach** 语句之前暂停。接着，你更改数据库中某个员工记录。最后，你返回到 Microsoft Visual Studio® 调试器并继续逐语句进入 **foreach** 语句。当你遍历结果时，你对员工记录所做的更改是否可见？

### 其他阅读材料

有关 LINQ 查询和延迟求值的详细信息，请参阅 [LINQ 查询简介 (C#)](http://go.microsoft.com/fwlink/?LinkId=129281) 页面。

### 第 2 课

构建动态 LINQ 查询和表达式

- 什么是动态 LINQ 查询？
- 什么是表达式树？
- 表达式类型
- 在运行时获取类型信息
- 编译和运行动态 LINQ 查询

使用 LINQ，你可以从应用程序代码中查询数据，而无需担心基础数据源的实现。但是，使用静态 LINQ 查询时，你必须在编译应用程序时提供要执行的查询的详细信息。你也可以动态构建 LINQ 查询。这种方法使你能够通过将查询塑造为应用程序用户指定的精确要求来优化查询。

本课介绍如何使用 .NET Framework 中 **System.Linq.Expressions** 命名空间中的类型来构建动态 LINQ 查询。

### 目标

完成本课后，你将能够：

- 解释动态 LINQ 查询的目的。
- 描述表达式树，并说明如何使用它们来构建 lambda 表达式以构建动态 LINQ 查询。
- 说明如何使用反射来获取类型的元数据，以便在动态 lambda 表达式中使用。
- 描述表达式类型。
- 生成并编译动态 lambda 表达式，并在 LINQ 查询中使用它。

### 什么是动态 LINQ 查询？

### 静态查询非常强大，但要求你在编译时知道查询内容

- 静态查询：
- 始终迫使你编写所有可能的查询
- 有时需要大量你可能永远不会执行的不必要代码
- 有时通过使用复杂的条件语句来隐藏 Bug

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_355_0.png)

### 动态查询比静态查询更强大，因为它们使你能够在运行时构建查询

- 动态查询使你能够：
- 根据提供的参数构建单个查询
- 根据用户要求生成查询
- 仅编写必要的代码
- 减少潜在 Bug 的数量

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_355_1.png)

### 关键点

LINQ 提供了一种非常强大的机制，使你能够将应用程序的业务逻辑与检索应用程序所用数据所需的逻辑分离开来。在大多数情况下，你可以使用静态 LINQ 查询，但也可能存在这样的情况：直到运行时才知道各种查询条件、所需数据的顺序，甚至要检索的数据。例如，查询的形式可能取决于用户输入或其他处理的结果。

例如，你可能需要查询一个存储学生考试结果的数据库表。该表可能包含存储学生姓名、测试名称以及该学生测试分数的字段。使用这种简单方案，你可以开发一个应用程序来查询数据库并对数据应用筛选器。你可以使用静态 LINQ 执行简单查询。

但是，假设你需要使应用程序更加灵活。例如，你可能希望根据学生在一项或多项测试中达到特定分数范围来筛选结果，并按一组键对其进行排序（按测试名称、分数、学生姓名或任何组合升序/降序排列）。

在某些情况下，你可能希望从数据库中检索所有三个字段，但在其他情况下，你可能只对字段的子集感兴趣。一种选择是编写多个查询，然后使用 if 语句或 switch 语句来选择要使用的查询；但是，你必须编写大量代码，并且这种方法会增加引入 Bug 的风险。另一种选择是将所有数据检索到内存中的集合中，然后以编程方式从该集合中获取相应数据，但这种方法也可能容易出错，并且背离了使用 LINQ 的初衷。

使用动态 LINQ 查询有助于解决此问题。开发动态 LINQ 查询时，你会以表达式树的形式构建查询的表示形式，在运行时编译表达式树，然后运行它。查询随后将准确表示用户的需求，而无需开发多个查询或手动处理内存中的数据。

**问题：** 什么时候可能会使用动态 LINQ 查询而不是静态 LINQ 查询？

### 什么是表达式树？

表达式树通常包含多个表达式，这些表达式在求值时会形成一个动态查询

表达式树为开发 lambda 表达式提供了灵活的语法

构建表达式树时，必须将每个表达式分解为单独的项

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_357_0.png)

### 关键点

表达式树是一种数据结构，表示查询使用的表达式。简单表达式可能是一个简单的常量，或对变量或对象属性的引用。你可以将表示简单表达式的树组合成涉及运算符的更复杂的树。例如，考虑表达式 x > 3。此表达式由两个较小的表达式（对象 o 的成员变量 x 和常量 3）组成，它们使用大于运算符组合成一个更大的表达式。下图显示了可视化该表达式的方式。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_357_1.png)

此表达式对应的表达式树由引用 o 对象中 x 字段的 MemberExpression 对象和表示常量值 3 的 ConstantExpression 对象组成；这些对象组合成一个 BinaryExpression 对象，该对象使用大于运算符对它们进行比较。从该结构可以看出，表达式树天生具有递归性。表达式树可以表示常量或成员，也可以使用运算符将表达式树组合在一起。例如，下图中的表达式树表示表达式 o.x > 3 && o.y < 6。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_358_0.png)

表达式树为开发可用作 LINQ 查询一部分的表达式提供了一种非常灵活的机制。你可以构建表示 lambda 表达式的表达式树，然后在 LINQ 查询中引用此 lambda 表达式。你可以在运行时编译表示 lambda 表达式的表达式树，然后以与普通 lambda 表达式相同的方式调用此表达式。

问题：如何扩展下图中的树以满足表达式 (o.x > 3 && o.y > 6) || (o.y > 20)？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_358_1.png)

### 其他阅读材料

有关表达式树的详细信息，请参阅 [表达式树 (C# 和 Visual Basic)](http://go.microsoft.com/fwlink/?LinkId=192982) 页面。





## 表达式类型

| 类 | 说明 |
|---|---|
| Expression 类 | 提供用于创建其他表达式对象的静态方法 |
| BinaryExpression 类 | 表示带有二元运算符的表达式 |
| ConstantExpression 类 | 表示表达式中的常量引用 |
| MemberExpression 类 | 表示对成员的引用，例如类型中的属性 |
| UnaryExpression 类 | 表示表达式中的一元运算 |
| Expression<TDelegate> 类 | 表示 Lambda 表达式 |

## 关键点

表达式树中的每个节点都是一个表达式对象。.NET Framework 类库中的 System.Linq.Expressions 命名空间定义了表达式类型，你可以使用这些类型来表示任何有效的 C# 表达式。所有这些类型都继承自 System.Linq.Expressions 命名空间中的 Expression 类。

> 注意：如果你开发 Windows® Presentation Foundation (WPF) 应用程序，应当注意 WPF 定义了一个 Expression 类型。你需要使用 System.Linq.Expressions 命名空间中的 Expression 类型，因此为该命名空间创建别名并使用别名可以避免歧义。

以下代码示例演示如何为名为 Expressions 的 System.Linq.Expressions 命名空间添加别名。

```
using Expressions = System.Linq.Expressions;
```

## 使用 Expression 类组合表达式

你可以使用相应的表达式类型来构建简单表达式。然后，可以使用 Expression 类将这些简单表达式组合成更复杂的表达式。Expression 类是一种抽象类型，充当各种表达式类型的父类。Expression 类还提供大量静态工厂方法，可使用 C# 语言中提供的任何运算符将表达式组合到新的表达式树中。例如，Expression.Add 工厂方法接受两个 Expression 对象，并生成一个新的表达式树，该树使用加法运算符 (+) 将它们组合在一起。

> 注意：以下部分介绍一些常用的表达式类型以及用于构造它们的静态工厂方法。System.Linq.Expressions 命名空间中还有许多其他表达式类型可用。

## BinaryExpression 类

BinaryExpression 类表示使用二元运算符（例如 +、-、> 或 <）来组合子表达式的表达式。Expression.Add、Expression.Subtract、Expression.GreaterThan 和 Expression.LessThan 等方法返回 BinaryExpression 对象。以下代码示例演示如何创建用于添加两个值的 BinaryExpression 对象。

```
// Assume that expression1 and expression2 are expression tree objects.
BinaryExpression myExp = Expression.Add(expression1, expression2);
```

## ConstantExpression 类

你可以使用 ConstantExpression 类来表示常量值。要创建 ConstantExpression 对象，请使用 Expression.Constant 静态方法。必须将值（以及可选的作为 System.Type 对象的类型）作为参数提供给 Constant 方法。请注意，可以使用 typeof 运算符来返回类型的类型。

以下代码示例演示如何为整数值 5 定义 ConstantExpression 表达式。

```
ConstantExpression constant = Expression.Constant(5, typeof(int));
```

## MemberExpression 类

MemberExpression 类使你能够引用对象的属性或字段。例如，可以使用 MemberExpression 对象来表示二元表达式 x.member > 20 中的 x.member 表达式。

要创建 MemberExpression 类的实例，请使用 Expression 类的静态 MakeMemberAccess 方法。MakeMemberAccess 方法接受两个参数：一个是以 Expression 对象形式引用包含该成员的对象，另一个是以 System.Reflection.MemberInfo 对象形式引用成员本身。表示该对象的 Expression 对象可以是传递给 Lambda 表达式的参数的引用（此内容将在本主题后面介绍），也可以是 Constant 表达式（如果需要引用在 Lambda 表达式外部创建的对象）。

> 注意：可以使用反射来创建表示对象成员的 MemberInfo 对象。使用反射获取成员引用的内容将在下一主题中介绍。

以下代码示例演示如何创建 MemberExpression 对象以访问名为 myData 的 MyType 类型对象的属性。

```
// Assume that the propertyInfo object is a valid instance of the
// MemberInfo class that references a field that the MyType type
// exposes.

MyType myData = ...;

MemberExpression member = Expression.MakeMemberAccess(
    Expression.Constant(myData), propertyInfo);
```

偶尔，你可能需要访问类型的静态成员。在这种情况下，可以将 null 指定为 MakeMemberAccess 方法的第一个参数，而不是引用对象的特定实例。以下代码示例演示如何创建 MemberExpression 对象以访问静态属性。

```
// Assume that the propertyInfo object is a valid instance of the
// MemberInfo object that references a static property of a type.
MemberExpression staticProperty =
    Expression.MakeMemberAccess(null, propertyInfo);
```

## UnaryExpression 类

UnaryExpression 类表示基于一元运算的表达式，即仅作用于单个参数的运算。一元运算的示例是对值取负。要创建对值取负的一元表达式，请使用 Expression 类的静态 Negate 方法，如以下代码示例所示。

```
// Assume that the parameter is a valid ParameterExpression object.
Expressions.UnaryExpression negation =
Expressions.Expression.Negate(parameter);
```

还可以使用以下方法来创建 UnaryExpression 对象：

- ArrayLength。此方法创建一个表达式，用于返回作为参数提供的一维数组的长度。
- Convert。此方法创建一个表达式，用于将第一个参数指定的对象转换为由第二个参数（System.Type 对象）指定的类型。
- ConvertChecked。此方法创建一个表达式，用于将第一个参数指定的对象转换为由第二个参数（System.Type 对象）指定的类型，并对转换执行溢出检查。
- Negate。此方法创建一个表达式，用于对表达式的值取负。
- NegateChecked。此方法创建一个表达式，用于对表达式的值取负并检查数值溢出。
- Not。此方法创建一个表达式，用于对参数执行按位 NOT 运算。
- Quote。此方法创建一个表达式，用于返回参数类型的常量值。
- TypeAs。此方法创建一个表达式，用于执行显式引用或装箱转换，如果转换失败则返回 null。
- UnaryPlus。此方法创建一个表达式，用于执行一元加运算。

## 生成 Lambda 表达式

Lambda 表达式包含两个主要元素：参数列表和主体。主体可以基于涉及这些参数的计算返回一个值。例如，以下代码示例显示了一个采用名为 x 的单个参数的 Lambda 表达式。Lambda 表达式的主体是基于此参数的二元表达式。

```
x => x > 2
```

你可以使用泛型 Expression<TDelegate> 类型来构建表示 Lambda 表达式的表达式树。TDelegate 类型参数应引用与 Lambda 表达式签名匹配的委托。在此示例中，可以使用 Func<int, int, bool>，它表示采用单个整数参数并返回布尔值的委托。

你可以使用 Expression.Parameter 方法来构建表示 Lambda 表达式参数的表达式树。此方法需要参数类型和名称作为参数。然后，可以构建引用此参数并执行指定计算的 BinaryExpression 对象。最后，可以使用泛型 Expression.Lambda 方法将这两个表达式树组合成 Lambda 表达式，并将 Lambda 表达式引用的委托类型指定为类型参数。以下代码示例演示如何为前面代码示例中的 Lambda 表达式生成表达式树。

```
Expression<Func<int, bool>> lambda = null;
ParameterExpression pe = Expression.Parameter(typeof(int), "x");
ConstantExpression two = Expression.Constant(2, typeof(int));
BinaryExpression body = Expression.GreaterThan(pe, two);
lambda = Expression.Lambda<Func<int, bool>>(body, pe);
Console.WriteLine(lambda.ToString());
```

以下代码示例显示此代码生成的输出。

```
x => (x > 2)
```

问题：如何定义一个表达式来检查名为 x 的成员是否等于常量值 24？





## 其他阅读材料

有关 System.Linq.Expressions 命名空间中的表达式类型的详细信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192983 的 System.Linq.Expressions 命名空间页面。

有关 Expression 类的详细信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192984 的 Expression 类页面。

## 在运行时获取类型信息

> 开发表达式树时，不能直接使用 C# 对象的属性
>
> 必须使用反射来访问对象类型和成员
> - 使用 Type 类表示对象的类型
> - 使用 MemberInfo 类表示成员
>
> Type stringType = typeof(string);
> MemberInfo stringLength = stringType.GetProperty("Length");
>
> 表示字符串类型
> 表示 Length 成员

## 关键点

C# 编译器强制实施类型安全，如果代码不是类型安全的，则会生成编译器错误。使用表达式树时，在构造表达式后、对其求值前会在运行时检查类型安全。某些 Expression 方法（例如 MakeMemberAccess）要求你提供所引用成员的类型信息。其他方法（例如 Expression.Constant 和 Expression.Parameter）要求你提供表达式中涉及的常量或参数的类型信息。可以使用反射动态获取此类型信息。

## System.Type 类型

获取类型信息的最简单方法是使用 typeof 运算符。此运算符以类型作为参数，并返回包含描述该类型的详细元数据的 System.Type 对象。公共语言运行时 (CLR) 可以使用此元数据执行类型检查。

使用反射获取类型信息是一项计算开销较大的操作。如果只需引用一次类型，可以内联使用 typeof 关键字；但是，如果需要多次引用同一类型，则应创建 Type 类型的实例并使用该实例。

以下代码示例演示如何创建 Type 类型的实例来表示字符串类型。

```
Type stringType = typeof(string);
```

然后可以引用 stringType 对象来指定 ParameterExpression 对象的类型，如以下代码示例所示。

```
ParameterExpression param = Expression.Parameter(stringType, "data");
```

## MemberInfo 类型

Type 类使你能够引用类型；但是，你通常需要访问对象中的成员，而不是对象本身。要引用类型的成员，可以使用 MemberInfo 类。MemberInfo 类定义在 System.Reflection 命名空间中。要创建 MemberInfo 对象，需使用 Type 类公开的实例方法。这些方法数量众多，包括 GetField 和 GetProperty，可用于获取类型公开的字段和属性的信息。其中许多方法要求你以字符串形式指定成员名称。但是，请注意，如果提供无效的成员名称，该方法将返回 null。

以下代码示例演示如何创建 MemberInfo 对象来表示字符串对象的 Length 属性。可以将 stringLength 对象用作 MakeMemberAccess 方法的 MemberInfo 参数，并构建一个比较字符串长度与特定值的表达式树。

```
Type stringType = typeof(string);
MemberInfo stringLength = stringType.GetProperty("Length");
string data = "Hello, World!";
MemberExpression length = Expression.MakeMemberAccess(
    Expression.Constant(data), stringLength);
ConstantExpression maxLength = Expression.Constant(25);
BinaryExpression compareLength = Expression.GreaterThanOrEqual(
    length, maxLength);
Console.WriteLine(compareLength.ToString());
```

以下代码示例显示此代码生成的输出。

```
("Hello, World!".Length >= 25)
```

问题：在表示字符串类型的 Type 类实例上调用 GetProperty 方法并将字符串 "ToString" 作为参数提供，结果是什么？

## 编译和运行动态 LINQ 查询

可以使用 **Expression<TDelegate>** 类公开的 **Compile** 实例方法，将 lambda 表达式树编译为可执行的 lambda 表达式

```
Expression<Func<int, bool>> expressionTree =
Expression.Lambda<Func<int, bool>>(expression, parameter);
Func<int, bool> myDelegate = null;
myDelegate = expressionTree.Compile();
```

可以将 **Compile** 方法用作 LINQ 扩展方法的参数

```
var bankAccounts = accounts.Where(expressionTree.Compile());
```

可以使用 **Compile** 方法返回的 **TDelegate** 对象的 **DynamicInvoke** 方法来调用 lambda 表达式

```
bool response = expressionTree.Compile().DynamicInvoke();
```

## 关键点

表达式树只是一种数据结构。要在运行时使用表达式树，必须对其进行编译。可以通过使用 Expression<TDelegate> 类型的 Compile 方法来实现这一点。

Compile 方法接受表示 lambda 表达式的表达式树，并返回可调用的 TDelegate 对象。如果 lambda 表达式定义了 LINQ 查询的一个元素，只需遍历查询返回的结果即可运行该表达式。

注意：不局限于在 LINQ 查询中使用动态 lambda 表达式；可以在任何可使用普通静态 lambda 表达式的地方使用动态构造的 lambda 表达式。在这些情况下，要运行动态 lambda 表达式，可以使用 Compile 方法返回的 TDelegate 对象的 DynamicInvoke 方法。

以下代码示例演示如何动态构建 LINQ 查询的完整示例，以及运行时将看到的结果。该示例遍历 List<TestScore> 集合中保存的 TestScore 对象。它检索分数超过 50 的所有测试分数，并按字母顺序显示这些分数候选人的姓名。

```
class TestScore
{
    public int Score { get; set; }
    public string Name { get; set; }
}
```

```
... List<TestScore> scores = new List<TestScore>()
{
    new TestScore(Score=90, Name="Mike"),
    new TestScore(Score=60, Name="Louise"),
    new TestScore(Score=85, Name="Antony"),
    new TestScore(Score=100, Name="Richard"),
    new TestScore(Score=45, Name="Jason"),
    new TestScore(Score=35, Name="Tom"),
    new TestScore(Score=96, Name="Chris"),
    new TestScore(Score=26, Name="Adam"),
    new TestScore(Score=71, Name="Charles"),
    new TestScore(Score=91, Name="Alison"),
    new TestScore(Score=34, Name="John"),
};
```

/* 以下代码生成的 LINQ 查询等效于以下查询：

```
var passes = scores.Where(testResult => testResult.Score > 50).
    OrderBy(testResult => testResult.Name).
    Select(testResult => testResult.Name);
```

请注意，此查询涉及三个 lambda 表达式：

- 1. Where 方法的 lambda 表达式接受 TestScore 对象并返回布尔值。
- 2. OrderBy 方法的 lambda 表达式接受 TestScore 对象并返回字符串（用于排序的数据）。
- 3. Select 方法的 lambda 表达式接受 TestScore 对象并返回字符串（候选人姓名）。 */

```
// Build the lambda expression for the Where method:
// testResult => testResult.Score > 50
Type testScoreType = typeof(TestScore);
```

```
ParameterExpression testResultParam =
    Expression.Parameter(testScoreType, "testResult");
MemberInfo scoreProperty = testScoreType.GetProperty("Score");
```

```
MemberExpression valueInScoreProperty =
    Expression.MakeMemberAccess(testResultParam, scoreProperty);
ConstantExpression fifty = Expression.Constant(50, typeof(int));
BinaryExpression scoreGreaterThanFifty =
    Expression.GreaterThan(valueInScoreProperty, fifty);

Expression<Func<TestScore, bool>> whereExpression =
    Expression<Func<TestScore, bool>>.Lambda<Func<TestScore, bool>>
    (scoreGreaterThanFifty, testResultParam);
```

```
// Build the lambda expression for the OrderBy method:
// testResult => testResult.Name
MemberInfo nameProperty = typeof(TestScore).GetProperty("Name");
MemberExpression valueInNameProperty =
    Expression.MakeMemberAccess(testResultParam, nameProperty);

Expression<Func<TestScore, string>> orderByExpression =
    Expression<Func<TestScore, string>>.Lambda
    <Func<TestScore, string>>
    (valueInNameProperty, testResultParam);
```

```
// Build the lambda expression for the Select method:
// testResult => testResult.Name
Expression<Func<TestScore, string>> selectExpression =
    Expression<Func<TestScore, string>>.Lambda
    <Func<TestScore, string>>
    (valueInNameProperty, testResultParam);
```

```
// Compile the lambda expressions, starting with the Where expression.
IEnumerable<TestScore> passingScores =
    scores.Where(whereExpression.Compile());

// Now append the OrderBy expression.
passingScores = passingScores.OrderBy(orderByExpression.Compile());

// Finally, add the Select expression.
IEnumerable<string> passes = passingScores.Select
    (selectExpression.Compile());

// Run the query and display the results.
foreach (var pass in passes)
{
    Console.WriteLine(pass);
}
```

以下代码示例显示此代码生成的输出。





## 附加阅读

有关使用表达式树构建动态查询的详细信息，请参阅位于 http://go.microsoft.com/fwlink/?LinkId=192985 的“如何：使用表达式树构建动态查询 (C# 和 Visual Basic)”页面。

### 实验：使用 LINQ 查询数据

- 练习 1：使用 LINQ 查询运算符
- 练习 2：构建动态 LINQ 查询

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：60 分钟**

### 目标

完成本实验后，你将能够：

- 使用 LINQ 查询运算符从可枚举集合中检索数据。
- 使用表达式树和 LINQ 扩展方法构建动态 LINQ 查询。

### 简介

在本实验中，你将使用 LINQ 查询运算符从集合中检索数据。随后，你将学习如何动态构建 LINQ 查询并对其进行优化以获得更好的性能。

### 实验设置

对于本实验，你将使用可用的虚拟机环境。在开始本实验之前，你必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
  - 用户名：Student
  - 密码：Pa$$w0rd

### 实验场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_374_0.png)

Fabrikam, Inc. 生产一系列高灵敏度测量设备，这些设备可以反复测量对象并捕获数据。

Fabrikam, Inc. 拥有大量分析应用程序来分析数据。这些数据存储在各种测量设备生成的文件中。但是，许多应用程序中的逻辑非常复杂，应用程序本身也难以使用。你被要求构建一个更易于使用的应用程序来分析一组特定数据的结果：梁应力测试结果。

此数据包含以下字段：

- 测试日期。
- 记录测试时的温度。
- 施加到梁上的应力。
- 该应力引起的梁的挠度。

此应用程序必须使用户能够根据其指定的条件筛选要查看的数据。

### 练习 1：使用 LINQ 查询运算符

在本练习中，你将编写一个使用 LINQ 查询运算符来检索和显示数据的程序。数据以二进制文件形式提供。应用程序将把这些数据读入 BinaryTree 对象，并显示一个 WPF 窗口，使用户能够指定查看数据的条件。窗口随后将按日期顺序从 BinaryTree 对象中获取并显示所有匹配的数据。

本练习的主要任务如下：

- 1. 打开初始解决方案。
- 2. 声明变量以指定应力数据文件名和 Tree 对象。
- 3. 添加方法以读取测试数据。
- 4. 使用 BackgroundWorker 对象读取测试数据。
- 5. 定义 LINQ 查询。
- 6. 执行查询。
- 7. 使用 BackgroundWorker 对象运行查询。
- 8. 显示结果。
- 9. 测试解决方案。

### 任务 1：打开初始解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 14\Snippets 文件夹导入代码片段。
- 4. 打开 E:\Labfiles\Lab 14\Ex1\Starter 文件夹中的 StressDataAnalyzer 解决方案。
- 5. 检查 StressDataAnalyzer 应用程序的用户界面 (UI)。请注意应用程序的以下功能：
  - 应力测试数据由应力测试设备生成。数据存储在二进制数据文件中，当应用程序开始运行时，此应用程序会从此文件读取数据。应用程序使用 Tree 对象将数据保存在内存中。
  - UI 包含两个主要区域。上方区域使用户能够指定匹配应力数据的条件。下方区域显示数据。

应力测试数据条件如下：

- i. 执行测试的日期。
- ii. 执行测试时的温度。
- iii. 测试期间施加的应力。
- iv. 施加应力后产生的挠度。

每个条件都使用滑块控件指定为一个范围。

选择要匹配的条件后，用户单击“显示”以生成 LINQ 查询，并从内存中的 Tree 对象获取匹配数据并显示结果。

### 任务 2：声明变量以指定应力数据文件名和 Tree 对象

- 1. 查看任务列表。
- 2. 在任务列表中，找到“TODO - 声明文件名和树变量”任务，然后双击该任务。该任务位于 `DataAnalyzer.xaml.cs` 类中。
- 3. 删除“TODO - 声明文件名和树变量”注释，然后添加代码以声明以下变量：
  - a. 名为 stressDataFilename 的私有常量 `string` 对象。使用字符串 `E:\Labs\Lab 14\StressData.dat` 初始化该对象。这是存储应力数据的数据文件的名称。
  - b. 基于 `TestResult` 类型的名为 stressData 的私有 `Tree` 对象。此 `Tree` 对象将保存从应力数据文件读取的数据。将此对象初始化为 null。

`TestResult` 类型是一个结构体，包含以下四个字段，对应每个应力测试记录的数据结构：

- `TestDate`。这是一个 `DateTime` 字段，包含执行应力测试的日期。
- `Temperature`。这是一个 `short` 字段，包含执行测试时的温度（以开尔文为单位）。
- `AppliedStress`。这是另一个 `short` 字段，指定测试期间施加的应力（以千牛顿 (kN) 为单位）。
- Deflection。这是另一个 short 字段，指定施加应力时梁的挠度（以毫米 (mm) 为单位）。

TestResult 类型实现了 IComparable 接口。测试数据的比较基于 Deflection 字段的值。

### 任务 3：添加方法以读取测试数据

- 1. 在任务列表中，找到“TODO - 添加方法以读取 StressData 文件的内容”任务，然后双击该任务。
- 2. 删除“TODO - 添加方法以读取 StressData 文件的内容”注释，然后添加名为 ReadTestData 的以下代码示例中的方法。此方法从文件读取应力数据并填充 Tree 对象。你无需完全理解此方法的工作原理，因此可以手动输入此代码，也可以使用 Mod14ReadTestData 代码片段。

```
private void ReadTestData()
{
    // Open a stream over the file that holds the test data.
    using (FileStream readStream =
        File.Open(stressDataFilename, FileMode.Open))
    {
        // The data is serialized as TestResult instances.
        // Use a BinaryFormatter object to read the stream and
        // deserialize the data.
        BinaryFormatter formatter = new BinaryFormatter();
        TestResult initialNode =
            (TestResult)formatter.Deserialize(readStream);

        // Create the binary tree and use the first item retrieved
        // as the root node. (Note: The tree will likely be
        // unbalanced, because it is probable that most nodes will
        // have a value that is greater than or equal to the value in
        // this root node - this is because of the way in which the
        // test results are generated and the fact that the TestResult
        // class uses the deflection as the discriminator when it
        // compares instances.)
        stressData = new Tree<TestResult>(initialNode);

        // Read the TestResult instances from the rest of the file
        // and add them into the binary tree.
}
```



```csharp
while (readStream.Position < readStream.Length)
{
    TestResult data =
    (TestResult)formatter.Deserialize(readStream);
    stressData.Insert(data);
}
}
```

## 任务 4：使用 BackgroundWorker 对象读取测试数据

- 1. 在 Window_Loaded 方法中，添加代码以执行以下任务：
  - a. 创建名为 workerThread 的 BackgroundWorker 对象。
  - b. 配置 workerThread 对象；该对象不应报告进度或支持取消。

- 2. 在 Window_Loaded 方法中，为 workerThread.DoWork 事件添加事件处理程序。引发事件时，事件处理程序应调用 ReadTestData 方法。

- 3. 为 workerThread.RunWorkerComplete 事件添加事件处理程序。引发事件时，事件处理程序应执行以下任务：
  - a. 启用 displayResults 按钮。
  - b. 在 WPF 窗口底部状态栏的 statusMessage StatusBarItem 中显示消息“Ready”。

提示：设置状态栏项的 Content 属性以在该项中显示消息。

- 4. 在 Window_Loaded 方法末尾，添加代码以执行以下任务：
  - a. 异步启动 workerThread BackgroundWorker 对象。
  - b. 在 WPF 窗口底部状态栏的 statusMessage 项中显示消息“Reading Test Data...”。

## 任务 5：定义 LINQ 查询

- 1. 在任务列表中找到“TODO - 定义 LINQ 查询”任务，然后双击此任务。此任务位于 CreateQuery 方法中。

- 2. 使用定义名为 query 的 IEnumerable<TestResult> 对象的代码替换方法中的现有代码。使用 LINQ 查询初始化 query 变量，该查询检索 stressData 树中满足以下条件的所有 TestResult 对象。查询应按 TestDate 属性对返回值进行排序。查询应使用以下条件评估每个对象：

  - a. TestDate 属性的值大于或等于 dateStart 参数值。
  - b. TestDate 属性的值小于或等于 dateEnd 参数值。
  - c. Temperature 属性的值大于或等于 temperatureStart 参数值。
  - d. Temperature 属性的值小于或等于 temperatureEnd 参数值。
  - e. AppliedStress 属性的值大于或等于 appliedStressStart 参数值。
  - f. AppliedStress 属性的值小于或等于 appliedStressEnd 参数值。
  - g. Deflection 属性的值大于或等于 deflectionStart 参数值。
  - h. Deflection 属性的值小于或等于 deflectionEnd 参数值。

- 3. 在方法末尾，返回 query 对象。

- 4. 生成解决方案并更正任何错误。

## 任务 6：执行查询

- 1. 在任务列表中找到“TODO - 执行 LINQ 查询”任务，然后双击此任务。此任务位于 FormatResults 方法。此方法将 TestResult 对象的可枚举集合作为参数，并生成包含格式化 TestResult 对象列表的字符串。该参数是 CreateQuery 方法返回的项。遍历此列表将运行 LINQ 查询。

- 2. 删除“TODO - 执行 LINQ 查询”注释，然后向 FormatResults 方法添加代码以执行以下任务：

  - 对查询返回的每个项，格式化并将每个项的详细信息追加到 builder StringBuilder 对象。每个项应采用双制表符分隔格式显示以下属性：

    - i. TestDate
    - ii. Temperature
    - iii. AppliedStress
    - iv. Deflection

- 3. 生成解决方案并更正任何错误。

## 任务 7：使用 BackgroundWorker 对象运行查询

- 1. 在任务列表中找到“TODO - 添加 BackgroundWorker DoWork 事件处理程序以调用查询操作”任务，然后双击此任务。此任务位于 DisplayResults_Click 方法。此方法调用 CreateQuery 方法以生成与用户指定的条件匹配的 LINQ 查询，然后使用名为 workerThread 的 BackgroundWorker 对象运行查询以生成和格式化结果。

- 2. 删除“TODO - 添加 BackgroundWorker DoWork 事件处理程序以调用查询操作”注释，然后为 workerThread.DoWork 事件定义事件处理程序。向事件处理程序添加代码以调用 FormatResults 方法，将 query 对象作为参数传递给该方法。将该方法返回的值存储在 DoWork 事件处理程序的 Result 参数中。

- 3. 生成解决方案并更正任何错误。

## 任务 8：显示结果

- 1. 在 DoWork 事件的事件处理程序下方，为 workerThread.RunWorkerComplete 事件添加事件处理程序。向事件处理程序添加代码以执行以下任务：

  - a. 使用 **RunWorkerComplete** 事件处理程序的 **Result** 参数的值更新 **results.Text** 属性。
  - b. 启用 **displayResults** 按钮。
  - c. 将 **statusMessage** 状态栏项更新为“Ready”。

- 2. 生成解决方案并更正任何错误。

## 任务 9：测试解决方案

- 1. 运行应用程序。

- 2. 单击 **Display**，并记录 **Display** 按钮旁边显示的 **Time (ms)** 值。

- 3. 再单击两次 **Display**。这些操作的时间可能低于初始查询所花的时间，因为各种内部数据结构已初始化。记录这些时间。

> **注意：** 显示的时间是使用 LINQ 查询获取数据所需的时间，而不是格式化和显示这些数据所花的时间。这就是为什么在检索数据后，“获取结果”消息会出现几秒钟的原因。

- 4. 查询完成后，检查窗口下方框中的内容。搜索应返回 40,641 个值。

- 5. 使用 **DatePicker** 和滑块控件将搜索条件修改为下表中的值，然后再次单击 **Display**。

| 条件 | 值 |
| :--- | :--- |
| 测试日期 | 从 02/01/2009 到 02/28/2009 |
| 温度 | 从 250 到 450 |

- 6. 查询完成后，检查窗口下方框中的内容。搜索应返回 1,676 个值。记录完成搜索所花的时间——该时间应少于在第 3 步中记录的时间。保留这些值以便在练习 2 中进行比较。

- 7. 关闭 Stress Data Analyzer 窗口，然后返回到 Visual Studio。

目前，对数据的任何搜索都使用所有四个条件——日期、温度、应用应力和挠度——而不考虑 UI 中指定的值。如果用户未更改任何条件的默认值，应用程序生成的 LINQ 查询仍然包含每个字段的条件。这效率相当低。但是，可以构建动态 LINQ 查询，以便仅根据运行时指定的条件生成自定义查询。您将在下一练习中实现此功能。

## 练习 2：构建动态 LINQ 查询

在本练习中，您将扩展 WPF 应用程序，使用户能够指定排序序列并限制检索的行数。您将修改应用程序以构建与用户规范匹配的动态 LINQ 查询，运行它，并显示结果。

本练习的主要任务如下：

- 1. 打开 StressDataAnalyzer 解决方案。
- 2. 为查询条件动态构建 lambda 表达式。
- 3. 为日期表达式树动态构建。
- 4. 为数值表达式树动态构建。
- 5. 合并表达式树。
- 6. 为 OrderBy 语句构建 lambda 表达式。
- 7. 检查 CreateQuery 方法。
- 8. 测试解决方案。

## 任务 1：打开 StressDataAnalyzer 解决方案

- 1. 在 E:\Labfiles\Lab 14\Ex2\Starter 文件夹中打开 StressDataAnalyzer 解决方案。
- 2. 查看任务列表。
- 3. 检查 StressDataAnalyzer 应用程序的修改后 UI。请注意应用程序的以下功能：



- UI 是练习 1 中使用的 UI 的扩展版本。用户可以通过使用复选框来指定要应用的条件。未选中的任何条件都不会包含在 LINQ 查询中。

- 用户可以通过在窗口的“Order By”部分选择相应的单选按钮来更改数据显示的顺序。

- 用户可以通过选择“Limit”复选框并使用滑块控件指定项目数量来限制查询返回的项目数。

## 任务 2：为查询条件动态构建 lambda 表达式

- 1. 在任务列表中，找到“TODO - Complete the BuildLambdaExpressionForQueryCriteria method”任务，然后双击该任务。该任务位于 BuildLambdaExpressionForQueryCriteria 方法中。

BuildLambdaExpressionForQueryCriteria 方法会从作为参数传入的值动态构建 lambda 表达式。共有 12 个参数，分为四组。dateRangeSpecified 参数是一个布尔值，用于指示用户是否在窗口中选择了日期条件，startDate 和 endDate 参数包含用户指定的开始日期和结束日期值。如果 dateRangeSpecified 参数为 false，则日期不会包含在匹配应力数据的条件中。其余参数适用相同的逻辑。

BuildLambdaExpressionForQueryCriteria 方法返回的值是一个 Expression 对象。Expression 类型将强类型化的 lambda 表达式表示为表达树形式的数据结构。类型参数是一个委托，用于指示 lambda 表达式的形式。在 BuildLambdaExpressionForQueryCriteria 方法中，lambda 表达式接受一个 TestResult 对象，并返回一个布尔值，用于指示是否应将此对象包含在运行 lambda 表达式生成的结果中。

此方法中的现有代码会创建一个名为 lambda 的 Expression 对象引用。您将添加代码，使用表示与 12 个参数指定的查询条件匹配的 lambda 表达式的表达树来填充此对象。如果用户未指定任何查询条件，则此方法返回 null 值。

> 注意：Expression 类型位于 System.Linq.Expressions 命名空间中。应用程序为该命名空间创建了一个名为 Expressions 的别名。在 WPF 应用程序中，如果不使用限定命名空间，则无法引用 Expression 类型，因为 WPF 程序集中也包含一个名为 Expression 的类型。

- 2. 删除“TODO - Complete the BuildLambdaExpressionForQueryCriteria method”注释，然后添加代码以执行以下任务：

- a. 为 TestResult 类型创建名为 testResultType 的 Type 引用

> 提示：以这种方式创建类型引用，使您可以多次引用对象类型，而无需反复调用 typeof 方法。与获取对象引用相比，typeof 方法是一种开销相对较大的方法。

- b. 使用 Expressions.Expression.Parameter 静态方法创建名为 itemBeingQueried 的 Expressions.ParameterExpression 对象。将 testResultType 引用指定为参数的类型，并使用字符串 "item" 作为参数的名称。

> 提示：作为方法调用第二个参数传递的字符串定义了 lambda 表达式如何引用正在查询的对象。在此示例中，生成的表达式的一部分将类似于 "item.TestDate > startDate"。

- 3. 向方法添加代码以创建以下 Expressions.BinaryExpression 对象；每个对象的初始值应为 null：

- a. dateCondition

- b. temperatureCondition

- c. appliedStressCondition

- d. deflectionCondition

您将使用与传入方法的参数匹配的查询条件来填充这些表达式对象。然后，您将把这些表达式对象组合在一起，形成完整的 lambda 表达式树。

- 4. 向方法添加代码以调用 BuildDateExpressionBody 方法，并将结果存储在 dateCondition 对象中。将以下值作为参数传递给方法调用：

- a. dateRangeSpecified

- b. startDate

- c. endDate

- d. testResultType

- e. itemBeingQueried

> 注意：BuildDateExpressionBody 方法返回一个 BinaryExpression 对象，用于根据 startDate 和 endDate 值检查应力测试数据。您将在下一个任务中更新 BuildDateExpressionBody 方法。

- 5. 向方法添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 temperatureCondition 对象中。将以下值作为参数传递给方法调用：

- a. temperatureRangeSpecified

- b. fromTemperature

- c. toTemperature

- d. testResultType

- e. 包含值 "Temperature" 的字符串

- f. itemBeingQueried

> 注意：BuildNumericExpressionBody 方法也会返回一个 BinaryExpression 对象，该对象将构成动态 LINQ 查询的一部分。在此情况下，此查询部分检查的数据将包含数值数据，而不是 DateTime 值，并且正在检查的字段名为 Temperature。您将在实验的后面部分更新 BuildNumericExpressionBody 方法。

- 6. 向方法添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 appliedStressCondition 对象中。将以下值作为参数传递给方法调用：

- a. appliedStressRangeSpecified

- b. fromStressRange

- c. toStressRange

- d. testResultType

- e. 包含值 "AppliedStress" 的字符串

- f. itemBeingQueried

- 7. 向方法添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 deflectionCondition 对象中。将以下值作为参数传递给方法调用：

- a. deflectionRangeSpecified

- b. fromDeflection

- c. toDeflection

- d. testResultType

- e. 包含值 "Deflection" 的字符串

- f. itemBeingQueried

- 8. 向方法添加代码以调用 BuildLambdaExpressionBody 方法，并将结果存储在名为 body 的新 Expressions.Expression 对象中。将 dateCondition、temperatureCondition、appliedStressCondition 和 deflectionCondition 对象作为参数传递给该方法。

> 注意：BuildLambdaExpressionBody 方法接受四个表达式对象，每个对象都会对 TestResult 对象中的单个属性进行求值，并将它们组合成一个完整的 lambda 表达式，以对用户指定条件的所有属性进行求值。您将在实验的后面部分完成 BuildLambdaExpressionBody 方法。

- 9. 向方法添加代码以调用 Expression.Lambda 泛型方法，并将响应存储在 lambda 对象中。Expression.Lambda 方法应从 body Expression 对象中的 lambda 表达式主体和 itemBeingQueried ParameterExpression 对象构建 lambda 表达式。将委托类型 Func<TestResult, bool> 指定为方法的类型参数。

> 提示：静态 Expression.Lambda 方法构建一个表示完成的 lambda 表达式的表达树，包括表达式正在查询的数据。

- 10. 生成项目并更正任何错误。

## 任务 3：动态构建日期表达式树

- 1. 在任务列表中，找到“TODO - Complete the BuildDateExpressionBody method”任务，然后双击该任务。该任务位于 BuildDateExpressionBody 方法中。

此方法中的现有代码定义了一个名为 dateCondition 的 BinaryExpression 对象。该对象将用于返回对日期值进行求值的表达树。然后，该方法会检查 dateRangeSpecified 参数是否为 true。您将向此条件语句添加代码，以构建与以下代码示例中的条件等效的表达树。

```
item.TestDate >= startDate && item.TestDate <= endDate
```

如果用户未指定任何日期条件，则此方法返回一个 null 表达树。

- 2. 删除“TODO - Complete the BuildDateExpressionBody method”注释，然后添加代码以创建名为 testDateProperty 的新 MemberInfo 对象。调用 GetProperty 方法以生成从 testResultType 类型参数中检索 TestDate 属性的代码。将字符串 "TestDate" 作为参数传递给 GetProperty 方法。

- 3. 向方法添加代码以创建名为 testDateMember 的 MemberExpression 对象。使用调用 Expression.MakeMemberAccess 方法返回的值填充该对象，将 itemBeingQueried 参数和 testDateProperty 值作为参数传递给该方法。

> 注意：MemberExpression 对象是表示访问正在查询的对象的属性的表达式。在此情况下，该对象表示 item.TestDate 属性。

- 4. 添加代码以创建名为 lowerDate 的 Expressions.ConstantExpression 对象，并使用调用 Expressions.Constant 方法返回的结果填充该对象。将 startDate 参数作为参数传递给方法调用。

> 注意：ConstantExpression 对象是表示对常量值求值结果的表达式。在此情况下，该对象表示 startDate 变量中的值。




- 5. 添加代码以创建名为 lowerDateCondition 的 Expressions.BinaryExpression 对象，并使用调用 Expressions.Expression.GreaterThanOrEqual 方法的结果填充该对象。将 testDateMember 和 lowerDate 对象作为参数传递给方法调用。

Note: GreaterThanOrEqual 方法生成一个二元表达式，它将 testDateMember 对象（表示表达式中的“this.startDate”部分）和 lowerDate 对象（表示表达式中的“startDate”部分）组合起来，以生成表达式“this.startDate >= startDate”的树。

- 6. 使用在步骤 4 和 5 中看到的相同原则，添加代码以执行以下任务：

  - a. 通过将 endDate 参数作为参数传递给方法调用，创建名为 upperDate 的 ConstantExpression 对象。
  - b. 通过调用 Expression.LessThanOrEqual 方法，创建名为 upperDateCondition 的 BinaryExpression 对象。将 testDateMember 和 upperDate 对象作为参数传递给方法调用。

Note: 此代码应构建日期计算表达式的第二部分，表示“endDate <= testDateMember”。

- 7. 添加代码以将 lowerDate 和 upperDate ExpressionTree 对象中的表达式组合成单个布尔表达式树，如果两个条件都为真则返回 true，否则返回 false；调用 Expressions.Expression.AndAlso 静态方法将表达式组合在一起，并将结果存储在 dateCondition 对象中。

Note: Expressions.Expression.AndAlso 方法将您刚刚创建的两个离散表达式，“Item.TestDate >= startDate”和“Item.TestDate <= endDate”组合成一个 BinaryExpression 对象，该对象表示表达式“Item.TestDate >= startDate && Item.TestDate <= endDate”。

- 8. 生成项目并修正任何错误。

## Task 4: 动态构建数值表达式树

- 1. 在任务列表中，找到 TODO - Complete the BuildNumericExpressionBody method 任务，然后双击此任务。此任务位于 BuildNumericExpressionBody 方法中。

  此方法中的现有代码定义了名为 booleanCondition 的 BinaryExpression 对象。该对象将用于返回基于短整数值计算条件的表达式树。您将向此条件语句添加代码，以构建等效于以下代码示例中的表达式的表达式树，其中 propertyName 表示 propertyName 参数的值。

```
item.PropertyName >= lowerRange && item.PropertyName <= upperRange
```

- 2. 删除 TODO - Complete the BuildNumericExpressionBody method 注释，然后通过执行以下任务添加代码以生成表达式的前半部分：

  - a. 创建名为 testProperty 的新 MemberInfo 对象。调用 GetProperty 方法以生成代码，从 testResultType 类型参数中检索 propertyName 参数指定的属性。
  - b. 创建名为 testMember 的 MemberExpression 对象，表示访问 testProperty 对象指定的属性；调用静态 Expression.MakeMemberAccess 方法，将 itemBeingQueried 参数和 testProperty 对象作为参数传递。
  - c. 通过调用 Expression.Constant 方法，创建名为 lowerValue 的 ConstantExpression 对象。将 lowerRange 参数作为参数传递给方法调用。
  - d. 创建名为 lowerValueCondition 的 BinaryExpression 对象，它将 testMember 和 lowerValue 表达式对象组合为 GreaterThanOrEqual 二元表达式。

> Hint: 您的代码应构建目标表达式的前半部分，表示 "item.PropertyName >= lowerRange"，其中 PropertyName 表示 propertyName 参数的值。您的代码应使用与生成 Task 3 中表达式时类似的语法

- 3. 添加代码以通过执行以下任务生成目标表达式的后半部分：

  - a. 通过调用静态 `Expression.Constant` 方法，创建名为 `upperValue` 的 `ConstantExpression` 对象。将 `upperRange` 参数作为参数传递给方法调用。
  - b. 创建名为 `upperValueCondition` 的 `BinaryExpression` 对象，它将 `testMember` 和 `upperValue` 表达式对象组合为 `LessThanOrEqual` 二元表达式。

**Hint:** 您的代码应构建目标表达式的后半部分，表示 "`item.PropertyName <= upperRange`"，其中 `PropertyName` 表示 `propertyName` 参数的值。您的代码应再次使用与生成 Task 3 中表达式时类似的语法。

- 4. 在方法末尾，添加代码以将 `booleanCondition` 对象设置为使用静态 `Expressions.Expression.AndAlso` 方法将 `lowerValueCondition` 和 `upperValueCondition` 表达式组合起来的表达式。

- 5. 生成项目并修正任何错误。

## Task 5: 组合表达式树

- 1. 在任务列表中，找到 TODO - Complete the `BuildLambdaExpressionBody` method 任务，然后双击此任务。此任务位于 `BuildLambdaExpressionBody` 方法中。

  此方法采用四个参数，定义用户可以输入的每个可能条件的表达式树。如果缺少任何条件，则相应的表达式树为 null。此方法的目的是将这些表达式树组合在一起，形成一个包含用户输入的所有条件的总体表达式树。

  此方法中的现有代码创建名为 `body` 的 `Expression` 对象。该对象将包含形成 LINQ 查询主体的组合二元表达式。如果用户未指定任何条件，则 `body` 对象将被分配为包含布尔常量 `true` 的表达式树。此表达式树会检索所有项。

- 2. 删除 TODO - Complete the `BuildLambdaExpressionBody` method 注释，然后添加代码以检查 `dateCondition` 参数是否为 null。如果不是，请将 `body` 对象设置为 `dateCondition` 表达式树。

- 3. 添加代码以检查 `temperatureCondition` 参数是否为 null，如果不是，请执行以下任务：

  - a. 如果 `body` 对象为 null，请将 `body` 对象设置为 `temperatureCondition` 表达式树。
  - b. 如果 `body` 对象不为 null，请使用静态 `Expressions.Expression.AndAlso` 方法将 `body` 对象中的表达式树与 `temperatureCondition` 参数中的表达式树组合起来。将结果分配给 `body` 对象。

- 4. 重复步骤 3 中的逻辑，并将 `appliedStressCondition` 参数定义的表达式树添加到 `body` 表达式树中。

- 5. 重复步骤 3 中的逻辑，并将 `deflectionCondition` 参数定义的表达式树添加到 `body` 表达式树中。

- 6. 生成项目并修正任何错误。

## Task 6: 为 OrderBy 语句构建 Lambda 表达式

- 1. 在任务列表中，找到 TODO - Create the type reference and ParameterExpression in the BuildLambdaExpressionForOrderBy method 任务，然后双击此任务。此任务位于 BuildLambdaExpressionForOrderBy 方法中。

  此方法的目的是构建一个表达式，以指定应重新生成数据的顺序。此方法的参数是 OrderByKey 枚举的一个值。此枚举作为应用程序的一部分定义，包含以下值：ByDate、ByTemperature、ByAppliedStress、ByDeflection 和 None。以下代码示例显示此方法生成的 Lambda 表达式的形式。

```
item => item.Property
```

  在此示例中，`Property` 引用 `TestResult` 类型中与传递到方法的参数对应的属性。如果用户未指定排序键，此方法将返回 null 值。

- 2. 删除 TODO - Create the type reference and ParameterExpression in the BuildLambdaExpressionForOrderBy method 注释，然后向方法添加代码，通过执行以下任务创建定义 Lambda 表达式参数的 ParameterExpression 对象：



注意：您需要创建对 TestResult 对象的类型引用，并且 Lambda 表达式应引用该对象项。

- a. 使用 typeOf 运算符并将 TestResult 对象作为参数传递，创建名为 testResultType 的类型引用。
- b. 使用静态 Expressions.Expression.Parameter 方法创建名为 itemBeingQueried 的 ParameterExpression 对象。将 testResultType 对象和包含文本 "item" 的字符串作为参数传递给该方法。
- 3. 在 BuildLambdaExpressionForOrderBy 方法中，将 TODO - 创建 MemberExpression 和 MemberInfo 对象的注释替换为执行以下任务的代码：
- a. 创建名为 sortKey 的 MemberExpression 对象，并将此对象初始化为 null。
- b. 创建名为 property 的 MemberInfo 对象，并将此对象初始化为 null。
- 4. 将 TODO - 计算 orderByKey 参数以确定要排序的属性的注释替换为用于计算 orderByKey 参数的代码。使用 testResultType 变量的 GetProperty 方法生成代码，以从指定为 Lambda 表达式参数的项中检索相应的属性值。将结果存储在 property 变量中。下表列出了根据 orderByKey 参数的值要使用的每个属性的名称。

| orderByKey 值 | 要使用的 testResultType 属性 |
|---|---|
| ByDate | "TestDate" |
| ByTemperature | "Temperature" |
| ByAppliedStress | "AppliedStress" |
| ByDeflection | "Deflection" |

注意：在 BuildLambdaExpressionForOrderBy 方法开头附近，一个条件语句阻止该方法在 orderByKey 参数的值为 OrderByKey None 时执行此代码；因此，您不需要检查此值。

- 5. 将 TODO - 构造指定 OrderBy 字段的表达式的注释替换为代码，该代码从 itemBeingQueried 变量指定的项中检索 property 变量指定的值。为此，请调用静态 Expressions.Expression.MakeMemberAccess 方法，并将 itemBeingQueried 表达式树和 property 对象作为参数传递给此方法。
- 6. 将 TODO - 创建 UnaryExpression 对象以将 sortKey 对象转换为 ValueType 的注释替换为代码，通过调用静态 Expressions.Expression.Convert 方法创建名为 convert 的新 UnaryExpression 对象。将 sortKey 对象和 ValueType 类型的类型作为参数传递给方法调用。此步骤是必要的，因为可能的排序键都是值类型，并且必须将其转换为 ValueType 对象才能使排序正确运行。
- 7. 将 TODO - 创建 OrderBy Lambda 表达式的注释替换为代码，使用静态 Expression.Lambda 泛型方法将包含排序键的转换后一元表达式与 itemBeingQueried 变量组合为 Lambda 表达式。将类型 Func<TestResult, ValueType> 指定为 Lambda 方法的类型参数；生成的 Lambda 表达式将 TestResult 对象作为参数并返回 ValueType 对象。
- 8. 生成项目并更正任何错误。

## 任务 7：检查 CreateQuery 方法

- 在任务列表中，找到 TODO - 检查 CreateQuery 方法任务，然后双击此任务。此任务位于 CreateQuery 方法中。

此方法是 Lambda 表达式生成的起点。该方法接受参数，指示 Lambda 表达式应包含哪些查询条件以及每个条件的上限和下限。

该方法首先调用 BuildLambdaExpressionForQueryCriteria 方法来构造包含查询条件的 Lambda 表达式。然后，它调用 BuildLambdaExpressionForOrderBy 方法来构造定义检索数据排序顺序的 Lambda 表达式。请注意，此时，如果用户未指定任何条件或未指定排序键，这些表达式中的任何一个仍可能为 null。

在该方法创建表达式对象后，它会创建一个基于 TestResult 类型的名为 query 的 IEnumerable 泛型集合，并使用 stressData 参数中的数据初始化该对象。

如果指定查询条件的 Lambda 表达式不为 null，则该方法将通过在集合上调用 Where LINQ 扩展方法来筛选 IEnumerable 集合中的数据。Where 方法的参数是包含查询条件的 Lambda 表达式。请注意，Expression<TDelegate> 对象的 Compile 方法将表达式树转换为 CLR 可执行的已编译 Lambda 表达式。

如果定义排序顺序的 Lambda 表达式不为 null，则该方法将使用 OrderBy LINQ 扩展方法将此 Lambda 表达式应用于 IEnumerable 集合。与之前一样，Compile 方法将定义排序键的表达式树转换为可使用 CLR 执行的代码。

如果用户指定查询应返回有限数量的行，则将使用用户指定的限制将 Take LINQ 扩展方法应用于 IEnumerable 集合。

最后，IEnumerable 集合将返回给调用方。请注意，此方法不运行 LINQ 查询。此操作发生在 DisplayResults_Click 方法中，当时代码调用 IEnumerable 集合的 Count 方法。

## 任务 8：测试解决方案

- 1. 运行应用程序。
- 2. 在应力数据分析器窗口中，单击 Display 以显示所有结果，不带查询条件、排序键或返回项数限制。记录执行查询所需的时间。

注意：此测试与您在第一个练习结束时执行的测试不同。在原始应用程序中，LINQ 查询使用了包含所有属性条件的 Lambda 表达式，而此测试不使用任何条件。因此，操作应更快。

- 3. 选择“测试日期”和“温度”复选框，将搜索条件修改为下表中的值，然后再次单击 Display。

| 条件 | 值 |
|---|---|
| 测试日期 | 从 02/01/2009 到 02/28/2009 |
| 温度 | 从 250 到 450 |

- 4. 查询完成后，检查窗口下方框中的内容。搜索应返回 1,676 个值，与练习 1 中的测试一样。但是，执行查询所需的时间应再次少于您在练习 1 中记录的时间。
- 5. 清除“测试日期”和“温度”复选框，然后选择“限制？”复选框。将限制值设置为 2,000，然后单击 Display。

请注意，当行数减少时，执行查询所需的时间会大幅减少。

- 6. 在“按...排序”部分中，选择“温度”，然后再次单击 Display。

请注意，当表达式中包含排序键时，表达式执行所需的时间会大幅增加。

- 7. 关闭应力数据分析器窗口，然后返回到 Visual Studio。
- 8. 关闭 Visual Studio。

## 实验室复习

### 复习问题

- 在实验室练习 1 中，应用程序对 LINQ 查询执行了延迟求值还是提前求值？
- 在练习 2 中，您使用哪个静态方法来构造表示完整 Lambda 表达式的表达式树？

### 复习问题

- 1. 在实验室练习 1 中，应用程序对 LINQ 查询执行了延迟求值还是提前求值？
- 2. 在练习 2 中，您使用哪个静态方法来构造表示完整 Lambda 表达式的表达式树？

### 模块复习与要点

- 复习问题
- 最佳实践

### 复习问题

- 1. 您将使用哪个查询运算符来在可枚举集合上实现筛选功能？
- 2. 您将使用哪个扩展方法来从可枚举集合中删除重复值？
- 3. 您如何强制对 LINQ 查询进行提前求值？
- 4. 您将在何种情况下在应用程序中使用表达式树？

### 使用 LINQ 的相关最佳实践

为您自己的工作场景补充或修改以下最佳实践：

- 使用 LINQ 查询，而不是手动编写自己的代码来检索数据，并帮助减少应用程序对数据源所用结构的依赖。





- 使用匿名类型来建模查询返回的数据，而不是创建新类型。

### 与使用动态 LINQ 相关的最佳实践

根据您自己的工作情况，补充或修改以下最佳实践：

- 在需要灵活性时使用动态 LINQ 查询，而不是开发多个查询变体，因为这可能会引入错误和重复代码。

- 使用 Type 和 MemberInfo 类来引用类型和类型成员。尽量少使用 typeof 关键字和 Get 方法（例如 GetProperty），以避免过多的性能问题。

## 模块 15

## 将 Visual C# 代码与动态语言和 COM 组件集成

内容：

- 第 1 课：将 Visual C# 代码与 Ruby 和 Python 集成 15-4
- 第 2 课：从 Visual C# 访问 COM 组件 15-19
- 实验：将 Visual C# 代码与动态语言和 COM 组件集成 15-36

### 模块概述

- 将 Visual C# 代码与 Ruby 和 Python 集成
- 从 Visual C# 访问 COM 组件

与其他技术的集成是 Microsoft® .NET Framework 的一项关键功能。.NET Framework 的早期版本允许您组合使用 .NET Framework 支持的编译器所编译的不同语言开发的组件。.NET Framework 4 现在支持集成使用动态语言构建的组件。这使您可以重复使用使用多种脚本语言构建的项目，这些语言从 Microsoft Visual C# 代码不易访问。

此外，.NET Framework 的早期版本一直允许您将组件对象模型 (COM) 服务和组件集成到托管应用程序中，尽管这需要很好地了解公共语言运行时 (CLR) 与 COM 环境运行方式之间的差异。C# 4.0 的新功能简化了调用 COM 组件的方式，因此在 Visual C# 应用程序中重复使用这些项目要容易得多。

本模块介绍如何将使用 Ruby 和 Python 等动态语言或 COM 等技术编写的代码集成到 C# 应用程序中。

### 目标

完成本模块后，您将能够：

- 将 Ruby 和 Python 代码集成到 C# 应用程序中。

- 从 C# 应用程序调用 COM 组件和服务。

### 第 1 课：将 Visual C# 代码与 Ruby 和 Python 集成

- 什么是动态语言运行时？
- 使用 **动态** 关键字
- 实例化 **动态** 对象
- 调用和使用 **动态** 对象
- 演示：从 Visual C# 调用 Python 代码

.NET Framework 使您能够构建可以组合使用不同语言和技术开发的组件和服务的解决方案。如果您构建 Visual C# 应用程序，此功能使您能够重复使用现有代码——您不必将此代码重写为 C# 组件和服务。.NET Framework 的早期版本通过 CLR 为 Visual C# 与 .NET Framework 支持的其他托管语言之间的简单集成提供了支持。例如，您可以在 Microsoft Visual Basic® 中编写一个类，将其编译为程序集，然后引用该程序集并在 Visual C# 应用程序中使用该类。Visual C# 应用程序不知道用于构建该类的语言。每种托管语言（Visual C#、Visual Basic、Microsoft Visual C++®、Microsoft Visual F# 等）的编译器都将使用这些语言编写的代码转换为公共中间语言 (CIL)。运行应用程序时，.NET Framework 运行时将 CIL 代码转换为机器指令并运行它们。

但是，并非所有现代计算机语言都是编译的。目前有大量脚本语言在运行时被解释。在 .NET Framework 的早期版本中，将使用这些语言编写的代码集成到 Visual C# 应用程序中并不容易。.NET Framework 4 通过动态语言运行时 (DLR) 解决了此问题。

### 目标

完成本课后，您将能够：

- 解释 DLR 的目的。

- 使用 **动态** 类型指定 DLR 应对对象执行晚期绑定。

- 实例化 **动态** 对象。

- 调用 **动态** 对象的方法并访问其属性，并将 **动态** 对象作为方法参数传递。

### 什么是动态语言运行时？

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_405_0.png)

### 关键点

C# 是一种强类型语言。创建变量时，您需要指定该变量的类型，并且只能调用该类型定义的方法和访问其成员。如果尝试调用类型未实现的方法，代码将无法编译。这很好，因为它可以在运行代码之前尽早捕获大量可能的错误。

但是，如果您想要将 Ruby 和 Python 等语言定义的对象（这些对象是解释而非编译到 C# 代码中的）纳入其中，强类型就会成为问题。Visual C# 编译器很难（甚至不可能）验证您在 Visual C# 代码中访问的任何成员是否存在于这些对象中。此外，如果您在 Ruby 或 Python 对象上调用方法，Visual C# 编译器无法检查您是否传递了正确数量的参数以及每个参数是否具有适当的类型。

还有一个问题。C# 和 .NET Framework 定义的类型大多与 Ruby 和 Python 使用的类型具有不同的内部表示形式。例如，如果您调用返回整数的 Ruby 方法，则该整数必须从 Ruby 使用的表示形式转换为 C# 期望的表示形式。如果您将整数作为参数从 C# 应用程序传递到 Ruby 方法，也会出现类似问题；该整数必须从 C# 表示形式转换为 Ruby 的表示形式。

在格式之间转换数据的过程称为封送处理，这是任何构建过调用 COM 组件的应用程序的开发人员都熟悉的问题。解决方案是使用中间层。在 .NET Framework 4 中，此中间层称为 DLR。

除了在语言之间封送处理数据之外，DLR 还提供强类型语言编译器提供的许多服务。例如，当您在 Ruby 或 Python 对象上调用方法时，DLR 会在运行时检查该方法调用是否有效。

DLR 不与特定语言集绑定；它实现了一种基于语言绑定器的架构。语言绑定器是插入 DLR 的组件，它了解如何在指定语言中调用方法，以及如何在语言和 .NET Framework 期望的不同格式之间封送处理和反序列化数据。绑定器还执行一定量的检查，例如验证对象是否公开了正在调用的方法以及参数和返回类型是否有效。

.NET Framework 4 为 IronPython、IronRuby、COM（可用于访问 COM 组件，例如 2007 Microsoft Office 系统中的组件）、Microsoft JScript® 以及 .NET Framework 本身提供了绑定器。

### 问题：DLR 的目的是什么？

### 补充阅读

有关 DLR 的更多信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=192986 上的动态语言运行时概述页面。

### 使用 **动态** 关键字

- 指定 C# 编译器应将类型检查推迟到运行时
- 在语法上类似于类型
- 在语义上，它定义一个对象

- `dynamic dynamicObject;`

- 使用 dynamic 引用类型只能在运行时确定的动态对象
- 动态变量随时可以保存任何类型

```
dynamic var1 = 99;
var1 = "Hello";
```

- 动态变量不可用 IntelliSense
- 代码将编译，但如果方法、运算符和属性不存在或拼写错误，可能会导致运行时错误

- `dynamic var2 = var1 * 5; // ? Will compile but may not run`

### 关键点

DLR 在运行时执行其工作。这意味着通过 DLR 引用的对象的任何类型检查都将推迟到应用程序执行时。

如何在 C# 应用程序中指示应以这种方式推迟对象的类型检查？答案在于 **动态** 关键字。

您使用 **动态** 关键字的方式与使用类型完全相同。例如，以下代码示例使用 **动态** 类型创建名为 **dynamicObject** 的变量。

```
dynamic dynamicObject;
```

应当注意，尽管您用于 **动态** 关键字的语法与在 Visual C# 中指定类型的语法相似，但不存在 **动态** 类型。此关键字所做的全部工作就是创建类型为 **对象** 的变量，但将类型检查推迟到运行时。您可以向此变量分配任何值，并尝试使用声明为 **动态** 的变量调用方法。At



运行时，DLR 使用相应的绑定器来验证您的代码、实例化对象、调用方法以及封送和反封送数据。

请注意，由于类型检查被推迟到运行时，Microsoft Visual Studio® 中的 Microsoft IntelliSense® 功能无法通过提供通过动态对象引用公开的成员名称来帮助您。如果您尝试调用无效方法或引用动态对象中不存在的字段，您将在运行时才会知道，届时它将抛出 RuntimeBinderException 异常。

当您在表达式中使用声明为 dynamic 的变量时，也适用同样的注意事项。以下代码示例将被编译，但如果 DLR 检测到引用的对象不支持 * 运算符，则可能无法运行。

```csharp
dynamic dynamicObject;
...
dynamicObject *= 2;
```

问题：var 关键字和 dynamic 关键字有什么区别？

## 补充阅读

有关 dynamic 关键字的更多信息，请参阅 [dynamic (C# 参考)](http://go.microsoft.com/fwlink/?LinkId=192987) 页面。

## 实例化动态对象

- 您不能使用 C# new 运算符来实例化动态对象
- 动态对象的运行时负责创建对象
- 一种常见的技术是为动态对象提供工厂方法，并通过 DLR 从 Visual C# 调用工厂方法

```python
class Customer:
    def __init__(self, id, name, telephone):
    ...
    def GetNewCustomer(id, name, telephone):
        return Customer(id, name, telephone)
```

- 要调用该方法，请启动动态对象的运行时，并调用定义该对象的脚本（详细信息会有所不同）

```csharp
dynamic pythonScript = Python.CreateRuntime().UseFile("Customer.py");
dynamic customer = pythonScript.GetNewCustomer(99, "Fred", "111");
```

## 关键点

相应的语言运行时创建和管理动态对象。DLR 充当 C# 应用程序使用的 CLR 与托管您使用的动态类型的运行时之间的桥梁。

当基于 .NET Framework 类型实例化对象时，您通常使用 new 运算符。new 运算符的目的是分配内存并调用构造函数以初始化对象。但是，new 运算符仅适用于托管类型。使用动态语言实现的对象在非托管空间中运行，并由特定于语言的运行时控制。例如，Python 运行时负责解析 Python 脚本中对 Python 对象的引用并实例化它们。因此，在大多数情况下，您必须提供一种 Visual C# 应用程序可用来实例化动态对象的机制。

一种常见的技术是提供工厂方法，以向调用环境隐藏对象创建的详细信息。以下代码示例显示了一个定义名为 Customer 的简单 Python 类的 Python 脚本。与许多动态脚本语言一样，Python 支持全局函数，即不是特定类成员的函数。以下脚本包含一个名为 GetNewCustomer 的全局函数，该函数创建 Customer 类的新实例并将其返回。GetNewCustomer 函数接受三个参数，这些参数将传递给 Customer 类中的构造函数（__init__ 函数）。__init__ 函数使用这些参数来填充名为 custID、custName 和 custTelephone 的三个字段。Customer 类还定义了一个名为 __str__ 的方法，该方法返回对象的字符串表示形式。

注意：__str__ 方法类似于 .NET Framework 中的 ToString 方法，每当 Python 方法尝试将对象作为字符串打印或显示时都会调用它。

```python
class Customer:
    def __init__(self, id, name, telephone):
        self.custID = id
        self.custName = name
        self.custTelephone = telephone

    def __str__(self):
        return str.format("ID: {0}\tName: {1}\tTelephone: {2}",
                          self.custID, self.custName, self.custTelephone)

def GetNewCustomer(id, name, telephone):
    return Customer(id, name, telephone)
```

C# 应用程序可以通过 DLR 调用 GetNewCustomer 函数，并指定客户 ID、名称和电话号码的值。DLR 将这些参数封送到 Python 运行时并调用 GetNewCustomer 方法。Python 运行时执行 GetNewCustomer 方法并创建 Customer 对象。当 GetNewCustomer 函数返回对 Customer 对象的引用时，DLR 将此引用反封送回 C# 应用程序。

## 访问动态语言的运行时

要通过 DLR 调用 GetNewCustomer 方法（或任何其他工厂方法），您必须向 DLR 提供有关所调用的动态语言和要使用的运行时绑定器的信息。实现此目的的技术取决于动态语言和绑定器的实现。

如果您使用 IronPython（一种集成到 .NET Framework 中并在 CodePlex 网站上提供的 Python 实现），您可以使用 IronPython.dll 程序集中的类型，通过 Python 类的静态 CreateEngine 方法创建 IronPython 运行时的实例。对 IronPython 运行时的引用将作为 ScriptEngine 对象返回（.NET Framework 提供 ScriptEngine 类型以启用对动态脚本语言的访问）。以下代码示例说明了这一点。

```csharp
ScriptEngine pythonEngine = Python.CreateEngine();
```

注意：要使用 Python 和 ScriptEngine 类型，必须添加对 IronPython 和 Microsoft.Scripting 程序集的引用。这些程序集位于 IronPython 安装文件夹中。

然后，您可以使用 ScriptEngine 对象的 ExecuteFile 方法来加载包含 Python 代码的脚本。例如，如果前面所示的 Customer 类在名为 Customer.py 的 Python 脚本中实现，您可以使用以下代码示例来加载此脚本。

```csharp
dynamic pythonScript = pythonEngine.ExecuteFile("Customer.py");
```

ExecuteFile 方法返回 ScriptScope 对象，但此代码将结果存储在 dynamic 对象中。ScriptScope 类型的主要目的是提供一个上下文来创建和调用动态对象，并充当托管代码进入 DLR 的入口点。您可以使用此对象来调用 Python 脚本中定义的函数，如以下代码示例所示，

```csharp
dynamic customer = pythonScript.GetNewCustomer(99, "Fred", "111");
```

注意：请记住，当您使用 dynamic 关键字时，编译器在生成应用程序时无法执行任何类型检查，而是将解析推迟到运行时。如果 pythonScript 变量声明为 ScriptScope 对象，则应用程序将无法生成，因为 ScriptScope 类型不包含名为 GetNewCustomer 的方法。

前面的代码示例说明了启动 Python 运行时的一种方法。作为替代方案，您可以使用 Python 类的静态 CreateRuntime 方法并调用 UseFile 方法来指定要运行的 Python 脚本的名称，如以下代码示例所示。

```csharp
dynamic pythonScript = Python.CreateRuntime().UseFile("Customer.py");
```

问题：为什么 .NET Framework 不为 dynamic 类型定义构造函数？

## 调用和使用动态对象

- 使用标准 C#“点”表示法来调用动态对象中的方法和访问属性

```csharp
dynamic customer = ...;
Console.WriteLine("ID: {0}\tName: {1}",
 customer.custID, customer.custName);
```

- 动态对象可以作为参数传递
- 遵循 C# 规则来解析对重载方法的引用

> DLR 的当前限制：
> 您不能在动态对象上调用扩展方法
> 您不能将 lambda 表达式作为参数传递给动态对象的方法

## 关键点

在前面主题中显示的代码示例中，GetNewCustomer 方法返回的值是对 Python Customer 对象的引用。请注意，此引用存储在声明为 dynamic 的变量中。您可以通过 DLR 使用普通 C#“点”表示法来调用此对象的方法和访问属性。以下代码示例显示 Customer 对象的 custID 和 custName 属性中的值。

```csharp
dynamic customer = pythonScript.GetNewCustomer(99, "Fred", "111");
...
Console.WriteLine("ID: {0}\tName: {1}",
 customer.custID, customer.custName);
```

## 将动态对象作为参数传递

在许多情况下，您也可以将 dynamic 对象作为参数传递给 C# 方法。但是，请注意，当您的代码运行时，DLR 可能会使用参数的动态确定类型来确定要运行哪个版本的方法（如果该方法是重载的）。在以下代码示例中，



TestClass 类提供了一个名为 TestMethod 的方法的重载版本；一个版本接受整数参数，另一个版本接受动态对象。

代码显示了对 TestMethod 方法的两次调用；两者都指定动态对象作为参数。但是，在第一种情况下，DLR 确定该参数实际上是整数，而不是对在其他地方定义的对象的引用，因此它遵循 Visual C# 重载解析规则并调用接受整数参数的 TestMethod 方法版本。在第二种情况下，参数不是整数，因此接受动态对象作为参数的 TestMethod 方法版本运行。

> 注意：以这种方式引用动态对象时，DLR 遵循一个明确定义的过程来确定类型。它首先检查对象，看它是否是 COM 组件；如果是，它将动态引用传递给 COM 对象。如果不成功，DLR 确定该对象是否是通过使用绑定器（例如 Python 或 Ruby 对象）访问的某些其他动态类型的引用。同样，如果是这种情况，该对象将作为动态引用传递。如果该对象不是 COM 组件或动态类型的引用，DLR 确定它必须是 .NET Framework 类型的引用，并使用一种称为反射的技术来确定其实际类型。然后 DLR 使用确定的类型来选择要调用的重载。

```
class TestClass
{
    public void TestMethod(int x)
    {
        Console.WriteLine("Parameter is an integer");
    }

    public void TestMethod(dynamic x)
    {
        Console.WriteLine("Parameter is dynamic");
    }
}

...

TestClass testObject = new TestClass();
dynamic data = 99;
testObject.TestMethod(data); // calls TestMethod(int x)
dynamic data2 = "Hello";
testObject.TestMethod(data2); // calls TestMethod(dynamic x)
```

重要的是要意识到，任何接受 *动态* 参数的方法都不能对该参数的实际类型或其包含的数据做出任何假设；你应该以处理 *对象* 参数的同样方式来处理 *动态* 参数。

## 动态对象的限制

DLR 的当前实现存在一些限制。具体来说，你不能通过 *动态* 引用调用扩展方法，也不能将匿名方法或 lambda 表达式作为参数传递给 *动态* 对象的方法。

问题：你认为为什么不能将 lambda 表达式作为参数传递给 *动态* 对象的方法？

## 演示：从 Visual C# 调用 Python 代码

在本演示中，你将看到如何：

- 从 Visual C# 引用 Python 脚本
- 在 Visual C# 中创建 Python 对象
- 从 Visual C# 调用 Python 方法

## 目标

在本演示中，你将看到如何：

- 从 Visual C# 引用 Python 脚本。
- 在 Visual C# 中创建 Python 对象。
- 从 Visual C# 调用 Python 方法。

## 演示步骤

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 1026A-GEN-DEV 虚拟机。
- 2. 打开 E:\\Demofiles\\Mod15 文件夹中的 Python 文件 CustomerDB.py。
- 3. 逐行查看代码。在 Python 文件中指出以下项目：
  - Customer 类。
  - CustomerDB 类。
  - GetNewCustomer 方法。
  - GetCustomerDB 方法。
- 4. 关闭 Python 文件。
- 5. 启动 Visual Studio。
- 6. 打开 E:\Demofiles\Mod15\PythonInteroperability 文件夹中的 PythonInteroperability 解决方案。
- 7. 显示项目的代码：
- 8. 逐行查看 Main 方法中的代码。
- 9. 显示解决方案使用的引用。
- 10. 生成并运行应用程序。
- 11. 关闭控制台窗口。
- 12. 关闭 Visual Studio。

### 第 2 课
### 从 Visual C# 访问 COM 组件

- 从 Visual C# 应用程序与 COM 进行互操作
- 创建 COM 互操作程序集
- 使用运行时可调用包装器实例化 COM 组件
- 调用 COM 对象上的方法
- 无需主互操作程序集进行部署

COM 是一项成熟的技术，现在有大量有用的 COM 组件可供使用。Microsoft 在 Windows® 操作系统中广泛使用 COM。同样，许多其他组织在 COM 上进行了大量投资。对大多数组织来说，使用 .NET Framework 重新实现基于 COM 组件的现有功能可能成本高昂且耗时。COM 组件在非托管空间中执行，但你可以使用 COM Interop 将这些组件集成到 .NET Framework 应用程序中。

## 目标

完成本课后，你将能够：

- 描述从 Visual C# 与 COM 进行互操作时可能出现的问题。
- 将 COM 互操作程序集添加到 Visual C# 应用程序中。
- 从 Visual C# 应用程序实例化 COM 对象。
- 将参数从 Visual C# 传递到 COM 对象公开的方法，并处理 COM 方法返回的值。
- 解释如何配置应用程序以启用不需要主互操作程序集 (PIA) 的部署。

## 从 Visual C# 应用程序与 COM 进行互操作

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_420_0.png)

## 关键点

Visual C# 代码使用 CLR 运行。COM 组件使用操作系统提供的设施在非托管环境中执行。要将 COM 组件纳入 Visual C# 应用程序，你必须执行以下任务：

- 实例化 COM 组件。为此，你必须请求操作系统创建非托管对象。
- 调用 COM 组件上的方法。COM 组件是面向对象的项目，它们公开可供你调用的方法。但是，COM 使用与 Visual C# 不同的一组数据类型，因此在调用 COM 对象上的方法时，你必须将所提供的参数从 Visual C# 使用的格式转换为 COM 所需的格式。同样，当 COM 方法可能返回值时，你必须准备好将此值从 COM 格式转换回 Visual C# 期望的格式。
- 在使用完 COM 组件后将其销毁。当你使用 Visual C# 创建托管对象时，CLR 会销毁它并回收其使用的资源。COM 对象在 CLR 的管辖范围之外运行，因此你必须显式销毁它们。

幸运的是，.NET Framework 提供了可以简化这些任务的工具。你可以使用运行时可调用包装器 (RCW) 从 Visual C# 应用程序创建、管理和与 COM 组件通信。RCW 充当 COM 对象的代理。它隐藏了 COM 和 .NET Framework 运行时之间的差异。RCW 的总体目标是使 COM 对象在 Visual C# 应用程序中显示为与任何其他普通托管对象相同。

## CLR 如何与 COM 对象交互

CLR 从包含描述 COM 组件的元数据的程序集创建 RCW。此程序集称为互操作程序集。互操作程序集描述了组件实现的自定义 COM 接口和类。

Visual C# 应用程序使用互操作程序集来确定 COM 组件公开的类型和方法。当 Visual C# 应用程序尝试实例化互操作程序集中某个类定义的对象时，CLR 会查找并加载 COM 组件的库，并在非托管空间中创建该组件的实例。然后 CLR 创建 RCW 以代表 Visual C# 应用程序与 COM 对象通信。COM 对象通过 RCW 将任何响应发送到 Visual C# 应用程序（COM 对象将 RCW 视为客户端，并不知道它只是托管应用程序的代理）。

RCW 向 COM 组件中的方法公开托管接口。托管应用程序调用这些方法。RCW 将 Visual C# 应用程序提供的参数转换为 COM 组件所需的格式，然后调用 COM 组件中的相应方法。COM 组件返回的数据通过 RCW 封送回，在传递到你的应用程序之前将其转换回 Visual C# 期望的格式。

问题：为什么从 Visual C# 应用程序调用 COM 组件时有必要创建 RCW？





## 创建 COM 互操作程序集

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_422_0.png)

```
tlbimp MyTypeLib.tlb /out:InteropAssembly.dll /keyfile:Keys.snk
```

## 关键点

若要使用 RCW 调用 COM 对象，必须先创建包含描述组件中 COM 类和接口的元数据的互操作程序集。.NET Framework 和 Visual Studio 2010 提供了多种可用于创建互操作程序集的工具。

> **注意:** 若要使用 Visual Studio 2010 或 .NET Framework 提供的工具创建互操作程序集，必须使用提供类型库的 COM 组件。类型库通常以带有 .tlb 后缀的类型库文件形式提供，或嵌入在实现 COM 组件的动态链接库 (DLL) 中。如果 COM 组件不提供类型库，则必须手动定义互操作程序集，或使用后期绑定和反射来发现 COM 组件在运行时公开的方法和接口。

## 使用 Visual Studio 2010 创建互操作程序集

可以在 Visual Studio 2010 中使用“项目”菜单上的“添加引用”命令创建互操作程序集。在“添加引用”对话框中，单击“COM”选项卡，然后选择相应的 COM 组件。

“COM”选项卡列出了本地计算机 Windows 注册表中记录的 COM 组件和类型库。可以选择其中任何一项，也可以单击“浏览”选项卡并在硬盘上搜索实现 COM 组件的 DLL。选择组件后，Visual Studio 会发现该组件实现的接口、方法和类，然后创建互操作程序集。互操作程序集将作为引用添加到项目中。

## 在命令提示符处创建互操作程序集

作为使用 Visual Studio 的替代方案，.NET Framework 软件开发工具包 (SDK) 提供了 Tlbimp 实用工具，可在命令提示符处使用它来创建互操作程序集。Tlbimp 实用工具导入描述 COM 组件的类型信息，这些信息来自随 COM 组件提供的类型库文件，或来自实现 COM 组件的 DLL。

注意：如果 COM 组件不提供类型库，但以 COM 接口定义语言 (IDL) 文件的形式提供描述，则可以使用平台 SDK 提供的 Microsoft IDL 编译器 (midl.exe) 生成类型库。

若要在命令提示符处创建互操作程序集，请打开 Visual Studio 2010 命令提示符窗口，转到包含 COM 组件的 DLL 或类型库文件的文件夹，然后运行 Tlbimp 实用工具，并将 DLL 或类型库的名称作为参数提供。默认情况下，Tlbimp 实用工具会根据 COM 组件的名称创建程序集（该名称可能与 DLL 或类型库文件的名称不同）。但是，可以使用 /out 标志并指定不同的文件名来修改此行为。还可以提供指示其他选项的标志，例如 /keyfile 标志。如果要将程序集部署到全局程序集缓存 (GAC)，此标志指定用于对程序集进行签名的密钥文件的名称，如下面的代码示例所示：

```
tlbimp MyTypeLib.tlb /out:InteropAssembly.dll /keyfile:Keys.snk
```

创建互操作程序集后，可以将其手动添加为 Visual C# 项目的引用。

## 创建主互操作程序集

生产 COM 组件的供应商也可能提供从 Visual C# 应用程序使用这些组件所需的互操作程序集。例如，Microsoft 提供可让你从 Visual C# 调用 Microsoft Office 组件的互操作程序集。

但是，验证这些互操作程序集是否正确且来自可靠来源非常重要。制造商应对其程序集进行签名，以便对其进行标识并防止其被篡改。一组 COM 组件的已签名互操作程序集称为 PIA。

可以通过对 Tlbimp 实用工具使用 /primary 开关来指定互操作程序集为 PIA，如下面的代码示例所示。

```
tlbimp MyTypeLib.tlb /primary /out:MyPIA.dll /keyfile:Keys.snk
```

> 注意: 作为程序集导入并由原始类型库发布者以外的人员签名的 COM 类型库不能是 PIA。只有类型库的发布者才能生成真正的 PIA，它成为与基础 COM 类型进行互操作的官方类型定义单元。

## 问题：PIA 为什么重要？

## 其他阅读材料

有关使用 Tlbimp 实用工具的详细信息，请参阅 [Tlbimp.exe (类型库导入程序) 页面](http://go.microsoft.com/fwlink/?LinkId=192988)。

## 使用运行时可调用包装器实例化 COM 组件

- RCW 通过 COM 接口周围的托管包装器提供对 COM 组件定义的 COM coclass 的访问权限
- 使用 COM 接口周围的托管包装器实例化 COM 对象
- 某些 COM 对象提供工厂方法，用于创建由 COM 组件实现的对象模型定义的相关类型

## 示例：Office Excel

```
// Use the Application interface to create an
// instance of the ApplicationClass coclass
Application excelApp = new Application();

// Use factory methods to instantiate related objects defined
// by the Office Excel object model
Workbook excelWB = excelApp.Workbooks.Add(); // Factory method
```

实例化 COM 对象的语法与创建托管 C# 对象的语法无法区分

## 关键点

使用互操作程序集创建 RCW 来实例化并控制 COM 对象的生存期。可以通过 RCW 调用 COM 对象的方法，就像调用普通托管对象的方法一样。RCW 隐藏了该对象是 COM 对象这一事实，并封送方法参数和返回值。

## 创建 COM 对象

互操作程序集包含 COM 组件类型库中定义的每个 COM 接口的托管版本。COM 类型库还定义了一个或多个类（称为 COM coclass），应用程序可以实例化这些类，并且这些类实现一个或多个 COM 接口。互操作程序集围绕每个 coclass 定义一个托管包装器，并为包装器赋予与 coclass 相同的名称，但添加 Class 后缀。互操作程序集还包含每个 COM 接口的托管版本。通过创建托管 coclass 的实例来创建 COM 对象，但通过相应的托管接口引用该类。

在典型的 COM 组件中，单个 coclass 可能充当组件实现的对象模型的入口点。在这种情况下，coclass 通常提供工厂方法来创建实现类型库提供的其他 COM 接口的其他类型的对象。通过 RCW 使用这些工厂方法来实例化围绕这些类型的托管包装器。

例如，Microsoft 为 Microsoft Office Excel® 提供的 COM 库定义了一个名为 ApplicationClass 的 coclass，它充当 Office Excel 对象模型的入口点。它还围绕此 coclass 实现的相应 COM 接口定义了一个名为 Application 的托管包装器。通过使用与 COM 接口关联的托管包装器，通过 RCW 实例化 COM 类型。例如，要启动 Office Excel，请创建 Application 对象的新实例。

> 注意: 实例化 COM 对象时，始终应使用 coclass 实现的接口的托管包装器，而不是 coclass 本身的托管版本。例如，使用 Office Excel 时，请创建 Application 类型的实例，而不是 ApplicationClass 类型。

Office Excel 的 COM 库还为 Office Excel 对象模型实现的其他对象定义了 coclass 和接口，并提供用于实例化这些对象的工厂方法。在 COM Office Excel 对象模型中，Application 对象包含 Workbook 对象的集合，Workbook 对象可以包含 Worksheet 和 Chart 对象。可以通过调用 Application COM 对象通过 RCW 公开的 Workbook 属性的 Add 方法来创建新的 Workbook 对象，并可以通过分别调用 Worksheets 或 Charts 属性的 Add 方法在工作簿中创建新的 Worksheet 对象和新的 Chart 对象。下面的代码示例显示了一些实例。

```
// Namespace generated by the Excel PIA for the Excel COM library
using Excel = Microsoft.Office.Interop.Excel;
...
Excel.Application excelApp = new Excel.Application();
Excel.Workbook excelWB = excelApp.Workbooks.Add();
Excel.Worksheet excelWS = excelWB.Worksheets.Add();
Excel.Chart excelChart = excelWB.Charts.Add();
...
```

此代码显示 Office Excel 公开的 COM 对象模型。其他应用程序、组件和服务将公开其自身的模型，这些模型可能



与 Office Excel 使用的模型相似或截然不同。需要注意的是，就你的代码而言，所有创建 COM 对象的语句看起来都像普通的 Visual C# 方法调用。与 COM 子系统交互的代码由 RCW 隐藏。

**问题：** 在 C# 应用程序中，实例化 C# 对象和 COM 对象有什么区别？

## 其他阅读材料

### 管理 COM 对象的生存期

COM 执行自己的内存管理，与 CLR 的内存管理分开。当你创建 COM 对象时，COM 子系统为该对象分配内存。当非托管 COM 客户端应用程序创建或添加对 COM 对象的引用时，它必须通过调用其 **AddRef** 方法向 COM 对象指示此事实。此方法会递增 COM 对象中的引用计数器。当非托管 COM 客户端应用程序使用完对象后，它必须调用 **Release** 方法。此方法会递减引用计数器。如果引用计数器达到零，则销毁 COM 对象并释放其使用的内存。当你从托管应用程序使用 COM Interop 时，RCW 会在你实例化 COM 对象时自动调用 **AddRef**，并在你使用完 RCW 时调用 **Release**，从而自动处理 COM 对象的生存期管理。CLR 在垃圾回收前会终结 COM 对象。

如果必须提前释放 COM 对象，可以调用 **Marshal** 类的 **ReleaseComObject** 方法来递减 COM 对象的引用计数，也可以调用 **FinalReleaseComObject** 方法将引用计数设置为零。

> **注意：** **Marshal** 类包含一系列其他方法，可用于为非托管 COM 对象分配和释放内存，并获取有关 COM 对象、类和接口的信息。

### 从托管代码管理 COM 公寓

COM 对象在公寓中执行。公寓指定 COM 组件在运行时使用单线程还是多线程模型。当托管应用程序创建 COM 对象时，CLR 会通过检查调用 COM 对象的托管线程的 **ApartmentState** 属性来为 COM 对象创建公寓。如果托管线程的 **ApartmentState** 属性与 COM 组件的公寓要求匹配，则 CLR 会在此公寓中实例化 COM 对象。来自托管代码对 COM 对象的每个方法调用都通过互操作封送器传递到非托管空间中的 COM 对象。如果托管线程的 ApartmentState 属性与 COM 组件的公寓要求不匹配，则 CLR 会在具有适当线程模型的新公寓中实例化 COM 对象。托管应用程序进行的每个方法调用都由互操作封送器封送到非托管空间，然后由 COM 封送器封送到新公寓。COM 封送器确保实现不同线程模型的公寓之间正确同步方法调用。这称为跨公寓封送。

CLR 默认使用多线程公寓 (MTA) 模型运行托管线程。但是，你可以通过调用线程的 SetApartmentState 方法将公寓状态设置为 ApartmentState.STA 来指定单线程公寓 (STA) 模型，从而修改此行为。必须在线程开始运行之前设置公寓状态。如果必须修改运行应用程序的初始线程的公寓状态，可以将 MTAThread 或 STAThread 特性应用于应用程序的 Main 方法。

注意：如果使用 Visual Studio 中的 Windows 应用程序模板创建应用程序，该模板会将 STAThread 特性标记到 Main 方法。你不得更改此特性，因为 Windows 图形用户界面 (GUI) 期望所有用户交互都在单个线程中发生。如果必须从使用 GUI 的 Windows 应用程序调用使用 MTA 模型的 COM 组件，则应考虑创建一个额外线程来调用这些 COM 组件，然后将该线程的 ApartmentState 属性设置为 ApartmentState.MTA。

跨公寓封送可能代价高昂且耗时，因此你应尽量确保托管代码使用同一公寓调用 COM 组件。但是，这并不总是可行。如果同一托管线程既调用 STA COM 组件又调用 MTA COM 组件，则某些跨公寓 COM 封送是不可避免的。作为一种解决方法，你至少有两种选择。你可以为要使用的每个 COM 组件创建一个新线程并适当设置其 ApartmentState 属性（如果过度使用，这可能比执行跨公寓封送更昂贵）。或者，你可以尝试确保所使用的 COM 组件支持 Both COM 线程模型，以便它们可以在单线程和多线程公寓中运行。

## 调用 COM 对象上的方法

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_429_0.png)

### 关键点

创建 COM 对象后，可以通过 RCW 与其交互来调用其方法以及设置和查询其属性。可用的方法和属性取决于 COM 对象。你使用与访问 Visual C# 对象相同的语法。RCW 在你的 Visual C# 代码和 COM 对象之间封送数据。

### 处理可选参数

如果你检查许多执行 COM 互操作的旧版 Visual C# 应用程序，可能会看到将 Type.Missing 值作为一个或多个参数传递的方法调用。许多 COM 组件是使用支持可选参数的语言（例如 C++）编写的。在 Visual C# 4.0 之前，你必须为 COM 方法指定的每个参数提供参数，即使你想要省略该参数并使用 COM 组件定义的默认值也是如此。解决方法是指定 Type.Missing 值。这会导致 RCW 在调用 COM 组件时省略该参数，然后 COM 组件将使用默认值。

C# 4.0 通过支持命名参数和可选参数绕过了此问题。RCW 现在将 COM 方法的所有可选参数定义为默认值为 Type.Missing 的可选 C# 参数。当你调用 COM 组件的方法时，现在可以按名称指定参数，并省略任何你希望保留默认值的参数。语法与调用实现默认参数值的 C# 方法完全相同。

例如，Office Excel 对象模型中 Chart 类型的 ChartWizard 方法接受大量参数，所有参数都有默认值。在 Visual C# 4.0 之前，要使用这些默认值中的任何一个，你必须使用类似于以下代码示例的代码。

```csharp
Excel.Chart excelChart = ...;
excelChart.ChartWizard(dataRange, Excel.XlChartType.xlLine,
    Type.Missing, Excel.XlRowCol.xlColumns,
    1, 1, Type.Missing,
    "Speed versus Distance",
    "Speed", "Distance", Type.Missing);
```

使用 C# 4.0，你可以使用命名参数。RCW 为 ChartWizard 方法实现默认参数值（将其设置为 Type.Missing）。你省略的任何参数都将作为缺失值传播到 Office Excel COM 库，并获得其默认值，如以下代码示例所示。

```csharp
Excel.Chart excelChart = ...;
excelChart.ChartWizard(Title: "Speed versus Distance",
    Source: dataRange,
    Gallery: Excel.XlChartType.xlLine,
    PlotBy: Excel.XlRowCol.xlColumns,
    CategoryLabels: 1, SeriesLabels: 1,
    ValueTitle: "Distance",
    CategoryTitle: "Speed");
```

命名参数的额外优势在于使你的代码更易于理解和维护。

## 避免强制转换

你在旧版 C# 应用程序中可能会注意到的另一个功能是使用强制转换来转换许多 COM 方法返回的类型。在 C# 4.0 之前，所有 COM 对象引用都作为 object 类型返回。为 C# 4.0 生成的 RCW 将 COM 对象引用作为 dynamic 返回。这使运行时能够在应用程序运行时动态确定类型。例如，在 Office Excel 对象模型中，Worksheet 对象通过 Cells 属性公开工作表的单元格。你可以创建一个由一组连续单元格组成的 Office Excel Range 对象。在 C# 4.0 之前，你必须使用类似于以下代码的代码



example. 通过查询 Cells 属性返回的集合是一个对象，您必须将其强制转换为 Range 对象才能将其存储在 Range 引用中。

```
Excel.Range range = (Excel.Range)excel.Cells[5, 10];
```

使用 Visual C# 4.0，查询 Cells 属性返回的值现在是 dynamic，运行时可以在不需要强制转换的情况下确定正确的类型，如以下代码示例所示。

```
Excel.Range range = excel.Cells[5, 10]; // No cast required
```

Question: 如果省略 COM 方法的参数，RCW 将使用什么值作为默认值？

## 其他阅读材料

## 处理 COM 方法调用中的异常

当您调用 COM 对象中的方法时，它可以报告错误条件。COM 对象通常从方法返回 HRESULT 值来报告错误。S_OK 值表示方法调用成功。任何其他值都表示错误，该值本身指定错误原因。RCW 不会将 HRESULT 值作为返回值传回托管客户端应用程序。相反，RCW 要么根本不返回任何值，要么返回定义 COM 方法的代码中标记有 [retval] COM 特性的任何参数的值。（retval 是 Microsoft IDL (MIDL) 编译器使用的特性，用于指示参数应作为返回值进行封送处理。）

如果 COM 方法尝试传回除 S_OK 以外的 HRESULT 值，CLR 会捕获它并引发托管异常。它引发的托管异常取决于 HRESULT 的值。CLR 自动将几个已知的 COM HRESULT 值映射到等效的托管异常。例如，HRESULT 值 E_NULLREFERENCE 会导致 CLR 引发 NullReferenceException 异常。您可以在 Visual Studio 2005 文档中找到 HRESULT 映射的完整列表。

如果 COM 方法返回未识别的 HRESULT 值，CLR 会引发 COMException 异常。COM 方法返回的 HRESULT 值可在 COMException 对象的 ErrorCode 属性中获取。此外，如果 COM 对象支持 COM IErrorInfo 接口，则 COMException 对象的 Message 属性将填充 IErrorInfo.GetDescription 方法返回的字符串，Source 属性将填充 IErrorInfo.GetSource 方法的返回值，HelpLink 属性包含 IErrorInfo.GetHelpFile 和 IErrorInfo.GetHelpContext 方法返回的信息。

## 不使用主互操作程序集进行部署

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_433_0.png)

## 关键点

大型 COM 库和组件的一些 PIAs 可能定义大量类型和方法。因此，PIA 也可能非常大。此外，在 .NET Framework 4 之前，您必须确保应用程序使用的每个 PIA 都已正确部署到安装应用程序的每台计算机上。部署 PIA 需要管理员权限。

.NET Framework 4 现在支持智能的无 PIA 应用程序部署。在设计时将 PIA 添加到应用程序时，PIA 公开名为 Embed Interop Types 的属性。如果将此属性设置为 true，则在生成应用程序时，应用程序中使用的该 PIA 的互操作类型将编译到应用程序的程序集中。因此，您不需要随应用程序部署 PIA。此外，应用程序的程序集将仅包含应用程序使用的 PIA 中的类型；任何未引用的类型都将被省略。这确保了应用程序程序集的大小尽可能小。

Question: 如果您指定无 PIA 部署，在部署使用 COM 组件的应用程序时，是否仍需要部署 COM 组件？

### 实验室：将 Visual C# 代码与动态语言和 COM 组件集成

- 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中
- 练习 2：从 Visual C# 应用程序使用 COM 组件

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

预计时间：60 分钟

## 目标

完成本实验室后，您将能够：

- 从 Visual C# 应用程序实例化使用动态语言定义的对象并调用其方法。
- 从 Visual C# 应用程序实例化 COM 组件并调用其方法。

## 简介

在本实验室中，您将使用 DLR 从 Visual C# 应用程序访问在 IronRuby 或 IronPython 脚本中定义的对象。您还将使用 COM 互操作从 Visual C# 应用程序实例化和使用 COM 组件。

## 实验室设置

对于本实验室，您将使用可用的虚拟机环境。在开始本实验室之前，您必须：

- 启动 10266A-GEN-DEV 虚拟机，然后使用以下凭据登录：
- 用户名：Student
- 密码：Pa$$w0rd

## 实验室场景

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_437_0.png)

Fabrikam, Inc. 使用除 Visual C# 以外的技术和编程语言来驱动其开发的一些设备。此外，Fabrikam, Inc. 将 Microsoft Office 等软件产品的功能集成到其某些应用程序中。您被要求将使用这些技术编写的一些组件集成到支持各种设备的 Visual C# 软件中。

## 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中

## 场景

Fabrikam, Inc. 拥有大量包含经过验证和彻底测试的代码的 Python 和 Ruby 脚本。虽然 Visual C# 现在是 Fabrikam, Inc. 的首选开发语言，但使用 Visual C# 重新实现并完全测试这些脚本将耗费大量时间和成本。相反，您被要求将这些脚本提供的功能直接集成到 Visual C# 应用程序中。

您将使用 DLR 调用 IronRuby 脚本和 IronPython 脚本（两种语言的脚本均已提供），使用这些脚本中定义的类型创建对象，并调用这些对象公开的方法。

本练习的主要任务如下：

- 1. 检查 Python 和 Ruby 代码。
- 2. 打开入门项目。
- 3. 创建 Python 对象并调用 Python 方法。
- 4. 测试 Python 代码。
- 5. 创建 Ruby 对象并调用 Ruby 方法。
- 6. 测试 Ruby 代码。

## 任务 1：检查 Python 和 Ruby 代码

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。
- 2. 打开 Visual Studio 2010。
- 3. 使用记事本打开 E:\Labfiles\Lab 15\Python 文件夹中的 Shuffler.py 文件。
- 4. 在记事本中检查 Python 代码。

Shuffler.py 文件包含一个名为 Shuffler 的 Python 类，该类提供一个名为 Shuffle 的方法。Shuffle 方法接受一个名为 data 的参数，该参数包含一组项目。Shuffle 方法实现 Fisher-Yates-Durstenfeld 算法，以随机打乱 data 集合中的项目。

Python 类还公开一个名为 CreateShuffler 的函数，用于创建 Shuffler 类的新实例。您将从 Visual C# 使用此方法创建 Shuffler 对象。

- 5. 关闭记事本。

- 6. 使用记事本打开 E:\Labfiles\Lab 15\Ruby 文件夹中的 Trapezoid.rb 文件。

- 7. 在记事本中检查 Ruby 代码。

Trapezoid.rb 文件包含一个名为 Trapezoid 的 Ruby 类，用于建模简单的梯形。构造函数期望左下角顶点的角度、底边长度、顶边长度和梯形的高度。其余边长和角度将被计算。

> 注意：Trapezoid 类建模的是可能梯形的一个子集。底边长度必须大于顶边长度，且指定的顶点必须是锐角。

边长、每个顶点的角度和高度作为属性公开。

to_s 方法返回梯形的字符串表示形式。

> 注意：to_s 方法是 .NET Framework 中 ToString 方法的 Ruby 等效项。DLR 中的 Ruby 绑定器会自动将对 Ruby 对象调用 ToString 方法的调用转换为对 to_s 方法的调用。

area 方法计算梯形的面积。

Ruby 文件还提供一个名为 CreateTrapezoid 的函数，用于创建 Trapezoid 类的新实例。

- 8. 关闭记事本。

## 任务 2：打开入门项目

- 打开 E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop 文件夹中的 DynamicLanguageInterop 解决方案。

## 任务 3：创建 Python 对象并调用 Python 方法

- 1. 检查 InteropTestWindow.xaml 文件。

此窗口包含两个选项卡，分别标记为 Python Test 和 Ruby Test。

Python Test 选项卡使您可以在 Data 框中键入值并指定这是文本还是数值数据。单击 Shuffle 时，数据将被打包成数组并传递给 Python Shuffler 对象的 Shuffle 方法。打乱后的数据将显示在 Shuffled Data 框中。

创建 Python 对象并调用 Shuffle 方法的功能尚未实现；您将在本任务中完成此操作。





- 2. 将以下表中列出的程序集添加引用。DLR 使用这些程序集来提供对 IronPython 运行时的访问。

| 程序集 | 路径 |
| --- | --- |
| IronPython | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.dll |
| IronPython.Modules | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.Modules.dll |
| Microsoft.Dynamic | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Dynamic.dll |
| Microsoft.Scripting | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Scripting.dll |

- 3. 查看任务列表。

- 4. 在任务列表中，找到名为“TODO: 添加包含 IronPython 和 IronRuby 运行时支持及互操作类型的命名空间”的任务，然后双击该任务。此任务位于 InteropTestWindow.xaml.cs 文件的顶部附近。这是 InteropTestWindow 窗口的代码隐藏文件。

- 5. 在注释之后，添加 using 语句，将 IronPython.Hosting 和 Microsoft.Scripting.Hosting 命名空间引入作用域。

- 6. 在 InteropTestWindow 类中，检查类开头附近的字符串常量。特别是，请注意 pythonLibPath 和 pythonCode 字符串。pythonLibPath 常量指定安装 Python 库的文件夹。Shuffler 类使用名为 random 的 Python 库，该库位于此文件夹中。pythonCode 常量指定包含 Shuffler 类的 Python 脚本的名称和位置。

- 7. 在任务列表中，找到名为“TODO: 创建 Python 运行时的实例，并添加对包含 'random' 模块的文件夹的引用”的任务，然后双击该任务。此任务位于 ShuffleData 方法中。当用户单击“混乱数据”按钮时，shuffle_Click 方法会调用 ShuffleData 方法。shuffle_Click 方法从窗体收集用户输入，并将其解析为对象数组。然后，它将此数组传递给 ShuffleData 方法。ShuffleData 方法的目的是创建一个 Python Shuffler 对象，然后使用数组作为参数调用混乱方法：当 ShuffleData 方法完成后，shuffle_Click 方法会在 Windows Presentation Foundation (WPF) 窗口中显示混乱后的数据。

- 8. 在 TODO 注释之后，添加执行以下任务的代码：
  - a. 使用 Python 类的静态 CreateEngine 方法创建一个名为 pythonEngine 的 ScriptEngine 对象。
  - b. 获取 Python 运行时使用的搜索路径的引用；调用 pythonEngine 对象的 GetSearchPaths 方法，并将结果存储在名为 paths 的 ICollection<string> 集合对象中。
  - c. 将 pythonLibPath 字符串中指定的路径添加到 paths 集合。
  - d. 将 pythonEngine 对象使用的搜索路径设置为 paths 集合；使用 SetSearchPaths 方法。

- 9. 在注释 TODO: 使用脚本中的 CreateShuffler 方法运行脚本并创建 Shuffler 类的实例之后，添加执行以下任务的代码：
  - a. 创建一个名为 pythonScript 的 dynamic 对象。使用调用 pythonEngine 对象的 ExecuteFile 方法返回的值初始化此对象。将 pythonCode 常量指定为此方法的参数。
    此语句导致 Python 运行时加载 Shuffler.py 脚本。pythonScript 对象包含对该脚本的引用，您可以使用该引用调用在该脚本中定义的函数和访问类。
  - b. 创建另一个名为 pythonShuffler 的 dynamic 对象。调用 pythonScript 对象的 CreateShuffler 方法，并将结果存储在 pythonShuffler 对象中。
    此语句调用 Python 脚本中的 CreateShuffler 函数。该函数创建 Shuffler 类的实例并将其返回。然后，pythonShuffler 对象持有对该对象的引用。

  注意：pythonScript 变量是一个 dynamic 对象，因此 IntelliSense 不会显示 CreateShuffler 方法（或任何其他方法或属性）。

- 10. 在注释 TODO: 混乱数据 之后，添加调用 pythonShuffler 对象的混乱方法的代码。将数据数组作为参数传递给混乱方法。此语句在 Python 对象中运行 **混乱** 方法。DLR 将 **数据** 数组封送处理为 Python 集合，然后调用 **混乱** 方法。当方法完成时，DLR 将混乱后的集合反序列化回 **数据** 数组。

- 11. 生成应用程序并更正任何错误。

## 任务 4：测试 Python 代码

- 1. 运行应用程序。

- 2. 在 Dynamic Language Interop Tests 窗口中，在 **Python 测试** 选项卡上的 **数据** 框中，键入一些由空格分隔的随机单词。

- 3. 单击 **文本** 单选按钮，然后单击 **混乱**。验证数据的混乱版本是否出现在 **混乱后的数据** 框中。

- 4. 再次单击 **混乱**。数据应再次被混乱，并以不同的顺序出现。

- 5. 将 **数据** 框中的文本替换为整数值，单击 **整数**，然后单击 **混乱**。验证数值数据是否被混乱。

- 6. 关闭 Dynamic Language Interop Tests 窗口，然后返回到 Visual Studio。

## 任务 5：创建 Ruby 对象并调用 Ruby 方法

- 1. 检查 InteropTestWindow.xaml 文件中的 **Ruby 测试** 选项卡。

  **Ruby 测试** 选项卡允许您使用一系列滑块控件指定梯形的尺寸（第一个顶点的角度、底边长度、顶边长度和高度）。当您单击 **可视化** 按钮时，应用程序将创建 Ruby **梯形** 类的实例，并在窗口下方的画布中显示图形表示。梯形的尺寸和面积将显示在右侧的文本块中。

  创建 Ruby 对象并计算其面积和尺寸的功能尚未实现；您将在此任务中完成此操作。

- 2. 将以下表中列出的程序集添加引用。DLR 使用这些程序集来提供对 IronRuby 运行时的访问。

| 程序集 | 路径 |
| --- | --- |
| IronRuby | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.dll |
| IronRuby.Libraries | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.Libraries.dll |

- 3. 查看任务列表。
- 4. 在任务列表中，找到名为“TODO: 添加包含 IronPython 和 IronRuby 运行时支持及互操作类型的命名空间”的任务，然后双击该任务。
- 5. 添加 using 语句，将 IronRuby 命名空间引入作用域。
- 6. 在 InteropTestWindow 类中，检查类开头附近的 rubyCode 字符串常量。
  rubyCode 常量指定包含梯形类的 Ruby 脚本的名称和位置。

- 7. 在任务列表中，找到名为“TODO: 检索用户指定的值。这些值用于创建梯形”的任务，然后双击该任务。此任务位于 visualize_Click 方法中。在用户指定梯形数据后，当用户单击可视化按钮时，将调用此方法。

- 8. 在 TODO 注释之后，添加执行以下任务的代码：
  - a. 创建一个名为 vertexAngleDegrees 的整数变量。使用 vertexA 滑块控件的值初始化此变量。

    提示：使用滑块控件的 Value 属性读取值。该值作为 Double 值返回，因此请使用强制转换将其转换为整数。此强制转换是安全的，因为滑块控件配置为在小范围内返回整数值，因此不会丢失数据。

  - b. 创建一个名为 lengthSideAB 的整数变量。使用 sideAB 滑块控件的值初始化此变量。
  - c. 创建一个名为 lengthSideCD 的整数变量。使用 sideCD 滑块控件的值初始化此变量。
  - d. 创建一个名为 heightOfTrapezoid 的整数变量。使用 height 滑块控件的值初始化此变量。





- 9. 在注释 TODO: Call the CreateTrapezoid method and build a trapezoid object 之后，添加一条语句，创建名为 trapezoid 的动态变量，并使用 CreateTrapezoid 方法返回的值对其进行初始化。将变量 vertexAngleDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

你将在后续步骤中实现 CreateTrapezoid 方法。该方法将使用指定数据创建 Ruby Trapezoid 类的实例并返回它。

- 10. 在注释 TODO: Display the lengths of each side, the internal angles, and the area of the trapezoid 之后，添加一条语句，调用 DisplayStatistics 方法。将 trapezoid 对象和 trapezoidStatistics 文本块作为参数传递给此方法。

你将在后续步骤中实现 DisplayStatistics 方法。该方法将调用 Ruby Trapezoid 类的 to_s 和 area 方法，并在 WPF 窗口的 Ruby Test 选项卡右侧的 trapezoidStatistics 文本块中显示结果。

- 11. 在注释 TODO: Display a graphical representation of the trapezoid 之后，添加一条语句，调用 RenderTrapezoid 方法。将 trapezoid 对象和 trapezoidCanvas 画布控件作为参数传递给此方法。

RenderTrapezoid 方法已完成。该方法查询 Ruby Trapezoid 对象的属性，并使用它们在窗口下半部分的画布上绘制梯形的图形表示。

- 12. 在任务列表中，找到 TODO: Create an instance of the Ruby runtime task 任务，然后双击此任务。此任务位于 CreateTrapezoid 方法中。

- 13. 在此方法开头，删除抛出 NotImplementedException 异常的语句。在注释之后，添加一条语句，创建名为 rubyRuntime 的 ScriptRuntime 对象。使用 Ruby 类的静态 CreateRuntime 方法返回的值初始化 rubyRuntime 变量。

- 14. 在注释 TODO: Run the Ruby script that defines the Trapezoid class 之后，添加一条语句，创建名为 rubyScript 的动态对象。使用 rubyRuntime 对象的 UseFile 方法返回的值初始化 rubyScript 变量。将 rubyCode 常量作为参数传递给 UseFile 方法。

此语句导致 Ruby 运行时加载 Trapezoid.rb 脚本。rubyScript 对象包含对该脚本的引用，你可以使用它来调用在该脚本中定义的函数和访问类。

- 15. 在注释 TODO: Call the CreateTrapezoid method in the Ruby script to create a trapezoid object 之后，添加一条语句，创建名为 rubyTrapezoid 的动态对象。使用 rubyScript 对象的 CreateTrapezoid 方法返回的值初始化 rubyTrapezoid 变量。将变量 vertexAngleDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

此语句调用 Ruby 脚本中的 CreateTrapezoid 函数。DLR 将指定的参数封送处理，并将其作为参数传递给 CreateTrapezoid 函数。此函数创建 Trapezoid 类的实例并返回它。rubyTrapezoid 对象随后保存对此对象的引用。

注意：rubyScript 变量是动态对象，因此 IntelliSense 不会显示 CreateTrapezoid 方法。

- 16. 在注释 TODO: Return the trapezoid object 之后，添加一条语句，返回 rubyTrapezoid 变量中的值。

- 17. 在任务列表中，找到 TODO: Use a StringBuilder object to construct a string holding the details of the trapezoid task 任务，然后双击此任务。此任务位于 DisplayStatistics 方法中。

- 18. 在注释之后，添加一条语句，创建名为 builder 的新 StringBuilder 对象。

- 19. 在注释 TODO: Call the to_s method of the trapezoid object to return the details of the trapezoid as a string 之后，添加一条语句，调用 trapezoid 变量的 ToString 方法，并将结果追加到 builder 对象的末尾。

DLR 会自动将 ToString 方法调用转换为对 Ruby 对象中 to_s 方法的调用。to_s 方法构建一个 Ruby 字符串，该字符串被反封送处理为 .NET Framework 字符串。

- 20. 在注释 TODO: Calculate the area of the trapezoid object by using the area method of the trapezoid class 之后，添加代码，调用 trapezoid 变量的 area 方法，将结果转换为字符串，并将此字符串追加到 builder 对象的末尾。

- 21. 在注释 TODO: Display the details of the trapezoid in the TextBlock control 之后，添加一条语句，将 trapezoidStatistics 控件的 Text 属性设置为由 builder 对象构建的字符串。

- 22. 生成应用程序并更正任何错误。

## Task 6: 测试 Ruby 代码

- 1. 运行应用程序。

- 2. 在 Dynamic Language Interop Tests 窗口中，单击 Ruby Test 选项卡。

- 3. 将 Vertex A 滑块设置为 75，将 Length of Base 滑块设置为 200，将 Length of Top 滑块设置为 100，将 Height 滑块设置为 150，然后单击 Visualize。

验证窗口下半部分的画布中是否显示梯形的图形表示，以及梯形的统计信息是否出现在右侧的文本块中。梯形的面积应为 22,500。

- 4. 尝试滑块控件的不同值，然后单击 Visualize。如果你指定的值超出了 Trapezoid 类可以建模的梯形集合的范围，应显示一个消息框以指示问题。此错误消息由 Trapezoid 类中的构造函数引发。DLR 捕获错误并将其转换为 .NET Framework 异常对象。visualize_Click 方法捕获此异常并在消息框中显示错误。

- 5. 关闭 Dynamic Language Interop Tests 窗口，然后返回到 Visual Studio。

## Exercise 2: 从 Visual C# 应用程序使用 COM 组件

### 场景

分析从测量设备检索到的数据的 WPF 应用程序之一需要使用这些数据来绘制一系列图表。与其编写自己的例程来绘制和绘图，不如使用 Office Excel 中已提供的广泛图表功能。

你将使用来自 Visual C# 应用程序的 COM interop 来调用 Office Excel，并使用 Visual C# 应用程序提供的数据生成图表。

本练习的主要任务如下：

- 1. 检查数据文件。
- 2. 打开启动项目并检查 StressData 类型。
- 3. 检查 GraphWindow 测试 harness。
- 4. 将数据复制到 Office Excel 工作表。
- 5. 生成 Office Excel 图表。
- 6. 完成测试 harness。
- 7. 测试应用程序。

## Task 1: 检查数据文件

- 1. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 15 文件夹，然后验证该文件夹是否包含以下三个文本文件：
    - 298K.txt
    - 318K.txt
    - 338K.txt
- 2. 使用记事本，打开 298K.txt 文件。
  此文件包含钢梁在 298 开尔文温度下受到各种压力时的挠度测试结果。文件顶部单独一行上的数字是执行测试的温度（298）。其余行包含数字对；每对中的数字由逗号分隔。这些数字是施加的压力，以千牛顿（kN）为单位，以及梁的挠度，以毫米为单位。
- 3. 关闭记事本。
- 4. 使用记事本，打开 318K.txt 文件。
  此文件与 298K.txt 文件格式相同。它包含在 318 开尔文温度下执行的挠度测试结果。请注意，最后几行不包含任何挠度数据，因为测试在 1,000 kN 的力时停止。
- 5. 关闭记事本。
- 6. 使用记事本，打开 338K.txt 文件。




此文件与其他两个文件类似。它包含在 338 Kelvin 温度下进行的挠度测试结果。测试在 800 kN 的力下停止。

- 7. 关闭记事本。

## 任务 2：打开启动项目并检查 StressData 类型

- 1. 使用 Visual Studio，打开 E:\\Labfiles\\Lab 15\\Starter\\GenerateGraph 文件夹中的 GenerateGraph 解决方案。

- 2. 打开 StressData.cs 文件。

StressData 类型充当给定温度的应力数据容器。它包含以下公共属性：

- Temperature。这是一个 short 值，用于记录测试的温度。

- Data。这是一个 Dictionary 集合，用于保存数据。应力值用作字典的键，项数据是挠度。

StressData 类还重写了 ToString 方法，该方法返回一个格式化的字符串，列出对象中存储的应力测试数据。

## 任务 3：检查 GraphWindow 测试工具

- 1. 打开 GraphWindow.xaml 文件。

此窗口提供一个简单的测试工具，用于从数据文件读取数据并调用 Office Excel 使用这些数据生成图表。

当用户单击“获取数据”时，系统会提示其选择要加载的数据文件。文件将读入新的 StressData 对象中，文件内容将显示在占据窗口主体部分的 TreeView 控件中。用户可以多次单击“获取数据”并加载多个文件；所有文件都将被读取并显示。StressData 对象存储在 GraphWindow 类的私有字段中保存的 List 集合中，该字段名为 graphData。此代码已为你编写。

当用户单击“生成图表”时，graphData 集合中的数据将用于生成 Office Excel 图表。每个 StressData 对象中的信息将传输到 Office Excel 工作表，然后将生成一个折线图以显示每个温度的应力数据。用户可以快速检查此图表并发现梁故障中的任何趋势。

- 2. 打开 GraphWindow.xaml.cs 代码文件。

- 3. 找到 populateFromFile 方法。

此方法使用 StreamReader 对象读取并解析作为参数指定的文件中的应力数据，并填充另一个作为参数指定的 StressData 对象。

此方法已完成。

- 4. 找到 displayData 方法。

此方法接受一个已填充的 StressData 对象，并将该对象中的项显示在窗口的 TreeView 控件中。

此方法也已完成。

- 5. 找到 getData_Click 方法。

当用户单击“获取数据”按钮时，此方法将运行。它使用 OpenFileDialog 对象提示用户输入数据文件名，然后将文件名连同一个新的 StressData 对象传递给 populateFromFile 方法。随后，它将已填充的 StressData 对象添加到 graphData 集合中，然后再调用 displayData 方法将数据添加到窗口的 TreeView 控件中。

此方法已完成。

- 6. 找到 generateGraph_Click 方法。

当用户单击“生成”按钮时，此方法将运行。它提示用户输入要创建的 Office Excel 工作簿名称。然后，它将创建此新工作簿，并将 graphData 集合中的数据复制到该工作簿中的一个工作表，之后生成图表。

此方法未完成。你将添加缺少的功能，并完成此代码将使用的 transferDataToExcelSheet 和 generateExcelChart 辅助方法。

## 任务 4：将数据复制到 Office Excel 工作表

- 1. 向应用程序添加对 Microsoft Excel 12.0 对象库的引用。
  这是实现 Office Excel 对象模型的 COM 对象库。

- 2. 查看任务列表。

- 3. 在任务列表中，找到“TODO: 添加 Microsoft.Office.Interop.Excel 命名空间”任务，然后双击此任务。此任务位于 GraphWindow.xaml.cs 文件的顶部附近。

- 4. 将 Microsoft.Office.Interop.Excel 命名空间引入作用域，并为其指定别名 Excel。此别名可帮助你区分该命名空间中的项目并避免名称冲突，而无需在不明确的对象引用中指定完整的命名空间。

- 5. 找到 transferDataToExcelSheet 方法。

generateGraph_Click 方法将调用此方法。它采用三个参数：

- 一个名为 excelWS 的 Excel.Worksheet 对象。此对象是你将复制数据到的 Office Excel 工作表的引用。

- 一个名为 dataRange 的 Excel.Range 对象。这是一个输出参数。你将使用此对象指示工作表中包含数据的区域（在数据复制后）。

- 一个名为 excelData 的 List<StressData> 对象。这是一组 StressData 对象，包含你将复制到 Office Excel 工作表的数据。

如果成功将数据复制到 Office Excel 工作表，则此方法返回 true；如果发生异常，则返回 false。

- 6. 在 transferDataToExcelSheet 方法中，在注释“TODO: 将应用应力的数据复制到工作表的第一列中”之后，添加执行以下任务的代码：

  - a. 声明一个名为 rowNum 的整数变量，并将其初始化为 1。

  - b. 声明一个名为 colNum 的整数变量，并将其初始化为 1。

  - c. 将 excelWS 工作表对象中位置 rowNum, colNum 处的单元格值设置为文本“应用应力”。

    > 提示：你可以使用 Cells 属性读取和写入 Excel 工作表对象中的单元格。此属性类似于二维数组。

  - d. 使用 foreach 循环遍历 excelData 集合中第一个 StressData 对象中的键。

    提示：请记住，**StressData** 对象包含名为 **Data** 的 **Dictionary** 属性，该字典中的键值是测试的应用应力（100、200、300，最高可达 1,500 kN）。你可以使用 **Dictionary** 对象的 **Keys** 属性来获取可遍历的键集合。

  - e. 在 **foreach** 循环体中，递增 rowNum 变量，并将找到的每个键的值存储在 **excelWS** 工作表对象中位置 rowNum, colNum 处的单元格中。

- 7. 找到注释“TODO: 为每个列指定温度的标题”。此注释位于遍历 **excelData** 集合中每个项的 **foreach** 循环中。这些项是 **StressData** 对象，每个 **StressData** 对象包含给定温度的测试数据。完成后，此 **foreach** 循环中的代码将把每个 **StressData** 对象的数据复制到 **excelWS** 工作表对象中的新列，并且每个列都将有一个指定温度的标题。

- 8. 在注释之后，添加执行以下任务的代码：a. 递增 colNum 变量，使其引用工作表中的下一列。b. 将 rowNum 变量设置为 1。c. 从 **deflectionData StressData** 对象中检索温度，将其格式化为末尾附加字母“K”（表示开尔文）的字符串，并将此字符串存储在 **excelWS** 工作表对象中位置 rowNum, colNum 处的单元格中。

- 9. 找到注释“TODO: 仅当挠度值不为 null 时才复制该值”。此注释位于遍历 **StressData** 对象中每个值的嵌套 **foreach** 循环中。请记住，并非所有应力都有挠度值。在这种情况下，**StressData** 对象中的数据为 null。**if** 语句检测当前挠度值是否为 null。

- 10. 在注释之后，添加执行以下任务的代码：a. 递增 rowNum 变量，使其引用工作表中的下一行。b. 将包含挠度数据的 deflection 变量的值复制到 **excelWS** 工作表对象中位置 rowNum, colNum 处的单元格中。

- 11. 找到注释“TODO: 在 dataRange 变量中指定电子表格中包含数据的单元格范围”。

此注释位于所有 foreach 循环完成且所有数据已复制到工作表之后。

- 12. 在注释之后，添加一条语句，使用已填充单元格集合的相关信息填充 dataRange 变量。

  **提示：** 你可以通过查询 **UsedRange** 属性来确定 Office Excel 工作表中填充区域的边界。此属性返回一个 **Excel.Range** 对象。

- 13. 生成解决方案并更正任何错误。

## 任务 5：生成 Office Excel 图表

- 1. 找到 generateExcelChart 方法。

generateGraph_Click 方法将在数据复制到 Office Excel 工作表后调用此方法。它采用三个参数：

- 一个名为 **fileName** 的 string 对象。创建图表后，该方法将使用此文件名将 Office Excel 工作簿保存到文件。

- 一个名为 **excelWB** 的 Excel.Workbook 对象。这是对包含要用于图表的数据的 Office Excel 工作表的 Office Excel 工作簿的引用。

- 一个名为 **dataRange** 的 Excel.Range 对象。此范围指定 Office Excel 工作表中包含要用于图表的数据的位置。

- 2. 在 generateExcelChart 方法中，在注释“TODO: 根据 dataRange 范围中的数据生成折线图”之后，添加执行以下任务的代码：

  - a. 向 Office Excel 工作簿添加一个新图表对象，并将对该图表对象的引用存储在名为 excelChart 的 Excel.Chart 变量中。

    **提示：** 你可以通过使用 Office Excel 工作簿对象的 **Charts** 属性的 **Add** 方法来创建新图表。**Add** 方法不采用任何参数，并返回对图表对象的引用。




- b. 调用图表对象的 ChartWizard 方法来生成图表。下表列出了应指定的参数。

| 参数名 | 值 |
|---|---|
| 标题 | "应用应力 (kN) 与挠度 (mm)" |
| 源 | dataRange |
| 图库 | Excel.XlChartType.xlLine |
| 按列绘图 | Excel.XlRowCol.xlColumns |
| 类别标签 | 1 |
| 系列标签 | 1 |
| 值标题 | "挠度" |
| 类别标题 | "应用应力" |

- 3. 在注释 TODO: 保存 Excel 工作簿之后，添加一条语句，使用 fileName 参数中的值保存 Office Excel 工作簿。

  提示：使用 Office Excel 工作簿对象的 SaveAs 方法保存工作簿。此方法采用名为 Filename 的参数，用于指定要使用的文件名。

- 4. 生成解决方案并更正任何错误。

## Task 6: 完成测试框架

- 1. 返回到 generateGraph_Click 方法。

- 2. 在注释 TODO: 如果用户指定了有效的文件名，则启动 Excel 并创建新工作簿和工作表以保存数据之后，添加代码以执行以下任务：
  - a. 创建名为 excelApp 的新 Excel Application 对象。
  - b. 通过将 excelApp 对象的 Visible 属性设置为 true，使应用程序在用户桌面上可见。（默认情况下，Office Excel 将在后台运行。）
  - c. 将 excelApp 对象的 AlertBeforeOverwriting 属性设置为 false。
    这可确保 SaveAs 方法始终保存工作表。
  - d. 将 excelApp 对象的 DisplayAlerts 属性设置为 false。
  - e. 创建新工作簿，并将对该工作簿的引用存储在名为 excelWB 的 Excel.Workbook 变量中。

    提示：可以使用 Excel.Application 对象的 Workbooks 属性的 Add 方法创建新工作簿。此方法不采用任何参数，并返回对新工作簿的引用。

  - f. 创建名为 excelWS 的 Excel.Worksheet 类型变量，并将其设置为新工作簿中的活动工作表。

    提示：可以使用 Office Excel 工作簿的 ActiveSheet 属性获取对活动工作表的引用。

- 3. 在注释 TODO: 将 graphData 变量中的数据复制到新工作表并生成图表之后，添加代码以执行以下任务：
  - a. 创建名为 dataRange 的 Excel.Range 对象，并将其初始化为 null。
  - b. 调用 transferDataToExcelSheet 方法，并将 excelWS 对象、dataRange 对象和 graphData 变量作为参数传递。请注意，dataRange 对象应为输出参数。
  - c. 如果 transferDataToExcelSheet 方法返回的值为 true，则调用 generateChart 方法。将 SaveDialog 对象的 FileName 属性、excelWB 对象和 dataRange 对象作为参数传递。

- 4. 在 generateGraph_Click 方法的末尾，在 finally 块中，在注释 TODO: 关闭 Excel 并释放任何资源之后，添加代码以检查 excelApp 变量是否为 null；如果不是，则关闭 Office Excel 应用程序。

    提示：使用 Excel.Application 对象的 Quit 方法关闭 Office Excel。

- 5. 生成解决方案并更正任何错误。

## Task 7: 测试应用程序

1. 在调试模式下启动应用程序。

2. 在“图表数据”窗口中，单击“获取数据”。

3. 在“图表数据”对话框中，单击 298K.txt 文件，然后单击“打开”。

4. 在“图表数据”窗口中，在树形视图中，展开 Temperature: 298K 节点。验证数据是否已正确加载。

5. 重复步骤 2、3 和 4，加载 318K.txt 文件和 338K.txt 文件中的数据。验证树形视图是否列出所有三个文件中的数据。

注意：displayData 方法对于任何缺失的挠度数据均显示值 -1。

6. 单击“图表”。

7. 在“图表数据”对话框中，接受用于生成的 Office Excel 工作簿名称的默认文件名 StressData.xlsx，然后单击“保存”。

将看到 Office Excel 开始运行，并且数据已复制到新工作表中。还将简要看到生成的图表，然后工作表被保存且 Office Excel 关闭。

8. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 15 文件夹。验证该文件夹是否包含 Office Excel 工作簿 StressData.xlsx。

9. 双击 StressData.xlsx 文件以启动 Office Excel 并打开工作簿。

工作簿应包含一个图表，该图表使用您指定的数据和设置显示应力测试结果。

10. 在 Office Excel 中，单击 Sheet1 选项卡。

这是您的代码生成的工作表。第一列包含应用应力值，其余三列包含在三个温度下记录的挠度值。

11. 关闭 Office Excel。

12. 关闭“图表数据”窗口。

13. 关闭 Visual Studio。

## 实验室复习

## 复习问题

- 哪个组件负责将 Visual C# 方法调用转换为 Python 对象的 Python 方法调用？
- 哪个组件负责将 Python 方法返回的值转换为 Visual C# 应用程序可使用的格式？
- 您如何创建应用程序用于与 Office Excel 交互的互操作程序集？

## 复习问题

- 1. 哪个组件负责将 Visual C# 方法调用转换为 Python 对象的 Python 方法调用？
- 2. 哪个组件负责将 Python 方法返回的值转换为 Visual C# 应用程序可使用的格式？
- 3. 您如何创建应用程序用于与 Office Excel 交互的互操作程序集？

### 模块复习和要点

- 复习问题
- 最佳实践

## 复习问题

- 1. dynamic 类型和 object 类型之间有什么区别？
- 2. 互操作程序集和 RCW 之间有什么区别？

### 与集成 Visual C# 代码和动态语言相关的最佳实践

根据您的工作情况补充或修改以下最佳实践：

- 不要将 dynamic 关键字用作 var 关键字的替代品。定义为 var 的变量是强类型的，所有引用均在编译时检查。定义为 dynamic 的变量仅在运行时检查，并在运行时带来额外开销。
- 采用防御性编程。不要假设在构建使用基于动态语言的脚本的应用程序时，这些脚本会表现良好。要做好捕获和处理脚本导致的异常的准备。
- 做好捕获和处理由缺失脚本或动态语言运行时的意外版本导致的异常的准备。
- 仅使用来自可信来源的脚本。

### 从 Visual C# 访问 COM 组件相关的最佳实践

根据您的工作情况补充或修改以下最佳实践：

- 确保应用程序使用的任何 COM 组件都已安装并在运行应用程序的计算机上可用。要做好捕获和处理缺失 COM 组件导致的异常的准备。
- 使用 PIAless 部署。
- 仅使用可信来源提供的 COM 组件。

## 课程评估

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_459_0.png)

您对本课程的评估将帮助 Microsoft 了解您的学习体验质量。

请与培训提供商合作以访问课程评估表。

Microsoft 会将您对此调查的回答保密，并会使用您的答复来改进未来的学习体验。您坦诚的反馈非常宝贵，我们深表感谢。

## C# 和 .NET Framework 简介

## 实验室 1：C# 和 .NET Framework 简介

## 练习 1：生成简单的控制台应用程序

## 任务 1：创建新控制台应用程序项目

- 1. 以 Student 身份登录到 10266A-GEN-DEV 计算机，密码为 Pa$$w0rd。

- 2. 打开 Microsoft Visual Studio 2010：
  * 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后单击“Microsoft Visual Studio 2010”。

- 3. 在 E:\Labfiles\Lab 1\Ex1\Starter 文件夹中创建名为 ConsoleApplication 的新控制台应用程序项目：
  a. 在 Visual Studio 中，在“文件”菜单上，指向“新建”，然后单击“项目”。
  b. 在“新建项目”对话框中，在“已安装的模板”窗格中，展开 Visual C#，然后单击 Windows。
  c. 在“模板”窗格中，单击“控制台应用程序”。
  d. 为对话框中的每个属性指定以下值，然后单击“确定”：
    * 名称：ConsoleApplication
    * 位置：E:\Labfiles\Lab 1\Ex1\Starter
    * 解决方案名称：ConsoleApplication
    * 为解决方案创建目录：选中复选框。

## 任务 2：添加代码以读取用户输入并将输出写入控制台

- 1. 在 Main 方法中，添加以下代码示例中显示为加粗的语句，这些语句从键盘读取一行文本并将其存储在名为 line 的字符串变量中。





```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Read a line of text from the keyboard
    line = Console.ReadLine();
}
```

此代码使用 Console.ReadLine 方法读取输入，并为每行代码包含指示其用途的注释。

- 2. 将以下代码示例中以粗体显示的语句和注释添加进去，这些语句和注释通过使用 Console.WriteLine 方法将文本回显到控制台。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Read a line of text from the keyboard
    line = Console.ReadLine();

    // Write the results out to the console window
    Console.WriteLine(line);
}
```

- 3. 生成应用程序：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行应用程序并验证其按预期工作。你应能够输入一行文本，并看到该行回显到控制台。
  - a. 在“调试”菜单上，单击“启动但不调试”。
  - b. 在控制台窗口中，键入一些文本，然后按 ENTER。
  - c. 验证你键入的文本是否回显到控制台。
  - d. 按 ENTER 返回到 Visual Studio。

## 任务 3：修改程序以读取并回显文本，直到检测到文件结束

- 1. 在 `Main` 方法中，修改以下代码示例中以粗体显示的语句和注释，这些语句和注释从键盘读取一行文本。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
    }

    // Write the results out to the console window
    Console.WriteLine(line);
}
```

此代码将语句纳入一个 `while` 循环中，该循环会反复从键盘读取文本，直到 `Console.ReadLine` 方法返回 `null` 值（当 `Console.ReadLine` 方法检测到文件结束，或用户键入 CTRL-Z 时会发生这种情况）。

- 2. 将 `Console.WriteLine` 语句移到以下代码示例中以粗体显示的 `while` 循环体内。该语句会回显用户输入的每一行文本。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
        // Write the results out to the console window
        Console.WriteLine(line);
    }
}
```

- 3. 生成应用程序：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行应用程序并验证其按预期工作。你应能够反复输入多行文本，并看到这些行回显到控制台。只有在按 CTRL+Z 时，应用程序才应停止：
  - a. 在“调试”菜单上，单击“启动但不调试”。
  - b. 在控制台窗口中，键入一些文本，然后按 ENTER。
  - c. 验证你键入的文本是否回显到控制台。
  - d. 再键入一些文本，然后再次按 ENTER。
  - e. 验证此行是否也回显到控制台。
  - f. 按 CTRL+Z，然后验证应用程序是否结束。
  - g. 按 ENTER 返回到 Visual Studio。

## 任务 4：添加代码以格式化数据并显示它

- 1. 在 while 循环体中，在以下代码示例的 Console.WriteLine 语句之前添加以粗体显示的语句和注释。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
        // Format the data
        line = line.Replace(",", "y:");
        // Write the results out to the console window
        Console.WriteLine(line);
    }
}
```

此代码将从键盘读取的输入中逗号字符 "," 的每个出现替换为文本 "y:"。它使用 line 字符串变量的 Replace 方法。然后代码将结果重新赋值给 line 变量。

- 2. 将以下代码示例中以粗体显示的语句添加到 while 循环体中的代码。

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
        // Format the data
        line = line.Replace(".", " y:");
        line = "x:" + line;

        // Write the results out to the console window
        Console.WriteLine(line);
    }
}
```

此代码在 Console.WriteLine 语句之前使用字符串连接运算符 + 将前缀 "x:" 添加到 line 变量。然后代码将结果重新赋值给 line 变量。

- 3. 生成应用程序：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行应用程序并验证其按预期工作。

应用程序期望的输入如以下代码示例所示。

```
23.54367,25.6789
```

你的代码应将输出格式化为如以下代码示例所示。

```
x:23.54367 y:25.6789
```

  - a. 在“调试”菜单上，单击“启动但不调试”。
  - b. 在控制台窗口中，键入 23.54367,25.6789 然后按 ENTER。
  - c. 验证控制台上是否显示文本 x:23.54367, y:25.6789。
  - d. 再键入一些由逗号分隔的数字对文本，然后再次按 ENTER。
  - e. 验证此数据是否已正确格式化并在控制台上显示。
  - f. 按 CTRL+Z。
  - g. 按 ENTER 返回到 Visual Studio。

## 任务 5：使用数据文件测试应用程序

- 1. 执行以下步骤，将包含示例数据的 DataFile.txt 文件添加到项目。该文件位于 E:\Labfiles\Lab 1\Ex1\Starter 文件夹中。这些步骤指定在生成项目时应将文件复制到存放已编译应用程序的文件夹：
  - a. 在“解决方案资源管理器”中，右键单击 ConsoleApplication 项目，指向“添加”，然后单击“现有项”。
  - b. 在“添加现有项 - ConsoleApplication”对话框中，移到 E:\Labfiles\Lab 1\Ex1\Starter 文件夹，在“文件名”文本框旁的下拉列表框中选择“所有文件 (*.*)”，单击 DataFile.txt，然后单击“添加”。
  - c. 在“解决方案资源管理器”中，选择 DataFile.txt。在“属性”窗口中，将“生成操作”属性更改为 None，然后将“复制到输出目录”属性更改为 始终复制。

- 2. 重新生成应用程序：
  - 在“生成”菜单上，单击“重新生成解决方案”。

- 3. 打开 Visual Studio 命令提示符窗口，然后移到 E:\Labfiles\Lab 1\Ex1\Starter\ConsoleApplication\bin\Debug 文件夹：
  - a. 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，单击 Visual Studio 工具，然后单击 Visual Studio 命令提示符 (2010)。
  - b. 在 Visual Studio 命令提示符 (2010) 窗口中，移到 E:\Labfiles\Lab 1\Ex1\Starter\ConsoleApplication\ConsoleApplication\bin\Debug 文件夹。

- 4. 运行 ConsoleApplication 应用程序，并将输入重定向为来自 DataFile.txt。

验证生成的输出如以下代码示例所示。

```
x:23.8976 y:12.3218
x:25.7639 y:11.9463
x:24.8293 y:12.2134
```

在命令提示符窗口中，键入以下代码示例中的命令。

```
ConsoleApplication < DataFile.txt
```

- 5. 关闭命令提示符窗口，然后返回到 Visual Studio。

- 6. 修改项目属性，以便在使用 Visual Studio 运行项目时将输入从 DataFile.txt 文件重定向：
  - a. 在“解决方案资源管理器”中，右键单击 ConsoleApplication 项目，然后单击“属性”。
  - b. 在“调试”选项卡上的“命令行参数”文本框中，键入 < DataFile.txt
  - c. 在“文件”菜单上，单击“全部保存”。
  - d. 关闭 ConsoleApplication 属性窗口。

- 7. 从 Visual Studio 在调试模式下运行应用程序：
  - 单击“调试”，然后单击“开始调试”。

应用程序将运行，但在生成输出后控制台窗口会立即关闭。这是因为仅在不调试的情况下运行程序时，Visual Studio 才会提示用户关闭控制台窗口。在调试模式下运行程序时，Visual Studio 会在程序结束后立即自动关闭控制台窗口。

- 8. 在 Main 方法末尾的右大括号上设置断点：
  - 在 Program.cs 文件中，将光标移到对应 Main 方法末尾的右大括号 (}) 上，右键单击，指向“断点”，然后单击“插入断点”。

- 9. 再次在调试模式下运行应用程序。验证生成的输出与从命令行运行程序时验证的输出相同：
  - a. 单击“调试”，然后单击“开始调试”。应用程序将运行，然后当控制到达 Main 方法末尾且 Visual Studio 获得焦点时，程序将停止。
  - b. 在 Windows 任务栏上，单击 ConsoleApplication.exe 的图标。
  - c. 验证 ConsoleApplication.exe 窗口中显示的输出与之前相同。
  - d. 返回到 Visual Studio，然后在“调试”菜单上，单击“继续”。应用程序将结束。





## 练习 2：构建 WPF 应用程序

### 任务 1：创建新的 WPF 应用程序项目

- 使用 Windows Presentation Foundation (WPF) 应用程序模板在 E:\Labfiles\Lab 1\Ex2\Starter 文件夹中创建名为 WpfApplication 的新项目：
  - a. 在 Visual Studio 中，单击“文件”菜单，指向“新建”，然后单击“项目”。
  - b. 在“新建项目”对话框中，在“项目类型”窗格中，展开“Visual C#”，然后单击“Windows”。
  - c. 在“模板”窗格中，单击“WPF 应用程序”。
  - d. 在对话框中为每个属性指定以下值，然后单击“确定”：
    - 名称：WpfApplication
    - 位置：E:\Labfiles\Lab 1\Ex2\Starter
    - 解决方案名称：WpfApplication
    - 为解决方案创建目录：选中该复选框

### 任务 2：创建用户界面

- 将 TextBox、Button 和 TextBlock 控件添加到 MainWindow 窗口中。将它们放置在窗口中的任意位置：
  - a. 单击“工具箱”选项卡。
  - b. 如果“工具箱”中的“常用 WPF 控件”部分尚未打开，请将其展开。
  - c. 单击 TextBox 控件，然后将其拖动到 MainWindow 窗口中的任意位置。
  - d. 单击“工具箱”选项卡。
  - e. 单击 Button 控件，然后将其拖动到 MainWindow 窗口中的任意位置。
  - f. 单击“工具箱”选项卡。
  - g. 单击 TextBlock 控件，然后将其拖动到 MainWindow 窗口中的任意位置。

- 使用“属性”窗口，根据以下表格中的值设置每个控件的属性。其他属性保留默认值。

| 控件 | 属性 | 值 |
|---|---|---|
| TextBox | Name | testInput |
| TextBox | Height | 28 |
| TextBox | HorizontalAlignment | Left |
| TextBox | Margin | 12,12,0,0 |
| TextBox | VerticalAlignment | Top |
| TextBox | Width | 302 |
| Button | Name | testButton |
| Button | Content | 格式化数据 |
| Button | Height | 23 |
| Button | HorizontalAlignment | Left |
| Button | Margin | 320,17,0,0 |
| Button | VerticalAlignment | Top |
| Button | Width | 80 |
| TextBlock | Name | formattedText |
| TextBlock | Height | 238 |
| TextBlock | HorizontalAlignment | Left |
| TextBlock | Margin | 14,50,0,0 |
| TextBlock | Text | 空白 |
| TextBlock | VerticalAlignment | Top |
| TextBlock | Width | 384 |

- a. 在 MainWindow 窗口中，单击 TextBox 控件。

- b. 在“属性”窗口中，单击 TextBox 提示旁边的 textBox1 文本，然后将名称更改为 testInput。

- c. 在“属性”窗口的属性列表中，找到 Height 属性，然后将其更改为 28。

- d. 对 TextBox 控件的其余属性重复此过程。

- e. 在 MainWindow 窗口中，单击 Button 控件。

- f. 按照步骤 b 到 e 中描述的过程，为此控件设置指定的属性。

- g. 在 MainWindow 窗口中，单击 TextBlock 控件。

- h. 按照步骤 b 到 e 中描述的过程，为此控件设置指定的属性。

MainWindow 窗口应如以下屏幕截图所示。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_469_0.png)

### 任务 3：添加代码以格式化用户输入的数据

- 为按钮的 Click 事件创建事件处理程序：

  - a. 在 MainWindow 窗口中，单击 Button 控件。

  - b. 在“属性”窗口中，单击“事件”选项卡。

  - c. 在事件列表中，双击 Click 事件。

- 将以下代码示例中以粗体显示的代码添加到事件处理程序方法中。

```
private void testButton_Click(object sender, RoutedEventArgs e)
{
    // Copy the contents of the TextBox into a string
    string line = testInput.Text;

    // Format the data in the string
    line = line.Replace(",", " y:");
    line = "x:" + line;

    // Store the results in the TextBlock
    formattedText.Text = line;
}
```

这段代码将 TextBox 控件的内容读入名为 line 的字符串变量，以与练习 1 中的控制台应用程序相同的方式格式化该字符串，然后在 TextBlock 控件中显示格式化后的结果。请注意，可以通过使用 Text 属性来访问 TextBox 控件和 TextBlock 控件的内容。

- 生成解决方案，然后更正任何错误：

  - 在“生成”菜单上，单击“重新生成解决方案”。

- 运行应用程序，并验证其运行方式与练习 1 中的原始控制台应用程序类似：

  - a. 在“调试”菜单上，单击“启动不调试”。

  - b. 在 MainWindow 窗口中，向 TextBox 控件键入 23.654,67.823。

  - c. 单击“格式化数据”。

  - d. 验证 x:23.654 y:67.823 是否出现在 TextBox 控件下方的 TextBlock 控件中。

- 关闭 MainWindow 窗口，然后返回到 Visual Studio。

### 任务 4：修改应用程序以从文件读取数据

- 为 `Window_Loaded` 事件创建事件处理程序。在应用程序启动后，即窗口即将显示时，会发生此事件：

  - a. 显示 MainWindow.xaml 文件。

  - b. 单击 MainWindow 窗口的标题栏。

  - c. 在“属性”窗口中，单击“事件”选项卡。

  - d. 在事件列表中，双击 Loaded 事件。

- 在事件处理程序方法中，添加以下代码示例中以粗体显示的代码。

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    // Buffer to hold a line read from the file on standard input
    string line;

    // Loop until the end of the file
    while ((line = Console.ReadLine()) != null)
    {
        // Format the data in the buffer
        line = line.Replace(",", " y:");
        line = "x:" + line + "\n";
        // Put the results into the TextBlock
        formattedText.Text += line;
    }
}
```

这段代码从标准输入读取文本，以与练习 1 相同的方式对其进行格式化，然后将结果追加到 TextBlock 控件的末尾。它将继续从标准输入读取所有文本，直到检测到文件末尾。

请注意，可以使用 += 运算符将数据追加到 TextBlock 控件的 Text 属性，并且可以在行之间添加换行符 ("\n") 以进行格式化输出，确保每个项目在 TextBlock 控件中都显示在新行上。

- 执行以下步骤以修改项目设置，将标准输入重定向到来自 DataFile.txt 文件。此文件的副本位于 E:\Labfiles\Lab 1\Ex2\Starter 文件夹中：

  - a. 在“解决方案资源管理器”中，右键单击 WpfApplication 项目，指向“添加”，然后单击“现有项”。

  - b. 在“添加现有项 - WpfApplication”对话框中，移动到 E:\Labfiles\Lab 1\Ex2\Starter 文件夹，在“文件名”文本框旁边的下拉列表框中选择“所有文件 (*.*)”，单击 DataFile.txt，然后单击“添加”。

  - c. 在“解决方案资源管理器”中，选择 DataFile.txt。在“属性”窗口中，将“生成操作”属性更改为无，然后将“复制到输出目录”属性更改为 始终复制。

  - d. 在“解决方案资源管理器”中，右键单击 WpfApplication 项目，然后单击“属性”。

  - e. 在“调试”选项卡上的“命令行参数：”文本框中，键入 <DataFile.txt

  - f. 在“文件”菜单上，单击“全部保存”。

  - g. 关闭 WpfApplication 属性窗口。

- 在调试模式下生成并运行应用程序。验证应用程序启动时，它是否从 DataFile.txt 读取数据，并在 TextBlock 控件中显示以下代码示例中的结果。

  - 在“调试”菜单上，单击“开始调试”

- 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## 练习 3：验证应用程序

### 任务 1：修改 DataFile.txt 文件中的数据

- 按以下代码示例所示修改 DataFile.txt 文件的内容

```
1.2543, 0.342
32525.7639,99811.9463
24.8293,12.2135
23.8976,12.3218
25.7639,11.9463
24.8293,12.2134
```

- a. 在“解决方案资源管理器”中，双击 DataFile.txt。





- b. 编辑文件中的数据，使其与显示的数据相似。
- c. 在“文件”菜单上，单击“全部保存”。
- d. 关闭 DataFile.txt 窗口。

**注意：** DataFile.txt 的末尾必须有一个空行。

## 任务 2：使用 Visual Studio 2010 调试器逐步执行应用程序

- 1. 在 Window_Loaded 事件处理程序的开头设置断点：
- a. 显示 MainWindow.xaml.cs 文件。
- b. 向下滚动到 Window_Loaded 事件。
- c. 右键单击以下代码示例中的语句，指向“断点”，然后单击“插入断点”。

```
private void Window_Loaded(object sender, RoutedEventArgs e)
```

- 2. 在调试模式下启动应用程序：
- * 在“调试”菜单上，单击“开始调试”。
- 当应用程序运行 Window_Loaded 事件处理程序时，它会到达断点并进入 Visual Studio。方法的左大括号会被高亮显示。

- 3. 逐语句进入 Window_Loaded 方法中第一个包含可执行代码的语句：
- * 在“调试”菜单上，单击“逐语句进入”，或按 F11。
- while 语句应被高亮显示。这是因为声明 line 变量的语句不包含任何可执行代码。

- 4. 检查 line 变量的值。它应该为 null，因为它尚未被赋值：
- * 在“局部变量”窗口中，验证 line 的值为 null。

- 5. 逐语句进入下一条语句：
- * 在“调试”菜单上，单击“逐语句进入”，或按 F11。
- * 光标移动到 while 循环体开头的左大括号处。

- 6. 检查 line 变量的值。它应该是 1.2543,0.342。这是 DataFile.txt 文件第一行中的文本。while 语句中的 Console.ReadLine 语句从文件中读取此文本：
- * 在“局部变量”窗口中，验证 line 的值为 1.2543,0.342。

- 7. 逐语句进入下一条语句：
- * 在“调试”菜单上，单击“逐语句进入”，或按 F11。

光标移动到以下代码示例中的行。

```
line = line.Replace(",", " y:");
```

- 8. 逐语句进入下一条语句：
- * 在“调试”菜单上，单击“逐语句进入”，或按 F11。

- 9. 检查 line 变量的值。它现在应该是 1.2543 y:0.342。这是调用 Replace 方法并将结果重新赋值给 line 的结果：
- * 在“局部变量”窗口中，验证 line 的值为 1.2543 y:0.342。

- 10. 逐语句进入下一条语句：
- * 在“调试”菜单上，单击“逐语句进入”，或按 F11。

- 11. 检查 line 变量的值。它现在应该是 x:1.2543 y:0.342\n。这是在 line 前面加上文本 "x:" 并在末尾加上换行符的结果：
- * 在“局部变量”窗口中，验证 line 的值为 x:1.2543 y:0.342\n。

- 12. 逐语句进入下一条语句：
- * 在“调试”菜单上，单击“逐语句进入”，或按 F11。

光标移动到 while 循环末尾的右大括号处。

- 13. 在“即时”窗口中，检查 formattedText TextBlock 控件的 Text 属性的值。它应包含与 line 变量相同的文本：

注意：如果“即时”窗口不可见，请按 CTRL+ALT+I。

- a. 在“即时”窗口中，键入以下代码示例中的表达式（包括问号），然后按 ENTER。

```
?formattedText.Text
```

- b. 验证是否显示文本 "x:1.2534 y:0.342\n"。

- 14. 在 while 循环末尾设置另一个断点：
- 右键单击 while 循环末尾的右大括号，指向“断点”，然后单击“插入断点”。

- 15. 继续运行程序以执行 while 循环的下一次迭代。当到达循环末尾的断点时，它应该停止：
- 在“调试”菜单上，单击“继续”，或按 F5。

- 16. 检查 line 变量的值。它现在应该是 x:32525.7639 y:99811.9463\n。这是 DataFile.txt 第二行中的数据：
- 在“局部变量”窗口中，验证 line 的值为 x:32525.7639 y:99811.9463\n。

- 17. 在“即时”窗口中，再次检查 formattedText TextBlock 控件的 Text 属性的值。它现在应包含 DataFile.txt 前两行的格式化结果：
- a. 在“即时”窗口中，在上一结果后的空行上，键入以下代码示例中的表达式（包括问号），然后按 ENTER。

```
?formattedText.Text
```

- b. 验证是否显示文本 "x:1.2534 y:0.342\n x:32525.7639 y:99811.9463\n"。

- 18. 从 while 循环末尾删除断点：
- 右键单击 while 循环末尾的右大括号，指向“断点”，然后单击“删除断点”。

- 19. 继续运行程序。Window_Loaded 方法现在应运行完成并显示 MainWindow 窗口。TextBlock 控件应包含 DataFile.txt 中的所有数据，并正确格式化：
- a. 在“调试”菜单上，单击“继续”，或按 F5。
- b. 验证 TextBlock 控件是否显示 DataFile.txt 文件中每一行的格式化结果。

- 20. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

# 练习 4：为应用程序生成文档

## 任务 1：打开启动项目

- 在 Visual Studio 中，打开位于 E:\Labfiles\Lab 1\Ex4\Starter 文件夹中的 WpfApplication 解决方案。此解决方案是练习 2 中解决方案的工作副本：
- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 移到 E:\Labfiles\Lab 1\Ex4\Starter 文件夹，单击 WpfApplication.sln，然后单击“打开”。

## 任务 2：向应用程序添加 XML 注释

- 1. 显示 MainWindow.xaml.cs 文件：
- 在“解决方案资源管理器”中，展开 MainWindow.xaml，然后双击 MainWindow.xaml.cs。

- 2. 在 MainWindow 类声明之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// WPF application to read and format data
/// </summary>
```

- 3. 在 MainWindow 构造函数之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// Constructor for MainWindow
/// </summary>
```

- 4. 在 testButton_Click 方法之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// Read a line of data entered by the user.
/// Format the data and display the results in the
/// formattedText TextBlock control.
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
```

- 5. 在 Window_Loaded 方法之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// After the Window has loaded, read data from the standard input.
/// Format each line and display the results in the
/// formattedText TextBlock control.
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
```

- 6. 保存 MainWindow.xaml.cs。

## 任务 3：生成 XML 注释文件

- 1. 设置项目属性，以便在生成项目时生成 XML 文档文件：
- a. 在“解决方案资源管理器”中，右键单击 WpfApplication 项目，然后单击“属性”。
- b. 在“生成”选项卡上，选择“XML 文档文件”复选框，然后验证文件名是否设置为：bin\Debug\comments.XML。
- c. 在“文件”菜单上，单击“全部保存”。
- d. 关闭 WpfApplication 属性窗口。

- 2. 生成解决方案，然后更正任何错误：
- 在“生成”菜单上，单击“重新生成解决方案”。

- 3. 验证名为 comments.xml 的 XML 注释文件是否已生成在 E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug 文件夹中，然后对其进行检查：
- a. 使用 Windows 资源管理器，移到 E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug 文件夹。
- b. 双击 comments.xml 文件。该文件应在 Internet Explorer 中显示。验证它是否包含你添加到 WPF 应用程序的 XML 注释文本（它还将包含 Visual Studio 生成的其他注释）。
- c. 关闭 Internet Explorer。

- 4. 将 comments.xml 文件复制到 E:\Labfiles\Lab 1\Ex4\Helpfile 文件夹。

## 任务 4：生成 .chm 文件

- 1. 以管理员身份打开 Windows 命令提示符窗口。管理员密码是 Pa$$w0rd：
- a. 单击“开始”，指向“所有程序”，单击“附件”，右键单击“命令提示符”，然后单击“以管理员身份运行”。
- b. 在“用户帐户控制”对话框中，在“密码”文本框中键入 Pa$$w0rd，然后单击“是”。

- 2. 移到 E:\Labfiles\Lab 1\Ex4\Helpfile 文件夹。

- 3. 使用记事本编辑 builddoc.cmd 脚本，然后验证 input 变量是否设置为 "E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug\WpfApplication.exe"。
- a. 在命令提示符窗口中，键入以下代码示例中的命令。

```
notepad builddoc.cmd
```

- b. 验证第 13 行是否如以下代码示例所示。

```
set input="E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug\WpfApplication.exe"
```

- c. 关闭记事本。

- 4. 运行 builddoc.cmd 脚本：
- a. 在命令提示符窗口中，键入以下代码示例中的命令。

```
builddoc.cmd
```





- b. 当脚本提示您执行此操作时，请按 ENTER。

- 5. 打开 builddoc.cmd 脚本生成的 test.chm 文件：
  - a. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 1\Ex4\HelpFile\Output 文件夹。
  - b. 双击 test.chm 文件。

- 6. 浏览为您的应用程序生成的文档，然后关闭 test.chm。

## 使用 C# 编程构造

### 实验 2：使用 C# 编程构造

### 练习 1：使用改进的精度计算平方根

### 任务 1：创建新的 WPF 应用程序项目

- 1. 以 Student 身份使用密码 Pa$$word 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“启动”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。

- 3. 在 E:\Labfiles\Lab 2\Ex1\Starter 文件夹中使用 Windows Presentation Foundation (WPF) 应用程序模板创建名为 SquareRoots 的新项目：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“新建”，然后单击“项目”。
  - b. 在“新建项目”对话框中，在“项目类型”窗格中，展开 Visual C#，然后单击 Windows。
  - c. 在“模板”窗格中，单击 WPF 应用程序。
  - d. 在对话框中为每个属性指定以下值，然后单击“确定”：
    - 名称：SquareRoots
    - 位置：E:\Labfiles\Lab 2\Ex1\Starter
    - 解决方案名称：SquareRoots
    - 为解决方案创建目录：选中复选框。

### 任务 2：创建用户界面

- 1. 将 TextBox、Button 和两个 Label 控件添加到 MainWindow 窗口。将它们放置在窗口中的任何位置：
  - a. 在“解决方案资源管理器”中，双击 MainWindow.xaml。
  - b. 单击“工具箱”选项卡。
  - c. 如果“工具箱”的“常用 WPF 控件”部分尚未打开，请将其展开。
  - d. 将 TextBox 控件拖到 MainWindow 窗口中的任何位置。
  - e. 单击“工具箱”选项卡。
  - f. 将 Button 控件拖到 MainWindow 窗口中的任何位置。
  - g. 单击“工具箱”选项卡。
  - h. 将 Label 控件拖到 MainWindow 窗口中的任何位置。
  - i. 单击“工具箱”选项卡。
  - j. 将 Label 控件拖到 MainWindow 窗口中的任何位置。

- 2. 使用“属性”窗口，使用以下表格中的值设置每个控件的属性。将任何其他属性保留为默认值。

| 控件 | 属性 | 值 |
|---|---|---|
| TextBox | 名称 | inputTextBox |
| TextBox | 高度 | 28 |
| TextBox | 水平对齐方式 | Left |
| TextBox | 边距 | 12,12,0,0 |
| TextBox | 文本 | 0.00 |
| TextBox | 垂直对齐方式 | Top |
| TextBox | 宽度 | 398 |
| Button | 名称 | calculateButton |
| Button | 内容 | Calculate |
| Button | 高度 | 23 |
| Button | 水平对齐方式 | Right |
| Button | 边距 | 0,11,12,0 |
| Button | 垂直对齐方式 | Top |
| Button | 宽度 | 75 |
| Label | 名称 | frameworkLabel |
| Label | 内容 | 0.00 (使用 .NET Framework) |
| Label | 高度 | 28 |
| Label | 水平对齐方式 | Left |
| Label | 边距 | 12,41,0,0 |
| Label | 垂直对齐方式 | Top |
| Label | 宽度 | 479 |
| Label | 名称 | newtonLabel |
| Label | 内容 | 0.00 (使用 Newton) |
| Label | 高度 | 28 |
| Label | 水平对齐方式 | Left |
| Label | 边距 | 12,75,0,0 |
| Label | 垂直对齐方式 | Top |
| Label | 宽度 | 479 |

- a. 在 MainWindow 窗口中，单击 TextBox 控件。
- b. 在“属性”窗口中，单击 TextBox 提示旁边的文本 textBox1，然后将名称更改为 inputTextBox。
- c. 在“属性”窗口的属性列表中，找到 Height 属性，然后将其更改为 28。
- d. 对 TextBox 控件的其余属性重复此过程。
- e. 在 MainWindow 窗口中，单击 Button 控件。
- f. 按照步骤 b 到 d 中描述的过程为该控件设置指定属性。
- g. 在 MainWindow 窗口中，单击其中一个 Label 控件。
- h. 按照步骤 b 到 d 中描述的过程为该控件设置指定属性。
- i. 在 MainWindow 窗口中，单击另一个 Label 控件。
- j. 按照步骤 b 到 d 中描述的过程为该控件设置指定属性。
- MainWindow 窗口应如以下屏幕截图所示。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_483_0.png)

### 任务 3：使用 .NET Framework 的 Math.Sqrt 方法计算平方根

- 1. 为按钮的 Click 事件创建事件处理程序：
  - 在 MainWindow 窗口中，单击 Button 控件。
  - 在“属性”窗口中，单击“事件”选项卡。
  - 在事件列表中，双击 Click 事件。

在 calculateButton_Click 方法中，添加代码以读取用户在 inputTextBox TextBox 控件中输入的数据，然后将其转换为 double。将 double 值存储在名为 numberDouble 的变量中。使用 double 类型的 TryParse 方法执行转换。如果用户输入的文本无效，则显示包含文本 "请输入一个 double" 的消息框，然后执行 return 语句退出方法。

注意：可以使用 MessageBox.Show 方法在消息框中显示消息。

- 将以下代码示例中的代码添加到 calculateButton_Click 方法。

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // Get a double from the TextBox
    double numberDouble;
    if (!double.TryParse(inputTextBox.Text, out numberDouble))
    {
        MessageBox.Show("Please enter a double");
        return;
    }
}
```

检查用户输入的值是否为正数。如果不是，则显示包含文本 "请输入一个正数" 的消息框，然后从方法返回。

- 将以下代码示例中的语句添加到 calculateButton_Click 方法中，在您在上一步中添加的代码之后。

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Check that the user has entered a positive number
    if (numberDouble <= 0)
    {
        MessageBox.Show("Please enter a positive number");
        return;
    }
}
```

- 4. 使用 Math.Sqrt 方法计算 numberDouble 变量中值的平方根。将结果存储在名为 squareRoot 的 double 变量中：
  - 将以下代码示例中的语句添加到 calculateButton_Click 方法中，在您在上一步中添加的代码之后。

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Use the .NET Framework Math.Sqrt method
    double squareRoot = Math.Sqrt(numberDouble);
}
```

- 5. 使用以下代码示例中显示的格式设置 squareRoot 变量中的值，然后在 frameworkLabel Label 控件中显示它。

99.999 (使用 .NET Framework)

使用 string.Format 方法格式化结果。设置 Label 控件的 Content 属性以显示格式化的结果：

- 将以下代码示例中的语句添加到 calculateButton_Click 方法中，在您在上一步中添加的代码之后。

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Format the result and display it
    frameworkLabel.Content = string.Format("{0} (Using the .NET Framework)", squareRoot);
}
```

此时，您的代码应类似于以下代码示例。

```
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // Get a double from the TextBox
    double numberDouble;
    if (!double.TryParse(inputTextBox.Text, out numberDouble))
    {
        MessageBox.Show("Please enter a double");
        return;
    }

    // Check that the user has entered a positive number
    if (numberDouble <= 0)
    {
        MessageBox.Show("Please enter a positive number");
        return;
    }

    // Use the .NET Framework Math.Sqrt method
    double squareRoot = Math.Sqrt(numberDouble);

    // Format the result and display it
    frameworkLabel.Content = string.Format("{0} (Using the .NET Framework)", squareRoot);
}
```

- 6. 生成并运行应用程序以测试您的代码。使用以下表格中显示的测试值，然后验证是否计算并显示了正确的平方根（为此测试忽略“使用 Newton”标签）。

| 测试值 | 预期结果 |
|---|---|
| 25 | 5 |
| 625 | 25 |
| 0.00000001 | 0.0001 |
| -10 | 消息框显示消息 "请输入一个正数" |
| Fred | 消息框显示消息 "请输入一个 double" |
| 10 | 3.16227766016838 |
| 8.8 | 2.96647939483827 |
| 2.0 | 1.4142135623731 |
| 2 | 1.4142135623731 |

- a. 在“调试”菜单上，单击“开始调试”。
- b. 在 TextBox 控件中输入表格中“测试值”列的第一个值，然后单击“计算”。





- c. 验证结果是否与“预期结果”列中的文本匹配。
- d. 对表中的每一行重复步骤 b 和 c。
- 7. 关闭应用程序并返回到 Visual Studio。

## 任务 4：使用牛顿法计算平方根

- 1. 在 calculateButton_Click 方法中，在上一任务中添加的代码之后，创建一个名为 numberDecimal 的 decimal 变量。使用用户在 inputTextBox TextBox 控件中输入的数据初始化此变量，但将其转换为 decimal 类型（之前，您将其读取为 double）。如果用户输入的文本无效，则显示包含文本“请输入一个小数”的消息框，然后执行 return 语句以退出方法。

将以下代码示例中的代码添加到 calculateButton_Click 方法的末尾。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Newton's method for calculating square roots

    // Get user input as a decimal
    decimal numberDecimal;
    if (decimal.TryParse(inputTextBox.Text, out numberDecimal))
    {
    MessageBox.Show("Please enter a decimal");
    return;
    }
}
```

> 注意：此步骤是必要的，因为 decimal 和 double 类型具有不同的范围。用户输入的有效 double 数字可能超出 decimal 类型的范围。

- 2. 声明一个名为 delta 的 decimal 变量，并将其初始化为表达式 Math.Pow(10, -28) 的值。这是 decimal 类型支持的最小值，您将使用此值来确定使用牛顿法生成的答案是否足够准确。当两个连续估计值之间的差小于此值时，您将停止。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Specify 10 to the power of -28 as the minimum delta between
    // estimates. This is the minimum range supported by the decimal
    // type. When the difference between 2 estimates is less than this
    // value, then stop.
    decimal delta = Convert.ToDecimal(Math.Pow(10, -28));
}
```

- 3. 声明另一个名为 guess 的 decimal 变量，并用平方根的初始猜测值对其进行初始化。这个初始猜测值应该是将 numberDecimal 中的值除以 2 的结果。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Take an initial guess at an answer to get started
    decimal guess = numberDecimal / 2;
}
```

- 4. 声明另一个名为 result 的 decimal 变量。您将使用此变量根据上一次迭代的值为算法的每次迭代生成值。使用表达式 ((numberDecimal / guess) + guess) / 2 将 result 变量初始化为第一次迭代的值。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Estimate result for the first iteration
    decimal result = ((numberDecimal / guess) + guess) / 2;
}
```

- 5. 添加一个 while 循环以生成进一步改进的猜测值。while 循环体应将 result 赋值给 guess，并使用表达式 ((numberDecimal / guess) + guess) / 2 为 result 生成新值。当 result 和 guess 之间的差小于或等于 delta 时，while 循环应终止。

> 注意：使用 Math.Abs 方法计算 result 和 guess 之间差值的绝对值。使用牛顿算法时，两个变量之间的差值在减小过程中可能在正负值之间交替。因此，如果不使用 Math.Abs 方法，算法可能会过早终止并产生不准确的结果。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // While the difference between values for each current iteration
    // is not less than delta, then perform another iteration to
    // refine the answer.
    while (Math.Abs(result - guess) > delta)
    {
        // Use the result from the previous iteration
        // as the starting point
        guess = result;

        // Try again
        result = ((numberDecimal / guess) + guess) / 2;
    }
}
```

- 6. while 循环终止后，将 result 变量中的值格式化并在 newtonLabel Label 控件中显示。以与上一任务类似的方式格式化数据。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Display the result
    newtonLabel.Content = string.Format("{0} (Using Newton)", result);
}
```

您完成的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // Get a double from the TextBox
    double numberDouble;

    if (!double.TryParse(inputTextBox.Text, out numberDouble))
    {
        MessageBox.Show("Please enter a double");
        return;
    }

    // Check that the user has entered a positive number
    if (numberDouble <= 0)
    {
        MessageBox.Show("Please enter a positive number");
        return;
    }

    // Use the .NET Framework Math.Sqrt method
    double squareRoot = Math.Sqrt(numberDouble);
    // Format the result and display it
    frameworkLabel.Content = string.Format("{0} (Using .NET Framework)", squareRoot);

    // Newton's method for calculating square roots
    // Get the user input as a decimal
    decimal numberDecimal;
    if (!decimal.TryParse(inputTextBox.Text, out numberDecimal))
    {
        MessageBox.Show("Please enter a decimal");
        return;
    }

    // Specify 10 to the power of -28 as the minimum delta between
    // estimates. This is the minimum range supported by the decimal
    // type. When the difference between 2 estimates is less than this
    // value, then stop.
    decimal delta = Convert.ToDecimal(Math.Pow(10, -28));

    // Take an initial guess at an answer to get started
    decimal guess = numberDecimal / 2;
    // Estimate result for the first iteration
    decimal result = ((numberDecimal / guess) + guess) / 2;
    // While the difference between values for each current iteration
    // is not less than delta, then perform another iteration to
    // refine the answer.
    while (Math.Abs(result - guess) > delta)
    {
        // Use the result from the previous iteration
        // as the starting point
        guess = result;
        // Try again
        result = ((numberDecimal / guess) + guess) / 2;
    }
    // Display the result
    newtonLabel.Content = string.Format("{0} (Using Newton)", result);
}
```

## 任务 5：测试应用程序

- 1. 在调试模式下生成并运行应用程序以测试您的代码。使用下表中显示的测试值，并验证是否计算并显示了正确的平方根。比较两个标签中的值，然后验证使用牛顿法计算的平方根比使用 Math.Sqrt 方法计算的平方根更准确。

| 测试值 | .NET Framework | 牛顿算法 |
| :--- | :--- | :--- |
| 25 | 5 | 5.00000000000000000000000000 |
| 625 | 25 | 25.000000000000000000000000000 |
| 0.0000001 | 0.0001 | 0.000100000000000000000000000000 |
| 10 | 3.16227766016838 | 3.1622776601683793319988935444 |
| 8.8 | 2.96647939483827 | 2.9664793948382651794845589763 |
| 2.0 | 1.4142135623731 | 1.4142135623730950488016887242 |
| 2 | 1.4142135623731 | 1.4142135623730950488016887242 |

- a. 在“调试”菜单上，单击“开始调试”。
- b. 在 TextBox 控件中输入表中“测试值”列的第一个值，然后单击“计算”。
- c. 对表中的每一行重复步骤 b。
- 2. 作为最终测试，尝试值 0.0000000000000000000000000001（小数点后 27 个零）。您能解释结果吗？
- • 程序停止并报告 DivideByZeroException 未处理。此异常发生是因为指定的值小于 decimal 类型允许的值范围，因此 guess 变量中的值为 0。您将在后续模块中了解如何捕获和处理异常。
- 3. 关闭应用程序并返回到 Visual Studio：
- • 在“调试”菜单上，单击“停止调试”。

## 练习 2：将整数数值数据转换为二进制

### 任务 1：创建新的 WPF 应用程序项目

- • 在 E:\Labfiles\Lab 2\Ex2\Starter 文件夹中使用 WPF 应用程序模板创建名为 IntegerToBinary 的新项目。
- a. 在 Visual Studio 中，在“文件”菜单上，指向“新建”，然后单击“项目”。
- b. 在“新建项目”对话框中，在“项目类型”窗格中，展开“Visual C#”，然后单击“Windows”。
- c. 在“模板”窗格中，单击“WPF 应用程序”。
- d. 为对话框中的每个属性指定以下值，然后单击“确定”：
- • 名称：IntegerToBinary。
- • 位置：E:\Labfiles\Lab 2\Ex2\Starter
- • 解决方案名称：IntegerToBinary
- • 为解决方案创建目录：选中复选框。





## 任务 2：创建用户界面

- 1. 将 TextBox、Button 和 Label 控件添加到 MainWindow 窗口中。将它们放置在窗口中的任何位置。
  - a. 在“解决方案资源管理器”中，双击 MainWindow.xaml。
  - b. 单击“工具箱”选项卡。
  - c. 如果“工具箱”的“常见 WPF 控件”部分尚未打开，请将其展开。
  - d. 将 TextBox 控件拖动到 MainWindow 窗口中的任何位置。
  - e. 单击“工具箱”选项卡。
  - f. 将 Button 控件拖动到 MainWindow 窗口中的任何位置。
  - g. 单击“工具箱”选项卡。
  - h. 将 Label 控件拖动到 MainWindow 窗口中的任何位置。

- 2. 使用“属性”窗口，根据以下表格中的值设置每个控件的属性。将任何其他属性保留为默认值。

| 控件 | 属性 | 值 |
|---|---|---|
| TextBox | Name | inputTextBox |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,12,0,0 |
| | Text | 0 |
| | VerticalAlignment | Top |
| | Width | 120 |
| Button | Name | convertButton |
| | Content | Convert |
| | Height | 23 |
| | HorizontalAlignment | Left |
| | Margin | 138,12,0,0 |
| | VerticalAlignment | Top |
| | Width | 75 |
| Label | Name | binaryLabel |
| | Content | 0 |
| | Height | 28 |
| | HorizontalAlignment | Left |
| | Margin | 12,41,0,0 |
| | VerticalAlignment | Top |
| | Width | 120 |

- a. 在 MainWindow 窗口中，单击 TextBox 控件。
- b. 在“属性”窗口中，单击 TextBox 提示旁边的文本 textBox1，然后将名称更改为 inputTextBox。
- c. 在“属性”窗口的属性列表中，找到 Height 属性，然后将其更改为 28。
- d. 对 TextBox 控件的其余属性重复此过程。
- e. 在 MainWindow 窗口中，单击 Button 控件。
- f. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。
- g. 在 MainWindow 窗口中，单击其中一个 Label 控件。
- h. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。
- i. 在 MainWindow 窗口中，单击另一个 Label 控件。
- j. 按照步骤 b 到 d 中描述的过程，为此控件设置指定的属性。

MainWindow 窗口应如以下屏幕截图所示。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_495_0.png)

## 任务 3：添加代码以生成整数值的二进制表示

- 1. 为按钮的 Click 事件创建事件处理程序：
  - a. 在 MainWindow 窗口中，单击 Button 控件。
  - b. 在“属性”窗口中，单击“事件”选项卡。
  - c. 在事件列表中，双击 Click 事件。

- 2. 在 convertButton_Click 方法中，添加代码以读取用户在 inputTextBox TextBox 控件中输入的数据，然后将其转换为 int 类型。将整数值存储在名为 i 的变量中。使用 int 类型的 TryParse 方法执行转换。如果用户输入的文本无效，则显示包含文本“TextBox does not contain an integer”的消息框，然后执行 return 语句以退出方法：

  - 将以下代码示例中的代码添加到 convertButton_Click 方法。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    // Got the integer entered by the user
    int i;
    if (!int.TryParse(inputTextBox.Text, out i))
    {
        MessageBox.Show("TextBox does not contain an integer");
        return;
    }
}
```

- 3. 检查用户输入的值不是负数（整数到二进制的转换算法不适用于负数）。如果是负数，则显示包含文本“Please enter a positive number or zero”的消息框，然后从方法中返回：

  - 将以下代码示例中的语句添加到 convertButton_Click 方法中，位于上一步添加的代码之后。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Check that the user has not entered a negative number
    if (i < 0)
    {
        MessageBox.Show("Please enter a positive number or zero");
        return;
    }
}
```

- 4. 声明一个名为 remainder 的整数变量，并将其初始化为零。在算法的每次迭代中，您将使用此变量来保存将 i 除以 2 后的余数。

  您的代码应类似于以下代码示例。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Remainder will hold the remainder after dividing i by 2
    // after each iteration of the algorithm
    int remainder = 0;
}
```

- 5. 声明一个名为 binary 的 StringBuilder 变量并实例化它。您将使用此变量来构造表示 i 的二进制值的位字符串。

  您的代码应类似于以下代码示例。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Binary will be used to construct the string of bits
    // that represent i as a binary value
    StringBuilder binary = new StringBuilder();
}
```

- 6. 添加一个 do 循环，执行以下任务：
  - a. 计算将 i 除以 2 后的余数，然后将此值存储在 remainder 变量中。
  - b. 将 i 除以 2。
  - c. 将 remainder 的值作为前缀添加到 binary 变量正在构造的字符串的开头。
  当 i 小于或等于零时，终止 do 循环。

  注：要将数据作为前缀插入 StringBuilder 对象，请使用 StringBuilder 类的 Insert 方法，然后在位置 0 插入数据的值。

  您的代码应类似于以下代码示例。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Generate the binary representation of i
    do
    {
        remainder = i % 2;
        i = i / 2;
        binary.Insert(0, remainder);
    }
    while (i > 0);
}
```

- 7. 在 binaryLabel Label 控件中显示 binary 变量的值。

  注：使用 ToString 方法检索 StringBuilder 对象构造的字符串。将 Label 控件的 Content 属性设置为显示此字符串。

  您的代码应类似于以下代码示例。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Display the result
    binaryLabel.Content = binary.ToString();
}
```

您的完成代码应类似于以下代码示例。

```
private void convertButton_Click(object sender, RoutedEventArgs e)
{
    // Get the integer entered by the user
    int i;
    if (!int.TryParse(inputTextBox.Text, out i))
    {
        MessageBox.Show("TextBox does not contain an integer");
        return;
    }

    // Check that the user has not entered a negative number
    if (i < 0)
    {
        MessageBox.Show("Please enter a positive number or zero");
        return;
    }

    // Remainder will hold the remainder after dividing i by 2
    // after each iteration of the algorithm
    int remainder = 0;

    // Binary will be used to construct the string of bits
    // that represent i as a binary value
    StringBuilder binary = new StringBuilder();

    // Generate the binary representation of i
    do
    {
        remainder = i % 2;
        i = i / 2;
        binary.Insert(0, remainder);
    }
    while (i > 0);

    // Display the result
    binaryLabel.Content = binary.ToString();
}
```

## 任务 4：测试应用程序

1. 在调试模式下生成并运行应用程序以测试您的代码。使用以下表格中显示的测试值，并验证二进制表示是否已生成并显示。

| 测试值 | 预期结果 |
|---|---|
| 0 | 0 |
| 1 | 1 |
| -1 | 消息框显示消息 "Please enter a positive number or zero" |
| 10.5 | 消息框显示消息 "TextBox does not contain an integer" |
| Fred | 消息框显示消息 "TextBox does not contain an integer" |
| 4 | 100 |
| 999 | 1111100111 |
| 65535 | 1111111111111111 |
| 65536 | 10000000000000000 |

- a. 在“调试”菜单上，单击“开始调试”。
- b. 在 TextBox 控件中输入表格中“测试值”列的第一个值，然后单击 Calculate。
- c. 验证结果是否与“预期结果”列中的文本匹配。
- d. 对表格中的每一行重复步骤 b 和 c。

2. 关闭应用程序并返回到 Visual Studio：

- • 在“调试”菜单上，单击“停止调试”。





## 练习 3：乘以矩阵

### 任务 1：打开 MatrixMultiplication 项目并查看启动代码

- 1. 打开位于 E:\Labfiles\Lab 2\Ex3\Starter 文件夹中的 MatrixMultiplication 项目：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 2\Ex3\Starter 文件夹。
  - c. 单击 MatrixMultiplication.sln，然后单击“打开”。
- 2. 检查 MainWindow 窗口定义的用户界面：
  - 在“解决方案资源管理器”中，双击 MainWindow.xaml。

用户界面包含三个 Grid 控件、三个 Combo Box 控件和一个 Button 控件。

当应用程序运行时，第一个 Grid 控件（标记为 Matrix 1）表示第一个矩阵，第二个 Grid 控件（标记为 Matrix 2）表示第二个矩阵。用户可以使用 Combo Box 控件指定矩阵的维度，然后在其中的每个单元格内输入数据。有几条规则管理要相乘的矩阵的兼容性，并且 Matrix 2 会自动配置为基于 Matrix 1 中的列数具有适当数量的行。

当用户单击 Calculate 按钮时，Matrix 1 和 Matrix 2 会相乘，结果会显示在标记为 Result Matrix 的 Grid 控件中。结果的维度由 Matrix 1 和 Matrix 2 的形状决定。

以下屏幕截图显示了运行中的完成应用程序。用户已将一个 2x3 矩阵与一个 3x2 矩阵相乘，结果是一个 3x3 矩阵。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_501_0.png)

### 任务 2：定义矩阵数组并使用 Grid 控件中的数据填充它们

- 1. 在 Visual Studio 中，查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。
- 2. 打开 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，展开 MainWindow.xaml，然后双击 MainWindow.xaml.cs。

3. 在 MainWindow 类的顶部，删除注释 TODO Task 2 declare variables，然后添加语句来声明三个名为 matrix1、matrix2 和 result 的二维数组。这些数组中元素的类型应为 double，但每个维度的大小应省略，因为数组将根据用户提供的输入动态调整大小。第一个维度将设置为列数，第二个维度将设置为行数。

你的代码应类似于以下代码示例。

```csharp
public partial class MainWindow : Window
{
 // Declare three arrays of doubles to hold the 3 matrices:
 // The two input matrices and the result matrix
 double[,] matrix1;
 double[,] matrix2;
 double[,] result;
 ...
}
```

4. 在任务列表中，双击任务 TODO Task 2 Copy data from input Grids。此任务位于 buttonCalculate_Click 方法中。

5. 在 buttonCalculate_Click 方法中，删除注释 TODO Task 2 Copy data from input Grids。添加两条调用 getValuesFromGrid 方法的语句。此方法（在启动代码中提供）期望一个 Grid 控件的名称和一个用于用该 Grid 中的数据填充的数组的名称。在第一条语句中，指定该方法应使用 grid1 中的数据来填充 matrix1。在第二条语句中，指定该方法应使用 grid2 中的数据来填充 matrix2。

你的代码应类似于以下代码示例。

```csharp
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
 // Retrieve the contents of the first two grids
 // into the first two matrices
 getValuesFromGrid(grid1, matrix1);
 getValuesFromGrid(grid2, matrix2);
 ...
}
```

6. 删除注释 TODO Task 2 Get the matrix dimensions。声明四个名为 m1columns、m2rows、m1rows 和 m2columns 的整数变量。使用数组第一个维度的 GetLength 方法，用 matrix1 数组中的列数初始化 m1columns 和 m2rows（这也与 matrix2 数组中的行数相同）。使用数组第二个维度的 GetLength 方法，用 matrix1 数组中的行数初始化 m1rows。用 matrix2 数组中的列数初始化 m2columns。

你的代码应类似于以下代码示例。

```csharp
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Discover the dimensions of the input matrices
    // (Remember that the number of columns in the first matrix will
    // always be the same as the number of rows in the second matrix)
    int m1columns = m2rows = matrix1.GetLength(0);
    int m1rows = matrix1.GetLength(1);
    int m2columns = matrix2.GetLength(0);
    ...
}
```

### 任务 3：乘以两个输入矩阵并计算结果

- 1. 在 buttonCalculate_Click 方法中，删除注释 TODO Task 3 Calculate the result。定义一个 for 循环，该循环遍历 matrix1 数组中的所有行。数组的维度是整数，因此使用名为 row 的整数变量作为此 for 循环中的控制变量。保留 for 循环的主体为空；你将在下一步向此循环添加代码。

你的代码应类似于以下代码示例。

```csharp
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
    }
    ...
}
```

- 2. 在 for 循环的主体中，添加一个嵌套 for 循环，该循环遍历 matrix2 数组中的所有列。使用名为 column 的整数变量作为此 for 循环中的控制变量。保留此 for 循环的主体为空。

你的代码应类似于以下代码示例。

```csharp
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
        for (int column = 0; column < m2columns; column++)
        {
        }
    }
    ...
}
```

- 3. **result** 数组中每个单元格的内容是通过将 **matrix1** 中由 row 变量标识的行中的每个项与 **matrix2** 中由 column 变量标识的列中的每个项的乘积相加来计算的。你需要另一个循环来执行此计算，并需要一个变量来在循环计算时存储结果。

在内部 for 循环中，声明一个名为 accumulator 的 double 变量，然后将其初始化为零。

你的代码应类似于以下代码示例。

```csharp
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
        for (int column = 0; column < m2columns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;
        }
    }
    ...
}
```

- 4. 在 accumulator 变量声明之后添加另一个嵌套 **for** 循环。此循环应遍历 **matrix1** 数组中当前行的所有列。使用名为 cell 的整数变量作为此 **for** 循环中的控制变量。保留此 **for** 循环的主体为空。

你的代码应类似于以下代码示例。

```csharp
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
        for (int column = 0; column < m2columns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;
            // Iterate over the columns in the row in matrix1
            // for (int cell = 0; cell < m1columns; cell++)
            {
            }
        }
    }
    ...
}
```

- 5. 在此 for 循环的主体中，将 matrix1[cell, row] 中的值与 matrix2[column, cell] 中的值相乘，然后将结果添加到 accumulator。你的代码应类似于以下代码示例。

```csharp
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < m1rows; row++)
    {
        for (int column = 0; column < m2columns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;
            // Iterate over the columns in the row in matrix1
            // for (int cell = 0; cell < m1columns; cell++)
            {
                // Multiply the value in the current column in the
                // current row in matrix1 with the value in the
                // current row in the current column in matrix2 and
                // add the result to accumulator
                accumulator +=
                    matrix1[cell, row] * matrix2[column, cell];
            }
        }
    }
    ...
}
```





- 6. 在最内层 **for** 循环的右花括号之后，将 accumulator 中的值存储在 **result** 数组中。该值应存储在 column 和 row 变量所标识的单元格中。您的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Calculate the value for each cell in the result matrix
    for (int row = 0; row < mRows; row++)
    {
        for (int column = 0; column < mColumns; column++)
        {
            // Initialize the value for the result cell
            double accumulator = 0;
            // Iterate over the columns in the row in matrix1
            for (int cell = 0; cell < mColumns_mRows; cell++)
            {
                // Multiply the value in the current column in the
                // current row in matrix1 with the value in the
                // current row in the current column in matrix2 and
                // add the result to accumulator
                accumulator +=
                matrix1[cell, row] * matrix2[column, cell];
            }
            result[column, row] = accumulator;
        }
    }
    ...
}
```

### 任务 4：显示结果并测试应用程序

- 1. 在 buttonCalculate_Click 方法中，删除注释 TODO 任务 4 显示结果。入门代码包含一个名为 initializeGrid 的方法，该方法在 WPF 窗口的 Grid 控件中显示数组的内容。添加一条调用此方法的语句。指定该方法应使用 grid3 Grid 控件显示 result 数组的内容。您的代码应类似于以下代码示例。

```
private void buttonCalculate_Click(object sender, RoutedEventArgs e)
{
    ...
    // Display the results of your calculation in the third Grid
    //initializeGrid(grid3, result);
}
```

- 2. 生成解决方案并更正任何错误：

- * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 3. 在调试模式下运行应用程序：

- * 在“调试”菜单上，单击“开始调试”

- 4. 在 MainWindow 窗口中，将 Matrix 1 定义为 3x2 矩阵，将 Matrix 2 定义为 3x3 矩阵。

> 注：Matrix 2 矩阵的行数由 Matrix 1 矩阵的列数决定。

- a. 在第一个 ComboBox 控件中，选择 Matrix 1: 3 列。

- b. 在第二个 ComboBox 控件中，选择 Matrix 1: 2 行。

- c. 在第三个 ComboBox 控件中，选择 Matrix 2: 3 列。

- 5. 按以下表格所示指定矩阵中单元格的值。

| 矩阵 1 | | |
| --- | --- | --- |
| 1 | 5 | -9 |
| 3 | -7 | 11 |

| 矩阵 2 | | |
| --- | --- | --- |
| 2 | -8 | 14 |
| 4 | -10 | 16 |
| 6 | -12 | 18 |

- 6. 单击计算。验证结果矩阵是否显示以下表格中的值。

| 结果 | | |
| --- | --- | --- |
| -32 | 50 | -68 |
| 44 | -86 | 128 |

- 7. 按以下表格所示更改 Matrix 2 中的数据。

| 矩阵 2 | | |
| --- | --- | --- |
| 1 | 0 | 0 |
| 0 | 1 | 0 |
| 0 | 0 | 1 |

- 8. 单击计算。验证结果矩阵是否显示以下表格中的值。

| 结果 | | |
| --- | --- | --- |
| 1 | 5 | -9 |
| 3 | -7 | 11 |

Matrix 2 是一个单位矩阵的示例。当将矩阵乘以单位矩阵时，结果与原始矩阵定义的数据相同（它是常规算术中将值乘以 1 的矩阵等效值）。在此示例中，结果矩阵中的值与 Matrix 1 中的值相同。

- 9. 按以下表格所示再次更改 Matrix 2 中的数据。

| 矩阵 2 | | |
| --- | --- | --- |
| -1 | 0 | 0 |
| 0 | -1 | 0 |
| 0 | 0 | -1 |

- 10. 单击计算。验证结果矩阵是否显示以下表格中的值。

| 结果 | | |
| --- | --- | --- |
| -1 | -5 | 9 |
| -3 | 7 | -11 |

这一次，Result 中的值与 Matrix 1 中的值相同，只是每个元素的符号都被反转（Matrix 2 是常规算术中 -1 的矩阵等效值）。

- 11. 关闭 MainWindow 窗口。

- 12. 关闭 Visual Studio：

- • 在“文件”菜单上，单击“退出”。

## 声明和调用方法

### 实验 3：声明和调用方法

### 练习 1：使用欧几里得算法计算两个整数的最大公约数

### 任务 1：打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft® Visual Studio® 2010：

- • 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。

- 3. 从 E:\Labfiles\Lab 3\Snippets 文件夹导入代码片段：

- a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。

- b. 在“代码片段管理器”对话框中，单击“添加”。

- c. 在“代码片段目录”对话框中，移到 E:\Labfiles \Lab 3\Snippets 文件夹，然后单击“选择文件夹”。

- d. 在“代码片段管理器”对话框中，单击“确定”。

- 4. 打开 E:\Labfiles\Lab 3\Ex1\Starter 文件夹中的 Euclid 解决方案：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 3\Ex1 \Starter 文件夹，单击 Euclid.sln，然后单击“打开”。

### 任务 2：实现欧几里得算法

- 1. 查看任务列表：

- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

- b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

- 2. 使用任务列表窗口导航到 TODO 练习 1，任务 2 任务。该任务位于 GCDAlgorithms.cs 文件中：

- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

- b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

- c. 在任务列表窗口中，双击 TODO 练习 1，任务 2。

- 3. 在 GCDAlgorithms 类中，删除 TODO 练习 1，任务 2 注释，并声明一个名为 FindGCDEuclid 的公共静态方法。该方法应接受名为 a 和 b 的两个整数参数，并返回一个整数值。
您的代码应类似于以下代码示例。

```
...
static class GCDAlgorithms
{
    public static int FindGCDEuclid(int a, int b)
    {
    }
}
...
```

- 4. 在 FindGCDEuclid 方法中，添加代码，使用欧几里得算法计算并返回参数 a 和 b 指定的值的最大公约数 (GCD)。
- 欧几里得算法的工作原理如下：
- a. 如果 a 为零，则 a 和 b 的 GCD 为 b。
- b. 否则，当 a 大于 b 时，反复从 a 中减去 b；当 b 大于 a 时，反复从 b 中减去 a，直到 b 为零。
- c. 两个原始参数的 GCD 是 a 中的新值。
- 您的代码应类似于以下代码示例。

```
...
static class GCDAlgorithms
{
    public static int FindGCDEuclid(int a, int b)
    {
        if (a == 0) return b;
        while (b != 0)
        {
            if (a > b)
            {
                a = a - b;
            }
            else
            {
                b = b - a;
            }
        }
        return a;
    }
}
...
```

### 任务 3：测试 FindGCDEuclid 方法

- 1. 使用任务列表窗口导航到 TODO 练习 1，任务 3 任务。

该任务位于 MainWindow.xaml.cs 文件中。这是用于测试 FindGCDEuclid 方法并显示结果的 Windows® Presentation Foundation (WPF) 窗口的代码隐藏文件：

- • 在任务列表窗口中，双击 TODO 练习 1，任务 3。

- 2. 删除 TODO 练习 1，任务 3 注释，添加代码以调用 GCDAlgorithms 类的静态 FindGCDEuclid 方法，并在 resultEuclid 标签控件中显示结果。在方法调用中，使用 firstNumber 和 secondNumber 变量作为参数（这些变量包含用户在 WPF 窗口中输入的值）。最后，结果应按以下代码示例所示格式化。

提示：设置标签控件的 Content 属性以在标签中显示数据。使用 String.Format 方法创建格式化字符串。

您的代码应类似于以下代码示例。





```csharp
... (sender == findGCD) // Euclid for two integers
if {
    // Invoke the FindGCD method and display the result
    this.resultEuclid.Content =
    String.Format("Euclid: {0}",
    GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber));
}
...
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在第一个文本框中，键入 2806

- 6. 在第二个文本框中，键入 345，然后单击“查找 GCD (2 个整数)”。应显示结果 23，如以下屏幕截图所示。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_513_0.png)

- 7. 使用该窗口计算以下表中指定值的 GCD，并验证显示的结果与表中的结果匹配。

| 第一个数字 | 第二个数字 | 结果 |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 10 | 10 |
| 25 | 10 | 5 |
| 25 | 100 | 25 |
| 26 | 100 | 2 |
| 27 | 100 | 1 |

- 8. 关闭 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“停止调试”

## 任务 4：为 FindGCDEuclid 方法创建单元测试

- 1. 打开 GCDAlgorithms.cs 文件：
  - 在解决方案资源管理器中，双击 GCDAlgorithms.cs。

- 2. 在 GCDAlgorithms 类中，为 FindGCDEuclid 方法创建单元测试。创建一个名为 GCD Test Project 的新测试项目来存放单元测试：
  - a. 在 GCDAlgorithms 类中，右键单击 FindGCDEuclid 方法，然后单击“创建单元测试”。
  - b. 在“创建单元测试”对话框中，确保已选中 FindGCDEuclid(System.Int32, System.Int32) 复选框，确保输出项目设置为“创建新的 Visual C# 测试项目”，然后单击“确定”。
  - c. 在“新建测试项目”对话框中，在“为新项目输入名称”中，键入 GCD Test Project，然后单击“创建”。
  - d. 如果显示“你已对测试进行更改”对话框，请单击“确定”。

- 3. 在 GCD Test Project 项目中，在 GCDAlgorithmsTest.cs 文件中，找到 FindGCDEuclidTest 方法。
  - 在代码编辑器窗口中，在 GCDAlgorithmsTest 类中，找到 FindGCDEuclidTest 方法。

- 4. 在 FindGCDEuclidTest 方法中，将变量 a 设置为 2806，将变量 b 设置为 345，将变量 expected 设置为 23，然后删除 Assert.Inconclusive 方法调用。
  你的代码应类似于以下代码示例。

```
...
[TestMethod()]
public void FindGCDEuclidTest()
{
    int a = 2806; // TODO: Initialize to an appropriate value
    int b = 345; // TODO: Initialize to an appropriate value
    int expected = 23; // TODO: Initialize to an appropriate value
    int actual;
    actual = GCDAlgorithms.FindGCDEuclid(a, b);
    Assert.AreEqual(expected, actual);
}
...
```

- 5. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示：
  - a. 在“测试”菜单上，指向“Windows”，然后单击“测试视图”。
  - b. 如果出现“你已对测试进行更改”对话框，请单击“确定”。
  - c. 在“测试视图”窗口中，单击“刷新”按钮。

- 6. 运行 FindGCDEuclidTest 测试并验证测试已成功运行：
  - a. 在“测试视图”窗口中，右键单击 FindGCDEuclidTest，然后单击“运行选定内容”。
  - b. 在“测试结果”窗口中，验证 FindGCDEuclidTest 测试已通过。

## 练习 2：计算三个、四个或五个整数的 GCD

### 任务 1：打开入门项目

- 在 E:\Labfiles\Lab 3\Ex2\Starter 文件夹中打开 Euclid 解决方案。

此解决方案包含练习 1 中代码的已完成副本：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 3\Ex2\Starter 文件夹，单击 Euclid.sln，然后单击“打开”。

### 任务 2：向 GCDAlgorithms 类添加重载方法

- 1. 在 Visual Studio 中，查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 使用“任务列表”窗口导航到“TODO Exercise 2, Task 2”任务：
  - 在“任务列表”窗口中，双击“TODO Exercise 2, Task 2”。

- 3. 在 GCDAlgorithms 类中，删除“TODO Exercise 2, Task 2”注释，然后声明 FindGCDEuclid 方法的重载版本。该方法应接受名为 a、b 和 c 的三个整数参数，并返回一个整数值。

你的代码应类似于以下代码示例。

```
...
static class GCDAlgorithms
{
    ...
    public static int FindGCDEuclid(int a, int b, int c)
    {
    }
}
...
```

- 4. 在新方法中，添加使用原始 FindGCDEuclid 方法查找参数 a 和 b 的 GCD 的代码。将结果存储在名为 d 的新变量中。

你的代码应类似于以下代码示例。

```
...
public static int FindGCDEuclid(int a, int b, int c)
{
    int d = FindGCDEuclid(a, b);
}
...
```

- 5. 向原始 FindGCDEuclid 方法添加第二个调用，以查找变量 d 和参数 c 的 GCD。将结果存储在名为 e 的新变量中。

你的代码应类似于以下代码示例。

```
...
public static int FindGCDEuclid(int a, int b, int c)
{
    int d = FindGCDEuclid(a, b);
    int e = FindGCDEuclid(d, c);
}
...
```

- 6. 添加代码以从 FindGCDEuclid 方法返回参数 e。

你的代码应类似于以下代码示例。

```
...
public static int FindGCDEuclid(int a, int b, int c)
{
    int d = FindGCDEuclid(a, b);
    int e = FindGCDEuclid(d, c);

    return e;
}
...
```

- 7. 声明 FindGCDEuclid 方法的另一个重载版本。该方法应接受名为 a、b、c 和 d 的四个整数参数，并返回一个整数值。使用其他 FindGCDEuclid 方法重载查找这些参数的 GCD 并返回结果。

你的代码应类似于以下代码示例。

```
...
public static int FindGCDEuclid(int a, int b, int c, int d)
{
    int e = FindGCDEuclid(a, b, c);
    int f = FindGCDEuclid(e, d);
    return f;
}
...
```

- 8. 声明 FindGCDEuclid 方法的另一个重载版本。该方法应接受名为 a、b、c、d 和 e 的五个整数参数，并返回一个整数值。使用其他 FindGCDEuclid 方法重载查找这些参数的 GCD 并返回结果。

你的代码应类似于以下代码示例。

```
...
public static int FindGCDEuclid(int a, int b, int c, int d, int e)
{
    int f = FindGCDEuclid(a, b, c, d);
    int g = FindGCDEuclid(f, e);
    return g;
}
...
```

此任务结束时，GCDAlgorithms 类应类似于以下代码示例。

```
...
static class GCDAlgorithms
{
    ...
    // TODO Exercise 2, Task 2
    // Add overloaded methods for 3,4, and 5 integers
    public static int FindGCDEuclid(int a, int b, int c)
    {
        int d = FindGCDEuclid(a, b);
        int e = FindGCDEuclid(d, c);
        return e;
    }

    public static int FindGCDEuclid(int a, int b, int c, int d)
    {
        int e = FindGCDEuclid(a, b, c);
        int f = FindGCDEuclid(e, d);
        return f;
    }

    public static int FindGCDEuclid(int a, int b, int c, int d, int e)
    {
        int f = FindGCDEuclid(a, b, c, d);
        int g = FindGCDEuclid(f, e);
        return g;
    }
}
...
```

### 任务 3：测试重载方法

- 1. 使用“任务列表”窗口导航到“TODO Exercise 2, Task 3”任务。

此任务位于可用于测试代码的 WPF 窗口代码中：

- 在“任务列表”窗口中，双击“TODO Exercise 2, Task 3”。

- 2. 删除“TODO Exercise 2, Task 3”注释，找到 else if (sender == findGCD3) 块，并修改将 resultEuclid 标签的 Content 属性设置为 "N/A" 的语句，如下所示：
  - a. 调用接受三个参数的 FindGCDEuclid 重载，并将变量 firstNumber、secondNumber 和 thirdNumber 作为参数传递。
  - b. 在 resultEuclid 标签控件中显示结果。结果应按以下代码示例所示格式化。

Euclid: result

你的代码应类似于以下代码示例。

```
... else if (sender == findGCD3) // Euclid for three integers
{
    this.resultEuclid.Content =
    String.Format("Euclid: {0}",
    GCDAlgorithms.FindGCDEuclid(
    firstNumber,
    secondNumber,
    thirdNumber));
    this.resultStein.Content = "N/A";
}
...
```

- 3. 找到 else if (sender == findGCD3) 块、else if (sender == findGCD4) 块和 else if (sender == findGCD5) 块，并修改



将 resultEuclid 标签的 Content 属性设置为 "N/A" 的语句。使用 firstNumber、secondNumber、thirdNumber、fourthNumber 和 fifthNumber 变量作为参数调用相应的 FindGCDEuclid 重载。在 resultEuclid 标签控件中显示结果。

你的代码应类似于以下代码示例。

```
...
private void FindGCD_Click(object sender, RoutedEventArgs e)
{
    ...
    // TODO Exercise 2, Task 3
    // Call the overloaded methods for 3, 4 and 5 integers
    else if (sender == findGCD3) // Euclid for three integers
    {
        this.resultEuclid.Content =
            String.Format("Euclid: {0}",
            GCDAlgorithms.FindGCDEuclid(
            firstNumber, secondNumber, thirdNumber));
        this.resultStein.Content = "N/A";
    }
    else if (sender == findGCD4) // Euclid for four integers
    {
        this.resultEuclid.Content =
            String.Format("Euclid: {0}",
            GCDAlgorithms.FindGCDEuclid(
            firstNumber, secondNumber, thirdNumber, fourthNumber));
        this.resultStein.Content = "N/A";
    }
    else if (sender == findGCD5) // Euclid for five integers
    {
        this.resultEuclid.Content =
            String.Format("Euclid: {0}",
            GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber,
            thirdNumber, fourthNumber, fifthNumber));
        this.resultStein.Content = "N/A";
    }
}
...
```

- 4. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 5. 运行 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“开始调试”

- 6. 在 GreatestCommonDivisor 应用程序的 MainWindow 窗口中，键入值 7396 1978 1204 30 258，然后单击“查找 GCD (5 个整数)”。验证是否显示结果 86。

- 7. 使用窗口计算以下表中指定值的 GCD，并验证显示的结果与表中的结果匹配。

| 第一个数字 | 第二个数字 | 第三个数字 | 第四个数字 | 第五个数字 | 结果 |
|---|---|---|---|---|---|
| 2806 | 345 | 0 | 0 | 0 | 23 |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 1 | 1 |
| 12 | 24 | 36 | 48 | 60 | 12 |
| 13 | 24 | 36 | 48 | 60 | 1 |
| 14 | 24 | 36 | 48 | 60 | 2 |
| 15 | 24 | 36 | 48 | 60 | 3 |
| 16 | 24 | 36 | 48 | 60 | 4 |
| 0 | 24 | 36 | 48 | 60 | 12 |

- 8. 关闭 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

## 任务 4：为重载方法创建单元测试

- 1. 在 Visual Studio 中，查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 使用任务列表窗口导航到 TODO 练习 2，任务 4 任务：
  - 在任务列表窗口中，双击 TODO 练习 2，任务 4。

3. 删除 TODO 练习 2，任务 4 注释并添加名为 FindGCDEuclidTest1 的测试方法。

你的代码应类似于以下代码示例。

```
...
[TestMethod()]
public void FindGCDEuclidTest1()
{
}
...
```

4. 在 FindGCDEuclidTest1 方法中，声明名为 a、b、c 和 expected 的四个变量，并分别为其赋值 7396、1978、1204 和 86。

你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDEuclidTest1()
{
    int a = 7396;
    int b = 1978;
    int c = 1204;
    int expected = 86;
}
```

5. 声明名为 actual 的变量，并为其赋值为对 FindGCDEuclid 方法的调用结果。使用变量 a、b 和 c 作为参数。

你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDEuclidTest1()
{
    int a = 7396;
    int b = 1978;
    int c = 1204;
    int expected = 86;
    int actual = GCDAlgorithms.FindGCDEuclid(a, b, c);
}
```

6. 调用 Assert 类的 AreEqual 静态方法，并将 expected 和 actual 变量作为参数传递。

你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDEuclidTest1()
{
    int a = 7396;
    int b = 1978;
    int c = 1204;
    int expected = 86;
    int actual = GCDAlgorithms.FindGCDEuclid(a, b, c);
    Assert.AreEqual(expected, actual);
}
```

7. 重复步骤 4–6 以创建另外两个测试方法来测试其他 FindGCDEuclid 方法重载。创建名为 FindGCDEuclidTest2 和 FindGCDEuclidTest3 的测试方法。对 FindGCDEuclidTest2 方法使用值 7396、1204 和 430，对 FindGCDEuclidTest3 方法使用值 7396、1978、1204、430 和 258。两种情况下结果应为 86。

你的代码应类似于以下代码示例。

```
...
[TestClass()]
public class GCDAlgorithmsTest
{
    ...
    // Add unit tests for the new methods
    [TestMethod()]
    public void FindGCDEuclidTest1()
    {
        int a = 7396;
        int b = 1978;
        int c = 1204;
        int expected = 86;
        int actual = GCDAlgorithms.FindGCDEuclid(a, b, c);
        Assert.AreEqual(expected, actual);
    }

    [TestMethod()]
    public void FindGCDEuclidTest2()
    {
        int a = 7396;
        int b = 1978;
        int c = 1204;
        int d = 430;
        int expected = 86;
        int actual = GCDAlgorithms.FindGCDEuclid(a, b, c, d);
        Assert.AreEqual(expected, actual);
    }

    [TestMethod()]
    public void FindGCDEuclidTest3()
    {
        int a = 7396;
        int b = 1978;
        int c = 1204;
        int d = 430;
        int e = 258;
        int expected = 86;
        int actual = GCDAlgorithms.FindGCDEuclid(a, b, c, d, e);
        Assert.AreEqual(expected, actual);
    }
    ...
}
```

- 8. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示：
  - a. 在 **“测试”** 菜单上，指向 **“窗口”**，然后单击 **“测试视图”**。
  - b. 在“测试视图”窗口中，单击 **“刷新”** 按钮。

- 9. 运行 FindGCDEuclidTest、FindGCDEuclidTest1、FindGCDEuclidTest2 和 FindGCDEuclidTest3 测试并验证测试是否成功运行：
  - a. 在“测试视图”窗口中，选择 FindGCDEuclidTest、FindGCDEuclidTest1、FindGCDEuclidTest2 和 FindGCDEuclidTest3 测试，右键单击，然后单击 **运行所选内容**。
  - b. 在“测试结果”窗口中，验证测试是否通过。

## 练习 3：比较两种算法的效率

### 任务 1：打开启动项目

- 打开 E:\Labfiles\Lab 3\Ex3\Starter 文件夹中的 Stein 解决方案。

此解决方案包含练习 2 中代码的已完成副本：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 3\Ex3\Starter 文件夹，单击 Stein.sln，然后单击“打开”。

### 任务 2：实现 Stein 算法

- 1. 打开 GCDAlgorithms.cs 文件：
  - 在解决方案资源管理器中，双击 GCDAlgorithms.cs。

- 2. 在 GCDAlgorithms 类的末尾，删除 TODO 注释并声明名为 FindGCDStein 的公共静态方法。该方法应接受名为 u 和 v 的两个整数参数，并返回一个整数值。你的代码应类似于以下代码示例。

```
...
static class GCDAlgorithms
{
    ...
    public static int FindGCDStein(int u, int v)
    {
    }
    ...
}
```

- 3. 在 FindGCDStein 方法中，添加以下代码示例中的代码，该代码使用 Stein 算法计算并返回参数 u 和 v 指定的值的 GCD。你可以手动键入此代码，或使用 Mod03Stein 代码片段。

> 注意：出于本练习的目的，您无需理解此代码。但是，如果您有时间，可能希望将此方法与练习场景中描述的算法进行比较。请注意，此代码使用左移 (<<) 和右移 (>>) 运算符来执行乘以 2 和除以 2 的快速操作。如果将整数值左移一位，结果与将整数值乘以 2 相同。同样，如果将整数值右移一位，结果与将整数值除以 2 相同。此外，| 运算符在两个整数值之间执行按位 OR 操作。因此，如果 u 或 v 为零，表达式 u | v 是返回任一非零变量值的快速方法，如果两者均为零则返回零。同样，& 运算符执行按位 AND 操作，因此表达式 u & 1 是确定 u 的值是奇数还是偶数的快速方法。

```
static public int FindGCDStein(int u, int v)
{
    int k;

    // Step 1.
```





```
// gcd(0, v) = v, because everything divides zero,
// and v is the largest number that divides v.
// Similarly, gcd(u, 0) = u. gcd(0, 0) is not typically
// defined, but it is convenient to set gcd(0, 0) = 0.
if (u == 0 || v == 0)
    return u | v;

// Step 2.
// If u and v are both even, then gcd(u, v) = 2·gcd(u/2, v/2),
// because 2 is a common divisor.
for (k = 0; ((u | v) & 1) == 0; ++k)
{
    u >>= 1;
    v >>= 1;
}

// Step 3.
// If u is even and v is odd, then gcd(u, v) = gcd(u/2, v),
// because 2 is not a common divisor.
// Similarly, if u is odd and v is even,
// then gcd(u, v) = gcd(u, v/2).
while ((u & 1) == 0)
    u >>= 1;

// Step 4.
// If u and v are both odd, and u >= v,
// then gcd(u, v) = gcd((u - v)/2, v).
// If both are odd and u < v, then gcd(u, v) = gcd((v - u)/2, u).
// These are combinations of one step of the simple
// Euclidean algorithm,
// which uses subtraction at each step, and an application
// of step 3 above.
// The division by 2 results in an integer because the
// difference of two odd numbers is even.
do
{
    while ((v & 1) == 0)  // Loop x
        v >>= 1;

    // Now u and v are both odd, so diff(u, v) is even.
    // Let u = min(u, v), v = diff(u, v)/2.
    if (u < v)
    {
        v -= u;
    }
    else
    {
        int diff = u - v;
        u = v;
v = diff;
}
v >>= 1;
// Step 5.
// Repeat steps 3-4 until u = v, or (one more step)
// until u = 0.
// In either case, the result is (2^k) * v, where k is
// the number of common factors of 2 found in step 2.
} while (v != 0);
u <<= k;
return u;
}
```

## Task 3: 测试 FindGCDStein 方法

- 1. 打开 MainWindow.xaml.cs 文件：
  - 在解决方案资源管理器中，双击 MainWindow.xaml.cs。

- 2. 在 MainWindow 类中，在 FindGCD_Click 方法中，找到 TODO Exercise 3, Task 2 注释。删除此注释，并替换设置 resultStein 标签的 Content 属性的语句，改为使用变量 firstNumber 和 secondNumber 作为参数调用 FindGCDStein 方法的代码。在 resultStein 标签控件中显示结果。结果应按以下代码示例格式化。

> Stein: 结果

你的代码应类似于以下代码示例。

```
if (sender == findGCD) // Euclid for two integers
{
    // Do the calculations

    this.resultEuclid.Content =
        String.Format("Euclid: {0}",
        GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber));
    // Call the method that implements Stein's algorithm and display
    // the results

    this.resultStein.Content =
        String.Format("Stein: {0}",
        GCDAlgorithms.FindGCDStein(firstNumber, secondNumber));
    ...
}
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“开始调试”

- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD (2 个整数)”。
  - 验证两个标签中是否显示值 4。

- 6. 关闭 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

- 7. 打开 GCDAlgorithmsTest.cs 文件：
  - 在解决方案资源管理器中，双击 GCDAlgorithmsTest.cs。

- 8. 在 GCDAlgorithmsTest 类的末尾，找到 TODO Exercise 3, Task 2 注释，删除该注释，然后添加一个名为 FindGCDSteinTest 的测试方法。
  - 你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDSteinTest()
{...}
```

- 9. 在 FindGCDSteinTest 方法中，声明三个名为 u、v 和 expected 的变量，并分别为它们赋值 298467352、569484 和 4。
  - 你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDSteinTest()
{
int u = 298467352;
int v = 569484;
int expected = 4;
}
```

- 10. 声明一个名为 actual 的变量，并为其赋值为对 FindGCDStein 方法的调用结果。使用变量 u 和 v 作为参数。
  - 你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDSteinTest()
{
    int u = 298467352;
    int v = 569484;
    int expected = 4;
    int actual = GCDAlgorithms.FindGCDStein(u, v);
}
```

- 11. 调用 Assert 类的静态 AreEqual 方法，并将 expected 和 actual 变量作为参数传递。
  - 你的代码应类似于以下代码示例。

```
[TestMethod()]
public void FindGCDSteinTest()
{
    int u = 298467352;
    int v = 569484;
    int expected = 4;
    int actual = GCDAlgorithms.FindGCDStein(u, v);
    Assert.AreEqual(expected, actual);
}
```

- 12. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示：
  - a. 在“测试”菜单上，指向“Windows”，然后单击“测试视图”。
  - b. 在“测试视图”窗口中，单击“刷新”按钮。

- 13. 运行 FindGCDSteinTest 测试，并验证测试是否成功运行：
  - a. 在“测试视图”窗口中，右键单击 FindGCDSteinTest 测试，然后单击“运行选定内容”。
  - b. 在“测试结果”窗口中，验证测试是否通过。

## Task 4: 添加代码以测试算法的性能

- 1. 打开 GCDAlgorithms.cs 文件：
  - 在解决方案资源管理器中，双击 GCDAlgorithms.cs。

- 2. 在 GCDAlgorithms 类中，找到接受两个参数的 FindGCDEuclid 方法，并修改方法签名以接受名为 time 且类型为 long 的 out 参数。
  - 你的代码应类似于以下代码示例。

```
...
static public int FindGCDEuclid(int a, int b, out long time)
{
...

```

- 3. 在 FindGCDEuclid 方法开始处，添加代码将 time 参数初始化为零，创建一个名为 sw 的新 Stopwatch 对象，并启动秒表。
  - Stopwatch 类用于对代码计时。Start 方法启动内部计时器。随后可以使用 Stop 方法停止计时器，并通过查询 ElapsedMilliseconds 或 ElapsedTicks 属性来确定启动和停止计时器之间的间隔时间。
  - 你的代码应类似于以下代码示例。

```
...
static public int FindGCDEuclid(int a, int b, out long time)
{
time = 0;
Stopwatch sw = new Stopwatch();
sw.Start();
...
```

- 4. 在 FindGCDEuclid 方法结束处，在 return 语句之前，添加代码停止 Stopwatch 对象，并将 time 参数设置为 Stopwatch 对象的经过滴答数。
  - 你的代码应类似于以下代码示例。

```
...
sw.Stop();
time = sw.ElapsedTicks;
return a;
}
...
```

- 5. 注释掉其他 FindGCDEuclid 方法重载。

- 6. 修改 FindGCDStein 方法以包含 time 输出参数，并添加代码记录每个方法运行所需的时间。请注意，FindGCDStein 方法包含两个 return 语句，你应在每个 return 语句之前记录时间。
  - 你的代码应类似于以下代码示例。

```
...
static public int FindGCDStein(int u, int v, out long time)
{
time = 0;
Stopwatch sw = new Stopwatch();
sw.Start();
int k;
// Step 1.
// gcd(0, v) = v, because everything divides zero, and
// v is the largest number that divides v.
// Similarly, gcd(u, 0) = u. gcd(0, 0) is not typically
// defined, but it is convenient to set gcd(0, 0) = 0.
if (u == 0 || v == 0)
{
sw.Stop();
time = sw.ElapsedTicks;
return u | v;
}
...
sw.Stop();
time = sw.ElapsedTicks;
return u;
}
...
```

- 7. 打开 MainWindow.xaml.cs 文件：
  - 在解决方案资源管理器中，双击 MainWindow.xaml.cs。

- 8. 在 FindGCD_Click 方法中，修改对 FindGCD_Euclid 方法和 FindGCD_Stein 方法的每个调用以使用更新的方法签名，如下所示：
  - a. 对于调用 Euclid 算法，创建一个名为 timeEuclid 的 long 变量。
  - b. 对于调用 Stein 算法，创建一个名为 timeStein 的 long 变量。
  - c. 按以下代码示例所示格式化标签中显示的结果。

```
[Euclid]
Euclid: result, Time (ticks): result
[Stein]
Stein: result, Time (ticks): result
```

  - 你的代码应类似于以下代码示例。

```
...
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    long timeEuclid;
    long timeStein;
    // Do the calculations
    this.resultEuclid.Content =
    String.Format("{Euclid: {0}, Time (ticks): {1}",
    GCDAlgorithms.FindGCD_Euclid(firstNumber, secondNumber,
    out timeEuclid), timeEuclid);
    this.resultStein.Content = String.Format("{Stein: {0}, Time
    (ticks): {1}", GCDAlgorithms.FindGCD_Stein(firstNumber,
    secondNumber, out timeStein), timeStein);
}
```

- 9. 注释掉调用 FindGCD_Euclid 方法重载版本的代码。
  - 你的代码应类似于以下代码示例。

```
...
else if (sender == findGCD3) // Euclid for three integers
{
    // this.resultEuclid.Content = String.Format("{Euclid: {0}",
    // GCDAlgorithms.FindGCD_Euclid(firstNumber,
    // secondNumber, thirdNumber);
    // this.resultStein.Content = "N/A";
}
else if (sender == findGCD4) // Euclid for four integers
```





```
{
    this.resultEuclid.Content = String.Format("Euclid: {0}",
    // GCDAlgorithms.FindGCD Euclid(firstNumber,
    //     secondNumber, thirdNumber, fourthNumber));
    this.resultStein.Content = "N/A";
}
else if (sender == findGCDs) // Euclid for five integers
{
    this.resultEuclid.Content = String.Format("Euclid: {0}",
    // GCDAlgorithms.FindGCD Euclid(firstNumber,
    //     secondNumber, thirdNumber, fourthNumber, fifthNumber));
    this.resultStein.Content = "N/A";
}
...
```

- 10. 打开 GCDAlgorithmsTest.cs 文件：
  - • 在“解决方案资源管理器”中，双击 GCDAlgorithmsTest.cs。
- 11. 修改 FindGCD EuclidTest 和 FindGCD SteinTest 方法以使用新的方法签名。注释掉方法 FindGCD EuclidTest1、FindGCD EuclidTest2 和 FindGCD EuclidTest3。

你的代码应类似于以下代码示例。

```
[TestClass()]
public class GCDAlgorithmsTest
{
    ...

    [TestMethod()]
    public void FindGCD EuclidTest()
    {
        int a = 298467352;
        int b = 569484;
        long time;
        int expected = 4;
        int actual;
        actual = GCDAlgorithms.FindGCD Euclid(a, b, out time);
        Assert.AreEqual(expected, actual);
    }

    ...

    [TestMethod()]
    public void FindGCD SteinTest()
```

```
{
    int u = 298467352;
    int v = 569484;
    long time;
    int expected = 4;
    int actual = GCDAlgorithms.FindGCDStein(u, v, out time);
    Assert.AreEqual(expected, actual);
}
```

- 12. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 13. 运行 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“开始调试”。

14. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD（2 个整数）”。应显示结果 4。Euclid 算法报告的时间应大约是 Stein 算法时间的三倍。

注意：两个值之间的差异越大，Stein 算法相比于 Euclid 算法就越高效。如果有时间，请尝试使用不同的值进行实验。

- 15. 关闭 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“停止调试”。
- 16. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示：
  - a. 在“测试”菜单上，指向“Windows”，然后单击“测试视图”。
  - b. 在“测试视图”窗口中，单击“刷新”按钮。
- 17. 运行 FindGCDEuclidTest 和 FindGCDSteinTest 方法并验证测试是否成功运行：
  - a. 在“测试视图”窗口中，选择 FindGCDEuclidTest 和 FindGCDSteinTest 测试，右键单击，然后单击“运行选定内容”。
  - b. 在“测试结果”窗口中，验证测试是否通过。

## 练习 4：以图形方式显示结果

### 任务 1：打开启动项目

- • 在 E:\Labfiles\Lab 3\Ex4\ Starter 文件夹中打开 Charting 解决方案。

此解决方案包含练习 3 中代码的完整副本：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 3\Ex4 \Starter 文件夹，单击 Charting.sln，然后单击“打开”。

### 任务 2：以图形方式显示算法计时

- 1. 打开 MainWindow.xaml.cs 文件：
  - • 在“解决方案资源管理器”中，双击 MainWindow.xaml.cs。
- 2. 在 FindGCD_Click 方法中，找到“调用 DrawGraph”注释，并添加对 DrawGraph 方法的调用，使用 timeEuclid 和 timeStein 变量作为参数。

你的代码应类似于以下代码示例。

```
...(sender == findGCD) // Euclid and Stein for two integers and graph
{
...
DrawGraph(timeEuclid, timeStein);
}...
...
```

- 3. 生成解决方案并更正任何错误：
  - • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 4. 运行 GreatestCommonDivisor 应用程序：
  - • 在“调试”菜单上，单击“开始调试”。
- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD（2 个整数）”。应显示结果 4。两种算法报告的时间应在窗口中以简单的条形图表示。

- 6. 关闭 GreatestCommonDivisor 应用程序：
  - • 在“调试”菜单上，单击“停止调试”。

### 任务 3：修改 DrawGraph 方法

- 1. 在 MainWindow 类中，找到 DrawGraph 方法并添加以下三个可选参数：
  - a. 一个名为 orientation 的参数，类型为 Orientation，默认值为 Orientation.Horizontal。
  - b. 一个名为 colorEuclid 的参数，类型为 string，默认值为 "Red"。
  - c. 一个名为 colorStein 的参数，类型为 string，默认值为 "Blue"。

你的代码应类似于以下代码示例。

```
...
private void DrawGraph(long euclidTime, long steinTime,
    Orientation orientation = Orientation.Horizontal,
    string colorEuclid = "Red",
    string colorStein = "Blue")
{
    ...
}
...
```

- 2. 在 DrawGraph 方法中，找到“使用可选 orientation 参数”注释，并删除 orientation 变量的现有声明。
- 3. 找到“使用可选 color 参数”注释，并修改 bEuclid 和 bStein 变量的赋值，以使用方法签名中的可选参数。为此，您需要使用 BrushConverter 类和 ConvertFromString 实例方法，如以下代码示例所示。

```
...
private void DrawGraph(long euclidTime, long steinTime,
    Orientation orientation = Orientation.Horizontal,
    string colorEuclid = "Red",
    string colorStein = "Blue")
{
    ...
```

```
BrushConverter bc = new BrushConverter();
Brush bEuclid = (Brush)bc.ConvertFromString(colorEuclid);
Brush bStein = (Brush)bc.ConvertFromString(colorStein);
...
```

- 4. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 5. 运行 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“开始调试”。
- 6. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD（2 个整数）”。图形应与之前一样显示，只不过 DrawGraph 方法调用现在使用默认参数值，图形显示为一对红色和蓝色的垂直条。
- 7. 关闭 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“停止调试”。

### 任务 4：修改调用 DrawGraph 方法的代码

- 1. 打开 MainWindow.xaml.cs 文件：
  - * 在“解决方案资源管理器”中，双击 MainWindow.xaml.cs。
- 2. 在 FindGCD_Click 方法中，找到“修改对 DrawGraph 的调用以使用可选参数”注释，并按以下方式修改 DrawGraph 方法调用以使用 orientation、colorEuclid 和 colorStein 可选参数：
  - a. orientation—设置为 chartOrientation 列表框的选定值。
  - b. colorEuclid—设置为 euclidColor 列表框的选定项。
  - c. colorStein—设置为 steinColor 列表框的选定项。

这些列表框已包含在用户界面中；它们出现在窗口的左下部分。用户可以在这些列表框中选择值以更改所显示图形的外观。
你的代码应类似于以下代码示例。

```
...
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    ...

    // Get the preferred colors and orientation
    string selectedEuclidColor =
        ((ListBoxItem)this.euclidColor.SelectedItem).
        Content.ToString();
    string selectedSteinColor =
        ((ListBoxItem)this.steinColor.SelectedItem).
        Content.ToString();

    Orientation orientation;
    if (this.chartOrientation.SelectedIndex == 0)
        orientation = Orientation.Vertical;
    else
        orientation = Orientation.Horizontal;

    DrawGraph(timeEuclid, timeStein, orientation: orientation,
        colorStein: selectedSteinColor,
        colorEuclid: selectedEuclidColor);
}
...
```

- 3. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 4. 运行 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“开始调试”。
- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484
- 6. 在 Euclid 列表框中选择 Green，在 Stein 列表框中选择 Black，在 Orientation 框中选择 Horizontal，然后单击“查找 GCD（2 个整数）”。图形应以指定的颜色和方向显示。
- 7. 关闭 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“停止调试”。




## 练习 5：求解联立方程（可选）

### 任务 1：打开启动项目

- 1. 在 E:\Labfiles\Lab 3\Ex5\Starter 文件夹中打开 SimultaneousEquations 解决方案。
- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 3\Ex5\Starter 文件夹，单击 SimultaneousEquations.sln，然后单击“打开”。
- 2. 打开 MainWindow.xaml 文件：
  - 在“解决方案资源管理器”中，展开 GaussianElimination 项目，然后双击 MainWindow.xaml。

这是一个与之前练习所用应用程序不同的应用程序。它是一个 WPF 应用程序，使用户能够输入包含四个变量（w、x、y 和 z）的四个联立方程的系数，然后使用高斯消元法求解这些方程。结果将显示在屏幕的下半部分。

### 任务 2：创建用于复制数组的方法

- 1. 打开 Gauss.cs 文件：
  - 在“解决方案资源管理器”中，双击 Gauss.cs。

此文件包含一个名为 Gauss 的类，该类提供一个名为 SolveGaussian 的方法。该方法接受两个数组作为参数：

- 包含用户为每个方程指定的变量 w、x、y 和 z 的系数的双精度浮点数二维数组。
- 包含用户指定的每个方程结果的双精度浮点数数组（等号右侧的值）。

该方法将返回一个双精度浮点数数组，该数组将填充提供这些方程解的 w、x、y 和 z 的值。

你将在本练习中实现此方法的主体。

- 2. 在 Gauss 类中，找到 TODO Exercise 5, Task 2 注释。删除此注释并声明一个名为 DeepCopy1D 的私有静态方法。该方法应接受并返回一个双精度浮点数数组。

SolveGaussian 方法将复制作为参数传入的数组，以避免更改用户提供的原始数据。

你的代码应类似于以下代码示例。

```
...
private static double[] DeepCopy1D(double[] array)
{
}
...
```

- 3. 在 DeepCopy1D 方法中，添加代码以创建传入方法的一维数组的深拷贝。你的代码应执行以下任务：

- a. 创建并初始化一个与传入数组具有相同列数的数组。
- b. 将作为参数传入的数组中的值复制到新数组中。
- c. 返回新数组。

你的代码应类似于以下代码示例。

```
...
private static double[] DeepCopy1D(double[] array)
{
    // Get dimensions
    int columns = array.GetLength(0);

    // Initialize a new array
    double[] newArray = new double[columns];

    // Copy the values
    for (int i = 0; i < columns; i++)
    {
        newArray[i] = array[i];
    }

    return newArray;
}
...
```

- 4. 在 Gauss 类中，声明另一个名为 DeepCopy2D 的私有静态方法。该方法应接受并返回一个二维双精度浮点数数组。

你的代码应类似于以下代码示例。

```
...
private static double[,] DeepCopy2D(double[,] array)
{
...
```

- 5. 在 DeepCopy2D 方法中，添加代码以创建传入方法的二维数组的深拷贝。你的代码应执行以下操作：

- a. 创建并初始化一个与传入数组具有相同列数和行数的数组。
- b. 将作为参数传入的数组中的值复制到新数组中。
- c. 返回新数组。

你的代码应类似于以下代码示例。

```
...
private static double[,] DeepCopy2D(double[,] array)
{
    // Get dimensions
    int columns = array.GetLength(0);
    int rows = array.GetLength(1);

    // Initialize a new array
    double[,] newArray = new double[columns, rows];

    // Copy the values
    for (int i = 0; i < columns; i++)
    {
        for (int j = 0; j < rows; j++)
        {
            newArray[i,j] = array[i,j];
        }
    }

    return newArray;
}
...
```

### 任务 3：将方程转换为三角形形式

- 1. 在 SolveGaussian 方法中，使用 DeepCopy1D 和 DeepCopy2D 方法创建 rhs 和 coefficients 数组的深拷贝。
你的代码应类似于以下代码示例。

```
...
public static double[] SolveGaussian(double[,] coefficients,
double[] rhs)
{
    // TODO Exercise 5, Task 3
    // Make deep copies of the coefficients and rhs arrays
    double[,] a = DeepCopy2D(coefficients);
    double[] b = DeepCopy1D(rhs);
    ...
}
...
```

- 2. 找到“将方程转换为三角形形式”注释，并添加代码以将 coefficients 和 rhs 数组的副本所表示的方程转换为三角形形式。

> 注意：Gauss 类定义了一个名为 numberOfEquations 的常量整数，用于指定应用程序可以求解的系数数量。

你的代码应类似于以下代码示例。

```
...
// TODO Exercise 5, Task 3
// Convert the equations to triangular form
double x, sum;
for (int k = 0; k < numberOfEquations - 1; k++)
{
    try
    {
        for (int i = k + 1; i < numberOfEquations; i++)
        {
            x = a[i, k] / a[k, k];
            for (int j = k + 1; j < numberOfEquations; j++)
            {
                a[i, j] = a[i, j] - a[k, j] * x;
                b[i] = b[i] - b[k] * x;
            }
        }
    }
    catch (DivideByZeroException e)
    {
        Console.WriteLine(e.Message);
    }
}
...
```

### 任务 4：执行回代

- 在 Gauss 类中，在 SolveGaussian 方法中，找到“执行回代并返回结果”注释，然后添加代码以执行回代。为此，你需要从只有一个未知数的方程开始逆向操作，并替换每个阶段计算出的值来求解剩余方程。

你的代码应类似于以下代码示例。

```
...
// TODO Exercise 5, Task 4
// Perform the back substitution and return the result
b[numberOfEquations - 1] = b[numberOfEquations - 1] /
a[numberOfEquations - 1, numberOfEquations - 1];
for (int i = numberOfEquations - 2; i >= 0; i--)
{
    sum = b[i];
    for (int j = i + 1; j < numberOfEquations; j++)
    {
        sum = sum - a[i, j] * b[j];
    }
    b[i] = sum / a[i, i];
}
return b;
...
```

### 任务 5：测试解决方案

- 1. 打开 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，双击 MainWindow.xaml.cs。

- 2. 在 MainWindow 类中，找到 TODO Exercise 5, Step 5 注释，并添加代码以调用 SolveGaussian 方法。使用 coefficients 和 rhs 变量作为参数，并将 answers 数组设置为结果。
你的代码应类似于以下代码示例。

```
...
private void CmdSolve_Click(object sender, RoutedEventArgs e)
{
    ...
    // TODO Exercise 5, Step 5
    // Invoke the solveGaussian method
    answers = Gauss.SolveGaussian(coefficients, rhs);
    ...
}
...
```

- 3. 运行 GaussianElimination 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 4. 在 GaussianElimination 应用程序的 MainWindow 窗口中，输入以下方程，然后单击“求解”。

> 注意：如果下面的方程中未指定 w、x、y 或 z 的值，请在相应文本中输入零。

2w + x - y + z = 8
-3w - x + 2y + z = -11
-2w + x - 2y = -3
3w - x + 2y - 2z = -5

验证是否显示以下结果：
w = 4
x = -17
y = -11
z = 6

- 5. 使用其他方程进行实验。请注意，并非所有方程组都有解。你的代码如何处理这种情况？
- 6. 关闭 MainWindow 窗口。
- 7. 关闭 Visual Studio。

## 处理异常

## 实验 4：处理异常

## 练习 1：使方法安全可靠

### 任务 1：打开 Failsafe 解决方案并运行应用程序

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft® Visual Studio® 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后单击 Microsoft Visual Studio 2010。
- 3. 在 E:\Labfiles\Lab 4\Ex1\Starter 文件夹中打开 Failsafe 解决方案：
- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 4\Ex1\Starter 文件夹，单击 Failsafe.sln，然后单击“打开”。
- 4. 运行 Failsafe 项目并反复单击“关闭”，直到发生异常：

> 注意：Switch 类旨在随机抛出异常，因此你第一次单击按钮时可能不会遇到异常。反复单击“关闭”按钮，直到发生异常。

- a. 在“调试”菜单上，单击“开始调试”。
- b. 在 MainWindow 窗口中，单击“关闭”，然后检查 Visual Studio 中出现的未处理异常消息。
- c. 在 Visual Studio 中，在“调试”菜单上，单击“停止调试”。

### 任务 2：检查 Switch 类

- 1. 如果尚未打开，请在 Visual Studio 中打开 Switch.cs 文件：



- a. 在解决方案资源管理器中，在 Failsafe 解决方案中，展开 SwitchDevice 项目。
- b. 右键单击 Switch.cs，然后单击“查看代码”。
- 2. 检查 Switch 类。

请注意，该类包含多个方法，每个方法都可能根据随机数生成的结果抛出至少一个异常。在文件底部，请注意 Switch 类可以抛出的每个自定义异常的定义。这些是非常基本的异常类，仅封装一条错误消息。

## 任务 3: 处理 Switch 类抛出的异常

SwitchTestHarness 项目包含对 SwitchDevice 类的引用，并调用 Switch 类中的每个方法来模拟轮询多个传感器和诊断设备。目前，该项目不包含异常处理，因此当发生异常时，应用程序将失败。您必须向 SwitchTestHarness 项目添加异常处理代码，以保护应用程序免受 Switch 类抛出的异常影响。

- 1. 在 Visual Studio 中打开 MainWindow.xaml.cs 文件：
- a. 在解决方案资源管理器中，展开 SwitchTestHarness 项目。
- b. 展开 MainWindow.xaml，右键单击 MainWindow.xaml.cs，然后单击“查看代码”。
- 2. 在 MainWindow 类中，找到 Button1_Click 方法。当用户单击“关闭”按钮时，此方法将运行。
- 3. 删除注释 TODO - Add exception handling，然后找到注释 Step 1 - disconnect from the Power Generator 和 Step 2 - Verify the status of the Primary Coolant System。将这些注释之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.PowerGeneratorCommsException 异常。这是 DisconnectPowerGenerator 方法可能抛出的异常。

您的代码应类似于以下代码示例。

```
/// Step 1 - disconnect from the Power Generator
try
{
    if (sd.DisconnectPowerGenerator() ==
    SwitchDevices.SuccessFailureResult.Fail)
{
    this.textBlock1.Text +=
    "\nStep 1: Failed to disconnect power generation system";
}
else
{
    this.textBlock1.Text +=
    "\nStep 1: Successfully disconnected power generation system";
}
}
catch (SwitchDevices.PowerGeneratorCommsException ex)
{
// Step 2 - Verify the status of the Primary Coolant System
...
```

- 4. 在 catch 块中，添加代码，向 textBlock1 控件追加一行新文本，内容为消息 `*** Exception in step 1.`，随后是异常的 `Message` 属性内容。`Message` 属性包含 `Switch` 对象抛出异常时指定的错误消息。

提示：要向 TextBlock 控件追加一行文本，请使用控件 Text 属性上的 += 运算符。

您的代码应类似于以下代码示例。

```
...
catch (SwitchDevices.PowerGeneratorCommsException ex)
{
    this.textBlock1.Text +=
    "\n** Exception in step 1: " + ex.Message;
}
...
```

- 5. 将注释 Step 2 - Verify the status of the Primary Coolant System 和 Step 3 - Verify the status of the Backup Coolant System 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.CoolantPressureReadException 和 SwitchDevices.CoolantTemperatureReadException 异常。在每个异常处理程序中，遵循与步骤 3 相同的模式，在 textBlock1 控件中新行打印一条消息（请注意，这是关机过程的步骤 2，而不是步骤 1）。

您的代码应类似于以下代码示例。

```
...
// Step 2 - Verify the status of the Primary Coolant System
try
{
    switch (sd.VerifyPrimaryCoolantSystem())
    {
        case SwitchDevices.CoolantSystemStatus.OK:
            this.textBlock1.Text =
                "\nStep 2: Primary coolant system OK";
            break;
        case SwitchDevices.CoolantSystemStatus.Check:
            this.textBlock1.Text +=
                "\nStep 2: Primary coolant system requires manual check";
            break;
        case SwitchDevices.CoolantSystemStatus.Fail:
            this.textBlock1.Text +=
                "\nStep 2: Problem reported with primary coolant system";
            break;
    }
}
catch (SwitchDevices.CoolantPressureReadException ex)
{
    this.textBlock1.Text +=
        "\n** Exception in step 2: " + ex.Message;
}
catch (SwitchDevices.CoolantTemperatureReadException ex)
{
    this.textBlock1.Text
        += "\n** Exception in step 2: " + ex.Message;
}
// Step 3 - Verify the status of the Backup Coolant System
...
```

- 6. 将注释 Step 3 - Verify the status of the Backup Coolant System 和 Step 4 - Record the core temperature prior to shutting down the reactor 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.CoolantPressureReadException 和 SwitchDevices.CoolantTemperatureReadException 异常。在每个异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 3）。

您的代码应类似于以下代码示例。

```
```
// Step 3 - Verify the status of the Backup Coolant System
try
{
    switch (sd.VerifyBackupCoolantSystem())
    {
        case SwitchDevices.CoolantSystemStatus.OK:
            this.textBlock1.Text +=
                "\nStep 3: Backup coolant system OK";
            break;
        case SwitchDevices.CoolantSystemStatus.Check:
            this.textBlock1.Text +=
                "\nStep 3: Backup coolant system requires manual check";
            break;
        case SwitchDevices.CoolantSystemStatus.Fail:
            this.textBlock1.Text +=
                "\nStep 3: Backup reported with primary coolant system";
            break;
    }
}
catch (SwitchDevices.CoolantPressureReadException ex)
{
    this.textBlock1.Text +=
        "\n** Exception in step 3: " + ex.Message;
}
catch (SwitchDevices.CoolantTemperatureReadException ex)
{
    this.textBlock1.Text +=
        "\n** Exception in step 3: " + ex.Message;
}

// Step 4 - Record the core temperature prior to shutting down the reactor
...
```
```

- 7. 将注释 Step 4 - Record the core temperature prior to shutting down the reactor 和 step 5 - Insert the control rods into the reactor 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.CoreTemperatureReadException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 4）。

您的代码应类似于以下代码示例。

```
...
// Step 4 - Record the core temperature prior to shutting down the reactor
try
{
    this.textBlock1.Text +=
        "\nStep 4: Core temperature before shutdown: " +
        sd.GetCoreTemperature();
}
catch (SwitchDevices.CoreTemperatureReadException ex)
{
    this.textBlock1.Text +=
        "\n*** Exception in step 4: " + ex.Message;
}
// Step 5 - Insert the control rods into the reactor
...
```

- 8. 将注释 Step 5 - Insert the control rods into the reactor 和 Step 6 - Record the core temperature after shutting down the reactor 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.RodClusterReleaseException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 5）。

您的代码应类似于以下代码示例。

```
...
// Step 5 - Insert the control rods into the reactor
try
{
    if (sd.InsertRodCluster() ==
        SwitchDevices.SuccessFailureResult.Success)
    {
        this.textBlock1.Text +=
            "\nStep 5: Control rods successfully inserted";
    }
    else
    {
        this.textBlock1.Text +=
            "\nStep 5: Control rod insertion failed";
    }
}
catch (SwitchDevices.RodClusterReleaseException ex)
{
    this.textBlock1.Text
    += "\n*** Exception in step 5: " + ex.Message;
}
// Step 6 - Record the core temperature after shutting down the reactor
...
```

- 9. 将注释 Step 6 - Record the core temperature after shutting down the reactor 和 Step 7 - Record the core radiation levels after shutting down the reactor 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.CoreTemperatureReadException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 6）。您的代码应类似于以下代码示例。

```
...
// Step 6 - Record the core temperature after shutting down the reactor
try
{
    this.textBlock1.Text +=
    "\nStep 6: Core temperature after shutdown: " +
    sd.GetCoreTemperature();
}
catch (SwitchDevices.CoreTemperatureReadException ex)
{
    this.textBlock1.Text +=
    "\n*** Exception in step 6: " + ex.Message;
}
// Step 7 - Record the core radiation levels after shutting down the reactor
...
```

- 10. 将注释 Step 7 - Record the core radiation levels after shutting down the reactor 和 Step 8 - Broadcast "Shutdown Complete" message 之间的代码放入一个 try/catch 块中，以捕获 SwitchDevices.CoreRadiationLevelReadException 异常。在异常处理程序中，在 textBlock1 控件中新行打印一条消息（这是步骤 7）。您的代码应类似于以下代码示例。





```csharp
// Step 7 - Record the core radiation levels after shutting down the reactor
try
{
    this.textBlock1.Text +=
        "\nStep 7: Core radiation level after shutdown: " +
        sd.GetRadiationLevel();
}
catch (SwitchDevices.CoreRadiationLevelReadException ex)
{
    this.textBlock1.Text +=
        "\n\n** Exception in step 7: " + ex.Message;
}
...
// Step 8 - Broadcast "Shutdown Complete" message
...
```

- 11. 在 Step 8 - Broadcast "Shutdown Complete" message 注释后的两条语句周围添加 try/catch 块，用于捕获 SwitchDevices.SignallingException 异常。在异常处理程序中，在 textBlock1 控件的新行上打印一条消息（这是步骤 8）。
你的代码应类似于以下代码示例。

```csharp
...
// Step 8 - Broadcast "Shutdown Complete" message
try
{
    sd.SignalShutdownComplete();
    this.textBlock1.Text +=
        "\n\nStep 8: Broadcasting shutdown complete message";
}
catch (SwitchDevices.SignallingException ex)
{
    this.textBlock1.Text +=
        "\n\n** Exception in step 8: " + ex.Message;
}

this.textBlock1.Text +=
    "\nDateTime sequence complete: " +
    DateTime.Now.ToLongTimeString();
...
```

- 12. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

## Task 4: 测试应用程序

- 运行应用程序，然后单击 **关机** 按钮。检查 MainWindow 窗口中显示的消息，并验证异常现已被捕获和报告：

**注意：** **Switch** 类与之前一样随机生成异常，因此您第一次单击按钮时可能看不到任何异常消息。重复单击按钮并检查输出的过程，直到出现异常消息。

- a. 在 **调试** 菜单上，单击 **开始调试**。
- b. 在 **MainWindow** 窗口中，单击 **关机**。
- c. 读取窗口中显示的消息，并验证在发生异常的地方，会出现一条消息，内容为 "**** Exception in step x: message"，其中 x 是步骤编号，message 是异常消息。
- d. 关闭应用程序并返回到 Visual Studio。

## Exercise 2: 检测异常条件

## Task 1: 打开 MatrixMultiplication 解决方案

- 1. 在 Visual Studio 中，打开 E:\Labfiles\Lab 4\Ex2\Starter 文件夹中的 MatrixMultiplication 解决方案：

  - a. 在 Visual Studio 中，在 **文件** 菜单上，指向 **打开**，然后单击 **项目/解决方案**。
  - b. 在 **打开项目** 对话框中，移动到 E:\Labfiles\Lab 4\Ex2\Starter 文件夹，单击 **MatrixMultiplication.sln**，然后单击 **打开**。

- 2. 打开 Matrix.cs 文件，然后找到 **MatrixMultiply** 方法：

  - a. 在解决方案资源管理器中，在 MatrixMultiplication 项目中，右键单击 **Matrix.cs**，然后单击 **查看代码**。
  - b. 检查 **MatrixMultiply** 方法。

**MatrixMultiply** 方法执行乘以作为参数传递的两个矩阵并返回结果的算术运算。

目前，该方法接受任何大小的矩阵，并在计算结果之前不对矩阵中的数据进行验证。您将添加检查，以确保两个矩阵兼容（第一个矩阵中的列数等于第二个矩阵中的行数），并且任一矩阵中没有负数值。

如果矩阵不兼容，或其中任何一个包含负值，该方法必须引发异常。

## Task 2: 在 MatrixMultiply 方法中添加代码以引发异常

- 1. 在 MatrixMultiply 方法中，找到并删除注释 TODO – Evaluate input matrices for compatibility。在注释块下方，添加代码以执行以下操作：

  - a. 比较 matrix1 中的列数与 matrix2 中的行数。

  - b. 如果值不相等，引发 ArgumentException 异常。异常消息应指定列数和行数应匹配。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_555_0.png)

提示：您可以通过检查第一个维度的长度来获取矩阵中的列数。您可以通过检查第二个维度的长度来获取矩阵中的行数。

你的代码应类似于以下代码示例。

```csharp
// Check the matrices are compatible
if (matrix1.GetLength(0) != matrix2.GetLength(1))
    throw new ArgumentException(
    "The number of columns in the first matrix must be the same as
    the number of rows in the second matrix");
// Get the dimensions
...
```

- 2. 找到并删除注释 TODO – Evaluate matrix data points for invalid data。此时，该方法遍历每个矩阵中的数据点，将 matrix1 中每个单元格的值与 matrix2 中相应单元格的值相乘。在注释块下方添加代码以执行以下操作：

  - a. 检查 `matrix1` 中当前列和行的值是否大于零。cell 和 row 变量包含您应检查的列和行。

  - b. 如果值不大于零，引发 `ArgumentException` 异常。异常应包含消息 "Matrix1 contains an invalid entry in cell[x, y]."，其中 x 和 y 是单元格的列和行值。

提示：使用 `String.Format` 方法构造异常消息。

你的代码应类似于以下代码示例。

```csharp
...
// Throw exceptions if either matrix contains a negative entry
if (matrix1[cell, row] < 0)
    throw new ArgumentException(String.Format(
        "Matrix1 contains an invalid entry in cell[{0}, {1}]",
        cell, row));

accumulator += matrix1[cell, row] * matrix2[column, cell];
...
```

- 3. 添加另一块代码以检查 `matrix2` 中当前列和行的值是否大于零。如果不是，引发 `ArgumentException` 异常，消息为 "Matrix2 contains an invalid entry in cell[x, y]."。column 和 cell 变量包含您应检查的列和行。

你的代码应类似于以下代码示例。

```csharp
...
"Matrix1 contains an invalid entry"
        });

if (matrix2[column, cell] < 0)
    throw new ArgumentException(String.Format(
        "Matrix2 contains an invalid entry in cell[{0}, {1}].",
        column, cell));

accumulator += matrix1[cell, row] * matrix2[column, cell];
...
```

## Task 3: 处理 MatrixMultiply 方法引发的异常

- 1. 在设计视图窗口中打开 MainWindow Windows® Presentation Foundation (WPF) 窗口并检查窗口。

此窗口提供用户界面，使用户能够输入要相乘的两个矩阵的数据。用户单击 **计算** 按钮来计算并显示结果：

  - • 在解决方案资源管理器中，在 MatrixMultiplication 项目中，双击 MainWindow.xaml。

- 2. 打开 MainWindow WPF 窗口的代码文件：

  - • 在解决方案资源管理器中，在 MatrixMultiplication 项目中，展开 MainWindow.xaml，右键单击 MainWindow.xaml.cs，然后单击 **查看代码**。

- 3. 在 MainWindow 类中，找到 ButtonCalculate_Click 方法。当用户单击 **计算** 按钮时，此方法将运行。

- 4. 在 ButtonCalculate_Click 方法中，找到调用 Matrix.MatrixMultiply 方法的代码行，并将此代码行括在 try/catch 块中，该块捕获名为 ex 的 ArgumentException 异常。

你的代码应类似于以下代码示例。

```csharp
...
// Do the multiplication - checking for exceptions
try
{
    result = Matrix.MatrixMultiply(matrix1, matrix2);
}
catch (ArgumentException ex)
{
}
// Show the results
...
```

- 5. 在 catch 块中，添加一条语句，显示包含异常对象的 Message 属性内容的消息框。

提示：您可以使用 MessageBox.Show 方法显示消息框。将要显示的消息作为字符串参数传递给此方法。





您的代码应类似于以下代码示例。

```
...
catch (ArgumentException ex)
{
    MessageBox.Show(ex.Message);
}
...
```

- 6. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。

- 7. 以非调试模式启动应用程序：
  - 在“调试”菜单上，单击“启动不调试”。

- 8. 在 MainWindow 窗口中，在第一个下拉列表框中选择“Matrix 1: 2 Columns”，在第二个下拉列表框中选择“Matrix 1: 2 Rows”，然后在第三个下拉列表框中选择“Matrix 2: 2 Columns”。这将创建一对用零初始化的 2 × 2 矩阵。

- 9. 在两个矩阵的单元格中输入一些非负值，然后单击“计算”。

验证结果是否已计算并显示，且未发生任何异常。

- 10. 在任一矩阵的单元格中输入一个或多个负值，然后再次单击“计算”。

验证是否显示了相应的异常消息，并且该消息是否指出了出错的矩阵和单元格。

- 11. 关闭 MainWindow 窗口并返回到 Visual Studio。

该应用程序会抛出并捕获异常，因此您需要测试应用程序是否按预期运行。虽然您可以使用应用程序界面来测试负数据点，但用户界面不允许您创建维度不同的数组。因此，已为您提供了单元测试用例，这些用例将使用会导致异常的数据调用 MatrixMultiply 方法。这些测试已创建完毕；您只需运行它们以验证代码是否按预期工作。

## 任务 4：实现测试用例并测试应用程序

- 1. 在 Matrix 单元测试项目中，打开 MatrixTest 类，然后查看 MatrixMultiplyTest1 方法。

MatrixMultiplyTest1 方法创建四个矩阵：matrix1、matrix2、expected 和 actual。matrix1 和 matrix2 矩阵是在测试期间传递给 MatrixMultiply 方法的输入矩阵。expected 矩阵包含矩阵乘法的预期结果，actual 矩阵存储 MatrixMultiply 方法调用的结果。该方法在使用一系列 Assert 语句验证 expected 和 actual 矩阵是否相同之前，先调用 MatrixMultiply 方法。

此测试方法已完成，无需进一步操作：

- 在“解决方案资源管理器”中，展开“解决方案项”文件夹，展开“Matrix 单元测试项目”，展开“测试引用”，然后双击 MatrixTest.cs。

- 2. 查看 MatrixMultiplyTest2 方法。

此方法创建两个兼容矩阵，但 matrix2 包含一个负值。这应导致 MatrixMultiply 方法抛出异常。

MatrixMultiplyTest2 方法带有 ExpectedException 特性前缀，指示测试方法预期会导致 ArgumentException 异常。如果测试未导致此异常，则测试将失败。

- 3. 查看 MatrixMultiplyTest3 方法。

此方法创建两个不兼容矩阵并将其传递给 MatrixMultiply 方法，该方法应因此抛出 ArgumentException。同样，该方法带有 ExpectedException 特性前缀，指示如果未抛出此异常，测试将失败。

- 4. 运行解决方案中的所有测试，并验证所有测试是否都正确执行：
  - a. 在“生成”菜单上，单击“生成解决方案”。
  - b. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - c. 等待测试运行，然后在“测试结果”窗口中，验证所有测试是否都已通过。

## 练习 3：检查数值溢出

### 任务 1：打开 IntegerOverflow 解决方案

- 1. 在 E:\Labfiles\Lab 4\Ex3\Starter 文件夹中打开 IntegerOverflow 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 4\Ex3\Starter 文件夹，单击 IntegerOverflow.sln，然后单击“打开”。

- 2. 运行应用程序，然后单击“乘”。观察显示的结果，并注意该结果不正确。

该应用程序将 2147483647 乘以 2，并显示结果 –2。这是因为乘法导致了整数数值溢出。默认情况下，此类溢出错误不会导致异常。但是，在许多情况下，捕获溢出错误比让应用程序使用不正确的数据继续运行更好：

- a. 在“调试”菜单上，单击“开始调试”。
- b. 在 MainWindow 窗口中，单击“乘”。

- 3. 在 Visual Studio 中，在“调试”菜单上，单击“停止调试”。

### 任务 2：添加 checked 块

- 1. 在“解决方案资源管理器”中，打开 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，在 IntegerMultiplySolution 解决方案中，展开 MainWindow.xaml，右键单击 MainWindow.xaml.cs，然后单击“查看代码”。

- 2. 找到 DoMultiply_Click 方法。

当用户单击“乘”按钮时，此方法将运行。

- 3. 删除“TODO - 将乘法放在 checked 块中”注释。在执行乘法操作的代码行周围添加 try/catch 块，然后捕获 OverflowException 异常。

您的代码应类似于以下代码示例。

```
...
   return;
}
try
{
    labelAnswer.Content = (x * y).ToString();
}
catch (OverflowException ex)
{
    MessageBox.Show(ex.Message);
}
...
```

- 4. 在 try 块内，在执行乘法运算的代码行周围添加 checked 块。

您的代码应类似于以下代码示例。

```
...
try
{
    checked
    {
        labelAnswer.Content = (x * y).ToString();
    }
}
catch (Exception ex)
...
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。

### 任务 3：测试应用程序

- 1. 启动应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 2. 单击“乘”。验证应用程序现在是否显示一条消息，告知您算术运算导致了溢出。

- 3. 单击“确定”，关闭 MainWindow 窗口，然后返回到 Visual Studio。

- 4. 关闭 Visual Studio。

## 读取和写入文件

### 实验 5：读取和写入文件

### 练习 1：构建简单文件编辑器

### 任务 1：打开 SimpleEditor 项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266a-GEN-DEV 虚拟机。

- 2. 打开 Microsoft® Visual Studio® 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后单击 Microsoft Visual Studio 2010。

- 3. 在 E:\Labfiles\Lab 5\Ex1\Starter 文件夹中打开 SimpleEditor 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 5\Ex1\Starter 文件夹，单击 SimpleEditor.sln，然后单击“打开”。

### 任务 2：显示对话框以接受用户提供的文件名

- 1. 显示 MainWindow.xaml 窗口：
  - 在“解决方案资源管理器”中，展开 FileEditor 项目，然后双击 MainWindow.xaml。

MainWindow 窗口实现了一个非常简单的文本编辑器。窗口的主要部分包含一个文本框，用户可以使用它来显示和编辑文本。“打开”按钮使用户能够打开文件，“保存”按钮使用户能够将文本更改保存回文件。您将添加实现这两个按钮逻辑的代码。

- 2. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”正在显示用户任务，在下拉列表框中单击“注释”。

- 3. 找到任务“TODO - 实现获取文件名的方法”。双击此任务。

此任务位于 MainWindow.xaml.cs 类文件中。

- 4. 删除注释，然后定义一个名为 GetFileName 的新私有方法，该方法不接受参数，并返回一个字符串值，该值包含用户指定的文件名。

您的代码应类似于以下代码示例。

```
...
private string GetFileName()
{
}
...
```

- 5. 在方法体中，声明一个名为 fname 的新字符串成员，并使用 String.Empty 值对其进行初始化。

您的代码应类似于以下代码示例。

```
...
private string GetFileName()
{
    string fname = String.Empty;
}
...
```

- 6. 在文件顶部 using 语句集合的末尾，添加一条语句以将 Microsoft.Win32 命名空间引入作用域。

您的代码应类似于以下代码示例。

```
...
using System.Windows.Shapes;
using Microsoft.Win32;
...
```

- 7. 在 GetFileName 方法中，在声明 fname 变量的语句之后，向该方法添加代码以执行以下操作：
  - a. 创建一个名为 openFileDlg 的 OpenFileDialog 对话框的新实例。
  - b. 将 openFileDlg 的 InitialDirectory 属性设置为指向 E:\Labfiles\Lab 5\Ex1\Starter 文件夹。





注意：在代码中包含文件路径时，应在字符串前加上 @ 符号。此符号指示 C# 编译器将任何 \ 字符视为字面量而非转义字符。

- c. 将 openFileDlg 的 DefaultExt 属性设置为 ".txt"。
- d. 将 openFileDlg 的 Filter 属性设置为 "Text Documents (.txt)|*.txt"。

你的代码应类似于以下代码示例。

```
... string fname = string.Empty;
OpenFileDialog openFileDlg = new OpenFileDialog();
openFileDlg.InitialDirectory =
    @"E:\LabFiles\Lab 5\Ex1\Starter";
openFileDlg.DefaultExt = ".txt";
openFileDlg.Filter = "Text Documents (.txt)|*.txt";
}...
```

- 8. 添加代码以执行以下任务：
  - a. 调用 openFileDlg 的 ShowDialog 方法，然后保存结果。

    注意：ShowDialog 返回的值是可空布尔值，因此请将结果保存在可空布尔变量中。

  - b. 如果结果为 true，则将 openFileDlg 的 FileName 属性的值赋给 fname 变量。

你的代码应类似于以下代码示例。

```
... bool? result = openFileDlg.ShowDialog();
if (result == true)
{
    fname = openFileDlg.FileName;
}...
```

- 9. 在方法末尾，返回 fname 变量中的值。

你的代码应类似于以下代码示例。

```
...
fname = openFileDlg.FileName;
}
return fname;
}
...
```

## 任务 3：实现用于读取和写入文件文本的新类

- 1. 向 FileEditor 项目添加名为 TextFileOperations 的新类。
  你将使用此类封装一些常见的文件操作。此方案使你能够更改文件的读取或写入方式，而不影响应用程序的其余部分：
  - a. 在“解决方案资源管理器”中，右键单击 FileEditor 项目，指向“添加”，然后单击“类”。
  - b. 在“添加新项 - FileEditor”对话框中，在“名称”框中键入 TextFileOperations.cs，然后单击“添加”。

- 2. 在类文件顶部，添加一条语句以将 System.IO 命名空间引入作用域。

你的代码应类似于以下代码示例。

```
...
using System.Text;
using System.IO;

namespace FileEditor
{
 ...
 ...
}
```

- 3. 在 TextFileOperations 类中，添加名为 ReadTextFileContents 的公共静态方法。该方法应接受名为 fileName 的字符串参数，并返回一个字符串对象。

你的代码应类似于以下代码示例。

```
... class TextFileOperations
{
    public static string ReadTextFileContents(string fileName)
    {
    }
} ...
```

- 4. 在 ReadTextFileContents 方法中，添加代码以返回 fileName 参数中指定路径的文本文件的全部内容。

提示：使用 File 类的静态 ReadAllText 方法。

你的代码应类似于以下代码示例。

```
... public static string ReadTextFileContents(string fileName)
{
    return File.ReadAllText(fileName);
} ...
```

- 5. 在 ReadTextFileContents 方法下方，添加名为 WriteTextFileContents 的公共静态方法。该方法不应返回值类型，并应接受以下参数：
  - a. 名为 fileName 的字符串参数。
  - b. 名为 text 的字符串参数。

你的代码应类似于以下代码示例。

```
... return File.ReadAllText(fileName);
} public static void WriteTextFileContents
(string fileName, string text)
{
} ...
```

- 6. 在 `WriteTextFileContents` 方法中，添加代码以将 `text` 参数中包含的文本写入 `fileName` 参数中指定的文件。

**提示：** 使用 `File` 类的静态 `WriteAllText` 方法。

你的代码应类似于以下代码示例。

```
...
public static void WriteTextFileContents
(string fileName, string text)
{
    File.WriteAllText(fileName, text);
}
...
```

- 7. 生成解决方案并更正任何错误：
  - • 在“生成”菜单上，单击“生成解决方案”。
  - • 查看“错误列表”并检查是否有任何错误。

## 任务 4：更新 MainWindow 事件处理程序以使用 TextFileOperations 类

- 1. 在任务列表中，找到任务 TODO - 更新 OpenButton_Click 方法。双击此任务。

  此任务位于 `MainWindow` 类的 `OpenButton_Click` 方法中。

- 2. 删除注释，然后添加代码以执行以下任务：
  - a. 调用 `GetFileName` 方法。将方法的结果存储在 `fileName` 成员中。
  - b. 如果 `fileName` 不是空字符串，则调用 `TextFileOperations` 类的静态 `ReadTextFileContents` 方法，并将 `fileName` 作为参数传递。将结果存储在 Windows® Presentation Foundation (WPF) 窗口中编辑器 `TextBox` 控件的 `Text` 属性中。

你的代码应类似于以下代码示例。

```csharp
private void OpenButton_Click(object sender, RoutedEventArgs e)
{
    // Call GetFileName to get the name of the file to load
    fileName = GetFileName();

    // Populate the editor text box with the file contents
    if (fileName != String.Empty)
    {
        editor.Text =
            TextFileOperations.ReadTextFileContents(fileName);
    }
}
```

- 3. 在任务列表中，找到任务 TODO - 更新 SaveButton_Click 方法。双击此任务。

  此任务位于 MainWindow 类的 SaveButton_Click 方法中。

- 4. 在 SaveButton_Click 方法中，删除注释，然后添加代码以执行以下任务：
  - a. 检查 fileName 成员不是空字符串。
  - b. 如果 fileName 不是空字符串，则调用 TextFileOperations 类的静态 WriteTextFileContents 方法。将 fileName 和编辑器 TextBox 控件的 Text 属性作为参数传递。

你的代码应类似于以下代码示例。

```csharp
private void SaveButton_Click(object sender, RoutedEventArgs e)
{
    // Write the contents of the editor TextBox back to the file
    if (fileName != String.Empty)
        TextFileOperations.WriteTextFileContents(fileName,
            editor.Text);
}
```

- 5. 生成解决方案并更正任何错误：
  - • 在“生成”菜单上，单击“生成解决方案”。

- 6. 启动不带调试的应用程序：
  - • 在“调试”菜单上，单击“启动不带调试”。

- 7. 在 MainWindow 窗口中，单击“打开”。

- 8. 在“打开”对话框中，移动到 E:\Labfiles\Lab 5\Ex1\Starter 文件夹，单击 Commands.txt，然后单击“打开”。

- 9. 在 MainWindow 窗口中，验证以下代码示例中的文本是否显示在编辑器 TextBox 控件中。

```
Move x, 10
Move y, 20
If x < y Add x, y
If x > y && x < 20 Sub x, y
Store 30
```

这是 Commands.txt 文件中的文本。

- 10. 将 Store 30 行更改为 Save 50，然后单击“保存”。

- 11. 关闭 MainWindow 窗口。

- 12. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 5\Ex1\Starter 文件夹。

- 13. 使用记事本打开 Commands.txt 文件：
  - • 在 Windows 资源管理器中，右键单击 Commands.txt，指向“打开方式”，然后单击“记事本”。

- 14. 在记事本中，验证文件的最后一行是否包含文本 Save 50。

- 15. 关闭记事本并返回到 Visual Studio。

## 任务 5：实现测试用例

- 1. 在任务列表中，找到任务 TODO - 完成单元测试。双击此任务。

  此任务位于 TextFileOperationsTest 类中。

- 2. 删除注释。

- 3. 检查 ReadTextFileContentsTest1 方法，然后取消注释被注释的行。

  此方法创建三个字符串：
  - a. fileName 字符串包含预写文件的路径，该文件包含特定内容。
  - b. expected 字符串包含预写文件的内容，包括格式和转义字符。
  - c. actual 字符串通过调用你刚刚实现的 ReadTextFileContents 方法进行初始化。

  测试方法随后使用 Assert 语句验证 expected 和 actual 字符串是否相同：
  - • 取消注释第四行代码，以使该方法能够调用 FileEditor.TextFileOperations.ReadTextFileContents 方法。

- 4. 检查 WriteTextFileContentsTest1 方法，然后取消注释被注释的行。

  此方法创建两个字符串：
  - a. fileName 字符串包含不存在文件的路径，该方法在运行时会创建该文件。
  - b. text 字符串包含方法将写入文件的一些文本。

  该方法调用 WriteTextFileContents 方法，将 fileName 和 text 字符串作为参数传递。这会在指定位置创建文件并向其中写入内容。然后，该方法通过调用 File.ReadAllText 方法并从写入的文件中读取文本来创建另一个字符串 expected。随后，该方法检查 text 字符串和 expected 字符串是否相同，然后删除测试期间创建的文件：
  - • 取消注释第三行代码，以使该方法能够调用 FileEditor.TextFileOperations.WriteTextFileContents 方法。

- 5. 运行解决方案中的所有测试，并验证所有测试是否正确执行：
  - a. 在“生成”菜单上，单击“生成解决方案”。
  - b. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - c. 等待测试运行，然后在“测试结果”窗口中，验证所有测试是否均已通过。

## 练习 2：使编辑器支持 XML

## 任务 1：打开启动项目

- • 在 E:\Labfiles\Lab 5\Ex2\Starter 文件夹中打开 SimpleEditor 解决方案。




此项目是练习 1 中 SimpleEditor 项目的完成版本：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\\Labs\\Files\\Lab 5\\Ex2\\Starter 文件夹，单击 SimpleEditor.sln，然后单击“打开”。

## 任务 2：向 TextFileOperations 类添加用于筛选 XML 字符的新方法

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 在 TextFileOperations 类中实现新方法”任务。双击此任务。
  此任务位于 TextFileOperations 类中。

- 3. 删除注释，然后添加一个名为 ReadAndFilterTextFileContents 的新公共静态方法。该方法应接受名为 fileName 的字符串参数，并返回一个字符串。
  你的代码应类似于以下代码示例。

```
...
public static string ReadAndFilterTextFileContents(string fileName)
{
}
...
```

- 4. 在 ReadAndFilterTextFileContents 方法中，添加以下局部变量：
  - a. 名为 fileContents 的 StringBuilder 对象，初始化为 StringBuilder 类的新实例。
  - b. 名为 charCode 的整数变量。
  你的代码应类似于以下代码示例。

```
...
public static string ReadAndFilterTextFileContents(string fileName)
{
    StringBuilder fileContents = new StringBuilder();
    int charCode;
}
...
```

- 5. 添加一条语句，使用 fileName 参数实例化名为 fileReader 的 StreamReader 对象。

你的代码应类似于以下代码示例。

```
...
{
    StringBuilder fileContents = new StringBuilder();
    int charCode;
    StreamReader fileReader = new StreamReader(fileName);
}
...
```

- 6. 添加一个 while 语句，读取 StreamReader 对象中的每个字符，直到到达文件末尾。

提示 使用 StreamReader 类的 Read 方法从流中读取下一个字符。如果没有更多数据，此方法返回 -1。

你的代码应类似于以下代码示例。

```
...
    StreamReader fileReader = new StreamReader(fileName);
    while ((charCode = fileReader.Read()) != -1)
    {
    }
...
```

- 7. 在 while 块中，添加一个计算 charCode 变量的 switch 语句。

在 switch 语句中，为下表中的每个字符添加 case 语句。在每个语句中，将表中显示的替代表示形式追加到 fileContent StringBuilder 对象。

| charCode | 标准表示形式 | 替代表示形式 |
|---|---|---|
| 34 | " (直引号) | &quot; |
| 38 | & (和符号) | &amp; |
| 39 | ' (撇号) | &apos; |
| 60 | < (小于号) | &lt; |
| 62 | > (大于号) | &gt; |

你的代码应类似于以下代码示例。

```
... while ((charCode = fileReader.Read()) != -1)
{
switch (charCode)
{
case 34: // "
fileContents.Append("&quot;");
break;
case 38: // &
fileContents.Append("&amp;");
break;
case 39: // '
fileContents.Append("&apos;");
break;
case 60: // <
fileContents.Append("&lt;");
break;
case 62: // >
fileContents.Append("&gt;");
break;
}
}
...
```

- 8. 添加一个 default case 语句，将从流中读取的实际字符追加到 fileContent StringBuilder 对象。

注意：Read 方法将从文件中读取的值作为整数返回，并将其存储在 charCode 变量中。在将其追加到 StringBuilder 对象末尾之前，必须将此变量强制转换为字符。

你的代码应类似于以下代码示例。

```
...
case 62: // >
    fileContents.Append("&gt;");
    break;
default:
    fileContents.Append((char)charCode);
    break;
}
...
```

- 9. 在方法末尾，将 fileContent StringBuilder 对象的内容作为字符串返回。

你的代码应类似于以下代码示例。

```
...
public static string ReadAndFilterTextFileContents(string fileName)
{
    ...
    return fileContents.ToString();
}
...
```

- 10. 生成解决方案并更正任何错误：

  - • 在“生成”菜单上，单击“生成解决方案”。

## 任务 3：更新用户界面以调用新方法

- 1. 在任务列表中，找到“TODO - 更新 UI 以使用新方法”任务。双击此任务。

此任务位于 MainWindow.xaml.cs 类的 OpenButton_Click 方法中。

- 2. 删除注释，然后修改调用 TextFileOperations.ReadTextFileContents 方法的代码行，改为调用 TextFileOperations.ReadAndFilterTextFileContents 方法。将 fileName 字段作为参数传递，然后将结果保存在 editor TextBox 控件的 Text 属性中。你的代码应类似于以下代码示例。

```
...
if (filename != string.Empty)
{
    // Call the new read file contents method
    editor.Text =
    TextFileOperations.ReadAndFilterTextFileContents(filename);
}
...
```

- 3. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

- 4. 不调试启动应用程序：

  - 在“调试”菜单上，单击“启动但不调试”。

- 5. 在 MainWindow 窗口中，单击“打开”。

- 6. 在“打开”对话框中，移到 E:\Labfiles\Lab 5\Ex2\Starter 文件夹，单击 Commands.txt，然后单击“打开”。

- 7. 在 MainWindow 窗口中，验证以下代码示例中的文本是否显示在 editor TextBox 控件中。

```
Move x, 10
Move y, 20
If x &lt; y Add x, y
If x &gt; y &amp;&amp; x &lt;&lt; 20 Sub x, y
Store 30
```

这是 Commands.txt 文件中的文本。请注意，<、> 和 & 字符已被替换为文本 &lt;、&gt; 和 &amp;。

- 8. 关闭 MainWindow 窗口并返回到 Visual Studio。

## 任务 4：实现测试用例

- 1. 在任务列表中，找到“TODO - 完成单元测试”任务。双击此任务。

此任务位于 TextFileOperationsTest 类中。

- 2. 检查 ReadAndFilterTextFileContentsTest 方法，然后取消注释被注释的行。

此方法创建三个字符串：

- a. filename 字符串包含预写文件的路径，该文件包含特定内容。

- b. expected 字符串包含预写文件的内容，包括格式和转义字符。

- c. actual 字符串通过调用你刚刚实现的 ReadAndFilterTextFileContents 方法进行初始化。

测试方法随后使用 Assert 语句验证 expected 和 actual 字符串是否相同。

此方法已完成，无需进一步操作：

- • 取消注释第四行代码，以使该方法能够调用 FileEditor.TextFileOperations.ReadAndFilterTextFileContents 方法。

- 3. 运行解决方案中的所有测试，并验证所有测试是否正确执行：

  - a. 在“生成”菜单上，单击“生成解决方案”。
  - b. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - c. 等待测试运行，然后在“测试结果”窗口中，验证所有测试是否均已通过。

## 创建新类型

## 实验 6：创建新类型

### 练习 1：使用枚举指定域

### 任务 1：打开 Enumerations 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后单击 Microsoft Visual Studio 2010。

- 3. 打开 E:\\Labfiles\\Lab 6\\Ex1\\Starter 文件夹中的 Enumerations 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\\Labfiles\\Lab 6\\Ex1\\Starter 文件夹，单击 Enumerations.sln，然后单击“打开”。

### 任务 2：向 StressTest 命名空间添加枚举

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 找到“TODO - 实现 Material、CrossSection 和 TestResult 枚举”任务，然后双击此任务。此任务位于 StressTestType.cs 文件中。

- 3. 在 StressTest 命名空间中，定义一个名为 Material 的新枚举。该枚举应具有以下值：
  - a. StainlessSteel
  - b. Aluminum
  - c. ReinforcedConcrete



d. 复合材料

e. 钛合金

您的代码应类似于以下代码示例。

```csharp
namespace StressTest
{
    public enum Material
    {
        StainlessSteel,
        Aluminum,
        ReinforcedConcrete,
        Composite,
        Titanium
    }
}
...
```

- 4. 在 Material 枚举下方，定义一个名为 CrossSection 的新枚举。该枚举应包含以下值：

  - a. I 型梁
  - b. 箱形
  - c. Z 形
  - d. C 形

您的代码应类似于以下代码示例。

```csharp
namespace StressTest
{
    public enum CrossSection
    {
        IBeam,
        Box,
        ZShaped,
        CShaped
    }
}
...
```

- 5. 在 CrossSection 枚举下方，定义一个名为 TestResult 的新枚举。该枚举应包含以下值：

  - a. 通过
  - b. 失败

您的代码应类似于以下代码示例。

```csharp
...
namespace StressTest
{
    ...
    public enum TestResult
    {
        Pass,
        Fail
    }
}
...
```

- 6. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 3：检索枚举值

- 1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口：

  - 在“解决方案资源管理器”中，展开 TestHarness 项目，然后双击 MainWindow.xaml。

TestHarness 项目的目的是使您能够显示每个枚举中的值。当应用程序运行时，三个列表将填充为为每个枚举定义的值。用户可以从每个列表中选择一项，应用程序将从相应的枚举构造一个字符串。

- 2. 在任务列表中，找到“TODO - 从 UI 检索用户选择”任务，然后双击此任务。此任务位于 MainWindow.xaml.cs 类中。

- 3. 删除注释，并向 selectionChanged 方法添加代码以执行以下任务：

  - a. 创建一个名为 selectedMaterial 的 Material 对象，并将其初始化为 materials 列表框中 SelectedItem 属性的值。

  - b. 创建一个名为 selectedCrossSection 的 CrossSection 对象，并将其初始化为 crosssections 列表框中 SelectedItem 属性的值。

  - c. 创建一个名为 selectedTestResult 的 TestResult 对象，并将其初始化为 testresults 列表框中 SelectedItem 属性的值。

提示：ListBox 控件的 SelectedItem 属性具有 object 类型。在将此属性分配给枚举变量时，必须将其强制转换为相应的类型。

您的代码应类似于以下代码示例。

```csharp
if (materials.SelectedIndex == -1 ||
    crosssections.SelectedIndex == -1 ||
    testresults.SelectedIndex == -1)
{
    return;
}

Material selectedMaterial = (Material)materials.SelectedItem;
CrossSection selectedCrossSection =
    (CrossSection)crosssections.SelectedItem;
TestResult selectedTestResult = (TestResult)testresults.SelectedItem;
...
```

## 任务 4：显示选择结果

- 1. 在 selectionChanged 方法中，在您在上一任务中添加的代码之后，添加一条语句以创建名为 selectionStringBuilder 的新 StringBuilder 对象。

您的代码应类似于以下代码示例。

```csharp
...
TestResult selectedTestResult = (TestResult)testresults.SelectedItem;
StringBuilder selectionStringBuilder = new StringBuilder();
...
```

- 2. 添加一个 switch 语句以计算 selectedMaterial 变量。在 switch 语句中，为 Material 枚举的每个潜在值添加 case 语句。在每个 case 语句中，添加代码以将文本 "Material: <selectedMaterial>," 追加到 selectionStringBuilder 对象。使用以下表中显示的 selectedMaterial 变量的相应值替换此字符串中的文本 "<selectedMaterial>"。

| Material 枚举值 | <selectedMaterial> 字符串 |
| :--- | :--- |
| Material.StainlessSteel | 不锈钢 |
| Material.Aluminum | 铝 |
| Material.ReinforcedConcrete | 钢筋混凝土 |
| Material.Composite | 复合材料 |
| Material.Titanium | 钛合金 |

您的代码应类似于以下代码示例。

```csharp
...
switch (selectedMaterial)
{
    case Material.StainlessSteel:
        selectionStringBuilder.Append("Material: Stainless Steel, ");
        break;
    case Material.Aluminum:
        selectionStringBuilder.Append("Material: Aluminum, ");
        break;
    case Material.ReinforcedConcrete:
        selectionStringBuilder.Append(
            "Material: Reinforced Concrete, ");
        break;
    case Material.Composite:
        selectionStringBuilder.Append("Material: Composite, ");
        break;
    case Material.Titanium:
        selectionStringBuilder.Append("Material: Titanium, ");
        break;
}
...
```

- 3. 添加另一个 switch 语句以计算 selectedCrossSection 变量。在此 switch 语句中，为 CrossSection 枚举的每个潜在值添加 case 语句。在每个 case 语句中，添加代码以将文本“Cross-section: <selectedCrossSection>”追加到 selectionStringBuilder 对象。使用以下表中显示的 selectedCrossSection 变量的相应值替换此字符串中的文本“<selectedCrossSection>”。

| Material 枚举值 | <selectedCrossSection> 字符串 |
|---|---|
| CrossSection.IBeam | I 型梁 |
| CrossSection.Box | 箱形 |
| CrossSection.ZShaped | Z 形 |
| CrossSection.CShaped | C 形 |

您的代码应类似于以下代码示例。

```csharp
... switch (selectedCrossSection)
{
    case CrossSection.IBeam:
        selectionStringBuilder.Append("Cross-section: I-Beam, ");
        break;
    case CrossSection.Box:
        selectionStringBuilder.Append("Cross-section: Box, ");
        break;
    case CrossSection.ZShaped:
        selectionStringBuilder.Append("Cross-section: Z-Shaped, ");
        break;
    case CrossSection.CShaped:
        selectionStringBuilder.Append("Cross-section: C-Shaped, ");
        break;
}
...
```

- 4. 添加一个最终 switch 语句以计算 selectedTestResult 成员。在 switch 语句中，为 TestResult 枚举的每个潜在值添加 case 语句。在每个 case 语句中，添加代码以将文本 Result: <selectedTestResult> 追加到 selectionStringBuilder 对象。使用以下表中显示的 selectedTestResult 变量的相应值替换此字符串中的文本 "<selectedTestResult>"。

| Material 枚举变量 | <selectedTestResult> 字符串 |
|---|---|
| TestResult.Pass | 通过 |
| TestResult.Fail | 失败 |

您的代码应类似于以下代码示例。

```csharp
switch (selectedTestResult)
{
    case TestResult.Pass:
        selectionStringBuilder.Append("Result: Pass.");
        break;
    case TestResult.Fail:
        selectionStringBuilder.Append("Result: Fail.");
        break;
}
...
```

- 5. 在 selectionChanged 方法的末尾，添加代码以在 testDetails 标签的 Content 属性中显示使用 selectionStringBuilder 对象构造的字符串。

您的代码应类似于以下代码示例。

```csharp
private void selectionChanged
    (object sender, SelectionChangedEventArgs e)
{
    ...
    testDetails.Content = selectionStringBuilder.ToString();
    ...
}
```

## 任务 5：测试解决方案

- 1. 生成应用程序并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 2. 运行应用程序：

  - 在“调试”菜单上，单击“启动但不调试”

- 3. 在 MainWindow 窗口中，在 Material 列表中单击 Titanium，在 CrossSection 列表中单击 Box，然后在 Result 列表中单击 Fail。

在窗口底部，验证标签是否会随您的选择更新。

- 4. 通过从所有三个列表中选择更多值进行实验，并验证每次更改时标签都会更新以反映更改。

- 5. 关闭应用程序，然后返回到 Visual Studio。





## 练习 2：使用结构体建模简单类型

### 任务 1：打开 Structures 解决方案

- 在 E:\Labfiles\Lab 6\Ex2\Starter 文件夹中打开 Structures 解决方案：
  - 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - 在“打开项目”对话框中，移到 E:\Labfiles\Lab 6\Ex2\Starter 文件夹，单击 Structures.sln，然后单击“打开”。

### 任务 2：添加 TestCaseResult 结构体

1. 查看任务列表：
   - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
   - 如果“任务列表”显示的是“用户任务”，在下拉列表框中单击“注释”。
2. 在任务列表中，找到“TODO - 声明结构体”任务，然后双击该任务。该任务位于 StressTestTypes.cs 文件中。
3. 删除注释，然后声明一个名为 TestCaseResult 的新结构体。在 TestCaseResult 结构体中，添加以下成员：
   - 一个名为 Result 的 TestResult 对象。
   - 一个名为 ReasonForFailure 的 string 对象。
   你的代码应类似于以下代码示例。

```
...
public struct TestCaseResult
{
    public TestResult Result;
    public string ReasonForFailure;
}
...
```

### 任务 3：向用户界面项目添加 TestCaseResult 对象数组

1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口：
   - 在“解决方案资源管理器”中，展开 TestHarness 项目，然后双击 MainWindow.xaml。

此项目模拟运行压力测试并显示结果。它跟踪成功和失败测试的数量，并且对于每个失败的测试，它会显示失败原因。

2. 在任务列表中，找到“TODO - 声明 TestCaseResult 数组”任务，然后双击该任务。

3. 删除注释，然后声明一个名为 results 的新 TestCaseResult 对象数组。

你的代码应类似于以下代码示例。

```
...
public partial class MainWindow : Window
{
    TestCaseResult[] results;

    public MainWindow()
    {
    ...
    }
    ...
```

### 任务 4：使用数据填充 results 数组

1. 在 RunTests_Click 方法中，在清除 reasonsList 列表的语句之后，添加代码以初始化 results 数组。将数组长度设置为 10。

```
...
private void RunTests_Click(object sender, RoutedEventArgs e)
{
    reasonsList.Items.Clear();
    results = new TestCaseResult[10];
```

```
// Fill the array with 10 TestCaseResult objects.

int passCount = 0;
...
}
...
```

2. 在创建数组的语句下方，添加代码以遍历数组中的项，并使用 TestManager 类的静态 GenerateResult 方法返回的值填充每一项。GenerateResult 方法模拟运行压力测试，并返回一个包含测试结果和任何失败原因的 TestCaseResult 对象。

你的代码应类似于以下代码示例。

```
...
for (int i = 0; i < results.Length; i++)
{
    results[i] = TestManager.GenerateResult();
}
...
```

### 任务 5：显示数组内容

- 找到注释“TODO - 显示 TestCaseResult 数据”。删除注释，然后添加代码以遍历 results 数组。对于数组中的每个值，执行以下任务：
  - 计算结果值。如果结果值为 TestResult.Pass，则递增 passCount 值。
  - 如果结果值为 TestResult.Fail，则递增 failCount 值，并将 ReasonForFailure 字符串添加到窗口中显示的 reasonsList 列表框。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_587_0.png)

**注意：** 要向列表框添加项，请使用 ListBoxItems.Add 方法，并将要添加到列表的项作为参数传递给该方法。

你的代码应类似于以下代码示例。

```
...
for (int i = 0; i < results.Length; i++)
{
    if (results[i].Result == TestResult.Pass)
        passCount++;
    else
    {
        failCount++;
        reasonsList.Items.Add(results[i].ReasonForFailure);
    }
}
...
```

### 任务 6：测试解决方案

1. 生成应用程序并更正任何错误：
   - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
2. 运行应用程序：
   - 在“调试”菜单上，单击“启动但不调试”。
3. 在 MainWindow 窗口中，单击“运行测试”。
   - 验证是否显示“成功”和“失败”消息。还要验证如果发生故障，是否在“失败”列表中显示一条消息。
4. 再次单击“运行测试”以模拟运行另一批测试并显示这些测试的结果。
5. 关闭应用程序，然后返回到 Visual Studio。

## 练习 3：使用类建模更复杂的类型

### 任务 1：打开 Classes 解决方案

- 在 E:\Labfiles\Lab 6\Ex3\Starter 文件夹中打开 Classes 解决方案：
  - 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - 在“打开项目”对话框中，移到 E:\Labfiles\Lab 6\Ex3\Starter 文件夹，单击 Classes.sln，然后单击“打开”。

### 任务 2：定义 StressTestCase 类

1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口：
   - 在“解决方案资源管理器”中，展开 TestHarness 项目，然后双击 MainWindow.xaml。

此项目是前两个练习中测试框架的扩展版本。除了模拟压力测试结果外，它还显示受测梁的详细信息。

2. 查看任务列表：
   - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
   - 如果“任务列表”显示的是“用户任务”，在下拉列表框中单击“注释”。

3. 在任务列表中，找到“TODO - 添加 StressTestCase 类”任务，然后双击该任务。

4. 删除注释，然后添加代码以声明一个名为 StressTestCase 的公共类，并包含以下公共成员：
   - 一个名为 GirderMaterial 的 Material 对象。
   - 一个名为 CrossSection 的 CrossSection 对象。
   - 一个名为 LengthInMm 的整数。
   - 一个名为 HeightInMm 的整数。
   - 一个名为 WidthInMm 的整数。
   - 一个名为 TestCaseResult 的 TestCaseResult 对象。

你的代码应类似于以下代码示例。

```
...
public class StressTestCase
{
public Material GirderMaterial;
public CrossSection CrossSection;
public int LengthInMm;
public int HeightInMm;
public int WidthInMm;
public TestCaseResult TestCaseResult;
}
...
```

### 任务 3：向类添加参数化构造函数和默认构造函数

1. 在成员声明下方，为 StressTestCase 类添加一个接受以下参数的构造函数：
   - 一个名为 girderMaterial 的 Material 对象。
   - 一个名为 crossSection 的 CrossSection 对象。
   - 一个名为 lengthInMm 的整数。
   - 一个名为 heightInMm 的整数。
   - 一个名为 widthInMm 的整数。

在构造函数中，添加代码以将每个参数的值存储在相应的成员中。

提示：在构造函数中，为了清楚哪些项是成员变量、哪些项是参数，请对所有成员变量使用 this 关键字（表示当前对象）。

你的代码应类似于以下代码示例。

```
...
public StressTestCase(Material girderMaterial,
CrossSection crossSection,
int lengthInMm,
int heightInMm,
int widthInMm)
{
this.GirderMaterial = girderMaterial;
this.CrossSection = crossSection;
this.LengthInMm = lengthInMm;
this.HeightInMm = heightInMm;
this.WidthInMm = widthInMm;
}
...
```

2. 在构造函数之上，添加一个默认构造函数。

> 提示：默认构造函数是不接受任何参数并实现创建类默认实例功能的构造函数。

在默认构造函数中，使用参数化构造函数和以下表中显示的数据，以默认值初始化 StressTestCase 对象的成员。

| 参数名 | 值 |
| :--- | :--- |
| girderMaterial | Material.StainlessSteel |
| crossSection | CrossSection.IBeam |
| lengthInMm | 4000 |
| heightInMm | 20 |
| widthInMm | 15 |

> 提示：请记住，可以使用以下代码示例中的语法直接从一个构造函数调用另一个构造函数。

你的代码应类似于以下代码示例。

```
...
public TestCaseResult testCaseResult;
public StressTestCase()
{
    : this(Material.StainlessSteel, CrossSection.IBeam, 4000, 20, 15)
}
...
```





## 任务 4：向类中添加 PerformStressTest 和 GetStressTestResult 方法

- 1. 在类构造函数下方，添加代码以声明名为 PerformStressTest 的新方法。PerformStressTest 方法不应接受任何参数，也不应返回值。

此方法将模拟执行压力测试，然后使用测试详细信息填充 StressTestCase 对象。

您的代码应类似于以下代码示例。

```
...
public class StressTestCase
{
    ...
    public void PerformStressTest()
    {
    }
    ...
}
```

- 2. 在 PerformStressTest 方法中，创建一个名为 failureReasons 的字符串数组，包含以下值：

  - a. "Fracture detected"
  - b. "Beam snapped"
  - c. "Beam dimensions wrong"
  - d. "Beam warped"
  - e. "Other"

您的代码应类似于以下代码示例。

```
public void PerformStressTest()
{
    string[] failureReasons =
    {
        "Fracture detected",
        "Beam snapped",
        "Beam dimensions wrong",
        "Beam warped",
        "Other"
    };
}
```

- 3. 添加一条语句，调用 Utility 类的静态 Rand 方法的 Next 方法。将值 10 作为参数传递。

注意：Utility.Rand.Next 方法接受一个整数参数，然后返回介于零和该整数参数值之间的随机整数值。在此示例中，该方法将返回 0 到 9 之间的整数。

如果 Rand 方法返回的值为 9，请添加代码以执行以下任务：

  - a. 将 TestCaseResult.Result 成员值设置为 TestResult.Fail。
  - b. 使用参数值 5 调用 Utility.Rand.Next 方法。将结果存储在名为 failureCode 的新整数成员中。
  - c. 将 TestCaseResult.ReasonForFailure 值设置为 failureCode 值所指示的 failureReasons 数组中的值。

注意：此代码模拟测试用例失败的 10% 概率。failureReasons 数组包含五种可能的故障原因，此代码将随机选择其中一种原因。

您的代码应类似于以下代码示例。

```
if (Utility.Rand.Next(10) == 9)
{
    TestCaseResult.Result = TestResult.Fail;
    int failureCode = Utility.Rand.Next(5);
    TestCaseResult.ReasonForFailure = failureReasons[failureCode];
}
```

- 4. 如果 Rand 方法返回的值不是 9，请添加代码以将 TestCaseResult.Result 成员值设置为 TestResult.Pass。

您的代码应类似于以下代码示例。

```
if (Utility.Rand.Next(10) == 9)
{
    ...
}
else
{
    TestCaseResult.Result = TestResult.Pass;
}
```

- 5. 在 PerformStressTest 方法下方，添加一个名为 GetStressTestResult 的公共方法，该方法不接受参数并返回一个 TestCaseResult 对象。
- 您的代码应类似于以下代码示例。

```
...
public class StressTestCase
{
...
 public TestCaseResult GetStressTestResult()
 {
 }
}
...
```

- 6. 在 GetStressTestResult 方法中，添加代码以返回对 TestCaseResult 成员的引用。
- 您的代码应类似于以下代码示例。

```
...
public TestCaseResult GetStressTestResult()
{
 return TestCaseResult;
}
...
```

## 任务 5：重写 ToString 方法以返回自定义字符串表示形式

- 1. 在 GetStressTestResult 方法下方，添加以下名为 ToString 的公共方法。

注意：此方法重写了从 object 类型继承的 ToString 方法。您将在后续模块中了解更多有关继承的内容。

```
...
public class StressTestCase
{
...
public override string ToString()
{
}
}
...
```

- 2. 在 ToString 方法中，添加代码以返回具有以下代码示例中所示格式的字符串，其中尖括号内的每个值都替换为类中的相应成员。

Material: <girderMaterial>, CrossSection: <crossSection>, Length: <lengthInMm>mm, Height: <heightInMm>mm, Width:<widthInMm>。

提示：使用 String.Format 方法构建字符串。

您的代码应类似于以下代码示例。

```
...
public class StressTestCase
{
...
public override string ToString()
{
return String.Format("Material: {0}, CrossSection: {1},
Length: {2}mm, Height: {3}mm, Width: {4}mm",
GirderMaterial.ToString(),
CrossSection.ToString(),
LengthInMm,
HeightInMm,
WidthInMm);
}
}
...
```

## 任务 6：创建 StressTestCase 对象数组

- 1. 在任务列表中，找到 TODO - Create an array of sample StressTestCase objects 任务，然后双击该任务。此任务位于 MainWindow.xaml.cs 类中。

- 2. 删除注释，并添加一个名为 CreateTestCases 的私有方法。CreateTestCases 方法不应接受任何参数，并应返回一个 StressTestCase 对象数组。您的代码应类似于以下代码示例。

```
...
public partial class MainWindow : Window
{
    ...
    private StressTestCase[] CreateTestCases()
    {
    }
}
...
```

- 3. 在 CreateTestCases 方法中，添加代码以创建一个名为 stressTestCases 的 StressTestCase 对象数组。该数组应能容纳 10 个对象。您的代码应类似于以下代码示例。

```
...
private StressTestCase[] CreateTestCases()
{
    StressTestCase[] stressTestCases = new StressTestCase[10];
}
...
```

- 4. 添加代码以生成 10 个 StressTestCase 对象，并将每个对象存储在 stressTestCases 数组中。使用以下表格确定要传递给每个实例构造函数的参数。

| 数组位置 | 材料 | 横截面 | 长度 | 高度 | 宽度 |
|---|---|---|---|---|---|
| 0 | 使用默认构造函数 | | | | |
| 1 | Material.Composite | CrossSection.CShaped | 3500 | 100 | 20 |
| 2 | 使用默认构造函数 | | | | |
| 3 | Material.Aluminium | CrossSection.Box | 3500 | 100 | 20 |
| 4 | 使用默认构造函数 | | | | |
| 5 | Material.Titanium | CrossSection.CShaped | 3600 | 150 | 20 |
| 6 | Material.Titanium | CrossSection.ZShaped | 4000 | 80 | 20 |
| 7 | Material.Titanium | CrossSection.Box | 5000 | 90 | 20 |
| 8 | 使用默认构造函数 | | | | |
| 9 | Material.StainlessSteel | CrossSection.Box | 3500 | 100 | 20 |

您的代码应类似于以下代码示例。

```
private StressTestCase[] CreateTestCases()
{
    ...
    stressTestCases[0] = new StressTestCase();
    stressTestCases[1] = new StressTestCase(Material.Composite, CrossSection.CShaped, 3500, 100, 20);
    stressTestCases[2] = new StressTestCase();
    stressTestCases[3] = new StressTestCase(Material.Aluminium, CrossSection.Box, 3500, 100, 20);
    stressTestCases[4] = new StressTestCase();
    stressTestCases[5] = new StressTestCase(Material.Titanium, CrossSection.CShaped, 3600, 150, 20);
    stressTestCases[6] = new StressTestCase(Material.Titanium, CrossSection.ZShaped, 4000, 80, 20);
    stressTestCases[7] = new StressTestCase(Material.Titanium, CrossSection.Box, 5000, 90, 20);
    stressTestCases[8] = new StressTestCase();
    stressTestCases[9] = new StressTestCase(Material.StainlessSteel, CrossSection.Box, 3500, 100, 20);
}
```

- 5. 在方法末尾，返回 stressTestCases 数组。

您的代码应类似于以下代码示例。

```
...
public partial class MainWindow : Window
{
    ...
    private StressTestCase[] CreateTestCases()
    {
        ...
        return stressTestCases;
    }
}
...
```

## 任务 7：显示 StressTestCases 集合

- 1. 在任务列表中，找到 TODO - Iterate through the StressTestCase samples displaying the results 任务，然后双击该任务。此任务位于 doTests_Click 方法中，该方法在用户单击 Run Stress Tests 时运行。

- 2. 删除注释，然后添加代码以调用 CreateTestCases 方法。将方法调用的结果存储在名为 stressTestCases 的新 StressTestCase 对象数组中。

您的代码应类似于以下代码示例。

```
...
private void doTests_Click(object sender, RoutedEventArgs e)
{
    testlist.Items.Clear();
    resultlist.Items.Clear();
    ...
    StressTestCase[] stressTestCases = CreateTestCases();
}
...
```

- 3. 添加代码以创建名为 currentTestCase 的 StressTestCase 对象和名为 currentTestResult 的 TestCaseResult 对象。您将很快添加代码来实例化这些对象。

您的代码应类似于以下代码示例。

```
...
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    StressTestCase[] stressTestCases = CreateTestCases();
    StressTestCase currentTestCase;
    TestCaseResult currentTestResult;
}
...
```





4. 添加代码以遍历 `stressTestCases` 数组中的 `StressTestCase` 对象。对于每个 `StressTestCase` 对象，添加代码以执行以下任务：
- a. 将 `currentTestCase` 对象设置为引用 `StressTestCase` 对象。
- b. 在 currentTestCase 对象上调用 currentTestCase.PerformStressTest 方法。
- c. 将 currentTestCase 对象添加到窗口中显示的 testList 列表。
- d. 调用 currentTestCase.GetStressTestResult 方法，并将结果存储在 currentTestResult 对象中。
- e. 向窗口中显示的 resultList 列表框添加一个字符串。该字符串应由 currentTestResult.Result 值和 currentTestResult.ReasonForFailure 消息组成。
- 你的代码应类似于以下代码示例。

```
for (int i = 0; i < stressTestCases.Length; i++)
{
    currentTestCase = stressTestCases[i];
    currentTestCase.PerformStressTest();
    testList.Items.Add(currentTestCase);
    currentTestResult = currentTestCase.GetStressTestResult();
    resultList.Items.Add(currentTestResult.Result + " " +
    currentTestResult.ReasonForFailure);
}
...
```

## 任务 8: 测试解决方案

- 1. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 2. 运行应用程序：
  - * 在“调试”菜单上，单击“启动不调试”。
- 3. 在 MainWindow 窗口中，单击“运行压力测试”。
  验证“Girder Tested”列表包含不同的梁组成列表，且“Results”列表包含一系列测试结果。
- 4. 再次单击“运行压力测试”。您应该会看到不同的一组结果。

- 5. 关闭应用程序，然后返回到 Visual Studio

## 任务 9: 检查并运行单元测试

- 1. 在任务列表中，找到“TODO - 检查并运行单元测试”任务，然后双击此任务。此任务位于 StressTestCaseTest 类中。

- 2. 检查 StressTestCaseConstructorTest 方法。
  此方法使用带参数的构造函数创建一个使用定义值的新 StressTestCase 对象。然后，该方法使用一系列 Assert 语句来确保创建的对象的属性与传递给构造函数的值匹配。

- 3. 检查 StressTestCaseConstructorTest1 方法。
  此方法使用默认构造函数创建一个新的 StressTestCase 对象，不传递任何参数。然后，该方法使用一系列 Assert 语句来确保创建的对象的属性与预期的默认值匹配。

- 4. 检查 GetStressTestResultTest 方法。
  此方法创建一个新的 StressTestCase 对象，然后通过调用 StressTestCase.GetStressTestResult 方法检索一个 TestCaseResult 对象。然后，测试方法使用 Assert 语句来确保 TestCaseResult.Result 和 TestCaseResult.ReasonForFailure 属性包含预期的值。

- 5. 检查 PerformStressTestTest 方法。
  此方法创建一个 StressTestCase 对象，调用 PerformStressTest 方法，然后检索 TestCaseResult 对象。然后，该方法检查如果测试失败，TestCaseResult.ReasonForFailure 成员是否包含一些文本。如果测试通过，该方法使用 Assert 语句验证 ReasonForFailure 成员是否不包含任何数据。该方法迭代 30 次。

- 6. 检查 ToStringTest 方法。
  此方法创建一个默认的 StressTestCase 对象，然后验证该对象的 ToString 方法是否返回包含正确详细信息的字符串。

- 7. 运行解决方案中的所有测试，并验证所有测试是否均已成功执行：
  - a. 在“生成”菜单上，单击“生成解决方案”。
  - b. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - c. 等待测试运行，并在“测试结果”窗口中验证所有测试是否均已通过。

## 练习 4: 使用可为 null 的结构

### 任务 1: 打开 NullableStructs 解决方案

- * 在 E:\Labfiles\Lab 6\Ex4\Starter 文件夹中打开 NullableStructs 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 6\Ex4\Starter 文件夹，单击 NullableStructs.sln，然后单击“打开”。

### 任务 2: 修改 TestCaseResult 字段以使其可为 null

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示的是用户任务，在下拉列表框中单击“注释”。
- 2. 在任务列表中，找到“TODO - 使 TestCaseResult 可为 null”任务，然后双击此任务。此任务位于 StressTestTypes 类中。
- 3. 删除注释，然后修改 TestCaseResult 成员定义以允许其存储 null 值。

你的代码应类似于以下代码示例。

```
...
public TestCaseResult? TestCaseResult;
...
```

### 任务 3: 修改带参数的构造函数以初始化 TestCaseResult 成员

- • 在 StressTestCase 带参数的构造函数中，删除注释“TODO - 将 TestCaseResult 初始化为 null”，然后添加代码以将 TestCaseResult 成员初始化为 null。

你的代码应类似于以下代码示例。

```
...
public StressTestCase(Material girderMaterial,
CrossSection crossSection,
int lengthInMm,
int heightInMm,
int widthInMm)
{
this.GirderMaterial = girderMaterial;
this.CrossSection = crossSection;
this.LengthInMm = lengthInMm;
this.HeightInMm = heightInMm;
this.WidthInMm = widthInMm;
this.TestCaseResult = null;
}
...
```

### 任务 4: 修改 PerformStressTest 方法

- 1. 在 PerformStressTest 方法中，删除注释“TODO - 更新 PerformStressTest 方法并使用可为 null 的类型”，然后添加代码以声明名为 currentTestCase 的新 TestCaseResult 变量。

你的代码应类似于以下代码示例。

```
...
public void PerformStressTest()
{
TestCaseResult currentTestCase = new TestCaseResult();
// List of possible reasons for a failure.
string[] failureReasons = { "Fracture detected",
...
}
...
```

- 2. 修改 if 语句以执行以下任务：

- a. 在所有情况下，修改 `currentTestCase` 对象，而不是 `TestCaseResult` 成员。
- b. 在 if 块的末尾，将 `currentTestCase` 对象分配给 `TestCaseResult` 成员。

你的代码应类似于以下代码示例。

```
...
public void PerformStressTest()
{
    ...
    if (Utility.rand.Next(10) == 9)
    {
        currentTestCase.Result = TestResult.Fail;
        currentTestCase.ReasonForFailure =
            failureReasons[Utility.rand.Next(5)];
        TestCaseResult = currentTestCase;
    }
    ...
}
...
```

- 3. 修改 else 块以执行以下任务：

- a. 修改 `currentTestCase` 对象，而不是 `TestCaseResult` 成员。
- b. 在 if 块的末尾，将 `currentTestCase` 对象存储在 `TestCaseResult` 成员中。

你的代码应类似于以下代码示例。

```
...
public void PerformStressTest()
{
    ...
    else
    {
        currentTestCase.Result = TestResult.Pass;
        TestCaseResult = currentTestCase;
    }
    ...
}
...
```

### 任务 5: 修改 GetStressTestResult 方法

- • 在 GetStressTestResult 方法中，修改方法定义以返回可为 null 的 TestCaseResult 值。

你的代码应类似于以下代码示例。

```
...
public TestCaseResult? GetStressTestResult()
{
    ...
}
...
```

### 任务 6: 修改 GetStressTestResult 方法调用

- 1. 在任务列表中，找到“TODO - 修改对 GetStressTestResult 方法的调用以处理 null”任务，然后双击此任务。

- 2. 删除注释，然后修改代码以创建名为 currentTestResult 的可为 null 的 TestCaseResult 对象。

你的代码应类似于以下代码示例。

```
...
StressTestCase currentStressTest;
TestCaseResult? currentTestResult;
for (int i = 0; i < stressTestCases.Length; i++)
{...

```

- 3. 在 for 块中，在从 currentStressTest.GetStressTestResult 方法检索 currentTestResult 对象的值后，添加代码以检查 currentTestResult 对象是否包含值。如果存在值，请向 resultList 列表框添加一个字符串，该字符串包含 StressTestResult Result 和 ReasonForFailure 属性。

你的代码应类似于以下代码示例。

```
...
for (int i = 0; i < stressTestCases.Length; i++)
{
    currentStressTest = stressTestCases[i];
    currentStressTest.PerformStressTest();
    testList.Items.Add(currentStressTest.ToString());
    currentTestResult = currentStressTest.GetStressTestResult();
    if (currentTestResult.HasValue)
    {

```




```
resultList.Items.Add(
 currentTestResult.Value.Result.ToString() + " " +
 currentTestResult.Value.ReasonForFailure);
}
```

## 任务 7：测试解决方案

- 1. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 2. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”

- 3. 在 MainWindow 窗口中，单击“运行压力测试”。
  验证应用程序的功能与之前相同。

- 4. 关闭应用程序，然后返回到 Visual Studio。

## 任务 8：更新单元测试

- 1. 在任务列表中，找到“TODO - 检查并运行更新以处理可空类型的单元测试”任务，然后双击此任务。此任务位于 StressTestCaseTest 类中。

**注意：** 大多数测试用例与练习 3 中的相同。唯一的更改在 GetStressTestResult 和 PerformStressTestTest 方法中。

- 2. 检查 GetStressTestResult 方法。
  此方法创建一个新的 StressTestCase 对象。然后它对 GetStressTestResult 方法调用的结果上的 HasValue 属性进行求值，以验证该属性不包含值。测试随后调用 PerformStressTest 方法，该方法在 StressTestCase 对象中生成一个 TestCaseResult 值。测试方法再次对 HasValue 属性进行求值，以验证现在存在一个值。

- 3. 检查 PerformStressTestTest 方法的更改。
  此方法创建一个 StressTestCase 对象，然后在该对象上调用 PerformStressTest 方法。该方法在 StressTestCase 对象上调用 GetStressTestResult 方法，并将结果存储在局部可空 TestCaseResult 对象中。然后该方法使用 Assert 语句对 TestCaseResult 对象的 HasValue 属性进行求值，以验证结果不为 null。然后该方法对 TestCaseResult 对象的 Value 属性进行求值，以确定结果是指示压力测试失败还是通过。如果压力测试失败，则使用 Assert 语句验证 ReasonForFailure 字符串包含该值。如果压力测试通过，则使用 Assert 语句验证 ReasonForFailure 字符串为 null。该方法迭代 30 次。

- 4. 运行解决方案中的所有测试，并验证所有测试均已成功执行：
  - a. 在“生成”菜单上，单击“生成解决方案”。
  - b. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - c. 等待测试运行，并在“测试结果”窗口中，验证所有测试均已通过。

- 5. 关闭 Visual Studio：
  - 在“文件”菜单上，单击“退出”。

## 封装数据和方法

### 实验 7：封装数据和方法

## 练习 1：隐藏数据成员

## 任务 1：打开 StressTesting 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后单击“Microsoft Visual Studio 2010”。

- 3. 打开 E:\Labfiles\Lab 7\Ex1\Starter 文件夹中的 StressTesting 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 7\Ex1\Starter 文件夹，单击 StressTesting.sln，然后单击“打开”。

## 任务 2：将 StressTestCase 类中的字段声明为私有

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 修改 StressTestCase 类以使成员私有”任务，然后双击此任务。此任务位于 StressTestCase 类中。

- 3. 在 StressTestCase 类中，删除“TODO - 修改 StressTestCase 类以使成员私有”注释，然后修改每个字段定义以使所有字段都为私有。

您的代码应类似于以下代码示例。

```
...
/// <summary>
// Girder material type (enumeration type)
/// </summary>
private Material girderMaterial;

/// <summary>
// Girder cross-section (enumeration type)
/// </summary>
private CrossSection crossSection;

/// <summary>
// Girder length in millimeters
/// </summary>
private int lengthInMm;

/// <summary>
// Girder height in millimeters
/// </summary>
private int heightInMm;

/// <summary>
// Girder width in millimeters
/// </summary>
private int widthInMm;

/// <summary>
// Details of test result (structure type)
// Made nullable
/// </summary>
private TestCaseResult? testCaseResult;
...
```

## 任务 3：生成项目并更正错误

- 1. 生成项目，然后查看错误列表。

项目生成应失败，因为测试 harness 项目中 doTests_Click 方法中的代码尝试访问现在为私有的 StressTestCase 类中的字段：

  - a. 在“生成”菜单上，单击“生成解决方案”。

  - b. 如果错误列表未自动显示，在“视图”菜单上，单击“错误列表”。

  - c. 如果错误列表未显示错误，在错误列表窗格中，单击“错误”。

- 2. 注释掉导致错误列表中显示的错误的代码。这些错误是由 `doTests_Click` 方法中的六条语句引起的：

  - a. 在错误列表中，双击第一个错误。此错误位于 StressTest 测试 harness 解决方案中，位于 MainWindow.xaml.cs 文件中。

  - b. 在 MainWindow 类中，在 `doTests_Click` 方法中，注释掉引发错误的六行代码。

您的代码应类似于以下代码示例。

```
...
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    //Material m = stc.girderMaterial;
    //CrossSection c = stc.crossSection;
    //int l = stc.lengthInMm;
    //int h = stc.heightInMm;
    //int w = stc.widthInMm;
    //tcr = stc.testCaseResult.Value;

    stc.PerformStressTest();
    ...
}
...
```

## 任务 4：更新单元测试以解决错误

- 1. 在“生成”菜单上，单击“生成解决方案”。仍应有一些错误。
  剩余错误位于单元测试项目中。

- 2. 在任务列表中，找到“TODO - 更新单元测试以解决错误”任务，然后双击此任务。此任务位于 StressTestCaseTest 单元测试类中。

- 3. 在 StressTestCaseConstructorTest 方法中，注释掉导致错误的五个 Assert 语句。

您的代码应类似于以下代码示例。

```
...
public void StressTestCaseConstructorTest()
{
    ...
    //Assert.AreEqual(Material.Composite, target.girderMaterial);
    //Assert.AreEqual(CrossSection.CShaped, target.crossSection);
```

```
//Assert.AreEqual(5000, target.lengthInMm);
//Assert.AreEqual(32, target.heightInMm);
//Assert.AreEqual(18, target.widthInMm);
}
...
```

- 4. 通过执行以下任务更新方法，以验证构造的对象包含正确的成员值：

> 提示 你无法直接访问成员数据，因为你刚刚声明了私有成员。ToString 方法返回对象的字符串表示形式，包括成员数据。

  - a. 在实例化目标对象之前，声明一个名为 expected 的新字符串，并用表示测试预期结果的以下数据填充该字符串。

```
Material: Composite, CrossSection: CShaped, Length: 5000mm, Height: 32mm, Width: 18mm, No Stress Test Performed
```

您的代码应类似于以下代码示例。

```
public void StressTestCaseConstructorTest()
{
...
string expected = "Material: Composite, CrossSection: CShaped, Length: 5000mm, Height: 32mm, Width: 18mm, No Stress Test Performed";
StressTestCase target = new StressTestCase(
crossSection,
lengthInMm,
heightInMm,
widthInMm);
...
}
```

- b. 在方法末尾，添加一个 Assert 语句，以检查 expected 字符串是否与 target.ToString 方法的输出匹配。您的代码应类似于以下代码示例。





public void StressTestCaseConstructorTest()
{
...
StressTestCase target = new StressTestCase(
girderMaterial,
crossSection,
lengthInMm,
heightInMm,
widthInMm);
...
Assert.AreEqual(expected, target.ToString());
}

- 5. 更新 StressTestCaseConstructorTest1 方法并通过执行以下任务来解决错误：
  - a. 将五条现有的 Assert 语句注释掉。
  - b. 在方法创建目标对象之前，创建一个包含默认 StressTestCase 类预期结果的新字符串。此字符串与先前测试所期望的字符串相同。
  - c. 在方法末尾，添加一条 Assert 语句，用于检查预期字符串是否与 target.ToString 方法的输出匹配。

您的代码应类似于以下代码示例。

```
public void StressTestCaseConstructorTest1()
{
string expected = "Material: StainlessSteel, CrossSection: IBeam,
Length: 4000mm, Height: 20mm, Width: 15mm, No Stress Test Performed";
StressTestCase target = new StressTestCase();
//Assert.AreEqual(Material.StainlessSteel, target.girderMaterial);
//Assert.AreEqual(CrossSection.IBeam, target.crossSection);
//Assert.AreEqual(4000, target.lengthInMm);
//Assert.AreEqual(20, target.heightInMm);
//Assert.AreEqual(15, target.widthInMm);
Assert.AreEqual(expected, target.ToString());
}
```

- 6. 重新生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。

- 7. 运行解决方案中的所有测试，然后验证所有测试是否均已成功执行：
  - a. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - b. 等待测试运行，并在“测试结果”窗口中，验证所有测试是否均已通过。

## 练习 2：使用静态成员共享数据

### 任务 1：打开 StressTesting 解决方案

- 在 E:\Labfiles\Lab 7\Ex2\Starter 文件夹中打开 StressTesting 解决方案。此解决方案包含 StressTestCase 类的副本，其中公共属性已设为私有：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 7\Ex2\Starter 文件夹，单击 StressTesting.sln，然后单击“打开”。

### 任务 2：创建结构体以保存成功和失败的次数

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 创建 TestStatistics 结构体”任务，然后双击此任务。此任务位于 StressTestCase 类中。

- 3. 删除“TODO - 创建 TestStatistics 结构体”注释，然后定义一个名为 TestStatistics 的新公共结构体，该结构体具有以下私有成员：
  - a. 名为 numberOfTestsPerformed 的整数。
  - b. 名为 numberOfFailures 的整数。

您的代码应类似于以下代码示例。

```
... public struct TestStatistics
{
    private int numberOfTestsPerformed;
    private int numberOfFailures;
}
```

- 4. 向 **TestStatistics** 结构体添加名为 **IncrementTests** 的方法。该方法应接受名为 **success** 的布尔参数，但不返回值。向方法中添加代码以执行以下任务：
  - a. 递增 **numberOfTestsPerformed** 成员。
  - b. 如果 **success** 参数为 false，则递增 **numberOfFailures** 成员。

您的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    private int numberOfFailures;

    public void IncrementTests(bool success)
    {
        numberOfTestsPerformed++;
        if (!(success))
            numberOfFailures++;
    }
}
```

- 5. 在 **IncrementTests** 方法下方，添加名为 **GetNumberOfTestsPerformed** 的方法。该方法不应采用参数，并应返回一个整数值。向方法中添加代码以返回 **numberOfTestsPerformed** 成员的值。

您的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    public int GetNumberOfTestsPerformed()
    {
        return numberOfTestsPerformed;
    }
}
```

- 6. 在 **GetNumberOfTestsPerformed** 方法下方，添加名为 **GetNumberOfFailures** 的方法。该方法不应采用参数，并应返回一个整数值。向方法中添加代码以返回 **numberOfFailures** 成员的值。

您的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    public int GetNumberOfFailures()
    {
        return numberOfFailures;
    }
}
```

- 7. 在 GetNumberOfFailures 方法下方，添加一个名为 ResetCounters 的内部方法。该方法不应采用参数且不返回值。向方法中添加代码，将 numberOfFailures 和 numberOfTestsPerformed 成员均设置为零。

您的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    internal void ResetCounters()
    {
        numberOfFailures = 0;
        numberOfTestsPerformed = 0;
    }
}
```

- 8. 生成项目并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 3：修改 StressTestCase 类以包含 TestStatistics 对象

- 1. 在任务列表中，找到“TODO - 向 StressTestCase 类添加 TestStatistics 字段和方法”任务，然后双击此任务。此任务位于 StressTestCase 类中。

- 2. 删除“TODO - 向 StressTestCase 类添加 TestStatistics 字段和方法”注释，然后声明一个名为 statistics 的新私有静态成员，类型为 TestStatistics。

您的代码应类似于以下代码示例。

```
public class StressTestCase
{
    ...
    private TestCaseResult? testCaseResult;
    private static TestStatistics statistics;
    ...
}
```

- 3. 在 statistics 成员声明下方，添加一个名为 GetStatistics 的公共静态方法。该方法不应采用参数，但应返回一个 TestStatistics 对象。向方法中添加代码以返回 statistics 成员的值。您的代码应类似于以下代码示例。

```
public class StressTestCase
{
    ...
    private static TestStatistics statistics;
    private static TestStatistics GetStatistics()
    {
        return statistics;
    }
    ...
}
```

- 4. 在 GetStatistics 方法下方，添加一个名为 ResetStatistics 的公共静态方法。该方法不应采用参数且不应返回值。向方法中添加代码以在 statistics 成员上调用 ResetCounters 方法。您的代码应类似于以下代码示例。

```
public class StressTestCase
{
    ...
    public static TestStatistics GetStatistics()
    {
        return statistics;
    }

    public static void ResetStatistics()
    {
        statistics.ResetCounters();
    }
    ...
}
```

- 5. 在任务列表中，找到“TODO - 更新 PerformStressTest 方法以处理 statisticsCase”任务，然后双击此任务。此方法位于 StressTestCase 类中。

- 6. 删除“TODO - 更新 PerformStressTest 方法以处理 statistics”注释，并在 PerformStressTest 方法中，添加代码以在测试通过或失败时在 statistics 成员上调用 IncrementTests 方法。如果测试通过，请将 true 值指定为 IncrementTests 方法的参数。如果测试失败，请将 false 值指定为 IncrementTests 方法的参数。

您的代码应类似于以下代码示例。

```
public void PerformStressTest()
{
    ...
    if (Utility.rand.Next(10) == 9)
    {
        ...
        tcr.reasonForFailure = failureReasons[Utility.rand.Next(5)];
        statistics.IncrementTests(false);
    }
    else
    {
        tcr.result = TestResult.Pass;
        statistics.IncrementTests(true);
    }
    ...
}
```

### 任务 4：在用户界面中显示统计信息

- 1. 在任务列表中，找到“TODO - 更新 UI 以显示统计信息”任务，然后双击此任务。此任务位于 MainWindow 类中，位于 doTests_Click 方法的末尾。

- 2. 在 doTests_Click 方法末尾，删除注释并添加代码以执行以下任务：
  - a. 创建一个名为 statistics 的新 TestStatistics 对象。使用调用 StressTestCase GetStatistics 方法所返回的值初始化该对象。





- b. 在 statisticsLabel1 标签中，显示消息 "测试数量: <tests>, 失败数量: <failures>"，其中 tests 是已执行的测试数量，failures 是失败的测试数量。

提示：将 Label 控件的 Content 属性设置为在该控件中显示消息。

- c. 在 statistics 对象上调用 IncrementTests 方法，并传递 true 作为参数。

- d. 在 StressTestCase 对象上调用静态 GetStatistics 方法，并将结果存储在 statistics 变量中。

- e. 在 statisticsLabel2 标签中，显示消息 "测试数量: <tests>, 失败数量: <failures>"，其中 tests 是已执行的测试数量，failures 是失败的测试数量。

注意：这演示了按值传递或返回的原则。当代码首次调用 GetStatistics 方法时，会从 StressTestCase 对象返回一个值的副本。因此，当代码调用 IncrementTests 方法时，更新是在副本值上执行，而不是在原始值上执行。当第二次调用 GetStatistics 方法时，会检索原始值的另一个副本；因此，两个标签将显示相同的值。

你的代码应类似于以下代码示例。

```
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    Statistics statistics = StressTestCase.GetStatistics();
    statisticsLabel1.Content = string.Format(
        "Number of tests: {0}, Failures: {1}",
        statistics.GetNumberOfTestsPerformed(),
        statistics.GetNumberOfFailures());
    statistics.IncrementTests(true);
    statisticsLabel2.Content = string.Format(
        "Number of tests: {0}, Failures: {1}",
        statistics.GetNumberOfTestsPerformed(),
        statistics.GetNumberOfFailures());
}
```

## 任务 5：测试解决方案

- 1. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 2. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。

- 3. 在 MainWindow 窗口中，单击“运行压力测试”，然后检查统计标签，两个标签都应显示相同的值。

- 4. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## 任务 6：检查并运行 TestStatistics 类的单元测试

- 1. 在任务列表中，找到“TODO - 检查并运行单元测试”任务，然后双击此任务。此任务位于 StressTestClass_TestStatisticsTest 文件中。

- 2. 检查 GetNumberOfFailuresTest 方法。
  - 该方法创建一个名为 target 的新 TestStatistics 对象，然后调用 IncrementTests 方法两次，将 false 作为参数传递。然后，该方法从 TestStatistics 对象检索失败数，并使用 Assert 语句验证该值是否正确。

- 3. 检查 GetNumberOfTestsPerformed 方法。
  - 该方法创建一个名为 target 的新 TestStatistics 对象，然后调用 IncrementTests 方法三次。然后，该方法从 TestStatistics 对象检索已执行的测试数，并使用 Assert 语句验证该值是否正确。

- 4. 检查 IncrementTestsTest 方法。
  - 该方法创建一个名为 target 的 TestStatistics 对象，然后在此对象上调用 IncrementTests 方法四次。然后，该方法从 target 对象检索已执行的测试数，并使用 Assert 语句验证该值是否正确。

- 5. 运行解决方案中的所有测试，然后验证所有测试是否均已成功执行：
  - a. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - b. 等待测试运行，并在“测试结果”窗口中验证所有测试是否均已通过。

## 练习 3：实现扩展方法

## 任务 1：打开 StressTesting 解决方案

- 打开 E:\Labfiles\Lab 7\Ex3\Starter 文件夹中的 StressTesting 解决方案。
  - 此解决方案包含上一练习中解决方案的副本。
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 7\Ex3\Starter 文件夹，单击 StressTesting.sln，然后单击“打开”。

## 任务 2：定义新的扩展方法

- 1. 在 StressTest 项目中，添加一个名为 Extensions 的新公共静态类，位于名为 Extensions.cs 的文件中：
  - a. 在“解决方案资源管理器”中，右键单击 StressTest 项目，指向“添加”，然后单击“类”。
  - b. 在“添加新项 - StressTest”对话框中，在“名称”框中键入 Extensions，然后单击“添加”。
  - c. 修改 Extensions 类定义。此类应为公共静态类。
- 2. 在 Extensions 类中，添加一个名为 ToBinaryString 的新公共静态扩展方法。该方法应接受一个名为 i 的 64 位整数参数，并返回一个字符串值。

提示：若要指示方法是扩展方法，请使用 this 关键字作为参数前缀。

提示：可以使用 long 作为 System.Int64 类型的别名。

你的代码应类似于以下代码示例。

```
public static class Extensions
{
    public static string ToBinaryString(this long i)
    {
    }
}
```

- 3. 在 ToBinaryString 方法中，添加代码以创建一个字符串，该字符串包含传递给 i 整数的 64 位整数值的二进制表示形式，并返回此字符串。

你的代码应类似于以下代码示例。

```
public static string ToBinaryString(this System.Int64 i)
{
    long remainder = 0;
    StringBuilder binary = new StringBuilder("");
    while (i > 0)
    {
        remainder = i % 2;
        i = i / 2;
        binary.Insert(0, remainder);
    }
    return binary.ToString();
}
```

## 任务 3：修改 TestCaseResult 结构体以包含 long 字段

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上单击“任务列表”。
  - b. 如果“任务列表”正在显示“用户任务”，在下拉列表框中单击“注释”。
- 2. 在任务列表中，找到“TODO - 修改 TestCaseResult 结构体”任务，然后双击此任务。此任务位于 TestCaseResult 结构体中。
- 3. 在 TestCaseResult 结构体中，删除注释并添加一个名为 failureData 的 long 类型公共字段。

你的代码应类似于以下代码示例。

```
public struct TestCaseResult
{
    ...
    public string reasonForFailure;
    public long failureData;
}
```

## 任务 4：修改 PerformStressTest 方法

- 1. 在任务列表中，找到“TODO - 更新 PerformStressTest 方法”任务，然后双击此任务。此任务位于 StressTestCase 类的 PerformStressTest 方法中。
- 2. 在 PerformStressTest 方法中，删除“TODO - 更新 PerformStressTest 方法”注释，然后添加代码，使用随机数更新 TestCaseResult 对象的 failureData 成员，以模拟从压力测试设备检索的数据。

提示：使用 Utility 静态类的 Rand 成员生成随机数。该方法包含一个名为 Next 的方法，该方法返回指定范围内的随机数。将 int.MaxValue 的值作为参数传递给 Next 方法，以生成 0 到该值之间的随机数。int.MaxValue 字段指定整数类型支持的最大值。

你的代码应类似于以下代码示例。

```
public void PerformStressTest()
{
    ...
    tcr.reasonForFailure = failureReasons[Utility.rand.Next(5)];
    tcr.failureData = Utility.Rand.Next(int.MaxValue);
    statistics.IncrementTests(false);
    ...
}
```

## 任务 5：显示失败数据

- 1. 在任务列表中，找到“TODO - 更新 UI 以显示二进制字符串”任务，然后双击此任务。此任务位于 MainWindow 类的 doTests_Click 方法中。
- 2. 修改 doTests_Click 方法，将 failureData 成员中包含的二进制数据追加到用户界面中显示的失败信息；在添加到 resultList.Items 集合的字符串末尾追加一个空格字符，后跟 ToBinaryString 方法调用的结果。

你的代码应类似于以下代码示例。





```csharp
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    {
        ...
        if (stc.GetStressTestResult().HasValue)
        {
            tcr = (TestCaseResult)stc.GetStressTestResult().Value;

            // Modified in Exercise 3 to use extension method.
            resultList.Items.Add(tcr.result.ToString()
                + " " + tcr.reasonForFailure
                + " " + tcr.failureData.ToBinaryString());
        }
    }
    ...
}
```

## 任务 6：测试解决方案

- 1. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 2. 运行应用程序：
  - 在“调试”菜单上，单击“启动不调试”。

- 3. 在 MainWindow 窗口中，单击“运行压力测试”，然后验证当发生错误时，二进制数据会在故障原因后显示。

- 4. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## 任务 7：检查并运行单元测试

- 1. 在任务列表中，找到“待办事项 - 检查并运行单元测试”任务，然后双击此任务。此任务位于 ExtensionsTest 类中。

- 2. 检查 ToBinaryStringTest 方法。

此方法创建一个值为 8 的 long 变量 i，然后创建一个值为 "1000" 的 string 变量 expected。接着，该方法在 long 变量 i 上调用 ToBinaryString 扩展方法，并将结果存储在名为 actual 的 string 变量中。然后，该方法使用 Assert 语句验证 expected 和 actual 值是否相同。接着，该方法将 long 变量 i 更新为 10266，并将 expected 变量更新为二进制表示形式 "10100000011010"。随后，它直接调用 ToBinaryString 方法，将 long 变量 i 作为参数传递，并将方法调用结果存储在 actual 变量中。该方法使用第二个 Assert 语句验证 expected 和 actual 值是否相同。

- 3. 运行解决方案中的所有测试，然后验证所有测试是否均已成功执行：
  - a. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - b. 等待所有测试运行完毕，并在“测试结果”窗口中，验证所有测试是否均已通过。

## 从类继承并实现接口

### 实验室 8：从类继承并实现接口

### 练习 1：定义接口

### 任务 1：打开启动项目

- 1. 以 Student 身份登录到 10266A-GEN-DEV 计算机，密码为 Pa$$w0rd。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后再次单击“Microsoft Visual Studio 2010”。

- 3. 从 E:\Labfiles\Lab 8\Snippets 文件夹导入代码片段。
  - a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
  - b. 在“代码片段管理器”对话框中，在“语言”下拉列表中，单击“Visual C#”。
  - c. 在“代码片段管理器”对话框中，单击“添加”。
  - d. 在“代码片段目录”对话框中，浏览到 E:\Labfiles\Lab 8\Snippets 文件夹，然后单击“选择文件夹”。
  - e. 在“代码片段管理器”对话框中，单击“确定”。

- 4. 打开 E:\Labfiles\Lab 8\Ex1\Starter 文件夹中的 Module8 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 8\Ex1\Starter 文件夹，单击 Module8.sln，然后单击“打开”。

- 在“解决方案资源管理器”中，双击 IMeasuringDevice.cs。

- 2. 在 MeasuringDevice 命名空间中，声明 IMeasuringDevice 接口。IMeasuringDevice 接口必须可供其他程序集中的代码访问。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public interface IMeasuringDevice
    {
    }
}
```

- 3. 向接口添加名为 MetricValue 且返回 decimal 值的方法。该方法不应采用任何参数。添加描述方法用途的注释。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public interface IMeasuringDevice
    {
        /// <summary>
        /// Converts the raw data collected by the measuring device
        /// into a metric value.
        /// </summary>
        /// <returns>The latest measurement from the device converted
        /// to metric units.</returns>
        decimal MetricValue();
    }
}
```

- 4. 向接口添加名为 ImperialValue 且返回 decimal 值的方法。该方法不应采用任何参数。添加描述方法用途的注释：
  - 将以下代码示例中的代码添加到接口中。

```
/// <summary>
/// Converts the raw data collected by the measuring device into an
/// imperial value.
/// </summary>
/// <returns>The latest measurement from the device converted to
/// imperial units.</returns>
decimal ImperialValue();
```

- 5. 向接口添加名为 StartCollecting 且无返回类型的方法。该方法不应采用任何参数。添加描述方法用途的注释：
  - 将以下代码示例中的代码添加到接口中。

```
/// <summary>
/// Starts the measuring device.
/// </summary>
void StartCollecting();
```

- 6. 向接口添加名为 StopCollecting 且无返回类型的方法。该方法不应采用任何参数。添加描述方法用途的注释：
  - 将以下代码示例中的方法添加到接口中。

```
/// <summary>
/// Stops the measuring device.
/// </summary>
void StopCollecting();
```

- 7. 向接口添加名为 GetRawData 且返回整数数组的方法。该方法不应采用任何参数。添加描述方法用途的注释：
  - 将以下代码示例中的方法添加到接口中。

```
/// <summary>
/// Enables access to the raw data from the device in whatever units
/// are native to the device.
/// </summary>
/// <returns>The raw data from the device in native format.</returns>
int[] GetRawData();
```

- 8. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

在本练习结束时，你的代码应类似于以下代码示例。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace MeasuringDevice
{
public interface IMeasuringDevice
{
    /// <summary>
    /// Converts the raw data collected by the measuring device
    /// into a metric value.
    /// </summary>
    /// <returns>The latest measurement from the device converted
    /// to metric units.</returns>
    decimal MetricValue();

    /// <summary>
    /// Converts the raw data collected by the measuring device
    /// into an imperial value.
    /// </summary>
    /// <returns>The latest measurement from the device converted
    /// to imperial units.</returns>
    decimal ImperialValue();

    /// <summary>
    /// Starts the measuring device.
    /// </summary>
    void StartCollecting();

    /// <summary>
    /// Stops the measuring device.
    /// </summary>
    void StopCollecting();

    /// <summary>
    /// Enables access to the raw data from the device in whatever
    /// units are native to the device.
    /// </summary>
    /// <returns>The raw data from the device in native
    /// format.</returns>
    int[] GetRawData();
}
}
```

### 练习 2：实现接口

### 任务 1：打开启动项目

- 打开 E:\Labfiles\Lab 8\Ex2\Starter 文件夹中的 Module 8 解决方案。此解决方案包含练习 1 中的已完成接口和练习 2 的骨架代码：



- a. 在 Visual Studio 中，在 **“文件”** 菜单上，指向 **“打开”**，然后单击 **“项目/解决方案”**。

- b. 在 **“打开项目”** 对话框中，在 **“文件名”** 框中，移动到 **E:\Labfiles\Lab 8\Ex2\Starter** 文件夹，单击 **Module8.sln**，然后单击 **“打开”**。

## 任务 2：创建 Units 枚举

Units 枚举将包含两个值：**公制** 和 **英制**。公制度量用于国际单位制 (SI)，包括千克和米等度量。英制度量最初用于大英帝国，与美国常用单位制类似。

- 1. 查看任务列表：

  - a. 如果任务列表不可见，在 **“视图”** 菜单上，单击 **“任务列表”**。

  - b. 如果任务列表显示 **“用户任务”**，在下拉列表框中单击 **“注释”**。

- 2. 在任务列表中，双击任务 **TODO: 实现 Units 枚举**。此任务位于 **UnitsEnumeration.cs** 文件中：

  - • 在任务列表中，双击 **TODO: 实现 Units 枚举**。

- 3. 删除 **UnitsEnumeration** 文件中的 **TODO** 注释，并声明名为 **Units** 的枚举。该枚举必须可从不同程序集中的代码访问。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public enum Units
    {
    }
}
```

- 4. 将值 **公制** 和 **英制** 添加到枚举中。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public enum Units
    {
        Metric, Imperial
    }
}
```

- 5. 对代码进行注释，以便使用枚举的开发人员更容易理解。

你的代码应类似于以下代码示例。

```
/// <summary>
/// Public enumeration used in measuring device classes to specify the
/// units used by the device.
/// </summary>
public enum Units
{
    Metric, Imperial
}
```

- 6. 生成解决方案并更正任何错误：

  - • 在 **“生成”** 菜单上，单击 **“生成解决方案”**。更正任何错误。

完成此任务后，你的代码应类似于以下代码示例。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace MeasuringDevice
{
    /// <summary>
    /// Public enumeration used in measuring device classes to specify
    /// the units used by the device.
    /// </summary>
    public enum Units
    {
        Metric, Imperial
    }
}
```

## 任务 3：创建 MeasureLengthDevice 类

- 1. 在任务列表中，双击任务 TODO: 实现 MeasureLengthDevice 类。此任务位于 MeasureLengthDevice.cs 文件中：

  - • 在任务列表中，双击任务 TODO: 实现 MeasureLengthDevice 类。

- 2. 删除 TODO 注释，并添加名为 MeasureLengthDevice 的公共类。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public class MeasureLengthDevice
    {
    }
}
```

- 3. 修改 MeasureLengthDevice 类声明以实现 IMeasuringDevice 接口。

你的代码应类似于以下代码示例。

```
public class MeasureLengthDevice : IMeasuringDevice
```

- 4. 使用“实现接口”向导为 IMeasuringDevice 接口中的每个方法生成方法存根：

  - • 右键单击 IMeasuringDevice，指向“实现接口”，然后单击“实现接口”。

- 5. 将 DeviceControl 命名空间引入作用域。

MeasuringDevice 项目已包含对 DeviceController 项目的引用。你正在编写代码来控制设备。但是，由于此实验室中没有实体设备，DeviceController 项目使你能够调用控制模拟设备的方法。DeviceController 项目不包含可视界面；若要控制设备，必须使用项目公开的类和方法。DeviceController 项目已提供完整代码。如果需要，可以查看代码，但无需对其进行修改：

  - • 在文件开头的现有 using 语句之后，添加以下代码示例中的语句。

```
using DeviceControl;
```

- 6. 在 MeasureLengthDevice 类中“实现接口”向导添加的方法存根之后，添加以下表格中显示的字段。

| 名称 | 类型 | 访问器 |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

DeviceType 是一个枚举，包含 LENGTH 和 MASS 值。它用于指定设备记录的度量类型。它在 DeviceController 项目中定义。

你的代码应类似于以下代码示例。

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private DeviceType measurementType;
```

- 7. 修改 measurementType 字段，使其成为常量，并将其初始化为 DeviceType.LENGTH。

修改后的代码应类似于以下代码示例。

```
private const DeviceType measurementType = DeviceType.LENGTH;
```

- 8. 找到 StartCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。向 StartCollecting 方法添加代码，使用 DeviceController 类的静态 StartDevice 方法实例化 controller 字段。将 measurementType 字段中的值作为参数传递给 StartCollecting 方法。

你的代码应类似于以下代码示例。

```
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
}
```

- 9. 在 StartCollecting 方法中，调用 GetMeasurements 方法。该方法不采用任何参数且不返回值。你将在下一步中添加 GetMeasurements 方法。你的代码应类似于以下代码示例。

```
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

- 10. 将 GetMeasurements 方法添加到类中，如以下代码示例所示。

注意：有一个名为 Mod8GetMeasurementsMethod 的代码片段可供使用，可用于添加此方法。

```
private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
    {
        int x = 0;
        Random timer = new Random();
        while (controller != null)
        {
            System.Threading.Thread.Sleep(timer.Next(1000, 5000));
            dataCaptured[x] = controller != null ?
            controller.TakeMeasurement() : dataCaptured[x];
            mostRecentMeasure = dataCaptured[x];
            x++;
            if (x == 10)
            {
                x = 0;
            }
        }
    });
}
```

  - • 若要使用 Mod8GetMeasurementsMethod 代码片段，请在 StartCollecting 方法的右大括号后立即添加一个空行，键入 Mod8GetMeasurementsMethod，然后按 TAB 键。

GetMeasurements 方法从模拟设备检索度量值。在本模块中，你将使用 GetMeasurements 方法中的代码来填充 dataCaptured 数组。此数组充当固定长度循环缓冲区，每次采集新度量值时都会覆盖最旧的值。在后续模块中，你将修改此类以响应设备在检测到新度量值时引发的事件。

- 11. 找到 StopCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加仅在 controller 对象不为 null 时运行的条件代码块。

你的代码应类似于以下代码示例。

```
public void StopCollecting()
{
    if (controller != null)
    {
    }
}
```

- 12. 在条件代码块中，添加代码以调用 controller 对象的 StopDevice 方法，然后将 controller 字段设置为 null。

你的代码应类似于以下代码示例。

```
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```

- 13. 找到 GetRawData 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以返回 dataCaptured 数组。

你的代码应类似于以下代码示例。

```
public int[] GetRawData()
{
    return dataCaptured;
}
```

- 14. 找到 MetricValue 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以检查当前单位，如果是公制，则返回



mostRecentMeasure 字段的值。如果当前单位是英制，则返回将 mostRecentMeasure 字段乘以 25.4 的结果。
你的代码应类似于以下代码示例。

```csharp
public decimal MetricValue()
{
    decimal metricMostRecentMeasure;

    if (unitsToUse == Units.Metric)
    {
        metricMostRecentMeasure =
            Convert.ToDecimal(mostRecentMeasure);
    }
    else
    {
        // Imperial measurements are in inches.
        // Multiply imperial measurement by 25.4 to convert from
        // inches to millimeters.
        // Convert from an integer value to a decimal.
        decimal decimalImperialValue =
            Convert.ToDecimal(mostRecentMeasure);
        decimal conversionFactor = 25.4M;
        metricMostRecentMeasure =
            decimalImperialValue * conversionFactor;
    }

    return metricMostRecentMeasure;
}
```

注意：此代码分步执行从英制到公制的转换过程。你可以如下所示在单个语句中执行此转换。但是，你应该考虑代码应尽可能自文档化，以便更易于维护。

```csharp
public decimal MetricValue()
{
    return (unitsToUse == Units.Metric) ?
        (decimal)mostRecentMeasure :
        (decimal)mostRecentMeasure * 25.4M;
}
```

- 15. 找到 ImperialValue 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以检查当前单位，如果是英制，则返回 mostRecentMeasure 字段的值。如果当前单位是公制，则返回将 mostRecentMeasure 字段乘以 0.03937 的结果。

你的代码应类似于以下代码示例。

```csharp
public decimal ImperialValue()
{
    decimal imperialMostRecentMeasure;
    if (unitsToUse == Units.Imperial)
        imperialMostRecentMeasure =
            Convert.ToDecimal(mostRecentMeasure);
    else
    {
        // Metric measurements are in millimeters.
        // Multiply metric measurement by 0.03937 to convert from
        // millimeters to inches.
        // Convert from an integer value to a decimal.
        decimal decimalMetricValue =
            Convert.ToDecimal(mostRecentMeasure);
        decimal conversionFactor = 0.03937M;
        imperialMostRecentMeasure =
            decimalMetricValue * conversionFactor;
    }
    return imperialMostRecentMeasure;
}
```

- 16. 向类中添加一个接受 Units 参数的构造函数，并将 unitsToUse 字段设置为此参数指定的值。

你的代码应类似于以下代码示例。

```csharp
public class MeasureLengthDevice : IMeasuringDevice
{
    public MeasureLengthDevice(Units deviceUnits)
    {
        unitsToUse = deviceUnits;
    }
    ...
}
```

- 17. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

在此任务结束时，你的代码应类似于以下代码示例。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using DeviceControl;
namespace MeasuringDevice
{
    public class MeasureLengthDevice : IMeasuringDevice
    {
        public MeasureLengthDevice(Units deviceUnits)
        {
            unitsToUse = deviceUnits;
        }

        public decimal MetricValue()
        {
            decimal metricMostRecentMeasure;

            if (unitsToUse == Units.Metric)
            {
                metricMostRecentMeasure =
                    Convert.ToDecimal(mostRecentMeasure);
            }
            else
            {
                // Imperial measurements are in inches.
                // Multiply imperial measurement by 25.4 to convert
                // from inches to millimeters.
                // Convert from an integer value to a decimal.
                decimal decimalImperialValue;
                decimal conversionFactor = 25.4M;
                metricMostRecentMeasure =
                    decimalImperialValue * conversionFactor;
            }

            return metricMostRecentMeasure;
        }

        public decimal ImperialValue()
        {
            decimal imperialMostRecentMeasure;

            if (unitsToUse == Units.Imperial)
            {
                imperialMostRecentMeasure =
                    Convert.ToDecimal(mostRecentMeasure);
            }
            else
            {
                // Metric measurements are in millimeters.
                // Multiply metric measurement by 0.03937 to convert
                // from millimeters to inches.
                // Convert from an integer value to a decimal.
                decimal decimalMetricValue =
                    Convert.ToDecimal(mostRecentMeasure);
                decimal conversionFactor = 0.03937M;
                imperialMostRecentMeasure =
                    decimalMetricValue * conversionFactor;
            }
            return imperialMostRecentMeasure;
        }

        public void StartCollecting()
        {
            controller =
                DeviceController.StartDevice(measurementType);
            GetMeasurements();
        }

        private void GetMeasurements()
        {
            dataCaptured = new int[10];
            System.Threading.ThreadPool.QueueUserWorkItem(dummy =>
            {
                int x = 0;
                Random timer = new Random();
                while (controller != null)
                {
                    System.Threading.Thread.Sleep(
                        timer.Next(1000, 5000));
                    dataCaptured[x] = controller != null ?
                        controller.TakeMeasurement() :
                        dataCaptured[x];
                    mostRecentMeasure = dataCaptured[x];
                    x++;
                    if (x == 10)
                    {
                        x = 0;
                    }
                }
            });
        }

        public void StopCollecting()
        {
            if (controller != null)
            {
                controller.StopDevice();
                controller = null;
            }
        }

        public int[] GetRawData()
        {
            return dataCaptured;
        }

        private Units unitsToUse;
        private int[] dataCaptured;
        private int mostRecentMeasure;
        private DeviceController controller;
        private const DeviceType measurementType = DeviceType.LENGTH;
    }
}
```

## 任务 4：更新测试 harness

本实验的测试 harness 应用程序是一个简单的 Windows® Presentation Foundation (WPF) 应用程序，旨在测试你刚刚开发的 MeasureLengthDevice 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类抛出的任何异常。

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 通过在任务列表中单击第一个 TODO: Add code to instantiate the device field 项来打开 MainWindow.xaml.cs 文件。此任务位于 WPF 窗口的 createInstance_Click 方法中，当用户单击“创建实例”按钮时运行：
  - 在任务列表中，双击第一个 TODO: Add code to instantiate the device field 项。

- 3. 在 createInstance_Click 方法中，将两个 TODO 注释替换为代码，以实例化名为 device 的字段并将其设置为 MeasureLengthDevice 类的实例。你必须使用 Units 枚举的适当成员作为 MeasureLengthDevice 构造函数的参数。

你的代码应类似于以下代码示例。

```csharp
private void createInstance_Click(object sender, RoutedEventArgs e)
{
    if((bool)metricChoice.IsChecked)
    {
        device = new MeasureLengthDevice(Units.Metric);
    }
    else
    {
        device = new MeasureLengthDevice(Units.Imperial);
    }
}
```

- 4. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 5：使用测试 harness 测试 MeasureLengthDevice 类

- 1. 将 Exercise2TestHarness 项目设置为默认启动项目：
  - 在“解决方案资源管理器”中，右键单击 Exercise2TestHarness 项目，然后单击“设置为启动项目”。

- 2. 启动 Exercise2TestHarness 应用程序：
  - 在“调试”菜单上，单击“启动不调试”。

- 3. 选择“英制”，然后单击“创建 MeasureLengthDevice 实例”。此按钮运行你添加的用于实例化使用英制测量的 device 字段的代码。

- 4. 单击“开始收集”。此按钮运行 IMeasuringDevice 接口定义的 device 对象的 StartCollecting 方法。

- 5. 等待 10 秒，以确保模拟设备已生成一些值，然后再执行以下步骤。

- 6. 单击“获取原始数据”。你应该在窗口下半部分的列表框中看到最多 10 个值。这是设备模拟器生成的数据。它由 MeasureLengthDevice 类中的 GetMeasurements 方法存储在 dataCaptured 数组中。dataCaptured 数组充当固定长度循环缓冲区。最初，它包含零值，但随着设备



emulator reports measurements, they are added to this array. When the array is full, it wraps around and starts overwriting data, beginning with the oldest measurement.

- 7. 单击“获取公制值”和“获取英制值”。您应该能看到最近生成的测量值的公制值和英制值。请注意，自您单击“获取原始数据”按钮以来，可能已进行了新的测量。

- 8. 单击“获取原始数据”，然后验证上一步显示的英制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）

- 9. 单击“停止收集”。

- 10. 选择“公制”，然后单击“创建 MeasureLengthDevice 实例”。此操作将创建使用公制测量的设备模拟器的新实例。

- 11. 单击“开始收集”。此按钮启动新的设备对象。

- 12. 等待 10 秒。

- 13. 单击“获取公制值”和“获取英制值”以显示设备进行的最新测量的公制值和英制值。

- 14. 单击“获取原始数据”，然后验证上一步显示的公制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）

- 15. 单击“停止收集”。

- 16. 关闭“练习 2 测试 harness”窗口。

## 练习 3：创建抽象类

### 任务 1：打开启动项目

- • 打开 E:\Labfiles\Lab 8\Ex3\Starter 文件夹中的 Module8 解决方案。此解决方案包含练习 2 中的已完成接口和练习 3 的骨架代码：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

- b. 在“打开项目”对话框中，在“文件名”框中，移至 E:\LabFiles\Lab 8\Ex3\Starter 文件夹，单击 Module8.sln，然后单击“打开”。

### 任务 2：创建 MeasureMassDevice 类

- 1. 查看任务列表：

  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

  - b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 打开 MeasureMassDevice.cs 文件：

  在“解决方案资源管理器”中，双击 MeasureMassDevice.cs。

- 3. 使用名为 MeasureMassDevice 的公共类替换 TODO 注释。您的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public class MeasureMassDevice
    {
    }
}
```

- 4. 修改 MeasureMassDevice 类声明以实现 IMeasuringDevice 接口。您的代码应类似于以下代码示例。

```
public class MeasureMassDevice : IMeasuringDevice
{
}
```

- 5. 使用“实现接口向导”为 IMeasuringDevice 接口中的每个方法生成方法存根：

  右键单击 IMeasuringDevice，指向“实现接口”，然后单击“实现接口”。

- 6. 将 DeviceControl 命名空间引入作用域：

  在文件开头，在现有 using 语句之后，添加以下代码示例中的语句。

```
using DeviceControl;
```

The MeasuringDevice project already contains a reference to the DeviceController project. This project implements the DeviceController type, which provides access to the measuring device emulator.

- 7. 在 Visual Studio 添加的方法存根之后，添加以下表中显示的字段。

| 名称 | 类型 | 访问器 |
| :--- | :--- | :--- |
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

Your code should resemble the following code example.

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private DeviceType measurementType;
```

- 8. 修改 measurementType 字段，使其成为常量，并将其初始化为 DeviceType.MASS。

Your modified code should resemble the following code example.

```
private const DeviceType measurementType = DeviceType.MASS;
```

- 9. 找到 StartCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码，使用 DeviceController 类的静态 StartDevice 方法实例化 controller 字段。将 measurementType 字段作为参数传递给 StartDevice 方法。

Your code should resemble the following code example.

```
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
}
```

- 10. 添加代码以调用 GetMeasurements 方法。该方法不采用参数且不返回值。您将在下一步中添加 GetMeasurements 方法。您的代码应类似于以下代码示例。

```
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

- 11. 将 GetMeasurements 方法添加到类中，如以下代码示例所示。

Note: A code snippet is available, called **Mod8GetMeasurementsMethod**, that you can use to add this method.

```
private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
    {
        int x = 0;
        Random timer = new Random();
        while (controller != null)
        {
            System.Threading.Thread.Sleep(timer.Next(1000, 5000));
            dataCaptured[x] = controller != null ?
                controller.TakeMeasurement() : dataCaptured[x];
            mostRecentMeasure = dataCaptured[x];
            if (x == 10)
            {
                x = 0;
            }
        } });
}
```

- 若要使用 Mod8GetMeasurementsMethod 代码片段，请在 StartCollecting 方法的右大括号后立即添加一个空行，键入 Mod8GetMeasurementsMethod，然后按 TAB 键。

This is the same method that you defined for the MeasureLengthDevice class.

- 12. 找到 StopCollecting 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加仅在 controller 对象不为 null 时运行的条件代码块。

Your code should resemble the following code example.

```
public void StopCollecting()
{
    if (controller != null)
    {
    }
}
```

- 13. 在条件代码块中，添加代码以调用 controller 对象的 StopDevice 方法，然后将 controller 字段设置为 null。

Your code should resemble the following code example.

```
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```

- 14. 找到 GetRawData 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以返回 dataCaptured 数组。

Your code should resemble the following code example.

```
public int[] GetRawData()
{
    return dataCaptured;
}
```

- 15. 找到 MetricValue 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 NotImplementedException 异常）。添加代码以检查当前单位，如果是公制，则返回 **mostRecentMeasure** 字段的值。如果当前单位是英制，则返回将 **mostRecentMeasure** 字段乘以 0.4536 的结果。

Your code should resemble the following code example.

```
public decimal MetricValue()
{
    decimal metricMostRecentMeasure;
    if (unitsToUse == Units.Metric)
    {
        metricMostRecentMeasure =
            Convert.ToDecimal(mostRecentMeasure);
    }
    else
    {
        // Imperial measurements are in pounds.
        // Multiply imperial measurement by 0.4536 to convert from
        // pounds to kilograms.
        // Convert from an integer value to a decimal.
        decimal imperialValue =
            Convert.ToDecimal(mostRecentMeasure);
        decimal conversionFactor = 0.4536M;
        metricMostRecentMeasure =
            imperialValue * conversionFactor;
    }
    return metricMostRecentMeasure;
}
```

- 16. 找到 **ImperialValue** 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会引发 **NotImplementedException** 异常）。添加代码以检查当前单位，如果是英制，则返回 **mostRecentMeasure** 字段的值。如果当前单位是公制，则返回将 **mostRecentMeasure** 字段乘以 2.2046 的结果。

Your code should resemble the following code example.

```
public decimal ImperialValue()
{
    decimal imperialMostRecentMeasure;
    if (unitsToUse == Units.Imperial)
    {
        imperialMostRecentMeasure =
            Convert.ToDecimal(mostRecentMeasure);
```


}
else
{
    // Metric measurements are in kilograms.
    // Multiply metric measurement by 2.2046 to convert from
    // kilograms to pounds.
    // Convert from an integer value to a decimal.
    decimal decimalMetricValue =
        Convert.ToDecimal(mostRecentMeasure);
    decimal conversionFactor = 2.2046M;
    imperialMostRecentMeasure = conversionFactor *
        decimalMetricValue;
}
return imperialMostRecentMeasure;
}

17. 向类中添加一个接受 Units 参数的构造函数，并将 unitsToUse 字段设置为此参数指定的值。
你的代码应类似于以下代码示例。

```
public class MeasureMassDevice : IMeasuringDevice
{
    public MeasureMassDevice(Units deviceUnits)
    {
        unitsToUse = deviceUnits;
    }
    ...
}
```

18. 生成解决方案并更正任何错误：

- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

完成此任务后，你的代码应类似于以下代码示例。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

using DeviceControl;

namespace MeasuringDevice
{
    public class MeasureMassDevice : IMeasuringDevice
    {
        public MeasureMassDevice(Units deviceUnits)
        {
            unitsToUse = deviceUnits;
        }

        public decimal MetricValue()
        {
            decimal metricMostRecentMeasure;
            if (unitsToUse == Units.Metric)
                metricMostRecentMeasure =
                    Convert.ToDecimal(mostRecentMeasure);
            else
            {
                // Imperial measurements are in pounds.
                // Multiply imperial measurement by 0.4536 to convert
                // from pounds to kilograms.
                // Convert from an integer value to a decimal.
                decimal decimalImperialValue =
                    Convert.ToDecimal(mostRecentMeasure);
                decimal conversionFactor = 0.4536M;
                metricMostRecentMeasure =
                    decimalImperialValue * conversionFactor;
            }

            return metricMostRecentMeasure;
        }

        public decimal ImperialValue()
        {
            decimal imperialMostRecentMeasure;
            if (unitsToUse == Units.Imperial)
                imperialMostRecentMeasure =
                    Convert.ToDecimal(mostRecentMeasure);
            else
            {
                // Metric measurements are in kilograms.
                // Multiply metric measurement by 2.2046 to convert
                // from kilograms to pounds.
                // Convert from an integer value to a decimal.
                decimal decimalMetricValue =
                    Convert.ToDecimal(mostRecentMeasure);
                decimal conversionFactor = 2.2046M;
                imperialMostRecentMeasure =
                    decimalMetricValue * conversionFactor;
            }

            return imperialMostRecentMeasure;
        }

        public void StartCollecting()
        {
            controller =
                DeviceController.StartDevice(measurementType);
            GetMeasurements();
        }

        public void StopCollecting()
        {
            if (controller != null)
            {
                controller.StopDevice();
                controller = null;
            }
        }

        public int[] GetRawData()
        {
            return dataCaptured;
        }

        private void GetMeasurements()
        {
            dataCaptured = new int[10];
            System.Threading.ThreadPool.QueueUserWorkItem(dummy =>
            {
                int x = 0;
                Random timer = new Random();
                while (controller != null)
                {
                    System.Threading.Thread.Sleep(
                        timer.Next(1000, 5000));
                    dataCaptured[x] = controller != null ?
                        controller.TakeMeasurement() :
                        dataCaptured[x];
                    mostRecentMeasure = dataCaptured[x];
                    x++;
                    if (x == 10)
                    {
                        x = 0;
                    }
                }
            });
        }

        private Units unitsToUse;
        private int[] dataCaptured;
        private int mostRecentMeasure;
        private DeviceController controller;
        private const DeviceType measurementType = DeviceType.MASS;
    }
}
```

## 任务 3：更新测试 harness

本实验室中的测试 harness 应用程序是你在练习 2 中使用的 WPF 应用程序的修改版本。它旨在测试 MeasureLengthDevice 和 MeasureMassDevice 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类抛出的任何异常。

- 1. 审阅任务列表：

- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

- b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 使用任务列表中的第一个 TODO: 使用新的 MeasureMassDevice 类实例化设备字段项打开 MainWindow.xaml.cs 文件：

- • 在任务列表中，双击第一个“TODO: 使用新的 MeasureMassDevice 类实例化设备字段”项。

- 3. 在 createInstance_Click 方法中，将两个 TODO 注释替换为将设备字段实例化为 MeasureMassDevice 类实例的代码。你必须使用 Units 枚举的适当成员作为 MeasureMassDevice 构造函数的参数。

你的代码应类似于以下代码示例。

```
case "Mass Device":
    if ((bool)metricChoice.IsChecked)
    {
        device = new MeasureMassDevice(Units.Metric);
    }
    else
    {
        device = new MeasureMassDevice(Units.Imperial);
    }
    break;
```

- 4. 生成解决方案并更正任何错误：

-   * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：使用测试 harness 测试 MeasureMassDevice 类

- 1. 将 Exercise3TestHarness 项目设置为默认启动项目：

-   * 在“解决方案资源管理器”中，右键单击 Exercise3TestHarness 项目，然后单击“设置为启动项目”。

- 2. 启动 Exercise3TestHarness 应用程序：

-   * 在“调试”菜单上，单击“启动不调试”

- 3. 选择“英制”，选择“质量设备”，然后单击“创建实例”。此按钮运行你添加的用于实例化使用英制度量的设备字段的代码。

- 4. 单击“开始收集”。此按钮运行 MeasureMassDevice 对象的 StartCollecting 方法。

- 5. 等待 10 秒，以确保模拟设备已生成一些值，然后再执行以下步骤。

- 6. 单击“获取公制值”和“获取英制值”。你应看到最近生成的测量值的公制值和英制值。

- 7. 单击“获取原始数据”，然后验证上一步显示的英制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）

- 8. 单击“停止收集”。

- 9. 选择“公制”，然后单击“创建实例”。此操作创建使用公制度量的设备模拟器的新实例。

- 10. 单击“开始收集”。此按钮启动新的设备对象。

- 11. 等待 10 秒。

- 12. 单击“获取公制值”和“获取英制值”以显示设备获取的最新测量值的公制值和英制值。

- 13. 单击“获取原始数据”，然后验证上一步显示的公制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）

- 14. 单击“停止收集”。

- 15. 关闭“练习 3 测试 harness”窗口。

## 任务 5：创建 MeasureDataDevice 抽象类

你已开发两个类，MeasureLengthDevice 和 MeasureMassDevice。这些类的许多功能是共用的。这种代码重复是不必要的，并且存在引入错误的风险。为了减少所需代码和引入错误的风险，你将创建一个包含共用功能的抽象类。

- 1. 打开 MeasureDataDevice.cs 文件：

-   • 在“解决方案资源管理器”中，双击 MeasureDataDevice.cs。

- 2. 删除 TODO 注释并添加名为 MeasureDataDevice 的抽象类。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public abstract class MeasureDataDevice
    {
    }
}
```

- 3. 修改 MeasureDataDevice 类声明以实现 IMeasuringDevice 接口。

你的代码应类似于以下代码示例。

```
public abstract class MeasureDataDevice : IMeasuringDevice
```

- 4. 将 DeviceControl 命名空间引入作用域：

-   • 在文件开头，在现有 using 语句之后，添加以下代码示例中的语句。




```
using DeviceControl;
```

- 5. 在 MeasureDataDevice 类中，添加一个名为 MetricValue 的公共抽象方法。该方法应返回一个十进制值，但不接受任何参数。

MetricValue 方法的实现特定于正在控制的设备类型，因此必须在子类中实现此功能。将 MetricValue 方法声明为抽象方法可强制子类实现此方法。

> 提示：查看 MeasureLengthDevice 和 MeasureMassDevice 类中 MetricValue 方法的代码。你会发现它们非常相似，只在所使用的转换因子上有所不同，你可以将逻辑提取到抽象 MeasureDataDevice 类中的一个方法。但是，为了此练习，请假设这些方法完全不同。同样的说明也适用于你将在下一步中定义的 ImperialValue 方法。

你的代码应类似于以下代码示例。

```
public abstract class MeasureDataDevice : IMeasuringDevice
{
    public abstract decimal MetricValue();
}
```

- 6. 在 MeasureDataDevice 类中，添加一个带有十进制返回类型的名为 ImperialValue 的公共抽象方法。

与 MetricValue 方法一样，ImperialValue 方法的实现特定于正在控制的设备类型，因此必须在子类中实现此功能。

你的代码应类似于以下代码示例。

```
public abstract class MeasureDataDevice : IMeasuringDevice
{
    public abstract decimal MetricValue();
    public abstract decimal ImperialValue();
}
```

- 7. 在 MeasureLengthDevice.cs 文件中，查找并复制 StartCollecting 方法的代码，然后将此方法添加到 MeasureDataDevice 类中：

  - a. 在“解决方案资源管理器”中，双击 **MeasureLengthDevice.cs**。

  - b. 在 MeasureLengthDevice.cs 文件中，找到并突出显示以下代码示例中的代码，然后按 CTRL+C。

```
/// <summary>
/// Starts the measuring device.
/// </summary>
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

  - c. 返回到 MeasureDataDevice.cs 文件。

  - d. 在 MeasureDataDevice 类中，在以下代码示例的声明后添加两个空行。

```
public abstract decimal ImperialValue();
```

  - e. 按 CTRL+V。

Visual Studio 将警告你，controller 变量、measurementType 枚举和 GetMeasurements 方法未定义。你将在本任务的后续步骤中将这些项添加到 MeasureDataDevice 类。

- 8. 将 StopCollecting 方法从 MeasureLengthDevice.cs 文件复制到 MeasureDataDevice 类：

  - a. 在“解决方案资源管理器”中，双击 MeasureLengthDevice.cs。

  - b. 在 MeasureLengthDevice.cs 文件中，找到并突出显示以下代码示例中的代码，然后按 CTRL+C。

```
/// <summary>
/// Stops the measuring device.
/// </summary>
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```

  - c. 返回到 MeasureDataDevice.cs 文件。

  - d. 在 MeasureDataDevice 类中，在 StartCollecting 方法后添加两个空行。

  - e. 按 CTRL+V。

Visual Studio 将警告你，controller 变量未定义。

- 9. 将 GetRawData 方法从 MeasureLengthDevice.cs 文件复制到 MeasureDataDevice 类：

  - a. 在“解决方案资源管理器”中，双击 MeasureLengthDevice.cs。

  - b. 在 MeasureLengthDevice.cs 文件中，找到并突出显示以下代码示例中的代码，然后按 CTRL+C。

```
/// <summary>
// Enables access to the raw data from the device in whatever units
// are native to the device.
/// </summary>
/// <returns>The raw data from the device in native format.</returns>
public int[] GetRawData()
{
    return dataCaptured;
}
```

  - c. 返回到 MeasureDataDevice.cs 文件。

  - d. 在 MeasureDataDevice 类中，在 StopCollecting 方法后添加两个空行。

  - e. 按 CTRL+V。

Visual Studio 将警告你，dataCaptured 变量未定义。

- 10. 将 GetMeasurements 方法从 MeasureLengthDevice.cs 文件复制到 MeasureDataDevice 类：

  - a. 在“解决方案资源管理器”中，双击 MeasureLengthDevice.cs。

  - b. 在 MeasureLengthDevice.cs 文件中，找到并突出显示以下代码示例中的代码，然后按 CTRL+C。

```
private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
    {
int x = 0;
Random timer = new Random();
while (controller != null)
{
    System.Threading.Thread.Sleep(
        timer.Next(1000, 5000));
    dataCaptured[x] = controller != null ?
        controller.TakeMeasurement()
        : dataCaptured[x];
    mostRecentMeasure = dataCaptured[x];
    x++;
    if (x == 10)
    {
        x = 0;
    }
}};
}
```

  - c. 返回到 MeasureDataDevice.cs 文件。

  - d. 在 **MeasureDataDevice** 类中，在 **GetRawData** 方法后添加两个空行。

  - e. 按 CTRL+V。

Visual Studio 将警告你，dataCaptured、controller 和 mostRecentMeasure 变量未定义。

- 11. 将以下表格中的五个字段从 MeasureLengthDevice.cs 文件复制到 **MeasureDataDevice** 类。

| 名称 | 类型 | 访问器 |
| :--- | :--- | :--- |
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

  - a. 在“解决方案资源管理器”中，双击 **MeasureLengthDevice.cs**。

  - b. 在 MeasureLengthDevice.cs 文件中，找到并突出显示以下代码示例中的代码，然后按 CTRL+C。

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private const DeviceType measurementType = DeviceType.LENGTH;
```

  - c. 返回到 MeasureDataDevice.cs 文件。

  - d. 在 MeasureDataDevice 类中，在 GetMeasurements 方法后添加两个空行。

  - e. 按 CTRL+V。

StartCollecting、StopCollecting、GetRawData 和 GetMeasurements 方法中的警告应消失。

- 12. 在 MeasureDataDevice 类中，修改你在上一步中添加的五个字段，以使其对继承自抽象类的类可见：

  - • 将每个访问器从 **private** 更改为 **protected**。你的代码应类似于以下代码示例。

```
protected Units unitsToUse;
protected int[] dataCaptured;
protected int mostRecentMeasure;
protected DeviceController controller;
protected const DeviceType measurementType = DeviceType.LENGTH;
```

- 13. 修改 measurementType 字段的声明，使其不再是常量，并且在声明时不进行实例化：

  - • 修改前一代码示例中的最后一行代码，使其类似于以下代码示例。

```
protected DeviceType measurementType;
```

- 14. 生成解决方案并更正任何错误：

  - • 在 **“生成”** 菜单上，单击 **“生成解决方案”**。更正任何错误。

## 任务 6：修改 MeasureLengthDevice 和 MeasureMassDevice 类以继承自 MeasureDataDevice 抽象类

在本任务中，你将通过修改 MeasureLengthDevice 和 MeasureMassDevice 类以继承自你在上一任务中创建的 MeasureDataDevice 抽象类，来删除这两个类中的重复代码。

- 1. 在 MeasureLengthDevice.cs 文件中，修改 MeasureLengthDevice 类的声明，使其除了实现 IMeasuringDevice 接口外，还继承自 MeasureDataDevice 类：

  - • 在 MeasureLengthDevice.cs 文件中，更改类声明，如以下代码示例所示。

```
public class MeasureLengthDevice : MeasureDataDevice, IMeasuringDevice
```

- 2. 从 MeasureLengthDevice 类中删除 StartCollecting 方法：

  - • 删除以下代码示例中的代码。

```
/// <summary>
/// Starts the measuring device.
/// </summary>
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

- 3. 从 MeasureLengthDevice 类中删除 StopCollecting 方法：

  - • 删除以下代码示例中的代码。

```
/// <summary>
/// Stops the measuring device.
/// </summary>
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```

- 4. 从 MeasureLengthDevice 类中删除 GetRawData 方法：



- 删除以下代码示例中的代码。

```
/// <summary>
/// Enables access to the raw data from the device in whatever units
/// are native to the device.
/// </summary>
/// <returns>The raw data from the device in native format.</returns>
public int[] GetRawData()
{
    return dataCaptured;
}
```

- 5. 从 MeasureLengthDevice 类中删除 GetMeasurements 方法：
- 删除以下代码示例中的代码。

```
private void GetMeasurements()
{
    dataCaptured = new int[10];

    System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
    {
        int x = 0;
        Random timer = new Random();

        while (controller != null)
        {
            System.Threading.Thread.Sleep(
                timer.Next(1000, 5000));
            dataCaptured[x] = controller != null?
                controller.TakeMeasurement() :
                dataCaptured[x];
            mostRecentMeasurement = dataCaptured[x];
            x++;

            if (x == 10)
            {
                x = 0;
            }
        }
    });
}
```

- 6. 从 MeasureLengthDevice 类中删除以下表格中的字段。

| 名称 | 类型 | 访问器 |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

- 删除以下代码示例中的声明。

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private const DeviceType measurementType = DeviceType.LENGTH;
```

- 7. 修改构造函数以将 measurementType 字段设置为 DeviceType.LENGTH：
- 修改代码使其类似于以下代码示例。

```
public MeasureLengthDevice(Units deviceUnits)
{
    unitsToUse = deviceUnits;
    measurementType = DeviceType.LENGTH;
}
```

- 8. 修改 MetricValue 方法签名以指示它重写基类中的抽象方法：
- 修改代码使其类似于以下代码示例。

```
public override decimal MetricValue()
{
    ...
}
```

- 9. 修改 ImperialValue 方法签名以指示它重写基类中的抽象方法：
- 修改代码使其类似于以下代码示例。

```
public override decimal ImperialValue()
{
    ...
}
```

- 10. 在 MeasureMassDevice.cs 文件中，修改 MeasureMassDevice 类的声明，使其继承自 MeasureDataDevice 类：
- 在 MeasureMassDevice.cs 选项卡上，按以下代码示例所示更改类声明。

```
public class MeasureMassDevice : MeasureDataDevice, IMeasuringDevice
```

- 11. 从 MeasureMassDevice 类中删除 StartCollecting 方法：
- 删除以下代码示例中的代码。

```
public void StartCollecting()
{
    controller = DeviceController.StartDevice(measurementType);
    GetMeasurements();
}
```

- 12. 从 MeasureMassDevice 类中删除 StopCollecting 方法：
- 删除以下代码示例中的代码。

```
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }
}
```

- 13. 从 MeasureMassDevice 类中删除 GetRawData 方法：
- 删除以下代码示例中的代码。

```
public int[] GetRawData()
{
    return dataCaptured;
}
```

- 14. 从 MeasureMassDevice 类中删除 GetMeasurements 方法：
- 删除以下代码示例中的代码。

```
private void GetMeasurements()
{
    dataCaptured = new int[10];
    System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
    {
        int x = 0;
        Random timer = new Random();
        while (controller != null)
        {
            System.Threading.Thread.Sleep(
                timer.Next(1000, 5000));
            dataCaptured[x] = controller != null?
                controller.TakeMeasurement()
                : dataCaptured[x];
            mostRecentMeasure = dataCaptured[x];
            x++;
            if (x == 10)
            {
                x = 0;
            }
        }
    });
}
```

- 15. 从 MeasureMassDevice 类中删除以下表格中的字段。

| 名称 | 类型 | 访问器 |
|---|---|---|
| unitsToUse | Units | private |
| dataCaptured | int[] | private |
| mostRecentMeasure | int | private |
| controller | DeviceController | private |
| measurementType | DeviceType | private |

- 删除以下代码示例中的代码。

```
private Units unitsToUse;
private int[] dataCaptured;
private int mostRecentMeasure;
private DeviceController controller;
private const DeviceType measurementType = DeviceType.MASS;
```

- 16. 修改构造函数以将 measurementType 字段设置为 DeviceType.MASS：
- 修改代码使其类似于以下代码示例。

```
public MeasureMassDevice(Units deviceUnits)
{
    unitsToUse = deviceUnits;
    measurementType = DeviceType.MASS;
}
```

- 17. 修改 MetricValue 方法签名以指示它重写基类中的抽象方法：
- 修改代码使其类似于以下代码示例。

```
public override decimal MetricValue()
{
    ...
}
```

- 18. 修改 ImperialValue 方法签名以指示它重写基类中的抽象方法：
- 修改代码使其类似于以下代码示例。

```
public override decimal ImperialValue()
{
    ...
}
```

- 19. 生成解决方案并更正任何错误：
- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 7：使用测试 harness 测试类

在此任务中，您将检查 MeasureLengthDevice 和 MeasureMassDevice 类是否仍按预期工作。

- 1. 启动 Exercise3TestHarness 应用程序：
  - 在“调试”菜单上，单击“开始不调试”。
- 2. 选择“英制”，选择“质量设备”，然后单击“创建实例”。
- 3. 单击“开始采集”。
- 4. 等待 10 秒，以确保模拟设备已生成一些值，然后再执行以下步骤。
- 5. 单击“获取公制值”和“获取英制值”，以显示设备最近一次测量的公制值和英制值。
- 6. 单击“获取原始数据”，然后验证上一步显示的英制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）
- 7. 单击“停止采集”。
- 8. 选择“公制”，选择“长度设备”，然后单击“创建实例”。
- 9. 单击“开始采集”。此按钮启动新的设备对象。
- 10. 等待 10 秒。
- 11. 单击“获取公制值”和“获取英制值”，以显示设备最近一次测量的公制值和英制值。
- 12. 单击“获取原始数据”，然后验证上一步显示的公制值是否列在原始数据值中。（该值可以出现在列表中的任何位置。）
- 13. 单击“停止采集”。
- 14. 关闭“练习 3 测试 harness”窗口。
- 15. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 管理对象生存期和控制资源

### 实验室 9：管理对象生存期和控制资源

### 练习 1：实现 IDisposable 接口

### 任务 1：打开启动项目

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。
- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后再次单击“Microsoft Visual Studio 2010”。
- 3. 从 E:\Labfiles\Lab 9\Snippets 文件夹导入代码片段：
  - a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
  - b. 在“代码片段管理器”对话框中，单击“添加”。
  - c. 在“代码片段目录”对话框中，移到 E:\Labfiles\Lab 9\Snippets 文件夹，然后单击“选择文件夹”。
  - d. 在“代码片段管理器”对话框中，单击“确定”。
- 4. 打开 E:\Labfiles\Lab 9\Ex1\Starter 文件夹中的 Module9 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框的“文件名”框中，移到 E:\Labfiles\Lab 9\Ex1\Starter 文件夹，单击 Module9.sln，然后单击“打开”。

### 任务 2：创建 ILoggingMeasuringDevice 接口

在此任务中，您将开发 ILoggingMeasuringDevice 接口。您将开发此新接口，它继承自现有的 IMeasuringDevice 接口，而不是编辑现有接口，以确保与现有代码的兼容性。





- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”正在显示“用户任务”，在下拉框中单击“注释”。

- 2. 打开 ILoggingMeasuringDevice.cs 文件：
  - 在“解决方案资源管理器”中，双击 ILoggingMeasuringDevice.cs。

- 3. 删除 TODO 注释，并声明名为 ILoggingMeasuringDevice 的接口。该接口必须可从不同程序集中的代码访问。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public interface ILoggingMeasuringDevice
    {
    }
}
```

- 4. 修改接口以继承自 IMeasuringDevice 接口。

你的代码应类似于以下代码示例。

```
public interface ILoggingMeasuringDevice : IMeasuringDevice
```

- 5. 向接口添加名为 GetLoggingFile 且返回字符串值的方法。该方法不应接受任何参数。此方法的用途是返回设备使用的日志文件的文件名。添加一个 XML 注释来概括方法的用途。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public interface ILoggingMeasuringDevice : IMeasuringDevice
    {
        /// <summary>
        /// Returns the file name of the logging file for the device.
        /// </summary>
        /// <returns>The file name for the logging file.</returns>
        string GetLoggingFile();
    }
}
```

- 6. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 3：修改 MeasureDataDevice 类以实现 ILoggingMeasuringDevice 接口

在本任务中，你将修改现有的 MeasureDataDevice 类以实现 ILoggingMeasuringDevice 接口。你将添加代码以启用日志记录，并修改现有方法以使用日志记录功能。

- 1. 打开 MeasureDataDevice.cs 文件：
  - 在“解决方案资源管理器”中，双击 MeasureDataDevice.cs。

- 2. 删除 MeasureDataDevice 类上方的注释 TODO: 将此类修改为实现 ILoggingMeasuringDevice 接口，而不是 IMeasuringDevice 接口。将 MeasureDataDevice 类修改为实现 ILoggingMeasuringDevice 接口，而不是 IMeasuringDevice 接口。
  你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    // TODO: Modify this class to implement the IDisposable interface.
    public abstract class MeasureDataDevice : ILoggingMeasuringDevice
    {
        ...
    }
}
```

- 3. 在任务列表中，找到注释 TODO: 添加支持日志记录所需的字段。双击此项以转到 MeasureDataDevice.cs 文件中的相关行。

- 4. 删除 TODO 注释，并添加名为 loggingFileName 的字符串字段。该字段必须可从继承自此类的类访问。此字段将存储日志文件的文件名和路径。
  你的代码应类似于以下代码示例。

```
...
protected DeviceType measurementType;
protected string loggingFileName;
// TODO: Add methods to implement the ILoggingMeasuringDevice
interface.
...
```

- 5. 添加名为 loggingFileWriter 的 TextWriter 字段。该字段应仅可从此类中的代码访问。你将使用此对象写入文件。你的代码应类似于以下代码示例。

```
...
protected string loggingFileName;
private TextWriter loggingFileWriter;
// TODO: Add methods to implement the ILoggingMeasuringDevice
interface.
...
```

- 6. 在任务列表中，找到注释 TODO: 添加方法以实现 ILoggingMeasuringDevice 接口。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。

- 7. 删除 TODO 注释，并添加 ILoggingMeasuringDevice 接口中定义的 GetLoggingFile 方法。该方法不应接受任何参数，并应返回 loggingFileName 字段中的值。你的代码应类似于以下代码示例。

```
...
private TextWriter loggingFileWriter;
public string GetLoggingFile()
{
    return loggingFileName;
}
...
```

- 8. 在任务列表中，找到注释 TODO: 添加代码以打开日志文件并写入初始条目。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。

- 9. 删除 TODO 注释，并添加以下代码以实例化 loggingFileWriter 字段。你可以手动键入此代码，也可以使用 Mod9InstantiateLoggingFileWriter 代码片段。

```
// New code to check the logging file is not already open.
// If it is already open then write a log message.
// If not, open the logging file.
if (loggingFileWriter == null)
{
    // Check if the logging file exists - if not create it.
    if (File.Exists(loggingFileName))
    {
        loggingFileWriter = File.CreateText(loggingFileName);
        loggingFileWriter.WriteLine
        ("Log file status checked - Created");
        loggingFileWriter.WriteLine("Collecting Started");
    }
    else
    {
        loggingFileWriter = new StreamWriter(loggingFileName);
        loggingFileWriter.WriteLine
        ("Log file status checked - Opened");
        loggingFileWriter.WriteLine("Collecting Started");
    }
}
else
{
    loggingFileWriter.WriteLine
    ("Log file status checked - Already open");
    loggingFileWriter.WriteLine("Collecting Started");
}
```

该代码检查 loggingFileWriter 对象是否已实例化。如果未实例化，则代码通过检查 loggingFileName 字段指定的文件是否已存在来实例化它。如果文件存在，则代码打开该文件；如果不存在，则代码创建一个新文件：

- 要使用代码片段，请删除 TODO 注释，键入 Mod9InstantiateLoggingFileWriter，然后按 TAB 键。

- 10. 在任务列表中，找到注释 TODO: 添加代码以向日志文件写入消息。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。

- 11. 删除 TODO 注释，并添加代码以向日志文件写入消息。你的代码应在写入消息前检查 loggingFileWriter 对象是否已实例化。

你的代码应类似于以下代码示例。

```
public void StopCollecting()
{
    if (controller != null)
    {
        controller.StopDevice();
        controller = null;
    }

    // New code to write to the log.
    if (loggingFileWriter != null)
    {
        loggingFileWriter.WriteLine("Collecting Stopped.");
    }
}
```

- 12. 在任务列表中，找到注释 TODO: 添加代码以在每次进行测量时记录日志。双击此注释以转到 MeasureDataDevice.cs 文件中的相关行。

- 13. 删除 TODO 注释，并添加代码以向日志文件写入消息。你的代码应在写入消息前检查 loggingFileWriter 对象是否已实例化。

你的代码应类似于以下代码示例。

```
while (controller != null)
{
    System.Threading.Thread.Sleep(timer.Next(1000, 5000));
    dataCaptured[x] = controller != null ?
        controller.TakeMeasurement() : dataCaptured[x];
    mostRecentMeasure = dataCaptured[x];
    if (loggingFileWriter != null)
    {
        loggingFileWriter.WriteLine
        ("Measurement Taken: {0}", mostRecentMeasure.ToString());
    }
    x++;
    if (x == 10)
    {
        x = 0;
    }
}
```

- 14. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：修改 MeasureDataDevice 类以实现 IDisposable 接口

在本任务中，你将修改现有的 MeasureDataDevice 类以实现 IDisposable 接口。你将添加代码，以确保在释放 MeasureDataDevice 类的实例时，向日志文件写入消息的 TextWriter 对象能被正确关闭。

- 1. 在 MeasureDataDevice 类顶部，删除注释 TODO: 将此类修改为实现 IDisposable 接口，然后修改 MeasureDataDevice 类，使其除实现 ILoggingMeasuringDevice 接口外，还实现 IDisposable 接口。

你的代码应类似于以下代码示例。

```
namespace MeasuringDevice
{
    public abstract class MeasureDataDevice
        : ILoggingMeasuringDevice, IDisposable
    {
        ...
    }
}
```

- 2. 使用“实现接口”向导为 IDisposable 接口中的每个方法生成方法存根：
  - 右键单击 IDisposable，指向“实现接口”，然后单击“实现接口”。

- 3. 移动到 MeasureDataDevice 类的末尾。在“实现接口”向导添加的 Dispose 方法之后，添加一个重载的虚拟 void Dispose 方法，该方法实现释放模式。此方法应接受一个名为 disposing 的布尔参数，并执行以下任务：

  - a. 检查 disposing 参数是否设置为 true。如果不是，则在不释放任何内容的情况下完成。

  - b. 如果 loggingFileWriter 对象不是 null，则向日志文件写入消息“Object disposed”，刷新 loggingFileWriter 对象的内容，关闭它，并将 loggingFileWriter 变量设置为 null。

你的代码应类似于以下代码示例。





protected virtual void Dispose(bool disposing)
{
    if (disposing)
    {
        // Check that the log file is closed; if it is not closed, log
        // a message and close it.
        if (loggingFileWriter != null)
        {
            loggingFileWriter.WriteLine("Object Disposed");
            loggingFileWriter.Flush();
            loggingFileWriter.Close();
            loggingFileWriter = null;
        }
    }
}

- 4. 找到不带参数的 Dispose 方法，然后删除 Visual Studio 插入的默认方法体（该方法体会抛出 NotImplementedException 异常）。添加调用重载 Dispose 方法的语句，并指定 true 作为参数，然后为当前对象禁止终结。你的代码应类似于以下代码示例。

```csharp
public void Dispose()
{
    Dispose(true);
    GC.SuppressFinalize(this);
}
```

- 5. 生成解决方案并更正任何错误：
- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 完成此任务后，MeasuringDataDevice 类应类似于以下代码示例。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using DeviceControl;
using System.IO;
namespace MeasuringDevice
{
public abstract class MeasureDataDevice
    : ILoggingMeasuringDevice, IDisposable
{
    /// <summary>
    /// Converts the raw data collected by the measuring device
    /// into a metric value.
    /// </summary>
    /// <returns>The latest measurement from the device converted
    /// to metric units.</returns>
    public abstract decimal MetricValue();

    /// <summary>
    /// Converts the raw data collected by the measuring device
    /// into an imperial value.
    /// </summary>
    /// <returns>The latest measurement from the device converted
    /// to imperial units.</returns>
    public abstract decimal ImperialValue();

    /// <summary>
    /// Starts the measuring device.
    /// </summary>
    public void StartCollecting()
    {
        Controller =
            DeviceController.StartDevice(measurementType);
        // New code to check the logging file is not already open.
        // If it is already open then write a log message.
        // If not, open the logging file.
        if (loggingFileWriter == null)
        {
            // Check whether the logging file exists -
            // if not create it.
            if (!File.Exists(loggingFileName))
            {
                loggingFileWriter =
                    File.CreateText(loggingFileName);
                    loggingFileWriter.WriteLine
                    ("Log file status checked - Created");
                    loggingFileWriter.WriteLine("Collecting Started");
            }
            else
            {
                loggingFileWriter =
                new StreamWriter(loggingFileName);
                loggingFileWriter.WriteLine
                ("Log file status checked - Opened");
                loggingFileWriter.WriteLine("Collecting Started");
            }
        }
        else
        {
            loggingFileWriter.WriteLine
            ("Log file status checked - Already open");
            loggingFileWriter.WriteLine("Collecting Started");
            GetMeasurements();
        }
    }
    /// <summary>
    /// Stops the measuring device.
    /// </summary>
    public void StopCollecting()
    {
        if (controller != null)
        {
            controller.StopDevice();
            controller = null;
        }
        // New code to write to the log.
        if (loggingFileWriter != null)
        {
            loggingFileWriter.WriteLine("Collecting Stopped");
        }
    }
    /// <summary>
    /// Enables access to the raw data from the device in whatever
    /// units are native to the device.
    /// </summary>
    /// <returns>The raw data from the device in native
    /// format.</returns>
    public int GetRawData()
    {
        return dataCaptured;
    }

    private void GetMeasurements()
    {
        dataCaptured = new int[10];
        System.Threading.ThreadPool.QueueUserWorkItem((dummy) =>
        {
            int x = 0;
            Random timer = new Random();
            while (controller != null)
            {
                System.Threading.Thread.Sleep
                    (timer.Next(1000, 5000));
                dataCaptured[x] = controller != null
                    ? controller.TakeMeasurement()
                    : dataCaptured[x];
                mostRecentMeasure = dataCaptured[x];

                if (loggingFileWriter != null)
                {
                    loggingFileWriter.WriteLine
                        ("Measurement Taken: {0}",
                        mostRecentMeasure.ToString());
                }

                x++;
                if (x == 10)
                {
                    x = 0;
                }
            }
        });
    }

    protected Units unitsToUse;
    protected int[] dataCaptured;
    protected int mostRecentMeasure;
    protected DeviceController controller;
    protected DeviceType measurementType;

    // New Fields and method to implement the logging
    // functionality.

    protected string loggingFileName;
    private TextWriter loggingFileWriter;

    /// <summary>
    /// Returns the file name of the logging file for the device.
    /// </summary>
    /// <returns>The file name of the logging file.</returns>
    public string GetLoggingFileName()
    {
        return loggingFileName;
    }

    // New methods to implement the IDisposable interface.

    /// <summary>
    /// Dispose method required for the IDisposable interface.
    /// </summary>
    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (disposing)
        {
            // Check that the log file is closed; if it is not
            // closed, log a message and close it.

            if (loggingFileWriter != null)
            {
                loggingFileWriter.WriteLine("Object Disposed");
                loggingFileWriter.Flush();
                loggingFileWriter.Close();
                loggingFileWriter = null;
            }
        }
    }
}
```

## 任务 5：修改 MeasureMassDevice 类以使用日志记录

在此任务中，你将修改现有的 MeasureMassDevice 类，以便在实例化类时设置 loggingFileName 字段。

- 1. 打开 MeasureMassDevice.cs 文件：
  - 在“解决方案资源管理器”中，双击 MeasureMassDevice.cs。

- 2. 在 MeasureMassDevice 类中，删除注释 TODO: 修改构造函数以基于字符串参数设置日志文件名，然后修改构造函数以接受名为 logFileName 的字符串参数。在构造函数体中，将 loggingFileName 字段设置为 logFileName 参数。你还应更新构造函数的 XML 注释以描述新参数。

你的代码应类似于以下代码示例。

```csharp
/// <summary>
/// Constructs a new instance of the MeasureMassDevice class.
/// </summary>
/// <param name="deviceUnits">Specifies the units used natively by the
/// device.</param>
/// <param name="logFileName">Specifies the required file name used
/// for logging in the class.</param>
public MeasureMassDevice(Units deviceUnits, string logFileName)
{
    unitsToUse = deviceUnits;
    measurementType = DeviceType.MASS;
    loggingFileName = logFileName;
}
```

- 3. 生成解决方案并更正任何错误：
- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 2：管理对象使用的资源

## 任务 1：打开启动项目

- 从 E:\Labfiles\Lab 9\Ex2\Starter 文件夹打开 Module9 解决方案。
- 此解决方案包含练习 1 的完成代码和练习 2 的框架代码：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

- b. 在“打开项目”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 9\Ex2\Starter 文件夹，单击 Module9.sln，然后单击“打开”。

## 任务 2：使用测试 harness 测试日志记录功能

- 1. 运行 Exercise2 测试 harness 应用程序：
  - 在“调试”菜单上，单击“开始调试”

- 2. 单击“获取测量值”。此操作会导致应用程序暂停 20 秒，同时生成一些测量数据，然后显示这些数据。此暂停是必要的，因为应用程序正在等待来自模拟设备的测量数据。





请注意，测量数据默认记录到 E:\Labfiles\Lab 9\LogFile.txt 文件中。

- 3. 应用程序使用模拟设备的数据填充文本框后，关闭 Exercise 2 窗口。

- 4. 使用记事本打开 E:\Labfiles\Lab 9 文件夹中的 LogFile.txt 文件：
  - a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。
  - b. 在记事本中，在“文件”菜单上，单击“打开”。
  - c. 在“打开”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 9\ 文件夹，单击 LogFile.txt，然后单击“打开”。

- 5. 查看 LogFile.txt 文件的内容。

文件为空。虽然应用程序已从模拟设备检索值并将其写入日志文件，但 TextWriter 对象会在内存中缓存数据，并在刷新或关闭时将其写入底层文件系统。当您关闭应用程序时，您处置了 TextWriter 对象，但未将其内存缓存刷新到日志文件，这就是文件为空的原因。

- 6. 关闭记事本：
  - 在“文件”菜单上，单击“退出”。

- 7. 再次运行 Exercise2 Test Harness 应用程序，单击“获取测量值”，然后等待数据出现：
  - a. 在 Visual Studio 中，在“调试”菜单上，单击“开始调试”。
  - b. 在 Exercise 2 窗口中，单击“获取测量值”。

- 8. 应用程序使用模拟设备的数据填充文本框后，再次单击“获取测量值”。

应用程序将引发未经处理的 IOException 异常。引发异常的原因是，每次单击“获取测量值”时，您都会创建 MeasureMassDevice 类的新实例。MeasureMassDevice 类的每个实例都会创建自己的 TextWriter 类实例来记录测量值。测试 harness 当前在“获取测量值”按钮运行的代码完成后不会处置 MeasureMassDevice 对象。这意味着该对象未关闭，因此保留对日志文件的锁定。当您尝试创建使用同一日志文件的 MeasureMassDevice 类的第二个实例时，该实例无法访问该文件，因为它仍由第一个实例使用。

- 9. 停止 Exercise 2 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

## 任务 3：修改测试 harness 以正确处置对象

- 1. 在 Visual Studio 中，打开 Exercise2 Test Harness 项目中的 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，展开 Exercise2 Test Harness 项目，展开 MainWindow.xaml，然后双击 MainWindow.xaml.cs。

- 2. 在 createInstance_Click 方法中，删除 MainWindow.xaml.cs 文件中的 TODO: Modify this method 注释。修改 createInstance_Click 方法，以确保在方法完成时使用 using 块处置 device 字段。

您的代码应类似于以下代码示例。

```
private void createInstance_Click(object sender, RoutedEventArgs e)
{
    using (MeasureMassDevice device =
        new MeasureMassDevice(Units.Metric,
        @"E:\LabFiles\Lab 9\LogFile.txt")
    {
        device.StartCollecting();
        loggingFileNameBox.Text = device.GetLoggingFile();
        System.Threading.Thread.Sleep(20000);
        metricValueBox.Text = device.MetricValue().ToString();
        imperialValueBox.Text = device.ImperialValue().ToString();
        rawDataValues.ItemsSource = device.GetRawData();
        device.StopCollecting();
    }
}
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：验证对象是否已正确处置

- 1. 运行 Exercise2 Test Harness 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 2. 单击“获取测量值”，然后等待数据出现。

- 3. 应用程序使用模拟设备的数据填充文本框后，关闭 Exercise 2 窗口。

- 4. 打开记事本并检查日志文件：
  - a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。
  - b. 在记事本中，在“文件”菜单上，单击“打开”。
  - c. 在“打开”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 9\ 文件夹，单击 LogFile.txt，然后单击“打开”。

- 5. 查看日志文件的内容。
文件现在包含窗体上显示的值以及打开和关闭文件时生成的状态消息。当“获取测量值”按钮的代码完成时，它现在会处置 MeasureMassDevice 实例，这会强制 TextWriter 对象将其内存缓存刷新到文件，然后关闭 TextWriter。

- 6. 关闭记事本：
  - 在“文件”菜单上，单击“退出”。

- 7. 再次运行 Exercise2 Test Harness 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 8. 单击“获取测量值”，然后等待数据出现。

- 9. 在 Exercise 2 窗口中，再次单击“获取测量值”。应用程序将再暂停 20 秒。
这次，应用程序不会引发异常。这是因为每次单击“获取测量值”时，资源都会被正确处置。当您关闭 TextWriter 对象时，您会释放对文件的锁定，TextWriter 类的新实例现在可以使用同一日志文件而不会引发异常。

- 10. 打开记事本并检查日志文件：
  - a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。
  - b. 在记事本中，在“文件”菜单上，单击“打开”。
  - c. 在“打开”对话框中，在“文件名”框中，移到 E:\Labfiles\Lab 9\ 文件夹，单击 LogFile.txt，然后单击“打开”。

- 11. 查看日志文件的内容。
文件包含窗体上显示的最新值。

- 12. 关闭记事本：
  - 在“文件”菜单上，单击“退出”。

- 13. 关闭 Exercise 2 窗口。

- 14. 关闭 Visual Studio：
  - 在“文件”菜单上，单击“退出”。

## 封装数据和定义重载运算符

### 实验室 A：创建和使用属性

## 练习 1：在接口中定义属性

## 任务 1：打开入门项目

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后单击 Microsoft Visual Studio 2010。

- 3. 从 E:\Labfiles\Lab 10\Snippets 文件夹导入代码片段：
  - a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
  - b. 在“代码片段管理器”对话框中，在“语言”列表中，选择 Visual C#。
  - c. 单击“添加”。
  - d. 在“代码片段目录”对话框中，移到 E:\Labfiles\Lab 10\Snippets 文件夹，然后单击“选择文件夹”。
  - e. 在“代码片段管理器”对话框中，单击“确定”。

- 4. 打开 E:\Labfiles\Lab 10\Lab A\Ex1\Starter 文件夹中的 Module10 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 10\Lab A\Ex1\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

## 任务 2：向 IMeasuringDeviceWithProperties 接口添加属性

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

- 2. 打开 IMeasuringDeviceWithProperties.cs 文件：
  - 在“解决方案资源管理器”中，双击 IMeasuringDeviceWithProperties.cs。

- 3. 删除注释 TODO: Add properties to the interface.：
  - 删除以下代码行。

```
// TODO: Add properties to the interface.
```

- 4. 向接口添加一个名为 UnitsToUse 的 Units 类型的只读属性。您的代码应类似于以下代码示例。

```
interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
{
    Units UnitsToUse { get; }
}
```

- 5. 向接口添加一个名为 DataCaptured 的 int[] 类型的只读属性。您的代码应类似于以下代码示例。

```
interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
{
    Units UnitsToUse { get; }
    int[] DataCaptured { get; }
}
```

- 6. 向接口添加一个名为 MostRecentMeasure 的 int 类型的只读属性。您的代码应类似于以下代码示例。





```
interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
{
    Units UnitsToUse { get; }
    int[] DataCaptured { get; }
    int MostRecentMeasure { get; }
}
```

- 7. 向接口添加一个名为 LoggingFileName 的字符串类型读/写属性。

你的代码应类似于以下代码示例。

```
interface IMeasuringDeviceWithProperties : ILoggingMeasuringDevice
{
    Units UnitsToUse { get; }
    int[] DataCaptured { get; }
    int MostRecentMeasure { get; }
    string LoggingFileName { get; set; }
}
```

- 8. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 2：在类中实现属性

### 任务 1：打开启动项目

注意：仅在你无法完成练习 1 时才执行此任务。如果你已成功定义 IMeasuringDeviceWithProperties 接口，请直接继续执行任务 2：更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口。

- 打开 E:\Labfiles\Lab 10\Lab A\Ex2\Starter 文件夹中的 Module10.sln。此解决方案包含 IMeasuringDeviceWithProperties 接口的完成版本：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 10\Lab A\Ex2\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

### 任务 2：更新 MeasureDataDevice 类以实现 IMeasuringDeviceWithProperties 接口

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 打开 MeasureDataDevice.cs 文件：
  - 在“解决方案资源管理器”中，双击 MeasureDataDevice.cs。

- 3. 删除注释 TODO: Implement the IMeasuringDeviceWithProperties interface.：
  - 删除以下代码行。

```
// TODO: Implement the IMeasuringDeviceWithProperties interface.
```

- 4. 修改类声明以实现 IMeasuringDeviceWithProperties 接口，而不是 ILoggingMeasuringDevice 接口。

IMeasuringDeviceWithProperties 接口继承自 ILoggingMeasuringDevice 接口，因此修改声明不会破坏与现有应用程序的兼容性；该类仍可转换为 ILoggingMeasuringDevice 接口的实例。

你的代码应类似于以下代码示例。

```
public abstract class MeasureDataDevice : IMeasuringDeviceWithProperties, IDisposable
{
    ...
}
```

- 5. 删除注释 TODO: Add properties specified by the IMeasuringDeviceWithProperties interface.：
  - 删除以下代码行。

你将在下一步中使用“实现接口”向导来添加属性。

```
// TODO: Add properties specified by the
IMeasuringDeviceWithProperties interface.
```

- 6. 使用“实现接口”向导为 IMeasuringDeviceWithProperties 接口中的每个方法生成方法存根：
  - 右键单击 IMeasuringDeviceWithProperties，指向“实现接口”，然后单击“实现接口”。

- 7. 找到 UnitsToUse 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 UnitsToUse 属性的 get 访问器添加代码以返回 unitsToUse 字段。

你的代码应类似于以下代码示例。

```
public int UnitsToUse
{
    get
    {
        return unitsToUse;
    }
}
```

- 8. 找到 DataCaptured 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 DataCaptured 属性的 get 访问器添加代码以返回 dataCaptured 字段。

你的代码应类似于以下代码示例。

```
public int[] DataCaptured
{
    get
    {
        return dataCaptured;
    }
}
```

- 9. 找到 MostRecentMeasure 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 MostRecentMeasure 属性的 get 访问器添加代码以返回 mostRecentMeasure 字段。

```
public int MostRecentMeasure
{
    get
    {
        return mostRecentMeasure;
    }
}
```

- 10. 找到 LoggingFileName 属性的 get 访问器，然后删除引发 NotImplementedException 异常的默认主体。向 LoggingFileName 属性的 get 访问器添加代码以返回 loggingFileName 字段。

你的代码应类似于以下代码示例。

```
public string LoggingFileName
{
    get
    {
        return loggingFileName;
    }
    set
    {
        throw new NotImplementedException();
    }
}
```

- 11. 按以下代码示例所示修改 LoggingFileName 属性的 set 访问器。

注意：有一个名为 Mod10LoggingFileNamePropertySetAccessor 的代码片段可供你用来添加此代码。

```
if (loggingFileWriter == null)
{
    // If the file has not been opened simply update the file name.
    LoggingFileName = value;
}
else
{
    // If the file has been opened close the current file first,
    // then update the file name and open the new file.
    loggingFileWriter.WriteLine("Log File Changed");
    loggingFileWriter.WriteLine("New Log File: {0}", value);
    loggingFileWriter.Close();
}
// Now update the logging file and open the new file.
loggingFileName = value;

// Check if the logging file exists - if not create it.
if (File.Exists(loggingFileName))
{
    loggingFileWriter = File.CreateText(loggingFileName);
    loggingFileWriter.WriteLine
    ("Log file status checked - Created");
    loggingFileWriter.WriteLine("Collecting Started");
}
else
{
    loggingFileWriter = new StreamWriter(loggingFileName);
    loggingFileWriter.WriteLine
    ("Log file status checked - Opened");
    loggingFileWriter.WriteLine("Collecting Started");
}
loggingFileWriter.WriteLine("Log File Changed Successfully");
}
```

- 若要使用 Mod10LoggingFileNamePropertySetAccessor 代码片段，请删除引发 NotImplementedException 异常的语句，并在 set 访问器的左大括号后键入 Mod10LoggingFileNamePropertySetAccessor，然后按 TAB 键。

LoggingFileName 属性的 set 访问器检查日志文件当前是否打开。如果日志文件未打开，set 访问器只需更新本地字段。但是，如果日志文件已打开，访问器会关闭当前日志文件，并使用新文件名打开一个新日志文件，同时更新本地字段。

- 12. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 3：使用类公开的属性

### 任务 1：将测试程序添加到解决方案

本实验的测试程序应用程序是一个简单的 Windows® Presentation Foundation (WPF) 应用程序，旨在测试你刚刚修改的 MeasureDataDevice 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类所引发的任何异常。

- 1. 将测试程序添加到解决方案。测试程序是一个名为 Exercise3TestHarness 的项目，位于 E:\LabFiles\Lab 10\Lab A\Ex3\Starter\Exercise3TestHarness 文件夹中：
  - a. 在“解决方案资源管理器”中，右键单击“解决方案 'Module 10'”节点，指向“添加”，然后单击“现有项目”。
  - b. 在“添加现有项目”对话框中，移动到 E:\LabFiles\Lab 10\Lab A\Ex3\Starter\Exercise3TestHarness 文件夹，单击 Exercise3TestHarness 项目文件，然后单击“打开”。

- 2. 将 Exercise3TestHarness 项目设置为解决方案的启动项目：
  - 在“解决方案资源管理器”中，右键单击 Exercise3TestHarness，然后单击“设为启动项目”。

### 任务 2：更新测试程序

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 查看测试应用程序的用户界面：
  - 在“解决方案资源管理器”中，双击 MainWindow.xaml。

测试程序应用程序包含功能，可让你测试在上一个练习中开发的属性。“开始收集”按钮创建 MeasureDataDevice 对象的新实例，并开始从模拟设备收集测量值。该应用程序包括显示应用程序输出的文本框。它还包括一个“更新”按钮，用于更新日志文件的文件名。最后，测试程序包括一个按钮，用于停止从模拟设备收集测量值并释放对象。





3. 打开 MainWindow.xaml.cs 文件：
- 在“解决方案资源管理器”中，展开 MainWindow.xaml，然后双击 MainWindow.xaml.cs。

> **注意：** 在以下步骤中，您将在 WPF 窗口的 **TextBox** 控件的 **Text** 属性中存储值。这是一个 **string** 属性。在某些步骤中，您可能需要调用 **ToString** 方法将属性转换为 **string**。

4. 删除注释 TODO: Add code to set the unitsBox to the current units。
- 删除以下代码行。

```
// TODO: Add code to set the unitsBox to the current units.
```

5. 找到以下代码行。

```
unitsBox.Text = "";
```

6. 更新您在上一步中找到的代码，以将 **unitsBox** 对象的 **Text** 属性设置为 **device** 对象的 **UnitsToUse** 属性。
- 您的代码应类似于以下代码示例。

```
unitsBox.Text = device.UnitsToUse.ToString();
```

7. 删除注释 TODO: Add code to set the mostRecentMeasureBox to the value from the device。
- 删除以下代码行。

```
// TODO: Add code to set the mostRecentMeasureBox to the value from the device.
```

8. 找到以下代码行。

```
mostRecentMeasureBox.Text = "";
```

9. 更新您在上一步中找到的代码，以将 **mostRecentMeasureBox** 对象的 **Text** 属性设置为 **device** 对象的 **MostRecentMeasure** 属性。
- 您的代码应类似于以下代码示例。

```
mostRecentMeasureBox.Text = device.MostRecentMeasure.ToString();
```

10. 删除注释 TODO: Update to use the LoggingFileName property。
- 删除以下代码行。

```
// TODO: Update to use the LoggingFileName property.
```

11. 找到以下代码行。

```
loggingFileNameBox.Text = device.GetLoggingFile().Replace(labFolder, "");
```

12. 更新您在上一步中找到的代码，以将 loggingFileNameBox 对象的 Text 属性设置为 device 对象的 LoggingFileName 属性。您的代码应以与正在更新的代码相同的方式调用 string 类的 Replace 方法。您的代码应类似于以下代码示例。

```
loggingFileNameBox.Text = device.LoggingFileName.Replace(labFolder, "");
```

13. 删除注释 TODO: Update to use the DataCaptured property。
- 删除以下代码行。

```
// TODO: Update to use the DataCaptured property.
```

14. 找到以下代码行。

```
rawDataValues.ItemsSource = device.GetRawData();
```

15. 更新您在上一步中找到的代码，以将 rawDataValues 对象的 ItemsSource 属性设置为 device 对象的 DataCaptured 属性。您的代码应类似于以下代码示例。

```
rawDataValues.ItemsSource = device.DataCaptured;
```

16. 在 updateButton_Click 方法中，删除注释 TODO: Add code to update the log file name property of the device，并添加代码以将 device 对象的 LoggingFileName 属性设置为 labFolder 字段和 loggingFileNameBox 框的 Text 属性的串联。您的代码应类似于以下代码示例。

```
if (device != null)
{
    device.LoggingFileName = labFolder + loggingFileNameBox.Text;
}
```

17. 生成解决方案并更正任何错误：
- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 3：使用测试 harness 测试属性

1. 启动 Exercise3TestHarness 应用程序：
- 在“调试”菜单上，单击“启动但不调试”。

2. 单击“开始采集”。此操作会导致应用程序暂停 10 秒钟，同时生成一些测量数据，然后显示这些数据。此暂停是必要的，因为应用程序正在等待来自模拟设备的测量数据。

3. 使用 Windows 资源管理器，移动到 E:\\Labfiles\\Lab 10\\Lab A 文件夹，然后验证默认日志文件 LogFile.txt 是否已创建：
- a. 在任务栏上，单击 Windows 资源管理器图标。
- b. 在 Windows 资源管理器中，移动到 E:\\Labfiles\\Lab 10\\Lab A 文件夹。

4. 返回到 Exercise3TestHarness 窗口。至少再等待 10 秒钟，以确保模拟设备已生成一些其他值，然后再执行以下步骤。

5. 将日志文件更改为 LogFile2.txt，然后单击“更新”：
- 在“日志文件”框中，键入 LogFile2.txt，然后单击“更新”。

“更新”按钮调用您添加的用于设置设备的 LoggingFileName 属性的代码，因为设备正在运行，因此正在将值记录到日志文件中，该代码将关闭当前日志文件并打开一个新文件，其名称为您指定的名称。

6. 至少等待 10 秒钟，以确保模拟设备已生成一些其他值，然后再执行以下步骤。

7. 使用 Windows 资源管理器，移动到 E:\\Labfiles\\Lab 10\\Lab A 文件夹，然后验证新日志文件 LogFile2.txt 是否已创建。

8. 返回到 Exercise3TestHarness 窗口，然后单击“停止采集 / 释放对象”。

9. 关闭 Exercise3TestHarness 窗口。

10. 关闭 Visual Studio：
- 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

11. 使用记事本，打开 E:\Labfiles\Lab 10\Lab A 文件夹中的 LogFile.txt 文件：
- a. 单击“开始”，指向“所有程序”，单击“附件”，然后单击“记事本”。
- b. 在记事本中，在“文件”菜单上，单击“打开”。
- c. 在“打开”对话框中，在“文件名”框中，移动到 E:\Labfiles\Lab 10\Lab A 文件夹，单击 LogFile.txt，然后单击“打开”。

12. 查看 LogFile.txt 文件的内容。
该文件包括测试 harness 中最初显示的值以及一些未显示的值。然后该文件指示日志文件已更改，并给出新日志文件的名称。

13. 打开 E:\Labfiles\Lab 10\Lab A 文件夹中的 LogFile2.txt 文件：
- a. 在“文件”菜单上，单击“打开”。
- b. 在“打开”对话框中，在“文件名”框中，单击 LogFile2.txt，然后单击“打开”。

14. 查看 LogFile2.txt 文件的内容。
该文件指示日志文件已成功更改。然后该文件包括日志文件更改后采集的任何测量值，最后指示采集已停止且对象已被释放。

15. 关闭记事本：
- 在“文件”菜单上，单击“退出”。

## 封装数据和定义重载运算符

## 实验 B：创建和使用索引器

## 练习 1：实现索引器以访问控制寄存器中的位

### 任务 1：打开启动项目

1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。

2. 打开 Microsoft Visual Studio 2010：
- 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后单击“Microsoft Visual Studio 2010”。

3. 打开 E:\\Labfiles\\Lab 10\\Lab B\\Ex1\\Starter 文件夹中的 Module 10 解决方案：
- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移动到 E:\\Labfiles\\Lab 10\\Lab B\\Ex1\\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

### 任务 2：向 ControlRegister 类添加索引器

1. 查看任务列表：
- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
- b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

2. 打开 ControlRegister.cs 文件：
- 在“解决方案资源管理器”中，双击 ControlRegister.cs。

3. 删除注释 TODO: Add an indexer to enable access to individual bits in the control register and add a public indexer to the class. The indexer should take an int called index as the parameter and return an int。
- 您的代码应类似于以下代码示例。





```
public int this[int index]
{
}
```

- 4. 向索引器添加 get 访问器。在 get 访问器中，添加代码以确定 registerData 对象中由 index 参数指定的位是设置为 0 还是 1，并返回该位的值。

提示：使用逻辑 AND 运算符（&）和左移运算符（<<）来确定将 registerData 对象中的值左移 index 对象的值后的结果是否为零或非零。如果结果为零，则返回 0；否则，返回 1。您可以使用以下代码示例来协助完成此步骤。

```
// Incomplete-Use this as part of your solution.
(registerData & (1 << index)) != 0
```

您的代码应类似于以下代码示例。

```
public int this[int index]
{
    get
    {
        bool isSet = (registerData & (1 << index)) != 0;
        return isSet ? 1 : 0;
    }
}
```

- 5. 向索引器添加 set 访问器。在 set 访问器中，添加代码以验证指定的参数是 1 还是 0。如果不是这两个值之一，则引发带有消息“参数必须是 1 或 0”的 ArgumentException 异常。

您的代码应类似于以下代码示例。

```
public int this[int index]
{
    get
    {
        bool isSet = (registerData & (1 << index)) != 0;
        return isSet ? 1 : 0;
    }
    set
    {
        if (value != 0 && value != 1)
        {
            throw new ArgumentException("Argument must be 1 or 0");
        }
    }
}
```

- 6. 在 set 访问器中，如果 value 为 1，则添加代码将 registerData 字段中由 index 对象指定的位设置为 1；否则，将此位设置为 0。

> 提示：使用复合赋值运算符 |= 和 &= 将整数值中的指定位设置为 1 或 0。使用表达式 (1 << index) 来确定要在整数值中设置哪一位。

您的代码应类似于以下代码示例。

```
public int this[int index]
{
    get
    {
        bool isSet = (registerData & (1 << index)) != 0;
        return isSet ? 1 : 0;
    }
    set
    {
        if (value != 0 && value != 1)
        {
            throw new ArgumentException("Argument must be 1 or 0");
        }

        if (value == 1)
            registerData |= (1 << index);
        else
            registerData &= ~(1 << index);
    }
}
```

- 7. 生成解决方案并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 2：使用类公开的索引器

## 任务 1：将测试 harness 添加到解决方案

本实验的测试 harness 应用程序是一个简单的控制台应用程序，旨在测试您已向其添加索引器的 ControlRegister 类的功能。它不包含任何异常处理，以确保不会隐藏由您开发的类抛出的任何异常。

- 1. 将测试 harness 添加到解决方案。测试 harness 是一个名为 Exercise2TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab B\Ex2\Starter\Exercise2TestHarness 文件夹中：

  - a. 在“解决方案资源管理器”中，右键单击 Solution 'Module 10' 节点，指向“添加”，然后单击“现有项目”。

  - b. 在“添加现有项目”对话框中，移动到 E:\Labfiles\Lab 10\Lab B\Ex2\Starter\Exercise2TestHarness 文件夹，单击 Exercise2TestHarness 项目文件，然后单击“打开”。

- 2. 将 Exercise2TestHarness 项目设置为解决方案的启动项目：

  - 在“解决方案资源管理器”中，右键单击 Exercise2TestHarness，然后单击“设置为启动项目”。

## 任务 2：更新测试 harness

- 1. 审阅任务列表：

  - a. 如果任务列表不可见，请在“视图”菜单上单击“任务列表”。

  - b. 如果“任务列表”正在显示“用户任务”，请在下拉列表框中单击“注释”。

- 2. 打开 Program.cs 文件：

  - 在“解决方案资源管理器”中，双击 Program.cs。

- 3. 删除 TODO 注释：

  - 删除以下代码行。

```
// TODO: Add code to test the ControlRegister class and indexer.
```

- 4. 添加代码以创建名为 register 的 ControlRegister 类的新实例。您的代码应类似于以下代码示例。

```
ControlRegister register = new ControlRegister();
```

- 5. 添加代码以将 **register** 对象的 **RegisterData** 属性设置为 8。
您的代码应类似于以下代码示例。

```
ControlRegister register = new ControlRegister();
register.RegisterData = 8;
```

- 6. 添加以下代码，该代码将写入 **RegisterData** 属性的当前值，并使用索引器将 **ControlRegister** 对象的前八位写入控制台。

注意：有一个名为 Mod10WriteRegisterData 的代码片段可用，您可以使用它来添加此代码。

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 要使用 Mod10WriteRegisterData 代码片段，请在空白行上键入 Mod10WriteRegisterData，然后按 TAB 键。

- 7. 添加一条语句，将消息“Set Bit 1 to 1”写入控制台。
您的代码应类似于以下代码示例。

```
Console.WriteLine("Set Bit 1 to 1");
```

- 8. 添加一条语句，将 register 对象中索引 1 处的位设置为 1。
您的代码应类似于以下代码示例。

```
register[1] = 1;
```

- 9. 添加代码以向控制台写入一个空行。
您的代码应类似于以下代码示例。

```
Console.WriteLine();
```

- 10. 添加以下代码，该代码将写入 RegisterData 属性的当前值，并使用索引器将 ControlRegister 对象的前八位写入控制台。

注意：您可以使用 Mod10WriteRegisterData 代码片段来添加此代码。

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 要使用 Mod10WriteRegisterData 代码片段，请在空白行上键入 Mod10WriteRegisterData，然后按 TAB 键。

- 11. 添加一条语句，将消息“Set Bit 0 to 1”写入控制台。
您的代码应类似于以下代码示例。





Console.WriteLine("Set Bit 1 to 1");
register[1] = 1;
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
Console.WriteLine("Set Bit 0 to 1");

- 12. 向register对象中索引为0的位添加代码以将其设置为1。

你的代码应类似于以下代码示例。

```
...
Console.WriteLine("Set Bit 0 to 1");
register[0] = 1;
```

- 13. 向控制台写入一个空行的代码。

你的代码应类似于以下代码示例。

```
...
Console.WriteLine("Set Bit 0 to 1");
register[0] = 1;
Console.WriteLine();
```

- 14. 添加以下代码，该代码写入RegisterData属性的当前值，并使用索引器将ControlRegister对象的前八位写入控制台。

注意：可以使用Mod10WriteRegisterData代码片段添加此代码。

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- 要使用Mod10WriteRegisterData代码片段，在空白行上键入Mod10WriteRegisterData，然后按TAB键。

- 15. 生成解决方案并更正任何错误：

- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务3：使用测试工具测试ControlRegister类

- 1. 启动Exercise2TestHarness应用程序：

- 在“调试”菜单上，单击“启动不调试”。

- 2. 验证控制台输出是否正确。输出应类似于以下代码示例。

```
RegisterData: 8
Bit 0: 0
Bit 1: 0
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 1 to 1

RegisterData: 10
Bit 0: 0
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 0 to 1

RegisterData: 11
Bit 0: 1
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0
```

- 3. 关闭Exercise2TestHarness窗口。

- 4. 关闭Visual Studio：

- * 在Visual Studio中，在“文件”菜单上，单击“退出”。

## 封装数据和定义重载运算符

## 实验C：重载运算符

### 练习1：定义Matrix和MatrixNotCompatibleException类型

### 任务1：打开启动项目

- 1. 以Student身份使用密码Pa$$w0rd登录到10266A-GEN-DEV虚拟机。

- 2. 打开Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后再次单击“Microsoft Visual Studio 2010”。

- 3. 打开E:\\Labfiles\\Lab 10\\Lab C\\Ex1\\Starter文件夹中的Module 10解决方案：
  - a. 在Visual Studio中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移动到E:\\Labfiles\\Lab 10\\Lab C\\Ex1\\Starter文件夹，单击Module10.sln，然后单击“打开”。

### 任务2：创建Matrix类

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

- 2. 打开Matrix.cs文件：
  - 在解决方案资源管理器中，双击Matrix.cs。

- 3. 删除注释TODO: Add the Matrix class，并向MatrixOperators命名空间添加一个公共Matrix类。
  你的代码应类似于以下代码示例。

```
namespace MatrixOperators
{
    public class Matrix
    {
        // TODO Add an addition operator to the Matrix class.
        // TODO Add a subtraction operator to the Matrix class.
        // TODO Add a multiplication operator to the Matrix class.
    }
    // TODO: Add the MatrixNotCompatibleException exception class.
}
```

- 4. 向Matrix类添加一个名为data的二维整数数组。
  你的代码应类似于以下代码示例。

```
public class Matrix
{
    int[,] data;
    // TODO Add an addition operator to the Matrix class.
    // TODO Add a subtraction operator to the Matrix class.
    // TODO Add a multiplication operator to the Matrix class.
}
```

- 5. 向Matrix类添加一个公共构造函数。构造函数应接受一个名为size的单个整数参数，并使用传递给构造函数的值作为数组每个维度的大小，将data数组初始化为方形数组。
  你的代码应类似于以下代码示例。

```
public class Matrix
{
    int[,] data;
    public Matrix(int size)
    {
        data = new int[size, size];
        ...
    }
}
```

- 6. 在构造函数之后，添加以下代码以向类添加索引器。你可以手动键入此代码，也可以使用Mod10MatrixClassIndexer代码片段。

```
public int this[int RowIndex, int ColumnIndex]
{
    get
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
        else
        {
            return data[RowIndex, ColumnIndex];
        }
    }
    set
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
        else
        {
            data[RowIndex, ColumnIndex] = value;
        }
    }
}
```

该索引器接受两个参数，一个指示行，另一个指示列。索引器检查值是否在当前矩阵的范围内（即不大于矩阵），然后从data数组返回索引项的值。

- 要使用代码片段，键入Mod10MatrixClassIndexer，然后按TAB键。

- 7. 在按下Tab键后，添加以下代码以重写Matrix类的ToString方法。你可以手动键入此代码，也可以使用Mod10MatrixClassToStringMethod代码片段。

```
public override string ToString()
{
    StringBuilder builder = new StringBuilder();
    // Iterate over every row in the matrix.
    for (int x = 0; x < data.GetLength(0); x++)
    {
        // Iterate over every column in the matrix.
        for (int y = 0; y < data.GetLength(1); y++)
        {
            builder.AppendFormat("{0}\t", data[x, y]);
        }
        builder.Append(Environment.NewLine);
    }
    return builder.ToString();
}
```

- 要使用代码片段，键入Mod10MatrixClassToStringMethod，然后按TAB键。

- 8. 生成解决方案并更正任何错误：

- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务3：创建MatrixNotCompatibleException异常类

- 1. 查看任务列表：

- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

- b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

- 2. 如果尚未打开，请打开Matrix.cs文件：
  - 在解决方案资源管理器中，双击Matrix.cs。

- 3. 删除注释TODO: Add the MatrixNotCompatibleException exception class，并向MatrixOperators命名空间添加一个公共MatrixNotCompatibleException类。

  你的代码应类似于以下代码示例。

```
namespace MatrixOperators
{
    public class Matrix
    {
        ...
}
```



}
public class MatrixNotCompatibleException
{
}
```

- 4. 修改 MatrixNotCompatibleException 类以继承自 Exception 类。
你的代码应类似于以下代码示例。

```
public class MatrixNotCompatibleException : Exception
{
}
```

- 5. 向 MatrixNotCompatibleException 类添加类型为 Matrix 且名为 firstMatrix 的字段，并将其实例化为 null。
你的代码应类似于以下代码示例。

```
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
}
```

- 6. 向 MatrixNotCompatibleException 类添加类型为 Matrix 且名为 secondMatrix 的字段，并将其实例化为 null。
你的代码应类似于以下代码示例。

```
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
}
```

- 7. 向 MatrixNotCompatibleException 类添加类型为 Matrix 且名为 FirstMatrix 的属性，然后添加返回 firstMatrix 字段的 get 访问器。
你的代码应类似于以下代码示例。

```
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
    public Matrix FirstMatrix
    {
        get
        {
            return firstMatrix;
        }
    }
}
```

- 8. 向 MatrixNotCompatibleException 类添加类型为 Matrix 且名为 SecondMatrix 的属性，然后添加返回 secondMatrix 字段的 get 访问器。
你的代码应类似于以下代码示例。

```
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;

    public Matrix FirstMatrix
    {
        get
        {
            return firstMatrix;
        }
    }

    public Matrix SecondMatrix
    {
        get
        {
            return secondMatrix;
        }
    }
}
```

- 9. 向 MatrixNotCompatibleException 类添加以下构造函数。你可以手动输入此代码，也可以使用 Mod10MatrixNotCompatibleExceptionClassConstructors 代码片段。

```
public MatrixNotCompatibleException()
    : base()
{
}

public MatrixNotCompatibleException(string message)
    : base(message)
{
}
```

```
public MatrixNotCompatibleException(string message,
    Exception innerException)
    : base(message, innerException)
{
}
```

```
public MatrixNotCompatibleException(SerializationInfo info,
    StreamingContext context)
    : base(info, context)
{
}
```

- 若要使用代码片段，请键入 Mod10MatrixNotCompatibleExceptionClassConstructors，然后按 TAB 键。

- 10. 向 MatrixNotCompatibleException 类添加一个构造函数。该构造函数应接受两个 Matrix 对象和一个 string 对象作为参数。构造函数应使用 string 对象调用基构造函数，并使用 Matrix 参数实例化 matrix1 和 matrix2 字段。你的代码应类似于以下代码示例。

```
public MatrixNotCompatibleException(Matrix matrix1,
    Matrix matrix2, string message)
    : base(message)
{
    firstMatrix = matrix1;
    secondMatrix = matrix2;
}
```

- 11. 生成解决方案并更正任何错误：

- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

在练习结束时，你的代码应类似于以下代码示例。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Runtime.Serialization;

namespace MatrixOperators
{
public class Matrix
{

int[,] data;
public Matrix(int Size)
{
    data = new int[Size, Size];
}
public int this[int RowIndex, int ColumnIndex]
{
    get
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
        else
        {
            return data[RowIndex, ColumnIndex];
        }
    }
    set
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
        else
        {
            data[RowIndex, ColumnIndex] = value;
        }
    }
}
public override string ToString()
{
    StringBuilder builder = new StringBuilder();
    // Iterate over every row in the matrix.
    for (int x = 0; x < data.GetLength(0); x++)
    {
        // Iterate over every column in the matrix.
        for (int y = 0; y < data.GetLength(1); y++)
        {
            builder.AppendFormat("{0}\t", data[x, y]);
        }
        builder.Append(Environment.NewLine);
    }
    return builder.ToString();
}
}
```

## 练习 2：为 Matrix 类型实现运算符

### 任务 1：打开入门项目

注意：仅在你无法完成练习 1 时才执行此任务。如果你已成功定义 Matrix 和 MatrixNotCompatibleException 类型，请直接转到任务 2：向 Matrix 类添加加法运算符。

- 打开 E:\Labs\Lab 10\Lab C\Ex2\Starter 文件夹中的 Module10 解决方案：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

- b. 在“打开项目”对话框中，在“文件名”框中，移动到 E:\Labs\Lab 10\Lab C\Ex2\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

### 任务 2：向 Matrix 类添加加法运算符

- 1. 查看任务列表：

- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

- b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 打开 Matrix.cs 文件：

- 在“解决方案资源管理器”中，双击 Matrix.cs。

- 3. 将注释“TODO 向 Matrix 类添加加法运算符”替换为 + 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。你的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
}
```

- 4. 向 + 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此只需检查矩阵的一个维度）。如果大小不同，请抛出一个新的 MatrixNotCompatibleException 异常，使用矩阵和消息 "Matrices not the same size" 作为参数。

你的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
    }
    else
    {
        throw new MatrixNotCompatibleException
        (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 5. 如果两个矩阵大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与任一源矩阵大小相同的矩阵。

你的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
    }
    else
    {
        throw new MatrixNotCompatibleException
        (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 6. 添加代码以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项的和，并将结果存储在 newMatrix 矩阵的相应位置。

提示：使用 for 循环遍历第一个矩阵中的行，并使用嵌套 for 循环遍历每行中的列。

你的代码应类似于以下代码示例。





```csharp
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                    matrix1.data[x, y] + matrix2.data[x, y];
            }
        }
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 + 运算符的结果返回。你的代码应类似于以下代码示例。

```csharp
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                    matrix1.data[x, y] + matrix2.data[x, y];
            }
        }
        return newMatrix;
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 3：向 Matrix 类添加减法运算符

- 查看任务列表：
  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 如果 Matrix.cs 文件尚未打开，请打开它：
  - 在“解决方案资源管理器”中，双击 Matrix.cs。

- 将注释“TODO Add a subtraction operator to the Matrix class”替换为 - 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。

你的代码应类似于以下代码示例。

```csharp
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
}
```

- 向 - 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此只需检查矩阵的一个维度）。如果它们的大小不相同，请使用矩阵和消息“Matrices not the same size”作为参数引发新的 MatrixNotCompatibleException 异常。

你的代码应类似于以下代码示例。

```csharp
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 如果两个矩阵大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与任一源矩阵大小相同的矩阵。

你的代码应类似于以下代码示例。

```csharp
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 添加代码以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项的差值，并将结果存储在 newMatrix 矩阵的相应位置中。

你的代码应类似于以下代码示例。

```csharp
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                    matrix1.data[x, y] - matrix2.data[x, y];
            }
        }
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 在计算 **newMatrix** 对象值的代码之后，添加一条语句，将 **newMatrix** 对象作为 - 运算符的结果返回。你的代码应类似于以下代码示例。

```csharp
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                    matrix1.data[x, y] - matrix2.data[x, y];
            }
        }

        return newMatrix;
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：向 Matrix 类添加乘法运算符

- 查看任务列表：
  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 如果 Matrix.cs 文件尚未打开，请打开它：
  - 在“解决方案资源管理器”中，双击 Matrix.cs。

- 将注释“TODO Add a multiplication operator to the Matrix class”替换为 * 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。你的代码应类似于以下代码示例。

```csharp
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
}
```

- 向 * 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此只需检查矩阵的一个维度）。如果它们的大小不相同，请使用矩阵和消息“Matrices not the same size”作为参数引发新的 MatrixNotCompatibleException 异常。你的代码应类似于以下代码示例。

```csharp
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 向条件块添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与源矩阵大小相同的矩阵。你的代码应类似于以下代码示例。

```csharp
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 添加代码以遍历第一个矩阵中的每个项并计算两个矩阵的乘积，将结果存储在 newMatrix 矩阵中。请记住，要计算 newMatrix 中的每个元素 x<sub>ij</sub>，必须计算第一个矩阵中行 a 的每个值与第二个矩阵中列 b 的每个值的乘积之和。

你的代码应类似于以下代码示例。

```csharp
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                int temp = 0;
                for (int z = 0; z < matrix1.data.GetLength(0); z++)
                    temp += matrix1.data[x, z] * matrix2.data[z, y];
                newMatrix.data[x, y] = temp;
            }
        }
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 * 运算符的结果返回。

你的代码应类似于以下代码示例。





public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                int temp = 0;
                for (int z = 0; z < matrix1.data.GetLength(0); z++)
                {
                    temp += matrix1.data[x, z] * matrix2.data[z, y];
                }
                newMatrix.data[x, y] = temp;
            }
        }
        return newMatrix;
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}

- 8. 生成解决方案并更正任何错误：
- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 3：测试 Matrix 类型的运算符

### 任务 1：将测试 harness 添加到解决方案

本实验的测试 harness 应用程序是一个简单的控制台应用程序，旨在测试 Matrix 类的功能。它不包含任何异常处理，以确保不会隐藏由您开发的类抛出的任何异常。

- 1. 将测试 harness 添加到解决方案。测试 harness 是一个名为 Exercise3TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab C\Ex3\Starter\Exercise3TestHarness 文件夹中。

- a. 在“解决方案资源管理器”中，右键单击“解决方案 'Module 10'”节点，指向“添加”，然后单击“现有项目”。
- b. 在“添加现有项目”对话框中，移到 E:\Labfiles\Lab 10\Lab C\Ex3\Starter\Exercise3TestHarness 文件夹，单击 Exercise3TestHarness 项目文件，然后单击“打开”。
- 2. 将 Exercise3TestHarness 项目设置为解决方案的启动项目：
- 在“解决方案资源管理器”中，右键单击 Exercise3TestHarness，然后单击“设为启动项目”。

### 任务 2：添加代码以测试 Matrix 类中的运算符

- 1. 审阅任务列表：
- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
- b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。
- 2. 打开 Program.cs 文件：
- 在“解决方案资源管理器”中，双击 Program.cs。
- 3. 审阅 Main 方法。

此方法创建两个名为 matrix1 和 matrix2 的 3x3 方阵，并用示例数据填充它们。然后该方法使用 ToString 方法将它们的内容显示到控制台。

- 4. 删除 TODO 注释：
- 删除以下代码行。

```
// TODO: Add code to test the operators in the Matrix class.
```

- 5. 添加一条语句，将消息 "Matrix 1 + Matrix 2:" 写入控制台。

您的代码应类似于以下代码示例。

```
Console.WriteLine("Matrix 1 + Matrix 2 :");
```

- 6. 添加一条语句，创建名为 matrix3 的新 Matrix 对象，并用 matrix1 和 matrix2 对象的和填充它。

您的代码应类似于以下代码示例。

```
Matrix matrix3 = matrix1 + matrix2;
```

- 7. 添加代码，将 matrix3 矩阵的内容写入控制台，后跟一个空行。
您的代码应类似于以下代码示例。

```
Console.WriteLine(matrix3.ToString());
Console.WriteLine();
```

- 8. 添加一条语句，将消息 "Matrix 1 - Matrix 2" 写入控制台。
您的代码应类似于以下代码示例。

```
Console.WriteLine("Matrix 1 - Matrix 2 :");
```

- 9. 添加代码，创建名为 matrix4 的新 Matrix 对象，并用 matrix1 和 matrix2 对象之间的差值（用 matrix1 减去 matrix2）填充它。
您的代码应类似于以下代码示例。

```
Matrix matrix4 = matrix1 - matrix2;
```

- 10. 添加代码，将 matrix4 矩阵的内容写入控制台，后跟一个空行。
您的代码应类似于以下代码示例。

```
Console.WriteLine(matrix4.ToString());
Console.WriteLine();
```

- 11. 添加一条语句，将消息 "Matrix 1 x Matrix 2." 写入控制台。
您的代码应类似于以下代码示例。

```
Console.WriteLine("Matrix 1 x 2 :");
```

- 12. 添加代码，创建名为 matrix5 的新 Matrix 对象，并用 matrix1 和 matrix2 对象的乘积填充它。
您的代码应类似于以下代码示例。

```
Matrix matrix5 = matrix1 * matrix2;
```

- 13. 添加代码，将 matrix5 矩阵的内容写入控制台，后跟一个空行。

您的代码应类似于以下代码示例。

```
Console.WriteLine(matrix5.ToString());
Console.WriteLine();
```

- 14. 生成解决方案并更正任何错误：
- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 3：使用测试 harness 测试矩阵运算符

- 1. 启动 Exercise3TestHarness 应用程序：
- 在“调试”菜单上，单击“启动不调试”。

- 2. 验证控制台输出是否正确。输出应类似于以下内容。

```
Matrix 1:
1 2 3
4 5 6
7 8 9

Matrix 2:
9 8 7
6 5 4
3 2 1

Matrix 1 + 2:
10 10 10
10 10 10
10 10 10

Matrix 1 - 2:
-8 -6 -4
-2 0 2
4 6 8

Matrix 1 x 2:
30 24 18
84 69 54
138 114 90
```

- 3. 关闭控制台窗口。

- 4. 关闭 Visual Studio：
- 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 解耦方法和处理事件

### 实验 11：解耦方法和处理事件

## 练习 1：引发和处理事件

### 任务 1：打开 Events 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio 2010：
- 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。
- 3. 打开 E:\Labfiles\Lab 11\Ex1\Starter 文件夹中的 Events 解决方案：
- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 11\Ex1\Starter 文件夹，单击 Events.sln，然后单击“打开”。

### 任务 2：创建扩展 IMeasuringDevice 接口的新接口

- 1. 在 MeasuringDevice 项目中，添加一个名为 IEventEnabledMeasuringDevice 的新接口，文件名为 IEventEnabledMeasuringDevice.cs：
- a. 在“解决方案资源管理器”中，右键单击 MeasuringDevice 项目，指向“添加”，然后单击“新建项”。
- b. 在“添加新项 - MeasuringDevice”对话框中，在“已安装的模板”下，单击“代码”，在模板列表中单击“接口”。
- c. 在“名称”框中，键入 IEventEnabledMeasuringDevice.cs，然后单击“添加”。

注：创建扩展现有接口的新接口是良好的编程实践，因为它保留了原始接口的结构，以便与预先存在的代码保持向后兼容。所有预先存在的代码都可以引用原始接口，而新代码可以引用新接口并利用任何新功能。

- 2. 修改接口定义，使 IEventEnabledMeasuringDevice 接口扩展 IMeasuringDevice 接口。

您的代码应类似于以下代码示例。

```
...
interface IEventEnabledMeasuringDevice : IMeasuringDevice
{
}
...
```

- 3. 在 IEventEnabledMeasuringDevice 接口中，使用基础 EventHandler 委托添加名为 NewMeasurementTaken 的事件。

您的代码应类似于以下代码示例。

```
...
interface IEventEnabledMeasuringDevice : IMeasuringDevice
{
    event EventHandler NewMeasurementTaken;
}
...
```

- 4. 生成应用程序以使 Microsoft IntelliSense 反映您的更改：
- 在“生成”菜单上，单击“生成解决方案”，然后更正任何错误。

### 任务 3：将 NewMeasurementTaken 事件添加到 MeasureDataDevice 类

- 1. 审阅任务列表：
- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
- b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。
- 2. 找到“TODO - 修改类定义以实现扩展接口”任务，然后双击此任务。此任务位于 MeasureDataDevice 类文件中。





- 3. 删除 TODO - 修改类定义以实现扩展接口的注释，然后修改类定义，改为实现 IEventEnabledMeasuringDevice 接口，而不再是 IMeasuringDevice 接口：

  * 在代码文件顶部的类定义中，将 IMeasuringDevice 替换为 IEventEnabledMeasuringDevice。

  你的代码应类似于以下代码示例。

```
...
public abstract class MeasureDataDevice :
    IEventEnabledMeasuringDevice, IDisposable
{
    ...
}
```

- 4. 在任务列表中，找到 TODO - 添加 NewMeasurementTaken 事件任务，然后双击此任务。此任务位于 MeasureDataDevice 类的末尾。

- 5. 删除 TODO - 添加 NewMeasurementTaken 事件的注释，然后使用与接口相同的签名声明一个名为 NewMeasurementTaken 的事件。

  你的代码应类似于以下代码示例。

```
...
// class implementation of the NewMeasurementTaken event.
public event EventHandler NewMeasurementTaken;

// TODO - Add an OnMeasurementTaken method.
...
```

- 6. 在事件下方，删除 TODO - 添加 OnMeasurementTaken 方法的注释，然后添加一个名为 OnNewMeasurementTaken 的受保护虚方法。该方法不应接受任何参数，并且返回类型为 void。MeasureDataDevice 类将使用此方法引发 NewMeasurementTaken 事件。

  你的代码应类似于以下代码示例。

```
...
// Method to raise the NewMeasurementTaken event.
protected virtual void OnNewMeasurementTaken()
{
}
} ...
```

- 7. 在 OnNewMeasurementTaken 方法中，添加代码以检查是否有 NewMeasurementTaken 事件的订阅者，如果有，则引发该事件。EventHandler 委托的签名定义了两个参数：一个 object 参数，指示引发事件的对象；以及一个 EventArgs 参数，提供传递给事件处理程序的任何其他数据。将 object 参数设置为 this，将 EventArgs 参数设置为 null。

注意：在引发事件之前检查是否有订阅者是良好的编程实践。如果事件没有订阅者，则相关委托为 null，并且如果引发事件，Microsoft .NET Framework 运行时将引发异常。

你的代码应类似于以下代码示例。

```
...
protected virtual void OnNewMeasurementTaken()
{
    if (NewMeasurementTaken != null)
        NewMeasurementTaken(this, null);
}
...
```

## 任务 4：向 MeasureDataDevice 类添加 BackgroundWorker 成员

- 1. 在任务列表中，找到 TODO - 声明用于生成数据的 BackgroundWorker 任务，然后双击此任务。此任务位于 MeasureDataDevice 类顶部附近。

- 2. 删除 TODO - 声明用于生成数据的 BackgroundWorker 的注释，然后向类中添加一个名为 dataCollector 的私有 BackgroundWorker 成员。

你的代码应类似于以下代码示例。

```
...
// BackgroundWorker member to generate measurements.
private BackgroundWorker dataCollector;

// <summary>
...
```

## 任务 5：向 MeasureDataDevice 类添加 GetMeasurements 方法

GetMeasurements 方法将初始化 dataCollector BackgroundWorker 成员以轮询新测量值，并在每次检测到新测量值时引发 NewMeasurementTaken 事件。

- 1. 在任务列表中，找到 TODO - 实现 GetMeasurements 方法任务，然后双击此任务。

- 2. 删除 TODO - 实现 GetMeasurements 方法的注释，然后向类中添加一个名为 GetMeasurements 的新方法。该方法不应接受任何参数且不返回值。你的代码应类似于以下代码示例。

```
// Add a GetMeasurements method to configure and start the
// BackgroundWorker.
private void GetMeasurements()
{
    ...
}
```

- 3. 在 GetMeasurements 方法中，添加代码以执行以下操作：

  - a. 实例化 dataCollector BackgroundWorker 成员。

  - b. 指定 dataCollector BackgroundWorker 成员支持取消。

  - c. 指定 dataCollector BackgroundWorker 成员在运行时报告进度。

提示：设置 WorkerSupportsCancellation 和 WorkerReportsProgress 属性。

你的代码应类似于以下代码示例。

```
...
private void GetMeasurements()
{
    dataCollector = new BackgroundWorker();
    dataCollector.WorkerSupportsCancellation = true;
    dataCollector.WorkerReportsProgress = true;
} ...
```

- 4. 添加以下代码以实例化一个名为 `DoWorkEventHandler` 的委托，该委托引用名为 `dataCollector_DoWork` 的方法。将该委托附加到 `dataCollector` 成员的 `DoWork` 事件属性。当引发 `DoWork` 事件时，`dataCollector` 对象将调用 `dataCollector_DoWork` 方法。

提示：使用 IntelliSense 为 `dataCollector_DoWork` 方法生成代码存根。为此，键入代码行的前半部分，直到 `+=` 运算符，然后按两次 TAB 键。Visual Studio 使用内置代码片段完成代码行并添加方法存根。每次使用 `+=` 复合赋值运算符将事件处理程序挂钩到事件时，都可以执行此操作。

```
...
dataCollector.WorkerReportsProgress = true;

dataCollector_DoWork +=
    new DoWorkEventHandler(dataCollector_DoWork);
}
...
```

- 5. 使用与上一步相同的技术，实例化一个名为 `ProgressChangedEventHandler` 的委托，该委托引用名为 `dataCollector_ProgressChanged` 的方法。将此委托附加到 `dataCollector` 成员的 `ProgressChanged` 事件属性。当引发 `ProgressChanged` 事件时，`dataCollector` 对象将调用 `dataCollector_ProgressChanged` 方法。

你的代码应类似于以下代码示例。

```
...
dataCollector_DoWork +=
    new DoWorkEventHandler(dataCollector_DoWork);

dataCollector.ProgressChanged += new
    ProgressChangedEventHandler(dataCollector_ProgressChanged);
}
...
```

- 6. 添加代码以异步启动 `dataCollector` BackgroundWorker 对象的运行。

你的代码应类似于以下代码示例。

```
...
dataCollector.ProgressChanged += new
ProgressChangedEventHandler(dataCollector_ProgressChanged);
dataCollector.RunWorkerAsync();
}
...
```

## 任务 6：实现 dataCollector_DoWork 方法

- 1. 在 GetMeasurements 方法下方，找到 dataCollector_DoWork 方法。

此方法在上一任务期间生成。它在后台线程上运行，其目的是收集和存储测量数据。

- 2. 在 dataCollector_DoWork 方法中，删除引发 NotImplementedException 异常的语句，并添加代码以执行以下操作：

  - a. 使用包含 10 个项的新整数数组实例化 dataCaptured 数组。

  - b. 定义一个初始值为零的整数 i。你将使用此变量来跟踪 dataCaptured 数组中的当前位置。

  - c. 添加一个 while 循环，该循环将运行直到 dataCollector.CancellationPending 属性为 false。

你的代码应类似于以下代码示例。

```
...
void dataCollector_DoWork(object sender, DoWorkEventArgs e)
{

dataCaptured = new int[10];
int i = 0;
while (!dataCollector.CancellationPending)
{
}
...

```

- 3. 在 while 循环中，添加代码以执行以下操作：

  - a. 调用 controller.TakeMeasurement 方法，并将结果存储在 dataCaptured 整数 i 指示的位置。controller 对象的 TakeMeasurement 方法会阻塞，直到有新测量值可用。

  - b. 更新 mostRecentCapture 属性，使其包含 dataCaptured 数组中整数 i 指示位置的值。

  - c. 如果 disposed 变量的值为 true，则终止 while 循环。此步骤确保在销毁 MeasureDataDevice 对象时停止测量收集。

你的代码应类似于以下代码示例。

```
...
while (!dataCollector.CancellationPending)
{
    dataCaptured[i] = controller.TakeMeasurement();
    mostRecentMeasure = dataCaptured[i];
    if (disposed)
    {
        break;
    }
}...
```

- 4. 向 while 循环中添加代码，在上一步添加的语句之后执行以下操作：

  - a. 检查 loggingFileWriter 属性是否为 null。

  - b. 如果 loggingFileWriter 属性不为 null，则调用 loggingFileWriter.WriteLine 方法，传递格式为 "Measurement - mostRecentMeasure" 的字符串参数，其中 mostRecentMeasure 是 mostRecentMeasure 变量的值。

注意：loggingFileWriter 属性是一个用于写入文本文件的简单 StreamWriter 对象。此属性在 StartCollecting 方法中初始化。你可以使用 WriteLine 方法向 StreamWriter 对象写入内容。

你的代码应类似于以下代码示例。





...
 break;
 }
 if (loggingFileWriter != null)
 {
 loggingFileWriter.WriteLine
 ("Measurement - {0}", mostRecentMeasure.ToString());
 }
 ...
```

- 5. 在 while 循环末尾添加一行代码，以调用 dataCollector.ReportProgress 方法，并将零作为参数传递。

ReportProgress 方法会引发 ReportProgress 事件，通常用于返回分配给 BackgroundWorker 对象的任务的百分比完成度。您可以使用 ReportProgress 事件在用户界面 (UI) 中更新进度条或时间估计值。在此示例中，因为任务将无限期运行直到被取消，您将使用 ReportProgress 事件作为机制，提示 UI 使用新测量值刷新显示。

您的代码应类似于以下代码示例。

```
...
 loggingFileWriter.WriteLine
 ("Measurement - {0}", mostRecentMeasure.ToString());
 }
 dataCollector.ReportProgress(0);
 }
 ...
```

- 6. 在 while 循环末尾添加代码以执行以下操作：
- a. 递增整数 i。
- b. 如果整数的值大于九，则将 i 重置为零。

您正在使用整数 i 作为指向 dataCaptured 数组中下一个写入位置的指针。该数组有空间存储 10 个测量值。当元素 9 被填充后，设备将从元素 0 开始覆盖数据。

您的代码应类似于以下代码示例。

```
... dataCollector.ReportProgress(0);
i++;
if (i > 9)
{
    i = 0;
}
...
```

## 任务 7：实现 dataCollector_ProgressChanged 方法

- 1. 找到 dataCollector_ProgressChanged 方法。

此方法在早期任务期间生成。当 ProgressChanged 事件引发时，它会运行。在此练习中，当 dataCollector_DoWork 方法获取并存储新测量值时，会发生此事件。

- 2. 在事件处理程序中，删除异常代码，然后调用 OnNewMeasurementTaken 方法，不传递任何参数。

OnNewMeasurementTaken 方法会引发您之前定义的 NewMeasurementTaken 事件。您将修改 UI 以订阅此事件，以便在引发该事件时，UI 可以更新显示的信息。

您的代码应类似于以下代码示例。

```
... void dataCollector_ProgressChanged(object sender,
ProgressChangedEventArgs e)
{
    OnNewMeasurementTaken();
}
...
```

## 任务 8：调用 GetMeasurements 方法以开始收集测量值

- 1. 在任务列表中，找到 "TODO - Call the GetMeasurements method" 任务，然后双击该任务。该任务位于 StartCollecting 方法中。

- 2. 删除 "TODO - Call the GetMeasurements method" 注释，并添加一行代码以调用 GetMeasurements 方法。

您的代码应类似于以下代码示例。

```
...
else
    loggingFileWriter.WriteLine("Log file status checked - Already open");
    loggingFileWriter.WriteLine("Collecting Started");
}
GetMeasurements();
}
...
```

## 任务 9：调用 CancelAsync 方法以停止收集测量值

- 1. 在任务列表中，找到 "TODO - Cancel the data collector" 任务，然后双击该任务。该任务位于 StopCollecting 方法中。

- 2. 删除 "TODO - Cancel the data collector" 注释，并添加代码以执行以下操作：
- a. 检查 dataCollector 成员不为 null。
- b. 如果 dataCollector 成员不为 null，则调用 CancelAsync 方法以停止 dataCollector BackgroundWorker 对象执行的工作。

您的代码应类似于以下代码示例。

```
... }
// Stop the data collection BackgroundWorker.
if (dataCollector != null)
{
    dataCollector.CancelAsync();
}
...
```

## 任务 10：在销毁 MeasureDataDevice 对象时释放 BackgroundWorker 对象

- 1. 在任务列表中，找到 "TODO - Dispose of the data collector" 任务，然后双击该任务。该任务位于 MeasureDataDevice 类的 Dispose 方法中。

- 2. 删除 "TODO - Dispose of the data collector" 注释，并添加代码以执行以下操作：
- a. 检查 dataCollector 成员不为 null。
- b. 如果 dataCollector 成员不为 null，则调用 Dispose 方法以释放 dataCollector 实例。

您的代码应类似于以下代码示例。

```
... }
// Dispose of the dataCollector BackgroundWorker object.
if (dataCollector != null)
{
    dataCollector.Dispose();
}
...
```

## 任务 11：更新 UI 以处理测量事件

- 1. 在任务列表中，找到 "TODO - Declare a delegate to reference NewMeasurementEvent" 任务，然后双击该任务。该任务位于 MainWindow.xaml 窗口的代码隐藏文件中。

- 2. 删除注释，并添加代码以定义名为 newMeasurementTaken 的 EventHandler 类型委托。

您的代码应类似于以下代码示例。

```
...
MeasureMassDevice device;
EventHandler newMeasurementTaken;
private void startCollecting_Click(object sender, RoutedEventArgs e)
...
```

- 3. 在 startCollecting_Click 方法中，删除注释 "TODO - use a delegate to refer to the event handler"，并添加代码，使用基于名为 device_NewMeasurementTaken 的方法的新 EventHandler 委托来初始化 newMeasurementTaken 委托。您将在下一个任务中创建 device_NewMeasurementTaken 方法。

> **注意：** 您无法使用 IntelliSense 自动生成 device_NewMeasurementTaken 方法的存根，就像在早期任务中所做的那样。

您的代码应类似于以下代码示例。

```
...
// Hook up the delegate to an event handler method.
newMeasurementTaken = new EventHandler(device_NewMeasurementTaken);
// TODO - Hook up the event handler to the event.
...
```

- 4. 在 startCollecting_Click 方法中，删除注释 "TODO - Hook up the event handler to the event"，并添加代码，将 newMeasurementTaken 委托连接到 device 对象的 NewMeasurementTaken 事件。device 对象是 MeasureMassDevice 类的实例，该类继承自 MeasureDataDevice 抽象类。

> **提示：** 要将委托连接到事件，请在事件上使用 += 复合赋值运算符。

您的代码应类似于以下代码示例。

```
...
newMeasurementTaken = new EventHandler(device_NewMeasurementTaken);
device.NewMeasurementTaken += newMeasurementTaken;
LoggingFileNameBox.Text = device.GetLoggingFile();
...
```

## 任务 12：实现 device_NewMeasurementTaken 事件处理方法

- 1. 在任务列表中，找到 "TODO - Add the device_NewMeasurementTaken event handler method to update the UI with the new measurement" 任务，然后双击该任务。

- 2. 删除注释 "TODO - Add the device_NewMeasurementTaken event handler method to update the UI with the new measurement"，并添加一个名为 device_NewMeasurementTaken 的私有事件处理方法。该方法不应返回值，但应采用以下参数：
- a. 名为 sender 的对象。
- b. 名为 e 的 EventArgs 对象。

您的代码应类似于以下代码示例。

```
...
private void device_NewMeasurementTaken(object sender, EventArgs e)
{
}
private void updateButton_Click(object sender, RoutedEventArgs e)
...
```

- 3. 在 device_NewMeasurementTaken 方法中，添加代码以检查 device 成员不为 null。如果 device 成员不为 null，则执行以下任务：
- a. 使用 device.MostRecentMeasure 属性的值更新 mostRecentMeasureBox 文本框的 Text 属性。

提示：使用 ToString 方法将 device.MostRecentMeasure 属性返回的值从整数转换为字符串。

- b. 使用 device.MetricValue 方法返回的值更新 metricValueBox 文本框的 Text 属性。
- c. 使用 device.ImperialValue 方法返回的值更新 imperialValueBox 文本框的 Text 属性。
- d. 将 rawDataValues.ItemsSource 属性重置为 null。
- e. 将 rawDataValues.ItemsSource 属性设置为 device.GetRawData 方法返回的值。





注意：最后两个步骤都是必需的，以确保原始数据框在 Windows Presentation Foundation (WPF) 窗口上使用的数据绑定机制能正确更新显示。

你的代码应类似于以下代码示例。

```
void device_NewMeasurementTaken(object sender, EventArgs e)
{
    if (device != null)
    {
        mostRecentMeasureBox.Text =
            device.MostRecentMeasure.ToString();
        metricValueBox.Text = device.MetricValue().ToString();
        ImperialValueBox.Text = device.ImperialValue().ToString();
        rawDataValues.ItemsSource = null;
        rawDataValues.ItemsSource = device.GetRawData();
    }
}
```

### 任务 13：断开事件处理程序

- 1. 在任务列表中，找到“TODO - 断开事件处理程序”任务，然后双击该任务。此任务位于 stopCollecting_Click 方法中，该方法在用户单击“停止收集”按钮时运行。
- 2. 删除“TODO - 断开事件处理程序”注释，并添加代码以将 newMeasurementTaken 事件委托从 device.NewMeasurementTaken 事件中断开。

提示：要从事件中断开委托，请在事件上使用 -= 复合赋值运算符。

你的代码应类似于以下代码示例。

```
device.StopCollecting();
device.NewMeasurementTaken -= newMeasurementTaken;
```

### 任务 14：测试解决方案

- 1. 生成项目并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。
- 2. 启动应用程序：
  - * 在“调试”菜单上，单击“开始调试”。
- 3. 单击“开始收集”，并验证测量值开始在原始数据框中出现。

应用程序使用的 MeasureMassDevice 对象采集公制测量值并将其存储，然后引发 NewMeasurementTaken 事件。该事件调用代码，使用最新信息更新 UI。继续观察原始数据列表框，以查看缓冲区填充数据并开始覆盖早期值。

- 4. 单击“停止收集”，并验证 UI 不再更新。
- 5. 再次单击“开始收集”。验证原始数据列表框已清除，并且新的测量数据已被捕获并显示。
- 6. 单击“停止收集”。
- 7. 关闭应用程序，然后返回到 Visual Studio。

## 练习 2：使用 Lambda 表达式指定代码

### 任务 1：打开 Events 解决方案

- * 在 E:\Labfiles\Lab 11\Ex2\Starter 文件夹中打开 Events 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 11\Ex2\Starter 文件夹，单击 Events.sln，然后单击“打开”。

注意：Ex2 文件夹中的 Events 解决方案在功能上与你在练习 1 中完成的代码相同；但是，它包含一个更新的任务列表，以使你能够完成此练习。

### 任务 2：定义新的 EventArgs 类以支持心跳事件

- 1. 在 MeasuringDevice 项目中，添加名为 HeartBeatEvent.cs 的新代码文件：
  - a. 在解决方案资源管理器中，右键单击 MeasuringDevice 项目，指向“添加”，然后单击“新建项”。
  - b. 在“添加新项 - MeasuringDevice”对话框中，在模板列表中单击“代码文件”。
  - c. 在“名称”框中，键入 HeartBeatEvent，然后单击“添加”。
- 2. 在代码文件中，添加 using 指令以将 System 命名空间引入作用域。

你的代码应类似于以下代码示例。

```
using System;
```

- 3. 在 MeasuringDevice 命名空间中定义名为 HeartBeatEventArgs 的新类。该类应扩展 EventArgs 类。

> 注意：自定义事件参数类可以包含任意数量的属性；这些属性在引发事件时存储信息，从而使事件处理程序在处理事件时能够接收特定于事件的信息。

你的代码应类似于以下代码示例。

```
...
namespace MeasuringDevice
{
    public class HeartBeatEventArgs : EventArgs
    {
    }
}
```

- 4. 在 HeartBeatEventArgs 类中，添加名为 TimeStamp 的只读自动 DateTime 属性。

你的代码应类似于以下代码示例。

```
...
public class HeartBeatEventArgs : EventArgs
{
    public DateTime TimeStamp { get; private set; }
}
...
```

- 5. 向 HeartBeatEventArgs 类添加构造函数。构造函数不应接受任何参数，并将 TimeStamp 属性初始化为构造类时的日期和时间。构造函数还应扩展基类构造函数。

你的代码应类似于以下代码示例。

```
public class HeartBeatEventArgs : EventArgs
{
    ...
    public HeartBeatEventArgs()
        : base()
    {
        this.TimeStamp = DateTime.Now;
    }
}
```

### 任务 3：声明新的委托类型

- 在 HeartBeatEventArgs 类下方，声明名为 HeartBeatEventHandler 的公共委托类型。该委托应引用不返回值但具有以下参数的方法：
  - a. 名为 sender 的 object 参数。
  - b. 名为 args 的 HeartBeatEventArgs 参数。

你的代码应类似于以下代码示例。

```
// Delegate defining the HeartBeat event signature.
public delegate void HeartBeatEventHandler
    (object sender, HeartBeatEventArgs args);
...
```

### 任务 4：更新 IEventEnabledMeasuringDevice 接口

- 1. 在任务列表中，找到“TODO - 在接口中定义新事件”任务，然后双击该任务。此任务位于 IEventEnabledMeasuringDevice 接口中：
  - a. 如果任务列表不可见，在“视图”菜单上单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。
  - c. 双击“TODO - 在接口中定义新事件”任务。
- 2. 删除此注释，并向接口添加名为 HeartBeat 的事件。该事件应指定订阅者使用 HeartBeatEventHandler 委托类型来指定引发事件时要运行的方法。

你的代码应类似于以下代码示例。

```
// Event that fires every heartbeat.
event HeartBeatEventHandler HeartBeat;

// TODO - Define the HeartBeatInterval property in the interface.
...
```

- 3. 删除“TODO - 在接口中定义 HeartBeatInterval 属性”注释，然后向接口添加名为 HeartBeatInterval 的只读整数属性。

你的代码应类似于以下代码示例。

```
// Read-only heartbeat interval - set in constructor.
int HeartBeatInterval { get; }
...
```

### 任务 5：将 HeartBeat 事件和 HeartBeatInterval 属性添加到 MeasureDataDevice 类

- 1. 在任务列表中，找到“TODO - 添加 HeartBeatInterval 属性”任务，然后双击该任务。此任务位于 MeasureDataDevice 类中。
- 2. 删除“TODO - 添加 HeartBeatInterval 属性”注释，并添加名为 heartBeatIntervalTime 的受保护整数成员。

你的代码应类似于以下代码示例。

```
// Heartbeat interval in milliseconds.
protected int heartBeatIntervalTime;
// TODO - Add the HeartBeat event.
...
```

- 3. 添加代码以实现 IEventEnabledMeasuringDevice 接口定义的公共整数属性 HeartBeatInterval。当调用 get 访问器方法时，该属性应返回 heartBeatIntervalTime 成员的值。该属性应具有私有 set 访问器方法，以便构造函数可以设置该属性。

你的代码应类似于以下代码示例。

```
protected int heartBeatIntervalTime;
public int HeartBeatInterval
{
    get
    { return heartBeatIntervalTime;
    }
}
// TODO - Add the HeartBeat event.
...
```

- 4. 删除“TODO - 添加 HeartBeat 事件”注释，并添加 IEventEnabledMeasuringDevice 接口定义的 HeartBeat 事件。

你的代码应类似于以下代码示例。

```
// Event that fires every heartbeat
public event HeartBeatEventHandler HeartBeat;
// TODO - Add the OnHeartBeat method to fire the event.
...
```





- 5. 删除“添加 OnHeartBeat 方法以触发事件”的 TODO 注释，并添加一个名为 OnHeartBeat、不带参数的 protected virtual void 方法。

你的代码应类似于以下代码示例。

```
///
/// Overridable method to fire the OnHeartBeat event.
protected virtual void OnHeartBeat()
{
}

// TODO - Declare the BackgroundWorker to generate the heartbeat.
...
```

- 6. 在 OnHeartBeat 方法中，添加代码以执行以下操作：
- a. 检查 HeartBeat 事件是否有任何订阅者。
- b. 如果事件有订阅者，则触发该事件，将当前对象和 HeartBeatEventArgs 对象的新实例作为参数传递。

你的代码应类似于以下代码示例。

```
...
protected virtual void OnHeartBeat()
{
    if (HeartBeat != null)
    {
        HeartBeat(this, new HeartBeatEventArgs());
    }
}
...
```

## 任务 6：使用 BackgroundWorker 对象生成心跳

- 1. 删除“声明用于生成心跳的 BackgroundWorker”的 TODO 注释，然后定义一个名为 heartBeatTimer 的私有 BackgroundWorker 对象。

你的代码应类似于以下代码示例。

```
...
// Background worker object to host the heartbeat thread.
private BackgroundWorker heartBeatTimer;
```

```
// TODO - Create a method to configure the BackgroundWorker by using
// Lambda Expressions.
...
```

- 2. 删除“使用 Lambda 表达式配置 BackgroundWorker 的方法”的 TODO 注释，并声明一个名为 StartHeartBeat、不接受参数且不返回值的私有方法。

你的代码应类似于以下代码示例。

```
...
// Start the BackgroundWorker that fires the heartbeat.
private void StartHeartBeat()
{
}
...
```

- 3. 在 StartHeartBeat 方法中，添加代码以执行以下操作：
- a. 实例化 heartBeatTimer BackgroundWorker 对象。
- b. 配置 heartBeatTimer 对象以支持取消。
- c. 配置 heartBeatTimer 对象以支持进度通知。

你的代码应类似于以下代码示例。

```
...
private void StartHeartBeat()
{
 heartBeatTimer = new BackgroundWorker();
 heartBeatTimer.WorkerSupportsCancellation = true;
 heartBeatTimer.WorkerReportsProgress = true;
}
...
```

- 4. 使用 Lambda 表达式为 heartBeatTimer 的 DoWork 事件添加处理程序，以定义要执行的操作。Lambda 表达式应接受两个参数（使用名称 o 和 args）。在 Lambda 表达式体中，添加一个不断迭代的 while 循环，并包含代码以执行以下操作：
- a. 使用静态 Thread.Sleep 方法使当前线程休眠 HeartBeatInterval 属性指示的时间长度。
- b. 检查 disposed 属性的值。如果值为 true，则终止循环。
- c. 调用 heartBeatTimer.ReportProgress 方法，将零作为参数传递。

**注意：** 使用 += 复合赋值运算符指定该方法将处理 DoWork 事件，定义 Lambda 表达式的签名，然后使用 => 运算符表示 Lambda 表达式体的开始。

你的代码应类似于以下代码示例。

```
...
heartBeatTimer.WorkerReportsProgress = true;
heartBeatTimer.DoWork += (o, args) =>
{
    while (true)
    {
        Thread.Sleep(HeartBeatInterval);

        if (disposed)
        {
            break;
        }
        heartBeatTimer.ReportProgress(0);
    }
};
...
```

- 5. 使用另一个 Lambda 表达式为 heartBeatTimer 的 ReportProgress 事件添加处理程序，以创建方法体。在 Lambda 表达式体中，添加代码以调用 OnHeartBeat 方法，该方法将触发 HeartBeat 事件。

你的代码应类似于以下代码示例。

```
...
    heartBeatTimer.ReportProgress(0);
};
heartBeatTimer.ProgressChanged += (o, args) =>
{
    OnHeartBeat();
};
...
```

- 6. 在 StartHeartBeat 方法的末尾，添加一行代码以异步启动 heartBeatTimer BackgroundWorker 对象。

你的代码应类似于以下代码示例。

```
...
 heartBeatTimer.ProgressChanged += (o, args) =>
 {
 OnHeartBeat();
 };
 heartBeatTimer.RunWorkerAsync();
 ...
```

## 任务 7：当 MeasureDataDevice 对象开始运行时调用 StartHeartBeat 方法

- 1. 在任务列表中，找到“从 StartCollecting 方法调用 StartHeartBeat()”任务，然后双击此任务。此任务位于 StartCollecting 方法中。
- 2. 删除此注释，并添加一行代码以调用 StartHeartBeat 方法。

你的代码应类似于以下代码示例。

```
...
 loggingFileWriter.WriteLine("Collecting Started");
 }
 StartHeartBeat();
 GetMeasurements();
 ...
```

## 任务 8：销毁 MeasureDataDevice 对象时释放 heartBeatTimer BackgroundWorker 对象

- 1. 在任务列表中，找到“释放 heartBeatTimer BackgroundWorker”任务，然后双击此任务。此任务位于 Dispose 方法中。
- 2. 删除注释并添加代码以检查 heartBeatTimer BackgroundWorker 对象是否不为 null。如果 heartBeatTimer 对象不为 null，则调用 BackgroundWorker 对象的 Dispose 方法。

你的代码应类似于以下代码示例。

```
...
if (dataCollector != null)
{
    dataCollector.Dispose();
}

if (heartBeatTimer != null)
{
    heartBeatTimer.Dispose();
}
...

```

你现在已使用 Lambda 表达式更新了 MeasureDataDevice 抽象类以实现事件处理程序。为了使应用程序能够从这些更改中受益，你必须修改扩展 MeasureDataDevice 类的 MeasureMassDevice 类。

## 任务 9：更新 MeasureMassDevice 类的构造函数

- 1. 打开 MeasureMassDevice 类文件：
  - • 在解决方案资源管理器的 MeasuringDevice 项目中，双击 MeasureMassDevice.cs。
- 2. 在类的开头，修改构造函数签名以接受一个名为 heartBeatInterval 的其他整数值。

你的代码应类似于以下代码示例。

```
...
public MeasureMassDevice
(Units deviceUnits, string logFileName, int heartBeatInterval)
{
    unitsToUse = DeviceUnits;
    measurementType = DeviceType.MASS;
    loggingFileName = LogFileName;
}
...

```

- 3. 修改构造函数体以将 HeartBeatInterval 成员的值存储在 heartBeatInterval 成员中。

你的代码应类似于以下代码示例。

```
...
    loggingFileName = LogFileName;
    heartBeatIntervalTime = heartBeatInterval;
}
...
```

- 4. 在现有构造函数下方，删除“添加调用前一个构造函数的链式构造函数”的 TODO 注释，并添加一个接受以下参数的第二个构造函数：
- a. 一个名为 deviceUnits 的 Units 实例。
- b. 一个名为 logFileName 的 string 实例。

你的代码应类似于以下代码示例。

```
...
public MeasureMassDevice(Units deviceUnits, string logFileName) {
...
```

- 5. 修改新构造函数以隐式调用现有构造函数。将 1000 作为 heartBeatInterval 参数值传递。

你的代码应类似于以下代码示例。

```
...
public MeasureMassDevice(Units deviceUnits, string logFileName)
    : this(deviceUnits, logFileName, 1000) {
...
```

## 任务 10：在 UI 中处理 HeartBeat 事件

- 1. 在任务列表中，找到“在 UI 中使用 Lambda 表达式处理 HeartBeat 事件”任务，然后双击该任务。此任务位于 Monitor 项目中 MainWindow 窗口代码隐藏文件的 startCollecting_Click 方法中。
- 2. 删除注释，并添加一个 Lambda 表达式来处理 device.HeartBeat 事件。Lambda 表达式应接受两个参数（将它们命名为 o 和 args）。在 Lambda 表达式体中，添加代码以



## 任务 11：测试解决方案

update the heartBeatTimeStamp label with the text ‘HeartBeat Timestamp: timestamp’ where timestamp is the value of the args.TimeStamp property.

Hint: Set the Content property of a label to modify the text that the label displays.

Your code should resemble the following code example.

```
...
device.HeartBeat += (o, args) =>
{
    heartBeatTimeStamp.Content =
        string.Format("HeartBeat Timestamp: {0}", args.TimeStamp);
};
...
```

- 1. Build the project and correct any errors:
  - On the Build menu, click Build Solution.

- 2. Start the application:
  - On the Debug menu, click Start Debugging

- 3. Click Start Collecting, and verify that values begin to appear as before. Also note that the HeartBeat Timestamp value now updates once per second.

- 4. Click Stop Collecting, and verify that the RawData list box no longer updates. Note that the timestamp continues to update, because your code does not terminate the timestamp heartbeat when you stop collecting.

- 5. Click Dispose Object, and verify that the timestamp no longer updates.

- 6. Close the application, and then return to Visual Studio.

- 7. Close Visual Studio:
  - In Visual Studio, on the File menu, click Exit.

## 使用集合和构建泛型类型

### 实验室 A：使用集合

## 练习 1：通过缓存数据优化方法

## 任务 1：打开 Collections 解决方案

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.

- 2. Open Microsoft Visual Studio 2010:
  - Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.

- 3. Open the Collections solution in the E:\\Labfiles\\Lab 12\\Lab A\\Ex1\\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\\Labfiles\\Lab 12\\Lab A\\Ex1\\Starter folder, click Collections.sln, and then click Open.

## 任务 2：修改 Gauss 类以实现记忆化模式

- 1. In the TestHarness project, display the MainWindow.xaml window:
  - In Solution Explorer, expand the TestHarness project, and then double-click MainWindow.xaml.

The MainWindow window implements a simple test harness to enable you to test the method that you will use to perform Gaussian elimination. This is a Windows® Presentation Foundation (WPF) application that enables a user to enter the coefficients for four simultaneous equations that consist of four variables (w, x, y, and z). It then uses Gaussian elimination to find a solution for these equations. The results are displayed in the lower part of the screen.

- 2. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

- 3. In the task list, locate the TODO - Add a static Hashtable task, and then double-click this task.

This task is located in the GaussianElimination project, in the Gauss class.

- 4. At the top of the Gauss.cs file, at the end of the list of using statements, add a statement to bring the System.Collections namespace into scope.

Your code should resemble the following code example.

```
...
using System.Text;
using System.Collections;
namespace GaussianElimination
...
```

- 5. Remove the comment, and then add code to define a static Hashtable object named results.

Your code should resemble the following code example.

```
...
public static class Gauss
{
    static Hashtable results;

    /// <summary>
    ...
}
...
```

- 6. At the beginning of the SolveGaussian method, before the statements that create a deep copy of the parameters, add code to ensure that the results Hashtable object is initialized. Create a new instance of this object if it is currently null.

Your code should resemble the following code example.

```
...
public static double[] SolveGaussian
    (double[,] coefficients, double[] rhs)
{
    if (results == null)
    {
        results = new Hashtable();
    }
}
...
```

- 7. Add code to generate a hash key that is based on the method parameters by performing the following tasks:
  - a. Define a new StringBuilder object named hashString.
  - b. Iterate through the coefficients array, and append each value in the array to the hashString StringBuilder object.
  - c. Iterate through the rhs array, and append each value in the array to the hashString StringBuilder object.
  - d. Define a new string object named hashValue, and initialize it to the value that the hashString.ToString method returns.

Hint: This procedure generates a hash key by simply concatenating the values that are passed into the method. You can use more advanced hashing algorithms to generate better hashes. The System.Security.Cryptography namespace includes many classes that you can use to implement hashing.

Your code should resemble the following code example.

```
...
public static double[] SolveGaussian
(double[] coefficients, double[] rhs)
{
    ...
    StringBuilder hashString = new StringBuilder();
    foreach (double coefficient in coefficients)
    {
        hashString.Append(coefficient);
    }
    foreach (double value in rhs)
    {
        hashString.Append(value);
    }
    string hashValue = hashString.ToString();
    ...
}
...
```

- 8. Add code to check whether the results object already contains a key that has the value in the hashValue string. If it does, return the value that is stored in the Hashtable collection class that corresponds to the hashValue key. If the results object does not contain the hashValue key, the method should use the existing logic in the method to perform the calculation.

> Hint: A HashTable object stores and returns values as objects. You must cast the value that is returned from a HashTable object to the appropriate type before you work with it. In this case, cast the returned value to an array of double values.

Your code should resemble the following code example.

```
...
public static double[] SolveGaussian
    (double[,] coefficients, double[] rhs)
{
    ...
    string hashValue = hashString.ToString();
    if (results.Contains(hashValue))
    {
        return (double[])results[hashValue];
    }
    else
    {
        // Make a deep copy of the parameters
        ...
        return rhsCopy;
    }
}
...
```

- 9. In the task list, locate the TODO - Store the result of the calculation in the Hashtable task, and then double-click this task.

This task is located near the end of the SolveGaussian method.

- 10. Remove the comment, and then add code to the method to store the rhsCopy array in the HashTable object, specifying the hashValue object as the key.

Your code should resemble the following code example.

```
...
public static double[] SolveGaussian
    (double[][] coefficients, double[][] rhs)
{
    ...
    else
    {
        ...
        System.Threading.Thread.Sleep(5000);
        results.Add(hashValue, rhsCopy);
        return rhsCopy;
    }
}
...
```

## 任务 3：测试解决方案

- 1. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

- 2. Run the application:
  - On the Debug menu, click Start Without Debugging.

- 3. In the MainWindow window, enter the following equations, and then click Solve:

Note: Enter a value of zero in the corresponding text if no value is specified for w, x, y, or z in the equations below.

- 2w + x - y + z = 8
- -3w - x + 2y + z = -11
- -2w + x - 2y = -3
- 3w - x + 2y - 2z = -5

Observe that the operation takes approximately five seconds to complete.

- 4. Verify that the following results are displayed:
  - w = 4
  - x = -17
  - y = -11
  - z = 6

- 5. Modify the third equation to match the following equation, and then click Solve again:
  - -2w + x - 2y + 3z = -3

Observe that this operation also takes approximately five seconds to complete.

- 6. Verify that the following results are displayed:
  - w = -2
  - x = 25
  - y = 7
  - z = -6

- 7. Undo the change to the third equation so that all of the equations match those in Step 3, and then click Solve. Observe that this time, the operation takes much less time to complete because it uses the solution that was generated earlier.

- 8. Close the application, and then close Visual Studio:
  - In Visual Studio, on the File menu, click Exit.





## 使用集合和构建泛型类型

## 实验 B：构建泛型类型

## 练习 1：定义泛型接口

### 任务 1：打开 GenericTypes 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后再次单击“Microsoft Visual Studio 2010”。
- 3. 从 E:\Labfiles\Lab 12\Lab B\Snippets 文件夹导入代码片段：
  - a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
  - b. 在“代码片段管理器”对话框中，在“语言”下拉列表框中，选择“Visual C#”。
  - c. 单击“添加”。
  - d. 在“代码片段目录”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Snippets 文件夹，然后单击“选择文件夹”。
  - e. 在“代码片段管理器”对话框中，单击“确定”。
- 4. 打开 E:\Labfiles\Lab 12\Lab B\Ex1\Starter 文件夹中的 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex1\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

### 任务 2：定义泛型 IBinaryTree 接口

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示的是“用户任务”，在下拉列表框中单击“注释”。
- 2. 在任务列表中，找到“TODO - 定义 IBinaryTree 接口”任务，然后双击该任务。该任务位于 IBinaryTree.cs 文件中。
- 3. 在 BinaryTree 命名空间中，定义一个名为 IBinaryTree 的新公共泛型接口。此接口应采用名为 TItem 的单个类型参数。指定该类型参数必须实现泛型 IComparable 接口。

你的代码应类似于以下代码示例。

```csharp
namespace BinaryTree
{
    public interface IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
    }
}
```

- 4. 在 IBinaryTree 接口中，定义以下公共方法：
  - a. 一个 Add 方法，它接受名为 newItem 的 TItem 对象作为参数，且不返回值。
  - b. 一个 Remove 方法，它接受名为 itemToRemove 的 TItem 对象作为参数，且不返回值。
  - c. 一个 WalkTree 方法，它不接受参数，且不返回值。

你的代码应类似于以下代码示例。

```csharp
namespace BinaryTree
{
    public interface IBinaryTree<TItem>
    where TItem : IComparable<TItem>
    {
        void Add(TItem newItem);
        void Remove(TItem itemToRemove);
        void WalkTree();
    }
}
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 2：实现泛型接口

### 任务 1：打开 GenericTypes 解决方案

**注意：** 仅在无法完成练习 1 时才执行此任务。如果已成功定义 IBinaryTree 接口，请直接继续执行 **任务 2：创建 Tree 类**。

- 打开 E:\Labfiles\Lab 12\Lab B\Ex2\Starter 文件夹中的 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex2\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

### 任务 2：创建 Tree 类

- 1. 在 BinaryTree 项目中，添加一个名为 Tree 的新类：
  - a. 在“解决方案资源管理器”中，右键单击 BinaryTree 项目，指向“添加”，然后单击“类”。
  - b. 在“添加新项 - BinaryTree”对话框中，在“名称”框中键入 Tree，然后单击“添加”。
- 2. 修改 Tree 类定义。此类应为公共泛型类，采用名为 TItem 的单个类型参数并实现 IBinaryTree 接口。TItem 类型参数必须实现泛型 IComparable 接口。

你的代码应类似于以下代码示例。

```csharp
namespace BinaryTree
{
    public class Tree<TItem> : IBinaryTree<TItem>
        where TItem : IComparable<TItem>
    {
    }
}
```

- 3. 向 Tree 类添加以下自动实现的属性：
  - a. 一个名为 `NodeData` 的 `TItem` 属性。
  - b. 一个名为 `LeftTree` 的泛型 `Tree<TItem>` 属性。
  - c. 一个名为 `RightTree` 的泛型 `Tree<TItem>` 属性。

你的代码应类似于以下代码示例。

```csharp
public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
{
    public TItem NodeData { get; set; }

    public Tree<TItem> LeftTree { get; set; }

    public Tree<TItem> RightTree { get; set; }
}
```

- 4. 向 `Tree` 类添加一个公共构造函数。构造函数应采用名为 `nodeValue` 的单个 `TItem` 参数。构造函数应使用 `nodeValue` 参数初始化 `NodeData` 成员，然后将 `LeftTree` 和 `RightTree` 成员设置为 null。

你的代码应类似于以下代码示例。

```csharp
public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
{
    ...

    public Tree(TItem nodeValue)
    {
        this.NodeData = nodeValue;
        this.LeftTree = null;
        this.RightTree = null;
    }

    ...
}
```

- 5. 在构造函数之后，定义一个名为 `Add` 的方法。此方法应接受 `TItem` 对象作为参数，但不返回值。

```csharp
public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
{
    ...
    public Tree(TItem nodeValue)
    {
        this.NodeData = nodeValue;
        this.LeftTree = null;
        this.RightTree = null;
    }

    public void Add(TItem newItem)
    {
    }
}
```

- 6. 在 Add 方法中，添加代码以通过执行以下任务将 newItem 对象插入到树的适当位置：
  - a. 比较 newItem 对象的值与 NodeData 属性的值。两项均实现 IComparable 接口，因此使用 NodeData 属性的 CompareTo 方法。如果两项值相同，CompareTo 方法返回零；如果 NodeData 属性的值大于 newItem 对象的值，则返回正值；如果 NodeData 属性的值小于 newItem 对象的值，则返回负值。
  - b. 如果 newItem 对象的值小于 NodeData 属性的值，则执行以下操作以将 newItem 对象插入到左子树中：
    - i. 如果 LeftTree 属性为 null，则对其进行初始化并将 newItem 对象传递给构造函数。
    - ii. 如果 LeftTree 属性不为 null，则递归调用 LeftTree 属性的 Add 方法，并将 newItem 对象作为参数传递。
  - c. 如果 newItem 对象的值大于或等于 NodeData 属性的值，则执行以下操作以将 newItem 对象插入到右子树中：
    - i. 如果 RightTree 属性为 null，则对其进行初始化并将 newItem 对象的值传递给构造函数。
    - ii. 如果 RightTree 属性不为 null，则递归调用 RightTree 属性的 Add 方法，并将 newItem 对象作为参数传递。

你的代码应类似于以下代码示例。

```csharp
public void Add(TItem newItem)
{
    TItem currentNodeValue = this.NodeData;

    // Check if the item should be inserted in the left tree.
    // (currentNodeValue.CompareTo(newItem) > 0)
    {
        // Is the left tree null?
        if (this.LeftTree == null)
        {
            this.LeftTree = new Tree<TItem>(newItem);
        }
        else // Call the Add method recursively.
        {
            this.LeftTree.Add(newItem);
        }
    }
    else // Insert in the right tree.
    {
        // Is the right tree null?
        if (this.RightTree == null)
        {
            this.RightTree = new Tree<TItem>(newItem);
        }
        else // Call the Add method recursively.
        {
            this.RightTree.Add(newItem);
        }
    }
}
```

- 7. 在 Add 方法之后，添加另一个名为 WalkTree 的公共方法，该方法不接受任何参数且不返回值。

你的代码应类似于以下代码示例。

```csharp
public class Tree<TItem> : IBinaryTree<TItem>
    where TItem : IComparable<TItem>
{
    ...

    public void Add(TItem newItem)
    {
    }
}
```



public void WalkTree()
{
    // Recursive descent of the left tree.
    if (this.LeftTree != null)
    {
        this.LeftTree.WalkTree();
    }

    Console.WriteLine(this.NodeData.ToString());

    // Recursive descent of the right tree.
    if (this.RightTree != null)
    {
        this.RightTree.WalkTree();
    }
}

- 8. 在 WalkTree 方法中，添加按序访问树中每个节点并显示每个节点所持值的代码，具体步骤如下：
  - a. 如果 LeftTree 属性的值不为 null，则在 LeftTree 属性上递归调用 WalkTree 方法。
  - b. 使用 Console.WriteLine 语句将 NodeData 属性的值显示到控制台。
  - c. 如果 RightTree 属性的值不为 null，则在 RightTree 属性上递归调用 WalkTree 方法。

- 你的代码应类似于以下代码示例。

```csharp
public void WalkTree()
{
    // Recursive descent of the left tree.
    if (this.LeftTree != null)
    {
        this.LeftTree.WalkTree();
    }

    Console.WriteLine(this.NodeData.ToString());

    // Recursive descent of the right tree.
    if (this.RightTree != null)
    {
        this.RightTree.WalkTree();
    }
}
```

- 9. 在 WalkTree 方法之后，添加 Remove 方法以从树中删除一个值，如以下代码示例所示。你不需要完全理解此方法的工作原理，因此可以手动输入此代码，或使用 Mod12Remove 代码片段。

```csharp
public void Remove(TItem itemToRemove)
{
    // Cannot remove null.
    if (itemToRemove == null)
    {
        return;
    }

    // Check if the item could be in the left tree.
    if (this.NodeData.CompareTo(itemToRemove) > 0
        && this.LeftTree != null)
    {
        // Check the left tree.
        // Check 2 levels down the tree - cannot remove
        // 'this', only the LeftTree or RightTree properties.
        if (this.LeftTree.NodeData.CompareTo(itemToRemove) == 0)
        {
            // The LeftTree property has no children - set the
            // LeftTree property to null.
            if ((this.LeftTree.LeftTree == null)
                && this.LeftTree.RightTree == null)
            {
                this.LeftTree = null;
            }
            else // Remove LeftTree.
            {
                RemoveNodeWithChildren(this.LeftTree);
            }
        }
        else // Keep looking - call the Remove method recursively.
        {
            this.LeftTree.Remove(itemToRemove);
        }
    }
    else
    {
        // Keep looking - call the Remove method recursively.
        this.LeftTree.Remove(itemToRemove);
    }

    // Check if the item could be in the right tree?
    if (this.NodeData.CompareTo(itemToRemove) < 0
        && this.RightTree != null)
    {
        // Check the right tree.
        // Check 2 levels down the tree - cannot remove
        // 'this', only the LeftTree or RightTree properties.
        if (this.RightTree.NodeData.CompareTo(itemToRemove) == 0)
        {
            // The RightTree property has no children - set the
            // RightTree property to null.
            if (this.RightTree.LeftTree == null
                && this.RightTree.RightTree == null)
            {
                this.RightTree = null;
            }
            else // Remove the RightTree.
            {
                RemoveNodeWithChildren(this.RightTree);
            }
        }
        else
        {
            // Keep looking - call the Remove method recursively.
            this.RightTree.Remove(itemToRemove);
        }
    }
    // This will only apply at the root node.
    if (this.NodeData.CompareTo(itemToRemove) == 0)
    {
        // No children - do nothing, a tree must have at least
        // one node.
        if ((this.LeftTree == null && this.RightTree == null))
        {
            return;
        }

        else // The root node has children.
        {
            RemoveNodeWithChildren(this);
        }
    }
}
```

- • 若要使用代码片段，请键入 Mod12Remove，然后按两次 TAB 键。

- 10. 在 Remove 方法之后，添加 RemoveNodeWithChildren 方法以从树中删除包含子节点的节点，如以下代码示例所示。此方法由 Remove 方法调用。同样，你不需要理解此代码的工作原理，因此可以手动输入此代码，或使用 Mod12RemoveNodeWithChildren 代码片段。

```csharp
private void RemoveNodeWithChildren<TItem>(Tree<TItem> node)
{
    // Check whether the node has children.
    if (node.LeftTree == null && node.RightTree == null)
    {
        throw new ArgumentException("Node has no children");
    }
    // The tree node has only one child - replace the
    // tree node with its child node.
    if (node.LeftTree == null ^ node.RightTree == null)
    {
        if (node.LeftTree == null)
        {
            node.CopyNodeToThis(node.RightTree);
        }
        else
        {
            node.CopyNodeToThis(node.LeftTree);
        }
    }
    else
    {
        // The tree node has two children - replace the tree node's value
        // with its "in order successor" node value and then remove the
        // in order successor node.
        {
            // Find the in order successor - the leftmost descendant of
            // its RightTree node.
            Tree<TItem> successor = GetLeftMostDescendant(node.RightTree);
            // Copy the node value from the in order successor.
            node.NodeData = successor.NodeData;
            // Remove the in order successor node.
            if (node.RightTree.RightTree == null &&
                node.RightTree.LeftTree == null)
            {
                node.RightTree = null; // The successor node had no
                // children.
            }
            else
            {
                node.RightTree.Remove(successor.NodeData);
            }
        }
    }
}
```

- • 若要使用代码片段，请键入 Mod12RemoveNodeWithChildren，然后按两次 TAB 键。

- 11. 在 RemoveNodeWithChildren 方法之后，添加 CopyNodeToThis 方法，如以下代码示例所示。RemoveNodeWithChildren 方法调用此方法以将另一个节点的属性值复制到当前节点。你可以手动输入此代码，或使用 Mod12CopyNodeToThis 代码片段。

```csharp
private void CopyNodeToThis(Tree<TItem> node)
{
    this.NodeData = node.NodeData;
    this.LeftTree = node.LeftTree;
    this.RightTree = node.RightTree;
}
```

- • 若要使用代码片段，请键入 Mod12CopyNodeToThis，然后按两次 TAB 键。

- 12. 在 CopyNodeToThis 方法之后，添加 GetLeftMostDescendant 方法，如以下代码示例所示。RemoveNodeWithChildren 方法也调用此方法以检索树节点的最左侧后代节点。你可以手动输入此代码，或使用 Mod12GetLeftMostDescendant 代码片段。

```csharp
private Tree<TItem> GetLeftMostDescendant(Tree<TItem> node)
{
    while (node.LeftTree != null)
    {
        node = node.LeftTree;
    }
    return node;
}
```

- • 若要使用代码片段，请键入 Mod12GetLeftMostDescendant，然后按两次 TAB 键。

- 13. 生成解决方案并更正任何错误：
  - • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 3：为 BinaryTree 项目实现测试 harness

### 任务 1：打开 GenericTypes 解决方案

注意：仅在你无法完成练习 2 时才执行此任务。如果你已成功定义 IBinaryTree 接口并生成 Tree 类，请直接转到任务 3：完成测试 harness。

- 在 E:\Labfiles\Lab 12\Lab B\Ex3\Starter 文件夹中打开 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，定位到 E:\Labfiles\Lab 12\Lab B\Ex3\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

### 任务 2：导入 TestHarness 项目

注意：仅在你成功完成练习 2 时才执行此任务。

- 1. 将 E:\Labfiles\Lab 12\Lab B\Ex3\Starter\TestHarness 文件夹中的 TestHarness 项目导入到 GenericTypes 解决方案中：
  - a. 在 Visual Studio 中，在“解决方案资源管理器”中，右键单击“解决方案 'GenericTypes' (1 个项目)”，指向“添加”，然后单击“现有项目”。
  - b. 在“添加现有项目”对话框中，定位到 E:\Labfiles\Lab 12\Lab B\Ex3\Starter\TestHarness 文件夹，单击 TestHarness.csproj，然后单击“打开”。
- 2. 在 TestHarness 项目中，更新对 BinaryTree 项目的引用：
  - a. 在“解决方案资源管理器”中，在 TestHarness 项目中，展开“引用”，右键单击 BinaryTree，然后单击“删除”。
  - b. 右键单击“引用”，然后单击“添加引用”。
  - c. 在“添加引用”对话框中，在“项目”选项卡上，单击 BinaryTree，然后单击“确定”。





- 3. 将 TestHarness 项目设置为启动项目：
  - 在解决方案资源管理器中，右键单击 TestHarness，然后单击“设为启动项目”。

## 任务 3：完成测试 harness

- 1. 打开 Program.cs 文件：
  - 在解决方案资源管理器的 TestHarness 项目中，双击 Program.cs。

- 2. 在 Main 方法中，添加代码以实例化一个名为 tree 的新 IBinaryTree 对象，使用 int 作为类型参数。将值 5 传递给构造函数。此代码创建一个新的整数二叉树，并添加一个包含值 5 的初始节点。

你的代码应类似于以下代码示例。

```
...
static void Main(string[] args)
{
    IBinaryTree<int> tree = new Tree<int>(5);
}
...
```

- 3. 向 Main 方法添加代码，按以下顺序将以下值添加到树中：
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4

你的代码应类似于以下代码示例。

```
...
static void Main(string[] args)
{
    IBinaryTree<int> tree = new Tree<int>(5);
    tree.Add(1);
    tree.Add(4);
    tree.Add(7);
    tree.Add(3);
    tree.Add(4);
}
...
```

- 4. 向 Main 方法添加代码以执行以下操作：
  - a. 将消息 "Current Tree." 打印到控制台，然后在 tree 对象上调用 WalkTree 方法。
  - b. 将消息 "Add 15" 打印到控制台，然后将值 15 添加到树中。
  - c. 将消息 "Current Tree." 打印到控制台，然后在 tree 对象上调用 WalkTree 方法。
  - d. 将消息 "Remove 5" 打印到控制台，然后从树中删除值 5。
  - e. 将消息 "Current Tree." 打印到控制台，然后在 tree 对象上调用 WalkTree 方法。
  - f. 在方法末尾暂停，直到按下 ENTER 键。

你的代码应类似于以下代码示例。

```
...
static void Main(string[] args)
{
    ...
    Console.WriteLine("Current Tree: ");
    tree.WalkTree();
    Console.WriteLine("Add 15");
    tree.Add(15);
    Console.WriteLine("Current Tree: ");
    tree.WalkTree();
    Console.WriteLine("Remove 5");
    tree.Remove(5);
    Console.WriteLine("Current Tree: ");
    Console.ReadLine();
}
...
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：测试 BinaryTree 项目

- 1. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。

- 2. 验证控制台窗口中的输出类似于以下代码示例。请注意，二叉树中的数据已排序，并按升序显示。

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
4
7
15
```

- 3. 按 ENTER 关闭控制台窗口，然后返回 Visual Studio。

## 练习 4：实现泛型方法

### 任务 1：打开 GenericTypes 解决方案

- 打开 E:\Labfiles\Lab 12\Lab B\Ex4\Starter 文件夹中的 GenericTypes 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 12\Lab B\Ex4\Starter 文件夹，单击 GenericTypes.sln，然后单击“打开”。

注意：Ex4 文件夹中的 GenericTypes 解决方案在功能上与你在练习 3 中完成的代码相同。但是，它包含一个更新的任务列表和一个新的测试项目，以便你完成此练习。

### 任务 2：创建 BuildTree 方法

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到 TODO - 添加 BuildTree 泛型方法任务，然后双击此任务。此任务位于 Tree 类的末尾。

- 3. 删除 TODO - 添加 BuildTree 泛型方法注释，然后向 Tree 类添加一个名为 BuildTree 的公共静态泛型方法。方法的类型参数应命名为 TreeItem，该方法应返回一个泛型 Tree<TreeItem> 对象。TreeItem 类型参数必须表示实现泛型 IComparable 接口的类型。

该方法应接受两个参数：一个名为 nodeValue 的 TreeItem 对象和一个名为 values 的 TreeItem 对象的 params 数组。

你的代码应类似于以下代码示例。

```
public static Tree<TreeItem> BuildTree<TreeItem>
(TreeItem nodeValue, params TreeItem[] values)
where TreeItem : IComparable<TreeItem>
{
}
```

- 4. 在 BuildTree 方法中，添加代码以使用作为参数传入的数据构造一个新 Tree 对象，执行以下操作：
  - a. 使用 TreeItem 类型参数定义一个名为 tree 的新 Tree 对象，并使用 nodeValue 参数初始化该新 Tree 对象。
  - b. 遍历 **values** 数组，并将数组中的每个值添加到 **tree** 对象中。
  - c. 在方法末尾返回 **tree** 对象。

你的代码应类似于以下代码示例。

```
public static Tree<TreeItem> BuildTree<TreeItem>
(TreeItem nodeValue, params TreeItem[] values)
where TreeItem : IComparable<TreeItem>
{
    Tree<TreeItem> tree = new Tree<TreeItem>(nodeValue);
    foreach (TreeItem item in values)
    {
        tree.Add(item);
    }
    return tree;
}
```

### 任务 3：修改测试 harness 以使用 BuildTree 方法

- 1. 在任务列表中，找到 TODO - 修改测试 harness 以使用 BuildTree 方法任务，然后双击此任务。

此任务位于 TestHarness 项目的 Program.cs 类文件的 **Main** 方法中。

- 2. 在 **Main** 方法中，删除实例化 **tree** 对象并将前五个值添加到树中的现有代码。用调用 **BuildTree** 方法的语句替换此代码，以基于整数类型创建一个名为 **tree** 的新 **Tree** 对象，并包含以下整数值：
  - a. 1
  - b. 4
  - c. 7
  - d. 3
  - e. 4
  - f. 5

你的代码应类似于以下代码示例。

```
static void Main(string[] args)
{
    IBinaryTree<int> tree =
        Tree<int>.BuildTree<int>(new int[]{4, 7, 3, 4, 5});
    Console.WriteLine("Current Tree: ");
    ...
}
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。

- 5. 验证控制台窗口中的输出类似于以下代码示例。

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 6. 按 ENTER 关闭控制台窗口。

- 7. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 构建和枚举自定义集合类

## 实验室 13：构建和枚举自定义集合类

### 练习 1：实现 IList<TItem> 接口

#### 任务 1：打开 CustomCollections 解决方案

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。

- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。

- 3. 打开 E:\Labfiles\Lab 13\Ex1\Starter 文件夹中的 CustomCollections 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 13\Ex1\Starter 文件夹，单击 CustomCollections.sln，然后单击“打开”。

#### 任务 2：修改 Tree 类以实现 IList<TItem> 接口

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上单击“任务列表”。
  - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到 TODO - 实现泛型 IList<TItem> 接口任务，然后双击此任务。
  此任务位于 Tree 类中。

- 3. 删除 TODO - 实现泛型 IList<TItem> 接口注释，然后修改类定义以实现泛型 IList



接口。将值 TItem 指定为类型参数（这是 Tree 类引用的类型参数）。

你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IList<TItem>,
    IBinaryTree<TItem> where TItem : IComparable<TItem>
{
    ...
}
```

- 4. 添加实现 IList 接口的方法和属性存根：
- 在类定义中，右键单击 IList，指向“实现接口”，然后单击“实现接口”。

Visual Studio 为接口中定义的每个方法生成方法存根，并将其添加到类文件的末尾。你将在本练习的后面部分添加代码来完成其中一些方法。

## 任务 3：为 Tree 类添加对索引项的支持

- 1. 在任务列表中，找到“TODO - 添加用于定义节点位置的成员”任务，然后双击此任务。
- 2. 删除“TODO - 添加用于定义节点位置的成员”注释，然后添加代码以定义名为 position 的私有整数成员。

你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IList<TItem>, IBinaryTree<TItem> where
    TItem : IComparable<TItem>
{
    ...
    public Tree<TItem> RightTree { get; set; }

    // Add a private integer variable position to define
    // the node's position in the tree.
    private int position;

    ...
}
```

- 3. 在类构造函数中，添加代码将 position 成员初始化为 -1。

注意：position 成员是树中项的索引。当你从树中添加或删除项时，将使树中任何后续元素的 position 成员失效。通过将 **position** 成员设置为 -1，你向树指示索引已变为无效。当应用程序尝试使用索引执行操作并遇到负值时，应用程序可以通过调用你将稍后添加的 **IndexTree** 方法来重新生成索引。

你的代码应类似于以下代码示例。

```
public Tree(TItem nodeValue)
{
    ...
    this.position = -1;
}
```

- 4. 在 **Add** 方法的开头，添加代码将 **position** 成员设置为 -1。

你的代码应类似于以下代码示例。

```
public void Add(TItem newItem)
{
    // If we're adding something, the position field will become
    // invalid. Reset position to -1.
    this.position = -1;
    ...
}
```

- 5. 在任务列表中，找到 **TODO - 将 position 成员设置为 -1** 任务，然后双击此任务。

此任务位于 **Remove** 方法中。

- 6. 删除 **TODO - 将 position 成员设置为 -1** 注释，然后添加代码将 **position** 成员设置为 -1。

你的代码应类似于以下代码示例。

```
public void Remove(TItem itemToRemove)
{
    ...
    // If we're deleting something, the position field will become
    // invalid. Reset position to -1
    this.position = -1;
    ...
}
```

- 7. 在任务列表中，找到 **TODO - 添加用于启用树索引的方法** 任务，然后双击此任务。此任务位于 Tree 类的末尾，在实用方法代码区域中。

- 8. 删除“TODO - 添加用于启用树索引的方法”注释，然后添加一个名为 IndexTree 的方法。此方法应接受一个名为 index 的整数参数，并返回一个整数值。向该方法添加代码以执行以下操作：

- a. 如果 LeftTree 属性不为 null，则调用 LeftTree 属性的 IndexTree 方法，并将结果赋给 index 变量。将 index 变量的当前值传递给 IndexTree 方法。
- b. 使用 index 参数的值更新本地 position 成员。
- c. 递增 index 参数。
- d. 如果 RightTree 属性不为 null，则调用 RightTree 属性的 IndexTree 方法，并将结果赋给 index 参数。将 index 变量的当前值传递给 IndexTree 方法。
- e. 在方法末尾，返回 index 参数的值。

你的代码应类似于以下代码示例。

```
public class Tree<TItem> : IList<TItem>, IBinaryTree<TItem> where
TItem : IComparable<TItem>
{
    ...
    #region Utility methods
    private int IndexTree(int index)
    {
        if (this.LeftTree != null)
        {
            index = this.LeftTree.IndexTree(index);
        }
        this.position = index;
        index++;
        if (this.RightTree != null)
        {
            index = this.RightTree.IndexTree(index);
        }
        return index;
    }
    #endregion
}
```

- 9. 在 **IndexTree** 方法之后，添加一个名为 **GetItemAtIndex** 的私有方法。此方法应接受一个名为 *index* 的整数参数，并返回一个 **Tree<TItem>** 对象。在该方法中，添加代码以执行以下操作：

- a. 如果 **position** 成员的值为 -1，则调用本地 **IndexTree** 方法。将 **0** 作为参数传递给 **IndexTree** 方法。
- b. 如果 **position** 成员的值大于 index 变量的值，则调用 **LeftTree** 属性的 **GetItemAtIndex** 方法并返回生成的值。将 *index* 参数的值传递给 **GetItemAtIndex** 方法。
- c. 如果 **position** 成员的值小于 index 变量的值，则调用 **RightTree** 属性的 **GetItemAtIndex** 方法并返回生成的值。将 **index** 参数的值传递给 **GetItemAtIndex** 方法。
- d. 在方法末尾，返回对当前对象的引用。

你的代码应类似于以下代码示例。

```
private Tree<TItem> GetItemAtIndex(int index)
{
    // Add the index values if they're not already there
    if (this.position == -1)
        this.IndexTree(0);

    if (this.position > index)
        return this.LeftTree.GetItemAtIndex(index);

    if (this.position < index)
        return this.RightTree.GetItemAtIndex(index);

    return this;
}
```

- 10. 在 **GetItemAtIndex** 方法之后，添加一个名为 **GetCount** 的私有方法。此方法应接受一个名为 *accumulator* 的整数参数，并返回一个整数值。向该方法添加代码以执行以下操作：

- a. 如果 LeftTree 属性不为 null，则调用 LeftTree 属性的 GetCount 方法，并将结果存储在 accumulator 变量中。将 accumulator 变量的当前值传递给 GetCount 方法。
- b. 递增 accumulator 变量中的值。
- c. 如果 RightTree 属性不为 null，则调用 RightTree 属性的 GetCount 方法，并将结果存储在 accumulator 变量中。将 accumulator 变量的当前值传递给 GetCount 方法。
- d. 在方法末尾，返回 accumulator 变量的值。

你的代码应类似于以下代码示例。

```
private int GetCount(int accumulator)
{
    if (this.LeftTree != null)
    {
        accumulator = LeftTree.GetCount(accumulator);
    }
    accumulator++;
    if (this.RightTree != null)
    {
        accumulator = RightTree.GetCount(accumulator);
    }
    return accumulator;
}
```

## 任务 4：实现 IList<T> 接口的方法和属性

- 1. 找到 IndexOf 方法。此方法接受一个名为 item 的 TItem 对象，并返回一个整数值。

此方法应遍历树并返回一个值，该值指示树中 TItem 对象的索引。该方法当前引发 NotImplementedException 异常。

- 2. 将 IndexOf 方法中的代码替换为执行以下操作的代码：

- a. 如果 item 参数为 null，则返回值 -1。
- b. 如果 position 成员的值为 -1，则调用 IndexTree 方法，并将值 0 作为参数传递给 IndexTree 方法。
- c. 将 item 参数的值与本地 NodeData 属性值进行比较：

- i. 如果 item 参数的值小于 NodeData 属性中的值，且 LeftTree 参数为 null，则返回 -1。否则，返回对 LeftTree.IndexOf 方法的递归调用的结果，将 item 值传递给 IndexOf 方法。

- ii. 如果 item 参数的值大于 NodeData 属性中的值，且 RightTree 参数为 null，则返回 -1。否则，返回对 RightTree.IndexOf 方法的递归调用的结果，将 item 值传递给 IndexOf 方法。

> 提示 使用 CompareTo 方法比较 item 参数中的值和 NodeData 属性中的值。

- d. 在方法末尾，返回本地 position 成员的值。

你的代码应类似于以下示例。

```
public int IndexOf(TItem item)
{
    if (item == null) return -1;

    // Add the index values if they're not already there
    if (this.position == -1)
        this.IndexTree(0);

    // Find the item - searching the tree for a matching Node.
    if (item.CompareTo(this.NodeData) < 0)
    {
        if (this.LeftTree == null)
        {
            return -1;
        }
        return this.LeftTree.IndexOf(item);
    }
    if (item.CompareTo(this.NodeData) > 0)
    {
        if (this.RightTree == null)
        {
            return -1;
        }
        return this.RightTree.IndexOf(item);
    }
    return this.position;
}
```



- 3. 定位索引器。

索引器应返回索引参数所指定索引处的 TItem 对象。目前，get 和 set 访问器都会引发 NotImplementedException 异常。

- 4. 将 get 访问器中的代码替换为执行以下操作的代码：

  - a. 如果 index 参数的值小于零，或大于 Count 属性的值，则引发带有以下参数的 ArgumentOutOfRangeException 异常：

    - i. 字符串值 "index"。

    - ii. index 参数值。

    - iii. 字符串值 "Indexer out of range"。

  - b. 在 get 访问器末尾，调用 GetItemAtIndex 方法。将 index 变量的值传递给 GetItemAtIndex 方法。返回通过调用 GetItemAtIndex 方法检索到的项的 NodeData 属性值。

你的代码应类似于以下代码示例。

```
public TItem this[int index]
{
    get
    {
        if (index < 0 || index >= Count)
        {
            throw new ArgumentOutOfRangeException
            ("index", index, "Indexer out of range");
        }

        return GetItemAtIndex(index).NodeData;
    }
    set
    {
        throw new NotImplementedException();
    }
}
```

- 5. 定位 Clear 方法。该方法不接受任何参数，也不返回值。

此方法应清除树的内容并将其返回到默认状态。目前，该方法引发 NotImplementedException 异常。

- 6. 将 Clear 方法中的代码替换为执行以下操作的代码：

  - a. 将 LeftTree 属性设置为 null。

  - b. 将 RightTree 属性设置为 null。

  - c. 将 NodeData 属性设置为 TItem 对象的默认值。

你的代码应类似于以下代码示例：

```
public void Clear()
{
    LeftTree = null;
    RightTree = null;
    NodeData = default(TItem);
}
```

- 7. 定位 Contains 方法。该方法接受一个 TItem 参数 item，并返回一个布尔值。

此方法应遍历树并返回一个布尔值，该值指示与 item 参数值匹配的节点是否存在于树中。目前，该方法引发 NotImplementedException 异常。

- 8. 将 Contains 方法中的代码替换为执行以下操作的代码：

  - a. 如果 NodeData 属性的值与 item 参数的值相同，则返回 true。

  - b. 如果 NodeData 属性的值大于 item 参数的值，且 LeftTree 属性不为 null，则返回对 LeftTree.Contains 方法的递归调用的结果，将 item 参数传递给 Contains 方法。

  - c. 如果 NodeData 属性的值小于 item 参数的值，且 RightTree 属性不为 null，则返回对 RightTree.Contains 方法的递归调用的结果，将 item 参数传递给 Contains 方法。

  - d. 在方法末尾，返回 false。

你的代码应类似于以下代码示例。

```
public bool Contains(TItem item)
{
    if (NodeData.CompareTo(item) == 0)
    {
        return true;
    }

    if (NodeData.CompareTo(item) > 0)
    {
        if (this.LeftTree != null)
        {
            return this.LeftTree.Contains(item);
        }
    }
    else
    {
        if (this.RightTree != null)
        {
            return this.RightTree.Contains(item);
        }
    }

    return false;
}
```

- 9. 定位 Count 属性。

此属性是只读的，应返回一个表示树中项总数的整数。目前，get 访问器引发 NotImplementedException 异常。

- 10. 将 get 访问器中的代码替换为调用 GetCount 方法的代码，向方法调用传递 0。返回 GetCount 方法计算的值。

你的代码应类似于以下代码示例。

```
public int Count
{
    get
    {
        return this.GetCount(0);
    }
}
```

- 11. 定位 IsReadOnly 属性。

此属性应返回一个布尔值，该值指示树是否为只读。

- 12. 将 get 访问器中的代码替换为返回布尔值 false 的语句。

你的代码应类似于以下代码示例。

```
public bool IsReadOnly
{
    get
    {
        return false;
    }
}
```

- 13. 定位 ICollection<TItem>.Remove 方法。该方法接受名为 item 的 TItem 参数，并返回一个布尔值。

此方法应检查与 item 参数值匹配的节点是否存在于树中，如果存在，则从树中删除该项。如果删除了某项，则该方法应返回 true；否则，该方法应返回 false。

> 注意：此 Remove 方法的版本使用接口名称进行了完全限定。这是为了将其与 Tree 类中其他位置定义的本地 Remove 方法区分开来。

- 14. 在 ICollection<TItem>.Remove 方法中，用执行以下操作的语句替换现有代码：

  - a. 如果树中包含与 item 参数值匹配的节点，则调用本地 Remove 方法，然后返回 true。

  - b. 在方法末尾，返回 false。

你的代码应类似于以下代码示例。

```
bool ICollection<TItem>.Remove(TItem item)
{
    if (this.Contains(item) == true)
    {
        this.Remove(item);
        return true;
    }

    return false;
}
```

- 15. 生成解决方案并更正任何错误：

  - * 在“生成”菜单上，单击“生成解决方案”。

## Task 5: 使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件并检查 Main 方法。

BinaryTreeTestHarness 项目包含你将用于测试已完成 BinaryTree 类的代码。你将在后续练习中继续扩展 BinaryTree 类，因此 BinaryTree 类当前尚未完成。出于此原因，此练习不使用测试 harness 中的一些方法。

Main 方法包含对你即将检查的每个测试方法的方法调用：

  - • 在解决方案资源管理器中，在 BinaryTreeTestHarness 项目中，双击 Program.cs。

- 2. 检查 TestIntegerTree 方法。

TestIntegerTree 方法测试 Remove 和 Contains 方法以及 BinaryTree 类的索引器功能。首先，该方法调用 CreateATreeOfIntegers 方法来构建包含 10 个值的示例树。然后，该方法调用 WalkTree 方法，该方法按数字顺序将每个节点值打印到控制台。

> 注意：CreateATreeOfIntegers 方法创建一个包含值 10、5、11、5、–12、15、0、14、–8 和 10 的 Tree 对象，这些值按方法添加它们的顺序排列。

然后，该方法调用 Count 方法并将结果打印到控制台。该方法将树强制转换为 ICollection 对象，然后调用 Remove 方法从树中删除值 11。该方法再次将 Count 方法的结果打印到控制台，以证明已删除某项。

> 注意：BinaryTree 类包含两个 Remove 方法，在这种情况下，测试方法应调用接口定义的 ICollection.Remove 方法。为了使测试方法能够执行此操作，它必须将 Tree 对象强制转换为 ICollection 对象。

然后，该方法通过使用值 11（刚刚删除）和 –12（已知存在于列表中）调用 Contains 方法来测试 Contains 方法。

最后，该方法先检索树中值 5 的索引并将索引打印到控制台，然后使用相同的索引从树中的该位置检索值 5，以此来测试树索引器。

- 3. 检查 TestDeleteRootNodeInteger 方法。

TestDeleteRootNodeInteger 方法测试 Remove 方法在尝试删除树根节点时的功能。当从树中删除根节点值时，下一个可用节点应被复制到其位置，以使树能够继续正常工作。

在此测试中，根节点的值为 10。存在第二个值为 10 的节点，因此必须调用 Remove 方法两次来删除这两个值。

该方法首先调用 CreateATreeOfIntegers 方法来构建示例树，然后通过调用 WalkTree 方法将树打印到控制台。然后，该方法将 Tree 对象强制转换为 ICollection 对象，并调用 Remove 方法两次来删除两个值为 10 的节点。最后，该方法再次调用 WalkTree 方法以验证树是否仍能正常工作。

- 4. 检查 TestStringTree 方法。

此方法使用与 TestIntegerTree 方法类似的逻辑来测试 Count、Remove、Contains 和索引器方法功能。此方法使用包含字符串值 "k203"、"h624"、"p936"、"b624"、"a279"、"z837"、"e762"、"r483"、"d776" 和 "k203" 的 BinaryTree 对象。在此测试中，Remove 方法使用 "p936" 字符串值进行测试，索引器使用 "h624" 字符串值进行测试。

- 5. 检查 TestDeleteRootNodeString 方法。

此方法使用与 TestDeleteRootNodeInteger 方法类似的逻辑来测试 Remove 方法功能，使用与 TestStringTree 方法相同的基于字符串的树。在此测试中，"k203" 字符串值被删除两次以测试根节点删除。

- 6. 检查 TestTestResultTree 方法。

此方法使用与 TestIntegerTree 和 TestStringTree 方法类似的逻辑来测试 Count、Remove、Contains 和索引器方法功能，但它使用基于 TestResult 类型的 BinaryTree 对象。





注意：TestResult 类实现了 IComparable 接口，并使用 Deflection 属性来比较 TestResult 对象的实例。因此，此树中的项按其 Deflection 属性值索引。

在此示例中，Remove 方法使用 Deflection 值为 226 的 TestResult 对象进行测试。索引器使用 Deflection 值为 114 的 TestResult 对象进行测试。

- 7. 检查 TestDeleteRootNodeTestResult 方法。

此方法使用与 TestDeleteRootNodeInteger 和 TestDeleteRootNodeString 方法类似的逻辑来测试 Remove 方法功能，使用与 TestResultTree 方法相同的基于 TestResult 的树。在此测试中，Deflection 值为 190 的 TestResult 对象被移除两次，以测试根节点移除。

- 8. 运行 BinaryTreeTestHarness 应用程序：
- • 在“调试”菜单上，单击“启动但不调试”。
- 9. 验证控制台窗口中的输出是否类似于以下代码示例。

```
TestIntegerTree()
WalkTree()
-12
-8
0
0
5
10
10
11
14
15

Count: 10
Remove(11)
Count: 9

Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

请注意：

- a. 控制台显示 TestIntegerTree 方法的输出。
- b. 树由 WalkTree 方法按数值顺序显示。
- c. 最初，列表包含 10 项，然后在调用 Remove 方法后，树包含 9 项。
- d. Remove 方法移除值 11，因此 Contains 方法的结果为 false。另请注意，Contains 方法验证值 -12 的存在。
- e. IndexOf 方法报告值 5 位于列表中的位置 3。通过检索位置 3 的值来确认，该值显示为 5。

- 10. 按 ENTER，然后验证控制台窗口中的输出是否类似于以下代码示例。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15

Remove 10 twice

After
-12
-8
0
5
5
11
14
15
```

请注意，树在第一个列表中显示两个值 10 的实例。然后，在移除这些值后，列表不再包含它们。另请注意，在移除根节点值后，树保留剩余值并继续按预期工作。

- 11. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
h624
k203
k203
p936
p936
r483
z857

Count: 10

Remove("p936")

Count: 9

Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

这是与您在第 9 步中执行的相同测试，但它使用字符串数据执行。列表中的项按字母顺序显示。

- 12. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
h624
k203
k203
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
p936
r483
z837
```

- 13. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestTestResultTree()
WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Count: 10
Remove(def266)
Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date:
3/18/2010
```

此测试与您在第 9 步和第 11 步中执行的测试相同，但此测试基于 TestResult 对象。项按 Deflection 属性的值以数值顺序显示。

- 14. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()

Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 152, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 228, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Remove def190 twice

After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 152, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

- 15. 按两次 ENTER 以返回到 Visual Studio。

## 练习 2：通过编写代码实现枚举器

### 任务 1：打开 CustomCollections 解决方案

- • 在 E:\Labfiles\Lab 13\Ex2\Starter 文件夹中打开 CustomCollections 解决方案。

注意：Ex2 文件夹中的 CustomCollections 解决方案在功能上与您在练习 1 中完成的代码相同。但是，它包含更新的任务列表和更新的测试 harness，以使您能够完成此练习。

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 13\Ex2\Starter 文件夹，单击 CustomCollections.sln，然后单击“打开”。

### 任务 2：创建 TreeEnumerator 类

- • 在 BinaryTree 项目中，添加一个名为 TreeEnumerator 的新类。此类应实现 IEnumerator 接口，并应采用类型参数 TItem，其中 TItem 类型实现 IComparable 接口：
- a. 在解决方案资源管理器中，右键单击 BinaryTree 项目，指向“添加”，然后单击“类”。
- b. 在“添加新项 - BinaryTree”对话框中，在“名称”框中键入 TreeEnumerator，然后单击“添加”。
- c. 在 TreeEnumerator.cs 文件中，修改 TreeEnumerator 类定义以使类基于名为 TItem 的类型参数变为泛型。指定该类实现 IEnumerator 泛型接口，并且 TItem 类型参数实现 IComparable 泛型接口。

您的代码应类似于以下代码示例。

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
{
    where TItem : IComparable<TItem>
}
```

### 任务 3：添加类级别变量和构造函数

- 1. 在 TreeEnumerator 类中，添加以下成员：
- a. 名为 currentData 的 Tree<TItem> 对象，初始化为 null 值。

此成员将存储在构造类时传递给该类的初始 Tree 对象数据，并将用于使用数据填充内部队列。还将存储该数据以启用内部队列重置。

- b. 名为 currentItem 的 TItem 对象，初始化为默认 TItem 对象。

此成员将存储从队列中移除的最后一项。

- c. 名为 enumData 的私有 Queue<TItem> 对象，初始化为 null 值。

此成员持有枚举器将遍历的项的内部队列。您将使用 Tree 对象中的项填充此队列。

您的代码应类似于以下代码示例。

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
where TItem : IComparable<TItem>
{
    private Tree<TItem> currentData = null;
    private TItem currentItem = default(TItem);
    private Queue<TItem> enumData = null;
}
```

- 2. 添加一个构造函数。构造函数应接受名为 data 的 Tree<TItem> 参数，并应使用此参数的值初始化 currentData 成员。

您的代码应类似于以下代码示例。

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
where TItem : IComparable<TItem>
{
    ...
    public TreeEnumerator(Tree<TItem> data)
    {
        this.currentData = data;
    }
}
```

### 任务 4：添加用于填充队列的方法

- • 在构造函数下方，添加一个名为 Populate 的新私有方法。该方法应接受名为 enumQueue 的 Queue<TItem> 参数和名为 tree 的 Tree<TItem> 参数。它不应返回值。向方法中添加代码以执行以下操作：
- a. 如果 tree 参数的 LeftTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 和 tree.LeftTree 属性作为参数传递给该方法。





- b. 将 tree 参数的 tree.NodeData 属性值添加到 enumQueue 队列中。

- c. 如果 tree 参数的 RightTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.RightTree 属性作为参数传递给该方法。

此代码会遍历树，并按顺序将找到的每个项填充到队列中。

你的代码应类似于以下代码示例。

```
private void Populate(Queue<TItem> enumQueue, Tree<TItem> tree)
{
    if (tree.LeftTree != null)
    {
        Populate(enumQueue, tree.LeftTree);
    }

    enumQueue.Enqueue(tree.NodeData);

    if (tree.RightTree != null)
    {
        Populate(enumQueue, tree.RightTree);
    }
}
```

## Task 5: 实现 IEnumerator<T> 和 IEnumerator 方法

- 1. 在类定义中，右键单击 IEnumerator，指向“实现接口”，然后单击“显式实现接口”。

Visual Studio 将为 IEnumerator<T>、IEnumerator 和 IDisposable 接口公开的方法和属性生成存根。

- 2. 找到 Current 属性。

此属性应返回从队列中移除的最后一个 TItem 对象。

- 3. 在 Current 属性的 get 访问器中，用执行以下操作的代码替换现有代码：

- a. 如果 enumData 成员为 null，则引发带有消息“Use MoveNext before calling Current”的新 InvalidOperationException 异常。
- b. 返回 currentItem 成员的值。

你的代码应类似于以下代码示例。

```
TItem IEnumerator<TItem>.Current
{
    get
    {
        if (this.enumData == null)
        {
            throw new InvalidOperationException("Use MoveNext before calling Current");
        }
        return this.currentItem;
    }
}
```

- 4. 找到 MoveNext 方法。该方法不接受参数，并返回布尔值。

MoveNext 方法应确保内部队列已初始化，从内部队列中检索下一项，然后将其存储在 currentItem 属性中。如果操作成功，则该方法返回 true，否则返回 false。

- 5. 在 MoveNext 方法中，用执行以下操作的代码替换现有代码：

- a. 如果 enumData 对象为 null，则创建一个新的队列对象，然后调用 Populate 方法，将新的队列对象和 currentData 成员作为参数传递给该方法调用。
- b. 如果 enumData 对象包含任何值，则检索队列中的第一项，将其存储在 currentItem 成员中，然后返回布尔值 true。
- c. 在方法末尾，返回布尔值 false。

你的代码应类似于以下代码示例。

```
public bool MoveNext()
{
    if (this.enumData == null)
    {
        this.enumData = new Queue<TItem>();
        Populate(this.enumData, this.currentData);
    }

    if (this.enumData.Count > 0)
    {
        this.currentItem = this.enumData.Dequeue();
    }
return true;
}
return false;
}
```

- 6. 找到 Reset 方法。该方法不接受参数，也不返回值。

此方法应将枚举器重置为其初始状态。你可以通过使用 Tree 对象中的数据重新填充内部队列来实现此目的。

- 7. 在 Reset 方法中，用调用 Populate 方法的代码替换现有代码，将 enumData 和 currentData 成员作为参数传递给该方法。

你的代码应类似于以下代码示例。

```
void System.Collections.IEnumerator.Reset()
{
 Populate(this.enumData, this.currentData);
}
```

- 8. 生成解决方案并更正任何错误：

- • 在“生成”菜单上，单击“生成解决方案”。

## Task 6: 实现 IDisposable 接口

- 1. 在 TreeEnumerator 类中，找到 Dispose 方法。该方法不接受参数，也不返回值。

该方法应释放类，放弃任何如果不显式释放可能无法被回收的资源，例如文件流和数据库连接。

> 注意：Queue 对象不实现 IDisposable 接口，因此你将使用 TreeEnumerator 类的 Dispose 方法来清除队列中的任何数据。

- 2. 在 Dispose 方法中，用清除 enumQueue 队列对象的代码替换现有代码。

> 提示：使用 Queue 类的 Clear 方法来清空 Queue 对象。

你的代码应类似于以下代码示例。

```
void IDisposable.Dispose()
{
    this.enumData.Clear();
}
```

- 3. 生成解决方案并更正任何错误：

- • 在“生成”菜单上，单击“生成解决方案”。

## Task 7: 修改 Tree 类以返回 TreeEnumerator 对象

- 1. 在任务列表中，找到“TODO - 更新 Tree 类以返回 TreeEnumerator 类”任务，然后双击此任务。

此任务位于 Tree 类中。

- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

- b. 如果任务列表显示用户任务，在下拉列表框中单击“注释”。

- c. 双击“TODO - 更新 Tree 类以返回 TreeEnumerator 类”任务。

- 2. 删除注释。在 GetEnumerator 方法中，用创建并初始化新 TreeEnumerator 对象的代码替换现有代码。将 Item 类型指定为类型参数，并将当前对象作为参数传递给 TreeEnumerator 构造函数。返回创建的 TreeEnumerator 对象。

你的代码应类似于以下代码示例。

```
public IEnumerator<TItem> GetEnumerator()
{
    return new TreeEnumerator<TItem>(this);
}
```

- 3. 生成解决方案并更正任何错误：

- • 在“生成”菜单上，单击“生成解决方案”。

## Task 8: 使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件。

此版本的 BinaryTreeTestHarness 项目包含与练习 1 中相同的代码并执行相同的任务。但是，它已更新以测试你刚刚添加的枚举器功能：

- • 在解决方案资源管理器中，在 BinaryTreeTestHarness 项目中，双击 Program.cs。

- 2. 检查 TestIteratorsIntegers 方法。

此方法使用与练习 1 中相同的整数树来测试你刚刚实现的迭代器功能。该方法通过调用 CreateTreeOfOnIntegers 方法构建树，然后使用 foreach 语句遍历列表并将每个值打印到控制台。然后，该方法尝试按逆序遍历树，并将每个项打印到控制台。

注意：你将在下一练习中添加启用树逆向迭代的功能。预计尝试逆转树时会引发 NotImplementedException 异常。TestIteratorsIntegers 方法将在发生此情况时捕获此异常，并向控制台打印一条消息。

- 3. 检查 TestIteratorsStrings 方法。

此方法使用与 TestIteratorsIntegers 方法类似的逻辑来测试 BinaryTree 对象的迭代器功能，但它使用与你在练习 1 中使用的相同的基于字符串的树。该方法使用 CreateTreeOfStrings 方法构建树，遍历树，然后将所有项打印到控制台。此方法还尝试以逆序显示树中的数据，并将遇到 NotImplementedException 异常（你将在下一练习中实现此功能）。

- 4. 检查 TestIteratorsTestResults 方法。

此方法使用与 TestIteratorsIntegers 和 TestIteratorsStrings 方法类似的逻辑来测试 BinaryTree 对象的迭代器功能。它通过调用 CreateTreeOfTestResults 方法（如练习 1 中所示）使用基于 TestResult 的树。

- 5. 运行 BinaryTreeTestHarness 应用程序：

- • 在“调试”菜单上，单击“启动不调试”

- 6. 验证控制台窗口中的输出是否与以下代码示例匹配。




```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
11
14
15
Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

此输出与练习 1 中的 **TestIntegerTree** 方法输出匹配，并确认通过添加迭代器功能，您没有损害现有功能。

- 7. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15
```

```
Remove 10 twice
After
-12
-8
0
5
5
11
14
15
```

此输出与练习 1 中的 TestDeleteRootNodeInteger 方法输出匹配，并再次确认现有功能按预期工作。

- 8. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
10
10
11
14
15
In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，列表中的项目按数字顺序显示，并且请注意，Reverse 方法显示一条消息，指示 Reverse 功能尚未实现。

- 9. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
k203
k203
p936
p483
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此输出与练习 1 中的 TestStringTree 方法输出匹配。

- 10. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
h624
k203
k203
k203
p936
p483
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
h624
p936
r483
z837
```

此输出与练习 1 中的 TestDeleteRootNodeString 方法输出匹配。

- 11. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestIteratorsStrings()
In ascending order
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，这与您在第 8 步执行的测试相同。它使用字符串数据来验证迭代器功能，并且所有项目都按字母顺序显示。

- 12. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestTestResultTree()
WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Count: 10
Remove(def266)
Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 中的 TestTestResultTree 方法输出匹配。

- 13. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()
Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 152, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Remove def190 twice
After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 中的 TestDeleteRootNodeTestResults 方法输出匹配。

- 14. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestIteratorsTestResults()

In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

In descending order
Not Implemented. You will implement this functionality in Exercise 3
```

请注意，这与您在第 8 步和第 11 步执行的测试相同。它使用 TestResult 对象数据来验证迭代器功能，并且所有项目都根据 Deflection 属性的值按数字顺序显示。

- 15. 连按两次 ENTER 以返回到 Visual Studio。

## 练习 3：使用迭代器实现枚举器

### 任务 1：打开 CustomCollections 解决方案

- 在 E:\Labfiles\Lab 13\Ex3\Starter 文件夹中打开 CustomCollections 解决方案：

注意：Ex3 文件夹中的 CustomCollections 解决方案在功能上与您在练习 2 中完成的代码相同。但是，它包含更新的任务列表和更新的测试框架，以启用此练习。

- a. 在 Visual Studio 中，在"文件"菜单上，指向"打开”，然后单击"项目/解决方案"。

- b. 在"打开项目"对话框中，移到 E:\Labfiles\Lab 13\Ex3\Starter 文件夹，单击 CustomCollections.sln，然后单击"打开"。

### 任务 2：添加枚举器以返回按逆序迭代数据的枚举器

- 1. 查看任务列表：

  - a. 如果任务列表不可见，在"视图"菜单上单击"任务列表"。

  - b. 如果"任务列表"显示用户任务，在下拉列表框中单击"注释"。

- 2. 在任务列表中，找到"TODO - 添加方法以按逆序返回列表"任务，然后双击此任务。

此任务位于 Tree 类的末尾。

- 3. 删除任务注释，然后添加一个名为 Reverse 的新公共方法。该方法不应接受任何参数，并应返回基于 TItem 类型参数的 IEnumerable 集合。

您的代码应类似于以下代码示例。

```
public IEnumerable<TItem> Reverse()
{

}
```

- 4. 向方法中添加代码以执行以下操作：

  - a. 如果 RightTree 属性不为 null，则通过调用 RightTree 属性的 Reverse 方法返回的项进行迭代，然后 yield 找到的每个项。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_811_0.png)

提示：yield 语句用于在迭代器块中向枚举器对象返回值，或指示迭代结束。

  - b. yield 当前项的 NodeData 属性中的值。

  - c. 如果 LeftTree 属性不为 null，则通过调用 LeftTree 属性的 Reverse 方法返回的项进行迭代，然后 yield 找到的每个项。

您的代码应类似于以下代码示例。

```
public IEnumerable<TItem> Reverse()
{
 if (this.RightTree != null)
 {

```


```
foreach (TItem item in this.RightTree.Reverse())
{
    yield return item;
}
}
yield return this.NodeData;
if (this.LeftTree != null)
{
    foreach (TItem item in this.LeftTree.Reverse())
    {
        yield return item;
    }
}
}
```

- 5. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。

## 任务 3：使用 BinaryTreeTestHarness 应用程序测试解决方案

- 1. 在 BinaryTreeTestHarness 项目中，打开 Program.cs 文件。

此版本的 BinaryTreeTestHarness 项目包含与练习 2 中相同的代码，并执行相同的测试。现在您已在 BinaryTree 类中实现了 Reverse 方法，测试应用程序不应在 TestIteratorsIntegers、TestIteratorsStrings 和 TestIteratorsTestResults 方法中遇到 NotImplementedException 异常。

- 2. 运行 BinaryTreeTestHarness 应用程序：
  - 在“调试”菜单上，单击“启动不调试”。

- 3. 验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
11
14
15

Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

此输出与练习 1 和 2 中 TestIntegerTree 方法的输出匹配，并确认您通过添加反向迭代器功能而未影响现有功能。

- 4. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15

Remove 10 twice
After
-12
-8
0
5
5
11
14
15
```

此输出与练习 1 和 2 中 **TestDeleteRootNodeInteger** 方法的输出匹配，并再次确认现有功能按预期工作。

- 5. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
10
10
11
14
15
In descending order
15
14
11
10
10
5
5
0
-8
-12
```

此输出与练习 2 中的 **TestIteratorsIntegers** 方法类似，但现在已实现 **Reverse** 方法，因此树也按降序数值显示。

- 6. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此输出与练习 1 和 2 中 TestStringTree 方法的输出匹配。

- 7. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
p936
r483
z837
```

此输出与练习 1 和 2 中 **TestDeleteRootNodeString** 方法的输出匹配。

- 8. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsStrings()

In ascending order
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837

In descending order
z837
r483
p936
k203
k203
h624
h624
e762
d776
a279
```

此测试使用字符串数据来验证迭代器功能，所有项目均按字母顺序显示，然后按逆字母顺序显示。

- 9. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestTestResultTree()

WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

Count: (10)

Remove(def266)

Count: 9

Contains(def266): False

Contains(def0): True

IndexOf(def114): 3

tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date:
3/18/2010
```

此输出与练习 1 和 2 中 TestTestResultTree 方法的输出匹配。

- 10. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()

Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Remove def190 twice

After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 和 2 中 TestDeleteRootNodeTestResults 方法的输出匹配。

- 11. 按 Enter，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsTestResults()

In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

In descending order
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
```

此测试使用 TestResult 对象数据来验证迭代器功能。因此，所有项目均按 Deflection 属性的值以数值顺序显示，然后列表被反转以按 Deflection 属性的值以降序数值顺序显示数据。





- 12. 按两次 ENTER 返回 Visual Studio。

## 使用 LINQ 查询数据

## 实验 14: 使用 LINQ 查询数据

### 练习 1: 使用 LINQ 查询运算符

### 任务 1: 打开起始解决方案

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$w0rd。
- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 14\Snippets 文件夹导入代码片段：
  - a. 在 Visual Studio 中，在“工具”菜单上，单击“代码片段管理器”。
  - b. 在“代码片段管理器”对话框中，在“语言”列表中，单击 Visual C#。
  - c. 单击“添加”。
  - d. 在“代码片段目录”对话框中，转到 E:\Labfiles\Lab 14\Snippets 文件夹，然后单击“选择文件夹”。
  - e. 在“代码片段管理器”对话框中，单击“确定”。
- 4. 在 E:\Labfiles\Lab 14\Ex1\Starter 文件夹中打开 StressDataAnalyzer 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，转到 E:\Labfiles\Lab 14\Ex1\Starter 文件夹，单击 StressDataAnalyzer.sln，然后单击“打开”。
- 5. 检查 StressDataAnalyzer 应用程序的用户界面 (UI)。请注意应用程序的以下功能：
  - 压力测试数据由压力测试设备生成。数据存储在二进制数据文件中，当应用程序开始运行时，此应用程序会从此文件读取数据。该应用程序使用 Tree 对象将数据保存在内存中。
  - UI 包含两个主要区域。上方区域使用户能够指定用于匹配压力数据的条件。下方区域显示数据。
  - 压力测试数据条件如下：
    - i. 执行测试的日期。
    - ii. 执行测试时的温度。
    - iii. 测试期间施加的应力。
    - iv. 施加应力后产生的挠度。
    每个条件均使用滑块控件指定为一个范围。
  - 在选择要匹配的条件后，用户单击 **显示** 以生成语言集成查询 (LINQ) 查询，该查询从内存中的 **Tree** 对象获取匹配数据并显示结果。
  - a. 在解决方案资源管理器中，展开 **StressDataAnalyzer** 项目。
  - b. 双击 **DataAnalyzer.xml** 文件。

### 任务 2: 声明用于指定压力数据文件名和 Tree 对象的变量

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击 **任务列表**。
  - b. 如果 **任务列表** 正在显示 **用户任务**，在下拉列表框中单击 **注释**。
- 2. 在任务列表中，找到 **TODO - 声明文件名和树变量** 任务，然后双击此任务。此任务位于 **DataAnalyzer.xaml.cs** 类中。
- 3. 删除 **TODO - 声明文件名和树变量** 注释，然后添加代码以声明以下变量：
  - a. 一个名为 stressDataFilename 的私有常量 **string** 对象。使用字符串 "E:\\LabFiles\\Lab 14\\StressData.dat" 初始化该对象。这是保存压力数据的数据文件的名称。
  - b. 一个基于 **TestResult** 类型的私有 **Tree** 对象，名为 stressData。此 **Tree** 对象将保存从压力数据文件读取的数据。将此对象初始化为 null。

TestResult 类型是一个结构体，包含以下四个字段，分别对应每个压力测试记录的数据：

- TestDate。这是一个 `DateTime` 字段，包含执行压力测试的日期。
- Temperature。这是一个 `short` 字段，包含执行测试时的温度（单位：开尔文）。
- AppliedStress。这是另一个 `short` 字段，指定测试期间施加的应力（单位：千牛 (kN)）。
- Deflection。这是另一个 `short` 字段，指定施加应力时腹板的挠度（单位：毫米 (mm)）。

TestResult 类型实现了 IComparable 接口。测试数据的比较基于 Deflection 字段的值。

您的代码应类似于以下代码示例。

```csharp
public partial class DataAnalyzer : Window
{
    // Declare a string variable to hold the name of the file
    // that contains the stress test data.
    private const string StressDataFilename =
        @"E:\\LabFiles\\Lab 14\\StressData.dat";

    // Declare a Tree variable to hold the loaded data.
    private Tree<TestResult> stressData = null;

    public DataAnalyzer()
    {
        ...
    }
}
```

### 任务 3: 添加读取测试数据的方法

- 1. 在任务列表中，找到 TODO - 添加读取 StressData 文件内容的方法 任务，然后双击此任务。
- 2. 删除 TODO - 添加读取 StressData 文件内容的方法 注释，然后添加以下代码示例中的方法，该方法名为 ReadTestData。此方法从文件读取压力数据并填充 Tree 对象。您无需完全了解此方法的工作原理，因此可以手动键入此代码，也可以使用 Mod14ReadTestData 代码片段。

```csharp
private void ReadTestData()
{
    // Open a stream over the file that holds the test data.
    using (FileStream readStream = File.Open(stressDataFilename, FileMode.Open))
    {
        // The data is serialized as TestResult instances.
        // Use a BinaryFormatter object to read the stream and
        // deserialize the data.
        BinaryFormatter formatter = new BinaryFormatter();
        TestResult initialNode = (TestResult)formatter.Deserialize(readStream);
        // Create the binary tree and use the first item retrieved
        // as the root node. (Note: The tree will likely be
        // unbalanced, because it is probable that most nodes will
        // have a value that is greater than or equal to the value in
        // this root node - this is because of the way in which the
        // test results are generated and the fact that the TestResult
        // class uses the deflection as the discriminator when it
        // compares instances.)
        stressData = new Tree<TestResult>(initialNode);
        // Read the TestResult instances from the rest of the file
        // and add them into the binary tree.
        while (readStream.Position < readStream.Length)
        {
            TestResult data = (TestResult)formatter.Deserialize(readStream);
            stressData.Insert(data);
        }
    }
}
```

- 要使用代码片段，请键入 Mod14ReadTestData 然后按两次 TAB 键。

### 任务 4: 使用 BackgroundWorker 对象读取测试数据

- 1. 在 Window_Loaded 方法中，添加代码以执行以下任务：
  - a. 创建名为 workerThread 的 BackgroundWorker 对象。
  - b. 配置 workerThread 对象；该对象不应报告进度或支持取消。

您的代码应类似于以下代码示例。

```csharp
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    // Read the test data and populate the binary tree.
    // Use a BackgroundWorker object to avoid tying up the UI.
    BackgroundWorker workerThread = new BackgroundWorker();
    workerThread.WorkerReportsProgress = false;
    workerThread.WorkerSupportsCancellation = false;
}
```

- 2. 在 Window_Loaded 方法中，为 workerThread.DoWork 事件添加事件处理程序。引发事件时，事件处理程序应调用 ReadTestData 方法。您的代码应类似于以下代码示例。

```csharp
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    ...
    workerThread.DoWork += (o, args) =>
    {
        this.ReadTestData();
    };
}
```

- 3. 为 workerThread.RunWorkerComplete 事件添加事件处理程序。引发事件时，事件处理程序应执行以下任务：a. 启用 displayResults 按钮。b. 在 Windows Presentation Foundation (WPF) 窗口底部的状态栏中的 statusMessage StatusBarItem 中显示消息“Ready”。

提示：设置状态栏项的 Content 属性以在该项中显示消息。

您的代码应类似于以下代码示例。





```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    ...
    workerThread.RunWorkerCompleted += (o, args) =>
    {
        this.displayResults.IsEnabled = true;
        this.statusMessage.Content = "Ready";
    };
}
```

- 4. 在 Window_Load 方法末尾，添加代码以执行以下任务：
  - a. 以异步方式启动 workerThread BackgroundWorker 对象。
  - b. 在 WPF 窗口底部状态栏的 statusMessage 项中显示消息 "Reading Test Data..."。
  - 你的代码应类似于以下代码示例。

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    ...
    workerThread.RunWorkerAsync();
    this.statusMessage.Content = "Reading test data ...";
}
```

## 任务 5：定义 LINQ 查询

- 1. 在任务列表中，找到“TODO - 定义 LINQ 查询”任务，然后双击该任务。此任务位于 CreateQuery 方法中。

- 2. 使用定义名为 query 的 IEnumerable<TestResult> 对象的代码替换方法中的现有代码。使用 LINQ 查询初始化 query 变量，该查询检索 stressData 树中满足以下条件的所有 TestResult 对象。查询应按 TestDate 属性对返回值进行排序。查询应使用以下条件评估每个对象：
  - a. TestDate 属性的值大于或等于 dateStart 参数值。
  - b. TestDate 属性的值小于或等于 dateEnd 参数值。
  - c. Temperature 属性的值大于或等于 temperatureStart 参数值。
  - d. Temperature 属性的值小于或等于 temperatureEnd 参数值。
  - e. AppliedStress 属性的值大于或等于 appliedStressStart 参数值。
  - f. AppliedStress 属性的值小于或等于 appliedStressEnd 参数值。
  - g. Deflection 属性的值大于或等于 deflectionStart 参数值。
  - h. Deflection 属性的值小于或等于 deflectionEnd 参数值。

你的代码应类似于以下代码示例。

```
private IEnumerable<TestResult> CreateQuery
(DateTime dateStart, DateTime dateEnd, short temperatureStart,
short temperatureEnd, short appliedStressStart, short
appliedStressEnd, short deflectionStart, short deflectionEnd)
{
    IEnumerable<TestResult> query =
        from result in stressData
        where result.TestDate >= dateStart &&
        result.TestDate <= dateEnd &&
        result.Temperature >= temperatureStart &&
        result.Temperature <= temperatureEnd &&
        result.AppliedStress >= appliedStressStart &&
        result.AppliedStress <= appliedStressEnd &&
        result.Deflection >= deflectionStart &&
        result.Deflection <= deflectionEnd &&
        orderby result.TestDate
        select result;
}
```

- 3. 在方法末尾，返回 query 对象。

你的代码应类似于以下代码示例。

```
private IEnumerable<TestResult> CreateQuery
(DateTime dateStart, DateTime dateEnd, short temperatureStart,
short temperatureEnd, short appliedStressStart, short
appliedStressEnd, short deflectionStart, short deflectionEnd)
{
    ... select result;
    return query;
}
```

- 4. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 6：执行查询

- 1. 在任务列表中，找到“TODO - 执行 LINQ 查询”任务，然后双击该任务。此任务位于 FormatResults 方法。该方法将 TestResult 对象的可枚举集合作为参数，并生成包含格式化的 TestResult 对象列表的字符串。该参数是 CreateQuery 方法返回的项。遍历此列表将运行 LINQ 查询。

- 2. 删除“TODO - 执行 LINQ 查询”注释，然后向 FormatResults 方法添加代码以执行以下任务：
  - 对于查询返回的每个项，将每个项的详细信息格式化并追加到 builder StringBuilder 对象。每个项应按双制表符分隔格式显示以下属性：
    - i. TestDate
    - ii. Temperature
    - iii. AppliedStress
    - iv. Deflection

你的代码应类似于以下代码示例。

```
private string FormatResults(IEnumerable<TestResult> query)
{
    ...
    builder.Append("TestDate\t\tTemperature\tApplied Stress\tDeflection\n");
    // Iterate through the results and format each item found.
    foreach (var item in query)
    {
        builder.Append(String.Format("{0:d}\t\t{1}\t\t{2}\t\t{3}\n",
            item.TestDate,
            item.Temperature,
            item.AppliedStress,
            item.Deflection));
    }

    // Return the string that is constructed by using the
    // StringBuilder object.
    return builder.ToString();
}
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 7：使用 BackgroundWorker 对象运行查询

- 1. 在任务列表中，找到“TODO - 添加 BackgroundWorker DoWork 事件处理程序以调用查询操作”任务，然后双击该任务。此任务位于 DisplayResults_Click 方法。该方法调用 CreateQuery 方法以生成与用户指定的条件匹配的 LINQ 查询，然后使用名为 workerThread 的 BackgroundWorker 对象运行查询以生成和格式化结果。

- 2. 删除“TODO - 添加 BackgroundWorker DoWork 事件处理程序以调用查询操作”注释，然后为 workerThread.DoWork 事件定义事件处理程序。向事件处理程序添加代码以调用 FormatResults 方法，将 query 对象作为参数传递给该方法。将该方法返回的值存储在 DoWork 事件处理程序的 Result 参数中。

你的代码应类似于以下代码示例。

```
private void DisplayResults_Click(object sender, RoutedEventArgs e)
{
    try
    {
        ...

        workerThread.WorkerSupportsCancellation = false;

        // Return the formatted string as the result of the background
        // operation.
        workerThread.DoWork += (o, args) =>
        {
            args.Result = FormatResults(query);
        };
        ...
    }
}
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 8：显示结果

- 1. 在 DoWork 事件的事件处理程序下方，为 workerThread.RunWorkerComplete 事件添加事件处理程序。向事件处理程序添加代码以执行以下任务：
  - a. 使用 RunWorkerComplete 事件处理程序的 Result 参数值更新 results.Text 属性。
  - b. 启用 displayResults 按钮。
  - c. 将 statusMessage 状态栏项更新为 "就绪"。

你的代码应类似于以下代码示例。

```
private void DisplayResults_Click(object sender, RoutedEventArgs e)
{
    try
    {
        ...
        workerThread.DoWork += (o, args) =>
        {
            args.Result = FormatResults(query);
        };
        // When the BackgroundWorker object has completed reading
        // the test data, display the results, set the status bar
        // to "Ready", and enable the displayResults button.
        workerThread.RunWorkerCompleted += (o, args) =>
        {
            this.results.Text = args.Result as string;
            this.displayResults.IsEnabled = true;
            this.statusMessage.Content = "Ready";
        };
    }
}
...
```

- 2. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 9：测试解决方案

- 1. 运行应用程序：
  - 在“调试”菜单上，单击“启动不调试”。

- 2. 单击“显示”，并记录显示按钮旁边显示的 Time (ms) 值。

- 3. 再单击两次“显示”。这些操作的时间可能会低于初始查询所花费的时间，因为各种内部数据结构已初始化。记录这些时间。

注意：显示的时间是使用 LINQ 查询获取数据所需的时间，而不是格式化和显示此数据所花费的时间。这就是为什么在检索数据后几秒钟内会出现“获取结果”消息的原因。

- 4. 查询完成后，检查窗口下方框中的内容。搜索应返回 40,641 个值。

- 5. 使用 DatePicker 和滑块控件将搜索条件修改为以下表中的值，然后再次单击“显示”。

| 条件 | 值 |
|---|---|
| 测试日期 | 从 02/01/2009 到 02/28/2009 |
| 温度 | 从 250 到 450 |

- 6. 查询完成后，检查窗口下方框中的内容。搜索应返回 1,676 个值。记录时间，它



完成搜索所需的时间应少于您在步骤 3 中记录的时间。请记下这些值，以便在练习 2 中进行比较。

- 7. 关闭“应力数据分析器”窗口，然后返回到 Visual Studio。

目前，对数据的任何搜索都会使用所有四个条件——日期、温度、施加的应力和挠度——而不考虑 UI 中指定的值。如果用户未更改任何条件的默认值，应用程序生成的 LINQ 查询仍然包含每个字段的条件。这效率相当低。但是，您可以构建动态 LINQ 查询，以便仅根据运行时指定的条件生成自定义查询。您将在下一个练习中实现此功能。

## 练习 2：构建动态 LINQ 查询

### 任务 1：打开 StressDataAnalyzer 解决方案

- 1. 在 E:\Labfiles\Lab 14\Ex2\Starter 文件夹中打开 StressDataAnalyzer 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 14\Ex2\Starter 文件夹，单击 StressDataAnalyzer.sln，然后单击“打开”。

- 2. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上单击“任务列表”。
  - b. 如果“任务列表”正在显示“用户任务”，在下拉列表框中单击“注释”。

- 3. 检查 StressDataAnalyzer 应用程序的修改后的 UI。请注意应用程序的以下功能：
  - UI 是练习 1 中使用的 UI 的扩展版本。用户可以通过使用复选框指定要应用的条件。未选中的任何条件都不会包含在 LINQ 查询中。
  - 用户可以通过选择窗口“Order By”部分中的相应单选按钮来更改数据显示的顺序。
  - 用户可以通过选择“限制”复选框并使用滑块控件指定项目数来限制查询返回的项目数。
  - a. 在“解决方案资源管理器”中，展开 StressDataAnalyzer 项目。
  - b. 双击 DataAnalyzer.xml 文件。

### 任务 2：为查询条件动态构建 Lambda 表达式

- 1. 在任务列表中找到 TODO - 完成 BuildLambdaExpressionForQueryCriteria 方法任务，然后双击此任务。此任务位于 BuildLambdaExpressionForQueryCriteria 方法中。

BuildLambdaExpressionForQueryCriteria 方法从作为参数传递的值动态构建 Lambda 表达式。共有 12 个参数，分为四组。dateRangeSpecified 参数是一个布尔值，指示用户是否在窗口中选择了日期条件，startDate 和 endDate 参数包含用户指定的开始日期和结束日期值。如果 dateRangeSpecified 参数为 false，则日期不会包含在匹配应力数据的条件中。其余参数也适用相同的逻辑。

BuildLambdaExpressionForQueryCriteria 方法返回的值是一个 Expression 对象。Expression 类型将强类型 Lambda 表达式表示为表达式树形式的数据结构。类型参数是一个委托，指示 Lambda 表达式的形式。在 BuildLambdaExpressionForQueryCriteria 方法中，Lambda 表达式采用 TestResult 对象，并返回一个布尔值，指示是否应将此对象包含在运行 Lambda 表达式生成的结果中。

此方法中的现有代码创建对名为 lambda 的 Expression 对象的引用。您将添加代码，使用表示与 12 个参数指定的查询条件匹配的 Lambda 表达式的表达式树来填充此对象。如果用户未指定任何查询条件，则此方法返回 null 值。

> 注意：Expression 类型位于 System.Linq.Expressions 命名空间中。应用程序为该命名空间创建了名为 Expressions 的别名。在 WPF 应用程序中，如果不使用限定的命名空间，则无法引用 Expression 类型，因为 WPF 程序集中也包含名为 Expression 的类型。

- 2. 删除 TODO - 完成 BuildLambdaExpressionForQueryCriteria 方法注释，然后添加代码以执行以下任务：

  - a. 为 TestResult 类型创建名为 testResultType 的 Type 引用。

    提示：以这种方式创建类型引用可使您反复引用对象类型，而无需反复调用 **typeof** 方法。与检索对象引用相比，**typeof** 方法的开销相对较大。

  - b. 使用 Expressions.Expression.Parameter 静态方法创建名为 itemBeingQueried 的 Expressions.ParameterExpression 对象。将 testResultType 引用指定为参数的类型，并使用字符串 "item" 作为参数的名称。

    提示：作为方法调用第二个参数传递的字符串定义了 Lambda 表达式如何引用正在查询的对象。在此示例中，生成的表达式的一部分将类似于 "item.TestDate >> startDate"。

    您的代码应类似于以下代码示例。

    ```
    private Expressions.Expression<Func<TestResult, bool>>
    BuildLambdaExpressionForQueryCriteria
    (...) {
        ...
        if ((dateRangeSpecified || temperatureRangeSpecified ||
            appliedStressRangeSpecified || deflectionRangeSpecified)
        {
            // Create the expression that defines the parameter for the
            // lambda expression.
            // The type is TestResult, and the lambda expression refers to
            // it with the name "item".
            Type testResultType = typeof(TestResult);
            Expressions.ParameterExpression itemBeingQueried =
                Expressions.Expression.Parameter(testResultType, "item");
            ...
        }
        ...
    }
    ```

- 3. 向方法添加代码以创建以下 Expressions.BinaryExpression 对象；每个对象的初始值都应为 null：

  - a. dateCondition
  - b. temperatureCondition
  - c. appliedStressCondition
  - d. deflectionCondition

  您将使用与传递到方法的参数匹配的查询条件填充这些表达式对象。然后，您将把这些表达式对象组合在一起，以形成完整的 Lambda 表达式树。

  您的代码应类似于以下代码示例。

  ```
  if (dateRangeSpecified || temperatureRangeSpecified ||
  appliedStressRangeSpecified || deflectionRangeSpecified)
  {
      ...
      // Create expressions for each of the possible conditions.
      Expressions.BinaryExpression dateCondition = null;
      Expressions.BinaryExpression temperatureCondition = null;
      Expressions.BinaryExpression appliedStressCondition = null;
      Expressions.BinaryExpression deflectionCondition = null;
      ...
  }
  ```

- 4. 向方法添加代码以调用 BuildDateExpressionBody 方法，并将结果存储在 dateCondition 对象中。将以下值作为参数传递给方法调用：

  - a. dateRangeSpecified
  - b. startDate
  - c. endDate
  - d. testResultType
  - e. itemBeingQueried

  > 注意：BuildDateExpressionBody 方法返回一个 BinaryExpression 对象，该对象根据 startDate 和 endDate 值检查应力测试数据。您将在下一个任务中更新 BuildDateExpressionBody 方法。

  您的代码应类似于以下代码示例。

  ```
  if (dateRangeSpecified || temperatureRangeSpecified ||
      appliedStressRangeSpecified || deflectionRangeSpecified)
  {
      ...
      // Build Boolean expressions for each of the possible criteria
      // that the user specifies.
      // These methods calls may return null if the user did not
      // specify criteria for a property.
      dateCondition = BuildDateExpressionBody(
          dateRangeSpecified, startDate, endDate,
          testResultType, itemBeingQueried);
      ...
  }
  ```

- 5. 向方法添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 temperatureCondition 对象中。将以下值作为参数传递给方法调用：

  - a. temperatureRangeSpecified
  - b. fromTemperature
  - c. toTemperature
  - d. testResultType
  - e. 包含值 "Temperature" 的字符串
  - f. itemBeingQueried

  > 注意：BuildNumericExpressionBody 方法也返回一个 BinaryExpression 对象，该对象将构成动态 LINQ 查询的一部分。在此情况下，查询此部分检查的数据将包含数值而不是 DateTime 值，并且正在检查的字段名为 Temperature。您将在实验的后面部分更新 BuildNumericExpressionBody 方法。

  您的代码应类似于以下代码示例。

  ```
  dateCondition = BuildDateExpressionBody(
      dateRangeSpecified, startDate, endDate,
      testResultType, itemBeingQueried);
  temperatureCondition = BuildNumericExpressionBody(
      temperatureRangeSpecified, fromTemperature, toTemperature,
      testResultType, "Temperature", itemBeingQueried);
  ```





- 6. 向方法中添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 appliedStressCondition 对象中。将以下值作为参数传递给方法调用：

  - a. appliedStressRangeSpecified
  - b. fromStressRange
  - c. toStressRange
  - d. testResultType
  - e. 包含值 "AppliedStress" 的字符串
  - f. itemBeingQueried

你的代码应类似于以下代码示例。

```
temperatureCondition = BuildNumericExpressionBody(
temperatureRangeSpecified, fromTemperature, toTemperature,
testResultType, "Temperature", itemBeingQueried);

appliedStressCondition = BuildNumericExpressionBody(
appliedStressRangeSpecified, fromStressRange, toStressRange,
testResultType, "AppliedStress", itemBeingQueried);
```

- 7. 向方法中添加代码以调用 BuildNumericExpressionBody 方法，并将结果存储在 deflectionCondition 对象中。将以下值作为参数传递给方法调用：

  - a. deflectionRangeSpecified
  - b. fromDeflection
  - c. toDeflection
  - d. testResultType
  - e. 包含值 "Deflection" 的字符串
  - f. itemBeingQueried

你的代码应类似于以下代码示例。

```
appliedStressCondition = BuildNumericExpressionBody(
appliedStressRangeSpecified, fromStressRange, toStressRange,
testResultType, "AppliedStress", itemBeingQueried);

deflectionCondition = BuildNumericExpressionBody(
deflectionRangeSpecified, fromDeflection, toDeflection,
testResultType, "Deflection", itemBeingQueried);
```

- 8. 向方法中添加代码以调用 BuildLambdaExpressionBody 方法，并将结果存储在名为 body 的新 Expressions.Expression 对象中。将 dateCondition、temperatureCondition、appliedStressCondition 和 deflectionCondition 对象作为参数传递给该方法。

> 注意：BuildLambdaExpressionBody 方法接受四个表达式对象，每个对象都对 TestResult 对象中的单个属性进行求值，并将它们组合成一个完整的 lambda 表达式，该表达式对用户指定条件的所有属性进行求值。你将在实验的后面部分完成 BuildLambdaExpressionBody 方法。

你的代码应类似于以下代码示例。

```
if (dateRangeSpecified || temperatureRangeSpecified ||
appliedStressRangeSpecified || deflectionRangeSpecified)
{
    ...

    // Combine the Boolean expressions together into a single body.
    // Expressions.Expression body = BuildLambdaExpressionBody(
    //     dateCondition, temperatureCondition,
    //     appliedStressCondition, deflectionCondition);
    ...
}
```

- 9. 向方法中添加代码以调用 Expression.Lambda 泛型方法，并将响应存储在 lambda 对象中。Expression.Lambda 方法应从 body Expression 对象中的 lambda 表达式主体和 itemBeingQueried ParameterExpression 对象构造 lambda 表达式。将委托类型 Func<TestResult, bool> 指定为方法的类型参数。

> 提示：静态 Expression.Lambda 方法构建一个表示已完成 lambda 表达式的表达式树，包括表达式正在查询的数据。

你的代码应类似于以下代码示例。

```
if (dateRangeSpecified || temperatureRangeSpecified ||
appliedStressRangeSpecified || deflectionRangeSpecified)
{
    ...
}

// Build the lambda expression by using the parameter and the
// body expressions.
lambda = Expressions.Expression.Lambda<Func<TestResult, bool>>(
    body, itemBeingQueried);
}
```

- 10. 生成项目并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 3：动态生成日期表达式树

- 1. 在任务列表中，找到 TODO - 完成 BuildDateExpressionBody 方法 任务，然后双击此任务。此任务位于 BuildDateExpressionBody 方法中。

此方法中的现有代码定义了一个名为 dateCondition 的 BinaryExpression 对象。该对象将用于返回对日期值进行求值的表达式树。然后，该方法检查 dateRangeSpecified 参数是否为 true。你将向此条件语句添加代码，以生成与以下示例中的条件等效的表达式树。

```
item.TestDate >= startDate && item.TestDate <= endDate
```

如果用户未指定任何日期条件，此方法将返回一个空表达式树。

- 2. 删除 TODO - 完成 BuildDateExpressionBody 方法 注释，然后添加代码以创建名为 testDateProperty 的新 MemberInfo 对象。调用 GetProperty 方法以生成从 testResultType 类型参数中检索 TestDate 属性的代码。将字符串 "TestDate" 作为参数传递给 GetProperty 方法。你的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
    // Generate the expression:
    //
    // item.TestDate >= startDate
    //
    MemberInfo testDateProperty = 
    testResultType.GetProperty("TestDate");
    ... 
}
```

- 3. 向方法中添加代码以创建名为 testDateMember 的 MemberExpression 对象。通过调用 Expression.MakeMemberAccess 方法并将 itemBeingQueried 参数和 testDateProperty 值作为参数传递给该方法，来填充该对象。

> 注意：MemberExpression 对象是表示访问正在查询的对象的属性的表达式。在此示例中，该对象表示 item.TestDate 属性。

你的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
 MemberInfo testDateProperty = 
 testResultType.GetProperty("TestDate");
 
 Expressions.MemberExpression testDateMember = 
 Expressions.Expression.MakeMemberAccess(
 itemBeingQueried, testDateProperty);
}
```

- 4. 添加代码以创建名为 lowerDate 的 Expressions.ConstantExpression 对象，并使用调用 Expressions.Expression.Constant 方法的结果填充该对象。将 startDate 参数作为参数传递给方法调用。

> 注意：ConstantExpression 对象是表示对常量值求值结果的表达式。在此示例中，该对象表示 startDate 变量中的值。

你的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
 ...
 Expressions.MemberExpression testDateMember =
 Expressions.Expression.MakeMemberAccess(
     itemBeingQueried, testDateProperty);
 Expressions.ConstantExpression lowerDate =
     Expressions.Expression.Constant(startDate);
}
```

- 5. 添加代码以创建名为 lowerDateCondition 的 Expressions.BinaryExpression 对象，并使用调用 Expressions.Expression.GreaterThanOrEqual 方法的结果填充该对象。将 testDateMember 和 lowerDate 对象作为参数传递给方法调用。

> 注意：GreaterThanOrEqual 方法生成一个二元表达式，该表达式组合 testDateMember 对象（表示表达式中的 "this.startDate" 部分）和 lowerDate 对象（表示表达式中的 "startDate" 部分），以生成表达式 "this.startDate >= startDate" 的树。

你的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
    ...
    Expressions.ConstantExpression lowerDate =
    Expressions.Expression.Constant(startDate);
    Expressions.BinaryExpression lowerDateCondition =
    Expressions.Expression.GreaterThanOrEqual(
    testDateMember, lowerDate);
}
```

- 6. 使用在步骤 4 和 5 中看到的相同原则，添加代码以执行以下任务：

  - a. 通过将 endDate 参数作为参数传递给方法调用，创建名为 upperDate 的 ConstantExpression 对象。

  - b. 通过调用 Expression.LessThanOrEqual 方法，创建名为 upperDateCondition 的 BinaryExpression 对象。将 testDateMember 和 upperDate 对象作为参数传递给方法调用。

> 注意：此代码应生成日期求值表达式的第二部分，该部分表示 "endDate <= testDateMember"。





你的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
    ...
    Expressions.BinaryExpression lowerDateCondition =
        Expressions.Expression.GreaterThanOrEqual(
            testDateMember, lowerDate);
    // Generate the expression:
    // item.TestDate <= endDate
    Expressions.ConstantExpression upperDate =
        Expressions.Expression.Constant(endDate);
    Expressions.BinaryExpression upperDateCondition =
        Expressions.Expression.LessThanOrEqual(
            testDateMember, upperDate);
}
```

- 7. 将 lowerDate 和 upperDate ExpressionTree 对象中的表达式合并为单个布尔表达式树，当两个条件均为真时返回 true，否则返回 false；调用 Expressions.Expression.AndAlso 静态方法将表达式合并在一起，并将结果存储在 dateCondition 对象中。

注意：Expressions.Expression.AndAlso 方法将你刚刚创建的两个离散表达式，“item.TestDate >= startDate” 和 “Item.TestDate <= endDate” 合并为一个 BinaryExpression 对象，该对象表示表达式 “Item.TestDate >= startDate && Item.TestDate <= endDate”。

你的代码应类似于以下代码示例。

```
if (dateRangeSpecified)
{
    // Combine the expressions with the && operator.
    dateCondition = Expressions.Expression.AndAlso(
        lowerDateCondition, upperDateCondition);
}
```

- 8. 生成项目并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：动态生成数值表达式树

- 1. 在任务列表中，找到 TODO - 完成 BuildNumericExpressionBody 方法 任务，然后双击此任务。此任务位于 BuildNumericExpressionBody 方法中。

此方法中的现有代码定义了一个名为 booleanCondition 的 BinaryExpression 对象。该对象将用于返回基于 short 整数值计算条件的表达式树。你将向此条件语句添加代码，以构建与以下代码示例中的表达式等效的表达式树，其中 propertyName 表示 propertyName 参数中的值。

- 2. 删除 TODO - 完成 BuildNumericExpressionBody 方法 注释，然后通过执行以下任务添加代码以生成表达式的前半部分：

  - a. 创建一个名为 testProperty 的新 MemberInfo 对象。调用 GetProperty 方法以生成代码，从 testResultType 类型参数中检索 propertyName 参数指定的属性。

  - b. 创建一个名为 testMember 的 MemberExpression 对象，表示访问 testProperty 对象指定的属性；调用静态 Expression.MakeMemberAccess 方法，将 itemBeingQueried 参数和 testProperty 对象作为参数传递。

  - c. 通过调用 Expression.Constant 方法创建一个名为 lowerValue 的 ConstantExpression 对象。将 lowerRange 参数作为参数传递给方法调用。

  - d. 创建一个名为 lowerValueCondition 的 BinaryExpression 对象，将 testMember 和 lowerValue 表达式对象合并为 GreaterThanOrEqual 二元表达式。

> 提示：你的代码应构建目标表达式的前半部分，该部分表示 "item.PropertyName >= lowerRange"，其中 PropertyName 表示 propertyName 参数的值。你的代码应使用与生成任务 3 中表达式时类似的语法。

你的代码应类似于以下代码示例。

```
private Expressions.BinaryExpression BuildNumericExpressionBody(bool
rangeSpecified, short lowerRange, short upperRange, Type
testResultType, string propertyName, Expressions.ParameterExpression
itemBeingQueried)
{
    ...
    if (rangeSpecified)
    {
        // Generate the expression:
        //
        // item.<Property> >= LowerRange
        MemberInfo testProperty =
            testResultType.GetProperty(propertyName);

        Expressions.MemberExpression testMember =
            Expressions.Expression.MakeMemberAccess(
            itemBeingQueried, testProperty);

        Expressions.ConstantExpression lowerValue =
            Expressions.Expression.Constant(lowerRange);

        Expressions.BinaryExpression lowerValueCondition =
            Expressions.Expression.GreaterThanOrEqual(
            testMember, lowerValue);
        ...
    }
}
```

- 3. 添加代码以生成目标表达式的后半部分，通过执行以下任务：

  - a. 通过调用静态 Expression.Constant 方法创建一个名为 upperValue 的 ConstantExpression 对象。将 upperRange 参数作为参数传递给方法调用。

  - b. 创建一个名为 upperValueCondition 的 BinaryExpression 对象，将 testMember 和 upperValue 表达式对象合并为 LessThanOrEqual 二元表达式。

> 提示：你的代码应构建目标表达式的后半部分，该部分表示 "itemPropertyName <= upperRange"，其中 PropertyName 表示 propertyName 参数的值。你的代码应再次使用与生成任务 3 中表达式时类似的语法。

你的代码应类似于以下代码示例。

```
if (rangeSpecified)
{
    ...
    // Generate the expression:
    // item.<Property> <= upperRange
    //
    Expressions.ConstantExpression upperValue =
        Expressions.Expression.Constant(upperRange);

    Expressions.BinaryExpression upperValueCondition =
        Expressions.Expression.LessThanOrEqual(
            testMember, upperValue);
}
```

- 4. 在方法末尾，添加代码以将 booleanCondition 对象设置为使用静态 Expressions.Expression.AndAlso 方法合并 lowerValueCondition 和 upperValueCondition 表达式的表达式。

你的代码应类似于以下代码示例。

```
if (rangeSpecified)
{
    ...
    // Combine the expressions with &&
    booleanCondition =
        Expressions.Expression.AndAlso(
            lowerValueCondition, upperValueCondition);
}
```

- 5. 生成项目并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 5：合并表达式树

- 1. 在任务列表中，找到 TODO - 完成 BuildLambdaExpressionBody 方法 任务，然后双击此任务。此任务位于 BuildLambdaExpressionBody 方法中。

此方法采用四个参数，用于定义用户可输入的每个可能条件的表达式树。如果缺少任何条件，则相应的表达式树为 null。此方法的目的是将这些表达式树合并为一个整体表达式树，其中包含用户输入的所有条件。

此方法中的现有代码创建了一个名为 body 的 Expression 对象。该对象将包含构成 LINQ 查询主体的合并二元表达式。如果用户未指定任何条件，则 body 对象将被分配一个包含布尔常量 true 的表达式树。此表达式树会导致检索所有项。

- 2. 删除 TODO - 完成 BuildLambdaExpressionBody 方法 注释，然后添加代码以检查 dateCondition 参数是否为 null。如果不是，则将 body 对象设置为 dateCondition 表达式树。你的代码应类似于以下代码示例。

你的代码应类似于以下代码示例。

```
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    Expressions.Expression body = null;
    if (dateCondition != null)
    {
        body = dateCondition;
    }
    ...
}
```

- 3. 添加代码以检查 temperatureCondition 参数是否为 null，如果不是，则执行以下任务：

  - a. 如果 body 对象为 null，则将 body 对象设置为 temperatureCondition 表达式树。

  - b. 如果 body 对象不为 null，则使用静态 Expressions.Expression.AndAlso 方法将 body 对象中的表达式树与 temperatureCondition 参数中的表达式树合并。将结果分配给 body 对象。

你的代码应类似于以下代码示例。

```
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    // Add the temperatureCondition expression.
    if (temperatureCondition != null)
    {
        if (body == null)
        {
            body = temperatureCondition;
        }
```





}
else
{
    body = Expressions.Expression.AndAlso(
        body, temperatureCondition);
}
...
}

- 4. 重复步骤 3 中的逻辑，并将 appliedStressCondition 参数定义的表达式树添加到 body 表达式树中。
- 你的代码应类似于以下代码示例。

```
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    // Repeat the same logic for the remaining condition expressions.
    // if (appliedStressCondition != null)
    {
        if (body == null)
        {
            body = appliedStressCondition;
        }
        else
        {
            body = Expressions.Expression.AndAlso(
                body, appliedStressCondition);
        }
    }
    ...
}
```

- 5. 重复步骤 3 中的逻辑，并将 deflectionCondition 参数定义的表达式树添加到 body 表达式树中。
- 你的代码应类似于以下代码示例。

```
private Expressions.Expression BuildLambdaExpressionBody(...)
{
    ...
    // Repeat the same logic for the remaining condition expressions.
    ...
    if (deflectionCondition != null)
{
    if (body == null)
    {
        body = deflectionCondition;
    }
    else
    {
        body = Expressions.Expression.AndAlso(
            body, deflectionCondition);
    }
}
...
}
```

- 6. 生成项目并更正任何错误：
- * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 6：为 OrderBy 语句生成 lambda 表达式

- 1. 在任务列表中，找到 BuildLambdaExpressionForOrderBy 方法中的 TODO - 创建类型引用和 ParameterExpression 任务，然后双击此任务。此任务位于 BuildLambdaExpressionForOrderBy 方法中。

此方法的目的是构造一个指定数据检索顺序的表达式。此方法的参数是 OrderByKey 枚举中的一个值。此枚举定义为应用程序的一部分，包含以下值：ByDate、ByTemperature、ByAppliedStress、ByDeflection 和 None。以下代码示例显示此方法生成的 lambda 表达式的形式。

```
item => item.Property
```

在此示例中，Property 引用 TestResult 类型中与传入方法的参数对应的属性。如果用户未指定排序键，此方法将返回 null 值。

- 2. 删除 BuildLambdaExpressionForOrderBy 方法中的 TODO - 创建类型引用和 ParameterExpression 注释，然后通过执行以下任务向该方法添加代码，以创建定义 lambda 表达式参数的 ParameterExpression 对象：

注意：你需要创建对 TestResult 对象的 Type 引用，并且 lambda 表达式应使用名为 item 的对象。

- a. 使用 typeof 运算符并将 TestResult 对象作为参数传递，创建名为 TestResultType 的 Type 引用。

- b. 使用静态 Expressions.Expression.Parameter 方法创建名为 itemBeingQueried 的 ParameterExpression 对象。将 testResultType 对象和包含文本 "item" 的字符串作为参数指定给该方法。

你的代码应类似于以下代码示例。

```
private Expressions.Expression<Func<TestResult, ValueType>>
BuildLambdaExpressionForOrderBy(OrderByKey orderByKey)
{
    ...

    if (orderByKey != OrderByKey.None)
    {
        // Create the expression that defines the parameter for the
        // lambda expression.
        // The type is TestResult, and the lambda expression refers to
        // it with the name "item".

        Type testResultType = typeof(TestResult);
        Expressions.ParameterExpression itemBeingQueried =
            Expressions.Expression.Parameter(testResultType, "item");

        ...
    }
    ...
}
```

- 3. 在 BuildLambdaExpressionForOrderBy 方法中，将 TODO - 创建 MemberExpression 和 MemberInfo 对象 注释替换为执行以下任务的代码：

- a. 创建名为 sortKey 的 MemberExpression 对象，并将此对象初始化为 null。

- b. 创建名为 property 的 MemberInfo 对象，并将此对象初始化为 null。

你的代码应类似于以下代码示例。

```
if (orderByKey != OrderByKey.None)
{
    ...
    // Create the expression that will define the sort key that
    // the lambda expression returns.
    // This expression will reference one of the properties in the
    // TestResult structure depending on the key that the user
    // specifies.
    Expressions.MemberExpression sortKey = null;
    MemberInfo property = null;
    ...
}
```

- 4. 将 TODO - 计算 orderByKey 参数以确定要排序的属性 - 注释替换为用于计算 orderByKey 参数的代码。使用 testResultType 变量的 GetProperty 方法生成代码，以从指定为 lambda 表达式参数的项中检索相应的属性值。将结果存储在 property 变量中。以下表格列出了根据 orderByKey 参数的值要使用的每个属性的名称。

| orderByKey 值 | testResultType 要使用的属性 |
|---|---|
| ByDate | "TestDate" |
| ByTemperature | "Temperature" |
| ByAppliedStress | "AppliedStress" |
| ByDeflection | "Deflection" |

注意：在 BuildLambdaExpressionForOrderBy 方法开头附近，一个条件语句会阻止方法在 orderByKey 参数的值为 OrderByKey.None 时执行此代码；因此，你无需检查此值。

你的代码应类似于以下代码示例。

```
if (orderByKey != OrderByKey.None)
{
    ...

    MemberInfo property = null;

    switch (orderByKey)
    {
        case OrderByKey.ByDate:
            // If the user selected the date column, set the property
            // object to TestDate.
            property = testResultType.GetProperty("TestDate");
            break;

        case OrderByKey.ByTemperature:
            // If the user selected the temperature column, set the
            // property object to Temperature.
            property = testResultType.GetProperty("Temperature");
            break;

        case OrderByKey.ByAppliedStress:
            // If the user selected the applied stress column, set the
            // property object to AppliedStress.
            property = testResultType.GetProperty("AppliedStress");
            break;

        case OrderByKey.ByDeflection:
            // If the user selected the deflection column, set the
            // property object to Deflection.
            property = testResultType.GetProperty("Deflection");
            break;
    }
    ...
}
```

- 5. 将 TODO - 构造指定 OrderBy 字段的表达式 注释替换为代码，该代码从 itemBeingQueried 变量指定的项中检索 property 变量指定的值。为此，请调用静态 Expressions.Expression.MakeMemberAccess 方法，并将 itemBeingQueried 表达式树和 property 对象作为参数传递给此方法。

你的代码应类似于以下代码示例。

```
if (orderByKey != OrderByKey.None)
{
    // ...

    // Construct an expression that specifies the value in the field
    // that the property object references in the TestResult object.
sortKey = Expressions.Expression.MakeMemberAccess(
    itemBeingQueried, property);
... 
}
```

- 6. 将 TODO - 创建 UnaryExpression 对象以将 sortKey 对象转换为 ValueType 注释替换为代码，通过调用静态 Expressions.Expression.Convert 方法创建名为 convert 的新 UnaryExpression 对象。将 sortKey 对象和 ValueType 对象的类型作为参数传递给方法调用。此步骤是必要的，因为可能的排序键都是值类型，并且必须将其转换为 ValueType 对象才能使排序正确运行。

你的代码应类似于以下代码示例。

```
if (orderByKey != OrderByKey.None)
{
    ...
    // Cast the sortKey object to a ValueType object (ValueType is the
    // ancestor of all value types, including DateTime and short).
    Expressions.UnaryExpression convert =
        Expressions.Expression.Convert(sortKey, typeof(ValueType));
    ...
}
```

- 7. 将 TODO - 创建 OrderBy lambda 表达式 注释替换为代码，使用静态 Expression.Lambda 泛型方法将包含排序键的转换后一元表达式与 itemBeingQueried 变量组合成 lambda 表达式。将类型 Func<TestResult, ValueType> 指定为 Lambda 方法的类型参数；生成的 lambda 表达式将 TestResult 对象作为参数并返回 ValueType 对象。

你的代码应类似于以下代码示例。

```
if (orderByKey != OrderByKey.None)
{
    ...
    // Build the lambda expression by using the parameter and the
    // expression that contains the sort key.
    Expression<Func<TestResult, ValueType>> lambda =
        Expressions.Expression.Lambda<Func<TestResult, ValueType>>(convert, itemBeingQueried);
}
```

- 8. 生成项目并更正任何错误：



- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 7：检查 CreateQuery 方法

- 在任务列表中，找到“TODO - 检查 CreateQuery 方法”任务，然后双击该任务。此任务位于 CreateQuery 方法中。

此方法是 Lambda 表达式生成的起点。该方法接受参数，指示 Lambda 表达式应包含哪些查询条件以及每个条件的上限和下限。

该方法首先调用 BuildLambdaExpressionForQueryCriteria 方法来构建包含查询条件的 Lambda 表达式。然后它调用 BuildLambdaExpressionForOrderBy 方法来构建定义检索数据排序顺序的 Lambda 表达式。请注意，此时，如果用户未指定任何条件或未指定排序键，则这些表达式中的任何一个仍可能为 null。

在该方法创建表达式对象后，它会创建一个基于 TestResult 类型的名为 query 的 IEnumerable 泛型集合，并使用 stressData 参数中的数据初始化该对象。

如果指定查询条件的 Lambda 表达式不为 null，则该方法将通过对集合调用 Where LINQ 扩展方法来筛选 IEnumerable 集合中的数据。Where 方法的参数是包含查询条件的 Lambda 表达式。请注意，Expression<TDelegate> 对象的 Compile 方法将表达式树转换为公共语言运行库 (CLR) 可执行的已编译 Lambda 表达式。

如果定义排序顺序的 Lambda 表达式不为 null，则该方法将使用 OrderBy LINQ 扩展方法将此 Lambda 表达式应用于 IEnumerable 集合。如上所述，Compile 方法将定义排序键的表达式树转换为可使用 CLR 执行的代码。

如果用户指定查询应返回有限数量的行，则将 Take LINQ 扩展方法应用于带有用户指定限制的 IEnumerable 集合。

最后，IEnumerable 集合将返回给调用方。请注意，此方法不运行 LINQ 查询。此操作发生在 DisplayResults_Click 方法中，当时代码调用 IEnumerable 集合的 Count 方法。

## 任务 8：测试解决方案

- 1. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。
- 2. 在“压力数据分析器”窗口中，单击“显示”以显示所有结果，不带查询条件、排序键或返回项数限制。记录执行查询所需的时间。

注意：此测试与您在第一个练习结束时执行的测试不同。在原始应用程序中，LINQ 查询使用包含所有属性条件的 Lambda 表达式，而此测试不使用任何条件。因此，操作速度应更快。

- 3. 选择“测试日期”和“温度”复选框，将搜索条件修改为下表中的值，然后再次单击“显示”。

| 条件 | 值 |
|---|---|
| 测试日期 | 从 02/01/2009 到 02/28/2009 |
| 温度 | 从 250 到 450 |

- 4. 查询完成后，检查窗口下半部分框中的内容。搜索应返回 1,676 个值，如练习 1 中的测试所示。但是，执行查询所需的时间应再次少于您在练习 1 中记录的时间。

- 5. 清除“测试日期”和“温度”复选框，然后选择“限制？”复选框。将限制值设置为 2,000，然后单击“显示”。

请注意，当行数减少时，执行查询所需的时间会大幅减少。

- 6. 在“Order By”部分中，选择“温度”，然后再次单击“显示”。

请注意，当表达式中包含排序键时，表达式执行所需的时间会长得多。

- 7. 关闭“压力数据分析器”窗口，然后返回到 Visual Studio。

- 8. 关闭 Visual Studio：
  - 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 将 Visual C# 代码与动态语言和 COM 组件集成

## 实验 15：将 Visual C# 代码与动态语言和 COM 组件集成

## 练习 1：将使用动态语言编写的代码集成到 Visual C# 应用程序中

## 任务 1：检查 Python 和 Ruby 代码

- 1. 以 Student 身份登录到 10266A-GEN-DEV 虚拟机，密码为 Pa$$word。
- 2. 打开 Microsoft Visual Studio 2010：
  - 单击“开始”，指向“所有程序”，单击“Microsoft Visual Studio 2010”，然后单击“Microsoft Visual Studio 2010”。
- 3. 使用记事本打开 E:\Labfiles\Lab 15\Python 文件夹中的 Shuffler.py 文件：
  - a. 使用 Windows® 资源管理器，移动到 E:\Labfiles\Lab 15\Python 文件夹。
  - b. 右键单击 Shuffler.py，然后单击“打开”。
  - c. 在 Windows 对话框中，单击“从已安装程序列表中选择程序”，然后单击“确定”。
  - d. 在“打开方式”对话框中，单击“记事本”，然后单击“确定”。

在记事本中，检查 Python 代码。

Shuffler.py 文件包含一个名为 Shuffler 的 Python 类，该类提供一个名为 Shuffle 的方法。Shuffle 方法接受一个名为 data 的参数，该参数包含一组项目。Shuffle 方法实现 Fisher-Yates-Durstenfeld 算法，以随机打乱 data 集合中的项目。

Python 类还公开一个名为 CreateShuffler 的函数，用于创建 Shuffler 类的新实例。您将从 Microsoft Visual C# 使用此方法来创建 Shuffler 对象。

- 4. 关闭记事本。
- 5. 使用记事本打开 E:\Labfiles\Lab 15\Ruby 文件夹中的 Trapezoid.rb 文件：
  - a. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 15\Ruby 文件夹。
  - b. 右键单击 Trapezoid.rb，然后单击“打开”。
  - c. 在 Windows 对话框中，单击“从已安装程序列表中选择程序”，然后单击“确定”。
  - d. 在“打开方式”对话框中，单击“记事本”，然后单击“确定”。
- 6. 在记事本中，检查 Ruby 代码。

Trapezoid.rb 文件包含一个名为 Trapezoid 的 Ruby 类，用于建模简单的梯形。构造函数表示左下角顶点的角度、底边长度、上底长度和梯形的高。将计算剩余边和角度的长度。

> 注意：Trapezoid 类建模的是可能梯形的一个子集。底边长度必须大于上底长度，并且指定的顶点必须是锐角。

边长、每个顶点的角度和高度作为属性公开。

to_s 方法返回梯形的字符串表示形式。

> 注意：to_s 方法是 Microsoft .NET Framework 中 ToString 方法的 Ruby 等效项。动态语言运行库 (DLR) 中的 Ruby 绑定器会自动将对 Ruby 对象调用 ToString 方法的调用转换为对 to_s 方法的调用

area 方法计算梯形的面积。

Ruby 文件还提供一个名为 CreateTrapezoid 的函数，用于创建 Trapezoid 类的新实例。

- 7. 关闭记事本。

## 任务 2：打开启动项目

- 打开 E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop 文件夹中的 DynamicLanguageInterop 解决方案。
  - a. 在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 15\Starter\DynamicLanguageInterop 文件夹。
  - c. 单击 DynamicLanguageInterop.sln，然后单击“打开”。

## 任务 3：创建 Python 对象并调用 Python 方法

- 1. 检查 InteropTestWindow.xaml 文件：
  - 在解决方案资源管理器中，展开 DynamicLanguageInterop 项目，然后双击 InteropTestWindow.xaml 文件。

此窗口包含两个选项卡，分别标记为“Python 测试”和“Ruby 测试”。

“Python 测试”选项卡允许您在 Data 框中键入值并指定这是文本还是数值数据。单击 Shuffle 时，数据将被打包成数组并传递给 Python Shuffler 对象的 Shuffle 方法。混乱后的数据将显示在 Shuffled Data 框中。

创建 Python 对象并调用 Shuffle 方法的功能尚未实现；您将在此任务中完成此操作。

- 2. 添加对下表所列程序集的引用。DLR 使用这些程序集来提供对 IronPython 运行时的访问。

| 程序集 | 路径 |
| :--- | :--- |
| IronPython | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.dll |
| IronPython.Modules | C:\Program Files\IronPython 2.6 for .NET 4.0\IronPython.Modules.dll |
| Microsoft.Dynamic | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Dynamic.dll |
| Microsoft.Scripting | C:\Program Files\IronPython 2.6 for .NET 4.0\Microsoft.Scripting.dll |





- a. 在“解决方案资源管理器”中，右键单击“引用”，然后单击“添加引用”。
- b. 在“添加引用”对话框中，单击“浏览”。
- c. 转到 C:\Program Files\IronPython 2.6 for .NET 4.0 文件夹。
- d. 选择 IronPython.dll、IronPython.Modules.dll、Microsoft.Dynamic.dll 和 Microsoft.Scripting.dll，然后单击“确定”。

- 3. 审阅任务列表：
- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
- b. 如果任务列表显示“用户任务”，在下拉列表框中单击“注释”。

- 4. 在任务列表中，找到“TODO: 添加包含 IronPython 和 IronRuby 运行时支持及互操作类型的命名空间”任务，然后双击该任务。此任务位于 InteropTestWindow.xaml.cs 文件的顶部附近。这是 InteropTestWindow 窗口的代码隐藏文件。

- 5. 在注释之后，添加 using 语句，以将 IronPython.Hosting 和 Microsoft.Scripting.Hosting 命名空间引入作用域。
你的代码应类似于以下代码示例。

```
// TODO: Add Namespaces containing IronPython and IronRuby runtime
support and interop types
using IronPython.Hosting;
using Microsoft.Scripting.Hosting;
...
```

- 6. 在 InteropTestWindow 类中，检查类开头附近的字符串常量。特别是，请注意 pythonLibPath 和 pythonCode 字符串。
pythonLibPath 常量指定安装 Python 库的文件夹。Shuffler 类使用名为 random 的 Python 库，该库位于此文件夹中。
pythonCode 常量指定包含 Shuffler 类的 Python 脚本的名称和位置。

- 7. 在任务列表中，找到“TODO: 创建 Python 运行时实例，并添加对包含“random”模块的文件夹的引用”任务，然后双击该任务。此任务位于 ShuffleData 方法中。
当用户单击“混合数据”按钮时，shuffle_Click 方法会调用 ShuffleData 方法。shuffle_Click 方法从窗体收集用户输入并将其解析为对象数组。然后，它将此数组传递给 ShuffleData 方法。ShuffleData 方法的目的是创建一个 Python Shuffler 对象，然后使用数组作为参数调用 Shuffle 方法。当 ShuffleData 方法完成时，shuffle_Click 方法会在 Windows Presentation Foundation (WPF) 窗口中显示混合后的数据。

- 8. 在 TODO 注释之后，添加执行以下任务的代码：

- a. 使用 Python 类的静态 CreateEngine 方法创建名为 pythonEngine 的 ScriptEngine 对象。

- b. 获取 Python 运行时使用的搜索路径的引用；调用 pythonEngine 对象的 GetSearchPaths 方法，并将结果存储在名为 paths 的 ICollection<string> 集合对象中。

- c. 将 pythonLibPath 字符串中指定的路径添加到 paths 集合。

- d. 将 pythonEngine 对象使用的搜索路径设置为 paths 集合；使用 SetSearchPaths 方法。

你的代码应类似于以下代码示例。

```
private void ShuffleData(object[] data)
{
    // TODO: Create an instance of the Python runtime, and add a
    // reference to the folder holding the "random" module
    // The Python script references this module
    ScriptEngine pythonEngine = Python.CreateEngine();
    ICollection<string> paths = pythonEngine.GetSearchPaths();
    paths.Add(pythonLibPath);
    pythonEngine.SetSearchPaths(paths);
    ...
}
```

- 9. 在注释“TODO: 使用脚本中的 CreateShuffler 方法运行脚本并创建 Shuffler 类的实例”之后，添加执行以下任务的代码：

- a. 创建名为 pythonScript 的动态对象。使用调用 pythonEngine 对象的 ExecuteFile 方法所返回的值初始化此对象。将 pythonCode 常量指定为此方法的参数。

此语句导致 Python 运行时加载 Shuffler.py 脚本。pythonScript 对象包含对该脚本的引用，你可以使用该引用来调用在该脚本中定义的函数和访问类。

- b. 创建另一个名为 pythonShuffler 的动态对象。调用 pythonScript 对象的 CreateShuffler 方法，并将结果存储在 pythonShuffler 对象中。

此语句调用 Python 脚本中的 CreateShuffler 函数。此函数创建 Shuffler 类的实例并将其返回。然后，pythonShuffler 对象持有对此对象的引用。

> 注意：pythonScript 变量是动态对象，因此 Microsoft IntelliSense® 不会显示 CreateShuffler 方法（或任何其他方法或属性）。

你的代码应类似于以下代码示例。

```
private void ShuffleData(object[] data)
{
    // TODO: Run the script and create an instance of the Shuffler
    // class by using the CreateShuffler method in the script
    dynamic pythonScript = PythonEngine.ExecuteFile(pythonCode);
    dynamic pythonShuffler = pythonScript.CreateShuffler();
    ...
}
```

- 10. 在注释“TODO: 混合数据”之后，添加调用 pythonShuffler 对象的 Shuffle 方法的代码。将 data 数组作为参数传递给 Shuffle 方法。

此语句在 Python 对象中运行 Shuffle 方法。DLR 将 data 数组封送到 Python 集合，然后调用 Shuffle 方法。当方法完成时，DLR 会将混合后的集合反序列化回 data 数组。

你的代码应类似于以下代码示例。

```
private void ShuffleData(object[] data)
{
    // TODO: Shuffle the data.
    pythonShuffler.Shuffle(data);
}
```

- 11. 生成应用程序并更正任何错误：
- 在“生成”菜单上，单击“生成解决方案”。

## 任务 4：测试 Python 代码

- 1. 运行应用程序：
- 在“调试”菜单上，单击“启动但不调试”

- 2. 在“动态语言互操作测试”窗口的“Python 测试”选项卡中，在“数据”框中，键入一些由空格分隔的随机单词。

- 3. 单击“文本”选项按钮，然后单击“混合”。验证混合后的数据是否出现在“混合后的数据”框中。

- 4. 再次单击“混合”。数据应再次被混合，并以不同的顺序出现。

- 5. 将“数据”框中的文本替换为整数值，单击“整数”，然后单击“混合”。验证数值数据是否已混合。

- 6. 关闭“动态语言互操作测试”窗口，然后返回到 Visual Studio。

## 任务 5：创建 Ruby 对象并调用 Ruby 方法

- 1. 检查 InteropTestWindow.xaml 文件中的“Ruby 测试”选项卡。

“Ruby 测试”选项卡允许你使用一系列滑块控件指定梯形的尺寸（第一个顶点的角度、底边长度、顶边长度和高度）。当你单击“可视化”按钮时，应用程序将创建 Ruby Trapezoid 类的实例，并在窗口下半部分的画布中显示图形表示。梯形的尺寸和面积将显示在右侧的文本块中。

创建 Ruby 对象并计算其面积和尺寸的功能尚未实现；你将在此任务中完成此操作。

- a. 在“解决方案资源管理器”中，双击 InteropTestWindow.xaml 文件。

- b. 单击“Ruby 测试”选项卡。

- 2. 添加对下表中列出的程序集的引用。DLR 使用这些程序集来提供对 IronRuby 运行时的访问。

| 程序集 | 路径 |
| :--- | :--- |
| IronRuby | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.dll |
| IronRuby.Libraries | C:\Program Files\IronRuby 1.0v4\bin\IronRuby.Libraries.dll |

- a. 在“解决方案资源管理器”中，右键单击“引用”，然后单击“添加引用”。
- b. 在“添加引用”对话框中，单击“浏览”。
- c. 转到 C:\Program Files\IronRuby 1.0v4\bin\ 文件夹。
- d. 选择 IronRuby.dll 和 IronRuby.Libraries.dll，然后单击“确定”。

- 3. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果任务列表显示“用户任务”，在下拉列表框中单击“注释”。
- 4. 在任务列表中，找到“TODO: 添加包含 IronPython 和 IronRuby 运行时支持及互操作类型的命名空间”任务，然后双击该任务。
- 5. 添加 using 语句，以将 IronRuby 命名空间引入作用域。你的代码应类似于以下代码示例。
- 6. 在 InteropTestWindow 类中，检查类开头附近的 rubyCode 字符串常量。rubyCode 常量指定包含 Trapezoid 类的 Ruby 脚本的名称和位置。
- 7. 在任务列表中，找到“TODO: 检索用户指定的值。这些值用于创建梯形”任务，然后双击该任务。此任务位于 visualize_Click 方法中。当用户单击“可视化”按钮后（在用户指定了梯形的数据之后），将调用此方法。

```
using IronPython.Hosting;
using Microsoft.Scripting.Hosting;
using IronRuby;
...
```



- 8. 在 TODO 注释之后，添加执行以下任务的代码：
  - a. 创建名为 vertexAngleDegrees 的整数变量。使用 vertexA 滑块控件的值初始化此变量。
    > 提示：使用滑块控件的 Value 属性读取值。该值作为 Double 值返回，因此请使用强制转换将其转换为整数。此强制转换是安全的，因为滑块控件被配置为在小范围内返回整数值，因此不会丢失数据。
  - b. 创建名为 lengthSideAB 的整数变量。使用 sideAB 滑块控件的值初始化此变量。
  - c. 创建名为 lengthSideCD 的整数变量。使用 sideCD 滑块控件的值初始化此变量。
  - d. 创建名为 heightOfTrapezoid 的整数变量。使用 height 滑块控件的值初始化此变量。

  你的代码应类似于以下代码示例。

  ```csharp
  private void visualize_Click(object sender, RoutedEventArgs e)
  {
      try
      {
          // TODO: Retrieve the values specified by the user. These values are used to create the trapezoid.
          int vertexAngleDegrees = (int)vertexA.Value;
          int lengthSideAB = (int)sideAB.Value;
          int lengthSideCD = (int)sideCD.Value;
          int heightOfTrapezoid = (int)height.Value;
          ...
      }
      ...
  }
  ```

- 9. 在注释 TODO: Call the CreateTrapezoid method and build a trapezoid object 之后，添加一条语句，创建名为 trapezoid 的动态变量，并使用 CreateTrapezoid 方法返回的值对其进行初始化。将变量 vertexAngleDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

  你将在后续步骤中实现 CreateTrapezoid 方法。该方法将使用指定数据创建 Ruby Trapezoid 类的实例并返回它。

  你的代码应类似于以下代码示例。

  ```csharp
  private void visualize_Click(object sender, RoutedEventArgs e)
  {
      try
      {
          // TODO: Call the CreateTrapezoid method and build a trapezoid object.
          dynamic trapezoid = CreateTrapezoid(vertexAngleDegrees,
              lengthSideAB, lengthSideCD, heightOfTrapezoid);
          ...
      }
      ...
  }
  ```

- 10. 在注释 TODO: Display the lengths of each side, the internal angles, and the area of the trapezoid 之后，添加一条调用 DisplayStatistics 方法的语句。将 trapezoid 对象和 trapezoidStatistics 文本块作为参数传递给此方法。

  你将在后续步骤中实现 DisplayStatistics 方法。该方法将调用 Ruby Trapezoid 类的 to_s 和 area 方法，并在 WPF 窗口的 Ruby Test 选项卡右侧的 trapezoidStatistics 文本块中显示结果。

  你的代码应类似于以下代码示例。

  ```csharp
  private void visualize_Click(object sender, RoutedEventArgs e)
  {
      try
      {
          // TODO: Display the lengths of each side, the internal angles, and the area of the trapezoid.
          DisplayStatistics(trapezoid, this.trapezoidStatistics);
          ...
      }
      ...
  }
  ```

- 11. 在注释 TODO: Display a graphical representation of the trapezoid 之后，添加一条调用 RenderTrapezoid 方法的语句。将 trapezoid 对象和 trapezoidCanvas 画布控件作为参数传递给此方法。

  RenderTrapezoid 方法已完成。该方法将查询 Ruby Trapezoid 对象的属性，并使用它们在窗口下方的画布上绘制梯形的表示。

  你的代码应类似于以下代码示例。

  ```csharp
  private void visualize_Click(object sender, RoutedEventArgs e)
  {
      try
      {
          // TODO: Display a graphical representation of the trapezoid.
          RenderTrapezoid(trapezoid, this.trapezoidCanvas);
      }
      ...
  }
  ```

- 12. 在任务列表中，找到 TODO: Create an instance of the Ruby runtime 任务，然后双击此任务。此任务位于 CreateTrapezoid 方法中。

- 13. 在此方法开头，删除引发 NotImplementedException 异常的语句。在注释之后，添加一条创建名为 rubyRuntime 的 ScriptRuntime 对象的语句。使用 Ruby 类的静态 CreateRuntime 方法返回的值初始化 rubyRuntime 变量。

  你的代码应类似于以下代码示例。

  ```csharp
  private dynamic CreateTrapezoid(int vertexAngleDegrees, int lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
  {
      // TODO: Create an instance of the Ruby runtime.
      ScriptRuntime rubyRuntime = Ruby.CreateRuntime();
      ...
  }
  ```

- 14. 在注释 TODO: Run the Ruby script that defines the Trapezoid class 之后，添加一条创建名为 rubyScript 的动态对象的语句。使用 rubyRuntime 对象的 UseFile 方法返回的值初始化 rubyScript 变量。将 rubyCode 常量作为参数传递给 UseFile 方法。

  此语句会导致 Ruby 运行时加载 Trapezoid.rb 脚本。rubyScript 对象包含对该脚本的引用，你可以使用该引用调用在该脚本中定义的函数和访问类。

  你的代码应类似于以下代码示例。

  ```csharp
  private dynamic CreateTrapezoid(int vertexAngleDegrees, int lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
  {
      ...
      // TODO: Run the Ruby script that defines the Trapezoid class.
      dynamic rubyScript = rubyRuntime.UseFile(rubyCode);
      ...
  }
  ```

- 15. 在注释 TODO: Call the CreateTrapezoid method in the Ruby script to create a trapezoid object 之后，添加一条创建名为 rubyTrapezoid 的动态对象的语句。使用 rubyScript 对象的 CreateTrapezoid 方法返回的值初始化 rubyTrapezoid 变量。将变量 vertexAngleDegrees、lengthSideAB、lengthSideCD 和 heightOfTrapezoid 作为参数传递给 CreateTrapezoid 方法。

  此语句会调用 Ruby 脚本中的 CreateTrapezoid 函数。DLR 将封送指定的参数，并将其作为参数传递给 CreateTrapezoid 函数。此函数创建 Trapezoid 类的实例并返回它。rubyTrapezoid 对象随后保存对该对象的引用。

  注意：rubyScript 变量是动态对象，因此 IntelliSense 不会显示 CreateTrapezoid 方法。

  你的代码应类似于以下代码示例。

  ```csharp
  private dynamic CreateTrapezoid(int vertexAngleDegrees, int lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
  {
      ...
      // TODO: Call the CreateTrapezoid method in the Ruby script to create a trapezoid object.
      dynamic rubyTrapezoid = rubyScript.CreateTrapezoid(
          vertexAngleDegrees, lengthSideAB, lengthSideCD,
          heightOfTrapezoid);
      ...
  }
  ```

- 16. 在注释 TODO: Return the trapezoid object 之后，添加一条返回 rubyTrapezoid 变量中值的语句。

  你的代码应类似于以下代码示例。

  ```csharp
  private dynamic CreateTrapezoid(int vertexAngleDegrees, int lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
  {
      ...
      // TODO: Return the trapezoid object.

      return rubyTrapezoid;
  }
  ```

- 17. 在任务列表中，找到 TODO: Use a StringBuilder object to construct a string holding the details of the trapezoid 任务，然后双击此任务。此任务位于 DisplayStatistics 方法中。

- 18. 在注释之后，添加一条创建名为 builder 的新 StringBuilder 对象的语句。你的代码应类似于以下代码示例。

  ```csharp
  private void displayStatistics(dynamic trapezoid, TextBlock trapezoidStatistics)
  {
      // TODO: Use a StringBuilder object to construct a string holding the details of the trapezoid.

      StringBuilder builder = new StringBuilder();
  }
  ```

- 19. 在注释 TODO: Call the to_s method of the trapezoid object to return the details of the trapezoid as a string 之后，添加一条调用 trapezoid 变量的 ToString 方法并将结果追加到 builder 对象末尾的语句。

  DLR 会自动将 ToString 方法调用转换为对 Ruby 对象中 to_s 方法的调用。to_s 方法构建一个 Ruby 字符串，该字符串将被封送取消为 .NET Framework 字符串。

  你的代码应类似于以下代码示例。

  ```csharp
  private void displayStatistics(dynamic trapezoid, TextBlock trapezoidStatistics)
  {
      ...
      // TODO: Call the to_s method of the trapezoid object to return the details of the trapezoid as a string.
  }
  ```





```csharp
// Note: The ToString method invokes to_s.
builder.Append(trapezoid.ToString());
... 
}
```

- 20. 在注释 TODO: 使用梯形类的 area 方法计算梯形对象的面积之后，添加调用梯形变量的 area 方法、将结果转换为字符串并将该字符串追加到生成器对象末尾的代码。你的代码应类似于以下代码示例。

```csharp
private void displayStatistics(dynamic trapezoid,
    TextBlock trapezoidStatistics)
{
    ...
    // TODO: Calculate the area of the trapezoid object by using the
    // area method of the trapezoid class
    // and append it to the string holding the details of the
    // trapezoid
    builder.Append(String.Format("\nArea:\t{0}",
        trapezoid.area().ToString()));
    ...
}
```

- 21. 在注释 TODO: 在 TextBlock 控件中显示梯形的详细信息之后，添加一条语句，将 TextboxStatistics 控件的 Text 属性设置为生成器对象构建的字符串。你的代码应类似于以下代码示例。

```csharp
private void displayStatistics(dynamic trapezoid,
    TextBlock trapezoidStatistics)
{
    ...
    // TODO: Display the details of the trapezoid in the TextBlock
    control
    trapezoidStatistics.Text = builder.ToString();
}
```

- 22. 生成应用程序并更正任何错误：

  - 在“生成”菜单上，单击“生成解决方案”。

### 任务 6：测试 Ruby 代码

- 1. 运行应用程序：
  - 在“调试”菜单上，单击“启动但不调试”。

- 2. 在“动态语言互操作测试”窗口中，单击“Ruby 测试”选项卡。

- 3. 将“顶点 A”滑块设置为 75，将“底边长度”滑块设置为 200，将“顶边长度”滑块设置为 100，将“高度”滑块设置为 150，然后单击“可视化”。

验证梯形的表示形式是否显示在窗口下半部分的画布中，并且梯形的统计信息是否出现在右侧的文本块中。梯形的面积应为 22,500。

- 4. 尝试滑块控件的不同值，然后单击“可视化”。如果你指定的值超出了 Trapezoid 类可以建模的梯形集合的范围，则应显示一个消息框以指示问题。此错误消息由 Trapezoid 类中的构造函数引发。DLR 捕获该错误并将其转换为 .NET Framework 异常对象。Visualize_Click 方法捕获此异常并在消息框中显示错误。

- 5. 关闭“动态语言互操作测试”窗口，然后返回到 Visual Studio。

## 练习 2：从 Visual C# 应用程序使用 COM 组件

### 任务 1：检查数据文件

- 1. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 15 文件夹，然后验证该文件夹是否包含以下三个文本文件：
  - 298K.txt
  - 318K.txt
  - 338K.txt

- 2. 使用记事本，打开 298K.txt 文件：
  - 在 Windows 资源管理器中，右键单击 298K.txt 文件，然后单击“打开”。

  此文件包含钢梁在 298 开尔文温度下受到各种压力时的挠度测试结果。文件顶部单独一行上的数字是执行测试的温度（298）。其余行包含数字对；每对中的数字由逗号分隔。这些数字是施加的压力（以千牛顿 kN 为单位）和梁的挠度（以毫米为单位）。

- 3. 关闭记事本。

- 4. 使用记事本，打开 318K.txt 文件。

此文件与 298K.txt 文件的格式相同。它包含在 318 开尔文温度下执行的挠度测试结果。请注意，最后几行不包含任何挠度数据，因为测试在 1,000 kN 的力时停止。

- 5. 关闭记事本。

- 6. 使用记事本，打开 338K.txt 文件。

此文件与另外两个文件类似。它包含在 338 开尔文温度下执行的挠度测试结果。测试在 800 kN 的力时停止。

- 7. 关闭记事本。

### 任务 2：打开启动项目并检查 StressData 类型

- 1. 使用 Visual Studio，打开 E:\Labfiles\Lab 15\Starter\GenerateGraph 文件夹中的 GenerateGraph 解决方案。
  - 在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - 在“打开项目”对话框中，移动到 E:\Labfiles\Lab 15\Starter\GenerateGraph 文件夹。
  - 单击 GenerateGraph.sln，然后单击“打开”。

- 2. 打开 StressData.cs 文件：
  - 在“解决方案资源管理器”中，双击 StressData.cs。

StressData 类型充当给定温度的应力数据的容器。它包含以下公共属性：

- Temperature。这是一个 short 值，用于记录测试的温度。
- Data。这是一个 Dictionary 集合，用于保存数据。应力值用作字典的键，项数据是挠度。

StressData 类还重写了 ToString 方法，该方法返回一个格式化的字符串，列出对象中存储的应力测试数据。

### 任务 3：检查 GraphWindow 测试外壳

- 1. 打开 GraphWindow.xaml 文件：
  - 在“解决方案资源管理器”中，双击 GraphWindow.xaml。

此窗口提供了一个简单的测试外壳，用于从数据文件读取数据并调用 Microsoft Office Excel® 使用这些数据生成图表。

当用户单击“获取数据”时，系统会提示其加载数据文件。该文件被读入到一个新的 StressData 对象中，文件内容将显示在占据窗口主体部分的 TreeView 控件中。用户可以多次单击“获取数据”并加载多个文件；所有文件都将被读取并显示。StressData 对象存储在 GraphWindow 类中名为 graphData 的私有字段所持有的 List 集合中。此代码已为你编写。

当用户单击“图表”时，graphData 集合中的数据将用于生成 Office Excel 图表。每个 StressData 对象中的信息将被传输到 Office Excel 工作表，然后将生成一个折线图以显示每个温度的应力数据。用户可以快速检查此图表并发现梁故障中的任何趋势。

- 2. 打开 GraphWindow.xaml.cs 代码文件：
  - 在“解决方案资源管理器”中，展开 GraphWindow.xaml，然后双击 GraphWindow.xaml.cs。

- 3. 找到 populateFromFile 方法。

此方法使用 StreamReader 对象读取并解析作为参数指定的文件中的应力数据，并填充另一个作为参数指定的 StressData 对象。

此方法已完成。

- 4. 找到 displayData 方法。

此方法接受一个已填充的 StressData 对象，并将该对象中的项显示在窗口的 TreeView 控件中。

此方法也已完成。

- 5. 找到 getData_Click 方法。

当用户单击“获取数据”按钮时，此方法将运行。它使用 OpenFileDialog 对象提示用户输入数据文件的名称，然后将文件名连同一个新的 StressData 对象传递给 populateFromFile 方法。然后，它将已填充的 StressData 对象添加到 graphData 集合中，再调用 displayData 方法将数据添加到窗口的 TreeView 控件中。此方法已完成。

- 6. 找到 generateGraph_Click 方法。

当用户单击“生成”按钮时，此方法将运行。它提示用户输入要创建的 Office Excel 工作簿的名称。然后，它将创建这个新工作簿，并将 graphData 集合中的数据复制到该工作簿中的工作表，再生成图表。

此方法未完成。你将添加缺少的功能，并完成此代码将使用的 transferDataToExcelSheet 和 generateExcelChart 辅助方法。

### 任务 4：将数据复制到 Office Excel 工作表

- 1. 向应用程序添加对 Microsoft Excel 12.0 对象库的引用。这是实现 Office Excel 对象模型的 COM 对象库：
  - 在“解决方案资源管理器”中，右键单击“引用”，然后单击“添加引用”。
  - 在“添加引用”对话框中，单击 COM 选项卡。
  - 在 COM 组件列表中，向下滚动并单击 Microsoft Excel 12.0 对象库，然后单击“确定”。

- 2. 查看任务列表：
  - 如果任务列表不可见，请在“视图”菜单上单击“任务列表”。
  - 如果任务列表显示用户任务，请在下拉列表框中单击“注释”。

- 3. 在任务列表中，找到 TODO: 添加 Microsoft.Office.Interop.Excel 命名空间任务，然后双击此任务。此任务位于 GraphWindow.xaml.cs 文件的顶部附近。

- 4. 将 Microsoft.Office.Interop.Excel 命名空间引入作用域，并为其指定别名 Excel。此别名可帮助你区分此命名空间中的项目和


避免名称冲突，无需在模糊的对象引用中指定完整的命名空间。

你的代码应类似于以下代码示例。

```
// TODO: Add the Microsoft.Office.Interop.Excel namespace.
using Excel = Microsoft.Office.Interop.Excel;
```

- 5. 找到 transferDataToExcelSheet 方法。

generateGraph_Click 方法将调用此方法。它接受三个参数：

  - • 一个名为 excelWS 的 Excel.Worksheet 对象。此对象是你将数据复制到的 Office Excel 工作表的引用。

  - • 一个名为 dataRange 的 Excel.Range 对象。这是一个输出参数。你将使用此对象指示工作表中包含复制后数据的区域。

  - • 一个名为 excelData 的 List<StressData> 对象。这是一个包含 StressData 对象的集合，这些对象包含你将复制到 Office Excel 工作表的数据。

如果该方法成功将数据复制到 Office Excel 工作表，则返回 true；如果发生异常，则返回 false。

- 6. 在 transferDataToExcelSheet 方法中，在注释 TODO: Copy the data for the applied stresses to the first column in the worksheet 之后，添加执行以下任务的代码：

  - a. 声明一个名为 rowNum 的整数变量，并将其初始化为 1。

  - b. 声明一个名为 colNum 的整数变量，并将其初始化为 1。

  - c. 将 excelWS 工作表对象中位置 rowNum, colNum 处的单元格值设置为文本 "Applied Stress"。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_874_0.png)

提示：你可以使用 Cells 属性读取和写入 Excel 工作表对象中的单元格。此属性的行为类似于二维数组。

  - d. 使用 foreach 循环遍历 excelData 集合中第一个 StressData 对象的键。

提示：请记住，**StressData** 对象包含一个名为 **Data** 的 **Dictionary** 属性，该字典中的键值是测试的应用应力（100、200、300，最高可达 1,500 kN）。你可以使用 **Dictionary** 对象的 **Keys** 属性来获取可遍历的键集合。

  - e. 在 **foreach** 循环体中，递增 **rowNum** 变量，并将找到的每个键的值存储在 **excelWS** 工作表对象中位置 **rowNum**、**colNum** 处的单元格中。

你的代码应类似于以下代码示例。

```
private bool transferDataToExcelSheet(Excel.Worksheet excelWS,
    out Excel.Range dataRange, List<StressData> excelData)
{
    try
    {
        // TODO: Copy the data for the applied stresses to the first
        // column in the worksheet.
        // This should be a list of values: 100, 200, 300, ... 1500
        // Each set of data in the list in the graphData object uses
        // the same set of stresses.
        int rowNum = 1;
        int colNum = 1;
        excelWS.Cells[rowNum, colNum] = "Applied Stress";
        foreach (short appliedStress in excelData[0].Data.Keys)
        {
            rowNum++;
            excelWS.Cells[rowNum, colNum] = appliedStress;
        }
        ...
    }
}
```

- 7. 找到注释 TODO: Give each column a header that specifies the temperature。

此注释位于遍历 **excelData** 集合中每个项的 **foreach** 循环中。这些项是 **StressData** 对象，每个 **StressData** 对象包含给定温度的测试数据。完成后，此 **foreach** 循环中的代码将把每个 **StressData** 对象的数据复制到 **excelWS** 工作表对象的新列中，并且每个列都将有一个指定温度的标题。

- 8. 在注释之后，添加执行以下任务的代码：

  - a. 递增 **colNum** 变量，使其引用工作表中的下一列。

  - b. 将 rowNum 变量设置为 1。

  - c. 从 deflectionData StressData 对象中检索温度，将其格式化为末尾附加字母“K”（表示开尔文）的字符串，并将此字符串存储在 excelWS 工作表对象中位置 rowNum, colNum 处的单元格中。

你的代码应类似于以下代码示例。

```
foreach (StressData deflectionData in excelData)
{
    // TODO: Give each column a header that specifies the temperature.
    colNum++;
    rowNum = 1;
    excelWS.Cells[rowNum, colNum] = String.Format("{0}K",
        deflectionData.Temperature);
    ...
}
```

- 9. 找到注释 TODO: Only copy the deflection value if it is not null。

此注释位于遍历 StressData 对象中每个值的嵌套 foreach 循环中。请记住，并非所有应力都有挠度值。在这种情况下，StressData 对象中的数据为 null。if 语句检测当前挠度值是否为 null。

- 10. 在注释之后，在 if 语句体中，添加执行以下任务的代码：

  - a. 递增 rowNum 变量，使其引用工作表中的下一行。

  - b. 将 deflection 变量（包含挠度数据）的值复制到 excelWS 工作表对象中位置 rowNum, colNum 处的单元格中。

你的代码应类似于以下代码示例。

```
// Copy the deflection data to this column in the worksheet
foreach (short? deflection in deflectionData.Data.Values)
{
    // TODO: Only copy the deflection value if it is not null
    if (deflection != null)
    {
        rowNum++;
        excelWS.Cells[rowNum, colNum] = deflection;
    }
}
```

- 11. 找到注释 TODO: Specify the range of cells in the spreadsheet containing the data in the dataRange variable。

此注释位于所有 foreach 循环完成且所有数据已复制到工作表之后。

- 12. 在注释之后，添加一条语句，使用已填充单元格集的相关信息填充 dataRange 变量。

提示：你可以通过查询 UsedRange 属性来确定 Office Excel 工作表中填充区域的边界。此属性返回一个 Excel.Range 对象。

你的代码应类似于以下代码示例。

```
...
// TODO: Specify the range of cells in the spreadsheet containing the
data in the dataRange variable.
dataRange = excelWS.UsedRange;
...
```

- 13. 生成解决方案并更正任何错误：

  - • 在“生成”菜单上，单击“生成解决方案”。

## 任务 5：生成 Office Excel 图表

- 1. 找到 generateExcelChart 方法。

generateGraph_Click 方法将在数据复制到 Office Excel 工作表后调用此方法。它接受三个参数：

  - 一个名为 fileName 的 string 对象。创建图表后，该方法将使用此文件名将 Excel 工作簿保存到文件。

  - 一个名为 excelWB 的 Excel.Workbook 对象。这是对包含用于图表的数据的 Office Excel 工作表的 Office Excel 工作簿的引用。

  - 一个名为 dataRange 的 Excel.Range 对象。此范围指定 Office Excel 工作表中包含用于图表的数据的位置。

- 2. 在 generateExcelChart 方法中，在注释 TODO: Generate a line graph based on the data in the dataRange range 之后，添加执行以下任务的代码：

  - a. 向 Office Excel 工作簿添加一个新图表对象，并将对该图表对象的引用存储在名为 excelChart 的 Excel.Chart 变量中。

> 提示：你可以通过使用 Office Excel 工作簿对象的 **Charts** 属性的 **Add** 方法来创建新图表。**Add** 方法不接受任何参数，并返回对图表对象的引用。

  - b. 调用图表对象的 ChartWizard 方法来生成图表。下表列出了你应指定的参数。

| 参数名称 | 值 |
| :--- | :--- |
| 标题 | "Applied Stress (kN) versus Deflection (mm)" |
| 源 | dataRange |
| 图库 | Excel.XlChartType.xlLine |
| 按 | Excel.XlRowCol.xlColumns |
| 类别标签 | 1 |
| 系列标签 | 1 |
| 值标题 | "Deflection" |
| 类别标题 | "Applied Stress" |

你的代码应类似于以下代码示例。

```
```csharp
private static void generateExcelChart(string fileName, Excel.Workbook excelWB, Excel.Range dataRange)
{
    // TODO: Generate a line graph based on the data in the dataRange range.
    Excel.Chart excelChart = excelWB.Charts.Add();
    excelChart.ChartWizard(
        Title: "Applied Stress (kN) versus Deflection (mm)",
        Source: dataRange, Gallery: Excel.XlChartType.xlLine,
        PlotBy: Excel.XlRowCol.xlColumns, CategoryLabels: 1,
        SeriesLabels: 1, ValueTitle: "Deflection",
        CategoryTitle: "Applied Stress");
    ...
}
```
```





- 3. 在注释“TODO: 保存 Excel 工作簿”之后，添加一条语句，使用 `fileName` 参数中的值保存 Office Excel 工作簿。

提示：使用 Office Excel Workbook 对象的 SaveAs 方法保存工作簿。此方法接受名为 Filename 的参数，用于指定要使用的文件名。

你的代码应类似于以下代码示例。

```
private static void generateExcelChart(string fileName, Excel.Workbook excelWB, Excel.Range dataRange)
{
    ...
    // TODO: Save the Excel workbook
    excelWB.SaveAs(Filename: fileName);
}
```

- 4. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。

## 任务 6：完成测试框架

- 1. 返回到 generateGraph_Click 方法。

- 2. 在注释“TODO: 如果用户指定有效的文件名，则启动 Excel 并创建新工作簿和工作表以保存数据”之后，添加代码以执行以下任务：

  - a. 创建名为 excelApp 的新 Excel Application 对象。

  - b. 通过将 excelApp 对象的 Visible 属性设置为 true，使应用程序在用户桌面上可见。（默认情况下，Office Excel 将在后台运行。）

  - c. 将 excelApp 对象的 AlertBeforeOverwriting 属性设置为 false。这可确保 SaveAs 方法始终保存工作簿。

  - d. 将 excelApp 对象的 DisplayAlerts 属性设置为 false。

  - e. 创建一个新工作簿，并将对该工作簿的引用存储在名为 excelWB 的 Excel.Workbook 变量中。

提示：可以通过使用 Excel.Application 对象的 **工作簿** 属性的 **添加** 方法创建新工作簿。此方法不接受任何参数，并返回对新工作簿的引用。

- f. 创建名为 excelWS 的 Excel.Worksheet 类型变量，并将其设置为新工作簿中的活动工作表。

提示：可以通过使用 **活动工作表** 属性获取 Office Excel 工作簿中活动工作表的引用。

你的代码应类似于以下代码示例。

```
if (saveDialog.ShowDialog().Value)
{
    // TODO: If the user specifies a valid file name, start Excel
    // and create a new workbook and worksheet to hold the data

    excelApp = new Excel.Application();
    excelApp.Visible = true;
    excelApp.AlertBeforeOverwriting = false;
    excelApp.DisplayAlerts = false;
    Excel.Workbook excelWB = excelApp.Workbooks.Add();
    Excel.Worksheet excelWS = excelWB.ActiveSheet;
}
...
```

- 3. 在注释“TODO: 将 graphData 变量中的数据复制到新工作表并生成图表”之后，添加代码以执行以下任务：

  - a. 创建名为 dataRange 的 Excel.Range 对象，并将其初始化为 null。

  - b. 调用 transferDataToExcelSheet 方法，并将 excelWS 对象、dataRange 对象和 graphData 变量作为参数传递。请注意，dataRange 对象应为输出参数。

  - c. 如果 transferDataToExcelSheet 方法返回的值为 true，则调用 generateExcelChart 方法。将 SaveDialog 对象的 FileName 属性、excelWB 对象和 dataRange 对象作为参数传递。

你的代码应类似于以下代码示例。

```
if (saveDialog.ShowDialog().Value)
{
    // TODO: Copy the data from the graphData variable to the new
    // Worksheet and generate a graph
    // The DataRange variable specifies the cells on the worksheet
    // that hold the data
    Excel.Range dataRange = null;
    if (transferDataToExcelSheet(excelWS, out dataRange,
        this.graphData))
    {
        generateExcelChart(saveDialog.FileName, excelWB, dataRange);
    }
}
```

- 4. 在 generateGraph_Click 方法的末尾，在 finally 块中，在注释“TODO: 关闭 Excel 并释放任何资源”之后，添加代码以检查 excelApp 变量是否为 null；如果不是，则关闭 Office Excel 应用程序。

提示：使用 Excel.Application 对象的 Quit 方法关闭 Office Excel。

你的代码应类似于以下代码示例。

```
finally
{
    // TODO: Close Excel and release any resources
    if (excelApp != null)
    {
        excelApp.Quit();
    }
}
```

- 5. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。

## 任务 7：测试应用程序

- 1. 在调试模式下启动应用程序：
  - * 在“调试”菜单上，单击“开始调试”。

- 2. 在“图形数据”窗口中，单击“获取数据”。

- 3. 在“图形数据”对话框中，单击 298K.txt 文件，然后单击“打开”。

- 4. 在“图形数据”窗口的树视图中，展开“温度: 298K”节点。验证数据是否已正确加载。

- 5. 重复步骤 2、3 和 4，加载 318K.txt 和 338K.txt 文件中的数据。验证树视图是否列出了所有三个文件的数据。

注意：displayData 方法会对任何缺失的偏转数据显示值 -1。

- 6. 单击“图形”。

- 7. 在“图形数据”对话框中，接受要生成的 Office Excel 工作簿的默认文件名 StressData.xlsx，然后单击“保存”。

你将看到 Office Excel 开始运行，你的数据被复制到新工作表中。你还将简要地看到生成的图表，然后工作表被保存，Office Excel 关闭。

- 8. 使用 Windows 资源管理器，转到 E:\LabFiles\Lab 15 文件夹。验证该文件夹是否包含 Office Excel 工作簿 StressData.xlsx。

- 9. 双击 StressData.xlsx 文件以启动 Office Excel 并打开工作簿。

工作簿应包含一个图表，该图表使用你指定的数据和设置显示应力测试结果。

- 10. 在 Office Excel 中，单击“Sheet1”选项卡。

这是你的代码生成的工作表。第一列包含应用的应力值，其余三列包含在三个温度下记录的挠度值。

- 11. 关闭 Office Excel。

- 12. 关闭“图形数据”窗口。

- 13. 关闭 Visual Studio：
  - * 在“文件”菜单上，单击“退出”。

