

圆括号仍然是必需的。因此，对带有空形式参数列表的返回值方法的调用是：

```
methodName ()
```

在方法调用中，实际参数的数量及其数据类型必须按给定顺序与形式参数匹配。也就是说，实际参数和形式参数一一对应。

如前所述，返回值方法在表达式中被调用。该表达式可以是赋值语句的一部分，也可以是输出语句的一部分，或者是方法调用中的一个参数。程序中的方法调用会导致被调用方法的方法体执行。

> NOTE 请回顾，方法 main 的标题包含修饰符 static。本章的主要目标是学习如何编写自己的方法，并在 Java 应用程序中使用它们。因此，你将在本章学习编写的方法将在方法 main 和/或包含应用程序的类的其他方法中被调用（使用）。因为静态方法不能调用类的另一个非静态方法，所以你将在本章学习编写的方法的标题将包含修饰符 static。第 8 章详细讨论了类的静态方法（成员）。

接下来，我们描述返回值方法如何返回其值。

## return 语句

返回值方法使用 return 语句来返回其值；也就是说，当方法完成其任务时，它会传回一个值。

### 语法：return 语句

return 语句具有以下语法：

```
return expr;
```

其中 expr 是变量、常量值或表达式。对 expr 求值并返回其值。expr 计算出的值的数据类型应与方法的返回类型兼容。

在 Java 中，return 是保留字。

当 return 语句在方法中执行时，方法立即终止，控制权返回给调用者。

为了将本节的思想付诸实践，我们将编写一个确定两个数中较大值的方法。由于该方法比较两个数，因此该方法有两个参数，且两个参数都是数字。假设这些数字的数据类型是浮点数——例如，double。由于较大的数是 double 类型，该方法的数据类型也是 double。让我们将此方法命名为 larger。完成此方法只需要方法体。因此，按照方法的语法，你可以这样编写此方法：

```
public static double larger(double x, double y)
{
   double max;
   if (x >= y)
      max = x;
   else
      max = y;
   return max;
}
```

请注意，方法 larger 使用了一个额外的变量 max（称为局部声明），其中 max 是方法 larger 局部的变量。图 7-1 描述了方法 larger 的各个部分。

![](img/385f0ac1812333f7bf8ea10e955cbe13_433_0.png)

图 7-1 方法 larger 的各个部分

假设 num、num1 和 num2 是 int 变量。还假设 num1 = 45.75 和 num2 = 35.50。图 7-2 显示了对方法 larger 的各种调用。

![](img/385f0ac1812333f7bf8ea10e955cbe13_434_0.png)

图 7-2 方法调用

请注意，你可以这样编写方法 larger：

```
public static double larger(double x, double y)
{
   if (x > y)
      return x;
   else
      return y;
}
```

由于方法中 return 语句的执行会终止方法，因此方法 larger 的前面定义也可以（不使用 else 关键字）写成：

```
public static double larger(double x, double y)
{
   if (x > y)
      return x;

   return y;
}
```

> NOTE return 语句可以出现在方法中的任何位置。请回顾，一旦 return 语句执行，所有后续语句都将被跳过。因此，最好在计算出值后立即返回它。

## 示例 7-2

既然方法 larger 已经编写完成，以下 Java 代码进一步说明了如何使用它：

```java
double firstNum = 13;
double secondNum = 36;
double maxNum;
```

考虑以下语句：

```java
System.out.println("The larger of 5 and 6 is "
+ larger(5, 6)); //Line 1
System.out.println("The larger of " + firstNum
+ " and " + secondNum + " is "
+ larger(firstNum, secondNum)); //Line 2
System.out.println("The larger of " + firstNum
+ " and 29 is " + larger(firstNum, 29)); //Line 3
maxNum = larger(38.45, 56.78); //Line 4
```

- 在第 1 行中，表达式 larger(5, 6) 是一个方法调用，5 和 6 是实际参数。该语句输出 5 和 6 中的较大值，即 6。
- 在第 2 行中，表达式 larger(firstNum, secondNum) 是一个方法调用。这里，firstNum 和 secondNum 是实际参数。该语句输出 firstNum 和 secondNum 中的较大值，即 36。
- 在第 3 行中，表达式 larger(firstNum, 29) 也是一个方法调用。这里，firstNum 和 29 是实际参数。
- 在第 4 行中，表达式 larger(38.45, 56.78) 是一个方法调用。在此调用中，实际参数是 38.45 和 56.78。在此语句中，方法 larger 返回的值被赋给变量 maxNum。

> NOTE 在方法调用中，你只指定实际参数，而不指定其数据类型。例如，在示例 7-2 中，第 1、2、3、4 行的语句展示了如何使用实际参数调用方法 larger。但是，以下语句包含对方法 larger 的错误调用，并会导致语法错误。（假设所有变量都已正确声明。）
>
> ```
> x = larger(int one, 29);    //illegal
> y = larger(int one, int 29); //illegal
> System.out.println(larger(int one, int two)); //illegal
> ```

## 最终程序

你现在已经掌握足够的知识来编写整个程序、编译它并运行它。以下程序使用方法 larger 和 main 来确定两个数中的较大值：

```java
//Program: Larger of two numbers
import java.util.*;
public class LargerNumber
{
   static Scanner console = new Scanner(System.in);
   public static void main(String[] args)
   {
       double num1; //Line 1
       double num2; //Line 2
       System.out.println("Line 3: The larger of "
           + "5.6 and 10.8 is "
           + larger(5.6, 10.8)); //Line 3
       System.out.print("Line 4: Enter two "
           + "numbers: "); //Line 4
       num1 = console.nextDouble(); //Line 5
       num2 = console.nextDouble(); //Line 6
       System.out.println(); //Line 7
       System.out.println("Line 8: The larger of "
           + num1 + " and " + num2 + " is "
           + larger(num1, num2)); //Line 8
   }
}

public static double larger(double x, double y)
{
    double max;
    if (x >= y)
        max = x;
    else
        max = y;
    return max;
}
```

示例运行：（在此示例运行中，用户输入被遮阴。）

```
Line 3: The larger of 5.6 and 10.8 is 10.8
Line 4: Enter two numbers: 34 43
Line 8: The larger of 34.0 and 43.0 is 43.0
```

> NOTE 你可以以任何顺序将方法放在类中。

> NOTE 返回值方法必须返回一个值。考虑以下方法 secret，它接受一个 int 值作为参数。如果参数 x 的值大于 5，则应返回 x 的值；否则，也应返回 x 的值。

```java
public static int secret(int x)
{
    if (x > 5) //Line 1
        return 2 * x; //Line 2
}
```

由于这是一个 int 类型的返回值方法，它必须返回一个 int 类型的值。假设 x 的值为 10。那么，第 1 行中的表达式 x > 5 求值为 true。因此，第 2 行中的 return 语句返回值 20。现在假设 x 是 3。第 1 行中的表达式 x > 5 现在求值为 false。因此 if 语句失败，第 2 行中的 return 语句不执行。然而，方法体中没有更多语句可执行。因此，如果 x 的值小于或等于 5，该方法不包含任何有效的 return 语句来返回 x 的值。事实上，在这种情况下，编译器会生成诸如“缺少 return 语句”之类的错误消息。

方法 secret 的正确定义是：

```java
public static int secret(int x)
{
   if (x > 5)       //Line 1
      return 2 * x; //Line 2
   return x;        //Line 3
}
```

在这里，如果 x 的值小于或等于 5，则第 3 行中的 return 语句执行，返回 x 的值。另一方面，如果 x 的值为 10 等，则第 2 行中的 return 语句执行，返回值 20 并终止方法。

（return 语句：一项预防措施）如果编译器能够确定在执行过程中程序中的某些语句永远不会被到达，那么它将生成语法错误。例如，考虑以下方法：

```java
public static int funcReturnStatementError(int z)
{
   return z;
   System.out.println(z);
}
```

方法 funcReturnStatementError 中的第一条语句是 return 语句。因此，如果此方法执行，则输出语句 System.out.println(z) ; 将永远不会执行。在这种情况下，当编译器编译此方法时，它将生成两个语法错误，一个指定语句 System.out.println(z) ; 是不可达的，第二个指定输出语句后缺少 return 语句。即使你在输出语句后包含一个 return 语句，编译器仍然会生成语句 System.out.println(z) ; 是不可达的错误。因此，编写方法定义时应小心。说明此类错误的其他方法可以在 www.cengagebrain.com 的 Additional Student Files 中找到。程序的名称是 TestReturnStatement.java。

