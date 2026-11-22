# 面向对象编程





















## 简介

恭喜您购买 *面向对象编程* 一书！本书全面介绍了面向对象编程（OOP）、C++ 和 Java 语言的各种概念。OOP 是一种使用对象及其交互来设计应用程序和计算机程序的编程模型。OOP 模型基于四个基本支柱，即抽象、封装、继承和多态。在 OOP 中，对象代表现实世界的实体，并具有自己的属性。早期的编程语言（例如 C）基于过程式语言，程序通常使用分支语句和过程来执行一组或多组指令。然而，OOP 是一种模块化方法，用于理解计算机程序的设计和运行。OOP 程序中的每个模块都是一个对象，它是作用于数据的数据和过程的组合。

C++ 是第一种面向对象语言，它从 C 演变而来。C++ 在编程中实现了对象的概念。面向对象编程语言中的对象相互独立；一个对象功能的变化不会影响其他对象。因此，管理在 C++ 中创建的大型程序变得更加容易。

与 C 相比，许多公司正在使用 C++ 来构建需要语法便利性、编译时类型检查、内存分配和初始化以及通过派生重用代码的应用程序。IT 行业已见证主要公司将内部编程从 C 转向 C++。

本书是 Kogent Learning Solutions Inc. 和 Dreamtech Press 的作者和编辑丰富的教学才能和技术精确性的成果；并承诺为希望在 Java 平台标准版（Java SE）和 C++ 领域脱颖而出的学生和 IT 专业人士提供丰富的解决方案。本书进一步秉持我们的理念，提供关于 Web 和企业技术的全面且易于理解的参考资料。本书考虑了 Java 技术的多样化受众，并通过呈现相关、适当且真实的示例，承诺提供卓越的学习体验。此外，本书还包含代码片段和可执行应用程序，以演示与 Java 相关的各种概念的实现。

我们希望您使用本书的学习体验会像我们在编写和编辑本书时一样，让您爱不释手。

## 关于本书

*面向对象编程* 延续了提供新 IT 技术全面参考资料的方法。本书涵盖了 C 与 C++ 的区别、使用 C++ 语言的优势、OOP 的各种特性以及用于开发 C++ 程序的 C++ 语法、Java 语言简介、Java 中运算符和控制语句的使用，以及如何使用包和接口。本书超越了对特性和代码示例的简单描述，以确保其能满足开发人员面临的日常现实挑战。本书提供的主题范围和覆盖范围是关于 C++ 和 Java 的概念和特性描述的绝佳组合，



包含所有相关细节和实用示例以供实现。本书凭借独家技术细节和精确性，承诺为您提供使用 C++ 和 Java 所需的所有知识和功能技能集。

本书非常适合初学者，他们希望熟悉 OOP，因为本书从最基础的内容开始，教您如何在 C++ 和 Java 中执行不同的任务。

本书主要涵盖以下内容：

- OOP 基础
- C 语言编程
- Java 编程语言简介
- 运算符和控制语句
- 探索包和接口

这只是一个示例列表——书中还有更多内容。本书对 C++ 和 Java 作为 OOP 语言的特性给予了特别覆盖，超过了任何其他专门针对该主题的书籍。

我们唯一的意图是提供一本内容深入且信息充足的书，让您享受阅读和学习的过程。祝阅读愉快！

## 如何使用本书

在本书中，代码片段和程序已在多种 C++ 编译器上进行测试，例如 Turbo C++、Borland 和 Visual Studio 6.0。但是，您需要根据所使用的编译器添加一些额外的代码行来编译和执行 C++ 程序。本书从 C++ 语言及其基本组件的介绍开始。您将熟悉使用不同编译器编译和执行 C++ 程序。除了 C++ 章节外，Java 程序的代码已在 JDK 1.6 上进行测试。本书包含 5 个章节，解释 C++ 编程的概念、特性以及 Java 编程基础。

在特定章节中查找主题也很简单。您只需打开章节的第一页，然后浏览显示的主题列表及其页码即可。

## 约定

本书遵循一些需要注意的约定。例如，本书中解释的代码以代码清单的形式呈现，紧随其后的是清单的输出。带有清单编号和标题的代码及其输出显示如下：

```
▶ Listing 1: Creating Objects
class ObjectDemo {
void show() {
System.out.println("An Example of object Creation");
}
}
public static void main(String ar[]) {
ObjectDemo obj1,obj2;
obj1=new ObjectDemo();
obj2=new ObjectDemo();
obj1.show();
obj2.show();
}
}
```

面向对象编程书籍还以注释的形式为您提供有关各种概念的其他信息：

> bool 数据类型是编译器特定的。因此，在编译清单 4 中给出的代码时，可能会发生编译器生成错误的情况。

每个图表都包含描述性标题以增强清晰度：

![](img/f9857ae7ef08568f471b41c07cb64954_10_0.png)

### 图 3：显示继承

在本书中，表格紧随其首次引用之后放置，如下所示：

| 类型 | 描述 |
|---|---|
| Bool | 保存 true（非零）或 false（零）值 |
| Char | 包含字符，例如 a 和 b |
| signed char | 表示带有数值符号的 char 类型，例如 – 和 + |
| unsigned char | 表示没有数值符号的 char 类型 |
| short | 表示大于或等于 char 类型且小于或等于 int 类型的整数 |
| short int | 与 short 类型相同，但仅表示整数值 |
| signed short | 与 short 类型相同，但范围除外，范围为 -32768 到 32767 |
| unsigned short | 与 short 类型相同，但范围除外，范围为 0 到 65535 |
| int | 表示基本整数类型 |
| signed int | 与 int 类型相同，但范围除外，范围为 -2147483648 到 2147483647 |
| unsigned int | 与 int 类型相同，但范围除外，范围为 0 到 4294967295 |
| long | 表示长整数 |
| signed long | 与 long 类型相同，但范围除外，范围为 -2147483648 到 2147483647 |
| unsigned long | 与 long 类型相同，但范围除外，范围为 -2147483648 到 2147483647 |
| float | 表示浮点数 |
| double | 表示双精度浮点数；通常比 float 类型具有更高的精度 |
| long double | 表示比 double 类型具有更高精度的浮点数 |
| void | 表示 void 类型 |

# 01 OOP 基础

## 目标

- 了解面向对象编程（OOP）概念
- 探索 public、private 和 protected 成员
- 了解继承概念和派生类
- 学习单继承和多继承

此前，C 语言在程序员中极为流行，似乎 C 是一种完美的编程语言，它将低级语言和高级语言的最佳元素结合到了一种编程语言中。然而，C 也有其局限性；例如，当 C 程序变得更长时，它们变得更加难以管理，因为程序员无法将长 C 程序减少为自包含的模块。这意味着长程序第一行的代码可能会干扰最后一行的代码，程序员在编程时必须将整个代码记在脑中。随后，引入了 OOP 概念，将长程序切分为称为类的可管理的半自动单元。随着 OOP 的引入，出现了多种支持 OOP 的编程语言，例如 C++ 和 Java。OOP 是一种编程范式，允许程序员将汽车、员工和学生等现实世界实体与对象进行映射。本章详细讨论 OOP 概念，使您能够正确地将现实世界问题与类和对象或 OOP 相关联。随后，您将探索如何使用访问说明符（即 public、private、protected 和 default）来控制类成员的可访问性。本章详细解释了继承概念，使您能够重用现有类中已编写的代码，从而减少编写类所需的时间和精力。最后，您将学习继承的类型，以正确理解继承概念。

## 1.1 OOP 简介

OOP 是一种技术，允许您实施著名的编程格言：分而治之。OOP 背后的思想是将私有数据和方法封装到对象中，从而使每个对象半自主。

借助一个场景可以更好地理解 OOP 概念。想象您在厨房里放置了几根管道、水泵、压缩机和各种开关，以保持食物凉爽。每当食物温度过高时，您就会打开压缩机、打开阀门并手动启动水泵。现在，假设您将所有这些功能封装到一个对象中，例如冰箱，其中所有这些操作都在对象内部自动处理，各部分之间有适当的协调。这就是封装背后的概念；换句话说，封装通过提供一个类的对象来隐藏类的复杂性。对象在内部处理所有工作，并且可以轻松概念化，类似于前面的冰箱示例。如果 OOP 的第一条格言是分而治之，那么第二条肯定是“眼不见心不烦”。现在，让我们在下一节讨论 OOP 的一些基本概念。

### 解释 OOP 概念

OOP 基于一些基本概念。Java 作为一种 OOP 语言，在使用该语言开发的元素中实现和应用 OOP 概念。

OOP 的基本概念如下：

- 对象
- 类
- 数据隐藏和封装
- 继承
- 多态
- 动态绑定
- 消息传递

现在让我们详细讨论每个概念。

### 对象

OOP 允许将问题分解为许多称为对象的实体，然后使用对象调用方法。因此，对象是数据和方法的组合。

对象是 OOP 中的基本运行时实体，可以表示一个人、一个地方、一个银行账户或用户定义的数据，例如向量、列表和集合。当程序执行时，对象通过发送消息相互交互。例如，如果 employee 和 salary 是公司程序中的两个对象，employee 对象可能会向 salary 对象发送消息请求年薪。每个对象都包含数据和操作该数据的代码。

类的实例称为对象，从类创建对象的过程称为实例化。在创建类的实例时，类充当数据类型。要创建对象，您必须声明一个类类型的变量来存储对象引用。例如，如果您要创建 ObjectDemo 类（清单 1）的对象，则首先必须声明 ObjectDemo 类类型的变量。您可以使用以下代码片段创建 ObjectDemo 类的变量：

```
ObjectDemo info;
```

现在，您可以创建 ObjectDemo 类的对象。要创建对象，使用 new 运算符，它动态地为对象分配内存并返回对其的引用。然后将此引用存储在声明的变量中。让我们看看如何在以下代码片段中创建 ObjectDemo 类（清单 1）的对象：

```
info = new ObjectDemo();
```

您还可以将这两个步骤合并为一个步骤来创建对象，如下所示：

```
ObjectDemo info = new ObjectDemo();
```




让我们在下一小节中了解类。

## 类

在 OOP 中，类为对象提供了一种 `template`。你使用类来创建对象，然后可以从代码中调用对象的方法。换句话说，对象是类类型的变量。定义类后，可以声明任意数量的属于该类的对象。

类是同类对象的集合。例如，汽车、自行车和电动滑板车是 vehicle 类的成员。声明类对象的语法是：

```
class_name object_name;
```

现在考虑 vehicle 类的示例，以下代码片段声明了 vehicle 类的对象：

```
vehicle v;
```

在前面的代码片段中，v 对象被声明为 vehicle 类。

Java 是纯 OOP 语言，这意味着 Java 程序中的所有指令都必须写在类中。类是用于创建由属性和方法组成的 Java 程序的模板。属性是类的数据成员，由类的方法操作和访问。与 C 和 C++ 不同，普通 Java 类中的方法在声明时定义。使用 class 关键字来声明类。以下语法在 Java 中声明一个类：

```
class <class_name> // class declaration
{
    // declaring variables
    datatype <var_name1>;
    datatype <var_name2>;
    // defining methods
    return_type method_name (parameters)
    {
        //Method body
    }
}
```

在前面的代码片段中，只声明了两个名为 <var_name1> 和 <var_name2> 的变量或属性，但你可以根据需要创建任意多个。同样，类中需要使用的方法数量取决于程序的要求。作为程序起始类的 Java 类必须包含 `main()` 方法，因为你需要调用包含 `main()` 方法的类来执行 Java 程序。

Applet 不需要 main() 方法。Applet 是可以包含在 Web 页面中的 Java 程序。

每个对象都有类定义中声明的实例变量的自己的副本。清单 1 显示了如何在 ObjectDemo 类中创建对象（你可以在 CD 的 code\chapter 1 文件夹中找到 ObjectDemo.java 文件）：

## 清单 1：创建对象

```
class ObjectDemo {
void show() {
System.out.println("An Example of object creation");
}
public static void main(String ar[]) {
ObjectDemo obj1,obj2;
obj1=new ObjectDemo();
obj2=new ObjectDemo();
obj1.show();
obj2.show();
}
}
```

在清单 1 中，ObjectDemo 类带有 show() 方法被创建。在 main() 方法内部，创建了 ObjectDemo 类的对象。首先创建两个引用变量 obj1 和 obj2，然后使用 new 关键字实例化对象并将其分配给这些引用变量。最后，使用 obj1 和 obj2 对象调用 show() 方法。图 1 显示了清单 1 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_15_0.png)

## 图 1：ObjectDemo 程序的输出

在图 1 中，show() 方法被调用两次，消息“对象创建示例”显示两次。让我们在下一节中了解数据隐藏和封装。

## 数据隐藏和封装

将数据和函数封装到一个单元中的概念称为封装。它是一种将类成员（变量和方法）绑定在一起并防止它们被其他类访问的机制。数据隐藏一词意味着数据不可被其他类访问，只有封装在类中的方法才能访问它。作为对象数据与程序之间中介的方法称为成员方法。图 2 显示了数据隐藏的概念：

![](img/f9857ae7ef08568f471b41c07cb64954_15_1.png)

## 图 2：显示数据隐藏

在图 2 中，数据成员对其他类隐藏，因此它们只能访问成员方法。

## 数据抽象

在不包含背景细节的情况下表示重要特征的概念称为抽象。抽象是隐藏用户不需要的数据的机制。抽象的优点是用户只需使用所需的数据，而无需查看不需要的数据。

让我们以汽车为例来理解抽象的概念。作为汽车车主，你必须知道如何驾驶它。这显然意味着你了解汽车的各种组件以及如何使用它们。例如，你知道加速踏板用于增加汽车的速度，踩下刹车踏板可以停止它。要执行这些简单操作，你只需要知道如何使用这些组件，而不需要知道它们如何工作。同样，在 OOP 中，你需要知道用于实现特定程序逻辑的特定类或方法，而不需要知道这些类或方法如何工作。这个概念称为抽象。

让我们在下一节中了解继承。

## 继承

继承是 OOP 概念之一，通过它一个类获得另一个类的属性。从另一个类继承的类称为子类或派生类，被继承的类称为超类或基类。继承概念支持分层分类。如果没有继承，你需要显式定义每个对象的所有特征。例如，TabbyCat 是一种猫，而猫又属于哺乳动物类，哺乳动物类属于更大的动物类。图 3 显示了此示例的层次树：

![](img/f9857ae7ef08568f471b41c07cb64954_16_0.png)

## 图 3：显示继承

现在，让我们从编程角度来看图 3。在这里，Animal 类是超类，Mammal 是子类或派生类，扩展或继承超类 Animal 的所有属性。在 OOP 中，继承概念有助于重用性，因为你可以通过从现有类派生新类来向现有类追加额外功能，而无需修改它。从超类派生的子类包含两个类的组合特征。

让我们在下一节中了解多态性。

## 多态性

多态性一词源自两个希腊单词，poly 表示许多，morphs 表示形式。因此，多态性意味着多种形式。在 OOP 中，多态性允许你使用相同的方法执行各种操作。操作的行为取决于操作中使用的数据类型。

例如，让我们考虑加法操作，它可以是两个数字的加法或两个字符串的连接。在第一种情况下，操作数是 int 类型，在第二种情况下，操作数是字符串。使用单个方法名执行不同类型任务的概念称为方法重载。图 4 显示单个方法 speed() 用于处理不同类型的参数。

![](img/f9857ae7ef08568f471b41c07cb64954_17_0.png)

## 图 4：显示多态性

在图 4 中，Vehicle 类的 speed() 方法在 Car、Bike 和 Scooter 类中以不同形式使用。各自类的对象作为参数传递给 speed() 方法。此外，重要的是要注意，多态性在实现继承中被广泛使用。

## 动态绑定

将方法调用与响应调用的可执行代码链接的过程称为绑定。在运行时表现出的绑定过程称为动态绑定。这意味着当调用方法时，方法调用在程序运行期间绑定到方法体。Java 编译器在编译期间不知道要调用的方法；因此，JVM 在运行期间调用相关方法。因此，这也称为运行时多态性或动态绑定。

让我们在下一小节中了解消息传递。

## 消息传递

面向对象程序由一组相互通信的对象组成。OOP 编程过程涉及以下步骤：

- 创建定义对象及其行为的类
- 从类定义创建对象
- 建立对象之间的通信

一个或多个对象可以通过发送和接收信息相互通信。此过程类似于人们相互传递消息的方式。对象的消息是执行方法的请求。然后，调用该方法以提供所需的结果。消息传递涉及指定对象的名称、方法的名称以及要发送的信息。以下代码片段显示消息传递：


```
Car c;
c.speed(c);
```

在前面的代码片段中，Car 类的 c 实例调用 speed() 方法，c 是作为参数传递的信息。

类的成员（例如方法和字段，甚至类本身）可以具有一定的保护级别，以防止它们被滥用。我们将在下一节讨论如何保护类成员和类。

## 1.2 解释访问说明符

类的成员在同一类或其他类中具有可见性，以保护它们免受未经授权的访问。即使是类也有其关联的可访问性。类成员的访问方式和位置由访问说明符决定。在 Java 编程语言中，public、protected、private 和 default 是可用的访问说明符。Java 中可用的访问说明符描述如下：

- public：允许从程序中的任何位置访问类成员。你可以从任何地方访问 public 类、方法和字段。只有在你明确希望提供对这些成员的访问，并且这种访问不会造成任何危害时，才使用 public 类、方法或字段。
- protected：允许从所属类内部、其子类内部以及同一包中的类内部访问类成员，但不能从其他包访问。protected 访问说明符不能与类声明一起使用。
- private：使类成员只能在所属类内部访问。当你将方法或字段声明为 private 时，它在子类中不可见，也不会被子类继承。private 访问说明符与 public 访问说明符相反。封装概念（即数据隐藏在类中并提供访问器方法）是通过使用 private 访问说明符实现的。
- default：表示当你在声明类、方法或字段时未指定任何访问说明符，Java 编译器强制执行的访问说明符。具有 default 访问说明符的类、方法或字段可以从所属包内部访问。这些成员在所属包外部不可访问。

让我们继续讨论超类的 private、protected 和 public 成员如何在子类中继承，以及如何使用访问说明符控制超类成员的可访问性。

### 使用 public 访问修饰符

public 访问修饰符是所有访问修饰符中限制最少的。换句话说，public 变量可以在声明它的类内部或其子类内部访问。此外，public 变量还可以从其声明所在包内部和外部的任何类访问。如果超类的成员是 public，那么它们可以从包内部或外部的子类访问，没有任何困难。

为了更好地理解这一点，让我们考虑 MyData 超类，它包含一个名为 radius 的 public 成员，该成员从其子类 CalArea 访问。清单 2 显示了 CalArea 类（你可以在 CD 的 code/chapter 1 文件夹中找到 CalArea.java 文件）：

### 清单 2：显示 CalArea 类

```
class MyData
{
    public double radius ;
}
class CalArea extends MyData
{
    public double calArea(double r)
    {
        return 3.14*r*r;
    }
    public static void main(String[] args)
    {
        CalArea num = new CalArea();
        num.radius = 10;
        double Result = num.calArea(num.radius);
        System.out.println("Area calculated: "+Result);
    }
}
```

在清单 2 中，CalArea 子类继承了 MyData 超类的 public 成员 radius。radius public 成员被初始化为值 10，并作为参数传递给 calArea() 方法。清单 2 的成功执行表明，你可以从子类访问超类的 public 成员。图 5 显示了执行 CalArea 时的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_19_0.png)

### 图 5：执行 CalArea.java 文件

在图 5 中，显示了在访问 MyData 超类的 public 成员后 CalArea 类的输出。

### 使用 protected 访问修饰符

protected 成员是那些可以从特定包中的所有类访问，并且只能从另一个包中的子类访问的成员。换句话说，另一个包中的非子类不能访问在 Java 类中声明的 protected 成员。

让我们考虑 package1 中的一个类 Sup1，它包含一个值为 4.0 的成员 radius。清单 3 显示了 Sup 类，它访问 Sup1 类的 radius 成员，并且这两个类都在同一个包中（你可以在 CD 的 code/chapter 1 文件夹中找到 Sup.java 文件）：

### 清单 3：Sup 类

```
package package1;

class Sup1 {
    double radius = 4.0 ;
}

public class Sup {
    public static void main(String s[])
    {
        Sup1 ob = new Sup1();
        System.out.println(ob.radius);
    }
}
```

执行 Sup 类显示如图 6 所示的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_20_0.png)

### 图 6：执行 Sup.java 文件

图 6 显示了 Sup 类的输出，其中在不继承 Sup 类的情况下访问了 Sup1 类的成员。

在讨论 protected 成员时，我们首先解释了如何从同一包中声明的另一个类访问类的 protected 成员。现在，让我们讨论如何从另一个包中的子类访问超类的 protected 成员。

考虑一种情况，MySup 类在 package1 中声明，如清单 4 所示（你可以在 CD 的 code/chapter 1 文件夹中找到 MySup.java 文件）：

### 清单 4：MySup 类

```
package package1;

public class MySup {
    protected double radius ;
}
```

在清单 4 中，radius 成员被声明为 protected。因此，它只能从另一个包中的子类访问，在我们的例子中，这是在 package2 中声明的 MySubs 类。清单 5 显示了如何从 package2 包中声明的 MySubs 类访问 protected 成员（你可以在 CD 的 code/chapter 5 文件夹中找到 MySubs.java 文件）：

### 清单 5：MySubs 类

```
package package2;

import package1.*;

class MySubs extends MySup
{
    public double calArea(double r)
    {
        return 3.14*r*r;
    }
    public static void main(String[] args)
    {
        MySubs num = new MySubs();
        num.radius = 10;
        double Result = num.calArea(num.radius);
        System.out.println("Area calculated: "+Result);
    }
}
```

在清单 5 中，MySubs 类在 package2 包中声明，并且该类是 package1 中声明的 MySup 类的子类。在这里，创建了 MySubs 类的一个实例，然后将值 10 赋给 protected 变量 radius。随后，由子类实例调用 calArea() 方法，并将 radius 变量的值作为参数传递。最后，显示从 calArea() 方法获得的结果，如图 7 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_21_0.png)

### 图 7：执行 MySubs.java 文件

图 7 显示了执行 package1 包中的 MySup 类和 package2 包中的 MySubs 类时的输出。或者，如果将 MySup 类的访问修饰符更改为 default（包）可访问性，则代码无法编译但会生成错误消息，如图 8 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_21_1.png)

### 图 8：在包外访问成员时显示错误

图 8 显示了由于在包外访问默认超类成员而生成的错误消息。

### 使用 private 访问修饰符

private 访问修饰符是所有访问修饰符中限制最严格的。private 成员在其类外部不可访问，甚至不能由其子类访问，无论是从当前包还是从另一个包。因此，private 成员不能被继承。

为了更清楚地理解这一点，让我们首先声明一个 public 成员，它可以很容易地被子类访问，然后将成员从 public 更改为 private。现在，从子类访问 private 成员将生成错误消息。

清单 6 声明了 MySuperPublic 类的 public 成员 name 的继承（你可以在 CD 的 code/chapter 1 文件夹中找到 MySubPublic.java 文件）：

### 清单 6：MySubPublic.java 文件

```
class MySuperPublic {
    public String name = "User";
}

class MySubPublic extends MySuperPublic
{
    public void displayName()
    {
        System.out.println("Your name is:" + name);
    }
}
```

现在，让我们创建 Pri_inh 类，它创建 MySubPublic 类的一个实例。清单 7 声明了 Pri_inh 类（你可以在 CD 的 code/chapter 1 文件夹中找到 Pri_inh.java 文件）：

### 清单 7：显示 Pri_inh.java 类

```
public class Pri_inh
{
    public static void main(String[] args)
    {
        MySubPublic c = new MySubPublic();
        c.displayName();
    }
}
```

在清单 7 中，Pri_inh 类创建 MySubPublic 类的一个实例以访问 public 成员变量 name。图 9 显示了 Pri_inh 类的执行：

![](img/f9857ae7ef08568f471b41c07cb64954_22_0.png)

### 图 9：执行 Pri_inh.java 文件





在图 9 中，超类的公共成员已成功访问并显示消息。您的姓名是：User。

如果将 String name 的修饰符从 public 改为 private，则代码也会随之更改，如清单 8 所示：

### 清单 8：MySubPublic 类

```
class MySuperPublic {
private String name = "User";
}
class MySubPublic extends MySuperPublic
{
public void displayName()
{
System.out.println("Your name is :" + name);
}
}
public class Pri_inh
{
public static void main(String[] args)
{
MySubPublic c = new MySubPublic();
c.displayName();
}
}
```

在清单 8 中，name 变量的访问修饰符被声明为 private。编译 Pri_inh 类时会显示一条错误消息，如图 10 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_23_0.png)

### 图 10：继承私有成员时显示错误消息

预计现在您已熟悉使用访问说明符来控制类成员的可访问性。让我们在下一节中探讨继承的概念。

## 1.3 理解继承

继承通过继承超类的属性，便于从超类创建子类。子类与超类之间的关系形成一个层次结构，可以以图形方式表示。例如，Animal、Mammal、Cat 和 TabbyCat 类之间的继承关系形成一个继承层次结构，如图 11 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_24_0.png)

### 图 11：表示继承层次结构

在图 11 中，TabbyCat 类的继承层次结构表示为从 Cat 类派生。此外，Mammal 类是 Cat 类的超类，也是 Animal 类的子类。

在 Java 中，继承是通过扩展类并在其子类中添加字段和方法来实现的。让我们考虑两个类，类 A 和类 B，其中类 B 是通过扩展类 A 形成的。在这种情况下，类 B 称为子类，类 A 称为超类。通常，子类继承超类的结构和行为，但子类也可以添加自己的成员。图 12 显示了子类和超类之间的关系：

![](img/f9857ae7ef08568f471b41c07cb64954_24_1.png)

### 图 12：从类 A 继承的类 B

图 12 表示子类和超类之间的关系。指向类 A 的箭头表示类 B 是从类 A 派生的。

从编程角度，派生类是通过使用 extends 关键字创建的。以下代码片段显示如何声明基类 A 和派生类 B：

```
class A
{
//members of class A
}
class B extends A
{
// members of class B
}
```

在前面的代码片段中，派生类 B 是通过使用 extends 关键字扩展自类 A 的。

继承是 OOP 的一项重要特性，有助于改进代码结构并增强编程灵活性。继承的一项关键优势是它允许代码被重用。这种代码可重用性确保程序只需编写一次，经过少量修改即可多次使用。该特性使程序员免于反复编写相同的代码，从而节省时间和精力。

继承还有助于代码的改进，它允许您通过修改子类来改进超类的现有代码。例如，在方法重写的情况下，您可以在子类中实现一个与超类同名的方法。但是，子类中的方法定义不同。

继承类似于类之间的泛化与特化关系。例如，Car 超类是 Maruti 子类的泛化。此外，Maruti 子类还继承了 Car 超类中汽车共有的那些属性，例如四个车轮、刹车和发动机。图 13 显示了 Car 类和 Maruti 类之间的泛化与特化关系：

![](img/f9857ae7ef08568f471b41c07cb64954_25_0.png)

### 图 13：在类中显示泛化与特化

图 13 表示 Car 类和 Maruti 类之间的泛化-特化关系。在此图中，向上箭头表示特化，向下箭头表示泛化。

继承是对先前声明的基类的扩展。在实践中，一个类可以从多个类继承。根据类的数量和性质，继承分为以下几种形式：

- 单继承
- 层次继承
- 多级继承
- 多重继承

让我们逐一讨论这些形式。

## 实现单继承

单继承是最常见的继承类型。它只是从单个基类创建派生类。它表示超类及其子类之间的线性关系。图 14 显示了 MySuper 类和 MySub 类之间的单继承关系：

![](img/f9857ae7ef08568f471b41c07cb64954_26_0.png)

### 图 14：表示单继承

图 14 表示 MySuper 类和 MySub 类之间的单继承关系。指向 MySuper 类的箭头表示 MySub 类是一个子类，并且正在从 MySuper 类（一个超类）继承。

单继承的实现很简单，可以轻松编程。让我们考虑 MySub 类和 MySuper 类，根据继承原则，它们分别是子类和超类。清单 9 显示了 MySuper 类（您可以在光盘的 code\chapter 1 文件夹中找到 MySuper.java 文件）：

- 清单 9：显示 MySuper 类

```
class MySuper {
public void msgFromSuper() {
System.out.println("In Superclass");
}
}
```

在清单 9 中，声明了 MySuper 类，其中包含 msgFromSuper() 方法。msgFromSuper() 方法被标记为 public，以便子类可以访问它。接下来，创建了 MySub 类，它扩展了 MySuper 类并包含一个新方法 msgFromSub()。根据继承关系，MySub 类现在是子类。清单 10 显示了 MySub 类的声明（您可以在光盘的 code\chapter 1 文件夹中找到 MySub.java 文件）：

- 清单 10：演示 MySub 类

```
class MySub extends MySuper
{
public void msgFromSub(){
System.out.println("In subclass");
}
}
```

在清单 10 中，MySub 类是通过扩展 MySuper 类声明的，并且它定义了自己的方法，即 msgFromSub()。MySub 类继承其超类 MySuper 的成员。清单 11 显示了 Single_inh 类，其中包含 main() 方法并创建 MySub 类的一个实例（您可以在光盘的 code\chapter5 文件夹中找到 Single_inh.java 文件）：

### 清单 11：Single_inh 类

```
public class single_inh
{
    public static void main(String[] args)
    {
        MySub c = new MySub();
        c.msgFromSub();
        c.msgFromSuper();
    }
}
```

在清单 11 中，声明了 Single_inh 类，它通过创建子类的一个实例来访问 MySuper 超类和 MySub 子类的方法。图 15 显示了 Single_inh 类的编译和执行：

![](img/f9857ae7ef08568f471b41c07cb64954_27_0.png)

在图 15 中，调用了 MySuper 超类和 MySub 子类的方法，并相应地显示了消息。

让我们在下一小节中了解层次继承。

## 实现层次继承

下一种继承形式是层次继承，其中多个子类是从单个超类派生的。图 16 显示了超类和子类之间的层次关系：

![](img/f9857ae7ef08568f471b41c07cb64954_27_1.png)

在图 16 中，Car 类和 Aircraft 类是从 Vehicle 类派生的。因此，如图 16 所示，在 Java 中可以从单个超类继承多个子类。这称为层次继承。让我们考虑一个名为 Vehicle 的类，它带有 start() 方法。Vehicle 类有一个名为 Car 的子类，带有 drive() 方法，如清单 12 所示（您可以在光盘的 code\chapter 1 文件夹中找到 Car.java 文件）：



## 列表 12：Vehicle 类及其 Car 子类

```java
class Vehicle
{
    public void start()
    {
        System.out.println("Starting a vehicle");
    }
}
class Car extends Vehicle
{
    public void drive()
    {
        System.out.println("Driving a Car");
    }
}
```

在列表 12 中，您已创建 Vehicle 类，其中包含 start() 方法，以及子类 Car，其中包含 drive() 方法。让我们创建一个新类 Aircraft，其中包含 fly() 方法。Aircraft 类扩展 Vehicle 类，如列表 13 所示（您可以在 CD 的 code\chapter1 文件夹中找到 Aircraft.java 文件）：

## 列表 13：显示 Aircraft 类

```java
class Aircraft extends Vehicle
{
    public void fly()
    {
        System.out.println("Flying a plane");
    }
}
```

列表 13 显示从 Vehicle 类派生的 Aircraft 类。图 17 显示了此继承关系的层次结构：

![](img/f9857ae7ef08568f471b41c07cb64954_28_0.png)

### 图 17：表示继承层次结构

图 17 显示层次继承关系的继承层次结构。要了解层次继承关系的实现，让我们创建 Heir_inh 类，该类实现这种关系，如列表 14 所示（您可以在 CD 的 code\chapter1 文件夹中找到 Heir_inh.java 文件）：

## 列表 14：显示 Heir_inh 类

```java
public class Heir_inh {
    public static void main(String[] args)
    {
        Car c = new Car();
        c.start();
        c.drive();
        System.out.println();
        Aircraft j = new Aircraft();
        j.start();
        j.fly();
    }
}
```

列表 14 显示 Car 和 Aircraft 类实例的创建。图 18 显示 Heir_inh 类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_29_0.png)

### 图 18：执行 Heir_inh.java 文件

## 实现多级继承

要了解多级继承，请以 Maruti 类为例，该类派生自 Car 类，而 Car 类又派生自 Vehicle 类。这种关系称为多级继承。图 19 显示多级继承：

![](img/f9857ae7ef08568f471b41c07cb64954_29_1.png)

### 图 19：表示多级继承

图 19 显示多级继承。在此，Car 类派生自 Vehicle 类，Maruti 类派生自 Car 类。

在 Java 中可以实现多级继承。请参考列表 14，您已在其中创建 Vehicle 类及其子类 Car。在此，让我们创建一个新类 Maruti，它是 Car 类的子类。列表 15 显示 Maruti 类的声明，该类扩展 Car 类并添加 own() 方法（您可以在 CD 的 code\chapter 1 文件夹中找到 Maruti.java 文件）：

## 列表 15：显示 Car 类的 Maruti 子类

```java
class Maruti extends Car
{
    public void own()
    {
        System.out.println("Owning a Maruti");
    }
}
```

在列表 15 中，Maruti 类从 Car 父类创建并包含 own() 方法。Vehicle、Car 和 Maruti 类之间的继承关系构成继承层次结构，如图 20 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_30_0.png)

### 图 20：表示 Vehicle、Car 和 Maruti 类之间的继承层次结构

图 20 显示 Vehicle、Car 和 Maruti 类的继承层次结构，其中 Car 类是 Vehicle 类的子类，Maruti 类是 Car 类的子类。

在列表 16 中，声明了 Multi_inh 类，它创建 Maruti 类的实例（您可以在 CD 的 code/chapter 1 文件夹中找到 Multi_inh.java 文件）：

## 列表 16：显示 Multi_inh 类

```java
public class Multi_inh {
    public static void main(String[] args) {
        System.out.println("Creating a car...");
        Maruti c = new Maruti();
        c.start();
        c.drive();
        c.own();
        System.out.println();
    }
}
```

在列表 16 中，Multi_inh 类创建派生类（Maruti）的实例，然后调用 Car 和 Vehicle 父类的方法。图 21 显示编译和执行 Multi_inh 类时的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_31_0.png)

### 图 21：执行 Multi_inh 类

图 21 显示 Multi_inh 类的输出。在图 21 中，Vehicle 和 Car 类的方法由 Maruti 类的对象执行。

请记住，Java 不支持多重继承，即基类一次不能扩展多个父类，但 Java 类可以继承多个接口。在本节中，您将了解多重继承的一般概念，以完全理解继承的概念。

## 理解多重继承

多重继承允许一个类继承多个子类的方法和属性。为了完全理解多重继承的概念，让我们考虑一个 Art Student 类的示例，它分别继承 Student 类和 Art 类的行为和方法，如图 22 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_31_1.png)

### 图 22：演示多重继承

您应该记住，Java 编程语言不支持多重继承。支持多重继承的编程语言示例包括 C++、Eiffel、Perl、Perl6 和 Python。

让我们在下一节中复习本章所学的所有内容。

## 摘要

本章详细讨论了 OOP 概念，使您能够将代码管理为称为类的单元。OOP 使您能够将现实世界的问题与类和对象或 OOP 正确关联。然后，您探讨了访问说明符（即 public、private、protected 和 default）在控制类成员可访问性方面的用法。本章详细解释了继承的概念，使您能够利用现有类中已编写的代码，从而节省编写类的时间和精力。最后，您探讨了本章中的继承类型。

## 复习问题

让我们来回答以下类型的问题：

- 判断题
- 选择题
- 简答题
- 调试
- 程序

### 判断题

对以下各项判断正误：

- 1. Java 不包含 struct 和 union 数据类型。正确
- 2. Java 允许多重继承。错误
- 3. 父类的私有属性可以在子类中继承。错误
- 4. 类的受保护成员可以由包外的子类继承。错误
- 5. 父类的公共成员不能在包外的任何类中继承。错误
- 6. 类的默认成员可以由包外的子类继承。错误
- 7. 父类的私有方法可以在子类中重写。错误
- 8. Java 提供多接口继承。正确
- 9. 多重继承允许一个类继承多个子类的方法和属性。正确
- 10. 您使用 struct 关键字声明类。正确
- 11. 类可以使用 protected 访问说明符声明。错误

### 选择题

**Q1.** 声明类实例的正确语法是以下哪项？
A. Class_name object_name
B. Class_name object_name;
C. Object_name class_name
D. Object_name class_name;

答：选项 B 正确。

**Q2.** 以下哪个访问说明符可以保护字段不被子类访问？
A. public
B. protected
C. private
D. default

答：选项 C 正确。

**Q3.** Java 支持以下哪些形式的继承？
A. 单一继承 B. 多重继承
C. 层次继承 D. 多级继承

**答：** 选项 A、C 和 D 正确。

**Q4.** 以下哪些成员可以被继承？
A. public B. protected
C. 仅 A D. 仅 B
E. A 和 B 都是 F. 以上都不是

**答：** 选项 E 正确。

**Q5.** 私有成员：
A. 可以被继承 B. 不能被继承
C. 无法确定

**答：** 选项 B 正确。

**Q6.** 考虑以下程序：

```java
class S
{
public void display()
{
System.out.println ("Hello from Super class");
}
}
class Sb extends S
{
public static void main(String s[])
{
Sb obj = new Sb();
obj.display();
}
}
```

**编译和执行前面的程序时会出现什么结果？**
A. 程序无法编译
B. 程序可以编译但无法执行
C. 程序将成功执行并打印 Hello from Super class
D. 以上都不是

**答：** 选项 C 正确。

### 简答题

**Q1. 您所说的 OOP 是什么意思？**
**答。** OOP 是一种技术，允许您实现那句著名的编程格言：分而治之。OOP 的理念是将私有数据和方法封装到对象中，从而使每个对象半自治，并以一种方式封装数据和方法，防止它们使一般命名空间变得混乱。





## Q2. 你所说的继承是什么意思？

答。继承是 OOP 概念之一，通过该概念一个类可以获得另一个类的属性。继承概念支持层次分类。如果没有继承，你需要显式定义每个对象的所有特征。

## Q3. 为什么 Java 不支持多重继承？

答。Java 不支持多重继承是为了消除代码复杂性和混淆。相反，它提供了一个允许多个接口实现的接口。因此，接口一次可以扩展多个接口。提供接口实现的类也实现继承接口的方法。

## Q4. 导入类和扩展类有什么区别？

答。当我们从其超类扩展一个类时，两者之间会产生继承关系。然而，在导入类时，不存在这样的关系。此外，继承的成员仅在子类中可见。相比之下，在导入类时，其成员在任何类中都可见。

## Q5. protected 访问说明符的作用是什么？

答。protected 访问说明符用于确保类的成员由当前包中的类访问，并且仅由其他包中的子类访问。

## Q6. 你对多重继承有什么理解？

答。多重继承是一种继承类型，允许一个类继承多个子类的方法和属性。多重继承能更好地组织代码。

## Q7. 什么是层次继承？请用示例说明。

答。层次继承是一种继承形式，允许多个子类派生自单个超类。

## 调试练习

## Q1. 以下程序的输出将是什么？

```
class Ques1
{
public static void main(String args[])
{
System.out.println("Hello");
}
}
```

答。在以下行会产生错误：
System.out.println("Hello");

错误产生的原因是字符串 Hello 未由闭合引号正确终止。

## Q2. 当你编译并执行以下程序时会发生什么？

```
class MySuper {
    public MySuper(String str) {
        System.out.println("One");
    }
}
class MySub extends MySuper {
    public MySub(String str) {
        System.out.println("Two");
    }
    public static void main(String args[]){
        new MySub("Bye");
    }
}
```

答。该程序会导致编译错误，因为这里没有声明默认超类构造函数。

## Q3. 当你编译并执行以下程序时会发生什么？

```
class MySuper {
    public final void MyMethod() {
        System.out.println("Hello");
    }
}
class MySub extends MySuper {
    public final void MyMethod() {
        System.out.println("Hi");
    }
    public static void main(String args[]){
        new MySub().MyMethod();
    }
}
```

答。该程序会导致编译错误，因为 final 方法被重写。

## Q4. 如果编译并执行以下代码片段，结果是什么？

```
class P{}
class Q extends P{}
```

答。该代码片段将编译成功但无法执行，因为不存在 main() 方法。

## Q5. 如果编译并执行以下程序，结果是什么？

```
class MySuper {
    public static void Method(MySuper a) {
        System.out.println("Method in super class");
    }
}
class MySub extends MySuper {
    public static void SubMethod(MySuper a)
    {
        if(a instanceof MySub)
        {
            System.out.println("object of MySub");
        } else if(a instanceof MySuper)
        {
            System.out.println("object of MySuper");
        }
        else
        {
            System.out.println("object not of MySub or MySuper");
        }
    }
    public static void main(String arg[])
    {
        MySuper a = new MySub();
        SubMethod(a);
    }
}
```

答。该程序编译成功，并显示 object of MySub 作为输出。

## Q6. 在以下程序中重载 Test 类的构造函数后，输出将是什么？

```
class Test {
    Test() {
        System.out.println("Default constructor in Test class");
    }
    Test(float f) {
        System.out.println("Parameterized constructor in Test class");
    }
}
public class MyView extends Test {
    public static void main(String args[]) {
        new MyTest();
    }
}
```

答。该程序编译成功，并显示 Default constructor in Test class 作为输出。

## Q7. 当编译并执行以下程序时，结果是什么？

```
final class MyBase
{
    public void MyMethod()
    {
        System.out.println("Final class");
    }
}
public class MySub extends MyBase
{
    public void MyMethod()
    {
        System.out.println("Subclass extends the Final Base class");
    }
}
public static void main(String arg[])
{
    MyBase obj = new MyBase();
    obj.MyMethod();
}
}
```

答。该程序无法成功编译，因为 final 类不能被继承。

## Q8. 编译并执行以下程序时，你会得到什么结果？

```
class Super
{
    public void display()
    {
        System.out.println("SUBCLASS");
    }
}
class Sub extends Super
{
    public static void main(String s[])
    {
        Sub.display();
    }
}
```

答。该程序无法成功编译，因为在静态方法或类中访问了超类的非静态方法。

## 程序

## Q1. 编写一个程序来计算圆的面积。

答。

```
/* Program calculating area of the circle */
class Program1
{
    public static void main(String args[])
    {
        final double pi = 3.14;
        int radius = 10;
        System.out.println("Area is:" + radius*radius*pi);
    }
}
```

执行：

```
D:\code\chapter1>javac Program1.java
D:\code\chapter1>java Program1
```

输出：

Area is:314.0

## Q2. 编写一个程序来计算三个数的平均值。

答。

```
/* Program calculating average of three numbers */
class Program2
{
public static void main(String args[])
{
int x =10;
int y =20;
int z =30;
System.out.println("Average is:" + ((x + y+ z)/3));
}
}
```

执行：

```
D:\code\chapter1>javac Program2.java
D:\code\chapter1>java Program2
```

输出：

Average is:20

## Q3. 编写一个程序来计算一个数的平方和立方。

答。

```
/* Program calculating square and cube of a number */
class Program3
{
public static void main(String args[])
{
int x =3;
System.out.println("Square of a number is:" + x*x);
System.out.println("Cube of a number is:" + x*x*x);
}
}
```

执行：

```
D:\code\chapter1>javac Program3.java
D:\code\chapter1>java Program3
```

输出：

Square of a number is:9
Cube of a number is:27

## Q4. 编写一个程序来计算直角三角形的斜边，已知三角形的其他两边。

答。

```
/*program to calculate the hypotenuse of right angled triangle given other sides of the triangle*/
class Program4
{
public static void main(String args[])
{
double x = 3.0;
double y = 4.0;
double z = Math.sqrt(x*x + y*y);
System.out.println("Hypotenuse is:" + z);
}
}
```

执行：

```
D:\code\chapter1>javac Program4.java
D:\code\chapter1>java Program4
```

输出：

Hypotenuse is:5.0

## Q5. 编写一个程序来计算给定本金、利率和时间的单利。

答。

```
/*Program to evaluate simple interest of a given principal, rate, and time*/
class Program5
{
public static void main(String args[])
{
int p =1000;
int r =5;
int t =2;
System.out.println("Simple Interest is:" + (p*r*t)/100);
}
}
```

执行：

```
D:\code\chapter1>javac Program5.java
D:\code\chapter1>java Program5
```

输出：

Simple Interest is:100

## Q6. 考虑一个员工类，其中包含名称和职位等字段，以及一个包含薪水字段的子类。编写一个程序来实现这种继承关系。

答。

```
class Emp {
String name = "Akanksha";
String desg = "Programmer";
public void display1()
{
System.out.println("NAME:" + name);
System.out.println("DESG:" + desg);
}
}
class Sal extends Emp
{
int sal = 5000;
public void display2()
{
System.out.println("SALARY:" + sal);
}
public static void main(String s[])
{
Sal obj = new Sal();
obj.display1();
obj.display2();
}
}
```

执行：

```
D:\code\chapter5>javac Sal.java
D:\code\chapter5>java Sal
```

输出：

```
NAME: Akanksha
DESG: Programmer
SALARY: 5000
```

## Q7. 编写一个程序来实现层次继承。

答。

```
class Super{
public void msgsuper() { System.out.println("Executing Superclass"); }
}
class Sub1 extends Super {
public void msgsub1() { System.out.println("Executing Subclass one"); }
}
class Sub2 extends Super {
public void msgsub2() { System.out.println("Executing Subclass two"); }
public static void main(String[] args)
{
Sub1 c = new Sub1();
c.msgsuper();
c.msgsub1();
}
}
```





```
c.msgsub1();
System.out.println();
c.msgsuper();
Sub2 j = new Sub2 ();
j.msgsub2();
}
```

执行：

```
D:\code\chapter5>javac Sub2.java
D:\code\chapter5>java Sub2
```

输出：

```
Executing Superclass
Executing Subclass one
Executing Superclass
Executing Subclass two
```

### Q8. 编写一个程序以实现多级继承。

答：

```
class Book {
public void buy() { System.out.println("Purchased a book"); }
}
class Title extends Book {
public void name() { System.out.println("Java Programming"); }
}
class Author extends Title
{
public void auth() { System.out.println("Khalid Mugai"); }
public static void main(String[] args) {
System.out.println("Shopping Schedule");
System.out.println("Purchased a book");
Author a = new Author(); a.buy(); a.name(); a.auth();
}
}
```

执行：

```
D:\code\chapter5>javac Author.java
D:\code\chapter5>java Author
```

输出：

```
Shopping Schedule
Purchased a book
Java Programming
Khalid Mugai
```

### Q9. 编写一个程序以在子类中继承公共成员。

答：

```
class pub_mem
{
    public String intro ;
}
class inh_pub extends pub_mem
{
    public String getIntro(String str)
    {
        intro = str;
        return intro;
    }
    public static void main(String[] args)
    {
        inh_pub obj = new inh_pub();
        String name = obj.getIntro("user");
        System.out.println("You're: "+name);
    }
}
```

执行：

D:\code\chapter5>javac inh_pub.java
D:\code\chapter5>java inh_pub

输出：

You're: user

### Q10. 编写一个程序以在其子类中访问超类引用。

答：

```
class Super
{
    String name = "Gopi";
    String desg = "Cook";
    public void show()
    {
        System.out.println("Name:"+ name);
        System.out.println("Designation:"+ desg);
    }
}
public class Sub3 extends Super
{
    String address = "Delhi";
    public void show()
    {
        System.out.println("City:"+ address);
    }
    public static void main(String s[])
    {
        Super ob1 = new Super();
        Sub3 ob2 = new Sub3();
        System.out.println("Executing Super:");
        ob1.show();
        ob1 = ob2;
        ob1.show();
    }
}
```

### 执行：

```
D:\code\chapter5>javac Sub3.java
D:\code\chapter5>java Sub3
```

### 输出：

Executing Super
Name: Gopi
Designation: Cook
City = Delhi

# 02 C++ 编程

## 学习目标

- 了解 C++ 相对于 C 的优势
- 探索 C++ 中的数据类型、运算符、运算符重载和函数
- 详细学习 C++ 中的构造函数和析构函数
- 了解 C++ 中的继承及其形式
- 学习输入/输出（I/O）标志和格式化操作
- 处理文本文件

今天，大多数日常任务，例如预订和记录或数据维护，都是使用在计算机上执行的应用程序来完成的。这些应用程序使用各种编程语言开发，例如 C、C++ 和 Java。在 20 世纪 70 年代末和 80 年代初，C 语言主导了编程世界。C 语言是一种面向过程的编程语言，基于过程来执行各种任务。C 编程语言的主要缺点在于，C 程序的全局数据由程序的所有函数共享。一个函数可能会对数据产生不希望或不恰当的更改，而这些数据可能被另一个函数使用，从而导致不可预测的结果。由于 C 编程语言的缺陷，出现了一种称为面向对象编程（OOP）的另一种编程方法，它将数据和函数封装在一个称为类的单元中。类所表示的数据被防止未经授权的访问，从而实现数据安全。在本章中，您将探索 C++ 的概念，C++ 是一种面向对象的编程语言。

本章讨论了表示变量中存储的值类型的数据类型概念。您还将探索 C++ 支持的数据类型。您还将详细了解运算符的概念，运算符对变量执行诸如加法和减法之类的操作，以及运算符重载。您还将详细了解函数的概念，函数将执行特定任务（例如加法和减法）所需的代码绑定在一起。还详细讨论了 C++ 支持的标准库函数和用户定义函数。然后，您将探索 C++ 中构造函数和析构函数的概念。您还将了解扩展现有类功能的现象，这称为继承。本章还探讨了 C++ 支持的继承形式。本章解释了获取输入和显示输出的过程。此外，除了 I/O 操作，您还将了解 I/O 标志，这些标志可帮助您生成格式化的输出信息。最后，您将在本章中了解 C++ 程序如何与文本文件交互或工作。

让我们在下一节中了解 C++ 相对于 C 的增强或改进。

## 2.1 了解 C++ 相对于 C 的增强

作为一种编程语言，C++ 相对于 C 有许多增强功能。其中一些增强功能包括将现实世界中的对象（例如汽车和人类）与类对象进行映射。在 C 编程语言中，无法将类对象映射到现实世界中的对象。类对象只不过是类的实例或运行时实现。C++ 允许程序员以更自然、更直观的方式查看编程任务。为了完全理解 C++ 相对于 C 的增强功能，让我们在以下小标题下分析 C 作为面向过程的编程语言和 C++ 作为 OOP 语言：

### C：面向过程的编程

C 语言是 20 世纪 70 年代最流行的编程语言，它在编程界引发了一场革命。在 C 语言出现之前，编程语言使用代码和助记符，但随着 C 语言的发展，编程是借助少数几条语句（例如 printf 和 scanf）来完成的。使用这些语句编写程序比使用代码和助记符编写程序要容易得多。这就是 C 语言流行的原因。

C 是一种面向过程的编程语言，在该语言中，程序被分为各个部分，称为过程和函数。这简单意味着，程序员不必创建一个大型程序，而是可以分别创建各种执行特定任务（例如加法和计算利息）的小过程。以下是面向过程语言的特征：

- 侧重于执行任务的算法
- 将程序分为小过程以执行各种任务
- 过程中共享全局数据
- 在各个过程之间传递参数，以允许过程相互通信
- 支持用户定义的数据类型

在 C 程序中，多个过程和函数共享全局数据，尽管它们也可以有局部数据。各个过程和函数共享全局数据会增加程序的复杂性。程序中的任何函数都可以轻松更改全局数据，这可能会影响共享相同数据的其他函数的功能。因此，共享全局数据是 C 语言的主要缺点。程序员可以通过记住哪个函数使用哪些数据来克服由于全局数据共享而引起的问题。但是，这是一项非常繁琐的任务。因此，为了永久克服此问题，面向对象编程的概念被引入编程世界。现在，让我们讨论 C++ 编程语言支持的 OOP 的特性和优势。

### C++：面向对象编程

OOP 用于创建更可靠、可重用的程序，将数据和代码绑定在一起并将其视为单个实体。支持 OOP 的 C++ 帮助程序员创建名为类的模块化程序，该类由可重用代码组成，可以轻松使用



在创建其他类时。C++中重用代码的功能有助于快速且以更低成本创建软件应用程序。在C++中，你遵循自底向上的方法，即大型程序是通过组合各种小型功能单元创建的。现在，让我们在以下小节中讨论由C++支持的OOP的特性和优势。

## OOP的特性

以下是OOP的一些重要特性：

- 封装：允许将类成员（变量和方法）绑定在一起，并保护它们免受其他类的访问。在C++中，封装是通过使用名为类的构造来实现的。类的实例称为对象，用于调用类的各种函数。

- 数据抽象：允许隐藏用户执行特定功能不需要的数据。在C++中，使用类来实现数据抽象，这是OOP最强大的特性之一。

- 继承：允许在另一个类中获取一个类的属性。继承用于实现代码重用，即在一个程序中编写的代码可以在另一个程序中使用而无需重写代码。在C++中，继承是通过使用类来实现的。为了实现继承，一个类（称为子类）使用另一个类（称为超类）中编写的代码并创建类层次结构。在C++中，继承可以以多种形式使用，例如单继承和多继承。在单继承中，子类只能继承一个超类。而在多继承中，子类可以继承多个超类并使用这些超类中编写的代码。C++同时支持单继承和多继承。

- 多态：允许使用同名的多个函数。在C++中，多态是通过使用函数重载、运算符重载和动态绑定（虚函数）来实现的。

- 消息传递：允许C++程序中各种对象之间的通信。在对象通信期间，消息在函数中传递，该过程称为消息传递。

## OOP的优势

以下是OOP的优势：

- 提供模块化编程方法，有助于降低程序的复杂性

- 通过使用封装和抽象来构建安全的程序

- 允许你使用已创建的类，从而节省程序员的时间

- 从现有类创建新对象，因此将小型应用程序升级为大型应用程序变得容易

让我们在下一节中探讨C++编程语言支持的数据类型和变量。

## 2.2 探索 C++ 中的数据类型和变量

数据类型是编程语言中非常重要的一部分，因为没有它们甚至无法声明变量。数据类型一词用于指定变量在声明时将存储的值的类型。让我们在后续小节中了解C++中的数据类型和变量。

- 数据类型

数据类型指定变量将保存或存储的值的类型。与变量名一起使用的数据类型还指定变量将利用多少内存来存储数据。例如，C++中的long数据类型的大小为4字节，即long类型的变量可以利用4字节的内存。表1描述了C++编程语言中可用的简单数据类型：

| 类型 | 描述 |
| :--- | :--- |
| Bool | 保存真（非零）或假（零）值 |
| Char | 包含字符，例如a和b |
| signed char | 表示带有数字符号的char类型，例如+和- |
| unsigned char | 表示没有数字符号的char类型 |
| short | 表示大于或等于char类型且小于或等于int类型的整数 |
| short int | 与short类型相同，但仅表示整数值 |
| signed short | 与short类型相同，但范围不同，为-32768到32767 |
| unsigned short | 与short类型相同，但范围不同，为0到65535 |
| int | 表示基本整数类型 |
| signed int | 与int类型相同，但范围不同，为-2147483648到2147483647 |
| unsigned int | 与int类型相同，但范围不同，为0到4294967295 |
| long | 表示长整型 |
| signed long | 与long类型相同，但范围不同，为-2147483648到2147483647 |
| unsigned long | 与long类型相同，但范围不同，为0到4294967295 |
| float | 表示浮点数 |
| double | 表示双精度浮点数；它通常比float类型具有更高的精度 |
| long double | 表示比double类型精度更高的浮点数 |
| void | 表示void类型 |

C++中的数据类型可以分为以下三大类：

- 内置数据类型
- 用户定义数据类型
- 派生数据类型

让我们在下一小节中详细讨论这些数据类型类别。

## 内置数据类型

C++编译器支持所有内置数据类型，这些类型也称为基本或基础数据类型。char、int和double内置数据类型可能有多种修饰符，例如signed、unsigned、long和short应用于它们。C++中的内置数据类型如下：

- 整数类型
- 字符类型
- 浮点类型
- 布尔类型
- 空类型

让我们在下一小节中讨论内置数据类型。

## 整数类型

C++提供三种整数类型：short、int和长。它还支持有符号整数和无符号整数。有符号整数具有负值和正值，而无符号整数仅具有正值。在所有整数类型中，short是最小的整数类型，long是最大的整数类型。表2解释了int、long和short数据类型的宽度和范围：

| 数据类型 | 表示 | 宽度（字节） | 范围 |
| :--- | :--- | :--- | :--- |
| short | 短整型 | 2 | 有符号：-32768到32767<br>无符号：0到65535 |
| int | 整型 | 2（16位编译器） | 有符号：-32768到32767<br>无符号：0到65535 |
| | | 4（32位编译器） | 有符号：-2147483648到2147483647<br>无符号：0到4294967295 |
| long | 长整型 | 4 | 有符号：-2147483648到2147483647<br>无符号：0到4294967295 |

以下代码片段显示int类型变量的声明：

```
//declaring int type variables
int x;
int sum;
int age;
```

在前面的代码片段中，声明了int类型的x、sum和age变量，它们将保存整数值。除了int数据类型外，你还可以声明短整型变量，它们占用更少的内存空间，从而加快程序执行速度。以下代码片段显示短整型变量的声明：

```
//declaring short int type variables
short int x;
short int sum;
short int age;
```

在前面的代码片段中，声明了短整型的x、sum和age变量。你还可以使用signed或unsigned关键字将short int类型变量声明为有符号或无符号，如以下代码片段所示：

```
unsigned short int x;
signed short int sum;
```

现在，在理解int和short int类型变量的声明后，让我们讨论long int类型变量的声明。long int类型变量占用的空间是int类型变量的两倍。以下代码片段显示long int类型变量的声明：

```
//declaring long int type variables
long int x;
long int sum;
long int age;
```

在前面的代码片段中，声明了long int类型的x、sum和age变量。你还可以使用signed或unsigned关键字将long int类型变量声明为有符号或无符号。

现在，让我们创建一个简单的C++程序来声明整数类型变量并显示它们的值。清单1显示了在IntegerEx.cpp文件中显示整数类型变量值的代码（你可以在光盘的code/chapter 2文件夹中找到IntegerEx.cpp文件）：

### 清单1：显示整数值

```
#include <iostream.h>
int main()
{
int num = 15;
cout << "The value of the num variable is." << num << endl;
num = num + 30;
cout << "The incremented value of the num variable is." << num << endl;
return 0;
}
```

输出：

The value of the num variable is: 15
The incremented value of the num variable is: 45

在清单1中，声明了整数类型的num变量并将其初始化为15。接下来，显示num变量的值，最后将num变量的值增加30。





现在，让我们探索字符数据类型。

## 字符类型

字符数据类型用于表示用单引号括起来的单个字符。该数据类型遵循 Unicode 字符集来表示处理器可以唯一标识的字符。Unicode 是一种标准字符集，支持各种国际语言中使用的所有字符。表 3 列出了所有 char 数据类型的范围：

| 数据类型 | 表示 | 宽度（字节） | 范围 |
| :--- | :--- | :--- | :--- |
| char | 字符 | 1 | 有符号：-128 到 127<br>无符号：0 到 255 |

以下代码片段显示字符类型变量的声明：

```
char ch = 'B';
```

在前面的代码片段中，ch 变量被声明并初始化为值 B。在初始化字符类型变量时，请记住必须将字符用单引号括起来。char 数据类型可以容纳一个字符，例如字母、数字或标点符号。这些字符以美国信息交换标准代码（ASCII）值的形式存储在计算机内存中。由于 B 的 ASCII 值为 66，因此 ch 变量中存储的值将是 66。

![](img/f9857ae7ef08568f471b41c07cb64954_50_0.png)

在讨论字符类型变量后，让我们创建一个简单的程序来显示分配给 char 类型变量 ch 的字符值。清单 2 显示字符类型变量的声明（您可以在 CD 的 code/chapter 2 文件夹中找到 CharEx.cpp 文件）：

## 清单 2：显示 char 类型变量的字符

```
#include <iostream.h>
int main()
{
    char str = 'h';
    cout << "The character stored in the str char type variable is:" <<str;
    return 0;
}
```

输出：

The character stored in the str char type variable is:h

在清单 2 中，str char 类型变量被声明并分配了 h 字符。在执行清单 2 中的代码时，将显示 h 值。

现在，让我们讨论浮点类型变量。

## 浮点类型

您已经知道，浮点数由 float 和 double 数据类型表示。这些数据类型用于表示带有小数值的数字。这些数据类型还可以带有指数，即 10 的任意次幂。例如，2e2 = 2 x 10 ^ 2，其中 e 表示 10，即指数。float 数据类型中的指数最大值可以为 10 ^ 38，而 double 数据类型中的指数值可以为 10 ^ 308。float 和 double 数据类型之间的区别在于，float 数据类型在小数点后最多可表示 7 位数字（单精度），而 double 数据类型可表示 15 位数字（双精度）。表 4 列出了 float 和 double 数据类型的特性：

| 数据类型 | 表示 | 宽度（字节） | 范围 |
|---|---|---|---|
| float | 单精度浮点数 | 4 | 3.4e +/- 38 |
| double | 双精度浮点数 | 8 | 1.7e +/- 308 |

以下代码片段显示浮点类型变量的声明：

```
float x=3.458f;
```

在前面的代码片段中，声明并初始化了 float 类型变量 x。同样，您可以声明 double 类型变量，如以下代码片段所示：

```
double x, y;
```

在前面的代码片段中，x 和 y 变量为 double 类型。

在讨论 float 和 double 数据类型后，让我们创建一个简单的程序来显示 float 类型变量的值。清单 3 显示 FloatEx.cpp 文件中 float 类型变量的声明（您可以在 CD 的 code/chapter2 文件夹中找到 FloatEx.cpp 文件）：

## 清单 3：显示 float 类型变量的值

```
#include <iostream.h>
int main()
{
 float num1 = 10.5;
 cout << "The value of the num1 float type variable is:" <<num1;
 return 0;
}
```

输出：

The value of the num1 float type variable is:10.5

在清单 3 中，num1 float 类型变量被声明并分配了值 10.5。

现在，让我们讨论布尔数据类型。

## 布尔数据类型

布尔类型变量是声明为布尔类型且具有 true 或 false 值的变量。您可以使用 bool 关键字声明布尔类型变量。true 或 false 值分别存储为整数 0 和 1。清单 4 显示如何声明布尔类型变量（您可以在 CD 的 code/chapter 2 文件夹中找到 BooleanEx.cpp 文件）：

## 清单 4：使用 bool 关键字

```
#include <iostream.h>
int main()
{
    bool a = true;
    cout << "The value of the a boolean type variable is: "<<a;
    return 0;
}
```

## 输出：

The value of the a boolean type variable is:1

> bool 数据类型是编译器特定的。因此，在编译清单 4 中给出的代码时，可能会出现编译器生成错误的情况。

在清单 4 中，声明了一个布尔类型变量并为其分配了 true 值。此外，还显示了该变量的布尔类型值。现在，让我们讨论 void 数据类型。

## void 数据类型

void 数据类型是不返回任何值的数据类型。例如，与函数一起使用的 void 数据类型指定该函数不返回任何值。它还用于函数中以表示空参数列表。以下代码片段显示 void 数据类型的用法：

```
void add(void);
```

在前面的代码片段中，add 函数有一个 void 参数，这意味着没有向其传递任何参数。

当 void 数据类型与指针一起使用时，该指针可以指向任何未使用 const 或 volatile 关键字声明的变量。可以通过将 void 指针强制转换为另一种类型来将其转换为另一种数据指针，以解引用 void 指针，如以下代码片段所示：

```
void *a;
int *x;
x=a; // not valid in c++, needs to cast
x=(int *)a;
```

在前面的代码片段中，通过将 void 指针 a 强制转换为 int 数据类型来对其进行解引用。

到目前为止，您已了解 C++ 中可用的基本或内置数据类型，但这并非 C++ 中使用的所有数据类型。除了使用基本数据类型外，您还可以使用用户定义的类型。让我们在下一小节中讨论用户定义的类型。

## 用户定义的类型

C++ 中的用户定义数据类型允许您创建自己的数据类型。某些 C++ 关键字（例如 struct 和 union）用于在 C++ 中创建用户定义的数据类型。您可以在 C++ 中创建以下用户定义的数据类型：

- 类
- 结构
- 联合
- 枚举

让我们在以下小节中学习这些用户定义的数据类型。

## 类

类是一种用户定义的数据类型，使 C++ 成为一种面向对象编程（OOP）语言。类由数据（变量）和代码（函数）组成，用于操作数据。数据和代码统称为类的成员。类的所有成员默认都是私有的，这意味着类的成员只能在同一类中访问，不能被任何其他类访问。您可以将类声明为 public，以允许其成员在类外部访问。Private 和 public 是访问说明符，用于指定变量、方法和类的作用域。

在 C++ 中创建类的基本格式与在 C 语言中创建结构的格式类似。换句话说，C++ 中的类是 C 中结构的演进。C 中的结构与 C++ 中的类之间的唯一区别在于，类不仅包含数据，还包含函数，而结构通常只包含数据成员。声明类的语法如下：

```
class class_name
{
// members of a class
};
```

在前面的语法中，
- class：用于创建类的关键字
- class_name：类的名称

类名可以是任何逻辑名称，应反映类中存储的信息。例如，名为 Invoice 的类应包含与发票相关的信息。类名 Invoice 现在成为一个新的数据类型标识符，可用于创建 Invoice 类的实例（对象）。

类的实例称为对象，它使用类名创建，并在 C++ 程序中具有其唯一标识。创建类对象的过程称为类实例化。创建对象时，会为对象分配一部分内存。创建类对象的语法如下：

```
class_name obj_name;
```

在前面的语法中，



- `class_name`: 指类名

- `obj_name`: 指你想要创建的对象的名称

你可以在单个语句中使用以下语法创建类的多个对象：

```
class_name obj_name1, obj_name2, obj_name3;
```

也可以通过在类定义后紧跟对象名称来创建对象：

```
class class_name
{
    // data and code
} obj_name, obj_name1;
```

这样，你已经学习了如何在 C++ 中创建对象。现在，让我们在下一小节中讨论结构体。

## 结构体

在 C++ 中，结构体是一种用户定义的数据类型，它允许你定义一个数据结构，有助于存储不同数据类型的变量。例如，假设你想存储一个人的姓名首字母以及年龄。为此，你可以使用 C++ 中的结构体创建自己的数据结构。这些数据结构用于创建新的数据类型以声明变量。

在以下代码片段中，创建了一个名为 person 的结构体：

```
struct person
{
    char first_name;
    int age;
};
```

在前面的代码片段中，person 结构体被定义为包含 char 和 int 类型的变量。现在，以下代码片段展示了如何将结构体用作数据类型来声明变量：

```
#include <iostream.h>
int main()
{
    struct person
    {
        char first_name;
        int age;
    };
    person ralph;
    .
    .
}
```

在前面的代码片段中，ralph 是一个数据类型为 person 的变量名。你可以使用点（.）表示法访问结构体的成员。清单 5 展示了使用（）表示法访问结构体成员的方法（你可以在光盘的 code/chapter 2 文件夹中找到 STRUCTEX.CPP 文件）：

## 清单 5：在结构体中存储和显示数据

```
#include <iostream.h>
int main()
{
    struct person
    {
        char first_name;
        int age;
    };
    person ralph;
    ralph.first_name = 'R';
    ralph.age = 39;
    cout << "The first character of person's name is " <<
    ralph.first_name << endl;
    cout << "The age of the person is " << ralph.age << endl;
    return 0;
}
```

输出：

人的姓名首字母是 R
人的年龄是 39

在清单 5 中，姓名首字母和年龄值被赋给 person 数据结构。然后，这些值被访问和显示。
使用这种结构，你可以创建自己的高级数据结构，并几乎像使用简单数据结构一样使用它们。
让我们在下一小节中讨论 Union 用户定义的数据类型。

## 联合体

联合体也是一种用户定义的数据类型，它帮助你创建一个新的数据结构，其中所有成员共享同一内存位置。其声明在语法上与结构体相似。以下代码片段展示了 union 关键字的用法：

```
union one_union
{
    double double_variable;
    double double_variable2;
};
```

在前面的代码片段中，声明了一个名为 one_union 的联合体，包含两个 double 变量 double_variable 和 double_variable2。以下代码片段展示了如何创建 one_union 类型的 union1 变量：

```
#include <iostream.h>
int main()
{
    union one_union
    {
        double double_variable;
        double double_variable2;
    };
    one_union union1;
    union1.double_variable = 3.14159;
    .
    .
    .
}
```

在前面的代码片段中，你创建了一个 one_union 类型的变量 union1，并将 union1 的 double_variable 初始化为值 3.14159。在 one_union 联合体中，声明了两个变量 double_variable 和 double_variable2。现在，当使用 union1 变量访问这些变量时，union1.double_variable 和 union1.double_variable2 都指向内存中的相同数据。清单 6 提供了在 UnionEx.cpp 文件中访问和显示 union1.double_variable 和 union1.double_variable2 变量值的代码（你可以在光盘的 code/chapter 2 文件夹中找到 UnionEx.cpp 文件）：

## 清单 6：使用联合体

```
#include <iostream.h>
int main()
{
    union one_union
    {
        double double_variable;
        double double_variable2;
    };
    one_union union1;
    union1.double_variable = 3.14159;
    cout << "union1.double_variable = " << union1.double_variable << endl;
    cout << "union1.double_variable2 = " << union1.double_variable2 << endl;
    return 0;
}
```

输出：
union1.double_variable = 3.14159
union1.double_variable2 = 3.14159

你可以在清单 6 的输出中看到，联合体的 double_variable 和 double_variable2 都指向内存中的相同数据。由于联合体的成员指向内存中的同一位置，修改一个联合体成员的值也会影响其他成员。

让我们在下一小节中讨论枚举用户定义的数据类型。

## 枚举

枚举由一组命名的整数常量组成。它允许你为变量可以取的值命名。例如，假设你想处理一周中的天数（星期日、星期一、星期二，等等），但你不想使用整数（如 0、1、2）来引用它们，而是想给它们真正的名称。你可以借助枚举来实现这一点。以下代码片段声明了一个包含一组符号名称的 enum day：

```
enum day
{
    Sunday,
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday
};
```

现在，当你创建 day 类型的变量时，你可以从你指定的可能值列表中为其赋值，如以下代码片段所示：

```
#include <iostream.h>
int main()
{
    enum day {
        Sunday,
        Monday,
        Tuesday,
        Wednesday,
        Thursday,
        Friday,
        Saturday
    };
    enum day today = Friday;
    .
    .
    .
}
```

在前面的代码片段中，day 类型的 today 变量（表示枚举）被声明和初始化。today 变量可以像其他变量一样使用，但需理解它存储的是枚举中的值，而不是例如 double 或浮点数。清单 7 帮助你在 EnumEx.cpp 文件中理解枚举数据类型的用法（你可以在光盘的 code/chapter 2 文件夹中找到 EnumEx.cpp 文件）：

## 清单 7：使用枚举

```
#include <iostream.h>
int main()
{
    enum day {
        Sunday,
        Monday,
        Tuesday,
        Wednesday,
        Thursday,
        Friday,
        Saturday
    };
    enum day today = Friday;
    if (today == Friday)
    {
        cout << "Today is Friday " << endl;
    }
    return 0;
}
```

输出：

今天是星期五

在清单 7 中，你使用 Friday 代替其数字，但在内部，C++ 为枚举中的成员使用数字。例如，Sunday 被赋予整数值 0，Monday 整数 1，等等。但是，你可以自己为枚举的成员指定数字，如以下代码片段所示：

```
enum day
{
    Sunday,
    Monday,
    Tuesday=5,
    Wednesday,
    Thursday,
    Friday,
    Saturday
};
```

在前面的代码片段中，你可以看到，除了枚举成员 Tuesday 外，没有为天数名称（枚举成员）赋值。赋给枚举成员 Tuesday 的值是 5。编译器按递增顺序开始为枚举成员赋值，Sunday 从 0 开始。赋给成员的值从 Tuesday 开始改变，这意味着编译器根据枚举 Tuesday 的值为 Tuesday 之后的枚举成员赋值。这就是编译器为 Sunday 分配 0，为 Monday 分配 1，为 Tuesday 分配 5，为 Wednesday 分配 6，为 Thursday 分配 7，为 Friday 分配 8，为 Saturday 分配 9 的原因。

让我们在接下来的小节中了解派生数据类型。

## 派生数据类型

从现有数据类型创建的数据类型称为派生数据类型。以下是 C++ 中可用的派生数据类型：

- 数组
- 指针

让我们在以下小节中讨论派生数据类型。

## 数组

数组是一组数据存储位置，每个位置都存储相同类型的数据。现在问题来了，为什么你需要这种复杂的结构来存储数据？可能存在一种情况，即你需要为大量数据项存储相似类型的值。只要原始数据类型用于存储单个数据，它们就没问题，但如果要存储的数据更复杂怎么办？例如，假设你想存储 50 名学生的姓名。你可以通过声明 50 个变量来实现这一点，每个变量存储一个姓名。然而，这不是正确的方法。想象一下，仅为了存储学生姓名就要编写 50 条语句。解决这个问题的方法在于使用数组。使用数组，你可以声明一个能够存储所有这些 50 个姓名的单个变量。使用数组的优势在于，它们通过用一两条语句替代多条语句来简化编程。在 C++ 中声明数组的语法如下：

```
datatype array_name[array_size];
```

在上述语法中，

- **数据类型**：指合法的 C++ 数据类型
- **数组名**：指用于标识数组的任何标识符
- **数组大小**：指一个整数值，表示数组可以存储的元素总数

声明数组的代码片段如下：

```
int item[10];
```

在前面的代码片段中，声明了 int 类型的 item 数组。该数组最多可以存储 10 个元素。让我们在下一节中了解指针用户定义类型。

## 指针

在 C++ 中，指针被定义为存储另一个变量内存地址的变量。指针与 C++ 中的其他变量类似，在使用前需要声明。指针的声明方式与其他变量相同。指针存储特定数据类型（如 int、char 和 float）的地址。声明指针的语法如下：

```
datatype *point_name;
```

在上述语法中，

- **数据类型**：指任何合法的 C++ 主要数据类型或用户定义的数据类型。
- **指针名**：指任何变量名。* 告诉编译器变量 point_name 是一个指针变量。

现在，你已经熟悉了 C++ 中可用的数据类型，让我们在下一小节中讨论使用这些数据类型声明的变量。

## 变量

变量是程序中用于存储或表示某种特定类型信息的标识符。换句话说，变量是一个值可能在程序中更改的常量。A



变量使用数据类型（如整型、浮点型或字符型）进行声明。在声明变量时，会指定变量的名称及其将持有的值的类型。为变量命名的规则如下：

- 它们可以由字母、数字或下划线组合而成
- 它们必须以字母作为首字符
- 它们不能包含逗号或空格
- 它们不能包含特殊符号，下划线除外

在程序中使用变量之前，必须先声明然后初始化它们。在本节中，你将了解变量相关的以下主题：

- 变量声明
- 变量初始化
- 引用变量
- 变量作用域

### 变量声明

在 C++ 中，变量可以在程序的任何位置声明，这与 C 语言不同（C 语言要求所有变量都必须在程序开头声明）。在 C++ 中声明变量的语法与 C 语言相同：

```
datatype var_name;
```

在上述语法中，

- datatype：指任何有效的 C++ 数据类型，例如 int、float 或 char
- var_name：指要声明的变量的名称

以下代码片段展示了变量的声明：

```
int x;
char c;
```

在上述代码片段中，x 变量被声明为整型，用于存储整数值。char 数据类型的 c 变量也被声明，用于存储字符类型数据。你可以通过逗号分隔，在同一行声明多个相同数据类型的变量，如以下代码片段所示：

```
int x, y, z;
```

用于声明变量的上述代码片段与以下代码片段中所示的完全相同：

```
int x;
int y;
int z;
```

在上述代码片段中，x、y 和 z 变量（int 类型）在单独的代码语句中声明。声明变量后，必须对其进行初始化才能在程序中访问它。让我们现在讨论如何在下一小节中初始化变量。

### 变量初始化

变量被初始化以存储其中的一些值。在 C++ 中初始化变量的语法如下：

```
var_name = value;
```

上述语法在 C 和 C++ 中都通用。在此语法中，var_name 变量被初始化为值 value。

以下代码片段展示了变量的初始化：

```
x = 10; // common in both C and C++
```

在上述代码片段中，x 变量通过使用上述语法被初始化为值 10。初始化并声明变量的语法如下：

```
datatype var_name = value;
```

以下代码片段展示了变量的有效初始化和声明：

```
int x=10; // common in both C and C++
```

在上述代码片段中，x 变量既被声明又被初始化为值 10。除了使用整数值初始化变量外，你还可以声明可以存储小数值的变量，如以下代码片段所示：

```
float num1, num2; //declaring float variables
num1 = 5.25; //initializing float variables
num2 = num1 * 3.24;
```

在上述代码片段中，实型变量 num1 和 num2 被声明并初始化为小数值。接下来，让我们在下一小节中讨论 C++ 中的引用变量。

### 引用变量

引用变量是为已存在的变量提供第二个名称（别名）的变量。起初这可能听起来不太吸引人，你可能会质疑为已存在的变量创建别名的必要性。引用变量可以帮助你按引用将值传递给函数。引用变量允许你访问和修改存储在原始变量中的内容。创建引用变量的语法如下：

```
datatype &ref_var = var_name;
```

在上述语法中，

- datatype：指变量将持有的数据类型
- &ref_var：指要声明的引用变量的名称
- var_name：指创建其引用变量的变量名

引用变量通过将 & 符号与引用变量的名称一起使用来创建。以下代码片段展示了引用变量的声明和初始化：

```
int x=10; // x is original variable
int &a = x; // a is alias of x
int y[10]; // y is original variable representing array
int &b=y[6]; // b is alias for the value stored at 6th index in array y.
```

引用变量中的 & 符号指向存储原始变量的内存地址；因此，原始变量及其别名都表示同一内存位置。

让我们在下一小节中了解变量的作用域。

### 变量作用域

变量的作用域取决于它们在程序中声明的位置。变量可以具有局部作用域或全局作用域。当变量在花括号（{ }）内的函数或块中声明时，被认为具有局部作用域。但是，当变量在函数外部声明时，它将成为全局变量。以下代码片段阐明了变量作用域的概念：

```
#include <iostream.h>
int x; // global variable
int main ()
{
    int y; // local variable
    .
    .
    .
}
```

在上述代码片段中，int x 是全局变量，而 int y 是局部变量。全局变量可以在程序的任何位置访问，而局部变量只能在声明它的函数或块中访问。

让我们在下一节中探讨 C++ 中运算符的概念。

## 2.3 探索 C++ 中的运算符

运算符是用于对各种变量中存储的值执行各种操作（例如加法、减法、乘法或除法）的符号。在关于 C++ 中运算符的讨论中，你将了解 C++ 中的运算符和运算符重载。让我们从

- C++ 中的运算符

C++ 中的运算符分为以下几类：

- 一元运算符
- 二元运算符
- 移位运算符
- 三元运算符
- 特殊运算符

让我们在以下小节中讨论运算符的类别。

### 一元运算符

作用于单个操作数的运算符称为一元运算符。一元运算符作用的操作数可以是常量或变量。表 5 讨论了 C++ 中的一元运算符：

| 运算符 | 名称 | 结合性 |
|---|---|---|
| - | 一元负号 | 无 |
| ++ | 自增 | 无 |
| -- | 自减 | 无 |
| ! | 一元非 | 无 |
| ~ | 按位取反 | 无 |

如果一元负号运算符用于减去两个变量的值，则该运算符被归类为二元运算符；但是，当 - 运算符用于减少单个变量的值时，则该运算符被归类为一元运算符。

++ 和 -- 运算符在 C 语言中引入，用于创建递增和递减值。++ 运算符将其操作数加一，-- 运算符将其操作数减一。例如，如果变量保存值 0，那么在执行 ++variable 后，变量将保存值 1。

++ 和 -- 运算符可以用作后缀运算符（用法：value++）或前缀运算符（用法：++value）。当用作后缀运算符时，它们在语句的其余部分之后执行；当用作前缀运算符时，运算符在语句的其余部分之前执行。

当任何变量作为前缀运算符受到 ++ 或 -- 运算符作用时，变量中存储的值将根据对变量使用的运算符先递增或递减。

![](img/f9857ae7ef08568f471b41c07cb64954_63_0.png)

当 ++ 和 -- 作为后缀运算符作用于变量并显示该变量时，变量的值在第一次显示时将保持不变。现在，如果你再次显示该变量，则将看到根据对变量使用的运算符递增或递减后的值。

! 运算符将 true 值更改为 false，将 false 更改为 true。~ 运算符反转变量中存储的值的位，即 1 变为 0，0 变为 1。清单 8 展示了 UnaryEx.cpp 文件中一元运算符的用法（你可以在光盘的 code/chapter 2 文件夹中找到 UnaryEx.cpp 文件）：

清单 8：使用一元运算符

```
#include <iostream.h>
#include <conio.h>
{
int x = 5, y;
```



```
y = - (X);
cout << "Value of X is "<< x << endl;
cout << "Value of Y is "<< y << endl;
cout << "Value of Y after applying Unary minus on x is "<< y << endl;
cout << endl;
cout << "Value of X after pre increment is "<< ++x << endl;
cout << "Value of X before decrement is "<< x << endl;
cout << "Value of X after pre decrement is "<< --x << endl;
cout << "Value of X before post increment is "<< x << endl;
cout << "Value of X after post increment is "<< x++ << endl;
cout << "Value of X before post decrement is "<< x << endl;
cout << "Value of X after post decrement is "<< x-- << endl;
cout << "Finally, the value of X is "<< x << endl;
}
```

Output:

Value of X is 5
Value of Y is 5
Value of Y after applying Unary minus on x is -5
Value of X after pre increment is 6
Value of X before pre decrement is 6
Value of X after pre decrement is 5
Value of X before post increment is 5
Value of X after post increment is 5
Value of X before post decrement is 6
Value of X after post decrement is 6
Finally the value of X is 5

在前面的输出中，你可以看到x的初始值为5，当++作为前置递增运算符应用于x时，它变为6。之后，运算符作为前置递减运算符应用于x，x的值变为5。然后，在将++运算符作为后置递增运算符应用后，显示x的值。你可以看到，尽管++运算符已经作为后置递增运算符应用，x中的值保持不变。这是因为你之前已经执行了后置递增，也就是说，x中的值将在第二次实例中增加，如输出中"Value of X before post decrement is 6"所示。当--运算符也用作后置递减运算符时，也会发生同样的情况。在讨论完一元运算符后，让我们现在详细讨论二元运算符。

## 二元运算符

二元运算符是与两个操作数一起工作的运算符。二元运算符的一些示例是 +、-、==、>、+=、|| 和 &。让我们考虑以下表达式：

```
x+=y;
50+=y;
x+=30;
```

在前面的表达式中，+、> 和 += 是已与 x 和 y 变量以及 50 和 30 常量值以不同组合使用的二元运算符。

二元运算符可以分为以下运算符类别：

- 算术运算符
- 赋值运算符
- 算术赋值运算符
- 关系运算符
- 逻辑运算符
- 位运算符

让我们详细研究这些二元运算符类别。

## 算术运算符

算术运算符用于执行基本操作，例如加法、减法、除法和乘法。表6解释了C++中提供的所有算术运算符：

| 运算符 | 功能 | 结合方向 |
| :--- | :--- | :--- |
| * | 乘法 | 从左到右 |
| / | 除法 | 从左到右 |
| % | 取模 | 从左到右 |
| + | 加法 | 从左到右 |
| - | 减法 | 从左到右 |

*运算符用于乘以两个值，/运算符用于除以值。%（取模）运算符计算余数，例如，10%3 = 1。+运算符添加两个或多个值，-运算符用于减去值。清单9显示了在ArithmeticEx.cpp文件中使用算术运算符（你可以在光盘的code/chapter 2文件夹中找到ArithmeticEx.cpp文件）。

## 清单9：使用算术运算符

```
#include <iostream.h>
int
main()
{
    int x = 10, y = 3, sum, sub, div, mod, mul;
    sum = x + y;
    sub = x - y;
    div = x / y;
    mod = x % y;
    mul = x * y;
    cout << "Addition of " << x << " and " << y << " is : " << sum <<
    endl;
    cout << "Subtraction of " << x << " and " << y << " is : " << sub <<
    endl;
    cout << "Division of " << x << " and " << y << " is : " << div <<
    endl;
    cout << "Modulus of " << x << " and " << y << " is : " << mod <<
    endl;
    cout << "Multiplication of " << x << " and " << y << " is : " << mul <<
    endl;
    return 0;
}
```

Output:

Addition of 10 and 3 is : 13
Subtraction of 10 and 3 is : 7
Division of 10 and 3 is : 3
Modulus of 10 and 3 is : 1
Multiplication of 10 and 3 is : 30

在清单9中，你声明了两个变量：x和y，并分别将它们初始化为10和3。你还对x和y执行了所有基本操作，并将结果存储在变量sum、sub、mod、mul和div中。让我们在下一小节中了解赋值运算符。

## 赋值运算符

赋值运算符是一个基本运算符，表示为=。你使用=运算符将文字值或另一个变量中的值赋给变量。清单10显示了在AssignmentEx.cpp文件中使用=运算符（你可以在光盘的code/chapter 2文件夹中找到AssignmentEx.cpp文件）：

- 清单10：使用赋值运算符

```
#include <iostream.h>
#include <conio.h>
int main()
{
    int value = 12;
    cout << "The value = " << value << endl;
    return 0;
}
```

Output:

The value = 12

在C++中，你可以在同一语句中执行多个赋值（这之所以有效是因为赋值运算符本身返回所赋的值）。清单11显示了在MultiAssEx.cpp文件中实现多个赋值的概念（你可以在光盘的code/chapter 2文件夹中找到MultiAssEx.cpp文件）：

- 清单11：执行多个赋值

```
#include <iostream.h>
int main()
{
    int value1, value2, value3;
    value1 = value2 = value3 = 12;
    cout << "First value = " << value1 << endl;
    cout << "Second value = " << value2 << endl;
    cout << "Third value = " << value3 << endl;
    return 0;
}
```

Output:

First value = 12
Second value = 12
Third value = 12

让我们在下一小节中了解算术赋值运算符。

## 算术赋值运算符

算术运算符也可以与赋值运算符组合。算术运算符和赋值运算符的这种组合称为算术赋值运算符。例如，+=是加法赋值运算符，这意味着value += 2是value = value + 2的简写。表7解释了C++中可用的算术赋值运算符：

| 运算符 | 含义 | 结合方向 |
|---|---|---|
| %= | 取模赋值 | 从右到左 |
| &= | 按位与赋值 | 从右到左 |
| *= | 乘法赋值 | 从右到左 |
| /= | 除法赋值 | 从右到左 |
| ^= | 按位异或赋值 | 从右到左 |
| |= | 按位或赋值 | 从右到左 |
| += | 加法赋值 | 从右到左 |
| -= | 减法赋值 | 从右到左 |
| <= | 小于等于赋值 | 从左到右 |
| >= | 大于等于赋值 | 从左到右 |
| <<= | 左移赋值 | 从右到左 |
| >>= | 右移赋值 | 从右到左 |

让我们学习如何在C++中使用算术赋值运算符。清单12显示了在ArithAssExp.cpp文件中使用算术赋值运算符（你可以在光盘的code/chapter 2文件夹中找到ArithAssExp.cpp文件）：

## 清单12：使用算术赋值运算符

```
#include <iostream.h>

int main()
{
    int x=10, y=8, z=9;

    x *= 2;
    y +=2;
    z -=2;

    cout << "x * 2 = " << x << endl;
    cout << "y + 2 = " << y << endl;
    cout << "z - 2 = " << z << endl;

    return 0;
}
```

## 输出：

```
x * 2 = 20
y + 2 = 10
z - 2 = 7
```

在清单12中，已使用*、+=和-=算术赋值运算符。程序中声明了x、y和z变量，并分别将它们初始化为10、8和9。然后，将*=算术赋值运算符与x变量一起用于将x的值乘以2。同样，将+=和-=算术赋值运算符与y和z变量一起用于向变量添加和减去2。

让我们在下一小节中了解关系运算符。

## 关系运算符

关系运算符用于创建计算结果为真或假的表达式，你可以在条件语句（如if语句）或循环语句的测试表达式中使用这些表达式。表8解释了C++中存在的关系运算符：

| 运算符 | 含义 | 结合方向 |
| :--- | :--- | :--- |
| > | 大于 | 从左到右 |
| < | 小于 | 从左到右 |
| >= | 大于等于 | 从左到右 |
| <= | 小于等于 | 从左到右 |
| == | 相等 | 从左到右 |
| != | 不相等 | 从左到右 |

清单13显示了RelationalEx.cpp文件，该文件使用关系运算符和if-else语句来检查变量中存储的值是否大于0（你可以在光盘的code/chapter 2文件夹中找到RelationalEx.cpp文件）：

## 清单13：使用<关系运算符

```
#include <iostream.h>

int main()
{
    int budget = 1;
    if (budget < 0)
    {
        cout << "budget is less than 0" << endl;
    }
    else
    {
        cout << "budget is greater than 0" << endl;
    }
    return 0;
}
```





输出：

```
budget is greater than 0
```

在清单 13 中，你声明了一个名为 `budget` 的变量，并将其初始化为整数值 1。然后，你放置一个条件 `if` 语句来检查 `budget` 变量的值是否小于 0，并相应地显示信息。

> 大多数时候，初学者程序员会混用赋值运算符 = 和关系运算符 ==。这可能导致逻辑错误并影响程序的整体输出。因此，在比较两个值时，请记住必须使用 ==（关系）运算符，而不是 =（赋值）运算符。例如，表达式 budget == 0 为真，前提是 budget 变量中的值为 0。另一方面，表达式 budget = 0 将值 0 赋给 budget，该表达式的结果是 0，即为假。因此，在 C++ 程序中使用 = 运算符时需要小心。

让我们在下一节中了解逻辑运算符。

## 逻辑运算符

C++ 的逻辑运算符用于组合逻辑表达式。逻辑表达式中通常使用的两个逻辑运算符如下：

- The &&（逻辑与）运算符：当两个操作数或逻辑表达式均为真时返回 true，否则返回 false
- The ||（逻辑或）运算符：当两个操作数均为假时返回 false，否则返回 true

这些运算符以与其名称相符的方式将逻辑表达式连接在一起，无论是当你希望两个逻辑子句都为真，还是仅要求其中一个子句为真时均适用。这些运算符与操作数一起工作，如表 9 所示：

| X | Y | X || Y（或） | X && Y（与） |
|---|---|---|---|
| 假 | 假 | 假 | 假 |
| 真 | 假 | 真 | 假 |
| 假 | 真 | 真 | 假 |
| 真 | 真 | 真 | 真 |

现在，让我们使用 && 运算符来澄清你的概念。清单 14 展示了在 AndOperatorEx.cpp 文件中使用 &&（与）运算符（你可以在光盘的 code/chapter 2 文件夹中找到 AndOperatorEx.cpp 文件）：

### 清单 14：使用 && 运算符

```
#include <iostream.h>

int main()
{
    int temperature = 70;
    if (temperature >90 && temperature > 60)
    {
        cout << "Yes! It is a good time for picnic " << endl;
    }
    return 0;
}
```

输出：

是的！现在是野餐的好时机

在清单 14 中，你在 if 表达式中使用了 && 运算符，以检查 temperature 变量中的值是否小于 90 且大于 60。

现在，让我们了解 || 运算符的用法。清单 15 展示了在 OROperatorEx.cpp 文件中使用 ||（或）运算符（你可以在光盘的 code/chapter 2 文件夹中找到 OROperatorEx.cpp 文件）：

### 清单 15：使用 || 运算符

```
#include <iostream.h>
int main()
{
int temperature = 50;
if (temperature >90 || temperature < 60)
{
cout << " Bad weather, no picnic today" <<endl;
}
else
{
cout << "Yes! It is a good time for picnic" << endl;
}
return 0;
}
```

输出：

天气不好，今天不野餐

在清单 15 中，为了使 if 语句中的表达式求值为 true，temperature 变量的值应大于 90 或小于 60。前面的输出显示，temperature 变量中赋的值小于 60，这使得 if 语句中编写的表达式为 true。

&& 和 || 运算符也称为短路运算符，这意味着如果它们通过求值左操作数就能确定所需的所有信息，则不会求值右操作数。这在同时测试一个值是否为 0 及其倒数的情况下非常有用；如果该值确实为 0，则表达式的第二部分（其中计算其倒数）不会执行；因此，程序中不会出现除以零的溢出错误。

清单 16 展示了在 ShortEx.cpp 文件中使用短路运算符 &&（你可以在光盘的 code/chapter 2 文件夹中找到 ShortEx.cpp 文件）：

### 清单 16：使用短路运算符

```
#include <iostream.h>
int main()
{
    double value = 0;
    if (value != 0 && 1/value < 1000)
    {
        cout << "The value is not too small."<< endl;
    }
    else
    {
        cout << " The value is too small." << endl;
    }
    return 0;
}
```

输出：

该值太小。

在清单 16 中，为了使 if 语句中的表达式求值为 true，value 变量的值不应等于 0，并且用 1 除以该值时余数应小于 1000。前面的输出显示，value 变量中赋的值为 0，这使得 if 语句中编写的表达式为 false。因此，else 块中编写的语句作为输出显示。

了解逻辑运算符后，现在让我们在下一小节中讨论位运算符。

## 位运算符

允许你操作值的单个位的运算符称为位运算符。表 10 解释了 C++ 支持的位运算符：

| 运算符 | 含义 | 结合性 |
| :--- | :--- | :--- |
| & | 按位与 | 从左到右 |
| \| | 按位或 | 从左到右 |
| ^ | 按位异或 | 从左到右 |

& 运算符比较两个操作数的对应位，如果两个对应位都为 1，则结果为 1，否则结果为 0。对于 | 运算符，如果任何一个对应位为 1，则结果为 1，否则为 0。^ 运算符比较对应位，当一位为 0 而另一位为 1 时返回 1，否则结果为 0。

清单 17 展示了在 BitwiseAndEx.cpp 文件中使用 &（按位与）运算符（你可以在光盘的 code/chapter 2 文件夹中找到 BitwiseAndEx.cpp 文件）：

### 清单 17：使用按位与运算符

```
#include <iostream.h>
int main()
{
int x, y, z;
x = 15;
y = 27;
z = x & y;
cout<<"The value of operand 1 is: "<<x<<endl;
cout<<"The value of operand 2 is: "<<y<<endl;
cout<<"The value of operand 1 and operand 2 is: "<<z<<endl;
return 0;
}
```

输出：

操作数 1 的值为：15
操作数 2 的值为：27
操作数 1 和操作数 2 的值为：11

在清单 17 中，首先声明了 int 类型的 x、y 和 z 变量。接着，x 和 y 变量分别被赋值为 15 和 27。最后，对 x 和 y 变量使用按位与运算符，并将结果赋给 z 变量。

现在，让我们讨论按位或运算符的用法。清单 18 展示了如何在 BitwiseOrEx.cpp 文件中使用按位或（|）运算符（你可以在光盘的 code/chapter 2 文件夹中找到 BitwiseOrEx.cpp 文件）：

### 清单 18：使用按位或运算符

```
#include <iostream.h>
int main()
{
int x, y, z;
x = 15;
y = 27;
z = x | y;
cout<<"The value of operand 1 is: "<<x<<endl;
cout<<"The value of operand 2 is: "<<y<<endl;
cout<<"The value of operand 1 or operand 2 is: "<<z<<endl;
return 0;
}
```

输出：

操作数 1 的值为：15
操作数 2 的值为：27
操作数 1 或操作数 2 的值为：31

在清单 18 中，首先声明了 int 类型的 x、y 和 z 变量。接着，x 和 y 变量分别被赋值为 15 和 27。最后，对 x 和 y 变量使用按位或运算符，并将结果赋给 z 变量。表 11 描绘了位运算符的功能：

| X | Y | X 或 Y | X 与 Y | X 异或 Y |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 0 |

现在，让我们在下一小节中学习另一类也在位级别工作（如同位运算符一样）的运算符。

## 移位运算符

移位运算符用于将操作数的位模式向左或向右移动，其中操作数是整型值。C++ 支持右移（>>）和左移（<<）运算符。使用移位运算符的语法如下：

```
operand >> value // syntax for right shift
operand << value // syntax for left shift
```

在上述语法中，Operand 是指要移位的数字，value 是指操作数的位将被移位的数量。如果对操作数执行左移操作，则其二进制表示的左侧位将被移除，并从右侧添加相应的 0。

例如，如果你有一个数字 n，其二进制表示为 0000 0000 0000 1010，并且你需要对该操作数执行 5 位左移，那么 n 的结果二进制表示将为 0000 0000 0000 1010 0000。将变量向左移动一位的效果相当于将值乘以 2。如果 n 的初始值为 5，则将其移动 5 位将产生 5*32=160。

你已经对 n 执行了左移；也可以对 n 执行右移。在右移的情况下，将变量向右移动一位的效果相当于将值除以 2。例如，16 >> 2 将数字 16 向右移动两个二进制位，这与将其除以 4 相同，因此 16 >> 2 的结果是 4。清单 19 展示了在 RightShiftEx.cpp 文件中使用 >>（右移）运算符（你可以在光盘的 code/chapter 2 文件夹中找到 RightShiftEx.cpp 文件）：

### 清单 19：使用右移运算符

```
#include <iostream.h>
int main()
{
   int x;
   x = 15;
   cout<<"The value of x is: "<<x<<endl;
   cout<<"The value of right shifted 2 times x variable is: "<<x<<endl;
   return 0;
}
```





x 的值为：15
右移 2 次后 x 变量的值为：3

在清单 19 中，首先声明并初始化一个 x 变量为 15。然后，使用右移运算符将 x 变量的值右移两次，并在屏幕上显示 x 变量的值。

与右移运算符类似，你也可以使用左移运算符将操作数的位模式向左移动。清单 20 显示了在 LeftShiftEx.cpp 文件中使用左移运算符（你可以在 CD 的 code/chapter 2 文件夹中找到 LeftShiftEx.cpp 文件）：

## 清单 20：使用左移运算符

```
#include <iostream.h>
int main()
{
int x;
x = 15;
cout<<"The value of x is: "<<x<<endl;
x = x << 2;
cout<<"The value of left shifted 2 times x variable is: "<<x<<endl;
return 0;
}
```

输出：
x 的值为：15
左移 2 次后 x 变量的值为：60

在清单 20 中，首先声明并初始化一个 x 变量为 15。然后，使用左移运算符将 x 变量的值左移两次，并在屏幕上显示 x 变量的值。

![](img/f9857ae7ef08568f471b41c07cb64954_74_0.png)

讨论完左移和右移运算符后，让我们在下一小节中探讨三元运算符。

## 三元运算符

三元运算符是那些可作为 if-else 语句替代方案的 C++ 运算符。它们之所以被称为三元运算符，是因为它们作用于三个操作数。三元运算符表示为 ? :，其工作方式遵循以下语法：

```
result = condition ? value1 : value2
```

根据上述语法，如果条件求值为 true，则 result 变量的值将为 value1，否则结果值将为 value2。上述语法的工作方式与以下 if-else 语句类似：

```
if (condition)
{
result = value1;
}
else
{
result = value2;
}
```

让我们使用三元运算符来了解其功能。清单 21 显示了在 TernaryEx.cpp 文件中使用三元运算符（你可以在 CD 的 code/chapter 2 文件夹中找到 TernaryEx.cpp 文件）：

## 清单 21：使用三元运算符

```
#include <iostream.h>
int main()
{
int x = 12, y=10, result;
result = x > y? x : y;
cout << "Two integers are " << x << " and " << y << endl;
cout << "The larger of the two integers is " << result << endl;
return 0;
}
```

输出：
两个整数分别是 12 和 10
两个整数中较大的是 12

在清单 21 中，你有 2 个变量 x 和 y，它们分别初始化为 12 和 10。接下来，你应用了三元运算符来检查哪个变量更大。讨论完三元运算符后，现在让我们探讨 C++ 中的特殊运算符。

## 特殊运算符

特殊运算符用于执行诸如计算变量大小和访问全局变量等操作。在 C++ 中，可用的特殊运算符如下：

- sizeof 运算符
- 逗号运算符
- 作用域解析运算符
- 解引用运算符
- 内存管理运算符

让我们详细讨论 C++ 中的特殊运算符。

## sizeof 运算符

sizeof 运算符确定内存中对象或原始数据类型（如 int、char、short）所使用的字节数。操作数可以是变量、常量或数据类型限定符。sizeof 运算符通常用于在程序员未知数组和结构体大小时确定其长度。它还用于在程序执行期间动态为变量分配内存空间。清单 22 显示了 `sizeof.cpp` 文件，该文件确定整数变量和原始类型的大小（你可以在 CD 的 code/chapter 2 文件夹中找到 `sizeof.cpp` 文件）：

## 清单 22：使用 sizeof 运算符

```
#include <iostream.h>

int main()
{
    int integer=4;
    cout << "The variable named integer is " << sizeof (integer) << " bytes long" << endl;
    cout << "The char type is " << sizeof (char) << " byte long" << endl;
    cout << "The short type is " << sizeof (short) << " bytes long" << endl;
    cout << "The int type is " << sizeof (int) << " bytes long" << endl;
    cout << "The long type is " << sizeof (long) << " bytes long" << endl;
    return 0;
}
```

输出：

名为 integer 的变量长度为 2 字节
char 类型长度为 1 字节
short 类型长度为 2 字节
int 类型长度为 2 字节
long 类型长度为 4 字节

在清单 22 中，你使用了 sizeof 运算符来查找数据类型的字节大小。在此程序中，你声明了一个名为 integer 的变量并将其初始化为 4。该程序借助 `sizeof` 运算符显示各种数据类型的大小。

理解 sizeof 运算符后，现在让我们详细讨论逗号运算符。

## 逗号运算符

在 C++ 中，逗号也被称为运算符，它有效地用于将 C++ 程序中的多个语句聚合为单个语句来执行。以下代码片段展示了逗号运算符的用法：

```
int1 = 10, int2 = 20;
```

在上述代码片段中，由逗号分隔的表达式从左到右执行；int1 在左侧，值为 10，int2 在右侧，值为 20。逗号运算符及其操作数必须用括号括起来。清单 23 提供了在 CommaEx.cpp 文件中理解逗号运算符用法的代码（你可以在 CD 的 code/chapter 2 文件夹中找到 CommaEx.cpp 文件）：

## 清单 23：使用逗号运算符

```
#include <iostream.h>
int main()
{
    int a=10, b=20;
    int x;
    x =(a, b, a+b);
    cout << x << endl;
    return 0;
}
```

输出：

30

在清单 23 中，逗号运算符的操作数用括号括起来。在括号中，操作数 a 和 b 分别表示值 10 和 20。将这两个操作数相加，并将值赋给变量 x。

让我们在下一小节中了解作用域解析运算符。

## 作用域解析运算符

作用域解析运算符允许你在 C++ 程序中访问全局变量，前提是程序中包含同名的局部变量和全局变量。作用域解析运算符向编译器指示，你想要访问全局变量，而不是同名的局部变量。表示作用域解析运算符的符号是 ::。如果不将 :: 与同名局部变量的全局变量一起使用，编译器将优先选择局部变量。清单 24 显示了在 ScopeEx.cpp 文件中在 C++ 程序中使用全局变量（你可以在 CD 的 code/chapter 2 文件夹中找到 ScopeEx.cpp 文件）：

## 清单 24：使用 :: 运算符

```
#include <iostream.h>
int x = 5; // global variable
int main ()
{
    int x = 6; // local variable
    cout << "Value of local variable x is " << x << endl;
    cout << "Value of global variable x is " << ::x << endl;
    return 0;
}
```

输出：

局部变量 x 的值为 6
全局变量 x 的值为 5

## 解引用运算符

在 C++ 中，你可以通过指针访问和操纵存储在内存位置中的数据。访问和操纵数据的过程称为解引用，用于解引用的运算符称为解引用运算符。表 12 解释了解引用运算符：

| 运算符 | 描述 |
| :--- | :--- |
| ::* | 解引用指向类成员的指针 |
| .* | 使用对象和指向该成员的指针访问类成员 |
| ->* | 使用另一个指针访问类成员，该指针反过来访问类对象以访问类成员 |

让我们在下一小节中探讨内存管理运算符。

## 内存管理运算符

内存管理是编程语言的重要组成部分。有时，你创建的用于存储 100 个元素的对象可能只存储 5 个元素，这意味着分配给其余元素的内存被浪费了。内存应动态分配，即在运行时分配，这有助于减少内存浪费，以便其他资源可以使用该内存。C++ 提供了 new 和 delete 运算符来动态管理内存。

new 运算符用于根据变量的数据类型在运行时为变量分配内存。这减少了不必要地分配给变量的内存浪费。如果变量没有足够的内存可用，该运算符返回 null。delete 运算符释放分配给变量的内存。清单 25 显示了在 NewDeleteEx.cpp 文件中使用 new 和 delete 运算符（你可以在 CD 的 code/chapter 2 文件夹中找到 NewDeleteEx.cpp 文件）：

## 清单 25：使用内存管理运算符

```
#include <iostream.h>
#include <stdlib.h>
int main()
{
    double *pi;
    pi = new double; // allocating memory
    if ( pi == NULL)
    {
        exit (1);
    }
    else
    {
        *pi = 3.14159;
        cout << "The value of pi is " << *pi << endl;
    }
    delete pi; // freeing the memory
    return 0;
}



圆周率 pi 的值为 3.14159

在清单 25 中，你首先声明一个 double 数据类型的指针变量，然后使用 new 运算符为该变量分配内存。接下来，if 语句检查 pi 变量是否为 null。如果是，则程序终止。否则，pi 变量将初始化为 3.14159 值并显示该值。最后，使用 delete 运算符释放分配给 pi 变量的内存。

在讨论了 C++ 中各种类型的运算符之后，让我们现在在下一小节中讨论运算符优先级。

## C++ 中的运算符优先级

运算符的优先级表示编译器执行运算符的顺序。清单 26 在 OperatorPreEx.cpp 文件中演示了运算符优先级的概念（你可以在光盘的 code/chapter 2 文件夹中找到 OperatorPreEx.cpp 文件）：

- 清单 26：显示运算符优先级

```
#include <iostream.h>
int main()
{
    double value;
    value= 12 + 24 / 6;
    cout << "The value= " << value << endl;
    return 0;
}
```

输出：
The value = 16

在清单 26 中，两个数字 12 和 24 相加，然后将和除以 6 以得到 36 / 6 = 6。然而，清单 26 的输出并不符合我们的预期。事实上，C++ 设置了非常明确的运算符优先级，这意味着如果它在语句中发现两个相同级别的运算符（即，未用括号或花括号括起来），它将首先执行优先级较高的运算符。在清单 26 中，/ 运算符的优先级高于 + 运算符，因此首先，24 除以 6；接下来，结果 4 加到 12，得到的值为 16。要获得所需的结果，你必须向编译器指示运算符求值的顺序。为此，你可以使用括号来分组你希望首先执行的操作。

清单 27 在 ParenthesesEx.cpp 文件中展示了使用括号以产生所需输出（你可以在光盘的 code/chapter 2 文件夹中找到 ParenthesesEx.cpp 文件）：

- 清单 27：使用括号

```
#include <iostream.h>
int main()
{
    double value;
    value = (12 + 24) / 6;
    cout << "The value = " << value << endl;
    return 0;
}
```

输出：
The value = 6

在清单 27 中，12 + 24 周围的括号确保先执行加法操作，然后再将它们的和除以 6。

表 13 从最高到最低分组解释了 C++ 运算符优先级（每组中的运算符具有相同的优先级）：

| 运算符 | 含义 |
| :--- | :--- |
| :: | 作用域解析 |
| . | 成员选择（对象） |
| -> | 成员选择（指针） |
| ++ | 后缀递增 |
| -- | 后缀递减 |
| [] | 数组下标 |
| () | 函数调用 |
| () | 转换 |
| typeid() | 类型名 |
| const_cast | 类型转换（转换） |
| dynamic_cast | 类型转换（转换） |
| reinterpret_cast | 类型转换（转换） |
| static_cast | 类型转换（转换） |
| sizeof | 对象大小 |
| sizeof | 类型大小 |
| ++ | 前缀递增 |
| -- | 前缀递减 |
| (type) | 类型转换（转换） |
| new | 分配对象 |
| new [] | 分配数组 |
| delete | 释放对象 |
| delete[] | 释放数组 |
| * | 解引用 |
| & | 取地址 |
| + | 一元正号 |
| - | 算术取反（一元） |
| ! | 逻辑非 |
| ~ | 按位取反 |
| .* | 应用指向类成员的指针（对象） |
| ->* | 解引用指向类成员的指针 |
| * | 乘法 |
| / | 除法 |
| % | 余数（模） |
| + | 加法 |
| - | 减法 |
| << | 左移 |
| >> | 右移 |
| < | 小于 |
| > | 大于 |
| <= | 小于等于 |
| >= | 大于等于 |
| == | 相等 |
| != | 不等 |
| & | 按位与 |
| ^ | 按位异或 |
| | | 按位或 |
| && | 逻辑与 |
| || | 逻辑或 |
| e1?e2:e3 | 三元运算符 |
| = | 赋值 |
| *= | 乘法赋值 |
| /= | 除法赋值 |
| %= | 取模赋值 |
| += | 加法赋值 |
| -= | 减法赋值 |
| <<= | 左移赋值 |
| >>= | 右移赋值 |
| &= | 按位与赋值 |
| |= | 按位或赋值 |
| ^= | 按位异或赋值 |
| throw | 抛出异常 |
| , | 逗号 |

在讨论了 C++ 中的运算符优先级之后，让我们现在关注运算符的结合性，这对于完全理解语句中运算符的求值非常重要。

## 运算符结合性

运算符在表达式中要么与表达式的左侧结合，要么与右侧结合；在 C++ 中，这称为结合性。当表达式中使用多个相同级别的运算符时，C++ 编译器将根据其结合性执行运算符。例如，乘法和除法运算符具有相同的优先级，从左到右结合，因此在表达式 12 / 6 * 4 中，C++ 编译器将首先应用左侧运算符，即 /。表 14 讨论了 C++ 语言中所有运算符的结合性：

| 运算符 | 含义 | 结合性 |
|---|---|---|
| :: | 作用域解析 | 无 |
| .* | 成员选择（对象） | 从左到右 |
| -> | 成员选择（指针） | 从左到右 |
| ++ | 后缀递增 | 无 |
| -- | 后缀递减 | 无 |
| [] | 数组下标 | 从左到右 |
| () | 函数调用 | 从左到右 |
| ( ) | 转换 | 无 |
| typeid() | 类型名 | 无 |
| const_cast | 类型转换（转换） | 无 |
| dynamic_cast | 类型转换（转换） | 无 |
| reinterpret_cast | 类型转换（转换） | 无 |
| static_cast | 类型转换（转换） | 无 |
| sizeof | 对象大小 | 无 |
| sizeof | 类型大小 | 无 |
| ++ | 前缀递增 | 无 |
| -- | 前缀递减 | 无 |
| (type) | 类型转换（转换） | 从右到左 |
| new | 分配对象 | 无 |
| new [] | 分配数组 | 无 |
| delete | 释放对象 | 无 |
| delete[] | 释放数组 | 无 |
| * | 解引用 | 无 |
| & | 取地址 | 无 |
| + | 一元正号 | 无 |
| - | 算术取反（一元） | 无 |
| ! | 逻辑非 | 无 |
| ~ | 按位取反 | 无 |
| .* | 应用指向类成员的指针（对象） | 从左到右 |
| ->* | 解引用指向类成员的指针 | 从左到右 |
| * | 乘法 | 从左到右 |
| / | 除法 | 从左到右 |
| % | 余数（模） | 从左到右 |
| + | 加法 | 从左到右 |
| - | 减法 | 从左到右 |
| << | 左移 | 从左到右 |
| >> | 右移 | 从左到右 |
| < | 小于 | 从左到右 |
| > | 大于 | 从左到右 |
| <= | 小于等于 | 从左到右 |
| >= | 大于等于 | 从左到右 |
| == | 相等 | 从左到右 |
| != | 不等 | 从左到右 |
| & | 按位与 | 从左到右 |
| ^ | 按位异或 | 从左到右 |
| | | 按位或 | 从左到右 |
| && | 逻辑与 | 从左到右 |
| || | 逻辑或 | 从左到右 |
| e1?e2:e3 | 三元运算符 | 从右到左 |
| = | 赋值 | 从右到左 |
| *= | 乘法赋值 | 从右到左 |
| /= | 除法赋值 | 从右到左 |
| %= | 取模赋值 | 从右到左 |
| += | 加法赋值 | 从右到左 |
| -= | 减法赋值 | 从右到左 |
| <<= | 左移赋值 | 从右到左 |
| >>= | 右移赋值 | 从右到左 |
| &= | 按位与赋值 | 从右到左 |
| |= | 按位或赋值 | 从右到左 |
| ^= | 按位异或赋值 | 从右到左 |
| throw | 抛出异常 | 无 |
| , | 逗号 | 从左到右 |

让我们举个例子来解释运算符结合性的概念。请考虑以下代码片段：

```
double value;
value = 6*2 / 6;
cout << "The value = " << value << endl;
```

执行前面代码片段中提供的代码后，产生的结果是 2，因为 C++ 编译器首先将 6 与 2 相乘，然后将结果除以 6，这是从左到右工作的。

在深入学习运算符的概念后，让我们在下一节中了解 C++ 中的运算符重载。

## 运算符重载

重载函数或构造函数的概念也可以应用于运算符。运算符重载是指在将运算符应用于用户定义的数据类型（如结构体和类）时，为普通运算符提供额外的含义或功能。当编译器发现操作数的数据类型是用户定义的数据类型时，它会自动识别重载运算符。如果操作数的数据类型是内置数据类型，则编译器执行正常操作。例如，请考虑以下代码片段：

```
z = x + y;
```

在前面的代码片段中，如果 x、y 和 z 是内置数据类型的实例，则加法（+）操作是有效的。然而，你可以使用类的对象来替代这些内置数据类型。这意味着与类的对象一起使用 + 运算符也是有效的。运算符重载是 C++ 最好的特性之一，因为它使你能够让标准运算符（如 +、-、>、<、++）与你自己的类的对象一起工作。

可以通过为运算符定义函数来重载运算符。运算符的函数是使用 `operator` 关键字声明的。重载运算符的语法如下：



return_type classname::operator operator_symbol(argument-list)
{
    // body of the operator function
}

在上述语法中，operator_symbol 是一个运算符，可以是任何有效的运算符，例如 +、-、*、/、++、--、<、>。运算符符号前必须加上 operator 关键字。

由 operator 关键字修饰的函数称为运算符函数。运算符函数重新定义特定运算符，使其在与类的对象一起使用时执行特定操作。以下代码片段展示了运算符函数的示例：

```
int operator+(int a, int b)
{
    return a+b;
}
```

在 C++ 中，运算符函数可以是成员函数，也可以是友元函数。类的成员函数所采用的参数数量与友元函数为重载一元运算符或二元运算符所采用的参数数量不同。图 1 展示了运算符函数及这些函数所采用的参数数量：

![](img/f9857ae7ef08568f471b41c07cb64954_85_0.png)

▲ 图 1：显示运算符函数及这些函数所采用的参数数量

您将在本章后续章节中学习友元函数。

两种类型的函数（成员函数和友元函数）中的参数数量不同，这是因为 this 指针的原因。用于调用成员函数的对象会被隐式传递（使用 this 指针），因此可供成员函数使用。然而，友元函数并非如此，因为它不是类声明的一部分。

表 15 描述了作为类的成员函数或友元函数重载一元运算符和二元运算符的语法：

| 语法 | 描述 |
| :--- | :--- |
| ClassName operator(); | 将一元运算符重载为类的成员函数 |
| ClassName operator+(ClassName); | 将一元运算符重载为类的友元函数 |
| friend ClassName operator(ClassName); | 将二元运算符重载为类的成员函数 |
| friend ClassName operator+(ClassName, ClassName); | 将二元运算符重载为类的友元函数 |

请注意，虽然运算符重载增强了运算符的功能，但它不会改变运算符的语法。重载运算符时必须遵循以下限制：

- 无法更改运算符的执行优先级
- 无法创建新运算符
- 无法更改操作数的数量

表 16 描述了无法重载的运算符：

| 运算符 | 描述 |
| :--- | :--- |
| . | 直接成员选择运算符 |
| .* | 类成员指针解引用运算符 |
| ?: | 条件运算符 |
| :: | 作用域解析运算符 |
| sizeof | sizeof 运算符 |

表 17 列出了不应重载的运算符，因为它们会破坏内置运算符的含义：

| 运算符 | 描述 |
| :--- | :--- |
| && | AND 逻辑运算符 |
| \|\| | OR 逻辑运算符 |
| , | 逗号运算符 |

执行运算符重载时必须遵循的一些重要要点如下：

- 只能重载现有运算符。
- 重载的运算符必须至少有一个操作数，且该操作数为用户定义类型。
- 不能更改运算符的含义。这意味着，您不能将加法运算符(++)重新定义为将一个值减去另一个值。
- 重载的运算符遵循原始运算符的语法规则，这些规则不可被覆盖。
- 不能使用友元函数重载某些运算符。表 18 列出了无法使用友元函数重载的运算符：

## 表 18：无法使用友元函数重载的运算符

| 运算符 | 描述 |
| :--- | :--- |
| = | 赋值运算符 |
| () | 函数调用运算符 |
| [] | 下标运算符 |
| -> | 类成员访问运算符 |

让我们重载二元 + 运算符，以澄清您对运算符重载的概念。清单 28 展示了在类中作为成员函数重载加法(+)运算符（您可以在 CD 中 code/chapter 2 文件夹的 AdditionOperatorOverload.cpp 文件中找到此示例）。

## 清单 28：作为成员函数重载加法运算符 (+)

```
#include<iostream.h>
class Distance
{
int i;
public:
Distance(int a=0)
{
i=a;
}
Distance operator+(Distance &o2)
{
int j=i+o2.i;
return Distance(j);
}
void display()
{
cout<<i<<endl;
}
};
void main()
{
Distance length1(20), length2(100), length3;
length3=length1+length2;
cout<<"The length in first object: ";
length1.display();
cout<<"The length in second object: ";
length2.display();
cout<<"The length in third object: ";
length3.display();
}
```

## 输出：

```
The length in first object: 20
The length in second object: 100
The length in third object: 120
```

运算符函数 Distance operator+(Distance &obj2) 接受一个类类型的引用参数。当编译器遇到以下代码片段时，将调用此函数：

```
length3 = length1+length2;
```

编译器将上述代码片段视为与以下代码片段相同：

```
length3 = length1.operator+(length2);
```

在上述代码片段中，length1 对象生成对运算符函数的调用，并将 length2 运算符传递给该函数。该函数按定义执行其操作，并将结果作为对象返回，该对象被赋值给 length3 对象。因此，重载二元运算符的运算符函数只接受一个参数。让我们探讨 C++ 中函数的概念。

## 2.4 探索 C++ 中的函数

函数是一组执行特定任务的语句。它是一个自包含的语句块，在执行时执行特定任务。当您需要在程序中多次执行一组语句时，会在 C++ 中使用函数。它还将一组语句与其余代码分开。在程序中使用函数可以灵活地将大型程序划分为可管理的模块。这反过来使程序更不容易出错。以下语法用于在程序中声明函数：

```
return_type function_Name(list of argument)
```

在上述语法中，return_type 是函数返回的数据类型，function_Name 是函数的名称。参数列表作为方法参数在括号内传递。函数的常见示例是 main() 函数，如以下代码片段所示：

```
// To display a welcome message.
int main()
{
cout<<"Hello from C++" << endl;
return 0;
}
```

在上述代码片段中，main() 函数名称后的空括号表示这是一个没有参数的函数，而 main() 函数前的 int 表示该函数返回整数值。在 C++ 程序中，main() 函数是必需的，因为 C++ 程序从此函数开始执行。除了 main() 函数外，您还可以在程序中创建自己的函数来执行特定任务。清单 29 展示了在 Func1.cpp 文件中除了 main() 函数之外使用函数的情况（您可以在 CD 中 code/chapter 2 文件夹中找到 Func1.cpp 文件）：

## 清单 29：创建函数：

```
#include<iostream.h>
#include<conio.h>
int sum(int x, int y)
{
   return x+y;
}
int main()
{
   int a=5;
   int b=6;
   int results=sum(a,b);
   cout<<"The sum of a and b = "<< result;
   return(0);
}
```

输出：

The sum of a and b= 11

在清单 29 中，创建了 sum() 函数并用于添加两个数字，尽管清单 29 中的程序也包含 main() 函数。sum() 函数接受两个整数值作为参数，将这些值相加，并将和返回给调用函数（即 main() 函数）。

在本节中，C++ 中函数的概念在以下广义标题下进行讨论：

- 讨论 C++ 函数的类型
- 声明函数原型
- 定义函数
- 调用函数
- 向函数传递参数
- 从函数返回值
- 描述返回 void 的函数
- 指定默认参数
- 描述按值调用和按引用调用
- 向函数传递数组
- 将函数参数作为 const 传递
- 向函数传递字符串
- 使用递归




- 创建内联函数
- 理解函数重载

让我们从讨论 C++ 中的函数类型开始。

## 讨论 C++ 函数的类型

C++ 编程语言编译器提供了一些内置函数，这些函数常用于编写 C++ 程序。另一方面，你也可以在 C++ 程序中创建自己的函数。C++ 编程语言中可用的两种函数类型如下：

- 标准库函数
- 用户定义函数

现在，让我们在以下小节中详细讨论这些函数。

### 标准库函数

在 C++ 编程语言中，常用函数被分组在一起，并随编译器提供。相关功能的函数被分组在一个标准库中，例如 cin 和 cout 函数，它们被分组在 iostream 库中。这些标准库中的函数称为标准库函数。一旦函数在标准库中分组，你就不需要再次声明和定义它们，而是可以直接在程序中使用它们。要使用它们，你需要在程序中包含该库的引用。你可以通过使用 #include 指令包含的头文件来添加库的引用。头文件指示 C++ 编译器将特定库包含在程序中。

C++ 自带许多标准库函数，例如 `strlen()` 和 `strcmp()`，用于执行字符串操作，例如查找字符串长度。让我们看看如何将参数传递给标准库函数（`strlen()`），该函数返回作为参数传递的字符串的长度。列表 30 显示了 Func2.cpp 文件，该文件使用 `strlen()` 函数来查找字符串的长度（你可以在 CD 的 code/chapter 2 文件夹中找到 Func2.cpp 文件）：

**列表 30：使用标准库函数**

```cpp
#include <iostream.h>
#include <string.h>
int main()
{
   char string1[] = "Hello";
   cout << "The length of string1 is " << strlen(string1) << " characters." << endl;
   return 0;
}
```

**输出：**

The length of string1 is 5 characters.

在列表 30 中，string1 字符串作为参数传递给 strlen() 函数，strlen() 函数返回 string1 字符串的长度。你可以注意到包含了 string.h 头文件，因为 strlen() 函数在其中定义，如果你不包含 string.h 头文件，程序将生成编译错误。

现在，在讨论完标准库函数后，让我们讨论用户定义函数。

### 用户定义函数

到目前为止，你了解了 C++ 提供的标准库函数，但这些函数不足以在程序中执行各种任务。要在 C++ 程序中执行自定义任务，你可以创建自己的函数。列表 31 显示了 Func3.cpp 文件，该文件包含一个用户定义的 area() 函数，用于查找矩形的面积（你可以在 CD 的 code/chapter 2 文件夹中找到 Func3.cpp 文件）：

**列表 31：创建用户定义函数**

```cpp
#include<iostream.h>
int area(int x, int y);
int main()
{
    int l,b;
    cout<<"Enter Length ";
    cin>>l;
    cout<<"Enter Breadth ";
    cin>>b;
    area(l,b);
    cout<<"Area of rectangle= "<<ar;
    return 0;
}
int area(int x, int y)
{
    return x*y;
}
```

**输出：**

Enter Length 5
Enter Breadth 4
Area of rectangle= 20

在列表 31 中，area() 函数被创建用于计算矩形的面积。在列表 31 中，area() 函数在声明时未定义。这种声明称为函数原型声明。可以在不同时定义函数的情况下声明函数。area() 函数接受两个整数参数，并将这些参数的乘积返回给调用函数。main() 函数使用用户输入的两个整数值调用 area() 函数，然后在屏幕上将乘积显示为矩形的面积。

让我们在以下部分讨论函数原型的概念。

### 声明函数原型

在 C++ 程序中，你需要在提供函数定义之前声明函数。声明函数签名称为声明函数原型。在 C++ 中，函数原型指定函数名、函数参数、参数类型和函数返回类型，但没有函数体。函数体在程序的其他位置定义。函数原型向编译器指示函数的结构，以便编译器了解调用和使用函数的先决条件。你可以在 main() 函数中调用函数之前声明函数原型。此外，你必须在声明函数原型的语句末尾加上终止符 (;)。例如，以下代码片段声明了 maximum() 函数的原型（签名）：

```
int maximum(int a, int b);
```

在前面的代码片段中，声明了 maximum() 函数的函数原型，该函数接受两个整数值作为参数，并在被调用或执行时返回一个整数值。

函数原型向编译器提供以下关于函数的信息：

- 函数返回的值的数据类型（如果返回值）。否则，通过 void 关键字指示函数不返回任何值。
- 函数接受的参数数量。
- 函数接受的所有函数参数的数据类型。

一旦声明了函数原型，你就需要定义声明的函数。现在，让我们在以下部分讨论如何定义函数。

### 定义函数

提供执行函数预期任务的语句块称为函数定义。函数由名称和一组操作数唯一定义，该操作数包含在调用函数时执行的代码。其操作数称为参数或自变量，在函数名后的括号内指定。在块中指定的函数执行的任务称为函数体。所有函数都会返回某个值，除非它被声明为 void 返回类型。void 返回类型声明函数在完成执行后不返回任何值。以下代码片段显示如何定义函数：

```
int maximum(int a, int b)
{
int temp=0;
if(a > b)
temp = a;
else
temp = b;
return temp;
}
```

在前面的代码片段中，你已定义 maximum() 函数，该函数接受两个整数值作为参数并返回一个整数值。return 关键字用于从函数返回值。

让我们在下一节学习如何调用函数。

### 调用函数

在 C++ 程序中声明和定义的函数可以在程序中的任何位置调用。在 C++ 中调用或呼叫函数是通过使用函数名和一对括号，并在括号内提供参数列表（如果有）后跟分号来实现的。如果函数返回某个值，则在调用函数时必须使用相同数据类型的变量来接收该值。如果需要显示返回的值，也可以使用 cout 对象。以下代码片段显示如何调用函数：

```
largest = maximum(i,j);
```

在前面的代码片段中，调用了 maximum(i, j) 方法，该方法在“定义函数”部分中定义。i 和 j 参数作为定义参数传递给 maximum() 函数。maximum(i, j) 还返回一个值，该值存储在整数变量 largest 中。列表 32 显示了 Func4.cpp 文件，该文件包括声明函数原型、定义函数，然后调用函数（你可以在 CD 的 code/chapter 2 文件夹中找到 Func4.cpp 文件）：

**列表 32：声明、定义和调用函数**

```cpp
#include <iostream.h>
int main()
{
int i, j, largest;
int maximum(int a, int b); // function prototype
cout<<"Enter the value of i: ";
cin>>i;
cout<<endl;
cout<<"Enter the value of j: ";
cin>>j;
cout<<endl;
largest = maximum(i,j); // calling a function
cout<<"The value that is greater between "<<i<<" and "<<j<<" is "<<largest<<endl;
return 0;
}
// defining a function
int maximum(int a, int b)
{
int temp=0;
if(a > b)
temp = a;
else
temp = b;
return temp;
}
```

**输出：**

Enter the value of i: 5
Enter the value of j: 10
The value that is greater between 5 and 10 is: 10

在列表 32 中，你已通过使用 int maximum(int a, int b); 语句在 main() 函数内定义了 maximum() 函数的原型。然后你从用户那里接受了两个数字，并使用这两个数字调用了 maximum() 函数。maximum() 函数返回的值存储在另一个整数变量 largest 中，由

使用 largest = maximum(i, j); 语句。最后，将显示 largest 变量的值。你还可以看到，maximum() 函数定义在 main() 函数之外。下一节将介绍向函数传递参数时遵循的规则。

## 向函数传递参数

在 C++ 中，函数的参数用于初始化函数定义中的参数。参数可以是变量、常量或表达式。向函数传递参数时，必须记住参数的数量和类型必须与函数定义中的参数相同。在调用函数时传递的参数称为实参，在定义函数时声明的参数称为形参。清单 33 显示了 Func5.cpp 文件，该文件涉及向用户定义的 sub() 函数传递参数（你可以在 CD 的 code/chapter 2 文件夹中找到 Func5.cpp 文件）：

- 清单 33：向函数传递参数

```
#include <iostream.h>
void sub(int num1, int num2) // Arguments num1 and num2 are formal arguments.
{
    int num3;
    int num3 = num1 - num2;
    cout<<"The subtraction of two numbers is : "<<num3;
}
int main()
{
    int value1, value2;
    cout<<"Enter value1 :";
    cin>>value1;
    cout<<"Enter value2 :";
    cin>>value2;
    sub(value1, value2);//value1 and value2 are actual arguments of sub()
    return 0;
}
```

### 输出：

```
Enter value1 :8
Enter value2 :5
The subtraction of two numbers is : 3
```

在清单 33 中，value1 和 value2 是调用 sub(value1, value2) 的实参，而 num1 和 num2 是定义 void sub(int num1, int num2) 函数的形参。两个整型变量 value1 和 value2 的值分别从用户处获取。然后，将 value1 和 value2 作为参数传递给 sub() 函数。sub() 函数将 value1 变量的值减去 value2 变量的值，并将结果显示给用户。下一节将介绍如何从函数返回值。

## 从函数返回值

从函数返回值意味着函数必须返回一个值。返回值可以是 int、float、char 或数组。这意味着当调用函数时，函数体被执行，执行完成后，函数返回一个值。从函数返回值的语法如下：

```
<return_type> <function-name>(argument)
{
return <variable_name> or value;
}
```

在上述语法中，return_type 是任何数据类型，例如 char、int 和数组。return 语句必须在定义函数的右花括号之前位于函数体末尾。当函数返回值时，其数据类型必须与函数原型中的相同。清单 34 显示了 Func6.cpp 文件，其中定义了一个返回值的用户定义 sub() 函数（你可以在 CD 的 code/chapter 2 文件夹中找到 Func6.cpp 文件）：

- 清单 34：从函数返回值

```
#include <iostream.h>
int sub(int num1, int num2)
{
int num3;
num3 = num1 - num2;
return num3; // function returns a value
}
int main()
{
int value1, value2, value3;
cout<<"Enter value1 :";
cin>>value1;
cout<<"Enter value2 :";
cin>>value2;
cout<<endl;
value3 = sub(value1, value2); // function call
cout<<"The subtraction of two number is :"<<value3;
return 0;
}
```

### 输出：

输入 value1 :7
输入 value2 :2
两个数字的差是 :5

在清单 34 中，定义了 sub() 函数，它接受两个整型变量作为参数并返回它们之间的差值。在 main() 函数中，从用户处接受整数值（value1 和 value2）并将其作为参数传递给 sub() 函数。sub() 函数返回的值存储在 value3 变量中并显示给用户。

还可以使用 void 关键字创建执行后不返回值的函数。下一节将讨论返回 void 的函数。

## 描述返回 void 的函数

在程序中，如果希望函数不返回任何值，可以使用 void 关键字作为函数返回类型。不返回任何值的函数称为返回 void 的函数。该函数在函数体末尾没有 return 语句的情况下终止，程序执行转移到调用函数的下一条语句。清单 35 显示了在 Func7.cpp 文件中使用 void 关键字定义函数（convert()）（你可以在 CD 的 code/chapter 2 文件夹中找到 Func7.cpp 文件）：

- 清单 35：从函数返回 void

```
#include <iostream.h>
void convert(float cel) // function definition with void
{
 float fahrenheit;
 fahrenheit = (cel*9)/5 + 32 ;
 cout<<"The equivalent temperature in fahrenheit is :"<<fahrenheit;
}

int main()
{
 float celsius;
 cout<<"Enter Celsius : ";
 cin>>celsius;
 cout<<endl;
 convert(celsius); // function call
 return 0;
}
```

### 输出：

输入摄氏度 : 33.56
等效华氏温度为 :92.408005

在清单 35 中，convert(float cel) 函数的返回类型定义为 void，这意味着当该函数终止时，它不会向调用程序返回任何值。这就是为什么你可以看到函数末尾没有使用 return 语句。

现在，让我们在下一小节中了解函数的默认参数。

## 指定默认参数

默认参数是在定义函数时提供其值的函数参数。在调用函数时，无需为默认参数传递值。如果为默认参数传递了值，则函数使用指定的值执行；如果在调用函数时未为默认参数指定值，则它采用默认值。默认值在声明函数时指定。例如，如果将函数声明为 float convert(float cel=100.0f)，则 convert() 函数有一个默认参数（float cel=100.0f），且 cel 的默认值为 100.0F。现在，如果以 convert(150.00F) 调用此函数，则参数 cel 将 150.00F 作为其值；如果以 convert() 调用此函数，则参数 cel 将采用默认值 100.00F。清单 36 显示了 Func8.cpp 文件中带有默认参数的函数（你可以在 CD 的 code/chapter 2 文件夹中找到 Func8.cpp 文件）：

- 清单 36：创建带有默认参数的函数

```
#include <iostream.h>

float convert(float cel=100.0F) // function definition
{
 float fahrenheit;
 fahrenheit = (cel*9)/5 + 32 ;
 return fahrenheit;
}

int main()
{
 float celsius;
 cout<<"The equivalent temperature in fahrenheit is :"<<convert(); // function call
 return 0;
}
```

### 输出：

等效华氏温度为 :212

在清单 36 中，convert() 函数定义了带有默认参数 cel。该 convert() 函数将温度从摄氏度转换为华氏度，并将华氏温度返回给调用程序。cel 参数的默认值指定为 100.00F。最后，从 main() 函数调用 convert() 函数，并将 convert() 函数返回的值显示给用户。下一小节将讨论如何按值和按引用调用函数。

## 描述按值调用和按引用调用

在 C++ 中，调用函数有两种方式，即按值调用和按引用调用。在按值调用中，变量的副本被传递给函数；在按引用调用中，变量的内存地址被传递给函数。

按值调用意味着将参数的值传递给函数，在传递给函数之前，该值被分配给内存中的新变量。以下代码片段显示了带有按值调用的函数调用：

```
int num1=5;
int num2=7;
swap(num1, num2);
```

在上述代码片段中，两个整型变量 num1 和 num2 分别被赋值为 5 和 7。然后，将这些变量（num1 和 num2）传递给 swap() 函数。swap() 函数的原型如下代码片段所示：


void swap(int a, int b);

在前面的代码片段中，当调用 `swap()` 函数时，它会创建两个新的 int 类型变量 a 和 b，然后分别将值 5 和 7 赋给变量 a 和 b。

## 清单 37：演示按值调用

```
#include <iostream.h>

int main()
{
    void swap(int, int);
    int num1=40, num2 = 60;

    cout<<"Main: Before Swap num1 = "<<num1<<" and num2 = "<<num2<<endl;
    swap(num1, num2);

    cout<<"Main: After Swap num1 = "<<num1<<" and num2 = "<<num2<<endl;
    return 0;
}
void swap(int a, int b)
{
    cout<<"Swap: Before Swap a = "<<a<<" and b = "<<b<<endl;
    int c;
    c = a;
    a = b;
    b = c;
    cout<<"Swap: After Swap a = "<<a<<" and b = "<<b<<endl;
}
```

输出：

```
Main: Before Swap num1 = 40 and num2 = 60
Swap: Before Swap a = 40 and b = 60
Swap: After Swap a = 60 and b = 40
Main: After Swap num1 = 40 and num2 = 60
```

在清单 37 中，`swap()` 函数执行后，`num1` 和 `num2` 变量的值保持不变。这是因为在调用 `swap()` 函数时，`num1` 和 `num2` 的副本被传递给变量 a 和 b。在 `swap()` 函数内部对 a 和 b 变量值所做的更改，实际上是对 `num1` 和 `num2` 变量副本的更改。实际的 `num1` 和 `num2` 变量没有发生任何更改。因此，调用 `swap()` 函数后，`num1` 和 `num2` 的值保持不变。

传递参数给函数的第二种技术是按引用调用。在此技术中，您可以通过两种方式将参数传递给函数：使用指针和使用引用。在这两种方式中，实际的原始对象被传递到函数中，而不是在函数作用域内创建副本。当您使用指针将参数传递给函数时，使用 `*` 运算符；而使用引用时，使用 `&` 运算符。使用 `&` 运算符，变量的地址被传递给函数。例如，以下代码片段展示了如何按引用将参数传递给 swap() 函数：

```
int main()
{
    void swap(int &, int &);
    int num1=40, num2 = 60;
    cout<<"Main: Before Swap num1 = "<<num1<<" and num2 = "<<num2<<endl;
    swap(num1, num2);
    cout<<"Main: After Swap num1 = "<<num1<<" and num2 = "<<num2<<endl;
    return 0;
}
void swap(int &a, int &b)
{
    cout<<"Swap: Before Swap a = "<<a<<" and b = "<<b<<endl;
    int c;
    c = a;
    a = b;
    b = c;
    cout<<"Swap: After Swap a = "<<a<<" and b = "<<b<<endl;
}
```

在前面的代码片段中，swap() 函数是按引用调用的。当调用 swap() 函数时，它不会创建新变量 a 和 b，而是变量 a 和 b 引用变量 num1 和 num2 的内存位置。现在，swap() 函数所做的任何更改实际上都是对 num1 和 num2 变量内存地址的更改。因此，这些更改是对实际的 num1 和 num2 变量所做的。

如前所述，传递参数给函数的另一种方法是使用 * 运算符。swap() 函数的函数定义如下：

```
void swap(int *a, int *b)
```

清单 38 展示了在 Func10.cpp 文件中使用 * 运算符将参数传递给函数的用法（您可以在光盘的 code/chapter 2 文件夹中找到 Func10.cpp 文件）：

## 清单 38：演示按引用调用

```
#include <iostream.h>
int main()
{
    void swap(int *, int *);
    int num1=40, num2 = 60;
    cout<<"Main: Before Swap num1 = "<<num1<<" and num2 = "<<num2<<endl;
    swap(&num1, &num2);
    cout<<"Main: After Swap num1 = "<<num1<<" and num2 = "<<num2<<endl;
    return 0;
}
void swap(int *a, int *b)
{
    cout<<"Swap: Before Swap a = "<<*a<<" and b = "<<*b<<endl;
    int c;
    c = *a;
    *a = *b;
    *b = c;
    cout<<"Swap: After Swap a = "<<*a<<" and b = "<<*b<<endl;
}
```

输出：

```
Main: before Swap num1 = 40 and num2 = 60
Swap: Before swap a = 40 and b = 60
Swap: After Swap a = 60 and b = 40
Main: After swap num1 = 60 and num2 = 40
```

在清单 38 中，调用 swap() 函数后，num1 和 num2 变量的值发生了变化。这是因为在调用 swap() 函数时，编译器不会像按值调用那样创建新变量。num1 和 num2 变量的地址通过使用 & 运算符传递，并在 swap() 函数中通过使用 * 运算符访问值。在 swap(&num1, &num2) 函数中，num1 和 num2 变量的地址作为参数传递，值的交换是在 num1 和 num2 变量的同一内存位置上进行的。因此，调用 swap() 函数后，num1 和 num2 的值发生了变化。

除了将值作为函数参数传递外，您还可以将数组作为函数参数传递。让我们在下一节中讨论如何将数组传递给函数。

## 将数组传递给函数

您可以通过将数组名和数组大小作为参数来将数组传递给函数。在使用数组调用函数时，您只需传递数组名（不需要数组大小）。而在声明或定义函数时，您需要将数组名及其大小作为方法参数传递。清单 39 展示了如何在 Func11.cpp 文件中将数组传递给函数（您可以在光盘的 code/chapter 2 文件夹中找到 Func11.cpp 文件）：

## 清单 39：将数组传递给函数

```
#include <iostream.h>

int main()
{
void display(int array[20], int size);
int array[20], size, i;
cout<<"Enter size of array : ";
cin>>size;
for(i=0;i<size;i++)
{
cout<<"Enter element of array["<<i<<"]: ";
cin>>array[i];
}
cout<<endl;
display(array, size);
return 0;
}
void display(int array[20], int n)
{
int i;
cout<<"The element of array are : "<<endl;
for(i=0;i<n;i++)
{
    cout<<array[i]<<endl;
}
}
```

输出：

Enter size of array : 6
Enter element of array[0]: 2
Enter element of array[1]: 3
Enter element of array[2]: 8
Enter element of array[3]: 4
Enter element of array[4]: 6
Enter element of array[5]: 0
The element of array are :
2
3
8
4
6
0

在清单 39 中，定义了 display() 函数，它接受一个包含二十个元素的数组和一个整型变量作为参数。在 display() 函数中，使用 for 循环将数组元素（作为参数传递）显示给用户。使用 main() 函数，从用户处接受数组元素，然后调用 display() 函数，进而将数组元素显示给用户。
让我们学习如何将常量作为函数参数传递。

## 将函数参数作为 const 传递

当您声明一个 const 变量时，这意味着您不能在程序中更改其值。您可以将参数传递给函数，以在函数体内执行特定任务。您也可以在函数体内更改参数的值。当您将 const 变量作为参数传递给函数时，您不能在函数体内修改 const 变量的原始数据。编译器会生成错误消息“无法修改 const 对象”。清单 40 展示了 Func12.cpp 文件，它说明了当您在用户定义的 adder() 函数体内修改 const 参数时，编译器如何生成错误消息（您可以在光盘的 code/chapter 2 文件夹中找到 Func12.cpp 文件）：

## 清单 40：将 const 参数传递给函数

```
#include<iostream.h>
#include<stdio.h>
int adder(const int array[], int num);
int main()
{
int data[] = { 1, 2, 3, 4};
int total = adder(data, 4);
cout<<"The total is : "<<total<<endl;
return 0;
}
int adder(const int array[], int num)
{
    int sum = 0, temp;
    for(int i=0; i<num; i++)
    {
        array[i] = array[i]+i;
        sum += array[i];
    }
    return sum;
}
```

在清单 40 中，创建了 adder() 函数，它接受一个常量整型数组和一个整数作为参数。adder() 函数包含一个 for 循环，用于为数组元素赋值。此外，还定义了 main() 函数，其中包含一个带有四个值的整型数组（data）。adder() 函数从 main() 函数调用，以显示数组元素的总和。

当您编译程序时，它会在第 16 条语句（array[i] = array[i]+i）上生成错误消息“无法修改 const 对象”。这意味着您不能在 adder() 函数体内更改 const 参数。让我们在下一节中学习如何将字符串传递给函数。

## 将字符串传递给函数

将字符串值作为参数传递给函数，即被视为向函数传递字符串。此过程与将整数值传递给函数类似。作为参数传递给函数的字符串可以在函数体内使用和更改。清单 41 展示了如何在 Func13.cpp 文件中将字符串值作为参数传递给用户定义的 display() 函数（您可以在光盘的 code/chapter 2 文件夹中找到 Func13.cpp 文件）：

## 清单 41：将字符串传递给函数

```
#include <iostream.h>
#include<stdio.h>
#include<math.h>
int main()
{
    void display(char array[20]);
    char name[20];
    int size, i;
    cout<<">>Enter name : ";
    gets(name);
    cout<<name;
    display(name);
    return 0;
}
void display(char array[20])
{
    cout<<"Welcome ";
    cout<<array;
}
```

输出：

Enter name : Mahtab Alam
Welcome Mahtab Alam





在清单 41 中，名为 name 的字符串作为参数传递给 `display()` 函数，形式为 `void display(name);`。然后，`main()` 函数通过将字符串变量 name 作为实际参数来调用 `display()` 函数。然后，该函数用于打印 `name` 字符串变量的值。

让我们来了解 C++ 中字符串的用法。

## 使用递归

有时，你会在函数中编写一段重复执行以完成任务的代码块。为了尽量减少这种重复，你可以编写一个调用自身的函数。函数调用自身的情况称为递归，该函数称为递归函数。除非函数体内的代码通过在 `if` 语句中实现条件来终止调用链，否则该函数会被反复调用。以下是递归函数的语法：

```
void recursion(arguments)
{
    statements1
    if (condition)
        recursion(arguments)
    statements2
}
```

在上述语法中，recursion 是递归函数的名称，该函数包含特定的一组语句，其中包括 `if` 语句。在 `if` 语句之后，会调用这个递归（recursion）函数。

递归函数必须有一个停止条件来停止递归函数，否则，函数将继续调用自身，直到程序栈耗尽。一旦程序栈耗尽，就会发生错误，这也被称为无限递归错误。例如，如果你需要计算 n 的阶乘，递归函数的停止条件应为 1。清单 42 演示了如何在 Func14.cpp 文件中定义和调用递归函数（你可以在光盘的 code/chapter 2 文件夹中找到 Func14.cpp 文件）。

## 清单 42：使用递归计算 n 的阶乘

```
#include <iostream.h>
#include<stdio.h>
int main()
{
    int factorial(int val);
    int n;
    cout<<"Enter a number : ";
    cin>>n;
    cout<<"Factorial of "<<n<<" is (using recursion) :"<<factorial(n);
    return 0;
}
int factorial(int number)
{
    if (number > 1)
    return factorial(number-1) * number;
    return 1;
}
```

输出：
```
Enter a number : 5
Factorial of 5 is (using recursion) :120
```

在清单 42 中，`factorial()` 函数被创建为递归函数，它接受一个整数作为参数并计算该数的阶乘。在 main() 函数中，从用户处接受一个整数值，并将其作为参数传递给 factorial() 函数。最后，将该整数的阶乘显示给用户。

## 创建内联函数

在 C++ 程序中创建和使用函数时，当调用函数时，执行控制权会转移到函数定义。函数执行完毕后，执行控制权会转移回调用程序。这个过程会消耗时间和系统资源，例如内存和寄存器。当使用此过程执行大型函数时，不会影响程序性能；但当函数只包含几行代码时，程序性能会下降。为了避免降低程序性能，使用了内联函数。使用内联函数可以让编译器将函数定义中的代码复制到调用程序的代码中，从而防止程序在内存中创建单独的一组指令。换句话说，内联函数通过修改函数体来避免函数调用开销。这个修改后的函数体随后直接替换函数调用。以下是声明内联函数的语法：

```
inline return_type function_name(argumentlist)
{
    return ....;
}
```

在上述语法中，内联函数与普通函数非常相似。唯一的区别是，你必须在声明函数之前提及关键字 `inline`。你可以在程序中需要多次调用函数的地方使用内联函数。这可以节省处理时间和内存空间，因为该函数使用函数体的修改副本。清单 43 演示了如何在 Func15.cpp 文件中定义内联函数（你可以在光盘的 chapter/2 文件夹中找到 Func15.cpp 文件）：

## 清单 43：创建内联函数

```
#include <iostream.h>
// An inline function definition
inline double square(double value)
{
    return value * value;
}
int main()
{
    double x, y;
    double z = 15.0;
    x = square(4.0);
    y = square(3.5 + 8.5); // argument can be passed as expressions
    cout << "Square of 4 = " << x <<endl;
    cout<< "Square of (3.5 + 8.5) = " << y <<endl;
    cout << "Value of z = " <<z;
    cout << " and square is : "<<square(z++)<<endl;
    cout << "Now value of z = "<<z<<endl;
    return 0;
}
```

### 输出：

```
Square of 4 = 16
Square of (3.5 + 8.5) = 144
Value of z = 15 and square is : 225
Now value of z = 16
```

在清单 43 中，square() 函数被定义为内联函数，用于计算任何数字的平方。

让我们在下一小节中了解函数重载。

## 理解函数重载

函数重载是为两个或多个函数使用相同名称的过程。每个函数的重新定义都必须使用不同类型的函数签名。函数签名由以下三部分组成：

- 函数中的参数数量。请考虑以下声明：

  ```
  void displaydata(int a, int b);
  void displaydata(int a);
  ```

  在上述声明中，DisplayData() 函数被重载。DisplayData() 函数有两种形式。在第一种形式中，DisplayData() 函数接受两个参数，而在第二种形式中，它只接受一个参数。

- 参数的数据类型。请考虑以下声明：

  ```
  void displaydata(int a);
  void displaydata(char a);
  ```

  在上述声明中，DisplayData() 函数被重载。这是因为 DisplayData() 函数的参数数据类型不同。

- 参数数据类型的顺序。请考虑以下声明：

  ```
  void displaydata(int a, float b);
  void displaydata(float a, int b);
  ```

  在上述声明中，DisplayData() 函数被重载。这是因为 DisplayData() 函数参数中数据类型的顺序不同。

返回类型不是函数签名的一部分。因此，在类中，以下情况无效：

```
void DisplayData();
char DisplayData();
```

换句话说，DisplayData() 函数未被重载，因为该函数的返回类型不同。

在函数重载中，当你有多个同名函数时，编译器根据其参数来识别函数。清单 44 演示了如何在 FunctionOverload.cpp 文件的类中实现函数重载（你可以在光盘的 code\chapter 2 文件夹中的 FunctionOverload.cpp 文件中找到此示例）：

## 清单 44：类中函数的重载

```
#include<iostream.h>
class Arithmetic
{
public:
    void calc(int x)
    {
        cout<<"The area of the square is:"<<x*x<<endl;
    }
    void calc(int a, int b)
    {
        cout<<"The area of the rectangle is:"<<a*b<<endl;
    }
    void calc(int l, int b, int h)
    {
        cout<<"The volume of the cuboids' is:"<<l*b*h<<endl;
    }
};
int main()
{
    Arithmetic ar;
    ar.calc(10,20,30);
    ar.calc(45);
    ar.calc(50,70);
    return 0;
}
```

### 输出：

```
The volume of the cuboids' is:6000
The area of the square is:2025
The area of the rectangle is:3500
```

在清单 44 中，有三个同名函数 calc。在 main 函数中，当使用 ar 对象调用类函数时，编译器根据参数的类型和数量将调用绑定到函数。当调用函数 calc(10,20,30) 时，编译器检查匹配参数类型的函数，然后调用 calc(int l, int b, int h) 函数并显示输出。同样，当调用 calc(45) 和 calc(50, 70) 函数时，编译器分别调用 void calc(int x) 和 void calc(int a, int b) 函数。




让我们在下一节中探讨构造函数和析构函数的概念。

## 2.5 使用构造函数和析构函数

构造函数和析构函数是类的特殊成员函数，分别用于初始化或反初始化类的成员变量。当你创建类的对象时，需要为对象分配内存。但是，内存的分配并不能确保对象中成员变量的初始化。类中的成员变量不能在声明类时初始化。例如，以下代码片段中成员变量的初始化是无效的：

```
class GreatestNumber
{
int variable=10;
int variable=20;
};
```

在声明类时不初始化成员变量的问题，可以通过在类中编写一个初始化函数来解决，该函数为每个成员变量赋予初始值。在创建对象时可以调用此初始化。清单 45 显示了 InitializeFunction.cpp 文件中的一个初始化函数（你可以在 CD 的 code\chapter 2 文件夹中找到 InitializeFunction.cpp 文件）：

### 清单 45：创建初始化函数

```
#include<iostream.h>

class GreatestNumber
{
private:
int variable1, variable2, variable3;
public:
void initialize();
void greatestNum();
void displayNum();
};
void GreatestNumber::initialize()
{
variable1=10;
variable2=20;
}
void GreatestNumber::greatestNum()
{
if(variable1>variable2)
variable3=variable1;
else
variable3=variable2;
}
void GreatestNumber::displayNum()
{
cout<<"The greatest number is:"<<variable3<<endl;
}
int main()
{
GreatestNumber gnObject1;
gnObject1.initialize();
gnObject1.greatestNum();
gnObject1.displayNum();
return 0;
}
```

### 输出：

最大数是：20

在清单 45 中，GreatestNumber 类的 gnObject1 对象必须调用成员函数 initialize() 来初始化数据成员 variable1 和 variable2。这种方法的唯一缺点是，如果用户忘记调用初始化函数，程序将在具有无意义值（垃圾字符）的成员变量的对象上运行。这是因为，当在类中声明变量时，它只是在其中存储一些垃圾字符（无意义值）。

C++ 为这个问题提供了解决方案。在设计类时，你可以在类中包含一个特殊的成员函数，每当创建类的对象时都会执行该函数。这样的函数称为构造函数。构造函数是类的成员函数，在创建其所属类的实例时调用。构造函数的显著特征是它们与类名相同。

另一方面，析构函数在对象销毁时对其进行反初始化。当类的对象超出作用域时，会自动调用析构函数。因此，程序员无需在每次对象超出作用域时清除数据成员占用的内存空间。

让我们解释如何在类中声明和使用构造函数。

### 探索构造函数

构造函数是一种特殊的成员函数，用于分配内存并初始化其类的对象。构造函数与类的其他成员函数不同，因为它与类名相同。它不包含返回类型（甚至不包括 void），就像函数一样。在实例化类（创建对象）时，它会自动执行。清单 46 显示了类中构造函数的声明（你可以在 CD 的 code\chapter 2 文件夹中的 SimpleConstructor.cpp 文件中找到此示例）：

### 清单 46：在类中创建构造函数

```
#include<iostream.h>
class NumberInitialization
{
int x,y;
public:
NumberInitialization()
{
cout<<"Constructor calling"<<endl;
x=1;
y=2;
cout<<"x="<<x<<endl;
cout<<"y="<<y<<endl;
cout<<"Program Over\n";
}
}
int main()
{
NumberInitialization n1;
//Constructor invoked
return 0;
}
```

### 输出：

```
Constructor calling
x=1
y=2
Program Over
```

在清单 46 中，创建了 NumberInitialization 类，该类有一个名为 NumberInitialization() 的构造函数，用于初始化类的私有成员。

构造函数的一些特征如下：

- 构造函数是函数，但它们的名称必须与类名相同。
- 构造函数旨在创建该类的实例时初始化类的成员。
- 创建对象时会自动调用构造函数。
- 与函数类似，构造函数可以有默认参数。
- 构造函数没有返回类型，因此不能返回值。
- 构造函数不能被继承。
- 构造函数不能是 `virtual`。
- 同一个类可以定义多个构造函数。它们必须具有不同的参数以进行区分。
- 当需要内存分配时，构造函数会隐式调用 new 和 delete 运算符。
- 构造函数的地址不能用于引用其他构造函数。
- 构造函数不能显式作为类的成员函数使用点(.)运算符调用。

你可以在类中创建以下类型的构造函数：

- 默认构造函数
- 参数化构造函数
- 带有默认参数的构造函数
- 内联构造函数
- 拷贝构造函数
- 动态构造函数

现在让我们详细讨论每种构造函数。

### 创建默认构造函数

在 C++ 中，构造函数是类的第一个成员，在创建类的对象时会自动调用。这意味着，每当创建类的对象时，就会调用类的构造函数。但是，如果在类中不声明构造函数会发生什么呢？在这种情况下，C++ 编译器会为你的类创建一个构造函数。这个由编译器创建的构造函数称为默认构造函数。默认构造函数是没有参数，或者带有默认值的参数的构造函数。

你可以通过在类的 public 部分添加一个没有任何参数且名称与类名相同的构造函数，在类中创建默认构造函数。当你声明类的实例（对象）时，无论你是否使用该对象，类的构造函数都会自动调用。清单 47 显示了在类中创建默认构造函数的示例（你可以在 CD 的 code\chapter 2 文件夹中的 DefaultConstructor.cpp 文件中找到此示例）。

### 清单 47：创建默认构造函数

```
#include<iostream.h>
class NumberInitialization
{
 int x,y;
 public:
 NumberInitialization();
};
NumberInitialization::NumberInitialization()
{
 cout<<"Default constructor calling"<<endl;
 x=0;
 y=0;
 cout<<"x="<<x<<endl;
 cout<<"y="<<y<<endl;
}
int main()
{
 NumberInitialization n1;
 cout<<"Program Over\n";
 return 0;
}
```

### 输出：

默认构造函数调用
x=0
y=0
程序结束

NumberInitialization 类具有一个名为 NumberInitialization()、无参数的构造函数，用于初始化类的数据成员 x 和 y。此类构造函数称为默认构造函数。

创建默认构造函数后，让我们讨论如何在类中编写参数化构造函数。

### 创建参数化构造函数

与函数类似，你可以向类构造函数传递参数。带有参数的构造函数称为参数化构造函数。在 C++ 中，带有参数的构造函数可以与另一个没有参数的构造函数共存。这个概念称为构造函数重载。

你将在本章后面了解更多关于构造函数重载的内容。

清单 48 显示了一个带有参数的构造函数示例（你可以在 CD 的 code\chapter 2 文件夹中的 ParameterizedConstructor.cpp 文件中找到此示例）：

### 清单 48：创建参数化构造函数

```
#include<iostream.h>
class NumberInitialization
{
int x,y;
public:
NumberInitialization();
//Default constructor prototype
NumberInitialization(int a, int b);
//Parameterized constructor prototype
};
NumberInitialization::NumberInitialization()
{
cout<<"Default constructor calling"<<endl;
x=0;
y=0;
cout<<"x="<<x<<endl;
cout<<"y="<<y<<endl;
}
NumberInitialization::NumberInitialization(int a, int b)
{
cout<<"Parameterized constructor calling"<<endl;
x=a;
y=b;
cout<<"x="<<x<<endl;
cout<<"y="<<y<<endl;
}
int main()
{
NumberInitialization n1;
NumberInitialization n2(23,33);
cout<<"Program over"<<endl;
return 0;
}
```




```
Output:
Default constructor calling
x=0
y=0
Parameterized constructor calling
x=23
y=33
Program Over
```

NumberInitialization 类有两个构造函数；其中一个是默认构造函数 - NumberInitialization()，另一个是参数化构造函数 - NumberInitialization(int a, int b)。当创建 NumberInitialization 类的对象 n1 时，类的默认构造函数将数据成员 x 和 y 初始化为零 (0)。然而，n2 对象调用 NumberInitialization 类的参数化构造函数，如下面的代码片段所示：

```
NumberInitialization n2(23, 33);
```

在上述代码片段中，参数化构造函数将数据成员 x 和 y 分别初始化为 23 和 33。

## 创建带默认参数的构造函数

你也可以定义带有默认参数的构造函数。清单 49 显示了类中带有默认参数的构造函数（你可以在 CD 的 code/chapter 2 文件夹中的 ConstructorDefaultArgs.cpp 文件中找到此示例）：

- 清单 49：创建带默认参数的构造函数

```
#include<iostream.h>
class MyClass
{
public:
MyClass(int a=100, int b=10);
};
MyClass::MyClass(int a, int b)
{
cout<<"This constructor has default arguments"<<endl;
cout<<"Parameters are:"<<a<<" and "<<b<<endl;
}
int main()
{
MyClass o1();
MyClass o2(78);
MyClass o3(45, 56);
return 0;
}
```

### 输出：

```
This constructor has default arguments
Parameters are:78 and 10
This constructor has default arguments
Parameters are:45 and 56
```

在清单 49 中，MyClass 类具有一个名为 MyClass 的参数化构造函数，其参数为 int 类型的 a 和 b 变量。这些变量 a 和 b 分别存储数值 100 和 10，与其对应的对象（o3）一起。现在，考虑以下代码片段：

```
MyClass o1();
MyClass o2(78);
MyClass o3(45, 56);
```

在上述代码片段中，第一条语句将默认值 100 和 10 分别赋给变量 a 和 b。第二条语句将变量 a 的默认值覆盖为 78，并将值 10 赋给变量 b。然而，第三条语句覆盖了两个变量的默认值，并将值 45 和 56 分别赋给变量 a 和 b。这些值覆盖了默认参数或默认值，且缺失的参数必须是尾随参数。

你必须记住，带有默认参数的构造函数可以用一个参数或不带参数来调用。当它不带参数调用时，它就成为默认构造函数。当类中同时使用这两种形式时，会导致错误。清单 50 显示了 C++ 编译器在默认构造函数和带默认参数的构造函数之间的歧义（你可以在 CD 的 code/chapter 2 文件夹中的 AmbiguityConstructors.cpp 文件中找到此示例）。

## 清单 50：为 C++ 编译器制造歧义

```
#include<iostream.h>

class MyClass
{
public:
    MyClass();
    MyClass(int x, int y);
    MyClass(float a=100.0f, float b=10.0f);
};

MyClass::MyClass()
{
    cout<<"Default constructor calling"<<endl;
}

MyClass::MyClass(int x, int y)
{
    cout<<"Parameterized constructor calling"<<endl;
    cout<<"Parameters are:"<<x<<" and "<<y<<endl;
}

MyClass::MyClass(float a, float b)
{
    cout<<"This constructor has default arguments"<<endl;
    cout<<"Parameters are:"<<a<<" and "<<b<<endl;
}
```

```
int main()
{
MyClass o1;
MyClass o2(23,45);
MyClass o3(45.6f); //compiler causes ambiguity here
return 0;
}
```

在清单 50 中，MyClass 类有三个构造函数：MyClass()、MyClass(int x, int y) 和 MyClass(float a=100.0f, float b=10.0f)。MyClass() 构造函数是默认构造函数，MyClass(int x, int y) 构造函数是参数化构造函数，而 MyClass(float a=100.0f, float b=10.0f) 构造函数带有默认参数。在 main() 函数中，以下代码片段会导致 C++ 编译器产生歧义：

```
MyClass o1;
```

产生这种歧义的原因是，C++ 编译器不知道是调用 MyClass 类的 MyClass() 构造函数还是 MyClass(float a=100.0f, float b=10.0f) 构造函数。

让我们在下一小节中了解类的内联构造函数。

## 创建类的内联构造函数

类似于内联函数，你可以在类中创建内联构造函数。清单 51 显示了类中内联构造函数的示例（你可以在 CD 的 code/chapter 2 文件夹中的 InlineConstructor1.cpp 文件中找到此示例）：

- 清单 51：在类内部创建内联构造函数

```
#include <iostream.h>
class Volume {
double len, wd, hgt;
double result;
public:
Volume(double a, double b, double c)
{
len = a;
wd = b;
hgt = c;
result = len * wd * hgt;
}
void calcVol();
};
void Volume::calcVol()
{
cout << "Volume is: " << result << endl;
}
int main()
{
Volume v1(5.2,3.4,7.3), v2(10,5,6);
v1.calcVol();
v2.calcVol();
return 0;
}
```

输出：
Volume is: 129.064
Volume is: 300

在清单 51 中，Volume 类包含一个内联构造函数 Volume(double a, double b, double c)。请注意，当内联构造函数在类定义内部使用时，使用 inline 关键字是可选的。

清单 52 显示了使用 inline 关键字在类外部创建内联构造函数的示例（你可以在 CD 的 code/chapter 2 文件夹中的 InlineConstructor2.cpp 文件中找到此示例）：

## 清单 52：在类外部创建内联构造函数

```
#include <iostream.h>

class Volume {
double len, wd, hgt;
public:
double result;
Volume(double a, double b, double c);
void calcVol();
};
inline Volume::Volume(double a, double b, double c)
{
len = a;
wd = b;
hgt = c;
result = len * wd * hgt;
}
void Volume::calcVol()
{
cout << "volume is: " << result << endl;
}
int main()
{
Volume v1(5.2,3.4,7.3), v2(10,5,6);
v1.calcVol();
v2.calcVol();
return 0;
}
```

输出：
volume is: 129.064
Volume is: 300

在清单 52 中，Volume(double a, double b, double c) 是 Volume 类的一个内联构造函数。Volume(double a, double b, double c) 构造函数使用 inline 关键字和作用域解析 (::) 运算符在 Volume 类的边界之外定义。让我们在下一小节中了解拷贝构造函数。

## 拷贝构造函数

如你所知，构造函数可以带有参数。你可以将构造函数参数作为任何数据类型的值参数传递，但其自身类的对象除外。例如，在以下代码片段中，Product 类的声明无效：

```
class Product
{
...
public:
Product (Product object1); // Invalid declaration
... };
```

然而，类的自身对象可以作为引用参数传递。引用参数由在参数前加上的 & 符号表示。例如，在以下片段中，传递 Product 类的引用参数是有效的：

```
class Product
{
...
public:
Product ();
Product (Product &object1); // copy constructor
... };
```

带有其自身类对象引用的构造函数称为拷贝构造函数。拷贝构造函数将一个对象的数据成员复制到另一个对象。假设 o1 和 o2 是 Product 类的预定义对象，如以下代码片段所示：

```
Product o1(200), o2(300);
o1=o2;
Product o3=o2;
```

在上述代码片段中，o1=o2; 语句不会调用拷贝构造函数，即使 o1 和 o2 都是同一个 Product 类的对象。这是因为编译器使用赋值运算符 (=) 将 o2 对象的数据逐个成员地复制到 o1 对象。然而，下一条语句 Product o3=o2 在定义期间用另一个对象初始化一个对象。o2 对象的数据成员被逐个成员地复制到 o3 对象。这是拷贝构造函数执行的默认操作。编译器通过调用拷贝构造函数来执行 Product o3=o2 语句，如以下代码片段所示：

```
Product o3(o2);
```

清单 53 显示了创建类构造函数副本的示例（你可以在 CD 的 code/chapter 2 文件夹中的 CopyConstructor.cpp 文件中找到此示例）：



## 列表 53：创建构造函数的副本

```cpp
#include <iostream.h>

class Product
{
    int num;
public:
    Product(int num);
    Product(Product &other_product);
    void displayNumber()
    {
        cout<<"The number is:"<<num<<endl;
    }
};

Product::Product(int num)
{
    num = num;
}

Product::Product(Product &other_product)
{
    num = other_product.num;
}

int main()
{
    Product o1(200),o2(300);
    o1=o2;
    Product o3=o2;
    cout<<"Value in object1\n";
    o1.displayNumber();
    cout<<"Value in object2\n";
    o2.displayNumber();
    cout<<"Value in object3\n";
    o3.displayNumber();
    return 0;
}
```

### 输出：

```
Value in object1
The number is:300
Value in object2
The number is:300
Value in object3
The number is:300
```

在列表 53 中，Product(Product &other_product) 拷贝构造函数只接受一个参数，即 Product 类的一个对象，并通过引用传递。在拷贝构造函数中，必须传递类对象的引用。如果在拷贝构造函数中以值传递类对象，则会创建多个拷贝构造函数的副本。此外，此过程将持续进行，直到系统内存耗尽为止。因此，在拷贝构造函数中，参数必须始终通过引用传递，以防止创建副本。

让我们在下一小节中了解动态构造函数。

## 创建动态构造函数

在构造函数执行时能够为对象分配所需内存量的构造函数称为对象的动态构造函数。内存通过 new 运算符分配。列表 54 显示了如何在 DynamicConstructor.cpp 文件中调用动态构造函数（您可以在光盘的 code/chapter 2 文件夹中找到 DynamicConstructor.cpp 文件）：

### 列表 54：调用动态构造函数

```cpp
#include <iostream.h>

class AddingNumbers
{
 int *numPoint;
 int numSize;

 public:
 AddingNumbers (int size)
 {
 numSize = size;
 numPoint = new int[size];
 }

 ~AddingNumbers ()
 {
 delete numPoint;
 }

 void input();
 void additionDisplay();
};

void AddingNumbers::input()
{
 for (int i = 0; i < numSize; i++ )
 {
 cout << "Enter a number at the position [ " << i << " ] ? ";
 cin >> numPoint [i];
 }
}

void AddingNumbers::additionDisplay()
{
 int sum=0;
 for (int i = 0; i < numSize; i++ )
 sum += numPoint [i];
 cout << "Sum of the numbers = " << sum;
}

void main()
{
 int num;
 cout << "How many numbers do you want to enter ?";
 cin >> num;
 // create an object of AddingNumbers class and compute the sum of numbers
 AddingNumbers addnum ( num );
 addnum.input();
 addnum.additionDisplay();
}
```

### 输出：

```
How many numbers do you want to enter 75
Enter a number at the position [ 0 ] ? 10
Enter a number at the position [ 1 ] ? 20
Enter a number at the position [ 2 ] ? 30
Enter a number at the position [ 3 ] ? 40
Enter a number at the position [ 4 ] ? 50
Sum of the numbers = 150
```

在列表 54 中，以下代码片段通过使用 new 运算符动态创建 AddingNumbers 类的一个实例（或对象）addnum：

```
AddingNumbers addnum ( num );
```

对象 addnum 使用 num 变量进行初始化。input() 函数从用户处接受一个数字，该数字指示用户提供了多少个数字元素。additionDisplay() 函数将所有数字元素相加并显示它们的和。在执行对象的动态初始化时，需要注意的是数据成员不应进行初始化（指针变量必须为 NULL）。参数化构造函数必须分配适当数量的内存资源。程序必须具有析构函数以释放所有已分配的内存。

让我们探讨类中析构函数的概念。

## 使用析构函数

在 C++ 中，如果不再需要对象，可以使用析构函数将其销毁。析构函数是类的另一种特殊成员函数。它用于销毁类的一个对象。析构函数的名称与类名相同，但前面加上波浪号（~）符号。波浪号符号将其与同一类的构造函数区分开来。列表 55 显示了如何在类中声明析构函数（您可以在光盘的 code\chapter 2 文件夹中的 SimpleDestructor.cpp 文件中找到此示例）：

### 列表 55：声明析构函数

```cpp
#include<iostream.h>

class NumberInitialization
{
int x,y;
public:
NumberInitialization(); //constructor prototype
~NumberInitialization(); //destructor prototype
};
NumberInitialization::NumberInitialization()
{
cout<<"Default constructor calling"<<endl;
x=1;
y=2;
cout<<"x="<<x<<endl;
cout<<"y="<<y<<endl;
}
NumberInitialization::~NumberInitialization()
{
cout<<"destructor calling"<<endl;
x=0;
y=0;
cout<<"x="<<x<<endl;
cout<<"y="<<y<<endl;
}
int main()
{
 NumberInitialization n1;
 cout<<"Program Over\n";
 return 0;
}
```

### 输出：

```
Default constructor calling
x=1
y=2
Program Over
destructor calling
x=0
y=0
```

如果对象是局部非静态变量，则在定义该对象的函数即将终止时调用析构函数。但是，如果对象是静态全局变量，则在程序终止前调用析构函数。此外，当使用 exit() 函数调用中断程序时，会为当时退出的所有对象调用析构函数。

![](img/f9857ae7ef08568f471b41c07cb64954_120_0.png)

但是，析构函数不需要显式调用，因为系统会在对象超出作用域时自动调用它。

## 析构函数具有以下特征：

- 析构函数的名称必须与其类名相同
- 析构函数在类声明中应具有公共访问权限
- 析构函数没有返回类型，因此无法返回值
- 析构函数可以是虚函数
- 每个类中只能有一个析构函数。这是因为只有一种销毁对象的方式
- 析构函数不接受参数，因此无法重载

您可以使用类的构造函数通过 new 运算符分配内存，并使用类的析构函数通过 delete 运算符释放内存。列表 56 显示了一个类，其中构造函数和析构函数分别使用 new 和 delete 运算符（您可以在光盘的 code\chapter 2 文件夹中的 ConsDes_NewDelete.cpp 文件中找到此示例）。

### 列表 56：在类的构造函数和析构函数中使用 new 和 delete 运算符

```cpp
#include<iostream.h>
#include<string.h>

class String
{
    char *str;
    int strlen;
    public:
    String();
    String(char*);
    ~String();
};
String::String()
{
    strlen=0;str=new char[strlen + 1];
    str[0]='\0';
    cout<<"default constructor calling : "<<str<<endl;
}
String::String(char *s)
{
    strlen=strlen(s);
    str=new char[strlen+1];
    strcpy(str,s);
    cout<<"Parameterized constructor calling : "<<str<<endl;
}
String::~String()
{
    delete str;
    cout<<"Destructor calling : "<<"object deleted"<<endl;
}
void main()
{
    String s1("object 1"),s2("object 2"),s3;
}
```

### 输出：

```
Parameterized constructor calling : object 1
Parameterized constructor calling : object 2
Default constructor calling :
Destructor calling : object deleted
Destructor calling : object deleted
Destructor calling : object deleted
```

在列表 56 中，String 是一个类，其中包含 str 变量，该变量是指针类型的字符变量。在 String 类中，您声明了以下内容：

- `String()`：表示使用 new 运算符向 str 变量分配内存的默认构造函数
- `String(char *s)`：表示使用 new 运算符向 str 变量分配内存的参数化构造函数
- `~String()`：表示使用 delete 运算符从 str 变量释放内存的析构函数

在 main() 函数中，创建了 String 类的三个对象 object1、object2 和 object3。object1 和 object2 调用 String(char *) 构造函数及其相应消息。但是，object3 调用 String(char) 构造函数且不显示 str 变量中存储的任何字符串。String() 析构函数被调用三次，分别对应 String 类的每个对象。

现在让我们解释如何全局调用类的构造函数和析构函数。

## 全局调用构造函数和析构函数

类的对象可以通过全局变量在程序中定义为全局对象。全局对象在进入 main() 函数之前创建，并在 main() 函数退出后销毁。全局对象的这种创建和销毁是通过调用全局构造函数和全局析构函数来完成的。列表 57 显示了如何调用全局构造函数和全局析构函数（您可以在光盘的 code/chapter 2 文件夹中的 GlobalConstDes.cpp 文件中找到此示例）：

### 列表 57：全局调用类的构造函数和析构函数

```cpp
#include<iostream.h>
class ConsDescall
{
public:
ConsDescall()
{
cout<<"constructor called"<<endl;
}
~ConsDescall()
{
cout<<"Destructor called"<<endl;
}
};
ConsDescall o1;
int main()
{
cout<<"Main begins"<<endl;
ConsDescall o2;
{
cout<<"inner block begins"<<endl;
ConsDescall o3;
cout<<"Inner block ends"<<endl;
}
cout<<"Main ends"<<endl;
return 0;
}
```

### 输出：

```
Constructor called
Main begins
Constructor called
Inner block begins
Constructor called
Inner block ends
Destructor called
Main ends
```




析构函数已调用
析构函数已调用

在清单57中，通过创建ConsDesCall类的各种实例来调用构造函数和析构函数的顺序，说明如下：

对象o1具有全局作用域，其构造函数在main()函数执行开始之前执行。对象o2具有函数或局部作用域，其构造函数在main()函数执行开始之后执行。对象o3具有块作用域，其构造函数在内部块执行开始之后执行。当内部块执行结束时，调用o3对象的析构函数。当main()函数执行结束时，调用o2对象的析构函数。当程序结束时，调用o1对象的析构函数，因为该对象被声明为全局变量。

让我们在下一节中探讨友元函数和友元类的概念。

## 2.6 使用友元函数和友元类

如前所述，类的私有成员不能从类外部访问。但是，有时程序员需要创建两个或多个类来共享一个函数，该函数可以访问这些类的私有成员。为了允许访问类的非公共成员，需要使用friend关键字。将非成员函数或类声明为友元的过程称为友元机制。

现在让我们看看在以下标题下如何声明友元函数或类：

- 定义友元函数
- 创建作为两个类之间桥梁的友元函数
- 创建友元类

### 定义友元函数

在类外部定义但仍可访问类私有成员的函数称为友元函数。一般来说，非成员函数不能访问类的私有数据。但是，任何非成员函数都可以被类声明为友元，以便该函数可以直接访问类对象的私有变量和方法。清单58展示了如何在SimpleFriend.cpp文件中声明和使用友元函数（您可以在CD的code/chapter 2文件夹中找到SimpleFriend.cpp文件）。

### 清单58：声明和使用友元函数

```cpp
#include<iostream.h>
class Calculate
{
int x,y;
public:
void readData()
{
cout<<"Enter any two numbers"<<endl;
cin>>x>>y;
}
friend void add(Calculate c);
};

void add(Calculate cal)
{
 cout<<"The sum of two numbers is:"<<cal.x+cal.y<<endl;
}
int main()
{
 Calculate calc;
 calc.readData();
 add(calc);
 return 0;
}
```

### 输出：

```
Enter any two numbers
37
82
The sum of two numbers is:119
```

在清单58中，add(Calculate c)是一个全局非成员函数，已被声明为Calculate类的友元。声明友元函数时，其声明应以friend关键字开头。add()函数在程序的其他位置定义为普通C++函数。请注意，在定义add()友元函数时，不需要使用friend关键字或作用域解析运算符。一个函数可以在多个类中声明为友元函数。友元函数虽然不是成员函数，但拥有完全访问类私有成员的权限。

一个类的成员函数可以是另一个类的友元函数。此类成员函数通过使用作用域解析运算符定义，如以下代码片段所示：

```cpp
class A
{
 .
 .
 .
 int display(C);
 };
 class B
 {
 .
 .
 friend int A::display(c);
 .
 .
 };
```

在前面的代码片段中，display(c)函数是类A的成员和类B的友元。

友元函数的一些属性如下：

- 友元函数不在声明其为友元的类的作用域内。这意味着友元函数可以在类的任何位置（public、protected或private部分）声明。
- 由于友元函数不在类的作用域内，不能使用该类的对象来调用它们。
- 友元函数可以像其他普通函数一样调用，无需对象的帮助。
- 与成员函数不同，友元函数不能直接访问成员名称，而必须对每个成员名称使用对象名和点成员运算符。
- 通常，友元函数以对象作为参数。
- 友元函数是类的非成员，因此不获得this指针。

一个类的友元函数也可以是一个或多个其他类的友元，这种类型的友元函数称为全局函数。

让我们在下一节中讨论友元函数如何作为两个类之间的桥梁。

### 创建作为两个类之间桥梁的友元函数

友元函数可以作为两个或多个类之间的桥梁。被声明为两个类友元的函数可以访问这些类的私有数据成员。清单59展示了FriendOfTwoClasses.cpp文件中作为两个类友元的函数（您可以在CD的code\chapter 2文件夹中找到FriendOfTwoClasses.cpp文件）：

- 清单59：创建作为两个类友元的函数

```cpp
#include<iostream.h>

class Time; //Creating a prototype of a class
class Date
{
int day, month, year;
public:
void setvalue(int a, int b, int c)
{
day=a;
month=b;
year=c;
}
friend void displayDateTime(Date,Time); //Creating prototype of a friend function;
};
class Time
{
int sec;
public:
void setvalue(int s)
{
sec=s;
}
friend void displayDateTime(Date,Time);
//Creating prototype of a friend function
};
void displayDateTime(Date dt,Time tm)
//defining the friend function
{
int hour=tm.sec/3600;
int min=(tm.sec%3600)/60;
cout<<"Date : "<<dt.day<<" / "<<dt.month<<" / "<<dt.year<<endl;
cout<<"Time : "<<hour<<" : "<<min<<endl;
}
void main()
{
Date d;
Time t;
d.setvalue(14,05,2009);
t.setvalue(14000);
displayDateTime(d,t);
}
```

### 输出：

Date : 14 / 5 / 2009
Time : 3 : 53

在清单59中，创建了两个类，即Date和Time。displayDateTime()函数被声明为Date和Time类的友元函数。该函数在类的边界之外定义。请注意，在定义Date类之前声明了Time类的原型。声明Time类的原型，是因为在Date类的displayDateTime()函数声明中传递了该类的前向引用。请注意，类的前向引用是指在定义类之前使用它。当C++编译器发现这种前向引用时，会生成语法错误。因此，必须在displayDateTime()友元函数中使用Time类的引用之前声明其原型。

让我们在下一节中学习如何创建友元类。

### 创建友元类

在C++中，一个类也可以被声明为另一个类的友元。当将一个类创建为另一个类的友元时，友元类的所有成员函数都成为另一个类的友元。清单60展示了如何在FriendClass.cpp文件中创建和使用友元类（您可以在CD的code/chapter 2文件夹中找到FriendClass.cpp文件）。

### 清单60：将一个类创建为另一个类的友元

```cpp
#include<iostream.h>
class Distance
{
float x;
int convertToKm(float y)
{
return y/1000;
}
friend class Length;
};
class Length
{
public:
void display()
{
Distance a1;
cout<<"Enter length in meters"<<endl;
cin>>a1.x;
cout<<"Distance in kilometers is:"<<a1.convertToKm(a1.x)<<endl;
};
int main()
{
Length len;
len.display();
return 0;
}
```

### 输出：

Enter length in meters
3477
Distance in kilometers is:3

在清单60中，Length类是Distance类的友元类。因此，可以从Length类访问Distance类的所有成员，如清单60的输出所示。

> 友元函数和友元类的一个重要属性是它们不具有传递性。除非明确指定，否则友元的名称不被视为友元。

让我们在下一节中理解继承、基类和派生类的概念。

## 2.7 使用基类和派生类

从另一个类继承或派生特征的类称为**派生类**或**子类**，而它所源自的类称为**基类**或**超类**。基类也称为超类，派生类也称为子类。

继承使您能够在新的C++程序中重用现有程序的代码。如果现有程序不能满足新项目的要求，您也可以修改现有程序的代码。

在C++中，当从基类派生一个类时，基类通过使用访问说明符来指定，该说明符是以下关键字之一：

- public
- protected
- private

基于访问说明符，C++中有三种派生类型，包括私有派生、保护派生和公有派生。访问说明符出现在基类名称之前，且仅适用于该基类。访问说明符控制基类成员在派生类中的可访问性或可见性。如果使用**虚拟**关键字指定基类的名称，则该基类称为虚拟基类。您还可以从多个基类继承一个类，用逗号分隔。这种继承称为多重继承。




派生类的实例包含基类的大部分特性。因此，派生类可能包含比其基类更大的一组特性。派生类可以修改从基类继承的某些或全部特性。图 2 显示了基类（Car）和派生类（Maruti Zen）之间的关系：

![](img/f9857ae7ef08568f471b41c07cb64954_128_0.png)

### 图 2：显示基类与派生类之间的关系

在图 2 中，派生类 Maruti Zen 继承了基类 Car 的各种特性，例如 no_of_tyres、steering 和 no_of_lights，同时还拥有自己的特性，例如 autolock 和 ac。图 2 中的箭头表示继承的方向；也就是说，Car 是基类，Maruti Zen 是派生类。从派生类指向基类的箭头方向表示派生类可以访问基类的特性；反之则不行。

在 C++ 中创建和使用基类及派生类的一些优势如下：

- 减少代码冗余，因为代码位于同一位置，即基类中。
- 使您能够轻松维护源代码。这是因为对基类所做的任何更改都会自动反映在其派生类的行为中；因为这些类会自动继承新行为。
- 通过向派生类添加函数来扩展基类（或现有类）的功能。

在 C++ 中，从现有类（或基类）继承新类（或派生类）的基本语法如下：

```
class <BaseClass>
{
    ...
};
class <DerivedClass> : <access_specifier> <BaseClass>
{
    ...
};
```

在上述语法中，基类和派生类前面都有 `class` 关键字。派生类的声明是在派生类名称后指定基类名称和访问说明符。派生类名称后跟冒号 (:) 符号。访问说明符（`public`、`private` 或 `protected`）指示派生或继承的类型。

以下代码片段显示了派生类和基类的示例：

```
class Dog : public Mammal
```

在上述代码片段中，Dog 是指从基类 Mammal 派生的派生类。

必须在从基类继承派生类之前声明基类；否则，会出现编译错误。

继承原理在多种现代编程语言中都可用，并且每种语言的处理方式略有不同。C++ 允许您在派生类中继承基类的全部或部分成员。您可以在派生类中修改基类的成员，或者如果基类中没有某些功能，可以添加新成员。清单 61 显示了 SimpleInheritanceProgram.cpp 文件中的继承示例（您可以在光盘的 code/chapter 2 文件夹中找到 SimpleInheritanceProgram.cpp 文件）：

### 清单 61：显示继承的简单程序

```
#include<iostream.h>

class Vehicle {
    protected:
    int wheels;
    float weight;
    public:
    void initialize(int in_wheels, float in_weight)
    {
        /* initialize to any data desired */
        wheels = in_wheels;
        weight = in_weight;
    }
    int get_wheels(void)
    {
        /* get the number of wheels of this vehicle */
        return wheels;
    }
    float get_weight(void)
    {
        /* return the weight of this vehicle */
        return weight;
    }
    float wheel_loading(void)
    {
        /* return the weight on each wheel */
        return weight/wheels;
    }
};
class Car : public Vehicle {
    int passenger_load;
public:
void initialize(int in_wheels, float in_weight, int people = 4)
{
    passenger_load = people;
    wheels = in_wheels;
    weight = in_weight;
}
int passengers(void)
{
    return passenger_load;
};
int main()
{
    Vehicle autoobj;
    autoobj.initialize(3, 2000.0);
    cout << "The auto rickshaw has " << autoobj.get_wheels() << " wheel.\n";
    cout << "The auto rickshaw's wheel loading is " << autoobj.wheel_loading()
    << " pounds on the\nsingle tyre.\n";
    cout << "The auto rickshaw weighs " << autoobj.get_weight() << " "
    << "pounds.\n";
    Car marutizen;
    marutizen.initialize(4, 3500.0, 5);
    cout << "The Maruti Zen carries " << marutizen.passengers() << " "
    << "passengers.\n";
    cout << "The Maruti Zen weighs " << marutizen.get_weight() << " "
    << "pounds.\n";
    cout << "The Maruti Zen's wheel loading is " << marutizen.wheel_loading()
    << " pounds per tyre.\n";
    return 0;
}
```

### 输出：

```
The auto rickshaw has 3 wheel.
The auto rickshaw's wheel loading is 666.666687 pounds on the single tyre.
The auto rickshaw weighs 2000 pounds.
The Maruti Zen carries 5 passengers.
The Maruti Zen weighs 3500 pounds.
The Maruti Zen's wheel loading is 875 pounds per tyre.
```

在清单 61 中，Vehicle 是基类，Car 是 Vehicle 类的派生类。派生的 Car 类包含 Vehicle 基类中包含的所有信息，例如车辆重量和轮子数量，以及其自身的信息，例如乘客载荷。

虽然 Vehicle 基类可用于声明卡车、汽车、自行车或任何其他车辆等对象，但 Car 类只能用于声明 Car 类型的对象，例如 Maruti Zen、Santro 和 Tata Indica。因此，Car 类比 Vehicle 类更具限制性和特定性，而 Vehicle 类比 Car 类更通用。

让我们在下一节中了解继承的形式。

## 2.8 解释继承的形式

在继承中，派生类本身也可以是基类，其他类可以从中派生。此过程允许代码重用。可相互派生的类数量没有特定限制。此外，可以从单个基类继承多个类。因此，根据基类的层级以及基类和派生类的数量，继承分为以下形式：

- 单继承
- 多级继承
- 层次继承
- 多重继承
- 混合继承

让我们在以下各节中逐一讨论这些形式，从单继承开始。

### 单继承

从一个基类继承派生类的继承形式称为单继承。图 3 显示了简单继承的示例：

![](img/f9857ae7ef08568f471b41c07cb64954_131_0.png)

### 图 3：显示单继承

清单 62 显示了 SingleInheritance.cpp 文件中的单继承示例（您可以在光盘的 code\\chapter 2 文件夹中找到 SingleInheritance.cpp 文件）：

### 清单 62：实现单继承

```
#include<iostream.h>
class A
{
protected:
int a;
};
class B:public A
{
int b;
public:
void display()
{
a=10;
b=20;
cout<<"Base class variable calling"<<endl;
cout<<"Value in variable a="<<a<<endl;
cout<<"Derive class variable calling"<<endl;
cout<<"Value in variable b="<<b<<endl;
}
};
int main()
{
B obj;
obj.display();
return 0;
}
```

### 输出：

Base class variable calling
Value in variable a=10
Derive class variable calling
Value in variable b=20

在清单 62 中，类 B 是从类 A 继承的唯一类。A 类具有一个名为 a 的受保护变量；而 B 类具有一个名为 b 的私有变量和一个名为 display() 的公共函数。在 main() 函数中，创建了类 B 的一个对象 obj，它调用 display() 函数。

让我们在下一节中了解多级继承。

### 多级继承

一种继承形式是：派生类从基类继承，而同一基类又从另一个基类继承或派生，这称为多级继承。图 4 显示了多级继承：

![](img/f9857ae7ef08568f471b41c07cb64954_132_0.png)

### 图 4：显示多级继承

在图 4 中，类 A 是类 B 的基类，而类 B 又是类 C 的基类。清单 63 显示了 MultilevelInheritance.cpp 文件中的多级继承示例（您可以在光盘的 code/chapter 2 文件夹中找到 MultilevelInheritance.cpp 文件）：



## 列表 63：实现多级继承

```cpp
#include<iostream.h>
class A
{
protected:
    int a;
};
class B: public A
{
protected:
    int b;
public:
    void display()
    {
        a=10;
        b=20;
        cout<<"Class B Display method"<<endl;
        cout<<"Class A variable calling"<<endl;
        cout<<"Value in variable a="<<a<<endl;
        cout<<"Value in variable b="<<b<<endl;
    }
};
class C: public B
{
protected:
    int c;
public:
    void display()
    {
        a=10;
        b=20;
        c=30;
        B::display();
        cout<<"Class C Display method"<<endl;
        cout<<"Class A variable calling"<<endl;
        cout<<"Value in variable a="<<a<<endl;
        cout<<"Value in variable b="<<b<<endl;
        cout<<"Value in variable c="<<c<<endl;
    }
};
int main()
{
    C object;
    object.display();
    return 0;
}
```

### 输出：

```
Class B Display method
Class A variable calling
Value in variable a=10
Class B variable calling
Value in variable b=20
Class C Display method
Class A variable calling
Value in variable a=10
Class B variable calling
Value in variable b=20
Class C variable calling
Value in variable c=30
```

在列表 63 中，创建了三个类 A、B 和 C。类 B 继承自类 A，类 C 继承自类 B。这意味着类 C 是类 A 的派生类，同时它也是类 C 的基类。类 A 有一个受保护变量 a，类 B 有一个受保护变量 b。变量 a 和 b 均在类 B 的 display() 函数中初始化并显示。然后，类 C 的 display() 函数显式调用类 B 的 display() 函数，并具有自己的附加功能。最后，在 main() 函数中，类 C 的对象调用其自身类以及类 B 的 display() 函数。

需要注意的是，在多级继承中，基类和派生类构造函数的调用顺序是从基类到派生类，而析构函数的顺序则是从派生类到基类。列表 64 显示了在 ConsDes_MultilevelInheritance.cpp 文件中多级继承里构造函数和析构函数的调用顺序（您可以在光盘的 code\chapter2 文件夹中找到 ConsDes_MultilevelInheritance.cpp 文件）。

## 列表 64：在多级继承中调用构造函数和析构函数

```cpp
#include<iostream.h>
class vehicle
{
public:
Vehicle()
{
cout<<"constructor of Vehicle class"<<endl;
}
~Vehicle()
{
cout<<"Destructor of Vehicle class"<<endl;
}
};
class Maruti: public Vehicle
{
public:
Maruti()
{
cout<<"Constructor of Maruti class"<<endl;
}
~Maruti()
{
cout<<"Destructor of Maruti class"<<endl;
}
};
class Car: public Maruti
{
public:
Car()
{
    cout<<"Constructor of Car class"<<endl;
}
~Car()
{
    cout<<"Destructor of Car class"<<endl;
}
};
int main()
{
    Car zen;
    cout<<"Main program is here"<<endl;
    return 0;
}
```

### 输出：

```
Constructor of Vehicle class
Constructor of Maruti class
Constructor of Car class
Main program is here
Destructor of Car class
Destructor of Maruti class
Destructor of Vehicle class
```

在列表 64 中，Car 类的对象 zen 首先调用基类（即 Vehicle 类）的构造函数，然后调用 Maruti 类和 Car 类的构造函数。然而，析构函数的调用顺序是相反的，即首先调用 Car 类的析构函数，接着调用 Maruti 类的析构函数，最后调用 Vehicle 类的析构函数。

让我们在下一小节中了解多重继承。

## 多重继承

一种派生类从两个或多个基类继承的形式称为多重继承。图 5 显示了多重继承的示例：

![](img/f9857ae7ef08568f471b41c07cb64954_135_0.png)

图 5：显示多重继承

在图 5 中，类 C 从两个基类 A 和 B 继承。
列表 65 显示了 MultipleInheritance.cpp 文件中的多重继承示例（您可以在光盘的 code/chapter 2 文件夹中找到 MultipleInheritance.cpp 文件）：

## 列表 65：实现多重继承

```cpp
#include<iostream.h>
class A
{
protected:
int a;
};
class B
{
protected:
int b;
};
class C: public A, public B
{
protected:
int c;
public:
void display()
{
a=10;
b=20;
c=30;
cout<<endl<<"Class C Display method"<<endl;
cout<<"Class A variable calling"<<endl;
cout<<"Value in variable a="<<a<<endl;
cout<<"Class B variable calling"<<endl;
cout<<"Value in variable b="<<b<<endl;
cout<<"Class C variable calling"<<endl;
cout<<"Value in variable c="<<c<<endl;
}
};
int main()
{
C object;
object.display();
return 0;
}
```

### 输出：

```
Class C display method
Class A variable calling
Value in variable a=10
Class B variable calling
Value in variable b=20
Class C variable calling
Value in variable c=30
```

在列表 65 中，A 和 B 是 C 类的基类。A 类和 B 类的成员变量 a 和 b 分别被类 C 继承。在 main() 函数中，C 类的对象调用 C 类的 display() 函数。

当一个类从多个基类继承时，派生类的对象会按照从基类到派生类的顺序调用基类及其自身类的构造函数。列表 66 显示了在 ConsOrder_MultipleInheritance.cpp 文件中多重继承里构造函数的调用顺序（您可以在光盘的 code/chapter 2 文件夹中找到 ConsOrder_MultipleInheritance.cpp 文件）：

## 列表 66：在多重继承中调用构造函数

```cpp
#include<iostream.h>
class A
{
public:
A()
{
cout<<"Default Constructor of A class"<<endl;
}
~A()
{
cout<<"Destructor of A class"<<endl;
}
};
class B
{
public:
B()
{
cout<<"Default Constructor of B class"<<endl;
}
~B()
{
cout<<"Destructor of B class"<<endl;
}
};
class C: public A, public B
{
public:
C()
{
cout<<"Default Constructor of C class"<<endl;
}
~C()
{
cout<<"Destructor of C class"<<endl;
}
};
int main()
{
C obj;
cout<<"Main Program"<<endl;
return 0;
}
```

### 输出：

```
Default Constructor of A class
Default Constructor of B class
Default Constructor of C class
Main Program
Destructor of C class
Destructor of B class
Destructor of A class
```

在列表 66 中，创建了三个类 A、B 和 C。每个类都有自己的默认构造函数和析构函数一对。类 C 从 A 和 B 基类派生。C 类的对象 obj 按继承顺序调用所有类的构造函数，即先调用类 A 的构造函数，然后调用类 B 的构造函数，最后调用类 C 的构造函数。然而，这些类的析构函数按相反顺序调用，即从派生类到基类。

需要注意的是，更改继承顺序会影响构造函数和析构函数的调用顺序。列表 67 显示了在 ConsOrderAffectInheritance.cpp 文件中更改继承顺序时构造函数调用顺序受到的影响（您可以在光盘的 code\chapter 2 文件夹中找到 ConsOrderAffectInheritance.cpp 文件）：

## 列表 67：修改继承顺序

```cpp
#include<iostream.h>

class A
{
public:
A()
{
cout<<"Default Constructor of A class"<<endl;
}
~A()
{
cout<<"Destructor of A class"<<endl;
}
};

class B
{
public:
B()
{
cout<<"Default Constructor of B class"<<endl;
}
~B()
{
cout<<"Destructor of B class"<<endl;
}
};

class C: public B, public A
//order of inheritance is changed
{
public:
C()
{
cout<<"Default Constructor of C class"<<endl;
}
~C()
{
cout<<"Destructor of class C"<<endl;
}
};
int main()
{
    C obj;
    cout<<"Main Program"<<endl;
    return 0;
}
```

### 输出：

```
Default Constructor of B class
Default Constructor of A class
Default Constructor of C class
Main Program
Destructor of C class
Destructor of A class
Destructor of B class
```

在列表 67 中，A 和 B 是类 C 的基类。但是，继承顺序与列表 66 不同，即类 C 首先从 B 类继承，然后从 A 类继承，如以下代码片段所示：

```
class C: public B, public A
{
};
```

更改后的继承顺序也影响所有三个类（A、B 和 C）的构造函数和析构函数调用顺序。现在，在 main() 函数中，类 C 的对象首先调用类 B 的构造函数，然后调用类 A 的构造函数，最后调用类 C 的构造函数。然而，析构函数按相反顺序调用，即首先调用类 C 的析构函数，然后调用类 A 的析构函数，最后调用类 B 的析构函数。

当多重继承中的基类带有参数的构造函数时会发生什么？在这种情况下，派生类会显式调用基类构造函数。列表 68 显示了在 ExplicitInvokeBaseCons.cpp 文件中多重继承里基类构造函数的显式调用（您可以在光盘的 code\chapter 2 文件夹中找到 ExplicitInvokeBaseCons.cpp 文件）：

## 列表 68：在多重继承中显式调用基类构造函数

```cpp
#include<iostream.h>
class A
{
public:
A()
{
cout<<"Default Constructor of A class"<<endl;
}
A(int a)
{
cout<<"Parameterized constructor of A class, storing the value of a"<<a<<endl;
```



```cpp
};
class B
{
public:
B()
{
cout<<"Default Constructor of B class"<<endl;
}
};
class C:public A, public B
{
public:
C()
{
cout<<"Default Constructor of C class"<<endl;
}
C(int c):A(c),B()
{
cout<<"Parameterized constructor of C class, storing the value of c="<<c<<endl;
}
};
int main()
{
C obj(10);
return 0;
}
```

```
Output:
Parameterized constructor of A class, storing the value of a=10
Default Constructor of B class
Parameterized constructor of class C, storing the value of c=10
```

在清单68中，A和B是类C的基类。类A有两个构造函数，A()和A(int a)，类B有一个默认构造函数，即B()，类C有一个默认构造函数C()，以及一个参数化构造函数C(int c):A(c),B()，它显式地将参数传递给A和B类的构造函数。以下代码片段显示了类C的参数化构造函数：

```cpp
C(int c) : A(c),B()
{
}
```

在前面的代码片段中，类C的参数化构造函数显式地调用基类构造函数。因此，类C的obj对象按以下顺序调用所有类的构造函数：类A的参数化构造函数，然后是类B的默认构造函数，最后是类C的参数化构造函数。

需要注意的是，如果更改基类构造函数的显式声明顺序，如给定代码片段所示，结果不会改变：

```cpp
C(int c) : B(), A(c)
{
}
```

结果不变的原因是，在多重继承中，构造函数调用的顺序取决于继承的顺序，如以下代码片段所示：

```cpp
class C : public A, public B
{
};
```

这种继承顺序会调用基类和派生类的构造函数，尽管派生类显式调用基类的顺序可能不同。

让我们在下一小节中了解层次继承。

## 层次继承

一种由两个或多个派生类从一个基类继承的继承形式称为层次继承。图6显示了层次继承：

![](img/f9857ae7ef08568f471b41c07cb64954_141_0.png)

## 图6：显示层次继承

在图6中，类A是类B和类C的基类。

清单69在HierarchicalInheritance.cpp文件中展示了层次继承的示例（您可以在CD的code\chapter 2文件夹中找到HierarchicalInheritance.cpp文件）：

## 清单69：展示层次继承

```cpp
#include<iostream.h>
class A
{
protected:
int a;
};
class B:public A
{
protected:
    int b;
public:
    void display()
    {
        a=10;
        b=20;
        cout<<"Class B Display method"<<endl;
        cout<<"Class A variable calling"<<endl;
        cout<<"Value in variable a="<<a<<endl;
        cout<<"Class B variable calling"<<endl;
        cout<<"Value in variable b="<<b<<endl;
    }
};
class C:public A
{
protected:
    int c;
public:
    void display()
    {
        a=10;
        c=30;
        cout<<"Class C Display method"<<endl;
        cout<<"Class A variable calling"<<endl;
        cout<<"Value in variable a="<<a<<endl;
        cout<<"Class C variable calling"<<endl;
        cout<<"Value in variable c="<<c<<endl;
    }
};
class D:public A
{
protected:
    int d;
public:
    void display()
    {
        a=10;
        d=40;
        cout<<"Class D display method"<<endl;
        cout<<"Class A variable calling"<<endl;
        cout<<"Value in variable a="<<a<<endl;
        cout<<"Class D variable calling"<<endl;
        cout<<"Value in variable d="<<d<<endl;
    }
};
int main()
{
    B object1;
    object1.display();
    B object2;
    object2.display();
    D object3;
    object3.display();
    return 0;
}
```

## 输出：

```
Class B Display method
Class A variable calling
Value in variable a=10
Class B variable calling
Value in variable b=20

Class C Display method
Class A variable calling
Value in variable a=10
Class C variable calling
Value in variable c=30

Class D Display method
Class A variable calling
Value in variable a=10
Class D variable calling
Value in variable d=40
```

在清单69中，类A被三个类B、C和D继承。在main()函数中，创建了类B、C和D的对象object1、object2和object3。然后，object1对象调用类B的display()函数。同样，object2和object3对象分别调用类C和类D的display()函数。

让我们在下一小节中了解混合继承。

## 混合继承

混合继承是多种继承类型的组合。图7显示了混合继承的示例：

![](img/f9857ae7ef08568f471b41c07cb64954_143_0.png)

### 图7：显示混合继承

在图7中，类H从类C、E、F和G继承。在图7中，类A、B和C显示多级继承，而类D、E和F显示层次继承。清单70在HybridInheritance.cpp文件中展示了混合继承的示例（您可以在CD的code\chapter 2文件夹中找到HybridInheritance.cpp文件）：

## 清单70：实现混合继承

```cpp
#include<iostream.h>

class MumbaiUniversity
{
public:
MumbaiUniversity()
{
cout<<"Mumbai University constructor calling"<<endl;
}
~MumbaiUniversity()
{
cout<<"Mumbai University destructor calling"<<endl;
}
};
class DelhiUniversity
{
public:
DelhiUniversity()
{
cout<<"Delhi University constructor calling"<<endl;
}
~DelhiUniversity()
{
cout<<"Delhi University destructor calling"<<endl;
}
};
class College:public DelhiUniversity
{
public:
College()
{
cout<<"College constructor calling"<<endl;
}
~College()
{
cout<<"College destructor calling"<<endl;
}
};
class MorningCollege:public College
{
public:
MorningCollege()
{
cout<<"Morning college constructor calling"<<endl;
}
~MorningCollege()
{
cout<<"Morning college destructor calling"<<endl;
}
};
class EveningCollege:public College
{
 public:
 EveningCollege()
 {
 cout<<"Evening College constructor calling"<<endl;
 }
 ~EveningCollege()
 {
 cout<<"Evening College destructor calling"<<endl;
 }
 };
 class Correspondence:public DelhiUniversity
 {
 public:
 Correspondence()
 {
 cout<<"Correspondence constructor calling"<<endl;
 }
 ~Correspondence()
 {
 cout<<"Correspondence destructor calling"<<endl;
 }
 };
 class External:public DelhiUniversity
 {
 public:
 External()
 {
 cout<<"External constructor calling"<<endl;
 }
 ~External()
 {
 cout<<"External destructor calling"<<endl;
 }
 };
 class Student:public MumbaiUniversity,public MorningCollege,public EveningCollege,public External,public Correspondence
 {
 char name[5];
 char id[10];
 int marks;
 public:
 Student()
 {
 cout<<"Student constructor calling"<<endl;
 }
 ~Student()
 {
 cout<<"Student destructor calling"<<endl;
 }
 void acceptData()
 {
 cout<<"Accepting Student Details"<<endl;
 cout<<"Enter student id"<<endl;
 cin>>id;
 cout<<"Enter student name"<<endl;
 cin>>name;
 cout<<"Enter student marks"<<endl;
 cin>>marks;
 }
 void displayData()
 {
     cout<<"Showing Student Details"<<endl;
     cout<<"Id: "<<id<<endl;
     cout<<"Name: "<<name<<endl;
     cout<<"Marks: "<<marks<<endl;
 }
 };
int main()
{
    Student s;
    s.acceptData();
    s.displayData();
    return 0;
}
```

## 输出：

```
Mumbai University constructor calling
Delhi University constructor calling
College constructor calling
Morning College constructor calling
Delhi University constructor calling
College constructor calling
Evening College constructor calling
Delhi University constructor calling
External constructor calling
Delhi University constructor calling
College constructor calling
Student constructor calling
Accepting Student Details
Enter student id
101
Enter student name
Shilpa
Enter student marks
87
Showing Student Details
Id: 101
Name: Shilpa
Marks: 87
Student destructor calling
Correspondence destructor calling
Delhi University destructor calling
External destructor calling
Delhi University destructor calling
Evening College destructor calling
College destructor calling
Delhi University destructor calling
Morning College destructor calling
College destructor calling
Delhi University destructor calling
Mumbai University destructor calling
```





在清单70中，College、External 和 Correspondence 类继承自 DelhiUniversity 类，MorningCollege 和 EveningCollege 类继承自 College 类。请注意，MumbaiUniversity 类不是这些类中任何一个类的基类或派生类，而是一个独立的类。Student 类派生自 MumbaiUniversity、MorningCollege、EveningCollege、External 和 Correspondence 类（顺序相同）。每个类都有自己的构造函数和析构函数一对。派生类 Student 有两个成员函数，acceptData() 和 displayData()。此外，在 main() 函数中，Student 类的 s 对象按照这些类的继承顺序调用所有类的构造函数、析构函数和函数。让我们在下一小节中学习如何创建和使用指向对象的指针。

## 2.9 创建和使用指向对象的指针

在 C++ 中，可以通过函数重载、运算符重载以及使用虚函数的动态绑定来实现多态性。动态绑定是动态多态性概念的实际实现。在解释动态绑定之前，让我们先解释多态性和动态多态性。某事物以多种形式出现的现象称为多态性。多态性可以细分为两种形式：静态多态性和动态多态性。本节重点介绍动态多态性，它在 C++ 中应用于派生类重写基类中声明的函数时。

动态多态性是指实体根据其将被使用的角色或上下文而改变其形式。这个概念可以类比为变色龙在不同情况下改变其颜色。当一个函数在运行时存在多种形式时，据说它表现出动态多态性。C++ 编译器在运行时将函数调用与正确的函数定义匹配的过程称为动态绑定。然而，要实现动态绑定，虚函数的概念很重要。您将在本章的下一节中了解虚函数。

在 C++ 编程中，您还可以创建类的指针类型对象。指针是存储另一个变量内存地址的变量。您还可以获取指针所引用的值。获取指针所引用的值的过程称为解引用指针。您可以以创建结构变量的同样方式创建指向类对象的指针。创建类的指针对象的语法如下：

```
class Employee
{
public:
int x;
void employeeDetails()
{
...
}
};
void main()
{
Employee emp;					/*Creating a class object*/
Employee *ptremp;				/*Creating a pointer object of a class
type*/
ptremp=&emp;				/*Initializing pointer object with the
normal object of the class*/
(*ptremp).x; /*Accessing the data member of the class*/
(*ptremp).employeeDetails(); /*Invoking the member function of the class*/
}
```

在前面的代码片段中，ptremp 被声明为 Employee 类的指针对象。ptremp 对象使用 Employee 类的 emp 对象的引用进行初始化。Employee 类有两个公共类成员，即 x 变量和 employeeDetails() 函数。这些类成员通过使用 ptremp 指针对象来访问。* 符号用于获取 ptremp 指针对象所指向位置的实际数据，. 运算符用于访问 Employee 类的成员。请注意，在此上下文中，* 符号称为解引用运算符。解引用运算符用于检索指针所指向的对象。

初始化类类型指针对象的另一种方法是使用 new 运算符，如下面的代码片段所示：

```
class Employee
{
public:
int x;
void employeeDetails()
{
...
};
void main()
{
Employee *ptremp; /*Creating a pointer object of a class type*/
ptremp = new (Employee); /*Initializing pointer object with the new operator*/
ptremp->x; /*Accessing the data member of the class*/
ptremp->employeeDetails(); /*Invoking the data member function of the class*/
delete ptremp; /*releasing memory using the delete operator*/
}
```

在前面的代码片段中，ptremp 被声明为 Employee 类的指针对象。ptremp 指针对象在 new 运算符的帮助下进行初始化，并使用 delete 运算符进行销毁。对于指针，类成员是通过使用 -> 运算符而不是 . 运算符来访问的。然而，两个运算符执行相同的任务，仅在语法上有所不同。

清单 71 显示了在 PointerObject1.cpp 文件中创建类的指针对象的示例（您可以在 CD 的 code/chapter 2 文件夹中找到 PointerObject1.cpp 文件）：

### 清单 71：创建指针对象

```
#include<iostream.h>
class ABC
{
int num1;
//private data member
public:
int num2;
//public data member
void setvalue(int);
void displayvalue();
};
void ABC::setvalue(int p)
{
num1=p;
}
void ABC::displayvalue()
{
cout<<"num1 = "<<num1<<endl;
cout<<"num2 = "<<num2<<endl;
}
void main()
{
ABC obj, *ptr;
// Creating a pointer as well as a normal object
ptr=&obj;
//pointer object is assigned
ptr->setvalue(44);
num2=76;
ptr->displayvalue();
}
```

输出：
num1 = 44
num2 = 76

在清单 71 中，创建了 ABC 类，它具有一个私有成员 num1 和三个公共成员 num2、setValue() 和 displayValue()。setValue() 和 displayValue() 函数在 ABC 类之外使用 :: 运算符定义。在 main() 函数中，obj 和 ptr 分别是 ABC 类的普通对象和指针对象。obj 对象的引用被赋给 ptr 对象。-> 运算符用于访问成员 setValue() 和 num2，ABC 类的 displayValue() 函数通过使用 . 运算符来访问。

清单 72 显示了如何在 PointerObject2.cpp 文件中使用 new 和 delete 运算符初始化和销毁类的指针对象（您可以在 CD 的 code/chapter 2 文件夹中找到 PointerObject2.cpp 文件）：

### 清单 72：将 new 和 delete 运算符与指针对象一起使用

```
#include <iostream.h>
class ABC
{
int num1;
//private data member
public:
int num2;
//public data member
void setvalue(int);
void displayvalue();
};
void ABC::setvalue(int p)
{
num1=p;
}
void ABC::displayValue()
{
cout<<"\nnum1 = "<<num1<<endl;
cout<<"\nnum2 = "<<num2<<endl;
}
void main()
{
ABC *ptr;
// Creating a pointer object
ptr= new ABC();
//pointer object is assigned
ptr->setValue(44);
ptr->num2=76;
ptr->displayValue();
delete ptr;
}
```

输出：
num1 = 44
num2 = 76

在清单 72 中，创建了 ABC 类，它具有一个私有成员 num1 和三个公共成员 num2、setValue() 和 displayValue()。setValue() 和 displayValue() 函数在 ABC 类之外使用 :: 运算符定义。在 main() 函数中，ptr 被声明为 ABC 类的指针对象。ptr 对象使用 new 运算符通过类引用进行初始化。-> 运算符用于访问 ABC 类的 num2、setValue() 和 displayValue() 成员。最后，delete 运算符销毁 ptr 对象。让我们在下一节中学习如何使用虚函数实现动态多态性。

## 2.10 使用虚函数实现动态或晚期绑定

在某些情况下，当您在 C++ 中编写程序时，对象或指针的类型在编译时可能未知。例如，可能存在需要创建员工列表的要求。根据部门的请求和所需的员工类型，需要计算员工的净薪水。在这种情况下，员工数量及其部门不是固定的，这些值在执行时提供。这意味着，在这种情况下，函数与类的绑定是在运行时完成的，此过程称为动态绑定或晚期绑定。

您知道，在 C++ 中，指向基类的指针可以指向任何派生类的对象。例如，假设存在类 A 的一个指针对象。现在，此指针对象可以指向其子类 B 和 C 的对象，如下面的代码片段所示：

```
A *ptrobj;
ptrobj = new B;
ptrobj = new C;
```





在前面的代码片段中，请注意，虽然指针对于晚期绑定是必要的，但它们不足以实现它。这是因为，虽然基类指针可以用基类的派生类引用进行初始化，但基类指针始终调用基类的成员。清单 73 显示了使用基类指针的示例，该指针用派生类引用在 LateBinding.cpp 文件中初始化（您可以在 CD 的 code\chapter 2 文件夹中找到 LateBinding.cpp 文件）。

### 清单 73：使用派生类初始化基类指针

```
#include <iostream.h>

class A
{
public:
 void display()
 {
 cout << "Class A" << endl;
 }
};

class B: public A
{
public:
 void display()
 {
 cout << "Class B" << endl;
 }
};

class C: public A
{
public:
 void display()
 {
 cout << "Class C" << endl;
 }
};

int main()
{
 A *ptrObj;
 ptrObj = new B;
 ptrObj->display();
 ptrObj = new C;
 ptrObj->display();
 return 0;
}
```

输出：

Class A
Class A

在清单 73 中，编译器始终调用类 A 的成员函数，尽管 ptrObj 指向类 B 的对象。这是因为，在 ptrObj 指针声明时其内容未知，因此绑定在编译时进行。因此，仅使用基类指针不足以实现晚期绑定。

通过实现虚函数概念来确保晚期绑定。虚函数是在基类中声明为 virtual 并由派生类重新定义的函数。虚函数的声明始终由 virtual 关键字前置。函数被声明为 virtual 是因为其执行取决于上下文（即用于调用它的基类指针的内容），而在编译时这是未知的。

清单 74 显示了通过在 LateBinding_VirtualFunc.cpp 文件中声明虚函数来在类中实现晚期绑定（您可以在 CD 的 code/chapter 2 文件夹中找到 LateBinding_VirtualFunc.cpp 文件）：

### 清单 74：使用 virtual 函数实现晚期绑定

```
#include <iostream.h>

class A
{
public:
    virtual void display()
    {
        cout << "Class A" << endl;
    }
};

class B: public A
{
public:
    void display()
    {
        cout << "Class B" << endl;
    }
};

class C: public A
{
public:
    void display()
    {
        cout << "Class C" << endl;
    }
};

int main()
{
    A *ptrObj;
    PtrObj = new B;
    PtrObj->display();
    PtrObj = new C;
    PtrObj->display();
    return 0;
}
```

输出：
Class B
Class A

在清单 74 中，类 A 的 display() 成员函数是一个虚函数。当虚函数被继承时，其虚函数特性也被继承。函数的虚函数特性意味着该函数仅在概念上存在，并没有真实的存在。因此，虚函数是基类的一个成员函数，可能在派生类中被重新定义。此外，基类中的虚函数确保编译器调用相应派生类的重新定义的虚函数，即使您使用基类的指针或引用调用了该函数，只要该函数是在派生类对象上调用的。声明或继承虚函数的类称为多态类。

虚函数不能是全局或静态的，因为根据定义，虚函数是基类的成员函数，并依赖于特定对象来确定调用函数的哪个实现。您可以将虚函数声明为另一个类的友元。

请注意，当函数在基类中声明为 virtual 时，您可以直接使用 :: 运算符访问该函数。这是因为，:: 运算符抑制对派生类函数实现的调用，并调用在基类中定义的函数实现。

此外，如果您在派生类中未重写虚成员函数，则对该函数的调用将使用基类中定义的函数实现。清单 75 显示了如何通过使用 :: 运算符在 CallVirtualFuncBySRO.cpp 文件中调用基类的虚函数（您可以在 CD 的 code chapter 2 文件夹中找到 CallVirtualFuncBySRO.cpp 文件）。

### 清单 75：使用 :: 运算符调用基类的虚函数

```
#include <iostream.h>

class A
{
public:
virtual void display1()
{
cout << "Class A: Function display 1" << endl;
}
virtual void display2()
{
cout << "Class A: Function display 2" << endl;
}
};

class B: public A
{
public:
void display1()
{
cout << "Class B: Function display 1" << endl;
}
};

class C: public A
{
public:
void display1()
{
cout << "Class C: Function display 1" << endl;
}
void display2()
{
cout << "Class C: Function display 2" << endl;
}
};

int main()
{
A *ptrObj;
PtrObj = new B;
ptrObj->display1();
PtrObj->display2();
PtrObj = new C;
PtrObj->display1();
PtrObj->display2();
return 0;
}
```

输出：

```
Class B: Function display 1
Class A: Function display 2
Class C: Function display 1
Class A: Function display 2
```

在清单 75 中，类 A 有两个虚函数，display1() 和 display2()。虚函数 display1() 被派生类 B 和 C 重写，因为这两个类都有自己的 display1() 函数。但是，display2() 虚函数仅被派生类 C 重写。

现在，在 main() 函数中，创建了类 A 的 PtrObj 对象，该对象指向 B 类。PtrObj 对象调用类 B 的 display1() 函数和类 A 的 display2() 函数。这是因为类 B 没有自己的 display2() 函数定义。接下来，PtrObj 对象指向 C 类，然后它调用 C 类的 display1() 函数和 A 类的 display2() 函数，尽管 C 类有自己的 display2() 函数。这是因为指针对象通过使用 :: 运算符显式调用类 A 的 display2() 函数。

## 2.11 I/O 标志和格式化操作

在程序中，数据输入和输出是两个重要过程，分别用于接受输入详细信息并在处理这些详细信息后显示信息。输入和输出函数，例如 getchar()、putchar()、gets()、puts()、printf() 和 scanf() 定义在 stdio.h 头文件中，用于执行 I/O 操作。C++ 使用流来处理 I/O 操作。流用于维护来自文件、内存数组、键盘、控制台等的数据流。C++ 支持基于控制台的流处理和基于文件的流处理。流对象，例如 cin 和 cout 定义在 iostream.h 头文件中，并与基于控制台的输入和输出操作相关联。让我们讨论 I/O 函数，以向您提供有关 C++ 中如何实现 I/O 的基本知识。

以下代码片段展示了如何使用 getchar() 函数从用户处获取一个字符，并使用 putchar() 函数显示它：

```
char ch=getchar();
putchar(ch);
```

scanf() 和 printf() 函数用于程序中的基于控制台的 I/O 操作。scanf() 函数从键盘读取字符，并根据指定格式将其存储在变量中，这些格式称为格式说明符。scanf() 函数的语法如下：

```
scanf("%c%d", &ch, &i);
```

在上述语法中，从键盘接收的字符存储在变量 (ch, i) 中，对应于使用 & 运算符获得的变量地址。这些字符分别作为字符和整数值，根据指定格式 (%c 和 %d) 存储在 ch 和 i 变量中。表 19 列出了一些常用的格式说明符：

| 格式说明符 | 类型 |
| :--- | :--- |
| %d | int |
| %d | int（十进制） |
| %c | char |
| %f | float |
| %lf | double |
| %s | 字符串 |

printf() 函数根据指定格式将字符串或变量中存储的值打印到控制台屏幕。例如，我们可以用两种方式使用 printf() 函数显示字符串数据。第一种方法是在 printf() 函数中传递字符串数据，第二种方法是打印存储在 str 变量中的字符串数据。以下示例展示了 printf() 函数的用法：

```
printf("Test string"); // Example 1
printf("%s", &str); // Example 2
```

gets() 函数从键盘读取一个字符串。该函数仅在您从键盘按下 ENTER 键时才停止读取字符串。而 puts() 函数将字符串或变量中存储的值打印到控制台屏幕的下一行。以下代码片段展示了 gets() 和 puts() 函数的用法：



char student_name2="Bill Gates";
puts("Enter a new name for the 2nd student");
gets(student_name2);

C++支持流对象，例如cin和cout，用于处理与控制台设备（键盘和控制台屏幕）相关的输入和输出操作。流是从键盘收集数据并在屏幕上显示数据的过程。cin对象将流读取到标准输入设备（键盘）。cout对象将流写入标准输出设备（控制台屏幕）。这些流对象（cin和cout）定义在iostream.h头文件中。基于控制台的I/O操作使用cin和cout对象配合流运算符（例如>>和<<）来执行。以下代码片段展示了cin和cout流对象的用法：

```
int num1;
cout<<"Enter first number : ";
cin>>num1;
```

预期现在您已掌握C++中数据I/O的基本操作知识。让我们在下一小节中讨论I/O标志。

### C++ I/O 标志

C++中提供了一些I/O标志，允许您格式化控制台上的输入和输出值。当前C++流的格式标志决定了某些输入操作中数据的解释方式以及某些输出操作中信息的显示方式。您可以使用I/O标志、setf()和unsetf()函数来操作或格式化I/O值。表20解释了C++中的重要I/O标志：

表20：描述C++中的I/O标志

| I/O 标志 | 标志含义 |
| :--- | :--- |
| boolalpha | 将布尔变量的值显示为true或false，而非整型值 |
| dec | 显示数值的十进制等效值 |
| fixed | 使用非科学计数法或常规记数法显示浮点值 |
| hex | 使用十六进制记数法显示数值 |
| left | 将输出左对齐 |
| oct | 使用八进制记数法显示数值 |
| right | 将输出右对齐 |
| scientific | 使用科学计数法显示浮点值 |
| showbase | 显示所有数值的进制 |
| showpoint | 在数值中显示小数点和额外的零 |
| showpos | 在正数值前显示前导加号 |

让我们在下一节中使用一些I/O标志来执行C++中的格式化操作。

## 使用I/O 标志

您可以通过以下两种方法使用I/O标志来格式化输入数据和输出信息：

- 使用flags()、setf()和unsetf()函数
- 使用操纵符
- 让我们详细讨论上述每种方法。

### 使用flags()、setf()和unsetf()函数

您可以使用C++的flags()函数来设置或检索当前输出和输入流的格式标志。以下语法展示了flags()函数的用法：

```
fmtflags flags();
fmtflags flags( fmtflags f );
```

您可以使用setf()函数来设置当前流的格式标志，例如为当前流设置dec格式标志，以便以十进制记数法显示数值。以下语法展示了setf()函数的声明：

```
fmtflags setf( fmtflags flagsoset );
fmtflags setf( fmtflags flagsoset, fmtflags neededflags );
```

在上述语法中，setf()函数的第二个声明设置了flagset和neededflags参数中共有的格式标志。

相比之下，unsetf()函数用于移除与当前流相关的格式标志。以下语法展示了unsetf()函数的用法：

```
void unsetf( fmtflags flagstoclear );
```

让我们使用setf()和unsetf()函数来设置和清除当前流的dec格式标志。清单76展示了在UsingSetAndUnsetf.cpp文件中使用setf()和unsetf()函数（您可以在CD的code chapter 2文件夹中找到UsingSetAndUnsetf.cpp文件）：

### 清单76：展示UsingSetAndUnsetf.cpp文件

```
#include<stdio.h>
#include<conio.h>
#include<iostream.h>
void main()
{
int myNumber=0x3FA;
cout.setf(ios::dec);
cout<<" Decimal Equivalent : " <<myNumber<<endl;
cout.unsetf(ios::dec);
cout.setf(ios::hex);
cout<<" Hexadecimal Equivalent : " <<myNumber << endl;
}
```

### 输出：

```
Decimal Equivalent : 1018
Hexadecimal Equivalent : 3fa
```

让我们在下一节中使用C++中的操纵符来执行格式化操作。

## 使用操纵符

操纵符是用于控制输入或输出流格式的函数。这些操纵符与流对象上的插入（<<）和提取（>>）运算符一起使用。C++中常用的操纵符如下：

- endl操纵符
- setw()操纵符
- setprecision()操纵符
- setfill()操纵符

endl操纵符定义在iostream.h头文件中，而setw()、setprecision()和setfill()等操纵符定义在iomanip.h头文件中。让我们在下一小节中逐一讨论这些操纵符。

### 使用endl操纵符

endl操纵符在新行上显示输出。endl操纵符向输出流发送一个换行符。清单77展示了在endlManipulator.cpp文件中使用endl操纵符（您可以在CD的code/chapter 2文件夹中找到endlManipulator.cpp文件）：

### 清单77：使用endl操纵符

```
#include<iostream.h>
int main()
{
cout<<"Hello";
cout<<"World";
cout<<"Hello"<<endl;
cout<<"World";
return 0;
}
```

### 输出：

```
HelloWorld
Hello
World
```

在清单77的输出中，您可以看到，当未与cout对象一起使用endl操纵符时，HelloWorld字符串显示在屏幕的一行上；而当与cout对象一起使用endl操纵符时，光标移动到下一行，输出显示在新行上。让我们在下一节中了解setw()操纵符。

### 使用setw()操纵符

setw()操纵符接受一个整数参数，并设置输出流中每个项目的宽度。默认情况下，字符在给定宽度内右对齐。一旦使用<<运算符显示输出，宽度将重置为0。清单78展示了setw()操纵符的用法（您可以在CD的code\chapter 2文件夹中的setwManipulator.cpp文件中找到此示例）：

### 清单78：使用setw()操纵符

```
#include<iostream.h>
#include<conio.h>
int main()
{
int x;
int y;
cout<<"Calculating sum of two numbers"<<endl<<endl;
cout<<"Enter two numbers"<<endl;
cin>>x;
cin>>y;
cout<<"Output before using setw():"<<endl;
cout<<"sum of two numbers"<<endl;
cout<<x+y<<endl;
cout<<endl;
cout<<"Output after using setw():"<<endl;
cout<<"sum of two numbers"<<endl;
cout<<setw(6)<<x+y<<endl;
return 0;
}
```

### 输出：

```
Calculating sum of two numbers
Enter two numbers
5
4
Output before using setw():
sum of two numbers
9
Output after using setw():
sum of two numbers
9
```

在清单78中，程序提示您输入两个数字。这些数字分别存储在x和y变量中。未使用setw()操纵符的两个数字之和以非格式化形式显示，而使用setw()操纵符的两个数字之和以格式化形式显示。在清单78中，操纵符setw(6)指定打印sum变量值的宽度为6。因此，使用setw()操纵符后，两个数字之和以右对齐形式显示。

> 要在程序中使用setw()操纵符，应包含iomanip.h头文件。

### 使用setprecision()操纵符

setprecision()操纵符用于设置小数点后的位数。该操纵符用于浮点数，例如float和double数据类型。清单79展示了使用setprecision()操纵符的示例（您可以在CD的code\chapter 2文件夹中的setprecisionManipulator.cpp文件中找到此示例）：

### 清单79：使用setprecision()操纵符

```
#include<iostream.h>
#include<iomanip.h>
int main()
{
	double num;
	cout<<"Calculating percentage"<<endl<<endl;
	cout<<"Enter marks obtained out of 300"<<endl;
	cin>>num;
	cout<<"Output before using setprecision():"<<endl;
	cout<<"percentage obtained:"<<(num/300)*100<<endl<<endl;
	cout<<"Output after using setprecision():"<<endl;
	cout<<"percentage obtained:"<<setprecision(4)<<(num/300)*100<<endl;
	return 0;
}
```

### 输出：

```
Calculating percentage
Enter marks obtained out of 300
233
Output before using setprecision():
percentage obtained:77.666667
Output after using setprecision():
percentage obtained:77.6667
```

在清单79中，程序提示您输入分数以计算百分比。显示计算出的百分比的输出首先以默认精度（总共6位数字）显示。然后，使用setprecision()操纵符设置总共4位数字的精度，再次显示计算出的百分比。

> 要在程序中使用setprecision()操纵符，应包含iomanip.h头文件。





让我们在下一节了解 setfill() 操纵符。

## 使用 setfill() 操纵符

setfill() 操纵符用于填充输出中的空格。空格（ ）字符是 setfill() 操纵符使用的默认字符。setfill() 操纵符与 setw() 操纵符一起使用。清单 80 展示了 setfill() 操纵符的用法（你可以在光盘的 code/chapter 2 文件夹中的 setfillManipulator.cpp 文件中找到此示例）：

清单 80：使用 setfill() 操纵符

```
#include<iostream.h>
#include<conio.h>
#include<iomanip.h>
int main()
{
int x;
int y;
cout<<"Calculating sum of two numbers"<<endl<<endl;
cout<<"Enter two numbers"<<endl;
cin>>x;
cin>>y;
cout<<"Output before using setfill():"<<endl;
cout<<"sum of two numbers"<<endl;
cout<<setw(6)<<x+y<<endl;
cout<<endl;
cout<<"Output after using setfill():"<<endl;
cout<<"sum of two numbers"<<endl;
cout<<setw(6)<<setfill('^')<<x+y<<endl;
return 0;
}
```

输出：

```
calculating sum of two numbers
Enter two numbers
5
6
Output before using setfill():
sum of two numbers
11
Output after using setfill():
sum of two numbers
^^^^11
```

在清单 80 中，程序提示你输入两个数字。这些数字分别存储在 x 和 y 变量中。这两个数字的和首先显示在左侧带有空格的形式，因为输出未使用 setfill() 操纵符显示。此和再次显示，但这次输出将空格替换为 ^ 字符，因为现在输出使用了 setfill() 操纵符。setfill() 操纵符将 ^ 字符设置在空格的位置。

要在程序中使用 setfill() 操纵符，应包含 iomanip.h 头文件。

你已经了解了基本和格式化的 I/O 函数，用户提供的数据在程序执行期间一直保留。C++ 还支持存储数据以供将来使用的机制。让我们了解 C++ 程序如何与文本文件交互，以使数据持久化。

## 2.12 在 C++ 中使用文本文件

C++ 编译器中包含头文件 fstream.h，以允许 C++ 程序处理文本文件。fstream.h 文件中包含两个类 fstream 和 ofstream，它们的对象允许程序员从文本文件读取数据并向其中写入数据。要从文本文件读取数据，需声明一个 ifstream 对象，并提供要读取的文本文件的位置，如下面的语法所示：

```
ifstream fin("abc.txt");
```

要存储从文本文件读取的数据，需要声明一个字符数组来保存读取的数据。现在，你需要使用 ifstream 对象和提取运算符 >> 从文件中读取数据，就像将 >> 运算符与 cin 对象一起使用一样。下面的代码片段展示了从文件读取和存储数据：

```
char str[60];
fin>>str;
```

同样，要将数据写入文本文件，首先需要创建一个 ofstream 对象。在创建 ofstream 对象时，需要提供要写入数据的文本文件的位置。如果要写入数据的文本文件不存在，则会创建一个新的文本文件。与从文件读取数据类似，需要使用 ofstream 对象和插入运算符，如下面的代码片段所示：

```
ofstream fout("filetowrite.txt");
fout<<"you are writing a text file";
```

应注意的是，ofstream 对象在使用后需要使用其 close() 方法关闭，如下面的语法所示：

```
fout.close();
```

让我们创建一个名为 UsingTxt.cpp 的程序，它从文本文件读取数据并将数据写入另一个文本文件。清单 81 显示了 UsingTxt.cpp 文件的代码（你可以在光盘的 code/chapter 2 文件夹中找到 UsingTxt.cpp 文件）：

清单 81：显示 UsingTxt.cpp 文件

```
#include <iostream.h>
#include <fstream.h>
void main()
{
char str[100];
ifstream fin;
ofstream fout("write.txt");
fin.open("abc1.txt");
cout<<endl<<"Reading a Text File"<<endl;
while(!fin.eof())
{
    fin.getline(str,100,'\n');
    cout<<str<<endl;
    fout<<str;
}
fin.close();
}
```

输出：

```
Reading a Text File
This is the text file created to work with fstream header file in c++.
```

执行 UsingTxt.cpp 文件后，当前目录中 abc1.txt 文件的内容会写入当前目录中也存储的 write.txt 文件。执行 UsingTxt.cpp 文件时，abc1.txt 文件的内容也会打印到控制台。让我们回顾本章所学的所有内容。

## 摘要

本章讨论了数据类型的概念，帮助你确定存储在变量中的值的类型。你还探索了 C++ 支持的数据类型。本章还探讨了运算符的概念，运算符对变量执行诸如加法和减法等操作，以及运算符重载。你还详细了解了函数，函数是绑定特定任务（如加法和减法）所需代码的可重用单元。本章详细解释了 C++ 支持的标准库函数和用户定义函数。然后，你探索了 C++ 中构造函数的概念，构造函数允许你初始化对象，以及析构函数，析构函数允许释放对象使用的资源。你还了解了继承，继承是在新类中扩展现有类功能的过程。本章还详细解释了 C++ 支持的继承形式。你还了解了本章中获取输入和显示输出的过程。本章探讨了 C++ 支持的帮助你生成格式化输出信息的 I/O 标志。最后，你了解了本章中 C++ 程序如何处理文本文件。让我们练习本章所学的所有内容。

## 复习题

本节将讨论以下类型问题的答案：

- 判断题
- 选择题
- 简答题
- 调试
- 程序

### 判断题

对以下陈述判断正误：

- 1. C++ 是一门面向对象编程语言。正确
- 2. ++ 符号表示 C++ 中的算术运算符。错误
- 3. 类是对象的实例。错误
- 4. 继承是一种允许类隐藏另一个类的基本细节的机制。错误。
- 5. 静态多态是指一个实体根据情况改变其形式。错误
- 6. 析构函数可以重载，因为它们接受参数。错误
- 7. 在另一个类的声明内部声明的类称为局部类。错误
- 8. 非成员函数只有在是该类的友元时才能访问类的私有数据。正确
- 9. 在函数重载中，当有多个同名函数时，编译器根据传递给函数的参数来识别函数。正确
- 10. 重载运算符时，operator 关键字是可选的。错误
- 11. 使用运算符重载，你可以创建新运算符。错误
- 12. main() 函数是 C++ 程序的入口点。正确
- 13. 标识符可以包含 $ 符号。错误
- 14. 变量的作用域取决于它们在 C++ 程序中声明的位置。正确
- 15. 函数是执行特定任务的一组语句。正确
- 16. C++ 支持标准库函数和用户定义函数。正确
- 17. 标准库函数是由程序员创建的。错误
- 18. 返回类型为 void 的函数只能返回字符串值。错误
- 19. 指针是可以存储其他变量引用的变量。正确
- 20. 使用指针的程序运行速度比不使用指针的程序慢。错误
- 21. 我们可以直接访问指针变量所指向的其他变量中存储的值。正确
- 22. 我们无法在运行时为指针分配内存。错误
- 23. 指针变量的数据类型必须与其指向的变量的数据类型相同。正确
- 24. 声明指针时使用 * 运算符。正确
- 25. 声明指针变量时，可以将 * 运算符放在变量名之前或之后。错误
- 26. 将指针变量作为函数参数传递也称为按引用传递。正确





## 多项选择题

Q1. 以下哪项不是 C++ 编程中的访问说明符？
A. private		B. public
C. protected		D. pointer
Ans. 选项 C 和 D 正确。

Q2. 以下哪种情况不属于将内联函数视为普通函数的有效情况？
A. 当内联函数不是递归函数时
B. 当内联函数包含静态变量时
C. 当内联函数包含 return 语句且函数返回类型为 void 时
D. 当内联函数包含循环结构、switch 语句或返回值的 goto 语句时
Ans. 选项 A 正确。

Q3. 以下哪些是构造函数的特征？
A. 构造函数是函数，但其名称必须与类名相同。
B. 构造函数没有返回类型，因此不能返回值。
C. 构造函数可以重载。
D. 当需要内存分配时，构造函数需要显式调用 new 和 delete 运算符。
Ans. 选项 A、B 和 C 正确。

Q4. 关于析构函数，以下哪项不正确？
A. 如果不再需要对象，析构函数用于销毁对象。
B. 析构函数与类名相同。
C. 析构函数不能显式调用。
D. 析构函数的名称必须以波浪号 (~) 符号开头。
Ans. 选项 C 正确。

Q5. 以下哪项不是析构函数的特征？
A. 析构函数在类声明中应具有公有访问权限
B. 析构函数可以返回值
C. 析构函数可以是虚函数
D. 析构函数不接受参数，因此不能重载
Ans. 选项 B 正确。

Q6. 关于友元函数，以下哪项不正确？
A. 友元函数可以像其他普通函数一样调用，无需借助对象。
B. 友元函数不能访问类的私有数据成员。
C. 友元函数可以将对象作为参数。
D. 友元函数是类的非成员，因此不获得 this 指针。
Ans. 选项 B 正确。

Q7. 以下哪项是正确的函数声明？
A. sum(int a, int b);
B. sum();
C. void sum;
D. void sum(int a, int b);
Ans. 正确答案是 D。

Q8. 以下哪个关键字用于不返回值的函数？
A. int
B. avoid
C. void
D. 以上都不是
Ans. 正确答案是 C。

Q9. 函数可以返回：
A. 整数值
B. 双精度浮点值
C. 字符串值
D. 数组
E. 以上全部
Ans. 正确答案是 E。

Q10. 以下哪个标记用于在程序中存储或表示特定类型的信息？
A. 变量
B. 标识符
C. 数据类型
D. 预处理器指令
Ans. 选项 A 正确。

Q11. 在以下用户定义类型中，哪种类型可帮助你创建一种新的数据结构，其中所有成员共享同一内存位置？
A. 类
B. 结构体
C. 联合体
D. 枚举
Ans. 选项 C 正确。

Q12. 以下哪种数据类型是从现有数据类型创建的？
A. 内置类型
B. 派生类型
C. 用户定义类型
D. 空类型
Ans. 选项 B 正确。

Q13. 以下哪种数据类型允许你定义一种有助于存储不同数据类型变量的数据结构？
A. 结构体
B. 枚举
C. 类
D. 联合体
Ans. 选项 A 正确。

Q14. 以下哪种运算符作用于单个操作数？
A. 移位运算符
B. 一元运算符
C. 三元运算符
D. 特殊运算符
Ans. 选项 B 正确。

Q15. 以下哪种运算符可作为 if-else 语句的替代？
A. 三元运算符 B. 二元运算符
C. 移位运算符 D. 特殊运算符
Ans. 选项 A 正确。

Q16. 以下哪种运算符用于计算变量的大小并访问全局变量？
A. 二元运算符 B. 移位运算符
C. 三元运算符 D. 特殊运算符
Ans. 选项 D 正确。

Q17. 整型变量占用 _______ 字节内存来存储值。
A. 1 字节 B. 2 字节
C. 4 字节 D. 8 字节
Ans. 选项 C 正确。

Q18. 创建和使用指针，我们需要 ______ 和 ______。
A. 声明指针变量，存储另一个变量的地址。
B. 声明指针变量，使用 new 关键字对其进行初始化。
C. 检索任何变量的地址，创建指针来引用它。
D. 声明任何变量，将其指向另一个变量的地址。
Ans. 选项 A 正确。

Q19. & 运算符也称为 ____。
A. 指针运算符 B. 引用运算符
C. 内存运算符 D. 空间运算符
Ans. 选项 B 正确。

Q20. 哪个运算符用于声明指针变量？
A. % (百分号) B. $ (美元符号)
C. & (和号) D. * (星号)
Ans. 选项 D 正确。

Q21. 声明指针变量时，* 运算符必须放置在 ____。
A. 变量名之前。B. 变量名之后。
C. 变量名之前和之后均可。D. 不需要 * 运算符。
Ans. 选项 A 正确。

Q22. & 运算符用于 ____。
A. 访问变量的内存地址。
B. 访问指针变量引用的值。
C. 声明指针变量。
D. C++ 编程中从不使用。
Ans. 选项 A 正确。

Q23. C++ 中的自增和自减运算符是什么？
A. ++ 和 -
B. ++ 和 --
C. * + 和 &
D. 不存在此类术语。
Ans. 选项 B 正确。

## 简答题

Q1. 解释指针与内存管理之间的关系。
Ans. 当我们声明一个变量时，不会考虑其在系统中的内存位置。分配适当数量的内存并跟踪该内存位置是操作系统的任务。有时，当我们需要使用变量的内存地址时，会使用一种特殊的变量，即指针变量。通过使用指针变量，我们可以直接访问变量的内存地址，以及指针变量所指向的值。此外，我们还会动态地为指针分配和释放内存，以充分利用可用内存。指针变量的数据类型取决于其存储地址的那个变量的数据类型。

Q2. 通过一些示例解释对象。
Ans. 对象是类的模式（实例）。例如，Maruti Zen 和 Tata Indica 是汽车类的对象。对象既代表现实世界实体，也代表编程实体。教授、医生和学生是现实世界实体的示例；而计算机的硬件和软件组件、常量、变量则是编程实体的示例。对象具有以下三个主要特征：

- 它具有状态
- 它可能显示行为，也可能不显示
- 它具有唯一标识

Q3. 什么是函数签名？
Ans. 函数签名是以下内容的组合：

- 函数中的参数个数。
- 参数的数据类型。
- 参数数据类型的顺序。

请注意，函数的返回类型不是函数签名的一部分。

Q4. 什么是函数重载？
Ans. 函数重载是为两个或多个函数使用相同名称的过程。函数的每次重新定义都必须使用不同类型的函数签名。在函数重载中，当你有多个同名函数时，编译器根据传递给函数的参数来识别函数。

Q5. 如何使用构造函数动态初始化对象的数据成员？
Ans. 在 C++ 中，对象的数据成员可以在运行时（甚至在创建之后）动态初始化。对象数据成员的动态初始化是通过使用重载构造函数来完成的。它提供了根据用户需求在运行时使用不同形式数据的灵活性。





## Q6. How can we access or modify the value of a variable by using pointers in C++ ?

**答.** 要创建和使用指针，分两个基本步骤。首先，声明一个指针变量，然后将某个变量的地址存储在其中。一旦变量的内存地址被赋值给指针变量，你就可以直接使用 * 运算符访问该变量的值。* 运算符也称为解引用运算符。解引用运算符 (*) 访问指针变量所指向变量中存储的数据。例如，如果 MyInt 是一个整型变量，MyPointer 是一个指向 MyInt 变量内存地址的指针，那么你可以使用 *MyPointer 指针来访问和修改 MyInt 变量的值。

## Q7. How can we allocate memory to the pointer variable at run time?

**答.** C++ 中的指针也可用于在运行时为变量分配内存。当我们在运行时为变量分配内存时，这称为动态内存分配。动态分配允许你在需要时使用内存。C++ 提供了 new 运算符来动态分配内存。例如，让我们看看以下代码片段：

```
int *MyInt = new int;
```

在上述代码片段中，MyInt 是一个指针变量，其内存是通过使用 new 运算符分配的。

## Q8. What are the increment and decrement operators? How they are used with pointers?

**答.** C++ 允许对指针变量进行算术运算。它们主要用于快速且准确地操作分配给数组变量的地址。通过对指针使用算术运算，你可以在指针变量引用的地址区域中前后移动。为此，要在地址区域中向前移动，使用递增 (++) 运算符；要向后移动，使用递减 (--) 运算符。

指针变量充当指向变量地址的索引。当我们应用递增 (++) 运算符时，指针变量将指向数组的下一个元素；而递减 (--) 运算符则应用于前一个元素。

## Q9. What are addition and subtraction operators? How are they affected by the size of variable type?

**答.** 加法 (+) 和减法 (-) 运算符按特定数值增加和减少指针的值。由于递增和递减运算符用于逐个更改内存地址，加法 (+) 和减法 (-) 运算符用于一次跳转到特定内存。例如，如果你的指针变量当前引用数组的第一个元素，而你想访问第五个元素，那么你可以直接向指针变量加 4 并访问其第五个元素。加法 (+) 和减法 (-) 运算符根据指定数据类型的大小更改指针的值。例如，当我们将加法 (+) 运算符应用于整型指针变量时，指针变量将在 4 字节间隔后指向下一个元素。当数据为 double、float 或字符时，索引将根据其大小移动。

## Q10. What are functions? How pointers can be used as function arguments?

**答.** 函数是一组旨在执行特定操作的语句。例如，我们想要将两个数字相加并显示总和。在这种情况下，我们可以创建一个函数（例如，Sum），它接受两个整数值作为参数，并返回这些值的总和。

在 C++ 中，我们可以使用指针作为函数参数，因为当我们希望反映在函数体内对变量所做的更改（从调用函数的地方）时，这很有用。将指针作为参数传递称为按引用调用方法。这与按值调用方法形成对比，在按值调用方法中，对函数体内变量所做的任何更改都不会反映在函数体外。

## Q11. What do you mean by data types? What are the main categories of data types in C++?

**答.** 数据类型是任何编程语言中非常重要的一部分，因为没有它们你甚至无法声明变量。数据类型一词用于指定变量的类型，这意味着我们必须指定变量将存储什么类型的数据。与变量名一起使用的数据类型还指定变量可以利用多少内存来存储数据。例如，C++ 中的 long 数据类型大小为 4 字节，也就是说，long 类型的变量可以利用 4 字节的内存。C++ 中的数据类型可以分为以下几大类：

- 内置数据类型
- 用户定义数据类型
- 派生数据类型

## Q12. What do you mean by built-in data types?

**答.** C++ 编译器支持所有内置数据类型，这些类型也称为基本或基础数据类型。除了 void 数据类型外，所有内置数据类型都有多种修饰符，例如 signed、unsigned、long、short，应用于字符和整型数据类型。以下是 C++ 中的内置数据类型：

- 整型
- 字符型
- 浮点型
- 布尔型
- 空类型

## Q13. What do you mean by user-defined data types?

**答.** 在 C++ 中，你可以创建和使用自己的数据类型；这些数据类型称为用户定义数据类型。某些 C++ 关键字，例如 struct 和 union，用于创建用户定义数据类型。以下是你在 C++ 中可以创建的用户定义数据类型：

- 类：由数据（变量）和代码（函数）组成，用于操作数据。
- 结构体：允许定义数据构造，有助于存储不同数据类型的变量。
- 联合体：创建一个新的数据构造，其中所有成员共享同一内存位置。
- 枚举：允许你为该类型变量可以取的值提供名称。

## Q14. What do you mean by derived data types?

**答.** 从现有数据类型创建的数据类型称为派生数据类型。以下是 C++ 中可用的派生数据类型：

- 数组：表示一组数据存储位置，每个位置都保存相同类型的数据。

- 指针：表示存储另一个变量内存地址的变量。指针与 C++ 中的其他变量类似，在使用前需要声明。

## Q15. What do you mean by operators in C++?

**答.** 运算符是用于执行操作的符号，例如基于各种变量中存储的值进行加法、减法、乘法或除法。C++ 中可用的各种运算符如下：

- 一元运算符：作用于单个操作数的运算符称为一元运算符。一元运算符作用的操作数可以是常量或变量。

- 二元运算符：作用于两个操作数的运算符称为二元运算符。一些二元运算符包括算术运算符、赋值运算符、算术赋值运算符、关系运算符、逻辑运算符和位运算符。

- 移位运算符：将操作数的位模式向左或向右移动。操作数应为整型值。C++ 支持右移 (>>) 和左移 (<<) 运算符。

- 三元运算符：作为 if-else 语句的替代方案的运算符称为三元运算符。它被称为三元运算符是因为它作用于三个操作数。

- 特殊运算符：执行诸如计算变量大小、访问全局变量等操作的运算符称为特殊运算符。C++ 中的特殊运算符包括 sizeof 运算符、逗号运算符、作用域解析运算符、解引用运算符和内存管理运算符。

## Q16. What is function and how many types of functions can be used in C++?

**答.** 函数是一组执行特定任务的语句。C++ 支持的两种函数类型如下：

- 1. 标准库函数

- 2. 用户定义函数

## Q17. What is function prototype?

**答.** 函数的签名称为函数原型。换句话说，函数的返回类型、函数名、传递给函数的参数数量和类型统称为函数原型或函数签名。

## Q18. What is function prototype and what does it provide to the compiler?

**答.** 在 C++ 程序中，你需要在提供函数定义之前声明函数。这种声明称为声明函数原型。在 C++ 中，函数原型指定函数名、函数参数、参数类型和函数返回类型，但没有函数体。函数体在程序的其他位置定义。函数原型向编译器说明函数的结构。因此，编译器了解调用和使用函数所需的先决条件。





### Q19. 你对递归函数有什么理解？

答：为了尽量减少函数中代码的重复，你可以编写一个调用自身的函数。函数调用自身的情况称为递归，该函数称为递归函数。该函数会被反复调用，除非函数体中包含的代码通过在 if 语句中实现一个条件来终止调用链。你可以在函数体中使用带有 if 语句的递归函数。

### Q20. 什么是内联函数？

答：内联函数是使用 inline 关键字创建的函数。使用内联函数可以使编译器将函数定义中的代码复制到调用程序的代码中，从而防止程序在内存中创建单独的一组指令。这会减少编译器的开销，并有助于加快程序的执行速度。

### Q21. 区分私有继承和公有继承

答：在私有继承中，基类的所有私有成员在基类中保持私有，基类的所有公有和保护成员都成为派生类的私有成员。在公有继承中，基类的所有私有成员在基类中保持私有，保护成员在派生类中保持保护，公有成员在派生类中保持公有。请注意，基类的私有成员永远不会被继承到其派生类中。

## 调试练习

### Q1. 以下程序的输出将是什么？

```
#include<iostream.h>
int main()
{
int num1, num2, sum;
cout<<"Enter two numbers: "<< endl;
cin>>num1;
cin>>num2;
sum = num1 + num2;
cout<<"The sum of the two numbers is: "<<sum;
return 0;
}
```

答：前面程序的输出如下：

```
Enter two numbers:
10
35
The sum of the two numbers is: 45
```

### Q2. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
bool a = false;
cout << "The value of the boolean type variable is: " <<a;
 return 0;
 }
```

答：前面程序的输出如下：

The value of the boolean type variable is: 0

### Q3. 以下程序的输出是什么？

```
#include <iostream.h>
#include <string.h>

class Person {
 char name[20];

public:
 void setName(char *n);
 void getName(char *n);
private:
 double wage;

public:
 void setwage(double w);
 double getwage();
 };

void Person::setName(char *n)
 {
 strcpy(name, n);
 }
void Person::getName(char *n)
 {
 strcpy(n, name);
 }
void Person::setwage(double w)
 {
 wage = w;
 }
double Person::getwage()
 {
 return wage;
 }

int main()
 {
 Person p;
 char name[20];
 p.setName("Kerry");
 p.setwage(75000);
 p.getName(name);
 cout << name << " makes $";
 cout << p.getwage() << " per year.";
 return 0;
 }
```

答：前面程序的输出如下：

Kerry makes $75000 per year.

### Q4. 以下程序的输出是什么？

```
#include <iostream.h>
class MyClass {
    char name;
public:
    MyClass(char c) {
        name = c;
        cout << "Constructor of MyClass";
        cout << name << endl;
    }
    ~MyClass() {
        cout << "Destructor of MyClass" << name << endl;
    }
};
MyClass myMethod()
{
    MyClass temp('B');
    return temp;
}
int main()
{
    MyClass ob('A');
    myMethod();
    return 0;
}
```

答：前面程序的输出如下：

Constructor of MyClassA
Constructor of MyClassB
Destructor of MyClassB
Destructor of MyClassB

### Q5. 以下程序的输出是什么？

```
#include <iostream.h>
#include <string.h>
class MyString {
    char *p;
    int len;
public:
    MyString(char *ptr);
    ~MyString();
    void show();
};
MyString::MyString(char *ptr)
{
    len = strlen(ptr);
    p = new char [len+1];
    strcpy(p, ptr);
}
MyString::~MyString()
{
    cout << "Releasing allocated memory\n";
    delete [] p;
}
void MyString::show()
{
    cout << p << " - length: " << len;
    cout << endl;
}
int main()
{
    MyString stringobject1("V_charu@newindia.com"),
    stringobject2("V_charu@indus.com");
    stringobject1.show();
    stringobject2.show();
    return 0;
 }
```

答：前面程序的输出如下：

```
V_charu@newindia.com - length: 20
V_charu@indus.com - length: 17
Releasing allocated memory
Releasing allocated memory
```

### Q6. 以下程序的输出是什么？

```
#include <iostream.h>
class ThisPtr
{
    int a, b;
    public:
    ThisPtr(int n, int m) {
        this->a = n;
        this->b = m;
    }
    int add() {
        return this->a + this->b;
    }
    void show();
};
void ThisPtr::show()
{
    int t;
    t = this->add();
    cout << t << endl;
}
int main()
{
    ThisPtr ob(10, 14);
    ob.show();
    return 0;
}
```

答：前面程序的输出如下：

```
24
```

### Q7. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
 struct student
 {
 char standard;
 int roll_num;
 } ;
 student Johnny;
 Johnny.standard='8';
 Johnny.roll_num=22;
 cout << "The student is in " << Johnny.standard<<" standard."<<endl;
 cout << "The roll number of the student is " << Johnny.roll_num <<endl;
 return 0;
}
```

答：前面程序的输出如下：

The student is in 8 standard.
The roll number of the student is 22

### Q8. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
 union example
 {
 double num;
 double num2;
 } ;
 example numbers;
 numbers.num=10.2665;
 cout << "The value of the numbers.num is: " << numbers.num << endl;
 cout << "The value of the numbers.num2 is: " << numbers.num2 << endl;
 return 0;
}
```

答：前面程序的输出如下：

The value of the numbers.num is: 10.2665
The value of the numbers.num2 is: 10.2665

### Q9. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
 int x = 10, y = 3, sum, sub, mul;
 sum = x + y;
 sub = x - y;
 mul = x * y;
 cout << "Addition of " << x << " and " << y << " is : " << sum << endl;
 cout << "Subtraction of " << x << " and " << y << " is : " << sub << endl;
 cout << "Multiplication of " << x << " and " << y << " is : " << mul << endl;
 return 0;
}
```

答：前面程序的输出如下：

```
Addition of 10 and 3 is : 13
Subtraction of 10 and 3 is : 7
Multiplication of 10 and 3 is : 30
```

### Q10. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
int a=10;
int *b;
int *c;
b=&a;
c=&b;
cout<<a<<"\t"<<*b<<c<<"\n";
cout<<&a<<c<<"\t"<<*c<<b<<"\n";
cout<<&b<<&c<<"\t"<<c;
return 0;
}
```

答：前面程序的输出如下：

```
10 10
0x0012ff68 0x0012ff68
0x0012ff64 0x0012ff64
```

### Q11. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
char name [] = "kogent Solutions";
char *getchar;
getchar = name;
for (int i=0; name[i] != '\0'; i++)
{
cout<<*getchar<< " ";
getchar++;
}
return 0;
}
```

答：前面程序的输出如下：

k o g e n t   S o l u t i o n s

### Q12. 以下程序的输出将是什么？

```
#include<iostream.h>
#include <math.h>
int main()
{
int fvalue, svalue;
int * ptr;
ptr = &fvalue;
*ptr = 10;
ptr = &svalue;
*ptr = 20;
cout << "Firstvalue is " << fvalue << endl;
cout << "Secondvalue is " << svalue << endl;
return 0;
}
```

答：前面程序的输出如下：

Firstvalue is 10
Secondvalue is 20

### Q13. 以下程序的输出将是什么？

```
#include <iostream.h>
#include <math.h>
int main()
{
float num1=56.55, num2=23.25, num3=35.66 ;
float num;
num =(num1, num2, num3, num1+num2+num3);
cout << num << endl;
return 0;
}
```

答：前面程序的输出如下：

115.459999

### Q14. 以下程序的输出将是什么？

```
#include <iostream.h>
int i = 5;
int main ( )
{
int j=++i;
cout << "Value of variable j is " << j << endl;
cout << "Value of variable i is " << i << endl;
return 0;
}
```



答：前面程序的输出如下：

变量j的值为5
变量i的值为6

### Q15. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
int i;
i = 180;
cout<<"The value of i is: "<<i<<endl;
i = i >> 5;
cout<<"The value of right shifted 5 times i variable is: "<<i<<endl;
return 0;
}
```

答：前面程序的输出如下：

i 的值为：180
右移5次后i变量的值为：5

### Q16. 以下程序的输出将是什么？

```
#include <iostream.h>
#define PI 3.14
#define circumference(a) (2*PI*a)
int main()
{
double p= PI;
double result;
cout << " Value of p is " << p << endl;
result = circumference(4);
cout << " value of function macro is " << result << endl;
return 0;
}
```

答：前面程序的输出如下：

p 的值为 3.14
函数宏的值为 25.12

### Q17. 以下程序的输出将是什么？

```
#include <iostream.h>
int main()
{
double value1, value2;
value1= 12 + 24 / 6;
value2= 24 * 3 / 6;
cout << "The value of value1 is = " << value1 << endl;
cout << "The value of value2 is = " << value2 << endl;
return 0;
}
```

答：前面程序的输出如下：
value1 的值为 = 16
value2 的值为 = 12

### Q18. 以下程序的输出将是什么？

```
#include<iostream.h>
int calculate(int x, int y)
{
 int z;
 z=x+y;
 return (z);
}
void main()
{
 int a,b,result;
 cout<<"\nEnter two numbers: ";
 cin>>a;
 cin>>b;
 result=calculate(a,b);
 cout<<"\n The sum of numbers is: "<<result;
}
```

答：前面程序的输出如下：
请输入两个数字：2 3
数字之和为：5

### Q19. 以下程序的输出将是什么？

```
#include<iostream.h>
void method(int x)
{
 x=10;
 cout<<"\n value of variable in function= "<<x;
}
void main()
{
 int num=5;
 cout<<"\n value of variable before function call= "<<num;
 method(num);
 cout<<"\n value of variable after function call= "<<num;
}
```

答：前面程序的输出如下所示：
函数调用前变量的值为= 5
函数内变量的值为= 10
函数调用后变量的值为= 5

### Q20. 以下程序的输出将是什么？

```
#include<iostream.h>
void display(int var)
{
 int x=10;
 cout<<"\n value of var variable= "<<var;
 cout<<"\n value of x variable= "<<x;
}
void main()
{
 int num=5;
 display(num);
}
```

答：该程序会产生编译错误，因为display()函数的左花括号缺失。

### Q21. 以下程序的输出将是什么？

```
#include<iostream.h>
int i,j,k;
void minimum()
{
 int minm;
 minm=i;
 if(minm>j)
 minm=j;
 if(minm>k)
 minm=k;
 cout<<"\nThe minimum of three numbers= "<<minm;
}
void main()
{
 cout<<"\n Enter three numbers: ";
 cin>>i;
 cin>>j;
 cin>>k;
 minimum();
}
```

答：前面程序的输出如下所示：

```
Enter three numbers: 2 3 6
The minimum of three numbers= 2
```

### Q22. 以下程序的输出将是什么？

```
#include<iostream.h>
inline int area(int a, int b)
{
 return(a*b);
}
void main()
{
int l,b;
cout<<"\n Enter length and breadth: ";
cin>>l;
cin>>b;
cout<<"\n Area = "<<area(l,b);
}
```

答：前面程序的输出如下所示：
请输入长和宽：12 6
面积= 72

### Q23. 编译并执行以下程序时会发生什么？

```
#include<iostream.h>
void main()
{
int arr[]={1,2,3,4,5};
cout<<"Array = "<<arr;
}
```

答：当你编译并执行前面的程序时，你将得到arr[]数组的地址，如下所示：
数组= 0x9032fcbc

### Q24. 以下程序的输出将是什么？

```
#include<iostream.h>
void main()
{
int arr[][2]={{1,2},{3,4},{5,6}};
for(int i=0;i<3;i++)
{
for(int j=0;j<2;j++)
cout<<arr[i][j];
cout<<endl;
}
}
```

答：前面程序的输出如下所示：
12
34
56

### Q25. 编译以下程序时会发生什么？

```
#include <iostream.h>
void main()
{
const int i=5;
cout<<"Value of i = "<<i;
i=10;
cout<<"Value of i = "<<i;
}
```

答：当你编译前面的程序时，会生成一个编译时错误，如下所示：

不能修改const对象

### Q26. 以下程序的输出将是什么？

```
#include <iostream.h>
int method();
void main()
{
int i=0;
do
{
cout<<method()<<", ";
i++;
}while(i<10);
}
int method()
{
static int sint=0; //static
sint++;
return sint;
}
```

答：前面程序的输出如下所示：

1, 2, 3, 4, 5, 6, 7, 8, 9, 10

### Q27. 以下程序的输出将是什么？

```
#include <iostream.h>
void main()
{
register int var1, var2, result=1;
cout<<"Enter a value :";
cin>>var1;
for(var2=1; var2<=var1; var2++)
{
result *= var2;
}
cout<<"Product of first "<<var1<<" numbers is : "<<result;
}
```

答：前面程序的输出如下所示：

请输入一个值：5
前五个数的乘积为：120

### Q28. 以下程序的输出是什么？

```
#include <iostream.h>
class BaseSample1
{
int a;
public:
BaseSample1(int x)
{
a = x;
}
int geta()
{
return a;
}
};
class BaseSample2
{
int b;
public:
BaseSample2(int x)
{
b = x;
}
int getb()
{
return b;
}
};
class DerivedNewSample : public BaseSample1, public BaseSample2
{
int c;
public:
DerivedNewSample(int x, int y, int z) : BaseSample1(z), BaseSample2(y){
c = x;
}
void show()
{
cout << geta() << ' ' << getb() << ' ';
cout << c;
}
};
int main()
{
DerivedNewSample object(7,17,77);
object.show();
return 0;
}
```

答：前面程序的输出如下：

77 17 7

### Q29. 以下程序的输出是什么？

```
#include <iostream.h>
class BClass
{
int i;
public:
BClass(int n) {
cout << "Constructor of base class" << endl;
i = n;
}
~BClass() {
cout << "destructor of base class"<< endl;
}
void showi() {
cout << i << endl;
}
}
class DCclass : public BClass {
int j;
public:
DCclass(int x, int y) : BClass(x) {
cout << "constructor of derived class\n";
j = y;
}
~DCclass() {
cout << "Destructor of derived class\n";
}
void showj() {
cout << j << endl;
}
};
int main()
{
DCclass o(10, 20);
o.showi();
o.showj();
return 0;
}
```

答：前面程序的输出如下：

```
Constructor of base class
Constructor of derived class
10
20
Destructor of derived class
Destructor of base class
```

## 程序

### Q1. 编写一个程序，创建一个显示学生成绩的结构体。

答：

```
#include <iostream.h>
int main()
{
struct marks
{
int cpp;
int Java;
int DBMS;
};
marks total;
total.cpp = 50;
total.Java = 55;
total.DBMS = 53;
cout << "Marks in CPP are" << total.cpp << " " << endl;
cout << "Marks in Java are" << total.Java << " " << endl;
cout << "Marks in DBMS are" << total.DBMS << " " << endl;
return 0;
}
```

### Q2. 编写一个C++程序，创建一个联合体，展示联合体的所有成员指向同一内存位置。

答：

```
#include <iostream.h>
int main()
{
union check
{
int x;
int y;
};
check value;
value.x = 5;
cout << " Value.x = " << value.x << endl;
cout << " Value.y = " << value.y << endl;
return 0;
}
```

### Q3. 编写一个程序来实现枚举的概念。

答：

```
#include <iostream.h>
int main()
{
enum month {
Jan,
Feb,
Mar,
Apr,
May,
Jun,
Jul,
Aug,
Sep,
Oct,
Nov,
Dec
};
enum summer = Jun;
if (summer == May || summer == Jun || summer == Jul)
{
cout << " It is summer " << endl;
}
return 0;
}
```

### Q4. 编写一个程序来实现前缀和后缀递增运算符。

```
#include <iostream.h>
int main ( )
{
int num=2;
cout << " Value of num is " << num << endl;
num++;
cout << " Value of num after applying post increment is " << num << endl;
cout << " Value of num after applying pre increment is " << ++num << endl;
cout << " Final value of num is " << num << endl;
return 0;
}
```

### Q5. 编写一个程序来实现加法运算符。

```
#include <iostream.h>
// Using the addition operator.
int main()
{
int s;
s = 2 + 4;
cout << "Addition of 2 + 4 is " << s << endl;
return 0;
}
```

### Q6. 编写一个程序来实现所有算术运算符。

```
#include <iostream.h>
int main ( )
{
int num1, num2=5;
cout << " Addition of 2 + 5 is " << num2 + num1 << endl;
cout << " Subtraction of 5 - 2 is " << num1-num2 << endl;
cout << " Division of 5 / 2 is " << num1/num2<< endl;
cout << " Modulus of 5%2 is " << num1%num2 << endl;
cout << " Multiplication of 5 * 2 is " << num2*num1<< endl;
return 0;
}
```





## Q7. 编写一个程序来实现赋值运算符。

答。

```
#include <iostream.h>
int main()
{
 int num;
 num=5;
 cout << "The value of num after applying assignment operator is " << num << endl;
 return 0;
}
```

## Q8. 编写一个程序来执行多重赋值。

答。

```
#include <iostream.h>
int main()
{
 int num1, num2, num3;
 num1 = num2 = num3 = 5*6;
 cout << " Values assigned to num1, num2, and num3 are: " << num1 << " " << num2 << " " << num3 <<endl;
 return 0;
}
```

## Q9. 创建一个程序来实现 *= 和 += 算术赋值运算符。

答。

```
#include <iostream.h>
int main()
{
 int num=4;
 num *=4;
 cout << "Value of num after applying *4 is = " << num << endl;
 num +=4;
 cout << "Value of num after applying +4 is = " << num <<endl;
 return 0;
}
```

## Q10. 编写一个程序来实现关系运算符。

答。

```
#include <iostream.h>
int main()
{
 int age = 18;
 if (age >= 18);
 if (age>=18)
 {
  cout << "Eligible to vote " << endl;
 }
else
{
   cout << "Not eligible to vote" << endl;
}
return 0;
}
```

## Q11. 编写一个程序来实现逻辑运算符。

答。

```
#include <iostream.h>
int main()
{
   int marks=70;
   if (marks > 50 && marks < 60)
   {
      cout << " B Grade " <<endl;
   }
   else
   {
      if (marks > 65 || marks <75)
      {
         cout << " A Grade " << endl;
      }
   }
   return 0;
}
```

## Q12. 编写一个程序来实现 sizeof 运算符。

答。

```
#include <iostream.h>
int main ( )
{
   int num=10;
   double d=5.25;
   float f=2.24f;
   cout << "Size of the variable num is " << sizeof(num) << " bytes" << endl;
   cout << "Size of the variable d is " << sizeof(d) << " bytes" << endl;
   cout << "Size of the variable f is " << sizeof(f) << " bytes" << endl;
   return 0;
}
```

## Q13. 编写一个程序来实现逗号运算符。

答。

```
#include <iostream.h>
int main( )
{
   double num=2.5, num1=2.5, num2;
num2=(num,num1, num*num1);
cout << "Multiplication of 2.5 * 2.5 is " << num2 << endl;
return 0;
}
```

## Q14. 编写一个程序来实现作用域解析运算符。

```
#include <iostream.h>
int num=10; // global variable
int main ()
{
 int num2, x; // local variable
 x= num + ::num;
 cout << " Sum of local and global variables is: " << x << endl;
 return 0;
}
```

## Q15. 编写一个程序来实现 new 和 delete 运算符。

```
#include <iostream.h>
#include <stdlib.h>
int main ()
{
 int *x;
 x=new int;
 *x=5+5;
 cout << " Final value is " << *x << endl;
 delete x;
 return 0;
}
```

## Q16. 编写一个程序来实现运算符优先级和结合性。

```
#include <iostream.h>
int main()
{
 int num;
 num = 6-4/2;
 cout << " Final value is= " << num << endl;
 return 0;
}
```

## Q17. 编写一个程序，展示使用递归函数计算 2 的 n 次方，其中 n 由用户提供。

```
#include <iostream.h>
int power2n(int n)
{
 if (n> 1)
 return 2*power2n(n-1);
return 2;
}
int main()
{
    int n;
    cout<<"Enter a number : ";
    cin>>n;
    cout<<"2 to the power of "<<n<<" is :"<<power2n(n);
    return 0;
}
```

## Q18. 编写一个程序来计算 m 的 n 次方，其中 m 和 n 由用户提供。

答。

```
#include <iostream.h>
double power(double m, int n); //function prototype
void main()
{
    int m, n;
    cout<<"Enter any number ";
    cin>>m;
    cout<<" Enter any integer number to calculate power ";
    cin>>n;
    cout<<"<"<<m<<">"<<"<"<<n<<">" = "<<power(m, n);
}
double power(double m, int n)
{
    double d1=1;
    for(int i=1;i<=n;i++)
    {
        d1 *= m;
    }
    return d1;
}
```

## Q19. 编写一个程序，使用递归生成给定数字的斐波那契数列。

答。

```
#include<iostream.h>
int fibonacci(int n)
{
    if((n == 1) || (n == 0))
        return 1;
    else
        return fibonacci(n-1) + fibonacci(n-2);
}
void main()
{
    int n;
    cout<<"Enter any integer number :";
    cin>>n;
    cout<<"Fibonacci of "<<n<<" is :"<<fibonacci(n);
}
```

## Q20. 编写一个程序，使用分别计算 GCD 和 LCM 的独立函数来查找任意两个整数的最大公约数（GCD）和最小公倍数（LCM）。

答。

```
#include <iostream.h>
void swap(int &a, int &b)
{
 int temp;
 temp = a;
 a = b;
 b = temp;
}
int gcd(int x, int y)
{
 if(x<y)
 swap(x,y);
 while(y>0)
 {
 int re = x % y;
 x = y;
 y = re;
 }
 return x;
}
int lcm(int x, int y)
{
 int l=0;
 l = x * y/gcd(x,y);
 return l;
}
void main()
{
 int val1, val2;
 cout<<"Enter first number ";
 cin>>val1;
 cout<<"Enter second number ";
 cin>>val2;
 cout<<"Greatest common divisor of "<<val1<<" and "<<val2<<" is "
 <<gcd(val1,val2)<<endl;
 cout<<"Lowest common multiple of "<<val1<<" and "<<val2<<" is "
 <<lcm(val1,val2)<<endl;
}
```

## Q21. 编写一个程序来执行矩阵转置。

答。

```
#include<iostream.h>
#include <conio.h>
void transpose(int row, int col, int a[10][10])
{
 for(int i=0;i<col;i++)
 {
 for(int j=0;j<row;j++)
 {
 cout<<a[j][i]<<setw(5);
 }
 }
cout<<setw(0);
cout<<endl;
}

void display(int row, int col, int a[10][10])
{
for(int i=0;i<row;i++)
{
for(int j=0;j<col;j++)
{
cout<<a[i][j]<<setw(5);
cout<<setw(0);
cout<<endl;
}
}
}

void main()
{
int i, j, x[10][10];
int row, col;
cout<<"Enter row of Matrix x ";
cin>>row;
cout<<"Enter col of Matrix x ";
cin>>col;
cout<<endl;
cout<<"Enter element of matrix x now"<<endl;
for(i=0;i<row;i++)
{
for(j=0;j<col;j++)
{
cout<<"Enter element of x["<<i<<"]["<<j<<"]:";
cin>>x[i][j];
}
}
cout<<"Element of matrix x is:"<<endl;
display(row, col, x);
cout<<"Transpose of matrix x is:"<<endl;
transpose(row, col, x);
}
```

## Q22. 编写一个程序来对数组元素进行排序。

答。

```
#include <iostream.h>

void display(int array[], int n)
{
int i;
for(i=0;i<n;i++)
{
cout<<array[i]<<endl;
}
}

void sort(int array[], int n)
{
int temp = 0;
for (int i=0; i<n; i++)
{
    for(int j=0; j<n; j++)
    {
        if(array[i] < array[j])
        {
            temp = array[i];
            array[i] = array[j];
            array[j] = temp;
        }
    }
}
display(array, n);
}
int main()
{
    int array[20], size, i;
    cout<<"Enter size of array : ";
    cin>>size;
    for(i=0;i<size;i++)
    {
        cout<<"Enter element of array["<<i<<"] : ";
        cin>>array[i];
    }
    cout<<"Before sorting elements of array are : "<<endl;
    display(array, size);
    cout<<"After sorting elements of array are : "<<endl;
    sort(array, size);
    return 0;
}
```

## Q23. 创建一个程序，使用函数重载显示矩形或圆的面积。

答。

```
#include <iostream.h>
class Area
{
    public:
    int shape_area(int length, int width)
    {
        return length * width;
    }
    int shape_area(int length)
    {
        return length * length;
    }
};
int main()
{
    Area a;
    cout << "Area of a rectangle : ";
    cout << a.shape_area(10, 50) << "\n";
    cout << "Area of a square : ";
    cout << a.shape_area(20) << "\n";
    return 0;
}
```

## Q24. 创建一个程序来显示拷贝构造函数的用法。

答。

```
#include <iostream.h>
#include <string.h>
class StringClass {
char *p;
public:
StringClass(char *s);
StringClass(StringClass &o);
~StringClass() {
delete [] p;
}
char *get() {
return p;
}
};
StringClass::StringClass(char *s)
{
int l;
l = strlen(s)+1;
p = new char [l];
strcpy(p, s);
}
StringClass::StringClass(StringClass &o)
{
int l;
l = strlen(o.p)+1;
p = new char [l];
strcpy(p, o.p);
}
void show(StringClass x)
{
char *s;
s = x.get();
cout << s << endl;
}
int main()
{
StringClass a("www.kogent.com"), b("www.dreamtech.com");
a=b;
StringClass c=b;
show(a);
show(b);
show(c);
return 0;
}
```

## Q25. 创建一个可执行以下转换的程序：

- 米与厘米相互转换
- 英尺与英寸相互转换

答。

```
#include<iostream.h>
class db;
class dm
{
private :
float m,cm;
public:
dm():m(0.0),cm(0.0)
{
}
void get_data()
{
cout<<"enter the meters.";
cin>>m;
cout<<"enter the centimeters";
cin>>cm;
}
void conveters1()
{
cm=m*100+cm;
m=cm/100;
}
friend float add(dm,db);
};
class db
{
private:
float feet;
float inches;
public:
db():feet(0.0),inches(0.0)
{
}
void get_datal()
{
cout<<"enter the feet";
cin>>feet;
cout<<"enter the inches";
cin>>inches;
}
void convers2()
{
inches=feet*12+inches;
feet=inches/12;
}
friend float add(dm,db);
};
float add(dm ml, db feet1)
{
return(ml.m*3.3+feet1.feet);
}
```



}
int main()
{
    dm d1;
    db d2;
    d1.get_data();
    d2.get_data1();
    d1.convers1();
    d2.convers2();
    cout<<add(d1,d2);
    return 0;
}

# Q26. 创建一个程序，以实现公有派生的单继承示例。

答案：

```
#include<iostream.h>
class A
{
int a;
public:
int b;
void set_ab()
{
a=10;
b=20;
}
int get_a()
{
return a;
}
void display_a()
{
cout<<"a = "<<a<<endl;
}
};
class B:public A
{
int c;
public:
void addition()
{
c=b+get_a();
}
void display()
{
cout<<"After Addition"<<endl;
cout<<"a = "<<get_a()<<endl;
cout<<"b = "<<b<<endl;
cout<<"c = "<<c<<endl;
}
void main()
{
B obj;
obj.set_ab();
obj.addition();
obj.display_a();
obj.display();
obj.b=500;
obj.addition();
obj.display();
}
```

# Q27. 创建一个程序，以展示私有派生的单继承示例。

答案：

```
#include<iostream.h>
class A
{
public:
int a;
int b;
void set_ab()
{
cout<<"Enter the values for a and b variables"<<endl;
cin>>a>>b;
}
int get_a()
{
return a;
}
void display_a()
{
cout<<"a = "<<a<<endl;
}
};
class B:private A
{
int c;
public:
void set_ab()
{
cout<<"Enter the values for a and b variables"<<endl;
cin>>a>>b;
}
int get_a()
{
return a;
}
void addition()
{
    c = b + get_a();
}
void display()
{
    cout<<"After Addition"<<endl;
    cout<<"a = "<<get_a()<<endl;
    cout<<"b = "<<b<<endl;
    cout<<"c = "<<c<<endl;
}
};
void main()
{
    B obj;
    obj.set_ab();
    obj.addition();
    obj.display();
}
```

# Q28. 创建一个程序，以展示保护派生的单继承示例。

答案：

```
#include <iostream.h>
class MyBase{
protected:
    int i, j;    /* private to MyBase, but accessible by Myderived */
public:
    setdata(int a, int b) {
        i = a;
        j = b;
    }
    void showdata() {
        cout << "i = " << i << " \n" << "j : " << j << endl;
    }
};
class MyDerived : protected MyBase{    /* Inherit MyBase as protected */
    int k;
public:
    void setdata2() {
        setdata(34, 60);
        k = i * j;
    }
    void showall() {
        cout << "k : " << k << "\n";
        showdata();
    }
};
int main()
{
    MyDerived md;
    md.setdata2();
    md.showall();
    return 0;
}
// public member of Myderived
// public member of Myderived
```

# Q29. 创建一个程序，输入考生的个人信息及考试相关信息，并显示该考生的考试结果。

答案：

```
#include<iostream.h>
class Candidate // Base Class
{
protected:
int rollno;
char *name;
public:
void getDetail(int b,char *n)
{
rollno = b;
name = n;
}
void showDetail(void)
{
cout<< " The Name of Candidate \t: "<< name<< endl;
cout<< " The Roll No. Is \t: "<< rollno<< endl;
}
};
class ExamMarks:public Candidate // Derived Class 1
{
protected:
float m1,m2;
public:
void getMarks(float b,float c)
{
m1 = b;
m2 = c;
}
void showMarks(void)
{
cout<< " Marks In CP Is \t: "<< m1<< endl;
cout<< " Marks In Drawing Is \t: "<< m2<< endl;
}
};
class ExamResult:public ExamMarks // Derived Class 2
{
protected:
float total;
public:
void showExamResult(void)
{
total = m1 + m2;
showDetail();
showMarks();
cout<< " Total of The Two \t: "<< total<< endl;
}
};
void main()
{
    int x;
    float y,z;
    char n[20];
    cout<< "Enter Your Name:";
    cin>>n;
    cout<< "Enter The Roll Number:";
    cin>>x;
    ExamResult r1;
    r1.getDetail(x,n);
    cout<< "Enter Computer Programming Marks:";
    cin>>y;
    cout<< "Enter Drawing Marks:";
    cin>>z;
    r1.getMarks(y,z);
    cout<<endl<<"************** Exam Result **************"<< endl;
    r1.showExamResult();
    cout<<endl<<"*****************************************"<< endl;
}
```

# Q30. 创建一个程序，以展示多继承示例。

答案：

```
#include <iostream.h>
class MyBase1 {
    int a;
public:
    MyBase1(int x) {
        a = x;
    }
    int geta() {
        return a;
    }
};
class MyBase2 {
    int b;
public:
    MyBase2(int x) {
        b = x;
    }
    int getb() {
        return b;
    }
};
class MyDerived : public MyBase1, public MyBase2{
    int c;
public:
    MyDerived(int x, int y, int z) : MyBase1(z), MyBase2(y){
        c = x;
    }
    void show() {
     cout << geta() << ' ' << getb() << ' ';
     cout << c << '\n';
    }
};
int main()
{
 MyDerived object(9,8,7);
 object.show();
 return 0;
}
```

# Q31. 创建一个名为 Shape 的基类，其中包含计算各种图形面积的方法。现在，从 Shape 类派生两个类，即 Rectangle 和 Triangle，并在这些类中重写基类（Shape）的方法，以接受图形边长的值，然后计算该图形的面积。

答案：

```
#include<iostream.h>
class Shape
{
 protected:
 double arearect;
 double areatri;
 int x,y;
 public:
 virtual void get_data()
 {
 arearect=0;areatri=0;x=0;y=0;
 }
 virtual void area()
 {
 }
 virtual void display()
 {}
};
class Rectangle:public Shape
{
 public:
 void get_data()
 {
 cout<<"Enter the length of rectangle"<<endl;
 cin>>x;
 cout<<"Enter the breadth of rectangle"<<endl;
 cin>>y;
 }
 void area()
 {
 arearect=x*y;
 }
 void display()
 {
    cout<<"Area of rectangle = "<< area<<endl;
 }
};
class Triangle:public Shape
{
    public:
    void get_data()
    {
        cout<<"Enter the height of the triangle"<<endl;
        cin>>x;
        cout<<"Enter the base of the triangle"<<endl;
        cin>>y;
    }
    void area()
    {
        areatri=(x*y)/2;
    }
    void display()
    {
        cout<<"Area of triangle = "<< areatri<<endl;
    }
};
void main()
{
    Shape *p;
    Rectangle r1;
    Triangle t1;
    p=&r1;
    p->get_data();
    p->area();
    p->display();
    p=&t1;
    p->get_data();
    p->area();
    p->display();
}
```

# Q32. 创建一个程序，使用基类引用来访问虚函数。

答案：

```
#include <iostream.h>
class A {
public:
virtual void myFunc() {
    cout << "This is A's myFunc().\n";
}
};
class B1 : public A {
public:
void myFunc()
{
    cout << "This is B1's myFunc()\n";
};
};
class B2 : public A {
public:
void myFunc()
{
    cout << "This is B2's myFunc()\n";
};
};
// Use a A class reference parameter.
void f(A &r)
{
    r.myFunc();
}
int main()
{
    A aobj;
    B1 b1obj;
    B2 b2obj;
    f(aobj); // passing A object to f()
    f(b1obj); // passing B1 object to f()
    f(b2obj); // passing B2 object to f()
    return 0;
}
```

# Q33. 创建一个程序，使用基类引用来访问虚函数。

答案：

```
#include <iostream.h>
class Book
{
public:
virtual void getDescription() { cout<<"Book"<<endl; }
};
class Suspense : public Book
{
public:
virtual void getDescription()
{
cout<<"Suspense " ;
Book::getDescription();
}
};
class Thriller : public Suspense
{
public:
    virtual void getDescription() {
        cout<<"Thriller ";
        Suspense::getDescription();
    }
};

class Technical : public Thriller
{
public:
    virtual void getDescription() {
        cout<<"Technical ";
        Thriller::getDescription();
    }
};

void main()
{
    Technical tech;
    Book book;
    tech.getDescription();
    book.getDescription();
}
```

# Java 编程语言简介

## 目标

- 了解从 C++ 到 Java 编程语言的差异
- 了解 Java 字节码和 Java 虚拟机 (JVM)
- 探索 Java 支持的数据类型、变量和字面量
- 探索数组

作为 Java 程序员，您可能需要创建程序来处理同类型的信息。例如，您需要创建一个程序来存储班级中 25 名学生的学号。所有学号均为数值类型；因此，应将其存储在整型数据类型中。现在，您声明 25 个变量来存储 25 个学号。声明和记住如此大量的变量是一项非常繁琐的任务。为了摆脱这种繁琐工作，Java 提供了数组。使用数组，您可以只使用一个变量来存储大量相同数据类型的元素。但是，您不能删除数组中存储的元素。

本章首先讨论 Java 的需求及其随之而来的演变。此外，本章还帮助将 Java 与 C 和 C++ 等其他编程语言进行比较，并说明 Java 的特性。Java 环境（包括 Java 开发工具包 (JDK)、Java 平台组件和程序类型）也进行了讨论。您还将探索字节码的概念，字节码使 Java 能够实现平台独立性，以及随后执行字节码的 JVM。您还将探索 Java 支持的数据类型、变量和字面量的概念。最后，您将了解数组及其类型的概念、声明和初始化。

### 3.1 从 C++ 迈向 Java

当面向对象编程（OOP）概念被添加到 C 编程语言时，它便成为了 C++，程序员有了可供使用的新编程语言。C++ 允许程序员处理复杂程序和面向对象代码，这也有助于解决许多其他问题。C++ 由 Bjarne Stroustrup 在 20 世纪 80 年代初于美国新泽西州默里希尔的 AT&T 贝尔实验室开发。C++ 是 C 的扩展，主要增加了 Simula67 的类构造特性。由于类是主要的附加特性，Stroustrup 最初将这种新语言称为带类的 C。然而，后来在 1983 年，名称改为 C++。

C++ 在程序员中变得流行，大多数程序员认为 C++ 是完美的编程语言，没有其他编程语言能比 C++ 更好。然而，随着一个巨大的新编程环境——互联网——的普及，编程环境本身即将发生巨大变化。随着互联网的发展，出现了一种可用于



可在连接到 Internet 的 Web 服务器上执行的应用程序的开发。Java 编程语言的引入满足了这一需求。Java 的第一个版本于 1991 年推出，当时称为 Oak，而非 Java。Oak 的最初构想是创建一种与平台无关且面向对象的编程语言。Oak 背后的驱动灵感是创造一种可用于所有计算机的东西。Oak 于 1995 年更名为 Java，当时面向公众发布。现在，Java 已因 Internet 而普及，大量且不断增加的公司内部正因这一原因采用它来替代 C++。事实上，某些 C++ 版本，例如 Microsoft 的 C#，现在正在效仿 Java。让我们在下一节中了解 Java 字节码和 Java 虚拟机 (JVM)。

## 3.2 理解 Java 字节码和 Java 虚拟机 (JVM)

Java 本身被实现为 JVM，即实际运行 Java 程序的应用程序。当 JVM 安装在计算机上时，它可以运行 Java 程序。因此，Java 程序不需要自给自足，也不必包含实际在计算机上运行的所有机器级代码。相反，Java 程序被编译为紧凑的字节码，正是这些字节码被 JVM 读取和解释以运行您的程序。当您在 Internet 上下载 Java 小应用程序时，您实际上正在下载一个字节码文件。

这样一来，您的 Java 程序可以非常小，因为运行程序所需的所有机器级代码已经存在于目标计算机上，无需下载。要在所有计算机上托管 Java，Sun 只需重写 JVM 以在不同类型的计算机上运行。由于您的程序存储在字节码文件中，它将在安装了 JVM 的任何计算机上运行。这就是 Java 程序在不同计算机上执行时产生相同输出的原因。让我们探讨 Java 支持的数据类型。

## 3.3 解释数据类型

Java 是一种强类型语言，因此了解 Java 中可用的数据类型非常重要。您甚至不能在不指定数据类型的情况下在 Java 程序中声明变量。Java 中可用的数据类型可分为四大类：

- 整数：包括用于表示数值整数的 byte、short、int 和 long 数据类型
- 浮点数：使用 float 和 double 数据类型表示小数
- 字符：使用 char 数据类型表示字符
- 布尔：使用 boolean 数据类型表示逻辑值

让我们先从整数数据类型开始讨论。

### 整数数据类型

整数数据类型用于存储整数数据项。Java 提供四种整数数据类型来存储整数值 byte、short、int 和 long。由于 Java 仅支持有符号整数，这些整数类型具有负值和正值。在所有类型中，byte 是最小的整数数据类型，而 long 是最大的整数数据类型。表 1 说明了整数数据类型的宽度和范围。

| 数据类型 | 宽度（字节） | 范围 |
|---|---|---|
| byte | 1 | -128 到 127 |
| short | 2 | -32,768 到 32,767 |
| int | 4 | -2,147,483,648 到 2,147,483,647 |
| long | 8 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |

整数数据类型的几个示例如下：

```
byte x;
short sum;
int age;
long milliseconds;
```

在这里，x、sum、age 和 milliseconds 分别是 byte、short、int 和 long 数据类型的变量。如表 1 所示，不同类型的宽度不同，因此使用这些数据类型时必须小心。如果需要存储小数据，例如 25，则必须使用 byte 数据类型，因为它足以存储 25。如果使用 byte 以外的任何其他数据类型，它会不必要地分配额外内存空间，从而导致执行时间增加。

long 数据类型也可以通过在数据末尾追加 l 或 L 来声明。例如，125l 或 125L 表示 125 是 long 数据类型。

### 浮点数据类型

在 Java 中，要操作实数，使用浮点数据类型。Java 提供两种浮点数据类型 float 和 double。float 数据类型用于存储单精度数字，而 double 数据类型用于存储双精度数字。float 和 double 数据类型用于表示带有小数值的数字。float 数据类型最多可表示小数点后 7 位数字，而 double 数据类型可表示 15 位数字。表 2 描述了浮点数据类型的宽度和范围：

| 数据类型 | 宽度（字节） | 范围 |
|---|---|---|
| float | 4 | 负值为 -3.4e38 到 -1.4e-45，正值为 1.4e-45 到 3.4e38 |
| double | 8 | 负值为 -1.8e308 到 -4.9e-324，正值为 4.9e-324 到 1.8e308 |

浮点数据类型的示例在以下代码片段中显示：

```
float x=3.458f;
double d=3.24;
```

在前面的代码片段中，x 被声明并初始化为 float 数据类型，而 d 被声明为 double 类型。让我们在以下部分讨论这两种数据类型。

### float 数据类型

float 数据类型用于表示单精度值，这些值使用 32 位（4 字节）的内存空间。当您不需要存储高精度时，建议使用 float 数据类型。float 数据类型最多可存储小数点后 7 位数字。在声明和使用 float 数据类型时，必须在数据末尾添加 f 或 F 后缀。如果在没有 f 或 F 后缀的情况下声明和初始化 float 数据类型变量，会导致编译错误。因为在 Java 中，所有浮点数都被视为 double。例如，请参考代码片段：

```
float height=6.1; //incorrect
float height=6.1f; //correct
```

在前面的代码片段中，第一个声明不正确，因为数据末尾未添加 f 后缀，因此它被视为 double。

### double 数据类型

double 数据类型用于表示双精度值，这些值使用 64 位（8 字节）的内存空间。当您需要处理迭代计算（会导致更大宽度的值）时，建议使用 double 数据类型。虽然在 Java 中，所有浮点数都被视为 double，但您可以将 d 或 D 后缀与 double 类型的数据一起使用。是否对 double 数据类型使用 d 或 D 后缀都没有区别。例如，请参考以下代码片段：

```
double pi=3.14;
double pi=3.14d;
```

在前面的代码片段中，两个声明都正确且表示相同的 double 值。在讨论了两种浮点数据类型后，让我们在下一节讨论字符数据类型。

### 字符数据类型

字符数据类型用于表示和存储 Java 程序中的字符常量。Java 中可用的字符数据类型是 char。该数据类型遵循 Unicode 字符集来表示可由处理器唯一标识的字符。Unicode 是一种标准字符集，支持各种语言的所有国际字符，例如英语、拉丁语等。表 3 说明了字符数据类型的宽度和范围：

| 数据类型 | 宽度（字节） | 范围 |
|---|---|---|
| char | 2 | 0 到 65535 |

char 数据类型的示例如下：

```
char grade='A';
```

在前面的代码片段中，grade 变量被声明并用数据 'A' 初始化。在初始化字符数据类型时，必须记住将任何字符括在单引号内。

让我们在下一节了解布尔数据类型。

### 布尔数据类型

布尔数据类型表示两个逻辑值，即 true 或 false。让我们看看以下代码片段以初始化和使用布尔数据类型：

```
boolean x = true;
```

在前面的代码片段中，布尔数据类型的 x 变量被声明并初始化为 true。您也可以将其初始化为 false。此处讨论的所有数据类型在声明时不一定总是初始化。如果不初始化变量，它将根据其数据类型采用默认值。表 4 列出了所有数据类型的默认值：

| 数据类型 | 默认值 |
|---|---|
| byte | 0 |
| short | 0 |
| int | 0 |
| long | 0L |
| float | 0.0f |
| double | 0.0d |
| char | \u0000 |
| boolean | false |

在未向其分配其他值之前，所有数据类型都有其默认值。

您已了解 Java 中可用的不同数据类型及其默认值。现在，让我们在以下部分讨论变量。

## 3.4 理解变量

Java 为我们提供容器或占位符来在程序中存储数据。这些容器称为变量，因为存储在其中的值在程序执行过程中可以更改。要在 Java 程序中声明变量，需要使用数据类型和标识符的组合。标识符是赋予变量的名称，并



它必须是一个逻辑名称。变量必须在程序中使用之前声明。声明变量的语法如下：

```
dataType variable;// declaring variable
```

在上述语法中，dataType 指定有效的 Java 数据类型，例如 int、byte、short、char 等。variable 可以是遵循名称命名规范的任何名称。

除了在声明语句中声明单个变量外，您还可以声明多个特定数据类型的变量。在声明语句中声明多个变量的语法如下：

```
datatype variable1, variable2,...,variableN;// declaring more than one
```

如上述语法所示，如果一次声明多个变量，它们必须用逗号 (,) 分隔。您必须始终记得用分号 (;) 终止变量声明。声明变量后，让我们现在看看如何按以下语法对其进行初始化：

```
dataType variable = val;// initializing a variable
```

在上述语法中，val 表示用于初始化变量的值。除了在声明变量时对其进行初始化外，还可以在声明之后稍后对其进行初始化。以下语法显示如何在声明后初始化变量：

```
datatype variable;
.
.
variable=val;
```

在上述语法中，变量首先被声明，然后稍后初始化。

Java 中的变量分为以下三种主要类型：

- 实例变量
- 类变量
- 局部变量

让我们在以下小节中详细讨论所有这些变量类别。

## 使用实例变量

实例变量作为类的成员在类内部声明，并在类的对象被实例化时创建。实例变量与对象相关联，每个对象可以有不同的值。为每个对象的实例变量分配独立的内存空间。只要关联的对象可用，实例变量在程序中即可用。一旦关联的对象超出作用域，关联的实例变量将不再可访问。以下代码片段声明实例变量：

```
class InstanceVar {
int var1;
.
.
}
```

```
public static void main(String arr[]) {
   InstanceVar obj1=new InstanceVar();
   InstanceVar obj2=new InstanceVar();
}
```

在上述代码片段中，var1 变量是实例变量。当 obj1 和 obj2 对象被实例化时，为每个对象的 var1 分配独立的内存空间。让我们在下一小节中了解类变量。

## 使用类变量

类变量也作为类的成员在类内部声明，但使用 static 关键字。类变量与类相关联，该类的所有对象只分配一个内存空间。换句话说，该类的所有对象共享类变量的相同值。只要关联的类存在，类变量在程序中即可用。以下代码片段声明类变量：

```
class Classvar {
   int var1;
   static int var2;
   .
   .
   public static void main(String arr[]) {
      Classvar obj1=new Classvar();
      Classvar obj2=new Classvar();
   }
}
```

在上述代码片段中，var1 是实例变量，而 var2 是类变量，因为它使用 static 关键字声明。图 1 显示了实例变量和类变量之间的区别：

![](img/f9857ae7ef08568f471b41c07cb64954_212_0.png)

图 1：实例变量和类变量的区别

在图 1 中，var1 变量为 obj1 和 obj2 分配独立的内存空间，而 var2 变量为两个对象分配单个内存空间。obj1 和 obj2 对象各自拥有 var1 实例变量的独立副本，而两个对象共享 var2 类变量的同一副本。

让我们在下一小节中讨论局部变量。

## 学习局部变量

除了声明实例变量和类变量外，您还可以在类中声明局部变量。局部变量在块或方法内部声明。在块或方法中声明的局部变量仅对该块或方法可见。它不能在块或方法外部访问。局部变量在其声明块或方法执行期间保持活动状态。以下代码片段在 method() 方法内部声明局部变量。

```
class LocalVar {
    int var1;
    static int var2;
    .
    void method1() {
        int lc1var=10;
        .
    }
}
```

在上述代码片段中，lc1var 变量在 method1() 方法内部声明。lc1var 变量只能在 method1() 方法内部使用。同样，局部变量也可以在由左大括号 { 和右大括号 } 定义的块内部声明。在块内部声明的变量仅在该程序块内可见。以下代码片段在程序块内部声明局部变量：

```
class LocalVar {
    int var1;
    static int var2;
    .
    {
        int localvar=10;
        .
    }
}
```

在上述代码片段中，localvar 变量是在程序块内部声明的局部变量。localvar 变量在其声明块之外不可访问。除了单个块外，您的程序中还可以有嵌套块。这些嵌套块可以有自己的局部变量声明。在嵌套块的情况下，您不得在内部块中声明与外部块中声明的变量名相同的局部变量。以下代码片段显示如何在嵌套块中声明变量：

```
class LocalVar {
    int var1;
    static int var2;
    .
    {
        int localvar=10;
        .
    }
}
```

```
{
    char grade='A';
    .
    .
    {
    int roll=1;
    .
    }
    }
}
```

在上述代码片段中，localvar、grade 和 roll 局部变量在嵌套程序块中声明。在外部块中声明的局部变量（localvar）在内部块内可访问，而内部块中的变量（grade、roll）在外部块内不可访问。

让我们在下一节中讨论字面量。

## 3.5 使用字面量

在 Java 程序中，您可以将字面量值赋给变量。字面量是指可根据程序要求更改的常量值。Java 程序中原始数据类型值的源代码表示称为原始字面量。这些原始字面量可以是程序中使用的整数、浮点数、布尔值或字符。原始字面量的一些示例如下：

| 值 | 说明 |
|---|---|
| 24 | //int 字面量 |
| 124.543 | // double 字面量 |
| true | // 布尔字面量 |
| 'v' | // 字符字面量 |

在上述示例中，24 是整数值，124.543 是浮点数，true 是布尔字面量，v 是字符值。现在，让我们详细讨论以下字面量：

- 整型字面量
- 浮点型字面量
- 布尔型字面量
- 字符型字面量
- 字符串字面量

## 整型字面量

根据程序要求，整数可以采用以下三种表示形式：

- 十进制（基数 10）
- 八进制（基数 8）
- 十六进制（基数 16）

### 十进制字面量

十进制字面量常用于表示现实生活中的数字。它们的基数为 10，并使用 0 到 9 之间的数字来表示所有数字。与其他整数表示形式相比，整数的十进制表示不使用任何前缀。列表 1 显示十进制字面量的表示（您可以在 code/chapter 3 文件夹的 CD 中找到 DecimalRep.java 文件）：

### 列表 1：演示十进制表示

```
class DecimalRep {
public static void main(String args[]) {
int sixteen=16;
System.out.println("Decimal Sixteen="+sixteen);
}
}
```

在列表 1 中，整数值 (16) 以十进制表示法表示，并赋给 int 类型变量 sixteen。这里，您可以注意到 (16) 后未使用任何前缀；但是，在八进制和十六进制字面量的情况下，会使用前缀。图 2 显示 DecimalRep 类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_215_0.png)

### 图 2：执行 DecimalRep 类

### 八进制字面量

表示整数的另一种方式是八进制表示，其基数为 8。它仅使用 8 个数字（从 0 到 7）来表示所有数字。在 Java 中，八进制数前带有前缀 0（零），用于通知编译器该数以八进制形式表示。列表 2 显示八进制字面量的表示（您可以在 code/chapter 3 文件夹的 CD 中找到 OctalRep.java 文件）：

### 列表 2：八进制表示

```
class OctalRep {
public static void main(String args[]) {
int five=05; // value of five is equal to decimal 5
int eight=010; // value of eight is equal to decimal 8
int ten=012; // value of ten is equal to decimal 10
System.out.println("octal value 012 is equivalent to "+ten+" in decimal");
}
}
```

在列表 2 中，five、eight 和 ten 是整数变量，正在被赋予八进制字面量。请注意所有八进制数中的前缀 0（零），它通知 JVM 所赋值的数以八进制表示。图 3 显示 OctalRep 类的编译和执行：



![](img/f9857ae7ef08568f471b41c07cb64954_216_0.png)

图 3：显示 OctalRep 类的输出

## 十六进制字面量

十六进制表示法中整数的基数为 16。它使用 10 个数字和 6 个特殊符号/字符来表示数字。十六进制表示法使用的数字是 0 到 9，使用的特殊符号是 a、b、c、d、e 和 f。十六进制表示法中 0-9 的表示与十进制表示法相同。十六进制表示法中 10 到 15 的相应表示如下：

- 10 a 或 A
- 11 b 或 B
- 12 c 或 C
- 13 d 或 D
- 14 e 或 E
- 15 f 或 F

在使用十六进制表示法表示整数时，必须考虑的一个重要方面是前缀 0x（数字 0 后跟字母 x）。所有十六进制表示都必须以 0x 或 0X 开头，以告知 JVM 给定的数字是十六进制形式。清单 3 展示了十六进制表示法中的整数表示（你也可以在 CD 的 code\chapter 3 文件夹中找到 HexaDecimalRep.java 文件）：

清单 3：演示十六进制表示

```
class HexaDecimalRep {
public static void main(String ar[]) {
int a=0x5; // value of a is equivalent to decimal 5
int b=0Xf; // value of b is equivalent to decimal 15
int c= 0xd; // value of c is equivalent to decimal 13
System.out.println("decimal five = "+a);
System.out.println("decimal fifteen = "+b);
System.out.println("decimal thirteen ="+c);
}
}
```

图 4 显示了 HexaDecimalRep 类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_216_1.png)

图 4：执行 HexaDecimalRep 类

默认情况下，所有三种整数表示（十进制、八进制和十六进制）都被视为 int 类型，但我们也可以将这些整数字面量赋值给带有后缀 l 或 L 的 long 类型变量，如以下代码片段所示：

```
long distance=65347L; // a decimal integer literal is assigned
long length=0xCCCL; // a hexadecimal integer literal is assigned
```

现在，在讨论了表示整数字面量的所有三种形式之后，让我们讨论浮点字面量，它们为变量提供小数值。

## 浮点字面量

在 Java 程序中，整数表示为整数，但小数使用浮点值表示和赋值。Java 程序中浮点值的源代码表示称为浮点字面量。浮点数由整数和小数点组成，如以下代码片段所示：

```
double distance=43213.13245;
```

在前面的代码片段中，你将浮点字面量表示为 43213.13245，其中第一部分是 43213，后跟小数点 (.)，第二部分是 13245。

在 Java 编程语言中，默认情况下，浮点字面量定义为宽度为 64 位的 double。如果将浮点字面量赋值给 float 类型的变量，而不使用后缀 F，则会生成编译错误。该错误指出可能丢失精度，因为 float 数据类型的宽度为 32 位。

清单 4：通过 float 数据类型演示浮点表示

```
class FloatingPointRep {
    public static void main(String ar[]) {
        float height=6.45; // this statement will generate error
        System.out.println("Height="+height);
    }
}
```

编译 FloatingPointRep.java 文件时，会生成如图 5 所示的编译错误：

![](img/f9857ae7ef08568f471b41c07cb64954_217_0.png)

图 5：显示可能丢失精度的错误

图 5 显示，编译器生成一个错误，指出赋给 height 变量的字面量需要是 float 而不是已赋给它的 double。指出可能丢失精度的编译错误之所以发生，是因为左侧变量的宽度比赋给它的字面量窄。

为避免此类编译错误，你可以在程序中明确承担精度损失的责任，这意味着你可以在赋值的浮点字面量末尾添加 F 或 f。当编译器遇到带有后缀 F 或 f 的浮点字面量时，它会得出结论：程序员已知晓可能的精度损失，因此编译器不会显示任何错误。以下代码片段展示了在 FloatingPointRep 类中通过 float 数据类型正确实现浮点字面量：

```
class FloatingPointRep {
public static void main(String arr[]) {
float height=6.45f;
System.out.println("Height="+height);
}
}
```

在前面的代码片段中，f 被添加到浮点字面量 6.45 的末尾，以明确向编译器表明程序员已知晓可能的精度损失，从而不会生成任何编译错误。

同样，在将浮点字面量赋值给 double 数据类型时，也可以指定 D 或 d，但这是可选的，因为默认情况下浮点字面量是 double 值。以下代码片段显示了一个示例，其中在将 double 值赋给 height 变量时添加了 D：

```
double height=67582.4545d;
double height=67582.4545;
```

在前面的代码片段中，两种表示相同且正确，尽管第二种表示未使用 D。如果浮点字面量中用逗号 (,) 代替小数点 (.)，则该表示不正确。请考虑以下代码片段：

```
double distance=1245,675; //this representation is incorrect and the compiler will generate an error
```

除了整数和浮点字面量外，我们还有布尔字面量，其值可以是 true 或 false。现在，让我们详细讨论布尔字面量。

## 布尔字面量

在 Java 中，布尔值是条件的结果，返回 true 或 false。布尔值的源代码表示称为布尔字面量。可能的两个布尔字面量是 true 和 false。你必须知道，与 C 和 C++ 编程语言不同，在 Java 中，布尔字面量不能表示为数字形式，即 0 表示 false，1 或任何其他数字表示 true。换句话说，Java 编程语言不支持任何数字作为 true 和 false 布尔字面量。请考虑以下代码片段以演示布尔变量的赋值：

```
boolean status=true; // no error
boolean status=1; // will generate compilation error
```

在前面的代码片段中，`boolean` 字面量的第一个赋值是正确的，并且可以在没有任何编译错误的情况下执行。然而，`boolean` 字面量的第二个赋值是不正确的，因为将 1 赋给 boolean 数据类型会导致编译错误。清单 5 显示了 BooleanRep 类，由于 `boolean` 字面量赋值不正确而生成编译错误（你可以在 CD 的 code/chapter 3 文件夹中找到 BooleanRep.java 文件）：

清单 5：演示布尔字面量表示

```
class BooleanRep {
public static void main(String ar[]) {
boolean status=1; // this statement will generate error
if(status) {
System.out.println("Here Status = "+status);
}
}
}
```

编译 BooleanRep.java 文件时，会生成如图 6 所示的编译错误：

![](img/f9857ae7ef08568f471b41c07cb64954_219_0.png)

图 6：显示类型不兼容错误

图 6 显示了编译错误，指出类型不兼容，即将 `int` 值赋给 `boolean` 类型的 status 变量，而不是赋给 `boolean` 值。以下代码片段显示了在 BooleanRep 类中正确初始化 status 变量：

```
class BooleanRep {
public static void main(String ar[]) {
boolean status=true;
if(status) {
System.out.println("Here Status = "+status);
}
}
}
```

要在程序中表示字符，Java 为我们提供了字符字面量。现在，让我们详细学习字符字面量。





### 字符常量

在 Java 中，单个字符值的源代码表示称为字符常量。Java 中的字符常量由单个字符或用单引号括起来的转义序列字符表示。以下代码片段显示了一些字符常量：

```
char letter='A';
char value='y';
char newline='\n';
```

在前面的代码片段中，表示了字符常量 A、y 和 \n（换行的转义序列字符）。必须理解的是，字符常量也可以使用其 Unicode 值表示。这些 Unicode 值以 \u 开头。以下代码片段显示了分配了 Unicode 值的字符：

```
char character ='\u004A';
```

在前面的代码片段中，您可以看到字符 J 被表示为 Unicode 字符。您必须知道字符是 16 位无符号整数，并且只能为字符分配适合无符号 16 位范围（即 65535）的数字常量。请考虑以下代码片段以了解字符常量的赋值：

```
char characterA=65; // an integer literal representation of character A
char characterB=0102; // an octal literal representation of character B
char characterC=0x43; // a hexadecimal representation of character C
```

在前面的代码片段中，不同的整数常量值被赋给字符常量，且全部合法，因为它们都在无符号 16 位范围内。但是，如果您为字符分配超出无符号 16 位范围的整数常量，则编译器会生成错误，前提是您没有显式地对其值进行类型转换。请考虑以下代码片段：

```
char illegalchar=67875;
```

在编译期间，前面的代码片段会生成错误。如果您为字符分配不在无符号 16 位范围内的整数常量，则必须通过类型转换显式地通知编译器。例如，以下代码片段将整数常量显式类型转换为 char：

```
char legalchar=(char)67875;
```

在这里，整数常量 67875 超出了无符号 16 位范围，因此通过在其前面添加 char 对其进行类型转换。这种类型转换向编译器表明程序员意识到可能出现的精度损失，因此编译器不会生成任何错误。

除了本章迄今讨论的所有原始常量外，有时您也可能会遇到 String 字符串常量。虽然 String 在 Java 中不是原始数据类型，但 String 值可以表示为常量。让我们现在在下一小节中详细讨论 String 字符串常量。

### 字符串常量

与 C++ 不同，在 Java 编程语言中，String 被视为一个类而不是原始数据类型，因此所有字符串常量都是 String 类对象的值。String 对象值的源代码表示称为字符串常量。字符串常量是用双引号括起来的字符集合。以下代码片段表示字符串常量：

```
String msg="Welcome to Java Programming";
System.out.println(msg);
```

在前面的代码片段中，首先将一个字符串常量作为值赋给 String 对象 msg，然后将赋值的常量显示在标准输出控制台上。

在了解 Java 支持的数据类型、变量和常量后，让我们来学习 Java 程序的类型。

## 3.6 了解 Java 程序的类型

Java 程序员可以根据需求创建 Java 应用程序或 Java 小应用程序。在 Java 中，您可以创建以下类型的程序：

- 应用程序
- 小应用程序

现在让我们详细讨论每种类型。

### 定义 Java 应用程序

Java 应用程序是使用 Java 编程语言创建的程序。Java 应用程序是基于控制台、基于字符用户界面（CUI）和基于图形用户界面（GUI）的独立应用程序。一旦您习惯于创建应用程序，就会发现使用 Java 创建应用程序也与使用任何其他编程语言创建应用程序一样简单。要执行 Java 应用程序，需要执行以下步骤：

- 使用 javac 编译器编译 Java 源代码，将源代码转换为字节码。
- 使用 java 解释器执行字节码。

除了应用程序，您还可以在 Java 中创建小应用程序。让我们在下一小节中了解小应用程序。

### 定义 Java 小应用程序

小应用程序是用 Java 编程语言编写的程序，可以像将图像包含在页面中一样将其包含在 HTML 页面中。小应用程序可用于静态和动态网页，以显示内容或通过页面共享信息。您需要导入 java.applet 包，该包提供类来创建小应用程序或允许小应用程序与其小应用程序上下文通信。

小应用程序上下文是负责加载和运行小应用程序的应用程序。例如，小应用程序上下文可以是 Web 浏览器或小应用程序开发环境。换句话说，小应用程序是设计用于通过 Internet 传输并由兼容 Java 的 Web 浏览器执行的 Java 应用程序。让我们在下一节中探讨 Java 中的数组。

## 3.7 探索 Java 中的数组

数组是一组数据存储位置，每个位置都保存相同类型的数据。可能存在一种情况，即需要为大量数据项存储相似类型的值。例如，要存储 50 个人的电话号码，通常需要声明 50 个变量，每个变量存储一个号码，这不是正确的方法，而且是一项非常繁琐且耗时的任务。

使用数组，我们可以声明一个能够存储所有 50 个数字的单个变量。使用数组的优点是，它们通过用一两条语句替换多条语句来简化编程。但是，数组的大小无法修改。数组中存储的所有值都被视为元素。数组中的所有元素都存储在特定的索引号上。数组中的索引号从 0 开始，一直到数组的大小。例如，如果您创建了一个存储 5 个元素的数组，则索引号范围为 0-4，即第 5 个元素通过索引号 4 访问。图 7 解释了数组中的索引：

![](img/f9857ae7ef08568f471b41c07cb64954_222_0.png)

图 7：显示数组索引

在图 7 中，您可以看到第 0 个元素显示第一个索引，而第 4 个元素显示第 5 个索引。让我们在以下标题下讨论数组：

- 一维数组
- 多维数组
- 使用对象数组
- 使用 System.arrayCopy() 方法

让我们按给定顺序开始学习数组。

### 使用一维数组

一维数组是具有一个维度的数据存储位置集合。与任何数组关联的索引数量即为其维度。在一维数组中，数组元素由单个索引值表示。这里，我们讨论使用一维数组的以下高级步骤：

- 声明一维数组
- 创建一维数组
- 初始化一维数组
- 使用一维数组开发程序

现在，让我们在下一节中讨论这些步骤。

### 声明一维数组

开始使用数组的第一步是声明数组。在 Java 中，数组的声明方式与声明数据变量相同。声明一维数组的语法是：

```
data_type var_name [ ];
```

在前面的语法中：

- `data_type` 是数组的数据类型，指定将存储在数组中的元素类型。
- `var_name` 是数组的名称。

声明一维数组的另一种语法是：

```
data_type [ ] var_name;
```

以下代码片段显示了名为 roll_no 和 tele_no 的 int 数据类型数组的声明：

```
int roll_no [];
int [] tele_no;
```

前面代码片段中给出的两个数组均已根据 Java 语法正确声明。声明数组并不意味着创建数组。要创建数组，必须为其分配内存。在为数组分配内存之前，`null` 值会被赋给声明的数组。

让我们在下一节中创建一个一维数组。

### 创建一维数组

声明一维数组后，下一步是通过为其分配内存来实际创建该数组。new 运算符用于为数组分配内存。创建一维数组的语法如下：

```
var_name = new data_type [ size ];
```

在前面的语法中：

- `var_name` 是前一节中声明的数组的名称
- `new` 是运算符，用于为 `var_name` 分配内存。
- `data_type` 是将存储在数组中的元素的数据类型。
- `size` 是将存储在数组中的元素总数。

分配给数组的总内存取决于数组元素的 data_type 和数组的大小。以下示例创建大小为 10 的数组：

```
roll_no = new int [10];
```

根据前面的示例，roll_no 数组可以存储的元素总数为 10。分配给 roll_no 数组的总内存量为 40 字节。roll_no 数组被分配 40 字节，因为元素总数为 10 且元素的数据类型为 int。int 类型的元素占用 4 字节，因此，4 * 10 = 40。




你也可以将数组的声明和创建合并在一个步骤中，如下面的代码片段所示：

```
int roll_no [] = new int [10];
```

将声明和创建合并在一个步骤中可以节省时间。现在，当数组 roll_no 创建完成后，就可以对其进行初始化了。我们将在下一小节中初始化一维数组。

## 初始化一维数组

向数组中添加值称为初始化。初始化一维数组的语法如下：

```
var_name [ index_no ] = value;
```

在上述语法中：

- var_name 是数组名。
- index_no 是要存储值的数组索引。
- value 可以是任何数字或字符，将存储在 index_no 处。

请参见下面的示例来初始化数组：

```
roll_no [0] =121;
roll_no [1] =122;
roll_no [2] =123;
roll_no [3] =124;
roll_no [4] =125;
roll_no [5] =126;
roll_no [6] =127;
roll_no [7] =128;
roll_no [8] =129;
roll_no [9] =130;
```

你也可以在声明数组的同时对其进行初始化。如果在声明数组时进行初始化，则不需要使用 new 关键字为数组元素分配内存。你也不需要指定数组的大小。在声明数组时初始化数组的语法如下：

```
data_type var_name [] = { array_element1, array_elements2, array_elementn};
```

在上述语法中：

- data_type 是数组的数据类型，用于指定将存储在数组中的元素类型。
- var_name 是数组的名称。
- array_element1 是第一个数组元素，将存储在数组中。你可以在数组中存储 n 个元素。所有数组元素必须用逗号分隔。

在声明数组时初始化数组时，你不需要指定数组大小。这是因为，JVM 在运行时会根据添加到数组中的元素总数自行计算数组大小。因此，JVM 还会根据计算出的数组大小在内部为数组分配内存。下面的示例在声明数组时初始化数组 roll_no：

```
int roll_no [] = { 121, 122, 123, 124, 125, 126, 127, 128, 129, 130};
```

你也可以将一个数组对象赋值给另一个数组对象，如下面的代码片段所示：

```
int roll_no [] = {121, 122, 123};
int roll_no1 [] ;
roll_no1 = roll_no;
```

现在，你已经学习了如何初始化数组。你可以在下一小节中开始使用它。

## 使用一维数组开发程序

初始化一维数组后，你可以显示数组元素，也可以对其执行加法、减法等操作。清单 6 从存储在一维数组中的元素中分离并显示偶数值（你可以在光盘的 code/chapter 3 文件夹中找到 ArrayExample1.java 文件）：

- 清单 6：显示分离和显示偶数值的程序

```
public static void main(String args[]) {
 int x;
 int even[];
 even = new int[10];
 even [0]=121;
 even [1]=142;
 even [2]=149;
 even [3]=163;
 even [4]=163;
 even [5]=174;
 even [6]=174;
 even [7]=129;
 even [8]=138;
 even [9]=146;
 for (x=0; x<even.length;x++) {
 if(even[x]%2==0) {
 System.out.println(even[x]+ " is an even number");
 }
 }
 }
}
```

在清单 6 中，声明了一个名为 even 的 int 类型的一维数组。然后用 10 个数值对数组进行初始化。这些值使用 for 循环访问，数组中存储的每个值都使用其各自的索引号进行访问。访问到的值随后被检查是否为偶数，并逐个显示。在 for 循环中，你使用了 even 数组的 length 变量来执行循环直到分配的大小。length 变量是一个内置的 Java 变量，用于存储数组大小。清单 6 的输出如图 8 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_226_0.png)

图 8：显示 ArrayExample1 类的输出

关于一维数组的内容就介绍到这里。现在，我们将在下一小节中学习多维数组。

## 使用多维数组

到目前为止，我们只看到过一维数组，其中只能分配一个值，但也可能存在需要更多值来表示数组元素的情况。在这种情况下，可以使用多维数组来表示数据。

多维数组也称为数组的数组。声明、创建、初始化和使用多维数组的过程将在以下标题中讨论：

- 声明多维数组
- 创建多维数组
- 初始化多维数组
- 声明不规则多维数组
- 使用多维数组开发程序

现在，让我们在以下小节中讨论这些过程。

## 声明多维数组

声明多维数组是开始使用多维数组的第一步。声明多维数组的语法是：

```
data_type var_name [ ] [ ];
```

在上述语法中：

- data_type 是数组的数据类型，用于指定将存储在数组中的元素类型。
- var_name 是数组的名称。
- [ ] 是第一个/左侧括号对，表示行号。
- [ ] 是第二个/右侧括号对，表示列号。

声明多维数组的另一种语法如下：

```
data_type [ ] [ ] var_name;
```

下面的示例声明了名为 even_no 和 odd_no 的 int 类型数组：

```
int even_no [ ] [ ];
int [ ] [ ] odd_no;
```

上述示例中的两个数组均已根据声明多维数组的 Java 语法正确声明。现在，当多维数组声明完成后，你可以继续创建多维数组。

## 创建多维数组

声明多维数组后，下一步是通过为其分配内存来实际创建该数组。为多维数组分配内存的过程与为一维数组分配内存的过程类似，只是语法不同。创建多维数组的语法如下：

```
var_name = new data_type [rows] [columns];
```

在上述语法中：

- **var_name** 是上一节中声明的多维数组的名称。
- **new** 是运算符，用于为数组分配内存。
- **data_type** 是将存储在数组中的元素的数据类型。
- **rows** 是多维数组中的总行数。
- **columns** 是多维数组中每行的总列数。

你也可以将数组的声明和创建合并在一个步骤中，如下面的代码片段所示：

```
int even_no [ ] [ ] = new int [2] [3];
```

将声明和创建合并在一个步骤中可以节省时间。上述示例创建了一个包含 2 行 3 列的多维数组，如图 9 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_227_0.png)

图 9：显示具有 2 行 3 列的多维数组

现在，当多维数组 even_no 创建完成后，就可以对其进行初始化了。

## 初始化数组

初始化多维数组的过程与初始化一维数组的过程类似。初始化多维数组的语法如下：

```
var_name [ row_no ] [ col_no ] = col_val;
```

在上述语法中：

- **var_name** 是数组名。
- **row_no** 是多维数组中的行号。
- col_no 是多维数组中的列号。
- col_val 是将存储在指定行的指定列号处的值。

请参见下面的示例来初始化多维数组：

```
even_no[0][0] = 2;
even_no[0][1] = 4;
even_no[0][2] = 6;
even_no[1][0] = 8;
even_no[1][1] = 10;
even_no[1][2] = 12;
even_no[2][0] = 14;
even_no[2][1] = 16;
even_no[2][2] = 18;
```

你也可以在声明多维数组的同时对其进行初始化。如果在声明多维数组时进行初始化，则不需要使用 `new` 关键字为数组元素分配内存。你也不需要指定数组的大小。在声明数组时初始化数组的语法如下：

```
data_type var_name [ ] [ ] = {{{row0_col0, row0_col1, row0_coln}, { row1_col0, row1_col1, row1_coln}}};
```

在上述语法中：

- `data_type` 是多维数组的数据类型，用于指定将存储在多维数组中的元素类型。
- `var_name` 是数组的名称。
- 第二个花括号中的 `row0_col0` 表示第 0 行第 0 列的数组元素。一个花括号表示一行，而列数可以扩展到第 n 个大小。
- 第三个花括号中的 `row1_col0` 表示第 1 行第 0 列的数组元素。

在声明数组时初始化数组时，你也不需要指定行号。这是因为，JVM 在运行时会根据多维数组中由逗号分隔的花括号总数自行计算行号。因此，JVM 会根据计算出的数组大小在内部为多维数组分配内存。下面的示例在声明数组时初始化多维数组 `odd_no`：

```
int odd_no [ ] [ ] = {{3, 5, 7}, {1, 7, 9}, {5, 55, 35}};
```

所有行的列数相同的多维数组称为均匀多维数组。在 Java 中，你还可以创建列数不一的多维数组。

## 创建不规则多维数组

行的列数不一的多维数组称为不规则多维数组。声明不规则多维数组的过程与声明均匀多维数组的过程相同。但是，创建不规则多维


多维数组不同。以下示例展示了不规则多维数组的创建：

```java
int mul[][] = new int[2][];
```

在前面的示例中，您可以看到只指定了行数，因此可以手动指定列数，如以下代码片段所示：

```java
mul[0] = new int[1];
mul[1] = new int[3];
```

在前面的代码片段中，第一行分配了1列，第二行分配了3列。前面代码片段的图示表示如图10所示：

![](img/f9857ae7ef08568f471b41c07cb64954_229_0.png)

### 图10：不规则多维数组

关于声明、创建和初始化多维数组的内容就介绍到这里。现在让我们创建一个使用多维数组的Java程序。

## 使用多维数组开发程序

在本节中，您将创建一个程序来显示多维数组中存储的奇数值。清单7声明、创建、初始化并使用了一个多维数组（您可以在CD的code/chapter 3文件夹中找到ArrayExample2.java文件）：

### 清单7：使用多维数组显示奇数值的程序

```java
public class ArrayExample2
{
    public static void main(String args[])
    {
        int [][] muld= new int [2] [3];
        int i, j;
        int k=1;
        for(i=0;i<2;i++)
        {
            for (j=0;j<3;j++)
            {
                muld[i][j]=k;
                k=k+2;
            }
        }
        for(i=0;i<2;i++)
        {
            for(j=0;j<3;j++)
            {
                System.out.print(muld[i][j]+"");
            }
        }
    }
}
```

在清单7中，创建了一个包含2行3列的多维数组muld。然后使用for循环将前6个奇数值初始化到多维数组中。前3个奇数值分配给第一行，其余分配给第二行。然后显示这些值，如图11所示：

![](img/f9857ae7ef08568f471b41c07cb64954_230_0.png)

关于在Java中声明、创建、初始化和使用基本数据类型数组的内容就介绍到这里。除了创建基本数据类型数组外，您还可以在Java中创建类对象数组。

## 使用对象数组

在Java中，也可以创建对象数组来存储和处理对象。声明和创建对象数组的过程与声明和创建基本数据类型数组的过程类似。当我们创建对象数组时，数据类型会被类名替换。以下是声明和创建对象数组的语法：

```
class_name arr_name [ ] = new class_name [size];
```

在上述语法中：

- class_name 是存储在对象数组中的对象所属类的名称。
- arr_name 是要创建的数组的名称。
- new 是Java运算符，用于为数组分配内存。
- size 是数组可以容纳的对象数量。

现在假设您有一个名为ArrayExample3的类。我们需要创建该类的对象数组。使用以下语法创建ArrayExample3类的对象数组：

```
ArrayExample3 a_obj [ ] = new ArrayExample3 [2];
```

a_obj数组可以容纳2个ArrayExample3类的对象。要使用a_obj数组，您需要为每个ArrayExample3索引创建并存储2个对象。以下代码片段初始化a_obj数组：

```
a_obj [ 0 ] = new ArrayExample3();
a_obj [ 1 ] = new ArrayExample3();
```

### 清单8：使用对象数组

```java
class ArrayExample3
{
   public void display()
   {
      System.out.println ( " Array of objects " );
   }
   public static void main ( String args[] )
   {
      ArrayExample3 a_obj [] =new ArrayExample3[3];
      a_obj [0]=new ArrayExample3();
      a_obj [1]=new ArrayExample3();
      a_obj [2]=new ArrayExample3();
      a_obj [1].display();
   }
}
```

在清单8中，创建了一个名为a_obj的数组，用于容纳3个ArrayExample3类的对象。然后，用三个ArrayExample3对象初始化a_obj对象。之后，使用a_obj[1]索引调用ArrayExample3类的display()方法。图12显示了清单8的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_231_0.png)

### 图12：显示ArrayExample3类的输出

在Java中，您还可以使用System类的arraycopy()方法将一个数组复制到另一个数组，而无需编写所需代码。让我们在下一节中了解arraycopy()方法。

## 使用System.arraycopy()方法

arraycopy()是System类的一个方法，用于将一个数组的元素复制到另一个数组。使用此方法的好处是，您可以将整个数组复制到另一个数组，也可以复制指定范围内的数组元素。此方法还节省了您编写长而复杂的程序来将一个数组复制到另一个数组所花费的时间。使用System.arraycopy()方法的语法如下：

```
System.arraycopy(object first_array, int start_position, object second_array, int start_pos2, int num_element);
```

在上述语法中：

- System.arraycopy 是用于将一个数组复制到另一个数组的方法。
- Object first_array 是第一个数组的名称。
- int start_position 是第一个数组中的起始位置，第一个数组的元素将从此位置复制到第二个数组。
- Object second_array 是第二个数组的名称。
- int start_pos2 是第二个数组中的起始位置。它是第一个数组的元素开始复制的位置。如果第二个数组的任何元素存在于该位置，则将被第一个数组的元素覆盖。
- int num_element 表示要复制到第二个数组的第一个数组元素的总数。

清单9展示了如何将数组元素复制到另一个数组（您可以在CD的code/chapter 3文件夹中找到ArrayExample4.java文件）：

### 清单9：使用System.arraycopy()方法

```java
class ArrayExample4
{
    public static void main (String args[])
    {
        char start_arr[] = { 'A','k','a','n','k','s','h','a','' , '' };
        char target_arr[] = new char[10];
        System.out.print("Starting Array has name ---- " );
        for( int x=0; x<start_arr.length; x++)
        {
            System.out.print(start_arr[x]);
        }
        System.out.print("\n");
        System.arraycopy(start_arr, 0, target_arr,0, 9);
        System.out.print("After copying the Target Array has name ----" 
        );
        for( int y=0; y<target_arr.length; y++)
        {
            System.out.print(target_arr[y]);
        }
        System.out.print("\n");
    }
}
```

在清单9中，创建了两个字符类型数组，分别名为start_arr和target_arr。start_arr数组也用一些字符值初始化，而target_arr数组未初始化。target_arr数组未初始化是因为我们将start_arr的内容复制到target_arr。创建这两个数组后，显示start_arr中存储的值。然后，应用System.arraycopy()方法将start_arr复制到target_arr。接下来，为了检查start_arr是否已复制到target_arr，显示target_arr的内容。图13显示了将start_arr复制到target_arr后的结果：

![](img/f9857ae7ef08568f471b41c07cb64954_233_0.png)

### 图13：显示ArrayExample4类的输出

关于在Java中创建和使用数组的内容就介绍到这里。到目前为止，我们一直使用固定大小的数组。有时，固定大小的数组可能导致程序失败，因为运行时传递的值的大小超过了数组大小。

让我们总结一下本章所学的所有内容。

## 总结

本章讨论了Java从C++创建所涉及的阶段。您还探索了字节码的概念，这使Java能够实现平台独立性，以及JVM。JVM是执行字节码的应用程序。您还探索了Java支持的数据类型、变量和字面量。最后，您了解了数组及其类型的概念、声明和初始化。

让我们练习本章所学的概念。

## 复习问题

让我们来回答以下类型的问题：

- 判断题
- 选择题
- 简答题
- 调试
- 程序

### 判断题

对以下内容判断正误：

- 1. Java不支持平台独立性。错误
- 2. Java解释器执行机器相关的可执行代码。错误
- 3. Java于1995年公开推出。正确
- 4. 多维数组也称为数组的数组。正确
- 5. 数组是一组数据存储位置，每个位置存储相同类型的数据。正确
- 6. 数组元素使用索引号访问。正确
- 7. 超类的私有方法可以在子类中被重写。错误
- 8. 小应用程序是可以包含在HTML页面中的Java程序。正确





9. Java程序使用Java工具进行编译。错误

10. 单个字符值的源代码表示称为字符常量。正确

11. 在Java程序中，整数表示为整型，但小数使用浮点值表示和赋值。正确

## 选择题

Q1. 以下哪项不是Java的特性？
A. 平台独立性 B. 健壮性
C. 动态和多线程 D. 难以理解
答：选项D正确。

Q2. 以下哪项充当Java编译器？
A. javac B. java
C. jar D. jdb
答：选项A正确。

Q3. 如果将固定值赋给变量，则称为：
A. 常量 B. 标识符
C. 字面量 D. Const
答：选项A正确。

Q4. 以下哪项/哪些不是Java的数据类型？
A. int B. float
C. double D. String
答：选项D正确。

Q5. 以下哪项/哪些是正确的初始化？
A. int i='A' B. float f=10f
C. double d=3.25 D. char c = vikash
答：选项B和C正确。

Q6. 以下哪项是有效的一维整型数组声明和创建？
A. int [ ] = new int[arr_size]; B. int [ ] x = int[arr_size];
C. int x[ ] = int[arr_size]; D. int x[ ] = new int[ ];
答：选项A正确。

Q7. 以下哪项是有效的多维整型数组声明和创建？
A. int x[ ][ ] = new int[col][row]; B. int [ ][ ] x = int[row][col];
C. int x[ ][ ] = new int[row][col]; D. int x[ ][ ] = new int[row];
答：选项C正确。

Q8. 以下哪项是有效的不规则多维数组声明和创建？
A. int x[][] = new int[col][]; B. int [ ][ ] x = int[row][col];
C. int x [ ][ ] = new int[row][col]; D. int x [ ][ ] = new int[row] [ ];
答：选项D正确。

Q9. 以下哪种方法用于将数组元素复制到另一个数组？
A. System.arraycopy(); B. toString();
C. replace(); D. startsWith();
答：选项A正确。

## 简答题

Q1. 解释编译器和解释器在Java中的作用。
答：在所有编程语言中，编译器将源代码翻译为特定计算机的机器代码。在Java中，编译器将Java源代码翻译为称为字节码的中间代码。为了在不同计算机上运行Java程序，需要针对Java字节码的Java解释器。虽然，取决于所使用的操作系统类型，Java字节码解释器各不相同，但一旦编译器有了解释器，它就可以运行Java字节码程序。

Q2. JVM在Java中的作用是什么？
答：在所有编程语言中，编译器将源代码翻译为特定计算机的机器代码。在Java中，编译器将Java源代码翻译为称为字节码的中间代码，用于一种称为Java虚拟机（JVM）的虚拟机。字节码是JVM的机器语言，不特定于机器。相反，特定于机器的代码由Java解释器生成，它作为虚拟机和真实机器之间的中介。

Q3. Java是一种平台无关的语言。证明
答：平台无关性是Java最重要的特性之一，因为它是第一种不绑定到任何特定操作系统的编程语言。换句话说，Java程序可以在任何系统上的任何地方执行。在Java出现之前，没有其他编程语言是平台无关的，因此可以说Java是一项革命性技术。除了软件形式的跨平台外，Java在编译后的二进制形式中也是平台无关的。

Q4. 如何说明Java是安全的？
答：在当今世界，每个人都需要安全和保障。由于黑客的威胁，人们在通过互联网进行商业活动时感到不安全。为了克服这种恐惧，Java提供了安全和保障功能。使用兼容Java的浏览器时，每个人都可以安全地下载Java小程序，从而免受虚拟感染或恶意意图的恐惧。由于Java程序被限制在Java运行时环境中，因此它们只能访问程序执行所需的计算机部分。Java程序无法访问Java运行时环境之外的数据，因此通过互联网下载Java应用程序不会损害您的计算机。

Q5. Java中有多少种数据类型？简要描述。

答：Java是一种强类型语言，所有数据操作都与相关数据类型一起进行。在Java编程语言中，您甚至不能在不指定数据类型的情况下声明变量。Java中可用的数据类型可分为四大类：

- 整型：使用byte、short、int和long表示整数
- 浮点型：使用float和double数据类型表示小数
- 字符型：表示char，用于存储字符
- 布尔型：使用boolean数据类型表示逻辑值

Q6. 用示例解释字符数据类型。

答：字符数据类型用于表示和存储Java程序中的字符常量。Java中可用的字符数据类型是`char`。该数据类型遵循Unicode字符集来表示可以由处理器唯一标识的字符。Unicode是一种标准字符集，支持各种语言的所有国际字符，例如英语、拉丁语等。char的宽度为2字节，范围为0到65535。

`char`数据类型的示例如下：

```
char grade='A';
```

这里，A是存储在grade中的字符。

Q7. 简要解释类变量。

答：类变量使用`static`修饰符在类内部声明为其成员。类变量与类相关联，并为该类的所有类对象分配仅一个内存空间。换句话说，该类的所有对象共享类变量的相同值。类变量在程序中可用，直到其关联的类存在为止。

Q8. 什么是数组，为什么需要数组？

答：数组是一组数据存储位置，每个位置都保存相同类型的数据。可能存在这样的情况：您需要为大量数据项存储相似类型的值。例如，要存储50人的电话号码，通常您需要声明50个变量，每个变量存储一个号码，这是一种非常繁琐且复杂的方法。使用数组，我们可以声明一个能够存储所有50个号码的单个变量。使用数组的优点是，它们通过用一两个语句替换多个语句来简化编程。

Q9. 写出声明和创建一个可以存储5个整型元素的一维数组的语句。

答：可以存储5个元素的整型数组可以按以下方式声明和创建：

```
int store[];
store = new int[5];
```

这些步骤可以合并为一步，如下所示：

```
int store[] = new int[5];
```

Q10. 写出一个语句，在不使用new运算符的情况下声明、创建和初始化一个一维整型数组。该数组应包含5个随机数。

答：在Java中，不使用new运算符可以按以下方式声明、创建和初始化数组：

```
int val[] = {1,2,5,3,14,5};
```

Q11. Java中是否有方法可以将数组元素复制到另一个数组？如果有，请给出使用该方法的语法。

答：System.arraycopy()是System类的一个方法，用于将一个数组的元素复制到另一个数组。使用此方法的好处是，您可以将整个数组复制到另一个数组，也可以复制指定范围内的数组元素。此方法还节省了您创建长而复杂的程序来将一个数组复制到另一个数组所花费的时间。使用System.arraycopy()方法的语法是：

```
System.arraycopy(Object first_array, int start_position, Object second_array, int start_pos2, int num_element);
```

在上述语法中：

- System.arraycopy是用于将一个数组复制到另一个数组的方法。
- Object first_array是第一个数组的名称。
- int start_position是第一个数组中的起始位置，从该位置开始，第一个数组的元素将被复制到第二个数组。
- Object second_array是第二个数组的名称。
- int start_pos2是第二个数组中的起始位置。它是第一个数组的元素开始复制的位置。如果第二个数组的任何元素存在于该位置，则将被第一个数组的元素覆盖。
- int num_element表示要复制到第二个数组的第一个数组元素的总数。

## 调试练习

Q1. 以下程序的输出将是什么？

```
public class Test1
{
public static void main(String args[]) {
int x[]={5,2,5,6,7,8,9};
for(int k=0; k<x.length; k++)
{
System.out.println(x[k]);
}
}
```





} } 答：程序无法编译，因为数组 x 的类型是 int，但它还包含 double 类型的元素。

## Q2. 以下程序的输出是什么？

```
public class Test2
{
    public static void main(String args[])
    {
        int x[][]={{3,9},{2,5},{4,4}};
        for(int k=0; k<x.length; k++)
        {
            for(int j=0; j<x.length-1; j++)
            {
                System.out.println(x[k][j]+2);
            }
        }
    }
}
```

答：程序将打印

- 5
- 11
- 4
- 7
- 6
- 6

## Q3. 以下程序的输出是什么？

```
public class Test3
{
    public static void main (String args[])
    {
        char arr[] = { 'H','E','L','L','O'};
        char arr1[] = new char[10];
        System.arraycopy(arr, 1, arr1, 0, 2);
        System.out.print("Array after copy is: ");
        for(int y=0; y<arr1.length; y++)
        {
            System.out.print(arr1[y]);
        }
    }
}
```

答：程序将打印：

复制后的数组为：EL

## Q4. 以下程序的输出是什么？

```
class Test4 {
    public static void main(String args[])
    {
    String str="Hello";
    for(int x=20; x<str.length()+18; x++)
    {
    System.out.println(str + "java");
    }
    }
}
```

答：程序将打印：
Hellojava
Hellojava
Hellojava

## Q5. 以下程序的输出是什么？

```
class Test5 {
public static void main(String args[])
{
String str[]={"Hi", "how", "are", "you"};
for(int x=0; x<str.length; x++)
{
System.out.println(str[x].length());
}
}
}
```

答：程序无法编译，因为 for 循环中使用的 str.length() 方法实现错误。在 for 循环中，str.length() 方法用于获取字符串数组 str 的长度，这是错误的。这是因为，length() 方法返回字符串的长度，而 length 属性返回数组的长度。因此，应将 str.length() 方法替换为 str.length 才能执行程序。

## Q6. 以下程序的输出是什么？

```
public class Test6 {
public static void main(String args[]) {
String str = "Excellent ";
for(int x=0; x<str.length; x++)
{
System.out.println(str);
}
}
}
```

答：程序无法编译，因为应使用 str.length() 方法来获取字符串的长度，而不是 str.length。

## Q7. 以下程序的输出是什么？

```
public class Test7{
public static void main(String args[]) {
String str=new String("Hello");
String str1=new String("Hello");
int x=5;
if(str.equals(str1))
{
    System.out.println("true 1");
}
if(str==x)
{
    System.out.println("true 2");
}
}
```

答：程序无法编译，因为字符串值与 int 值进行了比较。

## Q8. 以下程序的输出是什么？

```
class Test8
{
    public static void main(String args[])
    {
        System.out.println("Hello");
    }
}
```

答：前面程序的输出如下：

Hello

## 程序

## Q1. 编写一个程序来演示整数的八进制表示。

答：演示整数八进制表示的程序如下：

```
class Program1 {
    public static void main(String args[]) {
    int five=05; // value of five is equal to decimal 5
    int eight=010; // value of eight is equal to decimal 8
    int ten=012; // value of ten is equal to decimal 10
    System.out.println("Octal value 012 is equivalent to "+ten+" in decimal");
    }
}
```

## 执行：

D:\code\chapter1>javac Program1.java
D:\code\chapter1>java Program1

## 输出：

octal value 012 is equivalent to 10 in decimal

## Q2. 编写一个程序来演示整数的十六进制表示。

答：演示整数十六进制表示的程序如下：

```
class Program2
{
public static void main(String ar[]) {
int a=0X5; // value of a is equivalent to decimal 5
int b=0Xf; // value of b is equivalent to decimal 15
int c= 0Xd; // value of c is equivalent to decimal 13
System.out.println("Decimal five ="+a);
System.out.println("Decimal fifteen="+b);
System.out.println("Decimal thirteen="+c);
}
}
```

## 执行：

D:\code\chapter1>javac Program2.java
D:\code\chapter1>java Program2

## 输出：

Decimal five= 5
Decimal fifteen= 15
Decimal thirteen=13

## Q3. 编写一个程序来创建存储 5 个整数值的数组。同时用 5 个随机数初始化数组，并按逆序显示数组元素。

```
class Program3
{
public static void main(String args[])
{
int x[]={8,7,2,9,6};
int y=x.length;
for(int j=y-1; j>=0; j--)
{
System.out.print(x[j]);
}
}
}
```

## 执行：

D:\code\chapter3>javac Program3.java
D:\code\chapter3>java Program3

## 输出：

69278

## Q4. 编写一个程序来创建存储 10 个整数值的数组。同时用 10 个随机数初始化数组，对数组进行排序，并显示数组元素。

```
class Program4
{
public static void main(String args[])
{
    int x[]={8,7,2,9,6,1,3,7,8,25,15};
    int temp;
    int y=x.length;
    for(int j=0; j<y; j++)
    {
        for(int m=1; m<(y-j); m++)
        {
            if(x[m-1]>x[m])
            {
                temp = x[m-1];
                x[m-1] = x[m];
                x[m] = temp;
            }
        }
    }
    for(int k=0; k<y;k++)
    {
        System.out.print(x[k] + " ");
    }
}
}
```

## 执行：

```
D:\code\chapter3>javac Program4.java
D:\code\chapter3>java Program4
```

## 输出：

```
1 2 3 6 7 8 9 15 25 78
```

## Q5. 编写一个程序来创建存储 10 个整数值的数组。同时用 10 个随机数初始化数组，并显示所有偶数值。

```
class Program5
{
    public static void main(String args[])
    {
        int x[]={2, 4, 5, 7, 9, 11, 48, 52, 69, 25};
        for(int j=0; j<x.length;j++)
        {
            if(x[j]%2==0)
            {
                System.out.print(x[j] + " ");
            }
        }
    }
}
```

## 执行：

```
D:\code\chapter3>javac Program5.java
D:\code\chapter3>java Program5
```

## 输出：

2 4 48 52

## Q6. 编写一个程序来创建存储 6 个字符的字符数组。同时用 6 个随机字符初始化数组。现在，创建另一个包含 10 个字符的数组。将第一个数组中从索引 2 到 4 的元素复制到第二个数组中相同的索引位置。

```
class Program6
{
    public static void main (String args[])
    {
        char first_arr[] = { 'k','d','e','m','m','k'};
        char second_arr[] = {'B','C','R','H','N','M','F','D','X','G'};
        System.out.print(" Elements in First array in between index 2 to 4 are ---");
        for(int x=2; x<=4; x++)
        {
            System.out.print(first_arr[x]);
        }
        System.out.print(" \n");
        System.out.print(" Elements in Second array in between index 2 to 4 are ---");
        for(int j=2; j<=4; j++)
        {
            System.out.print(second_arr[j]);
        }
        System.arraycopy(first_arr, 2, second_arr,2, 3);
        System.out.print(" \n");
        System.out.print("Elements in second array after coying are --- " );
        for(int y=2; y<=4; y++)
        {
            System.out.print(second_arr[y]);
        }
        System.out.print(" \n");
    }
}
```

## 执行：

D:\code\chapter3>javac Program6.java
D:\code\chapter3>java Program6

## 输出：

Elements in first array in between index 2 to 4 are --- emm
Elements in Second array in between index 2 to 4 are --- RHN
Elements in second array after copying are --- emm

## Q7. 编写一个程序来创建包含 10 个值的整数数组。然后打印数组中包含的所有质数。质数是指只能被 1 或它本身整除的数。

```
class Program7
{
    public static void main(String args[])
    {
        int num[]={2,4,5,6,7,9,11,13,14,16};
        int i,j;
        for(j=0;j<num.length;j++)
        {
            for(i=2; i<=num[j]; i++)
            {
                int n = num[j]%i;
                if(n == 0 )
                {
                    break;
                }
            }
            if(i == num[j])
            {
                System.out.print(" " + num[j]);
            }
        }
    }
}
```

## 执行：

D:\code\chapter3>javac Program7.java
D:\code\chapter3>java Program7

## 输出：

2 5 7 11 13

## Q8. 编写一个程序来创建初始容量为 5 的动态数组。然后，显示该动态数组的元素和数组的大小。

```
import java.util.*;
class Program8
{
    public static void main(String args[])
    {
        Vector vect=new Vector(5,3);
        vect.addElement(new Integer(254));
        vect.addElement(new Double(214.25));
        vect.addElement(new Integer(142));
        vect.addElement(new Boolean(false));
        vect.addElement(new Integer(4));
        Enumeration e = vect.elements();
        System.out.println("Element objects present in this vector are : ");
    }
}
```





```java
while(e.hasMoreElements())
{
    System.out.println(e.nextElement());
}
System.out.println("Size of the dynamic array is: " + vect.size());
}
}
```

### 执行：

```
D:\code\chapter3>javac Program8.java
D:\code\chapter3>java Program8
```

### 输出：

```
Element objects present in this vector are:
754
214.25
142
false
4
Size of the dynamic array is: 5.
```

# 04 运算符和控制语句

## 目标

- 了解Java编程语言支持的运算符类型
- 使用不同类型的运算符
- 学习控制语句的概念
- 探索Java支持的控制语句类型

Java程序与其他编程语言的程序类似，使用变量、字面量、数据类型、运算符和数组来执行程序逻辑并产生所需结果。你在Java中使用不同类型的运算符来对变量执行操作以执行程序逻辑。例如，+运算符用于对两个或多个数值变量进行加法运算。

Java程序中的指令按顺序执行，即按层级一个接一个地执行。有时，你可能需要更改程序的这种顺序执行以获得所需输出。为此，Java提供了一些流程控制语句，这些语句有效地更改程序的顺序控制流。

本章首先讨论Java中支持的运算符类型。运算符允许程序员对操作数或值执行不同操作以产生所需结果。你可以使用运算符来比较两个值，执行算术运算，例如加法、减法、除法和乘法，并将值赋给变量。控制语句的概念（允许你更改程序执行流程）在本章中详细解释。

## 4.1 探索 Java 中的运算符

运算符是一个符号，允许程序员对数据和变量执行某些算术或逻辑操作。Java支持以下运算符：

- 算术运算符
- 算术赋值运算符
- 关系运算符
- 布尔逻辑运算符
- 自增和自减运算符
- 条件运算符
- 位运算符
- 特殊运算符（instanceof和点运算符）

现在，让我们详细讨论所有这些运算符及其实现。

### 算术运算符

用于执行算术运算的运算符称为算术运算符，例如加法（+）、减法（-）和乘法（*）。表1解释了Java中支持的算术运算符：

| 算术运算符 | 描述 |
| --- | --- |
| + | 加法 |
| - | 减法 |
| * | 乘法 |
| / | 除法 |
| % | 取模 |

算术运算符用于执行代数中的数学运算。你可以对整数或双精度数执行加法和减法操作。清单1显示了IntAddSub类中整数的加法和减法（你可以在光盘的code/chapter 4文件夹中找到IntAddSub.java文件）：

**清单1：显示IntAddSub.java文件**

```java
/* Addition and Subtracting Integer numbers in this program */
class IntAddSub {
public static void main(String args[]) {
int a = 50;
int b = 30;
System.out.println("First Number is:" +a);
System.out.println("Second Number is:" +b);
int c = a + b;
System.out.println("Addition of two numbers is:" + c);
c = a-b;
System.out.println("Subtraction of two numbers is:" + c);
}
}
```

在清单1中，两个整数a和b相加，并显示结果值。同样，这两个数字相减并显示其输出。图1显示了IntAddSub类的编译和执行：

![](img/f9857ae7ef08568f471b41c07cb64954_247_0.png)

图1：显示IntAddSub类的输出

现在，让我们讨论双精度值的加法和减法。清单2显示了a和b双精度类型变量的加法和减法（你可以在光盘的code/chapter 4文件夹中找到DoubleAddSub.java文件）。

**清单2：添加和减去双精度数字**

```java
/* Adding and Subtracting double numbers in this program */
class DoubleAddSub {
public static void main(String args[]) {
double a = 50.5;
double b = 30.4;
System.out.println("First Number is:" + a);
System.out.println("Second Number is:" + b);
double c = a + b;
System.out.println("Addition of two numbers is:" + c);
c = a - b;
System.out.println("Subtraction of two numbers is:" + c);
}
}
```

在清单2中，a和b被声明为双精度类型变量，它们被相加和相减。它们的加法和减法的结果值显示为清单2的输出。图2显示了DoubleAddSub类的编译和执行：

![](img/f9857ae7ef08568f471b41c07cb64954_248_0.png)

图2：显示DoubleAddSub类的输出

在理解加法和减法之后，让我们讨论Java程序中如何执行乘法和除法操作。清单3显示了MultiplyDivideApp类中两个整数值的乘法和除法（你可以在光盘的code/chapter 4文件夹中找到MultiplyDivideApp.java文件）。

**清单3：乘以和除以两个数字**

```java
/* Multiplying and dividing two numbers in this program */
class MultiplyDivideApp {
public static void main(String args[]) {
int a = 150;
int b = 30;
System.out.println("First Number is:" + a);
System.out.println("Second Number is:" + b);
int c = a * b;
System.out.println("Multiplication of two numbers is:" + c);
c = a / b;
System.out.println("Division of two numbers is:" + c);
}
}
```

在清单3中，两个数字相乘和相除，其结果值在控制台上显示。图3显示了MultiplyDivideApp类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_249_0.png)

图3：显示两个数字的乘法和除法

现在，要讨论的最后一个算术运算符是取模运算符。清单4显示了ModuloApp类中取模运算符的实现（你可以在光盘的code/chapter 4文件夹中找到ModuloApp.java文件）：

**清单4：显示ModuloApp.java文件**

```java
/* Calculating the remainder left after dividing the two numbers */
class ModuloApp
{
    public static void main(String args[]) {
        int p = 5;
        int q = 3;
        System.out.println("The first number is:" + p);
        System.out.println("The second number is:" + q);
        int r = p % q;
        System.out.println("The remainder is:" + r);
    }
}
```

在清单4中，ModuloApp类声明两个变量并显示它们除法后的余数。图4显示了ModuloApp类的编译和执行：

![](img/f9857ae7ef08568f471b41c07cb64954_249_1.png)

图4：显示两个数字的余数

到目前为止，你已创建各种程序来对整数和双精度数执行数学运算。现在，有必要理解对浮点类型变量执行加法、减法、乘法、除法和取模的实现。清单5显示了FloatApp类，其中执行浮点算术运算（你可以在光盘的code/chapter 4文件夹中找到FloatApp.java文件）：

**清单5：显示FloatApp.java文件**

```java
/* Calculating the arithmetic operations on the two float type numbers */
class FloatApp {
public static void main(String args[]) {
float p = 5.5f;
float q = 3.3f;
System.out.println("The first number is:" + p);
System.out.println("The second number is:" + q);
float r = p + q;
System.out.println("The addition is:" + r);
r = p - q;
System.out.println("The subtraction is:" + r);
r = p * q;
System.out.println("The multiplication is:" + r);
r = p / q;
System.out.println("The division is:" + r);
r = p % q;
System.out.println("The remainder is:" + r);
}
}
```

在清单5中，对浮点类型变量执行算术运算。图5显示了FloatApp类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_250_0.png)

图5：显示FloatApp类的输出

除了算术运算之外，你还需要了解算术赋值运算符，将在以下部分中讨论。

### 算术赋值运算符

等号（=）符号称为赋值运算符。赋值（=）运算符用于将值存储或赋给变量。例如，在表达式i=10中，你将值10赋给变量i。请记住，在表达式i=10中，你不是将变量i与10进行比较，而是将值10赋给i变量。

在Java中，赋值运算符可以以两种方式使用：简单和复合。在简单赋值中，你使用等号（=）运算符将值赋给变量。以下代码片段显示简单赋值的示例：

| 代码 | 描述 |
| --- | --- |
| x = 10; | //x存储10 |
| x = x + 10; | //x存储20 |
| x = x + 5 * 15; | //x存储95 |




在复合赋值中，使用 +=、-=、*=、/= 和 %= 运算符。以下代码片段展示了复合赋值的示例：

```
i = 10;    // i is initialized with the value 10
i += 15;   // i is compound assigned with 25
i -= 5;    // i is compound assigned with 20
```

在前面的代码片段中，变量 i 被赋值为 10。在表达式 i+=15 中，值 15 被添加到变量 i 中已包含的值，然后总值重新赋值给 i，因此 i 将包含 25。在表达式 i-=5 中，值 5 从变量 i 中已包含的值中减去，然后将结果值重新赋值给 i，因此在这种情况下变量 i 将包含 20。清单 6 展示了 AssignmentOpt 类中的复合赋值示例（您可以在 CD 的 code/chapter 4 文件夹中找到 AssignmentOpt.java 文件）：

### 清单 6：演示复合赋值

```
public class AssignmentOpt {
    public static void main(String args[]) {
        int x = 3;
        int y = 4;
        int z = 5;
        x += 5;
        y += x * y;
        z += x * y;
        System.out.println("x = " + x);
        System.out.println("y = " + y);
        System.out.println("z = " + z);
    }
}
```

在清单 6 中，定义了 AssignmentOpt 类。在 AssignmentOpt 类的 main() 方法中，声明并初始化了三个 int 类型的变量 x、y 和 z，值分别为 3、4 和 5。表达式 x+=5、y+=4 和 z+= x*y 正在执行复合赋值操作，将值 8、16 和 133 分别重新赋值给变量 x、y 和 z。图 6 显示了在使用赋值运算符计算表达式后，存储在变量 x、y 和 z 中的最终值：

![](img/f9857ae7ef08568f471b41c07cb64954_251_0.png)

### 图 6：显示复合赋值结果

现在，在理解算术运算符的实现后，让我们讨论关系运算符。

### 关系运算符

用于确定两个操作数之间关系的运算符称为关系运算符。包含关系运算符的表达式始终返回一个布尔值，即 true 或 false。有六个关系运算符可用于比较任何整数、浮点数或字符值。表 2 列出了关系运算符：

| 关系运算符 | 描述 |
| :--- | :--- |
| == | 等于 |
| != | 不等于 |
| < | 小于 |
| > | 大于 |
| <= | 小于或等于 |
| >= | 大于或等于 |

所有关系运算符都是二元运算符。关系运算符的用法如下代码片段所示：

```
int x = 5;
int y = 8;
int z = 10;
boolean valid1 = x >= y; // false.
boolean valid1 = x >= y & y >= z; // false.
```

在前面的代码片段中，表达式 x >= y 返回一个 false 值，该值存储在布尔类型的 valid 变量中。同样，表达式 x >= y && y >= z 被计算为 (x >= y) && (y >= z)，返回一个 false 值。这个 false 值存储在布尔类型的 valid2 变量中。清单 7 展示了 RelationalOperator 类中关系运算符的用法（您可以在 CD 的 cd\chapter 4 文件夹中找到 RelationalOperator.java 文件）：

### 清单 7：使用关系运算符

```
/* Program implementing the Relational operators */
class RelationalOperator {
static int value1 = 10;
static int value2 = 20;
static boolean valid;
public static void main(String args[]) {
float a = 3.6f;
float b = 5.1f;
float c = 1.1f;
System.out.println("First Number is: " +a);
System.out.println("Second Number is: " +b);
System.out.println("Third Number is: " +c);
System.out.println("a > b is: " + (a>b));
System.out.println("a < b is: " + (a<b));
System.out.println("a == b is: " + (a==b));
System.out.println("b == c is: " + (b==c));
System.out.println("a <= b is: " + (a<=b));
System.out.println("a >= b is: " + (a>=b));
System.out.println("a != c is: " + (a!=c));
System.out.println("b == a + c is: " + (b == a + c));
}
}
```

清单 7 声明了 RelationalOperator 类。在 RelationalOperator 类的 main() 方法中，三个 float 类型的变量 a、b 和 c 分别初始化为 3.6f、5.1f 和 1.1f。接下来，使用关系运算符 ==、!=、< 和 > 比较变量 a、b 和 c 的值，然后相应地显示结果。图 7 显示了清单 7 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_253_0.png)

### 图 7：使用关系运算符

在图 7 中，很明显变量 a、b 和 c 中包含的值不相等，并且根据比较结果，会显示布尔值。

现在在理解关系运算符后，让我们学习布尔逻辑运算符。

### 布尔逻辑运算符

布尔运算符仅作用于布尔操作数。所有二元逻辑运算符都组合两个布尔值并提供结果布尔值。表 3 列出了布尔逻辑运算符：

| 运算符 | 含义 |
| :--- | :--- |
| & | 逻辑 AND |
| \| | 逻辑 OR |
| ^ | 逻辑 XOR（异或） |
| || | 短路 OR |
| && | 短路 AND |
| ! | 逻辑一元 NOT |
| &= | AND 赋值 |
| |= | OR 赋值 |
| ^= | XOR 赋值 |
| == | 等于 |
| != | 不等于 |

为了理解表 3 中提供的布尔逻辑运算符的实现，让我们创建一个简单的程序。清单 8 展示了布尔逻辑运算符的实现（您可以在 CD 的 code/chapter 4 文件夹中找到 BooleanLogicApp.java 文件）：

### 清单 8：显示 BooleanLogicApp.java 文件

```
/* Program implementing the boolean logical operators */
class BooleanLogicApp {
public static void main(String args[]) {
boolean b1 = false;
boolean b2 = true;
boolean b3 = b1 & b2;
boolean b4 = b1 | b2;
boolean b5 = b1 ^ b2;
boolean b6 = !b2;
System.out.println("b1 = " + b1); // false
System.out.println("b2 = " + b2); // true
System.out.println("b3 = b1 & b2 = " + b3); // false
System.out.println("b4 = b1 | b2 = " + b4); // true
System.out.println("b5 = b1 ^ b2 = " + b5); // true
System.out.println("b6 = !b2 = " + b6); // false
int i = 10;
boolean b7 = 6 == i & i < 4; // false
boolean b8 = b3 ^ b2; // true
boolean b9 = b4 | b1 & b2;
System.out.println("b7 = " + b7);
System.out.println("b8 = " + b8);
System.out.println("b9 = " + b9);
}
}
```

在清单 8 中，使用了诸如 !、^、& 和 | 等布尔逻辑运算符。根据布尔逻辑比较，返回布尔值并将其显示为输出。图 8 显示了 BooleanLogicApp 类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_254_0.png)

### 图 8：显示 BooleanLogicApp 类的输出

图 8 显示了布尔逻辑运算符返回的布尔值。让我们在下一小节中学习自增和自减运算符。

### 自增和自减运算符

自增和自减运算符有两种用法：要么在操作数之前，要么在操作数之后。根据这些运算符的位置，它们可以分类为前缀或后缀。前缀表示法和后缀表示法之间的区别在于，在前缀表示法中，操作数的值在赋值给另一个变量之前递增或递减，而在后缀表示法中，操作数的值在赋值给另一个变量之后递增或递减。

请考虑以下代码片段，以了解自增和自减运算符的前缀和后缀表示法：

```
int x=10;
int y=20;
++x;
//Prefix notation of increment operator
--y;
// Prefix notation of decrement operator
x++;
//Postfix notation of increment operator
y--;
//Postfix notation of decrement operator
```

在前面的代码片段中，++x 是自增运算符的前缀表示法，--y 是自减运算符的前缀表示法。另一方面，x++ 是自增运算符的后缀表示法，y-- 是自减运算符的后缀表示法。清单 9 显示了 IncrementApp.java 文件，解释了如何使用自增（++）运算符的前缀和后缀表示法（您可以在 CD 的 code/chapter 4 文件夹中找到 IncrementApp.java 文件）：

### 清单 9 演示自增（++）运算符的用法

```
/** Program implementing the Increment operator */
class IncrementApp{
public static void main(String args[]){
int i, j, k;
i = 10;
j = ++i; // using postfix increment operator j = 10
System.out.println("After postfix increment");
System.out.println("i = " + i);
System.out.println("j = " + j);
i = 10;
j = 0;
j = ++i; // using prefix increment operator j = 11
System.out.println("After prefix increment");
System.out.println("i = " + i);
System.out.println("j = " + j);
}
}
```

在清单 9 中，定义了 IncrementApp 类。在其 main() 方法中，声明了两个 int 类型的变量 i 和 j。变量 i 初始化为数字 10。当变量 i 后自增（i++）时，存储在 i 变量中的数字会加 1。这意味着 i 变量的值将为 11；但是，变量 j 仍然存储数字 10，因为在后缀表示法中，操作数的值在赋值给另一个变量之后才递增或递减。接下来，变量 i 和 j 分别重新赋值为数字 10 和 0。当变量前自增（++i）时，其值加 1。这意味着 i 变量的值将为 11；但是，


变量 j 也存储数字 11，因为在前缀表示法中，操作数的值在赋给另一个变量之前会递增或递减。图 9 显示了清单 9 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_256_0.png)

图 9：区分后增运算符和前增运算符

### 条件运算符

条件（? :）运算符是一个接受三个操作数的三元运算符。它的工作方式类似于 if-else 语句。条件（? :）运算符求值一个布尔表达式，并根据该布尔表达式给出结果。条件运算符使用问号（?）和冒号（:）符号构建。声明条件运算符的语法是：

```
operand1? operand2 : operand3
```

在此语法中，operand1 是任何有效的布尔表达式，例如 10>5。如果 operand1 为 true，则求值 operand2；否则，求值 operand3。例如：

```
a = (x < y) ? x : y;
```

清单 10 显示了使用条件运算符的 ConditionalOpt.java 文件（您可以在光盘的 code/chapter 4 文件夹中找到 ConditionalOpt.java 文件）：

清单 10：使用条件（? :）运算符

```
/* Program implementing the Conditional operator */
class ConditionalOpt
{
    public static void main(String args[]) {
        int i=20, j=15;
        boolean test=false;
        test = i > j ? true : false;
        System.out.println("The value of test = "+test);
    }
}
```

在清单 10 中，定义了一个名为 ConditionalOpt 的类。在 ConditionalOpt 类的 main() 方法中，声明并初始化了两个变量 i 和 j，值分别为 20 和 15。布尔变量 test 存储条件（? :）运算符的结果。在表达式 i > j ? true : false 中，变量 i 中包含的值大于变量 j 中的值；因此，? 运算符返回 true，然后将该值赋给 test 变量。图 10 显示了使用条件（? :）运算符的结果：

![](img/f9857ae7ef08568f471b41c07cb64954_257_0.png)

### 位运算符

位运算符对操作数的各个位（0 和 1）进行操作。它们只能应用于整数类型，即 long、int、short 和 byte。位运算符应在需要节省内存的地方使用，例如系统编程。表 4 列出了位运算符：

| 运算符 | 含义 |
|---|---|
| & | 按位与（AND） |
| \| | 按位或（OR） |
| ^ | 异或（Exclusive OR） |
| >> | 右移（Right Shift） |
| << | 左移（Left Shift） |

现在让我们讨论表 4 中描述的运算符。

### AND 运算符

AND 运算符在两个操作数的对应位均为 1 时生成 1 位；否则，它生成 0，如表 5 所述：

| A | B | A & B |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 1 | 1 |

### OR 运算符

OR 运算符在其操作数的一个或两个对应位为 1 时生成 1，在两个对应位均为 0 时生成 0。换句话说，OR (|) 运算符在所有情况下都返回 1，除非两个操作数的对应位均为 0，如表 6 所述：

表 6：使用 OR 运算符展示的结果

| A | B | A OR B |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 1 | 1 |

### 异或运算符

该运算符在操作数的对应位不同时生成 1，在相同时生成 0，如表 7 所述：

表 7：讨论异或运算的结果

| A | B | A ^ B |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 1 | 0 |

现在让我们讨论移位运算符。在此之前，您必须理解移位到底是什么意思。移位是指根据所使用的移位运算符类型，将位向左或向右移动。在此过程中，一位向前移动，为下一位腾出位置。

### 右移运算符

右移运算符 >> 将位向右移动指定的位数。移动应发生的位数取决于运算符后给定的值。向右移动 >> 时，丢失的位将用之前的最左位填充。

要更清楚地理解右移运算符，让我们看一个示例：

考虑数字 78，其二进制等效值为：

```
00000000 00000000 00000000 01001110
```

将其向右移动 >> 2 次后，我们得到的输出是：

```
00000000 00000000 00000000 00010011 ( = 19 )
```

让我们在下一节中了解左移运算符。

### 左移运算符

左移运算符将位向左移动指定的位数。向左移动 << 时，移位留下的空白由零填充，丢失的位由之前的最右位填充。要更清楚地理解左移运算符，让我们考虑一个示例：

再次考虑数字 78，其二进制等效值为：

```
00000000 00000000 00000000 01001110
```

将其向左移动 << 3 次后，我们得到的输出是：

```
00000000 00000000 00000000 01110000 ( = 624 )
```

现在让我们创建一个简单的程序来演示位逻辑运算符。

### 使用位逻辑运算符

在本小节中，您将创建一个简单的程序来解释位逻辑运算符的实现。清单 11 显示了 BitLogicApp.java 文件中位逻辑运算符的用法（您可以在光盘的 code\chapter 4 文件夹中找到 BitLogicApp.java 文件）：

清单 11：显示 BitLogicApp.java 文件

```
/* Program implementing bitwise logical operators */
class BitLogicApp {
public static void main(String args[]) {
int a = 30;
int b = 10;
int c = 3;
int d;
System.out.println("First Number: " + a);
System.out.println("First Number: " + a);
System.out.println("A|B is: " + (a | b));
System.out.println("A & B is: " + (a & b));
System.out.println("A ^ B is: " + (a ^ b));
d = ~c & 0xff;
System.out.println("~c is : " + d);
}
}
```

在清单 11 中，使用了位逻辑运算符，例如 |、^ 和 &。图 11 显示了 BitLogicApp 类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_259_0.png)

图 11：显示 BitLogicApp.java 文件的输出

现在，在理解位运算符的实现后，让我们讨论位移位（即左移或右移运算符）的实现。

### 使用位移位运算符

在本节中，让我们创建一个简单的程序来理解位移位运算符的实现。清单 12 显示了 BitShiftApp.java 文件中左移和右移位运算符的用法（您可以在光盘的 code\chapter 4 文件夹中找到 BitShiftApp.java 文件）：

清单 12：显示 BitShiftApp.java 文件

```
/*Program implementing the bitwise shift operators */
class BitShiftApp
{
    public static void main(String args[])
    {
        int x=6;
        int y =-6;
        System.out.println("First Number: "+ x);
        System.out.println("Second Number: "+ y);
        System.out.println("X >> 2 "+ (x>>2));
        System.out.println("X << 1 "+(x<<1));
        System.out.println("X >>> 1 "+ (x>>>1));
        System.out.println("Y >> 1 "+(y>>1));
        System.out.println("Y >>> 2 "+(y>>2));
    }
}
```

在清单 12 中，BitShiftApp 类中显示了左移和右移位运算符的实现。图 12 显示了 BitShiftApp 类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_260_0.png)

图 12：使用位移位运算符后显示的输出

### 特殊运算符

Java 中的特殊运算符包括 instanceof 和点运算符。instanceof 运算符是一个二元运算符，用于检查对象是否属于特定类型（其中，类型可以是类、接口或数组）。它仅用于对象引用变量。使用 instanceof 运算符的语法如下：

```
<objectReference> instanceof <XxxType>
```

在上述语法中，instanceof 运算符的左操作数是对象引用，它必须是类的实例（或者说是对象），而右操作数（XxxType）可以是类、接口或数组类型。如果左侧提到的对象是运算符右侧提到的类型的实例，则 instanceof 运算符返回 true；否则，它（instanceof 运算符）返回 false。

除了 instanceof 运算符外，在 Java 中您还使用点（.）运算符，如以下代码片段所示：

```
x.x;
x.go();
```





在前面的代码片段中，X 类的 x 实例后跟一个点 (.) 运算符，以调用 X 类的方法。

现在详细了解所有类型的运算符后，让我们讨论运算符的优先级及其结合性。

### 运算符优先级和结合性

在 Java 中，每个运算符都有关联的优先级，这有助于确定当使用多个运算符时如何求值表达式。运算符的求值取决于运算符优先级。换句话说，优先级较高的运算符首先求值，优先级相同的运算符从左到右或从右到左求值。运算符的这种属性称为结合性。

表 8 描述了运算符优先级及其结合性：

| 顺序 | 运算符 | 结合性 |
|---|---|---|
| 1 | () [] | 从左到右 |
| 2 | (一元减号) ++ -- ! ~ | 从右到左 |
| 3 | * / % | 从左到右 |
| 4 | + - (减法) | 从左到右 |
| 5 | << >> >>> | 从左到右 |
| 6 | < <= > >= instanceof | 从左到右 |
| 7 | == != | 从左到右 |
| 8 | & | 从左到右 |
| 9 | ^ | 从左到右 |
| 10 | \| | 从左到右 |
| 11 | && | 从左到右 |
| 12 | \|\| | 从左到右 |
| 13 | >> | 从右到左 |
| 14 | = | 从右到左 |

了解 Java 中的运算符后，让我们学习如何控制 Java 程序中的执行流程。

## 4.2 实现流程控制语句

在 Java 程序中，为实现某些结果，需要重复执行某些特定操作。这些操作的执行基于特定条件的满足。这些条件放置在各种流程控制语句中，例如条件语句、迭代语句和跳转语句。要执行的操作在流程控制语句的块中提供。条件语句是一种控制语句，允许在程序中在两个或多个执行路径之间进行选择。迭代语句基于条件语句重复执行代码块。一旦条件语句求值为 false，循环退出。之后，控制权转移到循环后面的下一条语句。跳转语句显式重定向程序执行流程。

让我们在以下部分中详细讨论这些流程控制语句。

## 使用选择语句

顾名思义，选择语句会导致程序在求值条件表达式并选择要执行的代码后执行一块代码。如果条件表达式为 true，则执行相应的代码块；如果为 false，则跳过相应的代码块。Java 中提供的选择语句如下：

- if 语句
- if-else 语句
- switch 语句

让我们详细讨论这些选择语句。

## 使用 if 语句

if 语句是一种条件结构，用于对布尔值求值表达式。如果表达式返回 true，则执行条件表达式后面的语句；但如果返回 false，则不会执行条件表达式后面的代码，程序将继续执行下一条语句。if 语句的一般语法如下：

```
if (conditional expression)
<statements to be executed when conditional expression evaluated to true>;
```

在上述语法中，if 是关键字，在括号内提供条件表达式。

清单 13 展示了如何在 IfDemo 类中使用 if 语句（您可以在光盘的 code\chapter 4 文件夹中找到 IfDemo.java 文件）：

## 清单 13：使用 if 语句

```
class IfDemo
{
   public static void main(String args[])
   {
      int age;
      age=16;
      if (age<18)
         System.out.println("Not eligible to vote");
   }
}
```

在清单 13 中，if 语句用于测试程序中指定的 age 是否小于 18。程序中 age 变量的值设置为 16。由于 16 小于 18，if 语句中设置的条件自动为 true。因此，将显示 if 条件后面的语句，如图 13 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_263_0.png)

## 图 13：IfDemo 程序的输出

在图 13 中，因为条件为 true，所以显示 if 块内提供的语句。除了在条件为 true 时执行语句外，您还可以编写代码在条件为 false 时执行语句。让我们讨论如何在以下部分中实现这一点。

## 使用 if-else 语句

if-else 语句用于在 if 子句返回 false 时提供替代操作方案的情况。例如，当 if 子句的条件表达式求值为 false 时，将执行 else 子句中编写的语句。

if-else 语句的一般语法如下：

```
if (conditional expression)
   <Statement1 to be executed in case it's true>;
else
   <Statement2 to be executed in case it's false>;
```

在上述语法中，条件写在括号 () 内。根据上述语法，如果 if 后面指定的条件为 true，则执行 statement1；否则，执行 statement2。清单 14 展示了如何在 IfElseDemo.java 文件中使用 if-else 语句（您可以在光盘的 code\chapter 4 文件夹中找到 IfElseDemo.java 文件）：

## 清单 14：使用 if-else 语句

```
class IfElseDemo {
    public static void main(String[] args) {
        int a = 10, b = 20;
        if (a > b) {
            System.out.println("a > b");
        } else {
            System.out.println("b > a");
        }
    }
}
```

在清单 14 中，if 语句用于测试变量 a 中存储的值是否大于变量 b 中存储的值。由于变量 a 中存储的值设置为 10，变量 b 设置为 20，条件自动求值为 false，紧随条件之后的语句不会执行。然后，else 构造之后的语句将执行，如图 14 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_264_0.png)

## 图 14：显示 IfElseDemo 类的输出

在两种情况下，由于 if 语句中的条件为 false，因此执行 else 块内的语句。在上述两个示例中，只使用了一个 if 语句，您也可以在程序中使用多个 if。让我们在以下部分中讨论这一点。

## 使用多个 if-else 语句

如果需要在程序中检查多个条件，则需要在程序中使用多个 if-else。多个 if-else 语句的语法如下：

```
if (conditional expression)
<statement1 to be executed in case it's true>;
else
if (conditional expression)
<statement2 to be executed in case it's false>;
else
<Statement2 to be executed in case it's false>;
```

在上述语法中，如果第一个 if 条件中指定的条件为 false，控制权将转移到下一个 if 语句。如果下一个 if 语句结果为 false，则执行 else 块内编写的语句。清单 15 展示了如何在 MultiIfElseDemo.java 文件中使用多个 if-else 语句（您可以在光盘的 code\chapter 4 文件夹中找到 MultiIfElseDemo.java 文件）：

## 清单 15：使用多个 if-else 语句

```
class MultiIfElseDemo
{
    public static void main(String[] args)
    {
        int i=1;
        if(i==1)
        {
            System.out.println("It's Monday today");
        }
        else if(i==2)
        {
            System.out.println("It's Tuesday today");
        }
        else if(i==3)
        {
            System.out.println("It's Wednesday today");
        }
        else if(i==4)
        {
            System.out.println("It's Thursday today");
        }
        else if(i==5)
        {
            System.out.println("It's Friday today");
        }
        else
        {
            System.out.println("Not a working day!!!");
        }
    }
}
```

在清单 15 中，MultiIfElseDemo 类使用多个 if-else 语句创建。所有 if 语句的条件都会被求值，直到其中一个结果为 true。如果没有任何 if 语句返回 true 结果，则执行 else 块。在 MultiIfElseDemo 类中，第一个 if 语句求值为 true，并显示如图 15 所示的结果：

![](img/f9857ae7ef08568f471b41c07cb64954_265_0.png)

## 图 15：显示 MultiIfElseDemo 类的输出

在图 15 中，第一个 if 块内的语句作为输出显示。使用多个 if-else 语句的另一种替代方案是 Java 中的 switch 语句。让我们在以下部分讨论 switch 语句。





## 使用 switch 语句

当有多个选项且必须从中选择一个选项时，可以使用 `switch` 语句。根据所选选项，将执行特定任务。这里的任务表示一条或多条语句。使用 `switch` 语句的一般语法如下：

```
switch (variable) {
    case value 1: statements 1;
    case value 2: statements 2;
    case value 3: statements 3;
    :
    case value n : statements n;
    [default : default_statements;]
}
```

在上述语法中，根据变量的值，将执行特定任务（语句）。如果变量值等于 `value1`，将执行 statements1；如果变量值为 `value2`，将执行 statements2，以此类推。如果变量值不等于 `value1`、`value2` 等，则不会执行任何语句。在这种情况下，控制权将转移到 `default` 子句，并执行 `default_statements` 集合。在上述语法中，默认语句被方括号 `[]` 括起来，因为它是可选的。应记住，不能将所有数据类型与 switch 语句一起使用。只能使用 `char`、`int`、`byte`、`short` 和 `string` 类型。清单 16 展示了如何在 `SwitchDemo.java` 文件中使用 switch 语句（可以在光盘的 code/chapter 4 文件夹中找到 `SwitchDemo.java` 文件）：

### 清单 16：使用 switch 语句

```
class SwitchDemo {
    public static void main(String args[]) {
        char country='i'; // country is set to 'i'
        switch(country) {
            case 'a': System.out.println("America");
            case 'c': System.out.println("Canada");
            case 'i': System.out.println("India");
            case 'e': System.out.println("England");
            default: System.out.println("No Country");
        }
    }
}
```

在清单 16 中，声明了一个名为 `country` 的 `char` 类型变量，并将其初始化为 `i`。根据变量 `country` 中存储的值，当值为 `a` 时显示 `America`；当值为 `c` 时显示 `Canada`；当值为 `i` 时显示 `India`；当值为 `e` 时显示 `England`。如果 country 的值不是指定的值（`a`、`c`、`i` 或 `e`）之一，则将显示默认语句中的值。图 16 显示了清单 16 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_267_0.png)

### 图 16：显示 SwitchDemo 类的输出

图 16 显示的输出与预期不符。你本期望它显示 India，但它却显示了从 India 开始的每条语句。这里的问题是，可能是什么原因？变量 country 的值设置为 ‘i’，因此应该显示 India，但你发现它执行了 India 之后的其余语句。出现此问题的原因是，一旦显示 India，控制权就无法退出 switch 语句。为此，程序中应使用 break 语句（清单 16），它允许程序在显示 India 后退出 switch 语句，如清单 17 所示（可以在光盘的 code/chapter 4 文件夹中找到 SwitchBreakDemo.java 文件程序）：

### 清单 17：使用 switch break 语句

```
class SwitchBreakDemo {
public static void main(String args[]) {
char country='i'; // country is set to 'i'
switch(country) {
case 'a': System.out.println("America");
break;
case 'c': System.out.println("Canada");
case 'i': System.out.println("India");
break;
case 'e': System.out.println("England");
break;
default: System.out.println("No Country");
}
}
}
```

在清单 17 中，i 变为 true，因此 JVM 显示 India 然后执行 break，从而终止 switch 块。图 17 显示了 SwitchBreakDemo 类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_267_1.png)

### 图 17：显示 SwitchBreakDemo 类的输出

在图 17 中，这次只显示了 India。这是因为使用了 break 语句。

至此，你已学习了各种选择语句。现在让我们看看另一类用于重复执行一段语句的控制流语句。这类控制流语句称为迭代语句。让我们在下一节中讨论迭代语句。

## 使用迭代语句

将同一代码片段重复执行多次称为迭代。迭代背后的基本逻辑是，一系列语句会重复执行，直到满足某个条件。当该条件为假时，迭代终止，循环完成。Java 中有多种类型的迭代语句可用。迭代语句在 Java 中也称为循环。本节讨论的迭代语句如下：

- while 循环
- do-while 循环
- for 循环
- for each 循环
- 嵌套循环

现在让我们详细讨论迭代语句的类型。

### 使用 while 循环

while 循环的功能是在条件评估为 true 之前执行特定的语句块。一旦条件变为 false，循环即终止。使用 while 循环的一般语法如下：

```
while (conditional expression is true) {
Statements to be executed;
}
```

在上述语法中，首先测试条件。如果条件为 true，则随后的语句将重复执行，直到条件不再为 true。一旦条件变为 false，循环即终止。while 块内必须有一个递增/递减语句，以使评估结果返回 false；否则，将创建一个无限循环。清单 18 展示了如何在 WhileDemo.java 文件中使用 while 循环（可以在光盘的 code\chapter 4 文件夹中找到 WhileDemo.java 文件）：

### 清单 18：使用 while 循环语句

```
class WhileDemo {
public static void main(String args[]) {
int i=1; // setting the value to 1
while(i<=20) {
System.out.println(i); // display i
i=i+2; // increment the value by 2
}
}
}
```

在清单 18 中，使用 while 循环显示前十个奇数。首先，将变量 i 设置为 1。要显示奇数，i 在每次迭代中递增 2。当评估结果为 false 时，即一旦 i 的值超过 20，循环即终止。图 18 显示了清单 18 的输出。

![](img/f9857ae7ef08568f471b41c07cb64954_269_0.png)

### 图 18：显示 WhileDemo 程序的输出

在图 18 中，使用 while 循环显示了 1 到 20 的奇数。现在让我们看看另一种称为 do-while 循环的循环，它几乎与 while 循环相同，但略有不同。与 while 循环不同，do-while 循环始终会至少执行一次语句代码，因为条件表达式在循环末尾进行评估。让我们在下一小节中了解 do-while 循环。

### 使用 do-while 循环

do-while 循环的工作方式与 while 循环类似，只要条件为 true，就会执行一组语句。如果条件变为 false，执行流程将退出 do-while 循环。但是，在 do-while 循环中，与循环关联的语句至少会执行一次。使用 do-while 循环的一般语法如下：

```
do{
statements;
} while(condition);
```

在上述语法中，语句代码后跟 while 关键字和一个测试表达式。如果评估结果为 true，控制权将返回到 do 关键字，并继续执行，直到评估结果为 false。清单 19 展示了如何在 DoWhileDemo.java 文件中使用 do-while 循环（可以在光盘的 code/chapter 4 文件夹中找到 DoWhileDemo.java 文件）：

### 清单 19：使用 do-while 循环语句

```
class DoWhileDemo {
public static void main(String args[]) {
int i=2; // setting the value to 2
do{
System.out.println(i); // display i
i=i+2; // increment the value by 2
} while(i<=20);
}
}
```




在清单 19 中，使用 do-while 循环以与 while 循环相同的方式显示前十个偶数。然而，差异在于其实现方式。在这里，在清单 19 中，i 的值在求值条件表达式之前显示，而与 while 循环不同，后者先检查条件，然后才执行后续语句。

首先，将变量 i 设置为 2。要显示偶数，i 在每次迭代中递增 2。当求值结果为 false 时循环终止，即一旦 i 的值超过 20，如图 19 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_270_0.png)

### 图 19：显示 DoWhileDemo 程序的输出

在图 19 中，使用 do-while 循环显示最多 20 的偶数。在了解 while 和 do-while 循环之间的基本区别后，让我们现在讨论另一种称为 for 循环的迭代语句。

### 使用 for 循环

for 循环也类似于 while 循环，但在语法上更紧凑。for 循环在条件为 true 时执行一组语句。for 循环的一般语法如下：

```
for (initializer; condition; increment)
{
    Statements;
}
```

在上述语法中，initializer 用于设置控制迭代的计数器的初始值。为此，可以声明一个变量。在循环的每次遍历中都会求值布尔条件，以检查循环是否将继续运行。如果条件求值为 true，则循环将继续；否则，它将终止。清单 20 显示了如何在 ForDemo.java 文件中使用 for 循环（您可以在光盘的 code\chapter 4 文件夹中找到 ForDemo.java 文件）：

## 清单 20：使用 for 循环语句

```
class ForDemo
{
    public static void main(String args[])
    {
        int i=1;
        //setting the value to 1
        for(i=1;i<=20;i=i+2)
        {
            System.out.println(i);
        }
    }
}
```

在清单 20 中，借助 for 循环显示前十个奇数。首先，将变量 i 设置为 1。要显示奇数，i 在每次迭代中递增 2。一旦 i 的值超过 20，求值结果即为 false 且循环终止，如图 20 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_271_0.png)

### 图 20：显示 ForDemo 程序的输出

在图 20 中，借助 for 循环显示最多 20 的奇数。您将要学习的下一种迭代语句是 for-each 循环。该循环为集合的每个元素执行语句。

### 使用 for-each 循环

for-each 循环专门用于处理集合的元素。集合由一组对象表示。数组是集合的一个示例，因为它存储一组对象，例如整数值或字符串。同样，java.util 包中的类也是为处理一组对象而开发的。for-each 循环为集合的每个元素重复执行一组语句。使用 for-each 循环的一般语法如下：

```
for(var :collection)
{
    Statements:
}
```

在上述语法中，var 逐个表示集合的每个元素。例如，如果有一个包含 5 个元素的集合，则该循环将执行 5 次，var 将逐个表示这些元素。让我们通过清单 21 中所示的 ForEachDemo.java 文件来了解 for-each 循环的用法（您可以在光盘的 code/chapter 4 文件夹中找到 ForEachDemo.java 文件）：

## 清单 21：使用 for-each 循环

```
class ForEachDemo
{
public static void main(String args[])
{
int arr[]={1,3,5,7,9,11,13,15,17,19}; //declare an array with 10 elements
System.out.println("First 10 odd numbers are as follows:");
for(int i:arr) // use each to retrieve elements from an array
{
System.out.println(i); // i represents each element of array
}
}
}
```

在清单 21 中，使用 for-each 循环显示数组的每个元素。这里，有一个包含十个元素的数组类型集合。for-each 循环将执行 10 次，i 将表示这些元素，从而为每个元素执行语句，如图 21 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_272_0.png)

### 图 21：显示 ForEachDemo 程序的输出

在图 21 中，使用 for-each 循环显示数组中的数字。除了在程序中使用单个循环外，您还可以在程序中使用嵌套循环。让我们在下一节中讨论嵌套循环。

### 使用嵌套循环

在 Java 中，可以嵌套条件语句和迭代语句。嵌套语句可以是另一个条件语句内的条件语句（嵌套 if 语句），也可以是包含其他迭代语句的迭代语句（嵌套 for 循环、while 循环或 do-while 循环）。

嵌套 for 循环是另一个 for 循环内的 for 循环。在这里，执行从外部 for 循环开始，然后控制权传递给内部 for 循环。内部 for 循环将继续执行，直到内部循环条件求值为 true。一旦内部循环完成，执行流程将传递给外部循环以进行下一次迭代，并执行直到求值返回 true。让我们通过清单 22 中所示的 NestedLoopDemo.java 文件来了解嵌套 for 循环的用法（您可以在光盘的 code\chapter 4 文件夹中找到 NestedLoopDemo.java 文件）：

## 清单 22：使用嵌套循环语句

```
class NestedLoopDemo
{
public static void main(String args[])
{
int num1,num2;
for(num1 = 0; num2 < 3; num2++)
{
for(num1 = 0; num1 <= 2; num1++)
{
System.out.println(num2 + " " + num1);
}
}
}
}
```

在清单 22 中，执行从外部 for 循环开始，其中 num2 初始化为 0。现在，执行进入内部 for 循环，其中 num1 设置为 0。内部 for 循环将继续执行，直到条件变为 false。这样一来，内部循环执行三次，num1 的值从 0 变化到 2。

一旦内部 for 循环完成，执行就转到外部 for 循环，并将 num2 设置为 1。这一次，执行再次进入内部 for 循环，该循环后面的语句将再次执行三次。同样，控制权返回到外部 for 循环，并将 num2 设置为 2。外部循环将执行直到其值超过 3。这样一来，外部循环执行 4 次。

在清单 22 中，外部 for 循环执行 4 次，内部 for 循环对 num2 的每个值执行 3 次，因此内部循环总共执行 12 次，如图 22 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_273_0.png)

### 图 22：显示 NestedLoopDemo 程序的输出

图 22 显示了嵌套 for 循环的实现。在这里，一个 for 循环用于另一个 for 循环内。首先执行外部 for 循环。控制此循环迭代的变量是 num2，其初始值设置为 0。控制权很快转到内部 for 循环，其中 num1 设置为 0。该循环执行直到 num1 的值超过 2。在这种情况下，内部循环执行 3 次。在第一次外部循环执行时，num2 设置为 0，而 num1 的值在三次内部循环中分别为 0、1 和 2。

然后，执行流程传回外部循环，此时 num2 的值在递增后设置为 1。同样，控制权传递给内部循环，它将执行 3 次，此时 num2 的值设置为 1，num1 的值分别为 0、1 和 2。外部循环将继续执行，直到 num2 的值超过 3 且条件变为 false。在这种情况下，只要 num2 的值等于 3，外部循环就会继续执行。与 for 循环嵌套类似，其他循环也可以嵌套。

到目前为止，我们已经讨论了控制流语句，例如选择语句和迭代语句。在下一节中，我们将学习另一种称为跳转语句的控制流语句。

### 使用跳转语句

跳转语句是将控制权从程序的一部分转移到另一部分的语句。Java 支持的跳转语句如下：

- break
- continue
- return

现在让我们详细讨论跳转语句的类型。

### 使用 break 语句

break 语句的重要目的之一是退出 switch 语句。有时，您需要在整个循环执行完之前跳出循环。break 语句允许我们在循环完全执行之前退出循环。该语句以简单的 break 关键字后跟分号的形式编写。让我们通过清单 23 中所示的 BreakDemo.java 文件来了解 break 语句的用法（您可以在光盘的 code\chapter 4 文件夹中找到 BreakDemo.java 文件）：

## 清单 23：使用 break 语句

```
class BreakDemo
{
    public static void main(String[] args)
    {
        int i = 0;
        while (true) // loop will execute infinitely
        {
            i=i+2;
            if (i > 10)
            {
                break; // when the condition becomes true break
                       // will get execute
            }
            System.out.println(i);
        }
    }
}
```

在清单 23 中，显示了一个无限循环以显示无限多的偶数。为了避免无限情况，在条件中使用了 break 语句，指明如果 i 变量的值超过 10，则控制权将退出 while 循环。如果控制权退出循环，则将显示前 5 个偶数，如图 23 所示：


![](img/f9857ae7ef08568f471b41c07cb64954_275_0.png)

图 23：显示 BreakDemo 程序的输出

在图 23 中，由于执行了 break 语句，显示了最多到 10 的偶数，并且循环跳出了无限循环。

break 语句也可以作为 goto 语句的替代品使用。Java 不直接支持 goto 语句，但可以通过带标签的 break 语句间接实现相同功能。

不带标签的 break 语句会将控制权转移到最近的封闭 for、while、do 或 switch 语句之外。如果 break 关键字后跟封闭语句的标签，则执行将转移到该封闭语句之外。让我们通过 Listing 24 中所示的 LabelBreakDemo.java 文件来了解带标签的 break 语句的用法（你可以在 code/chapter 4 文件夹的 CD 中找到 LabelBreakDemo.java 文件程序）：

列表 24：使用带标签的 break 语句

```
class LabelBreakDemo
{
   public static void main(String[] args)
   {
      int i = 1;
      breaking:while (true) // loop will execute infinitely
      {
         if (i > 10)
            break breaking;
         System.out.println(i);
         i = i + 2;
      }
   }
}
```

在列表 24 中，显示了一个用于显示无限奇数的无限循环。为了避免这种情况，在条件中使用了带标签的 break 语句，即如果 i 变量的值超过 10，控制权将跳出 while 循环，并且只会显示前 5 个奇数，如图 24 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_276_0.png)

图 24：显示 LabelBreakDemo 类的输出

在图 24 中，由于执行了 `break` 语句，`while` 循环终止，并且只显示了最多到 9 的奇数。

### 使用 continue 语句

`continue` 语句用于退出循环的当前迭代并开始执行循环的下一次迭代。当不带标签使用 `continue` 时，它会开始最内层循环的新迭代。当带标签使用时（该标签表示包含循环的名称），它会开始命名循环的新迭代。让我们通过 Listing 25 中所示的 `ContinueDemo.java` 文件来了解 `continue` 语句的用法（你可以在 code/chapter 4 文件夹的 CD 中找到 `ContinueDemo.java` 文件）：

列表 25：使用 continue 语句

```
class ContinueDemo
{
    public static void main(String[] args)
    {
        for (int i=2;i<=20;i=i+2)
        {
            if (i == 12) // if i becomes 12 then continue statement will get execute
            {
                continue;
            }
            System.out.println(i);
        }
    }
}
```

在列表 25 中，显示了前十个偶数，但结果中排除了 12。这是通过在 `if` 条件内使用 `continue` 语句实现的，当 `i` 变量的值变为 12 时会执行该语句。在这里，偶数会成功显示，直到 `i` 的值变为 12。当 `i` 的值变为 12 时，执行控制权会退出当前循环并返回到 `for` 循环。然后下一次迭代开始显示剩余的偶数，直到 `i` 的值超过 20，如图 25 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_277_0.png)

图 25：显示 ContinueDemo 程序的输出

在图 25 中，由于执行了 continue 语句，12 未被显示，并且循环的下一次迭代开始。

关于 continue 语句就介绍完了。现在让我们讨论一下 Java 中另一种名为 return 语句的跳转语句。

### 使用 return 语句

return 语句会导致执行控制权返回到方法的调用者。让我们通过 Listing 26 中所示的 ReturnDemo.java 文件来了解 return 语句的用法（你可以在 code/chapter 4 文件夹的 CD 中找到 ReturnDemo.java 文件）：

列表 26：使用 return 语句

```
class ReturnDemo
{
public static void main(String args[])
{
int input=Integer.parseInt(args[0]);
int result=square(input);
System.out.println(result);
}
public static int square(int x)
{
return x*x;
}
}
```

在列表 26 中，square() 方法接受一个整数值，计算其平方值，并将该值返回给其调用方法 main() 方法。在 main() 方法中，你正在调用 square() 方法并传递由用户在运行时提供的输入。在我们的情况中，你直接调用 square() 方法，因为它是一个静态方法，而静态方法可以在静态上下文中直接调用。图 26 显示了列表 26 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_278_0.png)

图 26：显示 ReturnDemo 程序的输出

在图 26 中，运行时输入的值为 4，该值被传递给 square() 方法。因此，square() 方法返回 16 作为输出。让我们回顾本章所学的所有内容。

## 摘要

本章讨论了 Java 支持的运算符类型。运算符允许对操作数或值执行不同的操作，以产生所需的结果。你可以使用运算符来比较两个值、执行算术运算（如加法、减法、除法和乘法）以及为变量赋值。控制语句的概念（允许你更改程序的执行流程）也在本章中详细解释。让我们练习本章所学的概念。

## 复习问题

让我们来回答以下类型的问题：

- 判断题
- 选择题
- 简答题
- 调试
- 程序

### 判断题

对以下内容判断正误：

- 1. switch 语句可以接受任何类型的数据。错误
- 2. do-while 循环至少执行一次，无论循环中提供的条件为真还是假。正确
- 3. 用于确定两个操作数之间关系的运算符称为关系运算符。正确
- 4. > 运算是算术运算符。错误
- 5. 二元逻辑运算符组合两个布尔值并提供结果布尔值。正确
- 6. 数组元素通过索引号访问。正确
- 7. 在后缀表示法中，操作数的值在赋给另一个变量之前递增或递减。错误
- 8. 当有多个选项且必须从中只选一个选项时，可以使用 switch 语句。正确
- 9. Java 程序使用 Java 工具编译。错误
- 10. 在 while 循环中，与循环关联的语句至少执行一次。错误

### 选择题

Q1：以下哪个/哪些是 while 循环的正确声明？

```
A.
while(int j)
{
j++;
System.out.println(j);
}
```

```
B.
int j=1;
while(j<5)
{
System.out.println(j);
j++;
}
```

```
C.
while( j)
{
j++;
System.out.println(j);
}
```

```
D.
int j=10;
while(j>=1)
{
System.out.println(j);
j--;
}
```

答：选项 B 和 D 正确。

Q2：以下哪个是 do-while 循环的正确语法？

```
A.
do
<statements>
}while(condition)
```

```
B.
do
{
<statements>
}while(condition);
```

```
C.
do
{
<statements>
while(condition);
}
```

```
D.
do
while(condition)
{
<statements>
}
```

答：选项 B 正确。

Q3. 以下哪个/哪些是有效的 if 语句？

- A. if(either x or y)
- B. if(a=5)
- C. if(a==7)
- D. if(a>10)

答：选项 C 和 D 正确。

Q4. 考虑以下代码片段：

```
char grade='A';
switch(grade)
{
case 'A':
System.out.println("Grade A");
case 'B':
System.out.println("Grade B");
default :
System.out.println("Fail");
}
```

从以下输出中选择前面代码片段的输出。

- A. Grade A
- B. Grade A
  Grade B
- C. Grade A
  Grade B
  Fail
- D. Fail

答：选项 C 正确。





### Q5. 考虑以下代码片段：

```
for(int i=1; i<10; i=i+2) {
System.out.print(i+" ");
}
```

以下哪项是正确的输出？

- A. 1 2 3 4 5 6 7 8 9 10
- B. 1 3 5 7 9 10
- C. 1 3 5 7 9
- D. 2 4 6 8 10

答：选项 C 正确。

### Q6. 以下哪条语句用于根据某些条件退出循环？

- A. continue
- B. break
- C. default
- D. return

答：选项 B 正确。

### Q7. 以下哪种控制流语句在 Java 中不可用？

- A. switch
- B. if
- C. goto
- D. if-else

答：选项 C 正确。

### Q8. 考虑以下代码片段：

```
int i=5;
do
{
System.out.println(i);
}while(i>5);
```

以下哪项是前面代码片段的正确输出？

- A. 5 6
- B. 5
- C. 不会显示任何内容
- D. 5 6 7... 直到无穷大

答：选项 B 正确。

### 简答题

### Q1. while 循环和 do-while 循环的主要区别是什么？

答：while 循环和 do-while 循环都会重复执行一段代码，直到指定条件变为假。while 和 do-while 循环的基本区别在于：在 while 循环中，指定条件在开始时检查；而在 do-while 循环中，指定条件在封闭语句执行后检查。在 while 循环中，如果条件返回假，循环内的代码可能一次都不会执行。而在 do-while 循环中，循环至少会执行一次，因为条件在循环末尾验证。

### Q2. 简要解释 for-each 循环。

答：for-each 循环专门用于处理集合的元素。集合由一组元素表示。for-each 循环为集合中的每个元素重复执行一组语句。它执行的次数等于集合中元素的数量。

### Q3. 介绍 Java 支持的运算符类型？

答：运算符是一个符号，允许程序员对数据和变量执行某些算术或逻辑操作。Java 支持以下运算符：

- 算术运算符
- 算术赋值运算符
- 关系运算符
- 布尔逻辑运算符
- 自增和自减运算符
- 条件运算符
- 位运算符
- 特殊运算符（instanceof 和点）

### Q4. 解释算术赋值运算符。

答：等号（=）符号称为赋值运算符。赋值（=）运算符用于将值存储或赋给变量。例如，在表达式 i=10 中，你正在将值 10 赋给变量 i。请记住，在表达式 i=10 中，你并不是将变量 i 与 10 进行比较，而是将值 10 赋给变量 i。
在 Java 中，赋值运算符有两种用法：简单赋值和复合赋值。在简单赋值中，你使用等号（=）运算符将值赋给变量。以下代码片段显示了简单赋值的示例：
```
x = 10; //x stores 10
x = x + 10; //x stores 20
x = x + 5 * 15; //x stores 95
```

### Q5. 什么是后缀和前缀表示法？

答：自增和自减运算符有两种用法：可以在操作数之前或之后使用。根据这些运算符的位置，可以将其分类为前缀或后缀。前缀和后缀表示法的区别在于：在前缀表示法中，操作数的值在赋给另一个变量之前递增或递减；而在后缀表示法中，操作数的值在赋给另一个变量之后递增或递减。

### Q6. 解释右移运算符。

答：右移运算符 >> 将位向右移动指定的位数。移动应发生的位数取决于运算符后给出的值。向右移动 >> 时，丢失的位将用之前的最左位填充。

要更清楚地理解右移运算符，让我们看一个示例：
考虑数字 78，其二进制等效为：

```
00000000 00000000 00000000 01001110
```

将其向右移动 >> 2 次，得到的输出为：

```
00000000 00000000 00000000 00010011 ( = 19 )
```

### Q7. 介绍 Java 支持的特殊运算符。

答：Java 中的特殊运算符包括 instanceof 运算符和点运算符。instanceof 运算符是一个二元运算符，用于检查对象是否为特定类型（其中，类型可以是类、接口或数组）。它仅用于对象引用变量。使用 instanceof 运算符的语法如下：

```
<objectReference> instanceof <XxxType>
```

在上述语法中，instanceof 运算符的左操作数是对象引用，必须是类的实例（或者说是对象），而右操作数（XxxType）可以是类、接口或数组类型。如果左侧提到的对象是该运算符右侧提到的类型的实例，则 instanceof 运算符返回 true；否则，它（instanceof 运算符）返回 false。除了 instanceof 运算符外，在 Java 中你还使用点（.）运算符，如以下代码片段所示：

```
x;
x.go();
```

在上述代码片段中，X 类的 x 实例后跟一个点（.）运算符，以调用 X 类的方法。

### Q8. 关于选择语句的简要说明。

答：顾名思义，选择语句会在计算条件表达式并选择要执行的代码后，导致程序执行一段代码。如果条件表达式为真，则执行相应的代码块；如果为假，则跳过相应的代码块。Java 中可用的选择语句如下：

- if 语句
- if-else 语句
- switch 语句

### Q9. 你对 break 语句有什么理解？

答：break 语句的重要目的之一是退出 switch 语句。有时，你需要在整个循环执行完之前跳出循环。break 语句允许我们在循环完全执行之前退出循环。该语句以简单的 break 关键字后跟分号的形式编写。

## 调试练习

### Q1. 以下程序的输出将是什么？

```
class Test1 {
public static void main(String[] args) {
int mark=10;
if(mark<10) {
System.out.println("you are fail");
}
else
System.out.println("you are pass");
}
}
```

答：编译并执行上述程序后，输出将显示 "you are pass"。这是因为 mark 变量初始化为 10，if 的布尔表达式检查它是否小于 10。该条件为假，因此 if 块内的语句不执行，而是执行 else 块内的语句。

### Q2. 必须对以下程序进行什么修改以避免编译错误？

```
class Test2 {
int roll1;
public static void main(String[] args) {
obj=new Question7();
System.out.println(obj.roll);
}
}
```

答：编译上述程序时，在第 6 行发生错误，如下所示：

```
obj=new Question7();
```

此错误的原因是 obj 引用未声明却被用于保存对象。在使用之前，需要声明 Question7 类的 obj 引用变量。修改后的程序如下：

```
class Test2 {
int roll1;
public static void main(String[] args){
Question7 obj;
obj=new Question7();
System.out.println(obj.roll);
}
}
```

### Q3. 以下程序的输出将是什么？

```java
public class Test3 {
public static void main(String args[]) {
char country='I';
switch(country) {
   case 'b': System.out.println("you are in Brazil");
   break;
   case 'n': System.out.println("You are in Newzealand");
   break;
   case 'i': System.out.println("You are in India");
   break;
   default: System.out.println("You are nowhere");
}
}
}
```

答：编译并执行上述程序时，将显示 "You are in India" 作为输出。

### Q4. 以下程序的输出将是什么？

```java
class Test4 {
   public static void main(String args[]) {
      int i=10;
      do {
         System.out.print(i++ +" ");
      }while(i<15);
   }
}
```

答：编译并执行上述程序时，将显示 10 11 12 13 14 作为输出。

### Q5. 以下程序的输出将是什么？

```java
class Test5 {
   public static void main(String args[]) {
      int i;
      for(i=1; i<=5; i++) {
         System.out.print(i+" ");
      }
   }
}
```

答：编译并执行上述程序时，将显示 1 2 3 4 作为输出。

### Q6. 以下程序的输出将是什么？

```java
class Test6 {
   public static void main(String[] args) {
      int j = 0;
      while(true){
         j=j+2;
         if(j==10) {
            break;
         }
         System.out.print(j+" ");
      }
   }
}
```




答：当你编译并执行前面的程序时，它将显示 2 4 6 8 作为输出。

### Q7. 以下程序的输出将是什么？

```
class Test7 {
    public static void main(String[] args) {
        for (int i=2;i<=10;i=i+2) {
            if (i == 6)
                continue;
            System.out.print(i+" ");
        }
    }
}
```

答：当你编译并执行前面的程序时，它将显示 2 4 8 10 作为输出。

### Q8. 以下程序的输出将是什么？

```
class Test8 {
    public static void main(String args[]) {
        int NO=25;
        int R,SUM=0,F=1;
        do {
            R=NO%2;
            SUM=SUM+R;
            NO=NO/2;
            F=10;
        }while(NO!=0);
        System.out.println("Sum="+SUM);
    }
}
```

答：当你编译并执行前面的程序时，它将显示 Sum=11001 作为输出。

### Q9. 以下程序的输出将是什么？

```
class Test9 {
    public static void main(String args[]) {
        int i=2;
        for (i=2;i<=100;i=i+2)
            if ((i%6==0)&(i%8==0))
                System.out.print(" "+i);
    }
}
```

答：当你编译并执行前面的程序时，它将显示 2 4 10 14 20 22 26 28 34 38 44 46 50 52 58 62 68 70 74 76 82 86 92 94 98 100 作为输出。

### Q10. 以下程序的输出将是什么？

```
class Test10 {
    public static void main(String args[]) {
        int i=1,cnt=0;
        System.out.println(" "+i);
        for(int a=1;a<=9;a++)
        {
            i=i*10;
            ++cnt;
            System.out.println(" "+i);
        }
    }
}
```

答：当你编译并执行前面的程序时，它将显示以下输出：

```
1
10
100
1000
10000
100000
1000000
10000000
100000000
1000000000
10000000000
```

## 程序

### Q1. 使用 while 循环编写一个打印 10 以内偶数的程序。

答。

```
class Program1 {
    public static void main(String ar[]) {
        int i=2;
        while(i<10) {
            System.out.print(i+" ");
            i=i+2;
        }
    }
}
```

执行：
```
D:\code\chapter 4>javac Program1.java
D:\code\chapter 4>java Program1
```

输出：
2 4 6 8 10

### Q2. 编写一个程序来显示一个人是否有资格投票。

答。

```
class Program2 {
    public static void main(String ar[]) {
        int age=18;
        if(age>=18)
        System.out.println("Person is eligible for vote");
        else
        System.out.println("Person is not eligible for vote");
    }
}
```

执行：
```
D:\code\chapter 4>javac Program2.java
D:\code\chapter 4>java Program2
```

输出：
人有资格投票

### Q3. 编写一个程序来检查给定数字是偶数还是奇数。

答。

```
class Program3 {
public static void main(String ar[]) {
int num=5;
if(num%2==0) {
System.out.println("Number is even");
}
else
System.out.println("Number is odd");
}
}
```

执行：
```
D:\code\chapter 4>javac Program3.java
D:\code\chapter 4>java Program3
```

输出：
数字是奇数

### Q4. 编写一个程序，使用 for 循环打印 2 的乘法表。

答。

```
class Program4 {
public static void main(String ar[]) {
int i=2;
for(int j=1;j<=10;j++)
System.out.print(i*j + " ");
}
}
```

执行：
```
D:\code\chapter 4>javac Program4.java
D:\code\chapter 4>java Program4
```

输出：
2 4 6 8 10 12 14 16 18 20

### Q5. 编写一个程序来演示 switch 语句的使用。

答。

```
class Program5
{
 public static void main(String ar[])
 {
 char grade='A';
 switch(grade)
 {
 case 'A':
 System.out.println("You got more than 90%");
 break;
 case 'B':
 System.out.println("You got more than 80%");
 break;
 case 'C':
 System.out.println("You got more than 60%");
 break;
 default:
 System.out.println("You are fail");
 }
 }
}
```

执行：
D:\code\chapter 4>javac Program5.java
D:\code\chapter 4>java Program5

输出：
你的得分超过 90%

### Q6. 编写一个程序来显示 20 以内的偶数，但 16 除外。

答。

```
class Program6
{
 public static void main(String ar[])
 {
 for(int i=2;i<=20;i+=2)
 {
 if(i==16)
 continue;
 System.out.print(i+" ");
 }
 }
}
```

执行：
D:\code\chapter 4>javac Program6.java
D:\code\chapter 4>java Program6
输出：
2 4 6 8 10 12 14 18 20

### Q7. 编写一个程序来演示 do-while 循环的使用。

答。

```
class Program7 {
public static void main(String args[]) {
int i=1;
do
{
System.out.print(i+" ");
i=i+2;
}while(i<10);
}
}
```

执行：
D:\code\chapter 4>javac Program7.java
D:\code\chapter 4>java Program7
输出：
1 3 5 7 9

### Q8. 编写一个程序来演示在 while 循环中使用 break 语句。

答。

```
class Program8 {
public static void main(String[] args) {
int i = 10;
while (true)
{
if(i==5);
if (i >50)
{
break;
}
System.out.print(i+" ");
}
}
}
```

执行：
D:\code\chapter 4>javac Program8.java
D:\code\chapter 4>java Program8

输出：
15 20 25 30 35 40 45 50

### Q9. 编写一个程序来演示使用带标签的 break。

答。

```
class Program9 {
public static void main(String[] args) {
int i = 0;
breaking:
while (true)
{
if (i > 50)
{
break breaking;
}
System.out.print(i+" ");
i=i+10;
}
}
}
```

执行：
D:\code\chapter 4>javac Program9.java
D:\code\chapter 4>java Program9

输出：
10 20 30 40 50

### Q10. 编写一个程序来显示 20 以内的自然数。

答。

```
//Program to display natural numbers up to 20
class Program10
{
public static void main(String args[])
{
for (int i=1; i<=20; i++)
System.out.print(" "+i);
}
}
```

执行：
D:\code\chapter 4>javac Program10.java
D:\code\chapter 4>java Program10

输出：
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20

### Q11. 编写一个程序，使用 if 和 else 语句显示三个给定数字中最大的数。

答。

```
//Program to display biggest number out of three given numbers using if and
//else statements
class Program11
{
    public static void main(String args [])
    {
        int a=19,b=26,c=11;
        if(a>b)
        {
            if(a>c)
            System.out.println("BIG="+a);
            else
            System.out.println("BIG="+c);
        }
        else if(b>c)
        System.out.println("BIG="+b);
        else
        System.out.println("BIG="+c);
    }
}
```

执行：
D:\code\chapter 4>javac Program11.java
D:\code\chapter 4>java Program11

输出：
BIG=26

### Q12. 编写一个程序来计算 20 以内自然数的和。

答。

```
//Program to find the sum of natural numbers up to 20.
class Program12 {
    public static void main(String args[]) {
        int sum=0;
        for (int i=1;i<=20;i++)
        sum=sum+i;
        System.out.println("Sum of number is " +sum);
    }
}
```

执行：
D:\code\chapter 4>javac Program12.java
D:\code\chapter 4>java Program12

输出：
数字之和是 210

### Q13. 编写一个程序来显示 50 以内的奇数。

答。

```
//Program to display odd numbers up to 50.
class Program13
{
    public static void main (String args [])
    {
        for(int i=1; i<50; i=i+2)
        System.out.print("" +i);
    }
}
```

执行：
D:\code\chapter 4>javac Program13.java
D:\code\chapter 4>java Program13

输出：
1 3 5 7 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 49

### Q14. 编写一个程序来计算给定级数 X+X2+X3+......+Xn 的和。

答。

```
//Program to find the sum of a given series X+X2+X3+......+Xn.
class Program14
{
    public static void main (String args[])
    {
        float X=1.0f; // X value is defined by user
        float sum=0.0f;
        float term=X;
        for (int i=1;i<=20;i++)
        {
            sum=sum+term;
            term=term*X;
        }
        System.out.println("the Sum of given Expression is "+sum);
    }
}
```

执行：
D:\code\chapter 4>javac Program14.java
D:\code\chapter 4>java Program14

输出：
给定表达式的和是 20.0

# 05 探索包和接口

## 目标

- 理解包的概念和实用性
- 使用包
- 学习 Java 中接口的概念
- 使用接口

当使用 Java 编程语言开发大型软件项目时，程序员组织和管理源文件成为一项困难的任务。此外，在 Java 中，你不能为两个 Java 类使用相同的名称。当你需要为相关类使用相同名称时，可管理性的问题会进一步扩大。Java 中以包的形式提供了此问题的解决方案。使用包，你可以为两个 Java 类使用相同的名称，并将类放在不同的包中。除了可管理性之外，Java 程序还必须受到保护，防止未经授权或不希望的访问。Java 中的接口允许程序员防止类的数据成员受到未经授权的访问。正是通过接口，外部代码才能访问类的成员。本章讨论 Java 支持的包的概念。你可以使用 Java 中的包对相关类进行分组，从而有效地管理代码。然后，你将探索 Java 中接口的概念，并对其执行各种操作，例如在本章中定义、实现、扩展、使用接口的引用变量。

## 5.1 在 Java 中使用包

包可以被视为目录或文件夹，允许你将应用程序中相互关联的各种类存储在一起。包解决了类名冲突的问题。在 Java 中，由于你不能为两个类使用相同的名称，因此必须为每个新类分配不同的名称。然而，这是一项繁琐的任务。为了解决此问题，你可以使用包。要了解包如何解决类名冲突，让我们考虑一个示例。假设你在应用程序中创建了一些名为 Pass 和 Detail 的类，以便类的目的由其名称标识。现在，如果你想使用同名的类，那么你必须创建另一个应用程序来做到这一点，因为在 Java 中，你不能创建多个同名类。为了解决类名冲突，你可以将所有相关类放入一个包中。现在，回到示例，你创建的 Pass 和 Detail 类可以放入一个包中，你可以在其他包中使用相同的名称来创建其他类。




在 Java 中，包分为以下两大类：

- 用户定义的包
- 内置包

Java 应用程序编程接口（API）由许多类和接口组成，这些类和接口按其功能以包的形式排列。这些是 Java API 的内置包。除了使用这些内置包外，您还可以在应用程序中创建自己的包。让我们在下一节讨论如何创建包。

### 创建包

用户为执行某些任务而创建的包称为用户定义的包。用户定义的包也可以像内置包一样导入和使用。要创建包，必须使用 package 关键字。创建包的一般语法如下：

```
package <pack_name>; // statement to create a package
```

在上述语法中，pack_name 是您想要分配给包的任何逻辑名称。package 语句必须是 Java 源文件中的第一条语句。清单 1 显示了如何在 PackageDemo.java 文件中创建包（您可以在 CD 的 code\chapter 5 文件夹中找到 PackageDemo.java 文件）：

### 清单 1：创建包

```
package kogent; // package creation
public class PackageDemo // class in a package
{
int x[];
public PackageDemo(int a[]) // constructor having array as parameter
{
for (int i=0; i<a.length; i++)
{
x = a; // Assigning array elements to another array
}
}
public void arr () // method for bubble sort
{
int temp=0, j, k;
for (j=0; j<x.length; j++)
{
for(k=0; k<x.length-1; k++)
{
if (x[k]>x[k+1])
{
temp=x[k+1];
x[k+1]=x[k];
x[k]=temp;
}
}
}
System.out.println("Elements after sorting are:");
for (j=0; j<x.length; j++)
{
System.out.println(x[j]); // Printing sorted array elements
on command prompt
}
public static void main (String args[])
{
int m[]={5,3,2}; // Declaring and initializing array
PackageDemo val = new PackageDemo(m); // creating object of class
and passing array
val.arr(); // calling arr method
}
}
```

在清单 1 中，创建了 kogent 包，该包包含 PackageDemo 类。然后使用该类通过冒泡排序算法对数字进行排序操作。在 PackageDemo 构造函数中，a 数组作为参数传递，因为要执行排序的值存储在 a 数组中。

然后创建 arr() 方法，其中编写了对数组元素进行排序的代码。在 main() 方法中，首先声明并初始化一个名为 m 的数组，然后创建一个名为 val 的 PackageDemo 对象。在创建 val 对象时，将数组 m 的引用作为参数传递。最后，调用 arr() 方法对数组执行冒泡排序。

现在，让我们学习如何编译和执行包中包含的程序。编译包中类的过程与编译基本 Java 类所采用的过程类似，但包含更多选项。

要编译包，需要指示编译器在当前目录中创建包。以下代码片段用于在包中创建和编译类：

```
classpath>javac -d .<class name>.java
```

在上述代码片段中，class name 是给类的任何逻辑名称。执行此语句后，需要通过引用类名和包名来运行程序。您可以使用 . 运算符引用类名，如以下语法所示：

```
classpath>java <package name>.<class name>
```

上述语法执行类，其名称在包名之后指定。在清单 1 中，创建了用于执行排序操作的 PackageDemo 类。您可以创建更多相关类并将它们放在同一个包中。这样，您可以创建单独的包来组装相关的 Java 程序。图 1 显示了 PackageDemo 类的编译和执行：

![](img/f9857ae7ef08568f471b41c07cb64954_296_0.png)

### 图 1：显示 PackageDemo 类的输出

### 导入包

在应用程序中导入包可以让您利用存储在包中的类。您可以导入应用程序中需要使用的任意数量的包。您也可以导入用户定义的包。您可以通过在 Java 程序中使用带有包名的 import 语句来利用任何包。import 语句必须出现在使用 package 关键字提供的包规范之后，以及类定义之前。清单 2 显示了如何在 ImportDemo.java 文件中使用 import 语句导入包（您可以在 CD 的 code\chapter 5 文件夹中找到 ImportDemo.java 文件）。

### 清单 2：使用 import 语句

```
import kogent.PackageDemo; // importing package
class ImportDemo
{
public static void main(String args[])
{
int m[]={8,5,7,6,9};
PackageDemo obj = new PackageDemo(m);
obj.arr();
}
}
```

在清单 2 中，已导入清单 1 中创建的 kogent 包。然后创建 ImportDemo 类，其中首先声明并初始化一个数组，然后创建从 kogent 包导入的 PackageDemo 类的对象。最后，调用 PackageDemo 类的 arr() 方法对数组元素进行排序。

在清单 2 中，在创建对象时传递了要对其进行排序的数组中的一些元素。但是，此清单中尚未编写执行排序的代码，因为代码已在您导入的 kogent 包中编写。通过导入包，您可以使用存储在包中的类中编写的代码来简化工作。图 2 显示了清单 2 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_297_0.png)

### 图 2：显示 ImportDemo 类的输出

在图 2 中，您可以看到存储在数组中的元素已成功排序。在清单 2 中，只导入了 kogent 包的一个类。您可以通过为每个类编写显式 import 语句来导入包中的多个类，或使用 * 符号，如以下代码片段所示：

```
import kogent.*;
```

在上述代码片段中，使用 * 符号来导入 kogent 包的所有类和接口。使用 * 符号可以避免在代码中重复使用 import 语句。清单 3 显示了如何在 MultiImportDemo.java 文件中使用 * 符号导入包的所有类和接口（您可以在 CD 的 code\chapter 5 文件夹中找到 MultiImportDemo.java 文件）：

### 清单 3：使用 * 符号导入多个类和接口

```
import kogent.*;
class MultiImportDemo
{
    public static void main(String args[])
    {
        int m[]={8,5,7,6,9};
        kogent.PackageDemo obj = new kogent.PackageDemo(m);
        kogent.PackageDemo1 obj1 = new kogent.PackageDemo1();
        obj.arr();
        obj1.area(5,6);
    }
}
```

在清单 3 中，创建 MultiImportDemo 类以展示使用 * 符号导入包的所有类和接口。kogent 包中有两个类，PackageDemo 和 PackageDemo1。这些类的 arr() 和 area() 方法在 MultiImportDemo 类中使用。图 3 显示了清单 3 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_298_0.png)

### 图 3：显示 MultiImportDemo 类的输出

![](img/f9857ae7ef08568f471b41c07cb64954_299_0.png)

图 3 显示了调用 arr() 和 area() 方法的结果。虽然这些方法在 MultiImportDemo 类中不可用，但它们是从 kogent 包的类中导入的。

包中的类及其成员可以使用 Java 中可用的访问说明符来防止在包外被访问。让我们在下一节讨论使用访问说明符的访问保护。

### 演示访问保护

Java 编程语言提供 public、protected、private 和 default 访问说明符，用于控制对类成员的访问。这些访问说明符在声明类及其成员时使用。根据使用的访问说明符，类及其成员也可以在其他包中访问。表 1 解释了访问说明符和类成员的可访问性。

### 表 1：描述访问说明符和类成员的可访问性

| | Public | Protected | Private | Default |
|---|---|---|---|---|
| 同一类 | 是 | 是 | 是 | 是 |
| 同一包子类 | 是 | 是 | 否 | 是 |
| 同一包非子类 | 是 | 是 | 否 | 是 |
| 不同包子类 | 是 | 是 | 否 | 否 |
| 不同包非子类 | 是 | 否 | 否 | 否 |

如表 1 所示，使用 public 访问说明符声明的类或类成员可以从任何位置访问。当类成员未声明访问说明符时，该类成员可从同一类、其子类以及同一包中的其他类访问，但不能从声明该成员的包外部访问。当类成员使用 protected 访问说明符声明时，它可从同一类及其子类、同一包中的其他类以及包外部的子类访问。私有类成员仅可从同一类访问。清单 4 在 SupClass.java 文件中在包内声明一个超类（您也可以在 CD 的 code\chapter 5 文件夹中找到 SupClass.java 文件）：

### 清单 4：在包中声明超类

```
package kogent;
public class SupClass {
    int defaultnum=5;
    private int privatenum=10;
    protected int protectednum=15;
    public int publicnum=20;
    public SupClass()
    {
        System.out.println("Simple Constructor");
        System.out.println("Default Number :"+defaultnum);
        System.out.println("Private Number :"+privatenum);
        System.out.println("Protected Number :"+protectednum);
    }
}


```
System.out.println("Public Number :"+publicnum);
} }
```

在清单 4 中，创建了 SupClass 类，该类声明了带有所有访问说明符的少量成员变量并对其进行初始化。清单 5 通过扩展 SupClass 类来声明 SubClass 子类（你可以在 CD 的 code\chapter 5 文件夹中找到 SubClass.java 文件）：

### 清单 5：在同一包中声明子类

```
package kogent;
class SubClass extends SupClass {
public SubClass() {
System.out.println("Constructor of Subclass");
System.out.println("Default Number :"+defaultnum);
//System.out.println("Private Number :"+privatenum);
//System.out.println("Protected Number :"+protectednum);
System.out.println("Public Number :"+publicnum);
}
}
```

在清单 5 中，创建了 SubClass 类，该类扩展了 SupClass 类。SupClass 类的成员在 SubClass 类的构造函数内被访问和显示。请注意标记为注释的行，该行用于访问 SupClass 类的私有成员。如果不将此行标记为注释，会导致编译错误，因为类的私有成员在该类之外不可访问。清单 6 在同一包中声明了一个名为 ClassDemo 的简单类，未使用任何访问说明符（你也可以在 CD 的 code\chapter 5 文件夹中找到 ClassDemo.java 文件）：

### 清单 6：在同一包中声明类

```
package kogent;
class ClassDemo
{
ClassDemo()
{
SupClass obj=new SupClass();
System.out.println("Constructor in the same package");
System.out.println("Default Number :"+obj.defaultnum);
//System.out.println("Private Number :"+obj.privatenum);
System.out.println("Protected :"+obj.protectednum);
System.out.println("Public Number :"+obj.publicnum);
}
}
```

在清单 6 中，创建了 ClassDemo 类，该类位于同一包 kogent 中。它不使用任何访问说明符，因此被视为具有默认访问说明符。ClassDemo 类访问 SupClass 类的成员。与清单 5 类似，正在访问的私有成员（privatenum）被标记为注释，因为它在此类中不可访问。清单 7 创建一个类以演示清单 4、5 和 6 中创建的所有类的用法（你可以在 CD 的 code\chapter 5 文件夹中找到 ProtectionDemo.java 文件）：

### 清单 7：在同一包中声明主类

```
package kogent;
public class ProtectionDemo
{
    public static void main(String args[])
    {
        SupClass obj=new SupClass();
        SubClass obj1=new SubClass();
        ClassDemo obj2=new ClassDemo();
    }
}
```

在清单 7 中，创建了 ProtectionDemo 类，该类实例化了 SupClass、SubClass 和 ClassDemo 类的对象。当你编译并执行清单 4、5、6 和 7 的代码时，将显示输出，如图 4 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_301_0.png)

### 图 4：显示 ProtectionDemo 类的输出

如图 4 所示，SupClass 类的 public、protected 和默认数据成员可被 kogent 包中的所有类访问。现在，你已基本了解 Java 中的包，让我们在下一节中探讨接口的概念。

## 5.2 在 Java 中使用接口

Java 中的接口类似于抽象类。接口不提供任何方法实现，因此本质上是抽象的。因此，你不能创建接口的子类。抽象类可以定义抽象方法和非抽象方法，但接口只能有抽象方法。

Java 不提供多重继承（子类继承多个超类）的功能。相反，它提供了一种允许多重接口继承的接口。接口使用 `interface` 关键字声明，且仅包含常量和方法声明。因此，不可能创建接口的对象。`implements` 关键字用于在类中实现接口。实现接口的类称为实现类。实现类必须定义接口的所有方法。

在接下来的几个部分中，让我们定义并实现一个接口。你还将学习如何使用接口的引用变量、从其他接口扩展接口以及访问其变量。

### 定义接口

声明接口与声明类类似，唯一的区别是声明类时使用 class 关键字，而声明接口时使用 interface 关键字。接口的语法在以下代码片段中显示：

```
<access modifier> interface <interface name> extends <interface clauses>
{
//Interface body
<<constant declarations>
<method prototype declarations>
......
}
```

声明接口的规则如下：

- 在接口中声明方法时，无需显式指定 public 和 abstract 关键字。换句话说，所有接口方法均隐式为 public 和 abstract。
- 接口仅声明常量，而不声明实例变量。
- 接口中声明的变量必须为 public、static 和 final。
- 接口方法不能是 `static`、`final` 或 `native`。
- 接口可以扩展一个或多个接口。
- 接口不能实现另一个接口或类。
- 接口必须使用 interface 关键字声明。

如前所述，接口的定义包括两个组件：接口声明组件和接口主体组件。接口声明组件包括声明各种接口属性，例如接口的名称或是否扩展另一个接口。接口主体组件包括接口中的常量和方法声明。以下代码片段显示了一个接口定义：

```
//declaring an interface
public interface Predator
{
    //interface body
    // declaring abstract methods
    void catchPrey();
    void eatPrey();
}
```

由于在接口中声明方法时无需指定 public 和 abstract 关键字，因此前面代码片段中的方法未使用这些关键字进行声明。

让我们在下一节中学习如何实现接口。

### 实现接口

类可以使用 implements 关键字实现接口。如果类实现多个接口，则它们必须用逗号分隔。接口方法隐式为 public，以便可以在接口之外实现。如果类是抽象类，则可以部分实现接口。清单 8 显示了 IntImpl.java 文件，其中声明了一个接口，该接口由一个类实现（你可以在 CD 的 code/chapter 5 文件夹中找到 IntImpl.java 文件）。

### 清单 8：实现接口

```
interface Demo
{
    public void push(Object item);
    Object pop();
}
public class IntImpl implements Demo
{
    Object[] stArray;
    int tos;
    IntImpl(int capacity)
    {
        stArray = new Object[capacity];
        tos = -1;
    }
    public void push(Object item)
    {
        stArray[++tos] = item;
    }
    public Object pop()
    {
        Object ob = stArray[tos];
        tos--;
        return ob;
    }
    public static void main(String s[])
    {
        IntImpl obj = new IntImpl(3);
        obj.push("Mohan");
        obj.push("Nanak");
        System.out.println(obj.pop());
    }
}
```

在清单 8 中，创建了 Demo 接口，该接口包含 push() 和 pop() 方法。接下来，声明了 IntImpl 类，该类实现 Demo 接口。该类声明 stArray 数组和 tos 整数变量。在 main() 方法中创建 IntImpl 对象时，以值 3 调用 IntImpl 类的构造函数。这意味着实例变量数组 stArray 可以包含 3 个 Object 类型的成员。

此外，tos 整数变量被赋值为 -1，以便在递增时可用于在栈的第一个位置插入值。push() 方法接受 Object 类型的参数，并将与该参数关联的元素在 tos 变量递增后的值处压入数组。pop() 方法首先根据 tos 位置提取一个元素，然后递减 tos 变量的值。最后，pop() 方法返回提取的元素。图 5 显示了 IntImpl 类的执行：

![](img/f9857ae7ef08568f471b41c07cb64954_304_0.png)

### 图 5：执行 IntImpl 类

图 5 显示了调用 IntImpl 类的 push() 和 pop() 方法后的输出。

- 使用接口的引用变量

与创建类引用变量类似，你也可以创建接口引用变量。此外，通过使用引用变量，你可以轻松访问实现该接口的类的方法。清单 9 显示了如何在 Students.java 文件中使用接口引用变量（你可以在 CD 的 code/chapter 5 文件夹中找到 Students.java 文件）：

- 清单 9：显示 Students.java 文件

```
interface Cal
{
    double radius = 0;
    double Area(double radius);
}
public class Students implements Cal
{
    public double Area(double radius)
    {
        return 3.14*radius*radius;
    }
    public static void main(String s[])
```


{
Students obj = new Students();
double res = obj.Area(1.0);
System.out.print("Computing Area using class variable:");
System.out.println(res);
Cal infref;
infref = obj;
double res1 = infref.Area(1.0);
System.out.print("Computing Area using interface reference variable:");
System.out.println(res1);
}

在清单9中，声明了Cal接口，该接口由Students类实现。然后分别使用obj对象和infref接口变量引用该类的方法。图6显示了Students类的执行情况：

![](img/f9857ae7ef08568f471b41c07cb64954_305_0.png)

图6显示了Students类的输出，其中声明了一个接口变量infref，并使用实现该接口的Students类的引用变量obj对其进行初始化。
让我们在下一节中学习如何扩展接口。

### 扩展接口

接口可以使用extends关键字扩展另一个接口。与类的实现不同（类的实现不允许多重继承），接口可以扩展多个接口。在继承层次结构中，通过扩展接口形成的接口称为子接口，被扩展的接口称为超接口。清单10展示了如何在DemoImpl.java文件中从一个接口扩展多个接口（您可以在光盘的code\chapter 5文件夹中找到DemoImpl.java文件）：

## 清单10：显示DemoImpl.java文件

```
interface Super
{
public void mesgfromSuper();
}
interface Sub extends Super
{
public void mesgfromSub();
}
```

```
class Demo implements Sub
{
public void msgFromSuper()
{
System.out.println("Executing Super Interface");
}
public void msgFromSub()
{
System.out.println("Now Executing Sub Interface");
}
}
public class DemoImpl
{
public static void main(String s[])
{
Demo obj = new Demo();
System.out.println("Extending Interfaces:");
obj.msgFromSuper();
obj.msgFromSub();
}
}
```

在清单10中，Sub接口是通过扩展先前声明的Super接口而声明的。实现Sub接口的Demo类同时提供了Super接口和Sub接口的实现。图7显示了DemoImpl.java文件的执行情况：

![](img/f9857ae7ef08568f471b41c07cb64954_306_0.png)

让我们在下一小节中学习如何访问接口变量。

### 访问接口变量

类似于在其他编程语言中声明头文件，Java也允许在接口内声明一组常量，这些常量可以像普通变量一样被任何字段或方法访问。清单11展示了Itest.java文件，说明了如何在Java类中访问接口变量（您可以在光盘的code\chapter 5文件夹中找到Itest.java文件）。

## 清单11：显示Itest.java文件

```
interface Set
{
int red = 1;
int blue = 2;
int green = 3;
}
```

```
class SetImpl implements Set
{
    void select(int colour)
    {
        switch(colour)
        {
            case red: System.out.println("RED IS SELECTED");
            break;
            case blue: System.out.println("BLUE IS SELECTED");
            break;
            case green: System.out.println("GREEN IS SELECTED");
            break;
        }
    }
}
public class Itest
{
    public static void main(String s[])
    {
        SetImpl ob = new SetImpl();
        ob.select(1);
        ob.select(2);
        ob.select(3);
    }
}
```

在清单11中，声明了包含一组整数的Set接口，随后实现该接口的SetImpl类在switch语句中逐个使用这些整数。整数的值被传递给在main()方法中调用的方法参数。图8显示了Itest.java类的执行情况：

![](img/f9857ae7ef08568f471b41c07cb64954_307_0.png)

让我们回顾本章所学的所有内容。

## 摘要

本章讨论了Java中支持的包的概念。包允许您对相关类进行分组，从而高效管理代码。随后，您探索了Java中接口的概念。您还学习了如何在本章中定义、实现、扩展以及使用接口的引用变量。

让我们练习本章所学的概念。

## 复习问题

这里让我们回答以下类型的问题：

- 判断题
- 选择题
- 简答题
- 调试
- 程序

### 判断题

对以下内容判断正误：

- 1. Java不允许多重继承。True
- 2. 超类的私有成员可以在子类中继承。False
- 3. Java提供多重接口继承。True
- 4. 接口可以包含方法体。False
- 5. 抽象类可以声明为final。False
- 6. 受保护成员可以被包外的子类继承。True
- 7. 超类的公共成员不能被包外的任何类继承。False

### 选择题

- Q1. 包是................和................的集合。
  - A. 类和接口		B. 代码和变量
  - 答。选项A正确。

- Q2. 以下哪种方法用于从Java应用程序执行外部程序？
  - A. run()		B. execute()
  - C. invoke()		D. exec()
  - 答。选项D正确

- Q3. 哪个关键字可以保护类成员不被子类访问？
  - A. public		B. protected
  - C. private		D. default
  - 答。选项C正确。

- Q4. 哪个关键字允许类成员在包外的子类中被访问？
  - A. public		B. protected
  - C. private		D. default
  - 答。选项B正确。

- Q5. Java中的包允许您：
  - A. 对相关类进行分组
  - B. 为相关类使用相同的名称
  - C. 仅对接口进行分组
  - D. 以上都不是
  - 答。选项A和B正确。

- Q6. 以下哪些成员可以被继承？
  - A. public
  - B. protected
  - C. 仅A
  - D. 仅B
  - E. A和B
  - F. 以上都不是
  - 答。选项E正确。

- Q7: 抽象类的实例：
  - A. 可以创建
  - B. 可以创建，但仅在其子类中
  - C. 不能创建
  - D. 以上都不是
  - 答。选项C正确。

- Q8. 考虑以下程序：

```
interface test {
void test();
}
class Impltest implements test {
public void test() {
System.out.println("displaying a method from interface");
}
public static void main(String s[]) {
Impltest ts = new Impltest();
ts.test();
}
}
```

编译并执行前面的代码会产生什么结果？
- A. 程序无法编译
- B. 程序可以编译但无法执行
- C. 程序将成功执行并打印Displaying a method from interface
- D. 以上都不是
- 答。选项C正确。

### 简答题

- Q1. 接口和抽象类有什么区别？
  答。接口仅定义方法原型而不定义方法体；因此，接口本质上是抽象的。抽象类可以为其部分方法提供实现，而接口不能。

### Q2. 导入类和扩展类有什么区别？

当从超类扩展一个类时，两个类之间会产生继承关系。但是，导入类时不存在这样的关系。此外，继承的成员仅在子类中可见。相比之下，导入类时，其所有成员在任何类中都可见。

## Q3. 接口中的常量是什么？

接口可以包含常量，这些常量以public、static和final成员的形式通过字段定义定义。它们在接口声明期间初始化，并由实现该接口的类访问。

## Q4. 您对包及其用途有什么理解？

包可以被视为目录或文件夹，允许您将应用程序中相互关联的各种类存储在一起。包解决了类名冲突的问题。在Java中，您不能创建同名的两个类。这意味着您必须为每个新类分配不同的名称。然而，这是一项繁琐的任务。为了解决这个问题，您可以使用包。

## Q5. Java中有哪些类型的包？

在Java中，包分为以下两大类：

- [ ] 用户定义的包
- [ ] 内置包

## Q6. 编写在Java中创建包的命令？

要编译包，您需要指示编译器在当前目录中创建一个包。以下代码片段用于创建和编译包中包含的类：

```
classpath>javac -d . <class name>.java
```

在前面的代码片段中，类名是赋予类的任何逻辑名称。

## Q7. 编写关于访问说明符及其对类成员可访问性的影响。

Java编程语言提供public、protected、private和default访问说明符，用于控制对类成员的访问。这些访问说明符在声明类及其成员时使用。根据所使用的访问说明符，类及其成员在其他包中也可访问。表1解释了访问说明符和类成员的可访问性：

表1：描述访问说明符和类成员的可访问性

| | 公共 | 受保护 | 私有 | 默认 |
|---|---|---|---|---|
| 同一类 | 是 | 是 | 是 | 是 |
| 同一包子类 | 是 | 是 | 否 | 是 |
| 同一包非子类 | 是 | 是 | 否 | 是 |
| 不同包子类 | 是 | 是 | 否 | 否 |
| 不同包非子类 | 是 | 否 | 否 | 否 |





## Q8. Java 中的接口是什么？

答：Java 中的接口与抽象类相似。接口不提供任何方法实现，因此本质上是抽象的。因此，你不能创建接口的子类。抽象类可以定义抽象方法和非抽象方法，但接口只能有抽象方法。

## 调试练习

### Q1. 如果编译并执行以下程序会发生什么？

```java
class Super
{
public static void display()
{
System.out.println("SUBCLASS");
}
}
class Sub extends Super
{
public static void main(String s[])
{
Sub obj = new Sub();
obj.display();
}
}
```

答：程序编译成功，并显示 SUBCLASS 作为输出。

### Q2. 编译以下程序会得到什么结果？

```java
class Super
{
public void display()
{
System.out.println("SUBCLASS");
}
}
class Sub extends Super
{
public static void main(String s[])
{
Sub.display();
}
}
```

答：程序无法成功编译，因为在子类 Sub 的静态方法中访问了父类 Super 的非静态方法。

### Q3. 编译以下程序时的结果是什么？

```java
class MySuper {
public static void MyMethod()
{
System.out.println("Static method in superclass");
}
}
public class MySub extends MySuper {
public static void MyMethod() {
System.out.println("Static method in subclass");
}
public void MyMethod() {
System.out.println("Non-static method in subclass");
}
public static void main(String args[]) {
MySuper s = new MySub();
s.MyMethod();
}
}
```

答：程序无法成功编译，因为静态方法不能被重写。

### Q4. 编译以下程序时会发生什么？

```java
class MySuper {
public final void MyMethod() {
System.out.println("Hello");
}
}
public class MySub extends MySuper {
public final void MyMethod() {
System.out.println("Hi");
}
public static void main(String args[]) {
new MySub().MyMethod();
}
}
```

答：程序会导致编译错误，因为父类的 final 方法在子类中被重写。

### Q5. 找出以下程序中的错误：

```java
class ThreadDemo implements Runnable
{
public void run(Thread thrd)
{
for(int i=0;i<5;i++)
System.out.println("Hello world");
}
}
public class MyThread
{
public static void main(String ar[])
{
ThreadDemo thrd=new ThreadDemo();
Thread newThread=new Thread(thrd);
newThread.start();
}
}
```

答：前面的程序会生成编译错误，因为未实现 Runnable 接口的 run() 方法。虽然实现了 run() 方法的重载版本，但它不被可运行线程识别。因此，编译器生成错误，指出 ThreadDemo 类中未重写 run() 方法。

### Q6. 找出以下程序中的错误：

```java
public class Test
{
    static Thread x,y;

    public static void main(String ar[])
    {
        y=new Thread()
        {
            public void run()
            {
                try{
                x.wait(); }
                catch(Exception e) {
                System.out.print("3+" );
                }
                System.out.print("4+" );
            }
        };
        x=new Thread(){
        public void run(){
        try
        {y.sleep(2000);}
        catch(Exception e)
        {
        System.out.print("1+" );
        }
        System.out.print("2" + "");
        };
        x.start();
        y.start();
    }
}
```

答：程序不会生成任何错误。它编译成功，并显示 3 4 2 作为输出。

### Q7. 以下程序的输出将是什么？

```java
public class Test
{
    public static void main(String ar[])
    {
        TestDemo t1=new TestDemo()
        {
            public void run()
            {
                System.out.println("Inside Run 3");
            }
        };
        Thread t=new Thread(t1);
        t.start();
    }
}
class TestDemo implements Runnable
{
TestDemo() {
System.out.print("Inside Constructor"+"" );
}
public void run()
{
System.out.print(" Inside Run 1");
}
public void run(String st) {
System.out.print("Inside Run 2");
}
}
```

答：编译并执行前面的程序时，它显示 Inside Constructor Inside Run 3 作为输出。

## 程序

### Q1. 编写一个使用接口计算面积的程序。

答：

```java
interface Cal
{
public int area();
}
class Rectangle implements Cal
{
public int length = 0;
public int breadth = 0;
public int area()
{
return length * breadth;
}
}
class Square implements Cal
{
public int length = 0;
public int breadth = 0;
public int area()
{
length = breadth;
return length * breadth;
}
}
public class Program1
{
public static void main(String s[])
{
System.out.print("Calculating area of rectangle:");
Rectangle ob1 = new Rectangle();
ob1.length = 5;
ob1.breadth = 7;
System.out.println(ob1.area());
System.out.print("Calculating area of square:");
Square ob2 = new Square();
ob2.length = 5;
ob2.breadth = 7;
System.out.println(ob2.area());
}
}
```

执行：

```
D:\code\chapter 5>javac Program1.java
D:\code\chapter 5>java Program1
```

输出：

计算矩形面积：35
计算正方形面积：49

### Q2. 编写一个演示接口扩展的程序。

答：

```java
interface One
{
 public void mesg1();
}
interface Two extends One
{
 public void mesg2();
}
class Test implements Two
{
 public void mesg1()
 {
 System.out.println("Executing superInterface");
 }
 public void mesg2()
 {
 System.out.println("Now Executing SubInterface");
 }
 public static void main(String s[])
 {
 Test obj = new Test();
 System.out.println("Extending Interfaces:");
 obj.mesg1();
 obj.mesg2();
 }
}
```

执行：

```
D:\code\chapter 5>javac Test.java
D:\code\chapter 5>java Test
```

输出：

扩展接口：
执行 SuperInterface
执行 SubInterface

### Q3. 编写一个实现接口变量的程序。
答。

```java
interface Constants
{
 double PI = 3.14;
}
public class Client implements Constants
{
 public static void main(String s[])
 {
 double radius = 10;
 System.out.println("Calculating Area: " + PI * radius * radius);
 }
}
```

执行：

```
D:\code\chapter 5>javac Client.java
D:\code\chapter 5>java Client
```

输出：

计算面积：314.0

### Q4. 编写一个演示 import 语句用法的程序。
答。

```java
import java.util.Date;
public class Program4
{
 public static void main(String ar[])
 {
 Date dt=new Date();
 System.out.println("Today is "+dt );
 }
}
```

执行：

```
D:\code\chapter 5>javac Program4.java
D:\code\chapter 5>java Program4
```

输出：

今天是 Mon Oct 24 11:18:04 IST 2011

### Q5. 编写一个创建 com.kogent 包的程序。

```java
package com.kogent;
public class Program5
{
    public static void main(String ar[])
    {
        System.out.println("Package com.kogent created");
    }
}
```

执行：

```
D:\code\chapter 5>javac -d . Program5.java
D:\code\chapter 5>java com.kogent.Program5
```

输出：

已创建包 com.kogent

# A 使用 GUI

到目前为止，你已经学习了基于控制台的 Java 程序。在当今场景中，与基于控制台的应用程序相比，人们更喜欢基于图形用户界面 (GUI) 的应用程序，因为它们提供了更具交互性的用户界面。基于 GUI 的应用程序是用户通过各种组件（如文本字段和按钮）进行交互的应用程序。Java 提供了抽象窗口工具包 (AWT) 和 Swing 应用程序接口 (API) 来创建交互式基于 GUI 的应用程序。你可以使用 `java.awt` 和 `javax.swing` 包（包含各种类、接口和方法）来创建基于 GUI 的应用程序。在本附录中，你将探索 java.awt 包的重要类和接口。

在本附录中，你还将学习另一种允许我们与 Web 世界通信的 Java 程序。此类 Java 程序称为小应用程序。小应用程序是用 Java 编程语言编写的基于 Internet 的程序，任何计算机都可以下载。它通常嵌入在网站的 HTML 页面中，并可以在浏览器内执行。用户可以使用其各种设置来个性化小应用程序。例如，你可以插入一个用作菜单的小应用程序，然后可以从此菜单中指定一个选项来加载相应的页面。包含小应用程序的页面可以使用启用 Java 的浏览器（例如 Internet Explorer）来查看。小应用程序可以使用 java.awt 包中的各种类，例如 Graphics、Font 和 Color，来执行各种任务，例如绘制矩形和弧、选择字体以编写消息以及在矩形和弧中填充颜色。`Graphics` 类在小应用程序中创建各种形状，例如线条和矩形。`Color` 类在形状中填充或设置颜色，`Font` 类选择用于在小应用程序中编写文本的字体。让我们从下一节开始学习 AWT。

## A.1 AWT 简介

AWT 是由 API 提供的一种工具包，有助于创建基于 GUI（Windows）的应用程序。AWT API 提供存储在 java.awt 包中的各种类，以在应用程序中创建 GUI 组件。使用 `java.awt` 包，你可以创建和显示按钮、标签、复选框、文本字段以及希望在 Windows 应用程序中显示的其他用户界面组件。表 1 列出了 java.awt 包中提供的有助于创建基于 GUI 的应用程序的值得注意的类：

表 1：解释 AWT 包的值得注意的类

| 类 | 描述 |
| :--- | :--- |
| Component | 作为各种 AWT 组件（如按钮和复选框）的抽象超类。 |
| Container | 包含 AWT 组件，如按钮和复选框。 |





### 表 1：解释 AWT 包中值得注意的类

| 类 | 描述 |
| --- | --- |
| Panel | 为 Windows 应用程序创建一个面板。 |
| Window | 提供 Windows 应用程序可以附加其他组件（包括其他面板）的容器。Window 类是 Container 类的子类。 |
| Frame | 为 Windows 应用程序创建一个框架。 |

现在，让我们在以下小节中更详细地描述这些类。

### 探索 Component 类

Component 类是 java.awt 包的基类，所有可视组件均基于此类。例如，Button 类直接派生自 Component 类。Component 类包含许多用于创建基于 GUI 的应用程序的方法。表 2 列出了 Component 类中可用的值得注意的方法：

### 表 2：讨论 Component 类中值得注意的方法

| 方法 | 描述 |
| --- | --- |
| Font getFont() | 返回组件文本的字体。 |
| void setFont(Font ft) | 为组件文本设置指定字体。 |
| Color getForeground() | 返回组件的前景色。 |
| void setForeground(Color c) | 设置组件的前景色。 |
| Color getBackground() | 返回组件的背景色。 |
| void setBackground(Color c) | 设置组件的背景色。 |
| String getName() | 返回组件的名称。 |
| void setName(String name) | 为组件设置新名称。 |
| int getHeight() | 以整数值返回组件的高度（像素）。 |
| int getWidth() | 以整数值返回组件的宽度（像素）。 |
| Dimension getSize() | 返回组件的大小。 |
| int getX() | 返回组件的当前 x 坐标。 |
| int getY() | 返回组件的当前 y 坐标。 |
| Point getLocation() | 以点的形式返回组件的位置。 |
| void setLocation(int x, int y) | 根据指定的 x 和 y 坐标，将组件设置在新位置。 |
| void setSize(int width, int height) | 根据指定的宽度和高度设置组件大小。 |
| void setVisible(boolean b) | 设置组件的可见性，即如果参数 b 设置为 true，则组件可见；否则，它被隐藏。 |

| 方法 | 描述 |
| --- | --- |
| void setEnabled(boolean b) | 如果参数 b 设置为 true，则启用组件；否则，组件被禁用。 |
| void setBounds(int x, int y, int w, int h) | 在矩形边界内设置组件。setBounds() 方法的 x 和 y 参数设置矩形的 x 和 y 坐标，w 和 h 参数设置宽度和高度。 |

接下来，让我们讨论 Container 类。

### 探索 Container 类

通用 AWT 容器对象是包含其他 AWT 组件的组件。添加到容器中的组件会在列表中跟踪。列表的顺序定义了容器内组件的前后堆叠顺序。当组件添加到容器中且 add() 方法中未指定索引时，要在指定位置追加组件，它会被添加到列表末尾。Container 类是一个抽象类，无法实例化，其某些方法必须由其子类实现。表 3 列出了 Container 类的值得注意的方法：

| 方法 | 描述 |
| --- | --- |
| Component add(Component comp) | 将作为参数传递的组件追加到容器末尾。 |
| Component add(Component comp, int index) | 将作为参数传递的组件追加到容器中的指定位置。 |
| Component getComponent(int x, int y) | 检索具有 x 和 y 坐标的组件。 |
| void remove(int index) | 从容器中删除由索引指定的组件。 |
| LayoutManager getLayout() | 获取容器的布局管理器。 |
| void setFont(Font f) | 设置容器文本的字体。 |
| void setLayout(LayoutManager l) | 设置容器的布局。 |
| void update(Graphics g) | 更新容器。 |

让我们在以下小节中讨论 Panel、Window 和 Frame 类。

### 探索 Panel 类

Panel 类是 Container 类的子类，也是 Applet 类的父类。面板充当附加其他组件或面板的容器。您可以向面板窗口添加标题栏、菜单栏或边框。当小程序的屏幕输出在浏览器中显示时，屏幕输出会出现在应用程序中提供的 Panel 对象上。此外，由于没有标题栏、菜单栏或边框，因此当小程序在浏览器中运行时，您看不到这些项目。但是，当使用小程序查看器运行小程序时，小程序查看器会显示标题栏和边框。您可以使用 add() 方法将按钮和复选框等其他组件添加到 Panel 对象。添加这些组件后，您可以使用 Component 类的各种方法（例如 setLocation()、setSize() 或 setBounds()）对其进行定位和调整大小。

### 探索 Window 类

Window 类是 Container 类的子类。Window 类的对象是没有菜单栏或边框的顶级窗口。WindowAdapter 类或 WindowListener 接口响应 Window 对象的事件，例如 WINDOW_OPENED 和 WINDOW_CLOSED。您应该创建 Frame 类的对象，而不是创建 Window 类的实例。Frame 类是 Window 类的子类，Frame 类对象提供带有标题栏的普通窗口。

### 探索 Frame 类

由于 Frame 类是 Window 类的子类且包含标题栏和边框，因此当您在小程序中创建 Frame 类的对象时，执行期间会显示一条警告消息。

框架窗口的默认布局是 BorderLayout。框架窗口会生成事件，例如 WINDOW_OPENED、WINDOW_CLOSED、WINDOW_ACTIVATED 和 WINDOW_DEACTIVATED。

既然您已熟悉 java.awt 包中的各种类，让我们学习如何创建框架窗口并设置其各种属性以显示、隐藏和关闭窗口。

## A.2 使用 AWT 框架

在本节中，您将学习如何使用 AWT API 创建框架窗口。根据用户的要求，Windows 应用程序可能包含多个组件，例如窗口、文本框、复选框和按钮。所有这些 AWT 组件都可以添加到窗口中。

现在，让我们使用 java.awt 包在 Windows 应用程序中创建一个框架。为此，将执行以下高级步骤：

- 创建 Frame 窗口
- 隐藏和显示 Frame 窗口
- 设置 Frame 窗口的标题
- 关闭 Frame 窗口

现在，让我们逐一执行这些步骤。

### 创建 Frame 窗口

框架窗口是通过扩展 Frame 类的功能来创建的。此窗口具有标题栏、菜单栏、边框以及调整大小选项（例如最小化、最大化和关闭）。但是，在创建框架窗口之前，让我们先列出有助于创建框架窗口的 Frame 类值得注意的构造函数，如表 4 所示：

| 构造函数 | 描述 |
| --- | --- |
| Frame() | 创建不带标题的框架窗口。 |
| Frame(String str) | 创建带有指定标题的框架窗口。 |

表 5 列出了 Frame 类的值得注意的方法：

| 方法 | 描述 |
| --- | --- |
| String getTitle() | 返回框架窗口的标题。 |
| boolean isResizable() | 如果框架窗口可调整大小，则返回 true；否则，该方法返回 false。默认情况下，所有框架窗口均可调整大小。 |
| void setSize(int w, int h) | 根据传递的参数为框架窗口指定新大小。 |
| void remove(MenuComponent m) | 从框架窗口中删除指定的菜单组件。 |
| void setMenuBar(MenuBar m) | 为框架窗口设置菜单栏。 |
| void setResizable(boolean resize) | 根据 resize 参数将值设置为 true 或 false。如果参数设置为 true，则用户可以调整框架窗口的大小；否则，则不能。 |
| void setTitle(String str) | 为框架窗口设置标题。 |
| void setVisible(boolean vb) | 根据 vb 参数将值设置为 true 或 false。如果 vb 参数设置为 true，则框架窗口可见；否则，不可见。 |

清单 1 显示了在 DemoFrame.java 文件中创建框架窗口（您可以在 CD 的 codeAppendix A 文件夹中找到 DemoFrame.java 文件）：

### 清单 1：创建框架窗口

```
import java.awt.*;
class DemoFrame extends Frame
{
   public static void main (String args[]) {
      DemoFrame f = new DemoFrame();
      f.setSize (300,300);
   }
}
```

在清单 1 中，首先导入 java.awt 包以使用其类和方法，然后创建 DemoFrame 类，该类扩展 Frame 类以使用其功能。在 main() 方法中，您创建 DemoFrame 类的对象，并使用 setSize() 方法设置框架窗口的大小。图 1 显示了清单 1 的输出：



![](img/f9857ae7ef08568f471b41c07cb64954_323_0.png)

### 图 1：执行 DemoFrame 类

图 1 显示程序已成功编译并运行，这意味着框架窗口已成功创建。然而问题是，如果窗口已成功创建，那为什么你无法查看它？答案将在下一节中给出。

### 隐藏和显示框架窗口

在上一节中，你创建了一个框架窗口，但未查看它。这样做的原因是你未使用显示框架窗口所需的方法。你必须使用 setVisible() 方法来显示或隐藏框架窗口。如果 setVisible() 方法设置为 true，则框架窗口可见；否则，它被隐藏。清单 2 展示了使用 setVisible() 方法显示框架窗口（你可以在 CD 的 code/Appendix A 文件夹中找到 DemoFrame1.java 文件）：

- 清单 2：显示框架窗口的程序

```
import java.awt.*;
class DemoFrame1 extends Frame
{
    public static void main(String args[])
    {
        DemoFrame1 f = new DemoFrame1();
        f.setSize(300, 300);
        f.setVisible(true); // making the window visible
    }
}
```

清单 2 与清单 1 类似，只是类已从 DemoFrame 改为 DemoFrame1，并包含用于显示框架窗口的 setVisible() 方法。当你编译并执行 DemoFrame1 类时，输出如图 2 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_323_1.png)

### 图 2：显示空白框架窗口

图 2 显示了你在清单 2 中创建的框架窗口。在此图中，你可以看到窗口右上角的调整大小按钮。在三个调整大小按钮中，最小化和最大化按钮处于激活状态，而关闭按钮处于非激活状态。你可以通过使用本章后面将讨论的 WindowListener 接口来激活关闭按钮。不过，你现在可以同时按下 CTRL 和 C 键来关闭框架窗口。这将带你返回命令提示符并关闭框架窗口。让我们在下一小节中学习如何为框架窗口设置标题。

### 设置框架窗口的标题

框架窗口的标题可以通过在实例化 Frame 对象时指定字符串，或使用 setTitle() 方法来设置。清单 3 展示了 DemoFrame2.java 文件，说明如何通过 Frame 类构造函数设置框架窗口的标题（你可以在 CD 的 code/Appendix A 文件夹中找到 DemoFrame2.java 文件）：

- 清单 3：通过构造函数设置窗口标题

```
import java.awt.*;
class DemoFrame2 extends Frame
{
    DemoFrame2(String str)
    {
        super(str);
    }
    public static void main(String args[])
    {
        DemoFrame2 f = new DemoFrame2("This is a Frame window");
        f.setSize(300, 300);
        f.setVisible(true);
    }
}
```

在清单 3 中，你创建了一个名为 DemoFrame2 的类，其中调用了 Frame 类的构造函数。Frame 类的构造函数接受 String 类型的 str 参数。在 main() 方法中，你在实例化 Frame 对象 f 时传递了 String 作为参数。图 3 显示了框架窗口的标题：

![](img/f9857ae7ef08568f471b41c07cb64954_324_0.png)

### 图 3：显示带标题的空白窗口

这样一来，你就可以为框架窗口设置标题。设置框架窗口标题的另一种方法是使用 setTitle() 方法。清单 4 展示了使用 setTitle() 方法设置窗口标题的 DemoFrame3 类（你可以在 CD 的 code/Appendix A 文件夹中找到 DemoFrame3.java 文件）：

- 清单 4：使用 setTitle() 方法

```
import java.awt.*;
class DemoFrame3 extends Frame
{
    public static void main(String args[])
    {
        DemoFrame3 f = new DemoFrame3();
        f.setSize(300, 300);
        f.setVisible(true);
        f.setTitle("You can also set the title using setTitle() ");
    }
}
```

清单 4 与清单 2 类似，区别在于在清单 4 中，你使用 setTitle() 方法设置框架窗口的标题。在 setTitle() 方法中，你传递一个字符串，该字符串将显示为框架窗口的标题。图 4 显示了清单 4 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_325_0.png)

### 图 4：显示在空白窗口中设置的标题

在图 4 中，setTitle() 方法中传递的字符串将显示为框架窗口的标题。

接下来，让我们学习如何关闭框架窗口。

### 关闭框架窗口

要通过单击右上角的关闭按钮来关闭框架窗口，你需要使用 WindowListener 接口的 windowClosing() 方法，如清单 5 所示（你可以在 CD 的 code/Appendix A 文件夹中找到 CloseDemo.java 文件）：

- 清单 5：关闭框架窗口

```
import java.awt.*;
import java.awt.event.*;
class CloseDemo extends Frame {
    CloseDemo(String str) {
        super(str);
    }
    public static void main(String args[]) {
        CloseDemo cd = new CloseDemo("Closing the Frame window");
        cd.setSize(300, 300);
        cd.setVisible(true);
        cd.addWindowListener(new Demo());
    }
}
class Demo extends WindowAdapter
{
    public void windowClosing(WindowEvent e) {
        System.exit(0);
    }
}
```

在清单 5 中，你导入了 java.awt.event 包以及 java.awt 包，以使用这两个包中的类和方法。在此清单中，CloseDemo 类扩展 Frame 类以使用其功能，setSize() 方法设置框架窗口的大小。setVisible() 方法随后设置框架窗口的可见性。你已将框架窗口的可见性设置为 true。Demo 类的引用作为参数传递给 addWindowListener() 方法，这有助于关闭窗口。Demo 类扩展 WindowAdapter，它是 WindowListener 接口的适配器类。此外，windowClosing() 方法用于在用户单击框架窗口上的叉号（X）按钮时关闭框架窗口。

> 适配器类提供了监听器接口中包含的所有方法的实现。

图 5 显示了清单 5 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_326_0.png)

### 图 5：关闭空白框架窗口

现在，单击框架窗口右上角的叉号（X）按钮将关闭窗口并将我们带回命令提示符屏幕。

在清单 5 中，请注意，你已创建另一个名为 Demo 的类，其引用在 addWindowListener() 方法中传递以关闭框架窗口。这也可以在不创建 Demo 类的情况下完成。换句话说，你可以在不创建另一个类的情况下关闭框架窗口。要做到这一点，请使用以下代码片段：

```
cd.addWindowListener(new WindowAdapter()
{
public void windowClosing(WindowEvent e)
{
System.exit(0);
}
});
```

在前面的代码片段中，cd 是 CloseDemo 类的对象，用于调用 WindowListener 接口的 addWindowListener() 方法。在前面的代码片段中，你未创建单独的类来扩展 WindowAdapter 类。但是，要使用 WindowAdapter 类的功能，你使用 new 关键字创建此类的对象。然后，你使用 WindowAdapter 接口的 windowClosing() 方法来关闭窗口。

> 由于你已创建 WindowAdapter 类的对象，这意味着在 CloseDemo 类内部为 WindowAdapter 类分配了一个内部名称。这种内部类称为匿名内部类。

现在，创建一个名为 CloseDemo1 的单独类，包含前面代码片段和清单 5 中提供的代码。清单 6 显示了 CloseDemo1 类的代码（你可以在 CD 的 code/Appendix A 文件夹中找到 CloseDemo1.java 文件）：

### 清单 6：实现 addWindowListener() 方法

```
import java.awt.*;
import java.awt.event.*;
class CloseDemo1 extends Frame
{
    CloseDemo1(String str)
    {
        super(str);
    }
    public static void main(String args[])
    {
        CloseDemo1 cd = new CloseDemo1("Closing the Frame window");
        cd.setSize(300, 300);
        cd.setVisible(true);
        cd.addWindowListener(new WindowAdapter()
        {
            public void windowClosing(WindowEvent e)
            {
                System.exit(0);
            }
        });
    }
}
```

清单 6 的输出与清单 5 的输出相同，区别在于单击最右侧的（X）按钮时会关闭框架窗口。

在 Java 中，你可以在框架窗口中添加标签、按钮、文本框和复选框等组件。这些组件允许用户与应用程序进行交互。最



常用组件是推按钮。框架窗口的外观由框架窗口中包含的组件的组合以及布局管理器决定，布局管理器用于定位框架窗口中包含的组件。在此，你将讨论如何在框架窗口中添加以下 AWT 组件：

- 推按钮
- 标签和文本字段
- 复选框和单选按钮
- 选择列表
- 列表
- 滚动条
- 文本区域

这些组件是 Component 类的子类。现在，让我们在下一小节中讨论每个组件的实现。

### 处理推按钮

Button 类用于在框架窗口中创建和添加推按钮，这些按钮可用于执行特定功能，例如按下按钮时计算两个数字的和或更改框架窗口的背景颜色。

表 6 列出了 Button 类的构造函数：

| 构造函数 | 描述 |
|---|---|
| Button() | 构造一个没有标签的按钮。 |
| Button(String str) | 构造一个带有特定标签的按钮。 |

表 7 列出了 Button 类的重要方法：

| 方法 | 描述 |
|---|---|
| String getLabel() | 返回按钮的标签。 |
| void setLabel(String str) | 将指定字符串设置为按钮标签。 |
| void addActionListener(ActionListener al) | 将指定监听器添加到组件以接收来自按钮的事件。 |
| void removeActionListener(ActionListener al) | 从组件中删除操作监听器，使其不再接收来自按钮的事件。 |
| String getActionCommand() | 返回由按钮引起的事件的命令。 |
| void setActionCommand(String command) | 为由按钮引起的事件的操作设置命令名称。 |

现在，让我们创建一个名为 ButtonDemo 的简单类，它展示了如何在框架窗口中添加推按钮。ButtonDemo 类还处理按钮的事件，例如单击按钮。清单 7 显示了 ButtonDemo 类（你可以在 CD 的 code\Appendix A 文件夹中找到 ButtonDemo.java 文件）。

- 清单 7：向框架窗口添加按钮

```
import java.awt.*;
import java.awt.event.*;

class ButtonDemo extends Frame implements ActionListener
{
//Declaring buttons
private Button b1;
private Button b2;
ButtonDemo()
{
this.setLayout(null);// setting layout to null
//Instantiating Buttons
b1 = new Button("pink");
b2 = new Button("Blue");
//adding buttons to the frame
add(b1);
add(b2);
//setting labels for button
b1.setLabel("Pink Background");
b2.setLabel("Blue Background");
b1.setBounds(100, 200, 100, 40);
b2.setBounds(300, 200, 100, 40);
//handling button events
b1.addActionListener(this);
b1.setActionCommand("pink");
b2.addActionListener(this);
//setting second button disabled
b2.setEnabled(false);
}

public void actionPerformed(ActionEvent e)
{
String action;
action = e.getActionCommand();
if(action.equals("pink"))
{
setBackground(Color.pink);
b1.setEnabled(false);
b2.setEnabled(true);
}
else if(action.equals("Blue Background"))
{
setBackground(Color.blue);
b1.setEnabled(true);
b2.setEnabled(false);
}
}
public static void main(String args[])
{
ButtonDemo c = new ButtonDemo();
c.setTitle("Adding Button"); // setting frame title
c.setSize(300,300); // setting frame size
c.setVisible(true);
//Handling closing of window
c.addWindowListener(new WindowAdapter(){
public void windowClosing(WindowEvent e)
System.exit(0);
}); } }
}
```

在清单 7 中，除了 java.awt 包之外，还导入了 java.awt.event 包以使用它们的类和方法。ButtonDemo 类扩展 Frame 类并实现 ActionListener 接口。在 ButtonDemo 类中，创建了两个按钮 b1 和 b2。当用户单击按钮时，将调用 ButtonDemo 类的 actionPerformed() 方法。框架窗口的背景颜色会根据单击的按钮而更改。图 6 显示了单击 Pink Background 按钮时的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_330_0.png)

图 6：显示单击按钮时执行的操作

单击 Pink Background 按钮时，框架窗口的背景颜色从白色变为粉色。此外，Pink Background 按钮被禁用，Blue Background 按钮被启用。同样，单击 Blue Background 按钮时，背景颜色从粉色变为蓝色，Pink Background 按钮被启用，如图 7 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_331_0.png)

图 7：显示单击按钮时背景颜色的变化

现在，让我们学习如何将标签和文本字段添加到框架窗口中。

### 添加标签和文本字段

标签是恒定文本，通常用于指导用户执行某项操作。例如，在创建电子邮件地址的表单中，你一定遇到过文本 Name，其前面提供了空白空间供你输入姓名。这个 Name 文本称为标签，而空白空间称为文本字段。用于创建标签和文本字段的类分别是 `Label` 和 `TextField`。表 8 列出了 `Label` 类的构造函数：

| 构造函数 | 描述 |
|---|---|
| `Label()` | 构造一个空标签。 |
| `Label(String str)` | 构造一个带有指定文本的标签。 |
| `Label(String str, int alignment)` | 构造一个带有指定字符串 str 的标签，该标签根据某些对齐常数（如 RIGHT、LEFT 或 CENTER）进行对齐。对齐常数与类名一起使用，例如 `Label.Right`。 |

表 9 列出了 `Label` 类的重要方法：

| 方法 | 描述 |
|---|---|
| `String getText()` | 返回标签的文本。 |
| `void setText(String str)` | 将指定字符串设置为标签的文本。 |
| `void setAlignment(int Alignment)` | 将标签设置为指定的对齐方式。 |
| `int getAlignment()` | 返回标签的当前对齐方式。 |

表 10 列出了 `TextField` 类的构造函数：

| 构造函数 | 描述 |
| :--- | :--- |
| `TextField()` | 构造一个空文本字段。 |
| `TextField(String str)` | 构造一个带有指定文本的文本字段。 |
| `TextField(int col)` | 构造一个带有指定列数的文本字段。列数表示可以在文本字段中输入的最大字符数。 |
| `TextField(String str, int col)` | 构造一个带有指定文本和列数的文本字段。 |

表 11 列出了 `TextField` 类的重要方法：

| 方法 | 描述 |
| :--- | :--- |
| `String getText()` | 从文本字段中检索文本。 |
| `void setText(String str)` | 将指定字符串设置在文本字段中。 |
| `void addActionListener(ActionListener al)` | 将指定监听器添加到组件以接收事件。 |
| `void removeActionListener(ActionListener al)` | 从组件中删除操作监听器，使其不再接收事件。 |
| `void setEchoChar(char c)` | 使用指定字符隐藏在文本字段中键入的文本。当你不想向用户显示文本时使用此方法。例如，你一定注意到，每次登录电子邮件帐户时，输入的密码都以不同的格式显示，例如 *。 |
| `void setColumns(int col)` | 在文本字段中设置指定的列数。 |
| `int getColumns()` | 返回文本字段中的列数。 |

现在，让我们创建一个包含标签和文本字段的简单框架窗口。清单 8 显示了 `LabelTextDemo` 类，它解释了如何在框架窗口中添加标签和文本字段（你可以在 CD 的 code/Appendix A 文件夹中找到 `LabelTextDemo.java` 文件）：

- 清单 8：添加标签和文本字段

```java
import java.awt.*;
import java.awt.event.*;
class LabelTextDemo extends Frame
{
    Label lab;
    TextField t1;
```





```java
LabelTextDemo()
{
    this.setLayout (null);
    lab = new Label ("Name");
    lab.setBounds (60, 60, 50, 50);
    tf = new TextField (30);
    tf.setBounds (130, 75, 120, 20);
    this.add (lab);
    this.add (tf);
    addWindowListener (new WindowAdapter()
    {
        public void windowClosing (WindowEvent e)
        {
            System.exit (0);
        }
    });
}
public static void main (String args [])
{
    LabelTextDemo c = new LabelTextDemo ();
    c.setTitle ("Adding Label and Text field ");
    // Setting the frame title
    c.setSize (300,300);// setting the frame size
    c.setVisible (true);
}
```

在清单8中，创建了一个名为 LabelTextDemo 的类，它扩展了 Frame 类以使用其功能。在这个类中，你首先创建 Label 和 TextField 类的对象，方式与在清单7中创建 Button 类对象的方式相似，然后创建 LabelTextDemo 类的构造函数。

你已在 LabelTextDemo 类构造函数中为对象分配了内存，并设置了帧窗口的尺寸。然后通过使用 add() 方法将对象添加到帧窗口中。清单8的输出如图8所示：

![](img/f9857ae7ef08568f471b41c07cb64954_333_0.png)

### 图8：显示标签和文本字段

图8显示了帧窗口中的标签和文本框。让我们在下一节中学习如何添加复选框和单选按钮。

### 添加复选框和单选按钮

复选框是一个方形框，用于向用户显示一个选项。当用户选择复选框时，会出现某种视觉指示（例如对勾标记），以指明复选框已被选中。如果再次选择复选框，则复选框将被取消选中。

相比之下，单选按钮是一个圆形按钮，在给定的单选按钮组中只能选择一个单选按钮，而复选框则可以一次选择多个。单选按钮是通过将复选框添加到复选框组中来创建的。用于创建单选按钮的类称为 CheckboxGroup 类，而用于创建复选框的类是 Checkbox 类。表12列出了 Checkbox 类的值得注意的构造函数：

| 构造函数 | 说明 |
|---|---|
| Checkbox() | 构建一个没有标签的复选框。 |
| Checkbox(String str) | 构建一个带有指定标签的复选框。 |
| Checkbox(String str, boolean state) | 构建一个带有指定标签的复选框，并设置其状态，即如果状态设置为 true，则复选框被选中；否则，它未被选中。 |

表13列出了 Checkbox 类的值得注意的方法：

| 方法 | 说明 |
|---|---|
| boolean getState() | 如果复选框处于选中状态，则返回 true；否则返回 false。 |
| void setState(boolean state) | 将复选框的状态设置为 true 或 false。 |
| void addItemListener(ActionListener al) | 将指定的项监听器添加到复选框组件以接收项事件。 |
| void removeItemListener(ActionListener el) | 从复选框组件中移除项监听器，使其不再接收事件。 |
| String getLabel() | 返回复选框的标签。 |
| Object[] getSelectedObjects() | 返回长度为 1 的数组，如果复选框被选中，则包含复选框标签；如果未选中，则返回 null。 |

CheckboxGroup 类只有一个构造函数 CheckboxGroup()，不带任何参数。表14列出了 CheckboxGroup 类的值得注意的方法：

| 方法 | 说明 |
| :--- | :--- |
| Checkbox getSelectedCheckbox() | 返回当前选中的复选框。 |
| void setSelectedCheckbox(Checkbox box) | 设置复选框组中当前选中的复选框。 |

现在，让我们创建一个包含复选框和单选按钮的简单帧窗口。清单9展示了如何将复选框和单选按钮添加到帧窗口中（你可以在光盘的 code\Appendix A 文件夹中找到 CheckRadioDemo.java 文件）：

### 清单9：添加复选框和单选按钮

```java
import java.awt.*;
import java.awt.event.*;
class CheckRadioDemo extends Frame
{
 Label lab1, lab2;
 CheckboxGroup cb;
 Checkbox c1, c2, c3, c4;
 CheckRadioDemo ()
 {
 this.setLayout (null);
 lab1 = new Label ("gender");
 lab1.setBounds (60, 100, 50, 50);
 lab2 = new Label ("Items:");
 lab2.setBounds (60, 140, 50, 50);
 cb = new CheckboxGroup();
 c1 = new Checkbox ("Male", cb, true); /* passing cb object to
 checkbox class to make it radiobutton */
 c1.setBounds (130, 115, 60, 20);
 c2 = new Checkbox ("Female", cb,false);/* passing cb object to
 checkbox class to make it radiobutton */
 c2.setBounds (200, 115, 80, 20);
 c3 = new Checkbox ("Pen");
 c3.setBounds (130, 155, 50, 20);
 c4 = new Checkbox ("Book");
 c4.setBounds (200, 155, 50, 20);
 this.add (lab1);
 this.add (lab2);
 this.add (c1);
 this.add (c2);
 this.add (c3);
 this.add (c4);
 addWindowListener (new WindowAdapter()
 {
 public void windowClosing (WindowEvent e)
 { System.exit (0);
 }
 });
 }
}
```

```java
public static void main (String args [])
{
   CheckRadioDemo c = new CheckRadioDemo ();
   c.setTitle ("Adding Radio button and check box");
   c.setSize (300,300);
   c.setVisible (true);
}
```

在清单9中，你创建了一个名为 CheckRadioDemo 的类，它扩展了 Frame 类以使用该类的方法。在 CheckRadioDemo 类中，你首先创建 Label、CheckboxGroup 和 Checkbox 类的对象，然后创建 CheckRadioDemo 类的构造函数。

在构造函数中，为对象分配内存，并将 CheckboxGroup 对象传递给 c1 和 c2 Checkbox 对象以创建单选按钮。然后通过使用 add() 方法将对象添加到帧窗口中。清单9的输出如图9所示：

![](img/f9857ae7ef08568f471b41c07cb64954_336_0.png)

### 图9：在帧窗口中显示单选按钮和复选框

图9显示了帧窗口中的一组单选按钮和复选框。

- 处理选项列表

Choice 类帮助你创建下拉列表。该类只有一个构造函数 Choice()，用于创建一个空的选项列表。表15列出了 Choice 类的值得注意的方法：

| 方法 | 说明 |
| :--- | :--- |
| void add(String item) | 将项添加到选项组件。 |
| void addItemListener(ActionListener al) | 将指定的项监听器添加到选项组件以接收事件。 |
| void removeItemListener(ActionListener al) | 从选项组件中移除项监听器，使其不再接收项事件。 |
| `int getItemCount()` | 返回选项组件中的项数。 |
| `String getItem(int index)` | 返回选项组件中给定索引处的字符串。 |
| `int getSelectedIndex()` | 返回当前选中项的索引，如果未选中任何项，则返回 -1。 |
| `void insert(String item, int index)` | 在选项组件的指定索引处添加指定项。 |
| `void remove(int index)` | 从选项组件的指定索引处删除一项。 |
| `void remove(String item)` | 从选项组件中删除指定项的第一个出现项。 |

现在，让我们创建一个简单的程序来理解 Choice 类的用法。清单10展示了 ChoiceDemo 类，说明如何使用 Choice 类添加下拉列表（你可以在光盘的 code\Appendix A 文件夹中找到 ChoiceDemo.java 文件）：

### 清单10：创建下拉列表

```java
import java.awt.*;
import java.awt.event.*;
import java.awt.Choice;
class ChoiceDemo extends Frame implements ItemListener
{
    Label lab;
    Choice ch;
    ChoiceDemo()
    {
        this.setLayout (null);
        lab = new Label ("color");
        lab.setBounds (60, 130, 50, 50);
        ch = new Choice ();
        ch.add ("Red");
        ch.add ("Blue");
        ch.add ("Pink");
        ch.add ("White");
        ch.setBounds(130, 145, 100, 20);
        ch.addItemListener(this);
        this.add (lab);
        this.add (ch);
        addWindowListener (new WindowAdapter()
        {
            public void windowClosing (WindowEvent e)
            {
            System.exit (0);
            }
        });
    }
    public static void main (String args [])
    {
        ChoiceDemo c = new ChoiceDemo ();
    }
```





```java
c.setTitle ("Creating Pop-up choice menu");
c.setSize (350,350);
c.setVisible (true);
}
public void itemStateChanged(ItemEvent ie)
{
    int s;
    s = ch.getSelectedIndex();
    if(s == 0)
    {
        setBackground(Color.red);
        lab.setBackground(Color.red);
    }
    else if(s == 1)
    {
        setBackground(Color.blue);
        lab.setBackground(Color.blue);
    }
    else if(s == 2)
    {
        setBackground(Color.pink);
        lab.setBackground(Color.pink);
    }
    else if(s == 3)
    {
        setBackground(Color.white);
        lab.setBackground(Color.white);
    }
}
```

清单 10 创建一个名为 ChoiceDemo 的类，该类扩展 Frame 类并实现 ItemListener 接口以使用其功能。在 ChoiceDemo 类中，你首先创建 Label 和 Choice 类的对象，然后创建 ChoiceDemo 类的构造函数。

在构造函数中，你首先为对象分配内存，然后使用 add() 方法将这些对象添加到框架窗口。itemStateChanged() 方法跟踪下拉列表中选定的项目，并相应地更改框架窗口的背景颜色。图 10 显示了当用户从下拉列表中选择粉色时清单 10 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_338_0.png)

图 10：在框架窗口上显示 Choice 列表

图 10 显示，当从下拉列表中选择 Pink 项目时，框架窗口的背景颜色会更改为粉色。

### 处理列表

List 组件显示一个可滚动的文本项目列表。你可以设置列表的选择类型，以便用户可以选择单个或多个项目。表 16 列出了 List 类的值得注意的构造函数：

| 构造函数 | 描述 |
| :--- | :--- |
| List() | 构造一个新的可滚动列表。 |
| List(int rows) | 构造一个带有指定可见行数的新可滚动列表。 |
| List(int rows, boolean multipleMode) | 构造一个新的可滚动列表以显示指定的行数。 |

表 17 列出了 List 类的值得注意的方法：

| 方法 | 描述 |
| :--- | :--- |
| void add(String item) | 将指定项添加到可滚动列表的末尾。 |
| void add(String item, int index) | 在指定索引处添加指定项。 |
| void addActionListener(ActionListener l) | 将指定的操作监听器添加到列表以处理操作事件。 |
| void addItemListener(ItemListener l) | 将指定的项监听器添加到列表以处理项事件。 |
| String getItem(int index) | 返回作为参数传递的指定索引值关联的项。 |
| String[] getItems() | 返回列表中的所有项。 |
| void select(int index) | 选择作为参数传递的指定索引值关联的项。 |

清单 11 显示了 ListDemo.java 文件，演示了如何创建列表并将其添加到框架窗口（你可以在 CD 的 code/Appendix A 文件夹中找到 ListDemo.java 文件）：

### 清单 11：将列表添加到框架窗口

```
import java.awt.*;
import java.awt.event.*;
class ListDemo extends Frame implements ItemListener
{
    List l;
    Label lab;

    ListDemo()
    {
        this.setLayout( null );
        lab = new Label( "color" );
        lab.setBounds( 60, 130, 50, 50 );
        add( lab );
        l.add( "red" );
        l.add( "blue" );
        l.add( "pink" );
        l.add( "white" );
        l.addItemListener( this );
        l.setBounds( 130, 145, 100, 50 );
        add( l );
        add( b );
        addWindowListener( new WindowAdapter()
        {
            public void windowClosing ( WindowEvent e )
            {
                System.exit( 0 );
            }
        } );
    }

    public void itemStateChanged( ItemEvent ie )
    {
        int s;
        s = l.getSelectedIndex();
        if( s == 0 )
        {
            setBackground( Color.red );
            lab.setBackground( Color.red );
        }
        else if( s == 1 )
        {
            setBackground( Color.blue );
            lab.setBackground( Color.blue );
        }
        else if( s == 2 )
        {
            setBackground( Color.pink );
            lab.setBackground( Color.pink );
        }
        else if( s == 3 )
        {
            setBackground( Color.white );
            lab.setBackground( Color.white );
        }
    }

    public static void main( String args[] )
    {
        ListDemo d = new ListDemo();
        d.setTitle( "Creating List" );
        d.setSize( 350, 350 );
        d.setVisible( true );
    }
}
```

在清单 11 中，声明了 `ListDemo` 类，它创建一个包含标签和列表的框架窗口。当用户从列表中选择一个选项时，将调用 `itemStateChanged()` 方法。框架窗口的背景颜色会根据所选选项发生变化。图 11 显示了在选择粉色时清单 11 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_341_0.png)

### 图 11：在框架窗口上显示列表

在图 11 中，选择了粉色，框架窗口的背景相应地发生变化。让我们在下一节中学习如何将滚动条添加到框架窗口。

### 添加滚动条

滚动条由箭头（滚动条两端的按钮）、拇指或气泡（你滑动的可滚动框）和轨道（你滑动拇指的滚动条部分）组成。用于创建滚动条的类称为 `Scrollbar` 类。表 18 列出了 `Scrollbar` 类的构造函数：

| 构造函数 | 描述 |
| :--- | :--- |
| `Scrollbar()` | 构造一个新的垂直滚动条。 |
| `Scrollbar(int orientation)` | 构造一个带有给定方向的新滚动条。这里的方向是指滚动条的 `VERTICAL` 或 `HORIZONTAL` 位置。例如，`Scrollbar.VERTICAL` 或 `Scrollbar.HORIZONTAL`。 |
| `Scrollbar(int orientation, int value, int length, int min, int max)` | 构造一个带有给定方向、页面长度、起始值以及最小和最大滚动条值的滚动条。起始值表示滚动条拇指的位置。默认情况下，滚动条拇指出现在水平滚动条的左侧和垂直滚动条的顶部。最小和最大滚动条值分别用于在最小和最大范围内设置滚动条拇指的大小。 |

表 19 列出了 Scrollbar 类的值得注意的方法：

| 方法 | 描述 |
| :--- | :--- |
| `int getValue()` | 返回滚动条的当前值。 |
| `void setValue(int newvalue)` | 为滚动条设置新值。 |
| `int getMaximum()` | 返回滚动条的最大值。 |
| `int getMinimum()` | 返回滚动条的最小值。 |
| `int getOrientation()` | 返回滚动条的方向。 |

清单 12 显示了 ScrollbarDemo.java 文件，演示了如何将滚动条添加到框架窗口（你可以在 CD 的 code/Appendix A 文件夹中找到 ScrollbarDemo.java 文件）：

### 清单 12：添加滚动条

```
import java.awt.*;
import java.awt.event.*;

class ScrollbarDemo extends Frame {
    Scrollbar s1, s2;
    ScrollbarDemo()
    {
        this.setLayout (null);
        s1 = new Scrollbar (Scrollbar.VERTICAL);
        s1.setBounds(330,0,20,350);
        s2 = new Scrollbar (Scrollbar.HORIZONTAL);
        s2.setBounds(0,330,350,20);
        this.add (s1);
        this.add (s2);
        addWindowListener (new WindowAdapter()
        {
            public void windowClosing (WindowEvent e)
            {
                System.exit (0);
            }
        });
    }

    public static void main (String args[])
    {
        ScrollbarDemo c = new ScrollbarDemo ();
        c.setTitle ("Adding Scrollbars");
        c.setSize (350,350);
        c.setVisible (true);
    }
}
```

在清单 12 中，你首先创建 Scrollbar 类的对象，然后创建 ScrollbarDemo 类的构造函数。

在 ScrollbarDemo 类构造函数中，为 Scrollbar 类的对象分配内存并设置滚动条的方向。然后，使用 add() 方法将 Scrollbar 类的对象添加到框架窗口。图 12 显示了清单 12 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_343_0.png)

图 12：在框架窗口中显示添加的滚动条

图 12 显示了框架窗口中的垂直和水平滚动条。

### 添加文本区域

文本区域类似于文本字段，两者之间的唯一区别是文本区域用于获取多行文本框，例如，在在线表单中添加个人详细信息，如联系信息。表 20 列出了 TextArea 类的值得注意的构造函数：

| 构造函数 | 描述 |
|---|---|
| TextArea() | 构造一个新的文本区域。 |
| TextArea(int row, int col) | 构造一个带有特定行数和列数的新文本区域。 |
| TextArea(String str) | 构造一个带有特定字符串的新文本区域。 |

表 21 列出了 TextArea 类的值得注意的方法：

| 方法 | 描述 |
|---|---|
| String getText() | 从文本区域返回文本。 |
| void setText(String text) | 在文本区域中设置指定文本。 |
| void append(String text) | 将特定文本添加到文本区域的当前文本中。 |
| void insert(String text, int position) | 在文本区域的指定位置添加指定文本。 |

清单 13 显示了 TextAreaDemo.java 文件，说明了如何在框架窗口中添加文本区域（你可以在 CD 的 code/Appendix A 文件夹中找到 TextAreaDemo.java 文件）：



### 清单 13：添加文本区域

```
import java.awt.*;
import java.awt.event.*;
class TextAreaDemo extends Frame
{
    TextArea t;
    TextAreaDemo()
    {
        this.setLayout(null);
        t = new TextArea(2, 20);
        t.setBounds(100, 120, 180, 100);
        this.add(t);
        addWindowListener(new WindowAdapter()
        {
            public void windowClosing(WindowEvent e)
            {
                System.exit(0);
            }
        });
    }
    public static void main(String args[])
    {
        TextAreaDemo t = new TextAreaDemo();
        t.setTitle("Adding Text Area");
        t.setSize(350,350);
        t.setVisible(true);
    }
}
```

清单 13 创建一个名为 TextAreaDemo 的类，该类扩展 Frame 类以使用其功能。在 TextAreaDemo 类中，首先创建 TextArea 类的对象 t，然后创建 TextAreaDemo 类的构造函数，在构造函数中为 t 对象分配内存并设置对象的边界。图 13 显示了清单 13 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_344_0.png)

### 图 13：在框架窗口中显示文本区域

图 13 显示在框架窗口中添加了一个文本区域，用户可以在其中输入多行字符串值。让我们在下一节中探讨小程序的概念。

## A.3 小程序概述

小程序是一种基于 Internet 的小型程序，具有图形用户界面（GUI），使用 Java 编程语言编写。小程序设计为在 Web 浏览器内运行，或使用 appletviewer 工具运行，以便用户制作动画图形、播放声音以及设计 GUI 组件，例如文本框、按钮和单选按钮。小程序可以嵌入到网页中；同样，图像也可以嵌入到页面中。包含小程序的页面可以使用支持 Java 的浏览器查看，这样小程序的代码就会从源系统传输到用户系统，并由浏览器的 Java 虚拟机（JVM）执行。

构建 Web 应用程序的动态和静态 Web 页面需要用到小程序。例如，一个 Web 页面显示在网站上发布的考试结果或航空公司应用程序的预订状态。小程序在以下方面很有帮助：

- 小程序可以从指定相对统一资源定位符（URL）的文件加载数据。
- 小程序在 Web 浏览器中显示文档。AppletContext 接口提供 showDocument() 方法，以使用指定 URL 在 Web 浏览器中显示文档。
- 小程序使用 AppletContext 接口的 getApplet() 方法在 Internet 上发送消息。
- 小程序可以使用 java.applet 包的 AudioClip 接口播放声音文件。

要创建小程序（Java 程序），首先需要导入包，例如 java.applet 和 java.awt，并使用 Applet 类扩展用户类。java.applet 包提供用于创建小程序的 Applet 类。java.awt 包提供 Component 类，用于开发用户界面（UI）组件，例如按钮和复选框。该 Component 类具有 paint() 方法，允许在小程序中打印字符串。

在本节中，让我们在小程序的上下文中讨论以下主题：

- 小程序的生命周期
- 比较小程序和应用程序

让我们从小程序的生命周期开始讨论。

## A.4 小程序的生命周期

小程序在 Web 浏览器或小程序窗口中执行。当执行小程序时，它会经历生命周期的四个阶段。这些阶段如下：

- 小程序初始化，首次将小程序加载到内存中
- 小程序开始运行
- 小程序停止运行
- 从内存中卸载或销毁小程序

小程序的生命周期基本上基于 Applet 类的四个方法。通过调用这些方法，Web 浏览器管理小程序的生命周期。构成小程序生命周期的方法如下：

- **init() 方法：** 将小程序加载到内存中。`public void init()` 方法只执行一次，即当小程序首次加载时。当调用 init() 方法时，小程序加载到内存中并初始化该方法的所有变量。
- **start() 方法：** 启动小程序的执行。调用 `public void start()` 方法以启动小程序活动。每次在屏幕上显示小程序时都会执行此方法。例如，当用户最小化 Web 页面以转到另一个页面时，`public void start()` 方法的执行会停止，而最大化 Web 页面会恢复此方法的执行。
- **stop() 方法：** 停止小程序的执行。
- **destroy() 方法：** 从计算机内存中移除小程序。

创建小程序时不必使用这些方法，因为小程序容器会管理这些方法。但是，使用这些方法时，请确保按所述顺序正确使用。

此外，执行小程序不需要 `main()` 方法。可以在 Java 中使用以下选项运行小程序：

- **appletviewer：** 允许在计算机的小程序窗口中显示小程序。
- **Web 浏览器：** 允许显示嵌入在 HTML 页面中的小程序。可以是任何浏览器，例如 Internet Explorer 或 Mozilla，但应支持 Java。

让我们在下一节中学习如何创建小程序。

## A.5 创建小程序

创建小程序时，请确保系统上已正确安装 Java。还需要确保系统上有 Java 解释器或支持 Java 的 Web 浏览器，以便运行小程序。所有小程序都是 Applet 类的子类，该类位于 `java.applet` 包中。因此，要创建小程序，必须导入 `java.applet` 包并从 Applet 类扩展类。此外，还需要导入 `java.awt` 包，因为它用于为小程序提供用户界面，小程序可以包含按钮、复选框和图形等控件。

小程序基于 `java.applet.Applet` 类，而该类本身是 `java.awt.Container` 类的子类，如以下类层次结构所示：

```
java.lang.Object
   java.awt.Component
      java.awt.Container
         java.awt.Panel
            java.applet.Applet
```

### 表 22：描述小程序类的方法

| 方法 | 描述 |
|---|---|
| `void destroy()` | 当小程序从内存中释放时，由浏览器或小程序查看器提供的描述。 |
| `AccessibleContext getAccessibleContext()` | 返回与小程序关联的 `AccessibleContext` 对象。 |
| AppletContext getAppletContext() | 返回小程序的上下文。 |
| String getAppletInfo() | 返回小程序的信息，例如版权和版本。 |
| AudioClip getAudioClip(URL url) | 返回由 URL 参数指定的 AudioClip 对象。 |
| AudioClip getAudioClip(URL url, String name) | 返回由 URL 和 name 参数指定的 AudioClip 对象。 |
| URL getCodeBase() | 返回基础 URL。 |
| URL getDocumentBase() | 返回文档 URL。 |
| Image getImage(URL url) | 返回可以使用 URL 参数在屏幕上绘制的图像。 |
| Image getImage(URL url, String name) | 返回可以使用 URL 和 name 参数在屏幕上绘制的图像。 |
| Locale getLocale() | 返回小程序的区域设置。 |
| String getParameter(String name) | 返回 HTML 标记中 name 参数的值。 |
| String[] getParameterInfo() | 返回关于小程序参数的信息。 |
| void init() | 由浏览器或 appletviewer 调用以初始化小程序。 |
| boolean isActive() | 确定当前小程序是否处于活动状态。 |
| static AudioClip newAudioClip(URL url) | 从给定 URL 返回音频剪辑。 |
| void play(URL url) | 在指定的绝对 URL 处播放音频剪辑。 |
| void play(URL url, String name) | 在指定的绝对 URL 和音频剪辑位置处播放音频剪辑。 |
| void resize(Dimension d) | 使用 Dimension 类的对象调整小程序大小。 |
| void resize(int width, int height) | 使用 width 和 height 参数调整小程序大小。 |
| void setStub(AppletStub stub) | 使用 AppletStub 接口的引用设置小程序的存根。 |
| void showStatus(String msg) | 在小程序的状态窗口中显示消息（包含在 msg 中）。 |
| void start() | 由 Web 浏览器或 appletviewer 调用以执行小程序。 |
| void stop() | 由 Web 浏览器或 appletviewer 调用以停止小程序。 |




当您想要添加新功能时，请使用表 22 中描述的方法，例如在状态窗口中显示消息，在小应用程序中播放音频片段。现在，您将创建一个小应用程序。创建小应用程序的步骤如下：

- 1. 要创建小应用程序，首先导入两个包（java.applet.* 和 java.awt.*），然后扩展 Applet 类。以下代码片段声明了一个名为 HelloApplet 的小应用程序：

```java
import java.applet.*;
import java.awt.*;
public class HelloApplet extends Applet { ... }
```

- 2. 在 HelloApplet 小应用程序中传递 Graphics 类的对象来调用 paint() 方法，如以下代码片段所示：

```java
import java.applet.Applet;
import java.awt.*;
public class HelloApplet extends Applet {
public void paint(Graphics g) { }
}
```

- 3. 在 paint() 方法的主体中调用 drawString() 方法以在小应用程序中显示消息，如以下代码片段所示：

```java
import java.applet.Applet;
import java.awt.*;
public class HelloApplet extends Applet {
public void paint(Graphics g) {
g.drawString("Hello from Java!", 60, 100);
}
}
```

- 4. 将文件另存为 D:\\codes\\Appendix A 位置下的 HelloApplet.java，并使用命令提示符中的 javac 命令对其进行编译。以下命令行显示如何从命令提示符编译 HelloApplet 小应用程序：

```
D:\\code\\Appendix A>javac HelloApplet.java
```

编译 HelloApplet.java 文件后，您将在同一位置（D:\\code\\Appendix A）获得 HelloApplet.class 文件。

- 5. 创建一个名为 HelloApplet.html 的 HTML 文件（位于 D:\\code\\Appendix A 位置），并编写以下代码片段中提供的代码：

```html
<APPLET
CODE=HelloApplet.class
WIDTH=300
HEIGHT=200 >
</APPLET>
```

在前面的代码片段中，<applet> 标签在宽度为 300 点、高度为 200 点的窗口中加载 HelloApplet 小应用程序。

- 6. 现在，使用命令提示符中的 appletviewer 命令执行 HelloApplet 小应用程序，如以下命令行所示：

```
D:\code\Appendix A>appletviewer HelloApplet.html
```

HelloApplet 小应用程序的输出如图 14 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_349_0.png)

### 图 14: Appletviewer 中运行的小应用程序

在图 14 中，您可以看到 HelloApplet 小应用程序在小应用程序窗口的位置 (60, 100) 绘制了文本 Hello from Java！小应用程序坐标以像素为单位；因此，坐标 (60, 100) 在距小应用程序左边缘 60 像素、距上边缘 100 像素的位置打印消息 (Hello from Java！)。

在本节中，让我们讨论与小应用程序相关的以下主题：

- 使用 HTML Applet 标签
- 初始化和终止小应用程序
- 使用 paint() 方法
- 使用 update() 方法
- 调用 repaint() 方法
- 使用小应用程序实现多线程
- 向小应用程序传递参数
- 让我们向小应用程序传递参数

### 使用 HTML Applet 标签

APPLET 标签在 appletviewer 工具或 Web 浏览器中加载已编译的小应用程序（小应用程序的类文件）。除此之外，APPLET 标签用于在 HTML 页面中嵌入小应用程序。使用 APPLET 标签的语法如下：

```
<APPLET
[CODEBASE = URL]
CODE = filename
[ALT = alternateText]
[NAME = Instancename]
WIDTH = pixels
HEIGHT = pixels
[ALIGN = alignment]
[VSPACE = pixels]
[HSPACE = pixels]
> [<PARAM NAME = name VALUE = value>]
...
[<PARAM NAME name VALUE = value>]
</APPLET>
```

以下是 <APPLET> 标签的属性：

- CODEBASE: 指定查找小应用程序代码的目录
- CODE: 指小应用程序文件的名称，包括扩展名 `.class`
- ALT: 指定如果由于任何原因小应用程序未显示，则应在 Web 浏览器中显示的文本
- NAME: 指 Web 浏览器中显示的其他小应用程序的名称
- WIDTH: 指为小应用程序保留的空间宽度
- HEIGHT: 指为小应用程序保留的空间高度
- ALIGN: 指定小应用程序的对齐方式：LEFT、RIGHT、TOP、BOTTOM、MIDDLE、BASELINE、TEXTTOP、ABSMIDDLE 或 ABSBOTTOM
- VSPACE: 在小应用程序上下方垂直分配空间
- HSPACE: 在小应用程序周围左右水平分配空间
- PARAM NAME: 指要传递给小应用程序的参数名称
- PARAM VALUE: 指参数的值

以下代码片段显示如何在 Web 页面中使用 APPLET 标签：

```
<HTML>
<BODY>
<CENTER>
<APPLET
CODE=HelloApplet.class
WIDTH=300
HEIGHT=200 >
</APPLET>
</CENTER>
</BODY>
</HTML>
```

在前面的代码片段中，您未指定代码基，因此，您将 HelloApplet.class 放置与 applet.html 相同的目录中。HelloApplet.html 文件在 Windows Internet Explorer 中的输出如图 15 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_351_0.png)

### 图 15: 在 Windows Internet Explorer 中显示小应用程序

在图 15 中，HelloApplet 小应用程序的文本消息 (Hello from Java！) 显示在 Web 页面中。

> > 如果小应用程序在您的 Web 浏览器中无法工作，则表示 Web 浏览器不支持当前版本的 Java。

让我们在下一小节中学习如何初始化和终止小应用程序。

### 初始化和终止小应用程序

小应用程序的初始化和终止由一组方法控制。当小应用程序加载到内存中时，它会使用一些资源进行初始化，例如 init() 方法中使用的变量；当小应用程序终止时，该小应用程序占用的所有资源都会被销毁。当小应用程序开始运行时，AWT 会按相同顺序调用以下方法：

- 1. init()
- 2. start()

当小应用程序终止时，AWT 会按相同顺序调用以下方法：

- 1. stop()
- 2. destroy()

用户可以重写前面的方法以根据要求对其进行自定义。以下代码片段显示了前面列出的方法的骨架实现：

```java
import java.applet.Applet;
import java.awt.*;
/* <APPLET
CODE=applet1.class
WIDTH=200
HEIGHT=200 >
</APPLET> */
public class applet1 extends Applet {
public void init() { setBackground(Color.white); }
public void start() {
    // called when applet is restarted
}
public void paint(Graphics g) {
    g.drawString("Hello from Java!", 60, 100);
    public void stop() {
    // is called to suspend the execution
    }
    public void destroy() {
    // is called when applet is terminated
    }
}
```

在前面的代码片段中，您重写了 init() 方法以将小应用程序的背景颜色更改为白色。背景颜色通过使用 Component 类的 setBackground() 方法进行更改。

让我们学习如何使用小应用程序的 paint() 方法。

### 使用 paint() 方法

paint() 用于在小应用程序中显示消息。要显示消息，必须在小应用程序中重写 java.awt.Component 类的 paint() 方法。paint() 方法处理小应用程序中图形的显示。此 paint() 方法接受一个 Graphics 类型的参数，其中包含运行小应用程序的图形上下文。每当需要在小应用程序中打印或绘制形状（例如线条和椭圆）时，都会使用此图形上下文。以下代码片段显示如何在小应用程序中重写 paint() 方法：

```
import java.applet.Applet;
import java.awt.*;
public class HelloApplet extends Applet
{
    public void paint(Graphics g)
    {
        // do some graphics stuff
    }
}
```

在前面的代码片段中，paint() 方法接受一个 Graphics 类型的参数 g，用于在小应用程序中绘制各种图形（例如线条和矩形）及文本。让我们学习如何使用小应用程序的 update() 方法。

### 使用 update() 方法

当需要重新绘制小应用程序的一部分时，会调用 update() 方法。此方法可用于对小应用程序显示进行小更改。该方法定义在 Component 类中，当小应用程序需要重新绘制窗口的一部分时会调用它。update() 方法的默认版本在填充小应用程序的默认背景颜色之前简单地调用 paint() 方法。这意味着，当您使用 paint() 方法填充背景颜色时，每次调用 update() 方法时都会出现默认背景的闪烁。为避免此问题，请重写 update() 方法，然后在 paint() 方法中调用它。以下代码片段显示如何重写 update() 方法：


```java
import java.applet.Applet;
import java.awt.*;
public class FirstApplet extends Applet
{
    public void update(Graphics g)
    {
        // redisplay your window.
    }
    public void paint(Graphics g)
    {
        update(g);
    }
}
```

在前面的代码片段中，FirstApplet 小应用重写了 update() 方法，并在 paint() 方法中调用该方法。update() 方法具有一个 Graphics 类型的参数，该参数包含在图形环境中运行小应用的图形上下文。此图形上下文用于在小应用中打印消息以及各种形状，例如椭圆和多边形。

### 调用 repaint() 方法

每当小应用需要更新其窗口中的信息时，都会使用 repaint() 方法。AWT 定义了 repaint() 方法，该方法会导致 AWT 运行时系统执行小应用的 update() 方法。此外，此方法会调用 paint() 方法来显示存储的信息。例如，如果你需要将字符串值作为输出，则将此字符串值存储在 String 变量中，然后调用 repaint() 方法。在 paint() 方法内部，将使用 drawString() 方法输出此字符串值。以下是 repaint() 方法的四种形式：

- void repaint(): 重绘小应用的整个窗口。
- void repaint(int left, int top, int width, int height): 根据指定的 left、top、width 和 height 区域重绘小应用的窗口。使用 repaint() 方法，你可以更新窗口的一小部分，并更高效地仅重绘指定区域。
- void repaint(long maxDelay): 在 maxDelay 指定的最大毫秒数内更新窗口。
- void repaint(long maxDelay, int x, int y, int width, int height): 在 maxDelay 毫秒内更新由 x、y、width 和 height 坐标指定的窗口区域。以下代码片段展示了如何使用 repaint() 方法：

```java
import java.applet.Applet;
import java.awt.*;
public class RestApplet extends Applet
{
    public void repaint(Graphics g)
    {
        // repaint your window.
        update(g);
    }
    public void update(Graphics g)
    {
        paint(g);
    }
    public void paint(Graphics g)
    {
        g.setColor(Color.RED);
    }
}
```

在前面的代码片段中，repaint() 方法调用 update() 方法，最后 update() 方法调用 paint() 方法来重绘小应用窗口。让我们在小应用中实现多线程。

### 使用小应用实现多线程

每个小应用都可以在多个线程中运行。许多 Web 浏览器会为页面上的每个小应用分配一个线程。一个重复执行相同任务的小应用应在带有 while 或 do while 循环的线程中运行。为此，你可以将这些重复任务放在线程的 run() 方法中，或使用小应用的 stop() 方法来停止线程。多线程的一个示例是带有线程的小应用，该线程以固定间隔执行 repaint() 方法。清单 1 显示了 AppletThread.java 文件，该文件说明了如何在小应用中实现多线程（你可以在光盘的 Code\Appendix A 文件夹中找到 AppletThread.java 文件）：

- 清单 1：使用 Applet 实现多线程

```java
import java.awt.*;
import java.applet.*;
/*
<applet code="AppletThread" width=500 height=100>
</applet>
*/
public class AppletThread extends Applet implements Runnable
{
String message = " Welcome to Kogent Learning Solution... ";
Thread th;
boolean flag;
// initialize th thread to null.
public void init()
{
th = null;
}
// Start th thread
public void start()
{
th = new Thread(this);
flag = false;
th.start();
}
// run the thread
public void run()
{
char ch;
// Display message
for( ; ; )
{
try
{
repaint();
Thread.sleep(250);
ch = message.charAt(0);
message = message.substring(1, message.length());
message += ch;
if(flag)
break;
} catch(InterruptedException exc) {}
}
}
// Pause the message.
public void stop()
{
flag = true;
th = null;
}
// Display the message.
public void paint(Graphics g)
{
g.drawString(message, 70, 40);
}
}
```

在清单 1 中，AppletThread 类扩展了 Applet 类并实现了 Runnable 接口，以在小应用中实现多线程。在 AppletThread 类中，init() 方法将 th 线程初始化为 null，start() 方法启动 th 线程。在 run() 方法中，消息（Welcome to Kogent Learning Solution... ）使用 repaint() 方法从右向左反复移动。此 repaint() 方法调用 paint() 方法，在屏幕上打印消息（Welcome to Kogent Learning Solution...）。最后，stop() 方法将 flag 布尔变量设置为 true，并将 th 线程初始化为 null 值。图 16 显示了清单 1 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_355_0.png)

### 图 16：AppletThread 正在将消息从右向左移动

在图 16 中，AppletThread 使用 appletviewer 命令加载，消息（Welcome to Kogent Learning Solution...）从右向左移动。在下一节中，让我们向小应用传递参数。

### 向小应用传递参数

你使用 <APPLET> 标签在小应用中传递参数。小应用代码使用 getParameter() 方法读取这些参数的值。为此，你只需在 <APPLET> 标签中提供不同的参数。要实际获取参数的值，你使用 Applet 类的 getParameter() 方法，传递在 <PARAM> 属性中指定的参数名称。getParameter() 方法返回在 <PARAM> 属性中设置的参数的值。清单 2 显示了 AppletParameterPassing.java 文件，该文件说明了如何向小应用传递参数（你可以在光盘的 code\Appendix A 文件夹中找到 AppletParameterPassing.java 文件）：

### 清单 2：向小应用传递参数

```java
import java.applet.Applet;
import java.awt.*;
/* <APPLET
CODE=AppletParameterPassing.class
WIDTH=200
HEIGHT=200
<PARAM NAME = company VALUE = "Kogent Learning Solution">
</APPLET> */
public class AppletParameterPassing extends Applet
{
String company;
public void start()
{
company = getParameter("company");
}
public void paint(Graphics g)
{
g.drawString(company, 10, 100);
}
}
```

在清单 2 中，你向 AppletParameterPassing 小应用传递一个名为 company 的参数。此参数的值为字符串消息（Kogent Learning Solution），该小应用使用 paint() 方法显示该字符串消息。图 17 显示了清单 2 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_356_0.png)

### 图 17：向小应用传递参数

在图 17 中，文本消息（Kogent Learning Solution）通过使用 PARAM 标签（<PARAM NAME = company VALUE = Kogent Learning Solution >）和 getParameter() 方法显示。

现在，你知道如何使用 update() 和 paint() 等各种方法创建小应用。接下来，你将使用 Graphics 类在小应用中绘制各种形状，例如线条和矩形。

让我们探索一下 Graphics 类，该类用于在小应用中创建图形、绘制形状以及执行其他相关任务。

## A.6 使用 Graphics 类

Graphics 类用于在小应用上绘制不同的形状。这些形状包括单线、矩形、椭圆等。此外，Graphics 类提供了用于在各种形状（例如矩形和椭圆）中填充颜色的方法。表 23 列出了 Graphics 类的各种方法：

| 方法 | 描述 |
| :--- | :--- |
| `abstract void clearRect(int x, int y, int width, int height)` | 通过填充背景色来清除矩形。 |
| `abstract void clipRect(int x, int y, int width, int height)` | 将剪辑区域与指定的矩形相交。 |
| `abstract void copyArea(int x, int y, int width, int height, int dx, int dy)` | 复制组件的一个区域，该区域由 dx 和 dy 给出。在此，dx 是复制像素的水平距离，dy 是复制像素的垂直距离。 |
| `abstract Graphics create()` | 创建一个新的 Graphics 对象。 |
| `Graphics create(int x, int y, int width, int height)` | 根据由 x、y、width 和 height 参数指定的剪辑区域创建一个新的 Graphics 对象。 |
| `abstract void dispose()` | 释放图形上下文。 |
| `void draw3DRect(int x, int y, int width, int height, boolean raised)` | 绘制矩形的 3D 高亮轮廓。 |
| `abstract void drawArc(int x, int y, int width, int height, int startAngle, int arcAngle)` | 绘制圆形或椭圆弧。 |
| `void drawBytes(byte[] data, int offset, int length, int x, int y)` | 绘制由字节数组给出的文本。 |
| `void drawChars(char[] data, int offset, int length, int x, int y)` | 绘制由字符数组给出的文本。 |
| `abstract boolean drawImage(Image img, int x, int y, Color bgcolor, ImageObserver observer)` | 绘制由 img、x、y、bgcolor 和 observer 参数指定的图像。 |
| `abstract boolean drawImage(Image img, int x, int y, int width, int height, Color bgcolor, ImageObserver observer)` | 绘制由 img、x、y 和 bgcolor 参数指定的图像。 |





| 方法 | 描述 |
| :--- | :--- |
| abstract void drawLine(int x1, int y1, int x2, int y2) | 使用当前颜色在点 (x1, y1) 和 (x2, y2) 之间绘制一条线。 |
| abstract void drawOval(int x, int y, int width, int height) | 绘制一个椭圆。 |
| abstract void drawPolygon(int[] xPoints, int[] yPoints, int nPoints) | 绘制一个封闭多边形。 |
| void drawPolygon(Polygon p) | 绘制由给定 Polygon 对象定义的多边形轮廓。 |
| abstract void drawPolyline(int[] xPoints, int[] yPoints, int nPoints) | 绘制由 x 和 y 坐标数组定义的一系列连线。 |
| void drawRect(int x, int y, int width, int height) | 绘制一个矩形。 |
| abstract void drawRoundRect(int x, int y, int width, int height, int arcWidth, int arcHeight) | 绘制一个圆角矩形。 |
| abstract void drawString(AttributedCharacterIterator iterator, int x, int y) | 绘制由 AttributedCharacterIterator 接口给出的文本。 |
| abstract void drawString(String str, int x, int y) | 绘制一个文本字符串。 |
| void fill3DRect(int x, int y, int width, int height, boolean raised) | 使用当前颜色填充一个带 3D 高亮效果的矩形。 |
| abstract void fillArc(int x, int y, int width, int height, int startAngle, int arcAngle) | 用给定矩形覆盖填充一个圆形或椭圆形弧。 |
| abstract void fillOval(int x, int y, int width, int height) | 用给定矩形覆盖填充一个椭圆。 |
| abstract void fillPolygon(int[] xPoints, int[] yPoints, int nPoints) | 填充由 x 和 y 坐标数组定义的封闭多边形。 |
| void fillPolygon(Polygon p) | 使用当前颜色填充由给定 Polygon 类定义的多边形。 |
| abstract void fillRect(int x, int y, int width, int height) | 填充给定的矩形。 |
| abstract void fillRoundRect(int x, int y, int width, int height, int arcWidth, int arcHeight) | 填充给定的圆角矩形。 |

### 表 23: 讨论 Graphics 类的方法

| 方法 | 描述 |
| :--- | :--- |
| void finalize() | 处理图形上下文的垃圾回收。 |
| abstract Shape getClip() | 获取任意形状的裁剪区域。 |
| abstract Rectangle getClipBounds() | 获取任意形状的边界矩形。 |
| Rectangle getClipBounds(Rectangle r) | 获取带 r 参数的裁剪区域的边界矩形。 |
| abstract Color getColor() | 获取图形上下文的当前颜色。 |
| abstract Font getFont() | 获取字体。 |
| FontMetrics getFontMetrics() | 获取字体的字体度量。 |
| abstract FontMetrics getFontMetrics(Font f) | 获取字体的字体度量。 |
| boolean hitClip(int x, int y, int width, int height) | 如果矩形区域与裁剪区域的矩形相交，则返回 true。 |
| abstract void setClip(int x, int y, int width, int height) | 将裁剪区域设置为由传递参数形成的矩形形状。 |
| abstract void setClip(Shape clip) | 将裁剪区域设置为由 Shape 接口的对象 (clip) 指定的任意裁剪形状。 |
| abstract void setColor(Color c) | 将此图形上下文的颜色设置为给定颜色。 |
| abstract void setFont(Font font) | 将此图形上下文的字体设置为给定字体。 |
| abstract void setPaintMode() | 使用当前颜色设置图形上下文的绘制模式。 |
| abstract void setXORMode(Color c1) | 使用 XOR 操作在图形上下文的当前颜色和新给定颜色之间交替设置绘制模式。 |
| abstract void translate(int x, int y) | 使用指定点 (x, y) 移动图形上下文的原点。 |

您可以使用表 23 中列出的方法绘制形状，例如线、矩形、椭圆、弧和多边形，并获取小程序的当前字体和颜色。

在下一节中，让我们使用 Graphics 类绘制以下形状：

- 线条
- 矩形
- 椭圆
- 弧
- 多边形

让我们在下一小节中逐一详细讨论这些内容。

### 绘制线条

Graphics 类的 drawLine() 方法用于绘制一条线。您可以在点 (x1, y1) 和点 (x2, y2) 之间绘制一条线。使用 drawLine() 方法的语法如下：

```
drawLine(int x1, int y1, int x2, int y2);
```

在此，drawLine() 方法从点 (x1, y1) 绘制一条线到点 (x2, y2)。清单 3 显示了在 DrawLine.java 文件中使用 drawLine() 方法（您可以在 CD 的 code\Appendix A 文件夹中找到 DrawLine.java 文件）：

- 清单 3: DrawLine.java 文件

```
import java.awt.*;
import java.applet.*;
/*
<applet code="DrawLine.class"
width=200
height=100>
</applet>
*/
public class DrawLine extends Applet
{
public void paint(Graphics g)
{
g.drawLine(0, 0, 100, 100);
}
}
```

在清单 3 中，DrawLine 小程序调用 drawLine() 方法，该方法绘制一条从点 (0,0) 开始、到点 (100,100) 结束的线。图 18 显示了清单 3 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_360_0.png)

图 18: 使用 drawLine() 方法绘制一条线

### 绘制矩形

Graphics 类的 drawRect() 方法用于绘制矩形。使用 drawRect() 方法的语法如下：

```
void drawRect(int top, int left, int right, int bottom)
```

在此，drawRect() 方法绘制一个矩形，其左上角由 top 和 left 参数指定，右下角由 right 和 bottom 参数指定。清单 4 显示了在 DrawRectangle.java 文件中使用 drawRect() 方法（您可以在 CD 的 code\Appendix A 文件夹中找到 DrawRectangle.java 文件）：

### 清单 4: DrawRectangle.java 文件

```
import java.awt.*;
import java.applet.*;
/*
<applet code="DrawRectangle.class"
    width=200
    height=250>
</applet>
*/
public class DrawRectangle extends Applet
{
    public void paint(Graphics g)
    {
        g.drawRect(20, 40, 90, 90);
    }
}
```

在清单 4 中，Graphics 类的 g 对象调用 drawRect() 方法，该方法从 20,40 角绘制一个矩形到 90,90 角。图 19 显示了清单 4 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_361_0.png)

### 图 19: 使用 drawRect() 方法绘制矩形

让我们在下一节中学习如何使用 Graphics 类绘制椭圆。

### 绘制椭圆

Graphics 类的 drawOval() 方法用于绘制椭圆。使用 drawOval() 方法的语法如下：

```
void drawOval(int top, int left, int right, int bottom)
```

在此，drawOval() 方法绘制一个椭圆，其左上角由 top 和 left 参数指定，右下角由 right 和 bottom 参数指定。清单 5 显示了在 DrawOval.java 文件中使用 drawOval() 方法（您可以在 CD 的 code\Appendix A 文件夹中找到 DrawOval.java 文件）：

### 清单 5: DrawOval.java 文件

```
import java.awt.*;
import java.applet.*;
/*
<applet code="DrawOval.class"
 width=200
 height=200>
 </applet>
 */
public class DrawOval extends Applet
{
public void paint(Graphics g)
{
g.drawOval(15, 25, 60, 150);
}
}
```

在清单 5 中，DrawOval 小程序调用 drawOval() 方法，该方法绘制一个从坐标 15,25 开始、到坐标 60,150 结束的椭圆。

图 20 显示了清单 5 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_362_0.png)

图 20: 使用 drawOval() 方法绘制椭圆

让我们学习如何在小程序中添加弧。

- 绘制弧

Graphics 类的 drawArc() 方法用于绘制弧。使用 drawArc() 方法的语法如下：

```
void drawArc(int top, int left, int right, int bottom, int startAngle, int endAngle)
```

在此，drawArc() 方法绘制一个弧，其左上角由 top 和 left 参数指定，右下角由 right 和 bottom 参数指定。弧的角度由 startAngle 和 endAngle 参数指定。清单 6 显示了 drawArc() 方法的用法（您可以在 CD 的 code\Appendix A 文件夹中找到 drawArc.java 文件）：

- 清单 6: DrawArc.java 文件

```
import java.awt.*;
import java.applet.*;
/*
<applet code="DrawArc.class"
 width=500
```



```
height="250">
</applet>
/*
public class drawArc extends Applet
{
    public void paint(Graphics g)
    {
        g.drawArc(200, 80, 80, 80, 0, 180);
    }
}
```

在清单6中，Graphics类的对象（g）调用drawArc()方法，该方法绘制一个从坐标200,80开始到坐标80,80结束的弧。该弧的起始角度和结束角度分别为0度和180度。图21显示了清单6的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_363_0.png)

### 图21：使用drawArc()方法绘制弧

### 绘制多边形

Graphics类的drawPolygon()方法用于绘制任意形状。它用于绘制具有n条边的多边形，其中n是多边形的边数。使用drawPolygon()方法的语法如下：

```
void drawPolygon(int xPoints[], int yPoints[], int numPoints)
```

在此，drawPolygon()方法绘制一个多边形，其起始和结束位置由xPoints和yPoints数组中包含的坐标对指定。xPoints或yPoints数组中定义的元素数量等于numPoints变量的值。清单7显示了DrawPolygon.java文件中drawPolygon()方法的用法（您可以在CD的code\Appendix A文件夹中找到DrawPolygon.java文件）。

### 清单7：DrawPolygon.java文件

```
import java.awt.*;
import java.applet.*;
/*
<applet code="DrawPolygon.class"
width=250
height="250">
</applet>
*/
public class DrawPolygon extends Applet
{
public void paint(Graphics g)
{
int xpoints[] = {25, 75, 125, 85, 125, 75, 25, 65};
int ypoints[] = {50, 90, 50, 100, 150, 110, 150, 100};
int num = 8;
g.drawPolygon(xpoints, ypoints, num);
}
}
```

在清单7中，DrawPolygon小应用程序调用drawPolygon()方法，该方法绘制一个8边形的多边形。图22显示在小应用程序上绘制的多边形图形：

![](img/f9857ae7ef08568f471b41c07cb64954_364_0.png)

### 图22：使用drawPolygon()方法绘制多边形

现在，您知道如何绘制矩形、椭圆和其他形状。让我们看看如何在这些形状中填充颜色。

## A.7 使用 Color 类

java.awt.Color类用于创建新颜色，或在小应用程序或独立应用程序中使用一些预定义的颜色常量，例如red、green。Java允许我们创建多达2400万种不同的颜色。表24列出了Color类的字段：

| static Color black | static Color blue | static Color cyan |
| :--- | :--- | :--- |
| static Color darkGray | static Color gray | static Color green |
| static Color lightGray | static Color magenta | static Color orange |
| static Color pink | static Color red | static Color white |
| static Color yellow | | |

表24中提供的字段用于设置颜色或获取小应用程序的当前颜色。表25列出了Color类的构造函数：

| 构造函数 | 描述 |
| :--- | :--- |
| Color(ColorSpace cspace, float[] components, float alpha) | 在提供的ColorSpace类的颜色空间中创建一种颜色。 |
| Color(float r, float g, float b) | 使用给定的红、绿、蓝值（范围为0.0到1.0）创建不透明颜色。 |
| Color(float r, float g, float b, float a) | 使用给定的红、绿、蓝和alpha值（范围为0.0到1.0）创建一种颜色。 |
| Color(int rgb) | 使用给定的组合RGB值创建不透明颜色，其中红色值位于第16到23位，绿色值位于第8到15位，蓝色值位于第0到7位。 |
| Color(int rgba, boolean hasalpha) | 使用给定的组合RGB值创建一种颜色，其中alpha值位于第24到31位，红色值位于第16到23位，绿色值位于第8到15位，蓝色值位于第0到7位。 |
| Color(int r, int g, int b) | 使用给定的红、绿、蓝值（范围为0到255）创建不透明颜色。 |
| Color(int r, int g, int b, int a) | 使用给定的红、绿、蓝和alpha值（范围为0到255）创建一种颜色。 |

表26列出了Color类的方法：

| 方法 | 描述 |
| :--- | :--- |
| Color brighter() | 创建颜色的更亮版本。 |
| PaintContext createContext(ColorModel cm, Rectangle r, Rectangle2D r2d, AffineTransform xform, RenderingHints hints) | 创建并返回一个绘图上下文，以生成纯色图案。 |
| Color darker() | 创建颜色的更暗版本。 |
| static Color decode(String nm) | 将字符串转换为整数并返回指定的颜色。 |
| boolean equals(Object obj) | 确定另一种颜色是否等于指定的颜色。 |
| int getAlpha() | 获取0-255范围内的alpha值。 |
| int getBlue() | 获取蓝色值。 |
| static Color getColor(String nm) | 在系统属性中查找由nm字符串指定的颜色。 |
| static Color getColor(String nm, Color v) | 在系统属性中查找由nm字符串指定的颜色，以及由v字段指定的颜色。 |
| static Color getColor | 在系统属性中查找颜色。 |
| float[] getColorComponents (ColorSpace cspace, float[] comparray) | 获取一个浮点数组，包含Color对象在ColorSpace类中的颜色分量。 |
| float[] getColorComponents (float[] comparray) | 获取一个浮点数组，仅包含Color类的颜色分量。 |
| ColorSpace getColorSpace() | 获取Color对象的颜色空间。 |
| float[] getComponents (ColorSpace cspace, float[] comparray) | 获取一个浮点数组，包含由ColorSpace类对象指定的Color类的颜色和alpha分量。 |
| float[] getComponents (float[] comparray) | 获取一个浮点数组，包含Color对象的颜色和alpha分量。 |
| int getGreen() | 获取0-255范围内的绿色值。 |
| static Color getHSBColor(float h, float s, float b) | 根据HSB（色调、饱和度、亮度）值创建Color对象。 |
| int getRed() | 获取0-255范围内的红色值。 |
| int getRGB() | 获取表示默认颜色模型中颜色的RGB值。 |
| float[] getRGBColorComponents (float[] comparray) | 获取一个浮点数组，仅包含Color类的颜色分量。 |
| float[] getRGBComponents (float[] comparray) | 获取一个浮点数组，包含Color类的颜色分量和alpha分量。 |
| int getTransparency() | 返回颜色的透明度模式。 |
| int hashCode() | 计算颜色的哈希码。 |
| static int HSBtoRGB(float hue, float saturation, float brightness) | 将由HSB模型给出的颜色分量转换为默认RGB模型。 |
| static float[] RGBtoHSB(int r, int g, int b, float[] hsbvals) | 将由RGB模型给出的颜色分量转换为HSB模型的等效值集。 |
| String toString() | 获取颜色的字符串表示形式。 |

要创建新颜色，需要将Color类的字段（red、green、blue）作为Color构造函数的参数传递。以下代码片段显示如何创建颜色：

```
Color c = new Color(red, green, blue);
```

现在，您可以使用setForeground()方法将此新颜色设置为绘图颜色，如以下代码片段所示：

```
setForeground(c);
```

现在，绘图操作将在我们指定的颜色（c）中进行。您也可以使用预定义颜色，例如Color.blue，如在此处设置背景颜色的情况。以下代码片段显示如何使用预定义颜色：

```
setBackground(Color.blue);
```

实际上，您还可以使用Graphics方法（如fillArc()和fillOval()）在图形中填充颜色。清单8显示了ColorShow.java文件，该文件说明了如何在小应用程序中使用颜色（您可以在CD的code\Appendix A文件夹中找到ColorShow.java文件）：

### 清单8：ColorShow.java文件

```
import java.awt.*;
import java.applet.*;
/*
<applet code = "ColorShow" width=300 height=200>
</applet>
*/
public class ColorShow extends Applet
{
    public void paint(Graphics g)
    {
        g.setColor(Color.red);
        g.drawOval(10, 10, 50, 50);
        g.fillOval(70, 90, 140, 100);
        g.setColor(Color.blue);
        g.drawRect(10, 10, 100, 50);
        g.drawRect(10, 10, 50, 50);
        g.setColor(Color.cyan);
        g.fillRect(100, 60, 50, 50);
        g.drawRoundRect(190, 10, 60, 50, 15, 15);
        g.setColor(Color.green);
        g.fillOval(20, 150, 190, 160, 60);
        g.fillArc(230, 15, 150, 200, 150, 75);
    }
}
```

在清单8中，ColorShow小应用程序调用setColor()方法为不同形状（如椭圆、矩形、弧和圆）设置各种颜色。图23显示了不同颜色的各种形状：

![](img/f9857ae7ef08568f471b41c07cb64954_367_0.png)

### 图23：使用颜色填充对象

现在，您知道如何在图形中使用颜色。至此，本附录结束。





# 面向对象编程的程序

## Q1. 编写一个程序来执行复数运算。

答. 以下程序执行复数运算：

```cpp
#include <iostream.h>
#include <complex.h>
void main()
{
    complex cnum1;
    complex cnum2 = complex(1,3.228);
    cnum1 = log(cnum2/3);
    cout << 1+cnum1;
}
```

## Q2. 编写一个程序来执行有理数运算。

答. 执行有理数运算的程序如下：

```cpp
#include<stdio.h>
#include<iostream.h>
#include<conio.h>
class Rational
{
    int numerator, denominator;
    public:
    void retData()
    {
        cout<<"\n Enter the Numerator";
        cout<<"\n Enter the Denominator";
        cin>>denominator;
    }
    void operator+(Rational num1)
    {
        Rational temporary;
        temporary.numerator=(numerator*num1.denominator)+(num1.numerator*denominator);
        temporary.denominator=denominator*num1.denominator;
        cout<<"\n After Addition";
        cout<<"\n numerator="<<temporary.numerator<<"\n denominator="
        <<temporary.denominator;
    }
    void operator-(Rational num1)
    {
        Rational temporary;
        temporary.numerator=(numerator*num1.denominator)-
        (num1.numerator*denominator);
        temporary.denominator=denominator*num1.denominator;
        cout<<"\n After Subtraction";
        cout<<"\n numerator="<<temporary.numerator<<"\n denominator="
        <<temporary.denominator;
    }
}
void main()
{
Rational r1,r2;
cout<<"Enter data for first number";
r1.retData();
cout<<"Enter data for second number";
r2.retData();
r1=r1-r2;
r1-r2;
getch();
}
```

## Q3. 编写一个C++程序来计算数字的最大公约数（GCD）。

答. 在C++中计算数字最大公约数的程序如下：

```cpp
#include <iostream.h>
#include <conio.h>
void findGCD(int &a, int &b);
void main()
{
findGCD();
getch();
}
void findGCD()
{
int num1,num2;
cout<<"Enter the First No.";
cin>>num1;
cout<<"Enter the Second No.";
cin>>num2;
if(num1<num2)
{
swap(num1,num2);
}
while(num2>0)
{
int temp=num1%num2;
num1=num2;
num2=temp;
}
cout<<"GCD of the two numbers is "<<num1;
}
void swap(int &a,int &b)
{
int temp;
temp=a;
a=b;
b=temp;
}
```

## Q4. 编写一个程序来执行矩阵的加法、减法、乘法和转置。

答. 执行矩阵转置的C++程序如下：

```cpp
#include <iostream.h>
#include <string.h>
#include <stdio.h>
#include <conio.h>
#include <iomanip.h>
class Matrix
{
public:
int rows,cols;
int matrix[5][5];
Matrix()
{
cout<<"\n Enter the data for matrix";
cout<<"\n Enter the number of rows";
cin>>rows;
cout<<"\n Enter the number of columns";
cin>>cols;
}
void createMatrix();
};
void Matrix::createMatrix()
{
int i,j;
for(i=0;i<rows;i++)
for(j=0;j<cols;j++)
{
cout<<"Enter the element of matrix["<<i<<"]["<<j<<"] :";
cin>>matrix[i][j];
}
}
void addMatrix(Matrix m1, Matrix m2)
{
int add[5][5];
int i,j,r1,c1,r2,c2;
r1=m1.rows;
c1=m1.cols;
r2=m2.rows;
c2=m2.cols;
for(i=0;i<r1;i++)
{
for(j=0;j<c1;j++)
{
add[i][j] = m1.matrix[i][j] + m2.matrix[i][j];
}
}
cout<<"Addition of two arrays is as follows \n";
for(i=0;i<r1;i++)
{
    for(j=0;j<c1;j++)
    {
        cout<<" \n" << add[i][j] ;
    }
}
}

void SubMatrix(Matrix m1, Matrix m2)
{
    int sub[5][5];
    int i,j,r1,c1,r2,c2;
    r1=m1.rows;
    c1=m1.cols;
    r2=m2.rows;
    c2=m2.cols;
    for(i=0;i<r1;i++)
    {
        for(j=0;j<c1;j++)
        {
            sub[i][j] = m1.matrix[i][j] - m2.matrix[i][j];
        }
    }
    cout<<"Subtraction of two arrays is as follows \n";
    for(i=0;i<r1;i++)
    {
        for(j=0;j<c1;j++)
        {
            cout<<" \n" << sub[i][j] ;
        }
    }
}

void mulMatrix(Matrix m1, Matrix m2)
{
    int mul[5][5];
    int i,j,r1,c1,r2,c2;
    r1=m1.rows;
    c1=m1.cols;
    r2=m2.rows;
    c2=m2.cols;
    for(i=0;i<r1;i++)
    {
        for(j=0;j<c1;j++)
        {
            mul[i][j] = mul[i][j] + m1.matrix[i][j] *
            m2.matrix[i][j];
        }
    }
    cout<<"Multiplication of two arrays is as follows \n";
    for(i=0;i<r1;i++)
    {
        for(j=0;j<c1;j++)
        {
            cout<<" \n" << mul[i][j] ;
        }
    }
}

void transposeMat()
{
 int matrix[5][5], rows, cols,i,j;
 cout<<"\n Enter the data for matrix";
 cout<<"\n Enter the number of rows";
 cin>>rows;
 cout<<"\n Enter the number of columns";
 cin>>cols;
 for(i=0;i<rows;i++)
 {
 for(j=0;j<cols;j++)
 {
 cout<<"Enter the element of matrix["<<i<<"]["<<j<<"] :";
 cin>>matrix[i][j];
 }
 }
 cout<< " Transpose of the matrix is as follows \n";
 for(i=0;i<rows;i++)
 {
 for(j=0;j<cols;j++)
 cout<<matrix[j][i] <<setw(2);
 }
 }

void main()
{
 char choice;
 cout<<"Enter your choice: A for Add" << "\t S for Subtract" << "\t M for Multiply and" << " \t T for Transpose";
 cin>>choice;
 if(choice=='T')
 {
 transposeMat();
 }
 else
 {
 Matrix m1;
 m1.createMatrix();
 Matrix m2;
 m2.createMatrix();
 switch(choice)
 {
 case 'A':
 addMatrix(m1,m2);
 break;
 case 'S':
 SubMatrix(m1,m2);
 break;
 case 'M':
 mulMatrix(m1,m2);
 break;
 default:
 cout<< "\nYou are in default case";
 }
 }
 getch();
}
```

## Q5. 编写一个C++程序来实现汉诺塔问题。

答. 求解汉诺塔问题的C++程序如下：

```cpp
#include<iostream.h>
#include<stdio.h>
#include<stdlib.h>
#include<conio.h>
class TOHanoi
{
public:
int array1[100],array2[100],array3[100];
int top1,top2,top3;
void tower(int number,int src[],int dest[],int aux[],int *ts,int *td,int *ta)
{
if(number==1)
{
dest[++(*td)]=src[(*ts)];
src[*ts]=-1;
(*ts)--;
int max;
max=(*ts)>(*td)?(*ts):(*td);
max=(*ta)>max?(*ta):max;
cout<< " Move "<<max<<""<<endl;
for(int i=max;i>0;i--)
{
show(array1[i]);
show(array2[i]);
show(array3[i]);
cout<<endl;
}
cout<<endl;
return;
}
tower(number-1,src,aux,dest,ts,td,ta);
tower(1,src,dest,aux,ts,td,ta);
tower(number-1,aux,dest,src,ta,td,ts);
}
void show(int number)
{
if(number==-1)
cout<<"";
else
cout<<number<<"";
};
int move=1;
void main()
{
TOHanoi t;
int i;
system("Clear");
cout<<"\n Enter the elements for which U want to create Tower of Hanoi";
scanf("%d",&i);
system("Clear");
for(int j=0;j<i;j++)
{
t.array1[j]=j+1;
t.array2[j]=-1;
t.array3[j]=-1;
}
t.top1=i-1;
t.top2=1;
t.top3=1;
cout<<"\n Initially ";
for(j=i-1;j>-1;j--)
{
t.show(t.array1[j]);
t.show(t.array2[j]);
t.show(t.array3[j]);
cout<<endl;
}
cout<<endl;
t.tower(i,t.array1,t.array3,t.array2,&(t.top1),&(t.top3),&(t.top2));
getch();
}
```

## Q6. 编写一个C++程序来判断矩阵是否对称？

答. 检查矩阵是否对称的C++程序如下：

```cpp
#include<stdio.h>
#include<conio.h>
#include<iostream.h>
void main()
{
int array[6][6],arraytrans[6][6],k,i,j,rows,cols;
clrscr();
cout<<"\n Enter the number of rows";
cin>> rows;
cout<<"\n Enter the number of columns";
cin>> cols;
cout<<"\n Enter the elements of matrix";

for(i=0;i<rows;i++)
{
for(j=0;j<cols;j++)
cin>>array[i][j];
}
for(i=0;i<rows;i++)
{
for(j=0;j<cols;j++)
arraytrans[i][j]=array[j][i];
}
for(i=0;i<rows;i++)
{
for(j=0;j<cols;j++)
{
if(arraytrans[i][j]!=array[i][j])
k=1;
}
}
if(k==1)
cout<<"not symmetric";
else
cout<<"symmetric";
getch();
}
```

## Q7. 编写一个C++程序来判断矩阵是下三角矩阵还是上三角矩阵？

答. 判断矩阵是上三角还是下三角的C++程序如下：

```cpp
#include <stdio.h>
#include <conio.h>
#include <iostream.h>
int checkUTriangular();
void checkUTriangular();
int count,flag,check;
int a[3][3],i,j;
void main()
{
count=0;
flag=0;
clrscr();
cout<<" \n\t Enter 3*3 Matrix : ";
for(i=0;i<3;i++)
{
for(j=0;j<3;j++)
scanf("%d",&a[i][j]);
}
check=checkUTriangular();
if(check==0)
{
checkUTriangular();
}
getch();
}

int checkLowerTriangular()
{
for(i=0;i<3;i++)
{
for(j=0;j<3;j++)
{
if(i<j && a[i][j]==0)
{
count=count+1;
}
}
}
if(count==3)
{
cout<<"\n\n Matrix is a Lower Triangular matrix !";
flag=1;
}
else
{
flag=0;
}
return flag;
}

void checkUpperTriangular()
{
for(i=0;i<3;i++)
{
for(j=0;j<3;j++)
{
if(i>j && a[i][j]==0)
{
count=count+1;
}
}
}
if(count==3)
{
cout<<"\n\n Matrix is an Upper Triangular matrix !";
flag=1;
}
else
{
cout<<"\n\n Not an upper triangular matrix !";
flag=0;
}
}
```

## Q8. 编写一个C++程序来实现文本转摩斯码及其反向转换。

答. 实现文本转摩斯码的C++程序如下：

```cpp
#include<stdio.h>
#include<conio.h>
#include<string.h>
#include<process.h>
#include<iostream.h>
```



#include<ctype.h>
void main()
{
    char enterstr[25],constring[100];
    clrscr();
    fflush(stdin);
    printf("enter the String");
    gets(enterstr);
    int j=0;
    for(int i=0;i<=strlen(enterstr);i++)
    {
        switch(toupper(enterstr[i]))
        {
            case 'A':
                constring[j++]='.';
                constring[j++]='-';
                break;
            case 'B':
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case 'C':
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case 'D':
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case 'E':
                constring[j++]='.';
                break;
            case 'F':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case 'G':
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case 'H':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case 'I':
                constring[j++]='.';
                constring[j++]='.';
                break;
            case 'J':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                break;
            case 'K':
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                break;
            case 'L':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case 'M':
                constring[j++]='-';
                constring[j++]='-';
                break;
            case 'N':
                constring[j++]='-';
                constring[j++]='.';
                break;
            case 'O':
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                break;
            case 'P':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case 'Q':
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                break;
            case 'R':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case 'S':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case 'T':
                constring[j++]='-';
                break;
            case 'U':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                break;
            case 'V':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                break;
            case 'W':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                break;
            case 'X':
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                break;
            case 'Y':
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                break;
            case 'Z':
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case '0':
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                break;
            case '1':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                break;
            case '2':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                break;
            case '3':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                break;
            case '4':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                break;
            case '5':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case '6':
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case '7':
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case '8':
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case '9':
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case ' ':
                constring[j++]=' ';
                break;
            case ';':
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case '.':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case '?':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                break;
            case '\r':
                constring[j++]=' ';
                constring[j++]=' ';
                constring[j++]=' ';
                constring[j++]=' ';
                constring[j++]=' ';
                constring[j++]=' ';
                break;
            case '\n':
                constring[j++]=' ';
                constring[j++]=' ';
                constring[j++]=' ';
                constring[j++]=' ';
                constring[j++]=' ';
                constring[j++]=' ';
                break;
            case '(':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case ')':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case ']':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case '{':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case '}':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case '"':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                break;
            case '+':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                break;
            case '/':
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                break;
            case '%':
                break;
            case '&':
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='-';
                break;
            case '$':
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                break;
            case '*':
                break;
            case '^':
                break;
            case '#':
                break;
            case '-':
                constring[j++]='-';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='.';
                constring[j++]='-';
                break;
        }
    }
}





```cpp
constring[j++]='.';
constring[j++]='.';
constring[j++]='.';
break;
}
j++;
}
constring[j-1]='\0';
cout<<constring;
getch();
}
```

## Q9. 编写程序在 Java 中使用字典实现拼写检查器。
答：Java

## Q10. 编写程序在 Java 中从给定颜色集合实现颜色选择器。
答：实现颜色选择器的 Java 程序如下：

```java
import java.awt.*;
import java.awt.event.*;
public class colorchooser implements ItemListener
{
Frame f;
Label l;
Checkbox
checked,checkyellow,checkblack,checkblue,checkorange,checkpurple;
CheckboxGroup chboxgrp;
String caption;
colorchooser()
{
f=new Frame();
l=new Label();
l.setText("Select a radio button to change the background
color:");
chboxgrp = new CheckboxGroup();
checked = new Checkbox("red",chboxgrp,false);
checkyellow = new Checkbox("yellow",chboxgrp,false);
checkblack = new Checkbox("black",chboxgrp,false);
checkblue = new Checkbox("blue",chboxgrp,false);
checkorange = new Checkbox("orange",chboxgrp,false);
checkpurple = new Checkbox("purple",chboxgrp,false);
l.setBounds(50,50,300,20);
f.add(l);
f.add(checked);
f.add(checkyellow);
f.add(checkblack);
f.add(checkblue);
f.add(checkorange);
f.add(checkpurple);
checked.addItemListener(this);
checkyellow.addItemListener(this);
checkblack.addItemListener(this);
checkblue.addItemListener(this);
checkorange.addItemListener(this);
checkpurple.addItemListener(this);
f.setVisible(true);
}

public void itemStateChanged(ItemEvent ae)
{
caption = chboxgrp.getSelectedCheckbox().getLabel();
if((caption.compareTo("red"))==0)
{
f.setBackground(Color.red);
}
else if ((caption.compareTo("yellow"))==0)
{
f.setBackground(Color.yellow);
}
else if((caption.compareTo("black"))==0)
{
f.setBackground(Color.black);
}
else if ((caption.compareTo("blue"))==0)
{
f.setBackground(Color.blue);
}
else if ((caption.compareTo("orange"))==0)
{
f.setBackground(Color.orange);
}
else
{
f.setBackground(Color.white);
}
}
public static void main(String as[])
{
colorchooser fill=new colorchooser();
}
}
```

## Q11. 编写程序在 Java 中实现计算器。
答：在 Java 中实现计算器的程序如下：

```java
import java.awt.*;
import java.awt.event.*;

public class myCalculator implements ActionListener
{
String message=" ";
Frame f;
int num1,num2,result;
TextField myTextField;
Button buttonArray[]=new Button[10];
addButton(subButton,mulButton,divButton,clearButton,modButton,EQButton);
char OP;
myCalculator()
{
//Color k=new Color(120,89,90);
f=new Frame();
f.setBackground(Color.pink);
myTextField=new TextField(30);
GridLayout gridLayout=new GridLayout(3,6);
f.setLayout(gridLayout);
for(int i=0;i<10;++i)
{
buttonArray[i]=new Button(""+i);
}
addButton=new Button("add");
subButton=new Button("sub");
mulButton=new Button("mul");
divButton=new Button("div");
modButton=new Button("mod");
clearButton=new Button("Clear");
EQButton=new Button("EQ");
myTextField.addActionListener(this);
f.add(myTextField);
for(int i=0;i<10;++i)
{
f.add(buttonArray[i]);
}
f.add(addButton);
f.add(subButton);
f.add(mulButton);
f.add(divButton);
f.add(modButton);
f.add(clearButton);
f.add(EQButton);
for(int i=0;i<10;++i)
{
buttonArray[i].addActionListener(this);
}
addButton.addActionListener(this);
subButton.addActionListener(this);
mulButton.addActionListener(this);
divButton.addActionListener(this);
modButton.addActionListener(this);
clearButton.addActionListener(this);
EQButton.addActionListener(this);
f.setSize(400,450);
f.setVisible(true);
}
public void actionPerformed(ActionEvent ae)
{
String strCommand=ae.getActionCommand();
char ch=strCommand.charAt(0);
if (Character.isDigit(ch))
{
myTextField.setText(myTextField.getText()+strCommand);
}
else
{
if(strCommand.equals("add"))
{
num1=Integer.parseInt(myTextField.getText());
OP='+';
myTextField.setText("");
} else if(strCommand.equals("sub"))
{
    num1=Integer.parseInt(myTextField.getText());
    OP='-';
    myTextField.setText("");
}
else if(strCommand.equals("mul"))
{
    num1=Integer.parseInt(myTextField.getText());
    OP='*';
    myTextField.setText("");
}
else if(strCommand.equals("div"))
{
    num1=Integer.parseInt(myTextField.getText());
    OP='/';
    myTextField.setText("");
}
else if(strCommand.equals("mod"))
{
    num1=Integer.parseInt(myTextField.getText());
    OP='%';
    myTextField.setText("");
}
else if(strCommand.equals("EQ"))
{
    num2=Integer.parseInt(myTextField.getText());
    if(OP=='+')
        result=num1+num2;
    else if(OP=='-')
        result=num1-num2;
    else if(OP=='*')
        result=num1*num2;
    else if(OP=='/')
        result=num1/num2;
    else if(OP=='%')
        result=num1%num2;
    myTextField.setText(""+result);
}
else if(strCommand.equals("Clear"))
{
    myTextField.setText("");
}
}
public static void main(String as[])
{
    myCalculator cal=new myCalculator();
}
}
```

## Q12. 编写程序从给定形状集合实现形状选择器。
答：创建形状选择器程序的 Java 程序如下：

```java
import java.awt.*;
import java.awt.event.*;
import java.applet.*;

public class selectShape extends Applet implements ItemListener
{
Checkbox checkRect,checkCircle,checkLine;
CheckboxGroup chboxgrp;
String labeltext;
public void init()
{
chboxgrp=new CheckboxGroup();
checkRect = new Checkbox("rectangle",chboxgrp,true);
checkCircle = new Checkbox("circle",chboxgrp,false);
checkLine = new Checkbox("line",chboxgrp,false);

add(checkRect);
add(checkCircle);
add(checkLine);

checkRect.addItemListener(this);
checkCircle.addItemListener(this);
checkLine.addItemListener(this);
}
public void itemStateChanged(ItemEvent ie)
{
repaint();
}
public void paint(Graphics g)
{
labeltext=chboxgrp.getSelectedCheckbox().getLabel();
if(labeltext.compareTo("rectangle")==0)
{
g.drawRect(20,80,80,90);
}
else if(labeltext.compareTo("circle")==0)
{
g.drawOval(20,60,90,120);
}
else
g.drawLine(0,0,120,150);
}
}
```

## Q13. 编写程序实现海龟绘图并将键映射到不同颜色的画笔。
答：实现海龟绘图的程序如下：

```java
import java.awt.*;
import javax.swing.*;
import com.otherwise.jurtle.*;

public class TurtlewithMain extends Turtle
{
public void runturtle()
{
// Add your drawing commands here.
int width=5, x=250, y=250;
setPosition(x,y);
setPenColor( Color.pink );
setPenWidth( width );
for(int i=0;i<5;i++)
{
setPenWidth( width );
if(i%1==0)
{
setPenColor( Color.blue );
}
else
{
setPenColor( Color.pink );
}
setPosition(x,y);
forward(50);
right(70);
forward(50);
right(70);
forward(50);
right(70);
forward(50);
right(70);
forward(50);
right(70);
x=x-4;
y=y-4;
width--;
}
hideturtle();
}
public static void main(String[] args)
{
TurtlewithMain myTurtle = new TurtlewithMain();
myTurtle.start();
}
}
```

要正确执行前面的程序，需要下载 JTurtle 编程导师。

## Q14. 编写程序实现图并显示节点的 BFS/DFS 顺序。
答：实现图并显示节点 BFS/DFS 顺序的程序如下：

```java
import java.io.*;
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.Queue;
import java.util.Stack;
class myNode
{
char caption;
boolean isVisited=false;
public myNode(char display)
{
this.caption=display;
}
}
public static void main(String[] args)
{
//Creating Nodes for the graph
myNode node1=new myNode('1');
myNode node2=new myNode('2');
myNode node3=new myNode('3');
myNode node4=new myNode('4');
myNode node5=new myNode('5');
myNode node6=new myNode('6');
//creating the graph
GraphSearch myGraph=new GraphSearch();
myGraph.appendNode(node1);
myGraph.appendNode(node2);
myGraph.appendNode(node3);
myGraph.appendNode(node4);
myGraph.appendNode(node5);
myGraph.appendNode(node6);
myGraph.assignRootNode(node1);
myGraph.joinNode(node1,node2);
myGraph.joinNode(node1,node3);
myGraph.joinNode(node1,node4);
myGraph.joinNode(node2,node5);
myGraph.joinNode(node2,node6);
myGraph.joinNode(node3,node6);
//Perform the traversal of the graph
System.out.println("\nOrder of nodes in DFS Traversal of the graph
is as follows\n");
myGraph.depthFirstSearch();
System.out.println("\n Order of nodes in BFS Traversal of the graph
is as follows\n");
myGraph.BreadthFirstSearch();
}
}
```





```java
class GraphSearch
{
    public myNode rNode;
    public ArrayList nodeList = new ArrayList();
    public int[][] adjacencyMatrix; // Creating the Adjacency Matrix
    int sizeList;

    public void assignRootNode(myNode n)
    {
        this.rNode = n;
    }

    public void appendNode(myNode n)
    {
        nodeList.add(n);
    }

    // This method will be called to make connect two nodes
    public void joinNode(myNode startNode, myNode endNode)
    {
        if (adjacencyMatrix == null)
        {
            sizeList = nodeList.size();
            adjacencyMatrix = new int[sizeList][sizeList];
        }

        int sIndex = nodeList.indexOf(startNode);
        int eIndex = nodeList.indexOf(endNode);
        adjacencyMatrix[sIndex][eIndex] = 1;
        adjacencyMatrix[eIndex][sIndex] = 1;
    }

    private myNode ChildNodeStatus(myNode node)
    {
        int idNo = nodeList.indexOf(node);
        int idNo2 = 0;
        while (idNo2 < sizeList)
        {
            if (adjacencyMatrix[idNo][idNo2] == 1 &&
                ((myNode) nodeList.get(idNo2)).isVisited == false)
            {
                return (myNode) nodeList.get(idNo2);
            }
            idNo2++;
        }
        return null;
    }

    // Traversing Graph using BFS
    public void BreadthFirstSearch()
    {
        Queue myQue = new LinkedList();
        myQue.add(this.rNode);
        displayNode(this.rNode);
        rNode.isVisited = true;
        while (!myQue.isEmpty())
        {
            myNode n = (myNode) myQue.remove();
            myNode child;
            while ((child = ChildNodeStatus(n)) != null)
            {
                child.isVisited = true;
                displayNode(child);
                myQue.add(child);
            }
        }
        removeNodes();
    }

    // Traversing Graph using DFS
    public void DepthFirstSearch()
    {
        Stack myStack = new Stack();
        myStack.push(this.rNode);
        this.rNode.isVisited = true;
        displayNode(this.rNode);
        while (!myStack.isEmpty())
        {
            myNode n = (myNode) myStack.peek();
            myNode child = ChildNodeStatus(n);
            if (child != null)
            {
                child.isVisited = true;
                displayNode(child);
                myStack.push(child);
            }
            else
                myStack.pop();
        }
        removeNodes();
    }

    // Utility methods for clearing Isvisited property of node
    private void removeNodes()
    {
        int count = 0;
        while (count < sizeList)
        {
            myNode mynode = (myNode) nodeList.get(count);
            mynode.isVisited = false;
            count++;
        }
    }

    // Utility methods for printing the node's label
    public void displayNode(myNode nodeDisplay)
    {
        System.out.print(nodeDisplay.caption + " ");
    }
}
```

# Index

## A

- 抽象, 5, 35
- 访问说明符, 7, 288, 299
- 适配器, 310, 315, 316, 319, 322, 324, 326, 329, 331, 333
- API, 284, 307, 310
- 小应用程序, 3, 210, 309, 334, 335, 336, 337, 338, 339, 340, 341, 342, 343, 344, 345, 349, 350, 351, 352, 353, 356
- 应用程序编程接口, 284, 307
- 算术赋值运算符, 56, 235, 239, 271
- 数组, 47, 48, 69, 71, 78, 89, 155, 160, 171, 211, 212, 213, 214, 215, 216, 217, 218, 219, 220, 221, 222, 227, 260, 292, 293, 355
- 数组, 47, 48, 160, 211
- ASCII, 39
- AWT, 307, 308, 309, 310, 317, 340, 342
- AWT 窗口, 310

## B

- 位逻辑运算符, 248
- 布尔, 37, 41, 159, 196, 203, 207, 208, 225, 233, 235, 242, 243, 271
- 布尔数据类型, 199
- 布尔字面量, 203, 207
- 布尔逻辑运算符, 242
- 字节码, 196, 224

## C

- 引用传递, 78, 86, 88
- 值传递, 78, 86, 87
- 字符数据类型, 39, 198, 199
- 字符字面量, 203, 209
- 字符用户界面, 210
- 类变量, 200, 201
- 构造函数参数, 105
- 构造函数, 96, 97, 98, 100, 102, 107, 126, 154, 311, 317, 320, 321, 322, 328, 330, 332, 354
- 容器, 307, 308, 309, 310, 335
- 控制语句, 233, 237, 239, 241, 243, 245, 247, 249, 251, 253, 255, 257, 259, 261, 263, 265, 267, 269, 271, 273, 275, 277, 279, 281
- 拷贝构造函数, 98

## D

- 数据类型, 36, 37, 40, 47, 196, 197, 199
- 取消引用运算符, 137
- 十进制字面量, 204
- 默认参数, 78, 85, 86, 101
- 默认构造函数, 25, 98, 99, 100, 101, 102, 108, 109, 110
- 析构函数, 96, 97, 108, 109, 153, 154
- 动态绑定, 6
- 动态绑定, 2, 136
- 动态构造函数, 98
- 动态多态, 136

## E

- 封装, 2, 4, 35
- endl 操纵符, 147

## F

- 浮点数据类型, 197
- 浮点字面量, 203, 206
- 格式化操作, 143
- 框架窗口, 310, 313, 315, 316
- 友元函数, 76, 112
- 函数, 54, 69, 71, 74, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 89, 90, 91, 93, 94, 95, 96, 112, 114, 139, 141, 142, 143, 157
- 函数重载, 94
- 函数原型, 78, 80
- 函数签名, 94, 157, 160

## G

- 全局构造函数, 111
- 全局变量, 64, 66, 111, 156, 160, 179
- 图形用户界面, 210, 307, 334
- 图形, 307, 309, 337, 341, 342, 344, 345, 346, 347, 348, 349, 350, 351, 352, 353, 356
- GUI, 210, 307, 308, 309, 311, 313, 315, 317, 319, 321, 323, 325, 327, 329, 331, 333, 334, 335, 337, 339, 341, 343, 345, 347, 349, 351, 353, 355

## H

- 十六进制字面量, 205
- 层次继承, 14, 23, 120
- HTML, 210, 222, 307, 335, 336, 337, 338, 339
- HTML 小应用程序标签, 338
- 混合继承, 120, 132

## I

- I/O 标志, 143, 145, 146
- 标识符, 42, 48, 153, 199
- implements 关键字, 291, 292
- 隐式调用, 98
- 无限循环, 257, 263, 264
- 继承, 2, 5, 12, 13, 14, 15, 16, 17, 18, 19, 20, 23, 35, 116, 118, 120, 121, 122, 123, 124, 125, 126, 127, 128, 130, 132, 133, 153
- 初始化器, 259
- 内联构造函数, 98
- 内联函数, 79, 93
- 实例变量, 200
- instanceof 运算符, 249, 272
- 整数数据类型, 196
- 整数字面量, 203
- 接口, 210, 283, 284, 285, 287, 289, 291, 292, 293, 294, 295, 297, 299, 300, 301, 303, 304, 305, 307, 334, 348
- 迭代语句, 251, 257, 261, 263

## J

- Java 小应用程序, 210
- Java 应用程序, 210
- 跳转语句, 263
- 垃圾字符, 97

## L

- 标签, 317, 320
- 晚期绑定, 139, 141
- 左移运算符, 63, 247
- 监听器, 310, 313, 314, 315, 316, 317, 318, 319, 321, 322, 323, 324, 325, 326, 327, 328, 329, 331, 333
- 字面量, 203, 204, 205, 206, 207, 209, 210
- 局部变量, 200, 202

## M

- 消息传递, 6, 35
- 多级继承, 14, 120
- 多重继承, 14, 20, 21, 23, 120
- 多重继承, 1, 20, 21, 23, 35, 116, 124, 125, 126, 128, 130, 190, 291, 294, 297
- 多线程, 338, 343

## N

- 嵌套循环, 257

## O

- 八进制字面量, 204
- 一维数组, 211, 212, 213, 214
- OOP, 1, 2, 3, 5, 6, 7, 9, 11, 13, 14, 15, 17, 19, 20, 21, 22, 23, 25, 27, 29, 31, 33, 34, 35, 42, 153, 195
- 操作数, 62
- 运算符优先级, 68, 69, 70, 71, 250, 251
- 运算符, 51, 52, 53, 54, 55, 56, 57, 58, 60, 62, 64, 67, 71, 75, 76, 110, 138, 155, 156, 160, 235, 236, 237, 239, 241, 242, 243, 245, 246, 247, 248, 249, 251, 253, 255, 257, 259, 261, 263, 265, 267, 269, 271, 273, 275, 277, 279, 281

## P

- 包, 10, 283, 284, 285, 286, 287, 288, 289, 290, 291, 293, 295, 297, 298, 299, 301, 303, 305, 306, 307, 308
- 参数化构造函数, 25, 98, 100, 101, 102, 110, 128, 129
- 指针, 47, 48, 153, 160
- 多态, 2, 5, 6, 35, 136
- 后缀表示法, 244, 271

## R

- 递归, 78, 92
- 递归错误, 92
- 引用变量, 50, 293
- 关系运算符, 57, 241, 242
- 右移运算符, 62, 247

## S

- 调度可行性, 115
- 选择语句, 251
- 单一继承, 14, 120
- 指定监听器, 317, 321
- 独立应用程序, 210, 353
- 静态多态, 136
- 字符串字面量, 203
- 结构, 43, 44, 65, 73
- 子接口, 294
- 超类, 15, 29, 30, 288
- 超接口, 294

## T

- 文本字段, 320

## U

- Unicode, 39, 198, 209, 225
- URL, 334, 336, 338

## V

- 变量, 36, 48, 50, 51, 155, 199, 200, 201, 202, 293, 295, 297
- 虚函数, 35, 136, 139, 141, 142, 143, 192, 193

## W

- Web 浏览器, 210, 211, 334, 335, 336, 338, 339, 340, 343
- Web 服务器, 196
- 窗口, 307, 308, 309, 310, 311, 312, 313, 314, 315, 316, 318, 319, 322, 324, 325, 326, 327, 328, 329, 330, 331, 332, 333, 339, 340





## 面向对象编程

本书介绍面向对象编程，并解释如何使用 C++ 和 Java 实现它。它还讨论了各种 C++ 和 Java 编程概念以及 OOP 的原则，如封装、继承和抽象。

## 在本书中，您将学习：

- **OOP 基础：** 探讨 OOP 概念；公有、私有和保护成员；继承和派生类的概念；以及单继承和多重继承。
- **C++ 编程：** 解释 C++ 相对于 C 的优势；C++ 中的数据类型、运算符、运算符重载和函数；构造函数和析构函数；C++ 中的继承及其形式；输入/输出（I/O）标志和格式化操作；以及如何处理文本文件。
- **Java 编程语言：** 探讨从 C++ 到 Java 编程语言的迁移；Java 字节码和 Java 虚拟机（JVM）；Java 支持的数据类型、数组、变量和字面量。
- **运算符和控制语句：** 讨论 Java 编程语言支持的运算符类型；控制语句的概念；以及 Java 支持的控制语句类型。
- **包和接口：** 描述包的概念和实用性。

## 关于作者

C.M. Choudhary 博士，Swami Keshvanand Institute of Technology, Management and Gramothan（斋普尔）计算机科学与工程系教授，在软件工程与设计的计算机科学研究领域做出了卓越贡献。他感兴趣的专业领域包括面向对象编程、UML、设计模式和软件开发方法论。拥有十余年的广泛教学经验，他在各种期刊和会议上发表了大量研究论文。他与 IBM、TCS 和 Infosys 等行业领军企业在实时技术和学术项目方面合作，充分发挥了其深厚的知识。

Mahender Kumar Beniwal 拥有计算机科学 M.Tech. 学位。他目前是 Swami Keshvanand Institute of Technology, Management & Gamothan（拉贾斯坦邦斋普尔贾加特普拉 Ramnagaria）计算机科学与工程系的 Reader，负责教授计算机科学和信息技术的本科及研究生课程。他目前的研究领域包括 OOP、Java 和计算机网络。

Pankaj Dadheech 拥有计算机科学 M.Tech. 学位。他目前是 Swami Keshvanand Institute of Technology, Management & Gamothan（拉贾斯坦邦斋普尔贾加特普拉 Ramnagaria）计算机科学与工程系的高级讲师兼系副主任（Dy. HOD），负责教授计算机科学和信息技术的本科及研究生课程。他目前的研究领域包括 OOP、数据挖掘和编译器设计。

Kogent Learning Solutions Inc. 和 Dreamtech Press 的资深团队已攻占工程教材市场，将工程和技术教育领域的优秀内容推向前沿。Kogent Learning Solutions, Inc. 和 Dreamtech Press 的团队致力于通过审慎分析读者需求，并确保作者和编辑致力于满足这些需求，从而提供卓越的内容质量。

