Interest rate: 6.8000

Number of years: 2

Monthly payment: 1700.04

Aha! You wrote the code to read the interest rate as a decimal fraction, and she is entering it as a percentage! There's an easy solution to this problem. You can tell her to enter the interest rate as a decimal fraction, and you won't have to change the code at all. Such a “fix” is known as a workaround.

She can do this, but says, “It’s annoying to have to do the math in my head. Why can’t you fix the program so that it takes the percentage the way that people normally write it?” She has a good point. As a programmer, you wrote the code in a way that made it easier for you. But a good application should be designed to make it easier for the user, which is what we mean by user friendly. If other people will be using your application, you must think in those terms.

To make your friend happy, you have to change the program to first divide the input percentage by 100. But then you remember that you’ve also given the program to a friend who is a math major and who prefers to enter percentages as decimal fractions. The program could ask the user for his or her preference, but again, that’s more work for the user. What do? How to accommodate both kinds of users with the least hassle?

Obviously, there has to be a branch somewhere in the application that chooses between dividing the percentage by 100 and using it as entered. Interest rates on loans are generally no more than about 25% and no less than one-quarter of a percent. So we could simply say that any number greater than or equal to 0.25 is assumed to be a percentage, and any number less than that is a decimal fraction. Thus, the necessary If statement would be written as follows: if (yearlyInterest >= 0.25) // Assume percent entered yearlyInterest = yearlyInterest / 100.0;

Is that the only change? That’s all that’s required to make the program do the proper calculations. However, your friend indicated that it would be nice to have a version that used the keyboard for input and output rather than files. Let’s make this version use keyboard input and output and include our assumptions in the input prompts.

MODIFIED CODE: You call up the file with your source code so that you can modify it. You also re-familiarize yourself with the compound interest formula: Amount x (1+ Monthly Interest)Number of Payments x Monthly Interest (1+ Monthly Interest)Number of Payments - 1

You then enter the revised input and output and the If statement. The changes are highlighted in the code below.