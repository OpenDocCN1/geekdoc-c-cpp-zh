

不能在同一个成员上同时使用 new 和 override，因为它们的含义互斥。使用 new 会创建一个同名的新成员，并导致原成员被隐藏。使用 override 会扩展继承成员的实现。

## 理解派生类对象如何“是”基类的实例

- 1. 可以将派生类对象赋值给其任何超类类型的对象。
- 2. 可以将基类对象赋值给其任何派生类型的对象。
- 3. 从一种类型到另一种类型的隐式转换是自动转换。

错误的陈述是 2。你可以将派生类对象赋值给其任何超类类型的对象，但反之则不行。

## 使用 Object 类

在 C# 中创建的每个类都派生自名为 System.Object 的单个类。换句话说，System 命名空间中的 object（或 Object）类类型是所有其他类型的最终基类，或根类。关键字 object 是 System.Object 类的别名。你可以互换使用该类的小写和大写版本。

object 是 System.Object 的别名这一事实不应让你感到惊讶。例如，你已经知道 int 是 Int32 的别名，double 是 Double 的别名。

当你创建 Employee 这样的类时，通常使用类头 class Employee，它隐式（或自动）从 Object 类派生。或者，你可以使用类头 class Employee : Object 来显式显示基类的名称，但在 C# 程序中看到这种格式极为罕见。

因为每个类都从 Object 派生，所以每个对象“是”一个 Object。作为证明，你可以编写一个接受 object 类型参数的方法；它将接受任何类型的参数。图 10-18 显示了一个程序，该程序使用本章前面创建的类声明三个对象——Student、ScholarshipStudent 和 Employee。尽管这些类型具有不同的属性和方法（并且一种类型 Employee 与其他两种类型没有任何共同点），但每种类型都可以作为 DisplayObjectMessage() 的参数，因为每种类型“是”一个 Object。图 10-19 显示了程序的执行情况。

```csharp
using System;
class DiverseObjects
{
    public static void Main()
    {
        Student payingStudent = new Student();
        ScholarshipStudent freeStudent = new ScholarshipStudent();
        Employee clerk = new Employee();
        Console.WriteLine("Using Student: ");
        DisplayObjectMessage(payingStudent);
        Console.WriteLine("Using ScholarshipStudent: ");
        DisplayObjectMessage(freeStudent);
        Console.WriteLine("Using Employee: ");
        DisplayObjectMessage(clerk);
    }
    internal static void DisplayObjectMessage(Object o)
    {
        Console.WriteLine("Method successfully called");
    }
}
```

### 图 10-18 DiverseObjects 程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_471_0.png)

### 图 10-19 DiverseObjects 程序的输出

当你创建任何子类时，它将继承所有祖先的所有方法。因为所有类都从 Object 类继承，所以所有类都继承 Object 类的方法。Object 类包含一个构造函数、一个析构函数和四个公共实例方法，如表 10-1 所示。

除了表 10-1 列出的四个方法外，Object 类还包含其他公共和非公共非实例（静态）方法。C# 文档提供了这些方法的更多详细信息。

| 方法 | 说明 |
| :--- | :--- |
| Equals() | 确定两个 Object 实例是否相等 |
| GetHashCode() | 为每个对象获取唯一代码；在某些排序和数据管理任务中有用 |
| GetType() | 返回对象的类型或类 |
| ToString() | 返回表示对象的 String |

### 表 10-1 Object 类的四个公共实例方法

### 使用 Object 类的 GetType() 方法

GetType() 方法返回对象的类型或类。例如，如果你创建了一个名为 someWorker 的 Employee 对象，则以下语句显示 Employee：

```csharp
Console.WriteLine(someWorker.GetType());
```

> 如果对象的类在命名空间中定义，则 GetType() 返回由命名空间、一个点和类名组成的字符串。

### 使用 Object 类的 ToString() 方法

Object 类的方法本身并不十分有用。例如，当你在自己创建的对象上使用 Object 类的 ToString() 方法时，它只是返回一个包含类名的字符串，就像 GetType() 所做的那样。也就是说，如果 someWorker 是 Employee，则以下语句显示 Employee：

```csharp
Console.WriteLine(someWorker.ToString());
```

当你创建 Employee 这样的类时，应该用你自己更有用的版本重写 Object 类的 ToString() 方法——也许返回 Employee 的 ID 号、名称或两者的组合。当然，你可以创建一个命名不同的方法来做同样的事情——也许是 GetEmployeeIdentification() 或 ConvertEmployeeToString()。但是，通过将类方法命名为 ToString()，你使其他人更容易理解和使用该类。程序员知道 ToString() 方法适用于每个对象；当他们在你的对象上使用它时，你可以提供一组有用的信息。此外，许多 C# 内置类使用 ToString() 方法；如果你按照惯例命名了方法，这些类将使用你的版本，因为它比通用版本更有帮助。

> 类的 ToString() 方法通常是一个有用的调试辅助工具。

例如，你可以创建一个 Employee 类的 ToString() 方法，如图 10-20 所示。此方法假设 EmpNum 和 Name 是带有 get 访问器的 Employee 属性。返回的字符串将具有类似 "Employee: 234 Johnson" 的值。

```csharp
public override string ToString()
{
    return(GetType() + ": " + EmpNum + " " + Name);
}
```

### 图 10-20 Employee 类的 ToString() 方法

### 使用 Object 类的 Equals() 方法

Equals() 方法比较对象的引用相等性。当两个引用类型对象引用同一个对象时，就会发生引用相等性。

Object 类的 Equals() 方法在两个对象具有相同的内存地址时返回 true——也就是说，如果一个对象是另一个对象的引用，并且两者实际上是同一个对象。例如，你可能会编写以下内容：

```csharp
if (oneObject.Equals(anotherObject))...
```

与 ToString() 方法一样，这种方法在其原始形式下可能对你没有用。例如，你可能更愿意认为，如果两个 Employee 对象的 ID 号或名和姓相同，则位于唯一内存地址的两个 Employee 对象是相等的。如果你预期该类的客户端希望基于任何字段值比较对象，你可能希望为创建的任何类重写 Equals() 方法。

你在第 2 章中首次使用 Equals() 方法来比较 String 对象。在与 Strings 一起使用 Equals() 时，你使用的是 String 类的 Equals() 方法，它比较 String 内容而不是 String 地址。换句话说，Object 类的 Equals() 方法已在 String 类中被重写。

如果你重载 Equals() 方法，它应按惯例满足以下要求：

- 其标头应如下所示（可以为 Object 参数使用任何标识符）：`public override bool Equals(Object o)`
- 如果参数是 `null`，则应返回 `false`。
- 如果对象与自身比较，则应返回 `true`。
- 只有在以下两项均为 true 时，才应返回 `true`：`oneObject.Equals(anotherObject)` `anotherObject.Equals(oneObject)`
- 如果 `oneObject.Equals(anotherObject)` 返回 `true` 且 `oneObject.Equals(aThirdObject)` 返回 `true`，则 `anotherObject.Equals(aThirdObject)` 也应为 `true`。

当你创建一个 Equals() 方法来重写 Object 类中的方法时，参数必须是 Object。例如，如果你认为当 EmpNum 属性相等时 Employee 对象相等，那么 Employee 类的 Equals() 方法可以按如下方式创建：

```csharp
public override bool Equals(Object e)
{
    bool equal;
    Employee temp = (Employee)e;
    if (EmpNum == temp.EmpNum)
        equal = true;
    else
        equal = false;
    return equal;
}
```

