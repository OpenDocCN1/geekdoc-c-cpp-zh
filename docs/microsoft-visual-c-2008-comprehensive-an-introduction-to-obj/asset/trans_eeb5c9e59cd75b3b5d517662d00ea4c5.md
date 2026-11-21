

```csharp
public class Employee
{
   private int empNum;
   private double empSal;
   public int EmpNum {get; set;}
   public double EmpSal {get; set;}
   public string GetGreeting()
   {
      string greeting = "Hello. I am employee #" + EmpNum;
      return greeting;
   }
}
```

图 8-1 Employee 类

> 注意 如在第 7 章中所学，在 Employee 类中无需声明 empNum 和 empSal，因为当使用自动实现的属性时，属性声明会隐含这些字段的声明。在程序中使用此 Employee 类时，会收到两个警告，指出这些字段从未被使用。您可以安全地忽略这些警告。

创建 Employee 类后，可以按如下方式创建特定的 Employee 对象：

```
Employee receptionist = new Employee();
Employee deliveryPerson = new Employee();
```

这些 Employee 对象最终可以拥有不同的编号和薪水，但因为它们是 Employee 对象，您知道每个对象都拥有一个编号和薪水。

假设您雇佣了一种新类型的 Employee，其既赚取佣金又领取薪水。您可以创建一个名为 CommissionEmployee 的类，并为该类提供三个字段（empNum、empSal 和 commissionRate）、三个属性（带有用于获取和设置每个字段的访问器）以及一个问候方法。然而，这项工作会重复您已经为 Employee 类完成的大量工作。明智且高效的替代方案是创建 CommissionEmployee 类，使其继承 Employee 的所有属性和方法。然后，您只需在 CommissionEmployee 对象中添加一个字段和带有两个访问器的属性即可。图 8-2 描绘了这些关系。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_340_0.png)

图 8-2 CommissionEmployee 继承自 Employee

> 注意 图 8-2 中的左指箭头表示右侧的类继承自左侧的类。以这种方式使用箭头是统一建模语言（UML）图中的惯例，UML 图是程序员和分析师用来描述系统的图形工具。

当使用继承来创建 `CommissionEmployee` 类时，您将获得以下好处：

- 您可以节省时间，因为无需重新创建 `Employee` 字段、属性和方法。
- 您可以降低出错的几率，因为 `Employee` 属性和方法已经过使用和测试。
- 您可以让任何使用过 `Employee` 类的人更容易理解 `CommissionEmployee` 类，因为此类用户只需关注新功能。

使用继承的能力使程序更易于编写、更易于理解，且不易出错。想象一下，除了 `CommissionEmployee`，您还想创建几个其他特定的 `Employee` 类（也许是 `PartTimeEmployee`，包含工作小时数字段，或 `DismissedEmployee`，包含解雇原因）。通过使用继承，您可以更正确、更快速地开发每个新类。

> 提示 部分而言，类继承的概念之所以有用，是因为它使类代码可重用。然而，您并非仅为了省事才使用继承。当正确使用时，继承始终涉及从一般到特定的关系。

### 二真一假：理解继承概念

- 1. 使用继承创建类时，您可以节省时间，因为可以复制粘贴已为原始类创建的字段、属性和方法。
- 2. 使用继承创建类时，您可以降低出错的几率，因为原始类的属性和方法已经过使用和测试。
- 3. 使用继承创建类时，您可以让任何使用过原始类的人更容易理解新类，因为此类用户只需关注新功能。

### 理解继承术语

像 `Employee` 这样用作继承基础的类称为 **基类**。当您创建一个从基类继承的类（例如 `CommissionEmployee`）时，它是一个 **派生类** 或 **扩展类**。当面对两个具有父子关系的类时，您可以通过在包含短语“是”（"is a"）的句子中使用这两个类来判断哪个是基类，哪个是派生类。派生类始终是更通用基类的“是”（"is a"）实例或情况。例如，Tree 类可以是 Evergreen 类的基类。每个 Evergreen “是”（"is a"）一个 Tree；然而，并非每个 Tree 都是 Evergreen。因此，Tree 是基类，Evergreen 是派生类。同样，CommissionEmployee “是”（"is an"）一个 Employee——但并非总是反过来——所以 Employee 是基类，CommissionEmployee 是派生类。

您可以使用 superclass 和 subclass 作为 base class 和 derived class 的同义词。因此，Evergreen 可以被称为 Tree superclass 的 subclass。您也可以使用 parent class 和 child class。CommissionEmployee 是 Employee parent 的 child。请使用您最熟悉的那一组术语；本书中所有这些术语将互换使用。

发现两个类中哪个是基类、哪个是派生类的另一种方法是尝试将两个类名连在一起说（尽管这种技术可能不适用于每一对 superclass-subclass）。在英语中，当人们将名字连在一起说时，他们会在包含一切的姓氏之前说出更具体的名字，例如 "Ginny Kroening"。同样，对于类来说，“更合理”的顺序是子类-父类。因此，因为 "Evergreen Tree" 比 "Tree Evergreen" 更合理，您可以推断 Evergreen 是子类。

> 还可以方便地将派生类视为在其基类基础上构建，为“名词”提供“形容词”或额外的描述性术语。派生类的名称经常以这种方式形成，例如 CommissionEmployee。

最后，您通常可以通过大小来区分基类和派生类。虽然不是必须的，但派生类通常比基类大，因为它通常具有额外的字段和方法。子类的描述可能看起来很小，但任何子类都包含其 superclass 的所有字段和方法，以及其自身更具体的字段和方法。

> 不要将子类视为另一个类的“子集”——换句话说，只拥有其 superclass 的一部分。事实上，派生类通常包含比其 parent 更多的内容。

派生类可以进一步扩展。换句话说，子类可以有自己的子类。例如，在创建 Tree 类并派生出 Evergreen 后，您可能会从 Evergreen 派生出 Spruce 类。同样，Poodle 类可能从 Dog 派生，Dog 从 DomesticPet 派生，DomesticPet 从 Animal 派生。子类派生所来自的完整父类列表构成了子类的祖先。

> 创建 Spruce 类后，您可能准备好创建 Spruce 对象。例如，您可以创建 theTreeInMyBackYard，或者为树场创建一个包含 1000 个 Spruce 对象的数组。

继承是 **传递** 的，这意味着子类继承其所有祖先的所有成员。换句话说，当您声明一个 `Spruce` 对象时，它包含 `Evergreen` 和 `Tree` 的所有属性和方法。在使用 C# 时，您会遇到许多此类传递继承链的示例。

> **注意：** 当您创建自己的传递继承链时，希望将字段和方法放置在最通用的级别。换句话说，名为 `Grow()` 的方法（理所当然地）属于 `Tree` 类，而 `LeavesTurnColor()` 则不属于，因为该方法仅适用于 `Tree` 的某些子类。同样，`LeavesTurnColor()` 方法最好位于 `Deciduous` 类中，而不是分别位于 `Oak` 或 `Maple` 子类中。

> **注意：** 在数学中，当对 a 和 b 成立且对 b 和 c 成立的事物也对 a 和 c 成立时，即存在传递关系。例如，相等是传递的。如果 a = b 且 b = c，则 a = c。在继承中，该术语意味着当对父类成立时，对子类也成立。

### 二真一假：理解继承术语

- 1. superclass 和 parent class 这两个术语都与 base class 具有相同的含义。
- 2. 派生类通常比基类小。
- 3. 子类继承其所有祖先的所有成员。

### 扩展类

当创建另一个类的扩展或子类时，您在派生类名和基类名之间使用单个冒号。例如，以下类标题在 `CommissionEmployee` 和 `Employee` 之间创建子类-superclass 关系。

```
public class CommissionEmployee : Employee
```

每个 `CommissionEmployee` 对象自动包含基类的数据字段和方法；然后您可以向新派生类添加新字段和方法。图 8-3 显示了一个 `CommissionEmployee` 类。

```
public class CommissionEmployee : Employee
{
    private double commissionRate;
    public double CommissionRate {get; set;}
}
```

图 8-3 CommissionEmployee 类

