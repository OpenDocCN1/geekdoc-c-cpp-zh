

## 第 2.5.6 节 在计算中使用变量

- 语句中具有值的部分称为表达式（第 100 页）。

## 第 2.5.7 节 显示计算结果

- 格式说明符 %d（第 100 页）是 int 值的占位符。

## 第 2.5.9 节 在独立语句中声明和初始化变量

- 变量在程序中使用之前必须被赋值。
- 赋值运算符 =（第 101 页）使程序能够给变量赋值。

## 第 2.6 节 内存概念

- 变量名（第 101 页）对应计算机内存中的位置。每个变量都有一个名称、一个类型、一个大小和一个值。
- 放入内存位置的值会替换该位置的先前值，先前值将丢失。

## 第 2.7 节 算术

- 算术运算符（第 102 页）是 +（加法）、-（减法）、*（乘法）、/（除法）和 %（余数）。
- 整数除法（第 103 页）产生整数商。
- 余数运算符 %（第 103 页）产生除法后的余数。
- 算术表达式必须以直线形式编写（第 103 页）。
- 如果表达式包含嵌套括号（第 103 页），则最内层的一组括号首先被求值。
- Java 按运算符优先级规则确定的精确顺序对算术表达式中的运算符进行求值（第 103 页）。
- 当我们说运算符从左到右应用时，我们指的是它们的结合性（第 104 页）。有些运算符从右到左结合。
- 冗余括号（第 105 页）可以使表达式更清晰。

## 第 2.8 节 决策：相等和关系运算符

- if 语句（第 106 页）基于条件的值（true 或 false）做出决策。
- if 语句中的条件可以使用相等（== 和 !=）和关系（>, <, >= 和 <=）运算符形成（第 106 页）。
- if 语句以关键字 if 开头，后跟括号中的条件，并期望其主体中有一条语句。必须在多语句主体周围包含大括号。

## 自测练习

- 2.1 在以下每个语句中填空：
  - a) 一个(n) ______ 和一个(n) ______ 开始和结束每个方法的主体。
  - b) 可以使用 ______ 语句来做出决策。
  - c) ______ 开始行尾注释。
  - d) ______ 和 ______ 称为空白字符。
  - e) ______ 保留供 Java 使用。
  - f) Java 应用程序从方法 ______ 开始执行。
  - g) 方法 ______ 和 ______ 在命令窗口中显示信息。

- 2.2 判断以下每项是否正确。如果错误，请解释原因。
  - a) 注释会导致计算机在程序执行时在屏幕上显示 // 后面的文本。
  - b) 所有变量在声明时都必须指定类型。
  - c) Java 认为变量 number 和 NuMbeR 是相同的。
  - d) 余数运算符 (%) 只能与整数操作数一起使用。
  - e) 算术运算符 *, /, %, + 和 - 都具有相同的优先级。
  - f) 标识符 _（下划线）在 Java 9 中是有效的。

### 2.3 编写语句以完成以下每个任务：

- a) 声明变量 c, thisIsAVariable, q76354 和 number 为 int 类型，并将每个初始化为 0。
- b) 提示用户输入一个整数。
- c) 输入一个整数并将结果赋给 int 变量 value。假设使用 Scanner 变量 input 从键盘读取值。
- d) 在命令窗口的一行中打印 "This is a Java program"。使用方法 System.out.println。
- e) 在命令窗口的两行中打印 "This is a Java program"。第一行应以 Java 结尾。使用方法 System.out.println 和两个 %s 格式说明符。
- f) 如果变量 number 不等于 7，则显示 "The variable number is not equal to 7"。

### 2.4 找出并更正以下每个语句中的错误：

- a) if (c < 7); {
       System.out.println("c is less than 7");
       }
- b) if (c => 7) {
       System.out.println("c is equal to or greater than 7");
       }

### 2.5 编写声明、语句或注释以完成以下每个任务：

- a) 说明程序将计算三个整数的乘积。
- b) 创建一个名为 input 的 Scanner，用于从标准输入读取值。
- c) 提示用户输入第一个整数。
- d) 从用户处读取第一个整数并将其存储在 int 变量 x 中。
- e) 提示用户输入第二个整数。
- f) 从用户处读取第二个整数并将其存储在 int 变量 y 中。
- g) 提示用户输入第三个整数。
- h) 从用户处读取第三个整数并将其存储在 int 变量 z 中。
- i) 计算变量 x, y 和 z 中包含的三个整数的乘积，并将结果存储在 int 变量 result 中。
- j) 使用 System.out.print 显示消息 "Product is "，后跟变量 result 的值。

- 2.6 使用你在练习 2.5 中编写的语句，编写一个完整程序，计算并打印三个整数的乘积。

## 自测练习答案

### 2.1

- a) 左大括号 ({)，右大括号 (})。b) if。c) //。d) 空格字符、换行符和制表符。
- e) 关键字。f) main。g) System.out.println 和 System.out.print。

### 2.2

自测练习 2.2 的答案是：

- a) 错误。注释在程序执行时不会导致任何操作。它们用于文档化程序并提高可读性。
- b) 正确。
- c) 错误。Java 区分大小写，因此这些变量是不同的。
- d) 错误。余数运算符在 Java 中也可以与非整数操作数一起使用。
- e) 错误。运算符 *, / 和 % 的优先级高于运算符 + 和 -。
- f) 错误。从 Java 9 开始，_（下划线）本身不再是有效标识符。

### 2.3 自测练习 2.3 的答案是：

- a) int c = 0;
     int thisIsAVariable = 0;
     int q76354 = 0;
     int number = 0;
- b) System.out.print("Enter an integer: ");
- c) int value = input.nextInt();
- d) System.out.println("This is a Java program");
- e) System.out.printf("%s\n%s\n", "This is a Java", "program");
- f) if (number != 7) {
       System.out.println("The variable number is not equal to 7");
       }

### 2.4 自测练习 2.4 的答案是：

- a) 错误：if 条件 (c < 7) 的右括号后有分号。结果，无论 if 中的条件是否为真，输出语句都会执行。更正：删除右括号后的分号。
- b) 错误：关系运算符 => 不正确。更正：将 => 改为 >=。

### 2.5 自测练习 2.5 的答案是：

- a) // Calculate the product of three integers
- b) Scanner input = new Scanner(System.in);
- c) System.out.print("Enter first integer: ");
- d) int x = input.nextInt();
- e) System.out.print("Enter second integer: ");
- f) int y = input.nextInt();
- g) System.out.print("Enter third integer: ");
- h) int z = input.nextInt();
- i) int result = x * y * z;
- j) System.out.printf("Product is %d%n", result);

### 2.6 自测练习 2.6 的答案是：

```java
// Ex. 2.6: Product.java
// Calculate the product of three integers.
import java.util.Scanner; // program uses Scanner

public class Product {
   public static void main(String[] args) {
      // create Scanner to obtain input from command window
      Scanner input = new Scanner(System.in);

      System.out.print("Enter first integer: "); // prompt for input
      int x = input.nextInt(); // read first integer

      System.out.print("Enter second integer: "); // prompt for input
      int y = input.nextInt(); // read second integer

      System.out.print("Enter third integer: "); // prompt for input
      int z = input.nextInt(); // read third integer
19 int result = x * y * z; // calculate product of numbers
20
21 System.out.printf( "Product is %d\n", result );
22 } // end method main
23 } // end class Product
```

```
Enter first integer: 10
Enter second integer: 20
Enter third integer: 30
Product is 6000
```

## 练习

### 2.7

在以下每个语句中填空：

- a) _____ 用于文档化程序并提高其可读性。
- b) 可以在 Java 程序中使用(n) _____ 做出决策。
- c) 与乘法具有相同优先级的算术运算符是 _____ 和 _____。
- d) 当算术表达式中的括号嵌套时，_____ 组括号首先被求值。
- e) 计算机内存中在程序执行期间不同时间可能包含不同值的位置称为(n) _____。

### 2.8

编写 Java 语句以完成以下每个任务：

- a) 显示消息 "Enter an integer: "，并将光标留在同一行。
- b) 将变量 b 和 c 的乘积赋给整数变量 a。
- c) 使用注释说明程序执行示例工资单计算。

### 2.9

判断以下每项是否正确。如果错误，请解释原因。

- a) 在以下表达式中，加法首先执行：a / b + (c + d) * 5。
- b) 以下都是有效的变量名：AccountValue, $value, value_in_5, account_no_1234, US$, her_sales_in$, his_Schecking_account, X1, _$, aBb, 和 _name。
- c) 在 2 + 3 * 4 / 5 中，加法具有最高优先级。
- d) 以下都是有效的变量名：name@email.com, 87, x%, 99er, 和 2_。

### 2.10

假设 x = 5 且 y = 1，以下每个语句显示什么？

- a) System.out.printf( "x = %d\n", x + 5 );
- b) System.out.printf( "Value of %d %d is %d\n", x, y, (x * y) );
- c) System.out.printf( "x is %d and y is %d\n", x, y );
- d) System.out.printf( "%d is not equal to %d\n", (x + y), (x * y) );

### 2.11

以下哪些 Java 语句包含值未被修改的变量？

- a) int m = (p + 2) + 3;
- b) System.out.println( "m = m + 1" );
- c) int m = p / 2;
- d) int j = k + 2;

### 2.12

已知 y = ax^2 + 5x + 2，以下哪些是该方程的正确 Java 语句？

- a) y = a * x * x + 5 * x + 2;
- b) y = a * x ^ x + 5 * (x * x) + 2;
- c) y = a * x * x + 5 * (x + 2);
- d) y = a * (x * x) + 5 * x + 2;
- e) y = a * x * (x + 5 * x) + 2;
- f) y = a * (x * x + 5 * x + 2);

