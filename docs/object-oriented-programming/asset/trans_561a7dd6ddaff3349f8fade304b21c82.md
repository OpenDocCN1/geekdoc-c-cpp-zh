

变量 j 也存储数字 11，因为在前缀表示法中，操作数的值在赋给另一个变量之前会递增或递减。图 9 显示了清单 9 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_256_0.png)

图 9：区分后增运算符和前增运算符

## 条件运算符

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

## 位运算符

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

## 特殊运算符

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

