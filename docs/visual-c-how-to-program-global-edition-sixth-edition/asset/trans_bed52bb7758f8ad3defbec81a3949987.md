

## 做出改变的练习

### 3.31（预算编制）

储蓄率是人们在编制预算时的重要工具。计算储蓄率的公式为

\(\text{Savings Ratio} = \frac{\text{Average Monthly Saving}}{\text{Average Monthly Income}}\)

或

\(\text{Savings Ratio} = \frac{\text{Average Monthly Income} - \text{Average Monthly Expenses}}{\text{Average Monthly Income}}\)

创建一个储蓄率计算器应用，读取用户的月收入和支出，然后计算并显示用户的月储蓄和储蓄率。该应用还应显示有关储蓄率分析的以下信息，以便用户了解自己的储蓄习惯：

- 储蓄率分析
- < 0.20 挥霍无度或储蓄不足
- > 0.20 但 < 0.40 较不挥霍或储蓄适中
- > 0.40 但 < 0.75 生活充实或储蓄充足
- > 0.75 小气鬼或储蓄狂

### 3.32（拼车储蓄计算器）

研究多个拼车网站。创建一个计算每日驾驶成本的应用，以便你可以估算通过拼车可以节省多少钱，拼车还有其他好处，例如减少碳排放和减轻交通拥堵。该应用应输入以下信息并显示用户每天开车上班的成本：

- a) 每天行驶的总英里数。
- b) 每加仑汽油的成本（以美分计）。
- c) 平均每加仑行驶英里数。
- d) 每天停车费（以美分计）。
- e) 每天过路费（以美分计）。

## 类、对象、方法和字符串简介

### 学习目标

在本章中，你将：

- 使用第 1.6 节介绍的面向对象概念开始编程。
- 声明一个类并使用它创建对象。
- 将类的属性实现为实例变量，将类的行为实现为方法。
- 调用对象的方法以执行其任务。
- 了解方法的局部变量是什么以及它们与类的实例变量有何不同。
- 使用验证防止不良数据存储在对象中。
- 了解私有实例变量和公共访问方法的软件工程优势。
- 使用属性提供更友好的存储和检索数据的表示法。
- 在创建对象时使用构造函数初始化对象的数据。
- 使用 decimal 类型进行精确的货币金额和计算。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_146_0.png)

- 4.1 简介
- 4.2 试驾账户类
  - 4.2.1 实例化对象——关键字 new
  - 4.2.2 调用 Account 类的 GetName 方法
  - 4.2.3 从用户输入姓名
  - 4.2.4 调用 Account 的 SetName 方法
- 4.3 带有实例变量和 Set/Get 方法的 Account 类
  - 4.3.1 Account 类声明
  - 4.3.2 关键字 class 和类体
  - 4.3.3 类型为 string 的实例变量 name
  - 4.3.4 SetName 方法
  - 4.3.5 GetName 方法
  - 4.3.6 访问修饰符 private 和 public
  - 4.3.7 Account UML 类图
- 4.4 创建、编译和运行包含两个类的 Visual C# 项目
- 4.5 使用 Set 和 Get 方法进行软件工程
- 4.6 使用属性而非 Set 和 Get 方法的 Account 类
  - 4.6.1 使用 Account 的 Name 属性的 AccountTest 类
  - 4.6.2 带有实例变量和属性的 Account 类
  - 4.6.3 带有属性的 Account UML 类图
- 4.7 自动实现的属性
- 4.8 Account 类：使用构造函数初始化对象
  - 4.8.1 为自定义对象初始化声明 Account 构造函数
  - 4.8.2 AccountTest 类：在创建 Account 对象时对其进行初始化
- 4.9 带有余额的 Account 类：处理货币金额
  - 4.9.1 带有 decimal balance 实例变量的 Account 类
  - 4.9.2 使用带有余额的 Account 对象的 AccountTest 类
- 4.10 总结
- 总结 | 术语 | 自习练习 | 自习练习答案 | 练习 | 做出改变的练习

### 4.1 简介

[注意：本章依赖于第 1.6 节“对象技术”中介绍的术语和概念]。

第 1.6 节对面向对象编程概念（包括类、对象、实例变量、属性和方法）进行了友好的介绍。在本章的示例中，我们通过构建一个简单的银行账户类，使这些概念变得具体。该类的最终版本维护银行账户的名称和余额，并提供属性（Name 和 Balance）以及方法（Deposit 和 Withdraw），用于包括以下行为：

- 查询余额（使用 Balance 属性），
- 进行增加余额的存款（使用 Deposit 方法），以及
- 进行减少余额的取款（使用 Withdraw 方法）。

我们将把 Balance 属性和 Deposit 方法集成到本章的示例中。你将在练习 4.9 中添加 Withdraw 方法。

你创建的每个类都成为一种新类型，可用于创建对象，因此 C# 是一种可扩展的编程语言。行业中的主要开发团队正在开发包含数百个甚至数千个类的应用程序。

### 4.2 试驾账户类

一个人通过告诉汽车该做什么（加速、减速、左转、右转等）来驾驶汽车，而不必了解汽车内部机制的工作原理。同样，一个方法（例如 Main）通过调用其方法来“驱动” Account 对象，而不必了解类内部机制的工作原理。从这个意义上说，包含 Main 方法的类被称为驱动程序类。我们先展示 Main 方法及其输出，以便你可以看到 Account 对象的实际运行情况。

为了帮助你为本书后面和行业中将遇到的更大型程序做好准备，我们在文件 AccountTest.cs（图 4.1）中定义了类 AccountTest 及其 Main 方法。我们还在其自己的文件中定义了 Account 类（文件 Account.cs，图 4.2）。在介绍完本节的 AccountTest 类和第 4.3 节的 Account 类后，第 4.4 节将讨论如何创建和构建包含多个 .cs 源代码文件的项目。首先，让我们浏览一下 AccountTest 类。

```
1 // Fig. 4.1: AccountTest.cs
2 // Creating and manipulating an Account object.
3 using System;
4
5 class AccountTest
6 {
7 static void Main()
8 {
9 // create an Account object and assign it to myAccount
10 Account myAccount = new Account();
11
12 // display myAccount's initial name (there isn't one yet)
13 Console.WriteLine("Initial name is: {0}", myAccount.GetName());
14
15 // prompt for and read the name, then put it in the object
16 Console.Write("Enter the name: "); // prompt
17 string theName = Console.ReadLine(); // read the name
18 myAccount.SetName(theName); // put theName in the myAccount object
19
20 // display the name stored in the myAccount object
21 Console.WriteLine("myAccount's name is: {0}", myAccount.GetName());
22 }
23 }
```

初始名称为：
请输入姓名：Jane Green
myAccount 的名称为：Jane Green

### 图 4.1 | 创建和操作 Account 对象。

### 4.2.1 实例化对象——关键字 new

通常，在创建该类的对象之前，不能调用类的方法。1 第 10 行

```
Account myAccount = new Account();
```

1. 你将在第 10.9 节中看到，静态方法（和其他静态类成员）是例外。

使用对象创建表达式

```
new Account()
```

来创建一个 Account 对象，然后将其赋给变量 myAccount。该变量的类型是 Account——我们将在图 4.2 中定义的类。关键字 new 创建指定类的新对象——在此例中为 Account。Account 右侧的括号是必需的（我们将在第 4.8 节讨论这些内容）。

### 4.2.2 调用 Account 类的 GetName 方法

Account 类的 GetName 方法返回特定 Account 对象中存储的账户名称。第 13 行

```
Console.WriteLine("Initial name is: {0}", myAccount.GetName());
```

通过调用对象的 GetName 方法并使用表达式 myAccount.GetName() 来显示 myAccount 的初始名称。要为特定对象调用此方法，你需要指定

- 对象的名称（myAccount），后跟
- 成员访问运算符（.），
- 方法名称（GetName）以及
- 一组括号。

空括号表示 GetName 不需要任何其他信息来执行其任务。很快，你将看到需要其他信息来执行其任务的 SetName 方法。

当 Main 调用 GetName 方法时：

1. 应用程序将执行从表达式 myAccount.GetName()（Main 中的第 13 行）转移到方法 GetName 的声明（我们将在第 4.3 节中学习）。因为 GetName 是通过对象 myAccount 访问的，所以 GetName 知道要操作哪个对象的数据。
2. 接下来，方法 GetName 执行其任务——即，它将 myAccount 对象的名称返回到调用方法的第 13 行。
3. Console.WriteLine 显示 GetName 返回的字符串——名称被插入到插值字符串中，替代对 GetName 的调用——然后程序继续在 Main 中的第 16 行执行。

因为我们尚未在 myAccount 对象中存储名称，所以第 13 行不显示名称。

### 4.2.3 从用户输入姓名

接下来，第 16–17 行提示并输入姓名。第 17 行

```
string theName = Console.ReadLine(); // read a line of text
```

使用 Console 方法 ReadLine 从用户读取姓名并将其赋给字符串变量 theName。用户键入姓名（在此例中为 Jane Green）并按 Enter 键将其提交给应用程序。方法 ReadLine 读取整行，包括用户键入的所有字符，以

