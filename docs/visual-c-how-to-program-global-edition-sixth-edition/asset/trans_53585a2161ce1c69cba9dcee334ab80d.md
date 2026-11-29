

## 面向对象编程：继承

![](img/0bb58a0bf8cd9ce396869b1f2d921360_475_0.png)

## 目标

- 了解继承如何促进软件重用性。
- 创建从基类继承属性和行为的派生类。
- 在派生类中重写基类方法。
- 使用访问修饰符`protected`使派生类方法能够访问基类成员。
- 使用`base`访问基类成员。
- 了解构造函数在继承层次结构中的使用方式。
- 查看类`object`（所有类的直接或间接基类）的方法概述。

- 11.1 简介
- 11.2 基类和派生类
- 11.3 protected成员
- 11.4 基类和派生类之间的关系
- 11.4.1 创建和使用CommissionEmployee类
- 11.4.2 不使用继承创建BasePlusCommissionEmployee类
- 11.4.3 创建CommissionEmployee–BasePlusCommissionEmployee继承层次结构
- 11.4.4 使用protected实例变量的CommissionEmployee–BasePlusCommissionEmployee继承层次结构
- 11.4.5 使用private实例变量的CommissionEmployee–BasePlusCommissionEmployee继承层次结构
- 11.5 派生类中的构造函数
- 11.6 使用继承进行软件工程
- 11.7 类object
- 11.8 总结
- 摘要 | 术语 | 自测练习 | 自测练习答案 | 练习

### 11.1 简介

本章继续讨论面向对象编程（OOP），介绍其主要特性之一——继承，这是一种软件复用形式，通过吸收现有类的成员并用新增或修改的功能对其进行增强来创建新类。继承让你在应用开发期间通过重用经过验证的、高性能且已调试的高质量软件来节省时间。这也增加了系统被有效实现的可能性。

新类继承成员的现有类称为基类，新类称为派生类。每个派生类都可以成为未来派生类的基类。派生类通常会添加自己的字段、属性和方法。因此，它比其基类更具体，并代表一个更专业化的对象组。通常，派生类表现出其基类的行为以及特定于自身的其他行为。

直接基类是派生类显式继承的基类。间接基类是类层次结构中位于直接基类之上的任何类，该层次结构定义了类之间的继承关系。类层次结构始于类object——这是C#关键字，是Framework类库中System.Object的别名。每个类都直接或间接扩展（或“继承自”）object。第11.7节列出了类object的方法，其他每个类都会继承这些方法。在单继承中，一个类从一个直接基类派生。C#仅支持单继承。在第12章“OOP：多态性和接口”中，我们将解释如何使用接口来实现多重继承的许多好处（即，从多个直接基类继承），同时避免某些编程语言中出现的相关问题。

构建软件系统的经验表明，大量代码涉及紧密相关的特殊情况。当你专注于特殊情况时，细节可能会掩盖整体情况。使用面向对象编程时，你可以在适当的时候关注系统中对象之间的共同点，而不是特殊情况。

我们区分is-a关系和has-a关系。is-a表示继承。在is-a关系中，派生类的对象也可以被视为其基类的对象。例如，一辆汽车是一辆车辆，一辆卡车是一辆车辆。相比之下，*has-a*表示组合（参见第10章）。在*has-a*关系中，对象作为成员包含对其他对象的引用。例如，一辆汽车*有一个*方向盘，汽车对象*具有一个*指向方向盘对象的引用。

新类可以从**类库**中的类继承。组织会开发自己的类库，并可以利用全球可用的其他类库。总有一天，大多数新软件可能会由**标准化可重用组件**构建，就像今天汽车和大多数计算机硬件的构建方式一样。这将有助于开发更强大、更丰富且更经济的软件。

### 11.2 基类和派生类

通常，一个类的对象也是*另一个类的*对象。例如，在几何中，矩形*是*四边形（正方形、平行四边形和梯形也是）。因此，可以说类`Rectangle`继承自类`Quadrilateral`。在此上下文中，类`Quadrilateral`是**基类**，类`Rectangle`是**派生类**。矩形是四边形的一种特定类型，但声称每个四边形*是*矩形是不正确的——该四边形可能是平行四边形或其他形状。图11.1列出了几个基类和派生类的简单示例——基类往往更*通用*，而派生类往往更*具体*。

| 基类 | 派生类 |
| :--- | :--- |
| Student | GraduateStudent, UndergraduateStudent |
| Shape | Circle, Triangle, Rectangle |
| Loan | CarLoan, HomeImprovementLoan, MortgageLoan |
| Employee | Faculty, Staff, HourlyWorker, CommissionWorker |
| SpaceObject | Star, Moon, Planet, FlyingSaucer |
| BankAccount | CheckingAccount, SavingsAccount |

**图11.1** | 继承示例。

由于每个派生类对象都是其基类的对象，并且一个基类可以有*多个*派生类，因此基类表示的对象集通常比其任何派生类表示的对象集都要大。例如，基类`Vehicle`表示*所有*车辆——汽车、卡车、船舶、自行车等等。相比之下，派生类`Car`表示一个更小、更具体的车辆子集。

继承关系形成树状层次结构（图11.2和11.3）。基类与其派生类存在层次关系。当类参与继承关系时，它们会与其他类“关联”。一个类要么成为基类，向其他类提供成员，要么成为派生类，从另一个类继承其成员。有时，一个类*既是*基类也是派生类。让我们开发一个示例类层次结构，也称为**继承层次结构**（图11.2）。图11.2的UML类图显示了一个大学社区，其中有多种类型的成员，包括员工、学生和校友。员工要么是教职员工，要么是行政人员。教职员工要么是管理人员（如院长和系主任），要么是教师。该层次结构可能包含许多其他类。例如，学生可以是研究生或本科生。本科生可以是大一新生、大二学生、大三学生或大四学生。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_478_0.png)

**图11.2** | 大学CommunityMembers的继承层次结构UML类图。

层次图中每个带有空心三角形箭头的箭头都表示is-a关系。沿着箭头，我们可以说，“Employee是CommunityMember”以及“Teacher是教职员工”。CommunityMember是Employee、Student和Alumnus的直接基类，也是图中所有其他类的间接基类。从底部开始，你可以沿着箭头，将is-a关系一直应用到最顶层的基类。例如，Administrator是Faculty成员，是Employee，也是CommunityMember。

现在考虑图11.3中的Shape层次结构，它从基类Shape开始。该类由派生类TwoDimensionalShape和ThreeDimensionalShape扩展。TwoDimensionalShape要么是TwoDimensionalShape，要么是ThreeDimensionalShape。该层次结构的第三级包含特定的TwoDimensionalShapes和ThreeDimensionalShapes。我们可以从底部沿着箭头到达该层次结构中最顶层的基类，以识别is-a关系。例如，Triangle是TwoDimensionalShape，也是Shape，而Sphere是ThreeDimensionalShape，也是Shape。该层次结构可能包含许多其他类。例如，椭圆和梯形也是TwoDimensionalShapes。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_478_1.png)

**图11.3** | 显示Shapes继承层次结构的UML类图。

