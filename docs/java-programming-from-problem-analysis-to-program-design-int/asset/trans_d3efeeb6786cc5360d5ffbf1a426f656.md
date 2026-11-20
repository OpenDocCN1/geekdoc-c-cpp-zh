

{
    case 0:
        evens++;
        if (number == 0)
            zeros++;
        break;
    case 1:
    case -1:
        odds++;
    } //end switch
} //end for loop
System.out.println();
//Step 4
System.out.println("There are " + evens + " evens, "
    + "which also includes "
    + zeros + " zeros");
System.out.println("Total number of odds is: " + odds);
}

Sample Run: (In this sample run, the user input is shaded.)

```
Please enter 20 integers, positive, negative, or zeros.
0 0 -2 -3 -5 6 7 8 0 3 0 -23 -8 0 2 9 0 12 67 54
There are 13 evens, which also includes 6 zeros
Total number of odds is: 7
```

We recommend that you do a walk-through of this program using the above sample input.

Note that the switch statement in Step 3c can also be written as an if...else statement as follows:

```
if (number % 2 == 0)
{
    evens++;
    if (number == 0)
        zeros++;
}
else
    odds++;
```

## do...while 循环（重复）结构

This section describes the third type of looping or repetition structure—a do...while loop. The general form of a do...while statement is:

```
do
statement
while (logical expression);
```

In Java, do is a reserved word. As with the other repetition structures, the do...while statement can be either a simple or compound statement. If it is a compound statement, enclose it between braces. The logical expression is called the loop condition. Figure 5-5 shows the flow of execution of a do...while loop.

![](img/385f0ac1812333f7bf8ea10e955cbe13_326_0.png)

图 5-5 do...while 循环

The statement executes first, and then the logical expression is evaluated. If the logical expression evaluates to true, the statement executes again. As long as the logical expression in a do...while statement is true, the statement executes. To avoid an infinite loop, you must, as before, make sure that the body of the loop contains a statement that ultimately makes the logical expression evaluate to false and assures that it exits properly.

### 示例 5-16

```
i = 0;
do
{
    System.out.print(i + " ");
    i = i + 5;
} while (i <= 20);
```

The output of this code is:

```
0 5 10 15 20
```

After the value 20 is output, the statement:
i = i + 5;
changes the value of i to 25, so i <= 20 becomes false, which halts the loop.

Because the while or for loops both have entry conditions, these loops might never activate. The do...while loop, on the other hand, has an exit condition; therefore, the body of the do...while loop always executes at least once.

In a while or for loop, the loop condition is evaluated before executing the body of the loop. Therefore, while and for loops are called pretest loops. On the other hand, the loop condition in a do...while loop is evaluated after executing the body of the loop. Therefore, do...while loops are called post-test loops.

### 示例 5-17

Consider the following two loops:

```
a. i = 11;
   while (i <= 10)
   {
      System.out.print(i + " ");
      i = i + 5;
   }
   System.out.println();
```

```
b. i = 11;
   do
   {
      System.out.print(i + " ");
      i = i + 5;
   } while (i <= 10);
   System.out.println();
```

In (a), the while loop produces nothing. In (b), the do...while loop outputs the number 11 and also changes the value of i to 16.

A do...while loop can be used for input validation. Suppose that a program prompts a user to enter a test score, which must be greater than or equal to 0 and less than or equal to 50. If the user enters a score less than 0 or greater than 50, the user should be prompted to re-enter the score. The following do...while loop can be used to accomplish this objective:

```
int score;
do
{
    System.out.print("Enter a score between 0 and 50: ");
    score = console.nextInt();
    System.out.println();
}
while (score < 0 || score > 50);
```

### 示例 5-18 可被 3 和 9 整除测试

Suppose that m and n are integers and m is nonzero. Then m is called a divisor of n if n = mt for some integer t; that is, when m divides n, the remainder is 0.

Let n = akak-1...a1a0 be an integer. Let s = ak + ak-1 + ak-2 + ... + a1 + a0 be the sum of the digits of n. It is known that n is divisible by 3 and 9 if s is divisible by 3 and 9. In other words, an integer is divisible by 3 and 9 if and only if the sum of its digits is divisible by 3 and 9.

For example, suppose n = 27193257. Then, s = 2 + 7 + 1 + 9 + 3 + 2 + 5 + 7 = 36. Because 36 is divisible by both 3 and 9, it follows that 27193257 is divisible by both 3 and 9.

Next, we write a program that determines whether a positive integer is divisible by 3 and 9 by first finding the sum of its digits and then checking whether the sum is divisible by 3 and 9.

To find the sum of the digits of a positive integer, we need to extract each digit of the number. Consider the number 951372. Note that 951372 % 10 = 2, which is the last digit of 951372. Also note that 951372 / 10 = 95137, that is, when the number is divided by 10, it removes the last digit. Next, we repeat this process on the number 95137. Of course, we need to add the extracted digits.

Suppose that sum and num are int variables and the positive integer is stored in num. We thus have the following algorithm to find the sum of the digits:

```
sum = 0;
do
{
    sum = sum + num % 10; //extract the last digit
    num = num / 10; //and add it to sum
} //remove the last digit
while (num > 0);
```

Using this algorithm, we can write the following program that uses a do...while loop to implement the preceding divisibility test algorithm.

//Program: Divisibility test by 3 and 9
import java.util.*;
public class DivisibilityTest
{
    static Scanner console = new Scanner(System.in);
    public static void main (String[] args)
    {
        int num;
        int temp;
        int sum;
        System.out.print("Enter a positive integer: ");
        num = console.nextInt();
        System.out.println();
        temp = num;
        sum = 0;
        do
        {
            sum = sum + num % 10; //extract the last digit
            num = num / 10; //remove the last digit
        }
        while (num > 0);
        System.out.println("The sum of the digits = " + sum);
        if (sum % 3 == 0)
            System.out.println(temp + " is divisible by 3");
        else
            System.out.println(temp + " is not divisible by 3");
        if (sum % 9 == 0)
            System.out.println(temp + " is divisible by 9");
        else
            System.out.println(temp + " is not divisible by 9");
    }
}
```

Sample Runs: (In these sample runs, the user input is shaded.)

### 示例运行 1：

```
Enter a positive integer: 27193257
The sum of the digits = 36
27193257 is divisible by 3
27193257 is divisible by 9
```

### 示例运行 2：

```
Enter a positive integer: 609321
The sum of the digits = 21
609321 is divisible by 3
609321 is not divisible by 9
```

### 示例运行 3：

```
Enter a positive integer: 161905102
The sum of the digits = 25
161905102 is not divisible by 3
161905102 is not divisible by 9
```

## 选择合适的循环结构

All three loops have a place in Java. If you know or the program can determine in advance the number of repetitions needed, the for loop is the correct choice. If you do not know, and the program cannot determine in advance, the number of repetitions needed, and it could be zero, the while loop is the right choice. If you do not know, and the program cannot determine in advance, the number of repetitions needed, and it is at least one, the do...while loop is the right choice.

## break 和 continue 语句

The break and continue statements alter the flow of control in a program. As you have seen, the break statement, when executed in a switch structure, provides an immediate exit from the switch structure. Similarly, you can use the break statement in while, for, and do...while loops to immediately exit from these structures. The break statement is typically used for two purposes:

- 提前退出循环
- 跳过 switch 结构的其余部分

After the break statement executes, the program continues to execute starting at the first statement after the structure.

Suppose that you have the following declaration:

```
static Scanner console = new Scanner(System.in);
int sum;
int num;
boolean isNegative;
```

The use of a break statement in a loop can eliminate the use of certain boolean variables. The following Java code segment helps illustrate this idea:

