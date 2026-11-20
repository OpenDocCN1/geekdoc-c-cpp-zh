

## 面向对象编程：继承

> 在与他分割遗产之前，不要说你完全了解他。——John Kasser Laveret
>
> 这种方法是将一个类定义为与给定类相似的所有类的类。——Bertrand Russell

### 目标

在本章中，你将学习：

- 继承如何促进软件重用性。
- 超类和子类的概念及其之间的关系。
- 使用关键字 `extends` 创建从另一个类继承属性和行为的类。
- 使用访问修饰符 `protected` 使子类方法能够访问超类成员。
- 使用 `super` 访问超类成员。
- 构造函数在继承层次结构中的使用方式。
- 类 `Object` 的方法，它是所有类的直接或间接超类。

- 9.1 简介
- 9.2 超类和子类
- 9.3 protected 成员
- 9.4 超类和子类之间的关系
- 9.4.1 创建和使用 CommissionEmployee 类
- 9.4.2 创建和使用 BasePlusCommissionEmployee 类
- 9.4.3 创建 CommissionEmployee—BasePlusCommissionEmployee 继承层次结构
- 9.4.4 使用 protected 实例变量的 CommissionEmployee—BasePlusCommissionEmployee 继承层次结构
- 9.4.5 使用 private 实例变量的 CommissionEmployee—BasePlusCommissionEmployee 继承层次结构
- 9.5 子类中的构造函数
- 9.6 使用继承进行软件工程
- 9.7 类 Object
- 9.8（可选）GUI 和图形案例研究：使用标签显示文本和图像
- 9.9 总结

摘要 | 自测练习 | 自测练习答案 | 练习

### 9.1 简介

本章继续讨论面向对象编程（OOP），介绍其主要功能之一——继承，继承是一种软件复用形式，通过吸收现有类的成员并用新增或修改的功能进行扩展来创建新类。通过继承，你可以在程序开发期间节省时间，方法是将新类基于现有的经过验证和调试的高质量软件。这也增加了系统被有效实现和维护的可能性。

创建类时，无需声明完全新的成员，而是可以指定新类应继承现有类的成员。现有类称为超类，新类称为子类。（C++ 编程语言将超类称为基类，将子类称为派生类。）每个子类都可以成为未来子类的超类。

子类可以添加自己的字段和方法。因此，子类比其超类更具体，代表一个更专业化的对象组。子类表现出其超类的行为，并可以修改这些行为，使其对子类适当运行。这就是为什么继承有时被称为专业化。

直接超类是子类显式继承的超类。间接超类是类层次结构中直接超类之上的任何类，该层次结构定义了类之间的继承关系。在 Java 中，类层次结构从类 Object（在包 java.lang 中）开始，Java 中的每个类都直接或间接扩展（或“继承自”）它。第 9.7 节列出了所有其他 Java 类继承的类 Object 的方法。Java 仅支持单继承，即每个类恰好派生自一个直接超类。与 C++ 不同，Java 不支持多继承（当一个类派生自多个直接超类时发生）。第 10 章“面向对象编程：多态”解释了如何使用 Java 接口来实现多继承的许多好处，同时避免相关问题。

我们区分 is-a 关系和 has-a 关系。Is-a 表示继承。在 is-a 关系中，子类的对象也可以被视为其超类的对象——例如，一辆汽车是一辆车辆。相比之下，has-a 表示组合（参见第 8 章）。在 has-a 关系中，一个对象作为成员包含对其他对象的引用——例如，一辆汽车有一个方向盘（并且汽车对象持有对方向盘对象的引用）。

新类可以从类库中的类继承。组织开发自己的类库，并可以利用全球可用的其他类库。总有一天，大多数新软件可能会从标准化可复用组件构建，就像今天汽车和大多数计算机硬件的构建方式一样。这将促进更强大、更丰富、更经济的软件的开发。

### 9.2 超类和子类

通常，一个类的对象也是另一个类的对象。图 9.1 列出了几个超类和子类的简单示例——超类往往是“更通用”的，而子类是“更具体”的。例如，CarLoan 是 Loan，HomeImprovementLoan 和 MortgageLoan 也是。因此，在 Java 中，可以说类 CarLoan 继承自类 Loan。在此上下文中，类 Loan 是超类，类 CarLoan 是子类。CarLoan 是一种特定类型的贷款，但声称每个 Loan 都是 CarLoan 是不正确的——Loan 可以是任何类型的贷款。

| 超类 | 子类 |
| :--- | :--- |
| Student | GraduateStudent, UndergraduateStudent |
| Shape | Circle, Triangle, Rectangle, Sphere, Cube |
| Loan | CarLoan, HomeImprovementLoan, MortgageLoan |
| Employee | Faculty, Staff |
| BankAccount | CheckingAccount, SavingsAccount |

图 9.1 | 继承示例。

由于每个子类对象都是其超类的对象，并且一个超类可以有许多子类，因此超类表示的对象集通常大于其任何子类表示的对象集。例如，超类 Vehicle 表示所有车辆，包括汽车、卡车、船舶、自行车等等。相比之下，子类 Car 表示一个更小、更具体的车辆子集。

### 大学社区成员层次结构

继承关系形成树状层次结构。超类与其子类存在层次关系。让我们开发一个示例类层次结构（图 9.2），也称为继承层次结构。大学社区有数千名成员，包括员工、学生和校友。员工要么是教职人员，要么是工作人员。教职人员要么是管理人员（例如，院长和系主任），要么是教师。层次结构可能包含许多其他类。例如，学生可以是研究生或本科生。本科生可以是大一新生、大二学生、大三学生或大四学生。

![](img/7bdfb16b216e105fe58410de9f72b932_399_0.png)

图 9.2 | 大学 CommunityMembers 的继承层次结构。

层次结构中的每个箭头都表示一个 is-a 关系。在沿着此类层次结构向上跟随箭头时，我们可以说，“Employee 是 CommunityMember”以及“Teacher 是 Faculty 成员”。CommunityMember 是 Employee 的直接超类。Student 和 Alumnus 是图中所有其他类的间接超类。从底部开始，你可以跟随箭头并将 is-a 关系应用到最顶层的超类。例如，Administrator 是 Faculty 成员，是 Employee，是 CommunityMember，当然也是 Object。

### 形状层次结构

现在考虑图 9.3 中的 Shape 继承层次结构。此层次结构从超类 Shape 开始，由子类 TwoDimensionalShape 和 ThreeDimensionalShape 扩展——形状要么是 TwoDimensionalShape，要么是 ThreeDimensionalShape。此层次结构的第三级包含 TwoDimensionalShape 和 ThreeDimensionalShape 的特定类型。如图 9.2 所示，我们可以从图表底部跟随箭头到达此类层次结构中的最顶层超类，以识别多个 is-a 关系。例如，Triangle 是 TwoDimensionalShape 并且是 Shape，而 Sphere 是 ThreeDimensionalShape 并且是 Shape。此层次结构可能包含许多其他类。例如，椭圆和梯形是 TwoDimensionalShapes。

![](img/7bdfb16b216e105fe58410de9f72b932_399_1.png)

图 9.3 | 形状的继承层次结构。

