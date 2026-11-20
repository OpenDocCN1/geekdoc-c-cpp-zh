

## 递归目录结构

要更好地理解递归的概念，让我们来看一个计算机用户非常熟悉的例子——计算机文件系统目录的递归定义。计算机通常将相关文件存储在目录中。目录可以是空的，可以包含文件，也可以包含其他目录（通常称为子目录）。这些子目录反过来也可能同时包含文件和目录。如果我们想要列出目录中的每个文件（包括目录子目录中的所有文件），我们需要创建一个方法，先列出初始目录的文件，然后对该目录的每个子目录进行递归调用以列出其中的文件。基本情况发生在到达不包含任何子目录的目录时。此时，原始目录中的所有文件都已列出，不再需要进一步递归。练习 18.26 要求你编写一个程序，递归遍历目录结构。

## 18.3 使用递归的示例：阶乘

让我们编写一个递归程序来执行一个流行的数学计算。考虑正整数 n 的阶乘，写作 n!（读作 "n 阶乘"），它是乘积

```
n · (n - 1) · (n - 2) · ... · 1
```

其中 1! 等于 1，0! 定义为 1。例如，5! 是 5 · 4 · 3 · 2 · 1 的乘积，等于 120。

整数（number ≥ 0）的阶乘可以使用 for 语句迭代（非递归）计算，如下所示：

```
factorial = 1;
for (int counter = number; counter >= 1; counter--) {
	factorial *= counter;
}
```

对于大于 1 的整数，阶乘计算的递归声明是通过观察以下关系得出的：

```
n! = n · (n - 1)!
```

例如，5! 显然等于 5 · 4!，如下方程所示：

```
5! = 5 · 4 · 3 · 2 · 1
5! = 5 · (4 · 3 · 2 · 1)
5! = 5 · (4!)
```

5! 的求值过程如图 18.2 所示。图 18.2(a) 显示了递归调用的连续过程，直到 1!（基本情况）被求值为 1，从而终止递归。图 18.2(b) 显示了每个递归调用返回给其调用者的值，直到最终值被计算并返回。

图 18.3 使用递归计算并打印整数 0 到 21 的阶乘。递归方法 factorial（第 6–13 行）首先测试确定终止条件（第 7 行）是否为真。如果 number 小于或等于 1（基本情况），factorial 返回 1，不再需要进一步递归，方法返回。（在此示例中调用方法 factorial 的前提条件是其参数必须为非负。）如果 number 大于 1，第 11 行将问题表示为 number 与对 factorial 的递归调用的乘积，该递归调用求解 number - 1 的阶乘，这是比原始计算 factorial(number) 稍小的问题。

![](img/4280821619cd5e3c795c4b5e26f298e0_812_0.png)

### 图 18.2 | 5! 的递归求值。

> **常见编程错误 18.1**
> 要么省略基本情况，要么编写递归步骤不正确，使其不趋于基本情况，都可能导致称为无限递归的逻辑错误，其中递归调用会持续进行，直到内存耗尽或方法调用栈溢出。此错误类似于迭代（非递归）解决方案中的无限循环问题。

```
1 // Fig. 18.3: FactorialCalculator.java
2 // Recursive factorial method.
3
4 public class FactorialCalculator {
5 // recursive method factorial (assumes its parameter is >= 0)
6 public static long factorial(long number) {
7 if (number <= 1) // test for base case
8 return 1; // base cases: 0! = 1 and 1! = 1
9 }
10 else // recursion step
11 return number * factorial(number - 1);
12 }
13
14 public static void main(String[] args) {
15 // calculate the factorials of 0 through 21
16 for (int counter = 0; counter <= 21; counter++) {
```

### 图 18.3 | 递归阶乘方法。（第 1 部分，共 2 部分）。

```
18 System.out.printf("%d! = %d%n", counter, factorial(counter));
19 }
20 }
21 }
```

```
0! = 1
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
...
12! = 479001600 — 12! causes overflow for int variables
...
20! = 2432902008176640000
21! = -4249290049419124848 — 21! causes overflow for long variables
```

### 图 18.3 | 递归阶乘方法。（第 2 部分，共 2 部分。）

main 方法（第 15–20 行）显示 0–21 的阶乘。对 factorial 方法的调用发生在第 18 行。factorial 方法接收 long 类型的参数并返回 long 类型的结果。程序的输出显示阶乘值增长非常快。我们使用 long 类型（可以表示相对较大的整数），以便程序可以计算大于 12! 的阶乘。不幸的是，factorial 方法产生大值的速度如此之快，以至于当我们尝试计算 21! 时会超过 long 的最大值，如程序输出的最后一行所示。

由于整数类型的限制，计算较大数字的阶乘最终可能需要使用 float 或 double 变量。这指出了某些编程语言的一个弱点——即它们不易扩展新类型以处理独特的应用程序要求。如第 9 章所示，Java 是一种可扩展语言，允许我们在需要时创建任意大的整数。事实上，java.math 包提供了 BigInteger 和 BigDecimal 类，专门用于原始类型无法执行的任意精度计算。您可以在以下网址了解这些类的更多信息：

http://docs.oracle.com/javase/8/docs/api/java/math/BigInteger.html http://docs.oracle.com/javase/8/docs/api/java/math/BigDecimal.html

使用 Lambda 和 Stream 计算阶乘 如果您已阅读第 17 章，请考虑做练习 18.28，它要求您使用 lambda 和流而不是递归来计算阶乘。

## 18.4 使用 BigInteger 重新实现类 FactorialCalculator

图 18.4 使用 BigInteger 变量重新实现类 FactorialCalculator。为了演示 long 变量无法存储的更大值，我们计算 0–50 的阶乘。第 3 行从 java.math 包导入 BigInteger 类。新的 factorial 方法（第 7–15 行）接收 BigInteger 作为参数并返回 BigInteger。

- 1. 本书示例的 main 方法中的 for 循环可以使用 IntStream 及其 rangeClosed 和 forEach 方法实现为 lambda 和流（参见练习 18.27）。

```
// Fig. 18.4: FactorialCalculator.java
// Recursive factorial method.
import java.math.BigInteger;

public class FactorialCalculator {
   // recursive method factorial (assumes its parameter is >= 0)
   public static BigInteger factorial(BigInteger number) {
      if (number.compareTo(BigInteger.ONE) <= 0) { // test base case
         return BigInteger.ONE; // base cases: 0! = 1 and 1! = 1
      }
      else { // recursion step
         return number.multiply(
            factorial(number.subtract(BigInteger.ONE)));
      }
   }

   public static void main(String[] args) {
      // calculate the factorials of 0 through 50
      for (int counter = 0; counter <= 50; counter++) {
         System.out.printf("%d! = %d%n", counter,
            factorial(BigInteger.valueOf(counter)));
      }
   }
}
```

```
0! = 1
1! = 1
2! = 2
3! = 6
...
21! = 51090942171709440000 // 21! and larger values no longer cause overflow
22! = 1124000727777607680000
...
47! = 2586232415111681807642694535167390589512963281920000000000
48! = 1241391559253607270628824904737373058521486354677760000000000
49! = 608281864034267560872252163321692278588475528318379210240000000000
50! = 30414093201713378043612608166064768844377741558754531058059021000000000000
```

### 图 18.4 | 使用递归方法的阶乘计算。

由于 BigInteger 不是原始类型，我们不能对 BigInteger 使用算术、关系和相等运算符；相反，我们必须使用 BigInteger 方法来执行这些任务。第 8 行使用 BigInteger 方法 compareTo 测试基本情况。此方法将调用该方法的 BigInteger number 与方法的 BigInteger 参数进行比较。如果调用该方法的 BigInteger 小于参数，则该方法返回 –1；如果相等，则返回 0；如果调用该方法的 BigInteger 大于参数，则返回 1。第 8 行将 BigInteger number 与表示整数值 1 的 BigInteger 常量 ONE 进行比较。如果 compareTo 返回 –1 或 0，则 number 小于或等于 1（基本情况），方法返回常量

