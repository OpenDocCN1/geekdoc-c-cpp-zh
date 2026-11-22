
![](img/931ae0131a3043a96531f0f62c6ccd8c_153_0.png)

Figure 4-9 A typical execution of the application in Figure 4-8

> > The output in Figure 4-9 appears with varying numbers of decimal places depending on the computed value. Although mathematically correct, you might find the output visually unappealing. Appendix D provides techniques for displaying values to a specific number of decimal places.

The program in Figure 4-8 computes discounts on prices as long as the user enters a non-zero item number. In this example, 0 serves as the sentinel that ends the loop. The loop control variable is the itemNumber. It is initialized when the user enters the first item number, it is compared to the application-ending sentinel in the while statement, and it is altered when the user is prompted for the next item number at the end of the loop body.

> > The first ... itemNumber input statement in the application in Figure 4-8 is an example of a priming read or priming input statement, which is an input statement that initializes a variable before a loop begins. The expression comes from the phrase “priming the pump,” which is the action you take with a pump to get it to start producing.

## TWO TRUTHS AND A LIE: WRITING TYPICAL LOOPS

- 1. Loops frequently are used to verify input when a user must make a choice from a limited set of values.
- 2. Loops frequently are used to determine which of two logical paths a program should follow.
- 3. Loops frequently are used to process large numbers of data records from files.

The lie is statement 2. Decisions are used to determine which of two loop paths to follow when loops are used. Loops frequently are used to process large numbers of data records from files.

## AVOIDING COMMON PITFALLS WITH LOOPS

Whether you are first learning to use repetition statements or you are an experienced programmer, it is easy to make several types of mistakes:

- Adding an unwanted semicolon
- Forgetting curly braces
- Failing to initialize a loop control variable
- Failing to alter a loop control variable
- Making the same types of mistakes you can make with selections, including forgetting that C++ is case sensitive, assuming indentation has a logical purpose, using = instead of ==, and using the AND operator when you intend to use the OR operator

## PITFALL: ADDING AN UNWANTED SEMICOLON

In C++, you must always remember that a statement is complete when you reach its semicolon. For example, consider the while loop in Figure 4-10. The code segment is supposed to display the numbers 1 through 10. However, the programmer has inadvertently included a semicolon at the end of the line containing the while statement’s Boolean comparison. Figure 4-11 shows the logic that expresses the way the code is written. Because the semicolon immediately follows the Boolean expression, the first statement in the code is interpreted as if number <= 10, then do nothing. The entire body of the loop exists after the closing parenthesis of the while statement and before the semicolon that immediately follows. The body of the loop is an empty body, that is, one containing no statements. So, although the Boolean expression is true, and although the loop body is entered, no actions are taken because no actions are listed in the body. The Boolean expression is evaluated again and it is still true, so the empty body executes again, and the Boolean expression is evaluated again. This type of loop is an infinite loop; it executes repeatedly forever. In this case, no output displays, but the evaluation occurs infinitely.

```
number = 1;
while (number <= 10)
{
    cout << number << endl;
    ++number;
}
```

> > **DON'T DO IT**
> The programmer did not intend to use a semicolon here.

![](img/931ae0131a3043a96531f0f62c6ccd8c_154_0.png)

Figure 4-10 A misleading, do-nothing while statement

Figure 4-11 Diagram of logic of while statement in Figure 4-10

In most C++ compilers you can stop an infinite loop from executing by pressing the Ctrl + C or Ctrl + Break keys. If a program runs for several seconds and appears to be doing nothing, or produces repeated output, you should suspect an infinite loop.

Remember that C++ ignores indentations, so although it appears that the last two statements in the code in Figure 4-10 depend on the evaluation of the Boolean expression, they do not. Likewise, the curly braces block the final two statements, but that does not make them depend on the while expression.

## PITFALLS: FORGETTING CURLY BRACES OR FORGETTING TO ALTER A LOOP CONTROL VARIABLE

As you learned with the if statement in Chapter 4, in C++ the appropriate use of curly braces is essential to achieving the desired outcome. Consider the loop in Figure 4-12. Just like the example in Figure 4-10, this code is intended to display the values 1 through 10. This example does not include an extraneous semicolon, but instead the curly braces have been omitted from the block following the while statement. Figure 4-13 shows the resulting logic. In the code segment, number is initialized to 1. It is compared to 10, so the Boolean expression is true and the number is displayed. The loop ends after that statement, so the comparison is made again, it is still true, and the same number, 1, displays again. In this code segment, a series of 1s displays infinitely because the statement that would alter the number is not part of the while loop.

```
number = 1;
while (number <= 10)
    cout << number << endl;
    ++number;
```

> **DON'T DO IT**
> The while loop ends at the semicolon. The statement that increments number is not part of the loop.

![](img/931ae0131a3043a96531f0f62c6ccd8c_155_0.png)

Figure 4-12 A misleading, infinitely looping while statement

Figure 4-13 Diagram of logic of while statement in Figure 4-12

In Figure 4-12, the statement that increments number appears to be part of the loop because it is indented. However, as you already know, C++ ignores indentation. Only semicolons or curly braces can determine a loop's end.

The error produced by the program in Figure 4-12 is the same type of error that would occur if you simply forgot to alter the loop control variable within the body of the loop—the statement that increments number is not part of the loop. Even if you remembered the braces to block statements after the while comparison, no matter how many statements you placed with the loop body, if you did not include any statement that altered the loop control variable, there would be no chance for the while comparison to ever be false, and so there would be no chance for the loop to end.

## PITFALL: FAILING TO INITIALIZE A LOOP CONTROL VARIABLE

In C++ an uninitialized variable has an unknown value; programmers call this unknown value a garbage value because it is of no practical use. Failing to initialize a loop control variable can produce unpredictable results. For example, Figure 4-14 shows a program that, like several of the previous examples, is intended to display the values 1 through 10. However, the programmer has not assigned any starting value to the loop control variable. Depending on your compiler, when the while statement compares the value of number to 10, the expression might be true or false. Some compilers, like Visual Studio 2008, issue a warning, but let you run the program. Some compilers will simply use the garbage value of number, so if it is, for example, 200, the loop body will never be entered, and the program will produce no output. On the other hand, if it is, for example, -83242, then the program will evaluate the Boolean expression as true, print the value, add 1, and print again, for thousands of loop repetitions until number increases to 11. Some compilers, like Visual Studio 2005, simply issue an error message and ask whether you want to stop the program. In any event, it is always safest and clearest to initialize a loop control variable just prior to the start of the loop. For example, Figure 4-15 shows the output of the program when it is run in Visual Studio 2008. Although the programmer intended to display values from 1 through 10, instead, the list starts with 0.

```
#include<iostream>
using namespace std;
int main()
{
   int number;
   while(number <= 10)
   {
      cout << number << endl;
      ++number;
   }
   return 0;
}
```

> If you fail to provide an initial value for a variable before you use it, you are using an undeclared variable. Some compilers have declared it but not assigned a value, but it is assigned a value. It is an undefined variable.

Figure 4-14 A program containing a loop with an uninitialized loop control variable

![](img/931ae0131a3043a96531f0f62c6ccd8c_156_0.png)

Figure 4-15 Output of program in Figure 4-14 in Visual Studio 2008
