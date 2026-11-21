
- 2. Job applications are sometimes screened by software that makes decisions about a candidate’s suitability based on keywords in the applications. For example, when a help-wanted ad lists “management experience,” the presence of those exact words might determine which resumes are chosen for further scrutiny. Is such screening fair to applicants?

- 3. Medical facilities often have more patients waiting for organ transplants than there are available organs. Suppose you have been asked to write a computer program that selects which of several candidates should receive an available organ. What data would you want on file to use in your program, and what decisions would you make based on the data? What data do you think others might use that you would not use?

## LOOPING

In this chapter you will:

- Learn about the loop structure
- Learn how to create loops using the while statement
- Learn how to create loops using the for statement
- Learn how to create loops using the do statement
- Use nested loops
- Accumulate totals
- Understand how to improve loop performance

In Chapter 3, you learned how computers make decisions. Looping allows a program to repeat tasks based on a decision. For example, programs that produce thousands of paychecks or invoices rely on the ability to loop to repeat instructions. Likewise, programs that repeatedly prompt you for a valid credit card number or for the correct answer to a tutorial question require the ability to loop to do their jobs efficiently. In this chapter, you will learn to create loops in C# programs.

### LEARNING ABOUT THE LOOP STRUCTURE

If making decisions is what makes programs seem smart, looping is what makes programs seem powerful. A loop is a structure that allows repeated execution of a block of statements. Within a looping structure, a Boolean expression is evaluated. If it is true, a block of statements called the loop body executes, and the Boolean expression is evaluated again. As long as the expression is true, the statements in the loop body continue to execute. When the Boolean evaluation is false, the loop ends. Figure 4-1 shows a diagram of the logic of a loop.

> **NOTE**
> One execution of any loop is called an iteration.

> **NOTE**
> Recall from Chapter 3 that a block of statements might include a single statement with or without curly braces, or it might include multiple statements enclosed within curly braces.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_159_0.png)

Figure 4-1 Flowchart of a loop structure

In C#, you can use several mechanisms to create loops. In this chapter, you will learn to use three types of loops:

- A while loop, in which the loop-controlling Boolean expression is the first statement in the loop
- A for loop, which is usually used as a concise format in which to execute loops
- A do loop (or do-while loop), in which the loop-controlling Boolean expression is the last statement in the loop

### TWO TRUTHS AND A LIE: LEARNING ABOUT THE LOOP STRUCTURE

- 1. A loop is a structure that allows repeated execution of a block of statements.
- 2. In a loop, when a tested expression is true, the loop ends.
- 3. In a while loop, a loop-controlling Boolean expression is the first statement.
- The lie is statement #2. A loop continues while a tested expression is true and ends when it is false.

### USING THE while LOOP

You can use a **while loop** to execute a body of statements continuously as long as some condition continues to be true. A while loop consists of the keyword while, followed by a Boolean expression within parentheses, followed by the body of the loop. The body can be a single statement or a block of statements surrounded by curly braces.

For example, the following code shows an integer declaration followed by a loop that causes the message “Hello” to display (theoretically) forever because there is no code to end the loop. A loop that never ends is called an **infinite loop**.

```
int number = 1;
while (number > 0)
   Console.WriteLine("Hello");
```

In this loop, the expression number > 0 evaluates as true, and “Hello” is displayed. The expression number > 0 evaluates as true again and “Hello” is displayed again. Because nothing ever alters the value of number, the loop runs forever, evaluating the same expression and repeatedly printing “Hello” (as long as computer memory and hardware allow).

> **NOTE**
> The evaluated Boolean expression is in what is called a statement. A statement that can be a compound expression that uses ANDs and ORs (just as within an if statement).

> **NOTE**
> An infinite loop does not actually execute infinitely. All programs run with the help of the computer’s operating system and hardware, both of which have finite capacities.

> **NOTE**
> It is always a bad idea to write an infinite loop, although even experienced programmers write them by accident. If you ever find yourself in the midst of executing an infinite loop, you can break out by holding down the Ctrl key and pressing the C key or Break (Pause) key.

To make a while loop end correctly, three separate actions should occur:

- A variable, the **loop control variable**, is initialized (before entering the loop).
- The loop control variable is tested in the **while** expression.
- The body of the **while** statement must take some action that alters the value of the loop control variable (so that the **while** expression eventually evaluates as **false**).

For example, Figure 4-2 shows the logic for a loop that displays “Hello” four times. The variable number is initialized to 1 and a constant, LIMIT, is initialized to 5. The variable is less than LIMIT, and so the loop body executes. The loop body shown in Figure 4-2 contains two statements. The first prints "Hello" and the second adds 1 to number. The next time number is evaluated, its value is 2, which is still less than LIMIT, so the loop body executes again. "Hello" prints a third time and the number becomes 4, then "Hello" prints a fourth time and the number becomes 5. Now when the expression number < LIMIT evaluates, it is false, so the loop ends. If there were any subsequent statements following the while loop's closing curly brace, they would execute after the loop was finished.

Figure 4-3 shows a C# program that uses the same logic as diagrammed in Figure 4-2. After the declarations, the shaded while expression compares number to LIMIT. The two statements that execute each time the Boolean expression is true are blocked using a pair of curly braces. Figure 4-4 shows the output.

```
using System;
public class FourHellos
{
   public static void Main()
   {
      int number = 1;
      const int LIMIT = 5;
      while(number < LIMIT)
      {
         Console.WriteLine("Hello");
         number = number + 1;
      }
   }
}
```

Figure 4-3 A program that contains a while loop whose body executes four times

![](img/eb7f478c8faf5839c481ed4df6f56c8b_161_0.png)

Figure 4-4 Output of FourHellos program

> **NOTE**
> To an algebra student, a statement such as number = number + 1; looks wrong—a value can never be one more than itself. In C# (and many other programming languages), however, the expression number = number + 1; isn't a mathematical equation; rather, it is a programming language statement that takes the value of number, adds 1 to it, and assigns the new value back to number. Recall from Chapter 2 that you also can use a shortcut operator to increase the value of a variable by 1. Instead of number = number + 1, you could achieve the same final result by writing number++;, ++number;, or number += 1.

The curly braces surrounding the body of the while loop in Figure 4-3 are important. If they are omitted, the while loop ends at the end of the “Hello” statement. Adding 1 to number would no longer be part of the loop body, so an infinite loop would be created. Even if the statement number = number + 1; was indented under the while statement, it would not be part of the loop without the surrounding curly braces. Figure 4-5 shows the incorrect logic that would result from omitting the curly braces.

```
int number = 1;
const int LIMIT = 5;
while(number < LIMIT)
Console.WriteLine("Hello");
number = number + 1;
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_162_0.png)

Because this code contains no curly braces, the while statement ends with the first semicolon and an infinite loop is created.

Figure 4-5 Incorrect logic when curly braces are omitted from the loop in the FourHellos program

Also, if a semicolon is mistakenly placed at the end of the partial statement, as in Figure 4-6, then the loop is also infinite. This loop has an empty body, or a body with no statements in it. In this case, number is initialized to 1, the Boolean expression number < LIMIT evaluates, and because it is true, the loop body is entered. Because the loop body is empty, ending at the semicolon, no action takes place, and the Boolean expression evaluates again. It is still true (nothing has changed), so the empty body is entered again, and the infinite loop continues. The program can never progress to either the statement that displays “Hello” or the statement that increases the value of number. The fact that these two statements are blocked using curly braces has no effect because of the incorrectly placed semicolon.

Within a correctly functioning loop’s body, you can change the value of the loop control variable in a number of ways. Many loop control variable values are altered by incrementing, or adding to them, as in Figures 4-2 and 4-3. Other loops are controlled by reducing, or decrementing, a variable and testing whether the value remains greater than some benchmark value. A loop for which the number of iterations is predetermined is called a definite loop or counted loop. Often, the value of a loop control variable is not altered by arithmetic, but instead is altered by user input. For example, perhaps you want to continue performing some task while the user indicates a desire to continue. In that case, you do not know when you write the program whether the loop will be executed two times, 200 times, or not at all. This type of loop is an indefinite loop.
