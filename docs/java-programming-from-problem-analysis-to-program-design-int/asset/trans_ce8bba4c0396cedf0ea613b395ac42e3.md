


case 3;
case 4;
case 5:
    System.out.println(n);
    break;
case 0:
    System.out.println();
    break;
}

d.
switch (n % 10)
{
    case 0:
    case 2:
    case 4:
    case 6:
    case 8:
        System.out.println("Even");
        break;
    case 1:
    case 3:
    case 5:
    case 7:
        System.out.println("Odd");
        break;
}

20. 假设输入为 5。以下 Java 代码执行后，alpha 的值是多少？（假设 alpha 是 int 变量，console 是已初始化为键盘的 Scanner 对象。）

```java
alpha = console.nextInt();
switch (alpha)
{
    case 1:
    case 2:
        alpha = alpha + 2;
        break;
    case 4:
        alpha++;
    case 5:
        alpha = 2 * alpha;
    case 6:
        alpha = alpha + 5;
        break;
    default:
        alpha--;
}
```

21. 假设输入为 3。以下 Java 代码执行后，beta 的值是多少？（假设所有变量均已正确声明。）

```java
beta = console.nextInt();
switch (beta)
{
    case 3:
        beta = beta + 3;
    case 1:
        beta++;
        break;
    case 5:
        beta = beta + 5;
    case 4:
        beta = beta + 4;
}
```

22. 假设输入为 6。以下 Java 代码执行后，a 的值是多少？（假设所有变量均已正确声明。）

```java
a = console.nextInt();
if (a > 0)
    switch (a)
    {
        case 1:
            a = a + 3;
        case 3:
            a++;
            break;
        case 6:
            a = a + 6;
        case 8:
            a = a * 8;
            break;
        default:
            a--;
    }
else
    a = a + 2;
```

23. 在以下代码中，纠正任何会阻止程序编译或运行的错误：

```java
public class Errors
{
    public static void main(String[] args)
    {
        int a, b;
        boolean found;
        System.out.print("Enter the first integer: ");
        a = console.nextInt();
        System.out.println();
        System.out.print("Enter the second integer: ");
        b = console.nextInt();
        if a > a * b && 10 < b
            found = 2 * a > b;
        else
        {
            found = 2 * a < b;
            if found
                a = 3;
            c = 15;
            if b
            {
                b = 0;
                a = 1;
            }
        }
    }
}
```

24. 以下程序包含错误。纠正它们，使程序能够运行并输出 w = 21。

```java
public class Mystery
{
    static final int ONE = 5;
    public static void main(String[] args)
    {
        int x, y, w, z;
        z = 9;
        if z > 10
            x = 12; y = 5, w = x + y + one;
        else
            x = 12; y = 4, w = x + y + one;
        System.out.println("w = " + w);
    }
}
```

25. 假设 str1、str2 和 str3 是 String 变量，且 str1 = "English"，str2 = "Computer Science"，str3 = "Programming"。求值以下表达式：

- a. str1.compareTo(str2) >= 0
- b. str1.compareTo("English") != 0
- c. str3.compareTo(str2) < 0
- d. str2.compareTo("Chemistry") >= 0

26. 编写以下程序中缺失的语句，使其提示用户输入两个数字。如果其中一个数字为 0，程序应输出一条消息，指示两个数字都必须非零。如果第一个数字大于第二个数字，则输出第一个数字除以第二个数字；如果第一个数字小于第二个数字，则输出第二个数字除以第一个数字；否则，输出两个数字的乘积。将输出格式设置为两位小数。

```java
import java.util.*;

public class Exercise26
{
   static Scanner console = new Scanner(System.in);

   public static void main(String[] args)
   {
      double firstNum, secondNum;

      System.out.print("Enter two nonzero numbers: ");
      firstNum = console.nextDouble();
      secondNum = console.nextDouble();
      System.out.println();

      //Missing statements
   }
}
```

## 编程练习

- 1. 编写一个程序，提示用户输入一个数字。程序随后应输出该数字，并显示一条消息，说明该数字是正数、负数还是零。

- 2. 编写一个程序，提示用户输入三个数字。程序随后应按非递减顺序输出这三个数字。

- 3. 编写一个程序，提示用户输入 0 到 35 之间的整数。如果该数字小于或等于 9，程序应输出该数字；否则，应为 10 输出 A，为 11 输出 B，为 12 输出 C，……，为 35 输出 Z。（提示：对于 >= 10 的数字，使用强制类型转换运算符 (char) ()。）

- 4. 以下程序中的语句顺序不正确。重新排列语句，使其提示用户输入形状类型（矩形、圆形或圆柱）以及形状的相应尺寸。程序随后输出关于形状的以下信息：对于矩形，输出面积和周长；对于圆形，输出面积和周长；对于圆柱，输出体积和表面积。重新排列语句后，程序应正确缩进。

```java
public class Ch4_PreExercise4
{
   public static void main(String[] args)
   {
      System.out.print("Enter the shape type: (rectangle, " 
         + "* circle, cylinder) ");
      shape = console.next();
      System.out.println();

   String shape

   if (shape.compareTo("rectangle") == 0)
   {
      System.out.print("Enter the height of the cylinder: ");
      height = console.nextDouble();
      System.out.println();

      System.out.print("Enter the width of the rectangle: ");
      width = console.nextDouble();
      System.out.println();

      System.out.print("Area of the circle = %.2f%n",
         (PI * Math.pow(radius, 2.0)));

      System.out.print("Perimeter of the rectangle = %.2f%n",
         (2 * (length + width)));
   }
   double length;
   double width;

   else if (shape.compareTo("circle") == 0)
   {
      System.out.print("Enter the length of the rectangle: ");
      length = console.nextDouble();
      System.out.println();

      System.out.print("Volume of the cylinder = %.2f%n",
         (PI * Math.pow(radius, 2.0) * height));
      System.out.print("Circumference of the circle: %.2f%n",
         (2 * PI * radius));
   }
   else if (shape.compareTo("cylinder") == 0)
   {
      double height;
      double radius;

      System.out.print("Enter the radius of the circle: ");
      radius = console.nextDouble();
      System.out.println();

      System.out.print("Enter the radius of the base of " 
         + "the cylinder: ");
      radius = console.nextDouble();
   }
   System.out.println();
   System.out.printf("Area of the rectangle = %.2f%n",
      (length * width));
   System.out.printf("Surface area of the cylinder: %.2f%n",
      (2 * PI * radius * height +
      2 * PI * Math.pow(radius, 2.0)));
   }
   else
   System.out.println("The program does not handle "
   + shape);
   }
   static Scanner console = new Scanner(System.in);
   static final double PI = 3.1416;
   }
   import java.util.*;
```

- 5. 编写一个程序，实现你在第 1 章练习 17 中设计的算法。

- 6. 在直角三角形中，一条边长度的平方等于另外两条边长度的平方和。编写一个程序，提示用户输入三角形三条边的长度，然后输出一条消息，指示该三角形是否为直角三角形。

- 7. 一盒饼干可装 24 块饼干，一个集装箱可装 75 盒饼干。编写一个程序，提示用户输入饼干总数。程序随后输出运输饼干所需的盒数和集装箱数。注意，每盒必须包含指定数量的饼干，每个集装箱必须包含指定数量的盒子。如果最后一盒饼干包含的饼干少于指定数量，可以丢弃它，并输出剩余饼干的数量。同样，如果最后一个集装箱包含的盒子少于指定数量，可以丢弃它，并输出剩余盒子的数量。

- 8. 一元二次方程 ax^2 + bx + c = 0（a != 0）的根由以下公式给出：

![](img/385f0ac1812333f7bf8ea10e955cbe13_280_0.png)

在此公式中，项 b^2 - 4ac 称为判别式。如果 b^2 - 4ac = 0，则方程有一个（重复）根。如果 b^2 - 4ac > 0，方程有两个实根。如果 b^2 - 4ac < 0，方程有两个复根。编写一个程序，提示用户输入 a（x^2 的系数）、b（x 的系数）和 c（常数项）的值，并输出方程根的类型。此外，如果 b^2 - 4ac >= 0，

