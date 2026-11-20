

![](img/4280821619cd5e3c795c4b5e26f298e0_428_0.png)

### Fig. 9.2 | 大学 CommunityMembers 的继承层次 UML 类图。

层次结构中的每个箭头都表示一个 *is-a* 关系。当我们沿着这个类层次结构向上跟随箭头时，例如可以说，“一个 Employee 是一个 CommunityMember” 以及 “一个 Teacher 是一个 Faculty 成员”。CommunityMember 是 Employee、Student 和 Alumnus 的直接超类，也是图中所有其他类的间接超类。从底部开始，你可以跟随箭头并一直将 *is-a* 关系应用到最顶层的超类。例如，一个 Administrator 是一个 Faculty 成员，是一个 Employee，是一个 CommunityMember，当然也是一个 Object。

## 形状层次结构

现在考虑图 9.3 中的 Shape 继承层次结构。这个层次结构从超类 Shape 开始，由子类 TwoDimensionalShape 和 ThreeDimensionalShape 扩展——形状要么是 TwoDimensionalShape，要么是 ThreeDimensionalShape。这个层次结构的第三级包含特定的 TwoDimensionalShape 和 ThreeDimensionalShape 类型。如同图 9.2，我们可以从图表底部跟随箭头到达这个类层次结构中最顶层的超类，以识别多个 *is-a* 关系。例如，一个 Triangle 是一个 TwoDimensionalShape 并且是一个 Shape，而一个 Sphere 是一个 ThreeDimensionalShape 并且是一个 Shape。这个层次结构可能包含许多其他类。例如，椭圆和梯形也是 TwoDimensionalShape。

![](img/4280821619cd5e3c795c4b5e26f298e0_428_1.png)

### Fig. 9.3 | 形状的继承层次 UML 类图。

并非每个类关系都是继承关系。在第 8 章中，我们讨论了 *has-a* 关系，其中类具有引用其他类对象的成员。这种关系通过对现有类进行 *组合* 来创建类。例如，给定类 Employee、BirthDate 和 TelephoneNumber，说 Employee *is a* BirthDate 或 Employee *is a* TelephoneNumber 是不恰当的。但是，Employee *has a* BirthDate，并且 Employee *has a* TelephoneNumber。

可以以类似的方式处理超类对象和子类对象——它们的共同点在超类的成员中表达。所有扩展共同超类的类的对象都可以作为该超类的对象来处理——此类对象与超类具有 *is-a* 关系。在本章后面和第 10 章中，我们将考虑许多利用 *is-a* 关系的示例。

子类可以自定义其从超类继承的方法。为此，子类使用适当的实现覆盖（重新定义）超类方法，如我们将在本章的代码示例中看到。

## 9.3 protected 成员

第 8 章讨论了访问修饰符 public 和 private。类的 public 成员在程序对该类或其子类的对象具有 *引用* 的任何位置都可访问。类的 private 成员仅在类本身内可访问。在本节中，我们介绍访问修饰符 *protected*。使用 protected 访问在 public 和 private 之间提供了一个中间访问级别。超类的 protected 成员可以由该超类的成员、其子类的成员以及 *同一包* 中其他类的成员访问——protected 成员还具有 *包访问*。

当超类的 public 和 protected 成员成为子类的成员时，它们保留原始访问修饰符——超类的 public 成员成为子类的 public 成员，超类的 protected 成员成为子类的 protected 成员。超类的 private 成员在类本身外 *不可* 访问。相反，它们对子类 *隐藏*，只能通过从超类继承的 public 或 protected 方法访问。

子类方法可以通过使用成员名称来引用从超类继承的 public 和 protected 成员。当子类方法 *覆盖* 继承的超类方法时，可以通过在超类方法名称前加上关键字 *super* 和点（.）分隔符，从 *子类* 访问超类版本的方法。我们将在第 9.4 节讨论访问超类被覆盖的成员。

> **软件工程观察 9.1**
>
> 子类的方法不能直接访问其超类的 private 成员。子类只能通过超类中提供的非 private 方法（并由子类继承）来更改超类 private 实例变量的状态。

> **软件工程观察 9.2**
>
> 声明 private 实例变量有助于测试、调试和正确修改系统。如果子类可以访问其超类的 private 变量，那么继承自该子类的类也可以访问这些实例变量。这将传播对应为 private 的实例变量的访问，信息隐藏的好处将丧失。

## 9.4 超类与子类之间的关系

我们现在使用包含公司工资应用程序中员工类型的继承层次结构来讨论超类及其子类之间的关系。在这家公司中，佣金员工（将表示为超类的对象）按其销售额的一定百分比获得报酬，而基础薪资佣金员工（将表示为子类的对象）则获得基础薪资加上其销售额的一定百分比。

我们将这些类之间关系的讨论分为五个示例。第一个示例声明类 CommissionEmployee，它直接继承自类 Object，并将名、姓、社会安全号码、佣金率和总（即，全部）销售额声明为 private 实例变量。

第二个示例声明类 BasePlusCommissionEmployee，它也直接继承自类 Object，并将名、姓、社会安全号码、佣金率、总销售额和基础薪资声明为 private 实例变量。我们通过编写类所需的每一行代码来创建这个类——我们很快就会看到，通过从类 CommissionEmployee 继承来创建它要高效得多。

第三个示例声明一个新的 BasePlusCommissionEmployee 类，它扩展类 CommissionEmployee（即，BasePlusCommissionEmployee 是一个同时具有基础薪资的 CommissionEmployee）。这种软件复用让我们在开发新子类时编写的代码少得多。在这个示例中，类 BasePlusCommissionEmployee 尝试访问类 CommissionEmployee 的 private 成员——这会导致编译错误，因为子类不能访问超类的 private 实例变量。

第四个示例表明，如果 CommissionEmployee 的实例变量声明为 protected，则 BasePlusCommissionEmployee 子类可以直接访问该数据。两个 BasePlusCommissionEmployee 类包含相同的功能，但我们展示了继承版本更易于创建和管理。

在讨论使用 protected 实例变量的便利性之后，我们创建第五个示例，将 CommissionEmployee 的实例变量设回 private 以强制执行良好的软件工程。然后我们展示 BasePlusCommissionEmployee 子类如何使用 CommissionEmployee 的 public 方法来（以受控的方式）操作从 CommissionEmployee 继承的 private 实例变量。

## 9.4.1 创建和使用 CommissionEmployee 类

我们从声明类 CommissionEmployee（图 9.4）开始。第 4 行开始类声明，并指示类 CommissionEmployee 扩展（即，继承自）类 Object（来自包 java.lang）。这导致类 CommissionEmployee 继承类 Object 的方法——类 Object 没有任何字段。如果你不显式指定新类扩展哪个类，则该类隐式扩展 Object。出于这个原因，你通常不会在代码中包含 "extends Object"——我们仅在这个示例中为了演示目的才这样做。

```
1 // Fig. 9.4: CommissionEmployee.java
2 // CommissionEmployee class represents an employee paid a
3 // percentage of gross sales.
```

图 9.4 | CommissionEmployee 类表示按总销售额百分比获得报酬的员工。（第 1 部分，共 3 部分。）

