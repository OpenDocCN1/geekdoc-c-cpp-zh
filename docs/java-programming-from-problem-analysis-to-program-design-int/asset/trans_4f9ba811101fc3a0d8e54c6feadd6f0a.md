

- b.
  ```
  x = 5; y = 80;
  do
    x = x * 2;
  while (x < y);
  System.out.println(x + "" + y);
  ```

- c.
  ```
  x = 5; y = 20;
  do
    x = x + 2;
  while (x >= y);
  System.out.println(x + "" + y);
  ```

- d.
  ```
  x = 5; y = 35;
  while (x < y)
    x = x + 10;
  System.out.println(x + "" + y);
  ```

- e.
  ```
  x = 5; y = 30;
  while (x < y)
    x = x * 2;
  System.out.println(x + "" + y);
  ```

- f.
  ```
  x = 5; y = 30;
  while (x > y)
    x = x + 2;
  System.out.println(x + "" + y);
  ```

- 33. 编写一个输入语句验证循环，提示用户输入小于 20 或大于 75 的数字。

- 34. 将以下内容重写为 for 循环：

  ```
  int i = 0, value = 0;
  while (i < 20)
  {
    if (i % 2 == 0 && i <= 10)
      value = value + i * i;
    else if (i % 2 == 0 && i > 10)
      value = value + i;
    else
      value = value - i;
    i = i + 1;
  }
  System.out.println("value = " + value);
  ```

  该循环的输出是什么？

- 35. 将练习 34 中的 while 循环编写为 do...while 循环。

- 36. 以下程序中的 do...while 循环旨在读取一些数字，直到遇到哨兵值（在此例中为 -1）。它应该将除哨兵值以外的所有数字相加。如果数据如下所示：

  12 5 30 48 -1

  该程序无法按预期工作。进行必要的更正。

  ```java
  import java.util.*;

  public class Strange
  {
     static Scanner console = new Scanner(System.in);

     public static void main(String[] args)
     {
        int total = 0;
        int number;

        do
        {
           number = console.nextInt();
           total = total + number;
        } while (number != -1);

        System.out.println("The sum of the numbers entered is "
                           + total);
     }
  }
  ```

- 37. 使用与练习 36 相同的数据，以下循环也无法正常工作。请更正它。

  ```java
  number = console.nextInt();
  while (number != -1)
     total = total + number;
     number = console.nextInt();
  System.out.println();
  System.out.println(total);
  ```

- 38. 使用与练习 36 相同的数据，以下循环也无法正常工作。请更正它。

  ```java
  number = console.nextInt();
  while (number != -1)
  {
     number = console.nextInt();
     total = total + number;
  }
  System.out.println();
  System.out.println(total);
  ```

- 39. 给定以下程序段：

  ```
  for (number = 1; number <= 10; number++)
      System.out.print(number + " ");
  System.out.println();
  ```

  编写一个 while 循环和一个 do...while 循环，使其输出相同。

- 40. 给定以下程序段：

  ```
  j = 2;
  for (i = 1; i <= 5; i++)
  {
      System.out.print(j + " ");
      j = j + 5;
  }
  System.out.println();
  ```

  编写一个 while 循环和一个 do...while 循环，使其输出相同。

- 41. 以下程序的输出是什么？

  ```
  public class Mystery
  {
      public static void main(String[] args)
      {
          int x, y, z;
          x = 4;
          y = 5;
          z = y + 6;
          do
          {
              System.out.print(z + " ");
              z = z + 7;
          }
          while(((z - x) % 4) != 0);
          System.out.println();
      }
  }
  ```

- 42. 为了进一步了解嵌套 for 循环的工作原理，请对以下程序段进行走查，并在每种情况下确定确切输出。

  - a. int i, j;

    ```
    for (i = 1; i <= 5; i++)
    {
        for (j = 1; j <= 5; j++)
            System.out.printf("%3d", i);
        System.out.println();
    }
    ```

  - b. int i, j;
    ```
    for (i = 1; i <= 5; i++)
    {
        for (j = 1; j <= i; j++)
            System.out.printf("%3d", j);
        System.out.println();
    }
    ```

  - c. int i, j;
    ```
    for (i = 1; i <= 5; i++)
    {
        for (j = (i + 1); j <= 5; j++)
            System.out.printf("%5d", j);
        System.out.println();
    }
    ```

  - d. final int m = 10;
     int n = 10;
     int i, j;
     for (i = 1; i <= m; i++)
     {
         for (j = 1; j <= n; j++)
             System.out.printf("%4d", (m * (i - 1) + j));
         System.out.println();
     }
    ```

  - e. int i, j;
     for (i = 1; i <= 9; i++)
     {
         for (j = 1; j <= (9 - i); j++)
             System.out.printf(" ");
         for (j = 1; j <= i; j++)
             System.out.print(j);
         for (j = (i - 1); j >= 1; j--)
             System.out.print(j);
     } System.out.println();
    ```

- 43. 以下程序段的输出是什么？

  ```
  int count = 1;
  do
      System.out.print((count * (count - 2)) + " ");
  while (count++ <= 5);
  System.out.println();
  ```

- 44. 以下代码的输出是什么？

  ```
  int num = 12;
  while (num >= 0)
  {
      if (num % 5 == 0)
          break;
      System.out.print(num + " ");
      num = num - 2;
  }
  System.out.println();
  ```

- 45. 以下代码的输出是什么？

  ```
  int num = 12;
  while (num >= 0)
  {
      if (num % 5 == 0)
      {
          num++;
          continue;
      }
      System.out.print(num + " ");
      num = num - 2;
  }
  System.out.println();
  ```

- 46. 循环中的 break 语句有什么作用？

## 编程练习

- 1. 编写一个程序，提示用户输入一个整数，然后输出该数字的各位数字以及各位数字之和。例如，程序应：将 3456 的各位数字输出为 3 4 5 6，和为 18；将 8030 的各位数字输出为 8 0 3 0，和为 11；将 2345526 的各位数字输出为 2 3 4 5 5 2 6，和为 27；将 4000 的各位数字输出为 4 0 0 0，和为 4；将 -2345 的各位数字输出为 2 3 4 5，和为 14。

- 2. 可以使用以下级数近似 \(\pi\) 的值：

  \[
  \pi = 4 \left( 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots + (-1)^{n-1} \frac{1}{2n-1} + (-1)^n \frac{1}{2n+1} \right)
  \]

  以下程序使用该级数来求 \(\pi\) 的近似值。但是，语句顺序错误，程序中还有一个错误。重新排列语句，并找出并删除该错误，以便该程序可用于近似 \(\pi\)。

  ```java
  import java.util.*;

  public class Ch5_PrExercise2
  {
      static Scanner console = new Scanner(System.in);

      public static void main(String[] args)
      {
          double pi = 0;
          long i;
          long n;

          n = console.nextInt();
          System.out.print("Enter the value of n: ");
          System.out.println();

          if (i % 2 == 0)
              pi = pi + (1 / (2 * i + 1));
          else
              pi = pi - (1 / (2 * i + 1));

          for (i = 0; i < n; i++)
          {
              pi = 0;
              pi = 4 * pi;
          }
          System.out.println("pi = " + pi);
      }
  }
  ```

- 3. 重写示例 5-5（电话数字）的程序。将第 10 行到第 28 行的语句替换为仅使用 switch 结构来查找与大写字母对应的数字。

- 4. 程序“电话数字”仅输出与大写字母对应的电话数字。重写该程序，使其同时处理大写和小写字母并输出相应的电话数字。如果输入不是大写或小写字母，程序必须输出适当的错误消息。

- 5. 为了使电话号码更容易记住，一些公司使用字母来表示其电话号码。例如，电话号码 438-5626 可以表示为 GET-LOAN。在某些情况下，为了使电话号码更有意义，公司可能会使用超过七个字母。例如，225-5466 可以显示为 CALL-HOME，它使用了八个字母。编写一个程序，提示用户输入用字母表示的电话号码，并输出相应的数字电话号码。如果用户输入超过八个字母，则仅处理前七个字母。另外，在第三个数字后输出 –（连字符）。允许用户使用大写和小写字母，以及单词之间的空格。此外，您的程序应处理用户想要的任意数量的电话号码。（提示：您可以将输入的电话号码读取为字符串，然后使用 String 类的 charAt 方法提取每个字符。例如，如果 str 引用一个字符串，则表达式 str.charAt(i) 返回第 i 个位置的字符。请记住，在字符串中，第一个字符的位置是 0。）

- 6. 编写一个程序，读取一组整数，然后查找并打印偶数和奇数的和。

- 7. 编写一个程序，提示用户输入一个正整数。然后输出一条消息，指示该数字是否为质数。（注意：2 是唯一的偶质数。如果奇数不能被小于或等于该数字平方根的任何奇数整除，则它是质数。）

- 8. 设 n = ak... 编写一个程序，提示用户输入一个正整数，然后使用此标准判断该数字是否能被 11 整除。

- 9. 编写一个程序，使用 while 循环执行以下步骤：

  - a. 提示用户输入两个整数：firstNum 和 secondNum。（firstNum 必须小于 secondNum。）

  - b. 输出 firstNum 和 secondNum 之间（包含两端）的所有奇数。

  - c. 输出 firstNum 和 secondNum 之间（包含两端）的所有偶数之和。

  - d. 输出 1 到 10 之间的所有数字及其平方。

  - e. 输出 firstNum 和 secondNum 之间（包含两端）的所有奇数的平方和。

  - f. 输出所有大写字母。

- 10. 使用 for 循环重做练习 9。

