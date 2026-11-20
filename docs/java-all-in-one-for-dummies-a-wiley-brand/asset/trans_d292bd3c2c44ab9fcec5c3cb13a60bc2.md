

## 猜谜游戏

清单 5-1 展示了一个更复杂但更现实的嵌套示例。该程序实现了一个简单的猜谜游戏，计算机会选取 1 到 10 之间的一个数字，你需要猜出这个数字。猜完后，计算机会告诉你猜对了还是猜错了，然后询问你是否想再玩一次。如果你输入 Y 或 y，游戏将重新开始。

嵌套之所以发挥作用，是因为整个游戏都写在一个 while 循环中，只要你说想再玩一局，它就会重复。然后——在该循环内部——每次游戏向用户请求输入时，它都会使用 do-while 循环来验证用户的输入。因此，当游戏要求用户猜一个 1 到 10 之间的数字时，它会不断循环，直到用户输入的数字在该范围内。当游戏询问用户是否想再玩一次时，它会一直循环，直到用户输入 Y、y、N 或 n。

以下是该程序显示的控制台输出示例：

```
Let's play a guessing game!
I'm thinking of a number between 1 and 10.
What do you think it is? 5
You're wrong! The number was 8
Play again? (Y or N)y
I'm thinking of a number between 1 and 10.
What do you think it is? 32
I said, between 1 and 10. Try again: 5
You're wrong! The number was 6
Play again? (Y or N)maybe
Play again? (Y or N)ok
Play again? (Y or N)y
I'm thinking of a number between 1 and 10.
What do you think it is? 5
You're right!
Play again? (Y or N)n
Thank you for playing.
```

## 清单 5-1：猜谜游戏

```java
import java.util.Scanner;

public class GuessingGame
{
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        boolean keepPlaying = true;
        System.out.println("Let's play a guessing game!");
        while (keepPlaying)
        {
            boolean validInput;
            int number, guess;
            String answer;

            // Pick a random number

            number = (int)(Math.random() * 10) + 1;

            // Get the guess
            System.out.print("\nI'm thinking of a number * "
                + "* between 1 and 10.");
            System.out.print("What do you think it is? ");
            do
            {
                guess = sc.nextInt();
                validInput = true;
                if ( (guess < 1) || (guess > 10) )
                {
                    System.out.print
                        ("I said, between 1 and 10. * "
                        "* Try again: ");
                    validInput = false;
                }
            } while (!validInput);

            // Check the guess
            if (guess == number)
                System.out.println("You're right!");
            else
                System.out.print("You're wrong! * " +
                "The number was " + number +
                ".");

            // Play again?
            do
            {
                System.out.print("\nPlay again? (Y or N) ");
                answer = sc.nextLine();
                validInput = true;
                if (answer.equalsIgnoreCase("Y"));
                else if (answer.equalsIgnoreCase("N"))
                    keepPlaying = false;
                else
                    validInput = false;
            } while (!validInput);
        }
        System.out.println("\nThank you for playing!");
    }
}
```

- 10 定义一个名为 keepPlaying 的布尔变量，初始化为 true，当用户表示对这个愚蠢的游戏已经玩够了时，将其改为 false。
- 13-58 开始游戏的主 while 循环。只要 keepPlaying 为 true，循环就会继续。该循环在第 58 行结束。
- 15 定义一个名为 validInput 的布尔变量，用于指示用户的输入是否有效。同一个变量既用于用户猜测的输入，也用于每轮结束时的 Y 或 N 字符串。
- 20 选取 1 到 10 之间的一个随机数。有关随机数的更多信息，请参阅第 II 册，第 3 章。
- 26-36 开始一个 do-while 循环，用于从用户处获取有效的猜测。该循环在第 36 行结束。循环中的语句从控制台读取用户的猜测，然后测试以确保其在 1 到 10 之间。如果是，validInput 设置为 true。否则，validInput 设置为 false，显示一条错误消息，循环重复，因此用户被迫再次猜测。只要 validInput 为 false，循环就会继续。
- 39 if 语句将用户的猜测与计算机的数字进行比较。将显示一条消息，指示用户是猜对了还是猜错了。
- 46-57 开始一个 do-while 循环，用于询问用户是否想再玩一次。该循环在第 57 行结束。循环中的语句从用户处读取一个字符串。如果用户输入 Y 或 y，validInput 设置为 true。（KeepPlaying 已经是 true，因此保持不变。）如果用户输入 N 或 n，validInput 设置为 true，且 keepPlaying 设置为 false。如果用户输入其他任何内容，validInput 设置为 false。只要 validInput 为 false，循环就会继续。
- 59 该语句在程序的主 while 循环结束后执行；它会感谢用户玩这个游戏。

## 第 6 章：开关切换

### 本章内容

- 避免大型 else-if 语句带来的麻烦
- 使用 switch 语句
- 创建 case 组
- 将字符与 case 一起使用

在第 II 册，第 4 章中，你了解了 Java 决策的主力：布尔表达式和强大的 if 语句。在本章中，你将发现另一个 Java 决策工具：switch 语句。switch 语句是一个相当有限的工具，但它擅长做出一种特定类型的决策：根据存储在整数变量中的值，从多个动作中选择一个。事实证明，这种需求出现的频率很高。当出现这种需求时，你希望随时可以使用 switch 语句。

## 与 else-if 巨无霸作斗争

许多应用程序需要根据控制一切的某个值，对要执行的操作进行简单的逻辑选择。如我在第 II 册，第 4 章中所述，此类事情通常通过一大串连在一起的 else-if 语句来处理。

不幸的是，这些东西很快就会失控。else-if 链最终可能看起来像 DNA 双螺旋结构，或者像《黑客帝国》中计算机屏幕顶部滴落的那些东西，有数百行代码一个接一个地串联 else-if。switch 语句提供了一个更简洁的替代方案。

## 查看示例 else-if 程序

清单 6-1 显示了一段可能用于解码佛罗里达州或俄亥俄州投票机错误代码的程序。

## 清单 6-1：投票机错误解码器的 else-if 版本

```java
import java.util.Scanner;

public class VoterApp
{
   static Scanner sc = new Scanner(System.in);

   public static void main(String[] args)
   {
      System.out.println
      ("Welcome to the voting machine "
      + "error code decoder.\n")
      + "If your voting machine generates "
      + "an error code, \n"
      + "this program will tell you what it means.\n"
      + "Enter the error code: ");
      System.out.println("Enter the error code: ");
      int err = sc.nextInt();

      String msg;

      if (err == 1)
      msg = "Voter marked more than one candidate.\n"
      + "Ballot rejected.";
      else if (err == 2)
      msg = "Box checked and write-in candidate "
      + "invalidated and write-in rejected.";
      else if (err == 3)
      msg = "Entire ballot was blank.\n"
      + "Ballot filled in accordance to "
      + "voter's intention.";
      else if (err == 4)
      msg = "Nothing unusual about the ballot.\n"
      + "Voter randomly selected for tax audit.";
      else if (err == 5)
      msg = "Voter filled in every box.\n"
      + "Ballot counted twice.";
      else if (err == 6)
      msg = "Voter drooled in voting machine.\n"
      + "Beginning spin cycle.";
      else if (err == 7)
      msg = "Voter attempted to pollsters after voting.\n"
      + "Voter's ballot changed."
      + "To match polling data.";
      else
      msg = "Voter filled out ballot correctly.\n"
      + "Ballot discarded anyway.";
      System.out.println(msg);
   }
}
```

哇！这个程序只需要解码 7 个错误代码。如果机器有 500 个代码呢？

## 创建示例程序的更好版本

幸运的是，Java 有一个专门为投票机错误解码器程序所代表的这类任务设计的特殊语句：the

