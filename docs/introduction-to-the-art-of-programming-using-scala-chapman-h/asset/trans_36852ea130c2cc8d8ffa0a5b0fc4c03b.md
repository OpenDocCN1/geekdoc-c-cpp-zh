
logHours 方法。重构的理念是将这些更改分解为两部分。第一部分是执行“添加参数”重构。这会给你以下代码。

```
def logHours(employeeId:ID, hoursWorked:Int, wagesPaid:Int,
 location:OfficeLocation) = {
 // same stuff as before
 }
```

请注意，方法中的代码未更改。添加此参数会强制调用处进行更改，但它并不会实际改变代码的行为。你应该做出此更改，使代码重新编译通过，然后运行所有现有测试并验证一切正常。一旦确认代码仍然可正常工作，就可以进入第二步，实际更改方法的功能。

```
def logHours(employeeId:ID, hoursWorked:Int, wagesPaid:Int,
 location:OfficeLocation) = {
 // Modified stuff to include the location.
 }
```

重构的整个目标是正式化你对变更的方法，以便当代码需要更改时，你更愿意去做，并且更有信心它会工作。更改现有代码可能是一件非常可怕的事情。通常，学生会将代码的大段内容注释掉，但不删除，因为他们不敢真正提交更改。将重构技术与自动化单元测试相结合，可以帮助你获得做出必要更改的勇气。代码应该是动态且灵活的。只有当程序员愿意更改事物时，这才会发生。

“添加参数”的对应操作是“移除参数”。这种重构的动机是，对方法或其周围代码的更改导致某些参数（曾经提供所需信息）不再被使用。也许系统的更改导致应使用员工信息和工作小时数来计算已付工资的值，而不是直接传入。在这种情况下，你可能仍有 wagesPaid 作为参数的代码，但该参数从未被使用。这很糟糕，因为它不仅是代码的开销，而且可能会让查看它的人感到困惑。应该移除这样的参数，以使代码更易于理解和使用。

### 27.2.4 用于 switch 语句的重构手法

如上文所述，Scala 在传统意义上没有 switch 语句。但是，通常与 switch 语句相关的异味可以在任何条件执行中产生，不仅包括 match，还包括 if。沿用上面的示例，假设我们需要计算与员工相关的多个不同值，计算的性质取决于所考虑的员工类型。这可以通过类似下面的代码来完成。

```
val monthlyPay = employeeType match {
 case Wage => ...
 case Salary => ...
 case Temp => ...
 }
```

同样的模式也可能在代码的不同部分重复出现，用于计算福利和休假时间。Wage、Salary 和 Temp 这些值可以是某个对象中定义的 vals，也可以是对象本身。它们也可以是 enums，这是附录 B 中讨论的主题。

这也可能出现在使用 if 表达式的代码中。

```
val monthlyPay = if (employeeType == Wage) ...
   else if (employeeType == Salary) ...
   ...
}
```

这之所以是异味的关键在于，上述模式在多个位置重复出现。如果添加了新类别或员工，所有这些位置都需要修改。遗漏一个或多个出现位置会导致难以追踪的错误。

有两种重构方法可以用来消除这种异味。它们是“用多态取代条件逻辑”和“用子类取代类型码”。这在代码中表现为一个抽象超类型，为所需的每种不同操作/计算提供方法。这可能如下所示。

```
trait EmployeeType {
   def monthlyPay(hours:Int, wage:Int):Int
   def logBenefits(employee:Employee, hours:Int):Unit
   def leaveTime(hours:Int):Double
}
```

使用此方法，上面显示的 match 或 if 构造将被这一简单行替换。

```
val monthlyPay = employeeType.monthlyPay(hours,wage)
```

之所以有效，是因为 employeeType 将是 EmployeeType 适当子类型的引用。该子类型将包含该类型的适当代码。代码可能如下所示，包含所有方法的正确实现。然后，为 employeeType 赋值的代码部分将提供适当的子类型。

```
class WageEmployee extends EmployeeType {
   def monthlyPay(hours:Int, wage:Int):Int = ...
   def logBenefits(employee:Employee, hours:Int):Unit = ...
   def leaveTime(hours:Int):Double = ...
}
```

```
class SalaryEmployee extends EmployeeType {
   def monthlyPay(hours:Int, wage:Int):Int = ...
   def logBenefits(employee:Employee, hours:Int):Unit = ...
   def leaveTime(hours:Int):Double = ...
}
```

```
class TempEmployee extends EmployeeType {
   def monthlyPay(hours:Int, wage:Int):Int = ...
   def logBenefits(employee:Employee, hours:Int):Unit = ...
   def leaveTime(hours:Int):Double = ...
}
```

请注意，如果这些类都没有状态（即不同实例之间不同的字段），它们可以声明为对象而不是类。

这种变更有两个主要好处，改进了 switch 语句异味。首先，这种新结构使添加新员工类型变得容易得多。如果决定将这些类别中的任何一个拆分为不同的分类，这可以轻松完成。它还将任何给定员工类型的代码本地化，并在需要更改时使查找代码变得容易得多。

### 27.2.5 合并条件表达式

在计算应支付给计薪员工的金额时，你可能需要包含正常加班甚至双倍加班的表达式。这些表达式可能类似于 hours>=40 && hours<60 和 hours>=60。你首先注意到的问题是，这些表达式以 40 和 60 的形式包含“魔法数字”。作为一般规则，你不希望这些魔法数字散布在代码中。另一个潜在问题是，这些表达式没有明显的含义，并且未来可能需要更改需求。所有这些都可以通过将布尔表达式提取到一个方法中，在一定程度上得到修复，如下所示。

```
def overtime(hours:Int):Boolean = hours>=40 && hours<=60
```

然后，代码其他部分中的条件变为 overtime(hours)。这易于阅读，信息量大，并使更改条件的性质变得容易。但是，如果表达式没有多次使用，这种方法就大材小用，只会增加代码的复杂性。

### 27.2.6 将过程式设计转换为对象

在本书第一部分中，重点是问题的功能分解。我们没有深入构建类或恰当的面向对象设计。这是出于教育目的。面向对象引入了解决小问题不需要的额外概念。将数据和功能视为独立的这种方法称为过程式方法。然而，较大的程序从以恰当的面向对象方式构建中获益匪浅。在整个项目中保持设计一致性也有好处。因此，如果你有一个大型程序，其中包含偶尔更过程式的片段，你应该将它们重构为使用面向对象方法。这是通过将功能与其应作用的数据分组，并将两者合并在对象中来完成的。这可以通过从长过程提取方法并将其移动到适当的类、trait 或对象中，以增量方式完成。

### 27.2.7 封装集合

想象一个类，它有一个可变集合作为数据成员。这可能类似于 Array 或 Buffer。例如，在我们公司，你有一个 Department 类型，其中包含一个填充了 Employee 类型的集合。现在想象该类有一个如下方法。

```
def employees:mutable.Buffer[Employee] = lEmployees
```

请注意，此方法是公共的，并允许任何外部代码访问本地员工集合。对可变集合这样做是有风险的。原因是任何代码都可以调用此方法，然后开始对该部门中的员工进行任何想要的更改，而 Department 类对此没有任何控制。这在现实生活中是不允许的，在代码中也最好避免。即使在编写时看起来是合理的，即使集合
