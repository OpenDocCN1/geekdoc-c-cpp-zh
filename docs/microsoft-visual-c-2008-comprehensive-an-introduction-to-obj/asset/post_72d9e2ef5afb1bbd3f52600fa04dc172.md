
- You can perform more than one test by evaluating compound conditions, as in the following:

```
for(g = 0; g < 3 && h > 1; ++g)
```

- You can decrement or perform some other task at the end of the loop's execution, as in:

```
for(g = 5; g >= 1; --g)
```

- You can perform multiple tasks at the end of the loop's execution, as in:

```
for(g = 0; g < 5; ++g, ++h)
```

- You can leave one or more portions of the for expression empty, although the two semicolons are still required as placeholders to separate the three sections.

### TWO TRUTHS & A LIE
You will learn about a similar loop, the foreach loop, when you study arrays in Chapter 5.

Generally, you should use the for loop for its intended purpose, which is a shorthand way of programming a definite loop.

Just as with a decision or a while loop, statements in a for loop can be blocked. For example, the following loop displays "Hello" and "Goodbye" four times each:

```
const int TIMES = 4;
for(int var = 0; var < TIMES; ++var)
{
    Console.WriteLine("Hello");
    Console.WriteLine("Goodbye");
}
```

Without the curly braces in this code, "Hello" would be displayed four times, but "Goodbye" would be displayed only once.

### TWO TRUTHS AND A LIE: USING THE for LOOP

- 1. The following statement displays the numbers 3 through 6:
   `for (int x = 3; x <= 6; ++x)`
   `Console.WriteLine(x);`

- 2. The following statement displays the numbers 4 through 9:
   `for (int x = 3; x < 9; ++x)`
   `Console.WriteLine(x + 1);`

- 3. The following statement displays the numbers 5 through 12:
   `for (int x = 5; x < 12; ++x)`
   `Console.WriteLine(x);`

*The false statement is #2. That loop only displays the numbers 5 through 11, because 11 is when x is 12 the loop body is not executed*

## USING THE do LOOP

With each of the loops you have learned about so far, the loop body might execute many times, but it is also possible that the loop will not execute at all. For example, recall the bank balance program that displays compound interest, part of which is shown in Figure 4-10. The loop begins by testing the value of response. If the user has not entered Y, the loop body never executes. The while loop checks a value at the "top" of the loop before the body has a chance to execute.

```
Console.Write("Do you want to see your balance? Y or N ...");
inputString = Console.ReadLine();
response = Convert.ToChar(inputString);
while(response == 'Y')
{
    Console.WriteLine("Bank balance is {0}", bankBal.ToString("C"));
    bankBal = bankBal + bankBal * INT_RATE;
    Console.Write("Do you want to see next year's balance? Y or N ...");
    inputString = Console.ReadLine();
    response = Convert.ToChar(inputString);
}
```

Figure 4-10 Part of the bank balance program using a while loop

Sometimes you might need a loop body to execute at least one time. If so, you want to write a loop that checks at the "bottom" of the loop after the first iteration. The do loop checks the bottom of the loop after one repetition has occurred. Figure 4-11 shows a diagram of the structure of a do loop.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_168_0.png)

Figure 4-11 Flowchart of a do loop

![](img/eb7f478c8faf5839c481ed4df6f56c8b_169_0.png)

```
do
{
    Console.WriteLine("Bank balance is {0}", bankBal.ToString("C"));
    bankBal = bankBal + bankBal * INT_RATE;
    Console.Write("Do you want to see next year's balance? Y or N ...");
    inputString = Console.ReadLine();
    response = Convert.ToChar(inputString);
} while(response == 'Y');
```

> With the do loop, the loop control variable is tested after the loop body has executed one time.

**Figure 4-12 Part of the bank balance program using a do loop**

Figure 4-12 shows the logic for a do loop in a bank balance program, along with the C# code. The loop starts with the keyword do. The body of the loop follows and is contained within curly braces. Within the loop, the next balance is calculated and the user is prompted for a response. The Boolean expression that controls loop execution is written using a while statement, placed after the loop body. The bankBal variable is output the first time before the user has any option of responding. At the end of the loop, the user is prompted, “Do you want to see next year’s balance? Y or N ...” Now the user has the option of seeing more balances, but the first value of the balance was unavoidable. The user’s response is checked at the bottom of the loop. If it is Y, then the loop repeats.

> **NOTE**
> In a do loop, as a matter of style, many programmers prefer to align the while expression with the do keyword that starts the loop. Others feel that placing the while expression on its own line increases the chances that readers might misinterpret the line as the start of its own while statement instead of marking the end of a do statement.

In any situation where you want to loop, you never are required to use a do loop. Within the bank balance example, you could unconditionally display the bank balance once, prompt the user, and then start a while loop that might not be entered. However, when you know you want to perform some task at least one time, the do loop is convenient.

> **TIP**
> A while loop is a pretest loop—one in which the loop control variable is tested before the loop body executes. A do loop is a posttest loop—one in which the loop body is testable after the loop body executes.

### TWO TRUTHS AND A LIE: USING THE do LOOP

- 1. The do loop checks the bottom of the loop after one repetition has occurred.
- 2. The Boolean expression that controls do loop execution is written using a while statement, placed after the loop body.
- 3. You never are required to use a do loop, you can always substitute one execution of the body statements followed by a while loop.

## USING NESTED LOOPS

Just as if statements can be nested, so can loop statements. You can place a while loop within a while loop, a for loop within a for loop, a while loop within a for loop, and any other combination. When loops are nested, each pair contains an inner loop and an outer loop. The inner loop must be entirely contained within the outer loop; loops can never overlap. Figure 4-13 shows a diagram in which the shaded loop is nested within another loop; the shaded area is the inner loop as well as the body of the outer loop.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_170_0.png)

Suppose you want to display future bank balances for different years at a variety of interest rates. Figure 4-14 shows an application that contains an outer loop controlled by interest rates (starting with the first shaded statement in the figure) and an inner loop controlled by years (starting with the second shaded statement). The application displays annually compounded interest on $1000 at 4%, 6%, and 8% interest rates for 1 through 5 years. Figure 4-15 shows the output.

When you use a loop within a loop, you should always think of the outer loop as the all-encompassing loop. When you describe the task at hand, you often use the word “each” to refer to the inner loop. For example, if you wanted to print balances for different

```
using System;
public class LoopingBankBal2
{
   public static void Main()
   {
      double bankBal;
      double rate;
      int year;
      const double START_BAL = 1000;
      const double START_INT = 0.04;
      const double INT_INCREASE = 0.02;
      const double LAST_INT = 0.08;
      const int END_YEAR = 5;
   for(rate = START_INT; rate <= LAST_INT; rate += INT_INCREASE)
   {
      bankBal = START_BAL;
      Console.WriteLine("Starting bank balance is {0}",
         bankBal.ToString("C"));
      Console.WriteLine(" Interest Rate: {0}",
         rate.ToString("P"));
   for(year = 1; year <= END_YEAR; ++year)
   {
      bankBal = bankBal + bankBal * rate;
      Console.WriteLine(" After year {0}, bank balance is {1}",
         year, bankBal.ToString("C"));
   }
   }
}
```

Figure 4-14 The LoopingBankBal2 program
