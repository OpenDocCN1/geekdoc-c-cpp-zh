

糖果机 类 CandyMachine 有四个出货器和一个收银机。你可以按其存储的物品为四个出货器命名。因此，糖果机有五个数据成员——四个出货器和一个收银机。

### 第 4 步：识别每个对象（类）的操作。

相关动词有 show（选择）、make（选择）、show（成本）、accept（金额）、return（找零）和 make（销售）。

动词 show（选择）和 make（选择）与糖果机相关。动词 show（成本）和 make（销售）与出货器相关。同样，动词 accept（金额）和 return（找零）与收银机相关。

出货器 动词 show（成本）适用于打印或检索数据成员 cost 的值。动词 make（销售）适用于将出货器中的物品数量减 1。当然，出货器不能为空。你还必须提供一个操作来设置出货器中的成本和物品数量。因此，出货器对象的操作如下：

- getCount: 检索出货器中的物品数量。
- getProductCost: 检索物品的成本。
- makeSale: 将出货器中的物品数量减 1。
- setProductCost: 设置产品的成本。
- setNumberOfItems: 设置出货器中的物品数量。

收银机 动词 accept（金额）适用于通过添加客户存入的金额来更新收银机中的金额。同样，动词 return（找零）适用于通过将客户多付的金额退还给客户来减少收银机中的金额。你还需要（最初）设置收银机中的金额并从收银机中检索金额。因此，收银机的可能操作如下：

- acceptAmount: 更新收银机中的金额。
- returnChange: 返回找零。
- getCashOnHand: 检索收银机中的金额。
- setCashOnHand: 设置收银机中的金额。

糖果机 动词 show（选择）和 make（选择）适用于糖果机。因此，两个可能的操作如下：

- showSelection: 显示糖果机销售的产品数量。
- makeSelection: 允许客户选择产品。

此问题的面向对象设计（OOD）结果如图 6-15 所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_407_0.png)

图 6-15 类 Dispenser、CashRegister、CandyMachine 及其成员

## 实现类和操作

从前面的示例可以清楚地看出，一旦识别出相关类、每个类的数据成员以及每个类的相关操作，下一步就是在 Java 中实现这些内容。因为对象只不过是类的实例，我们需要学习如何在 Java 中实现类。实现类的数据成员（即字段）很简单，因为你需要变量来存储数据。

操作呢？在 Java 中，我们编写算法来实现操作。因为一个对象上通常不止一个操作，每个算法都借助 Java 的方法来实现。在第 3 章中，我们简要介绍了方法并描述了一些预定义方法。然而，Java 并未提供你可能需要的所有方法。因此，要学习如何设计和实现类，你首先必须学习如何构建和实现自己的方法。因为方法是 Java（或任何编程语言）的重要组成部分，第 7 章专门用于教你如何创建方法。

## 原始数据类型和包装类

第 3 章讨论了如何使用类 Integer 的方法 parseInt 将整数字符串转换为整数。此外，你还了解到类 Integer 被称为包装类，或者简称为包装器。它用于将 int 值包装成 Integer 对象，以便可以将 int 值视为对象。同样，类 Long 用于将 long 值包装成 Long 对象，类 Double 用于将 double 值包装成 Double 对象，类 Float 用于将 float 值包装成 Float 对象。事实上，Java 为每种原始数据类型提供了相应的包装类。例如，类型 int 对应的包装类是 Integer。

接下来，我们简要讨论类 Integer。表 6-6 描述了类 Integer 的一些成员。

### 表 6-6 类 Integer 的一些成员

| 成员 | 描述 |
| :--- | :--- |
| **命名常量** | |
| `public static final int MAX_VALUE = 2147483647;` | |
| `public static final int MIN_VALUE = -2147483648;` | |
| **构造函数** | |
| `public Integer(int num)` | //创建一个由 num 指定的值初始化的对象。 |
| `public Integer(String str)` | //创建一个由 str 中包含的 num 指定的值初始化的对象。 |
| **方法** | |
| `int compareTo(Integer anotherInteger)` | //按数值比较两个 Integer 对象。<br>//如果此 Integer 对象的值等于 anotherInteger 对象的值，则返回 0；如果此 Integer 的值小于 anotherInteger 对象的值，则返回小于 0 的值；如果此 Integer 对象的值大于 anotherInteger 对象的值，则返回大于 0 的值。 |
| `public int intValue()` | //以 int 值返回对象的值。 |
| `public double doubleValue()` | //以 double 值返回对象的值。 |
| `public boolean equals(Object obj)` | //如果此对象的值等于 obj 指定的对象的值，则返回 true；否则返回 false。 |
| `public static int parseInt(String str)` | //返回 str 中包含的数字的值。 |
| `public String toString()` | //将对象的 int 值作为字符串返回。 |
| `public static String toString(int num)` | //将 num 的值作为字符串返回。 |
| `public static Integer valueOf(String str)` | //返回一个由 str 指定的值初始化的 Integer 对象。 |

> 包装类位于包 java.lang 中。如第 2 章所述，如果类位于包 java.lang 中，则在程序中使用该类时，无需使用 import 语句显式导入该类。系统会自动导入包 java.lang 中包含的类。因此，在程序中使用类 Integer 时，无需使用 import 语句显式导入此类。

考虑以下语句：

```java
Integer num; //Line 1
num = new Integer(86); //Line 2
```

第 1 行的语句将 num 声明为 Integer 类型的引用变量。第 2 行的语句创建一个 Integer 对象，将值 86 存储在其中，然后将该对象的地址存储到 num 中。（参见图 6-16。假设 Integer 对象的地址为 1350。）

![](img/385f0ac1812333f7bf8ea10e955cbe13_409_0.png)

### 图 6-16 引用变量 num 及其指向的对象

如你所见，int 值 86 被包装成一个 Integer 对象。就像类 String 一样，类 Integer 不提供任何方法来更改现有 Integer 对象的值。也就是说，Integer 对象是不可变的。（事实上，包装类对象是不可变的。）

从 Java 5.0 开始，Java 简化了原始类型值的包装和解包装，称为原始类型的**自动装箱**和**自动拆箱**。例如，考虑以下语句：

```java
int x;                 //Line 3
Integer num;           //Line 4
```

第 3 行的语句声明 `int` 变量 x；第 4 行的语句将 num 声明为 `Integer` 类型的引用变量。

考虑语句：

```java
num = 25;              //Line 5
```

在大多数情况下，此语句等效于语句：

```java
num = new Integer(25); //Line 6
```

也就是说，执行其中任何一条语句后，num 都引用或指向值为 25 的 `Integer` 对象。第 5 行中的表达式称为 `int` 类型的*自动装箱*。

> 实际上，对于第 5 行的语句，如果值为 25 的 `Integer` 对象已存在，则 num 将指向该对象。另一方面，如果执行第 6 行的语句，则会创建一个值为 25 的 `Integer` 对象，即使这样的对象已存在，num 也将指向该对象。无论哪种情况，num 都将指向值为 25 的 `Integer` 对象。

现在考虑语句：

```java
x = num;               //Line 7
```

此语句等效于语句：

```java
x = num.intValue();    //Line 8
```

执行第 7 行或第 8 行的语句后，x 的值为 25。第 7 行的语句称为 `int` 类型的*自动拆箱*。

> 原始类型的自动装箱和拆箱是 Java 5.0 的特性，在低于 5.0 版本的 Java 中*不可用*。

接下来，考虑以下语句：

```java
x = 2 * num;           //Line 9
```

此语句首先解包对象 num 的值（即 25），将该值乘以 2，然后将值 50 存储到 x 中。这说明解包也发生在表达式中。

