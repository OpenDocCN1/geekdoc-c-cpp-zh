

用户一直输入，直到按下回车键输入的换行符——该换行符会被丢弃。按下回车键还会将输出光标定位到控制台窗口下一行的开头，因此程序的下一次输出将从用户输入下方的下一行开始。

## 4.2.4 调用类 Account 的 SetName 方法

Account 类的 SetName 方法将账户名称存储（设置）到特定的 Account 对象中。第 18 行

```
myAccount.SetName(theName); // put theName in the myAccount object
```

调用 myAccount 的 SetName 方法，将 theName 的值作为 SetName 的参数传递。该方法将此值存储在对象 myAccount 中——我们将在下一节中看到它确切存储在哪里。

当 Main 调用 SetName 方法时：

- 1. 应用程序将程序执行从 Main 中的第 18 行转移到方法 SetName 的声明。因为方法 SetName 是通过 myAccount 对象访问的，所以 SetName “知道”要操作哪个对象。
- 2. 接下来，方法 SetName 将参数的值存储在 myAccount 对象中（我们将在第 4.4.3 节中看到确切位置）。
- 3. 当 SetName 执行完成时，程序控制权返回到调用方法 SetName 的位置（Main 中的第 18 行），然后执行继续在第 21 行。

### 显示用户输入的名称

为了证明 myAccount 现在包含用户输入的名称，第 21 行

```
Console.WriteLine("myAccount’s name is: {myAccount.GetName()}");
```

再次调用 myAccount 的 GetName 方法。正如你在程序输出的最后一行所看到的，第 17 行中用户输入的名称被显示。当前面的语句执行完成时，到达 Main 的末尾，因此应用程序终止。

## 4.3 带有实例变量和 Set/Get 方法的 Account 类

在图 4.1 中，我们能够在不知晓其实现细节的情况下创建和操作 Account 对象，这种特性称为抽象。这是面向对象编程最强大的软件工程优势之一。既然我们已经看到类 Account 的实际运作（图 4.1），在接下来的几个部分中，我们将详细解释其实现。然后，我们将展示一个 UML 图，以简洁的图形形式概括类 Account 的属性和操作。

### 4.3.1 Account 类声明

类 Account（图 4.2）包含一个名为 name 的实例变量（第 7 行），用于存储账户持有人的姓名——每个 Account 对象都有其自身的 name 实例变量副本。在第 4.9 节中，我们将添加一个 balance 实例变量来跟踪每个 Account 中的当前余额。类 Account 还包含方法 SetName，程序可以调用它将名称存储在 Account 对象中，以及方法 GetName，程序可以调用它从 Account 对象获取名称。

```
1 // Fig. 4.2: Account.cs
2 // A simple Account class that contains a private instance
3 // variable name and public methods to Set and Get name's value.
4
5 class Account
6 {
7 private string name; // instance variable
8
9 // method that sets the account name in the object
10 public void SetName( string accountName )
11 {
12 name = accountName; // store the account name
13 }
14
15 // method that retrieves the account name from the object
16 public string GetName()
17 {
18 return name; // returns name's value to this method's caller
19 }
20 }
```

图 4.2 | 包含私有实例变量 name 和公共 Set/Get name 值方法的简单 Account 类。

### 4.3.2 关键字 class 和类体

类声明在第 5 行以

```
class Account
```

如我们在第 3 章中提到的，每个类声明都包含关键字 class，后面紧跟类的名称——在此例中为 Account。此外，每个类声明通常存储在与类同名且以 .cs 文件名扩展名结尾的文件中，因此我们将类 Account 放在文件 Account.cs 中。类的体由一对大括号括起来（图 4.2 中的第 6 行和第 20 行）。

### 标识符和驼峰命名

类、属性、方法和变量名称都是标识符，按照惯例都使用我们在第 3 章中讨论的命名方案：

- 类、属性和方法名称以大写字母开头（即 Pascal 命名法）
- 变量名称以小写字母开头（即 camel 命名法）。

### 4.3.3 类型为 string 的实例变量 name

回顾第 1.6 节，类具有属性，这些属性作为实例变量实现。类的对象在其整个生命周期中都携带这些实例变量。每个对象都有类实例变量的自己的副本。通常，类还包含方法和属性。这些方法和属性操作属于类特定对象的实例变量。

实例变量在类声明内部但类的方法和属性体之外声明。第 7 行

```
private string name; // instance variable
```

在方法 SetName 和 GetName 的体之外声明类型为 string 的实例变量 name。如果有许多 Account 对象，每个对象都有自己的 name。因为 name 是实例变量，所以可以被类的每个方法和属性操作。类 Account 的客户端——即任何其他调用类方法的代码（例如图 4.1 中类 AccountTest 的 Main 方法）——无法访问 name 实例变量，因为它被声明为 private。但是，客户端可以访问 Account 的公共方法 SetName 和 GetName。这些方法可以访问私有实例变量 name。我们将在第 4.3.6 节讨论 private 和 public，然后在第 4.5 节更详细地讨论为什么这种私有实例变量和公共访问方法的架构很强大。

### 良好编程实践 4.1

我们更喜欢在类体中首先列出类的实例变量，以便在类的方法和属性中使用它们之前，先看到变量的名称和类型。你可以在类中方法（和属性）声明之外的任何位置列出类实例变量，但分散的实例变量可能导致难以阅读的代码。

### null——string 变量的默认初始值

每个实例变量都有一个默认初始值——如果你未指定实例变量的初始值，C# 会提供一个值。因此，实例变量在程序中使用前不需要显式初始化——除非必须将其初始化为非默认值。类型为 string 的实例变量（如本示例中的 name）的默认值为 null，我们将在第 7 章讨论所谓引用类型时进一步介绍这一点。当你使用 Console.Write 或 Console.WriteLine 显示包含值 null 的 string 变量时，屏幕上不会显示任何文本——这就是为什么在 Main（图 4.1）中第 13 行第一次调用 myAccount 的 GetName 方法时没有显示名称的原因。

### 4.3.4 SetName 方法

让我们逐行查看方法 SetName 声明的代码（图 4.2，第 10–13 行）：

```
public void SetName(string accountName)
{
   name = accountName; // store the account name
}
```

每个方法声明的第一行（第 10 行）是方法头。方法的返回类型（出现在方法名称左侧）指定方法在执行任务后返回给调用者的数据类型。返回类型 void（第 10 行）表示当 SetName 完成任务时，它不会向其调用方法（在此示例中为 Main 方法的第 18 行，图 4.1）返回（即给回）任何信息。正如你很快将看到的，Account 方法 GetName 确实返回一个值。

### SetName 的参数

我们在第 1.6 节中的汽车类比提到，踩下汽车的油门踏板会向汽车发送执行任务的消息——让汽车加速。但是汽车应该加速多快呢？你踩下踏板越深，汽车加速就越快。因此，发送给汽车的消息既包括要执行的任务，也包括帮助汽车执行该任务的信息。这种信息称为参数——参数的值帮助汽车确定加速多快。同样，一个方法可以需要一个或多个参数，这些参数代表执行其任务所需的数据。

方法 SetName 声明了 string 参数 accountName——它接收作为参数传递给 SetName 的名称。当图 4.1 中的第 18 行

```
myAccount.SetName(theName); // put theName in the myAccount object
```

执行时，调用括号中的参数值（即存储在 theName 中的值）会被复制到相应的参数中（方法头中的 accountName）（图 4.2 的第 10 行）。在图 4.1 的示例执行中，我们为 theName 输入了 "Jane Green"，因此 "Jane Green" 被复制到了 accountName 参数中。

### SetName 参数列表

像 accountName 这样的参数在方法名称后面的必需括号内的参数列表中声明。每个参数必须指定一个类型（例如 string），后跟参数名称（例如 accountName）。当有多个参数时，它们以逗号分隔的列表形式放置，如下所示

```
(type1 name1, type2 name2, ...)
```

方法调用中参数的数量和顺序必须与方法声明的参数列表中参数的数量和顺序匹配。

### SetName 方法体

每个方法体由左大括号（图 4.2，第 11 行）和右大括号（第 13 行）界定。大括号内包含一个或多个执行方法任务的语句。在此例中，方法体包含一条语句（第 12 行

```
name = accountName; // store the account name
```

该语句将 accountName 参数的值（一个字符串）赋给类的 name 实例变量，从而将账户名称存储在调用了 SetName 的对象中——在此示例中为 myAccount。第 12 行执行后，程序执行到达方法的右大括号（第 13 行），因此方法返回到其调用者。

### 参数是局部变量

在第 3 章中，我们在 Main 方法中声明了应用程序的所有变量。在特定方法体（例如 Main）中声明的变量是局部变量，只能在该方法中使用。每个方法只能访问自己的局部变量，不能访问其他方法的局部变量。当方法终止时，其局部变量的值会丢失。方法的参数也是方法的局部变量。

- 2. 我们为 SetName 方法的参数（accountName）和实例变量（name）使用了不同的名称。在业界，为两者使用相同名称是常见的惯用法。我们将在第 10.4 节向你展示如何在不产生歧义的情况下这样做。

