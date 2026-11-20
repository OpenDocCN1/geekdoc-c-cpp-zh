
默认构造函数的标题是：
public Clock()

带参数的构造函数的标题是：
public Clock(int hours, int minutes, int seconds)

类 Clock 的定义有 16 个成员：11 个方法用于实现 11 个操作，2 个构造函数，以及 3 个实例变量用于存储小时、分钟和秒。

> NOTE 如果在类中不包含任何构造函数，则 Java 会自动提供默认构造函数。因此，当你创建对象时，实例变量将初始化为其默认值。例如，int 变量初始化为 0。如果你提供至少一个构造函数且不包含默认构造函数，则 Java 不会自动提供默认构造函数。通常，如果类包含构造函数，你也应该包含默认构造函数。

## 统一建模语言类图

类及其成员可以使用统一建模语言（UML）符号以图形方式描述。例如，图 8-1 显示了类 Clock 的 UML 图。另外，图中出现的内容称为类的 UML 类图。

![](img/385f0ac1812333f7bf8ea10e955cbe13_509_0.png)

图 8-1 类 Clock 的 UML 类图

UML 图中的顶部框包含类名。中间框包含数据成员及其数据类型。最后一个框包含方法名、参数列表和返回类型。成员前面的 +（加号）表示它是公共成员；–（减号）表示它是私有成员。成员名称前的 # 符号表示它是受保护成员。

## 变量声明和对象实例化

定义类后，你可以声明该类类型的引用变量。例如，以下语句将 myClock 和 yourClock 声明为 Clock 类型的引用变量：

```
Clock myClock;       //Line 1
Clock yourClock;     //Line 2
```

这些语句不分配内存空间来存储小时、分钟和秒。接下来，我们解释如何分配内存空间来存储小时、分钟和秒，以及如何使用变量 myClock 和 yourClock 访问内存空间。

类 Clock 有三个实例变量。要存储小时、分钟和秒，我们需要创建一个 Clock 对象，这通过使用运算符 new 来完成。

使用运算符 new 的一般语法是：

```
new className()       //Line 3
```

或：

```
new className(argument1, argument2, ..., argumentN)   //Line 4
```

第 3 行中的表达式实例化对象，并使用默认构造函数初始化对象的实例变量。第 4 行中的表达式实例化对象，并使用带参数的构造函数初始化实例变量。

对于第 4 行中的表达式：

- 参数的数量和类型应与某个构造函数的形式参数（按给定顺序）匹配。
- 如果参数的类型与任何构造函数的形式参数（按给定顺序）都不匹配，Java 会使用类型转换并查找最佳匹配。例如，整数值可能会转换为小数部分为零的浮点值。任何歧义都会导致编译时错误。

考虑以下语句（注意 myClock 和 yourClock 如在第 1 行和第 2 行中声明）：

```
myClock = new Clock();       //Line 5
yourClock = new Clock(9, 35, 15);   //Line 6
```

第 5 行中的语句为 Clock 对象分配内存空间，将对象的每个实例变量初始化为 0，并将对象的地址存储到 myClock 中。第 6 行中的语句为 Clock 对象分配内存空间；将对象的实例变量 hr、min 和 sec 分别初始化为 9、35 和 15；并将对象的地址存储到 yourClock 中（参见图 8-2）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_511_0.png)

图 8-2 变量 myClock 和 yourClock 及其关联的 Clock 对象

具体来说，我们将 myClock 指向的对象称为对象 myClock，将 yourClock 指向的对象称为对象 yourClock（参见图 8-3）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_511_1.png)

图 8-3 对象 myClock 和 yourClock

当然，你可以将声明变量和实例化对象的语句合并为一条语句。例如，第 1 行和第 5 行中的语句可以合并为：

```
Clock myClock = new Clock(); //declare and instantiate myClock
```

也就是说，前面的语句将 myClock 声明为 Clock 类型的引用变量，并实例化对象 myClock 来存储小时、分钟和秒。对象 myClock 的每个实例变量都由默认构造函数初始化为 0。

同样，第 2 行和第 6 行中的语句可以合并为：

```
Clock yourClock = new Clock(9, 35, 15); //declare and //instantiate yourClock
```

也就是说，前面的语句将 yourClock 声明为 Clock 类型的引用变量，并实例化对象 yourClock 来存储小时、分钟和秒。对象 yourClock 的实例变量 hr、min 和 sec 分别由带参数的构造函数初始化为 9、35 和 15。

> 当我们使用诸如“创建类类型的实例”之类的短语时，我们的意思是：(i) 声明该类类型的引用变量，(ii) 实例化类对象，以及 (iii) 将对象的地址存储到声明的引用变量中。例如，以下语句创建 Clock 类型的对象 tempClock：
> Clock tempClock = new Clock();
> 对象 tempClock 通过引用变量 tempClock 访问。

回顾第 3 章，类对象称为该类的实例。

## 访问类成员

创建类的对象后，该对象可以访问类的成员（如下一段在语法之后解释）。对象访问数据成员或方法的一般语法是：

```
referenceVariableName.memberName
```

类对象可以访问的类成员取决于对象创建的位置。

- 如果对象在类的方法定义中创建，则该对象可以访问公共成员和私有成员。我们将在本章后面编写类 Clock 的方法 equals、makeCopy 和 getCopy 的定义时详细阐述这一点。
- 如果对象在其他地方创建（例如，在用户的程序中），则该对象只能访问类的公共成员。

回顾在 Java 中，点（句点）称为成员访问运算符。

示例 8-1 说明如何访问类的成员。

### 示例 8-1

假设对象 myClock 和 yourClock 已如前所述创建。考虑以下语句：

```
myClock.setTime(5, 2, 30);
myClock.printTime();
yourClock.setTime(x, y, z); //Assume x, y, and z are variables
//of type int that have been
//initialized.
```

```
if (myClock.equals(yourClock))
.
.
.
```

这些语句是合法的；也就是说，它们在语法上是正确的。请注意以下几点：

- 在第一条语句 myClock.setTime(5, 2, 30); 中，执行方法 setTime。值 5、2 和 30 作为参数传递给方法 setTime，该方法使用这些值将对象 myClock 的 hr、min 和 sec 的值分别设置为 5、2 和 30。
- 同样，第二条语句执行方法 printTime 并输出对象 myClock 的 hr、min 和 sec 的值。
- 在第三条语句中，变量 x、y 和 z 的值用于设置对象 yourClock 的 hr、min 和 sec 的值。
- 在第四条语句中，方法 equals 执行并比较对象 myClock 的实例变量与对象 yourClock 的相应实例变量。因为在这条语句中，方法 equals 由变量 myClock 调用，它可以直接访问对象 myClock 的实例变量。因此，它需要另一个对象进行比较，在此例中，该对象是 yourClock。这解释了为什么方法 equals 只有一个参数。

对象 myClock 和 yourClock 只能访问类的公共成员。以下语句是非法的，因为 hr 和 min 是类 Clock 的私有成员，因此不能由 myClock 和 yourClock 访问：

```
myClock.hr = 10; //illegal
myClock.min = yourClock.min; //illegal
```

## 类的内置运算

Java 的大多数内置运算不适用于类。你不能对类对象执行算术运算。例如，你不能使用运算符 + 来添加两个 Clock 对象的值。同样，你不能以任何有意义的方式使用关系运算符来比较两个类对象。

对类有效的内置运算符是点运算符 (.)。引用变量使用点运算符来访问公共成员；类可以使用点运算符来访问公共静态成员。

## 赋值运算符和类：注意事项

本节讨论赋值运算符如何与引用变量和对象一起工作。
