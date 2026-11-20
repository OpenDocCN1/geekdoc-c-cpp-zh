
接下来的几个部分将描述 while 循环的各种形式。

## 由计数器控制的 while 循环

假设您确切知道某些语句需要执行多少次。例如，假设您确切知道需要读取多少个数据项（或条目）。在这种情况下，while 循环采用由计数器控制的 while 循环形式。（如果预先知道迭代次数，应使用 for 循环。）假设一组语句需要执行 N 次。您可以设置一个计数器（在 while 语句之前初始化为 0）来跟踪已读取的项目数量。在执行 while 语句的循环体之前，将计数器与 N 进行比较。如果 counter < N，则执行 while 语句的循环体。循环体将继续执行，直到 counter 的值 >= N。因此，在 while 语句的循环体内，读取新项目后 counter 的值会递增。在这种情况下，while 循环可能如下所示

```
counter = 0;      //initialize the loop control variable
while (counter < N) //test the loop control variable
{
    .
    .
    counter++;   //update the loop control variable
    .
    .
}
```

如果 N 表示文件中的数据项数量，则 N 的值可以通过多种方式确定：程序可以提示您指定文件中的项目数量；输入语句可以读取该值；或者您可以将文件中的第一个项目指定为文件中的项目数量，这样您就不必记住输入值（项目）的数量。如果由程序员以外的人输入数据，这很有用。请参阅示例 5-3。

## 示例 5-3

假设输入为：

8 9 2 9 30 38 56 8 23 89 7 2

假设您想将这些数字相加并求平均值。请考虑以下程序。

```
//Counter-controlled while loop
import java.util.*;
public class CounterControlledWhileLoop
{
    static Scanner console = new Scanner(System.in);
    public static void main(String[] args)
    {
       int limit; //store the number of items
       int number; //variable to store the number
       int sum; //variable to store the sum
       int counter; //loop control variable

       System.out.print("Line 1: Enter the number of "
          + "integers in the list: "); //Line 1
       limit = console.nextInt(); //Line 2
       System.out.println(); //Line 3

       sum = 0; //Line 4
       counter = 0; //Line 5
       System.out.print("Line 6: Enter " + limit
          + " integers."); //Line 6

       while (counter < limit) //Line 7
       {
          number = console.nextInt(); //Line 8
          sum = sum + number; //Line 9
          counter++; //Line 10
       }

       System.out.printf("Line 11: The sum of the %d "
          + "numbers = %d%n", limit, sum); //Line 11

       if (counter != 0) //Line 12
          System.out.printf("Line 13: The average = %d%n", //Line 13
             (sum / counter)); //Line 14
       else
          System.out.println("Line 15: No input."); //Line 15
    }
}
```

### 示例运行：

（在此示例运行中，用户输入被遮阴。）

Line 1: 请输入列表中的整数个数：12
Line 6: 请输入 12 个整数。
8 9 2 3 90 38 56 8 23 89 7 2
Line 11: 12 个数字的和 = 335
Line 13: 平均值 = 27

前面的程序工作原理如下：第 1 行的语句提示用户输入要处理的数据。第 2 行的语句读取下一个输入并将其存储在变量 limit 中。limit 的值指示要读取的项目数量。第 4 行和第 5 行的语句将变量 sum 和 counter 初始化为 0。第 7 行的 while 语句检查 counter 的值以确定已读取了多少个项目。如果 counter 小于 limit，while 循环将进行下一次迭代。第 8 行的语句将下一个数字存储在变量 number 中。第 9 行的语句通过将 number 的值加到之前的值来更新 sum 的值。第 10 行的语句将 counter 的值递增 1。第 11 行的语句输出数字之和。第 12 行到第 15 行的语句输出平均值或文本：第 15 行：无输入。

请注意，在此程序中，第 4 行将 sum 初始化为 0。在第 9 行，在第 8 行将下一个数字存储在 number 中后，程序将下一个数字加到当前数字之前扫描的所有数字之和中。读取的第一个数字被加到零上（因为 sum 初始化为 0），从而得到第一个数字的正确和。要计算平均值，请用 sum 除以 counter。如果 counter 为 0，则除以 0 将终止程序并显示错误消息。因此，在用 sum 除以 counter 之前，必须检查 counter 是否为 0。

请注意，在此程序中，第 5 行的语句将循环控制变量 counter 初始化为 0。第 7 行的表达式 counter < limit 用于求值 counter 是否小于 limit。第 8 行的语句更新 counter 的值。请注意，在此程序中，while 循环也可以不使用变量 number 来编写，如下所示：

```
while (counter < limit)
{
   sum = sum + console.nextInt();
   counter++;
}
```

## 由哨兵控制的 while 循环

您可能不知道一组语句需要执行多少次，但您知道这些语句需要执行直到遇到一个特殊值。这个特殊值称为哨兵。例如，在处理数据时，您可能不知道需要读取多少个数据项（或条目），但您知道最后一个条目是一个特殊值。在这种情况下，在进入 while 语句之前先读取第一个项目。如果该项目不等于哨兵，则执行 while 语句的循环体。只要程序未读取哨兵，while 循环就会继续执行。这样的 while 循环称为由哨兵控制的 while 循环。在这种情况下，while 循环可能如下所示：

```
input the first data item into variable //initialize the
//loop control variable
while (variable != sentinel) //test the loop control variable
{
   .
   .
   input a data item into variable //update the loop
   //control variable
}
```

## 示例 5-4

假设您想读取一些正整数并求平均值，但您没有预设的数据项数量。假设您选择数字 –999 来标记数据的结束。您可以按以下方式进行：

```java
//Sentinel-controlled while loop
import java.util.*;
public class SentinelControlledWhileLoop
{
 static Scanner console = new Scanner(System.in);
 static final int SENTINEL = -999;
 public static void main(String[] args)
 {
 int number; //variable to store the number
 int sum = 0; //variable to store the sum
 int count = 0; //variable to store the total
 //numbers read
 System.out.print("Line 1: Enter positive integers "
 + "ending with " + SENTINEL); //Line 1
 number = console.nextInt(); //Line 2
 while (number != SENTINEL) //Line 3
 {
 sum = sum + number; //Line 4
 count++; //Line 5
 number = console.nextInt(); //Line 6
 }
 System.out.printf("Line 7: The sum of %d " +
 "numbers = %d%n", count, sum); //Line 7
 if (count != 0) //Line 8
 System.out.printf("Line 9: The average = %d%n",
 (sum / count)); //Line 9
 else //Line 10
 System.out.println("Line 11: No input."); //Line 11
 }
}
```

### 示例运行：

（在此示例运行中，用户输入被遮阴。）
Line 1: 请输入正整数，以 –999 结尾
34 23 9 45 78 0 77 8 3 5 -999
Line 7: 10 个数字的和 = 282
Line 9: 平均值 = 28

该程序的工作原理如下：第 1 行的语句提示用户输入数字，并通过输入 -999 来终止。第 2 行的语句读取第一个数字并将其存储在变量 number 中。第 3 行的 while 语句检查 number 是否不等于 SENTINEL。如果 number 不等于 SENTINEL，则执行 while 循环的循环体。第 4 行的语句通过将 number 加到 sum 上来更新 sum 的值。第 5 行的语句将 count 的值递增 1。第 6 行的语句将下一个数字存储在变量 number 中。第 4 行到第 6 行的语句重复执行，直到程序读取 -999。第 7 行的语句输出数字之和，第 8 行到第 11 行的语句输出数字的平均值。

请注意，第 2 行的语句初始化循环控制变量 number。第 3 行的表达式 number != SENTINEL 检查 number 的值是否不等于 SENTINEL。第 6 行的语句更新循环控制变量 number。另外，请注意，只要用户未输入 -999，程序就会继续读取数据。

接下来，考虑另一个由哨兵控制的 while 循环示例。在此示例中，系统提示用户输入要处理的值。如果用户想停止程序，可以输入为哨兵选择的值。

## 示例 5-5 电话数字

以下程序读取字母代码 'A' 到 'Z' 并打印相应的电话数字。该程序使用由哨兵控制的 while 循环。要停止程序，系统会提示用户输入哨兵，即 '#'。这也是嵌套控制结构的一个示例，其中 if...else、switch 和 while 循环相互嵌套。

//////////////////////////////////////////////////////////
// Program: Telephone Digits
// This is an example of a sentinel-controlled while loop.
// This program converts uppercase letters to their
// corresponding telephone digits.
//////////////////////////////////////////////////////////
import javax.swing.JOptionPane;
public class TelephoneDigitProgram
{
public static void main (String[] args)
{
char letter; //Line 1
String inputMessage; //Line 2
String inputString; //Line 3
String outputMessage; //Line 4
