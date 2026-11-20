
## 清单 5.4

```java
//********************************************************
// Coin.java       Author: Lewis/Loftus
//
// Represents a coin with two sides that can be flipped.
//********************************************************

public class Coin
{
   private final int HEADS = 0;
   private final int TAILS = 1;

   private int face;

   //------------------------------------------------------
   //  Sets up the coin by flipping it initially.
   //------------------------------------------------------
   public Coin ()
   {
      flip();
   }

   //------------------------------------------------------
   //  Flips the coin by randomly choosing a face value.
   //------------------------------------------------------
   public void flip ()
   {
      face = (int) (Math.random() * 2);
   }

   //------------------------------------------------------
   //  Returns true if the current face of the coin is heads.
   //------------------------------------------------------
   public boolean isHeads ()
   {
      return (face == HEADS);
   }

   //------------------------------------------------------
   //  Returns the current face of the coin as a string.
   //------------------------------------------------------
   public String toString()
   {
      String faceName;

      if (face == HEADS)
          faceName = "Heads";
      else
          faceName = "Tails";
      return faceName;
   }
}
```

块语句是用花括号括起来的一组语句。我们在之前的示例中多次使用这些花括号来括起方法和类定义。

名为 Guessing 的程序（如清单 5.5 所示）使用了一个 if-else 语句，其中 else 子句的语句是一个块语句。

如果用户输入的猜测等于随机选择的答案，则会打印相应的确认信息。但是，如果答案不正确，会打印两条语句，一条说明猜测错误，另一条打印实际答案。本章末尾的一个编程项目将此示例的概念扩展为 Hi-Lo 游戏。

请注意，如果不使用块花括号，那么当答案错误时，会打印说明答案不正确的句子，但揭示正确答案的句子会在所有情况下都被打印。也就是说，只有第一条语句会被视为 else 子句的一部分。

请记住，缩进除了对人类读者有意义外，别无意义。未正确阻塞的语句可能导致程序员对代码执行方式做出不当假设。例如，以下代码具有误导性：

```
if (depth >= UPPER_LIMIT)
    delta = 100;
else
    System.out.println("WARNING: Delta is being reset to ZERO");
    delta = 0; // not part of the else clause!
```

缩进（更不用说代码的逻辑了）暗示变量 delta 仅在 depth 小于 UPPER_LIMIT 时才会重置为零。但是，如果不使用块，重置 delta 为零的赋值语句根本不受 if-else 语句的控制。它在两种情况下都会执行，这显然不是预期的结果。

![](img/1efaab5d34a978460f04ec9facb45c1a_245_0.png)

## 清单 5.5

```java
// ********************************************************
//  Guessing.java       Author: Lewis/Loftus
//
//  Demonstrates the use of a block statement in an if-else.
// ********************************************************

import java.util.*;

public class Guessing
{
   //  Plays a simple guessing game with the user.
   // ------------------------------------------------------
   public static void main (String[] args)
   {
      final int MAX = 10;
      int answer, guess;

      Scanner scan = new Scanner (System.in);
      Random generator = new Random();

      answer = generator.nextInt(MAX) + 1;

      System.out.print ("I'm thinking of a number between 1 and "
         + MAX + ". Guess what it is: ");

      guess = scan.nextInt();

      if (guess == answer)
         System.out.println ("You got it!  Good guessing!");
      else
      {
         System.out.println ("That is not correct, sorry.");
         System.out.println ("The number was " + answer);
      }
   }
}
```

### 输出

I'm thinking of a number between 1 and 10. Guess what it is: 7
That is not correct, sorry.
The number was 5

在 Java 语法中，只要需要单条语句的地方，都可以使用块语句。例如，if-else 语句的 if 部分可以是一个块，else 部分也可以是一个块（如我们在 Guessing 程序中看到的），或者两部分都可以是块语句。例如：

```
if (boxes != warehouse.getCount())
{
    System.out.println ("Inventory and warehouse do NOT match.");
    System.out.println ("Beginning inventory process again!");
    boxes = 0;
}
else
{
    System.out.println ("Inventory and warehouse MATCH.");
    warehouse.ship();
}
```

在这个 if-else 语句中，boxes 的值与通过调用 warehouse 对象的 getCount 方法获得的值进行比较（不管那个 warehouse 是什么）。如果它们不完全匹配，则会执行两条 println 语句和一条赋值语句。如果它们匹配，则会打印不同的消息并调用 warehouse 的 ship 方法。

## 嵌套 if 语句

if 语句执行的结果可能是另一个 if 语句。这种情况称为嵌套 if。它允许我们在确定先前决策的结果后做出另一个决策。清单 5.6 中名为 MinOfThree 的程序使用嵌套 if 语句来确定用户输入的三个整数值中的最小值。

仔细跟踪 MinOfThree 程序的逻辑，使用最小值出现在所有三个位置的各种输入集，以查看它如何确定最低值。

嵌套 if 语句中会出现一种重要情况。乍一看，嵌套 if 后面的 else 子句似乎可以应用于任一 if 语句。例如：

```
if (code == 'R')
    if (height <= 20)
        System.out.println ("Situation Normal");
else
    System.out.println ("Bravo!");
```

else 子句是匹配到内部 if 语句还是外部 if 语句？此示例中的缩进暗示它是内部 if 语句的一部分，这是正确的。else 子句始终匹配其前面最近的未匹配的 if。但是，如果我们不小心，很容易在脑中将其匹配错误并使缩进错位。这是准确、一致的缩进至关重要的又一个原因。

> 关键概念
> 在嵌套 if 语句中，else 子句匹配到最近的未匹配 if。

可以使用花括号来指定 else 子句属于哪个 if 语句。例如，如果之前的示例应该被构建为当 code 不等于 'R' 时打印字符串 "Bravo!"，我们可以按如下方式强制建立这种关系（并正确缩进）：

```
if (code == 'R')
{
   if (height <= 20)
      System.out.println ("Situation Normal");
}
else
   System.out.println ("Bravo!");
```

通过在第一个 if 语句中使用块语句，我们确立了 else 子句属于它。

## 清单 5.6

```java
//********************************************************************
//  MinOfThree.java       Author: Lewis/Loftus
//
//  Demonstrates the use of nested if statements.
//********************************************************************

import java.util.Scanner;

public class MinOfThree
{
   //-----------------------------------------------------------------
   //  Reads three integers from the user and determines the smallest
   //  value.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      int num1, num2, num3, min = 0;

      Scanner scan = new Scanner (System.in);

      System.out.println ("Enter three integers: ");
      num1 = scan.nextInt();
      num2 = scan.nextInt();
      num3 = scan.nextInt();

      if (num1 < num2)
         if (num1 < num3)
            min = num1;
         else
            min = num3;
      else
         if (num2 < num3)
            min = num2;
         else
            min = num3;

      System.out.println ("Minimum value: " + min);
   }
}
```

### 输出

Enter three integers:
45 22 69
Minimum value: 22

## 自测问题（答案见附录 N）

- SR 5.8 在以下假设下，以下代码片段会产生什么输出？

  ```
  if (num1 < num2)
     System.out.print ( " red ");
  if ((num1 + 5) < num2)
     System.out.print ( " white ");
  else
     System.out.print ( " blue ");
     System.out.println ( " yellow ");
  ```

  - a. 假设 num1 的值为 2，num2 的值为 10？
  - b. 假设 num1 的值为 10，num2 的值为 22
  - c. 假设 num1 的值为 2，num2 的值为 2？

- SR 5.9 块语句在构建条件语句时如何帮助我们？

- SR 5.10 什么是嵌套 if 语句？

- SR 5.11 对于每个假设，以下代码片段会产生什么输出？
