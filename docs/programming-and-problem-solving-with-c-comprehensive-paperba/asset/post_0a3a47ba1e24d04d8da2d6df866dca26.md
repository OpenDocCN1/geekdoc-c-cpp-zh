
Here is one in which the division fails:

![](img/072322c3be4443731901ac3fb2a79d1a_224_0.png)

When you use blocks in an If statement, you must remember this rule of C++ syntax: Never use a semicolon after the right brace of a block. Semicolons are used only to terminate simple statements such as assignment statements, input statements, and output statements. If you look at the previous examples, you won't see a semicolon after the right brace that signals the end of each block.

## MATTERS OF STYLE Braces and Blocks

![](img/072322c3be4443731901ac3fb2a79d1a_224_1.png)

C++ programmers use different styles when it comes to locating the left brace of a block. The style we use in this book puts the left and right braces directly below the words if and else, with each brace appearing on its own line:

```
if (n >= 2)
{
    alpha = 5;
    beta = 8;
}
else
{
    alpha = 23;
    beta = 12;
}
```

Another popular style is to place the left braces at the end of the if line and the else line; the right braces still line up directly below the words if and else. This way of formatting the if statement originated with programmers using the C language, the predecessor of C++.

```
if (n >= 2) {
    alpha = 5;
    beta = 8;
}
else {
    alpha = 23;
    beta = 12;
}
```

It makes no difference to the C++ compiler which style you use (and there are other styles as well). It's a matter of personal preference. Whichever style you use, though, you should always use the same style throughout a program. Inconsistency can confuse the person reading your program and give the impression of carelessness.

## The If-Then Form

Sometimes you run into a situation where you want to say, “If a certain condition exists, then perform some action; otherwise, don’t do anything.” In other words, you want the computer to skip a sequence of instructions if a certain condition isn’t met. You could do this by leaving the else branch empty, using only the null statement:

```
if (a < b)
    c = 20;
else
    ;
```

Better yet, you can simply leave off the else part. The resulting statement is the If-Then form of the if statement. This is its syntax template:

### If Statement (the If-Then form)

![](img/072322c3be4443731901ac3fb2a79d1a_225_0.png)

Here’s an example of an If-Then. Notice the indentation and the placement of the statement that follows the If-Then.

```
if (age < 18)
    cout << "Not an eligible ";
    cout << "voter." << endl;
```

This statement means that if age is less than 18, first print “Not an eligible ” and then print “voter.” If age is not less than 18, skip the first output statement and go directly to print “voter.” FIGURE 5.5 shows the flow of control for an If-Then statement.

Like the two branches in an If-Then-Else, the one branch in an If-Then can be a block. For example, suppose you are writing a program to compute income taxes. One of the lines

![](img/072322c3be4443731901ac3fb2a79d1a_225_1.png)

on the tax form reads "Subtract line 23 from line 17 and enter result on line 24; if result is less than zero, enter zero and check box 24A." You can use an If-Then to do this in C++:

```
result = line17 - line23;
if (result < 0.0)
{
    cout << "Check box 24A" << endl;
    result = 0.0;
}
line24 = result;
```

This code does exactly what the tax form says it should: It computes the result of subtracting line 23 from line 17. Then it looks to see if result is less than 0. If it is, the fragment prints a message telling the user to check box 24A and then sets result to 0. Finally, the calculated result (or 0, if the result is less than 0) is stored into a variable named line24.

What happens if we leave out the left and right braces in the code fragment? Let's look at it:

```
result = line17 - line23; // Incorrect version
if (result < 0.0)
    cout << "Check box 24A" << endl;
    result = 0.0;
line24 = result;
```

Despite the way we have indented the code, the compiler takes the then-clause to be a single statement—the output statement. If result is less than 0, the computer executes the output statement, then sets result to 0, and then stores result into line24. So far, so good. But if result is initially greater than or equal to 0? Then the computer skips the then-clause and proceeds to the statement following the if statement—the assignment statement that sets result to 0. The unhappy outcome is that result ends up as 0 no matter what its initial value was!

The moral here is not to rely on indentation alone; you can't fool the compiler. If you want a compound statement for a then- or else-clause, you must include the left and right braces.

## A Common Mistake

Earlier we warned against confusing the = operator with the == operator. Here is an example of a mistake that every C++ programmer is guaranteed to make at least once in his or her career:

```
cin >> n;
if (n == 3)
    cout << "n equals 3"; // Wrong
else
    cout << "n doesn't equal 3";
```

This code segment always prints out

n equals 3

no matter what was input for n.

Here is the reason: We've used the wrong operator in the if test. The expression n = 3 is not a logical expression; it's an assignment expression. (If an assignment is written as a separate statement ending with a semicolon, it's an assignment statement.) An assignment expression has a _value_ (here, it's 3) and a _side effect_ (storing 3 into n). In the if statement of our example, the computer finds the value of the tested expression to be 3. Because 3 is a nonzero value and thus is coerced to **true**, the then-clause is executed, no matter what the value of n is. Worse yet, the side effect of the assignment expression is to store 3 into n, destroying what was there.

Our intention is not to focus on assignment expressions; we discuss their use later in the book. What's important now is that you see the effect of using = when you mean to use ==. The program compiles correctly but runs incorrectly. When debugging a faulty program, always look at your if statements to see whether you've made this particular mistake.

## SOFTWARE MAINTENANCE CASE STUDY: Incorrect Output

**MAINTENANCE TASK:** When you were helping your parents with their mortgage loan, you wrote a program to determine the monthly payments given the amount to be borrowed, the interest rate, and the number of years. You gave the same program to a friend to use when she was buying a car. She says that the program gives very strange results. You ask for an example of the erroneous output. She said it gave a ridiculously high rate for an amount of $3000, for 2 years at an interest rate of 6.8%.

**VERIFYING THE BEHAVIOR:** Whenever a user reports a bug, you should begin by making sure that you can generate the reported behavior yourself. This sets up the necessary conditions for isolating the problem and testing your modifications. You run the program using the data your friend supplied and the answers seem reasonable.

```
Loan amount: 3000.00
Interest rate: 0.0680
Number of years: 2
Monthly payment: 134.05
```

Because you can't get the program to exhibit the bug, you go back to your friend to ask more questions. (Remember, that's one of our problem-solving strategies, and they apply just as much to debugging as to writing new applications.) What sort of ridiculously high rate did you get?" you ask her. Your friend says that she got 1700.0355647311262 as the payment amount. Clearly, $1700.03 per month for 2 years is not correct. What could have gone wrong?

Just as a mechanic might have to go for a drive with a car's owner to understand what's wrong, sometimes you have to sit and watch a user run your application. You ask your friend to show you what happened. Here's what she did:

```
Loan amount: 3000.00
Interest rate: 6.8000
Number of years: 2
Monthly payment: 1700.04
```

Aha! You wrote the code to read the interest rate as a decimal fraction, and she is entering it as a percent! There's an easy solution to this problem. You can tell her to enter the interest rate as a decimal fraction, and you won't have to change the code at all. Such a "fix" is known as a **workaround**.

She can do this, but says, "It's annoying to have to do the math in my head. Why can't you fix the program so that it takes the percentage the way people normally write it?" She has a good point. As a programmer, you wrote the code in a way that made it easier for you. But a good application should
