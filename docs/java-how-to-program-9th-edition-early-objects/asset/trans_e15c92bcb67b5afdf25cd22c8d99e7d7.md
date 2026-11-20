

不包含任何子目录。此时，原始目录中的所有文件都已列出，无需进一步递归。

## 18.3 使用递归的示例：阶乘

让我们编写一个递归程序来执行一个常用的数学计算。考虑正整数 n 的 *阶乘*，写作 n!（读作 "n 阶乘"），它是乘积

n · (n - 1) · (n - 2) · ... · 1

其中 1! 等于 1，0! 定义为 1。例如，5! 是 5 · 4 · 3 · 2 · 1 的乘积，等于 120。

整数 number（其中 number >= 0）的阶乘可以使用以下语句迭代（非递归）计算：

```
factorial = 1;
for ( int counter = number; counter >= 1; counter-- )
    factorial *= counter;
```

通过观察以下关系，可以得出阶乘方法的递归声明：

n! = n · (n - 1)!

例如，5! 显然等于 5 · 4!，如以下等式所示：

5! = 5 · 4 · 3 · 2 · 1
5! = 5 · (4 · 3 · 2 · 1)
5! = 5 · (4!)

5! 的求值过程如图 18.2 所示。图 18.2(a) 显示了递归调用序列如何进行，直到 1!（基本情况）被求值为 1，这

![](img/7bdfb16b216e105fe58410de9f72b932_805_0.png)

图 18.2 | 5! 的递归求值。

终止递归。图 18.2(b) 显示了每个递归调用返回给其调用者的值，直到最终值被计算并返回。

图 18.3 使用递归来计算并打印 0–21 之间整数的阶乘。递归方法 factorial（第 7–13 行）首先测试以确定终止条件（第 9 行）是否为真。如果 number 小于或等于 1（基本情况），factorial 返回 1，无需进一步递归，方法返回 1。如果 number 大于 1，第 12 行将问题表示为 number 与对 factorial 的递归调用的乘积，该调用求解 number – 1 的阶乘，这是一个比原始计算 factorial( number ) 略小的问题。

```java
// Fig. 18.3: FactorialCalculator.java
// Recursive factorial method.
public class FactorialCalculator
{
   // recursive method factorial (assumes its parameter is >= 0)
   public long factorial( long number )
   {
      if ( number <= 1 ) // test for base case
         return 1; // base cases: 0! = 1 and 1! = 1
      else // recursion step
         return number * factorial( number - 1 );
   } // end method factorial

   // output factorials for values 0-21
   public static void main( String args[] )
   {
      // calculate the factorials of 0 through 21
      for ( int counter = 0; counter <= 21; counter++ )
         System.out.printf( "%d! = %d\n", counter, factorial( counter ) );
   } // end main
} // end class FactorialCalculator
```

```text
0! = 1
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
...
12! = 479001600 -- 12! causes overflow for int variables
...
20! = 2432902008176640000
21! = -4249290049419124848 -- 21! causes overflow for long variables
```

图 18.3 | 使用递归方法的阶乘计算。

### 常见编程错误 18.1

> 要么省略基本情况，要么错误地编写递归步骤，使其不收敛于基本情况，都可能导致称为无限递归的逻辑错误，其中递归调用会不断进行，直到内存耗尽。此错误类似于迭代（非递归）解决方案中的无限循环问题。

方法 main（第 16–21 行）显示 0–21 的阶乘。对 factorial 方法的调用发生在第 20 行。方法 factorial 接收 long 类型的参数并返回 long 类型的结果。程序的输出显示，阶乘值增长非常快。我们使用 long 类型（可以表示相对较大的整数），以便程序可以计算大于 12! 的阶乘。不幸的是，factorial 方法产生大值的速度非常快，以至于当我们尝试计算 21! 时，会超过 long 的最大值，如程序输出的最后一行所示。

由于整型类型的限制，计算较大数字的阶乘最终可能需要 float 或 double 变量。这指出了某些编程语言的一个弱点——即它们不易通过新类型来扩展以处理独特的应用程序要求。如第 9 章所见，Java 是一种可扩展语言，允许我们在需要时创建任意大的整数。事实上，包 java.math 提供了类 BigInteger 和 BigDecimal，专门用于原始类型无法执行的任意精度计算。您可以在以下网址了解这些类的更多信息：

download.oracle.com/javase/6/docs/api/java/math/BigInteger.html download.oracle.com/javase/6/docs/api/java/math/BigDecimal.html

### 使用类 BigInteger 重新实现类 FactorialCalculator

图 18.4 使用 BigInteger 变量重新实现类 FactorialCalculator。为了演示 long 变量无法存储的更大值，我们计算 0–50 数字的阶乘。第 3 行从包 java.math 导入类 BigInteger。新的 factorial 方法（第 8–15 行）接收 BigInteger 作为参数并返回 BigInteger。

```java
1 // Fig. 18.4: FactorialCalculator.java
2 // Recursive factorial method.
3
4 import java.math.BigInteger;
5
6 public class FactorialCalculator
7 {
8 // recursive method factorial (assumes its parameter is >= 0)
9 public static BigInteger factorial( BigInteger number )
10 {
11 if ( number.compareTo( BigInteger.ONE ) < 0 ) // test base case
12 return BigInteger.ONE; // base cases: 0! = 1 and 1! = 1
13 else // recursion step
14 return number.multiply(
15 factorial( number.subtract( BigInteger.ONE ) ) );
16 } // end method factorial
17
18 // output factorials for values 0-50
19 public static void main( String[] args )
20 {
21 // calculate the factorials of 0 through 50
22 for ( int counter = 0; counter <= 50; counter++ )
23 System.out.printf( "%d! = %d\n", counter,
24 factorial( BigInteger.valueOf( counter ) ) );
25 } // end class FactorialCalculator
```

```text
0! = 1
1! = 1
2! = 2
3! = 6
...
21! = 51090942171709440000 --- 21! and larger values no longer cause overflow
22! = 1124000727777607680000
...
47! = 258623241511168180642964355153611979969197632389120000000000
48! = 124139155925360762708228890473733750382512486345677760000000000
49! = 6082818640342675608722216332127913678527283138947102904000000000
50! = 30414093201713378043612608166064768844377741568960512000000000000
```

图 18.4 | 使用递归方法的阶乘计算。（第 2 部分，共 2 部分）。

由于 BigInteger 不是原始类型，我们不能对 BigInteger 对象使用算术、关系和相等运算符；相反，我们必须使用 BigInteger 方法来执行这些任务。第 10 行使用 BigInteger 方法 compareTo 测试基本情况。该方法将调用该方法的 BigInteger 与该方法的 BigInteger 参数进行比较。如果调用该方法的 BigInteger 小于参数，则该方法返回 -1；如果相等，则返回 0；如果调用该方法的 BigInteger 大于参数，则返回 1。第 10 行将 BigInteger number 与表示整数值 1 的 BigInteger 常量 ONE 进行比较。如果 compareTo 返回 -1 或 0，则 number 小于或等于 1（基本情况），方法返回常量 BigInteger.ONE。否则，第 13–14 行使用 BigInteger 方法 multiply 和 subtract 执行递归步骤，以实现将 number 乘以 number - 1 的阶乘所需的计算。程序的输出显示，BigInteger 轻松处理阶乘计算产生的大值。

## 18.4 使用递归的示例：斐波那契数列

斐波那契数列，

```
0, 1, 1, 2, 3, 5, 8, 13, 21, ...
```

以 0 和 1 开始，并具有每个后续斐波那契数是前两个数之和的属性。该数列在自然界中出现，并描述了一种螺旋形式。连续斐波那契数的比率趋于恒定值 1.618...，这个数被称为黄金比例或黄金分割点。人类倾向于认为黄金分割点在审美上令人愉悦。建筑师经常设计长宽比为黄金分割点的窗户、房间和建筑物。明信片通常也采用黄金分割点的长宽比设计。

```
fibonacci(0) = 0
fibonacci(1) = 1
fibonacci(n) = fibonacci(n - 1) + fibonacci(n - 2)
```

斐波那契计算有两个基本情况：fibonacci(0) 定义为 0，fibonacci(1) 定义为 1。图 18.5 中的程序使用方法 fibonacci（第 10–18 行）递归计算第 i 个斐波那契数。方法 main（第 21–26 行）测试 fibonacci，

