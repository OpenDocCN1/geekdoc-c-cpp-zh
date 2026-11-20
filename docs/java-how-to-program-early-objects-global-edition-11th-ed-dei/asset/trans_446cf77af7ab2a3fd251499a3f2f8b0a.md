

(第18–20行)中的循环每输出五个数字后就开始一行新的输出，以创建整齐的五列格式。

```
// Fig. 6.6: RandomIntegers.java
// Shifted and scaled random integers.
import java.security.SecureRandom; // program uses class SecureRandom

public class RandomIntegers {
   public static void main(String[] args) {
      // randomNumbers object will produce secure random numbers
      SecureRandom randomNumbers = new SecureRandom();

      // loop 20 times
      for (int counter = 1; counter <= 20; counter++) {
         // pick random integer from 1 to 6
         int face = 1 + randomNumbers.nextInt(6);

         System.out.printf("%d ", face); // display generated value

         // if counter is divisible by 5, start a new line of output
         if (counter % 5 == 0) {
            System.out.println();
         } 
      } 
   } 
}

```

| 1 | 5 | 3 | 6 | 2 |
|---|---|---|---|---|
| 5 | 2 | 6 | 5 | 2 |
| 4 | 4 | 4 | 2 | 6 |
| 3 | 1 | 6 | 2 | 2 |

| 6 | 5 | 4 | 2 | 6 |
|---|---|---|---|---|
| 1 | 2 | 5 | 1 | 3 |
| 6 | 3 | 2 | 2 | 1 |
| 6 | 4 | 6 | 6 | 4 |

图 6.6 | 移位和缩放的随机整数。

## 掷六面骰子 60,000,000 次

要显示由 nextInt 生成的数字出现的可能性大约相等，让我们使用图 6.7 中的应用程序模拟掷骰子 60,000,000 次。1 到 6 之间的每个整数应该出现大约 10,000,000 次。请注意在第 18 行中，我们使用了 %d 分隔符来使 int 值 60_000_000 更易读。请记住，不能用逗号分隔数字。例如，如果将 int 值 60_000_000 替换为 60,000,000，JDK 8 编译器会在语句的标题（第 18 行）中生成多个编译错误。请注意，此示例可能需要几秒钟才能执行——请参见示例后关于 SecureRandom 性能的说明。

```
// Fig. 6.7: RollDie.java
// Roll a six-sided die 60,000,000 times.
import java.security.SecureRandom;

public class RollDie {
   public static void main(String[] args) {
      // randomNumbers object will produce secure random numbers
      SecureRandom randomNumbers = new SecureRandom();

      int frequency1 = 0; // count of 1s rolled
      int frequency2 = 0; // count of 2s rolled
      int frequency3 = 0; // count of 3s rolled
      int frequency4 = 0; // count of 4s rolled
      int frequency5 = 0; // count of 5s rolled
      int frequency6 = 0; // count of 6s rolled

      // tally counts for 60,000,000 rolls of a die
      for (int roll = 1; roll <= 60_000_000; roll++) {
         int face = 1 + randomNumbers.nextInt(6); // number from 1 to 6

         // use face value 1-6 to determine which counter to increment
         switch (face) {
            case 1:
               ++frequency1; // increment the 1s counter
               break;
            case 2:
               ++frequency2; // increment the 2s counter
               break;
            case 3:
               ++frequency3; // increment the 3s counter
               break;
            case 4:
               ++frequency4; // increment the 4s counter
               break;
            case 5:
               ++frequency5; // increment the 5s counter
               break;
            case 6:
               ++frequency6; // increment the 6s counter
               break;
         } // end switch
      } // end for

      System.out.printf("%s\t%s%n", "Face", "Frequency"); // output headers
      System.out.printf("1\t%d\n2\t%d\n3\t%d\n4\t%d\n5\t%d\n6\t%d%n",
         frequency1, frequency2, frequency3, frequency4,
         frequency5, frequency6);
   } // end main
} // end class RollDie
```

| 点数 | 频率 |
|---|---|
| 1 | 10001086 |
| 2 | 10000185 |
| 3 | 9999542 |
| 4 | 9996541 |
| 5 | 9998787 |
| 6 | 10003859 |

| 点数 | 频率 |
|---|---|
| 1 | 10003530 |
| 2 | 9999925 |
| 3 | 9999736 |
| 4 | 10000707 |
| 5 | 9998150 |
| 6 | 10002922 |

图 6.7 | 掷六面骰子 60,000,000 次。（第 2 部分，共 2 部分。）

如示例输出所示，掷骰子并移位由 nextInt 生成的值使程序能够模拟掷六面骰子。该应用程序使用嵌套控制语句（switch 嵌套在 for 内部）来确定骰子每一面出现的次数。face 语句（第 18–42 行）迭代 60,000,000 次。在每次迭代期间，第 19 行生成 1 到 6 之间的随机值。然后将该值用作 switch 语句（第 22–41 行）的控制表达式（第 22 行）。基于面值，switch 语句在循环的每次迭代期间递增六个计数器变量中的一个。此 switch 语句没有 default 情况，因为我们为第 19 行的表达式可能产生的每个可能骰子值都有一个 case。运行程序，观察结果。如您将看到的，每次运行此程序时，它都会产生不同的结果。

当我们在第 7 章学习数组时，我们将展示一种优雅的方法，用单个语句替换此程序中的整个 switch 语句。然后，当我们在第 17 章学习 Java SE 8 的函数式编程功能时，我们将展示如何用单个语句替换掷骰子的循环、switch 语句和显示结果的语句！

## 关于 SecureRandom 性能的说明

使用 SecureRandom 而不是 Random 以获得更高级别的安全性会带来显著的性能损失。对于“休闲”应用程序，您可能希望使用 java.util 包中的类 Random——只需将 SecureRandom 替换为 Random 即可。

## 随机数的通用缩放和移位

此前，我们使用以下语句模拟掷六面骰子：

```
int face = 1 + randomNumbers.nextInt(6);
```

此语句始终将范围 1 ≤ face ≤ 6 内的整数赋值给变量 face。此范围的宽度（即范围内连续整数的数量）为 6，范围中的起始数字为 1。在前面的语句中，范围的宽度由作为参数传递给 SecureRandom 方法 nextInt 的数字 6 决定，范围的起始数字是添加到 randomNumbers.nextInt(6) 的数字 1。我们可以将此结果推广为

```
int number = shiftingValue + randomNumbers.nextInt(scalingFactor);
```

其中 shiftingValue 指定所需连续整数范围中的第一个数字，scalingFactor 指定范围中有多少个数字。

还可以从非连续整数范围的值集合中随机选择整数。例如，要从序列 2、5、8、11 和 14 中获取随机值，可以使用以下语句

```
int number = 2 + 3 * randomNumbers.nextInt(5);
```

在这种情况下，randomNumbers.nextInt(5) 生成范围 0–4 内的值。生成的每个值都乘以 3，以生成序列 0、3、6、9 和 12 中的数字。我们向该值添加 2 以移位值范围，并从序列 2、5、8、11 和 14 中获取一个值。我们可以将此结果推广为

```
int number = shiftingValue + differenceBetweenValues * randomNumbers.nextInt(scalingFactor);
```

其中 shiftingValue 指定所需值范围中的第一个数字，differenceBetweenValues 表示序列中连续数字之间的恒定差值，scalingFactor 指定范围中有多少个数字。

## 6.10 案例研究：机会游戏；引入 enum 类型

一种流行的机会游戏是被称为 craps 的骰子游戏，在世界各地的赌场和小巷中都有玩家。游戏规则很简单：

> 您掷两个骰子。每个骰子有六个面，分别包含一点、两点、三点、四点、五点和六点。骰子停止滚动后，计算两个朝上点数之和。如果第一次掷出的点数和是 7 或 11，您获胜。如果第一次掷出的点数和是 2、3 或 12（称为“craps”），您输（即，“庄家”获胜）。如果第一次掷出的点数和是 4、5、6、8、9 或 10，该点数和即成为您的点数。要获胜，您必须继续掷骰子，直到“凑齐点数”（即，掷出相同的点数值）。在凑齐点数之前掷出 7，您将输。

图 6.8 模拟 craps 游戏，使用方法来实现游戏逻辑。main 方法（第 20–66 行）根据需要调用 rollDice 方法（第 69–80 行）来掷骰子并计算点数和。示例输出显示第一次掷骰时的获胜和输钱，以及后续掷骰时的获胜和输钱。

```
// Fig. 6.8: Craps.java
// Craps class simulates the dice game craps.
import java.security.SecureRandom;
public class Craps {
```

