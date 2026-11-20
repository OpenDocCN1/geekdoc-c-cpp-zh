

## 类、对象、方法和字符串简介

![](img/7bdfb16b216e105fe58410de9f72b932_108_0.png)

> 没有实用性，任何事物都无法具有价值。
> —卡尔·马克思

> 你的公仆正好为你服务。
> —阿德莱·E·史蒂文森

> 你将会看到新东西。两样东西。我称它们为“东西一”和“东西二”。
> —西奥多·苏斯·盖塞尔博士

## 学习目标

在本章中，你将学习：

- 如何声明类并使用它来创建对象。
- 如何将类的行为实现为方法。
- 如何将类的属性实现为实例变量和属性。
- 如何调用对象的方法以使其执行任务。
- 什么是类的实例变量和方法的局部变量。
- 如何使用构造函数来初始化对象的数据。
- 原始类型与引用类型之间的区别。

- 3.1 简介
- 3.2 声明带有方法的类并实例化类的对象
- 3.3 声明带有参数的方法
- 3.4 实例变量、set 方法和 get 方法
- 3.5 原始类型与引用类型
- 3.6 使用构造函数初始化对象
- 3.7 浮点数和类型 double
- 3.8（可选）GUI 和图形案例研究：使用对话框
- 3.9 总结
- 总结 | 自测练习 | 自测练习答案 | 练习 | 有所作为

### 3.1 简介

我们在 1.6 节中介绍了面向对象编程的基本术语和概念。在本章中，我们将介绍在 Java 中组织面向对象应用程序的一个简单框架。通常，你在本书中开发的应用程序将由两个或多个类组成。如果你成为行业开发团队的一员，你可能会参与包含数百个甚至数千个类的应用程序的开发。

首先，我们通过一个现实世界的例子来阐释类的概念。然后，我们将展示五个应用程序来演示如何创建和使用你自己的类。其中前四个应用程序是我们开发成绩簿类案例研究的开端，教师可以使用该类来维护学生的考试成绩。这个案例研究在第 4、5 和 7 章中得到增强。最后一个示例在银行账户类中介绍了浮点数——即包含小数点的数字——该类用于维护客户的余额。

### 3.2 声明带有方法的类并实例化类的对象

在 2.5 节和 2.8 节中，你创建了现有类 Scanner 的一个对象，然后使用该对象从键盘读取数据。在本节中，你将创建一个新类，然后使用它来创建一个对象。我们首先声明类 GradeBook（图 3.1）和 GradeBookTest（图 3.2）。类 GradeBook（在文件 GradeBook.java 中声明）将用于在屏幕上显示一条消息（图 3.2），欢迎教师使用成绩簿应用程序。类 GradeBookTest（在文件 GradeBookTest.java 中声明）是一个应用程序类，其中的 main 方法将创建并使用类 GradeBook 的一个对象。每个以关键字 public 开头的类声明都必须存储在一个文件中，该文件的名称与类名相同，并以 .java 文件名扩展名结尾。因此，类 GradeBook 和 GradeBookTest 必须在单独的文件中声明，因为每个类都被声明为 public。

### 类 GradeBook

类 GradeBook 的声明（图 3.1）包含一个 displayMessage 方法（第 7–10 行），该方法在屏幕上显示一条消息。我们需要创建此类的一个对象并调用其方法来执行第 9 行并显示消息。

类声明从第 4 行开始。关键字 public 是一个访问修饰符。目前，我们将简单地将每个类声明为 public。每个类声明都包含关键字

```java
// Fig. 3.1: GradeBook.java
// Class declaration with one method.

public class GradeBook
{
   // display a welcome message to the GradeBook user
   public void displayMessage()
   {
      System.out.printf( "%s\n", "Welcome to the Grade Book!" );
   } // end method displayMessage
} // end class GradeBook
```

图 3.1 | 带有一个方法的类声明。

关键字 class 后紧跟类名。每个类的主体都由一对左花括号和右花括号括起来，如类 GradeBook 的第 5 行和第 11 行所示。

在第 2 章中，我们声明的每个类都有一个名为 main 的方法。类 GradeBook 也有一个方法——displayMessage（第 7–10 行）。请记住，main 是一个特殊方法，当你执行应用程序时，它始终由 Java 虚拟机（JVM）自动调用。大多数方法不会自动调用。如你很快将看到的，你必须显式调用方法 displayMessage 来指示它执行其任务。

方法声明以关键字 public 开头，以指示该方法“可供公众使用”——它可以从其他类的方法中调用。接下来是方法的返回类型，它指定方法在执行任务后返回给其调用者的数据类型。返回类型 void 表示该方法将执行任务，但不会向其调用方法返回（即，给回）任何信息。你已经使用过返回信息的方法——例如，在第 2 章中，你使用了 Scanner 方法 nextInt 来输入用户在键盘上键入的整数。当 nextInt 从用户处读取一个值时，它会返回该值以供程序使用。

方法名 displayMessage 紧跟在返回类型之后。按照惯例，方法名以小写字母开头，名称中后续单词以大写字母开头。方法名后面的括号表明这是一个方法。空括号，如第 7 行所示，表示该方法不需要额外信息来执行其任务。第 7 行通常被称为方法头。每个方法的主体都由左花括号和右花括号界定，如第 8 行和第 10 行所示。

方法的主体包含一个或多个执行方法任务的语句。在此示例中，该方法包含一条语句（第 9 行），该语句在命令窗口中显示消息“Welcome to the Grade Book!”，后跟一个换行符（因为是 println）。该语句执行后，方法已完成其任务。

### 类 GradeBookTest

接下来，我们希望在应用程序中使用类 GradeBook。如你在第 2 章中所学，方法 main 开始每个应用程序的执行。包含方法 main 的类开始 Java 应用程序的执行。类 GradeBook 不是应用程序，因为它不包含 main。因此，如果你尝试在命令窗口中键入 java GradeBook 来执行 GradeBook，将会发生错误。在第 2 章中这不是问题，因为你声明的每个类都有一个 main 方法。要解决这个问题，我们必须要么声明一个包含 main 方法的单独类，要么将 main 方法放在类 GradeBook 中。为了帮助你为本书后面和行业中将遇到的更大程序做好准备，我们使用一个单独的类（本示例中的 GradeBookTest）来包含方法 main，以测试本章中我们创建的每个新类。有些程序员将这样的类称为驱动程序类。

类 GradeBookTest 的声明（图 3.2）包含将控制我们应用程序执行的 main 方法。类 GradeBookTest 的声明从第 4 行开始，到第 15 行结束。该类（与许多开始应用程序执行的类一样）仅包含一个 main 方法。

```java
// Fig. 3.2: GradeBookTest.java
// Creating a GradeBook object and calling its displayMessage method.
public class GradeBookTest
{
   // main method begins program execution
   public static void main( String[] args )
   {
      // create a GradeBook object and assign it to myGradeBook
      GradeBook myGradeBook = new GradeBook();

      // call myGradeBook's displayMessage method
      myGradeBook.displayMessage();
   } // end main
} // end class GradeBookTest
```

![](img/7bdfb16b216e105fe58410de9f72b932_111_0.png)

图 3.2 | 创建 GradeBook 对象并调用其 displayMessage 方法。

第 7–14 行声明方法 main。使 JVM 能够定位并调用方法 main 以开始应用程序执行的关键部分是 static 关键字（第 7 行），它指示 main 是一个静态方法。静态方法很特殊，因为你可以在不先创建声明该方法的类的对象的情况下调用它。我们在第 6 章“方法：深入探讨”中讨论静态方法。

在本应用程序中，我们希望调用类 GradeBook 的 displayMessage 方法，以便在命令窗口中显示欢迎消息。通常，在创建该类的对象之前，你不能调用属于另一个类的方法，如第 10 行所示。我们首先声明变量 myGradeBook。该变量的类型是 GradeBook——即我们在图 3.1 中声明的类。你创建的每个新类都会成为一种新类型，可用于声明变量和创建对象。你可以根据需要声明新的类类型；这就是 Java 被称为可扩展语言的原因之一。

变量 myGradeBook 使用类实例创建表达式 new GradeBook() 的结果进行初始化（第 10 行）。关键字 new 创建关键字右侧指定的类（即 GradeBook）的一个新对象。GradeBook 右侧的括号是必需的。如你将在 3.6 节中学到的，这些括号与类名组合表示对构造函数的调用，构造函数类似于方法，但仅在创建对象时用于初始化对象的数据。你将看到，可以将数据放在括号中以指定对象数据的初始值。目前，我们只需将括号留空。

