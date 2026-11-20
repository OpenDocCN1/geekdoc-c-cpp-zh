

## 8.15 使用 BigDecimal 进行精确货币计算

```java
6   public static void main(String[] args) {
7      PackageData packageData = new PackageData();
8
9      // output String representation of packageData
10     System.out.printf("After instantiation:%n%s%n%n", packageData);
11
12     // change package access data in packageData object
13     packageData.number = 77;
14     packageData.string = "Goodbye";
15
16     // output String representation of packageData
17     System.out.printf("%nAfter changing values:%n%s%n", packageData);
18   }
19
20   }
21   // class with package access instance variables
22   class PackageData {
23      int number = 0; // package-access instance variable
24      String string = "Hello"; // package-access instance variable
25
26      // return PackageData object String representation
27      public String toString() {
28         return String.format("number: %d; string: %s", number, string);
29      }
30   }
```

```
After instantiation:
number: 0; string: Hello

After changing values:
number: 77; string: Goodbye
```

图 8.15 | 类的包访问成员可由同一包中的其他类访问。（第 2 部分，共 2 部分）。

在 PackageData 类声明中，第 23–24 行声明了没有访问修饰符的实例变量 number 和 string——因此，这些是包访问实例变量。类 PackageDataTest 的 main 方法创建了 PackageData 类的一个实例（第 7 行），以演示直接修改 PackageData 实例变量的能力（如第 13–14 行所示）。修改结果可以在输出窗口中看到。

在前面的章节中，我们使用 double 类型的值演示了货币计算。在第 5 章中，我们讨论了某些 double 值是近似表示的事实。任何需要精确浮点计算的应用程序——例如金融应用程序——都应该改用类 BigDecimal（来自包 java.math）。1

### 使用 BigDecimal 进行利息计算

图 8.16 使用 BigDecimal 类的对象重新实现了图 5.6 中的利息计算示例。我们还介绍了类 NumberFormat（包 java.text），用于将数值格式化为特定于区域设置的字符串——例如，在美国区域设置中，值 1234.56 将格式化为 "1,234.56"，而在许多欧洲区域设置中，它将格式化为 "1.234,56"。

```java
// Fig. 8.16: Interest.java
// Compound-interest calculations with BigDecimal.
import java.math.BigDecimal;
import java.text.NumberFormat;

public class Interest {
   public static void main(String args[]) {
      // initial principal amount before interest
      BigDecimal principal = BigDecimal.valueOf(1000.0);
      BigDecimal rate = BigDecimal.valueOf(0.05); // interest rate

      // display headers
      System.out.printf("%s%20s%n", "Year", "Amount on deposit");

      // calculate amount on deposit for each of ten years
      for (int year = 1; year <= 10; year++) {
         // calculate new amount for specified year
         BigDecimal amount =
            principal.multiply(rate.add(BigDecimal.ONE).pow(year));

         // display the year and the amount
         System.out.printf("%4d%20s%n", year,
            NumberFormat.getCurrencyInstance().format(amount));
      }
   }
}
```

| 年份 | 存款金额 |
|---|---|
| 1 | $1,050.00 |
| 2 | $1,102.50 |
| 3 | $1,157.62 |
| 4 | $1,215.51 |
| 5 | $1,276.28 |
| 6 | $1,340.10 |
| 7 | $1,407.10 |
| 8 | $1,477.46 |
| 9 | $1,551.33 |
| 10 | $1,628.89 |

图 8.16 | 使用 BigDecimal 进行复利计算。

1. 处理货币、货币金额、转换、舍入和格式化是复杂的。新的 JavaMoney API（http://javamoney.github.io）是为应对这些挑战而开发的。目前，javaMoney 不是 Java SE 或 Java EE 的一部分。练习 8.22 要求你调查 JavaMoney 并使用它构建一个货币转换器应用程序。

### 创建 BigDecimal 对象

第 9–10 行使用 BigDecimal 静态方法 valueOf 声明并初始化 BigDecimal 变量 principal 和 rate，该方法接收一个 double 参数并返回一个表示指定精确值的 BigDecimal 对象。

### 使用 BigDecimal 执行利息计算

第 18–19 行使用 BigDecimal 方法 multiply、add 和 pow 执行利息计算。第 19 行中的表达式求值过程如下：

- 1. 首先，表达式 rate.add(BigDecimal.ONE) 将 1 加到 rate 上，以生成包含 1.05 的 BigDecimal——这相当于图 5.6 第 15 行中的 1.0 + rate。BigDecimal 常量 ONE 表示值 1。类 BigDecimal 还提供常用常量 ZERO（0）和 TEN（10）。

- 2. 接下来，在前一个结果上调用 BigDecimal 方法 pow，将 1.05 乘方为 year——这相当于将 1.0 + rate 和 year 传递给图 5.6 第 15 行中的方法 Math.pow。

- 3. 最后，我们在 principal 对象上调用 BigDecimal 方法 multiply，将前一个结果作为参数传递。这将返回一个表示指定年份结束时存款金额的 BigDecimal。

由于表达式 rate.add(BigDecimal.ONE) 在循环的每次迭代中都生成相同的值，我们本可以简单地在第 10 行将 rate 初始化为 1.05（在图 8.16 中）；然而，我们选择模仿图 5.6 第 15 行中使用的精确计算。

### 使用 NumberFormat 格式化货币值

在循环的每次迭代中，图 8.16 的第 23 行

```
NumberFormat.getCurrencyInstance().format(amount)
```

求值过程如下：

- 1. 首先，表达式使用 NumberFormat 的静态方法 getCurrencyInstance 获取一个预配置的 NumberFormat，用于将数值格式化为特定于区域设置的货币字符串——例如，在美国区域设置中，数值 1628.89 格式化为 $1,628.89。特定于区域设置的格式化是国际化的重要组成部分——即为用户的各种区域设置和口语语言定制应用程序的过程。

- 2. 接下来，表达式调用方法 NumberFormat 方法 format（在 getCurrencyInstance 返回的对象上）来执行 amount 值的格式化。方法 format 然后返回美国区域设置的特定于区域设置的字符串表示，结果保留小数点右侧两位数字。

### 舍入 BigDecimal 值

除了精确计算之外，BigDecimal 还让你控制舍入——默认情况下，所有计算都是精确的且不进行舍入。如果你不指定如何舍入 BigDecimal 值，并且给定值无法精确表示——例如 1 除以 3 的结果 0.3333333...——则会发生 ArithmeticException。

虽然我们在本示例中未这样做，但你可以在创建 BigDecimal 时，通过向类 BigDecimal 的构造函数提供一个 MathContext 对象（包 java.math）来指定 BigDecimal 的舍入模式。你还可以将 MathContext 提供给执行计算的各种 BigDecimal 方法。类 MathContext 包含多个预配置的 MathContext 对象，你可以在以下网址了解：

```
http://docs.oracle.com/javase/8/docs/api/java/math/MathContext.html
```

默认情况下，每个预配置的 MathContext 都使用所谓的“银行家舍入法”，如 RoundingMode 常量 HALF_EVEN 所述，网址如下：

```
http://docs.oracle.com/javase/8/docs/api/java/math/RoundingMode.html#HALF_EVEN
```

### 缩放 BigDecimal 值

BigDecimal 的 scale 是小数点右侧的位数。如果你需要将 BigDecimal 舍入到特定位数，可以调用 BigDecimal 方法 setScale。例如，以下表达式返回一个小数点右侧有两位数字且使用银行家舍入法的 BigDecimal：

```
amount.setScale(2, RoundingMode.HALF_EVEN)
```

## 8.16（可选）GUI 和图形案例研究：将对象与图形一起使用

回顾第 3.6 节，本案例研究的目标之一是使用面向对象编程概念创建一个绘制各种形状的应用程序。最终，我们希望将用户绘制的形状存储在一个集合中。每个形状都会知道自己的位置、大小和颜色。然后，应用程序将能够通过遍历集合并显示每个形状来重新创建绘图。此外，通过使用集合，你可以轻松地为绘图应用程序添加撤销功能——每次用户按下撤销按钮时，你可以简单地移除集合中的最后一个形状，然后遍历集合并重新绘制剩余的形状。为此，我们将创建一组形状类来存储每个形状的信息。我们将通过允许这些类的对象在提供 JavaFX GraphicsContext 对象时自行绘制，使这些类变得“智能”。在本节的 DrawRandomLines 示例中，我们将从一个名为 MyLine 的类开始，该类封装了绘制线段的信息。在本节的示例中，我们将 MyLine 对象存储在数组中，但你也可以使用 ArrayList<MyLine>（第 7.16 节）。

### 类 MyLine

图 8.17 声明了类 MyLine，该类导入了 GraphicsContext 和 Color 类（第 3–4 行）。第 7–10 行声明了线段起始和结束坐标的实例变量，第 11 行声明了存储线段描边颜色的实例变量。第 14–22 行的构造函数接受五个参数，每个参数对应一个要初始化的实例变量。第 25–28 行的方法 draw 接收一个 GraphicsContext 对象，并使用它在起始点和结束点之间绘制适当颜色的线段。

