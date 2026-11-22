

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

## 04 运算符和控制语句

### 目标

- 了解Java编程语言支持的运算符类型
- 使用不同类型的运算符
- 学习控制语句的概念
- 探索Java支持的控制语句类型

Java程序与其他编程语言的程序类似，使用变量、字面量、数据类型、运算符和数组来执行程序逻辑并产生所需结果。你在Java中使用不同类型的运算符来对变量执行操作以执行程序逻辑。例如，+运算符用于对两个或多个数值变量进行加法运算。

Java程序中的指令按顺序执行，即按层级一个接一个地执行。有时，你可能需要更改程序的这种顺序执行以获得所需输出。为此，Java提供了一些流程控制语句，这些语句有效地更改程序的顺序控制流。

本章首先讨论Java中支持的运算符类型。运算符允许程序员对操作数或值执行不同操作以产生所需结果。你可以使用运算符来比较两个值，执行算术运算，例如加法、减法、除法和乘法，并将值赋给变量。控制语句的概念（允许你更改程序执行流程）在本章中详细解释。

### 4.1 探索Java中的运算符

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

