# Output:

```
budget is greater than 0
```

In Listing 13, you declared a variable named `budget` and initialized it with the integer value 1. Then, you place a conditional `if` statement to check whether the value of the `budget` variable is less than 0 or not and accordingly displayed the information.

> Most of the time, novice programmers use the assignment operator = and relational operator == interchangeably. This may result in a logical error and affect the overall output of the program. Therefore, while comparing two values, bear in mind that you must use the== (relational) operator instead of the = (assignment) operator. For example, the expression budget == 0 is true, in case the value in the budget variable is 0. On the other hand, the expression budget = 0 assigns a value of 0 to budget, and the result of that expression is 0, which is false. So, you need to be careful while using the = operator in a C++ program.

Let's learn about the logical operators in the next section.

# Logical Operators

The logical operators of C++ are used to combine logical expressions. The two logical operators that are usually used in logical expressions are as follows:

+   The && (logical And) operator: Returns true when both operands or logical expressions are true, and false otherwise

+   The || (logical Or) operator: Returns false when both operands are false, and true otherwise

These operators tie logical expressions together in a way that matches their names-use, also when you want both logical clauses to be true and/or when you require only one of clauses to be true. These operators work with operands, as shown in Table 9:

| X | Y | x || y (Or) | X && y (AND) |
|---|---|---|---|
| False | false | false | false |
| True | false | true | false |
| False | true | true | false |
| True | true | true | true |

Now, let's use the && operator to make your concept clear. Listing 14 shows the use of the && (AND) operator in the AndOperator.Ex.cpp file (you can find the AndOperatorEx.cpp file on the CD in the code/chapter 2 folder):

# Listing 14: Using the && Operator

```
#include <iostream.h>

int main()
{
    int temperature = 70;
    if (temperature >90 && temperature > 60)
    {
        cout << "Yes! It is a good time for picnic " << endl;
```