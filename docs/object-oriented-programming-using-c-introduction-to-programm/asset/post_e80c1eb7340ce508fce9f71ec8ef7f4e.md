
The most common mistake that beginning programmers make when analyzing a `for` loop is thinking that all three actions (initialize, evaluate, and alter) take place before the body of the loop executes. However, that is not the case. Another misconception is that all three actions occur on every pass through the loop. That is not the case either. The first portion of the `for` loop expression (the part before the first semicolon) occurs only once, the first time the statement is encountered. Then the middle portion (the part between the two semicolons) is evaluated and only if it is true do three things happen:

- the loop body executes
- the third, altering portion of the `for` expression (the part after the second semicolon) executes
- the middle evaluation is performed again

Just as with an `if` statement or `while` loop, you can block any number of statements to be executed when the middle portion of the `for` statement is true. Just as with other C++ statements, the placement of semicolons and curly braces is of the utmost importance.

C++ programmers usually prefer to declare variables at the beginning of a function. This is partly because of tradition (because it was required in the C language that is an ancestor of C++), and also because when all variables are located in one place, it is easier to implement later changes. One common exception to this rule is declaring the variable used to control a `for` loop. The variable is often declared and initialized inside the `for` statement, as in the highlighted portion in the following example:

```
for (int count = 1; count < 4; ++count)
    cout << count << endl;
```

This form, declaring the loop control variable within the `for` statement, is most often used when the variable will only be used for the life of the loop. If the variable is one that is needed in other parts of the function, it should be declared along with all the other variables at the start of the function.

As a custom, many programmers use the variable names i, j, and k for variables that are used only to count the execution of a loop.

With some compilers, a variable declared within a `for` loop is recognized only for the duration of that loop. With others, you can use the variable later in the same function. For portability, you should declare a loop control variable within a `for` loop only if you intend to use it only for the duration of that loop.

```
int value;
for (cout << "Enter first value ", cin >> value;
    value != 0;
    cout << "Enter another value or 0 to quit ", cin >> value)
    cout << value << endl;
```

This loop displays the first prompt and accepts the first value, then, in the middle portion, compares the value to 0. If the value is not 0, the loop body displays the value, and the final part of the `for` loop executes, prompting for and accepting another value. Although this `for` loop works, it is highly unconventional. This type of loop, which relies on user input, cannot be easily expressed as a conventional `while` loop. This book follows the convention of using `for` loops for count-controlled sequences.

## TWO TRUTHS AND A LIE: THE for LOOP

- 1. The for statement is most useful for those times when a while loop will not work.
- 2. The for statement always contains exactly two semicolons.
- 3. The first section of a for expression, before the first semicolon, executes before the loop begins.

## PRETEST VS. POSTTEST LOOPS

Whether you use a while loop or a for loop, the loop body might never execute. Both of these loops are **pretest loops**—loops in which the loop control variable is tested before the loop body is executed.

For example, Figure 4-21 shows a program that asks a user to enter an investment amount and a length of time to hold the investment. The application then displays the user’s balance at the beginning of every year for the number of years indicated, using a constant interest rate of 4 percent. After the loop ends, the user’s final balance is displayed.

```
#include<iostream>
using namespace std;
int main()
{
   double investment;
   double INTEREST_RATE = 0.04;
   int years;
   int count = 1;
   cout << "Enter the amount you have to invest ";
   cin >> investment;
   cout << "Enter the number of years to invest ";
   cin >> years;
   while(count <= years)
   {
      cout << "At the start of year " << count <<
      ", you have $" << investment << endl;
      investment = investment + investment * INTEREST_RATE;
      ++count;
   }
   cout << "At the end of the investment period, " <<
      " you have $" << investment << endl;
   return 0;
}
```

Figure 4-21 A program with a while loop that displays user’s increasing investment balance

Figure 4-22 shows a typical execution of the program, with the user investing $1000 for five years. However, suppose that when the program in Figure 4-21 is executed, the user enters 0 or a negative number for the years. In those cases, when count is compared to years, it will not be less or equal; the Boolean expression will be false, the loop body will not execute, and the output will look like Figure 4-23. Because the loop in Figure 4-21 is a pretest loop, the test is made before the loop body executes even once. The output in Figure 4-23 is correct, that is, the user's investment amount at the end of the term is correct. However, the user did not receive the data-entry confirming message about the value of the investment at the beginning of the term.

![](img/931ae0131a3043a96531f0f62c6ccd8c_163_0.png)

Figure 4-22 Output of program in Figure 4-21 when user enters 1000.00 and 5

![](img/931ae0131a3043a96531f0f62c6ccd8c_163_1.png)

Figure 4-23 Output of program in Figure 4-21 when user enters 1000.00 and 0

Occasionally, you want to ensure that a loop body executes at least once. One alternative would be to place a copy of the loop body code prior to the existing loop. That way, the code definitely would execute one time even if the loop body was never entered. An alternative is to use a posttest loop—one in which the loop control variable is tested after the loop body executes. Figure 4-24 illustrates the difference between a pretest and posttest loop.

In C++, the do-while statement controls a loop that tests the loop-continuing condition at the end, or bottom, of the loop. (With a while loop, programmers say that the expression you are testing is evaluated at the top of the loop, or prior to executing any loop body statements.) The do-while statement takes the form:

```
do
    statement-or-block
while (Boolean expression);
```

![](img/931ae0131a3043a96531f0f62c6ccd8c_164_0.png)

For example, suppose you want to write a program that projects sales goals for a salesperson for the next several years. Figure 4-25 shows an application in which the user is prompted for a first year's merchandise sales amount and a number of years to project the goals. For the first year, the salesperson's goal is the current sales amount. After that, sales are projected to grow at a rate of 8 percent per year. Figure 4-26 shows a diagram of the logic of the shaded do-while portion of the application.

```
#include<iostream>
using namespace std;
int main()
{
   double sales;
   const double RATE = .08;
   int years;
   int count = 1;
   cout << "Enter the initial sales amount ";
   cin >> sales;
   cout << "Enter the number of years to project ";
   cin >> years;
   do
   {
      cout << "The goal for year " << count << " is " << sales << endl;
      sales = sales + sales * RATE;
      ++count;
   }while (count <= years);
   return 0;
}
```

Figure 4-25 A program with a do-while loop that displays a salesperson's increasing sales goals

![](img/931ae0131a3043a96531f0f62c6ccd8c_165_0.png)

Figure 4-26 Diagram of the logic in the do-while loop in Figure 4-25

In the application in Figure 4-25, after the user enters the original sales figure and the number of years for the projection, the do-while loop begins. The goal for year 1 (the original amount) is displayed, and then the sales amount is increased for the next year. The count is increased and then the first comparison is made. No matter what the outcome of this comparison, the loop body has executed once, ensuring there always will be output. Figure 4-27 shows the projections when a salesperson sells $20,000 worth of merchandise in the current year and asks for a five-year projection. Figure 4-28 shows the output when a salesperson sells $20,000 worth of merchandise but asks for 0 years of projections. Even though the years value is 0, the loop executes once, producing some output. After the loop executes, the decision is made that stops the loop from recycling.

![](img/931ae0131a3043a96531f0f62c6ccd8c_165_1.png)

Figure 4-27 Output of program in Figure 4-25 when user enters 20000.00 and 5

![](img/931ae0131a3043a96531f0f62c6ccd8c_165_2.png)

Figure 4-28 Output of program in Figure 4-25 when user enters 20000.00 and 0
