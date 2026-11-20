

完整程序如下：

```java
// Program: Print a triangle of stars
// Given the number of lines, this program prints a triangle of
// stars.

import java.util.*;

public class TriangleOfStars
{
    static Scanner console = new Scanner(System.in);

    public static void main(String[] args)
    {
        int numberOfLines;
        int numberOfBlanks;
        int counter = 1;

        System.out.print("Enter the number of star lines "
                + "(1 to 20) to be printed: ");
        numberOfLines = console.nextInt();
        System.out.println();

        while (numberOfLines < 0 || numberOfLines > 20)
        {
            System.out.println("The number of star lines should "
                    + "be between 1 and 20.");
            System.out.print("Enter the number of star lines "
                    + "(1 to 20) to be printed: ");
            numberOfLines = console.nextInt();
            System.out.println();
        }

        numberOfBlanks = 30;

        for (counter = 1; counter <= numberOfLines; counter++)
        {
            printStars(numberOfBlanks, counter);
            numberOfBlanks--;
        }
    } // end main

    public static void printStars(int blanks, int starsInLine)
    {
        int count = 1;

        for (count = 1; count <= blanks; count++)
            System.out.print(" ");

        for (count = 1; count <= starsInLine; count++)
            System.out.print("*");

        System.out.println();
    } //end printStars
}
```

## 示例运行：（在此示例运行中，用户输入部分有阴影。）

输入要打印的星号行数（1 到 20）：10

![](img/385f0ac1812333f7bf8ea10e955cbe13_448_0.png)

在方法 main 中，首先要求用户指定要打印多少行星号。（在此程序中，用户被限制为 20 行，因为最多 20 行的三角形网格可以很好地适应屏幕。）由于程序仅限制为 20 行，方法 main 中的 while 循环确保只有当行数在 1 到 20 之间时，程序才打印三角形星号网格。

## 作为参数的原始数据类型变量

在第 3 章中，您了解到 Java 有两类变量——原始类型变量和引用变量。在考虑带参数的 void 方法示例之前，让我们先对原始类型变量和引用变量作出如下观察。调用方法时，实际参数的值会被复制到对应的形式参数中。如果形式参数是原始数据类型的变量，那么在复制实际参数的值后，形式参数与实际参数之间没有任何连接。也就是说，形式参数拥有数据的自己的副本。因此，在程序执行期间，形式参数操作存储在其自身内存空间中的数据。示例 7-8 中的程序进一步说明了原始数据类型形式参数的工作原理。

### 示例 7-8

```java
//Example 7-8
//Program illustrating how a formal parameter of a
//primitive data type works.

public class PrimitiveTypeParameters          //Line 2
{
   public static void main(String[] args)          //Line 3
   { //Line 4
       int number = 6; //Line 5
       System.out.println("Line 6: Before calling"
       + " the method "
       + "primFormalParam, "
       + "number = " + number); //Line 6
       primFormalParam(number); //Line 7
       System.out.println("Line 8: After calling "
       + "the method "
       + "primFormalParam, "
       + "number = " + number); //Line 8
   } //end main //Line 9
   public static void primFormalParam(int num) //Line 10
   { //Line 11
       System.out.println("Line 12: In the method "
       + "primFormalParam, "
       + "before changing, num = "
       + num); //Line 12
       num = 15; //Line 13
       System.out.println("Line 14: In the method "
       + "primFormalParam, "
       + "after changing, num = "
       + num); //Line 15
   } //end primFormalParam //Line 16
}
```

### 示例运行

- 第 6 行：在调用方法 primFormalParam 之前，number = 6
- 第 12 行：在方法 primFormalParam 中，更改之前，number = 6
- 第 14 行：在方法 primFormalParam 中，更改之后，num = 15
- 第 8 行：在调用方法 primFormalParam 之后，number = 6

前面的程序工作原理如下。执行从方法 main 开始。第 5 行的语句声明并初始化 int 变量 number（参见图 7-3）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_449_0.png)

图 7-3 方法 main 及其变量 number

第 6 行的语句在调用方法 primFormalParam 之前输出 number 的值。第 7 行的语句调用方法 primFormalParam。变量 number 的值被传递给形式参数 num。控制权现在转移到方法 primFormalParam（参见图 7-4）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_450_0.png)

图 7-4 执行第 13 行语句之前的变量 number 和 num

第 12 行的语句在更改 num 的值之前输出 num 的值。第 13 行的语句将 num 的值更改为 15（参见图 7-5）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_450_1.png)

图 7-5 执行第 13 行语句之后的变量 number 和 num

第 14 行的语句输出 num 的值。该语句执行后，方法 primFormalParam 退出，控制权返回到方法 main 的第 8 行（参见图 7-6）。

![](img/385f0ac1812333f7bf8ea10e955cbe13_450_2.png)

图 7-6 执行第 13 行语句之后的变量 number 和 num

第 8 行的语句在调用方法 primFormalParam 之后输出 number 的值。如您从输出中所见，number 的值（如第 6 行和第 8 行语句的输出所示）保持不变，尽管其对应的形式参数 num 的值在方法 primFormalParam 内部被更改了。

复制数据后，原始数据类型的形式参数与实际参数没有任何连接，因此原始数据类型的形式参数无法将任何结果传回调用方法。当方法执行时，对形式参数所做的任何更改绝不会以任何方式影响实际参数。实际参数不知道形式参数发生了什么。因此，原始数据类型的形式参数无法将信息传递到方法之外；原始数据类型的形式参数仅在实际参数和形式参数之间提供单向链接。

## 作为参数的引用变量

示例 7-8 中的程序说明了原始数据类型形式参数的工作原理。现在假设形式参数是一个引用变量。在此，同样，实际参数的值被复制到对应的形式参数中，但有一点细微差别。请回顾，引用变量不会直接在其自身内存空间中存储数据。我们使用运算符 new 为特定类的对象分配内存，而该类类型的引用变量包含所分配内存空间的地址。因此，当我们将实际参数的值传递给对应的形式参数时，在复制实际参数的值后，实际参数和形式参数都引用同一内存空间，即同一对象。因此，如果形式参数更改对象的值，也会更改实际参数对象的值。

因为引用变量包含实际数据的地址（即内存位置），所以形式参数和实参都引用同一对象。因此，引用变量可以从方法传递一个或多个值，并可以更改实际参数的值。

将引用变量作为参数在三种情况下很有用：

- 当您希望从方法返回多个值时
- 当实际对象的值需要更改时
- 与复制大量数据相比，传递地址可以节省内存空间和时间

## 参数与内存分配

调用方法时，其形式参数和在方法体中声明的变量（称为局部变量）的内存会在方法数据区中分配。实际参数的值被复制到其对应形式参数的内存单元中。如果参数是对象（类类型），则实际参数和形式参数都引用同一内存空间。

## 作为参数的 String 类型引用变量：一项注意事项

请回顾，引用变量不直接包含数据。引用变量包含存储数据的内存空间的地址。我们使用运算符 new 来

