22.The argument for a gets() and puts() functions are _________ variables.

23.Using gets() function, you cannot include whitespace characters in the input string. (True/False)

# 3.9 Interactive Programming

Creating interactive dialog between the computer and the user is a modern style of programming. These dialogs usually involve some form of questionanswer interaction, where the computer asks the questions and the user provides the answer, or vice versa.

In C, such dialogs can be created by alternate use of the scanf() and printf() functions.

# Program 3.8: Program to calculate the simple interest

```
#include<stdio.h>
main()
{
/* Sample interactive program*/
float principle, rate, time, interest;
printf(" Please enter the principle amount: ");
scanf("%f", &principle);
printf(" Please enter the rate of interest: ");
scanf("%f", &rate);
printf(" Please enter the period of deposit: ");
scanf("%f", &time);
interest=principle*rate*time/100.0;
printf("Principle=%7.2f\n", principle);
```