During testing, we need to rerun the program for each test case, which is inconvenient. Ideally, the program should be executed once and terminated after being tested against all test data. We can achieve this goal after learning loop statements.

> Example 5.8 Calculator for arithmetic operations
> Design a program that does addition, subtraction, multiplication, and division given expressions entered by users through the keyboard.

# [Analysis]

+   1. Program analysis

Concerning the characteristics of the input data, the operator is the only information that can be used to distinguish between expressions. The operators are of character type and hence integers as well. They can be used to distinguish between different cases, thus we use them as the case values in the switch statement. Figure 5.35 shows all cases of input and output data.

| case | Input | | | Output |
|---|---|---|---|---|
| | float | char | float | float |
| '+' | a | + | b | a+b |
| '-' | a | - | b | a-b |
| '*' | a | * | b | a*b |
| '/' | a | / | b | a/b |

Figure 5.35: Data analysis.

# 2. Program implementation

```
#include <stdio.h>
#include <void.h>
int main(void)
{
    float a,b; //Define the operands
    char c; //Operator
    printf("Input expression: a(+、-、*、/)b\n");//Input prompt
    scanf("%f%c%f",&a,&c,&b); //Enter the expression in order
    switch(c) //Compute based on type of operator
    {
        case '+':
            printf("%f%c%f",a,b);
            break;
        case '-':
            printf("%f%c%f",a,b);
            break;
        case '*':
            printf("%f%c%f",a,b);
            break;
        case '/':
            printf("%f%c%f",a,b); //Can't handle division by 0
        default:
```