

重复命令，答案很简单：为了在应用一次替换后，仍能将替换应用于所有可能的情况。

### 练习 2.41 以下正则表达式可用于匹配浮点数：

```
((\+|-)?\d+(\.\d+)?([eE](\+|-)?\d+)?)
```

解释其原因。

## 2.16 使用 Scala 进行科学计算

科学计算一词是指使用计算机来计算科学和工程中重要的数字和函数。Scala 并非作为科学计算工具设计的，但为其提供了基础支持。Scala 定义了一个对象，该对象包含可用于执行基本数值运算的字段和方法，例如初等指数、对数、平方根和三角函数。对象 Math 定义了许多方法，如表 2.13 所示。请注意，max、min、abs 和 signum 各有四个不同的版本，每种数值类型一个。在所有其他情况下，方法期望 Double 类型的参数并返回相同类型的值。显然，可以导入此对象定义的所有方法。但是，在某些情况下，最好只使用所需的方法。例如，如果 a 和 b 是直角三角形两条直角边的长度，那么表达式

```
Math.sqrt(a*a+b*b)
```

计算其斜边的长度。对象 Math 还定义了一些字段，如表 2.14 所示。NaN 字段表示不是数字的内容。例如，0/0 就是这样一个值。遗憾的是，我们无法使用这些字段来测试表达式是否求得一个不是数字的值。例如，在代码中

```
var zero:Double = 0;
if ((0 / zero) == Math.NaN_DOUBLE)
println("0 / 0 can be tested with NaN_DOUBLE.")
else
println("0 / 0 cannot be tested with NaN_DOUBLE")
```

该表达式将求得 false。幸运的是，有一些方法通过 Java 编程语言进入了 Scala，可用于测试表达式是否求得一个既不是数字也不是有限数的值。以下示例展示了如何使用这些方法：

### 表 2.13 对象 Math 定义的方法

| 方法 | 含义 |
| :--- | :--- |
| IEEERemainder | 计算其两个 Double 参数的余数 |
| abs | 返回其参数的绝对值 |
| acos | 计算反余弦；返回弧度值 |
| asin | 计算反正弦；返回弧度值 |
| atan | 计算反正切；返回弧度值 |
| atan2 | 将直角坐标 (x, y) 转换为极坐标 (r, theta) |
| ceil | 返回不小于其参数的最小整数 |
| sin | 计算正弦 |
| cos | 计算余弦 |
| tan | 计算正切 |
| exp | 计算表达式 e^x，其中 x 为其参数，e 为自然对数的底 |
| floor | 返回小于或等于其参数的最大整数 |
| log | 计算其参数的自然对数 |
| max | 返回其两个参数中的最大值 |
| min | 返回其两个参数中的最小值 |
| pow | 计算第一个参数的第二个参数次幂的值 |
| round | 返回最接近其参数的 Long 值 |
| rint | 类似于 round，但返回 Double |
| signum | 返回其参数的符号 |
| sqrt | 计算其参数的平方根 |
| toDegrees | 采用以弧度表示的角度并计算其等效角度值 |
| toRadians | 采用以角度表示的角度并计算其等效弧度值 |

### 表 2.14 对象 Math 定义的字段

| 字段 | 描述 |
| :--- | :--- |
| E | e，自然对数的底 |
| Pi | 圆周率 π |
| MIN_INT | Int 类型的最小值；其他所有数值类型都有类似字段 |
| MAX_INT | Int 类型的最大值；其他所有数值类型都有类似字段 |
| EPS_FLOAT | 大于零的最小 Float 值 |
| EPS_DOUBLE | 大于零的最小 Double 值 |
| NEG_INF_DOUBLE | Double 类型的负无穷 |
| POS_INF_DOUBLE | Double 类型的正无穷 |
| NEG_INF_FLOAT | Float 类型的负无穷 |
| POS_INF_FLOAT | Float 类型的正无穷 |
| NaN_DOUBLE | Double 类型的"非数字" |
| NaN_FLOAT | Float 类型的"非数字" |

```
if ((0 / 0.0).isNaN)
    println("NaN")

if ((1 / 0.0).isInfinity)
    println("Infinity")

if ((-1 / 0.0).isNegInfinity)
    println("-Infinity")

if ((+1 / 0.0).isPosInfinity)
    println("+Infinity")
```

假设我们需要编写一个函数，将 Double 数字递增 EPS_DOUBLE。乍看这似乎是一项微不足道的任务，但并非如此。首先，我们需要检查参数是否为无穷或非数字。显然，在这种情况下，函数必须原样返回其参数。如果该数字不是无穷且确实是一个数字，那么我们将其转换为 64 位补码整数表示，仅仅是因为 Long 可以容纳 Double。正整数的 n 位补码表示是该整数的基 2 表示，左侧补 0 以总共得到 n 位。要进行双向转换，我们需要使用仅对相应 Java 对象可用的一些方法。至于其余代码，我们留给读者自行探究其作用。

```
def Increment(value: Double): Double = {
    if (value.isInfinity || value.isNaN)
        return value

    var signed64: Long =
        java.lang.Double.doubleToRawLongBits(value)
    if (signed64 < 0)
        signed64 = -1
    else
        signed64 += 1
    if (signed64 == Math.MIN_LONG) //= "-0", make it "+0"
        return 0;
    var tmp_value = java.lang.Double.longBitsToDouble(signed64)
    if (tmp_value.isNaN)
        return Math.NaN_DOUBLE
    else
        return tmp_value
}
```

以下两个测试都将打印 OK，从而验证我们的函数按预期工作：

```
if ((Increment(Math.MAX_DOUBLE)).isInfinity)
  println("OK")
else
  println("error")

if (Increment(0.0) == Math.EPS_DOUBLE)
  println("OK")
else
  println("error")
```

## 2.17 内部类

类和特质（参见第 3.3 节）可以在其他类和/或特质内部声明，称为 _内部_。使用内部类，可以“简单有效地连接逻辑相关的对象” [6]。为了演示内部类的工作原理，我们将借用 [6] 中的银行账户示例。在此示例中，最后一个操作始终表示为内部类的实例。图 2.2 中的代码展示了一个非常简化的银行账户类版本，它正好实现了此功能。

在内部类定义中，首先应该注意的是它们引入了一个作用域。在内部类外部定义的所有字段和方法均可从内部类内部访问，但是，在内部类内部定义的方法和字段

```
class BankAccount(val number: Long) {
  private var balance = 0L
  private var lastAct: Action = null

  class Action(val act: String, val amount: Long) {
    override def toString =
      number + " : " + act + " " + amount
  }

  def deposit(amount: Long) {
    balance += amount
    lastAct = new Action("deposit", amount)
  }

  def withdraw(amount: Long) {
    balance -= amount
    lastAct = new Action("withdraw", amount)
  }
}
```

对类外部不可见。因此，如果我们在类 BankAccount 中添加一个字段 act，那么 Action 内部的名称 act 将不再指类 BankAccount 的字段。可以说，内部类内部的定义隐藏或遮蔽了紧邻内部类外部的相应定义。当字段或方法被内部类继承时，也会发生遮蔽。因此，在内部类中使用简单名称时，它们指的是内部类的成员，无论这些成员是声明的还是继承的。封闭类的成员可以通过限定 this 表达式显式访问。特别是，如果在类 Y 内部定义的类 Z 有一个方法 m，那么如果类 Y 有一个同名的已定义或继承的方法，可以在 Z 内部的代码中使用 Y.this.m 来引用它。例如，如果以下定义是类 BankAccount 的一部分

```
val act = "surprise!"
```

那么它可以在 Action 内部通过以下表达式访问：

```
BankAccount.this.act
```

同样，如果类 Y 扩展类 X，那么我们可以在 Z 中定义的代码中使用 Y.super.m 来引用方法 m 的超类实现。

## 2.18 包

包用于对类进行分组，因此可以用于将源代码分离到多个源文件中。Scala 包与 Java 包类似。包名由句点分隔的单词组成。Java 包名的第一部分表示创建该包的组织，而名称的其余部分反映包的内容。此外，Java 包名还反映其目录结构。大致上，这对 Scala 包也成立。例如，以下声明

```
package scala.util.logging
```

意味着目录 scala/util/logging 是该包所在的位置。但是 Scala 包与 Java 包不同，因为 Scala 已纳入从 C# 借用的思想。特别是，可以在一个包内声明另一个包，从而形成嵌套包的层次结构。每个嵌套声明都用花括号括起来：

