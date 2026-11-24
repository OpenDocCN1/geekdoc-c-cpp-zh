
the computer skips the then-clause and proceeds to the statement following the If statement—the assignment statement that sets result to 0. The unhappy outcome is that result ends up as 0 no matter what its initial value was!

The moral here is not to rely on indentation alone; you can’t fool the compiler. If you want a compound statement for a then- or else-clause, you must include the left and right braces.

## A Common Mistake

Earlier we warned against confusing the = operator with the == operator. Here is an example of a mistake that every C++ programmer is guaranteed to make at least once in his or her career:

```
cin >> n;
if (n = 3)
    cout << "n equals 3";    // Wrong
else
    cout << "n doesn't equal 3";
```

This code segment always prints out

n equals 3

no matter what was input for n.

Here is the reason: We've used the wrong operator in the If test. The expression n = 3 is not a logical expression; it's an assignment expression. (If an assignment is written as a separate statement ending with a semicolon, it's an assignment statement.) An assignment expression has a value (here, it's 3) and a side effect (storing 3 into n). In the If statement of our example, the computer finds the value of the tested expression to be 3. Because 3 is a nonzero value and thus is coerced to true, the then-clause is executed, no matter what the value of n is. Worse yet, the side effect of the assignment expression is to store 3 into n, destroying what was there.

Our intention is not to focus on assignment expressions; we discuss their use later in the book. What's important now is that you see the effect of using = when you meant to use ==. The program compiles correctly but runs incorrectly. When debugging a faulty program, always look at your If statements to see whether you've made this particular mistake.

## SOFTWARE MAINTENANCE CASE STUDY: Incorrect Output

### MAINTENANCE TASK
When you were helping your parents with their mortgage loan, you wrote a program to determine the monthly payments given the amount to be borrowed, the interest rate, and the number of years. You gave the same program to a friend to use when she was buying a car. She says that the program gives very strange results. You ask for an example of the erroneous output. She said it gave a ridiculously high rate for an amount of $3000, for 2 years at an interest rate of 6.8%.

### VERIFYING THE BEHAVIOR
Whenever a user reports a bug, you should begin by making sure that you can generate the reported behavior yourself. This sets up the necessary conditions for isolating the problem and testing your modifications. You run the program using the data your friend supplied and the answers seem reasonable.

Loan amount: 3000.00

Interest rate: 0.0680

Number of years: 2

Monthly payment: 134.05

Because you can't get the program to exhibit the bug, you go back to your friend to ask more questions. (Remember, that's one of our problem-solving strategies, and they apply just as much to debugging as to writing new applications.) “What sort of ridiculously high rate did you get?” you ask her. Your friend says that she got 1700.035647311262 as the payment amount. Clearly, $1700.03 per month for 2 years is not correct. What could have gone wrong?

Just as a mechanic may have to go for a drive with a car’s owner to understand what’s wrong, sometimes you have to sit and watch a user run your application. You ask your friend to show you what happened. Here’s what she did:

Loan amount: 3000.00

Interest rate: 6.8000

Number of years: 2

Monthly payment: 1700.04

Aha! You wrote the code to read the interest rate as a decimal fraction, and she is entering it as a percentage! There's an easy solution to this problem. You can tell her to enter the interest rate as a decimal fraction, and you won't have to change the code at all. Such a “fix” is known as a workaround.

She can do this, but says, “It’s annoying to have to do the math in my head. Why can’t you fix the program so that it takes the percentage the way that people normally write it?” She has a good point. As a programmer, you wrote the code in a way that made it easier for you. But a good application should be designed to make it easier for the user, which is what we mean by user friendly. If other people will be using your application, you must think in those terms.

To make your friend happy, you have to change the program to first divide the input percentage by 100. But then you remember that you’ve also given the program to a friend who is a math major and who prefers to enter percentages as decimal fractions. The program could ask the user for his or her preference, but again, that’s more work for the user. What do you do? How to accommodate both kinds of users with the least hassle?

Obviously, there has to be a branch somewhere in the application that chooses between dividing the percentage by 100 and using it as entered. Interest rates on loans are generally no more than about 25% and no less than one-quarter of a percent. So we could simply say that any number greater than or equal to 0.25 is assumed to be a percentage, and any number less than that is a decimal fraction. Thus, the necessary If statement would be written as follows: if (yearlyInterest >= 0.25) // Assume percent entered yearlyInterest = yearlyInterest / 100.0;

Is that the only change? That’s all that’s required to make the program do the proper calculations. However, your friend indicated that it would be nice to have a version that used the keyboard for input and output rather than files. Let’s make this version use keyboard input and output and include our assumptions in the input prompts.

### MODIFIED CODE
You call up the file with your source code so that you can modify it. You also re-familiarize yourself with the compound interest formula: Amount x (1 + Monthly Interest)^Number of Payments x Monthly Interest / ((1 + Monthly Interest)^Number of Payments - 1)

You then enter the revised input and output and the If statement. The changes are highlighted in the code below.

```
// Mortgage Payment Calculator program
// This program determines the monthly payments on a loan given
// the loan amount, the yearly interest rate, and the number of
// years.
//********************************************************************
#include <cmath>
#include <iomanip>
#include <iostream>
using namespace std;

int main()
{
   // Input variables
   float loanAmount;
   float yearlyInterest;
   int numberOfYears;

   // Local variables
   float monthlyInterest;
   int numberOfPayments;
   float payment;

   // Prompts
   cout << "Input loan amount, interest rate, and number of years."
        << endl
        << "An interest rate of less than 0.25 is assumed to be "
        << "a decimal rather than a percent." << endl;

   // Read values
   cin >> loanAmount >> yearlyInterest >> numberOfYears;

   // Calculate values
   if (yearlyInterest >= 0.25)      // Assume percent entered
      yearlyInterest = yearlyInterest / 100.0;
   monthlyInterest = yearlyInterest / 12;
   numberOfPayments = numberOfYears * 12;
   payment = (loanAmount * pow(1 + monthlyInterest, numberOfPayments)
         * monthlyInterest)
         / (pow(1 + monthlyInterest, numberOfPayments) - 1 );

   // Output results
   cout << fixed << "Loan amount: " << setprecision(2)
        << loanAmount << endl << "Interest rate: "
        << setprecision(4) << yearlyInterest * 100.0 << "%" << endl
        << "Number of years: " << numberOfYears << endl;
   cout << fixed
        << "Monthly payment: " << setprecision(2) << payment << endl;

   return 0;
}
```

Here is the output from two test runs of the application, one with data entered as a percentage and one with data entered as a decimal:

```
Input loan amount, interest rate, and number of years.
An interest rate of less than 0.25 is assumed to be
a decimal rather than a percent.
3000 6.8 2
Loan amount: 3000.00
Interest rate: 6.80%
Number of years: 2
Monthly payment: 134.05
```

```
Input loan amount, interest rate, and number of years.
An interest rate of less than 0.25 is assumed to be
a decimal rather than a percent.
3000 0.068 2
Loan amount: 3000.00
Interest rate: 6.80%
Number of years: 2
Monthly payment: 134.05
```

## QUICK CHECK

![](img/bd41361c8cd4e736eeb035c1237fbe0f_298_0.png)

- 5.3.1 Write an If-Then-Else statement that uses the test from Question 5.2.2 to output either "Above freezing." or "Freezing or below.". (pp. 193–195)
- 5.3.2 Why must we provide code for both actions of an If statement? (p. 192)
- 5.3.3 What data type must the expression in parentheses of an If statement evaluate to? (p. 193)

## 5.4 Nested If Statements

There are no restrictions on what the statements in an If can be. Therefore, an If within an If is okay. In fact, an If within an If within an If is legal. The only limitation here is that people cannot follow a structure that is too involved, and
