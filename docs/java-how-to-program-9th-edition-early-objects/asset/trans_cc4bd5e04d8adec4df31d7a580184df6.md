

## 代数和 Java 表达式示例

现在让我们根据运算符优先级规则来考虑几个表达式。每个示例都列出一个代数表达式及其 Java 等效表达式。以下是五项算术平均数（平均值）的示例：

```
Algebra: m = (a + b + c + d + e) / 5
Java: m = ( a + b + c + d + e ) / 5;
```

需要括号是因为除法的优先级高于加法。整个量 (a + b + c + d + e) 将被 5 除。如果错误地省略了括号，我们将得到 a + b + c + d + e / 5，其计算结果为

```
a + b + c + d + e / 5
```

以下是直线方程的示例：

```
Algebra: y = mx + b
Java: y = m * x + b;
```

不需要括号。乘法运算符首先应用，因为乘法的优先级高于加法。赋值最后发生，因为它的优先级低于乘法或加法。

以下示例包含余数（%）、乘法、除法、加法和减法运算：

```
Algebra: z = pr % q + w/x - y
Java: z = p * r % q + w / x - y;
6 1 2 3 4 5
```

语句下方的带圈数字指示 Java 应用运算符的顺序。*、% 和 / 运算首先按从左到右的顺序计算（即，它们从左到右结合），因为它们的优先级高于 + 和 -。接下来计算 + 和 - 运算。这些运算也按从左到右的顺序应用。赋值（=）运算符最后计算。

## 二次多项式的求值

为了更好地理解运算符优先级规则，请考虑包含二次多项式 ax^2 + bx + c 的赋值表达式的求值。

```
y = a * x * x + b * x + c;
6 1 2 4 3 5
```

乘法运算首先按从左到右的顺序计算（即，它们从左到右结合），因为它们的优先级高于加法。（Java 中没有用于幂运算的算术运算符，因此 x^2 表示为 x * x。第 5.4 节展示了执行幂运算的替代方法。）接下来按从左到右的顺序计算加法运算。假设 a、b、c 和 x 初始化（赋值）如下：a = 2，b = 3，c = 7 和 x = 5。图 2.13 说明了运算符应用的顺序。

```
Step 1. y = 2 * 5 * 5 + 3 * 5 + 7; (Leftmost multiplication)
        2 * 5 is 10
Step 2. y = 10 * 5 + 3 * 5 + 7; (Leftmost multiplication)
        10 * 5 is 50
Step 3. y = 50 + 3 * 5 + 7; (Multiplication before addition)
        3 * 5 is 15
Step 4. y = 50 + 15 + 7; (Leftmost addition)
        50 + 15 is 65
Step 5. y = 65 + 7; (Last addition)
        65 + 7 is 72
Step 6. y = 72 (Last operation—place 72 in y)
```

图 2.13 | 二次多项式求值的顺序。

您可以使用冗余括号（不必要的括号）来使表达式更清晰。例如，前面的语句可以加括号如下：

```
y = ( a * x * x ) + ( b * x ) + c;
```

## 2.8 决策：相等性和关系运算符

条件是可以为真或假的表达式。本节介绍 Java 的 if 选择语句，它允许程序根据条件的值做出决策。例如，条件“成绩大于或等于 60”确定学生是否通过了考试。如果 if 语句中的条件为真，则执行 if 语句的主体。如果条件为假，则不执行主体。我们很快就会看到一个示例。

if 语句中的条件可以使用相等运算符（== 和 !=）和关系运算符（>, <, >= 和 <=）来形成，如图 2.14 总结所示。两个相等运算符具有相同的优先级，其优先级低于关系运算符。相等运算符从左到右结合。所有关系运算符都具有相同的优先级，并且也从左到右结合。

图 2.15 使用六个 if 语句来比较用户输入的两个整数。如果这些 if 语句中的任何一个的条件为真，则与该 if 语句关联的语句执行；否则，跳过该语句。我们使用 Scanner 从用户输入整数并将其存储在变量 number1 和 number2 中。程序比较数字并显示为真的比较结果。

| 标准代数相等或关系运算符 | Java 相等或关系运算符 | 示例 Java 条件 | Java 条件的含义 |
| :--- | :--- | :--- | :--- |
| **相等运算符** | | | |
| = | == | x == y | x 等于 y |
| ≠ | != | x != y | x 不等于 y |
| **关系运算符** | | | |
| > | > | x > y | x 大于 y |
| < | < | x < y | x 小于 y |
| ≥ | >= | x >= y | x 大于或等于 y |
| ≤ | <= | x <= y | x 小于或等于 y |

图 2.14 | 相等和关系运算符。

```
// Fig. 2.15: Comparison.java
// Compare integers using if statements, relational operators
// and equality operators.
import java.util.Scanner; // program uses class Scanner

public class Comparison
{
   // main method begins execution of Java application
   public static void main( String[] args )
   {
      // create Scanner to obtain input from command line
      Scanner input = new Scanner( System.in );

      int number1; // first number to compare
      int number2; // second number to compare

      System.out.print( "Enter first integer: " ); // prompt
      number1 = input.nextInt(); // read first number from user

      System.out.print( "Enter second integer: " ); // prompt
      number2 = input.nextInt(); // read second number from user

      if ( number1 == number2 )
         System.out.printf( "%d == %d\n", number1, number2 );

      if ( number1 != number2 )
         System.out.printf( "%d != %d\n", number1, number2 );

      if ( number1 < number2 )
         System.out.printf( "%d < %d\n", number1, number2 );
   }
}
```

图 2.15 | 使用 if 语句、关系运算符和相等运算符比较整数。（第 1 部分，共 2 部分）。

```
if ( number1 > number2 )
    System.out.printf( "%d > %d\n", number1, number2 );

if ( number1 <= number2 )
    System.out.printf( "%d <= %d\n", number1, number2 );

if ( number1 == number2 )
    System.out.printf( "%d == %d\n", number1, number2 );
} // end method main
} // end class Comparison
```

```
Enter first integer: 777
Enter second integer: 777
777 == 777
777 <= 777
777 >= 777
```

```
Enter first integer: 1000
Enter second integer: 2000
1000 != 2000
1000 < 2000
1000 <= 2000
```

```
Enter first integer: 2000
Enter second integer: 1000
2000 != 1000
2000 > 1000
2000 >= 1000
```

图 2.15 | 使用 if 语句、关系运算符和相等运算符比较整数。（第 2 部分，共 2 部分）。

类 Comparison 的声明从第 6 行开始
public class Comparison

类的 main 方法（第 9–40 行）开始程序的执行。第 12 行
Scanner input = new Scanner( System.in );
声明 Scanner 变量 input 并将其分配给从标准输入（即键盘）输入数据的 Scanner。

第 14–15 行

```
int number1; // first number to compare
int number2; // second number to compare
```

声明用于存储从用户输入的值的 int 变量。

第 17–18 行

```
System.out.print( "Enter first integer: " ); // prompt
number1 = input.nextInt(); // read first number from user
```

分别提示用户输入第一个整数并输入值。输入值存储在变量 number1 中。

### 第 20–21 行

```
System.out.print( "Enter second integer: " ); // prompt
number2 = input.nextInt(); // read second number from user
```

分别提示用户输入第二个整数并输入值。输入值存储在变量 number2 中。

### 第 23–24 行

```
if ( number1 == number2 )
   System.out.printf( "%d == %d\n", number1, number2 );
```

比较 number1 和 number2 的值以确定它们是否相等。if 语句始终以关键字 if 开头，后跟括号中的条件。if 语句期望其主体中有一条语句，但如果将它们括在一组花括号（{}）中，则可以包含多条语句。此处显示的主体语句的缩进不是必需的，但它通过强调第 24 行的语句是从第 23 行开始的 if 语句的一部分来提高程序的可读性。只有当变量 number1 和 number2 中存储的数字相等（即条件为真）时，第 24 行才会执行。第 26–27、29–30、32–33、35–36 和 38–39 行的 if 语句分别使用运算符 !=、<、>、<= 和 >= 比较 number1 和 number2。如果一个或多个 if 语句中的条件为真，则执行相应的主体语句。

> **常见编程错误 2.6**
> 将相等运算符 == 与赋值运算符 = 混淆可能导致逻辑错误或语法错误。相等运算符应读作“等于”，而赋值运算符应读作“获得”或“获得值为”。为了避免混淆，有些人将相等运算符读作“双等号”或“等于等于。”

> **良好编程实践 2.11**
> 在程序中每行只放置一条语句可以提高程序的可读性。

每个 if 语句的第一行末尾没有分号 (;)。这样的分号会在执行时导致逻辑错误。例如，

```
if ( number1 == number2 ); // logic error
System.out.printf( "%d == %d\n", number1, number2 );
```

实际上会被 Java 解释为

```
if ( number1 == number2 )
   ; // empty statement
System.out.printf( "%d == %d\n", number1, number2 );
```

其中单独一行的分号——称为空语句——是 if 语句条件为真时要执行的语句。当空语句执行时，不执行任何任务。然后程序继续执行输出语句，无论条件是真还是假，输出语句始终执行，因为输出语句不是 if 语句的一部分。

> **常见编程错误 2.7**
> 在 if 语句条件的右括号后立即放置分号通常是逻辑错误。

